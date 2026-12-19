# StarHire Backend

Backend API for the StarHire platform, built with NestJS and TypeScript.

The application supports job listings, job applications, recruiters, companies, job seekers, documents, messaging, forums, events, payments, commissions, reviews, file uploads, email, and other platform services.

## Tech Stack

- Node.js
- TypeScript
- NestJS
- MySQL
- TypeORM
- Socket.IO
- JWT and bcrypt
- AWS S3
- Stripe
- Twilio
- Nodemailer
- Jest and Supertest

## Prerequisites

Before getting started, install:

- Node.js
- npm
- MySQL

You will also need credentials for any external services used by your environment, such as AWS, Stripe, Twilio, and email services.

## Installation

```bash
git clone https://github.com/StarHire-x/starhire-backend.git
cd starhire-backend
npm install
```

## Environment Variables

Create a `.env` file in the project root:

```env
DB_HOST_URL=localhost
DB_PORT=3306
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=starhire

FRONTEND_CLIENT=http://localhost:3001
FRONTEND_ADMIN=http://localhost:3000
CLIENT_DEPLOYED=
```

Add the required credentials for AWS, Stripe, Twilio, email, and other integrations used by your environment.

Never commit `.env` files or secret credentials to the repository.

## Running the Application

### Development

```bash
npm run start:dev
```

The backend runs on port `8080` by default.

### Other Commands

```bash
# Start the application
npm run start

# Build the application
npm run build

# Run the production build
npm run start:prod

# Format the source code
npm run format

# Run linting
npm run lint
```

## Testing

```bash
# Run unit tests
npm test

# Run tests in watch mode
npm run test:watch

# Run end-to-end tests
npm run test:e2e

# Generate test coverage
npm run test:cov
```

## Main Features

The backend contains modules for:

- User management and authentication
- Job seekers, recruiters, and companies
- Job listings and job applications
- Job preferences and work experience
- Job assignments and saved job listings
- Document management and PDF generation
- File uploads
- Chat and chat messages
- Forum categories, posts, and comments
- Events and event registration
- Payments, invoices, and commissions
- Reviews and support tickets
- Email notifications
- Twilio integrations
- Typeform integrations

## Architecture

The backend follows a modular NestJS architecture. Frontend clients communicate with the NestJS API, which coordinates authentication, business modules, database access, file storage, and external service integrations.

```mermaid
flowchart TD
    Client["Frontend Clients"]
    API["NestJS Backend API"]
    WS["WebSocket Gateway (Socket.IO)"]
    Modules["Feature Modules"]
    DB[("MySQL Database")]
    Storage[("AWS S3 Storage")]
    Services["External Services"]

    Client --> API
    Client <--> WS
    API --> Modules
    WS --> Modules
    Modules --> DB
    Modules --> Storage
    Modules --> Services

    Services --> Stripe["Stripe"]
    Services --> Twilio["Twilio"]
    Services --> Email["Email Service"]
    Services --> Typeform["Typeform"]
```

## Project Structure

```text
src/
├── app.module.ts
├── main.ts
├── users/
├── job-listing/
├── job-application/
├── recruiter/
├── corporate/
├── job-seeker/
├── chat/
├── forum-posts/
├── event-listing/
├── payment/
└── ...
```

## Database

The application uses MySQL with TypeORM.

The current configuration enables automatic schema synchronization. Review this setting before deploying to production and consider using a controlled migration strategy for production databases.

The database timezone is configured as `+08:00`.

## API

The backend API runs at:

```text
http://localhost:8080
```

API routes, request bodies, and response formats can be found in the controllers and DTOs under the `src/` directory.

## Security Notes

- Keep all environment variables private.
- Use separate credentials for development, staging, and production.
- Review the configured CORS origins before deployment.
- Avoid enabling automatic database synchronization in production.
- Rotate third-party credentials regularly.

## License

This project is currently private and does not have a public license.
