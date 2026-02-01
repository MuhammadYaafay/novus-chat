# Novus Chat App

A modern, real-time chat application built with React, TypeScript, and shadcn/ui components.

## Features

- 🚀 Modern React with TypeScript
- 🎨 Beautiful UI built with shadcn/ui components
- 🌓 Light and dark mode support
- 📱 Responsive design for all devices
- ⚡ Fast and optimized with Vite
- 🔄 Real-time messaging (coming soon)
- 🔐 Secure authentication (coming soon)

## Tech Stack

### Frontend
- ⚛️ React 18 with TypeScript
- 🎨 Tailwind CSS for styling
- ✨ shadcn/ui for accessible components
- 🔄 TanStack Query for data fetching
- 📅 date-fns for date formatting
- 🎨 Lucide React for icons
- 🌓 next-themes for theme management

### Development Tools
- ⚡ Vite for fast development server and builds
- 🔍 ESLint for code linting
- 🛠️ TypeScript for type safety
- 🎨 PostCSS for CSS processing
- 🐰 Bun for package management (optional)

## Project Structure

```
/
├── public/            # Static assets
├── src/               # Source code
│   ├── components/    # Reusable UI components
│   ├── contexts/      # React contexts
│   ├── hooks/         # Custom React hooks
│   ├── lib/           # Utility functions
│   ├── pages/         # Page components
│   └── utils/         # Helper utilities
├── .eslintrc.js       # ESLint configuration
├── tailwind.config.ts # Tailwind CSS configuration
├── tsconfig.json      # TypeScript configuration
└── vite.config.ts     # Vite configuration
```

## Getting Started

1. **Clone the repository**

- Node.js (v14 or higher)
- MySQL (v8 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a MySQL database:
   ```sql
   CREATE DATABASE chatapp;
   ```

4. Configure environment variables:
   - Rename `.env` to `.env.local`
   - Update database credentials and JWT secret

5. Initialize the database with schema and sample data:
   ```bash
   mysql -u yourusername -p chatapp < config/db_init.sql
   ```

6. Start the server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure the API endpoint:
   - Update the API base URL in `src/config.js` if needed

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and visit `http://localhost:5173`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Log in a user
- `GET /api/auth/user` - Get logged in user
- `POST /api/auth/logout` - Log out a user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/profile` - Update user profile
- `PUT /api/users/password` - Update user password

### Messages
- `POST /api/messages/direct` - Send direct message
- `GET /api/messages/direct/:userId` - Get direct messages with a user
- `POST /api/messages/channel` - Send channel message
- `GET /api/messages/channel/:channelId` - Get messages in a channel
- `GET /api/messages/attachments/:id` - Download a message attachment

### Channels
- `POST /api/channels` - Create a new channel
- `GET /api/channels` - Get user's channels
- `GET /api/channels/available` - Get channels available to join
- `GET /api/channels/:id` - Get channel by ID
- `PUT /api/channels/:id` - Update a channel
- `POST /api/channels/:id/members` - Add a user to a channel
- `DELETE /api/channels/:id/members/:userId` - Remove a user from a channel
- `DELETE /api/channels/:id` - Delete a channel

## Socket.IO Events

### Client Events (Emit)
- `authenticate` - Authenticate the socket connection
- `direct_message` - Send a direct message
- `channel_message` - Send a channel message
- `typing` - Send typing indicator
- `message_read` - Mark a message as read
- `join_channel` - Join a channel room
- `leave_channel` - Leave a channel room

### Server Events (Listen)
- `direct_message` - Receive a direct message
- `channel_message` - Receive a channel message
- `typing` - Receive typing indicator
- `message_read` - Receive read receipt
- `user_status_change` - User status changed
- `channel_joined` - Successfully joined a channel
- `channel_left` - Successfully left a channel
- `error` - Error notification
