// Enhanced Backend - Advanced Messaging Implementation

// 1. WhatsApp Business API Integration (webhooks.js)
const express = require('express');
const axios = require('axios');
const { PrismaClient } = require('@prisma/client');

const prisma = new PrismaClient();

// WhatsApp Business API Configuration
const WHATSAPP_TOKEN = process.env.WHATSAPP_ACCESS_TOKEN;
const WHATSAPP_PHONE_ID = process.env.WHATSAPP_PHONE_NUMBER_ID;
const WEBHOOK_VERIFY_TOKEN = process.env.WEBHOOK_VERIFY_TOKEN;

// WhatsApp Webhook Verification
app.get('/webhook/whatsapp', (req, res) => {
  const mode = req.query['hub.mode'];
  const token = req.query['hub.verify_token'];
  const challenge = req.query['hub.challenge'];

  if (mode && token === WEBHOOK_VERIFY_TOKEN) {
    res.status(200).send(challenge);
  } else {
    res.sendStatus(403);
  }
});

// WhatsApp Incoming Message Handler
app.post('/webhook/whatsapp', async (req, res) => {
  try {
    const body = req.body;
    
    if (body.object === 'whatsapp_business_account') {
      body.entry.forEach(async (entry) => {
        entry.changes.forEach(async (change) => {
          if (change.field === 'messages') {
            const messages = change.value.messages;
            
            if (messages) {
              for (const message of messages) {
                await processIncomingWhatsAppMessage(message, change.value.metadata.phone_number_id);
              }
            }
          }
        });
      });
    }
    
    res.status(200).send('OK');
  } catch (error) {
    console.error('WhatsApp webhook error:', error);
    res.status(500).send('Error');
  }
});

// Process incoming WhatsApp messages
async function processIncomingWhatsAppMessage(message, phoneNumberId) {
  try {
    const senderPhone = message.from;
    const messageText = message.text?.body || message.image?.caption || '[Media]';
    
    // Find or create customer
    let customer = await prisma.customer.findFirst({
      where: { 
        OR: [
          { phone: senderPhone },
          { whatsappId: senderPhone }
        ]
      }
    });
    
    if (!customer) {
      // Auto-create customer from WhatsApp contact
      const contactInfo = await getWhatsAppContactInfo(senderPhone);
      customer = await prisma.customer.create({
        data: {
          name: contactInfo.profile?.name || `Customer ${senderPhone.slice(-4)}`,
          phone: senderPhone,
          whatsappId: senderPhone,
          sellerId: await getSellerIdFromPhoneNumber(phoneNumberId),
          tags: ['WhatsApp', 'New'],
          status: 'ACTIVE'
        }
      });
    }
    
    // Save message to database
    const savedMessage = await prisma.message.create({
      data: {
        content: messageText,
        platform: 'WHATSAPP',
        messageId: message.id,
        direction: 'INBOUND',
        status: 'RECEIVED',
        customerId: customer.id,
        sellerId: customer.sellerId,
        attachments: message.image ? [message.image.id] : []
      },
      include: {
        customer: true,
        seller: true
      }
    });
    
    // Real-time notification to seller
    io.to(`seller_${customer.sellerId}`).emit('new_message', {
      ...savedMessage,
      isNewCustomer: customer.createdAt > new Date(Date.now() - 5000) // Created in last 5 seconds
    });
    
    // Auto-reply with smart suggestions
    await sendSmartAutoReply(customer, messageText);
    
  } catch (error) {
    console.error('Error processing WhatsApp message:', error);
  }
}

// Smart Auto-Reply System
async function sendSmartAutoReply(customer, incomingMessage) {
  const lowerMessage = incomingMessage.toLowerCase();
  
  // Keyword-based responses with stock integration
  if (lowerMessage.includes('price') || lowerMessage.includes('cost')) {
    const products = await prisma.product.findMany({
      where: { sellerId: customer.sellerId, isActive: true },
      take: 3,
      orderBy: { updatedAt: 'desc' }
    });
    
    let reply = "Here are some of our latest products:\n\n";
    products.forEach(product => {
      reply += `📦 ${product.name}\n💰 ₦${product.price.toLocaleString()}\n📊 ${product.stock} in stock\n\n`;
    });
    reply += "Which one interests you? 😊";
    
    await sendWhatsAppMessage(customer.whatsappId, reply);
    
  } else if (lowerMessage.includes('stock') || lowerMessage.includes('available')) {
    const availableProducts = await prisma.product.count({
      where: { sellerId: customer.sellerId, isActive: true, stock: { gt: 0 } }
    });
    
    await sendWhatsAppMessage(
      customer.whatsappId, 
      `We currently have ${availableProducts} different products in stock! 🛍️\n\nWhat are you looking for? I can check specific items for you! 📦`
    );
    
  } else if (lowerMessage.includes('hello') || lowerMessage.includes('hi')) {
    const seller = await prisma.user.findUnique({
      where: { id: customer.sellerId }
    });
    
    await sendWhatsAppMessage(
      customer.whatsappId,
      `Hello ${customer.name}! 👋\n\nWelcome to ${seller.name}'s store! How can I help you today?\n\n📱 Browse products\n💬 Ask questions\n📦 Check stock\n🚚 Order updates`
    );
  }
}

// Send WhatsApp Message
async function sendWhatsAppMessage(to, message, type = 'text') {
  try {
    const response = await axios.post(
      `https://graph.facebook.com/v17.0/${WHATSAPP_PHONE_ID}/messages`,
      {
        messaging_product: 'whatsapp',
        to: to,
        type: type,
        text: { body: message }
      },
      {
        headers: {
          'Authorization': `Bearer ${WHATSAPP_TOKEN}`,
          'Content-Type': 'application/json',
        },
      }
    );
    
    return response.data;
  } catch (error) {
    console.error('Error sending WhatsApp message:', error);
    throw error;
  }
}

// 2. Enhanced Customer Intelligence System
async function getCustomerInsights(customerId) {
  const customer = await prisma.customer.findUnique({
    where: { id: customerId },
    include: {
      messages: {
        orderBy: { createdAt: 'desc' },
        take: 50
      },
      orders: {
        include: { items: { include: { product: true } } }
      }
    }
  });
  
  // Calculate customer metrics
  const totalSpent = customer.orders.reduce((sum, order) => sum + order.total, 0);
  const avgOrderValue = customer.orders.length > 0 ? totalSpent / customer.orders.length : 0;
  const lastOrderDate = customer.orders[0]?.createdAt;
  const messageFrequency = calculateMessageFrequency(customer.messages);
  const preferredProducts = getPreferredProducts(customer.orders);
  const responseTime = calculateAverageResponseTime(customer.messages);
  
  return {
    totalSpent,
    avgOrderValue,
    lastOrderDate,
    messageFrequency,
    preferredProducts,
    responseTime,
    customerValue: calculateCustomerValue(totalSpent, customer.orders.length, messageFrequency),
    nextBestAction: suggestNextBestAction(customer)
  };
}

// 3. Smart Inventory Alerts & Suggestions
async function getInventoryInsights(sellerId) {
  const products = await prisma.product.findMany({
    where: { sellerId },
    include: {
      orderItems: {
        include: { order: true }
      }
    }
  });
  
  const insights = products.map(product => {
    const sales = product.orderItems.length;
    const revenue = product.orderItems.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    const avgSalesPerWeek = calculateWeeklySales(product.orderItems);
    const stockDays = product.stock / (avgSalesPerWeek / 7);
    
    return {
      ...product,
      sales,
      revenue,
      avgSalesPerWeek,
      stockDays,
      status: getStockStatus(product.stock, stockDays),
      reorderSuggestion: stockDays < 7 ? Math.ceil(avgSalesPerWeek * 4) : 0
    };
  });
  
  return {
    products: insights,
    totalRevenue: insights.reduce((sum, p) => sum + p.revenue, 0),
    fastMovers: insights.filter(p => p.avgSalesPerWeek > 2),
    slowMovers: insights.filter(p => p.avgSalesPerWeek < 0.5),
    criticalStock: insights.filter(p => p.stockDays < 3),
    reorderAlerts: insights.filter(p => p.reorderSuggestion > 0)
  };
}

// 4. Advanced Message Templates & Quick Actions
const messageTemplates = {
  welcome: (customerName, sellerName) => 
    `Hello ${customerName}! 👋 Welcome to ${sellerName}'s store. How can I help you today?`,
  
  priceInquiry: (products) => {
    let message = "Here are our current prices:\n\n";
    products.forEach(p => {
      message += `📦 ${p.name} - ₦${p.price.toLocaleString()}\n`;
      if (p.stock < 5) message += `⚠️ Only ${p.stock} left!\n`;
      message += "\n";
    });
    return message;
  },
  
  stockUpdate: (productName, newStock) =>
    `🔄 Stock Update: ${productName} is back in stock! We now have ${newStock} units available. Order now! 🛍️`,
  
  orderConfirmation: (orderNumber, total, items) =>
    `✅ Order Confirmed!\n\nOrder #${orderNumber}\nTotal: ₦${total.toLocaleString()}\n\nItems:\n${items.map(item => `• ${item.quantity}x ${item.product.name}`).join('\n')}\n\nWe'll process this shortly! 📦`,
  
  lowStockAlert: (productName, remaining) =>
    `⚠️ Hurry! Only ${remaining} units of ${productName} left in stock. Order now to avoid disappointment! 🏃‍♂️💨`
};

// 5. Customer Engagement Scoring
function calculateCustomerEngagementScore(customer, messages, orders) {
  let score = 0;
  
  // Recency (last 30 days activity)
  const lastActivity = Math.max(
    new Date(messages[0]?.createdAt || 0),
    new Date(orders[0]?.createdAt || 0)
  );
  const daysSinceActivity = (Date.now() - lastActivity) / (1000 * 60 * 60 * 24);
  score += daysSinceActivity < 7 ? 30 : daysSinceActivity < 30 ? 15 : 5;
  
  // Frequency
  const messageCount = messages.filter(m => 
    new Date(m.createdAt) > new Date(Date.now() - 30 * 24 * 60 * 60 * 1000)
  ).length;
  score += Math.min(messageCount * 2, 25);
  
  // Monetary value
  const totalSpent = orders.reduce((sum, order) => sum + order.total, 0);
  score += Math.min(totalSpent / 1000, 30);
  
  // Order frequency
  const orderCount = orders.length;
  score += Math.min(orderCount * 5, 15);
  
  return Math.min(score, 100);
}

// 6. Automated Marketing Campaigns
async function runAutomatedCampaigns() {
  // Re-engagement campaign for inactive customers
  const inactiveCustomers = await prisma.customer.findMany({
    where: {
      messages: {
        none: {
          createdAt: {
            gte: new Date(Date.now() - 14 * 24 * 60 * 60 * 1000) // 14 days
          }
        }
      },
      status: 'ACTIVE'
    },
    include: { seller: true }
  });
  
  for (const customer of inactiveCustomers) {
    await sendWhatsAppMessage(
      customer.whatsappId,
      `Hi ${customer.name}! 😊 We miss you at ${customer.seller.name}'s store. Check out our new arrivals! Special 10% off for returning customers. Use code: WELCOME10 🎁`
    );
  }
  
  // Low stock alerts to interested customers
  const lowStockProducts = await prisma.product.findMany({
    where: { stock: { lte: 5 } },
    include: {
      orderItems: {
        include: { order: { include: { customer: true } } }
      }
    }
  });
  
  for (const product of lowStockProducts) {
    const interestedCustomers = [...new Set(
      product.orderItems.map(item => item.order.customer)
    )];
    
    for (const customer of interestedCustomers) {
      await sendWhatsAppMessage(
        customer.whatsappId,
        messageTemplates.lowStockAlert(product.name, product.stock)
      );
    }
  }
}

// 7. Enhanced API Endpoints for Advanced Features
app.get('/api/customers/:id/insights', authenticateToken, async (req, res) => {
  try {
    const insights = await getCustomerInsights(req.params.id);
    res.json(insights);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/inventory/insights', authenticateToken, async (req, res) => {
  try {
    const insights = await getInventoryInsights(req.user.userId);
    res.json(insights);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/messages/template', authenticateToken, async (req, res) => {
  try {
    const { customerId, templateType, data } = req.body;
    
    const customer = await prisma.customer.findUnique({
      where: { id: customerId },
      include: { seller: true }
    });
    
    let message = '';
    switch (templateType) {
      case 'welcome':
        message = messageTemplates.welcome(customer.name, customer.seller.name);
        break;
      case 'priceInquiry':
        const products = await prisma.product.findMany({
          where: { sellerId: customer.sellerId, isActive: true }
        });
        message = messageTemplates.priceInquiry(products);
        break;
      // Add more template cases
    }
    
    const whatsappResult = await sendWhatsAppMessage(customer.whatsappId, message);
    
    const savedMessage = await prisma.message.create({
      data: {
        content: message,
        platform: 'WHATSAPP',
        messageId: whatsappResult.messages[0].id,
        direction: 'OUTBOUND',
        status: 'SENT',
        customerId: customer.id,
        sellerId: customer.sellerId
      }
    });
    
    res.json(savedMessage);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// 8. Bulk Operations
app.post('/api/messages/broadcast', authenticateToken, async (req, res) => {
  try {
    const { customerIds, message, scheduleTime } = req.body;
    
    const customers = await prisma.customer.findMany({
      where: { 
        id: { in: customerIds },
        sellerId: req.user.userId,
        status: 'ACTIVE'
      }
    });
    
    const results = [];
    for (const customer of customers) {
      try {
        const whatsappResult = await sendWhatsAppMessage(customer.whatsappId, message);
        
        const savedMessage = await prisma.message.create({
          data: {
            content: message,
            platform: 'WHATSAPP',
            messageId: whatsappResult.messages[0].id,
            direction: 'OUTBOUND',
            status: 'SENT',
            customerId: customer.id,
            sellerId: customer.sellerId
          }
        });
        
        results.push({ customerId: customer.id, success: true, messageId: savedMessage.id });
      } catch (error) {
        results.push({ customerId: customer.id, success: false, error: error.message });
      }
    }
    
    res.json({ results, total: customers.length });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

module.exports = {
  sendWhatsAppMessage,
  processIncomingWhatsAppMessage,
  getCustomerInsights,
  getInventoryInsights,
  messageTemplates
};