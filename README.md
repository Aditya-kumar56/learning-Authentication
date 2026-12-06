# 🔐 Authentication System

A backend authentication system built using **Node.js, Express.js, and MongoDB**. It implements user registration, OTP-based email verification, JWT authentication, refresh token rotation, and session management.

## 🚀 Features

- User registration with username, email, and password
- 6-digit OTP-based email verification
- OTP hashing before storing in MongoDB
- Email delivery using Nodemailer and Gmail OAuth2
- User login with email and password
- JWT-based authentication
- Short-lived access tokens (15 minutes)
- Refresh tokens with 7-day expiration
- HTTP-only cookies for refresh token storage
- Refresh token rotation
- Session tracking using IP address and User-Agent
- Logout from current session
- Logout from all devices
- Fetch authenticated user profile

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Nodemailer
- Gmail OAuth2
- Cookie Parser
- Morgan
- Dotenv

## 📁 Project Structure

```text
authentication/
│
├── src/
│   ├── config/
│   │   ├── config.js
│   │   └── database.js
│   │
│   ├── controllers/
│   │   └── auth.controller.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── otp.model.js
│   │   └── session.model.js
│   │
│   ├── routes/
│   │   └── auth.routes.js
│   │
│   ├── services/
│   │   └── email.service.js
│   │
│   ├── utils/
│   │   └── utils.js
│   │
│   └── app.js
│
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Aditya-kumar56/learning-Authentication.git
```

### 2. Navigate to the project

```bash
cd learning-Authentication
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory.

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

GOOGLE_USER=your_email@gmail.com
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REFRESH_TOKEN=your_google_refresh_token
```

### 5. Start the development server

```bash
npm run dev
```

Server runs at:

`http://localhost:3000`

## 🔗 API Endpoints

Base URL: `/api/auth`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Login user |
| GET | `/verify-email` | Verify email using OTP |
| GET | `/get-me` | Fetch user profile |
| GET | `/refresh-token` | Generate a new access token |
| GET | `/logout` | Logout current session |
| GET | `/logout-all` | Logout from all devices |

## 🔄 Authentication Workflow

1. User registers with username, email, and password.
2. A 6-digit OTP is generated.
3. OTP is hashed and stored in MongoDB.
4. OTP is sent to the user's email using Nodemailer.
5. User verifies their email using the OTP.
6. After verification, the user can log in.
7. Access token and refresh token are generated.
8. Refresh token is stored in an HTTP-only cookie.
9. Session information is maintained in MongoDB.
10. Refresh token rotation allows generating new access tokens.
11. Users can revoke their current session or all active sessions.

## 🧠 Key Learning Outcomes

- Understanding authentication workflows
- Implementing JWT access and refresh tokens
- OTP generation and email verification
- Refresh token rotation
- Session management and token revocation
- MongoDB schema design using Mongoose
- Integrating Gmail OAuth2 with Nodemailer
- Building REST APIs using Express.js

## 👨‍💻 Author

**Aditya Kumar**

GitHub: [Aditya-kumar56](https://github.com/Aditya-kumar56)

---

⭐ If you find this project useful, feel free to explore the repository.
