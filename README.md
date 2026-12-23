# Event Management System – Backend

## About the Project

This is the backend repository for the Event Management System.

It provides backend services for managing event and user data. The application uses JSON Server to create REST API endpoints that allow the React frontend to communicate with the backend.

## Technologies Used

- Node.js
- JSON Server (v0.17.4)
- JavaScript
- REST API
- npm
- Git and GitHub

## Features

- Manage event data.
- Store and retrieve user information.
- Create new events.
- View available events.
- Update existing events.
- Delete events.
- Provide REST API endpoints.
- Support frontend and backend integration.

## Project Structure

```text
event-management-backend/
│
├── Event_Management_System_Backend/
│   └── db.json
│
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yashu2529/event-management-backend.git
```

### 2. Navigate to the Project Folder

```bash
cd event-management-backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Backend Server

```bash
npm start
```

The server runs on the configured deployment port.

## API Endpoints

The application uses JSON Server REST API endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /events | Get all events |
| GET | /users | Get all users |
| POST | /events | Create an event |
| PUT | /events/:id | Update an event |
| DELETE | /events/:id | Delete an event |
| POST | /users | Register a user |

## Frontend Integration

This backend is connected to the React frontend application.

**Frontend Repository:**

https://github.com/yashu2529/event-management-frontend

## Deployment

The backend is configured to use the deployment platform's PORT environment variable.

## Purpose

This project helped me understand:

- Backend development fundamentals.
- REST API operations.
- JSON Server.
- HTTP methods.
- Frontend and backend integration.
- Application deployment.

## Author

**Y. Yasaswini**

---

Thank you for visiting my repository!
