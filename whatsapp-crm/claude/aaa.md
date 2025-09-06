import React, { useState, useEffect } from 'react';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Badge } from '@/components/ui/badge';
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { 
  MessageCircle, 
  Users, 
  Package, 
  TrendingUp, 
  AlertTriangle,
  Phone,
  Mail,
  Search,
  Plus,
  Send,
  Facebook,
  Instagram,
  MessageSquare
} from 'lucide-react';

// Mock data for demo
const mockData = {
  stats: {
    customers: 148,
    products: 67,
    messages: 1247,
    orders: 89,
    lowStockProducts: 7
  },
  customers: [
    {
      id: '1',
      name: 'John Doe',
      phone: '+234 801 234 5678',
      email: 'john@example.com',
      whatsappId: 'john_wa',
      facebookId: 'john_fb',
      instagramId: 'john_ig',
      avatar: null,
      tags: ['VIP', 'Regular'],
      status: 'ACTIVE',
      lastMessage: 'Thanks for the quick delivery!',
      lastMessageTime: '2 mins ago',
      orderCount: 5
    },
    {
      id: '2',
      name: 'Sarah Wilson',
      phone: '+234 802 345 6789',
      email: 'sarah@example.com',
      whatsappId: 'sarah_wa',
      avatar: null,
      tags: ['New Customer'],
      status: 'ACTIVE',
      lastMessage: 'Do you have this in blue?',
      lastMessageTime: '1 hour ago',
      orderCount: 2
    }
  ],
  products: [
    {
      id: '1',
      name: 'Premium T-Shirt',
      description: 'High quality cotton t-shirt',
      price: 2500,
      stock: 25,
      sku: 'TSH001',
      category: 'Clothing',
      isActive: true
    },
    {
      id: '2',
      name: 'Wireless Earbuds',
      description: 'Bluetooth wireless earbuds',
      price: 8500,
      stock: 3,
      sku: 'EAR001',
      category: 'Electronics',
      isActive: true
    }
  ],
  messages: [
    {
      id: '1',
      content: 'Hello! I saw your product on Instagram',
      platform: 'INSTAGRAM',
      direction: 'INBOUND',
      status: 'READ',
      createdAt: new Date('2024-08-30T10:30:00'),
      customer: { name: 'John Doe' }
    },
    {
      id: '2',
      content: 'Hi John! Thank you for your interest. Which product are you looking at?',
      platform: 'INSTAGRAM',
      direction: 'OUTBOUND',
      status: 'DELIVERED',
      createdAt: new Date('2024-08-30T10:31:00'),
      customer: { name: 'John Doe' }
    }
  ]
};

// Platform icon component
const PlatformIcon = ({ platform, size = 16 }) => {
  const icons = {
    WHATSAPP: MessageSquare,
    FACEBOOK: Facebook,
    INSTAGRAM: Instagram,
    TIKTOK: MessageCircle
  };
  const Icon = icons[platform] || MessageCircle;
  return <Icon size={size} className="text-gray-600" />;
};

// Dashboard Stats Component
const DashboardStats = ({ stats }) => {
  const statCards = [
    { title: 'Total Customers', value: stats.customers, icon: Users, color: 'text-blue-600' },
    { title: 'Products', value: stats.products, icon: Package, color: 'text-green-600' },
    { title: 'Messages Today', value: stats.messages, icon: MessageCircle, color: 'text-purple-600' },
    { title: 'Orders', value: stats.orders, icon: TrendingUp, color: 'text-orange-600' },
  ];

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
      {statCards.map((stat, index) => {
        const Icon = stat.icon;
        return (
          <Card key={index}>
            <CardContent className="p-6">
              <div className="flex items-center justify-between">
                <div>
                  <p className="text-sm font-medium text-gray-600">{stat.title}</p>
                  <p className="text-2xl font-bold">{stat.value}</p>
                </div>
                <Icon className={`h-8 w-8 ${stat.color}`} />
              </div>
            </CardContent>
          </Card>
        );
      })}
      {stats.lowStockProducts > 0 && (
        <Card className="border-orange-200 bg-orange-50">
          <CardContent className="p-6">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm font-medium text-orange-600">Low Stock Alert</p>
                <p className="text-2xl font-bold text-orange-700">{stats.lowStockProducts}</p>
              </div>
              <AlertTriangle className="h-8 w-8 text-orange-600" />
            </div>
          </CardContent>
        </Card>
      )}
    </div>
  );
};

// Customer List Component
const CustomerList = ({ customers }) => {
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedCustomer, setSelectedCustomer] = useState(null);

  const filteredCustomers = customers.filter(customer =>
    customer.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    customer.phone.includes(searchTerm)
  );

  return (
    <div className="space-y-4">
      <div className="flex gap-4">
        <div className="relative flex-1">
          <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
          <Input
            placeholder="Search customers..."
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
            className="pl-10"
          />
        </div>
        <Button>
          <Plus className="h-4 w-4 mr-2" />
          Add Customer
        </Button>
      </div>

      <div className="grid gap-4">
        {filteredCustomers.map((customer) => (
          <Card key={customer.id} className="cursor-pointer hover:shadow-md transition-shadow">
            <CardContent className="p-4">
              <div className="flex items-center justify-between">
                <div className="flex items-center space-x-4">
                  <Avatar>
                    <AvatarImage src={customer.avatar} />
                    <AvatarFallback>{customer.name.charAt(0)}</AvatarFallback>
                  </Avatar>
                  <div>
                    <h3 className="font-semibold">{customer.name}</h3>
                    <div className="flex items-center space-x-2 text-sm text-gray-600">
                      <Phone className="h-3 w-3" />
                      <span>{customer.phone}</span>
                      {customer.email && (
                        <>
                          <Mail className="h-3 w-3 ml-2" />
                          <span>{customer.email}</span>
                        </>
                      )}
                    </div>
                    {customer.lastMessage && (
                      <p className="text-sm text-gray-500 mt-1">
                        Last: {customer.lastMessage} • {customer.lastMessageTime}
                      </p>
                    )}
                  </div>
                </div>
                <div className="flex flex-col items-end space-y-2">
                  <div className="flex space-x-1">
                    {customer.tags.map((tag, index) => (
                      <Badge key={index} variant="secondary" className="text-xs">
                        {tag}
                      </Badge>
                    ))}
                  </div>
                  <div className="flex items-center space-x-2">
                    {customer.whatsappId && <PlatformIcon platform="WHATSAPP" />}
                    {customer.facebookId && <PlatformIcon platform="FACEBOOK" />}
                    {customer.instagramId && <PlatformIcon platform="INSTAGRAM" />}
                    <Badge variant="outline" className="text-xs">
                      {customer.orderCount} orders
                    </Badge>
                  </div>
                </div>
              </div>
            </CardContent>
          </Card>
        ))}
      </div>
    </div>
  );
};

// Product List Component
const ProductList = ({ products }) => {
  const [searchTerm, setSearchTerm] = useState('');

  const filteredProducts = products.filter(product =>
    product.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    product.sku.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="space-y-4">
      <div className="flex gap-4">
        <div className="relative flex-1">
          <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 h-4 w-4" />
          <Input
            placeholder="Search products..."
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
            className="pl-10"
          />
        </div>
        <Button>
          <Plus className="h-4 w-4 mr-2" />
          Add Product
        </Button>
      </div>

      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
        {filteredProducts.map((product) => (
          <Card key={product.id}>
            <CardContent className="p-4">
              <div className="space-y-2">
                <div className="flex justify-between items-start">
                  <h3 className="font-semibold">{product.name}</h3>
                  <Badge variant={product.stock <= 5 ? "destructive" : "secondary"}>
                    {product.stock} left
                  </Badge>
                </div>
                <p className="text-sm text-gray-600">{product.description}</p>
                <div className="flex justify-between items-center">
                  <span className="font-bold text-lg">₦{product.price.toLocaleString()}</span>
                  <Badge variant="outline">{product.sku}</Badge>
                </div>
                <div className="flex gap-2">
                  <Button size="sm" variant="outline" className="flex-1">
                    Edit
                  </Button>
                  <Button size="sm" className="flex-1">
                    Update Stock
                  </Button>
                </div>
              </div>
            </CardContent>
          </Card>
        ))}
      </div>
    </div>
  );
};

// Messages Component
const MessagesView = ({ messages }) => {
  const [newMessage, setNewMessage] = useState('');
  const [selectedPlatform, setSelectedPlatform] = useState('WHATSAPP');

  return (
    <div className="space-y-4">
      <Card>
        <CardHeader>
          <CardTitle className="flex items-center justify-between">
            Recent Messages
            <Badge variant="secondary">{messages.length} total</Badge>
          </CardTitle>
        </CardHeader>
        <CardContent>
          <div className="space-y-4 max-h-96 overflow-y-auto">
            {messages.map((message) => (
              <div key={message.id} className={`flex ${message.direction === 'OUTBOUND' ? 'justify-end' : 'justify-start'}`}>
                <div className={`max-w-xs lg:max-w-md px-4 py-2 rounded-lg ${
                  message.direction === 'OUTBOUND' 
                    ? 'bg-blue-500 text-white' 
                    : 'bg-gray-100 text-gray-800'
                }`}>
                  <div className="flex items-center space-x-2 mb-1">
                    <PlatformIcon platform={message.platform} size={14} />
                    <span className="text-xs opacity-75">
                      {message.direction === 'OUTBOUND' ? 'You' : message.customer.name}
                    </span>
                  </div>
                  <p className="text-sm">{message.content}</p>
                  <p className="text-xs opacity-75 mt-1">
                    {new Date(message.createdAt).toLocaleTimeString()}
                  </p>
                </div>
              </div>
            ))}
          </div>
          
          <div className="mt-4 border-t pt-4">
            <div className="flex space-x-2">
              <select 
                value={selectedPlatform}
                onChange={(e) => setSelectedPlatform(e.target.value)}
                className="px-3 py-2 border rounded-md text-sm"
              >
                <option value="WHATSAPP">WhatsApp</option>
                <option value="FACEBOOK">Facebook</option>
                <option value="INSTAGRAM">Instagram</option>
                <option value="TIKTOK">TikTok</option>
              </select>
              <Input
                placeholder="Type your message..."
                value={newMessage}
                onChange={(e) => setNewMessage(e.target.value)}
                className="flex-1"
              />
              <Button>
                <Send className="h-4 w-4" />
              </Button>
            </div>
          </div>
        </CardContent>
      </Card>
    </div>
  );
};

// Main CRM App Component
const SocialMediaCRM = () => {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [data, setData] = useState(mockData);

  return (
    <div className="min-h-screen bg-gray-50">
      <header className="bg-white shadow-sm border-b">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center py-4">
            <div className="flex items-center space-x-4">
              <h1 className="text-2xl font-bold text-gray-900">Social CRM</h1>
              <Badge variant="secondary">Local Seller Edition</Badge>
            </div>
            <div className="flex items-center space-x-4">
              <Button variant="outline" size="sm">
                <MessageCircle className="h-4 w-4 mr-2" />
                Quick Reply
              </Button>
              <Avatar>
                <AvatarFallback>LS</AvatarFallback>
              </Avatar>
            </div>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <Tabs value={activeTab} onValueChange={setActiveTab} className="space-y-6">
          <TabsList className="grid w-full grid-cols-4">
            <TabsTrigger value="dashboard">Dashboard</TabsTrigger>
            <TabsTrigger value="customers">Customers</TabsTrigger>
            <TabsTrigger value="products">Products</TabsTrigger>
            <TabsTrigger value="messages">Messages</TabsTrigger>
          </TabsList>

          <TabsContent value="dashboard" className="space-y-6">
            <DashboardStats stats={data.stats} />
            
            <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
              <Card>
                <CardHeader>
                  <CardTitle>Recent Customer Activity</CardTitle>
                </CardHeader>
                <CardContent>
                  <div className="space-y-4">
                    {data.customers.slice(0, 3).map((customer) => (
                      <div key={customer.id} className="flex items-center space-x-3 p-3 rounded-lg bg-gray-50">
                        <Avatar className="h-8 w-8">
                          <AvatarFallback className="text-xs">{customer.name.charAt(0)}</AvatarFallback>
                        </Avatar>
                        <div className="flex-1">
                          <p className="text-sm font-medium">{customer.name}</p>
                          <p className="text-xs text-gray-500">{customer.lastMessage}</p>
                        </div>
                        <Badge variant="secondary" className="text-xs">{customer.lastMessageTime}</Badge>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle>Low Stock Alerts</CardTitle>
                </CardHeader>
                <CardContent>
                  <div className="space-y-4">
                    {data.products.filter(p => p.stock <= 5).map((product) => (
                      <div key={product.id} className="flex items-center justify-between p-3 rounded-lg bg-orange-50 border border-orange-200">
                        <div>
                          <p className="text-sm font-medium">{product.name}</p>
                          <p className="text-xs text-gray-600">SKU: {product.sku}</p>
                        </div>
                        <div className="text-right">
                          <Badge variant="destructive" className="text-xs">{product.stock} left</Badge>
                          <Button size="sm" className="ml-2" variant="outline">
                            Restock
                          </Button>
                        </div>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>
            </div>

            <Card>
              <CardHeader>
                <CardTitle>Platform Performance</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
                  <div className="text-center p-4 bg-green-50 rounded-lg">
                    <PlatformIcon platform="WHATSAPP" size={24} />
                    <p className="text-sm font-medium mt-2">WhatsApp</p>
                    <p className="text-2xl font-bold text-green-600">67%</p>
                    <p className="text-xs text-gray-500">of messages</p>
                  </div>
                  <div className="text-center p-4 bg-blue-50 rounded-lg">
                    <PlatformIcon platform="FACEBOOK" size={24} />
                    <p className="text-sm font-medium mt-2">Facebook</p>
                    <p className="text-2xl font-bold text-blue-600">18%</p>
                    <p className="text-xs text-gray-500">of messages</p>
                  </div>
                  <div className="text-center p-4 bg-purple-50 rounded-lg">
                    <PlatformIcon platform="INSTAGRAM" size={24} />
                    <p className="text-sm font-medium mt-2">Instagram</p>
                    <p className="text-2xl font-bold text-purple-600">12%</p>
                    <p className="text-xs text-gray-500">of messages</p>
                  </div>
                  <div className="text-center p-4 bg-gray-50 rounded-lg">
                    <PlatformIcon platform="TIKTOK" size={24} />
                    <p className="text-sm font-medium mt-2">TikTok</p>
                    <p className="text-2xl font-bold text-gray-600">3%</p>
                    <p className="text-xs text-gray-500">of messages</p>
                  </div>
                </div>
              </CardContent>
            </Card>
          </TabsContent>

          <TabsContent value="customers">
            <CustomerList customers={data.customers} />
          </TabsContent>

          <TabsContent value="products">
            <ProductList products={data.products} />
          </TabsContent>

          <TabsContent value="messages">
            <MessagesView messages={data.messages} />
          </TabsContent>
        </Tabs>
      </main>
    </div>
  );
};

export default SocialMediaCRM;