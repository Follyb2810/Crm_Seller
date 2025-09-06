Great — I’ll deliver a practical, copy-pasteable **set of files** you can drop into your scaffolded project right now. This includes:

* Provider-agnostic **webhook** with normalization for WhatsApp Cloud API & Twilio
* **Send service** that creates DB message record and enqueues send jobs
* **BullMQ queue + worker** that sends via Twilio or WhatsApp Cloud API and updates DB
* **Frontend conversation view + composer** (React + TypeScript) with product-attach support and optimistic updates

I assume your project already has:

* `PrismaClient` (from `@prisma/client`) and the `Message`, `Conversation`, `Customer`, `Product`, `Attachment` models (per previous scaffolding),
* Redis running (for BullMQ),
* `axios` or `node-fetch` available,
* A running Express app where you'll mount the routes.

Paste these files into your backend and frontend folders, install the listed deps, and configure env variables (below). I'll include notes where you must adjust IDs, tokens, or minor wiring.

---

# Backend files

## 1) `src/routes/webhooks.ts`

```ts
// src/routes/webhooks.ts
import { Router } from "express";
import { PrismaClient, Channel, MessageStatus } from "@prisma/client";
import crypto from "crypto";
import { normalizeProviderPayload } from "../services/normalizeProviderPayload";

export default function webhooks(prisma: PrismaClient) {
  const r = Router();

  // NOTE: If you want signature verification, enable provider-specific checks.
  r.post("/incoming", async (req: any, res) => {
    try {
      const payload = req.body;
      const events = normalizeProviderPayload(payload);

      // events => array of normalized messages:
      // { provider: 'WHATSAPP'|'TWILIO', phone: '+234...', text?: string, providerMessageId?, channel: 'WHATSAPP'|'FACEBOOK'|'INSTAGRAM'|'TIKTOK', attachments?: [] }
      for (const ev of events) {
        // find or create customer by phone (store E.164)
        let customer = await prisma.customer.findUnique({ where: { phone: ev.phone } });
        if (!customer) {
          // **IMPORTANT**: assign userId to a default account or implement a logic to map phone to seller account
          const defaultUserId = Number(process.env.DEFAULT_USER_ID || 1);
          customer = await prisma.customer.create({
            data: { phone: ev.phone, name: ev.phone, userId: defaultUserId }
          });
        }

        // find or create conversation for customer + channel for that seller (userId from customer.userId)
        let conversation = await prisma.conversation.findFirst({
          where: { customerId: customer.id, channel: ev.channel as Channel }
        });
        if (!conversation) {
          conversation = await prisma.conversation.create({
            data: { customerId: customer.id, userId: customer.userId, channel: ev.channel as Channel }
          });
        }

        // create inbound message
        const msg = await prisma.message.create({
          data: {
            customerId: customer.id,
            conversationId: conversation.id,
            direction: "INBOUND",
            body: ev.text || ev.caption || (ev.attachments?.length ? "[attachment]" : ""),
            providerId: ev.providerMessageId,
            channel: ev.channel,
            status: MessageStatus.DELIVERED
          }
        });

        // increment unread counter
        await prisma.conversation.update({
          where: { id: conversation.id },
          data: { unread: { increment: 1 } }
        });

        // Optionally emit to connected clients via Socket.IO (not included here)
      }

      return res.status(200).send("ok");
    } catch (err) {
      console.error("webhook error", err);
      return res.status(500).send("error");
    }
  });

  return r;
}
```

## 2) `src/services/normalizeProviderPayload.ts`

```ts
// src/services/normalizeProviderPayload.ts
// Convert various provider payloads to unified events
export function normalizeProviderPayload(payload: any) {
  // Try WhatsApp Cloud API shape
  try {
    const events: any[] = [];
    if (payload?.entry && Array.isArray(payload.entry)) {
      for (const entry of payload.entry) {
        if (!entry.changes) continue;
        for (const change of entry.changes) {
          const val = change.value;
          if (!val || !val.messages) continue;
          for (const m of val.messages) {
            const phone = m.from || m.sender?.id || val.metadata?.phone_number_id || null;
            events.push({
              provider: "WHATSAPP",
              providerMessageId: m.id,
              phone: m.from,
              text: m.text?.body,
              caption: m.image?.caption,
              attachments: m?.image ? [{ type: "image", url: m.image?.id }] : undefined,
              channel: "WHATSAPP"
            });
          }
        }
      }
      if (events.length) return events;
    }
  } catch (e) {
    // fallthrough
  }

  // Twilio WhatsApp/webhook shape
  try {
    // Twilio sends form-encoded data for messages; in many setups you'll receive body like { From, Body, SmsSid, MessageSid }
    if (payload?.SmsMessageSid || payload?.MessageSid || payload?.From) {
      const from = payload.From || payload.from;
      return [{
        provider: "TWILIO",
        providerMessageId: payload.MessageSid || payload.SmsMessageSid,
        phone: from,
        text: payload.Body || payload.body,
        channel: "WHATSAPP"
      }];
    }
  } catch (e) {}

  // Add other providers here...

  // Default: empty
  return [];
}
```

## 3) `src/services/sendMessage.ts`

```ts
// src/services/sendMessage.ts
import { PrismaClient, Channel } from "@prisma/client";
import { enqueueMessageJob } from "../queue";
import { MessageStatus } from "@prisma/client";

export async function createAndEnqueueMessage(prisma: PrismaClient, opts: {
  userId: number,
  customerId: number,
  conversationId?: number,
  body?: string,
  channel: Channel,
  attachmentId?: number
}) {
  const { userId, customerId, conversationId, body, channel, attachmentId } = opts;

  const msg = await prisma.message.create({
    data: {
      customerId,
      conversationId,
      direction: "OUTBOUND",
      body,
      channel,
      status: MessageStatus.PENDING,
      sentByUserId: userId,
      attachmentId
    }
  });

  // enqueue sending job
  await enqueueMessageJob({ messageId: msg.id });

  return msg;
}
```

## 4) `src/queue/index.ts` (BullMQ enqueue)

```ts
// src/queue/index.ts
import { Queue } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis(process.env.REDIS_URL || "redis://localhost:6379");
export const messageQueue = new Queue("messages", { connection });

export async function enqueueMessageJob(payload: any) {
  // you can set attempts/backoff options here, or pass them in Worker config
  await messageQueue.add("send", payload, { attempts: 5, backoff: { type: "exponential", delay: 1000 } });
}
```

## 5) `src/worker/sendWorker.ts` — worker that processes jobs and calls providers

```ts
// src/worker/sendWorker.ts
import { Worker } from "bullmq";
import IORedis from "ioredis";
import { PrismaClient, MessageStatus } from "@prisma/client";
import { sendViaTwilio } from "./providers/twilio";
import { sendViaWhatsAppCloud } from "./providers/whatsappCloud";

const connection = new IORedis(process.env.REDIS_URL || "redis://localhost:6379");
const prisma = new PrismaClient();

const worker = new Worker("messages", async (job) => {
  const { messageId } = job.data;
  const message = await prisma.message.findUnique({ where: { id: messageId }, include: { customer: true, attachment: true } });
  if (!message) throw new Error("Message not found");

  const phone = message.customer.phone;
  const text = message.body || "";

  try {
    let providerRes: any;
    // prefer Twilio if configured, else WhatsApp Cloud if configured
    if (process.env.TWILIO_SID && process.env.TWILIO_AUTH_TOKEN && process.env.TWILIO_WHATSAPP_NUMBER) {
      providerRes = await sendViaTwilio(phone, text);
      // providerRes has sid
      await prisma.message.update({ where: { id: messageId }, data: { providerId: providerRes.sid || providerRes.sid, status: MessageStatus.SENT } });
    } else if (process.env.WHATSAPP_TOKEN && process.env.WHATSAPP_PHONE_NUMBER_ID) {
      providerRes = await sendViaWhatsAppCloud(phone, text);
      await prisma.message.update({ where: { id: messageId }, data: { providerId: providerRes.messages?.[0]?.id || providerRes.id || null, status: MessageStatus.SENT } });
    } else {
      throw new Error("No provider configured");
    }

    return { ok: true, providerRes };
  } catch (err:any) {
    console.error("Send worker error:", err);
    // mark message failed (worker will retry based on attempts)
    await prisma.message.update({ where: { id: messageId }, data: { status: MessageStatus.FAILED } });
    throw err;
  }
}, { connection });

worker.on("failed", (job, err) => {
  console.error("Job failed:", job.id, err?.message || err);
});
```

## 6) `src/worker/providers/twilio.ts`

```ts
// src/worker/providers/twilio.ts
import Twilio from "twilio";

const sid = process.env.TWILIO_SID || "";
const token = process.env.TWILIO_AUTH_TOKEN || "";
const client = Twilio(sid, token);
const from = process.env.TWILIO_WHATSAPP_NUMBER || ""; // e.g., "whatsapp:+1415..."

export async function sendViaTwilio(phone: string, body: string) {
  const to = phone.startsWith("whatsapp:") ? phone : `whatsapp:${phone}`;
  const res = await client.messages.create({ from, to, body });
  return res;
}
```

## 7) `src/worker/providers/whatsappCloud.ts`

```ts
// src/worker/providers/whatsappCloud.ts
import fetch from "node-fetch";
const token = process.env.WHATSAPP_TOKEN;
const phoneNumberId = process.env.WHATSAPP_PHONE_NUMBER_ID;

export async function sendViaWhatsAppCloud(phone: string, body: string) {
  if (!token || !phoneNumberId) throw new Error("WhatsApp token/phone id not set");
  const url = `https://graph.facebook.com/v16.0/${phoneNumberId}/messages`;
  const res = await fetch(url, {
    method: "POST",
    headers: { Authorization: `Bearer ${token}`, "Content-Type": "application/json" },
    body: JSON.stringify({
      messaging_product: "whatsapp",
      to: phone,
      type: "text",
      text: { body }
    })
  });
  const json = await res.json();
  return json;
}
```

---

### Backend: env variables you must set

```
DATABASE_URL=...
JWT_SECRET=...
REDIS_URL=redis://localhost:6379

# Twilio (optional)
TWILIO_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_WHATSAPP_NUMBER=whatsapp:+1415...

# WhatsApp Cloud (optional)
WHATSAPP_TOKEN=...
WHATSAPP_PHONE_NUMBER_ID=...
WHATSAPP_APP_SECRET=...    # for signature verification

# Default mapping user id used when creating customer automatically
DEFAULT_USER_ID=1
```

**How to run the worker:** create a script in `package.json` like:

```json
"worker": "ts-node-dev --respawn src/worker/sendWorker.ts"
```

Run `npm run worker` in a separate terminal/process.

---

# Frontend (React + TypeScript + ShadCN)

These are small React components & hooks: `ConversationView`, `Composer`, and `useSendMessage`.

## 1) `src/hooks/useSendMessage.ts`

```ts
// src/hooks/useSendMessage.ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import api from "../api";

export function useSendMessage() {
  const qc = useQueryClient();
  return useMutation(async (payload: { conversationId?: number, customerId: number, body?: string, channel: string, attachmentId?: number }) => {
    const res = await api.post("/messages/send", payload);
    return res.data;
  }, {
    onMutate: async (payload) => {
      const convKey = ["conversation", payload.conversationId || `customer-${payload.customerId}`];
      await qc.cancelQueries(convKey);
      const prev = qc.getQueryData(convKey);
      qc.setQueryData(convKey, (old:any) => {
        const fakeMsg = {
          id: `temp-${Math.random().toString(36).slice(2,9)}`,
          body: payload.body,
          direction: "OUTBOUND",
          status: "PENDING",
          createdAt: new Date().toISOString(),
          attachmentId: payload.attachmentId
        };
        return { ...(old || { messages: [] }), messages: [...(old?.messages || []), fakeMsg] };
      });
      return { prev };
    },
    onError: (err, vars, context:any) => {
      const convKey = ["conversation", vars.conversationId || `customer-${vars.customerId}`];
      qc.setQueryData(convKey, context.prev);
    },
    onSettled: (data, err, vars) => {
      const convKey = ["conversation", vars.conversationId || `customer-${vars.customerId}`];
      qc.invalidateQueries(convKey);
    }
  });
}
```

## 2) `src/components/Composer.tsx`

```tsx
// src/components/Composer.tsx
import React, { useState } from "react";
import { useSendMessage } from "../hooks/useSendMessage";

type Props = {
  conversationId?: number;
  customerId: number;
  channel: string;
  onAttachProduct?: (productId:number) => Promise<number | undefined>; // returns attachmentId
};

export default function Composer({ conversationId, customerId, channel, onAttachProduct }: Props) {
  const [text, setText] = useState("");
  const [attaching, setAttaching] = useState<number | null>(null);
  const sendMutation = useSendMessage();

  const send = async () => {
    let attachmentId = undefined;
    if (attaching && onAttachProduct) {
      attachmentId = await onAttachProduct(attaching);
    }
    sendMutation.mutate({ conversationId, customerId, body: text, channel, attachmentId });
    setText("");
    setAttaching(null);
  };

  return (
    <div className="p-2 border-t flex gap-2 items-end">
      <div className="flex-1">
        <textarea value={text} onChange={(e)=>setText(e.target.value)} placeholder="Type a message..." className="w-full rounded-md p-2"></textarea>
        {attaching ? <div className="mt-1 text-sm">Attached product id: {attaching}</div> : null}
      </div>

      <div className="flex flex-col gap-2">
        <button onClick={() => {
          // quick product picker hack: ask user for product id (replace with modal)
          const pid = prompt("Product ID to attach?");
          if (pid) setAttaching(Number(pid));
        }} className="px-3 py-2 rounded bg-gray-200">Attach</button>

        <button onClick={send} className="px-3 py-2 rounded bg-blue-600 text-white">Send</button>
      </div>
    </div>
  );
}
```

## 3) `src/pages/ConversationView.tsx`

```tsx
// src/pages/ConversationView.tsx
import React from "react";
import { useQuery } from "@tanstack/react-query";
import api from "../api";
import Composer from "../components/Composer";

export default function ConversationView({ conversationId, customerId, channel }:{ conversationId?: number, customerId:number, channel:string }) {
  const key = ["conversation", conversationId || `customer-${customerId}`];
  const { data, isLoading } = useQuery(key, async () => {
    const res = await api.get(`/conversations/${conversationId || `by-customer/${customerId}`}`);
    return res.data;
  }, { refetchInterval: 3000 });

  const onAttachProduct = async (productId: number) => {
    // create attachment on backend so message can reference it
    const res = await api.post("/attachments", { type: "PRODUCT_CARD", payload: { productId } });
    return res.data.id as number;
  };

  if (isLoading) return <div>Loading...</div>;

  return (
    <div className="flex flex-col h-full">
      <div className="flex-1 overflow-auto p-4">
        {data?.messages?.map((m:any) => (
          <div key={m.id} className={`mb-3 ${m.direction === "OUTBOUND" ? "text-right" : "text-left"}`}>
            <div className={`inline-block p-2 rounded ${m.direction === "OUTBOUND" ? "bg-blue-600 text-white" : "bg-gray-200 text-black"}`}>
              {m.attachmentId ? <div className="mb-1 text-sm">[Product attached]</div> : null}
              <div>{m.body}</div>
              <div className="text-xs mt-1 opacity-70">{new Date(m.createdAt).toLocaleString()}</div>
            </div>
          </div>
        ))}
      </div>

      <Composer conversationId={conversationId} customerId={customerId} channel={channel as any} onAttachProduct={onAttachProduct} />
    </div>
  );
}
```

**Note:** `GET /conversations/:id` and `GET /conversations/by-customer/:customerId` backend endpoints should return conversation with `messages` included. If not present, create them similar to earlier scaffolding.

---

# Quick integration notes & tips

1. **Testing with Twilio WhatsApp sandbox**

   * Twilio sandbox gives you a testing WhatsApp sender; configure webhook URL to `/api/webhooks/incoming`. Twilio posts form-encoded `From` and `Body` values.

2. **WhatsApp Cloud**

   * Use Meta Graph API and configure the webhook; validate `X-Hub-Signature-256` if you want integrity checks.

3. **Attachment → Product card**

   * When attaching product, you create an `Attachment` record with `type: "PRODUCT_CARD", payload: { productId }`. Worker/sender should format the message to include product name, price, image URL (you can host product images on S3 or static server).

4. **Template messages for broadcasts**

   * Outbound promotional messages outside 24-hour windows must use pre-approved WhatsApp templates. Build a broadcast composer that uses templates.

5. **Socket real-time updates**

   * For an instant UX, add Socket.IO to push new messages / unread counts to logged-in sellers. Worker or webhook handler should emit events.

6. **Atomic stock updates**

   * When a sale is confirmed, call a `sellProduct` transaction as described earlier. If you want sale confirmations via message (customer replies "CONFIRM"), implement natural language parsing or buttons (interactive messages) to confirm.

---

# What to run now (short checklist)

1. Add the backend files above into your Express project.
2. Install dependencies:

```
npm i bullmq ioredis node-fetch twilio
# dev
npm i -D ts-node-dev
```

3. Configure `.env` with Redis and provider keys.
4. Start the worker: `npm run worker` (script pointing to sendWorker.ts).
5. Start backend: `npm run dev`.
6. Start frontend (Vite or Next) and open a conversation view to send messages.
7. Test inbound via Twilio sandbox or WhatsApp Cloud webhook POSTs (use ngrok if testing locally).

---

If you want, I can now:

* generate the exact `GET /conversations/:id` and `/attachments` routes for your backend (so frontend works out-of-the-box), **or**
* create a small script showing how to format a product card for WhatsApp Cloud (template payload with image & buttons), **or**
* produce a ready-to-run GitHub repo zip containing everything above wired together.

Which of those would you like next?
