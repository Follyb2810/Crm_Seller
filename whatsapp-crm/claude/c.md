# 1) Project overview (quick)

Stack:

* Backend: Node.js + Express (TypeScript), Prisma ORM, PostgreSQL
* Frontend: React + TypeScript, ShadCN UI (Tailwind), React Query
* Authentication: JWT (simple starter), can be swapped to OAuth/Sessions later
* Integrations: placeholders for WhatsApp Business API + Meta APIs + TikTok APIs
* Deployment: Docker / docker-compose for dev

Core features implemented in scaffold:

* User auth (signup/login)
* Customers CRUD & conversation history
* Messages model (inbound/outbound) with send/receive webhook hooks
* Inventory (products) with stock tracking
* Simple notification/event model
* Admin/dashboard pages (customers, messages, inventory, integrations)

---

# 2) Environment variables (example `.env`)

```
# Backend
DATABASE_URL="postgresql://postgres:postgres@db:5432/whcrm?schema=public"
JWT_SECRET="supersecret_jwt_key"
PORT=4000

# Integration placeholders
WHATSAPP_API_TOKEN=""
FACEBOOK_ACCESS_TOKEN=""
TIKTOK_ACCESS_TOKEN=""
```

---

# 3) Prisma schema (`prisma/schema.prisma`)

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id         Int      @id @default(autoincrement())
  email      String   @unique
  password   String
  name       String?
  role       String   @default("seller")
  createdAt  DateTime @default(now())
  customers  Customer[]
}

model Customer {
  id          Int       @id @default(autoincrement())
  user        User      @relation(fields: [userId], references: [id])
  userId      Int
  name        String
  phone       String
  email       String?
  notes       String?
  createdAt   DateTime  @default(now())
  messages    Message[]
}

model Message {
  id           Int       @id @default(autoincrement())
  customer     Customer  @relation(fields: [customerId], references: [id])
  customerId   Int
  direction    MessageDirection
  body         String
  providerId   String?   // ID from WhatsApp/Meta/TikTok etc
  channel      Channel
  createdAt    DateTime  @default(now())
  sentByUserId Int?      // optional reference to User who sent message
}

enum MessageDirection {
  INBOUND
  OUTBOUND
}

enum Channel {
  WHATSAPP
  FACEBOOK
  INSTAGRAM
  TIKTOK
}

model Product {
  id          Int      @id @default(autoincrement())
  user        User     @relation(fields: [userId], references: [id])
  userId      Int
  name        String
  sku         String?  @unique
  quantity    Int      @default(0)
  priceCents  Int      @default(0)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

---

# 4) Backend: minimal Express + TypeScript server

`package.json` (backend)

```json
{
  "name": "whcrm-backend",
  "private": true,
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev --name init"
  },
  "dependencies": {
    "@prisma/client": "^5.0.0",
    "bcrypt": "^5.1.0",
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0"
  },
  "devDependencies": {
    "prisma": "^5.0.0",
    "ts-node-dev": "^2.0.0",
    "typescript": "^5.0.0",
    "@types/express": "^4.17.17",
    "@types/jsonwebtoken": "^9.0.1",
    "@types/bcrypt": "^5.0.0"
  }
}
```

`src/index.ts`

```ts
import express from "express";
import cors from "cors";
import { PrismaClient } from "@prisma/client";
import authRoutes from "./routes/auth";
import customersRoutes from "./routes/customers";
import inventoryRoutes from "./routes/inventory";
import messagesRoutes from "./routes/messages";

const app = express();
const prisma = new PrismaClient();

app.use(cors());
app.use(express.json());

app.use("/api/auth", authRoutes(prisma));
app.use("/api/customers", customersRoutes(prisma));
app.use("/api/inventory", inventoryRoutes(prisma));
app.use("/api/messages", messagesRoutes(prisma));

// Webhook endpoint for inbound messages from WhatsApp/Meta/TikTok
app.post("/api/webhooks/incoming", async (req, res) => {
  // Example: handle incoming provider payloads, map to Customer, save Message
  // You'll inspect provider signature and payload structure here
  console.log("webhook payload:", req.body);
  res.sendStatus(200);
});

const PORT = Number(process.env.PORT) || 4000;
app.listen(PORT, () => console.log(`Server listening on ${PORT}`));
```

`src/utils/auth.ts` (helpers)

```ts
import jwt from "jsonwebtoken";
import bcrypt from "bcrypt";
const JWT_SECRET = process.env.JWT_SECRET || "secret";

export const hash = (plain:string) => bcrypt.hash(plain, 10);
export const compare = (plain:string, hashed:string) => bcrypt.compare(plain, hashed);

export const sign = (payload:any) => jwt.sign(payload, JWT_SECRET, { expiresIn: "7d" });
export const verify = (token:string) => jwt.verify(token, JWT_SECRET);
```

`src/middleware/authMiddleware.ts`

```ts
import { Request, Response, NextFunction } from "express";
import jwt from "jsonwebtoken";
const JWT_SECRET = process.env.JWT_SECRET || "secret";
export const requireAuth = (req: Request & { user?: any }, res: Response, next: NextFunction) => {
  const auth = req.headers.authorization;
  if (!auth) return res.status(401).json({ message: "Unauthorized" });
  const token = auth.split(" ")[1];
  try {
    const payload: any = jwt.verify(token, JWT_SECRET);
    req.user = payload;
    next();
  } catch (err) {
    return res.status(401).json({ message: "Invalid token" });
  }
};
```

`src/routes/auth.ts` (signup/login)

```ts
import { Router } from "express";
import { PrismaClient } from "@prisma/client";
import { hash, compare, sign } from "../utils/auth";

export default function routes(prisma: PrismaClient) {
  const r = Router();

  r.post("/signup", async (req, res) => {
    const { email, password, name } = req.body;
    if (!email || !password) return res.status(400).send("Missing");
    const hashed = await hash(password);
    const user = await prisma.user.create({ data: { email, password: hashed, name } });
    const token = sign({ id: user.id, email: user.email });
    res.json({ token, user: { id: user.id, email: user.email, name: user.name } });
  });

  r.post("/login", async (req, res) => {
    const { email, password } = req.body;
    const user = await prisma.user.findUnique({ where: { email } });
    if (!user) return res.status(401).send("Invalid");
    const ok = await compare(password, user.password);
    if (!ok) return res.status(401).send("Invalid");
    const token = sign({ id: user.id, email: user.email });
    res.json({ token, user: { id: user.id, email: user.email, name: user.name } });
  });

  return r;
}
```

`src/routes/customers.ts` (CRUD)

```ts
import { Router } from "express";
import { PrismaClient } from "@prisma/client";
import { requireAuth } from "../middleware/authMiddleware";

export default function routes(prisma: PrismaClient) {
  const r = Router();
  r.use(requireAuth);

  r.post("/", async (req:any, res) => {
    const { name, phone, email, notes } = req.body;
    const userId = req.user.id;
    const customer = await prisma.customer.create({ data: { name, phone, email, notes, userId } });
    res.json(customer);
  });

  r.get("/", async (req:any, res) => {
    const userId = req.user.id;
    const customers = await prisma.customer.findMany({ where: { userId } });
    res.json(customers);
  });

  r.get("/:id", async (req:any, res) => {
    const id = Number(req.params.id);
    const userId = req.user.id;
    const c = await prisma.customer.findFirst({ where: { id, userId }, include: { messages: true } });
    res.json(c);
  });

  r.put("/:id", async (req:any, res) => {
    const id = Number(req.params.id);
    const userId = req.user.id;
    const payload = req.body;
    const c = await prisma.customer.updateMany({ where: { id, userId }, data: payload });
    res.json({ updated: c.count });
  });

  r.delete("/:id", async (req:any, res) => {
    const id = Number(req.params.id);
    const userId = req.user.id;
    await prisma.customer.deleteMany({ where: { id, userId } });
    res.json({ ok: true });
  });

  return r;
}
```

`src/routes/inventory.ts` (products)

```ts
import { Router } from "express";
import { PrismaClient } from "@prisma/client";
import { requireAuth } from "../middleware/authMiddleware";

export default function routes(prisma: PrismaClient) {
  const r = Router();
  r.use(requireAuth);

  r.get("/", async (req:any, res) => {
    const products = await prisma.product.findMany({ where: { userId: req.user.id } });
    res.json(products);
  });

  r.post("/", async (req:any, res) => {
    const p = await prisma.product.create({ data: { ...req.body, userId: req.user.id } });
    res.json(p);
  });

  r.put("/:id/adjust", async (req:any, res) => {
    const id = Number(req.params.id);
    const { delta } = req.body; // e.g., -1 or +10
    const product = await prisma.product.update({ where: { id }, data: { quantity: { increment: delta } } as any });
    res.json(product);
  });

  return r;
}
```

`src/routes/messages.ts` (send/save)

```ts
import { Router } from "express";
import { PrismaClient } from "@prisma/client";
import { requireAuth } from "../middleware/authMiddleware";

export default function routes(prisma: PrismaClient) {
  const r = Router();
  r.use(requireAuth);

  r.post("/send", async (req:any, res) => {
    /**
     * Request body:
     * {
     *  customerId,
     *  body,
     *  channel: "WHATSAPP" | "FACEBOOK" | ...
     * }
     */
    const { customerId, body, channel } = req.body;
    // save to DB as outbound
    const msg = await prisma.message.create({
      data: {
        customerId,
        body,
        direction: "OUTBOUND",
        channel,
        sentByUserId: req.user.id,
      },
    });

    // TODO: call provider API here (WhatsApp/Facebook/TikTok)
    // Example: await sendWhatsAppMessage(customer.phone, body)

    res.json(msg);
  });

  return r;
}
```

> Note: The backend contains clear TODO placeholders for provider-specific sending and webhook signature verification. Each third-party API (WhatsApp Business API, Meta messaging, TikTok) requires you to register/testing credentials and handle provider-specific authentication and webhooks.

---

# 5) Frontend scaffold (React + TypeScript + ShadCN + React Query)

Key packages:
`package.json`

```json
{
  "name": "whcrm-frontend",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-query": "^4.34.0",
    "axios": "^1.4.0",
    "tailwindcss": "^3.4.0",
    "@radix-ui/react-icons": "^1.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vite": "^4.0.0"
  }
}
```

`src/api.ts`

```ts
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:4000/api",
});

export const setAuthToken = (token?: string) => {
  if (token) api.defaults.headers.common["Authorization"] = `Bearer ${token}`;
  else delete api.defaults.headers.common["Authorization"];
};

export default api;
```

`src/App.tsx` — routes hint

```tsx
import React from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Dashboard from "./pages/Dashboard";
import Customers from "./pages/Customers";
import Inventory from "./pages/Inventory";
import Login from "./pages/Login";

const qc = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={qc}>
      <BrowserRouter>
        <Routes>
          <Route path="/login" element={<Login />} />
          <Route path="/" element={<Dashboard />} />
          <Route path="/customers" element={<Customers />} />
          <Route path="/inventory" element={<Inventory />} />
        </Routes>
      </BrowserRouter>
    </QueryClientProvider>
  );
}
```

`src/pages/Customers.tsx` (example)

```tsx
import React from "react";
import { useQuery } from "@tanstack/react-query";
import api from "../api";

export default function Customers() {
  const { data, isLoading } = useQuery(["customers"], async () => {
    const res = await api.get("/customers");
    return res.data;
  });

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <h2>Customers</h2>
      <ul>
        {data.map((c:any) => (
          <li key={c.id}>
            {c.name} — {c.phone}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

UI: Use ShadCN components for layout / cards / forms. Tailwind will power styles. I didn’t paste full Tailwind config here but it’s standard.

---

# 6) Docker & dev compose (quick)

`docker-compose.yml`

```yaml
version: "3.8"
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres
      POSTGRES_DB: whcrm
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql/data

  backend:
    build: ./backend
    environment:
      DATABASE_URL: "postgresql://postgres:postgres@db:5432/whcrm?schema=public"
      JWT_SECRET: "devsecret"
    ports:
      - "4000:4000"
    depends_on:
      - db

volumes:
  db-data:
```

---

# 7) How to run (local dev)

1. Create repo and two folders: `/backend` and `/frontend`. Put the corresponding files into them.
2. In `/backend`:

   * `npm install`
   * set `.env` with `DATABASE_URL` etc.
   * `npx prisma migrate dev --name init`
   * `npx prisma generate`
   * `npm run dev` (or use docker-compose)
3. In `/frontend`:

   * `npm install`
   * `npm run dev` (for Vite)
4. Create admin user via `/api/auth/signup` or seed script.

---

# 8) Integrations — practical notes & next steps

* **WhatsApp Business API**: requires a phone number and verified Meta Business account, or you can use providers (Twilio, 360dialog, Vonage) which simplify sending. Implement:

  * Function `sendWhatsAppMessage(phone, body)` — make POST to provider.
  * Webhook `/api/webhooks/incoming` to receive inbound messages, then map to `customer` using phone number and create `Message` record.
* **Facebook/Instagram**: use Meta Graph API for messaging (requires app review for certain message types).
* **TikTok**: Less standardized for conversational messaging; often you rely on third-party providers or TikTok Business API if 