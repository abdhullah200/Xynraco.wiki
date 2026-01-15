# Xynraco - Complete Setup & Architecture Guide

## 📋 Table of Contents
- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
- [OAuth Configuration](#oauth-configuration)A
- [Database Setup](#database-setup)
- [AI Integration (Ollama)](#ai-integration-ollama)
- [Local Development](#local-development)
- [Mobile Testing](#mobile-testing)
- [Known Issues](#known-issues)
- [Troubleshooting](#troubleshooting)

---

## Overview

**Xynraco** is a modern web-based code playground and collaboration platform built with Next.js 15, featuring real-time code editing, AI-powered suggestions, and seamless GitHub integration.

### Key Features
- 🎨 Interactive code playground with multiple template support (React, Next.js, Vue, Angular, Express, Hono)
- 🤖 AI-powered code suggestions via Ollama integration
- 🔐 Multi-provider OAuth authentication (GitHub, Google)
- 📱 Responsive design with mobile support
- 🗄️ Persistent project storage with MongoDB
- 🎯 Real-time collaboration features
- 🔗 GitHub repository integration

---

## Tech Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 15.5.9 | React framework with App Router and Turbopack |
| **React** | 19.x | UI library |
| **TypeScript** | 5.x | Type-safe development |
| **TailwindCSS** | 3.x | Utility-first CSS framework |
| **shadcn/ui** | Latest | Pre-built accessible components |
| **Lucide React** | Latest | Icon library |
| **Monaco Editor** | Latest | Code editor (VS Code engine) |

### Backend & Infrastructure
| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js API Routes** | 15.5.9 | Server-side API endpoints |
| **NextAuth.js** | 5.x (Auth.js) | Authentication & session management |
| **Prisma** | 6.19.1 | ORM for database operations |
| **MongoDB Atlas** | Latest | NoSQL cloud database |
| **WebContainers** | Latest | Browser-based runtime environment |

### AI & Machine Learning
| Technology | Version | Purpose |
|------------|---------|---------|
| **Ollama** | Latest | Local AI model runner |
| **LLaMA 3 / CodeLlama** | Various | Code generation models |

### DevOps & Tooling
| Technology | Version | Purpose |
|------------|---------|---------|
| **Turbopack** | Latest | Next.js development bundler |
| **ESLint** | 8.x | Code linting |
| **PostCSS** | 8.x | CSS processing |
| **Git** | Any | Version control |

---

## Architecture

### Project Structure
```
Xynraco/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Authentication routes
│   │   └── auth/sign-in/         # Sign-in page
│   ├── (root)/                   # Public routes
│   ├── api/                      # API endpoints
│   │   ├── auth/                 # NextAuth handlers
│   │   ├── chat/                 # AI chat endpoints
│   │   ├── code-suggestion/      # AI code suggestions
│   │   └── template/             # Template management
│   ├── dashboard/                # User dashboard
│   ├── playground/[id]/          # Code playground
│   └── settings/                 # User settings
├── components/                   # Reusable UI components
│   ├── modal/                    # Modal dialogs
│   ├── providers/                # Context providers
│   └── ui/                       # shadcn/ui components
├── features/                     # Feature modules
│   ├── ai/                       # AI integration
│   ├── auth/                     # Authentication logic
│   ├── dashboard/                # Dashboard features
│   ├── home/                     # Home page features
│   ├── playground/               # Playground core
│   └── WebContainers/            # Container runtime
├── hooks/                        # Custom React hooks
├── lib/                          # Utility libraries
├── prisma/                       # Database schema
│   └── schema.prisma             # Prisma models
├── public/                       # Static assets
└── vibracode-starters/           # Project templates
```

### Data Models (Prisma Schema)
```prisma
- User: Authentication & profile
- Account: OAuth provider accounts
- Session: User sessions
- Playground: Code projects
- Starmark: Favorited projects
- Files/Folders: Project file system
```

---

## Prerequisites

### Required Software
1. **Node.js** >= 18.17.0
   - Download: https://nodejs.org/
   - Verify: `node --version`

2. **Package Manager** (choose one)
   - npm (comes with Node.js)
   - yarn: `npm install -g yarn`
   - pnpm: `npm install -g pnpm`
   - bun: https://bun.sh/

3. **Git**
   - Download: https://git-scm.com/
   - Verify: `git --version`

4. **Ollama** (for AI features)
   - Download: https://ollama.com/download
   - Verify: `ollama --version`

### Required Accounts
1. **MongoDB Atlas** (free tier available)
   - Sign up: https://www.mongodb.com/cloud/atlas/register

2. **GitHub Account**
   - For OAuth and repository integration
   - Sign up: https://github.com/join

3. **Google Cloud Account** (optional, for Google OAuth)
   - Sign up: https://console.cloud.google.com/

---

## Environment Setup

### 1. Clone Repository
```bash
git clone https://github.com/abdhullah200/Xynraco.git
cd Xynraco
```

### 2. Install Dependencies
```bash
# Using npm
npm install

# Using yarn
yarn install

# Using pnpm
pnpm install

# Using bun
bun install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL="mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/DATABASE_NAME?retryWrites=true&w=majority&authSource=admin&ssl=true"

# NextAuth
AUTH_SECRET="generate-a-strong-random-32-character-string"
NEXTAUTH_URL="http://localhost:3000"
AUTH_TRUST_HOST=true

# GitHub OAuth
AUTH_GITHUB_ID="your-github-client-id"
AUTH_GITHUB_SECRET="your-github-client-secret"

# Google OAuth
AUTH_GOOGLE_ID="your-google-client-id"
AUTH_GOOGLE_SECRET="your-google-client-secret"
```

#### Generate AUTH_SECRET
```bash
# Using OpenSSL
openssl rand -base64 32

# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

# Using npx
npx auth secret
```

---

## OAuth Configuration

### GitHub OAuth Setup

#### Step 1: Create OAuth App
1. Go to https://github.com/settings/developers
2. Click **OAuth Apps** → **New OAuth App**
3. Fill in application details:
   - **Application name**: `Xynraco` (or your preference)
   - **Homepage URL**: `http://localhost:3000`
   - **Authorization callback URL**: `http://localhost:3000/api/auth/callback/github`
4. Click **Register application**

#### Step 2: Generate Client Secret
1. On the app page, click **Generate a new client secret**
2. Copy the **Client ID** and **Client Secret**
3. Add to `.env`:
   ```env
   AUTH_GITHUB_ID="Ov23liqZSXL..."
   AUTH_GITHUB_SECRET="5196ac7fc47ba..."
   ```

#### Step 3: Configure Scopes
The app requires these GitHub scopes (already configured in `auth.config.ts`):
- `read:user` - Read user profile
- `user:email` - Read user email
- `repo` - Access repositories

---

### Google OAuth Setup

#### Step 1: Create Google Cloud Project
1. Go to https://console.cloud.google.com/
2. Create a new project or select existing
3. Enable **Google+ API** and **Google People API**

#### Step 2: Configure OAuth Consent Screen
1. Navigate to **APIs & Services** → **OAuth consent screen**
2. Choose **External** user type
3. Fill in required fields:
   - App name: `Xynraco`
   - User support email: your email
   - Developer contact: your email
4. Add scopes:
   - `.../auth/userinfo.email`
   - `.../auth/userinfo.profile`
   - `openid`
5. Add test users (for development)

#### Step 3: Create OAuth 2.0 Credentials
1. Navigate to **APIs & Services** → **Credentials**
2. Click **Create Credentials** → **OAuth client ID**
3. Choose **Web application**
4. Configure URLs:
   - **Authorized JavaScript origins**:
     ```
     http://localhost:3000
     ```
   - **Authorized redirect URIs**:
     ```
     http://localhost:3000/api/auth/callback/google
     ```
5. Copy **Client ID** and **Client Secret** to `.env`

#### Important Notes for Google OAuth
- **Private IPs rejected**: Google blocks private IP addresses (192.168.x.x) as origins
- **For mobile testing**: Use a public HTTPS tunnel (Cloudflare Tunnel, ngrok paid, etc.)
- **Changes take 5-10 minutes**: OAuth settings updates aren't instant

---

## Database Setup

### MongoDB Atlas Configuration

#### Step 1: Create Cluster
1. Sign in to https://cloud.mongodb.com/
2. Click **Build a Database** → Choose **Free Tier (M0)**
3. Select **Cloud Provider & Region** (choose closest to you)
4. Set **Cluster Name**: `Cluster0` (or custom)
5. Click **Create Cluster**

#### Step 2: Configure Network Access
1. Go to **Network Access** → **Add IP Address**
2. For development: Click **Allow Access from Anywhere** (`0.0.0.0/0`)
3. For production: Add specific IP addresses

#### Step 3: Create Database User
1. Go to **Database Access** → **Add New Database User**
2. Authentication Method: **Password**
3. Username: `your-username`
4. Password: Generate secure password
5. Database User Privileges: **Read and write to any database**
6. Click **Add User**

#### Step 4: Get Connection String
1. Go to **Database** → Click **Connect**
2. Choose **Connect your application**
3. Driver: **Node.js**, Version: **4.1 or later**
4. Copy connection string
5. Replace `<password>` with your database user password
6. Replace `<dbname>` with `VibraCode` (or your DB name)
7. Add to `.env` as `DATABASE_URL`

#### Step 5: Initialize Database Schema
```bash
# Generate Prisma Client
npx prisma generate

# Push schema to database (development)
npx prisma db push

# Or run migrations (production)
npx prisma migrate deploy
```

#### View Database
```bash
# Open Prisma Studio (GUI)
npx prisma studio
```

---

## AI Integration (Ollama)

### Installation

#### Windows
1. Download installer: https://ollama.com/download/windows
2. Run `OllamaSetup.exe`
3. Ollama runs as a background service automatically

#### macOS
```bash
# Using Homebrew
brew install ollama

# Or download from website
# https://ollama.com/download/mac
```

#### Linux
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Setup & Model Installation

#### Step 1: Verify Installation
```bash
ollama --version
# Output: ollama version 0.x.x
```

#### Step 2: Pull AI Models
```bash
# For code generation (recommended)
ollama pull codellama:13b

# Or lighter model for slower machines
ollama pull codellama:7b

# For general chat
ollama pull llama3

# For fastest responses (smaller model)
ollama pull codellama:7b-code
```

#### Step 3: Test Model
```bash
# Interactive mode
ollama run codellama:13b

# Test prompt
> Write a React component for a button
# (Press Ctrl+D to exit)
```

#### Step 4: Start Ollama Service
```bash
# Ollama runs on http://localhost:11434 by default

# Check if running
curl http://localhost:11434/api/tags

# Start service (if not auto-started)
ollama serve
```

### Configuration in Application

The app automatically connects to Ollama at `http://localhost:11434`. No additional configuration needed if Ollama is running locally.

#### Custom Ollama Host (optional)
If running Ollama on a different machine or port, set:
```env
OLLAMA_HOST="http://your-host:11434"
```

### Available Models & Use Cases

| Model | Size | Speed | Use Case |
|-------|------|-------|----------|
| `codellama:7b` | 3.8GB | Fast | Quick suggestions, smaller machines |
| `codellama:13b` | 7.3GB | Medium | Balanced quality/speed |
| `codellama:34b` | 19GB | Slow | Best quality, requires 32GB+ RAM |
| `llama3` | 4.7GB | Fast | General chat, explanations |
| `llama3:70b` | 40GB | Very Slow | Production-grade responses |

---

## Local Development

### Start Development Server
```bash
# Using npm
npm run dev

# Using yarn
yarn dev

# Using pnpm
pnpm dev

# Using bun
bun dev
```

The application will be available at:
- **Local**: http://localhost:3000
- **Network**: http://YOUR_LOCAL_IP:3000

### Development Commands
```bash
# Lint code
npm run lint

# Type checking
npx tsc --noEmit

# Format code (if configured)
npm run format

# Database commands
npx prisma studio          # Open database GUI
npx prisma generate        # Regenerate Prisma client
npx prisma db push         # Push schema changes
npx prisma migrate dev     # Create migration
```

### Build for Production
```bash
# Create optimized build
npm run build

# Start production server
npm start
```

---

## Mobile Testing

### Option 1: LAN Access (Recommended for GitHub OAuth)

#### Prerequisites
- PC and phone on **same Wi-Fi network**
- No VPN or guest network isolation

#### Step 1: Find Your Local IP
**Windows:**
```powershell
ipconfig
# Look for IPv4 Address under your Wi-Fi adapter
# Example: 192.168.1.100
```

**macOS/Linux:**
```bash
ifconfig
# or
ip addr show
```

#### Step 2: Update Environment
```env
NEXTAUTH_URL="http://192.168.1.100:3000"
AUTH_TRUST_HOST=true
```

#### Step 3: Update GitHub OAuth
In your GitHub OAuth app:
- Homepage URL: `http://192.168.1.100:3000`
- Callback URL: `http://192.168.1.100:3000/api/auth/callback/github`

#### Step 4: Configure Firewall (Windows)
1. Open **Windows Defender Firewall**
2. Click **Allow an app through firewall**
3. Find **Node.js** or **Next.js**
4. Enable for **Private networks**

#### Step 5: Start Server
```bash
# Bind to all network interfaces
npm run dev -- --hostname 0.0.0.0 --port 3000
```

#### Step 6: Access from Phone
Open `http://192.168.1.100:3000` in phone browser

---

### Option 2: Public Tunnel (For Google OAuth)

Google OAuth requires public HTTPS domains. Use Cloudflare Tunnel (free, no warnings).

#### Install Cloudflare Tunnel
```bash
# Windows/macOS/Linux
npm install -g cloudflared

# Or download binary from
# https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/
```

#### Start Tunnel
```bash
cloudflared tunnel --url http://localhost:3000

# Output:
# Your quick tunnel URL: https://random-subdomain.trycloudflare.com
```

#### Update Configuration
1. Copy the tunnel URL (e.g., `https://abc-123.trycloudflare.com`)
2. Update `.env`:
   ```env
   NEXTAUTH_URL="https://abc-123.trycloudflare.com"
   ```
3. Update **Google OAuth** credentials:
   - JavaScript origins: `https://abc-123.trycloudflare.com`
   - Redirect URIs: `https://abc-123.trycloudflare.com/api/auth/callback/google`
4. Restart dev server
5. Access from phone using the tunnel URL

#### Important Notes
- Tunnel URL changes each time (free tier)
- No warning page (unlike ngrok free)
- Slightly slower than LAN
- Requires internet connection

---

## Known Issues

### 1. Playground Package Manager Mismatch
**Issue**: Running `npm install` in playground executes `yarn` instead  
**Status**: Pending fix  
**Workaround**: To be addressed separately  

### 2. Mobile Sidebar Not Visible (RESOLVED)
**Issue**: Sidebar trigger not showing on mobile screens  
**Fix**: Added `<SidebarTrigger className="md:hidden" />` to dashboard and settings headers  
**Status**: ✅ Fixed

### 3. OAuth Callback Loops with ngrok Free
**Issue**: Free ngrok shows warning page that breaks OAuth cookies  
**Solution**: Use Cloudflare Tunnel or test via Chrome DevTools responsive mode  
**Status**: Documented workaround available

---

## Troubleshooting

### Authentication Issues

#### Problem: "Invalid origin: Cannot contain whitespace"
**Cause**: Angle brackets or spaces in `NEXTAUTH_URL`  
**Fix**:
```env
# ❌ Wrong
NEXTAUTH_URL=http://<192.168.1.100>:3000

# ✅ Correct
NEXTAUTH_URL=http://192.168.1.100:3000
```

#### Problem: "redirect_uri is not associated with this application"
**Cause**: GitHub OAuth callback URL mismatch  
**Fix**: Ensure exact match:
- `.env`: `NEXTAUTH_URL=http://192.168.1.100:3000`
- GitHub app: `http://192.168.1.100:3000/api/auth/callback/github`
- No trailing slashes, spaces, or typos

#### Problem: Google OAuth "Invalid origin: Must end with public domain"
**Cause**: Google rejects private IPs (192.168.x.x)  
**Fix**: Use public tunnel (Cloudflare) or test GitHub OAuth on LAN instead

---

### Database Issues

#### Problem: "Prisma Client not found"
**Fix**:
```bash
npx prisma generate
```

#### Problem: "Connection to database timed out"
**Checks**:
1. MongoDB Atlas IP allowlist includes your IP
2. Database user credentials are correct
3. Connection string format is valid
4. Database cluster is running (not paused)

#### Problem: "Inconsistent query result: Field user is required"
**Cause**: Session not persisting (OAuth callback issue)  
**Fix**: Clear browser cookies, restart dev server, verify `NEXTAUTH_URL` matches actual URL

---

### Ollama Issues

#### Problem: "Failed to connect to Ollama"
**Checks**:
1. Ollama service is running:
   ```bash
   curl http://localhost:11434/api/tags
   ```
2. If not running:
   ```bash
   ollama serve
   ```
3. Verify port 11434 is not blocked by firewall

#### Problem: "Model not found"
**Fix**:
```bash
# List installed models
ollama list

# Pull missing model
ollama pull codellama:13b
```

#### Problem: Slow AI responses
**Causes**:
- Large model on limited RAM
- CPU-only inference (no GPU)
**Fixes**:
- Use smaller model (`codellama:7b`)
- Close other applications
- Consider GPU acceleration (NVIDIA/AMD)

---

### Development Server Issues

#### Problem: "Port 3000 is already in use"
**Fix**:
```bash
# Option 1: Kill process on port 3000
# Windows
netstat -ano | findstr :3000
taskkill /PID <process-id> /F

# macOS/Linux
lsof -ti:3000 | xargs kill

# Option 2: Use different port
npm run dev -- --port 3001
# Update NEXTAUTH_URL and OAuth callbacks accordingly
```

#### Problem: "Cannot access from phone on LAN"
**Checks**:
1. PC and phone on same Wi-Fi
2. No VPN running on either device
3. Firewall allows Node.js on Private networks
4. Server bound to `0.0.0.0`:
   ```bash
   npm run dev -- --hostname 0.0.0.0
   ```

---

## Additional Resources

### Documentation Links
- **Next.js**: https://nextjs.org/docs
- **NextAuth.js**: https://authjs.dev/
- **Prisma**: https://www.prisma.io/docs
- **MongoDB**: https://www.mongodb.com/docs/
- **Ollama**: https://ollama.com/docs
- **TailwindCSS**: https://tailwindcss.com/docs
- **shadcn/ui**: https://ui.shadcn.com/

### Community & Support
- **GitHub Issues**: https://github.com/abdhullah200/Xynraco/issues
- **Discussions**: https://github.com/abdhullah200/Xynraco/discussions

---

<div align="center">
  
### 💜 Made with Love and Code by Abdullah Ariff

**If you found this project helpful, please consider giving it a ⭐ on GitHub!**

[![GitHub Stars](https://img.shields.io/github/stars/abdhullah200/Xynraco?style=social)](https://github.com/abdhullah200/Xynraco)
[![GitHub Forks](https://img.shields.io/github/forks/abdhullah200/Xynraco?style=social)](https://github.com/abdhullah200/Xynraco/fork)
[![GitHub Issues](https://img.shields.io/github/issues/abdhullah200/Xynraco)](https://github.com/abdhullah200/Xynraco/issues)

</div>

