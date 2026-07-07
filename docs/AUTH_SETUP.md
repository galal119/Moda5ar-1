# Authentication Setup Guide

## Overview

Moda5ar uses JWT (JSON Web Tokens) for authentication. Users can register and login to access the platform.

## Backend Setup

### 1. Database Configuration

Create PostgreSQL database:
```sql
CREATE DATABASE moda5ar;
```

### 2. Environment Variables

Create `.env` file in `backend/` folder:
```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=moda5ar
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=7d
PORT=5000
NODE_ENV=development
```

### 3. Install Dependencies

```bash
cd backend
npm install
```

### 4. Start Server

```bash
npm run dev
```

Server will run on `http://localhost:5000`

## Frontend Setup

### 1. Environment Variables

Create `.env` file in `frontend/` folder:
```
API_BASE_URL=http://localhost:5000/api
```

### 2. Install Dependencies

```bash
cd frontend
npm install
```

### 3. Run the App

```bash
npm start
```

## API Endpoints

### Register
```
POST /api/auth/register
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}

Response:
{
  "status": "success",
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "uuid",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "role": "user"
    },
    "token": "jwt_token_here"
  }
}
```

### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}

Response:
{
  "status": "success",
  "message": "Login successful",
  "data": {
    "user": {
      "id": "uuid",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "role": "user"
    },
    "token": "jwt_token_here"
  }
}
```

### Get Profile (Requires Authentication)
```
GET /api/auth/profile
Authorization: Bearer <token>

Response:
{
  "status": "success",
  "data": {
    "id": "uuid",
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### Logout (Requires Authentication)
```
POST /api/auth/logout
Authorization: Bearer <token>

Response:
{
  "status": "success",
  "message": "Logout successful"
}
```

## Authentication Flow

1. User registers or logs in
2. Backend returns JWT token
3. Frontend stores token in AsyncStorage
4. Token is automatically added to all API requests
5. Token is checked on app startup to restore user session
6. If token expires, user is logged out

## Security Notes

- Passwords are hashed using bcrypt
- JWT tokens expire after 7 days (configurable)
- All passwords are validated on both frontend and backend
- Token is stored securely in AsyncStorage
