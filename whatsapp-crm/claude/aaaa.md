# Social Media CRM for Local Sellers

A comprehensive CRM system designed specifically for local sellers to manage customer interactions across WhatsApp, Facebook, Instagram, and TikTok, along with inventory management.

## 🚀 Features

### Customer Management
- **Multi-platform Integration**: Track customers across WhatsApp, Facebook, Instagram, and TikTok
- **Customer Profiles**: Store contact information, social media IDs, and interaction history
- **Tagging System**: Organize customers with custom tags (VIP, Regular, New Customer, etc.)
- **Customer Status Tracking**: Active, Inactive, Blocked status management

### Communication Hub
- **Unified Messaging**: View and respond to messages from all platforms in one place
- **Real-time Chat**: WebSocket-powered real-time messaging
- **Message History**: Complete conversation history with timestamps
- **Quick Replies**: Template messages for faster responses

### Inventory Management
- **Product Catalog**: Manage products with descriptions, prices, and images
- **Stock Tracking**: Real-time inventory updates
- **Low Stock Alerts**: Automatic notifications when stock runs low
- **SKU Management**: Unique product identifiers

### Analytics & Insights
- **Dashboard Overview**: Key metrics and performance indicators
- **Platform Analytics**: See which platforms drive the most engagement
- **Customer Activity**: Track recent interactions and order history
- **Stock Reports**: Monitor inventory levels and trends

## 🛠️ Technology Stack

### Backend
- **Node.js** with Express.js framework
- **PostgreSQL** database
- **Prisma ORM** for database management
- **JWT** for authentication
- **Socket.io** for real-time messaging
- **bcryptjs** for password hashing

### Frontend
- **React.js** with functional components and hooks
- **ShadCN UI** component library
- **Tailwind CSS** for styling
- **Lucide React** for icons

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn package manager

### Backend Setup

1. **Clone and Setup Backend**
```bash
mkdir social-crm-backend
cd social-crm-backend
npm init -y
```

2. **Install Dependencies**
```bash
npm install express cors @prisma/client bcryptjs jsonwebtoken dotenv multer socket.io express-rate-limit
npm install -D nodemon prisma
```

3. **Initialize Prisma**
```bash
npx prisma init
```

4. **Environment Configuration**
Create a `.env` file in the backend root:
```env
DATABASE_URL="postgresql://username:password@localhost:5432/social_crm"
JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"
FRONTEND_URL="http://localhost:3000"
PORT=5000
```

5. **Database Setup**
```bash
# Run migrations
npx prisma migrate dev --name init

# Generate Prisma client
npx prisma generate

# (Optional) Open Prisma Studio to view data
npx prisma studio
```

6. **Start Backend Server**
```bash
npm run dev
```

### Frontend Setup

1. **Create React App**
```bash
npx create-react-app social-crm-frontend
cd social-crm-frontend
```

2. **Install ShadCN UI**
```bash
npx shadcn-ui@latest init
npx shadcn-ui@latest add card button input badge tabs avatar
```

3. **Install Additional Dependencies**
```bash
npm install lucide-react axios socket.io-client
```

4. **Start Frontend**
```bash
npm start
```

## 🔧 Configuration

### Database Schema

The system uses the following main entities:
- **Users**: Seller accounts with authentication
- **Customers**: Customer profiles with multi-platform IDs
- **Products**: Inventory items with stock tracking
- **Messages**: Communication history across platforms
- **Orders**: Transaction records with order items

### API Endpoints

#### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

#### Customers
- `GET /api/customers` - List all customers
- `POST /api/customers` - Create new customer
- `PUT /api/customers/:id` - Update customer

#### Products
- `GET /api/products` - List all products
- `POST /api/products` - Create new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

#### Messages
- `GET /api/messages/:customerId` - Get customer conversation
- `POST /api/messages` - Send new message

#### Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics

## 🔌 Platform Integrations

### WhatsApp Business API
To integrate with WhatsApp, you'll need to:
1. Set up a WhatsApp Business Account
2. Get approved for WhatsApp Business API
3. Configure webhooks for message handling

### Facebook Messenger
1. Create a Facebook App
2. Set up Messenger webhooks
3. Configure page access tokens

### Instagram Direct
1. Connect Instagram Business Account
2. Set up Instagram Basic Display API
3. Configure message webhooks

### TikTok for Business
1. Apply for TikTok for Business API
2. Set up application with required permissions
3. Implement message handling endpoints

## 🚀 Deployment

### Backend Deployment (Heroku Example)
```bash
# Install Heroku CLI and login
heroku create your-crm-backend

# Set environment variables
heroku config:set DATABASE_URL="your-production-db-url"
heroku config:set JWT_SECRET="your-production-jwt-secret"

# Deploy
git push heroku main
```

### Frontend Deployment (Netlify/Vercel)
```bash
# Build for production
npm run build

# Deploy to Netlify or Vercel
# Configure environment variables in deployment platform
```

## 🔒 Security Considerations

1. **Environment Variables**: Never commit sensitive data like JWT secrets or database URLs
2. **Rate Limiting**: Implemented to prevent API abuse
3. **Authentication**: JWT tokens with proper expiration
4. **Input Validation**: Validate all user inputs on both client and server
5. **CORS Configuration**: Properly configure allowed origins
6. **HTTPS**: Always use HTTPS in production

## 📱 Mobile Responsiveness

The frontend is built with mobile-first design:
- Responsive grid layouts
- Touch-friendly interface elements
- Optimized for various screen sizes
- Progressive Web App capabilities (can be added)

## 🔄 Real-time Features

- **WebSocket Connection**: Real-time message updates
- **Live Notifications**: Instant alerts for new messages
- **Status Updates**: Real-time customer status changes
- **Stock Updates**: Live inventory level changes

## 📈 Future Enhancements

### Planned Features
1. **Automated Responses**: AI-powered quick replies
2. **Message Templates**: Predefined message templates
3. **Order Management**: Complete order processing workflow
4. **Analytics Dashboard**: Advanced reporting and insights
5. **Mobile App**: React Native mobile application
6. **Bulk Operations**: Mass messaging and customer management
7. **Integration Marketplace**: Third-party app integrations
8. **Advanced Search**: Full-text search across conversations
9. **File Sharing**: Image and document sharing capabilities
10. **Customer Segmentation**: Advanced customer categorization

### API Extensions
- **Webhook Support**: External integrations via webhooks
- **REST API Documentation**: OpenAPI/Swagger documentation
- **GraphQL Endpoint**: Alternative query interface
- **Bulk APIs**: Batch operations for large datasets

## 🧪 Testing

### Backend Testing
```bash
# Install testing dependencies
npm install -D jest supertest

# Run tests
npm test
```

### Frontend Testing
```bash
# Install testing dependencies
npm install -D @testing-library/react @testing-library/jest-dom

# Run tests
npm test
```

## 📚 API Documentation

### Authentication Required
All endpoints except `/auth/login` and `/auth/register` require JWT authentication via the Authorization header:
```
Authorization: Bearer your-jwt-token
```

### Response Format
All API responses follow this format:
```json
{
  "success": true,
  "data": {}, // Response data
  "message": "Success message"
}
```

### Error Handling
Errors are returned with appropriate HTTP status codes:
```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE"
}
```

## 🎯 Getting Started Checklist

- [ ] Install Node.js and PostgreSQL
- [ ] Set up backend environment variables
- [ ] Run database migrations
- [ ] Start backend server
- [ ] Set up frontend with ShadCN UI
- [ ] Configure API endpoints
- [ ] Start frontend development server
- [ ] Test basic functionality
- [ ] Configure platform integrations
- [ ] Deploy to production

## 💡 Tips for Local Sellers

1. **Start Small**: Begin with WhatsApp integration first
2. **Customer Tags**: Use tags to organize customers by purchase behavior
3. **Stock Alerts**: Set up low stock alerts to never miss sales
4. **Quick Replies**: Create templates for common questions
5. **Regular Backups**: Always backup your customer and product data
6. **Platform Analytics**: Monitor which platforms bring the most customers
7. **Customer Notes**: Keep detailed notes for personalized service

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 📞 Support

For support and questions:
- Create an issue in the GitHub repository
- Check the documentation for common solutions
- Join our community Discord server

---

**Happy Selling! 🛍️**