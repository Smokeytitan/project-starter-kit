# Project Starter Kit

A comprehensive starter kit with documentation, templates, and tooling setup for all future web development projects.

## What's Included

This starter kit contains:

- **Documentation**: Best practices, setup guides, and reference materials
- **Templates**: Pre-configured package.json files and environment variable templates
- **Workflows**: GitHub Actions and CI/CD configurations
- **CLI Tools Setup**: Installation and configuration guides for essential development tools

## Directory Structure

```
project-starter-kit/
├── docs/
│   ├── CLI_TOOLS_SETUP.md           # Supabase, Vercel, Figma, Playwright setup
│   ├── STANDARD_DEPENDENCIES.md     # Common dependencies reference
│   ├── PROJECT_SETUP_TEMPLATE.md    # Step-by-step new project guide
│   ├── DEPLOYMENT_GUIDE.md          # Production deployment best practices
│   ├── DEPLOYMENT_CHECKLIST.md      # Pre-deployment checklist
│   ├── AUTOMATED_TESTING_GUIDE.md   # Playwright testing patterns
│   ├── SUPABASE_MIGRATION.md        # Database migration guide
│   └── SUPABASE_DATABASE_SETUP.md   # Initial database configuration
├── templates/
│   ├── package.json.nextjs-full     # Next.js + all dependencies
│   ├── package.json.vite-react      # Vite + React template
│   └── .env.template                # Environment variables template
├── workflows/
│   └── (GitHub Actions workflows)
└── README.md (this file)
```

## Quick Start

### 1. Install CLI Tools

All essential CLI tools you'll need:

```bash
# Supabase CLI
brew install supabase/tap/supabase

# Vercel CLI
npm install -g vercel

# Playwright
npm install -D @playwright/test
npx playwright install

# GitHub CLI (optional)
brew install gh
```

See [CLI_TOOLS_SETUP.md](docs/CLI_TOOLS_SETUP.md) for detailed setup.

### 2. Start a New Project

Choose your framework:

#### Option A: Next.js (Recommended)

```bash
npx create-next-app@latest my-project --typescript --tailwind --app
cd my-project

# Copy template package.json dependencies
# See templates/package.json.nextjs-full for full list

# Install dependencies
npm install
```

#### Option B: Vite + React

```bash
npm create vite@latest my-project -- --template react-ts
cd my-project

# Copy template package.json dependencies
# See templates/package.json.vite-react for full list

# Install dependencies
npm install
```

See [PROJECT_SETUP_TEMPLATE.md](docs/PROJECT_SETUP_TEMPLATE.md) for complete setup guide.

### 3. Set Up Environment Variables

```bash
# Copy environment template
cp templates/.env.template .env.local

# Fill in your API keys
# - Supabase: https://supabase.com/dashboard
# - Clerk: https://dashboard.clerk.com
# - Vercel: https://vercel.com/account/tokens
```

### 4. Initialize Database (Supabase)

```bash
# Login to Supabase
supabase login

# Initialize in project
supabase init

# Link to your Supabase project
supabase link --project-ref <your-project-ref>

# Create initial migration
supabase migration new initial_schema

# Apply migrations
supabase db push
```

### 5. Deploy

```bash
# Install Vercel CLI (if not already)
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

## Documentation

### Core Guides

1. **[CLI Tools Setup](docs/CLI_TOOLS_SETUP.md)**
   - Supabase CLI installation and commands
   - Vercel CLI deployment workflows
   - Figma API integration
   - Playwright testing setup
   - Additional development tools

2. **[Standard Dependencies](docs/STANDARD_DEPENDENCIES.md)**
   - Framework options (Next.js vs Vite)
   - Authentication (Clerk, NextAuth)
   - Database (Supabase, Prisma)
   - UI components (Shadcn/ui, Radix UI)
   - Testing, forms, charts, and utilities

3. **[Project Setup Template](docs/PROJECT_SETUP_TEMPLATE.md)**
   - Step-by-step new project initialization
   - Git and GitHub setup
   - Database schema creation
   - Authentication configuration
   - Testing and deployment

### Deployment & Operations

4. **[Deployment Guide](docs/DEPLOYMENT_GUIDE.md)**
   - Vercel deployment strategies
   - Environment variable management
   - CI/CD pipelines
   - Production best practices

5. **[Deployment Checklist](docs/DEPLOYMENT_CHECKLIST.md)**
   - Pre-deployment verification
   - Security checklist
   - Performance optimization
   - Post-deployment monitoring

### Database & Testing

6. **[Supabase Migration](docs/SUPABASE_MIGRATION.md)**
   - Migration best practices
   - Schema versioning
   - Data migration strategies

7. **[Supabase Database Setup](docs/SUPABASE_DATABASE_SETUP.md)**
   - Initial database configuration
   - Row Level Security (RLS)
   - Indexes and performance

8. **[Automated Testing Guide](docs/AUTOMATED_TESTING_GUIDE.md)**
   - Playwright test patterns
   - E2E testing strategies
   - CI/CD integration

## Templates

### Package.json Templates

Use these as starting points for new projects:

1. **[package.json.nextjs-full](templates/package.json.nextjs-full)**
   - Next.js 16+
   - Clerk authentication
   - Supabase database
   - Shadcn/ui components
   - Playwright testing
   - Full development tooling

2. **[package.json.vite-react](templates/package.json.vite-react)**
   - Vite 7+
   - React 19
   - Clerk authentication
   - Supabase database
   - Tailwind CSS
   - Playwright testing

### Environment Variables Template

Copy [.env.template](templates/.env.template) to your project as `.env.local` and fill in values.

## Technology Stack

### Core Technologies

- **Framework**: Next.js 16 or Vite 7
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Clerk or NextAuth
- **Deployment**: Vercel
- **Testing**: Playwright

### Key Dependencies

```json
{
  "dependencies": {
    "@clerk/nextjs": "^6.37.1",
    "@supabase/supabase-js": "^2.93.3",
    "next": "^16.1.6",
    "react": "^19.2.0",
    "tailwindcss": "^4",
    "lucide-react": "^0.563.0",
    "recharts": "^3.6.0"
  },
  "devDependencies": {
    "@playwright/test": "^1.58.1",
    "typescript": "^5",
    "eslint": "^9"
  }
}
```

See [STANDARD_DEPENDENCIES.md](docs/STANDARD_DEPENDENCIES.md) for complete list.

## CLI Tools

All CLI tools used across projects:

| Tool | Purpose | Installation |
|------|---------|-------------|
| Supabase CLI | Database management, migrations | `brew install supabase` |
| Vercel CLI | Deployment, environment vars | `npm i -g vercel` |
| Playwright | E2E testing | `npm i -D @playwright/test` |
| GitHub CLI | Repo management, PRs | `brew install gh` |
| Figma API | Design integration | API Token |

## Project Patterns

### Authentication

All projects use **Clerk** for authentication with:
- Email/password sign-in
- Social OAuth providers
- User management dashboard
- Webhook integrations

### Database

All projects use **Supabase** with:
- PostgreSQL database
- Row Level Security (RLS)
- Real-time subscriptions
- Storage for files
- Edge Functions for serverless

### Styling

All projects use **Tailwind CSS** with:
- Component-based utilities
- CSS custom properties for theming
- Responsive design patterns
- Dark mode support

### Testing

All projects use **Playwright** for:
- End-to-end testing
- Cross-browser testing
- Visual regression testing
- CI/CD integration

## Folder Structure

Standard folder structure for all projects:

```
my-project/
├── src/
│   ├── app/                 # Next.js App Router
│   │   ├── (auth)/         # Auth pages (grouped)
│   │   ├── api/            # API routes
│   │   └── layout.tsx      # Root layout
│   ├── components/          # React components
│   │   ├── ui/             # Reusable UI components
│   │   └── ...             # Feature components
│   ├── lib/                # Utilities
│   │   ├── supabase.ts     # Supabase client
│   │   └── utils.ts        # Helper functions
│   ├── types/              # TypeScript types
│   │   └── supabase.ts     # Generated Supabase types
│   └── styles/             # Global styles
├── public/                 # Static assets
├── tests/                  # Playwright tests
├── supabase/              # Supabase configuration
│   ├── migrations/        # SQL migrations
│   └── config.toml        # Local config
├── .env.local             # Environment variables (not committed)
├── .env.template          # Environment template (committed)
├── playwright.config.ts   # Playwright configuration
├── tailwind.config.ts     # Tailwind configuration
└── package.json           # Dependencies
```

## Workflows

### Development Workflow

1. **Start development server:**
   ```bash
   npm run dev
   ```

2. **Start Supabase locally:**
   ```bash
   supabase start
   ```

3. **Run tests:**
   ```bash
   npm run test:ui
   ```

4. **Commit changes:**
   ```bash
   git add .
   git commit -m "feat: add feature"
   git push
   ```

### Deployment Workflow

1. **Preview deployment** (automatic on PR)
2. **Review changes** on preview URL
3. **Merge to main** → auto-deploy to production
4. **Monitor** deployment on Vercel dashboard

## CI/CD

All projects use GitHub Actions for:

- **Automated testing** on every PR
- **Linting and type checking** before merge
- **Preview deployments** for every branch
- **Production deployment** on merge to main

## Contributing to This Starter Kit

To add new documentation or templates:

1. Add markdown files to `docs/`
2. Add templates to `templates/`
3. Update this README with links
4. Commit and push changes

## License

This starter kit is private and for internal use only.

## Resources

### Documentation Links

- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [Supabase Docs](https://supabase.com/docs)
- [Clerk Docs](https://clerk.com/docs)
- [Vercel Docs](https://vercel.com/docs)
- [Playwright Docs](https://playwright.dev)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Shadcn/ui Docs](https://ui.shadcn.com)

### Helpful Tools

- [Supabase Dashboard](https://supabase.com/dashboard)
- [Clerk Dashboard](https://dashboard.clerk.com)
- [Vercel Dashboard](https://vercel.com/dashboard)
- [GitHub](https://github.com)
- [Figma](https://figma.com)

---

**Last Updated**: February 2026

For questions or improvements, create an issue or pull request.
