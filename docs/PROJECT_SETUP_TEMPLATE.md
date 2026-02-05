# Project Setup Template

Complete step-by-step guide for setting up a new project with all standard tooling.

## Pre-Setup Checklist

- [ ] Node.js installed (v20+)
- [ ] Git installed and configured
- [ ] GitHub account set up
- [ ] Supabase account created
- [ ] Vercel account created
- [ ] Clerk account created (or NextAuth alternative)

## Table of Contents

1. [Project Initialization](#1-project-initialization)
2. [Git Setup](#2-git-setup)
3. [Install Dependencies](#3-install-dependencies)
4. [Environment Variables](#4-environment-variables)
5. [Database Setup (Supabase)](#5-database-setup-supabase)
6. [Authentication Setup](#6-authentication-setup)
7. [UI Components](#7-ui-components)
8. [Testing Setup](#8-testing-setup)
9. [Deployment](#9-deployment)
10. [CI/CD](#10-cicd)

---

## 1. Project Initialization

### Option A: Next.js (Recommended)

```bash
npx create-next-app@latest my-project \
  --typescript \
  --tailwind \
  --app \
  --import-alias "@/*"

cd my-project
```

**Answer prompts:**
- TypeScript: Yes
- ESLint: Yes
- Tailwind CSS: Yes
- `src/` directory: Yes
- App Router: Yes
- Import alias: Yes (@/*)

### Option B: Vite + React

```bash
npm create vite@latest my-project -- --template react-ts
cd my-project
npm install
```

**Install React Router:**
```bash
npm install react-router-dom
npm install -D @types/react-router-dom
```

---

## 2. Git Setup

### Initialize Repository

```bash
git init
git add .
git commit -m "Initial commit"
```

### Create GitHub Repository

**Option 1: GitHub CLI (Recommended)**
```bash
gh repo create my-project --public --source=. --remote=origin
git push -u origin main
```

**Option 2: Manual**
1. Go to [GitHub](https://github.com/new)
2. Create new repository
3. Follow instructions to push existing repo

```bash
git remote add origin https://github.com/yourusername/my-project.git
git branch -M main
git push -u origin main
```

### Create .gitignore

Ensure `.gitignore` includes:
```
# dependencies
node_modules/
.pnp/
.pnp.js

# testing
/coverage
playwright-report/
test-results/

# next.js / vite
.next/
out/
dist/
build/

# environment variables
.env
.env.local
.env.*.local

# vercel
.vercel

# supabase
.supabase/

# misc
.DS_Store
*.log
*.tsbuildinfo
.vscode/
.idea/
```

---

## 3. Install Dependencies

### Core Dependencies

```bash
# Authentication (choose one)
npm install @clerk/nextjs          # Clerk for Next.js
# OR
npm install @clerk/clerk-react     # Clerk for Vite
# OR
npm install next-auth @auth/prisma-adapter  # NextAuth

# Database
npm install @supabase/supabase-js

# UI Components
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu
npm install @radix-ui/react-select @radix-ui/react-slot @radix-ui/react-toast
npm install class-variance-authority clsx tailwind-merge tailwindcss-animate

# Icons
npm install lucide-react

# Forms & Validation
npm install react-hook-form zod

# Charts (if needed)
npm install recharts

# HTTP Client
npm install axios

# Date utilities
npm install date-fns

# Utilities
npm install crypto-js
npm install -D @types/crypto-js
```

### Dev Dependencies

```bash
# Testing
npm install -D @playwright/test
npx playwright install

# Linting (if not installed)
npm install -D eslint @eslint/js
npm install -D eslint-plugin-react-hooks eslint-plugin-react-refresh

# Vercel CLI
npm install -D vercel
```

### Update package.json Scripts

Add to `package.json`:
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:report": "playwright show-report"
  }
}
```

---

## 4. Environment Variables

### Create Environment Files

```bash
touch .env.local
touch .env.template
```

### .env.template (Commit this)

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here

# Clerk (or NextAuth)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Vercel
VERCEL_TOKEN=your-vercel-token
VERCEL_PROJECT_ID=prj_xxx
VERCEL_ORG_ID=team_xxx

# API URLs
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### .env.local (Do NOT commit)

Copy from `.env.template` and fill in real values.

```bash
cp .env.template .env.local
```

---

## 5. Database Setup (Supabase)

### 5.1 Create Supabase Project

1. Go to [Supabase](https://supabase.com/dashboard)
2. Click "New Project"
3. Choose organization
4. Set project name, database password, region
5. Wait for provisioning (~2 minutes)

### 5.2 Get API Keys

1. Go to Project Settings → API
2. Copy:
   - Project URL
   - `anon` public key
   - `service_role` secret key

Add to `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 5.3 Initialize Supabase CLI

```bash
npx supabase login
npx supabase init
npx supabase link --project-ref <your-project-ref>
```

**Project ref** is in URL: `https://<project-ref>.supabase.co`

### 5.4 Create Initial Schema

Create `supabase/migrations/20240101000000_initial_schema.sql`:

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- Example: Users table
create table public.users (
  id uuid primary key default uuid_generate_v4(),
  email text unique not null,
  name text,
  created_at timestamp with time zone default now(),
  updated_at timestamp with time zone default now()
);

-- Enable Row Level Security
alter table public.users enable row level security;

-- Create policies
create policy "Users can view their own data"
  on public.users
  for select
  using (auth.uid() = id);

create policy "Users can update their own data"
  on public.users
  for update
  using (auth.uid() = id);
```

**Apply migration:**
```bash
npx supabase db push
```

### 5.5 Generate TypeScript Types

```bash
npx supabase gen types typescript --local > src/types/supabase.ts
```

### 5.6 Create Supabase Client

Create `src/lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js';
import type { Database } from '@/types/supabase';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey);
```

---

## 6. Authentication Setup

### Option A: Clerk (Recommended)

#### 6.1 Create Clerk App

1. Go to [Clerk Dashboard](https://dashboard.clerk.com/)
2. Click "Add Application"
3. Choose application name and sign-in options
4. Get API keys from API Keys page

#### 6.2 Install Clerk

Already installed in step 3.

#### 6.3 Configure Middleware

Create `src/middleware.ts`:

```typescript
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isPublicRoute = createRouteMatcher(['/sign-in(.*)', '/sign-up(.*)']);

export default clerkMiddleware((auth, request) => {
  if (!isPublicRoute(request)) {
    auth().protect();
  }
});

export const config = {
  matcher: [
    // Skip Next.js internals and static files
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    // Always run for API routes
    '/(api|trpc)(.*)',
  ],
};
```

#### 6.4 Wrap App with ClerkProvider

In `src/app/layout.tsx`:

```typescript
import { ClerkProvider } from '@clerk/nextjs';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body>{children}</body>
      </html>
    </ClerkProvider>
  );
}
```

#### 6.5 Create Sign In/Up Pages

See [Clerk Docs](https://clerk.com/docs/quickstarts/nextjs) for complete setup.

### Option B: NextAuth

See [NextAuth Docs](https://next-auth.js.org/getting-started/example) for setup.

---

## 7. UI Components

### 7.1 Install Shadcn/ui

```bash
npx shadcn-ui@latest init
```

**Answer prompts:**
- Style: Default
- Base color: Slate
- CSS variables: Yes

### 7.2 Add Components

```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add dropdown-menu
npx shadcn-ui@latest add input
npx shadcn-ui@latest add label
npx shadcn-ui@latest add select
npx shadcn-ui@latest add toast
```

### 7.3 Create Utility Function

Already created at `src/lib/utils.ts` by shadcn init.

---

## 8. Testing Setup

### 8.1 Configure Playwright

Create `playwright.config.ts`:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

### 8.2 Create Test Directory

```bash
mkdir tests
touch tests/example.spec.ts
```

**Example test:**
```typescript
import { test, expect } from '@playwright/test';

test('homepage loads correctly', async ({ page }) => {
  await page.goto('/');
  await expect(page.locator('h1')).toBeVisible();
});
```

### 8.3 Run Tests

```bash
npm run test
npm run test:ui  # Interactive UI mode
```

---

## 9. Deployment

### 9.1 Deploy to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Deploy to production
vercel --prod
```

### 9.2 Set Environment Variables

```bash
vercel env add NEXT_PUBLIC_SUPABASE_URL
vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY
vercel env add SUPABASE_SERVICE_ROLE_KEY
vercel env add NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
vercel env add CLERK_SECRET_KEY
```

Or add via Vercel Dashboard → Settings → Environment Variables

### 9.3 Connect to GitHub

Vercel will auto-deploy on push if connected to GitHub:

1. Go to Vercel Dashboard
2. Import Project
3. Select GitHub repository
4. Configure & Deploy

---

## 10. CI/CD

### 10.1 GitHub Actions for Playwright

Create `.github/workflows/playwright.yml`:

```yaml
name: Playwright Tests
on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright Browsers
        run: npx playwright install --with-deps
      - name: Run Playwright tests
        run: npm run test
        env:
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

### 10.2 Add Secrets to GitHub

1. Go to GitHub repo → Settings → Secrets and variables → Actions
2. Add secrets:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `CLERK_SECRET_KEY`

---

## Quick Start Script

Save as `setup-project.sh`:

```bash
#!/bin/bash

echo "🚀 Project Setup Script"

# 1. Create Next.js app
npx create-next-app@latest $1 --typescript --tailwind --app
cd $1

# 2. Install dependencies
echo "📦 Installing dependencies..."
npm install @clerk/nextjs @supabase/supabase-js
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-select @radix-ui/react-slot @radix-ui/react-toast
npm install class-variance-authority clsx tailwind-merge tailwindcss-animate
npm install lucide-react recharts axios date-fns react-hook-form zod
npm install -D @playwright/test

# 3. Initialize Playwright
npx playwright install

# 4. Initialize Supabase
npx supabase init

# 5. Create env template
cat > .env.template << 'EOF'
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EOF

cp .env.template .env.local

# 6. Git init
git init
git add .
git commit -m "Initial commit"

echo "✅ Setup complete! Next steps:"
echo "1. Fill in .env.local with your API keys"
echo "2. Create Supabase project and link: npx supabase link"
echo "3. Create Clerk app and add keys"
echo "4. Deploy to Vercel: vercel"
```

**Usage:**
```bash
chmod +x setup-project.sh
./setup-project.sh my-new-project
```

---

## Checklist

Use this checklist for every new project:

- [ ] Project initialized (Next.js or Vite)
- [ ] Git repository created and pushed to GitHub
- [ ] Dependencies installed
- [ ] Environment variables configured
- [ ] Supabase project created and linked
- [ ] Database schema created and migrated
- [ ] TypeScript types generated for Supabase
- [ ] Authentication setup (Clerk or NextAuth)
- [ ] UI components installed (Shadcn/ui)
- [ ] Playwright configured and test written
- [ ] Deployed to Vercel
- [ ] Environment variables set in Vercel
- [ ] CI/CD pipeline configured (GitHub Actions)
- [ ] Domain configured (if applicable)

---

## Next Steps

After setup is complete:

1. Read [Standard Dependencies](./STANDARD_DEPENDENCIES.md) for reference
2. Check [CLI Tools Setup](./CLI_TOOLS_SETUP.md) for tool usage
3. Review [Deployment Guide](./DEPLOYMENT_GUIDE.md) for production best practices
4. Set up [Testing Standards](./AUTOMATED_TESTING_GUIDE.md)

---

## Troubleshooting

### Common Issues

**Port 3000 already in use:**
```bash
lsof -ti:3000 | xargs kill -9
```

**Supabase CLI not found:**
```bash
npm install -g supabase
```

**Playwright browsers not installed:**
```bash
npx playwright install --with-deps
```

**TypeScript errors after install:**
```bash
rm -rf node_modules package-lock.json
npm install
```

---

For more help, see individual tool documentation or project READMEs.
