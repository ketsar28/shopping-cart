<div align="center">

# 🛒 VueStore - Shopping Cart Application

[![Vue.js](https://img.shields.io/badge/Vue.js-2.6.14-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

*A modern, full-stack e-commerce shopping cart application built with Vue.js and Node.js*

[Features](#-features) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [Usage](#-usage) • [API Documentation](#-api-documentation) • [Contact](#-connect-with-me)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [Connect With Me](#-connect-with-me)
- [License](#-license)

---

## 🎯 About

**VueStore** is a modern, responsive full-stack e-commerce shopping cart application that provides a seamless online shopping experience. This application demonstrates best practices in building scalable web applications with a clean separation between client and server architecture.

The project features a Vue.js frontend that communicates with a RESTful API backend powered by Node.js, Express, and MongoDB, making it an excellent reference for developers learning full-stack JavaScript development.

---

## ✨ Features

### 🛍️ Shopping Experience
- **Product Catalog**: Browse through a wide selection of products with detailed information
- **Product Details**: View comprehensive product information including images, descriptions, and pricing
- **Shopping Cart**: Add, remove, and manage items in your cart with real-time updates
- **Quantity Management**: Easily adjust product quantities in your cart
- **Order Summary**: Review your order with calculated totals before checkout

### 🎨 User Interface
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Intuitive Navigation**: Clean and user-friendly interface
- **Real-time Updates**: Instant feedback on all user actions
- **Modern UI**: Clean and professional design using Vue.js components

### 🔧 Technical Features
- **RESTful API**: Well-structured API endpoints for all operations
- **State Management**: Efficient data flow using Vue.js reactive system
- **MongoDB Integration**: Robust database management for products and orders
- **Modular Architecture**: Clean separation of concerns for maintainability
- **Error Handling**: Comprehensive error handling on both client and server

---

## 🛠️ Tech Stack

### Frontend
- **Vue.js 2.6.14** - Progressive JavaScript framework
- **Vue Router 3.5.1** - Official router for Vue.js
- **Axios 1.6.3** - Promise-based HTTP client
- **Vue CLI 5.0** - Standard tooling for Vue.js development

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js 4.18.2** - Fast, minimalist web framework
- **MongoDB** - NoSQL database
- **Mongoose 8.0.3** - MongoDB object modeling

### Development Tools
- **Nodemon** - Auto-restart for Node.js applications
- **ESLint** - Code linting and quality assurance
- **Babel** - JavaScript compiler

---

## 📁 Project Structure

```
shopping-cart/
├── vuestore-client/          # Frontend Vue.js application
│   ├── public/               # Static assets
│   ├── src/
│   │   ├── assets/          # Images and media files
│   │   ├── components/      # Reusable Vue components
│   │   │   ├── Navbar.vue
│   │   │   ├── ProductItem.vue
│   │   │   └── ItemCart.vue
│   │   ├── views/           # Page components
│   │   │   ├── products/
│   │   │   │   ├── Index.vue
│   │   │   │   └── Detail.vue
│   │   │   ├── carts/
│   │   │   │   └── Index.vue
│   │   │   └── errors/
│   │   │       └── NotFound.vue
│   │   ├── router/          # Vue Router configuration
│   │   ├── App.vue          # Root component
│   │   └── main.js          # Application entry point
│   ├── package.json
│   └── vue.config.js
│
└── vuestore-server/          # Backend Node.js application
    ├── app/
    │   ├── controllers/     # Request handlers
    │   │   ├── product.controller.js
    │   │   └── order.controller.js
    │   ├── models/          # Database models
    │   │   ├── product.model.js
    │   │   └── order.model.js
    │   └── routes/          # API routes
    │       ├── product.route.js
    │       └── order.route.js
    ├── config/              # Configuration files
    │   └── dbconfig.js
    ├── public/              # Static files
    │   └── img/
    ├── app.js               # Server entry point
    └── package.json
```

---

## 🚀 Installation

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14.0.0 or higher)
- **npm** or **yarn**
- **MongoDB** (v4.0 or higher)

### Step 1: Clone the Repository

```bash
git clone https://github.com/ketsar28/shopping-cart.git
cd shopping-cart
```

### Step 2: Backend Setup

```bash
# Navigate to server directory
cd vuestore-server

# Install dependencies
npm install

# Configure MongoDB connection
# Edit config/dbconfig.js with your MongoDB connection string

# Start the development server
npm run dev
```

The server will start on `http://localhost:3000` (or your configured port)

### Step 3: Frontend Setup

Open a new terminal window:

```bash
# Navigate to client directory
cd vuestore-client

# Install dependencies
npm install

# Start the development server
npm run serve
```

The application will be available at `http://localhost:8080`

---

## 💻 Usage

### Running in Development Mode

**Backend:**
```bash
cd vuestore-server
npm run dev
```

**Frontend:**
```bash
cd vuestore-client
npm run serve
```

### Building for Production

**Frontend:**
```bash
cd vuestore-client
npm run build
```

This will create an optimized production build in the `dist/` directory.

### Linting

```bash
cd vuestore-client
npm run lint
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:3000/api
```

### Endpoints

#### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | Get all products |
| GET | `/products/:id` | Get single product by ID |
| POST | `/products` | Create new product |
| PUT | `/products/:id` | Update product |
| DELETE | `/products/:id` | Delete product |

#### Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/orders` | Get all orders |
| GET | `/orders/:id` | Get single order by ID |
| POST | `/orders` | Create new order |
| PUT | `/orders/:id` | Update order |
| DELETE | `/orders/:id` | Delete order |

### Example API Requests

**Get All Products:**
```javascript
axios.get('http://localhost:3000/api/products')
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```

**Create Order:**
```javascript
axios.post('http://localhost:3000/api/orders', {
  items: [
    { productId: '123', quantity: 2 },
    { productId: '456', quantity: 1 }
  ],
  totalAmount: 150.00
})
.then(response => console.log(response.data))
.catch(error => console.error(error));
```

---

## 📸 Screenshots

> Add screenshots of your application here to showcase the UI/UX

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🌐 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

</div>

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author & Developer

<div align="center">

**Ketsar Ali**

Full Stack Developer | Software Engineer

*Passionate about building scalable web applications and learning new technologies*

### Skills & Technologies

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=java&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vue.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwind-css&logoColor=white)

</div>

---

<div align="center">

### ⭐ If you find this project useful, please consider giving it a star!

**Copyright © 2024 Ketsar Ali. All Rights Reserved.**

Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28)

</div>
