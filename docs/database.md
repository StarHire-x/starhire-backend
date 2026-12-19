# StarHire Database

The StarHire backend uses MySQL with TypeORM.

## Configuration

Database configuration is read from environment variables:

```env
DB_HOST_URL=localhost
DB_PORT=3306
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=starhire
```

The application currently configures the database timezone as `+08:00`.

## Entities and Modules

Database entities are registered through the entity list used by `src/app.module.ts`. The main domain areas include:

- Users
- Job seekers, recruiters, and companies
- Job listings and applications
- Job preferences and work experience
- Job assignments and saved listings
- Documents and uploads
- Chats and chat messages
- Forums and comments
- Events and registrations
- Payments, invoices, and commissions
- Reviews and tickets

The exact fields and relationships are defined in the entity files under the corresponding `src/` modules.

## Schema Synchronization

The current application configuration enables TypeORM schema synchronization.

This is convenient during development, but automatic synchronization should be reviewed and disabled for production deployments where a controlled migration process is required.

## Development Database

Create a local MySQL database before starting the backend:

```sql
CREATE DATABASE starhire;
```

Then configure the connection values in `.env` and start the application.

## Data Safety

- Never commit database credentials.
- Use separate databases for development, staging, and production.
- Back up production data before schema changes.
- Prefer migrations for production schema changes.
