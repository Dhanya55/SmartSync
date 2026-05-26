# SmartSync

A modern video messaging platform inspired by Loom, built with Next.js, Electron, and Express.

## 🚀 Features

- **Real-time Video Recording** - Record screen, webcam, or both in 720p/1080p
- **AI-Powered Tools** - Auto-transcription, titles, and summaries using Google Gemini
- **Workspaces & Collaboration** - Team collaboration with real-time comments
- **Monetization** - Free and Pro tiers with Razorpay integration
- **Cross-Platform** - Web app and native desktop app (Electron)

## 📦 Monorepo Structure

```
SmartSync/
├── apps/
│   ├── web/        # Next.js web application
│   ├── server/     # Express backend API
│   └── desktop/    # Electron desktop app
└── packages/
    ├── types/      # Shared TypeScript types
    ├── utils/      # Shared utilities
    └── config/     # Shared configurations
```

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, TypeScript, shadcn/ui, Tailwind CSS
- **Backend**: Express.js, Socket.io, Prisma, PostgreSQL
- **Desktop**: Electron.js
- **Storage**: AWS S3
- **AI**: Google Gemini API
- **Payments**: Razorpay
- **Email**: Nodemailer (SMTP)

## 🏃 Getting Started

### Quick Start (5 minutes)

```bash
# 1. Install dependencies
pnpm install

# 2. Set up database
psql postgres
CREATE DATABASE smartsync;
\q

# 3. Configure environment
cd apps/server && cp .env.example .env
# Edit .env with your database URL and JWT secret

# 4. Run migrations
pnpm prisma:generate && pnpm prisma:migrate

# 5. Start everything
cd ../.. && pnpm dev
```

**✅ Done!** Open http://localhost:3000

### 📖 Documentation

- **⚡ Quick Start:** `QUICK_START.md` - Get running in 5 minutes
- **🚀 Complete Guide:** `HOW_TO_RUN.md` - Detailed setup instructions
- **🎯 Features:** `PROJECT_COMPLETE.md` - Full feature list
- **📊 Progress:** `PROGRESS.md` - Development status

### Need Help?

See `HOW_TO_RUN.md` for detailed setup, troubleshooting, and configuration.

## 📝 License

MIT
