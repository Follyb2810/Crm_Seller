// package.json for backend
{
  "name": "social-crm-backend",
  "version": "1.0.0",
  "description": "Social Media CRM Backend for Local Sellers",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "db:migrate": "npx prisma migrate dev",
    "db:generate": "npx prisma generate",
    "db:studio": "npx prisma studio"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "@prisma/client": "^5.0.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.0",
    "dotenv": "^16.0.3",
    "multer": "^1.4.5-lts.1",
    "socket.io": "^4.7.0",
    "express-rate-limit": "^6.7.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.22",
    "prisma": "^5.0.0"
  }
}

// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  password  String
  role      Role     @default(SELLER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  customers Customer[]
  products  Product[]
  messages  Message[]
  
  @@map("users")
}

model Customer {
  id          String   @id @default(uuid())
  name        String
  phone       String?
  email       String?
  whatsappId  String?
  facebookId  String?
  instagramId String?
  tiktokId    String?
  avatar      String?
  tags        String[]
  notes       String?
  status      CustomerStatus @default(ACTIVE)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  sellerId    String
  seller      User     @relation(fields: [sellerId], references: [id], onDelete: Cascade)
  messages    Message[]
  orders      Order[]
  
  @@map("customers")
}

model Product {
  id          String   @id @default(uuid())
  name        String
  description String?
  price       Float
  stock       Int      @default(0)
  sku         String?  @unique
  category    String?
  images      String[]
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  sellerId    String
  seller      User     @relation(fields: [sellerId], references: [id], onDelete: Cascade)
  orderItems  OrderItem[]
  
  @@map("products")
}

model Message {
  id         String      @id @default(uuid())
  content    String
  platform   Platform
  messageId  String?     // Platform-specific message ID
  direction  Direction   // INBOUND or OUTBOUND
  status     MessageStatus @default(SENT)
  attachments String[]
  createdAt  DateTime    @default(now())
  
  customerId String
  customer   Customer    @relation(fields: [customerId], references: [id], onDelete: Cascade)
  sellerId   String
  seller     User        @relation(fields: [sellerId], references: [id], onDelete: Cascade)
  
  @@map("messages")
}

model Order {
  id          String      @id @default(uuid())
  orderNumber String      @unique @default(uuid())
  total       Float
  status      OrderStatus @default(PENDING)
  notes       String?
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt
  
  customerId  String
  customer    Customer    @relation(fields: [customerId], references: [id], onDelete: Cascade)
  items       OrderItem[]
  
  @@map("orders")
}

model OrderItem {
  id       String @id @default(uuid())
  quantity Int
  price    Float
  
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@map("order_items")
}

enum Role {
  ADMIN
  SELLER
}

enum CustomerStatus {
  ACTIVE
  INACTIVE
  BLOCKED
}

enum Platform {
  WHATSAPP
  FACEBOOK
  INSTAGRAM
  TIKTOK
}

enum Direction {
  INBOUND
  OUTBOUND
}

enum MessageStatus {
  SENT
  DELIVERED
  READ
  FAILED
}

enum OrderStatus {
  PENDING
  CONFIRMED
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
}

// server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const { PrismaClient } = require('@prisma/client');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const { createServer } = require('http');
const { Server } = require('socket.io');
const rateLimit = require('express-rate-limit');

const app = express();
const server = createServer(app);
const io = new Server(server, {
  cors: {
    origin: process.env.FRONTEND_URL || "http://localhost:3000",
    methods: ["GET", "POST"]
  }
});

const prisma = new PrismaClient();

// Middleware
app.use(cors());
app.use(express.json());

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);

// Auth middleware
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.sendStatus(401);
  }

  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) return res.sendStatus(403);
    req.user = user;
    next();
  });
};

// Auth Routes
app.post('/api/auth/register', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    const hashedPassword = await bcrypt.hash(password, 10);
    
    const user = await prisma.user.create({
      data: {
        name,
        email,
        password: hashedPassword,
      },
    });

    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET
    );

    res.json({ token, user: { id: user.id, name: user.name, email: user.email } });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    const user = await prisma.user.findUnique({
      where: { email },
    });

    if (!user || !await bcrypt.compare(password, user.password)) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    const token = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET
    );

    res.json({ token, user: { id: user.id, name: user.name, email: user.email } });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Customer Routes
app.get('/api/customers', authenticateToken, async (req, res) => {
  try {
    const customers = await prisma.customer.findMany({
      where: { sellerId: req.user.userId },
      include: {
        messages: {
          take: 1,
          orderBy: { createdAt: 'desc' }
        },
        _count: {
          select: { orders: true }
        }
      },
      orderBy: { updatedAt: 'desc' }
    });
    res.json(customers);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/customers', authenticateToken, async (req, res) => {
  try {
    const customer = await prisma.customer.create({
      data: {
        ...req.body,
        sellerId: req.user.userId,
      },
    });
    res.json(customer);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.put('/api/customers/:id', authenticateToken, async (req, res) => {
  try {
    const customer = await prisma.customer.update({
      where: { 
        id: req.params.id,
        sellerId: req.user.userId 
      },
      data: req.body,
    });
    res.json(customer);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Product Routes
app.get('/api/products', authenticateToken, async (req, res) => {
  try {
    const products = await prisma.product.findMany({
      where: { sellerId: req.user.userId },
      orderBy: { updatedAt: 'desc' }
    });
    res.json(products);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/products', authenticateToken, async (req, res) => {
  try {
    const product = await prisma.product.create({
      data: {
        ...req.body,
        sellerId: req.user.userId,
      },
    });
    res.json(product);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.put('/api/products/:id', authenticateToken, async (req, res) => {
  try {
    const product = await prisma.product.update({
      where: { 
        id: req.params.id,
        sellerId: req.user.userId 
      },
      data: req.body,
    });
    res.json(product);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.delete('/api/products/:id', authenticateToken, async (req, res) => {
  try {
    await prisma.product.delete({
      where: { 
        id: req.params.id,
        sellerId: req.user.userId 
      },
    });
    res.json({ message: 'Product deleted successfully' });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Message Routes
app.get('/api/messages/:customerId', authenticateToken, async (req, res) => {
  try {
    const messages = await prisma.message.findMany({
      where: { 
        customerId: req.params.customerId,
        sellerId: req.user.userId 
      },
      orderBy: { createdAt: 'asc' }
    });
    res.json(messages);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/messages', authenticateToken, async (req, res) => {
  try {
    const message = await prisma.message.create({
      data: {
        ...req.body,
        sellerId: req.user.userId,
      },
      include: {
        customer: true
      }
    });
    
    // Emit to real-time listeners
    io.to(`user_${req.user.userId}`).emit('new_message', message);
    
    res.json(message);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Dashboard Stats
app.get('/api/dashboard/stats', authenticateToken, async (req, res) => {
  try {
    const [customers, products, messages, orders] = await Promise.all([
      prisma.customer.count({ where: { sellerId: req.user.userId } }),
      prisma.product.count({ where: { sellerId: req.user.userId } }),
      prisma.message.count({ where: { sellerId: req.user.userId } }),
      prisma.order.count({ 
        where: { customer: { sellerId: req.user.userId } } 
      }),
    ]);

    const lowStockProducts = await prisma.product.count({
      where: { 
        sellerId: req.user.userId,
        stock: { lte: 5 }
      }
    });

    res.json({
      customers,
      products,
      messages,
      orders,
      lowStockProducts
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// WebSocket connection handling
io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  socket.on('join_user_room', (userId) => {
    socket.join(`user_${userId}`);
    console.log(`User ${userId} joined their room`);
  });

  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

// Error handling middleware
app.use((error, req, res, next) => {
  console.error(error);
  res.status(500).json({ error: 'Something went wrong!' });
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

// .env template
/*
DATABASE_URL="postgresql://username:password@localhost:5432/social_crm"
JWT_SECRET="your-super-secret-jwt-key"
FRONTEND_URL="http://localhost:3000"
PORT=5000
*/