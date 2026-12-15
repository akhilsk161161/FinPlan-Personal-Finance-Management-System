# FinPlan – API Documentation

**Project:** FinPlan – Personal Finance Management System  
**Project type:** Software Engineering PBL  
**Backend technology described in the project report:** Node.js and Express  
**API style:** REST (design example)

> **Important:** This document describes example REST API endpoints for the FinPlan project design. The endpoints below have not been verified against the deployed application. Do not present them as tested or working production endpoints unless the project team confirms that they are implemented.

## 1. Introduction

The API layer is intended to allow the frontend application to communicate with the backend server. It can receive requests, validate data, perform operations, and return responses in JSON format.

## 2. Example API endpoint summary

| Module | HTTP method | Example endpoint | Purpose |
|---|---|---|---|
| Authentication | POST | `/api/auth/register` | Create a user account |
| Authentication | POST | `/api/auth/login` | Sign in a user |
| Authentication | POST | `/api/auth/logout` | Sign out a user |
| Accounts | GET | `/api/accounts` | Retrieve the user's accounts |
| Accounts | POST | `/api/accounts` | Create an account |
| Transactions | GET | `/api/transactions` | Retrieve transactions |
| Transactions | POST | `/api/transactions` | Add a transaction |
| Transactions | PUT | `/api/transactions/:id` | Update a transaction |
| Transactions | DELETE | `/api/transactions/:id` | Delete a transaction |
| Budgets | GET | `/api/budgets` | Retrieve budgets |
| Budgets | POST | `/api/budgets` | Create a budget |
| Goals | GET | `/api/goals` | Retrieve savings goals |
| Goals | POST | `/api/goals` | Create a savings goal |

## 3. Example request and response formats

The following are sample JSON formats for documentation purposes.

### 3.1 User registration

**POST** `/api/auth/register`

Example request:

```json
{
  "name": "Akhil",
  "email": "akhil@example.com",
  "password": "example-password"
}
```

Example success response:

```json
{
  "message": "User registered successfully"
}
```

### 3.2 User login

**POST** `/api/auth/login`

Example request:

```json
{
  "email": "akhil@example.com",
  "password": "example-password"
}
```

Example success response:

```json
{
  "message": "Login successful",
  "token": "<authentication-token>"
}
```

### 3.3 Add a transaction

**POST** `/api/transactions`

Example request:

```json
{
  "type": "expense",
  "amount": 500,
  "category": "Food",
  "date": "2026-12-15",
  "description": "Lunch"
}
```

Example success response:

```json
{
  "message": "Transaction added successfully"
}
```

### 3.4 Retrieve transactions

**GET** `/api/transactions`

Example response:

```json
{
  "transactions": [
    {
      "id": 1,
      "type": "expense",
      "amount": 500,
      "category": "Food",
      "date": "2026-12-15"
    }
  ]
}
```

### 3.5 Create a budget

**POST** `/api/budgets`

Example request:

```json
{
  "category": "Food",
  "limit": 5000,
  "month": "December",
  "year": 2026
}
```

Example success response:

```json
{
  "message": "Budget created successfully"
}
```

### 3.6 Create a savings goal

**POST** `/api/goals`

Example request:

```json
{
  "goalName": "Laptop",
  "targetAmount": 60000,
  "savedAmount": 10000
}
```

Example success response:

```json
{
  "message": "Savings goal created successfully"
}
```

## 4. Common HTTP status codes

| Status code | Meaning |
|---|---|
| 200 | Request completed successfully |
| 201 | Resource created successfully |
| 400 | Invalid request data |
| 401 | Authentication required or invalid |
| 403 | Access denied |
| 404 | Requested resource not found |
| 500 | Internal server error |

## 5. Security considerations

A finance management application should consider the following protections:

- Require authentication for private user data.
- Check that users can access only their own accounts and transactions.
- Validate input received from the frontend.
- Store passwords securely using a suitable password-hashing method.
- Use parameterized database queries or a safe ORM.
- Protect secret keys and database credentials; do not publish them in a public repository.
- Use HTTPS when transmitting data.

These are recommended security practices; their implementation in the deployed application must be confirmed by the project team.

## 6. Tools for API testing

Postman can be used to send HTTP requests and inspect responses. Browser developer tools can help inspect frontend network requests. Actual endpoint testing requires a running backend server and confirmed endpoint URLs.

## 7. Conclusion

This document presents a proposed REST API structure for the main FinPlan modules: authentication, accounts, transactions, budgets, and savings goals. The actual implementation and availability of each endpoint should be verified with the project team.
