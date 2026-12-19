# Novus Chat App API

A real-time chat application backend built with Node.js, Express, and Socket.IO, featuring user authentication, direct messaging, and channel-based communication.

## Features

- User Authentication (Register/Login with JWT)
- Real-time messaging using Socket.IO
- Direct messaging between users
- Channel-based group chats
- File uploads and attachments
- Online/Offline status
- Message history
- User profiles with avatars

## Tech Stack

- **Backend**: Node.js, Express
- **Real-time**: Socket.IO
- **Database**: MySQL
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer
- **Security**: bcrypt for password hashing, CORS, environment variables

## Prerequisites

- Node.js (v14+)
- MySQL Server
- npm or yarn

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/MuhammadYaafay/GroutChatApp_API.git
   cd Novus-ChatApp_API
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory and add the following:
   ```env
   DB_HOST=localhost
   DB_USER=your_mysql_username
   DB_PASSWORD=your_mysql_password
   DB_NAME=novus_chat
   JWT_SECRET=your_jwt_secret_key
   JWT_EXPIRE=24h
   UPLOAD_PATH=./uploads
   ```

## Database Setup

1. Create a MySQL database:
   ```sql
   CREATE DATABASE novus_chat;
   ```

2. Run migrations:
   ```bash
   # Check the migrations directory for SQL files and run them
   # or use a migration tool if available
   ```

## Running the Server

1. Start the development server:
   ```bash
   npm run dev
   ```
   The server will start on `http://localhost:5000` by default.

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/user` - Get current user
- `POST /api/auth/logout` - Logout user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Messages
- `GET /api/messages/direct/:userId` - Get direct messages with a user
- `POST /api/messages/direct` - Send direct message
- `GET /api/messages/channel/:channelId` - Get channel messages
- `POST /api/messages/channel` - Send message to channel

### Channels
- `GET /api/channels` - Get all channels
- `POST /api/channels` - Create channel
- `GET /api/channels/:id` - Get channel by ID
- `PUT /api/channels/:id` - Update channel
- `DELETE /api/channels/:id` - Delete channel

### Uploads
- `POST /api/upload` - Upload file
- `GET /api/upload/:filename` - Download file

## Environment Variables

| Variable     | Description                     | Default Value |
|--------------|---------------------------------|---------------|
| DB_HOST      | MySQL database host             | localhost     |
| DB_USER      | MySQL username                  | -             |
| DB_PASSWORD  | MySQL password                  | -             |
| DB_NAME      | Database name                   | novus_chat    |
| JWT_SECRET   | Secret key for JWT              | -             |
| JWT_EXPIRE   | JWT expiration time             | 24h           |
| UPLOAD_PATH  | Path to store uploaded files    | ./uploads     |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with ❤️ using Node.js and Express
- Real-time functionality powered by Socket.IO
- Secure authentication with JWT