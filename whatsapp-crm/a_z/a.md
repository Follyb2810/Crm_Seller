

# Building a Social Media CRM for Local Sellers

I'll guide you through building a complete CRM system for local sellers that integrates with WhatsApp, TikTok, Facebook, and Instagram. Let's break this down into manageable steps.

## 1. Project Setup and Architecture

### 1.1 Initialize the Project

First, create the project structure:

```bash
# Create project directory
mkdir social-crm
cd social-crm

# Create backend and frontend directories
mkdir backend frontend
```

### 1.2 Backend Setup

```bash
cd backend
npm init -y
npm install express prisma @prisma/client cors dotenv bcrypt jsonwebtoken
npm install -D nodemon

# Create basic folder structure
mkdir models routes controllers middleware services utils
```

Create a `.env` file:
```
DATABASE_URL="postgresql://username:password@localhost:5432/social_crm"
JWT_SECRET="your_jwt_secret"
PORT=5000
```

Add scripts to `package.json`:
```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js",
  "prisma:generate": "prisma generate",
  "prisma:migrate": "prisma migrate dev",
  "prisma:studio": "prisma studio"
}
```

### 1.3 Frontend Setup

```bash
cd ../frontend
npx create-react-app .
npm install @shadcn/ui axios react-router-dom
```

## 2. Database Schema Design

### 2.1 Prisma Schema

Create `backend/prisma/schema.prisma`:

```prisma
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
  id        String   @id @default(cuid())
  email     String   @unique
  password  String
  name      String
  role      Role     @default(SELLER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Relations
  businesses Business[]
  messages   Message[]
  customers  Customer[]
  inventory  InventoryItem[]

  @@map("users")
}

model Business {
  id          String   @id @default(cuid())
  name        String
  description String?
  phone       String?
  email       String?
  address     String?
  website     String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // Social media connections
  whatsappConnected Boolean @default(false)
  tiktokConnected   Boolean @default(false)
  facebookConnected Boolean @default(false)
  instagramConnected Boolean @default(false)

  // Relations
  userId   String
  user     User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  customers Customer[]
  messages  Message[]
  inventory InventoryItem[]

  @@map("businesses")
}

model Customer {
  id          String   @id @default(cuid())
  name        String
  email       String?
  phone       String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // Social media identifiers
  whatsappId  String?
  tiktokId    String?
  facebookId  String?
  instagramId String?

  // Relations
  businessId String
  business   Business @relation(fields: [businessId], references: [id], onDelete: Cascade)
  messages   Message[]
  orders     Order[]

  @@map("customers")
}

model Message {
  id        String      @id @default(cuid())
  content   String
  direction MessageDirection
  platform  Platform
  status    MessageStatus @default(SENT)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  // Relations
  userId     String
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  businessId String
  business   Business @relation(fields: [businessId], references: [id], onDelete: Cascade)
  customerId String
  customer   Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)

  @@map("messages")
}

model Order {
  id         String      @id @default(cuid())
  total      Float
  status     OrderStatus @default(PENDING)
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt

  // Relations
  customerId String
  customer   Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)
  items      OrderItem[]

  @@map("orders")
}

model OrderItem {
  id        String @id @default(cuid())
  quantity  Int
  price     Float
  createdAt DateTime @default(now())

  // Relations
  orderId          String
  order            Order           @relation(fields: [orderId], references: [id], onDelete: Cascade)
  inventoryItemId  String
  inventoryItem    InventoryItem   @relation(fields: [inventoryItemId], references: [id], onDelete: Cascade)

  @@map("order_items")
}

model InventoryItem {
  id          String   @id @default(cuid())
  name        String
  description String?
  sku         String?  @unique
  price       Float
  quantity    Int      @default(0)
  lowStockThreshold Int @default(5)
  images      String[] // Array of image URLs
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // Relations
  businessId String
  business   Business @relation(fields: [businessId], references: [id], onDelete: Cascade)
  orderItems OrderItem[]

  @@map("inventory_items")
}

enum Role {
  SELLER
  ADMIN
}

enum MessageDirection {
  INCOMING
  OUTGOING
}

enum Platform {
  WHATSAPP
  TIKTOK
  FACEBOOK
  INSTAGRAM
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
```

### 2.2 Initialize Database

```bash
cd backend
npx prisma migrate dev --name init
npx prisma generate
```

## 3. Backend Implementation

### 3.1 Express Server Setup

Create `backend/server.js`:

```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const prisma = require('./prisma/client');
const authRoutes = require('./routes/auth');
const businessRoutes = require('./routes/business');
const customerRoutes = require('./routes/customer');
const messageRoutes = require('./routes/message');
const inventoryRoutes = require('./routes/inventory');
const orderRoutes = require('./routes/order');

const app = express();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(cors());
app.use(express.json());

// Routes
app.use('/api/auth', authRoutes);
app.use('/api/business', businessRoutes);
app.use('/api/customers', customerRoutes);
app.use('/api/messages', messageRoutes);
app.use('/api/inventory', inventoryRoutes);
app.use('/api/orders', orderRoutes);

// Health check
app.get('/api/health', (req, res) => {
  res.status(200).json({ status: 'OK' });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### 3.2 Authentication

Create `backend/controllers/authController.js`:

```javascript
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const prisma = require('../prisma/client');

const register = async (req, res) => {
  try {
    const { email, password, name } = req.body;
    
    // Check if user exists
    const existingUser = await prisma.user.findUnique({
      where: { email }
    });
    
    if (existingUser) {
      return res.status(400).json({ message: 'User already exists' });
    }
    
    // Hash password
    const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(password, salt);
    
    // Create user
    const user = await prisma.user.create({
      data: {
        email,
        password: hashedPassword,
        name
      }
    });
    
    // Create JWT
    const token = jwt.sign({ id: user.id }, process.env.JWT_SECRET, { expiresIn: '1d' });
    
    res.status(201).json({
      token,
      user: {
        id: user.id,
        email: user.email,
        name: user.name
      }
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const login = async (req, res) => {
  try {
    const { email, password } = req.body;
    
    // Check if user exists
    const user = await prisma.user.findUnique({
      where: { email }
    });
    
    if (!user) {
      return res.status(400).json({ message: 'Invalid credentials' });
    }
    
    // Check password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(400).json({ message: 'Invalid credentials' });
    }
    
    // Create JWT
    const token = jwt.sign({ id: user.id }, process.env.JWT_SECRET, { expiresIn: '1d' });
    
    res.status(200).json({
      token,
      user: {
        id: user.id,
        email: user.email,
        name: user.name
      }
    });
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  register,
  login
};
```

Create `backend/routes/auth.js`:

```javascript
const express = require('express');
const router = express.Router();
const { register, login } = require('../controllers/authController');

router.post('/register', register);
router.post('/login', login);

module.exports = router;
```

### 3.3 Authentication Middleware

Create `backend/middleware/auth.js`:

```javascript
const jwt = require('jsonwebtoken');
const prisma = require('../prisma/client');

const auth = async (req, res, next) => {
  try {
    // Get token from header
    const token = req.header('Authorization')?.replace('Bearer ', '');
    
    if (!token) {
      return res.status(401).json({ message: 'No token, authorization denied' });
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Get user from database
    const user = await prisma.user.findUnique({
      where: { id: decoded.id },
      select: {
        id: true,
        email: true,
        name: true,
        role: true
      }
    });
    
    if (!user) {
      return res.status(401).json({ message: 'Token is not valid' });
    }
    
    req.user = user;
    next();
  } catch (error) {
    console.error(error);
    res.status(401).json({ message: 'Token is not valid' });
  }
};

module.exports = auth;
```

### 3.4 Business Controller

Create `backend/controllers/businessController.js`:

```javascript
const prisma = require('../prisma/client');

const getBusiness = async (req, res) => {
  try {
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id },
      include: {
        customers: true,
        inventory: true
      }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    res.status(200).json(business);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const createBusiness = async (req, res) => {
  try {
    const { name, description, phone, email, address, website } = req.body;
    
    // Check if business already exists for this user
    const existingBusiness = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (existingBusiness) {
      return res.status(400).json({ message: 'Business already exists for this user' });
    }
    
    const business = await prisma.business.create({
      data: {
        name,
        description,
        phone,
        email,
        address,
        website,
        userId: req.user.id
      }
    });
    
    res.status(201).json(business);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const updateBusiness = async (req, res) => {
  try {
    const { name, description, phone, email, address, website } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const updatedBusiness = await prisma.business.update({
      where: { id: business.id },
      data: {
        name,
        description,
        phone,
        email,
        address,
        website
      }
    });
    
    res.status(200).json(updatedBusiness);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const updateSocialConnections = async (req, res) => {
  try {
    const { whatsappConnected, tiktokConnected, facebookConnected, instagramConnected } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const updatedBusiness = await prisma.business.update({
      where: { id: business.id },
      data: {
        whatsappConnected,
        tiktokConnected,
        facebookConnected,
        instagramConnected
      }
    });
    
    res.status(200).json(updatedBusiness);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  getBusiness,
  createBusiness,
  updateBusiness,
  updateSocialConnections
};
```

Create `backend/routes/business.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getBusiness,
  createBusiness,
  updateBusiness,
  updateSocialConnections
} = require('../controllers/businessController');

router.get('/', auth, getBusiness);
router.post('/', auth, createBusiness);
router.put('/', auth, updateBusiness);
router.put('/social', auth, updateSocialConnections);

module.exports = router;
```

### 3.5 Customer Controller

Create `backend/controllers/customerController.js`:

```javascript
const prisma = require('../prisma/client');

const getCustomers = async (req, res) => {
  try {
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const customers = await prisma.customer.findMany({
      where: { businessId: business.id },
      include: {
        messages: {
          orderBy: { createdAt: 'desc' },
          take: 1
        },
        orders: {
          orderBy: { createdAt: 'desc' },
          take: 1
        }
      },
      orderBy: { updatedAt: 'desc' }
    });
    
    res.status(200).json(customers);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const getCustomer = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const customer = await prisma.customer.findFirst({
      where: {
        id,
        businessId: business.id
      },
      include: {
        messages: {
          orderBy: { createdAt: 'desc' }
        },
        orders: {
          orderBy: { createdAt: 'desc' },
          include: {
            items: {
              include: {
                inventoryItem: true
              }
            }
          }
        }
      }
    });
    
    if (!customer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    res.status(200).json(customer);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const createCustomer = async (req, res) => {
  try {
    const { name, email, phone, whatsappId, tiktokId, facebookId, instagramId } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const customer = await prisma.customer.create({
      data: {
        name,
        email,
        phone,
        whatsappId,
        tiktokId,
        facebookId,
        instagramId,
        businessId: business.id
      }
    });
    
    res.status(201).json(customer);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const updateCustomer = async (req, res) => {
  try {
    const { id } = req.params;
    const { name, email, phone, whatsappId, tiktokId, facebookId, instagramId } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if customer exists and belongs to this business
    const existingCustomer = await prisma.customer.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!existingCustomer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    const updatedCustomer = await prisma.customer.update({
      where: { id },
      data: {
        name,
        email,
        phone,
        whatsappId,
        tiktokId,
        facebookId,
        instagramId
      }
    });
    
    res.status(200).json(updatedCustomer);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const deleteCustomer = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if customer exists and belongs to this business
    const existingCustomer = await prisma.customer.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!existingCustomer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    await prisma.customer.delete({
      where: { id }
    });
    
    res.status(200).json({ message: 'Customer deleted successfully' });
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  getCustomers,
  getCustomer,
  createCustomer,
  updateCustomer,
  deleteCustomer
};
```

Create `backend/routes/customer.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getCustomers,
  getCustomer,
  createCustomer,
  updateCustomer,
  deleteCustomer
} = require('../controllers/customerController');

router.get('/', auth, getCustomers);
router.get('/:id', auth, getCustomer);
router.post('/', auth, createCustomer);
router.put('/:id', auth, updateCustomer);
router.delete('/:id', auth, deleteCustomer);

module.exports = router;
```

### 3.6 Message Controller

Create `backend/controllers/messageController.js`:

```javascript
const prisma = require('../prisma/client');

const getMessages = async (req, res) => {
  try {
    const { customerId } = req.query;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    let whereClause = { businessId: business.id };
    
    if (customerId) {
      whereClause.customerId = customerId;
    }
    
    const messages = await prisma.message.findMany({
      where: whereClause,
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      },
      orderBy: { createdAt: 'desc' }
    });
    
    res.status(200).json(messages);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const sendMessage = async (req, res) => {
  try {
    const { customerId, content, platform } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if customer exists and belongs to this business
    const customer = await prisma.customer.findFirst({
      where: {
        id: customerId,
        businessId: business.id
      }
    });
    
    if (!customer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    // Create message in database
    const message = await prisma.message.create({
      data: {
        content,
        direction: 'OUTGOING',
        platform,
        businessId: business.id,
        customerId,
        userId: req.user.id
      },
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      }
    });
    
    // Here you would integrate with the respective platform's API
    // to actually send the message (WhatsApp, TikTok, etc.)
    // For now, we'll just save it to the database
    
    res.status(201).json(message);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const receiveMessage = async (req, res) => {
  try {
    // This endpoint would be called by webhooks from the social platforms
    // when a message is received from a customer
    
    const { platform, senderId, content } = req.body;
    
    // Find business connected to this platform
    const business = await prisma.business.findFirst({
      where: {
        [`${platform.toLowerCase()}Connected`]: true
      }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Find or create customer
    let customer = await prisma.customer.findFirst({
      where: {
        [`${platform.toLowerCase()}Id`]: senderId,
        businessId: business.id
      }
    });
    
    if (!customer) {
      // Create a new customer
      customer = await prisma.customer.create({
        data: {
          name: `Customer from ${platform}`,
          [`${platform.toLowerCase()}Id`]: senderId,
          businessId: business.id
        }
      });
    }
    
    // Create message in database
    const message = await prisma.message.create({
      data: {
        content,
        direction: 'INCOMING',
        platform: platform.toUpperCase(),
        businessId: business.id,
        customerId: customer.id,
        userId: business.userId
      },
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      }
    });
    
    res.status(201).json(message);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  getMessages,
  sendMessage,
  receiveMessage
};
```

Create `backend/routes/message.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getMessages,
  sendMessage,
  receiveMessage
} = require('../controllers/messageController');

router.get('/', auth, getMessages);
router.post('/send', auth, sendMessage);
router.post('/receive', receiveMessage); // This would be called by webhooks

module.exports = router;
```

### 3.7 Inventory Controller

Create `backend/controllers/inventoryController.js`:

```javascript
const prisma = require('../prisma/client');

const getInventory = async (req, res) => {
  try {
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const inventory = await prisma.inventoryItem.findMany({
      where: { businessId: business.id },
      orderBy: { updatedAt: 'desc' }
    });
    
    res.status(200).json(inventory);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const getInventoryItem = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const item = await prisma.inventoryItem.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!item) {
      return res.status(404).json({ message: 'Inventory item not found' });
    }
    
    res.status(200).json(item);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const createInventoryItem = async (req, res) => {
  try {
    const { name, description, sku, price, quantity, lowStockThreshold, images } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if SKU already exists
    if (sku) {
      const existingItem = await prisma.inventoryItem.findUnique({
        where: { sku }
      });
      
      if (existingItem) {
        return res.status(400).json({ message: 'SKU already exists' });
      }
    }
    
    const item = await prisma.inventoryItem.create({
      data: {
        name,
        description,
        sku,
        price,
        quantity,
        lowStockThreshold,
        images: images || [],
        businessId: business.id
      }
    });
    
    res.status(201).json(item);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const updateInventoryItem = async (req, res) => {
  try {
    const { id } = req.params;
    const { name, description, sku, price, quantity, lowStockThreshold, images } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if item exists and belongs to this business
    const existingItem = await prisma.inventoryItem.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!existingItem) {
      return res.status(404).json({ message: 'Inventory item not found' });
    }
    
    // Check if SKU already exists (if changing SKU)
    if (sku && sku !== existingItem.sku) {
      const skuExists = await prisma.inventoryItem.findUnique({
        where: { sku }
      });
      
      if (skuExists) {
        return res.status(400).json({ message: 'SKU already exists' });
      }
    }
    
    const updatedItem = await prisma.inventoryItem.update({
      where: { id },
      data: {
        name,
        description,
        sku,
        price,
        quantity,
        lowStockThreshold,
        images
      }
    });
    
    res.status(200).json(updatedItem);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const deleteInventoryItem = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if item exists and belongs to this business
    const existingItem = await prisma.inventoryItem.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!existingItem) {
      return res.status(404).json({ message: 'Inventory item not found' });
    }
    
    await prisma.inventoryItem.delete({
      where: { id }
    });
    
    res.status(200).json({ message: 'Inventory item deleted successfully' });
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const getLowStockItems = async (req, res) => {
  try {
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const lowStockItems = await prisma.inventoryItem.findMany({
      where: {
        businessId: business.id,
        quantity: {
          lte: prisma.inventoryItem.fields.lowStockThreshold
        }
      },
      orderBy: { quantity: 'asc' }
    });
    
    res.status(200).json(lowStockItems);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  getInventory,
  getInventoryItem,
  createInventoryItem,
  updateInventoryItem,
  deleteInventoryItem,
  getLowStockItems
};
```

Create `backend/routes/inventory.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getInventory,
  getInventoryItem,
  createInventoryItem,
  updateInventoryItem,
  deleteInventoryItem,
  getLowStockItems
} = require('../controllers/inventoryController');

router.get('/', auth, getInventory);
router.get('/low-stock', auth, getLowStockItems);
router.get('/:id', auth, getInventoryItem);
router.post('/', auth, createInventoryItem);
router.put('/:id', auth, updateInventoryItem);
router.delete('/:id', auth, deleteInventoryItem);

module.exports = router;
```

### 3.8 Order Controller

Create `backend/controllers/orderController.js`:

```javascript
const prisma = require('../prisma/client');

const getOrders = async (req, res) => {
  try {
    const { customerId } = req.query;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    let whereClause = { businessId: business.id };
    
    if (customerId) {
      whereClause.customerId = customerId;
    }
    
    const orders = await prisma.order.findMany({
      where: whereClause,
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        },
        items: {
          include: {
            inventoryItem: true
          }
        }
      },
      orderBy: { createdAt: 'desc' }
    });
    
    res.status(200).json(orders);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const getOrder = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    const order = await prisma.order.findFirst({
      where: {
        id,
        businessId: business.id
      },
      include: {
        customer: true,
        items: {
          include: {
            inventoryItem: true
          }
        }
      }
    });
    
    if (!order) {
      return res.status(404).json({ message: 'Order not found' });
    }
    
    res.status(200).json(order);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const createOrder = async (req, res) => {
  try {
    const { customerId, items } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if customer exists and belongs to this business
    const customer = await prisma.customer.findFirst({
      where: {
        id: customerId,
        businessId: business.id
      }
    });
    
    if (!customer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    // Calculate total and validate items
    let total = 0;
    const orderItems = [];
    
    for (const item of items) {
      const inventoryItem = await prisma.inventoryItem.findFirst({
        where: {
          id: item.inventoryItemId,
          businessId: business.id
        }
      });
      
      if (!inventoryItem) {
        return res.status(404).json({ message: `Inventory item with ID ${item.inventoryItemId} not found` });
      }
      
      if (inventoryItem.quantity < item.quantity) {
        return res.status(400).json({ message: `Not enough stock for item ${inventoryItem.name}` });
      }
      
      const itemTotal = inventoryItem.price * item.quantity;
      total += itemTotal;
      
      orderItems.push({
        inventoryItemId: item.inventoryItemId,
        quantity: item.quantity,
        price: inventoryItem.price
      });
    }
    
    // Create order with items in a transaction
    const result = await prisma.$transaction(async (prisma) => {
      // Create order
      const order = await prisma.order.create({
        data: {
          total,
          customerId,
          businessId: business.id
        }
      });
      
      // Create order items
      for (const item of orderItems) {
        await prisma.orderItem.create({
          data: {
            orderId: order.id,
            inventoryItemId: item.inventoryItemId,
            quantity: item.quantity,
            price: item.price
          }
        });
        
        // Update inventory quantity
        await prisma.inventoryItem.update({
          where: { id: item.inventoryItemId },
          data: {
            quantity: {
              decrement: item.quantity
            }
          }
        });
      }
      
      return order;
    });
    
    // Get the complete order with items
    const completeOrder = await prisma.order.findUnique({
      where: { id: result.id },
      include: {
        customer: true,
        items: {
          include: {
            inventoryItem: true
          }
        }
      }
    });
    
    res.status(201).json(completeOrder);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const updateOrderStatus = async (req, res) => {
  try {
    const { id } = req.params;
    const { status } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if order exists and belongs to this business
    const existingOrder = await prisma.order.findFirst({
      where: {
        id,
        businessId: business.id
      }
    });
    
    if (!existingOrder) {
      return res.status(404).json({ message: 'Order not found' });
    }
    
    const updatedOrder = await prisma.order.update({
      where: { id },
      data: { status },
      include: {
        customer: true,
        items: {
          include: {
            inventoryItem: true
          }
        }
      }
    });
    
    res.status(200).json(updatedOrder);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const deleteOrder = async (req, res) => {
  try {
    const { id } = req.params;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if order exists and belongs to this business
    const existingOrder = await prisma.order.findFirst({
      where: {
        id,
        businessId: business.id
      },
      include: {
        items: true
      }
    });
    
    if (!existingOrder) {
      return res.status(404).json({ message: 'Order not found' });
    }
    
    // Use a transaction to delete order and restore inventory
    await prisma.$transaction(async (prisma) => {
      // Restore inventory quantities
      for (const item of existingOrder.items) {
        await prisma.inventoryItem.update({
          where: { id: item.inventoryItemId },
          data: {
            quantity: {
              increment: item.quantity
            }
          }
        });
      }
      
      // Delete order items
      await prisma.orderItem.deleteMany({
        where: { orderId: id }
      });
      
      // Delete order
      await prisma.order.delete({
        where: { id }
      });
    });
    
    res.status(200).json({ message: 'Order deleted successfully' });
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

module.exports = {
  getOrders,
  getOrder,
  createOrder,
  updateOrderStatus,
  deleteOrder
};
```

Create `backend/routes/order.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getOrders,
  getOrder,
  createOrder,
  updateOrderStatus,
  deleteOrder
} = require('../controllers/orderController');

router.get('/', auth, getOrders);
router.get('/:id', auth, getOrder);
router.post('/', auth, createOrder);
router.put('/:id/status', auth, updateOrderStatus);
router.delete('/:id', auth, deleteOrder);

module.exports = router;
```

## 4. Frontend Implementation

### 4.1 Setup React with ShadCN UI

```bash
cd frontend
npx shadcn-ui@latest init
```

### 4.2 Project Structure

Create the following folder structure:
```
frontend/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── business/
│   │   ├── customers/
│   │   ├── inventory/
│   │   ├── messages/
│   │   ├── orders/
│   │   └── ui/
│   ├── context/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   └── utils/
```

### 4.3 Authentication Context

Create `frontend/src/context/AuthContext.js`:

```javascript
import React, { createContext, useContext, useState, useEffect } from 'react';
import axios from 'axios';

const AuthContext = createContext();

export const useAuth = () => {
  return useContext(AuthContext);
};

export const AuthProvider = ({ children }) => {
  const [currentUser, setCurrentUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [loading, setLoading] = useState(true);

  // Set up axios defaults
  useEffect(() => {
    if (token) {
      axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
    } else {
      delete axios.defaults.headers.common['Authorization'];
    }
  }, [token]);

  // Check if token is valid on app load
  useEffect(() => {
    const verifyToken = async () => {
      if (token) {
        try {
          const response = await axios.get('/api/auth/verify');
          setCurrentUser(response.data.user);
        } catch (error) {
          console.error('Token verification failed:', error);
          localStorage.removeItem('token');
          setToken(null);
        }
      }
      setLoading(false);
    };

    verifyToken();
  }, [token]);

  const login = async (email, password) => {
    try {
      const response = await axios.post('/api/auth/login', { email, password });
      const { token, user } = response.data;
      
      localStorage.setItem('token', token);
      setToken(token);
      setCurrentUser(user);
      
      return { success: true };
    } catch (error) {
      return { 
        success: false, 
        message: error.response?.data?.message || 'Login failed' 
      };
    }
  };

  const register = async (email, password, name) => {
    try {
      const response = await axios.post('/api/auth/register', { email, password, name });
      const { token, user } = response.data;
      
      localStorage.setItem('token', token);
      setToken(token);
      setCurrentUser(user);
      
      return { success: true };
    } catch (error) {
      return { 
        success: false, 
        message: error.response?.data?.message || 'Registration failed' 
      };
    }
  };

  const logout = () => {
    localStorage.removeItem('token');
    setToken(null);
    setCurrentUser(null);
  };

  const value = {
    currentUser,
    token,
    login,
    register,
    logout,
    loading
  };

  return (
    <AuthContext.Provider value={value}>
      {!loading && children}
    </AuthContext.Provider>
  );
};
```

### 4.4 API Service

Create `frontend/src/services/api.js`:

```javascript
import axios from 'axios';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000/api';

// Auth API
export const authAPI = {
  login: (credentials) => axios.post(`${API_URL}/auth/login`, credentials),
  register: (userData) => axios.post(`${API_URL}/auth/register`, userData),
  verify: () => axios.get(`${API_URL}/auth/verify`)
};

// Business API
export const businessAPI = {
  getBusiness: () => axios.get(`${API_URL}/business`),
  createBusiness: (businessData) => axios.post(`${API_URL}/business`, businessData),
  updateBusiness: (businessData) => axios.put(`${API_URL}/business`, businessData),
  updateSocialConnections: (connections) => axios.put(`${API_URL}/business/social`, connections)
};

// Customer API
export const customerAPI = {
  getCustomers: () => axios.get(`${API_URL}/customers`),
  getCustomer: (id) => axios.get(`${API_URL}/customers/${id}`),
  createCustomer: (customerData) => axios.post(`${API_URL}/customers`, customerData),
  updateCustomer: (id, customerData) => axios.put(`${API_URL}/customers/${id}`, customerData),
  deleteCustomer: (id) => axios.delete(`${API_URL}/customers/${id}`)
};

// Message API
export const messageAPI = {
  getMessages: (customerId) => axios.get(`${API_URL}/messages${customerId ? `?customerId=${customerId}` : ''}`),
  sendMessage: (messageData) => axios.post(`${API_URL}/messages/send`, messageData),
  receiveMessage: (messageData) => axios.post(`${API_URL}/messages/receive`, messageData)
};

// Inventory API
export const inventoryAPI = {
  getInventory: () => axios.get(`${API_URL}/inventory`),
  getInventoryItem: (id) => axios.get(`${API_URL}/inventory/${id}`),
  createInventoryItem: (itemData) => axios.post(`${API_URL}/inventory`, itemData),
  updateInventoryItem: (id, itemData) => axios.put(`${API_URL}/inventory/${id}`, itemData),
  deleteInventoryItem: (id) => axios.delete(`${API_URL}/inventory/${id}`),
  getLowStockItems: () => axios.get(`${API_URL}/inventory/low-stock`)
};

// Order API
export const orderAPI = {
  getOrders: (customerId) => axios.get(`${API_URL}/orders${customerId ? `?customerId=${customerId}` : ''}`),
  getOrder: (id) => axios.get(`${API_URL}/orders/${id}`),
  createOrder: (orderData) => axios.post(`${API_URL}/orders`, orderData),
  updateOrderStatus: (id, status) => axios.put(`${API_URL}/orders/${id}/status`, { status }),
  deleteOrder: (id) => axios.delete(`${API_URL}/orders/${id}`)
};
```

### 4.5 Authentication Components

Create `frontend/src/components/auth/Login.js`:

```javascript
import React, { useState } from 'react';
import { useAuth } from '../../context/AuthContext';
import { Button } from '../ui/button';
import { Input } from '../ui/input';
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '../ui/card';

const Login = ({ onToggleMode }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { login } = useAuth();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    const result = await login(email, password);
    
    if (!result.success) {
      setError(result.message);
    }
    
    setLoading(false);
  };

  return (
    <Card className="w-full max-w-md mx-auto">
      <CardHeader>
        <CardTitle>Login</CardTitle>
        <CardDescription>
          Enter your credentials to access your CRM dashboard
        </CardDescription>
      </CardHeader>
      <form onSubmit={handleSubmit}>
        <CardContent className="space-y-4">
          {error && (
            <div className="bg-red-50 text-red-500 p-3 rounded-md">
              {error}
            </div>
          )}
          <div className="space-y-2">
            <label htmlFor="email">Email</label>
            <Input
              id="email"
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
            />
          </div>
          <div className="space-y-2">
            <label htmlFor="password">Password</label>
            <Input
              id="password"
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
            />
          </div>
        </CardContent>
        <CardFooter className="flex flex-col space-y-4">
          <Button type="submit" className="w-full" disabled={loading}>
            {loading ? 'Logging in...' : 'Login'}
          </Button>
          <div className="text-center text-sm">
            Don't have an account?{' '}
            <button
              type="button"
              onClick={onToggleMode}
              className="text-blue-600 hover:underline"
            >
              Register
            </button>
          </div>
        </CardFooter>
      </form>
    </Card>
  );
};

export default Login;
```

Create `frontend/src/components/auth/Register.js`:

```javascript
import React, { useState } from 'react';
import { useAuth } from '../../context/AuthContext';
import { Button } from '../ui/button';
import { Input } from '../ui/input';
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '../ui/card';

const Register = ({ onToggleMode }) => {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const { register } = useAuth();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    
    if (password !== confirmPassword) {
      setError('Passwords do not match');
      return;
    }
    
    setLoading(true);

    const result = await register(email, password, name);
    
    if (!result.success) {
      setError(result.message);
    }
    
    setLoading(false);
  };

  return (
    <Card className="w-full max-w-md mx-auto">
      <CardHeader>
        <CardTitle>Register</CardTitle>
        <CardDescription>
          Create a new account to access your CRM dashboard
        </CardDescription>
      </CardHeader>
      <form onSubmit={handleSubmit}>
        <CardContent className="space-y-4">
          {error && (
            <div className="bg-red-50 text-red-500 p-3 rounded-md">
              {error}
            </div>
          )}
          <div className="space-y-2">
            <label htmlFor="name">Name</label>
            <Input
              id="name"
              type="text"
              value={name}
              onChange={(e) => setName(e.target.value)}
              required
            />
          </div>
          <div className="space-y-2">
            <label htmlFor="email">Email</label>
            <Input
              id="email"
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
            />
          </div>
          <div className="space-y-2">
            <label htmlFor="password">Password</label>
            <Input
              id="password"
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
            />
          </div>
          <div className="space-y-2">
            <label htmlFor="confirmPassword">Confirm Password</label>
            <Input
              id="confirmPassword"
              type="password"
              value={confirmPassword}
              onChange={(e) => setConfirmPassword(e.target.value)}
              required
            />
          </div>
        </CardContent>
        <CardFooter className="flex flex-col space-y-4">
          <Button type="submit" className="w-full" disabled={loading}>
            {loading ? 'Creating account...' : 'Register'}
          </Button>
          <div className="text-center text-sm">
            Already have an account?{' '}
            <button
              type="button"
              onClick={onToggleMode}
              className="text-blue-600 hover:underline"
            >
              Login
            </button>
          </div>
        </CardFooter>
      </form>
    </Card>
  );
};

export default Register;
```

### 4.6 Dashboard Layout

Create `frontend/src/components/layout/DashboardLayout.js`:

```javascript
import React, { useState } from 'react';
import { Link, useLocation } from 'react-router-dom';
import { useAuth } from '../../context/AuthContext';
import { Button } from '../ui/button';
import { 
  Home, 
  Users, 
  MessageSquare, 
  Package, 
  ShoppingCart, 
  Settings, 
  LogOut,
  Menu,
  X
} from 'lucide-react';

const DashboardLayout = ({ children }) => {
  const [sidebarOpen, setSidebarOpen] = useState(false);
  const location = useLocation();
  const { currentUser, logout } = useAuth();

  const navigation = [
    { name: 'Dashboard', href: '/dashboard', icon: Home },
    { name: 'Customers', href: '/customers', icon: Users },
    { name: 'Messages', href: '/messages', icon: MessageSquare },
    { name: 'Inventory', href: '/inventory', icon: Package },
    { name: 'Orders', href: '/orders', icon: ShoppingCart },
    { name: 'Settings', href: '/settings', icon: Settings },
  ];

  const handleLogout = () => {
    logout();
  };

  return (
    <div className="flex h-screen bg-gray-50">
      {/* Mobile sidebar */}
      <div className={`fixed inset-0 z-40 lg:hidden ${sidebarOpen ? 'block' : 'hidden'}`}>
        <div className="fixed inset-0 bg-gray-600 bg-opacity-75" onClick={() => setSidebarOpen(false)}></div>
        <div className="fixed inset-y-0 left-0 flex w-64 flex-col bg-white">
          <div className="flex h-16 items-center justify-between px-4">
            <h1 className="text-xl font-bold">Social CRM</h1>
            <Button variant="ghost" size="sm" onClick={() => setSidebarOpen(false)}>
              <X className="h-6 w-6" />
            </Button>
          </div>
          <nav className="flex-1 space-y-1 px-2 py-4">
            {navigation.map((item) => (
              <Link
                key={item.name}
                to={item.href}
                className={`group flex items-center px-2 py-2 text-sm font-medium rounded-md ${
                  location.pathname === item.href
                    ? 'bg-blue-100 text-blue-700'
                    : 'text-gray-700 hover:bg-gray-100 hover:text-gray-900'
                }`}
                onClick={() => setSidebarOpen(false)}
              >
                <item.icon className="mr-3 h-5 w-5 flex-shrink-0" />
                {item.name}
              </Link>
            ))}
          </nav>
          <div className="flex flex-shrink-0 border-t border-gray-200 p-4">
            <Button
              variant="ghost"
              className="w-full justify-start"
              onClick={handleLogout}
            >
              <LogOut className="mr-3 h-5 w-5" />
              Logout
            </Button>
          </div>
        </div>
      </div>

      {/* Desktop sidebar */}
      <div className="hidden lg:flex lg:flex-shrink-0">
        <div className="flex w-64 flex-col">
          <div className="flex h-16 items-center px-4 border-b border-gray-200">
            <h1 className="text-xl font-bold">Social CRM</h1>
          </div>
          <div className="flex flex-1 flex-col overflow-y-auto border-r border-gray-200 bg-white pt-5 pb-4">
            <nav className="mt-5 flex-1 space-y-1 px-2">
              {navigation.map((item) => (
                <Link
                  key={item.name}
                  to={item.href}
                  className={`group flex items-center px-2 py-2 text-sm font-medium rounded-md ${
                    location.pathname === item.href
                      ? 'bg-blue-100 text-blue-700'
                      : 'text-gray-700 hover:bg-gray-100 hover:text-gray-900'
                  }`}
                >
                  <item.icon className="mr-3 h-5 w-5 flex-shrink-0" />
                  {item.name}
                </Link>
              ))}
            </nav>
            <div className="flex flex-shrink-0 border-t border-gray-200 p-4">
              <div className="group block w-full flex-shrink-0">
                <div className="flex items-center">
                  <div className="ml-3 flex-1">
                    <p className="text-sm font-medium text-gray-700">{currentUser?.name}</p>
                    <p className="text-xs text-gray-500">{currentUser?.email}</p>
                  </div>
                  <Button
                    variant="ghost"
                    size="sm"
                    onClick={handleLogout}
                  >
                    <LogOut className="h-5 w-5" />
                  </Button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      {/* Main content */}
      <div className="flex flex-1 flex-col overflow-hidden">
        {/* Mobile header */}
        <div className="lg:hidden flex h-16 items-center border-b border-gray-200 bg-white px-4">
          <Button variant="ghost" size="sm" onClick={() => setSidebarOpen(true)}>
            <Menu className="h-6 w-6" />
          </Button>
          <h1 className="ml-2 text-xl font-bold">Social CRM</h1>
        </div>

        {/* Page content */}
        <main className="flex-1 overflow-y-auto bg-gray-50 p-4 lg:p-8">
          {children}
        </main>
      </div>
    </div>
  );
};

export default DashboardLayout;
```

### 4.7 Dashboard Page

Create `frontend/src/pages/Dashboard.js`:

```javascript
import React, { useState, useEffect } from 'react';
import { useAuth } from '../context/AuthContext';
import { businessAPI, customerAPI, messageAPI, inventoryAPI, orderAPI } from '../services/api';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { Button } from '../components/ui/button';
import { 
  Users, 
  MessageSquare, 
  Package, 
  ShoppingCart, 
  TrendingUp,
  Plus,
  ArrowRight
} from 'lucide-react';

const Dashboard = () => {
  const { currentUser } = useAuth();
  const [business, setBusiness] = useState(null);
  const [stats, setStats] = useState({
    customers: 0,
    messages: 0,
    inventoryItems: 0,
    orders: 0,
    lowStockItems: 0
  });
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchData = async () => {
      try {
        // Get business data
        const businessRes = await businessAPI.getBusiness();
        setBusiness(businessRes.data);
        
        // Get customers count
        const customersRes = await customerAPI.getCustomers();
        const customersCount = customersRes.data.length;
        
        // Get messages count
        const messagesRes = await messageAPI.getMessages();
        const messagesCount = messagesRes.data.length;
        
        // Get inventory count
        const inventoryRes = await inventoryAPI.getInventory();
        const inventoryCount = inventoryRes.data.length;
        
        // Get orders count
        const ordersRes = await orderAPI.getOrders();
        const ordersCount = ordersRes.data.length;
        
        // Get low stock items count
        const lowStockRes = await inventoryAPI.getLowStockItems();
        const lowStockCount = lowStockRes.data.length;
        
        setStats({
          customers: customersCount,
          messages: messagesCount,
          inventoryItems: inventoryCount,
          orders: ordersCount,
          lowStockItems: lowStockCount
        });
      } catch (error) {
        console.error('Error fetching dashboard data:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, []);

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading...</div>;
  }

  if (!business) {
    return (
      <div className="max-w-3xl mx-auto">
        <div className="text-center mb-8">
          <h1 className="text-3xl font-bold text-gray-900 mb-2">Welcome to Social CRM</h1>
          <p className="text-gray-600">Let's get started by setting up your business profile</p>
        </div>
        
        <Card>
          <CardHeader>
            <CardTitle>Create Your Business Profile</CardTitle>
            <CardDescription>
              Enter your business information to get started with managing customers, messages, and inventory.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <Button asChild>
              <a href="/settings">Set Up Business Profile</a>
            </Button>
          </CardContent>
        </Card>
      </div>
    );
  }

  return (
    <div>
      <div className="mb-8">
        <h1 className="text-3xl font-bold text-gray-900">Dashboard</h1>
        <p className="text-gray-600">
          Welcome back, {currentUser?.name}! Here's what's happening with your business.
        </p>
      </div>

      {/* Stats cards */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4 mb-8">
        <Card>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">Customers</CardTitle>
            <Users className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stats.customers}</div>
            <p className="text-xs text-muted-foreground">
              Total customers
            </p>
          </CardContent>
        </Card>
        
        <Card>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">Messages</CardTitle>
            <MessageSquare className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stats.messages}</div>
            <p className="text-xs text-muted-foreground">
              Total messages
            </p>
          </CardContent>
        </Card>
        
        <Card>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">Inventory</CardTitle>
            <Package className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stats.inventoryItems}</div>
            <p className="text-xs text-muted-foreground">
              Total products
            </p>
          </CardContent>
        </Card>
        
        <Card>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">Orders</CardTitle>
            <ShoppingCart className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stats.orders}</div>
            <p className="text-xs text-muted-foreground">
              Total orders
            </p>
          </CardContent>
        </Card>
        
        <Card>
          <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
            <CardTitle className="text-sm font-medium">Low Stock</CardTitle>
            <TrendingUp className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stats.lowStockItems}</div>
            <p className="text-xs text-muted-foreground">
              Items to restock
            </p>
          </CardContent>
        </Card>
      </div>

      {/* Quick actions */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
        <Card className="cursor-pointer hover:shadow-md transition-shadow">
          <CardHeader>
            <CardTitle className="text-lg">Add Customer</CardTitle>
            <CardDescription>
              Add a new customer to your CRM
            </CardDescription>
          </CardHeader>
          <CardContent>
            <Button className="w-full">
              <Plus className="mr-2 h-4 w-4" /> Add Customer
            </Button>
          </CardContent>
        </Card>
        
        <Card className="cursor-pointer hover:shadow-md transition-shadow">
          <CardHeader>
            <CardTitle className="text-lg">Send Message</CardTitle>
            <CardDescription>
              Send a message to your customers
            </CardDescription>
          </CardHeader>
          <CardContent>
            <Button className="w-full">
              <MessageSquare className="mr-2 h-4 w-4" /> Send Message
            </Button>
          </CardContent>
        </Card>
        
        <Card className="cursor-pointer hover:shadow-md transition-shadow">
          <CardHeader>
            <CardTitle className="text-lg">Add Product</CardTitle>
            <CardDescription>
              Add a new product to your inventory
            </CardDescription>
          </CardHeader>
          <CardContent>
            <Button className="w-full">
              <Plus className="mr-2 h-4 w-4" /> Add Product
            </Button>
          </CardContent>
        </Card>
        
        <Card className="cursor-pointer hover:shadow-md transition-shadow">
          <CardHeader>
            <CardTitle className="text-lg">Create Order</CardTitle>
            <CardDescription>
              Create a new order for a customer
            </CardDescription>
          </CardHeader>
          <CardContent>
            <Button className="w-full">
              <Plus className="mr-2 h-4 w-4" /> Create Order
            </Button>
          </CardContent>
        </Card>
      </div>

      {/* Business info */}
      <Card>
        <CardHeader>
          <CardTitle>Business Information</CardTitle>
          <CardDescription>
            Your business profile and connected social media accounts
          </CardDescription>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <h3 className="text-lg font-semibold mb-2">{business.name}</h3>
              <p className="text-gray-600 mb-2">{business.description}</p>
              <p className="text-sm text-gray-500">
                {business.phone && <span>Phone: {business.phone}</span>}
                {business.email && <span> | Email: {business.email}</span>}
              </p>
              {business.address && <p className="text-sm text-gray-500 mt-1">Address: {business.address}</p>}
            </div>
            <div>
              <h3 className="text-lg font-semibold mb-2">Connected Platforms</h3>
              <div className="space-y-2">
                <div className="flex items-center">
                  <div className={`w-3 h-3 rounded-full mr-2 ${business.whatsappConnected ? 'bg-green-500' : 'bg-gray-300'}`}></div>
                  <span>WhatsApp {business.whatsappConnected ? 'Connected' : 'Not Connected'}</span>
                </div>
                <div className="flex items-center">
                  <div className={`w-3 h-3 rounded-full mr-2 ${business.tiktokConnected ? 'bg-green-500' : 'bg-gray-300'}`}></div>
                  <span>TikTok {business.tiktokConnected ? 'Connected' : 'Not Connected'}</span>
                </div>
                <div className="flex items-center">
                  <div className={`w-3 h-3 rounded-full mr-2 ${business.facebookConnected ? 'bg-green-500' : 'bg-gray-300'}`}></div>
                  <span>Facebook {business.facebookConnected ? 'Connected' : 'Not Connected'}</span>
                </div>
                <div className="flex items-center">
                  <div className={`w-3 h-3 rounded-full mr-2 ${business.instagramConnected ? 'bg-green-500' : 'bg-gray-300'}`}></div>
                  <span>Instagram {business.instagramConnected ? 'Connected' : 'Not Connected'}</span>
                </div>
              </div>
              <Button className="mt-4" asChild>
                <a href="/settings">
                  Manage Connections <ArrowRight className="ml-2 h-4 w-4" />
                </a>
              </Button>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>
  );
};

export default Dashboard;
```

### 4.8 Customers Page

Create `frontend/src/pages/Customers.js`:

```javascript
import React, { useState, useEffect } from 'react';
import { Link } from 'react-router-dom';
import { customerAPI } from '../services/api';
import { Button } from '../components/ui/button';
import { Input } from '../components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { 
  Plus, 
  Search, 
  User, 
  MessageSquare, 
  Phone,
  Mail,
  MoreHorizontal,
  Edit,
  Trash2
} from 'lucide-react';

const Customers = () => {
  const [customers, setCustomers] = useState([]);
  const [filteredCustomers, setFilteredCustomers] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [loading, setLoading] = useState(true);
  const [showDropdown, setShowDropdown] = useState(null);

  useEffect(() => {
    const fetchCustomers = async () => {
      try {
        const response = await customerAPI.getCustomers();
        setCustomers(response.data);
        setFilteredCustomers(response.data);
      } catch (error) {
        console.error('Error fetching customers:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchCustomers();
  }, []);

  useEffect(() => {
    if (searchTerm === '') {
      setFilteredCustomers(customers);
    } else {
      const filtered = customers.filter(customer =>
        customer.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        customer.email?.toLowerCase().includes(searchTerm.toLowerCase()) ||
        customer.phone?.includes(searchTerm)
      );
      setFilteredCustomers(filtered);
    }
  }, [searchTerm, customers]);

  const handleDeleteCustomer = async (id) => {
    if (window.confirm('Are you sure you want to delete this customer?')) {
      try {
        await customerAPI.deleteCustomer(id);
        setCustomers(customers.filter(customer => customer.id !== id));
        setShowDropdown(null);
      } catch (error) {
        console.error('Error deleting customer:', error);
      }
    }
  };

  const toggleDropdown = (id) => {
    setShowDropdown(showDropdown === id ? null : id);
  };

  const formatDate = (dateString) => {
    const options = { year: 'numeric', month: 'short', day: 'numeric' };
    return new Date(dateString).toLocaleDateString(undefined, options);
  };

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading customers...</div>;
  }

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <div>
          <h1 className="text-3xl font-bold text-gray-900">Customers</h1>
          <p className="text-gray-600">Manage your customer database</p>
        </div>
        <Button asChild>
          <Link to="/customers/new">
            <Plus className="mr-2 h-4 w-4" /> Add Customer
          </Link>
        </Button>
      </div>

      <Card className="mb-6">
        <CardHeader>
          <CardTitle>Search Customers</CardTitle>
          <CardDescription>
            Find customers by name, email, or phone number
          </CardDescription>
        </CardHeader>
        <CardContent>
          <div className="relative">
            <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
            <Input
              type="text"
              placeholder="Search customers..."
              className="pl-10"
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
            />
          </div>
        </CardContent>
      </Card>

      {filteredCustomers.length === 0 ? (
        <Card>
          <CardContent className="flex flex-col items-center justify-center py-12">
            <User className="h-12 w-12 text-gray-400 mb-4" />
            <h3 className="text-lg font-medium text-gray-900 mb-2">No customers found</h3>
            <p className="text-gray-500 mb-4">
              {searchTerm ? 'No customers match your search.' : 'Get started by adding your first customer.'}
            </p>
            {!searchTerm && (
              <Button asChild>
                <Link to="/customers/new">
                  <Plus className="mr-2 h-4 w-4" /> Add Customer
                </Link>
              </Button>
            )}
          </CardContent>
        </Card>
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          {filteredCustomers.map((customer) => (
            <Card key={customer.id} className="overflow-hidden">
              <CardHeader className="pb-3">
                <div className="flex justify-between items-start">
                  <div className="flex items-center">
                    <div className="bg-blue-100 p-2 rounded-full mr-3">
                      <User className="h-5 w-5 text-blue-600" />
                    </div>
                    <div>
                      <CardTitle className="text-lg">{customer.name}</CardTitle>
                      <CardDescription>
                        Added on {formatDate(customer.createdAt)}
                      </CardDescription>
                    </div>
                  </div>
                  <div className="relative">
                    <Button 
                      variant="ghost" 
                      size="sm"
                      onClick={() => toggleDropdown(customer.id)}
                    >
                      <MoreHorizontal className="h-4 w-4" />
                    </Button>
                    {showDropdown === customer.id && (
                      <div className="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-10">
                        <Link 
                          to={`/customers/${customer.id}/edit`}
                          className="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 flex items-center"
                          onClick={() => setShowDropdown(null)}
                        >
                          <Edit className="mr-2 h-4 w-4" /> Edit
                        </Link>
                        <Link 
                          to={`/messages?customerId=${customer.id}`}
                          className="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 flex items-center"
                          onClick={() => setShowDropdown(null)}
                        >
                          <MessageSquare className="mr-2 h-4 w-4" /> Send Message
                        </Link>
                        <button 
                          className="block w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-gray-100 flex items-center"
                          onClick={() => handleDeleteCustomer(customer.id)}
                        >
                          <Trash2 className="mr-2 h-4 w-4" /> Delete
                        </button>
                      </div>
                    )}
                  </div>
                </div>
              </CardHeader>
              <CardContent>
                <div className="space-y-2">
                  {customer.email && (
                    <div className="flex items-center text-sm text-gray-600">
                      <Mail className="mr-2 h-4 w-4" />
                      {customer.email}
                    </div>
                  )}
                  {customer.phone && (
                    <div className="flex items-center text-sm text-gray-600">
                      <Phone className="mr-2 h-4 w-4" />
                      {customer.phone}
                    </div>
                  )}
                  
                  {customer.messages && customer.messages.length > 0 && (
                    <div className="pt-2 mt-2 border-t border-gray-200">
                      <p className="text-sm text-gray-500 mb-1">Last message:</p>
                      <p className="text-sm truncate">
                        {customer.messages[0].content}
                      </p>
                      <p className="text-xs text-gray-400 mt-1">
                        {formatDate(customer.messages[0].createdAt)}
                      </p>
                    </div>
                  )}
                  
                  {customer.orders && customer.orders.length > 0 && (
                    <div className="pt-2 mt-2 border-t border-gray-200">
                      <p className="text-sm text-gray-500 mb-1">
                        {customer.orders.length} order{customer.orders.length !== 1 ? 's' : ''}
                      </p>
                      {customer.orders[0] && (
                        <p className="text-sm">
                          Last: ${customer.orders[0].total.toFixed(2)} on {formatDate(customer.orders[0].createdAt)}
                        </p>
                      )}
                    </div>
                  )}
                </div>
                
                <div className="mt-4 flex space-x-2">
                  <Button asChild variant="outline" className="flex-1">
                    <Link to={`/customers/${customer.id}`}>
                      View Details
                    </Link>
                  </Button>
                  <Button asChild className="flex-1">
                    <Link to={`/messages?customerId=${customer.id}`}>
                      <MessageSquare className="mr-2 h-4 w-4" /> Message
                    </Link>
                  </Button>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </div>
  );
};

export default Customers;
```

### 4.9 Messages Page

Create `frontend/src/pages/Messages.js`:

```javascript
import React, { useState, useEffect, useRef } from 'react';
import { useLocation } from 'react-router-dom';
import { customerAPI, messageAPI } from '../services/api';
import { Button } from '../components/ui/button';
import { Input } from '../components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { 
  Send, 
  Search, 
  User, 
  MessageSquare,
  Phone,
  Mail,
  ArrowLeft,
  Paperclip,
  Smile
} from 'lucide-react';

const Messages = () => {
  const location = useLocation();
  const searchParams = new URLSearchParams(location.search);
  const customerIdParam = searchParams.get('customerId');
  
  const [customers, setCustomers] = useState([]);
  const [messages, setMessages] = useState([]);
  const [selectedCustomer, setSelectedCustomer] = useState(null);
  const [newMessage, setNewMessage] = useState('');
  const [loading, setLoading] = useState(true);
  const [sending, setSending] = useState(false);
  const messagesEndRef = useRef(null);

  useEffect(() => {
    const fetchCustomers = async () => {
      try {
        const response = await customerAPI.getCustomers();
        setCustomers(response.data);
        
        // If customerId is provided in URL, select that customer
        if (customerIdParam) {
          const customer = response.data.find(c => c.id === customerIdParam);
          if (customer) {
            setSelectedCustomer(customer);
          }
        }
      } catch (error) {
        console.error('Error fetching customers:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchCustomers();
  }, [customerIdParam]);

  useEffect(() => {
    const fetchMessages = async () => {
      if (selectedCustomer) {
        try {
          const response = await messageAPI.getMessages(selectedCustomer.id);
          setMessages(response.data);
        } catch (error) {
          console.error('Error fetching messages:', error);
        }
      } else {
        setMessages([]);
      }
    };

    fetchMessages();
  }, [selectedCustomer]);

  useEffect(() => {
    // Scroll to bottom of messages
    scrollToBottom();
  }, [messages]);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  const handleSendMessage = async () => {
    if (!newMessage.trim() || !selectedCustomer) return;
    
    setSending(true);
    
    try {
      const response = await messageAPI.sendMessage({
        customerId: selectedCustomer.id,
        content: newMessage,
        platform: 'WHATSAPP' // Default platform, could be changed based on customer's preferred platform
      });
      
      setMessages([...messages, response.data]);
      setNewMessage('');
    } catch (error) {
      console.error('Error sending message:', error);
    } finally {
      setSending(false);
    }
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSendMessage();
    }
  };

  const formatDate = (dateString) => {
    const date = new Date(dateString);
    const today = new Date();
    
    if (date.toDateString() === today.toDateString()) {
      return date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }
    
    return date.toLocaleDateString([], { month: 'short', day: 'numeric' });
  };

  const groupMessagesByDate = (messages) => {
    const groups = {};
    
    messages.forEach(message => {
      const date = new Date(message.createdAt).toDateString();
      if (!groups[date]) {
        groups[date] = [];
      }
      groups[date].push(message);
    });
    
    return groups;
  };

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading messages...</div>;
  }

  return (
    <div className="flex h-[calc(100vh-8rem)]">
      {/* Customer list */}
      <div className="w-full md:w-1/3 border-r border-gray-200 flex flex-col">
        <div className="p-4 border-b border-gray-200">
          <h1 className="text-2xl font-bold text-gray-900 mb-2">Messages</h1>
          <div className="relative">
            <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
            <Input
              type="text"
              placeholder="Search customers..."
              className="pl-10"
            />
          </div>
        </div>
        
        <div className="flex-1 overflow-y-auto">
          {customers.length === 0 ? (
            <div className="flex flex-col items-center justify-center h-full p-4">
              <User className="h-12 w-12 text-gray-400 mb-4" />
              <h3 className="text-lg font-medium text-gray-900 mb-2">No customers</h3>
              <p className="text-gray-500 text-center mb-4">
                Add customers to start messaging them
              </p>
              <Button asChild>
                <a href="/customers/new">Add Customer</a>
              </Button>
            </div>
          ) : (
            customers.map(customer => (
              <div 
                key={customer.id}
                className={`p-4 border-b border-gray-200 cursor-pointer hover:bg-gray-50 ${
                  selectedCustomer?.id === customer.id ? 'bg-blue-50' : ''
                }`}
                onClick={() => setSelectedCustomer(customer)}
              >
                <div className="flex items-start">
                  <div className="bg-blue-100 p-2 rounded-full mr-3">
                    <User className="h-5 w-5 text-blue-600" />
                  </div>
                  <div className="flex-1 min-w-0">
                    <div className="flex justify-between items-baseline">
                      <h3 className="font-medium text-gray-900 truncate">{customer.name}</h3>
                      {customer.messages && customer.messages.length > 0 && (
                        <span className="text-xs text-gray-500">
                          {formatDate(customer.messages[0].createdAt)}
                        </span>
                      )}
                    </div>
                    
                    {customer.messages && customer.messages.length > 0 ? (
                      <p className="text-sm text-gray-500 truncate">
                        {customer.messages[0].direction === 'INCOMING' ? 'They: ' : 'You: '}
                        {customer.messages[0].content}
                      </p>
                    ) : (
                      <p className="text-sm text-gray-500">No messages yet</p>
                    )}
                    
                    <div className="flex items-center mt-1 text-xs text-gray-500">
                      {customer.phone && (
                        <div className="flex items-center mr-3">
                          <Phone className="h-3 w-3 mr-1" />
                          {customer.phone}
                        </div>
                      )}
                      {customer.email && (
                        <div className="flex items-center">
                          <Mail className="h-3 w-3 mr-1" />
                          {customer.email}
                        </div>
                      )}
                    </div>
                  </div>
                </div>
              </div>
            ))
          )}
        </div>
      </div>
      
      {/* Chat area */}
      <div className="hidden md:flex flex-col flex-1">
        {selectedCustomer ? (
          <>
            {/* Chat header */}
            <div className="p-4 border-b border-gray-200 flex items-center">
              <Button 
                variant="ghost" 
                size="sm" 
                className="md:hidden mr-2"
                onClick={() => setSelectedCustomer(null)}
              >
                <ArrowLeft className="h-4 w-4" />
              </Button>
              <div className="bg-blue-100 p-2 rounded-full mr-3">
                <User className="h-5 w-5 text-blue-600" />
              </div>
              <div>
                <h2 className="font-medium text-gray-900">{selectedCustomer.name}</h2>
                <div className="flex items-center text-xs text-gray-500">
                  {selectedCustomer.phone && (
                    <div className="flex items-center mr-3">
                      <Phone className="h-3 w-3 mr-1" />
                      {selectedCustomer.phone}
                    </div>
                  )}
                  {selectedCustomer.email && (
                    <div className="flex items-center">
                      <Mail className="h-3 w-3 mr-1" />
                      {selectedCustomer.email}
                    </div>
                  )}
                </div>
              </div>
            </div>
            
            {/* Messages */}
            <div className="flex-1 overflow-y-auto p-4 bg-gray-50">
              {messages.length === 0 ? (
                <div className="flex flex-col items-center justify-center h-full">
                  <MessageSquare className="h-12 w-12 text-gray-400 mb-4" />
                  <h3 className="text-lg font-medium text-gray-900 mb-2">No messages yet</h3>
                  <p className="text-gray-500 text-center">
                    Start a conversation with {selectedCustomer.name}
                  </p>
                </div>
              ) : (
                <div className="space-y-4">
                  {Object.entries(groupMessagesByDate(messages)).map(([date, dayMessages]) => (
                    <div key={date}>
                      <div className="text-center my-4">
                        <span className="bg-gray-200 text-gray-700 text-xs px-3 py-1 rounded-full">
                          {new Date(date).toLocaleDateString([], { weekday: 'long', month: 'long', day: 'numeric' })}
                        </span>
                      </div>
                      
                      {dayMessages.map(message => (
                        <div 
                          key={message.id}
                          className={`flex ${message.direction === 'OUTGOING' ? 'justify-end' : 'justify-start'}`}
                        >
                          <div 
                            className={`max-w-xs lg:max-w-md px-4 py-2 rounded-lg ${
                              message.direction === 'OUTGOING' 
                                ? 'bg-blue-500 text-white rounded-br-none' 
                                : 'bg-white border border-gray-200 rounded-bl-none'
                            }`}
                          >
                            <p>{message.content}</p>
                            <div className={`text-xs mt-1 ${
                              message.direction === 'OUTGOING' ? 'text-blue-100' : 'text-gray-500'
                            }`}>
                              {formatDate(message.createdAt)}
                            </div>
                          </div>
                        </div>
                      ))}
                    </div>
                  ))}
                  <div ref={messagesEndRef} />
                </div>
              )}
            </div>
            
            {/* Message input */}
            <div className="p-4 border-t border-gray-200 bg-white">
              <div className="flex items-center">
                <Button variant="ghost" size="sm" className="mr-1">
                  <Paperclip className="h-5 w-5 text-gray-500" />
                </Button>
                <Button variant="ghost" size="sm" className="mr-1">
                  <Smile className="h-5 w-5 text-gray-500" />
                </Button>
                <div className="flex-1 mx-2">
                  <Input
                    type="text"
                    placeholder="Type a message..."
                    value={newMessage}
                    onChange={(e) => setNewMessage(e.target.value)}
                    onKeyPress={handleKeyPress}
                    className="w-full"
                  />
                </div>
                <Button 
                  onClick={handleSendMessage} 
                  disabled={!newMessage.trim() || sending}
                >
                  <Send className="h-4 w-4" />
                </Button>
              </div>
            </div>
          </>
        ) : (
          <div className="flex flex-col items-center justify-center h-full p-4">
            <MessageSquare className="h-16 w-16 text-gray-400 mb-4" />
            <h3 className="text-xl font-medium text-gray-900 mb-2">Select a customer</h3>
            <p className="text-gray-500 text-center">
              Choose a customer from the list to start messaging
            </p>
          </div>
        )}
      </div>
    </div>
  );
};

export default Messages;
```

### 4.10 Inventory Page

Create `frontend/src/pages/Inventory.js`:

```javascript
import React, { useState, useEffect } from 'react';
import { Link } from 'react-router-dom';
import { inventoryAPI } from '../services/api';
import { Button } from '../components/ui/button';
import { Input } from '../components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { 
  Plus, 
  Search, 
  Package, 
  DollarSign,
  AlertTriangle,
  MoreHorizontal,
  Edit,
  Trash2
} from 'lucide-react';

const Inventory = () => {
  const [inventory, setInventory] = useState([]);
  const [filteredInventory, setFilteredInventory] = useState([]);
  const [lowStockItems, setLowStockItems] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [loading, setLoading] = useState(true);
  const [showDropdown, setShowDropdown] = useState(null);

  useEffect(() => {
    const fetchInventory = async () => {
      try {
        const response = await inventoryAPI.getInventory();
        setInventory(response.data);
        setFilteredInventory(response.data);
      } catch (error) {
        console.error('Error fetching inventory:', error);
      } finally {
        setLoading(false);
      }
    };

    const fetchLowStockItems = async () => {
      try {
        const response = await inventoryAPI.getLowStockItems();
        setLowStockItems(response.data);
      } catch (error) {
        console.error('Error fetching low stock items:', error);
      }
    };

    fetchInventory();
    fetchLowStockItems();
  }, []);

  useEffect(() => {
    if (searchTerm === '') {
      setFilteredInventory(inventory);
    } else {
      const filtered = inventory.filter(item =>
        item.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        item.sku?.toLowerCase().includes(searchTerm.toLowerCase()) ||
        item.description?.toLowerCase().includes(searchTerm.toLowerCase())
      );
      setFilteredInventory(filtered);
    }
  }, [searchTerm, inventory]);

  const handleDeleteItem = async (id) => {
    if (window.confirm('Are you sure you want to delete this item?')) {
      try {
        await inventoryAPI.deleteInventoryItem(id);
        setInventory(inventory.filter(item => item.id !== id));
        setShowDropdown(null);
      } catch (error) {
        console.error('Error deleting item:', error);
      }
    }
  };

  const toggleDropdown = (id) => {
    setShowDropdown(showDropdown === id ? null : id);
  };

  const formatDate = (dateString) => {
    const options = { year: 'numeric', month: 'short', day: 'numeric' };
    return new Date(dateString).toLocaleDateString(undefined, options);
  };

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading inventory...</div>;
  }

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <div>
          <h1 className="text-3xl font-bold text-gray-900">Inventory</h1>
          <p className="text-gray-600">Manage your product inventory</p>
        </div>
        <Button asChild>
          <Link to="/inventory/new">
            <Plus className="mr-2 h-4 w-4" /> Add Product
          </Link>
        </Button>
      </div>

      {/* Low stock alert */}
      {lowStockItems.length > 0 && (
        <Card className="mb-6 border-orange-200 bg-orange-50">
          <CardHeader className="pb-3">
            <CardTitle className="text-orange-800 flex items-center">
              <AlertTriangle className="mr-2 h-5 w-5" />
              Low Stock Alert
            </CardTitle>
            <CardDescription className="text-orange-700">
              You have {lowStockItems.length} item{lowStockItems.length !== 1 ? 's' : ''} that need restocking
            </CardDescription>
          </CardHeader>
          <CardContent>
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
              {lowStockItems.slice(0, 6).map(item => (
                <div key={item.id} className="bg-white p-3 rounded-lg border border-orange-200">
                  <div className="flex justify-between items-start">
                    <div>
                      <h4 className="font-medium">{item.name}</h4>
                      <p className="text-sm text-gray-500">SKU: {item.sku || 'N/A'}</p>
                    </div>
                    <span className="bg-orange-100 text-orange-800 text-xs px-2 py-1 rounded-full">
                      {item.quantity} left
                    </span>
                  </div>
                </div>
              ))}
            </div>
            {lowStockItems.length > 6 && (
              <div className="mt-3 text-center">
                <Button variant="outline" asChild>
                  <Link to="/inventory/low-stock">View All Low Stock Items</Link>
                </Button>
              </div>
            )}
          </CardContent>
        </Card>
      )}

      <Card className="mb-6">
        <CardHeader>
          <CardTitle>Search Inventory</CardTitle>
          <CardDescription>
            Find products by name, SKU, or description
          </CardDescription>
        </CardHeader>
        <CardContent>
          <div className="relative">
            <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
            <Input
              type="text"
              placeholder="Search products..."
              className="pl-10"
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
            />
          </div>
        </CardContent>
      </Card>

      {filteredInventory.length === 0 ? (
        <Card>
          <CardContent className="flex flex-col items-center justify-center py-12">
            <Package className="h-12 w-12 text-gray-400 mb-4" />
            <h3 className="text-lg font-medium text-gray-900 mb-2">No products found</h3>
            <p className="text-gray-500 mb-4">
              {searchTerm ? 'No products match your search.' : 'Get started by adding your first product.'}
            </p>
            {!searchTerm && (
              <Button asChild>
                <Link to="/inventory/new">
                  <Plus className="mr-2 h-4 w-4" /> Add Product
                </Link>
              </Button>
            )}
          </CardContent>
        </Card>
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          {filteredInventory.map((item) => (
            <Card key={item.id} className="overflow-hidden">
              <CardHeader className="pb-3">
                <div className="flex justify-between items-start">
                  <div>
                    <CardTitle className="text-lg">{item.name}</CardTitle>
                    <CardDescription>
                      SKU: {item.sku || 'N/A'}
                    </CardDescription>
                  </div>
                  <div className="relative">
                    <Button 
                      variant="ghost" 
                      size="sm"
                      onClick={() => toggleDropdown(item.id)}
                    >
                      <MoreHorizontal className="h-4 w-4" />
                    </Button>
                    {showDropdown === item.id && (
                      <div className="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-10">
                        <Link 
                          to={`/inventory/${item.id}/edit`}
                          className="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 flex items-center"
                          onClick={() => setShowDropdown(null)}
                        >
                          <Edit className="mr-2 h-4 w-4" /> Edit
                        </Link>
                        <button 
                          className="block w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-gray-100 flex items-center"
                          onClick={() => handleDeleteItem(item.id)}
                        >
                          <Trash2 className="mr-2 h-4 w-4" /> Delete
                        </button>
                      </div>
                    )}
                  </div>
                </div>
              </CardHeader>
              <CardContent>
                {item.description && (
                  <p className="text-sm text-gray-600 mb-3">{item.description}</p>
                )}
                
                {item.images && item.images.length > 0 && (
                  <div className="mb-3">
                    <div className="flex space-x-2 overflow-x-auto pb-2">
                      {item.images.slice(0, 3).map((image, index) => (
                        <div key={index} className="flex-shrink-0 w-16 h-16 bg-gray-200 rounded-md overflow-hidden">
                          <img 
                            src={image} 
                            alt={`${item.name} ${index + 1}`}
                            className="w-full h-full object-cover"
                          />
                        </div>
                      ))}
                      {item.images.length > 3 && (
                        <div className="flex-shrink-0 w-16 h-16 bg-gray-100 rounded-md flex items-center justify-center">
                          <span className="text-xs text-gray-500">+{item.images.length - 3}</span>
                        </div>
                      )}
                    </div>
                  </div>
                )}
                
                <div className="grid grid-cols-2 gap-3 mb-4">
                  <div className="bg-gray-50 p-2 rounded">
                    <div className="text-xs text-gray-500">Price</div>
                    <div className="font-medium flex items-center">
                      <DollarSign className="h-4 w-4" />
                      {item.price.toFixed(2)}
                    </div>
                  </div>
                  <div className={`p-2 rounded ${
                    item.quantity <= item.lowStockThreshold 
                      ? 'bg-red-50' 
                      : item.quantity <= item.lowStockThreshold * 2 
                        ? 'bg-yellow-50' 
                        : 'bg-green-50'
                  }`}>
                    <div className="text-xs text-gray-500">Stock</div>
                    <div className="font-medium">{item.quantity}</div>
                  </div>
                </div>
                
                <div className="text-xs text-gray-500 mb-3">
                  Added on {formatDate(item.createdAt)}
                  {item.updatedAt !== item.createdAt && (
                    <span> • Updated on {formatDate(item.updatedAt)}</span>
                  )}
                </div>
                
                <div className="flex space-x-2">
                  <Button asChild variant="outline" className="flex-1">
                    <Link to={`/inventory/${item.id}`}>
                      View Details
                    </Link>
                  </Button>
                  <Button asChild className="flex-1">
                    <Link to={`/orders/new?itemId=${item.id}`}>
                      Create Order
                    </Link>
                  </Button>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </div>
  );
};

export default Inventory;
```

### 4.11 Orders Page

Create `frontend/src/pages/Orders.js`:

```javascript
import React, { useState, useEffect } from 'react';
import { Link } from 'react-router-dom';
import { orderAPI } from '../services/api';
import { Button } from '../components/ui/button';
import { Input } from '../components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { 
  Plus, 
  Search, 
  ShoppingCart, 
  User,
  Package,
  DollarSign,
  MoreHorizontal,
  Eye,
  Trash2
} from 'lucide-react';

const Orders = () => {
  const [orders, setOrders] = useState([]);
  const [filteredOrders, setFilteredOrders] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [statusFilter, setStatusFilter] = useState('ALL');
  const [loading, setLoading] = useState(true);
  const [showDropdown, setShowDropdown] = useState(null);

  useEffect(() => {
    const fetchOrders = async () => {
      try {
        const response = await orderAPI.getOrders();
        setOrders(response.data);
        setFilteredOrders(response.data);
      } catch (error) {
        console.error('Error fetching orders:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchOrders();
  }, []);

  useEffect(() => {
    let result = orders;
    
    // Apply search filter
    if (searchTerm !== '') {
      result = result.filter(order =>
        order.customer.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
        order.id.toLowerCase().includes(searchTerm.toLowerCase())
      );
    }
    
    // Apply status filter
    if (statusFilter !== 'ALL') {
      result = result.filter(order => order.status === statusFilter);
    }
    
    setFilteredOrders(result);
  }, [searchTerm, statusFilter, orders]);

  const handleDeleteOrder = async (id) => {
    if (window.confirm('Are you sure you want to delete this order?')) {
      try {
        await orderAPI.deleteOrder(id);
        setOrders(orders.filter(order => order.id !== id));
        setShowDropdown(null);
      } catch (error) {
        console.error('Error deleting order:', error);
      }
    }
  };

  const handleUpdateStatus = async (id, status) => {
    try {
      await orderAPI.updateOrderStatus(id, status);
      setOrders(orders.map(order => 
        order.id === id ? { ...order, status } : order
      ));
      setShowDropdown(null);
    } catch (error) {
      console.error('Error updating order status:', error);
    }
  };

  const toggleDropdown = (id) => {
    setShowDropdown(showDropdown === id ? null : id);
  };

  const formatDate = (dateString) => {
    const options = { year: 'numeric', month: 'short', day: 'numeric' };
    return new Date(dateString).toLocaleDateString(undefined, options);
  };

  const formatTime = (dateString) => {
    return new Date(dateString).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
  };

  const getStatusColor = (status) => {
    switch (status) {
      case 'PENDING':
        return 'bg-yellow-100 text-yellow-800';
      case 'CONFIRMED':
        return 'bg-blue-100 text-blue-800';
      case 'PROCESSING':
        return 'bg-purple-100 text-purple-800';
      case 'SHIPPED':
        return 'bg-indigo-100 text-indigo-800';
      case 'DELIVERED':
        return 'bg-green-100 text-green-800';
      case 'CANCELLED':
        return 'bg-red-100 text-red-800';
      default:
        return 'bg-gray-100 text-gray-800';
    }
  };

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading orders...</div>;
  }

  return (
    <div>
      <div className="flex justify-between items-center mb-6">
        <div>
          <h1 className="text-3xl font-bold text-gray-900">Orders</h1>
          <p className="text-gray-600">Manage customer orders</p>
        </div>
        <Button asChild>
          <Link to="/orders/new">
            <Plus className="mr-2 h-4 w-4" /> Create Order
          </Link>
        </Button>
      </div>

      <Card className="mb-6">
        <CardHeader>
          <CardTitle>Filter Orders</CardTitle>
          <CardDescription>
            Search and filter your orders
          </CardDescription>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div className="relative">
              <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
              <Input
                type="text"
                placeholder="Search by customer or order ID..."
                className="pl-10"
                value={searchTerm}
                onChange={(e) => setSearchTerm(e.target.value)}
              />
            </div>
            <div>
              <select
                className="w-full p-2 border border-gray-300 rounded-md"
                value={statusFilter}
                onChange={(e) => setStatusFilter(e.target.value)}
              >
                <option value="ALL">All Statuses</option>
                <option value="PENDING">Pending</option>
                <option value="CONFIRMED">Confirmed</option>
                <option value="PROCESSING">Processing</option>
                <option value="SHIPPED">Shipped</option>
                <option value="DELIVERED">Delivered</option>
                <option value="CANCELLED">Cancelled</option>
              </select>
            </div>
          </div>
        </CardContent>
      </Card>

      {filteredOrders.length === 0 ? (
        <Card>
          <CardContent className="flex flex-col items-center justify-center py-12">
            <ShoppingCart className="h-12 w-12 text-gray-400 mb-4" />
            <h3 className="text-lg font-medium text-gray-900 mb-2">No orders found</h3>
            <p className="text-gray-500 mb-4">
              {searchTerm || statusFilter !== 'ALL' 
                ? 'No orders match your filters.' 
                : 'Get started by creating your first order.'
              }
            </p>
            {!searchTerm && statusFilter === 'ALL' && (
              <Button asChild>
                <Link to="/orders/new">
                  <Plus className="mr-2 h-4 w-4" /> Create Order
                </Link>
              </Button>
            )}
          </CardContent>
        </Card>
      ) : (
        <div className="grid grid-cols-1 gap-4">
          {filteredOrders.map((order) => (
            <Card key={order.id} className="overflow-hidden">
              <CardHeader className="pb-3">
                <div className="flex justify-between items-start">
                  <div>
                    <CardTitle className="text-lg flex items-center">
                      Order {order.id}
                      <span className={`ml-2 text-xs px-2 py-1 rounded-full ${getStatusColor(order.status)}`}>
                        {order.status}
                      </span>
                    </CardTitle>
                    <CardDescription>
                      {formatDate(order.createdAt)} at {formatTime(order.createdAt)}
                    </CardDescription>
                  </div>
                  <div className="relative">
                    <Button 
                      variant="ghost" 
                      size="sm"
                      onClick={() => toggleDropdown(order.id)}
                    >
                      <MoreHorizontal className="h-4 w-4" />
                    </Button>
                    {showDropdown === order.id && (
                      <div className="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-10">
                        <Link 
                          to={`/orders/${order.id}`}
                          className="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 flex items-center"
                          onClick={() => setShowDropdown(null)}
                        >
                          <Eye className="mr-2 h-4 w-4" /> View Details
                        </Link>
                        {order.status !== 'DELIVERED' && order.status !== 'CANCELLED' && (
                          <>
                            {order.status === 'PENDING' && (
                              <button 
                                className="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                                onClick={() => handleUpdateStatus(order.id, 'CONFIRMED')}
                              >
                                Mark as Confirmed
                              </button>
                            )}
                            {order.status === 'CONFIRMED' && (
                              <button 
                                className="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                                onClick={() => handleUpdateStatus(order.id, 'PROCESSING')}
                              >
                                Mark as Processing
                              </button>
                            )}
                            {order.status === 'PROCESSING' && (
                              <button 
                                className="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                                onClick={() => handleUpdateStatus(order.id, 'SHIPPED')}
                              >
                                Mark as Shipped
                              </button>
                            )}
                            {order.status === 'SHIPPED' && (
                              <button 
                                className="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                                onClick={() => handleUpdateStatus(order.id, 'DELIVERED')}
                              >
                                Mark as Delivered
                              </button>
                            )}
                            <button 
                              className="block w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-gray-100"
                              onClick={() => handleUpdateStatus(order.id, 'CANCELLED')}
                            >
                              Cancel Order
                            </button>
                          </>
                        )}
                        <button 
                          className="block w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-gray-100 flex items-center"
                          onClick={() => handleDeleteOrder(order.id)}
                        >
                          <Trash2 className="mr-2 h-4 w-4" /> Delete
                        </button>
                      </div>
                    )}
                  </div>
                </div>
              </CardHeader>
              <CardContent>
                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                  <div className="bg-gray-50 p-3 rounded-lg">
                    <div className="flex items-center mb-2">
                      <User className="h-4 w-4 text-gray-500 mr-2" />
                      <span className="text-sm font-medium">Customer</span>
                    </div>
                    <p className="font-medium">{order.customer.name}</p>
                    {order.customer.email && (
                      <p className="text-sm text-gray-600">{order.customer.email}</p>
                    )}
                    {order.customer.phone && (
                      <p className="text-sm text-gray-600">{order.customer.phone}</p>
                    )}
                  </div>
                  
                  <div className="bg-gray-50 p-3 rounded-lg">
                    <div className="flex items-center mb-2">
                      <Package className="h-4 w-4 text-gray-500 mr-2" />
                      <span className="text-sm font-medium">Items</span>
                    </div>
                    <p className="font-medium">{order.items.length} item{order.items.length !== 1 ? 's' : ''}</p>
                    <div className="mt-1 max-h-20 overflow-y-auto">
                      {order.items.slice(0, 3).map(item => (
                        <p key={item.id} className="text-sm text-gray-600 truncate">
                          {item.quantity}x {item.inventoryItem.name}
                        </p>
                      ))}
                      {order.items.length > 3 && (
                        <p className="text-xs text-gray-500">
                          +{order.items.length - 3} more
                        </p>
                      )}
                    </div>
                  </div>
                  
                  <div className="bg-gray-50 p-3 rounded-lg">
                    <div className="flex items-center mb-2">
                      <DollarSign className="h-4 w-4 text-gray-500 mr-2" />
                      <span className="text-sm font-medium">Total</span>
                    </div>
                    <p className="font-medium text-lg">${order.total.toFixed(2)}</p>
                  </div>
                </div>
                
                <div className="mt-4 flex space-x-2">
                  <Button asChild variant="outline" className="flex-1">
                    <Link to={`/orders/${order.id}`}>
                      View Details
                    </Link>
                  </Button>
                  <Button asChild className="flex-1">
                    <Link to={`/messages?customerId=${order.customerId}`}>
                      Message Customer
                    </Link>
                  </Button>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </div>
  );
};

export default Orders;
```

### 4.12 Settings Page

Create `frontend/src/pages/Settings.js`:

```javascript
import React, { useState, useEffect } from 'react';
import { businessAPI } from '../services/api';
import { Button } from '../components/ui/button';
import { Input } from '../components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '../components/ui/card';
import { 
  Save,
  Building,
  Phone,
  Mail,
  MapPin,
  Globe,
  MessageCircle,
  Music,
  Facebook,
  Instagram
} from 'lucide-react';

const Settings = () => {
  const [business, setBusiness] = useState(null);
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [formData, setFormData] = useState({
    name: '',
    description: '',
    phone: '',
    email: '',
    address: '',
    website: '',
    whatsappConnected: false,
    tiktokConnected: false,
    facebookConnected: false,
    instagramConnected: false
  });

  useEffect(() => {
    const fetchBusiness = async () => {
      try {
        const response = await businessAPI.getBusiness();
        if (response.data) {
          setBusiness(response.data);
          setFormData({
            name: response.data.name || '',
            description: response.data.description || '',
            phone: response.data.phone || '',
            email: response.data.email || '',
            address: response.data.address || '',
            website: response.data.website || '',
            whatsappConnected: response.data.whatsappConnected || false,
            tiktokConnected: response.data.tiktokConnected || false,
            facebookConnected: response.data.facebookConnected || false,
            instagramConnected: response.data.instagramConnected || false
          });
        }
      } catch (error) {
        console.error('Error fetching business:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchBusiness();
  }, []);

  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value
    });
  };

  const handleCheckboxChange = (e) => {
    const { name, checked } = e.target;
    setFormData({
      ...formData,
      [name]: checked
    });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setSaving(true);
    
    try {
      if (business) {
        // Update existing business
        const { whatsappConnected, tiktokConnected, facebookConnected, instagramConnected, ...businessData } = formData;
        await businessAPI.updateBusiness(businessData);
        await businessAPI.updateSocialConnections({
          whatsappConnected,
          tiktokConnected,
          facebookConnected,
          instagramConnected
        });
      } else {
        // Create new business
        const { whatsappConnected, tiktokConnected, facebookConnected, instagramConnected, ...businessData } = formData;
        await businessAPI.createBusiness(businessData);
        await businessAPI.updateSocialConnections({
          whatsappConnected,
          tiktokConnected,
          facebookConnected,
          instagramConnected
        });
      }
      
      // Refresh business data
      const response = await businessAPI.getBusiness();
      setBusiness(response.data);
      
      alert('Settings saved successfully!');
    } catch (error) {
      console.error('Error saving settings:', error);
      alert('Failed to save settings. Please try again.');
    } finally {
      setSaving(false);
    }
  };

  if (loading) {
    return <div className="flex justify-center items-center h-full">Loading settings...</div>;
  }

  return (
    <div>
      <div className="mb-6">
        <h1 className="text-3xl font-bold text-gray-900">Settings</h1>
        <p className="text-gray-600">
          {business ? 'Manage your business profile and connected platforms' : 'Set up your business profile'}
        </p>
      </div>

      <form onSubmit={handleSubmit}>
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div className="lg:col-span-2">
            <Card className="mb-6">
              <CardHeader>
                <CardTitle className="flex items-center">
                  <Building className="mr-2 h-5 w-5" />
                  Business Information
                </CardTitle>
                <CardDescription>
                  Update your business details
                </CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <div>
                  <label htmlFor="name" className="block text-sm font-medium text-gray-700 mb-1">
                    Business Name *
                  </label>
                  <Input
                    type="text"
                    id="name"
                    name="name"
                    value={formData.name}
                    onChange={handleInputChange}
                    required
                  />
                </div>
                
                <div>
                  <label htmlFor="description" className="block text-sm font-medium text-gray-700 mb-1">
                    Description
                  </label>
                  <textarea
                    id="description"
                    name="description"
                    value={formData.description}
                    onChange={handleInputChange}
                    rows={3}
                    className="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"
                  />
                </div>
                
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div>
                    <label htmlFor="phone" className="block text-sm font-medium text-gray-700 mb-1 flex items-center">
                      <Phone className="mr-1 h-4 w-4" /> Phone
                    </label>
                    <Input
                      type="tel"
                      id="phone"
                      name="phone"
                      value={formData.phone}
                      onChange={handleInputChange}
                    />
                  </div>
                  
                  <div>
                    <label htmlFor="email" className="block text-sm font-medium text-gray-700 mb-1 flex items-center">
                      <Mail className="mr-1 h-4 w-4" /> Email
                    </label>
                    <Input
                      type="email"
                      id="email"
                      name="email"
                      value={formData.email}
                      onChange={handleInputChange}
                    />
                  </div>
                </div>
                
                <div>
                  <label htmlFor="address" className="block text-sm font-medium text-gray-700 mb-1 flex items-center">
                    <MapPin className="mr-1 h-4 w-4" /> Address
                  </label>
                  <Input
                    type="text"
                    id="address"
                    name="address"
                    value={formData.address}
                    onChange={handleInputChange}
                  />
                </div>
                
                <div>
                  <label htmlFor="website" className="block text-sm font-medium text-gray-700 mb-1 flex items-center">
                    <Globe className="mr-1 h-4 w-4" /> Website
                  </label>
                  <Input
                    type="url"
                    id="website"
                    name="website"
                    value={formData.website}
                    onChange={handleInputChange}
                  />
                </div>
              </CardContent>
            </Card>
            
            <Card>
              <CardHeader>
                <CardTitle>Social Media Connections</CardTitle>
                <CardDescription>
                  Connect your social media accounts to manage messages and customers
                </CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="flex items-center justify-between p-3 border border-gray-200 rounded-lg">
                  <div className="flex items-center">
                    <MessageCircle className="h-5 w-5 text-green-500 mr-3" />
                    <div>
                      <h3 className="font-medium">WhatsApp</h3>
                      <p className="text-sm text-gray-500">
                        Connect to send and receive WhatsApp messages
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center">
                    <label className="relative inline-flex items-center cursor-pointer">
                      <input
                        type="checkbox"
                        name="whatsappConnected"
                        checked={formData.whatsappConnected}
                        onChange={handleCheckboxChange}
                        className="sr-only peer"
                      />
                      <div className="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-green-500"></div>
                    </label>
                  </div>
                </div>
                
                <div className="flex items-center justify-between p-3 border border-gray-200 rounded-lg">
                  <div className="flex items-center">
                    <Music className="h-5 w-5 text-black mr-3" />
                    <div>
                      <h3 className="font-medium">TikTok</h3>
                      <p className="text-sm text-gray-500">
                        Connect to manage TikTok messages and comments
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center">
                    <label className="relative inline-flex items-center cursor-pointer">
                      <input
                        type="checkbox"
                        name="tiktokConnected"
                        checked={formData.tiktokConnected}
                        onChange={handleCheckboxChange}
                        className="sr-only peer"
                      />
                      <div className="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-black"></div>
                    </label>
                  </div>
                </div>
                
                <div className="flex items-center justify-between p-3 border border-gray-200 rounded-lg">
                  <div className="flex items-center">
                    <Facebook className="h-5 w-5 text-blue-600 mr-3" />
                    <div>
                      <h3 className="font-medium">Facebook</h3>
                      <p className="text-sm text-gray-500">
                        Connect to manage Facebook messages and comments
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center">
                    <label className="relative inline-flex items-center cursor-pointer">
                      <input
                        type="checkbox"
                        name="facebookConnected"
                        checked={formData.facebookConnected}
                        onChange={handleCheckboxChange}
                        className="sr-only peer"
                      />
                      <div className="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-blue-600"></div>
                    </label>
                  </div>
                </div>
                
                <div className="flex items-center justify-between p-3 border border-gray-200 rounded-lg">
                  <div className="flex items-center">
                    <Instagram className="h-5 w-5 text-pink-500 mr-3" />
                    <div>
                      <h3 className="font-medium">Instagram</h3>
                      <p className="text-sm text-gray-500">
                        Connect to manage Instagram messages and comments
                      </p>
                    </div>
                  </div>
                  <div className="flex items-center">
                    <label className="relative inline-flex items-center cursor-pointer">
                      <input
                        type="checkbox"
                        name="instagramConnected"
                        checked={formData.instagramConnected}
                        onChange={handleCheckboxChange}
                        className="sr-only peer"
                      />
                      <div className="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-pink-500"></div>
                    </label>
                  </div>
                </div>
              </CardContent>
            </Card>
          </div>
          
          <div>
            <Card className="sticky top-6">
              <CardHeader>
                <CardTitle>Save Changes</CardTitle>
                <CardDescription>
                  Save your business profile and connection settings
                </CardDescription>
              </CardHeader>
              <CardContent>
                <Button 
                  type="submit" 
                  className="w-full" 
                  disabled={saving || !formData.name}
                >
                  <Save className="mr-2 h-4 w-4" />
                  {saving ? 'Saving...' : 'Save Settings'}
                </Button>
                
                {!business && (
                  <div className="mt-4 p-3 bg-blue-50 rounded-md">
                    <p className="text-sm text-blue-700">
                      You're setting up your business profile for the first time. 
                      Complete this step to access all CRM features.
                    </p>
                  </div>
                )}
              </CardContent>
            </Card>
          </div>
        </div>
      </form>
    </div>
  );
};

export default Settings;
```

### 4.13 App.js and Routing

Update `frontend/src/App.js`:

```javascript
import React, { useState } from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './context/AuthContext';
import DashboardLayout from './components/layout/DashboardLayout';
import Login from './components/auth/Login';
import Register from './components/auth/Register';
import Dashboard from './pages/Dashboard';
import Customers from './pages/Customers';
import Messages from './pages/Messages';
import Inventory from './pages/Inventory';
import Orders from './pages/Orders';
import Settings from './pages/Settings';

function App() {
  return (
    <AuthProvider>
      <Router>
        <AppRoutes />
      </Router>
    </AuthProvider>
  );
}

function AppRoutes() {
  const { currentUser, loading } = useAuth();
  const [authMode, setAuthMode] = useState('login');

  if (loading) {
    return <div className="flex justify-center items-center h-screen">Loading...</div>;
  }

  if (!currentUser) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
        {authMode === 'login' ? (
          <Login onToggleMode={() => setAuthMode('register')} />
        ) : (
          <Register onToggleMode={() => setAuthMode('login')} />
        )}
      </div>
    );
  }

  return (
    <DashboardLayout>
      <Routes>
        <Route path="/" element={<Navigate to="/dashboard" replace />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/customers" element={<Customers />} />
        <Route path="/messages" element={<Messages />} />
        <Route path="/inventory" element={<Inventory />} />
        <Route path="/orders" element={<Orders />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="*" element={<Navigate to="/dashboard" replace />} />
      </Routes>
    </DashboardLayout>
  );
}

export default App;
```

## 5. Integration with Social Platforms

### 5.1 WhatsApp Integration

Create `backend/services/whatsappService.js`:

```javascript
const axios = require('axios');

class WhatsAppService {
  constructor() {
    // Initialize WhatsApp Business API client
    this.apiToken = process.env.WHATSAPP_API_TOKEN;
    this.phoneNumberId = process.env.WHATSAPP_PHONE_NUMBER_ID;
    this.apiUrl = `https://graph.facebook.com/v15.0/${this.phoneNumberId}/messages`;
  }

  async sendMessage(phoneNumber, message) {
    try {
      const response = await axios.post(
        this.apiUrl,
        {
          messaging_product: 'whatsapp',
          to: phoneNumber,
          text: { body: message }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp message:', error);
      throw error;
    }
  }

  async sendTemplate(phoneNumber, templateName, templateData) {
    try {
      const response = await axios.post(
        this.apiUrl,
        {
          messaging_product: 'whatsapp',
          to: phoneNumber,
          template: {
            name: templateName,
            language: { code: 'en_US' },
            components: templateData
          }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp template:', error);
      throw error;
    }
  }

  async sendMedia(phoneNumber, mediaUrl, mediaType, caption = '') {
    try {
      const response = await axios.post(
        this.apiUrl,
        {
          messaging_product: 'whatsapp',
          to: phoneNumber,
          [mediaType]: {
            link: mediaUrl,
            caption
          }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending WhatsApp media:', error);
      throw error;
    }
  }

  // Webhook verification for WhatsApp
  verifyWebhook(req, res) {
    const mode = req.query['hub.mode'];
    const token = req.query['hub.verify_token'];
    const challenge = req.query['hub.challenge'];

    if (mode && token) {
      if (mode === 'subscribe' && token === process.env.WHATSAPP_VERIFY_TOKEN) {
        console.log('WEBHOOK_VERIFIED');
        res.status(200).send(challenge);
      } else {
        res.sendStatus(403);
      }
    }
  }

  // Handle incoming WhatsApp messages
  async handleIncomingMessage(req, res) {
    try {
      const data = req.body;
      
      if (data.object) {
        if (data.entry && data.entry[0].changes && data.entry[0].changes[0] && data.entry[0].changes[0].value.messages && data.entry[0].changes[0].value.messages[0]) {
          const message = data.entry[0].changes[0].value.messages[0];
          
          if (message.type === 'text') {
            const phoneNumber = message.from;
            const text = message.text.body;
            
            // Process the incoming message
            // This would typically involve saving it to the database
            // and potentially triggering a response
            
            console.log(`Received message from ${phoneNumber}: ${text}`);
          }
        }
      }
      
      res.sendStatus(200);
    } catch (error) {
      console.error('Error handling WhatsApp webhook:', error);
      res.sendStatus(500);
    }
  }
}

module.exports = new WhatsAppService();
```

### 5.2 Facebook Integration

Create `backend/services/facebookService.js`:

```javascript
const axios = require('axios');

class FacebookService {
  constructor() {
    // Initialize Facebook Graph API client
    this.accessToken = process.env.FACEBOOK_ACCESS_TOKEN;
    this.pageId = process.env.FACEBOOK_PAGE_ID;
    this.apiUrl = `https://graph.facebook.com/v15.0`;
  }

  async sendMessage(recipientId, message) {
    try {
      const response = await axios.post(
        `${this.apiUrl}/me/messages`,
        {
          recipient: { id: recipientId },
          message: { text: message }
        },
        {
          params: {
            access_token: this.accessToken
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending Facebook message:', error);
      throw error;
    }
  }

  async sendMedia(recipientId, mediaUrl, mediaType) {
    try {
      const response = await axios.post(
        `${this.apiUrl}/me/messages`,
        {
          recipient: { id: recipientId },
          message: {
            attachment: {
              type: mediaType,
              payload: {
                url: mediaUrl,
                is_reusable: true
              }
            }
          }
        },
        {
          params: {
            access_token: this.accessToken
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending Facebook media:', error);
      throw error;
    }
  }

  // Get page conversations
  async getConversations() {
    try {
      const response = await axios.get(
        `${this.apiUrl}/${this.pageId}/conversations`,
        {
          params: {
            access_token: this.accessToken,
            fields: 'participants,messages{message,created_time,from}'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error fetching Facebook conversations:', error);
      throw error;
    }
  }

  // Webhook verification for Facebook
  verifyWebhook(req, res) {
    const mode = req.query['hub.mode'];
    const token = req.query['hub.verify_token'];
    const challenge = req.query['hub.challenge'];

    if (mode && token) {
      if (mode === 'subscribe' && token === process.env.FACEBOOK_VERIFY_TOKEN) {
        console.log('FACEBOOK_WEBHOOK_VERIFIED');
        res.status(200).send(challenge);
      } else {
        res.sendStatus(403);
      }
    }
  }

  // Handle incoming Facebook messages
  async handleIncomingMessage(req, res) {
    try {
      const data = req.body;
      
      if (data.object === 'page') {
        data.entry.forEach(entry => {
          entry.messaging.forEach(event => {
            if (event.message && event.message.text) {
              const senderId = event.sender.id;
              const messageText = event.message.text;
              
              // Process the incoming message
              console.log(`Received Facebook message from ${senderId}: ${messageText}`);
            }
          });
        });
      }
      
      res.sendStatus(200);
    } catch (error) {
      console.error('Error handling Facebook webhook:', error);
      res.sendStatus(500);
    }
  }
}

module.exports = new FacebookService();
```

### 5.3 Instagram Integration

Create `backend/services/instagramService.js`:

```javascript
const axios = require('axios');

class InstagramService {
  constructor() {
    // Initialize Instagram Graph API client
    this.accessToken = process.env.INSTAGRAM_ACCESS_TOKEN;
    this.instagramAccountId = process.env.INSTAGRAM_ACCOUNT_ID;
    this.apiUrl = `https://graph.facebook.com/v15.0`;
  }

  async sendMessage(recipientId, message) {
    try {
      const response = await axios.post(
        `${this.apiUrl}/me/messages`,
        {
          recipient: {
            comment_id: recipientId
          },
          message: {
            text: message
          }
        },
        {
          params: {
            access_token: this.accessToken
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error sending Instagram message:', error);
      throw error;
    }
  }

  // Get Instagram comments
  async getComments(mediaId) {
    try {
      const response = await axios.get(
        `${this.apiUrl}/${mediaId}/comments`,
        {
          params: {
            access_token: this.accessToken,
            fields: 'id,text,timestamp,username'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error fetching Instagram comments:', error);
      throw error;
    }
  }

  // Reply to Instagram comment
  async replyToComment(commentId, message) {
    try {
      const response = await axios.post(
        `${this.apiUrl}/${commentId}/replies`,
        {
          message: message
        },
        {
          params: {
            access_token: this.accessToken
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error replying to Instagram comment:', error);
      throw error;
    }
  }

  // Get Instagram media
  async getMedia() {
    try {
      const response = await axios.get(
        `${this.apiUrl}/${this.instagramAccountId}/media`,
        {
          params: {
            access_token: this.accessToken,
            fields: 'id,caption,media_type,media_url,timestamp,comments_count'
          }
        }
      );

      return response.data;
    } catch (error) {
      console.error('Error fetching Instagram media:', error);
      throw error;
    }
  }

  // Webhook verification for Instagram
  verifyWebhook(req, res) {
    const mode = req.query['hub.mode'];
    const token = req.query['hub.verify_token'];
    const challenge = req.query['hub.challenge'];

    if (mode && token) {
      if (mode === 'subscribe' && token === process.env.INSTAGRAM_VERIFY_TOKEN) {
        console.log('INSTAGRAM_WEBHOOK_VERIFIED');
        res.status(200).send(challenge);
      } else {
        res.sendStatus(403);
      }
    }
  }

  // Handle incoming Instagram messages
  async handleIncomingMessage(req, res) {
    try {
      const data = req.body;
      
      if (data.object === 'instagram') {
        data.entry.forEach(entry => {
          if (entry.messaging) {
            entry.messaging.forEach(event => {
              if (event.message && event.message.text) {
                const senderId = event.sender.id;
                const messageText = event.message.text;
                
                // Process the incoming message
                console.log(`Received Instagram message from ${senderId}: ${messageText}`);
              }
            });
          } else if (entry.changes) {
            entry.changes.forEach(change => {
              if (change.field === 'comments' && change.value) {
                const comment = change.value;
                
                // Process the new comment
                console.log(`New Instagram comment: ${comment.text} by ${comment.username}`);
              }
            });
          }
        });
      }
      
      res.sendStatus(200);
    } catch (error) {
      console.error('Error handling Instagram webhook:', error);
      res.sendStatus(500);
    }
  }
}

module.exports = new InstagramService();
```

### 5.4 TikTok Integration

Create `backend/services/tiktokService.js`:

```javascript
const axios = require('axios');
const crypto = require('crypto');

class TikTokService {
  constructor() {
    // Initialize TikTok API client
    this.clientKey = process.env.TIKTOK_CLIENT_KEY;
    this.clientSecret = process.env.TIKTOK_CLIENT_SECRET;
    this.apiUrl = 'https://open-api.tiktok.com';
  }

  // Generate signature for TikTok API requests
  generateSignature(path, params, timestamp) {
    const sortedParams = Object.keys(params)
      .sort()
      .map(key => `${key}=${params[key]}`)
      .join('&');
    
    const stringToSign = `${path}&${sortedParams}&${timestamp}`;
    
    return crypto
      .createHmac('sha256', this.clientSecret)
      .update(stringToSign)
      .digest('hex');
  }

  async makeRequest(path, params = {}) {
    const timestamp = Math.floor(Date.now() / 1000);
    const signature = this.generateSignature(path, params, timestamp);
    
    const requestParams = {
      ...params,
      client_key: this.clientKey,
      timestamp,
      signature
    };

    try {
      const response = await axios.get(`${this.apiUrl}${path}`, {
        params: requestParams
      });

      return response.data;
    } catch (error) {
      console.error('Error making TikTok API request:', error);
      throw error;
    }
  }

  async getComments(videoId) {
    try {
      const response = await this.makeRequest('/api/v2/comment/list/', {
        video_id: videoId
      });

      return response.data;
    } catch (error) {
      console.error('Error fetching TikTok comments:', error);
      throw error;
    }
  }

  async replyToComment(commentId, text) {
    try {
      const response = await this.makeRequest('/api/v2/comment/reply/', {
        comment_id: commentId,
        text
      });

      return response.data;
    } catch (error) {
      console.error('Error replying to TikTok comment:', error);
      throw error;
    }
  }

  async getVideoInfo(videoId) {
    try {
      const response = await this.makeRequest('/api/v2/video/query/', {
        video_ids: videoId
      });

      return response.data;
    } catch (error) {
      console.error('Error fetching TikTok video info:', error);
      throw error;
    }
  }

  // Webhook verification for TikTok
  verifyWebhook(req, res) {
    const signature = req.headers['x-webhook-signature'];
    const timestamp = req.headers['x-webhook-timestamp'];
    const body = JSON.stringify(req.body);
    
    const expectedSignature = crypto
      .createHmac('sha256', this.clientSecret)
      .update(`${timestamp}.${body}`)
      .digest('hex');
    
    if (signature === expectedSignature) {
      res.status(200).send('OK');
    } else {
      res.sendStatus(403);
    }
  }

  // Handle incoming TikTok messages
  async handleIncomingMessage(req, res) {
    try {
      const data = req.body;
      
      if (data.event_type === 'comment_post') {
        const comment = data.comment;
        
        // Process the new comment
        console.log(`New TikTok comment: ${comment.text} by ${comment.user.nickname}`);
      }
      
      res.sendStatus(200);
    } catch (error) {
      console.error('Error handling TikTok webhook:', error);
      res.sendStatus(500);
    }
  }
}

module.exports = new TikTokService();
```

### 5.5 Update Message Controller to Use Social Platform Services

Update `backend/controllers/messageController.js` to use the social platform services:

```javascript
const prisma = require('../prisma/client');
const whatsappService = require('../services/whatsappService');
const facebookService = require('../services/facebookService');
const instagramService = require('../services/instagramService');
const tiktokService = require('../services/tiktokService');

const getMessages = async (req, res) => {
  try {
    const { customerId } = req.query;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    let whereClause = { businessId: business.id };
    
    if (customerId) {
      whereClause.customerId = customerId;
    }
    
    const messages = await prisma.message.findMany({
      where: whereClause,
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      },
      orderBy: { createdAt: 'desc' }
    });
    
    res.status(200).json(messages);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const sendMessage = async (req, res) => {
  try {
    const { customerId, content, platform } = req.body;
    
    // Find business for this user
    const business = await prisma.business.findFirst({
      where: { userId: req.user.id }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Check if customer exists and belongs to this business
    const customer = await prisma.customer.findFirst({
      where: {
        id: customerId,
        businessId: business.id
      }
    });
    
    if (!customer) {
      return res.status(404).json({ message: 'Customer not found' });
    }
    
    // Create message in database
    const message = await prisma.message.create({
      data: {
        content,
        direction: 'OUTGOING',
        platform,
        businessId: business.id,
        customerId,
        userId: req.user.id
      },
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      }
    });
    
    // Send message via the appropriate platform
    try {
      switch (platform) {
        case 'WHATSAPP':
          if (customer.phone) {
            await whatsappService.sendMessage(customer.phone, content);
          } else {
            return res.status(400).json({ message: 'Customer phone number not available for WhatsApp' });
          }
          break;
        case 'FACEBOOK':
          if (customer.facebookId) {
            await facebookService.sendMessage(customer.facebookId, content);
          } else {
            return res.status(400).json({ message: 'Customer Facebook ID not available' });
          }
          break;
        case 'INSTAGRAM':
          if (customer.instagramId) {
            await instagramService.sendMessage(customer.instagramId, content);
          } else {
            return res.status(400).json({ message: 'Customer Instagram ID not available' });
          }
          break;
        case 'TIKTOK':
          // TikTok messaging is limited, so we'll just save to the database
          // In a real implementation, you might use TikTok's comment system
          break;
        default:
          return res.status(400).json({ message: 'Unsupported platform' });
      }
    } catch (error) {
      // Update message status to FAILED
      await prisma.message.update({
        where: { id: message.id },
        data: { status: 'FAILED' }
      });
      
      console.error('Error sending message via platform:', error);
      return res.status(500).json({ message: 'Failed to send message via platform' });
    }
    
    res.status(201).json(message);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

const receiveMessage = async (req, res) => {
  try {
    // This endpoint would be called by webhooks from the social platforms
    // when a message is received from a customer
    
    const { platform, senderId, content } = req.body;
    
    // Find business connected to this platform
    const business = await prisma.business.findFirst({
      where: {
        [`${platform.toLowerCase()}Connected`]: true
      }
    });
    
    if (!business) {
      return res.status(404).json({ message: 'Business not found' });
    }
    
    // Find or create customer
    let customer = await prisma.customer.findFirst({
      where: {
        [`${platform.toLowerCase()}Id`]: senderId,
        businessId: business.id
      }
    });
    
    if (!customer) {
      // Create a new customer
      customer = await prisma.customer.create({
        data: {
          name: `Customer from ${platform}`,
          [`${platform.toLowerCase()}Id`]: senderId,
          businessId: business.id
        }
      });
    }
    
    // Create message in database
    const message = await prisma.message.create({
      data: {
        content,
        direction: 'INCOMING',
        platform: platform.toUpperCase(),
        businessId: business.id,
        customerId: customer.id,
        userId: business.userId
      },
      include: {
        customer: {
          select: {
            id: true,
            name: true
          }
        }
      }
    });
    
    res.status(201).json(message);
  } catch (error) {
    console.error(error);
    res.status(500).json({ message: 'Server error' });
  }
};

// Webhook endpoints for each platform
const whatsappWebhook = (req, res) => {
  if (req.method === 'GET') {
    // Verification request
    whatsappService.verifyWebhook(req, res);
  } else if (req.method === 'POST') {
    // Message received
    whatsappService.handleIncomingMessage(req, res);
  }
};

const facebookWebhook = (req, res) => {
  if (req.method === 'GET') {
    // Verification request
    facebookService.verifyWebhook(req, res);
  } else if (req.method === 'POST') {
    // Message received
    facebookService.handleIncomingMessage(req, res);
  }
};

const instagramWebhook = (req, res) => {
  if (req.method === 'GET') {
    // Verification request
    instagramService.verifyWebhook(req, res);
  } else if (req.method === 'POST') {
    // Message received
    instagramService.handleIncomingMessage(req, res);
  }
};

const tiktokWebhook = (req, res) => {
  if (req.method === 'GET') {
    // Verification request
    tiktokService.verifyWebhook(req, res);
  } else if (req.method === 'POST') {
    // Message received
    tiktokService.handleIncomingMessage(req, res);
  }
};

module.exports = {
  getMessages,
  sendMessage,
  receiveMessage,
  whatsappWebhook,
  facebookWebhook,
  instagramWebhook,
  tiktokWebhook
};
```

### 5.6 Update Message Routes to Include Webhook Endpoints

Update `backend/routes/message.js`:

```javascript
const express = require('express');
const router = express.Router();
const auth = require('../middleware/auth');
const {
  getMessages,
  sendMessage,
  receiveMessage,
  whatsappWebhook,
  facebookWebhook,
  instagramWebhook,
  tiktokWebhook
} = require('../controllers/messageController');

router.get('/', auth, getMessages);
router.post('/send', auth, sendMessage);
router.post('/receive', receiveMessage); // This would be called by webhooks

// Webhook endpoints for social platforms
router.get('/webhook/whatsapp', whatsappWebhook);
router.post('/webhook/whatsapp', whatsappWebhook);

router.get('/webhook/facebook', facebookWebhook);
router.post('/webhook/facebook', facebookWebhook);

router.get('/webhook/instagram', instagramWebhook);
router.post('/webhook/instagram', instagramWebhook);

router.get('/webhook/tiktok', tiktokWebhook);
router.post('/webhook/tiktok', tiktokWebhook);

module.exports = router;
```

## 6. Testing and Deployment

### 6.1 Backend Testing

Create a simple test file `backend/tests/message.test.js`:

```javascript
const request = require('supertest');
const app = require('../server');
const prisma = require('../prisma/client');

describe('Message API', () => {
  let token;
  let business;
  let customer;

  beforeAll(async () => {
    // Create a test user
    const user = await prisma.user.create({
      data: {
        email: 'test@example.com',
        password: '$2b$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2uheWG/igi.', // password
        name: 'Test User'
      }
    });

    // Create a test business
    business = await prisma.business.create({
      data: {
        name: 'Test Business',
        userId: user.id
      }
    });

    // Create a test customer
    customer = await prisma.customer.create({
      data: {
        name: 'Test Customer',
        businessId: business.id
      }
    });

    // Login to get token
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        email: 'test@example.com',
        password: 'password'
      });

    token = response.body.token;
  });

  afterAll(async () => {
    // Clean up test data
    await prisma.message.deleteMany();
    await prisma.customer.deleteMany();
    await prisma.business.deleteMany();
    await prisma.user.deleteMany();
    await prisma.$disconnect();
  });

  describe('POST /api/messages/send', () => {
    it('should send a message', async () => {
      const messageData = {
        customerId: customer.id,
        content: 'Test message',
        platform: 'WHATSAPP'
      };

      const response = await request(app)
        .post('/api/messages/send')
        .set('Authorization', `Bearer ${token}`)
        .send(messageData)
        .expect(201);

      expect(response.body).toHaveProperty('id');
      expect(response.body.content).toBe(messageData.content);
      expect(response.body.platform).toBe(messageData.platform);
      expect(response.body.direction).toBe('OUTGOING');
    });

    it('should return 404 if customer not found', async () => {
      const messageData = {
        customerId: 'non-existent-id',
        content: 'Test message',
        platform: 'WHATSAPP'
      };

      await request(app)
        .post('/api/messages/send')
        .set('Authorization', `Bearer ${token}`)
        .send(messageData)
        .expect(404);
    });

    it('should return 401 if not authenticated', async () => {
      const messageData = {
        customerId: customer.id,
        content: 'Test message',
        platform: 'WHATSAPP'
      };

      await request(app)
        .post('/api/messages/send')
        .send(messageData)
        .expect(401);
    });
  });

  describe('GET /api/messages', () => {
    it('should get messages', async () => {
      const response = await request(app)
        .get('/api/messages')
        .set('Authorization', `Bearer ${token}`)
        .expect(200);

      expect(Array.isArray(response.body)).toBe(true);
    });

    it('should get messages for a specific customer', async () => {
      const response = await request(app)
        .get(`/api/messages?customerId=${customer.id}`)
        .set('Authorization', `Bearer ${token}`)
        .expect(200);

      expect(Array.isArray(response.body)).toBe(true);
      if (response.body.length > 0) {
        expect(response.body[0].customerId).toBe(customer.id);
      }
    });

    it('should return 401 if not authenticated', async () => {
      await request(app)
        .get('/api/messages')
        .expect(401);
    });
  });
});
```

### 6.2 Frontend Testing

Create a simple test file `frontend/src/App.test.js`:

```javascript
import React from 'react';
import { render, screen, waitFor } from '@testing-library/react';
import { MemoryRouter } from 'react-router-dom';
import App from './App';
import { AuthProvider } from './context/AuthContext';

// Mock the API calls
jest.mock('./services/api', () => ({
  authAPI: {
    verify: jest.fn().mockResolvedValue({ data: { user: { id: '1', name: 'Test User', email: 'test@example.com' } } })
  },
  businessAPI: {
    getBusiness: jest.fn().mockResolvedValue({ 
      data: { 
        id: '1', 
        name: 'Test Business',
        whatsappConnected: true,
        tiktokConnected: false,
        facebookConnected: true,
        instagramConnected: false
      } 
    })
  },
  customerAPI: {
    getCustomers: jest.fn().mockResolvedValue({ data: [] })
  },
  messageAPI: {
    getMessages: jest.fn().mockResolvedValue({ data: [] })
  },
  inventoryAPI: {
    getInventory: jest.fn().mockResolvedValue({ data: [] }),
    getLowStockItems: jest.fn().mockResolvedValue({ data: [] })
  },
  orderAPI: {
    getOrders: jest.fn().mockResolvedValue({ data: [] })
  }
}));

test('renders dashboard when authenticated', async () => {
  render(
    <MemoryRouter initialEntries={['/dashboard']}>
      <AuthProvider>
        <App />
      </AuthProvider>
    </MemoryRouter>
  );

  // Wait for the loading state to finish
  await waitFor(() => {
    expect(screen.getByText('Dashboard')).toBeInTheDocument();
  });

  expect(screen.getByText('Test Business')).toBeInTheDocument();
});

test('renders login page when not authenticated', async () => {
  // Mock localStorage to remove token
  const localStorageMock = {
    getItem: jest.fn(),
    setItem: jest.fn(),
    removeItem: jest.fn(),
    clear: jest.fn()
  };
  global.localStorage = localStorageMock;

  render(
    <MemoryRouter initialEntries={['/']}>
      <AuthProvider>
        <App />
      </AuthProvider>
    </MemoryRouter>
  );

  // Wait for the loading state to finish
  await waitFor(() => {
    expect(screen.getByText('Login')).toBeInTheDocument();
  });
});
```

### 6.3 Deployment

#### Backend Deployment (to Heroku)

1. Create a `Procfile` in the backend directory:
```
web: node server.js
```

2. Update `backend/package.json` to include the start script:
```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js",
  "prisma:generate": "prisma generate",
  "prisma:migrate": "prisma migrate dev",
  "prisma:studio": "prisma studio",
  "test": "jest"
}
```

3. Create a Heroku app and deploy:
```bash
heroku create your-app-name
heroku config:set DATABASE_URL=your-production-database-url
heroku config:set JWT_SECRET=your-jwt-secret
heroku config:set WHATSAPP_API_TOKEN=your-whatsapp-token
heroku config:set WHATSAPP_PHONE_NUMBER_ID=your-whatsapp-phone-id
heroku config:set WHATSAPP_VERIFY_TOKEN=your-whatsapp-verify-token
heroku config:set FACEBOOK_ACCESS_TOKEN=your-facebook-token
heroku config:set FACEBOOK_PAGE_ID=your-facebook-page-id
heroku config:set FACEBOOK_VERIFY_TOKEN=your-facebook-verify-token
heroku config:set INSTAGRAM_ACCESS_TOKEN=your-instagram-token
heroku config:set INSTAGRAM_ACCOUNT_ID=your-instagram-account-id
heroku config:set INSTAGRAM_VERIFY_TOKEN=your-instagram-verify-token
heroku config:set TIKTOK_CLIENT_KEY=your-tiktok-key
heroku config:set TIKTOK_CLIENT_SECRET=your-tiktok-secret

git push heroku main
heroku run npx prisma migrate deploy
heroku run npx prisma generate
```

#### Frontend Deployment (to Netlify)

1. Update `frontend/package.json` to include build and deploy scripts:
```json
"scripts": {
  "start": "react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
}
```

2. Create a `netlify.toml` file in the frontend directory:
```toml
[build]
  command = "npm run build"
  publish = "build"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

3. Create a `.env.production` file in the frontend directory:
```
REACT_APP_API_URL=https://your-backend-app.herokuapp.com/api
```

4. Connect your frontend repository to Netlify and deploy.

## Conclusion

This comprehensive CRM system for local sellers integrates with WhatsApp, TikTok, Facebook, and Instagram to enable efficient customer communication, interaction management, and inventory tracking. The system is built with:

- Backend: PostgreSQL, Prisma, Express.js
- Frontend: React.js, ShadCN UI

Key features include:
1. User authentication and authorization
2. Business profile management
3. Customer database management
4. Cross-platform messaging
5. Inventory tracking with low-stock alerts
6. Order management and tracking
7. Dashboard with key metrics

The system is designed to be scalable and can be extended with additional features such as:
- Analytics and reporting
- Automated responses
- Marketing campaigns
- Integration with payment gateways
- Mobile app development

To run the system locally:
1. Set up PostgreSQL and create a database
2. Configure the `.env` files in both backend and frontend
3. Run `npm install` in both directories
4. Run migrations with `npx prisma migrate dev` in the backend
5. Start the backend with `npm run dev`
6. Start the frontend with `npm start`