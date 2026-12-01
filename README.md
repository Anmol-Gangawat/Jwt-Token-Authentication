
# Token Authentication System

A secure token-based authentication system built using Node.js, Express.js, and JSON Web Tokens (JWT). This project provides user authentication, token generation, and protected API routes.

## Features

- User registration and login
- JWT-based authentication
- Secure password hashing using bcrypt
- Protected API routes
- Token verification middleware
- Authentication error handling
- RESTful API structure

## Tech Stack

- Node.js
- Express.js
- JSON Web Token (JWT)
- bcrypt
- MySQL / MongoDB
- dotenv

## Project Structure

```text
token-authentication/
├── controllers/
│   └── authController.js
├── middleware/
│   └── authMiddleware.js
├── routes/
│   └── authRoutes.js
├── config/
│   └── database.js
├── .env
├── .gitignore
├── package.json
└── server.js
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/token-authentication.git
```

Navigate to the project directory:

```bash
cd token-authentication
```

Install dependencies:

```bash
npm install
```

## Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=1h
```

Add your database configuration if required.

## Run the Project

Start the development server:

```bash
npm run dev
```

Or start the production server:

```bash
npm start
```

The server will run at:

```text
http://localhost:5000
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Login and generate token |
| GET | /api/auth/profile | Get authenticated user profile |

## Authentication

After successful login, the server generates a JWT token.

Send the token in the request headers to access protected routes:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

The authentication middleware verifies the token before allowing access to protected resources.

## Security

- Passwords should be stored as hashed values.
- JWT secrets should be stored in environment variables.
- Never commit your `.env` file.
- Protected routes require a valid JWT token.
- Use HTTPS in production.

## Author

**Anmol Gangawat**

Full Stack Developer | React.js | Next.js | Node.js

## License

This project is licensed under the MIT License.
