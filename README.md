# User Registration Endpoint Documentation

## Endpoint: POST `/users/register`

### Description
This endpoint allows users to create a new account by providing their email, password, and full name (first name and optional last name). The endpoint validates the input data, hashes the password using bcrypt, creates a new user in the database, and returns an authentication token along with the user details.

---

## Request Format

### HTTP Method
```
POST
```

### Content-Type
```
application/json
```

### Request Body (JSON)
```json
{
  "email": "user@example.com",
  "fullname": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "password": "securePassword123"
}
```

### Field Requirements

| Field | Type | Required | Validation Rules | Description |
|-------|------|----------|------------------|-------------|
| `email` | String | Yes | Must be a valid email format | User's email address |
| `fullname.firstname` | String | Yes | Minimum 3 characters | User's first name |
| `fullname.lastname` | String | No | Minimum 3 characters (if provided) | User's last name |
| `password` | String | Yes | Minimum 6 characters | User's password (will be hashed) |

---

## Response Format

### Success Response (Status Code: 201)
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "507f1f77bcf86cd799439011",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "email": "user@example.com",
    "socketId": null
  }
}
```

### Error Response (Status Code: 400)
```json
{
  "errors": [
    {
      "type": "field",
      "value": "invalid-email",
      "msg": "Invalid Email",
      "path": "email",
      "location": "body"
    },
    {
      "type": "field",
      "value": "ab",
      "msg": "First name must be at least 3 characters long",
      "path": "fullname.firstname",
      "location": "body"
    }
  ]
}
```

---

## Status Codes

| Status Code | Description |
|-------------|-------------|
| `201` | User successfully registered. Returns authentication token and user object. |
| `400` | Validation error. One or more required fields are missing or invalid. Check the error messages for details. |

---

## Validation Rules

1. **Email Validation**
   - Must be a valid email format
   - Must be unique (not already registered in the system)

2. **First Name Validation**
   - Required field
   - Minimum length: 3 characters

3. **Last Name Validation**
   - Optional field
   - If provided, minimum length: 3 characters

4. **Password Validation**
   - Required field
   - Minimum length: 6 characters
   - Will be hashed using bcrypt (salt rounds: 10) before storage

---

## Example Usage

### Using cURL
```bash
curl -X POST http://localhost:3000/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "password": "securePassword123"
  }'
```

### Using JavaScript (Fetch API)
```javascript
const registerUser = async () => {
  const response = await fetch('http://localhost:3000/users/register', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      email: 'john.doe@example.com',
      fullname: {
        firstname: 'John',
        lastname: 'Doe'
      },
      password: 'securePassword123'
    })
  });

  const data = await response.json();
  console.log(data);
};
```

### Using Axios (Node.js)
```javascript
const axios = require('axios');

axios.post('http://localhost:3000/users/register', {
  email: 'john.doe@example.com',
  fullname: {
    firstname: 'John',
    lastname: 'Doe'
  },
  password: 'securePassword123'
})
.then(response => console.log(response.data))
.catch(error => console.error(error.response.data));
```

---

## Security Notes

- Passwords are hashed using bcrypt with 10 salt rounds before storage
- The password field is not returned in the response
- An authentication token (JWT) is generated and returned upon successful registration
- Email addresses must be unique in the system

