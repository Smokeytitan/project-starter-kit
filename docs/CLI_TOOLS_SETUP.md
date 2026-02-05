# CLI Tools Setup Guide

Essential CLI tools for modern web development. Install these tools globally for all future projects.

## Table of Contents

- [Supabase CLI](#supabase-cli)
- [Vercel CLI](#vercel-cli)
- [Figma CLI (Figma API)](#figma-cli)
- [Playwright](#playwright)
- [Additional Recommended Tools](#additional-recommended-tools)

---

## Supabase CLI

The Supabase CLI enables local development, database migrations, and CI/CD workflows.

### Installation

**macOS (Homebrew):**
```bash
brew install supabase/tap/supabase
```

**npm (Cross-platform):**
```bash
npm install -g supabase
```

**Verify Installation:**
```bash
supabase --version
```

### Setup & Authentication

1. **Login to Supabase:**
```bash
supabase login
```

2. **Initialize in Project:**
```bash
supabase init
```

3. **Link to Remote Project:**
```bash
supabase link --project-ref your-project-ref
```

### Common Commands

```bash
# Start local Supabase (Docker required)
supabase start

# Stop local Supabase
supabase stop

# Create a new migration
supabase migration new migration_name

# Apply migrations
supabase db push

# Pull schema from remote
supabase db pull

# Generate TypeScript types
supabase gen types typescript --local > src/types/supabase.ts

# Check database differences
supabase db diff

# Reset local database
supabase db reset
```

### Project Structure

```
your-project/
├── supabase/
│   ├── config.toml
│   ├── migrations/
│   │   └── YYYYMMDDHHMMSS_your_migration.sql
│   ├── functions/
│   └── seed.sql
```

### Environment Variables

Create `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

---

## Vercel CLI

Deploy and manage Vercel projects from the command line.

### Installation

```bash
npm install -g vercel
```

**Verify Installation:**
```bash
vercel --version
```

### Setup & Authentication

```bash
# Login to Vercel
vercel login

# Link current directory to Vercel project
vercel link
```

### Common Commands

```bash
# Deploy to production
vercel --prod

# Deploy to preview
vercel

# List deployments
vercel list

# View deployment logs
vercel logs [deployment-url]

# Set environment variable
vercel env add VARIABLE_NAME

# Pull environment variables
vercel env pull .env.local

# Remove deployment
vercel remove [deployment-id]

# Open project in browser
vercel open

# Get project info
vercel inspect
```

### vercel.json Configuration

```json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "env": {
    "NEXT_PUBLIC_API_URL": "@api-url"
  },
  "regions": ["iad1"],
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "/api/:path*"
    }
  ]
}
```

### CI/CD Integration

Vercel automatically deploys on git push when connected to GitHub/GitLab/Bitbucket.

**Force deployment:**
```bash
vercel --prod --force
```

---

## Figma CLI (Figma API)

Figma doesn't have an official CLI, but you can use the Figma REST API with tools like `curl` or JavaScript/TypeScript.

### Setup

1. **Get Figma Personal Access Token:**
   - Go to [Figma Account Settings](https://www.figma.com/settings)
   - Scroll to "Personal Access Tokens"
   - Generate new token

2. **Store Token Securely:**
```bash
export FIGMA_TOKEN="your-figma-personal-access-token"
```

Add to `~/.zshrc` or `~/.bashrc`:
```bash
echo 'export FIGMA_TOKEN="your-token"' >> ~/.zshrc
```

### Using Figma API

**Get File Data:**
```bash
curl -H "X-FIGMA-TOKEN: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/:file_key"
```

**Export Images:**
```bash
curl -H "X-FIGMA-TOKEN: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/images/:file_key?ids=:node_ids&format=png"
```

### Figma Plugins for Developers

- **Figma to Code** - Export components as React/Vue/HTML
- **Design Tokens** - Extract design tokens (colors, typography, spacing)
- **Iconify** - Icon management

### Node.js Figma Integration

```bash
npm install figma-js
```

```javascript
import Figma from 'figma-js';

const client = Figma.Client({
  personalAccessToken: process.env.FIGMA_TOKEN
});

const file = await client.file('FILE_KEY');
console.log(file.data);
```

---

## Playwright

End-to-end testing framework for modern web apps.

### Installation

```bash
npm install -D @playwright/test
npx playwright install
```

### Initialize Playwright

```bash
npx playwright install
```

This installs browser binaries (Chromium, Firefox, WebKit).

### Configuration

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
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

### Common Commands

```bash
# Run all tests
npx playwright test

# Run in UI mode
npx playwright test --ui

# Run in headed mode (see browser)
npx playwright test --headed

# Run specific test file
npx playwright test tests/auth.spec.ts

# Debug tests
npx playwright test --debug

# Generate tests (record interactions)
npx playwright codegen http://localhost:3000

# View test report
npx playwright show-report

# Update snapshots
npx playwright test --update-snapshots
```

### Example Test

```typescript
import { test, expect } from '@playwright/test';

test('homepage loads correctly', async ({ page }) => {
  await page.goto('/');
  await expect(page.locator('h1')).toContainText('Welcome');
});

test('user can login', async ({ page }) => {
  await page.goto('/login');
  await page.fill('input[name="email"]', 'user@example.com');
  await page.fill('input[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/dashboard');
});
```

### Package.json Scripts

```json
{
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:report": "playwright show-report"
  }
}
```

---

## Additional Recommended Tools

### GitHub CLI

```bash
# Install
brew install gh

# Login
gh auth login

# Create PR
gh pr create --title "Feature" --body "Description"

# View issues
gh issue list
```

### Docker (Required for Supabase local)

```bash
# Install Docker Desktop from docker.com
# Or via Homebrew
brew install --cask docker
```

### pnpm (Fast package manager)

```bash
npm install -g pnpm

# Use in projects
pnpm install
pnpm dev
```

### Turbo (Monorepo build system)

```bash
npm install -g turbo

# Create turbo repo
npx create-turbo@latest
```

---

## Complete Setup Script

Save as `setup-dev-tools.sh`:

```bash
#!/bin/bash

echo "Installing dev tools..."

# Supabase CLI
brew install supabase/tap/supabase

# Vercel CLI
npm install -g vercel

# Playwright browsers
npx playwright install

# GitHub CLI
brew install gh

# Docker (if not installed)
if ! command -v docker &> /dev/null; then
    echo "Please install Docker Desktop manually from docker.com"
fi

# pnpm
npm install -g pnpm

echo "✅ Dev tools installed!"
echo "Run 'supabase login' and 'vercel login' to authenticate."
```

Make executable and run:
```bash
chmod +x setup-dev-tools.sh
./setup-dev-tools.sh
```

---

## Environment Variables Template

Create `.env.template` in all projects:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Vercel
VERCEL_TOKEN=
VERCEL_PROJECT_ID=
VERCEL_ORG_ID=

# Figma
FIGMA_TOKEN=

# Clerk (if using)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Database (if separate)
DATABASE_URL=

# API Keys
NEXT_PUBLIC_API_URL=
```

---

## VS Code Extensions

Recommended extensions for these tools:

- **Supabase**: Supabase SQL
- **Vercel**: Vercel
- **Playwright**: Playwright Test for VSCode
- **General**: Prettier, ESLint, Tailwind CSS IntelliSense

---

## Troubleshooting

### Supabase CLI Issues

**Docker not running:**
```bash
# Start Docker Desktop first
supabase start
```

**Port conflicts:**
```bash
# Check ports 54322 (PostgreSQL), 54323 (API), 54324 (Studio)
lsof -i :54322
```

### Vercel CLI Issues

**Authentication expired:**
```bash
vercel logout
vercel login
```

**Deployment stuck:**
```bash
vercel --force
```

### Playwright Issues

**Browsers not installed:**
```bash
npx playwright install --with-deps
```

**Tests timing out:**
```typescript
test.setTimeout(60000); // Increase timeout to 60s
```

---

## Quick Reference Card

| Tool | Install | Auth | Common Command |
|------|---------|------|----------------|
| Supabase | `brew install supabase` | `supabase login` | `supabase start` |
| Vercel | `npm i -g vercel` | `vercel login` | `vercel --prod` |
| Playwright | `npm i -D @playwright/test` | N/A | `npx playwright test` |
| Figma | API Token | Account Settings | REST API |

---

## Next Steps

1. Install all CLI tools
2. Authenticate with each service
3. Set up environment variables
4. Test each tool with a sample project
5. Configure CI/CD pipelines

Refer to individual tool documentation for advanced usage:
- [Supabase Docs](https://supabase.com/docs/reference/cli)
- [Vercel Docs](https://vercel.com/docs/cli)
- [Playwright Docs](https://playwright.dev)
- [Figma API Docs](https://www.figma.com/developers/api)
