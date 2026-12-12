# 📚 Library Management System – REST API

This is a **Library Management System** built with **Node.js**, **Express.js**, **MongoDB**, and **Docker**. It supports role-based access control, enabling users to browse, review, and request books, while administrators manage users, books, and reviews through protected API endpoints.

API DOCUMENTATION USING SWAGGER.YAML: https://www.libapi.sahadathosen.tech/docs

BASE URL: https://www.libapi.sahadathosen.tech/api/v1

Check: https://www.libapi.sahadathosen.tech/health


### 🧪 Tech Stack
- Backend: Node.js, Express.js
- Database: MongoDB
- Authentication: JWT
- Containerization: Docker & Docker Compose
- Host VPS
- CI/CD WITH GITHUB ACTION FOR AUTO DEPLOY.
- NGINX
- DOMAIN SETUP
- SSL CERTIFICATION.      
  
### 🔍 Overview
- Public users can view the list of books.
- Authenticated users can request (issue) books, write, update, and delete their reviews.
- Admins can manage books (create, update, delete), manage users and their roles, handle book issues, Moderate all reviews.
  
### ✅ Features
- Authentication & User Management
- User registration and secure login
- Role-based access: User vs Admin
- Admin privileges: Create, update, and delete users. Reset user passwords.
  
### 📚 Book Management
- Book details include: name, author, image, and summary
- Publicly accessible book list
- Admin controls: Add, update, and delete books
  
### ✍️ Review System
- Authenticated users can create, update, and delete their reviews.
- View all reviews
- Admins can manage all reviews
  
### 📦 Book Issue Management
- Authenticated users can request books and cancel book requests.
- Admin capabilities: Update and delete book issues
  
### 🛡️ Security
- Passwords are hashed and salted
- JWT authentication
- Secure endpoints for protected routes
  
### ⚙️ Non-Functional Requirements
- Performance: Handles concurrent requests with optimised response times
- Scalability: Supports horizontal scaling
- Reliability: Robust error handling and logging
