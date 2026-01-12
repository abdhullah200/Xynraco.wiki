## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Features](#features)
4. [Getting Started](#getting-started)
5. [Project Structure](#project-structure)
6. [Core Modules](#core-modules)
7. [API Documentation](#api-documentation)
8. [Database Schema](#database-schema)
9. [Authentication](#authentication)
10. [Dashboard Features](#dashboard-features)
11. [Playground Editor](#playground-editor)
12. [Development Guide](#development-guide)
13. [Deployment](#deployment)
14. [Contributing](#contributing)
15. [Troubleshooting](#troubleshooting)

---

## Project Overview

**Xynraco** is a modern, browser-based IDE (Integrated Development Environment) designed for developers who want to code anywhere, anytime, without setup.

### Key Highlights
- ✨ **Web-based IDE** - No installation required
- 🚀 **WebContainers** - Run code directly in the browser
- 🧠 **AI-Powered** - Code suggestions via Ollama
- 🧩 **30+ Templates** - Pre-built project starters
- 🔐 **Secure Auth** - NextAuth.js with GitHub OAuth
- 📊 **Project Management** - Full dashboard with playgrounds
- 💻 **Real Terminal** - Integrated xterm terminal

### Technology Stack
- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Database**: MongoDB with Prisma ORM
- **Auth**: NextAuth.js with GitHub provider
- **Editor**: Monaco Editor
- **Runtime**: WebContainers API
- **AI**: Ollama integration
- **State**: React hooks, context providers

---

## Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────┐
│                   Xynraco Platform                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │          Next.js Frontend (React 19)         │   │
│  │  ┌──────────┬────────────┬──────┬──────────┐ │   │
│  │  │Dashboard │ Playground │ Auth │   Home   │ │   │
│  │  └──────────┴────────────┴──────┴──────────┘ │   │
│  └──────────────────────────────────────────────┘   │
│                        ↓                            │
│  ┌──────────────────────────────────────────────┐   │
│  │       Next.js API Routes & Server Actions    │   │
│  │  ┌─────────┬──────────┬────────────┬───────┐ │   │
│  │  │ Auth    │ GitHub   │ Playground │ AI    │ │   │
│  │  └─────────┴──────────┴────────────┴───────┘ │   │
│  └──────────────────────────────────────────────┘   │
│                        ↓                            │
│  ┌────────────────────────────────────────────────┐ │
│  │    External Services & Databases               │ │
│  │  ┌─────────┬──────────┬─────────┬────────────┐ │ │
│  │  │ MongoDB │ GitHub   │ Ollama  │WebContainer│ │ │
│  │  │         │  OAuth   │  (AI)   │            │ │ │
│  │  └─────────┴──────────┴─────────┴────────────┘ │ │
│  └────────────────────────────────────────────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Request Flow

1. **User Authentication** → NextAuth.js → GitHub OAuth
2. **Project Creation** → Server Action → Database
3. **Code Editing** → Monaco Editor → WebContainer Runtime
4. **AI Assistance** → Local Ollama Instance
5. **Terminal** → xterm.js → WebContainer Shell

---

## Features

### ✅ Implemented Features

#### 1. **Authentication System**
- GitHub OAuth integration
- NextAuth.js session management
- Secure user accounts
- Avatar and profile management

#### 2. **Dashboard**
- Project management interface
- Create, edit, delete projects
- Star/favorite projects
- Filter by tabs (All, Starred, Starter Playgrounds)
- Recent projects sidebar
- Connected GitHub repositories

#### 3. **Project Templates**
- 30+ starter templates including:
  - React, Vue, Angular
  - Next.js, Nuxt.js
  - Express, Hono, Flask
  - Static sites, GraphQL servers
  - And many more...

#### 4. **GitHub Integration**
- Connect GitHub repositories
- Open repositories in editor
- Clone and manage repos

#### 5. **UI Components**
- Full shadcn/ui component library
- Responsive design
- Dark/Light theme support
- Accessibility features

### 🚧 In Progress Features

- **Theme Support in Playground** - Add multiple editor themes (Dark, Light, High Contrast)
- **AI Chat Panel Fixes** - Minor UI and functionality improvements
- **File Type Icons** - Display icons for different file types (React, TypeScript, CSS, etc.)

---

## Getting Started

### Prerequisites
- Node.js 18+
- Git
- MongoDB instance
- GitHub OAuth App credentials
- (Optional) Ollama for AI features

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/xynraco.git
cd xynraco
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env.local
```

Edit `.env.local` with:
```env
DATABASE_URL=mongodb://...
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_secret_key_here
GITHUB_ID=your_github_oauth_id
GITHUB_SECRET=your_github_oauth_secret
OLLAMA_API_URL=http://localhost:11434
```

4. **Set up database**
```bash
npx prisma db push
npx prisma generate
```

5. **Start development server**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production
```bash
npm run build
npm start
```

---

## Project Structure

### Directory Layout

```
xynraco/
├── app/                              # Next.js App Router
│   ├── (auth)/                       # Auth pages (login, register)
│   │   └── auth/
│   ├── (root)/                       # Main layout wrapper
│   │   ├── layout.tsx
│   │   └── page.tsx                  # Home page
│   ├── api/                          # API routes
│   │   ├── auth/                     # NextAuth configuration
│   │   ├── chat/                     # Chat API
│   │   ├── code-suggestion/          # AI suggestions
│   │   ├── github/                   # GitHub OAuth
│   │   └── template/                 # Template APIs
│   ├── dashboard/                    # Dashboard
│   │   ├── layout.tsx                # Dashboard layout
│   │   └── page.tsx                  # Dashboard main
│   └── playground/                   # Code editor
│       ├── [id]/
│       │   └── page.tsx              # Editor page
│
├── components/                       # React Components
│   ├── modal/                        # Modal dialogs
│   │   ├── github-connect-modal.tsx
│   │   └── template-selector-modal.tsx
│   ├── providers/                    # Context providers
│   │   ├── session-provider.tsx      # NextAuth provider
│   │   └── theme-provider.tsx        # Theme context
│   └── ui/                           # shadcn/ui components
│       ├── accordion.tsx
│       ├── button.tsx
│       ├── card.tsx
│       ├── dialog.tsx
│       ├── dropdown-menu.tsx
│       ├── tabs.tsx
│       └── ... (30+ components)
│
├── features/                         # Feature modules
│   ├── ai/                           # AI integration
│   │   ├── actions.ts
│   │   └── components/
│   ├── ai-chat/                      # Chat interface
│   ├── auth/                         # Auth logic
│   │   ├── actions.ts
│   │   └── providers.tsx
│   ├── dashboard/                    # Dashboard features
│   │   ├── action/                   # Server actions
│   │   ├── components/
│   │   │   ├── add-new-button.tsx
│   │   │   ├── project-table.tsx
│   │   │   ├── connected-repos.tsx
│   │   │   ├── dashboard-sidebar.tsx
│   │   │   └── dashboard-with-tabs.tsx
│   │   ├── types.ts
│   │   └── action/
│   │       ├── index.ts
│   │       └── github-actions.ts
│   ├── home/                         # Home page features
│   ├── playground/                   # Editor features
│   │   ├── actions.ts
│   │   └── components/
│   └── WebContainers/                # WebContainer runtime
│       ├── hooks/
│       └── utils/
│
├── hooks/                            # Custom React hooks
│   └── use-mobile.ts
│
├── lib/                              # Utilities & helpers
│   ├── db.ts                         # Prisma client
│   ├── utils.ts                      # Utility functions
│   ├── template.ts                   # Template utilities
│   └── generated/                    # Generated types
│
├── prisma/                           # Database
│   └── schema.prisma                 # Database schema
│
├── public/                           # Static files
│   └── vibracode-starters/           # 30+ project templates
│       ├── react/
│       ├── vue/
│       ├── angular/
│       ├── nextjs/
│       ├── express/
│       └── ... (many more)
│
├── middleware.ts                     # NextAuth middleware
├── auth.ts                           # NextAuth config
├── auth.config.ts                    # Auth providers
├── routes.ts                         # Protected routes
├── tsconfig.json                     # TypeScript config
├── tailwind.config.ts                # Tailwind config
└── prisma.config.ts                  # Prisma config
```

---

## Core Modules

### 1. Authentication Module

**Location**: `features/auth`, `app/api/auth`

**Key Files**:
- `auth.ts` - NextAuth configuration
- `auth.config.ts` - Provider setup
- `middleware.ts` - Auth middleware

**Functions**:
```typescript
// Get current session
const session = await auth();

// Get user from session
const userId = session?.user?.id;

// Protected routes via middleware
```

### 2. Dashboard Module

**Location**: `features/dashboard`

**Key Features**:
- Project CRUD operations
- Star/favorite management
- GitHub repository integration
- Project filtering and search

**Main Components**:
- `dashboard-with-tabs.tsx` - Tab interface (All, Starred, Starters)
- `project-table.tsx` - Projects table with actions
- `connected-repos.tsx` - GitHub repos display
- `dashboard-sidebar.tsx` - Navigation sidebar

**Server Actions** (`features/dashboard/action/index.ts`):
```typescript
export const createPlayground()       // Create new project
export const getAllPlaygroundForUser() // Fetch user projects
export const editPlaygroundById()      // Update project
export const deletePlaygroundById()    // Delete project
export const duplicateProjectById()    // Clone project
export const toggleStarPlayground()    // Star/unstar
```

### 3. Playground Module

**Location**: `features/playground`

**Features**:
- Code editor (Monaco)
- File system
- Terminal
- Preview
- Code execution

### 4. AI Module

**Location**: `features/ai`

**Features**:
- Code suggestions
- AI-powered completions
- Ollama integration

### 5. WebContainers Module

**Location**: `features/WebContainers`

**Features**:
- Runtime environment
- File operations
- Process execution
- Terminal emulation

---

## API Documentation

### Authentication Endpoints

#### `POST /api/auth/signin`
Sign in with GitHub
```bash
curl -X POST http://localhost:3000/api/auth/signin
```

#### `POST /api/auth/signout`
Sign out user
```bash
curl -X POST http://localhost:3000/api/auth/signout
```

#### `GET /api/auth/session`
Get current session
```bash
curl http://localhost:3000/api/auth/session
```

### Playground Endpoints

#### `POST /api/playground`
Create new playground (Server Action)
```typescript
const result = await createPlayground({
  title: "My Project",
  template: "REACT",
  description: "A React app",
  userId: "user-id"
});
```

#### `GET /api/playground/[id]`
Get playground details (Server Action)
```typescript
const playground = await getPlaygroundById(id);
```

#### `PUT /api/playground/[id]`
Update playground (Server Action)
```typescript
await editPlaygroundById(id, {
  title: "Updated Title",
  description: "New description"
});
```

#### `DELETE /api/playground/[id]`
Delete playground (Server Action)
```typescript
await deletePlaygroundById(id);
```

#### `POST /api/playground/[id]/duplicate`
Duplicate playground (Server Action)
```typescript
await duplicateProjectById(id);
```

#### `POST /api/playground/[id]/star`
Toggle star status (Server Action)
```typescript
await toggleStarPlayground(playgroundId);
```

### GitHub Endpoints

#### `GET /api/github/connect`
Get GitHub connected repositories
```bash
curl http://localhost:3000/api/github/connect
```

#### `POST /api/github/connect`
Connect GitHub repository
```bash
curl -X POST http://localhost:3000/api/github/connect \
  -H "Content-Type: application/json" \
  -d '{"repoId": "repo-id"}'
```

#### `DELETE /api/github/connect`
Disconnect repository
```bash
curl -X DELETE "http://localhost:3000/api/github/connect?repoId=repo-id"
```

---

## Database Schema

### User Model
```prisma
model User {
  id                        String
  name                      String?
  email                     String @unique
  image                     String?
  role                      UserRole @default(USER)
  accounts                  Account[]
  starMarks                 StarMark[]
  staredPlayground          Playground[]
  connectedRepositories     GitHubRepository[]
  createdAt                 DateTime @default(now())
  updatedAt                 DateTime @updatedAt
}
```

### Playground Model
```prisma
model Playground {
  id                String
  title             String
  description       String?
  template          Templates @default(REACT)
  starmarks         StarMark[]
  userId            String
  user              User @relation(fields: [userId])
  templateFiles     TemplateFile[]
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
}
```

### StarMark Model
```prisma
model StarMark {
  id             String
  userId         String
  playgroundId   String
  isMarked       Boolean
  createdAt      DateTime @default(now())
  user           User @relation(fields: [userId])
  playground     Playground @relation(fields: [playgroundId])
  @@unique([userId, playgroundId])
}
```

### GitHubRepository Model
```prisma
model GitHubRepository {
  id                String
  userId            String
  repoId            String
  repoName          String
  fullName          String
  owner             String
  description       String?
  url               String
  defaultBranch     String
  isPrivate         Boolean
  cloneUrl          String
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
  user              User @relation(fields: [userId])
  @@unique([userId, repoId])
}
```

### Templates Enum
```prisma
enum Templates {
  REACT
  NEXTJS
  EXPRESS
  VUE
  HONO
  ANGULAR
}
```

---

## Authentication

### NextAuth Setup

**File**: `auth.ts`

```typescript
export const { handlers, auth } = NextAuth({
  adapter: PrismaAdapter(db),
  providers: [
    GitHub({
      clientId: process.env.GITHUB_ID,
      clientSecret: process.env.GITHUB_SECRET,
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.id = user.id;
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.id;
      return session;
    },
  },
});
```

### Protected Routes

**File**: `middleware.ts`

Routes protected by auth middleware:
- `/dashboard` - Dashboard
- `/playground` - Editor
- `/settings` - Settings

Public routes:
- `/` - Home
- `/api/auth/*` - Auth endpoints

### Using Auth in Components

```typescript
// Server Component
import { auth } from "@/auth";

export default async function Dashboard() {
  const session = await auth();
  const userId = session?.user?.id;
  // ...
}

// Client Component
import { useSession } from "next-auth/react";

export default function Profile() {
  const { data: session } = useSession();
  return <div>{session?.user?.name}</div>;
}
```

---

## Dashboard Features

### 1. Project Management

#### Create New Project
- Click "Add New" button
- Select template (React, Vue, Next.js, etc.)
- Enter title and description
- Confirm creation

**Server Action**:
```typescript
const playground = await createPlayground({
  title: "My App",
  template: "REACT",
  description: "A React application",
  userId: session.user.id
});
```

#### Edit Project
- Click three-dot menu
- Select "Edit Project"
- Update title/description
- Save changes

**Server Action**:
```typescript
await editPlaygroundById(projectId, {
  title: "New Title",
  description: "New description"
});
```

#### Delete Project
- Click three-dot menu
- Select "Delete Project"
- Confirm deletion

**Server Action**:
```typescript
await deletePlaygroundById(projectId);
```

#### Duplicate Project
- Click three-dot menu
- Select "Duplicate"
- Creates copy with "(Copy)" suffix

**Server Action**:
```typescript
await duplicateProjectById(projectId);
```

### 2. Favorites/Starring

**Toggle Favorite**:
```typescript
await toggleStarPlayground(playgroundId);
```

**Filter View**:
- Click "Starred" tab to show only favorites
- Shows projects with `StarMark.isMarked = true`

### 3. GitHub Integration

#### Connect Repository
- Click "Add Repo" button
- Authenticate with GitHub
- Repository appears in "Connected Repositories"

#### Open Repository
- Click "Open in Editor" on any repo
- Creates new playground from repo
- Ready for editing

#### Disconnect Repository
- Click delete icon on repo card
- Confirm disconnection

---

## Playground Editor

### Features

1. **Monaco Editor**
   - Syntax highlighting
   - IntelliSense
   - Multi-language support
   - Keyboard shortcuts

2. **File Explorer**
   - Create files/folders
   - Delete/rename operations
   - Directory tree view

3. **Terminal**
   - xterm.js integration
   - Run commands
   - Install dependencies
   - Build projects

4. **Preview**
   - Live preview
   - WebContainer runtime
   - Real-time updates

5. **AI Assistance** (In Progress)
   - Code suggestions
   - Completions
   - Explanations

### Usage

1. **Open Project**: Click project in dashboard
2. **Edit Code**: Click files to edit in Monaco
3. **Run Code**: Use terminal to execute
4. **Preview**: View live output
5. **Save/Sync**: Auto-saves to database

---

## Development Guide

### Adding New Features

#### 1. Create Server Action
```typescript
// features/my-feature/action/index.ts
"use server";

import { auth } from "@/auth";
import { db } from "@/lib/db";

export const myAction = async (data: MyData) => {
  const session = await auth();
  if (!session?.user?.id) throw new Error("Unauthorized");
  
  // Perform action
  const result = await db.model.create({...});
  
  revalidatePath("/my-page");
  return result;
};
```

#### 2. Create Component
```typescript
// features/my-feature/components/my-component.tsx
"use client";

import { myAction } from "../action";
import { toast } from "sonner";

export default function MyComponent() {
  const handleClick = async () => {
    try {
      await myAction({ /* data */ });
      toast.success("Success!");
    } catch (error) {
      toast.error("Error!");
    }
  };

  return <button onClick={handleClick}>Action</button>;
}
```

#### 3. Add to Database Schema
```prisma
// prisma/schema.prisma
model MyModel {
  id        String @id @default(cuid())
  userId    String
  data      String
  user      User @relation(fields: [userId])
  
  @@unique([userId, data])
}
```

#### 4. Run Migration
```bash
npx prisma migrate dev --name add_my_model
```

### Code Standards

- **TypeScript**: Use strict type checking
- **Components**: Functional components with hooks
- **Naming**: camelCase for functions, PascalCase for components
- **Imports**: Group by type (React, third-party, local)
- **Comments**: JSDoc for functions
- **Testing**: Write tests for critical functions

### Common Tasks

#### Add New API Endpoint
```typescript
// app/api/my-endpoint/route.ts
export async function POST(request: Request) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  
  const data = await request.json();
  // Process request
  
  return NextResponse.json({ success: true });
}
```

#### Add New Page
```typescript
// app/my-page/page.tsx
export default function MyPage() {
  return (
    <div>
      <h1>My Page</h1>
      {/* Content */}
    </div>
  );
}
```

#### Add New Component
```typescript
// components/my-component.tsx
interface MyComponentProps {
  title: string;
  onClick?: () => void;
}

export function MyComponent({ title, onClick }: MyComponentProps) {
  return <button onClick={onClick}>{title}</button>;
}
```

---

## Deployment

### Prerequisites
- Vercel account or hosting provider
- MongoDB Atlas instance
- GitHub OAuth App
- Ollama server (optional)

### Deploy to Vercel

1. **Push to GitHub**
```bash
git push origin main
```

2. **Connect Repository**
- Go to [vercel.com](https://vercel.com)
- Click "New Project"
- Select repository
- Configure project

3. **Set Environment Variables**
- `DATABASE_URL` - MongoDB connection string
- `NEXTAUTH_URL` - https://your-domain.com
- `NEXTAUTH_SECRET` - Generate with `openssl rand -base64 32`
- `GITHUB_ID` - GitHub OAuth ID
- `GITHUB_SECRET` - GitHub OAuth Secret
- `OLLAMA_API_URL` - Ollama server URL

4. **Deploy**
- Click "Deploy"
- Wait for build to complete
- Test on production domain

### Environment Setup

**.env.local** (Development)
```env
DATABASE_URL=mongodb+srv://user:pass@cluster.mongodb.net/xynraco
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_secret_key
GITHUB_ID=your_github_id
GITHUB_SECRET=your_github_secret
OLLAMA_API_URL=http://localhost:11434
```

**.env.production** (Production)
```env
DATABASE_URL=mongodb+srv://user:pass@cluster.mongodb.net/xynraco
NEXTAUTH_URL=https://xynraco.com
NEXTAUTH_SECRET=prod_secret_key
GITHUB_ID=your_github_id
GITHUB_SECRET=your_github_secret
OLLAMA_API_URL=https://ollama.your-domain.com
```

---

## Contributing

### Getting Started

1. Fork repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes
4. Commit: `git commit -am 'Add feature'`
5. Push: `git push origin feature/my-feature`
6. Create Pull Request

### Pull Request Guidelines

- Clear description of changes
- Reference issues if applicable
- Test thoroughly
- Update documentation
- Follow code standards

### Issue Template

```markdown
## Description
Brief description of the issue

## Steps to Reproduce
1. Step one
2. Step two

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots
If applicable
```

### Feature Request Template

```markdown
## Feature Description
Clear description of feature

## Why is this needed?
Use cases and benefits

## Implementation Ideas
Suggestions for how to implement
```

---

## Troubleshooting

### Common Issues

#### 1. Database Connection Error
```
Error: Can't reach database server
```

**Solution**:
- Check `DATABASE_URL` is correct
- Ensure MongoDB is running
- Verify IP whitelist in MongoDB Atlas
- Check network connectivity

#### 2. Authentication Not Working
```
Error: GITHUB_ID or GITHUB_SECRET not provided
```

**Solution**:
- Verify `.env.local` has correct values
- Restart dev server
- Check GitHub OAuth app settings
- Ensure `NEXTAUTH_SECRET` is set

#### 3. WebContainer Not Loading
```
Error: WebContainer initialization failed
```

**Solution**:
- Check browser compatibility (Chrome/Firefox/Safari)
- Clear browser cache
- Check network tab for blocked requests
- Verify WebContainer API is loaded

#### 4. Prisma Generate Failed
```
Error: Failed to generate Prisma client
```

**Solution**:
```bash
rm -rf node_modules
npm install
npx prisma generate
npx prisma db push
```

#### 5. Next.js Build Failed
```
Error: Build failed
```

**Solution**:
```bash
npm run build -- --verbose
npm run lint
```

### Debug Mode

Enable debug logging:
```env
DEBUG=xynraco:*
LOG_LEVEL=debug
```

### Getting Help

- Check GitHub Issues
- Review documentation
- Ask in discussions
- File detailed bug report

---

## Performance Optimization

### Frontend Optimization
- Code splitting with Next.js
- Image optimization
- Lazy loading components
- Caching strategies

### Database Optimization
- Proper indexing in MongoDB
- Query optimization
- Connection pooling
- Caching layer

### Build Optimization
- Turbopack for faster builds
- Tree shaking unused code
- Minification
- Bundle analysis

---

## Security

### Best Practices
- Keep dependencies updated
- Use environment variables for secrets
- Validate user input
- Implement CSRF protection
- Use HTTPS only
- Secure headers

### Data Protection
- Password hashing (via NextAuth)
- Secure session management
- Rate limiting
- Input sanitization
- Output encoding

---

## Monitoring & Analytics

### Health Checks
- Uptime monitoring
- Error tracking
- Performance monitoring
- User analytics

### Logging
- Server logs
- Client errors
- Database queries
- API requests

---

## Roadmap

### Phase 1 (Nearly Complete) ✅
- ✅ Authentication
- ✅ Dashboard with project management
- ✅ Templates (30+ starters)
- ✅ GitHub Integration
- ✅ Project filtering (All, Starred, Starters)
- ✅ Recent projects sidebar
- 🚧 **Themes for Playground** (in progress)
- 🚧 **File Type Icons** (in progress)
- 🚧 **AI Chat Fixes** (in progress)

### Phase 2 (Next)
- WebContainer runtime
- Terminal integration
- Code execution
- File system operations
- Theme customization

### Phase 3 (Future)
- AI code suggestions
- Real-time collaboration
- Performance optimization
- Mobile support
