model User {
  id       String   @id @default(cuid())
  name     String
  email    String   @unique
  password String
  role     Role     @default(CUSTOMER)
  messages Message[]
}

model Product {
  id       String   @id @default(cuid())
  name     String
  price    Float
  stock    Int
  seller   User     @relation("Seller")
}

model Message {
  id       String   @id @default(cuid())
  text     String
  sender   User     @relation("Sender")
  receiver User     @relation("Receiver")
  createdAt DateTime @default(now())
}

enum Role {
  CUSTOMER
  SELLER
}

npx prisma migrate dev --name init
npx prisma generate

const express = require('express');
const { PrismaClient } = require('@prisma/client');
const app = express();
const prisma = new PrismaClient();

app.use(express.json());

// API Endpoints
app.post('/users', async (req, res) => {
  const { name, email, password } = req.body;
  const user = await prisma.user.create({ data: { name, email, password } });
  res.json(user);
});

app.get('/products', async (req, res) => {
  const products = await prisma.product.findMany();
  res.json(products);
});

app.post('/messages', async (req, res) => {
  const { text, senderId, receiverId } = req.body;
  const message = await prisma.message.create({ data: { text, sender: { connect: { id: senderId } }, receiver: { connect: { id: receiverId } } } });
  res.json(message);
});

app.listen(3000, () => {
  console.log('Server listening on port 3000');
});

npx create-react-app whatsapp-crm-frontend
cd whatsapp-crm-frontend
npm install @shadcn/ui

import React, { useState, useEffect } from 'react';
import { Card, CardHeader, CardTitle, CardContent } from '@shadcn/ui';

function Dashboard() {
  const [products, setProducts] = useState([]);
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    fetch('http://localhost:3000/products')
      .then(response => response.json())
      .then(data => setProducts(data));

    fetch('http://localhost:3000/messages')
      .then(response => response.json())
      .then(data => setMessages(data));
  }, []);

  return (
    <div>
      <Card>
        <CardHeader>
          <CardTitle>Products</CardTitle>
        </CardHeader>
        <CardContent>
          <ul>
            {products.map(product => (
              <li key={product.id}>{product.name}</li>
            ))}
          </ul>
        </CardContent>
      </Card>
      <Card>
        <CardHeader>
          <CardTitle>Messages</CardTitle>
        </CardHeader>
        <CardContent>
          <ul>
            {messages.map(message => (
              <li key={message.id}>{message.text}</li>
            ))}
          </ul>
        </CardContent>
      </Card>
    </div>
  );
}

export default Dashboard;

import React from 'react';
import Dashboard from './Dashboard';

function App() {
  return (
    <div>
      <Dashboard />
    </div>
  );
}

export default App;
npm install jsonwebtoken bcryptjs
model User {
  id       String   @id @default(cuid())
  name     String
  email    String   @unique
  password String
  role     Role     @default(CUSTOMER)
  messages Message[]
}
const bcrypt = require('bcryptjs');

async function hashPassword(password) {
  const salt = await bcrypt.genSalt(10);
  return await bcrypt.hash(password, salt);
}

module.exports = hashPassword;
const { PrismaClient } = require('@prisma/client');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');
const hashPassword = require('../utils/hashPassword');

const prisma = new PrismaClient();

async function register(req, res) {
  const { name, email, password } = req.body;
  const hashedPassword = await hashPassword(password);
  const user = await prisma.user.create({ data: { name, email, password: hashedPassword } });
  res.json(user);
}

async function login(req, res) {
  const { email, password } = req.body;
  const user = await prisma.user.findUnique({ where: { email } });
  if (!user) return res.status(401).json({ message: 'Invalid credentials' });
  const isValidPassword = await bcrypt.compare(password, user.password);
  if (!isValidPassword) return res.status(401).json({ message: 'Invalid credentials' });
  const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET, { expiresIn: '1h' });
  res.json({ token });
}

module.exports = { register, login };
const express = require('express');
const router = express.Router();
const { register, login } = require('../controllers/auth');

router.post('/register', register);
router.post('/login', login);

module.exports = router;
const jwt = require('jsonwebtoken');

function authenticate(req, res, next) {
  const token = req.header('Authorization');
  if (!token) return res.status(401).json({ message: 'Access denied' });
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(400).json({ message: 'Invalid token' });
  }
}

module.exports = authenticate;
const express = require('express');
const app = express();
const authRoutes = require('./routes/auth');
const authenticate = require('./middleware/auth');

app.use('/api/auth', authRoutes);
app.use('/api/protected', authenticate, (req, res) => {
  res.json({ message: 'Hello, authenticated user!' });
});
import React, { useState } from 'react';
import axios from 'axios';

function Login() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState(null);

  const handleSubmit = async (event) => {
    event.preventDefault();
    try {
      const response = await axios.post('http://localhost:3000/api/auth/login', { email, password });
      localStorage.setItem('token', response.data.token);
    } catch (error) {
      setError(error.response.data.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(event) => setEmail(event.target.value)} placeholder="Email" />
      <input type="password" value={password} onChange={(event) => setPassword(event.target.value)} placeholder="Password" />
      <button type="submit">Login</button>
      {error && <p style={{ color: 'red' }}>{error}</p>}
    </form>
  );
}

export default Login;