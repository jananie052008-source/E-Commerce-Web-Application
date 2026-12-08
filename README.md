# MiniMart – E-Commerce Web Application

## Project Overview
MiniMart is a basic e-commerce web application developed as part of the Thiranex EduTech LLP internship.

The application allows users to browse products, add products to a shopping cart, place orders and view order details. It also provides basic admin functionality for adding products.

## Technologies Used
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- CORS
- REST APIs

## Features
- Product catalog
- Backend product retrieval
- Add to Cart
- Remove products from cart
- Shopping cart total calculation
- Checkout functionality
- Order creation
- My Orders section
- Order status display
- Admin/User role selection (simulated)
- Admin product addition
- Backend API integration

## Project Structure
```text
E-Commerce-Web-Application/
│
├── index.html
├── .gitignore
│
└── backend/
    ├── server.js
    ├── package.json
    └── package-lock.json
```

## Installation and Setup

### 1. Clone the Repository
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Backend Folder
```bash
cd E-Commerce-Web-Application/backend
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Start the Backend Server
```bash
node server.js
```

The backend server runs at:

http://localhost:5000

### 5. Open the Frontend
Open `index.html` in Google Chrome.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | / | Check server status |
| GET | /api/products | Retrieve products |
| POST | /api/products | Add a product |
| GET | /api/orders | Retrieve orders |
| POST | /api/orders | Create an order |
| PATCH | /api/orders/:id | Update order status |

## Testing
The following functionalities were tested successfully:

- Backend server connection
- Product retrieval
- Product addition through API
- Order creation
- Order status update
- Frontend-backend integration
- Add to Cart
- Checkout
- My Orders
- Admin product addition through frontend

## Current Limitations
- Products and orders are stored in temporary in-memory JavaScript arrays.
- Data is lost when the backend server restarts.
- MySQL/database integration is not implemented.
- Authentication is simulated.
- Admin/User authorization is not securely implemented.
- Payment gateway integration is not implemented.

## Future Improvements
- MySQL database integration
- Secure user authentication
- Role-based authorization
- Improved order tracking
- Payment gateway integration
- Persistent product and order storage

## Project Status
The basic frontend and backend functionalities have been implemented and tested. Additional database and security features remain future improvements.

**Developed as part of the Thiranex EduTech LLP Internship.**
