import React, { useState, useEffect, useRef } from 'react';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Badge } from '@/components/ui/badge';
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { 
  MessageCircle, Users, Package, TrendingUp, AlertTriangle, Phone, Mail, Search, Plus, Send, 
  Facebook, Instagram, MessageSquare, Star, Clock, DollarSign, ShoppingCart, 
  Zap, Target, TrendingDown, RefreshCw, Bell, CheckCircle, AlertCircle, 
  BarChart3, PieChart, Activity, Sparkles, Rocket, Crown, Gift, Timer
} from 'lucide-react';

// Enhanced Mock Data with Customer Intelligence
const enhancedMockData = {
  stats: {
    customers: 148,
    activeToday: 23,
    messages: 89,
    responseTime: '2.3 min',
    conversionRate: '34%',
    revenue: 450000,
    orders: 67,
    lowStockAlerts: 5
  },
  customerInsights: [
    {
      id: '1',
      name: 'Fatima Ibrahim',
      phone: '+234 801 234 5678',
      whatsappId: 'fatima_wa',
      avatar: null,
      tags: ['VIP', 'High Value'],
      status: 'ACTIVE',
      lastMessage: 'When will the new phones arrive?',
      lastMessageTime: '3 mins ago',
      platform: 'WHATSAPP',
      engagementScore: 95,
      totalSpent: 125000,
      avgOrderValue: 25000,
      orderCount: 5,
      responseRate: '98%',
      lastOrderDays: 3,
      predictedValue: 45000,
      customerSince: '3 months ago',
      preferredCategories: ['Electronics', 'Accessories'],
      buyingPattern: 'Regular buyer, prefers premium items',
      nextBestAction: 'Offer exclusive preview of new arrivals'
    },
    {
      id: '2',
      name: 'Ahmed Musa',
      phone: '+234 802 345 6789',
      whatsappId: 'ahmed_wa',
      avatar: null,
      tags: ['New Customer', 'Price Sensitive'],
      status: 'ACTIVE',
      lastMessage: 'Do you have any discounts?',
      lastMessageTime: '15 mins ago',
      platform: 'WHATSAPP',
      engagementScore: 67,
      totalSpent: 12000,
      avgOrderValue: 6000,
      orderCount: 2,
      responseRate: '85%',
      lastOrderDays: 12,
      predictedValue: 18000,
      customerSince: '2 weeks ago',
      preferredCategories: ['Clothing'],
      buyingPattern: 'Price conscious, waits for promotions',
      nextBestAction: 'Send discount code for next purchase'
    }
  ],
  inventoryInsights: {
    totalProducts: 45,
    totalValue: 890000,
    fastMovers: [
      { name: 'iPhone Case', sales: 23, stock: 8, weeklyVelocity: 5.2, daysLeft: 11 },
      { name: 'Bluetooth Speaker', sales: 18, stock: 15, weeklyVelocity: 4.1, daysLeft: 26 }
    ],
    criticalStock: [
      { name: 'Samsung Earbuds', stock: 2, weeklyVelocity: 3.1, daysLeft: 4, reorderSuggestion: 15 },
      { name: 'Phone Charger', stock: 3, weeklyVelocity: 2.8, daysLeft: 7, reorderSuggestion: 12 }
    ],
    revenue: 450000,
    profit: 135000
  },
  messageTemplates: [
    { id: 1, name: 'Welcome New Customer', message: 'Hello! 👋 Welcome to our store. How can I help you today?', category: 'greeting' },
    { id: 2, name: 'Price List', message: 'Here are our current prices for popular items...', category: 'sales' },
    { id: 3, name: 'Stock Alert', message: 'Great news! The item you asked about is back in stock! 📦', category: 'inventory' },
    { id: 4, name: 'Payment Reminder', message: 'Hi! Just a friendly reminder about your pending order...', category: 'payment' }
  ],
  automatedCampaigns: [
    { name: 'Re-engagement', active: true, sent: 45, opened: 32, converted: 8 },
    { name: 'Low Stock Alerts', active: true, sent: 23, opened: 21, converted: 12 },
    { name: 'VIP Exclusive Offers', active: false, sent: 0, opened: 0, converted: 0 }
  ]
};

// Enhanced Customer Intelligence Card
const CustomerIntelligenceCard = ({ customer }) => {
  const getEngagementColor = (score) => {
    if (score >= 80) return 'text-green-600 bg-green-50 border-green-200';
    if (score >= 60) return 'text-yellow-600 bg-yellow-50 border-yellow-200';
    return 'text-red-600 bg-red-50 border-red-200';
  };

  const getValueBadge = (totalSpent) => {
    if (totalSpent >= 100000) return { label: 'VIP', color: 'bg-purple-500' };
    if (totalSpent >= 50000) return { label: 'High Value', color: 'bg-blue-500' };
    if (totalSpent >= 20000) return { label: 'Regular', color: 'bg-green-500' };
    return { label: 'New', color: 'bg-gray-500' };
  };

  const valueBadge = getValueBadge(customer.totalSpent);

  return (
    <Card className="hover:shadow-lg transition-all duration-200">
      <CardContent className="p-4">
        <div className="flex items-center justify-between mb-3">
          <div className="flex items-center space-x-3">
            <Avatar className="h-12 w-12">
              <AvatarFallback className="bg-gradient-to-r from-blue-400 to-purple-500 text-white">
                {customer.name.charAt(0)}
              </AvatarFallback>
            </Avatar>
            <div>
              <div className="flex items-center space-x-2">
                <h3 className="font-semibold text-lg">{customer.name}</h3>
                <Badge className={`${valueBadge.color} text-white text-xs`}>
                  <Crown className="w-3 h-3 mr-1" />
                  {valueBadge.label}
                </Badge>
              </div>
              <p className="text-sm text-gray-600">{customer.customerSince}</p>
            </div>
          </div>
          <div className={`px-3 py-1 rounded-full border text-sm font-medium ${getEngagementColor(customer.engagementScore)}`}>
            <Activity className="w-4 h-4 inline mr-1" />
            {customer.engagementScore}% engaged
          </div>
        </div>

        {/* Customer Metrics */}
        <div className="grid grid-cols-3 gap-3 mb-3">
          <div className="text-center p-2 bg-blue-50 rounded-lg">
            <DollarSign className="w-5 h-5 text-blue-600 mx-auto mb-1" />
            <p className="text-sm font-medium">₦{customer.totalSpent.toLocaleString()}</p>
            <p className="text-xs text-gray-500">Total Spent</p>
          </div>
          <div className="text-center p-2 bg-green-50 rounded-lg">
            <ShoppingCart className="w-5 h-5 text-green-600 mx-auto mb-1" />
            <p className="text-sm font-medium">{customer.orderCount}</p>
            <p className="text-xs text-gray-500">Orders</p>
          </div>
          <div className="text-center p-2 bg-purple-50 rounded-lg">
            <Target className="w-5 h-5 text-purple-600 mx-auto mb-1" />
            <p className="text-sm font-medium">₦{customer.predictedValue.toLocaleString()}</p>
            <p className="text-xs text-gray-500">Predicted Value</p>
          </div>
        </div>

        {/* Last Message */}
        <div className="bg-gray-50 p-3 rounded-lg mb-3">
          <div className="flex items-center justify-between mb-1">
            <div className="flex items-center space-x-1">
              <MessageSquare className="w-4 h-4 text-green-600" />
              <span className="text-xs text-gray-500">Latest message</span>
            </div>
            <span className="text-xs text-gray-400">{customer.lastMessageTime}</span>
          </div>
          <p className="text-sm text-gray-700">"{customer.lastMessage}"</p>
        </div>

        {/* AI Recommendation */}
        <div className="bg-gradient-to-r from-yellow-50 to-orange-50 p-3 rounded-lg border border-yellow-200">
          <div className="flex items-center space-x-2 mb-2">
            <Sparkles className="w-4 h-4 text-yellow-600" />
            <span className="text-sm font-medium text-yellow-800">AI Recommendation</span>
          </div>
          <p className="text-sm text-yellow-700">{customer.nextBestAction}</p>
          <Button size="sm" className="mt-2 bg-yellow-500 hover:bg-yellow-600">
            <Zap className="w-3 h-3 mr-1" />
            Take Action
          </Button>
        </div>

        <div className="flex space-x-2 mt-3">
          <Button size="sm" variant="outline" className="flex-1">
            <MessageCircle className="w-3 h-3 mr-1" />
            Message
          </Button>
          <Button size="sm" variant="outline" className="flex-1">
            <BarChart3 className="w-3 h-3 mr-1" />
            Analytics
          </Button>
        </div>
      </CardContent>
    </Card>
  );
};

// Smart Inventory Dashboard
const SmartInventoryDashboard = ({ insights }) => {
  return (
    <div className="space-y-6">
      {/* Key Metrics */}
      <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
        <Card>
          <CardContent className="p-4 text-center">
            <Package className="w-8 h-8 text-blue-600 mx-auto mb-2" />
            <p className="text-2xl font-bold">{insights.totalProducts}</p>
            <p className="text-sm text-gray-600">Products</p>
          </CardContent>
        </Card>
        <Card>
          <CardContent className="p-4 text-center">
            <DollarSign className="w-8 h-8 text-green-600 mx-auto mb-2" />
            <p className="text-2xl font-bold">₦{(insights.totalValue / 1000)}K</p>
            <p className="text-sm text-gray-600">Inventory Value</p>
          </CardContent>
        </Card>
        <Card>
          <CardContent className="p-4 text-center">
            <TrendingUp className="w-8 h-8 text-purple-600 mx-auto mb-2" />
            <p className="text-2xl font-bold">₦{(insights.revenue /