# Secure Connect – Real-Time & Protected Communication Backend

A full-featured backend application built for **Web Development – Lab Assignment 4**. This system implements secure user authentication, role-based authorization, protected note management APIs, event-driven logging, and real-time room-based chat.

## Overview

**Secure Connect** is developed using **Node.js, Express.js, MongoDB, JWT, and Socket.IO**. It demonstrates how modern backend systems secure RESTful APIs while supporting instant bidirectional communication over WebSockets.

## Key Features

- **Authentication & Security:** User registration and login with **bcrypt** password hashing.
- **JWT Authorization:** Stateless token verification to protect private endpoints.
- **Notes Management (CRUD):** Authenticated users can create, view, edit, and delete their personal notes.
- **Role-Based Access Control (RBAC):** Custom middleware to restrict admin-only routes based on user roles.
- **Event-Driven Architecture:** Uses Node.js `EventEmitter` to log successful user login events.
- **Live Room Chat:** Real-time messaging powered by **Socket.IO** supporting isolated chat rooms.
- **Database Persistence:** Data modeling and storage using **MongoDB** and **Mongoose**.

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Runtime Environment** | Node.js |
| **Web Framework** | Express.js |
| **Database & ODM** | MongoDB & Mongoose |
| **Security & Auth** | JSON Web Tokens (JWT) & bcrypt |
| **Real-Time Engine** | Socket.IO |
| **Environment Config** | dotenv |

## Directory Structure

```text
Secure-Connect/
├── middleware/
│   ├── authMiddleware.js      # Verifies JWT tokens
│   └── roleMiddleware.js      # Checks user role permissions
├── models/
│   ├── User.js                # User schema & roles
│   └── Note.js                # Note schema linked to user
├── routes/
│   ├── authRoutes.js          # Signup & login endpoints
│   ├── noteRoutes.js          # Protected CRUD routes for notes
│   └── adminRoutes.js         # Role-restricted admin routes
├── Testing-Screenshots/       # Execution & API testing proofs
├── .env                       # Environment variables
├── .gitignore                 # Ignored files for Git
├── chat.html                  # Frontend UI for Socket.IO chat
├── events.js                  # Custom EventEmitter setup
├── package.json               # Project metadata & dependencies
├── package-lock.json          # Dependency lockfile
└── server.js                  # Entry point & Socket.IO server
```

## Setup & Installation

### 1. Clone the Repository
```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Secure-Connect
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Configuration
Create a `.env` file in the root directory and add the following variables:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/SecureConnect

```

### 4. Run the Application
Start the server using Node or Nodemon:
```bash
node server.js
# OR
npx nodemon server.js
```
The server will start at `http://localhost:5000`.

## API Reference

| Method | Route | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Authenticate user & get JWT token |
| `POST` | `/api/notes` | Private (JWT) | Create a new note |
| `GET` | `/api/notes` | Private (JWT) | Fetch all notes of logged-in user |
| `PUT` | `/api/notes/:id` | Private (JWT) | Update an existing note |
| `DELETE` | `/api/notes/:id` | Private (JWT) | Delete a specific note |
| `GET` | `/api/admin/dashboard` | Admin Only | Access admin-restricted dashboard |

## Real-Time Chat Testing

1. Start the backend server (`node server.js`).
2. Open `http://localhost:5000/chat` in two different browser tabs/windows.
3. Enter a username and the same **Room ID** in both tabs, click **Connect**, and start messaging in real time.

## Testing & Verification

All testing proofs—including server startup, signup/login responses, JWT protection, RBAC `403 Forbidden` checks, EventEmitter logs, and live chat—are saved inside the `Testing-Screenshots/` folder.
