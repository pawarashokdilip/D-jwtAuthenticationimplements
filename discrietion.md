# 🔐 JWT Authentication API (Spring Boot)

This project implements **JWT-based authentication** using Spring Boot.
It provides APIs for **User Registration** and **Login**, and generates a JWT token for secure access.

---

## 🚀 Base URL

```
http://localhost:8080
```

---

## 📌 1. Register User

### 🔗 Endpoint

```
POST /auth/register
```

### 📥 Request Body

```json
{
  "name": "Ashok Pawar",
  "email": "ashok@example.com",
  "password": "1234",
  "role": "USER"
}
```

### ✅ Response

```
User Registered Successfully
```

---

## 🔐 2. Login User

### 🔗 Endpoint

```
POST /auth/login
```

### 📥 Request Body

```json
{
  "email": "ashok@example.com",
  "password": "1234"
}
```

### ✅ Response

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

---

## 🔑 3. Access Protected APIs

After login, include the JWT token in request headers:

```
Authorization: Bearer <your_token>
```

---

## ⚙️ Tech Stack

* Java 17
* Spring Boot 3
* Spring Security
* JWT (JJWT 0.11.5)
* PostgreSQL

---

## 🧠 Features

* User Registration
* User Login
* JWT Token Generation
* Stateless Authentication
* Secure API Access

---

## ⚠️ Notes

* Token expires after configured time
* Use correct `Content-Type: application/json`
* Password encryption (BCrypt) recommended for production

---

## 🎯 Author

**Ashok Pawar**
