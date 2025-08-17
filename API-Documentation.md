# 📖 BV Expense Monitoring (ExMon) API Documentation

## 🔑 Authentication

All endpoints are validated using the `API_TOKEN`.  
Protected pages that are behind authentication are secured using **JWT**.

**Method:** Token-based (Bearer Token)  

**Header:**
Authorization: Bearer <your_token>

---

## 📌 Endpoints

### 1. Users

Verification paths are currently not being used but could be in the future for password reset.

#### Create User (Sign Up)
**POST** `/api/v1/users`

****Request Body:****
```json
{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "Ken",
  "last_name": "Yu",
  "role": "employee"
}
```
**Response:**

```json
{
  "id": "uuid",
  "email": "user@example.com",
  "first_name": "Ken",
  "last_name": "Yu",
  "role": "employee"
}
```
#### Update User
**PATCH** /api/v1/users/:id

****Request Body:****

```json
{
  "first_name": "Ken Zion",
  "last_name": "Yu",
  "role": "reviewer"
}
```
**Response:**

```json
{
  "id": "uuid",
  "email": "ken@exmon.com",
  "first_name": "Ken Zion",
  "last_name": "Yu",
  "role": "reviewer"
}
```
### 2. Authentication
#### Login
POST /api/v1/auth/login

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```
**Response:**

```json
{
  "token": "jwt_token_here",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "employee"
  }
}
```
#### Logout
**DELETE** `/api/v1/auth/logout`

**Response:**

```json
{ "message": "Logged out successfully" }
```
3. Expenses
Expenses always return a collection so the frontend can render updated records.

#### List Expenses
**GET** `/api/v1/expenses`

**Response:**

```json
[
  {
    "id": "uuid",
    "title": "Flight to Tokyo",
    "amount": 200.0,
    "status": "submitted",
    "submitted_at": "2025-08-16T10:30:00Z"
  }
]
```
#### Create Expense
**POST** `/api/v1/expenses`

**Request Body:**

```json
{
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD"
}
```

**Response:**

```json
{
  "id": "uuid",
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD",
  "status": "draft"
}
```
#### Update Expense
**PATCH** `/api/v1/expenses/:id`

**Request Body:**

```json
{
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD"
}
```

**Response:**

```json
{
  "id": "uuid",
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD",
  "status": "draft"
}
```
#### Submit Expense
**POST** `/api/v1/expenses/:id/submit`
**Request Body:**

```json
{}
```

**Response:**

```json
[
  {
    "id": "uuid",
    "title": "Flight to Tokyo",
    "amount": 200.0,
    "status": "submitted",
    "submitted_at": "2025-08-16T10:30:00Z"
  }
]
```

#### Approve Expense
**POST** `/api/v1/expenses/:id/approve`
```json
{}
```

**Response:**

```json
[
  {
    "id": "uuid",
    "title": "Flight to Tokyo",
    "amount": 200.0,
    "status": "submitted",
    "submitted_at": "2025-08-16T10:30:00Z"
  }
]
```

#### Reject Expense
**POST** `/api/v1/expenses/:id/reject`
```json
{}
```

**Response:**

```json
[
  {
    "id": "uuid",
    "title": "Flight to Tokyo",
    "amount": 200.0,
    "status": "submitted",
    "submitted_at": "2025-08-16T10:30:00Z"
  }
]
```

📂 Error Responses
All error responses follow this structure:

```json
{
  "error": "Validation failed",
  "details": {
    "email": ["has already been taken"]
  }
}
```
css
