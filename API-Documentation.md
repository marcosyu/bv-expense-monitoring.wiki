📖 BV Expense Monitoring (ExMon)



🔑 Authentication

All endpoints are validated using the API_TOKEN.
Protected pages that are behind the authentication are authenticated using JWT

Method: Token-based (Bearer Token)

Header:

Authorization: Bearer <your_token>

📌 Endpoints
1. Users
Verification path are currently not being used but could be used on the future for password reset

Create User (Sign Up)
POST /api/v1/users


Request Body:

{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "Ken",
  "last_name": "Yu",
  "role": "employee"
}


Response:

{
  "id": "uuid",
  "email": "user@example.com",
  "first_name": "Ken",
  "last_name": "Yu",
  "role": "employee"
}

Update User
PATCH /api/v1/users/:id


Request Body:

{
  "first_name": "Ken Zion",
  "last_name": "Yu",
  "role": "reviewer"
}


Response:

{
  "id": "uuid",
  "email": "ken@exmon.com",
  "first_name": "Ken Zion",
  "last_name": "Yu",
  "role": "reviewer"
}

2. Authentication
Login
POST /api/v1/auth/login


Request Body:

{
  "email": "user@example.com",
  "password": "password123"
}


Response:

{
  "token": "jwt_token_here",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "employee"
  }
}

Logout
DELETE /api/v1/auth/logout


Response:

{ "message": "Logged out successfully" }

3. Expenses
Expenses returns a collection of expenses everytime so that we can render the updated records on the index view

List Expenses
GET /api/v1/expenses


Response:

[
  {
    "id": "uuid",
    "title": "Flight to Tokyo",
    "amount": 200.0,
    "status": "submitted",
    "submitted_at": "2025-08-16T10:30:00Z"
  }
]

Create Expense
POST /api/v1/expenses


Request Body:

{
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD"
}


Response:

{
  "id": "uuid",
  "title": "Hotel Accommodation",
  "amount": 500,
  "currency": "USD",
  "status": "draft"
}

Update Expense
PATCH /api/v1/expenses/:id

Submit Expense
POST /api/v1/expenses/:id/submit

Approve Expense
POST /api/v1/expenses/:id/approve

Reject Expense
POST /api/v1/expenses/:id/reject

📂 Error Responses

All error responses follow this structure:

{
  "error": "Validation failed",
  "details": {
    "email": ["has already been taken"]
  }
}