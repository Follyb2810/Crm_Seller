Certainly! I'll guide you through building a comprehensive CRM for local sellers using PostgreSQL, Prisma, Express.js, React.js, and ShadCN UI. This system will integrate communication channels and inventory management. Let's break this down into manageable steps.

```markdown
# Building a Local Seller CRM: Complete Implementation Guide

## Architecture Overview

The CRM system will use a **modern full-stack architecture** with separate backend and frontend components, connected through a RESTful API.

### Backend Components:
- **Express.js** server with TypeScript
- **Prisma ORM** for database operations
- **PostgreSQL** for data storage
- **JWT authentication** for security
- **Webhook handlers** for platform integrations

### Frontend Components:
- **React.js** with TypeScript
- **ShadCN UI** components for consistent design
- **TanStack Query** for server state management
- **Axios** for API communication
- **React Router** for navigation

## Phase 1: Backend Development

### 1.1 Project Setup and Dependencies

```bash
# Create project directory
mkdir local-seller-crm
cd local-seller-crm

# Initialize backend
mkdir backend && cd backend
npm init -y
npm install express @prisma/client prisma bcryptjs jsonwebtoken cors dotenv
npm install -D typescript @types/node @types/express @types/bcryptjs @types/cors ts-node-dev

# Initialize TypeScript
tsc --init
```

### 1.2 Database Schema Design (Prisma)

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String   @id @default(cuid())
  email         String   @unique
  password      String
  businessName  String
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  
  // Relationships
  customers     Customer[]
  products      Product[]
  conversations Conversation[]
  inventories   Inventory[]
}

model Customer {
  id          String   @id @default(cuid())
  name        String
  phone       String
  email       String?
  platform    Platform // WhatsApp, TikTok, Facebook, Instagram
  platformId  String?
  createdAt   DateTime @default(now())
  
  // Relationships
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  conversations Conversation[]
}

model Product {
  id          String   @id @default(cuid())
  name        String
  description String?
  price       Decimal
  sku         String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relationships
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  inventories Inventory[]
}

model Inventory {
  id          String   @id @default(cuid())
  productId   String
  product     Product  @relation(fields: [productId], references: [id], onDelete: Cascade)
  quantity    Int
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  updatedAt   DateTime @updatedAt
}

model Conversation {
  id          String   @id @default(cuid())
  customerId  String
  customer    Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)
  platform    Platform
  message     String
  direction   Direction // INBOUND or OUTBOUND
  timestamp   DateTime @default(now())
  
  // Relationships
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

enum Platform {
  WHATSAPP
  TIKTOK
  FACEBOOK
  INSTAGRAM
}

enum Direction {
  INBOUND
  OUTBOUND
}
```

### 1.3 API Route Structure

```
/api
  /auth
    - login.ts
    - register.ts
  /customers
    - index.ts (GET, POST)
    - [id].ts (GET, PUT, DELETE)
  /conversations
    - index.ts (GET, POST)
    - [id].ts (GET)
  /products
    - index.ts (GET, POST)
    - [id].ts (GET, PUT, DELETE)
  /inventory
    - index.ts (GET, PUT)
```

### 1.4 Implementing Core Backend Features

```typescript
// Example: Express server setup
import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import authRoutes from './routes/auth';
import customerRoutes from './routes/customers';

dotenv.config();

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

// Routes
app.use('/api/auth', authRoutes);
app.use('/api/customers', customerRoutes);
// Add other routes...

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

## Phase 2: Frontend Development with React and ShadCN UI

### 2.1 Frontend Setup

```bash
# Create React app with TypeScript
npx create-react-app frontend --template typescript
cd frontend

# Install ShadCN UI and dependencies
npm install class-variance-authority clsx tailwind-merge
npm install lucide-react @radix-ui/react-slot

# Install additional dependencies
npm install axios react-query react-router-dom
```

### 2.2 Implementing Core Frontend Components

```tsx
// Example: Conversation component
import { useState, useEffect } from 'react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { getConversations, sendMessage } from '@/lib/api';

const ConversationList = ({ customerId }) => {
  const [conversations, setConversations] = useState([]);
  const [newMessage, setNewMessage] = useState('');

  useEffect(() => {
    fetchConversations();
  }, [customerId]);

  const fetchConversations = async () => {
    const data = await getConversations(customerId);
    setConversations(data);
  };

  const handleSendMessage = async () => {
    await sendMessage(customerId, newMessage);
    setNewMessage('');
    fetchConversations(); // Refresh conversation list
  };

  return (
    <Card>
      <CardHeader>
        <CardTitle>Conversation</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-4">
          {conversations.map((conversation) => (
            <div
              key={conversation.id}
              className={`flex ${
                conversation.direction === 'OUTBOUND' ? 'justify-end' : 'justify-start'
              }`}
            >
              <div
                className={`rounded-lg px-4 py-2 max-w-xs ${
                  conversation.direction === 'OUTBOUND'
                    ? 'bg-primary text-primary-foreground'
                    : 'bg-muted'
                }`}
              >
                <p>{conversation.message}</p>
                <p className="text-xs opacity-70">
                  {new Date(conversation.timestamp).toLocaleTimeString()}
                </p>
              </div>
            </div>
          ))}
        </div>
        <div className="flex mt-4 space-x-2">
          <Input
            value={newMessage}
            onChange={(e) => setNewMessage(e.target.value)}
            placeholder="Type a message..."
          />
          <Button onClick={handleSendMessage}>Send</Button>
        </div>
      </CardContent>
    </Card>
  );
};

export default ConversationList;
```

## Phase 3: Platform Integrations

### 3.1 WhatsApp Integration

```typescript
// services/whatsappService.ts
import { Client, LocalAuth } from 'whatsapp-web.js';
import qrcode from 'qrcode-terminal';

class WhatsAppService {
  private client: Client;

  constructor() {
    this.client = new Client({
      authStrategy: new LocalAuth(),
      puppeteer: {
        args: ['--no-sandbox', '--disable-setuid-sandbox'],
      },
    });

    this.initialize();
  }

  private initialize() {
    this.client.on('qr', (qr) => {
      qrcode.generate(qr, { small: true });
      // Store QR code in database for frontend display
    });

    this.client.on('ready', () => {
      console.log('WhatsApp client is ready!');
    });

    this.client.on('message', async (message) => {
      // Handle incoming messages
      await this.handleIncomingMessage(message);
    });

    this.client.initialize();
  }

  private async handleIncomingMessage(message) {
    // Extract customer information
    const customerId = message.from;
    const content = message.body;
    
    // Find or create customer in database
    const customer = await findOrCreateCustomer(customerId, 'WHATSAPP');
    
    // Store conversation in database
    await storeConversation(customer.id, content, 'INBOUND');
    
    // Optional: Auto-reply based on content
    if (content.toLowerCase().includes('price')) {
      await this.sendMessage(customerId, 'Please check our website for pricing!');
    }
  }

  async sendMessage(to: string, content: string) {
    try {
      await this.client.sendMessage(to, content);
      
      // Store outgoing message in database
      const customer = await findCustomerByPlatformId(to);
      if (customer) {
        await storeConversation(customer.id, content, 'OUTBOUND');
      }
      
      return true;
    } catch (error) {
      console.error('Error sending message:', error);
      return false;
    }
  }
}

export default WhatsAppService;
```

### 3.2 Social Media API Integrations

For TikTok, Facebook, and Instagram, you would need to:

1. **Create developer accounts** on each platform
2. **Register your application** to get API credentials
3. **Implement OAuth flows** for authentication
4. **Set up webhooks** to receive messages and notifications

```typescript
// services/socialMediaService.ts
class SocialMediaService {
  private platforms: Map<string, SocialPlatform> = new Map();

  registerPlatform(platformName: string, platform: SocialPlatform) {
    this.platforms.set(platformName, platform);
  }

  async handleIncomingEvent(platformName: string, event: any) {
    const platform = this.platforms.get(platformName);
    if (platform) {
      await platform.handleEvent(event);
    }
  }
}

interface SocialPlatform {
  initialize(): Promise<void>;
  handleEvent(event: any): Promise<void>;
  sendMessage(userId: string, message: string): Promise<boolean>;
}
```

## Phase 4: Inventory Management System

### 4.1 Inventory Tracking Component

```tsx
// components/InventoryManager.tsx
import { useState, useEffect } from 'react';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table';
import { getInventory, updateInventory } from '@/lib/api';

const InventoryManager = () => {
  const [inventory, setInventory] = useState([]);
  const [editingId, setEditingId] = useState(null);
  const [updatedQuantity, setUpdatedQuantity] = useState(0);

  useEffect(() => {
    fetchInventory();
  }, []);

  const fetchInventory = async () => {
    const data = await getInventory();
    setInventory(data);
  };

  const handleUpdate = async (productId: string) => {
    await updateInventory(productId, updatedQuantity);
    setEditingId(null);
    fetchInventory(); // Refresh data
  };

  return (
    <Card>
      <CardHeader>
        <CardTitle>Inventory Management</CardTitle>
      </CardHeader>
      <CardContent>
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>Product Name</TableHead>
              <TableHead>SKU</TableHead>
              <TableHead>Current Stock</TableHead>
              <TableHead>Actions</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {inventory.map((item) => (
              <TableRow key={item.id}>
                <TableCell>{item.product.name}</TableCell>
                <TableCell>{item.product.sku}</TableCell>
                <TableCell>
                  {editingId === item.id ? (
                    <Input
                      type="number"
                      value={updatedQuantity}
                      onChange={(e) => setUpdatedQuantity(parseInt(e.target.value))}
                    />
                  ) : (
                    item.quantity
                  )}
                </TableCell>
                <TableCell>
                  {editingId === item.id ? (
                    <Button onClick={() => handleUpdate(item.id)}>Save</Button>
                  ) : (
                    <Button onClick={() => {
                      setEditingId(item.id);
                      setUpdatedQuantity(item.quantity);
                    }}>Edit</Button>
                  )}
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </CardContent>
    </Card>
  );
};

export default InventoryManager;
```

## Phase 5: Dashboard and Analytics

### 5.1 Main Dashboard Component

```tsx
// components/Dashboard.tsx
import { useState, useEffect } from 'react';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { getDashboardStats } from '@/lib/api';

const Dashboard = () => {
  const [stats, setStats] = useState({
    totalCustomers: 0,
    unreadMessages: 0,
    lowStockItems: 0,
    recentConversations: []
  });

  useEffect(() => {
    fetchDashboardStats();
  }, []);

  const fetchDashboardStats = async () => {
    const data = await getDashboardStats();
    setStats(data);
  };

  return (
    <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
      <Card>
        <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
          <CardTitle className="text-sm font-medium">Total Customers</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-2xl font-bold">{stats.totalCustomers}</div>
        </CardContent>
      </Card>
      <Card>
        <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
          <CardTitle className="text-sm font-medium">Unread Messages</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-2xl font-bold">{stats.unreadMessages}</div>
        </CardContent>
      </Card>
      <Card>
        <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
          <CardTitle className="text-sm font-medium">Low Stock Items</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-2xl font-bold">{stats.lowStockItems}</div>
        </CardContent>
      </Card>
      <Card>
        <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
          <CardTitle className="text-sm font-medium">Recent Conversations</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-2xl font-bold">{stats.recentConversations.length}</div>
        </CardContent>
      </Card>
    </div>
  );
};

export default Dashboard;
```

## Phase 6: Deployment and Production Considerations

### 6.1 Environment Setup

1. **Database Configuration**: Set up PostgreSQL in production
2. **Environment Variables**: Secure management of API keys and credentials
3. **Reverse Proxy**: Configure Nginx for production deployment
4. **SSL Certificate**: Implement HTTPS for secure communication

### 6.2 Deployment Scripts

```bash
# Example deployment script
#!/bin/bash

# Build frontend
cd frontend
npm run build
cd ..

# Build backend
cd backend
npm run build
cd ..

# Dockerize application
docker-compose up -d
```

### 6.3 Docker Configuration

```dockerfile
# Dockerfile for backend
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

```dockerfile
# Dockerfile for frontend
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Implementation Timeline

1. **Week 1**: Project setup and database schema design
2. **Week 2**: Backend API development and basic frontend structure
3. **Week 3**: WhatsApp integration and conversation management
4. **Week 4**: Additional platform integrations (TikTok, Facebook, Instagram)
5. **Week 5**: Inventory management system
6. **Week 6**: Dashboard, analytics, and testing
7. **Week 7**: Deployment and production readiness

## Challenges and Considerations

1. **Platform API Limitations**: Each social media platform has different API restrictions and rate limits
2. **Real-time Updates**: Consider using WebSockets for real-time conversation updates
3. **Data Privacy**: Ensure compliance with data protection regulations (GDPR, CCPA)
4. **Scalability**: Design the system to handle increasing numbers of customers and messages

## Extending the System

Future enhancements could include:
1. **AI-powered responses** for common customer inquiries
2. **Advanced analytics** for sales trends and customer behavior
3. **Multi-channel campaign management**
4. **Integration with e-commerce platforms**
5. **Mobile application** for on-the-go management

By following this comprehensive guide, you'll build a robust CRM system tailored for local sellers that integrates with popular messaging platforms and provides essential inventory management capabilities.
```

This implementation plan provides a complete roadmap for building your local seller CRM. The system integrates multiple communication channels while maintaining a simple, intuitive interface for managing customer interactions and inventory. Each component is designed to work together seamlessly, providing a comprehensive solution for local sellers to streamline their business operations.

Remember to iterate on this foundation based on user feedback and specific business requirements that may emerge during development.