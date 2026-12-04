# Event Management System - Backend

This backend is made for the EventHub React frontend included in your project.

## Requirements
- Node.js and npm

## Setup
1. Extract this ZIP file.
2. Open Command Prompt inside the `Event_Management_System_Backend` folder.
3. Run:

   npm install

4. Start the backend:

   npm start

The API will run at `http://localhost:3000`.

## API endpoints
- `GET /events` - list all events
- `GET /events/1` - get one event
- `POST /events` - create an event
- `PUT /events/1` - update an event
- `PATCH /events/1` - partially update an event
- `DELETE /events/1` - delete an event
- `GET /users` - find users (used by the demo login flow)
- `POST /users` - create a user (used by the demo signup flow)

## Frontend connection
The frontend API service should use:

`http://localhost:3000`

Keep the backend running in one Command Prompt window while running the React frontend in another.

## Important demo note
This is a simple JSON Server backend for learning and project demonstration. It stores data in `db.json` and does not provide production-grade authentication or password security. Do not use real passwords or sensitive personal information.
