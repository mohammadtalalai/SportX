# JWT Authentication with FastAPI & SQLite

A simple authentication system built with **FastAPI**, **SQLite**, and **JWT (JSON Web Tokens)**. This project demonstrates how to implement secure user registration, login, password hashing, and protected API endpoints.

---

## Features

* User Registration
* User Login
* Password Hashing using **bcrypt**
* JWT Access Token Generation
* Protected Routes using JWT Authentication
* SQLite Database
* Request & Response Validation with **Pydantic**
* OAuth2 Password Flow

---

## Technologies Used

* FastAPI
* SQLite
* Pydantic
* Passlib (bcrypt)
* Python-JOSE (JWT)
* Uvicorn

---

## Project Structure

```text
.
├── main.py          # FastAPI application
├── database.py      # SQLite database operations
├── users.db         # SQLite database (created automatically)
├── requirements.txt
└── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create a virtual environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install fastapi uvicorn python-jose passlib[bcrypt] python-multipart
```

---

## Run the Application

```bash
uvicorn main:app --reload
```

The API will be available at:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

ReDoc Documentation:

```
http://127.0.0.1:8000/redoc
```

---

## Authentication Flow

```
User
   │
   │ Register
   ▼
Password is hashed
   │
   ▼
Stored in SQLite
   │
   │ Login
   ▼
Verify Password
   │
   ▼
Generate JWT Token
   │
   ▼
Client stores the Token
   │
Authorization: Bearer <token>
   ▼
Protected API
   │
Decode JWT
   │
Validate User
   ▼
Return Protected Data
```

---

## API Endpoints

### Register

**POST** `/register`

Request

```json
{
    "username": "john",
    "password": "123456",
    "full_name": "John Doe"
}
```

Response

```json
{
    "message": "User registered successfully"
}
```

---

### Login

**POST** `/login`

Request (Form Data)

```
username=john
password=123456
```

Response

```json
{
    "access_token": "<jwt-token>",
    "token_type": "bearer"
}
```

---

### Get Current User

**GET** `/me`

Headers

```
Authorization: Bearer <your-token>
```

Response

```json
{
    "username": "john",
    "full_name": "John Doe"
}
```

---

## Security

This project uses:

* bcrypt for secure password hashing.
* JWT (HS256) for authentication.
* OAuth2 Password Bearer authentication flow.
* Token expiration support.
* Protected endpoints using FastAPI Dependencies.

---

## Database Schema

```
users
-----------------------------
username          TEXT (PK)
hashed_password   TEXT
full_name         TEXT
```

---

## Configuration

```python
SECRET_KEY = "CHANGE_ME_IN_PRODUCTION"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60
```

> **Important:** Never hardcode your production secret key. Store it in environment variables or a `.env` file.

---

## Dependencies

* fastapi
* uvicorn
* python-jose
* passlib[bcrypt]
* python-multipart

---

## Future Improvements

* Refresh Tokens
* Email Verification
* Password Reset
* Role-Based Authorization (RBAC)
* PostgreSQL Support
* SQLAlchemy ORM
* Docker Support
* Unit & Integration Tests

---

## License

This project is intended for educational purposes and learning FastAPI authentication with JWT.
