# ShopZone API - E-commerce Platform

A full-stack e-commerce platform built with Node.js, Express, MongoDB, and React. Features include user authentication, product management, shopping cart, order processing, and mobile money payments via WaafiPay.

## 🚀 Features

### Backend (Node.js/Express)
- **User Authentication**: JWT-based authentication with role-based access
- **Product Management**: CRUD operations for products with categories
- **Order Management**: Complete order lifecycle from cart to delivery
- **Payment Integration**: WaafiPay mobile money payment gateway
- **File Upload**: Profile picture and product image uploads
- **Email Notifications**: Password reset and order confirmation emails
- **Admin Dashboard**: User management and order tracking

### Frontend (React)
- **Modern UI**: Built with Tailwind CSS and shadcn/ui components
- **State Management**: Redux Toolkit for cart and user state
- **Responsive Design**: Mobile-first approach
- **Real-time Updates**: Payment status checking and order tracking
- **Shopping Cart**: Persistent cart with local storage
- **User Dashboard**: Order history and profile management

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer
- **Email**: Nodemailer
- **Payment**: WaafiPay API Integration

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **State Management**: Redux Toolkit
- **HTTP Client**: RTK Query
- **Icons**: Lucide React
- **Notifications**: Sonner

## 📁 Project Structure

```
ShopZoneApi/
├── backend/                 # Backend API server
│   ├── config/             # Database configuration
│   ├── controllers/        # Route controllers
│   ├── middleWares/       # Authentication middleware
│   ├── models/            # MongoDB schemas
│   ├── Routes/            # API routes
│   ├── uploads/           # File uploads
│   ├── utils/             # Utility functions
│   └── validators/        # Input validation
├── shopzoneUi/            # Frontend React app
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── redux/         # Redux store and slices
│   │   └── views/         # Data table views
│   └── public/            # Static assets
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ShopZoneApi.git
   cd ShopZoneApi
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../shopzoneUi
   npm install
   ```

4. **Environment Setup**

   Create `.env` file in the backend directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/shopzone
   JWT_SECRET=your_jwt_secret_key
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_password
   WAAFI_MERCHANT_UID=your_waafi_merchant_id
   WAAFI_API_USER_ID=your_waafi_api_user_id
   WAAFI_API_KEY=your_waafi_api_key
   ```

5. **Start the backend server**
   ```bash
   cd backend
   npm start
   ```

6. **Start the frontend development server**
   ```bash
   cd shopzoneUi
   npm run dev
   ```

7. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/forgot-password` - Password reset request
- `POST /api/auth/reset-password` - Password reset

### Product Endpoints
- `GET /api/products` - Get all products
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Order Endpoints
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get specific order
- `PUT /api/orders/:id` - Update order status (Admin)

### Payment Endpoints
- `POST /api/payments/waafipay` - Create WaafiPay payment
- `GET /api/payments/:id` - Get payment status
- `POST /api/payments/:id/confirm` - Confirm payment

## 🔧 Configuration

### Database Setup
1. Install MongoDB locally or use MongoDB Atlas
2. Update the `MONGODB_URI` in your `.env` file
3. The application will automatically create collections

### Payment Gateway Setup
1. Sign up for a WaafiPay merchant account
2. Get your API credentials
3. Update the WaafiPay environment variables in `.env`

### Email Configuration
1. Enable 2-factor authentication on your Gmail account
2. Generate an app password
3. Update email credentials in `.env`

## 🧪 Testing

### Backend Testing
```bash
cd backend
npm test
```

### Frontend Testing
```bash
cd shopzoneUi
npm test
```

## 📦 Deployment

### Backend Deployment (Heroku)
```bash
cd backend
heroku create your-app-name
git push heroku main
```

### Frontend Deployment (Vercel)
```bash
cd shopzoneUi
vercel --prod
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) for beautiful UI components
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [Redux Toolkit](https://redux-toolkit.js.org/) for state management
- [WaafiPay](https://waafipay.net/) for payment integration

## 📞 Support

If you have any questions or need help, please open an issue on GitHub or contact the development team.

---

**Made with ❤️ by the ShopZone Development Team**
