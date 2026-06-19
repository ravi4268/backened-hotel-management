# Grand Stay Hotel Backend

A hotel management backend built with Express, MongoDB, and Mongoose.

## Setup

1. Copy `.env.example` to `.env`.
2. Update `MONGODB_URI` and `JWT_SECRET`.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

## API Endpoints

- `POST /api/auth/register` - register a new user
- `POST /api/auth/login` - login and receive JWT
- `GET /api/rooms` - list hotel rooms
- `POST /api/rooms` - create a room
- `GET /api/bookings` - list bookings
- `POST /api/bookings` - create a booking
- `GET /api/users` - list users

## Features

- User authentication with JWT
- Room catalog management
- Booking creation and retrieval
- MongoDB connection via Mongoose
