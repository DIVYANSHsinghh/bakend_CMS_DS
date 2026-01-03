# Contact Management System - Backend

Backend API for the Contact Management System built with Node.js, Express.js, and MongoDB.

## Features

- RESTful API endpoints for contact management
- MongoDB database integration
- CORS enabled for frontend communication
- Environment variable configuration

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose
- **Environment:** dotenv

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas connection string)
- npm or yarn

## Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment variables:**
   
   Create a `.env` file in the server directory:
   ```
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   ```
   
   Example for MongoDB Atlas:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/contact-management
   ```
   
   Example for local MongoDB:
   ```
   MONGODB_URI=mongodb://localhost:27017/contact-management
   ```

## Running the Server

### Development Mode (with auto-reload):
```bash
npm run dev
```

### Production Mode:
```bash
npm start
```

The server will run on `http://localhost:5000` (or the PORT specified in .env)

## API Endpoints

- `GET /api/contacts` - Fetch all contacts
  - Query params: `?sortBy=name&order=asc` (optional)
- `POST /api/contacts` - Create a new contact
- `DELETE /api/contacts/:id` - Delete a contact by ID

## Project Structure

```
server/
├── index.js           # Express server setup
├── models/
│   └── Contact.js     # MongoDB schema
├── routes/
│   └── contacts.js    # API routes
├── package.json
└── .env              # Environment variables (create this)
```

## Environment Variables

- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string

## Deployment

This backend can be deployed independently to services like:
- Heroku
- AWS Elastic Beanstalk
- DigitalOcean
- Railway
- Render

Make sure to set the `MONGODB_URI` environment variable in your hosting platform.
