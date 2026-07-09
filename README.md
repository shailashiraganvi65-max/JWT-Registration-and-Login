# JWT Authentication Demo (React + Express)

A simple full-stack JWT Authentication project built using **React**, **Node.js**, **Express**, **JWT**, and **bcryptjs**.

This project demonstrates:

- User Registration
- Password Hashing using bcrypt
- User Login
- JWT Token Generation
- Protected API Routes
- Logout Functionality

---

# Technologies Used

## Backend
- Node.js
- Express.js
- CORS
- JSON Web Token (JWT)
- bcryptjs

## Frontend
- React
- Vite
- Fetch API
- CSS

---

# Project Structure

```
project-folder
│
├── backend
│   ├── index.js
│   └── package.json
│
├── frontend
│   ├── src
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/jwt-auth-demo.git
```

Go inside the project.

```bash
cd jwt-auth-demo
```

---

# Backend Setup

Move to backend folder.

```bash
cd backend
```

Install dependencies.

```bash
npm install
```

Install required packages.

```bash
npm install express cors jsonwebtoken bcryptjs
```

Start the backend server.

```bash
node index.js
```

Server runs at

```
http://localhost:5000
```

---

# Frontend Setup

Open another terminal.

Move to frontend.

```bash
cd frontend
```

Install dependencies.

```bash
npm install
```

Run React application.

```bash
npm run dev
```

Usually React runs at

```
http://localhost:5173
```

---

# API Endpoints

## Register User

**POST**

```
/register
```

Example Request

```json
{
  "username": "alice",
  "password": "1234"
}
```

Success Response

```json
{
  "message": "Account created! You can now log in."
}
```

---

## Login

**POST**

```
/login
```

Example Request

```json
{
  "username": "alice",
  "password": "1234"
}
```

Success Response

```json
{
  "token": "JWT_TOKEN"
}
```

---

## Protected Route

**GET**

```
/profile
```

Authorization Header

```
Bearer YOUR_JWT_TOKEN
```

Success Response

```json
{
  "message": "Welcome back, alice!"
}
```

---

# Authentication Flow

```
User Registers
       │
       ▼
Password is Hashed
       │
       ▼
Stored in Fake Database
       │
       ▼
User Logs In
       │
       ▼
Password Compared using bcrypt
       │
       ▼
JWT Token Generated
       │
       ▼
Frontend Stores Token
       │
       ▼
Token Sent in Authorization Header
       │
       ▼
Protected Route Verified
       │
       ▼
User Gets Access
```

---

# Features

- User Registration
- Secure Password Hashing
- JWT Authentication
- Protected API Route
- Login & Logout
- React Frontend
- Express Backend
- Simple and Beginner Friendly

---

# Packages Used

Backend

```text
express
cors
jsonwebtoken
bcryptjs
```

Frontend

```text
react
vite
```

---

# Testing

## Register

Create a new account.

Example

Username

```
alice
```

Password

```
1234
```

---

## Login

Login using the same credentials.

You will receive a JWT token.

---

## Access Protected Route

Click

```
Get Protected Profile
```

If the token is valid, you will see

```
Welcome back, alice!
```

---

## Logout

Click

```
Log Out
```

The token is removed from the application.

---

# Important Notes

- This project stores users in memory.
- Restarting the backend clears all registered users.
- Passwords are never stored as plain text.
- JWT expires after **1 hour**.
- The secret key should be stored in environment variables in production.

---

# Future Improvements

- MongoDB or MySQL Database
- Refresh Tokens
- Role-Based Authentication
- User Profile Page
- Forgot Password
- Email Verification
- Environment Variables
- Token Storage using HTTP-only Cookies

---

# Learning Outcomes

After completing this project, you will understand:

- Express REST APIs
- React Forms
- Password Hashing with bcrypt
- JWT Authentication
- Protected Routes
- Middleware
- Authorization Headers
- Client-Server Communication
- Fetch API
- Authentication Flow

---

# Author

JWT Authentication Demo using React, Express, JWT, and bcryptjs.

Created for learning and educational purposes.
