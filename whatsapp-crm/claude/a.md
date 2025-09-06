// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String   @id @default(cuid())
  email           String   @unique
  password        String
  businessName    String
  firstName       String
  lastName        String
  phone           String?
  whatsappNumber  String?
  businessType    String?
  profileImage    String?
  isActive        Boolean  @default(true)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  // Relations
  customers       Customer[]
  products        Product[]
  conversations   Conversation[]
  messages        Message[]
  orders          Order[]
  interactions    Interaction[]
  categories      Category[]
  tags            Tag[]
  
  @@map("users")
}

model Customer {
  id                String   @id @default(cuid())
  whatsappNumber    String   @unique
  firstName         String?
  lastName          String?
  email             String?
  businessName      String?
  address           String?
  city              String?
  state             String?
  country           String?
  profileImage      String?
  notes             String?
  leadScore         Int      @default(0)
  customerStatus    CustomerStatus @default(ACTIVE)
  lastContactedAt   DateTime?
  totalSpent        Decimal  @default(0) @db.Decimal(10,2)
  totalOrders       Int      @default(0)
  isBlocked         Boolean  @default(false)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  
  userId            String
  user              User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Relations
  conversations     Conversation[]
  messages          Message[]
  orders            Order[]
  interactions      Interaction[]
  customerTags      CustomerTag[]
  
  @@map("customers")
}

model Category {
  id          String    @id @default(cuid())
  name        String
  description String?
  color       String?   // Hex color for UI
  isActive    Boolean   @default(true)
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  
  userId      String
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Relations
  products    Product[]
  
  @@unique([userId, name])
  @@map("categories")
}

model Product {
  id              String   @id @default(cuid())
  name            String
  description     String?
  sku             String?
  price           Decimal  @db.Decimal(10,2)
  costPrice       Decimal? @db.Decimal(10,2)
  stockQuantity   Int      @default(0)
  minStockLevel   Int      @default(0)
  maxStockLevel   Int?
  unit            String   @default("pcs") // pcs, kg, liter, etc.
  images          String[] // Array of image URLs
  isActive        Boolean  @default(true)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  userId          String
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  categoryId      String?
  category        Category? @relation(fields: [categoryId], references: [id], onDelete: SetNull)
  
  // Relations
  orderItems      OrderItem[]
  stockMovements  StockMovement[]
  
  @@unique([userId, sku])
  @@map("products")
}

model StockMovement {
  id            String            @id @default(cuid())
  quantity      Int
  movementType  StockMovementType
  reason        String?
  notes         String?
  createdAt     DateTime          @default(now())
  
  productId     String
  product       Product           @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@map("stock_movements")
}

model Conversation {
  id              String   @id @default(cuid())
  whatsappChatId  String   @unique
  title           String?
  isArchived      Boolean  @default(false)
  isPinned        Boolean  @default(false)
  lastMessageAt   DateTime @default(now())
  unreadCount     Int      @default(0)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  userId          String
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  customerId      String
  customer        Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)
  
  // Relations
  messages        Message[]
  
  @@map("conversations")
}

model Message {
  id              String      @id @default(cuid())
  whatsappId      String?     @unique
  content         String
  messageType     MessageType @default(TEXT)
  mediaUrl        String?
  mediaType       String?     // image, video, audio, document
  fileName        String?
  isFromCustomer  Boolean
  isRead          Boolean     @default(false)
  deliveryStatus  DeliveryStatus @default(SENT)
  timestamp       DateTime
  createdAt       DateTime    @default(now())
  
  userId          String
  user            User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  customerId      String
  customer        Customer    @relation(fields: [customerId], references: [id], onDelete: Cascade)
  
  conversationId  String
  conversation    Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  
  @@map("messages")
}

model Order {
  id              String      @id @default(cuid())
  orderNumber     String      @unique
  status          OrderStatus @default(PENDING)
  totalAmount     Decimal     @db.Decimal(10,2)
  discountAmount  Decimal     @default(0) @db.Decimal(10,2)
  taxAmount       Decimal     @default(0) @db.Decimal(10,2)
  notes           String?
  deliveryAddress String?
  deliveryDate    DateTime?
  paymentMethod   String?
  paymentStatus   PaymentStatus @default(PENDING)
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
  
  userId          String
  user            User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  customerId      String
  customer        Customer    @relation(fields: [customerId], references: [id], onDelete: Cascade)
  
  // Relations
  orderItems      OrderItem[]
  
  @@map("orders")
}

model OrderItem {
  id              String  @id @default(cuid())
  quantity        Int
  unitPrice       Decimal @db.Decimal(10,2)
  totalPrice      Decimal @db.Decimal(10,2)
  
  orderId         String
  order           Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  
  productId       String
  product         Product @relation(fields: [productId], references: [id], onDelete: Cascade)
  
  @@map("order_items")
}

model Interaction {
  id            String          @id @default(cuid())
  type          InteractionType
  title         String
  description   String?
  scheduledAt   DateTime?
  completedAt   DateTime?
  isCompleted   Boolean         @default(false)
  priority      Priority        @default(MEDIUM)
  createdAt     DateTime        @default(now())
  updatedAt     DateTime        @updatedAt
  
  userId        String
  user          User            @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  customerId    String
  customer      Customer        @relation(fields: [customerId], references: [id], onDelete: Cascade)
  
  @@map("interactions")
}

model Tag {
  id           String        @id @default(cuid())
  name         String
  color        String        @default("#3B82F6") // Hex color
  description  String?
  createdAt    DateTime      @default(now())
  
  userId       String
  user         User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Relations
  customerTags CustomerTag[]
  
  @@unique([userId, name])
  @@map("tags")
}

model CustomerTag {
  id         String   @id @default(cuid())
  createdAt  DateTime @default(now())
  
  customerId String
  customer   Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)
  
  tagId      String
  tag        Tag      @relation(fields: [tagId], references: [id], onDelete: Cascade)
  
  @@unique([customerId, tagId])
  @@map("customer_tags")
}

// Enums
enum CustomerStatus {
  ACTIVE
  INACTIVE
  BLOCKED
  POTENTIAL
}

enum MessageType {
  TEXT
  IMAGE
  VIDEO
  AUDIO
  DOCUMENT
  LOCATION
  CONTACT
  TEMPLATE
}

enum DeliveryStatus {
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
  REFUNDED
}

enum PaymentStatus {
  PENDING
  PAID
  FAILED
  REFUNDED
  PARTIAL
}

enum StockMovementType {
  IN
  OUT
  ADJUSTMENT
}

enum InteractionType {
  CALL
  MEETING
  EMAIL
  FOLLOW_UP
  QUOTE_SENT
  ORDER_FOLLOW_UP
  SUPPORT
  OTHER
}

enum Priority {
  LOW
  MEDIUM
  HIGH
  URGENT
}


const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const { PrismaClient } = require('@prisma/client');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const multer = require('multer');
const path = require('path');
require('dotenv').config();

const app = express();
const prisma = new PrismaClient();
const PORT = process.env.PORT || 3001;

// Middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true
}));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use(limiter);

// File upload configuration
const storage = multer.diskStorage({
  destination: 'uploads/',
  filename: (req, file, cb) => {
    cb(null, `${Date.now()}-${file.originalname}`);
  }
});
const upload = multer({ 
  storage,
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB limit
  fileFilter: (req, file, cb) => {
    const allowedTypes = /jpeg|jpg|png|gif|pdf|doc|docx/;
    const extname = allowedTypes.test(path.extname(file.originalname).toLowerCase());
    const mimetype = allowedTypes.test(file.mimetype);
    
    if (mimetype && extname) {
      return cb(null, true);
    } else {
      cb(new Error('Invalid file type'));
    }
  }
});

// Auth middleware
const authenticateToken = async (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.sendStatus(401);
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    const user = await prisma.user.findUnique({
      where: { id: decoded.userId },
      select: { id: true, email: true, businessName: true, firstName: true, lastName: true }
    });
    
    if (!user) {
      return res.sendStatus(401);
    }
    
    req.user = user;
    next();
  } catch (error) {
    return res.sendStatus(403);
  }
};

// ============= AUTH ROUTES =============
app.post('/api/auth/register', async (req, res) => {
  try {
    const { email, password, businessName, firstName, lastName, phone } = req.body;
    
    // Check if user already exists
    const existingUser = await prisma.user.findUnique({ where: { email } });
    if (existingUser) {
      return res.status(400).json({ error: 'User already exists' });
    }
    
    // Hash password
    const hashedPassword = await bcrypt.hash(password, 12);
    
    // Create user
    const user = await prisma.user.create({
      data: {
        email,
        password: hashedPassword,
        businessName,
        firstName,
        lastName,
        phone
      },
      select: { id: true, email: true, businessName: true, firstName: true, lastName: true }
    });
    
    // Generate JWT token
    const token = jwt.sign(
      { userId: user.id }, 
      process.env.JWT_SECRET, 
      { expiresIn: '7d' }
    );
    
    res.json({ user, token });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    // Find user
    const user = await prisma.user.findUnique({ where: { email } });
    if (!user) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    
    // Check password
    const validPassword = await bcrypt.compare(password, user.password);
    if (!validPassword) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    
    // Generate token
    const token = jwt.sign(
      { userId: user.id }, 
      process.env.JWT_SECRET, 
      { expiresIn: '7d' }
    );
    
    const userResponse = {
      id: user.id,
      email: user.email,
      businessName: user.businessName,
      firstName: user.firstName,
      lastName: user.lastName
    };
    
    res.json({ user: userResponse, token });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ============= CUSTOMER ROUTES =============
app.get('/api/customers', authenticateToken, async (req, res) => {
  try {
    const { page = 1, limit = 20, search, status } = req.query;
    const skip = (page - 1) * limit;
    
    const where = {
      userId: req.user.id,
      ...(search && {
        OR: [
          { firstName: { contains: search, mode: 'insensitive' } },
          { lastName: { contains: search, mode: 'insensitive' } },
          { whatsappNumber: { contains: search } },
          { email: { contains: search, mode: 'insensitive' } }
        ]
      }),
      ...(status && { customerStatus: status })
    };
    
    const customers = await prisma.customer.findMany({
      where,
      skip: parseInt(skip),
      take: parseInt(limit),
      include: {
        _count: {
          select: { orders: true, messages: true, interactions: true }
        },
        customerTags: {
          include: { tag: true }
        }
      },
      orderBy: { lastContactedAt: 'desc' }
    });
    
    const total = await prisma.customer.count({ where });
    
    res.json({ customers, total, pages: Math.ceil(total / limit) });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/customers', authenticateToken, async (req, res) => {
  try {
    const customer = await prisma.customer.create({
      data: {
        ...req.body,
        userId: req.user.id
      },
      include: {
        customerTags: { include: { tag: true } }
      }
    });
    
    res.json(customer);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.put('/api/customers/:id', authenticateToken, async (req, res) => {
  try {
    const { id } = req.params;
    const customer = await prisma.customer.update({
      where: { id, userId: req.user.id },
      data: req.body,
      include: {
        customerTags: { include: { tag: true } }
      }
    });
    
    res.json(customer);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.delete('/api/customers/:id', authenticateToken, async (req, res) => {
  try {
    const { id } = req.params;
    await prisma.customer.delete({
      where: { id, userId: req.user.id }
    });
    
    res.json({ message: 'Customer deleted successfully' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ============= PRODUCT ROUTES =============
app.get('/api/products', authenticateToken, async (req, res) => {
  try {
    const { page = 1, limit = 20, search, categoryId, lowStock } = req.query;
    const skip = (page - 1) * limit;
    
    const where = {
      userId: req.user.id,
      ...(search && {
        OR: [
          { name: { contains: search, mode: 'insensitive' } },
          { sku: { contains: search, mode: 'insensitive' } }
        ]
      }),
      ...(categoryId && { categoryId }),
      ...(lowStock === 'true' && {
        stockQuantity: { lte: prisma.raw('min_stock_level') }
      })
    };
    
    const products = await prisma.product.findMany({
      where,
      skip: parseInt(skip),
      take: parseInt(limit),
      include: {
        category: true,
        _count: { select: { orderItems: true } }
      },
      orderBy: { createdAt: 'desc' }
    });
    
    const total = await prisma.product.count({ where });
    
    res.json({ products, total, pages: Math.ceil(total / limit) });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/products', authenticateToken, async (req, res) => {
  try {
    const product = await prisma.product.create({
      data: {
        ...req.body,
        userId: req.user.id
      },
      include: { category: true }
    });
    
    res.json(product);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.put('/api/products/:id', authenticateToken, async (req, res) => {
  try {
    const { id } = req.params;
    const product = await prisma.product.update({
      where: { id, userId: req.user.id },
      data: req.body,
      include: { category: true }
    });
    
    res.json(product);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.delete('/api/products/:id', authenticateToken, async (req, res) => {
  try {
    const { id } = req.params;
    await prisma.product.delete({
      where: { id, userId: req.user.id }
    });
    
    res.json({ message: 'Product deleted successfully' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ============= CONVERSATION & MESSAGE ROUTES =============
app.get('/api/conversations', authenticateToken, async (req, res) => {
  try {
    const conversations = await prisma.conversation.findMany({
      where: { userId: req.user.id },
      include: {
        customer: {
          select: {
            id: true,
            firstName: true,
            lastName: true,
            whatsappNumber: true,
            profileImage: true
          }
        },
        messages: {
          take: 1,
          orderBy: { timestamp: 'desc' }
        },
        _count: { select: { messages: true } }
      },
      orderBy: { lastMessageAt: 'desc' }
    });
    
    res.json(conversations);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/conversations/:id/messages', authenticateToken, async (req, res) => {
  try {
    const { id } = req.params;
    const { page = 1, limit = 50 } = req.query;
    const skip = (page - 1) * limit;
    
    const messages = await prisma.message.findMany({
      where: {
        conversationId: id,
        userId: req.user.id
      },
      skip: parseInt(skip),
      take: parseInt(limit),
      orderBy: { timestamp: 'desc' }
    });
    
    res.json(messages.reverse());
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/messages', authenticateToken, async (req, res) => {
  try {
    const { conversationId, content, messageType = 'TEXT' } = req.body;
    
    const message = await prisma.message.create({
      data: {
        conversationId,
        content,
        messageType,
        isFromCustomer: false,
        timestamp: new Date(),
        userId: req.user.id,
        customerId: req.body.customerId
      }
    });
    
    // Update conversation last message time
    await prisma.conversation.update({
      where: { id: conversationId },
      data: { lastMessageAt: new Date() }
    });
    
    res.json(message);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ============= ORDER ROUTES =============
app.get('/api/orders', authenticateToken, async (req, res) => {
  try {
    const { page = 1, limit = 20, status, customerId } = req.query;
    const skip = (page - 1) * limit;
    
    const where = {
      userId: req.user.id,
      ...(status && { status }),
      ...(customerId && { customerId })
    };
    
    const orders = await prisma.order.findMany({
      where,
      skip: parseInt(skip),
      take: parseInt(limit),
      include: {
        customer: {
          select: { id: true, firstName: true, lastName: true, whatsappNumber: true }
        },
        orderItems: {
          include: { product: true }
        }
      },
      orderBy: { createdAt: 'desc' }
    });
    
    const total = await prisma.order.count({ where });
    
    res.json({ orders, total, pages: Math.ceil(total / limit) });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/orders', authenticateToken, async (req, res) => {
  try {
    const { customerId, orderItems, totalAmount, discountAmount = 0, notes } = req.body;
    
    const order = await prisma.order.create({
      data: {
        orderNumber: `ORD-${Date.now()}`,
        customerId,
        userId: req.user.id,
        totalAmount,
        discountAmount,
        notes,
        orderItems: {
          create: orderItems.map(item => ({
            productId: item.productId,
            quantity: item.quantity,
            unitPrice: item.unitPrice,
            totalPrice: item.quantity * item.unitPrice
          }))
        }
      },
      include: {
        customer: true,
        orderItems: { include: { product: true } }
      }
    });
    
    // Update stock quantities
    for (const item of orderItems) {
      await prisma.product.update({
        where: { id: item.productId },
        data: {
          stockQuantity: { decrement: item.quantity }
        }
      });
      
      // Create stock movement record
      await prisma.stockMovement.create({
        data: {
          productId: item.productId,
          quantity: -item.quantity,
          movementType: 'OUT',
          reason: `Order ${order.orderNumber}`
        }
      });
    }
    
    res.json(order);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ============= ANALYTICS ROUTES =============
app.get('/api/analytics/dashboard', authenticateToken, async (req, res) => {
  try {
    const userId = req.user.id;
    const now = new Date();
    const lastMonth = new Date(now.getFullYear(), now.getMonth() - 1, now.getDate());
    
    // Get counts
    const totalCustomers = await prisma.customer.count({ where: { userId } });
    const totalProducts = await prisma.product.count({ where: { userId } });
    const totalOrders = await prisma.order.count({ where: { userId } });
    
    // Get revenue
    const totalRevenue = await prisma.order.aggregate({
      where: { userId, status: 'DELIVERED' },
      _sum: { totalAmount: true }
    });
    
    // Get recent orders
    const recentOrders = await prisma.order.findMany({
      where: { userId, createdAt: { gte: lastMonth } },
      orderBy: { createdAt: 'desc' },
      take: 5,
      include: {
        customer: { select: { firstName: true, lastName: true } }
      }
    });
    
    // Low stock products
    const lowStockProducts = await prisma.product.findMany({
      where: {
        userId,
        stockQuantity: { lte: prisma.raw('min_stock_level') }
      },
      take: 10
    });
    
    // Monthly sales data for chart
    const monthlySales = await prisma.order.groupBy({
      by: ['createdAt'],
      where: {
        userId,
        createdAt: { gte: lastMonth }
      },
      _sum: { totalAmount: true },
      _count: { id: true }
    });
    
    res.json({
      totalCustomers,
      totalProducts,
      totalOrders,
      totalRevenue: totalRevenue._sum.totalAmount || 0,
      recentOrders,
      lowStockProducts,
      monthlySales
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// File upload endpoint
app.post('/api/upload', authenticateToken, upload.single('file'), (req, res) => {
  try {
    if (!req.file) {
      return res.status(400).json({ error: 'No file uploaded' });
    }
    
    const fileUrl = `/uploads/${req.file.filename}`;
    res.json({ url: fileUrl });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Serve uploaded files
app.use('/uploads', express.static('uploads'));

// WhatsApp webhook endpoint (placeholder)
app.post('/api/webhooks/whatsapp', (req, res) => {
  try {
    // Handle incoming WhatsApp messages here
    console.log('WhatsApp webhook:', req.body);
    res.sendStatus(200);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Error handling middleware
app.use((error, req, res, next) => {
  console.error(error);
  res.status(500).json({ error: 'Internal server error' });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});


import React, { useState, useEffect } from 'react';
import { 
  MessageCircle, 
  Users, 
  Package, 
  TrendingUp, 
  Search,
  Bell,
  Settings,
  Plus,
  Filter,
  Download,
  Send,
  Phone,
  Mail,
  Tag,
  Calendar,
  AlertTriangle,
  DollarSign,
  ShoppingCart,
  Clock,
  CheckCircle,
  XCircle,
  Eye,
  Edit,
  Trash2,
  MoreHorizontal,
  Menu,
  X,
  Archive,
  Star,
  Image,
  Paperclip,
  User
} from 'lucide-react';

const WhatsAppCRM = () => {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [sidebarOpen, setSidebarOpen] = useState(true);
  const [selectedCustomer, setSelectedCustomer] = useState(null);
  const [selectedConversation, setSelectedConversation] = useState(null);
  const [newMessage, setNewMessage] = useState('');
  
  // Mock data
  const [dashboardData, setDashboardData] = useState({
    totalCustomers: 234,
    totalProducts: 156,
    totalOrders: 89,
    totalRevenue: 45670.50,
    recentOrders: [
      { id: 1, customerName: 'John Doe', amount: 250.00, status: 'PENDING', date: '2024-01-15' },
      { id: 2, customerName: 'Jane Smith', amount: 180.50, status: 'DELIVERED', date: '2024-01-14' },
      { id: 3, customerName: 'Mike Johnson', amount: 320.75, status: 'PROCESSING', date: '2024-01-13' }
    ],
    lowStockProducts: [
      { id: 1, name: 'Product A', stock: 5, minStock: 10 },
      { id: 2, name: 'Product B', stock: 2, minStock: 5 },
      { id: 3, name: 'Product C', stock: 8, minStock: 15 }
    ]
  });

  const [customers, setCustomers] = useState([
    {
      id: 1,
      firstName: 'John',
      lastName: 'Doe',
      whatsappNumber: '+1234567890',
      email: 'john@example.com',
      totalSpent: 1250.00,
      totalOrders: 5,
      lastContactedAt: '2024-01-15T10:30:00Z',
      customerStatus: 'ACTIVE',
      tags: [{ name: 'VIP', color: '#10B981' }, { name: 'Regular', color: '#3B82F6' }]
    },
    {
      id: 2,
      firstName: 'Jane',
      lastName: 'Smith',
      whatsappNumber: '+1234567891',
      email: 'jane@example.com',
      totalSpent: 850.00,
      totalOrders: 3,
      lastContactedAt: '2024-01-14T15:20:00Z',
      customerStatus: 'ACTIVE',
      tags: [{ name: 'New Customer', color: '#F59E0B' }]
    }
  ]);

  const [products, setProducts] = useState([
    {
      id: 1,
      name: 'Premium Widget',
      sku: 'PW001',
      price: 99.99,
      stockQuantity: 25,
      minStockLevel: 10,
      category: { name: 'Electronics', color: '#3B82F6' },
      images: ['/api/placeholder/150/150']
    },
    {
      id: 2,
      name: 'Standard Widget',
      sku: 'SW002',
      price: 59.99,
      stockQuantity: 8,
      minStockLevel: 15,
      category: { name: 'Electronics', color: '#3B82F6' },
      images: ['/api/placeholder/150/150']
    }
  ]);

  const [conversations, setConversations] = useState([
    {
      id: 1,
      customer: { firstName: 'John', lastName: 'Doe', whatsappNumber: '+1234567890' },
      lastMessageAt: '2024-01-15T10:30:00Z',
      unreadCount: 2,
      messages: [
        {
          id: 1,
          content: 'Hi! I\'m interested in your products',
          isFromCustomer: true,
          timestamp: '2024-01-15T10:30:00Z',
          isRead: true
        },
        {
          id: 2,
          content: 'Hello! Thank you for your interest. What product are you looking for?',
          isFromCustomer: false,
          timestamp: '2024-01-15T10:31:00Z',
          isRead: true
        }
      ]
    }
  ]);

  const [orders, setOrders] = useState([
    {
      id: 1,
      orderNumber: 'ORD-2024001',
      customer: { firstName: 'John', lastName: 'Doe' },
      totalAmount: 299.97,
      status: 'PENDING',
      createdAt: '2024-01-15T08:00:00Z',
      orderItems: [
        { product: { name: 'Premium Widget' }, quantity: 2, unitPrice: 99.99 },
        { product: { name: 'Standard Widget' }, quantity: 1, unitPrice: 59.99 }
      ]
    }
  ]);

  const getStatusColor = (status) => {
    const colors = {
      PENDING: 'bg-yellow-100 text-yellow-800',
      CONFIRMED: 'bg-blue-100 text-blue-800',
      PROCESSING: 'bg-purple-100 text-purple-800',
      SHIPPED: 'bg-indigo-100 text-indigo-800',
      DELIVERED: 'bg-green-100 text-green-800',
      CANCELLED: 'bg-red-100 text-red-800',
      ACTIVE: 'bg-green-100 text-green-800',
      INACTIVE: 'bg-gray-100 text-gray-800'
    };
    return colors[status] || 'bg-gray-100 text-gray-800';
  };

  const formatCurrency = (amount) => {
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: 'USD'
    }).format(amount);
  };

  const formatDate = (dateString) => {
    return new Date(dateString).toLocaleDateString('en-US', {
      month: 'short',
      day: 'numeric',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit'
    });
  };

  const handleSendMessage = () => {
    if (newMessage.trim() && selectedConversation) {
      const newMsg = {
        id: Date.now(),
        content: newMessage,
        isFromCustomer: false,
        timestamp: new Date().toISOString(),
        isRead: true
      };
      
      setConversations(prev => prev.map(conv => 
        conv.id === selectedConversation.id 
          ? { ...conv, messages: [...conv.messages, newMsg] }
          : conv
      ));
      
      setNewMessage('');
    }
  };

  // Sidebar Navigation
  const SidebarNav = () => (
    <div className={`bg-white shadow-lg transition-all duration-300 ${sidebarOpen ? 'w-64' : 'w-16'} min-h-screen`}>
      <div className="p-4 border-b">
        <div className="flex items-center justify-between">
          <h1 className={`font-bold text-xl text-gray-800 ${!sidebarOpen && 'hidden'}`}>
            WhatsApp CRM
          </h1>
          <button
            onClick={() => setSidebarOpen(!sidebarOpen)}
            className="p-1 hover:bg-gray-100 rounded"
          >
            <Menu size={20} />
          </button>
        </div>
      </div>
      
      <nav className="mt-6">
        {[
          { id: 'dashboard', icon: TrendingUp, label: 'Dashboard' },
          { id: 'conversations', icon: MessageCircle, label: 'Conversations' },
          { id: 'customers', icon: Users, label: 'Customers' },
          { id: 'products', icon: Package, label: 'Products' },
          { id: 'orders', icon: ShoppingCart, label: 'Orders' },
          { id: 'settings', icon: Settings, label: 'Settings' }
        ].map(item => (
          <button
            key={item.id}
            onClick={() => setActiveTab(item.id)}
            className={`w-full flex items-center px-4 py-3 text-left hover:bg-gray-50 transition-colors ${
              activeTab === item.id ? 'bg-blue-50 text-blue-600 border-r-2 border-blue-600' : 'text-gray-700'
            }`}
          >
            <item.icon size={20} />
            {sidebarOpen && <span className="ml-3">{item.label}</span>}
          </button>
        ))}
      </nav>
    </div>
  );

  // Dashboard Content
  const DashboardContent = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-800">Dashboard</h2>
        <div className="flex gap-2">
          <button className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 flex items-center gap-2">
            <Download size={16} />
            Export Report
          </button>
        </div>
      </div>

      {/* Stats Cards */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div className="bg-white p-6 rounded-lg shadow-sm border">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-sm text-gray-600">Total Customers</p>
              <p className="text-2xl font-bold text-gray-800">{dashboardData.totalCustomers}</p>
            </div>
            <Users className="text-blue-600" size={32} />
          </div>
        </div>
        
        <div className="bg-white p-6 rounded-lg shadow-sm border">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-sm text-gray-600">Total Products</p>
              <p className="text-2xl font-bold text-gray-800">{dashboardData.totalProducts}</p>
            </div>
            <Package className="text-green-600" size={32} />
          </div>
        </div>
        
        <div className="bg-white p-6 rounded-lg shadow-sm border">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-sm text-gray-600">Total Orders</p>
              <p className="text-2xl font-bold text-gray-800">{dashboardData.totalOrders}</p>
            </div>
            <ShoppingCart className="text-purple-600" size={32} />
          </div>
        </div>
        
        <div className="bg-white p-6 rounded-lg shadow-sm border">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-sm text-gray-600">Total Revenue</p>
              <p className="text-2xl font-bold text-gray-800">{formatCurrency(dashboardData.totalRevenue)}</p>
            </div>
            <DollarSign className="text-yellow-600" size={32} />
          </div>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Recent Orders */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800">Recent Orders</h3>
          </div>
          <div className="divide-y">
            {dashboardData.recentOrders.map(order => (
              <div key={order.id} className="p-4 hover:bg-gray-50">
                <div className="flex justify-between items-center">
                  <div>
                    <p className="font-medium text-gray-800">{order.customerName}</p>
                    <p className="text-sm text-gray-600">{formatDate(order.date)}</p>
                  </div>
                  <div className="text-right">
                    <p className="font-medium text-gray-800">{formatCurrency(order.amount)}</p>
                    <span className={`text-xs px-2 py-1 rounded-full ${getStatusColor(order.status)}`}>
                      {order.status}
                    </span>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* Low Stock Alert */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800 flex items-center gap-2">
              <AlertTriangle className="text-orange-500" size={20} />
              Low Stock Alert
            </h3>
          </div>
          <div className="divide-y">
            {dashboardData.lowStockProducts.map(product => (
              <div key={product.id} className="p-4 hover:bg-gray-50">
                <div className="flex justify-between items-center">
                  <div>
                    <p className="font-medium text-gray-800">{product.name}</p>
                    <p className="text-sm text-gray-600">Min: {product.minStock} units</p>
                  </div>
                  <div className="text-right">
                    <p className="text-lg font-bold text-orange-600">{product.stock}</p>
                    <p className="text-xs text-gray-500">remaining</p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );

  // Conversations Content
  const ConversationsContent = () => (
    <div className="flex h-full">
      {/* Conversations List */}
      <div className="w-1/3 bg-white border-r">
        <div className="p-4 border-b">
          <div className="flex justify-between items-center mb-4">
            <h2 className="text-xl font-bold text-gray-800">Conversations</h2>
            <button className="p-2 hover:bg-gray-100 rounded">
              <Plus size={20} />
            </button>
          </div>
          <div className="relative">
            <Search className="absolute left-3 top-3 text-gray-400" size={16} />
            <input
              type="text"
              placeholder="Search conversations..."
              className="w-full pl-10 pr-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
          </div>
        </div>
        <div className="divide-y max-h-96 overflow-y-auto">
          {conversations.map(conv => (
            <div
              key={conv.id}
              onClick={() => setSelectedConversation(conv)}
              className={`p-4 hover:bg-gray-50 cursor-pointer ${
                selectedConversation?.id === conv.id ? 'bg-blue-50 border-r-2 border-blue-600' : ''
              }`}
            >
              <div className="flex justify-between items-start">
                <div className="flex-1">
                  <div className="flex items-center gap-2">
                    <div className="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center">
                      <User size={16} />
                    </div>
                    <div>
                      <p className="font-medium text-gray-800">
                        {conv.customer.firstName} {conv.customer.lastName}
                      </p>
                      <p className="text-sm text-gray-600">{conv.customer.whatsappNumber}</p>
                    </div>
                  </div>
                  <p className="text-sm text-gray-600 mt-2 truncate">
                    {conv.messages[conv.messages.length - 1]?.content}
                  </p>
                  <p className="text-xs text-gray-500 mt-1">
                    {formatDate(conv.lastMessageAt)}
                  </p>
                </div>
                {conv.unreadCount > 0 && (
                  <span className="bg-blue-600 text-white text-xs rounded-full px-2 py-1">
                    {conv.unreadCount}
                  </span>
                )}
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Chat Area */}
      <div className="flex-1 flex flex-col">
        {selectedConversation ? (
          <>
            {/* Chat Header */}
            <div className="p-4 bg-white border-b flex justify-between items-center">
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 bg-gray-300 rounded-full flex items-center justify-center">
                  <User size={20} />
                </div>
                <div>
                  <h3 className="font-medium text-gray-800">
                    {selectedConversation.customer.firstName} {selectedConversation.customer.lastName}
                  </h3>
                  <p className="text-sm text-gray-600">{selectedConversation.customer.whatsappNumber}</p>
                </div>
              </div>
              <div className="flex gap-2">
                <button className="p-2 hover:bg-gray-100 rounded">
                  <Phone size={16} />
                </button>
                <button className="p-2 hover:bg-gray-100 rounded">
                  <Archive size={16} />
                </button>
                <button className="p-2 hover:bg-gray-100 rounded">
                  <MoreHorizontal size={16} />
                </button>
              </div>
            </div>

            {/* Messages */}
            <div className="flex-1 p-4 bg-gray-50 overflow-y-auto">
              <div className="space-y-4">
                {selectedConversation.messages.map(message => (
                  <div
                    key={message.id}
                    className={`flex ${message.isFromCustomer ? 'justify-start' : 'justify-end'}`}
                  >
                    <div
                      className={`max-w-xs lg:max-w-md px-4 py-2 rounded-lg ${
                        message.isFromCustomer
                          ? 'bg-white text-gray-800'
                          : 'bg-blue-600 text-white'
                      }`}
                    >
                      <p>{message.content}</p>
                      <p className={`text-xs mt-1 ${
                        message.isFromCustomer ? 'text-gray-500' : 'text-blue-100'
                      }`}>
                        {formatDate(message.timestamp)}
                      </p>
                    </div>
                  </div>
                ))}
              </div>
            </div>

            {/* Message Input */}
            <div className="p-4 bg-white border-t">
              <div className="flex gap-2">
                <button className="p-2 hover:bg-gray-100 rounded">
                  <Paperclip size={16} />
                </button>
                <button className="p-2 hover:bg-gray-100 rounded">
                  <Image size={16} />
                </button>
                <input
                  type="text"
                  value={newMessage}
                  onChange={(e) => setNewMessage(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && handleSendMessage()}
                  placeholder="Type a message..."
                  className="flex-1 px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
                <button
                  onClick={handleSendMessage}
                  className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
                >
                  <Send size={16} />
                </button>
              </div>
            </div>
          </>
        ) : (
          <div className="flex-1 flex items-center justify-center bg-gray-50">
            <div className="text-center">
              <MessageCircle size={64} className="text-gray-400 mx-auto mb-4" />
              <p className="text-gray-600">Select a conversation to start chatting</p>
            </div>
          </div>
        )}
      </div>
    </div>
  );

  // Customers Content
  const CustomersContent = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-800">Customers</h2>
        <div className="flex gap-2">
          <button className="px-4 py-2 border border-gray-300 rounded-lg hover:bg-gray-50 flex items-center gap-2">
            <Filter size={16} />
            Filter
          </button>
          <button className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 flex items-center gap-2">
            <Plus size={16} />
            Add Customer
          </button>
        </div>
      </div>

      <div className="bg-white rounded-lg shadow-sm border">
        <div className="p-4 border-b">
          <div className="relative">
            <Search className="absolute left-3 top-3 text-gray-400" size={16} />
            <input
              type="text"
              placeholder="Search customers..."
              className="w-full pl-10 pr-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
          </div>
        </div>
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead className="bg-gray-50">
              <tr>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Customer
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Contact
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Total Spent
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Orders
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Status
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Last Contact
                </th>
                <th className="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Actions
                </th>
              </tr>
            </thead>
            <tbody className="bg-white divide-y divide-gray-200">
              {customers.map(customer => (
                <tr key={customer.id} className="hover:bg-gray-50">
                  <td className="px-6 py-4 whitespace-nowrap">
                    <div className="flex items-center">
                      <div className="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center mr-3">
                        <User size={16} />
                      </div>
                      <div>
                        <p className="font-medium text-gray-800">
                          {customer.firstName} {customer.lastName}
                        </p>
                        <div className="flex gap-1 mt-1">
                          {customer.tags.map((tag, index) => (
                            <span
                              key={index}
                              className="text-xs px-2 py-1 rounded-full"
                              style={{ backgroundColor: tag.color + '20', color: tag.color }}
                            >
                              {tag.name}
                            </span>
                          ))}
                        </div>
                      </div>
                    </div>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap">
                    <p className="text-sm text-gray-800">{customer.whatsappNumber}</p>
                    <p className="text-sm text-gray-600">{customer.email}</p>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-800">
                    {formatCurrency(customer.totalSpent)}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-800">
                    {customer.totalOrders}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap">
                    <span className={`text-xs px-2 py-1 rounded-full ${getStatusColor(customer.customerStatus)}`}>
                      {customer.customerStatus}
                    </span>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-600">
                    {formatDate(customer.lastContactedAt)}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                    <div className="flex justify-end gap-2">
                      <button className="text-blue-600 hover:text-blue-800">
                        <Eye size={16} />
                      </button>
                      <button className="text-green-600 hover:text-green-800">
                        <MessageCircle size={16} />
                      </button>
                      <button className="text-gray-600 hover:text-gray-800">
                        <Edit size={16} />
                      </button>
                      <button className="text-red-600 hover:text-red-800">
                        <Trash2 size={16} />
                      </button>
                    </div>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );

  // Products Content
  const ProductsContent = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-800">Products</h2>
        <div className="flex gap-2">
          <button className="px-4 py-2 border border-gray-300 rounded-lg hover:bg-gray-50 flex items-center gap-2">
            <Filter size={16} />
            Filter
          </button>
          <button className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 flex items-center gap-2">
            <Plus size={16} />
            Add Product
          </button>
        </div>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {products.map(product => (
          <div key={product.id} className="bg-white rounded-lg shadow-sm border hover:shadow-md transition-shadow">
            <div className="relative">
              <img
                src="/api/placeholder/300/200"
                alt={product.name}
                className="w-full h-48 object-cover rounded-t-lg"
              />
              {product.stockQuantity <= product.minStockLevel && (
                <div className="absolute top-2 right-2">
                  <span className="bg-red-500 text-white text-xs px-2 py-1 rounded-full">
                    Low Stock
                  </span>
                </div>
              )}
            </div>
            <div className="p-4">
              <div className="flex justify-between items-start mb-2">
                <h3 className="font-medium text-gray-800 truncate">{product.name}</h3>
                <button className="text-gray-400 hover:text-gray-600">
                  <MoreHorizontal size={16} />
                </button>
              </div>
              <p className="text-sm text-gray-600 mb-2">SKU: {product.sku}</p>
              <div className="flex justify-between items-center mb-3">
                <span className="text-lg font-bold text-gray-800">
                  {formatCurrency(product.price)}
                </span>
                <span className={`text-sm px-2 py-1 rounded-full ${
                  product.category ? 'bg-blue-100 text-blue-800' : 'bg-gray-100 text-gray-800'
                }`}>
                  {product.category?.name || 'Uncategorized'}
                </span>
              </div>
              <div className="flex justify-between items-center text-sm">
                <span className="text-gray-600">
                  Stock: <span className={product.stockQuantity <= product.minStockLevel ? 'text-red-600 font-medium' : 'text-gray-800'}>
                    {product.stockQuantity}
                  </span>
                </span>
                <div className="flex gap-1">
                  <button className="text-blue-600 hover:text-blue-800">
                    <Edit size={16} />
                  </button>
                  <button className="text-red-600 hover:text-red-800">
                    <Trash2 size={16} />
                  </button>
                </div>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );

  // Orders Content
  const OrdersContent = () => (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="text-2xl font-bold text-gray-800">Orders</h2>
        <div className="flex gap-2">
          <button className="px-4 py-2 border border-gray-300 rounded-lg hover:bg-gray-50 flex items-center gap-2">
            <Filter size={16} />
            Filter
          </button>
          <button className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 flex items-center gap-2">
            <Plus size={16} />
            Create Order
          </button>
        </div>
      </div>

      <div className="bg-white rounded-lg shadow-sm border">
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead className="bg-gray-50">
              <tr>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Order Number
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Customer
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Items
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Total
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Status
                </th>
                <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Date
                </th>
                <th className="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">
                  Actions
                </th>
              </tr>
            </thead>
            <tbody className="bg-white divide-y divide-gray-200">
              {orders.map(order => (
                <tr key={order.id} className="hover:bg-gray-50">
                  <td className="px-6 py-4 whitespace-nowrap">
                    <div className="font-medium text-gray-800">{order.orderNumber}</div>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap">
                    <div className="flex items-center">
                      <div className="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center mr-3">
                        <User size={16} />
                      </div>
                      <p className="font-medium text-gray-800">
                        {order.customer.firstName} {order.customer.lastName}
                      </p>
                    </div>
                  </td>
                  <td className="px-6 py-4">
                    <div className="text-sm text-gray-800">
                      {order.orderItems.slice(0, 2).map((item, index) => (
                        <div key={index}>
                          {item.quantity}x {item.product.name}
                        </div>
                      ))}
                      {order.orderItems.length > 2 && (
                        <div className="text-gray-500">
                          +{order.orderItems.length - 2} more items
                        </div>
                      )}
                    </div>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-800">
                    {formatCurrency(order.totalAmount)}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap">
                    <span className={`text-xs px-2 py-1 rounded-full ${getStatusColor(order.status)}`}>
                      {order.status}
                    </span>
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-600">
                    {formatDate(order.createdAt)}
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                    <div className="flex justify-end gap-2">
                      <button className="text-blue-600 hover:text-blue-800">
                        <Eye size={16} />
                      </button>
                      <button className="text-green-600 hover:text-green-800">
                        <Edit size={16} />
                      </button>
                      <button className="text-red-600 hover:text-red-800">
                        <Trash2 size={16} />
                      </button>
                    </div>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );

  // Settings Content
  const SettingsContent = () => (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold text-gray-800">Settings</h2>
      
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Business Information */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800">Business Information</h3>
          </div>
          <div className="p-6 space-y-4">
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">
                Business Name
              </label>
              <input
                type="text"
                defaultValue="My Business"
                className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">
                WhatsApp Business Number
              </label>
              <input
                type="text"
                defaultValue="+1234567890"
                className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">
                Business Email
              </label>
              <input
                type="email"
                defaultValue="business@example.com"
                className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            <button className="w-full px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">
              Save Changes
            </button>
          </div>
        </div>

        {/* WhatsApp Integration */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800">WhatsApp Integration</h3>
          </div>
          <div className="p-6 space-y-4">
            <div className="flex items-center justify-between p-4 bg-green-50 rounded-lg">
              <div>
                <p className="font-medium text-gray-800">WhatsApp Status</p>
                <p className="text-sm text-gray-600">Connected and active</p>
              </div>
              <CheckCircle className="text-green-600" size={24} />
            </div>
            
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">
                API Access Token
              </label>
              <input
                type="password"
                defaultValue="••••••••••••••••"
                className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-2">
                Webhook URL
              </label>
              <input
                type="text"
                defaultValue="https://yourapi.com/webhook"
                className="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>
            
            <button className="w-full px-4 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700">
              Test Connection
            </button>
          </div>
        </div>

        {/* Notification Settings */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800">Notifications</h3>
          </div>
          <div className="p-6 space-y-4">
            <div className="flex items-center justify-between">
              <div>
                <p className="font-medium text-gray-800">New Message Notifications</p>
                <p className="text-sm text-gray-600">Get notified of new WhatsApp messages</p>
              </div>
              <input
                type="checkbox"
                defaultChecked
                className="w-4 h-4 text-blue-600 bg-gray-100 border-gray-300 rounded focus:ring-blue-500"
              />
            </div>
            
            <div className="flex items-center justify-between">
              <div>
                <p className="font-medium text-gray-800">Low Stock Alerts</p>
                <p className="text-sm text-gray-600">Alert when products are running low</p>
              </div>
              <input
                type="checkbox"
                defaultChecked
                className="w-4 h-4 text-blue-600 bg-gray-100 border-gray-300 rounded focus:ring-blue-500"
              />
            </div>
            
            <div className="flex items-center justify-between">
              <div>
                <p className="font-medium text-gray-800">Order Updates</p>
                <p className="text-sm text-gray-600">Notifications for new and updated orders</p>
              </div>
              <input
                type="checkbox"
                defaultChecked
                className="w-4 h-4 text-blue-600 bg-gray-100 border-gray-300 rounded focus:ring-blue-500"
              />
            </div>
          </div>
        </div>

        {/* Data Management */}
        <div className="bg-white rounded-lg shadow-sm border">
          <div className="p-6 border-b">
            <h3 className="text-lg font-semibold text-gray-800">Data Management</h3>
          </div>
          <div className="p-6 space-y-4">
            <button className="w-full px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 flex items-center justify-center gap-2">
              <Download size={16} />
              Export Customer Data
            </button>
            
            <button className="w-full px-4 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 flex items-center justify-center gap-2">
              <Download size={16} />
              Export Product Data
            </button>
            
            <button className="w-full px-4 py-2 bg-purple-600 text-white rounded-lg hover:bg-purple-700 flex items-center justify-center gap-2">
              <Download size={16} />
              Export Order History
            </button>
            
            <div className="pt-4 border-t">
              <button className="w-full px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 flex items-center justify-center gap-2">
                <AlertTriangle size={16} />
                Delete All Data
              </button>
              <p className="text-xs text-gray-500 mt-2 text-center">
                This action cannot be undone
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  );

  // Main render function
  const renderContent = () => {
    switch (activeTab) {
      case 'dashboard':
        return <DashboardContent />;
      case 'conversations':
        return <ConversationsContent />;
      case 'customers':
        return <CustomersContent />;
      case 'products':
        return <ProductsContent />;
      case 'orders':
        return <OrdersContent />;
      case 'settings':
        return <SettingsContent />;
      default:
        return <DashboardContent />;
    }
  };

  return (
    <div className="flex bg-gray-100 min-h-screen">
      {/* Sidebar */}
      <SidebarNav />
      
      {/* Main Content */}
      <div className="flex-1 flex flex-col overflow-hidden">
        {/* Header */}
        <header className="bg-white shadow-sm border-b px-6 py-4">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-4">
              <h1 className="text-xl font-semibold text-gray-800">
                {activeTab.charAt(0).toUpperCase() + activeTab.slice(1)}
              </h1>
            </div>
            <div className="flex items-center gap-4">
              <div className="relative">
                <Search className="absolute left-3 top-3 text-gray-400" size={16} />
                <input
                  type="text"
                  placeholder="Search..."
                  className="pl-10 pr-4 py-2 w-64 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <button className="p-2 text-gray-600 hover:text-gray-800 relative">
                <Bell size={20} />
                <span className="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                  3
                </span>
              </button>
              <div className="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center">
                <User size={20} />
              </div>
            </div>
          </div>
        </header>

        {/* Content Area */}
        <main className="flex-1 overflow-auto p-6">
          {renderContent()}
        </main>
      </div>
    </div>
  );
};

export default WhatsAppCRM;


const axios = require('axios');
const { PrismaClient } = require('@prisma/client');
require('dotenv').config();

const prisma = new PrismaClient();

class WhatsAppBusinessAPI {
  constructor() {
    this.baseURL = 'https://graph.facebook.com/v18.0';
    this.accessToken = process.env.WHATSAPP_ACCESS_TOKEN;
    this.phoneNumberId = process.env.WHATSAPP_PHONE_NUMBER_ID;
    this.webhookVerifyToken = process.env.WHATSAPP_WEBHOOK_VERIFY_TOKEN;
  }

  // Send text message
  async sendTextMessage(to, message, userId) {
    try {
      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}/messages`,
        {
          messaging_product: 'whatsapp',
          to: to,
          type: 'text',
          text: { body: message }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      // Store message in database
      await this.storeOutgoingMessage({
        whatsappId: response.data.messages[0].id,
        content: message,
        messageType: 'TEXT',
        recipientNumber: to,
        userId: userId
      });

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp message:', error.response?.data || error.message);
      throw error;
    }
  }

  // Send template message
  async sendTemplateMessage(to, templateName, templateLanguage, parameters, userId) {
    try {
      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}/messages`,
        {
          messaging_product: 'whatsapp',
          to: to,
          type: 'template',
          template: {
            name: templateName,
            language: { code: templateLanguage },
            components: [
              {
                type: 'body',
                parameters: parameters.map(param => ({ type: 'text', text: param }))
              }
            ]
          }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      // Store message in database
      await this.storeOutgoingMessage({
        whatsappId: response.data.messages[0].id,
        content: `Template: ${templateName}`,
        messageType: 'TEMPLATE',
        recipientNumber: to,
        userId: userId
      });

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp template:', error.response?.data || error.message);
      throw error;
    }
  }

  // Send media message (image, document, etc.)
  async sendMediaMessage(to, mediaType, mediaId, caption, userId) {
    try {
      const mediaPayload = {
        messaging_product: 'whatsapp',
        to: to,
        type: mediaType,
        [mediaType]: {
          id: mediaId,
          ...(caption && { caption })
        }
      };

      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}/messages`,
        mediaPayload,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      // Store message in database
      await this.storeOutgoingMessage({
        whatsappId: response.data.messages[0].id,
        content: caption || `${mediaType.toUpperCase()} message`,
        messageType: mediaType.toUpperCase(),
        mediaUrl: mediaId,
        recipientNumber: to,
        userId: userId
      });

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp media:', error.response?.data || error.message);
      throw error;
    }
  }

  // Upload media to WhatsApp
  async uploadMedia(mediaBuffer, mediaType, filename) {
    try {
      const FormData = require('form-data');
      const form = new FormData();
      
      form.append('messaging_product', 'whatsapp');
      form.append('file', mediaBuffer, {
        filename: filename,
        contentType: mediaType
      });
      form.append('type', mediaType);

      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}/media`,
        form,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            ...form.getHeaders()
          }
        }
      );

      return response.data.id;
    } catch (error) {
      console.error('Error uploading media to WhatsApp:', error.response?.data || error.message);
      throw error;
    }
  }

  // Download media from WhatsApp
  async downloadMedia(mediaId) {
    try {
      // First get media URL
      const mediaInfo = await axios.get(
        `${this.baseURL}/${mediaId}`,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`
          }
        }
      );

      // Download the actual media
      const mediaResponse = await axios.get(mediaInfo.data.url, {
        headers: {
          'Authorization': `Bearer ${this.accessToken}`
        },
        responseType: 'arraybuffer'
      });

      return {
        buffer: Buffer.from(mediaResponse.data),
        mimeType: mediaInfo.data.mime_type,
        fileSize: mediaInfo.data.file_size
      };
    } catch (error) {
      console.error('Error downloading media from WhatsApp:', error.response?.data || error.message);
      throw error;
    }
  }

  // Handle incoming webhook
  async handleWebhook(body) {
    try {
      if (body.object === 'whatsapp_business_account') {
        for (const entry of body.entry) {
          for (const change of entry.changes) {
            if (change.field === 'messages') {
              const value = change.value;
              
              // Handle incoming messages
              if (value.messages) {
                for (const message of value.messages) {
                  await this.processIncomingMessage(message, value.contacts?.[0], value.metadata);
                }
              }

              // Handle message status updates
              if (value.statuses) {
                for (const status of value.statuses) {
                  await this.processMessageStatus(status);
                }
              }
            }
          }
        }
      }

      return { success: true };
    } catch (error) {
      console.error('Error handling WhatsApp webhook:', error);
      throw error;
    }
  }

  // Process incoming message
  async processIncomingMessage(message, contact, metadata) {
    try {
      const fromNumber = message.from;
      const messageId = message.id;
      const timestamp = new Date(parseInt(message.timestamp) * 1000);

      // Find or create customer
      let customer = await prisma.customer.findFirst({
        where: { whatsappNumber: fromNumber }
      });

      if (!customer) {
        // Create new customer if contact info is available
        customer = await prisma.customer.create({
          data: {
            whatsappNumber: fromNumber,
            firstName: contact?.profile?.name || 'Unknown',
            userId: await this.getDefaultUserId() // You'll need to implement this
          }
        });
      }

      // Find or create conversation
      let conversation = await prisma.conversation.findFirst({
        where: {
          customerId: customer.id,
          whatsappChatId: fromNumber
        }
      });

      if (!conversation) {
        conversation = await prisma.conversation.create({
          data: {
            whatsappChatId: fromNumber,
            customerId: customer.id,
            userId: customer.userId,
            lastMessageAt: timestamp
          }
        });
      }

      // Process different message types
      let content = '';
      let messageType = 'TEXT';
      let mediaUrl = null;
      let fileName = null;

      switch (message.type) {
        case 'text':
          content = message.text.body;
          break;
        case 'image':
          content = message.image.caption || 'Image received';
          messageType = 'IMAGE';
          mediaUrl = message.image.id;
          break;
        case 'document':
          content = message.document.caption || message.document.filename || 'Document received';
          messageType = 'DOCUMENT';
          mediaUrl = message.document.id;
          fileName = message.document.filename;
          break;
        case 'audio':
          content = 'Voice message received';
          messageType = 'AUDIO';
          mediaUrl = message.audio.id;
          break;
        case 'video':
          content = message.video.caption || 'Video received';
          messageType = 'VIDEO';
          mediaUrl = message.video.id;
          break;
        case 'location':
          content = `Location shared: ${message.location.latitude}, ${message.location.longitude}`;
          messageType = 'LOCATION';
          break;
        case 'contacts':
          content = `Contact shared: ${message.contacts[0].name?.formatted_name || 'Unknown'}`;
          messageType = 'CONTACT';
          break;
        default:
          content = 'Unsupported message type';
          break;
      }

      // Store message in database
      await prisma.message.create({
        data: {
          whatsappId: messageId,
          content: content,
          messageType: messageType,
          mediaUrl: mediaUrl,
          fileName: fileName,
          isFromCustomer: true,
          timestamp: timestamp,
          userId: customer.userId,
          customerId: customer.id,
          conversationId: conversation.id
        }
      });

      // Update conversation last message time
      await prisma.conversation.update({
        where: { id: conversation.id },
        data: { 
          lastMessageAt: timestamp,
          unreadCount: { increment: 1 }
        }
      });

      // Update customer last contacted
      await prisma.customer.update({
        where: { id: customer.id },
        data: { lastContactedAt: timestamp }
      });

      // Process auto-responses if configured
      await this.processAutoResponses(message, customer, conversation);

      return { success: true, messageStored: true };
    } catch (error) {
      console.error('Error processing incoming message:', error);
      throw error;
    }
  }

  // Process message status updates
  async processMessageStatus(status) {
    try {
      const messageId = status.id;
      const deliveryStatus = status.status.toUpperCase();

      await prisma.message.updateMany({
        where: { whatsappId: messageId },
        data: { deliveryStatus: deliveryStatus }
      });

      return { success: true };
    } catch (error) {
      console.error('Error processing message status:', error);
      throw error;
    }
  }

  // Store outgoing message
  async storeOutgoingMessage({ whatsappId, content, messageType, mediaUrl, recipientNumber, userId }) {
    try {
      // Find customer
      const customer = await prisma.customer.findFirst({
        where: { whatsappNumber: recipientNumber, userId: userId }
      });

      if (!customer) {
        throw new Error('Customer not found');
      }

      // Find conversation
      let conversation = await prisma.conversation.findFirst({
        where: {
          customerId: customer.id,
          whatsappChatId: recipientNumber
        }
      });

      if (!conversation) {
        conversation = await prisma.conversation.create({
          data: {
            whatsappChatId: recipientNumber,
            customerId: customer.id,
            userId: userId,
            lastMessageAt: new Date()
          }
        });
      }

      // Store message
      await prisma.message.create({
        data: {
          whatsappId: whatsappId,
          content: content,
          messageType: messageType,
          mediaUrl: mediaUrl,
          isFromCustomer: false,
          timestamp: new Date(),
          userId: userId,
          customerId: customer.id,
          conversationId: conversation.id
        }
      });

      // Update conversation
      await prisma.conversation.update({
        where: { id: conversation.id },
        data: { lastMessageAt: new Date() }
      });

      return { success: true };
    } catch (error) {
      console.error('Error storing outgoing message:', error);
      throw error;
    }
  }

  // Process auto-responses
  async processAutoResponses(message, customer, conversation) {
    try {
      // Simple keyword-based auto responses
      const messageContent = message.text?.body?.toLowerCase() || '';
      
      const autoResponses = {
        'hello': 'Hi there! How can I help you today?',
        'hi': 'Hello! Welcome to our business. How may I assist you?',
        'price': 'Please let me check our current prices for you. What product are you interested in?',
        'catalog': 'I\'ll share our product catalog with you shortly.',
        'order': 'I\'d be happy to help you place an order. What would you like to purchase?',
        'help': 'I\'m here to help! You can ask me about our products, prices, or place an order.',
        'thanks': 'You\'re welcome! Is there anything else I can help you with?'
      };

      for (const [keyword, response] of Object.entries(autoResponses)) {
        if (messageContent.includes(keyword)) {
          // Send auto-response with a small delay
          setTimeout(async () => {
            try {
              await this.sendTextMessage(customer.whatsappNumber, response, customer.userId);
            } catch (error) {
              console.error('Error sending auto-response:', error);
            }
          }, 2000);
          break; // Send only first matching response
        }
      }
    } catch (error) {
      console.error('Error processing auto-responses:', error);
    }
  }

  // Send bulk messages
  async sendBulkMessages(recipients, message, userId, templateName = null) {
    try {
      const results = [];
      
      for (const recipient of recipients) {
        try {
          let result;
          if (templateName) {
            result = await this.sendTemplateMessage(
              recipient.whatsappNumber, 
              templateName, 
              'en_US',
              [recipient.firstName || 'Customer'], // Template parameters
              userId
            );
          } else {
            result = await this.sendTextMessage(recipient.whatsappNumber, message, userId);
          }
          
          results.push({
            success: true,
            recipient: recipient.whatsappNumber,
            messageId: result.messages[0].id
          });
          
          // Add delay between messages to avoid rate limiting
          await new Promise(resolve => setTimeout(resolve, 1000));
        } catch (error) {
          results.push({
            success: false,
            recipient: recipient.whatsappNumber,
            error: error.message
          });
        }
      }
      
      return results;
    } catch (error) {
      console.error('Error sending bulk messages:', error);
      throw error;
    }
  }

  // Verify webhook
  verifyWebhook(mode, token, challenge) {
    if (mode === 'subscribe' && token === this.webhookVerifyToken) {
      return challenge;
    }
    return null;
  }

  // Get default user ID (implement based on your business logic)
  async getDefaultUserId() {
    // This is a placeholder - implement based on your needs
    // You might want to have a default user or determine based on phone number
    const defaultUser = await prisma.user.findFirst({
      where: { isActive: true },
      orderBy: { createdAt: 'asc' }
    });
    
    return defaultUser?.id || null;
  }

  // Get message templates
  async getMessageTemplates() {
    try {
      const response = await axios.get(
        `${this.baseURL}/${process.env.WHATSAPP_BUSINESS_ACCOUNT_ID}/message_templates`,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`
          }
        }
      );
      
      return response.data.data;
    } catch (error) {
      console.error('Error fetching message templates:', error.response?.data || error.message);
      throw error;
    }
  }

  // Mark message as read
  async markMessageAsRead(messageId) {
    try {
      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}/messages`,
        {
          messaging_product: 'whatsapp',
          status: 'read',
          message_id: messageId
        },
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json'
          }
        }
      );
      
      return response.data;
    } catch (error) {
      console.error('Error marking message as read:', error.response?.data || error.message);
      throw error;
    }
  }

  // Get business profile
  async getBusinessProfile() {
    try {
      const response = await axios.get(
        `${this.baseURL}/${this.phoneNumberId}`,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`
          },
          params: {
            fields: 'id,verified_name,display_phone_number,quality_rating'
          }
        }
      );
      
      return response.data;
    } catch (error) {
      console.error('Error fetching business profile:', error.response?.data || error.message);
      throw error;
    }
  }

  // Update business profile
  async updateBusinessProfile(profileData) {
    try {
      const response = await axios.post(
        `${this.baseURL}/${this.phoneNumberId}`,
        profileData,
        {
          headers: {
            'Authorization': `Bearer ${this.accessToken}`,
            'Content-Type': 'application/json'
          }
        }
      );
      
      return response.data;
    } catch (error) {
      console.error('Error updating business profile:', error.response?.data || error.message);
      throw error;
    }
  }
}

// Message Template Manager
class MessageTemplateManager {
  constructor(whatsappAPI) {
    this.whatsappAPI = whatsappAPI;
  }

  // Common business templates
  getCommonTemplates() {
    return {
      welcome: {
        name: 'welcome_message',
        content: 'Hi {{1}}! Welcome to {{2}}. How can we help you today?',
        parameters: ['customer_name', 'business_name']
      },
      order_confirmation: {
        name: 'order_confirmation',
        content: 'Hi {{1}}! Your order #{{2}} has been confirmed. Total: ${{3}}. We\'ll notify you when it\'s ready!',
        parameters: ['customer_name', 'order_number', 'total_amount']
      },
      order_ready: {
        name: 'order_ready',
        content: 'Hi {{1}}! Your order #{{2}} is ready for pickup/delivery. Please contact us to arrange.',
        parameters: ['customer_name', 'order_number']
      },
      payment_reminder: {
        name: 'payment_reminder',
        content: 'Hi {{1}}! This is a friendly reminder that payment for order #{{2}} (${{3}}) is due.',
        parameters: ['customer_name', 'order_number', 'amount']
      },
      low_stock_alert: {
        name: 'low_stock_alert',
        content: 'Hi {{1}}! The item you were interested in ({{2}}) is running low. Would you like to order now?',
        parameters: ['customer_name', 'product_name']
      },
      promotional: {
        name: 'promotional_offer',
        content: 'Hi {{1}}! Special offer: {{2}}% off on {{3}}. Valid until {{4}}. Order now!',
        parameters: ['customer_name', 'discount_percent', 'product_category', 'expiry_date']
      }
    };
  }

  // Send templated message
  async sendTemplate(templateKey, recipientNumber, parameters, userId) {
    const templates = this.getCommonTemplates();
    const template = templates[templateKey];
    
    if (!template) {
      throw new Error(`Template ${templateKey} not found`);
    }
    
    return await this.whatsappAPI.sendTemplateMessage(
      recipientNumber,
      template.name,
      'en_US',
      parameters,
      userId
    );
  }
}

// Quick Replies Manager
class QuickRepliesManager {
  constructor() {
    this.quickReplies = {
      greeting: [
        'Hello! How can I help you today?',
        'Hi there! What can I do for you?',
        'Welcome! How may I assist you?'
      ],
      product_inquiry: [
        'Let me check our available products for you.',
        'I\'ll send you our catalog right away.',
        'What specific product are you looking for?'
      ],
      pricing: [
        'Let me get you the current pricing.',
        'I\'ll check our latest prices for you.',
        'Which product\'s price would you like to know?'
      ],
      order_status: [
        'Let me check your order status.',
        'I\'ll look up your recent orders.',
        'Please provide your order number.'
      ],
      support: [
        'I\'m here to help! What issue are you facing?',
        'Let me assist you with that.',
        'How can I resolve this for you?'
      ],
      closing: [
        'Thank you for contacting us!',
        'Is there anything else I can help you with?',
        'Have a great day!'
      ]
    };
  }

  getQuickReplies(category) {
    return this.quickReplies[category] || [];
  }

  getAllCategories() {
    return Object.keys(this.quickReplies);
  }
}

// Analytics and Reporting
class WhatsAppAnalytics {
  constructor() {
    this.prisma = new PrismaClient();
  }

  // Message analytics
  async getMessageAnalytics(userId, startDate, endDate) {
    try {
      const whereClause = {
        userId: userId,
        timestamp: {
          gte: startDate,
          lte: endDate
        }
      };

      const totalMessages = await this.prisma.message.count({ where: whereClause });
      
      const messagesByType = await this.prisma.message.groupBy({
        by: ['messageType'],
        where: whereClause,
        _count: { id: true }
      });

      const messagesByDirection = await this.prisma.message.groupBy({
        by: ['isFromCustomer'],
        where: whereClause,
        _count: { id: true }
      });

      const dailyMessages = await this.prisma.message.groupBy({
        by: ['timestamp'],
        where: whereClause,
        _count: { id: true },
        orderBy: { timestamp: 'asc' }
      });

      return {
        totalMessages,
        messagesByType,
        messagesByDirection,
        dailyMessages
      };
    } catch (error) {
      console.error('Error getting message analytics:', error);
      throw error;
    }
  }

  // Customer engagement analytics
  async getCustomerEngagement(userId, startDate, endDate) {
    try {
      const activeCustomers = await this.prisma.customer.count({
        where: {
          userId: userId,
          lastContactedAt: {
            gte: startDate,
            lte: endDate
          }
        }
      });

      const newCustomers = await this.prisma.customer.count({
        where: {
          userId: userId,
          createdAt: {
            gte: startDate,
            lte: endDate
          }
        }
      });

      const topCustomers = await this.prisma.customer.findMany({
        where: {
          userId: userId,
          lastContactedAt: {
            gte: startDate,
            lte: endDate
          }
        },
        include: {
          _count: { select: { messages: true, orders: true } }
        },
        orderBy: { totalSpent: 'desc' },
        take: 10
      });

      return {
        activeCustomers,
        newCustomers,
        topCustomers
      };
    } catch (error) {
      console.error('Error getting customer engagement analytics:', error);
      throw error;
    }
  }

  // Response time analytics
  async getResponseTimeAnalytics(userId, startDate, endDate) {
    try {
      // This would require more complex SQL to calculate response times
      // between customer messages and business replies
      
      const conversations = await this.prisma.conversation.findMany({
        where: {
          userId: userId,
          lastMessageAt: {
            gte: startDate,
            lte: endDate
          }
        },
        include: {
          messages: {
            orderBy: { timestamp: 'asc' }
          }
        }
      });

      const responseTimes = [];
      
      conversations.forEach(conv => {
        let lastCustomerMessage = null;
        
        conv.messages.forEach(msg => {
          if (msg.isFromCustomer) {
            lastCustomerMessage = msg;
          } else if (lastCustomerMessage) {
            const responseTime = new Date(msg.timestamp) - new Date(lastCustomerMessage.timestamp);
            responseTimes.push(responseTime / 1000 / 60); // Convert to minutes
            lastCustomerMessage = null;
          }
        });
      });

      const avgResponseTime = responseTimes.length > 0 
        ? responseTimes.reduce((a, b) => a + b, 0) / responseTimes.length 
        : 0;

      return {
        avgResponseTime: Math.round(avgResponseTime),
        responseTimes: responseTimes.length,
        fastResponses: responseTimes.filter(t => t <= 5).length, // Under 5 minutes
        slowResponses: responseTimes.filter(t => t > 60).length  // Over 1 hour
      };
    } catch (error) {
      console.error('Error getting response time analytics:', error);
      throw error;
    }
  }
}

module.exports = {
  WhatsAppBusinessAPI,
  MessageTemplateManager,
  QuickRepliesManager,
  WhatsAppAnalytics
};


{
  "name": "whatsapp-business-crm-backend",
  "version": "1.0.0",
  "description": "WhatsApp Business CRM Backend API",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "migrate": "npx prisma migrate dev",
    "generate": "npx prisma generate",
    "studio": "npx prisma studio",
    "seed": "node prisma/seed.js",
    "test": "jest",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "keywords": [
    "whatsapp",
    "crm",
    "business",
    "api",
    "express",
    "prisma",
    "postgresql"
  ],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.1.5",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "multer": "^1.4.5-lts.1",
    "axios": "^1.6.2",
    "form-data": "^4.0.0",
    "dotenv": "^16.3.1",
    "@prisma/client": "^5.7.1",
    "prisma": "^5.7.1",
    "socket.io": "^4.7.4",
    "node-cron": "^3.0.3",
    "winston": "^3.11.0",
    "joi": "^17.11.0",
    "nodemailer": "^6.9.7",
    "moment": "^2.29.4",
    "csv-parser": "^3.0.0",
    "xlsx": "^0.18.5"
  },
  "devDependencies": {
    "nodemon": "^3.0.2",
    "jest": "^29.7.0",
    "supertest": "^6.3.3",
    "eslint": "^8.55.0",
    "prettier": "^3.1.0",
    "@types/node": "^20.10.4"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}


{
  "name": "whatsapp-business-crm-frontend",
  "version": "1.0.0",
  "description": "WhatsApp Business CRM Frontend Dashboard",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.1",
    "axios": "^1.6.2",
    "socket.io-client": "^4.7.4",
    "@headlessui/react": "^1.7.17",
    "@heroicons/react": "^2.0.18",
    "lucide-react": "^0.294.0",
    "tailwindcss": "^3.3.6",
    "autoprefixer": "^10.4.16",
    "postcss": "^8.4.32",
    "clsx": "^2.0.0",
    "class-variance-authority": "^0.7.0",
    "tailwind-merge": "^2.1.0",
    "react-hook-form": "^7.48.2",
    "react-query": "^3.39.3",
    "react-hot-toast": "^2.4.1",
    "date-fns": "^2.30.0",
    "recharts": "^2.8.0",
    "framer-motion": "^10.16.16",
    "react-dropzone": "^14.2.3",
    "react-select": "^5.8.0",
    "react-datepicker": "^4.25.0",
    "react-csv": "^2.2.2"
  },
  "devDependencies": {
    "@types/react": "^18.2.43",
    "@types/react-dom": "^18.2.17",
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^5.0.8",
    "eslint": "^8.55.0",
    "eslint-plugin-react": "^7.33.2",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.5",
    "prettier": "^3.1.0",
    "prettier-plugin-tailwindcss": "^0.5.7"
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0",
    "preview": "vite preview",
    "format": "prettier --write src/",
    "type-check": "tsc --noEmit"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}

# ===== BACKEND .env =====
# Database Configuration
DATABASE_URL="postgresql://username:password@localhost:5432/whatsapp_crm?schema=public"

# JWT Configuration
JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"

# Server Configuration
PORT=3001
NODE_ENV="development"
FRONTEND_URL="http://localhost:3000"

# WhatsApp Business API Configuration
WHATSAPP_ACCESS_TOKEN="your-whatsapp-business-api-access-token"
WHATSAPP_PHONE_NUMBER_ID="your-phone-number-id"
WHATSAPP_BUSINESS_ACCOUNT_ID="your-business-account-id"
WHATSAPP_WEBHOOK_VERIFY_TOKEN="your-webhook-verification-token"

# File Upload Configuration
MAX_FILE_SIZE="5242880"  # 5MB in bytes
UPLOAD_PATH="uploads/"

# Email Configuration (for notifications)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"

# Redis Configuration (for caching and sessions)
REDIS_URL="redis://localhost:6379"

# Logging Configuration
LOG_LEVEL="info"
LOG_FILE="logs/app.log"

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX=100

# ===== FRONTEND .env =====
# API Configuration
VITE_API_BASE_URL="http://localhost:3001/api"
VITE_WS_URL="ws://localhost:3001"

# App Configuration
VITE_APP_NAME="WhatsApp Business CRM"
VITE_APP_VERSION="1.0.0"

# WhatsApp Configuration (if needed for client-side)
VITE_WHATSAPP_BUSINESS_NUMBER="+1234567890"

# Feature Flags
VITE_ENABLE_ANALYTICS=true
VITE_ENABLE_NOTIFICATIONS=true
VITE_ENABLE_BULK_MESSAGING=true

# Theme Configuration
VITE_DEFAULT_THEME="light"
VITE_PRIMARY_COLOR="#3B82F6"

# ===== Docker Environment Variables =====
# For docker-compose.yml

# PostgreSQL Database
POSTGRES_DB=whatsapp_crm
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your-secure-password
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

# Redis
REDIS_PASSWORD=your-redis-password

# Nginx
NGINX_PORT=80
NGINX_SSL_PORT=443

# ===== Production Environment Variables =====

# Database (Production)
DATABASE_URL="postgresql://prod_user:secure_password@your-db-host:5432/whatsapp_crm_prod?schema=public"

# Security
JWT_SECRET="very-secure-production-jwt-secret-key"
SESSION_SECRET="very-secure-session-secret"

# API URLs (Production)
FRONTEND_URL="https://yourdomain.com"
API_BASE_URL="https://api.yourdomain.com"

# SSL Configuration
SSL_CERT_PATH="/etc/ssl/certs/yourdomain.crt"
SSL_KEY_PATH="/etc/ssl/private/yourdomain.key"

# Monitoring and Logging
SENTRY_DSN="your-sentry-dsn"
LOG_LEVEL="warn"
ENABLE_METRICS=true

# Performance
NODE_OPTIONS="--max-old-space-size=4096"
CLUSTER_WORKERS=4

# Backup Configuration
BACKUP_SCHEDULE="0 2 * * *"  # Daily at 2 AM
BACKUP_RETENTION_DAYS=30
BACKUP_S3_BUCKET="your-backup-bucket"
AWS_ACCESS_KEY_ID="your-aws-access-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret-key"
AWS_REGION="us-east-1"


version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: whatsapp-crm-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-whatsapp_crm}
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-password123}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - whatsapp-crm-network

  # Redis for Caching and Sessions
  redis:
    image: redis:7-alpine
    container_name: whatsapp-crm-redis
    restart: unless-stopped
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD:-redis123}
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - whatsapp-crm-network

  # Backend API Server
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: whatsapp-crm-backend
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-password123}@postgres:5432/${POSTGRES_DB:-whatsapp_crm}
      REDIS_URL: redis://:${REDIS_PASSWORD:-redis123}@redis:6379
      JWT_SECRET: ${JWT_SECRET:-your-secret-key}
      WHATSAPP_ACCESS_TOKEN: ${WHATSAPP_ACCESS_TOKEN}
      WHATSAPP_PHONE_NUMBER_ID: ${WHATSAPP_PHONE_NUMBER_ID}
      WHATSAPP_BUSINESS_ACCOUNT_ID: ${WHATSAPP_BUSINESS_ACCOUNT_ID}
      WHATSAPP_WEBHOOK_VERIFY_TOKEN: ${WHATSAPP_WEBHOOK_VERIFY_TOKEN}
      NODE_ENV: ${NODE_ENV:-production}
      PORT: 3001
    ports:
      - "3001:3001"
    volumes:
      - ./backend/uploads:/app/uploads
      - ./backend/logs:/app/logs
    depends_on:
      - postgres
      - redis
    networks:
      - whatsapp-crm-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Frontend React App
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        VITE_API_BASE_URL: ${VITE_API_BASE_URL:-http://localhost:3001/api}
    container_name: whatsapp-crm-frontend
    restart: unless-stopped
    ports:
      - "3000:80"
    depends_on:
      - backend
    networks:
      - whatsapp-crm-network

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    container_name: whatsapp-crm-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/ssl:/etc/nginx/ssl
      - ./nginx/logs:/var/log/nginx
    depends_on:
      - backend
      - frontend
    networks:
      - whatsapp-crm-network

  # Database Backup Service
  backup:
    image: postgres:15-alpine
    container_name: whatsapp-crm-backup
    restart: unless-stopped
    environment:
      PGPASSWORD: ${POSTGRES_PASSWORD:-password123}
    volumes:
      - ./backups:/backups
      - ./scripts/backup.sh:/backup.sh
    command: |
      sh -c "
      echo '0 2 * * * /backup.sh' | crontab -
      crond -f
      "
    depends_on:
      - postgres
    networks:
      - whatsapp-crm-network

  # Monitoring with Prometheus (Optional)
  prometheus:
    image: prom/prometheus:latest
    container_name: whatsapp-crm-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--web.enable-lifecycle'
    networks:
      - whatsapp-crm-network

  # Grafana for Dashboards (Optional)
  grafana:
    image: grafana/grafana:latest
    container_name: whatsapp-crm-grafana
    restart: unless-stopped
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin123}
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    depends_on:
      - prometheus
    networks:
      - whatsapp-crm-network

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
  prometheus_data:
    driver: local
  grafana_data:
    driver: local

networks:
  whatsapp-crm-network:
    driver: bridge

---
# docker-compose.dev.yml (For Development)
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: whatsapp_crm_dev
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password123
    ports:
      - "5432:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_dev_data:/data

  # Only database services for development
  # Backend and frontend run locally with hot reload

volumes:
  postgres_dev_data:
  redis_dev_data:

---
# Backend Dockerfile
FROM node:18-alpine AS base

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Generate Prisma client
RUN npx prisma generate

# Create uploads directory
RUN mkdir -p uploads logs

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Change ownership of app directory
RUN chown -R nodejs:nodejs /app
USER nodejs

EXPOSE 3001

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3001/health || exit 1

CMD ["npm", "start"]

---
# Frontend Dockerfile
FROM node:18-alpine AS buil