# 🚀 SmartSync - How to Run

**Complete step-by-step guide to get SmartSync running on your machine.**

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Database Setup](#database-setup)
4. [Environment Configuration](#environment-configuration)
5. [Running the Applications](#running-the-applications)
6. [Testing the Platform](#testing-the-platform)
7. [Troubleshooting](#troubleshooting)
8. [Production Deployment](#production-deployment)

---

## 1. Prerequisites

### Required Software:

#### Node.js (18.x or higher)
```bash
# Check if installed
node --version

# If not installed, download from:
# https://nodejs.org/ (LTS version recommended)

# Or use nvm (Node Version Manager):
nvm install 18
nvm use 18
```

#### PNPM (8.x or higher)
```bash
# Install globally
npm install -g pnpm

# Check version
pnpm --version
```

#### PostgreSQL (14.x or higher)
```bash
# Check if installed
psql --version

# If not installed:
# - macOS: brew install postgresql
# - Ubuntu: sudo apt install postgresql
# - Windows: Download from https://www.postgresql.org/download/
```

### Optional but Recommended:

- **Docker** (for PostgreSQL if you prefer containers)
- **VS Code** (recommended IDE)
- **Postman** (for API testing)

---

## 2. Installation

### Step 1: Install Dependencies

```bash
# Install all dependencies for all apps
pnpm install

# This will install dependencies for:
# - Root workspace
# - apps/web (Next.js frontend)
# - apps/server (Express backend)
# - apps/desktop (Electron app)
# - packages/* (shared packages)
```

**Expected output:**
```
Packages: +1000
Progress: resolving, downloading, linking...
Done in 2m 30s
```

---

## 3. Database Setup

### Option A: Local PostgreSQL

#### Step 1: Start PostgreSQL Service

```bash
# macOS (Homebrew)
brew services start postgresql

# Ubuntu/Debian
sudo systemctl start postgresql

# Windows
# PostgreSQL should start automatically as a service
```

#### Step 2: Create Database

```bash
# Connect to PostgreSQL
psql postgres

# Or on Ubuntu/Debian
sudo -u postgres psql

# Inside psql, create database and user:
CREATE DATABASE smartsync;
CREATE USER smartsync_user WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE smartsync TO smartsync_user;

# Exit psql
\q
```

#### Step 3: Get Database URL

Your database URL will be:
```
postgresql://smartsync_user:your_secure_password@localhost:5432/smartsync
```

### Option B: Docker PostgreSQL

```bash
# Create and start PostgreSQL container
docker run --name smartsync-postgres \
  -e POSTGRES_DB=smartsync \
  -e POSTGRES_USER=smartsync_user \
  -e POSTGRES_PASSWORD=your_secure_password \
  -p 5432:5432 \
  -d postgres:14

# Check if running
docker ps

# Database URL will be:
# postgresql://smartsync_user:your_secure_password@localhost:5432/smartsync
```

---

## 4. Environment Configuration

### Step 1: Backend Environment Variables

```bash
# Navigate to server directory
cd apps/server

# Copy example env file
cp .env.example .env

# Edit .env file
nano .env  # or use your preferred editor
```

**Configure the following in `apps/server/.env`:**

```bash
# ===================================
# REQUIRED - Database
# ===================================
DATABASE_URL="postgresql://smartsync_user:your_secure_password@localhost:5432/smartsync"

# ===================================
# REQUIRED - JWT Authentication
# ===================================
JWT_SECRET="your-super-secret-jwt-key-at-least-32-characters-long"

# ===================================
# REQUIRED FOR VIDEO UPLOAD - AWS S3
# ===================================
# Sign up at https://aws.amazon.com/
# Create IAM user with S3 permissions
# Create S3 bucket
AWS_ACCESS_KEY_ID="your_aws_access_key_id"
AWS_SECRET_ACCESS_KEY="your_aws_secret_access_key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="smartsync-videos-dev"

# ===================================
# OPTIONAL - Email Notifications
# ===================================
# For Gmail: Enable 2FA and create App Password
# https://myaccount.google.com/apppasswords
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_SECURE="false"
SMTP_USER="your-email@gmail.com"
SMTP_PASSWORD="your-gmail-app-password"
EMAIL_FROM="SmartSync <noreply@smartsync.com>"

# ===================================
# OPTIONAL - AI Features (Google Gemini)
# ===================================
# Get API key from https://ai.google.dev/
GEMINI_API_KEY="your_gemini_api_key"

# ===================================
# OPTIONAL - Speech-to-Text
# ===================================
# Create Google Cloud project
# Enable Speech-to-Text API
# Create service account and download JSON key
GOOGLE_CLOUD_KEYFILE_PATH="./config/gcloud-key.json"
GOOGLE_CLOUD_STORAGE_BUCKET="smartsync-transcriptions"

# ===================================
# OPTIONAL - Payments (Razorpay)
# ===================================
# Sign up at https://razorpay.com/
# Get test keys from Dashboard
RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxx"
RAZORPAY_KEY_SECRET="your_razorpay_secret_key"
RAZORPAY_WEBHOOK_SECRET="whsec_xxxxxxxxxxxxx"

# ===================================
# Server Configuration
# ===================================
PORT="4000"
NODE_ENV="development"
FRONTEND_URL="http://localhost:3000"
```

### Step 2: Frontend Environment Variables

```bash
# Navigate to web directory
cd ../web

# Copy example env file (if exists, otherwise create it)
cp .env.example .env.local
# OR
touch .env.local

# Edit .env.local
nano .env.local
```

**Configure the following in `apps/web/.env.local`:**

```bash
# Backend API URL
NEXT_PUBLIC_API_URL="http://localhost:4000"

# Razorpay (only if you enabled payments)
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxx"
```

### Step 3: Desktop Environment Variables

```bash
# Navigate to desktop directory
cd ../desktop

# Copy example env file
cp .env.example .env

# Edit .env
nano .env
```

**Configure the following in `apps/desktop/.env`:**

```bash
# Backend API URL
VITE_API_URL="http://localhost:4000"
```

### Step 4: Run Database Migrations

```bash
# Navigate back to server
cd ../server

# Generate Prisma Client
pnpm prisma:generate

# Run migrations to create database tables
pnpm prisma:migrate

# Expected output:
# Your database is now in sync with your schema.
# ✔ Generated Prisma Client
```

**Verify database setup:**
```bash
# Open Prisma Studio to view database
pnpm prisma:studio

# This opens a web interface at http://localhost:5555
# You should see all your tables (User, Video, Workspace, etc.)
```

---

## 5. Running the Applications

### Option 1: Run Everything Together (Recommended for Development)

```bash
# From the root directory
cd /path/to/smartsync

# Start all applications
pnpm dev

# This will start:
# - Backend API (http://localhost:4000)
# - Frontend Web App (http://localhost:3000)
# - Desktop App (Electron window)
```

### Option 2: Run Applications Individually

#### Backend Server:
```bash
# Terminal 1 - Backend
cd apps/server
pnpm dev

# Expected output:
# Server running on http://localhost:4000
# PostgreSQL connected
# Socket.io initialized
```

#### Frontend Web App:
```bash
# Terminal 2 - Frontend
cd apps/web
pnpm dev

# Expected output:
# ▲ Next.js 14.x.x
# - Local: http://localhost:3000
# ✓ Ready in 2.5s
```

#### Desktop App:
```bash
# Terminal 3 - Desktop
cd apps/desktop
pnpm dev

# Expected output:
# Electron window opens
# App loads at http://localhost:5173
```

---

## 6. Testing the Platform

### Step 1: Create Your First Account

1. Open browser: http://localhost:3000
2. Click "Sign Up" or "Get Started"
3. Fill in registration form:
   - Name: Test User
   - Email: test@example.com
   - Password: Test123!
4. Click "Register"
5. You should be redirected to the dashboard

### Step 2: Test Web Recording

1. Navigate to "Record" page
2. Click "Start Recording"
3. Select screen/window to record
4. Click "Start Recording"
5. Record for a few seconds
6. Click "Stop Recording"
7. Video should upload (if AWS S3 is configured)

**Without S3:** Recording will still work, but upload will fail. You'll see the video file downloaded locally.

### Step 3: Test Desktop App

1. Launch desktop app (should auto-open with `pnpm dev`)
2. Click "Start Recording"
3. Select screen or window
4. Click "Start Recording"
5. Use the floating control to stop
6. Choose to upload or save locally

### Step 4: Test Video Playback

1. Navigate to "Videos" or "Dashboard"
2. Click on a video
3. Video player should load
4. Test play/pause controls

### Step 5: Test Comments (Real-Time)

1. Open video page in two browser tabs
2. In Tab 1: Add a comment
3. In Tab 2: Comment should appear instantly
4. Test editing and deleting comments

### Step 6: Test Workspaces

1. Navigate to "Workspaces"
2. Create a new workspace
3. Invite a team member (use another email)
4. Test workspace permissions

### Step 7: Test AI Features (If Configured)

1. Upload a video with speech
2. Wait for transcription to complete
3. Check if title/description were auto-generated
4. View video summary

### Step 8: Test Payments (If Configured)

1. Navigate to "Pricing" page
2. Click "Upgrade to Pro"
3. Use Razorpay test card:
   - Card: 4111 1111 1111 1111
   - CVV: 123
   - Expiry: Any future date
4. Complete payment
5. Check if plan upgraded

---

## 7. Troubleshooting

### Common Issues:

#### Issue: "Module not found" errors

**Solution:**
```bash
# Delete all node_modules and reinstall
rm -rf node_modules apps/*/node_modules packages/*/node_modules
pnpm install
```

#### Issue: Database connection error

**Solution:**
```bash
# Check if PostgreSQL is running
psql -U smartsync_user -d smartsync

# If connection fails, check:
# 1. PostgreSQL service is running
# 2. DATABASE_URL is correct in .env
# 3. Database and user exist
# 4. Password is correct
```

#### Issue: Prisma migration errors

**Solution:**
```bash
# Reset database (WARNING: deletes all data)
cd apps/server
pnpm prisma migrate reset

# Or create a new migration
pnpm prisma migrate dev --name fix_schema
```

#### Issue: Port already in use

**Solution:**
```bash
# Find and kill process on port 3000 (frontend)
lsof -ti:3000 | xargs kill -9

# Find and kill process on port 4000 (backend)
lsof -ti:4000 | xargs kill -9

# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

#### Issue: Desktop app won't start

**Solution:**
```bash
# Rebuild desktop app
cd apps/desktop
rm -rf node_modules dist dist-electron
pnpm install
pnpm build
pnpm dev
```

#### Issue: Video upload fails

**Solution:**
```bash
# Check AWS credentials
# Test with AWS CLI:
aws s3 ls s3://your-bucket-name

# If not configured, videos will download locally
# You can still test other features without S3
```

#### Issue: Socket.io connection fails

**Solution:**
```bash
# Check if backend is running on port 4000
curl http://localhost:4000

# Check CORS configuration in apps/server/src/index.ts
# Make sure FRONTEND_URL matches your frontend URL
```

#### Issue: Gemini API errors

**Solution:**
```bash
# Verify API key is correct
# Check quota at https://ai.google.dev/

# If not configured, AI features won't work
# But other features will still function
```

### Debug Mode:

Enable verbose logging:

**Backend:**
```bash
# In apps/server/.env
NODE_ENV="development"
DEBUG="*"
```

**Frontend:**
```bash
# Open browser console (F12)
# Check for errors in Console tab
# Check network requests in Network tab
```

---

## 8. Production Deployment

### Prepare for Production:

#### 1. Build All Applications

```bash
# Build backend
cd apps/server
pnpm build

# Build frontend
cd ../web
pnpm build

# Package desktop app
cd ../desktop
pnpm build
pnpm package:all  # Creates installers
```

#### 2. Update Environment Variables

**Backend (.env):**
```bash
NODE_ENV="production"
DATABASE_URL="postgresql://user:pass@production-db:5432/smartsync"
FRONTEND_URL="https://smartsync.com"
# ... update all URLs and keys with production values
```

**Frontend (.env.production):**
```bash
NEXT_PUBLIC_API_URL="https://api.smartsync.com"
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_live_xxxxx"
```

#### 3. Deployment Options

**Backend (Express):**
- AWS EC2 / DigitalOcean Droplet
- Google Cloud Run / App Engine
- Heroku
- Railway
- Render

**Frontend (Next.js):**
- Vercel (recommended)
- Netlify
- AWS Amplify
- Cloudflare Pages

**Database:**
- AWS RDS PostgreSQL
- Google Cloud SQL
- Supabase
- DigitalOcean Managed Database

**Desktop App:**
- Host installers on GitHub Releases
- Set up auto-updater server
- Or distribute via app stores

---

## 9. Quick Reference Commands

### Development:

```bash
# Start everything
pnpm dev

# Start specific app
pnpm web      # Frontend only
pnpm server   # Backend only
pnpm desktop  # Desktop only

# Database operations
cd apps/server
pnpm prisma:studio    # View database
pnpm prisma:migrate   # Run migrations
pnpm prisma:generate  # Generate client

# Lint and format
pnpm lint
pnpm format

# Clean everything
pnpm clean
rm -rf node_modules apps/*/node_modules
pnpm install
```

### Testing:

```bash
# Run tests (if configured)
pnpm test

# Test backend API
curl http://localhost:4000/api/health

# Test database connection
cd apps/server
pnpm prisma db pull
```

### Build:

```bash
# Build all
pnpm build

# Build specific
cd apps/web && pnpm build
cd apps/server && pnpm build
cd apps/desktop && pnpm build
```

---

## 10. Default Credentials

### First User:
The first user you create will have full access. Use:
- Email: admin@smartsync.com
- Password: Admin123! (or your choice)

### Test Accounts:
Create additional test accounts:
- test1@example.com
- test2@example.com

### Razorpay Test Cards:
- Success: 4111 1111 1111 1111
- Failure: 4111 1111 1111 1112

---

## 11. System Requirements

### Development:
- **RAM:** 8GB minimum, 16GB recommended
- **Storage:** 5GB free space
- **OS:** macOS, Linux, or Windows 10+
- **Browser:** Chrome, Firefox, Safari, or Edge (latest)

### Production:
- **Backend:** 2GB RAM, 2 CPU cores minimum
- **Database:** 2GB RAM, 20GB storage minimum
- **Frontend:** Static hosting (minimal resources)

---

## 12. Support & Resources

### Documentation:
- **Project Overview:** `README.md`
- **Setup Guide:** `SETUP.md`
- **Progress:** `PROGRESS.md`
- **Phase Details:** `PHASE*_COMPLETE.md`
- **API Docs:** `apps/server/README.md`

### External Services:
- **AWS S3:** https://aws.amazon.com/s3/
- **Google Gemini:** https://ai.google.dev/
- **Google Cloud:** https://cloud.google.com/
- **Razorpay:** https://razorpay.com/
- **Next.js:** https://nextjs.org/docs
- **Electron:** https://www.electronjs.org/docs

### Community:
- Create issues on GitHub
- Join discussions
- Contribute improvements

---

## 13. Next Steps After Setup

Once everything is running:

1. **Customize branding:**
   - Update logo and colors
   - Change app name
   - Customize email templates

2. **Configure services:**
   - Set up production S3 bucket
   - Configure production database
   - Get production API keys

3. **Set up monitoring:**
   - Error tracking (Sentry)
   - Analytics (Google Analytics)
   - Uptime monitoring

4. **Security hardening:**
   - Enable rate limiting
   - Set up WAF
   - Configure SSL/TLS
   - Enable CSRF protection

5. **Performance optimization:**
   - Set up CDN
   - Enable caching
   - Optimize images
   - Database indexing

---

## 🎉 You're All Set!

SmartSync should now be running on:
- **Frontend:** http://localhost:3000
- **Backend:** http://localhost:4000
- **Desktop:** Electron window
- **Database:** Prisma Studio at http://localhost:5555

**Start creating and sharing videos!** 🚀

---

## 📞 Need Help?

If you encounter issues not covered here:

1. Check the troubleshooting section above
2. Review phase completion docs for detailed feature documentation
3. Check browser console and server logs for errors
4. Verify all environment variables are set correctly
5. Ensure all prerequisites are properly installed

**Happy coding!** 💻
