# React Marketplace Application

A modern e-commerce frontend application built with React, Vite, and Tailwind CSS v4. This application integrates with a marketplace backend API to provide a complete shopping experience.

## 🚀 Features Implemented

### Authentication
- **Login System** - Secure user authentication with JWT tokens
- **Protected Routes** - Profile page accessible only to authenticated users
- **Session Management** - Persistent login with localStorage token storage
- **User Profile** - Display user information including name, email, phone, and address

### Product Management
- **Product Listing** - Browse all available products with real-time stock information
- **Product Details** - View detailed information about individual products
- **Search & Filter** - Search products by name or description
- **Stock Tracking** - Real-time available stock calculation based on cart items

### Shopping Cart
- **Add to Cart** - Add products with quantity selection
- **Update Quantity** - Increase or decrease item quantities with +/- buttons
- **Remove Items** - Remove individual items or clear entire cart
- **Cart Persistence** - Cart data saved to localStorage
- **Stock Validation** - Prevents adding more items than available stock
- **Cart Summary** - View subtotal, tax, and total price calculations

### User Interface
- **Responsive Design** - Mobile-friendly layout with Tailwind CSS v4
- **Loading States** - Visual feedback during data fetching
- **Error Handling** - User-friendly error messages
- **Navigation** - Clean navbar with user dropdown and cart badge
- **Visual Feedback** - Animations and hover effects for better UX

## 🛠️ Tech Stack

- **React 19.2.0** - UI framework
- **Vite 7.0.5** - Build tool and dev server
- **React Router Dom 7.9.6** - Client-side routing
- **Axios 1.13.2** - HTTP client for API calls
- **Tailwind CSS 4.1.17** - Utility-first CSS framework
- **Context API** - State management for auth and cart

## 📋 Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn
- Backend API running on `http://localhost:3000`

## 🚦 Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Start the Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### 3. Login Credentials (Development)

**Email:** `john.doe@example.com`  
**Password:** `password123`

*Note: Test credentials are displayed on the login page in development mode.*

## 📁 Project Structure

```
src/
├── components/
│   ├── Cart.jsx           # Shopping cart component
│   ├── Navbar.jsx         # Navigation bar with user menu
│   └── ProtectedRoute.jsx # Route guard for authenticated pages
├── context/
│   ├── AuthContext.jsx    # Authentication state management
│   └── CartContext.jsx    # Cart state management
├── pages/
│   ├── Login.jsx          # Login page
│   ├── Products.jsx       # Product listing with search
│   ├── ProductDetail.jsx  # Single product view
│   └── Profile.jsx        # User profile page
├── services/
│   └── api.js             # Axios configuration and API calls
├── App.jsx                # Main app component with routes
├── index.css              # Global styles and Tailwind imports
└── main.jsx               # App entry point
```

## 🔌 API Integration

The application connects to the backend API at `http://localhost:3000/api` with the following endpoints:

- `POST /api/auth/login` - User authentication
- `GET /api/auth/profile` - Get user profile (requires auth)
- `GET /api/products` - Fetch all products
- `GET /api/products/:id` - Fetch single product details

## 🎨 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🔑 Key Features Details

### Real-time Stock Management
Available stock is calculated dynamically based on cart contents, ensuring users cannot add more items than available.

### Search Functionality
Products can be filtered in real-time by searching through product names and descriptions.

### Cart Persistence
Shopping cart data is automatically saved to browser localStorage and restored on page reload.

### Protected Routes
Profile page requires authentication - unauthenticated users are redirected to login.

## 📝 Notes

- The application uses Tailwind CSS v4 with the new layer-based import system
- JWT tokens are stored in localStorage for session persistence
- All images use placeholder icons for performance
- Cart is accessible without login for better user experience
