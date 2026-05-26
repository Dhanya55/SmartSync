# ⚡ SmartSync - Quick Start Guide

**Get SmartSync running in 5 minutes!**

---

## Prerequisites

✅ Node.js 18+
✅ PNPM 8+
✅ PostgreSQL 14+

```bash
node --version    # Should be 18.x or higher
pnpm --version    # Should be 8.x or higher
psql --version    # Should be 14.x or higher
```

---

## 1. Install Dependencies (2 minutes)

```bash
# Navigate to project
cd /path/to/SmartSync

# Install all dependencies
pnpm install
```

---

## 2. Setup Database (1 minute)

```bash
# Option A: Create PostgreSQL database
psql postgres
CREATE DATABASE smartsync;
CREATE USER smartsync_user WITH PASSWORD 'password123';
GRANT ALL PRIVILEGES ON DATABASE smartsync TO smartsync_user;
\q

# Option B: Or use Docker
docker run --name smartsync-postgres \
  -e POSTGRES_DB=smartsync \
  -e POSTGRES_USER=smartsync_user \
  -e POSTGRES_PASSWORD=password123 \
  -p 5432:5432 -d postgres:14
```

---

## 3. Configure Environment (1 minute)

### Backend:

```bash
cd apps/server
cp .env.example .env
```

**Edit `apps/server/.env` - MINIMUM required:**

```bash
# Database (REQUIRED)
DATABASE_URL="postgresql://smartsync_user:password123@localhost:5432/smartsync"

# JWT (REQUIRED)
JWT_SECRET="your-secret-key-at-least-32-characters"

# Server
PORT="4000"
NODE_ENV="development"
FRONTEND_URL="http://localhost:3000"
```

**Note:** AWS S3, Gemini, Razorpay are optional. App works without them!

### Frontend:

```bash
cd ../web
touch .env.local
```

**Add to `apps/web/.env.local`:**

```bash
NEXT_PUBLIC_API_URL="http://localhost:4000"
```

### Desktop:

```bash
cd ../desktop
cp .env.example .env
```

**The default `.env` is already correct for local development!**

---

## 4. Run Migrations (30 seconds)

```bash
cd apps/server
pnpm prisma:generate
pnpm prisma:migrate
```

---

## 5. Start Everything (30 seconds)

```bash
# From root directory
cd ../..
pnpm dev
```

**This starts:**
- ✅ Backend: http://localhost:4000
- ✅ Frontend: http://localhost:3000
- ✅ Desktop: Electron window

---

## 6. Test It! (1 minute)

1. Open browser: **http://localhost:3000**
2. Click **"Sign Up"**
3. Create account:
   - Name: Test User
   - Email: test@example.com
   - Password: Test123!
4. Explore the dashboard!

---

## 🎉 Done! You're Running SmartSync!

### What Works Without External Services:

✅ User authentication
✅ Video recording (web + desktop)
✅ Video playback
✅ Workspaces
✅ Comments (with real-time updates)
✅ File management

### What Needs Configuration:

⚠️ **Video upload to cloud** - Needs AWS S3
⚠️ **AI features** - Needs Google Gemini API
⚠️ **Transcription** - Needs Google Speech-to-Text
⚠️ **Payments** - Needs Razorpay
⚠️ **Email notifications** - Needs SMTP

**Videos will download locally if S3 isn't configured. All other features work!**

---

## Optional: Configure External Services

### AWS S3 (For Video Upload):

1. Create AWS account: https://aws.amazon.com
2. Create S3 bucket
3. Create IAM user with S3 permissions
4. Add to `apps/server/.env`:

```bash
AWS_ACCESS_KEY_ID="your_key"
AWS_SECRET_ACCESS_KEY="your_secret"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="smartsync-videos"
```

### Google Gemini AI (For Auto-Titles):

1. Get API key: https://ai.google.dev
2. Add to `apps/server/.env`:

```bash
GEMINI_API_KEY="your_gemini_key"
```

### Razorpay (For Payments):

1. Sign up: https://razorpay.com
2. Get test keys from dashboard
3. Add to `apps/server/.env`:

```bash
RAZORPAY_KEY_ID="rzp_test_xxxxx"
RAZORPAY_KEY_SECRET="your_secret"
RAZORPAY_WEBHOOK_SECRET="whsec_xxxxx"
```

4. Add to `apps/web/.env.local`:

```bash
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_test_xxxxx"
```

---

## Common Commands

```bash
# Start everything
pnpm dev

# Start specific app
pnpm web      # Frontend only
pnpm server   # Backend only
pnpm desktop  # Desktop only

# View database
cd apps/server && pnpm prisma:studio

# Reset database
cd apps/server && pnpm prisma migrate reset

# Build for production
pnpm build
```

---

## Troubleshooting

### "Module not found" errors:
```bash
rm -rf node_modules apps/*/node_modules
pnpm install
```

### Database connection error:
```bash
# Check PostgreSQL is running
psql -U smartsync_user -d smartsync

# Verify DATABASE_URL in .env is correct
```

### Port already in use:
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Kill process on port 4000
lsof -ti:4000 | xargs kill -9
```

### Desktop app won't start:
```bash
cd apps/desktop
rm -rf dist dist-electron
pnpm build && pnpm dev
```

---

## 📚 Full Documentation

For detailed setup and configuration:
- **Complete Guide:** `HOW_TO_RUN.md`
- **Project Overview:** `README.md`
- **Setup Details:** `SETUP.md`
- **Features:** `PROJECT_COMPLETE.md`

---

## 🚀 You're Ready!

SmartSync is now running. Start creating videos! 🎥

**Need help?** Check `HOW_TO_RUN.md` for detailed troubleshooting.
