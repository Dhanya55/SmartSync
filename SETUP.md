# SmartSync Setup Guide

This guide will walk you through setting up the SmartSync monorepo project from scratch.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** >= 18.0.0 ([Download](https://nodejs.org/))
- **pnpm** >= 8.0.0 (Install: `npm install -g pnpm`)
- **PostgreSQL** >= 14 ([Download](https://www.postgresql.org/download/))
- **Git** ([Download](https://git-scm.com/downloads))

## Step 1: Install Dependencies

Navigate to the project root and install all dependencies:

```bash
cd SmartSync
pnpm install
```

This will install dependencies for all apps and packages in the monorepo.

## Step 2: Set Up PostgreSQL Database

1. **Start PostgreSQL** (if not already running):
   ```bash
   # macOS (with Homebrew)
   brew services start postgresql

   # Linux
   sudo systemctl start postgresql

   # Windows - use PostgreSQL service
   ```

2. **Create a new database**:
   ```bash
   # Connect to PostgreSQL
   psql postgres

   # Create database
   CREATE DATABASE smartsync;

   # Create user (optional)
   CREATE USER smartsync_user WITH PASSWORD 'your_password';
   GRANT ALL PRIVILEGES ON DATABASE smartsync TO smartsync_user;

   # Exit
   \q
   ```

## Step 3: Configure Environment Variables

### Web App (.env.local)

Create `apps/web/.env.local`:

```bash
cp apps/web/.env.example apps/web/.env.local
```

Edit the file with your configuration:

```env
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Server (.env)

Create `apps/server/.env`:

```bash
cp apps/server/.env.example apps/server/.env
```

Edit the file with your configuration:

```env
# Database
DATABASE_URL="postgresql://smartsync_user:your_password@localhost:5432/smartsync?schema=public"

# JWT
JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"
JWT_EXPIRES_IN="7d"

# Server
PORT=4000
NODE_ENV="development"
CLIENT_URL="http://localhost:3000"

# AWS S3 (Sign up at https://aws.amazon.com/)
AWS_REGION="ap-south-1"
AWS_ACCESS_KEY_ID="your-access-key-id"
AWS_SECRET_ACCESS_KEY="your-secret-access-key"
AWS_S3_BUCKET="smartsync-videos"

# Google Gemini AI (Get API key at https://makersuite.google.com/app/apikey)
GEMINI_API_KEY="your-gemini-api-key"

# Razorpay (Sign up at https://razorpay.com/)
RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxx"
RAZORPAY_KEY_SECRET="your-razorpay-secret-key"
RAZORPAY_WEBHOOK_SECRET="your-webhook-secret"

# Email (SMTP - Gmail example)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASSWORD="your-app-specific-password"
SMTP_FROM="SmartSync <noreply@smartsync.com>"

# Redis (optional - for Bull queue)
# REDIS_URL="redis://localhost:6379"
```

## Step 4: Set Up External Services

### 4.1 AWS S3 (Video Storage)

1. Sign up for AWS: https://aws.amazon.com/
2. Create an IAM user with S3 access
3. Create an S3 bucket (e.g., `smartsync-videos`)
4. Set bucket permissions to allow public read access
5. Copy Access Key ID and Secret Access Key to `.env`

### 4.2 Google Gemini AI

1. Go to https://makersuite.google.com/app/apikey
2. Create a new API key
3. Copy the API key to `.env` as `GEMINI_API_KEY`

### 4.3 Razorpay (Payments)

1. Sign up at https://razorpay.com/
2. Go to Settings → API Keys
3. Generate Test/Live keys
4. Copy Key ID and Secret to `.env`

### 4.4 Gmail SMTP (Email)

1. Enable 2-Factor Authentication on your Gmail account
2. Generate an App Password: https://myaccount.google.com/apppasswords
3. Copy the app password to `.env` as `SMTP_PASSWORD`

## Step 5: Initialize Database with Prisma

Run Prisma migrations to create database tables:

```bash
cd apps/server
pnpm prisma:generate
pnpm prisma:migrate
```

This will:
- Generate Prisma Client
- Create all database tables based on the schema

### (Optional) Seed the database:

You can create a seed file at `apps/server/prisma/seed.ts` to add initial data.

## Step 6: Run the Development Servers

### Option 1: Run all apps simultaneously

From the root directory:

```bash
pnpm dev
```

This will start:
- **Web App**: http://localhost:3000
- **API Server**: http://localhost:4000

### Option 2: Run apps individually

In separate terminal windows:

```bash
# Terminal 1 - Web app
pnpm web

# Terminal 2 - Server
pnpm server
```

## Step 7: Verify Installation

1. **Web App**: Open http://localhost:3000
   - You should see the SmartSync landing page

2. **API Server**: Open http://localhost:4000/health
   - You should see: `{"status":"ok","message":"SmartSync API is running"}`

3. **Database**: Check if tables were created
   ```bash
   pnpm --filter server prisma:studio
   ```
   This opens Prisma Studio at http://localhost:5555

## Step 8: Create Your First User

1. Go to http://localhost:3000/signup
2. Create an account
3. You'll be logged in automatically

## Project Structure

```
SmartSync/
├── apps/
│   ├── web/                 # Next.js frontend (http://localhost:3000)
│   ├── server/              # Express backend (http://localhost:4000)
│   └── desktop/             # Electron app (coming soon)
├── packages/
│   ├── types/               # Shared TypeScript types
│   ├── utils/               # Shared utility functions
│   └── config/              # Shared configuration
└── node_modules/            # Dependencies
```

## Common Commands

```bash
# Install dependencies
pnpm install

# Run all apps in development mode
pnpm dev

# Run specific app
pnpm web          # Web app only
pnpm server       # Server only

# Build all apps
pnpm build

# Lint all code
pnpm lint

# Format code
pnpm format

# Database commands
pnpm --filter server prisma:generate    # Generate Prisma Client
pnpm --filter server prisma:migrate     # Run migrations
pnpm --filter server prisma:studio      # Open Prisma Studio
```

## Troubleshooting

### Issue: `pnpm: command not found`

**Solution**: Install pnpm globally:
```bash
npm install -g pnpm
```

### Issue: Database connection error

**Solution**:
1. Verify PostgreSQL is running
2. Check `DATABASE_URL` in `apps/server/.env`
3. Ensure the database exists: `psql -l`

### Issue: Port already in use

**Solution**:
```bash
# Kill process on port 3000 (web)
lsof -ti:3000 | xargs kill -9

# Kill process on port 4000 (server)
lsof -ti:4000 | xargs kill -9
```

### Issue: Prisma errors

**Solution**:
```bash
cd apps/server
pnpm prisma:generate
pnpm prisma:migrate
```

### Issue: AWS S3 upload fails

**Solution**:
1. Verify AWS credentials in `.env`
2. Check S3 bucket permissions
3. Ensure bucket region matches `AWS_REGION`

## Next Steps

Now that your development environment is set up, you can:

1. **Explore the codebase**
   - Web app: `apps/web/src/`
   - Server: `apps/server/src/`

2. **Read the documentation**
   - API documentation (coming soon)
   - Component documentation (coming soon)

3. **Start developing features**
   - Video recording UI
   - Video player
   - Workspace management
   - Payment integration

## Production Deployment

For production deployment guides, see:
- **Web App**: Vercel, Netlify, or any Node.js hosting
- **Server**: AWS EC2, DigitalOcean, Heroku, Railway
- **Database**: AWS RDS, DigitalOcean Managed PostgreSQL

## Support

If you encounter any issues:
1. Check the troubleshooting section above
2. Review error logs in the terminal
3. Check database logs with Prisma Studio

---

Happy coding! 🚀
