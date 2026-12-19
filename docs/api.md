# StarHire Backend API

This document provides a high-level guide to the StarHire backend API. The API is implemented with NestJS controllers and DTOs under `src/`.

## Base URL

Local development:

```text
http://localhost:8080
```

Use the deployed backend URL for staging or production environments.

## API Areas

The backend is organized into feature modules covering:

- Users and authentication
- Job seekers, recruiters, and companies
- Job listings and job applications
- Job preferences, experience, and assignments
- Saved job listings
- Documents, uploads, and PDF generation
- Chat and chat messages
- Forums, categories, posts, and comments
- Events and registrations
- Payments, invoices, commissions, and commission rates
- Reviews and support tickets
- Email, Twilio, and Typeform integrations

## Request and Response Formats

Unless a route specifies otherwise:

- Requests use JSON bodies.
- Responses use JSON.
- File upload routes may use multipart form data.
- Authentication credentials should be sent using the mechanism implemented by the relevant controller and guard.

## Finding Routes

The authoritative route definitions are the controller decorators in `src/`. DTOs in each module define the expected request payloads and validation rules.

Example module structure:

```text
src/job-listing/
├── job-listing.controller.ts
├── job-listing.service.ts
├── dto/
└── entities/
```

## Related Documentation

- [Database documentation](./database.md)
- [WebSocket documentation](./websocket.md)
