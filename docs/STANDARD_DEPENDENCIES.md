# Standard Dependencies for Future Projects

This document outlines the standard dependencies used across all projects, categorized by purpose.

## Table of Contents

- [Core Framework](#core-framework)
- [Authentication](#authentication)
- [Database & Backend](#database--backend)
- [UI Components & Styling](#ui-components--styling)
- [Form Management](#form-management)
- [Data Visualization](#data-visualization)
- [API & HTTP](#api--http)
- [Testing](#testing)
- [Development Tools](#development-tools)
- [Utilities](#utilities)

---

## Core Framework

### Next.js (Recommended for most projects)

```json
{
  "dependencies": {
    "next": "^16.1.6",
    "react": "^19.2.0",
    "react-dom": "^19.2.0"
  },
  "devDependencies": {
    "@types/react": "^19.2.10",
    "@types/react-dom": "^19.2.3",
    "typescript": "^5"
  }
}
```

**Scripts:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

### Vite + React (For simpler apps)

```json
{
  "dependencies": {
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-router-dom": "^7.13.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^5.1.1",
    "vite": "^7.2.4",
    "@types/react": "^19.2.5",
    "@types/react-dom": "^19.2.3",
    "typescript": "^5"
  }
}
```

**Scripts:**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

---

## Authentication

### Clerk (Primary - Recommended)

Best for rapid development with built-in UI components.

```json
{
  "dependencies": {
    "@clerk/nextjs": "^6.37.1",
    "@clerk/clerk-react": "^5.59.2",
    "@clerk/backend": "^2.29.6"
  }
}
```

**Environment Variables:**
```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

### NextAuth.js (Alternative)

Free and open-source alternative.

```json
{
  "dependencies": {
    "next-auth": "^5.0.0-beta.25",
    "@auth/prisma-adapter": "^2.11.1"
  }
}
```

---

## Database & Backend

### Supabase (Primary - PostgreSQL)

```json
{
  "dependencies": {
    "@supabase/supabase-js": "^2.93.3"
  }
}
```

**Environment Variables:**
```env
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJxxx
SUPABASE_SERVICE_ROLE_KEY=eyJxxx
```

**Installation:**
```bash
npm install @supabase/supabase-js
```

**Usage:**
```typescript
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

### Prisma (Alternative - ORM)

```json
{
  "dependencies": {
    "@prisma/client": "^6.1.0"
  },
  "devDependencies": {
    "prisma": "^6.1.0"
  }
}
```

**Scripts:**
```json
{
  "scripts": {
    "db:generate": "prisma generate",
    "db:push": "prisma db push",
    "db:migrate": "prisma migrate dev",
    "db:studio": "prisma studio"
  }
}
```

---

## UI Components & Styling

### Tailwind CSS (Standard)

```json
{
  "devDependencies": {
    "tailwindcss": "^4.1.18",
    "@tailwindcss/postcss": "^4.1.18",
    "autoprefixer": "^10.4.23",
    "postcss": "^8.5.6"
  }
}
```

**Install:**
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init
```

### Shadcn/ui Components (Radix UI + Tailwind)

```json
{
  "dependencies": {
    "@radix-ui/react-dialog": "^1.1.4",
    "@radix-ui/react-dropdown-menu": "^2.1.4",
    "@radix-ui/react-select": "^2.1.4",
    "@radix-ui/react-slot": "^1.1.1",
    "@radix-ui/react-toast": "^1.2.4",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "tailwind-merge": "^3.4.0",
    "tailwindcss-animate": "^1.0.7"
  }
}
```

**Helper Function:**
```typescript
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Icons

```json
{
  "dependencies": {
    "lucide-react": "^0.563.0"
  }
}
```

**Usage:**
```tsx
import { Check, X, Plus } from 'lucide-react';

<Check className="h-4 w-4" />
```

---

## Form Management

### React Hook Form + Zod

```json
{
  "dependencies": {
    "react-hook-form": "^7.54.2",
    "zod": "^3.24.1"
  }
}
```

**Usage:**
```typescript
import { useForm } from 'react-hook-form';
import { z } from 'zod';

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
});

type FormData = z.infer<typeof schema>;

const { register, handleSubmit } = useForm<FormData>();
```

---

## Data Visualization

### Recharts (Charts & Graphs)

```json
{
  "dependencies": {
    "recharts": "^3.6.0"
  }
}
```

**Usage:**
```tsx
import { LineChart, Line, XAxis, YAxis, Tooltip } from 'recharts';

<LineChart data={data} width={600} height={300}>
  <XAxis dataKey="name" />
  <YAxis />
  <Tooltip />
  <Line type="monotone" dataKey="value" stroke="#8884d8" />
</LineChart>
```

---

## API & HTTP

### Axios

```json
{
  "dependencies": {
    "axios": "^1.13.2"
  }
}
```

### Fetch Alternatives

```json
{
  "dependencies": {
    "node-fetch": "^3.3.2"
  }
}
```

---

## Testing

### Playwright (E2E Testing)

```json
{
  "devDependencies": {
    "@playwright/test": "^1.58.1",
    "playwright": "^1.58.1"
  },
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:report": "playwright show-report"
  }
}
```

---

## Development Tools

### ESLint + Prettier

```json
{
  "devDependencies": {
    "eslint": "^9",
    "eslint-config-next": "16.1.6",
    "@eslint/js": "^9.39.1",
    "eslint-plugin-react-hooks": "^7.0.1",
    "eslint-plugin-react-refresh": "^0.4.24",
    "globals": "^16.5.0"
  }
}
```

### Vercel CLI

```json
{
  "devDependencies": {
    "vercel": "^50.9.6"
  }
}
```

---

## Utilities

### Date & Time

```json
{
  "dependencies": {
    "date-fns": "^4.1.0",
    "react-datepicker": "^9.1.0"
  }
}
```

### Encryption & Security

```json
{
  "dependencies": {
    "crypto-js": "^4.2.0"
  },
  "devDependencies": {
    "@types/crypto-js": "^4.2.2"
  }
}
```

### Webhooks

```json
{
  "dependencies": {
    "svix": "^1.84.1"
  }
}
```

### Excel/Spreadsheet

```json
{
  "dependencies": {
    "xlsx": "^0.18.5"
  }
}
```

### PropTypes (React validation)

```json
{
  "dependencies": {
    "prop-types": "^15.8.1"
  }
}
```

---

## Complete Template package.json

### Next.js + Supabase + Clerk (Full Stack)

```json
{
  "name": "your-project",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:report": "playwright show-report"
  },
  "dependencies": {
    "@clerk/nextjs": "^6.37.1",
    "@supabase/supabase-js": "^2.93.3",
    "@radix-ui/react-dialog": "^1.1.4",
    "@radix-ui/react-dropdown-menu": "^2.1.4",
    "@radix-ui/react-select": "^2.1.4",
    "@radix-ui/react-slot": "^1.1.1",
    "@radix-ui/react-toast": "^1.2.4",
    "axios": "^1.13.2",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "crypto-js": "^4.2.0",
    "date-fns": "^4.1.0",
    "lucide-react": "^0.563.0",
    "next": "^16.1.6",
    "next-themes": "^0.4.4",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-hook-form": "^7.54.2",
    "recharts": "^3.6.0",
    "tailwind-merge": "^3.4.0",
    "tailwindcss-animate": "^1.0.7",
    "zod": "^3.24.1"
  },
  "devDependencies": {
    "@playwright/test": "^1.58.1",
    "@tailwindcss/postcss": "^4",
    "@types/crypto-js": "^4.2.2",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "autoprefixer": "^10.4.23",
    "eslint": "^9",
    "eslint-config-next": "16.1.6",
    "playwright": "^1.58.1",
    "postcss": "^8.5.6",
    "tailwindcss": "^4",
    "typescript": "^5"
  }
}
```

### Vite + React + Supabase (Lighter Alternative)

```json
{
  "name": "your-project",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "test": "playwright test",
    "test:ui": "playwright test --ui"
  },
  "dependencies": {
    "@clerk/clerk-react": "^5.59.2",
    "@supabase/supabase-js": "^2.93.3",
    "axios": "^1.13.2",
    "clsx": "^2.1.1",
    "lucide-react": "^0.563.0",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-router-dom": "^7.13.0",
    "recharts": "^3.6.0"
  },
  "devDependencies": {
    "@playwright/test": "^1.58.1",
    "@tailwindcss/cli": "^4.1.18",
    "@tailwindcss/postcss": "^4.1.18",
    "@types/react": "^19.2.5",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^5.1.1",
    "autoprefixer": "^10.4.23",
    "eslint": "^9.39.1",
    "playwright": "^1.58.1",
    "postcss": "^8.5.6",
    "tailwindcss": "^4.1.18",
    "typescript": "^5",
    "vite": "^7.2.4"
  }
}
```

---

## Installation Scripts

### Quick Start (Next.js)

```bash
# Create Next.js app
npx create-next-app@latest my-app --typescript --tailwind --app

cd my-app

# Install core dependencies
npm install @clerk/nextjs @supabase/supabase-js

# Install UI components
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-select @radix-ui/react-slot @radix-ui/react-toast
npm install class-variance-authority clsx tailwind-merge tailwindcss-animate

# Install utilities
npm install lucide-react recharts axios date-fns react-hook-form zod

# Install dev tools
npm install -D @playwright/test
npx playwright install
```

### Quick Start (Vite)

```bash
# Create Vite app
npm create vite@latest my-app -- --template react-ts

cd my-app

# Install dependencies
npm install react-router-dom @clerk/clerk-react @supabase/supabase-js
npm install lucide-react recharts axios clsx

# Install Tailwind
npm install -D tailwindcss @tailwindcss/postcss autoprefixer postcss
npx tailwindcss init

# Install testing
npm install -D @playwright/test
npx playwright install
```

---

## VS Code Extensions

Recommended for all projects:

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-playwright.playwright",
    "supabase.supabase-sql",
    "vercel.vscode"
  ]
}
```

Save as `.vscode/extensions.json`

---

## Next Steps

1. Choose your framework (Next.js or Vite)
2. Install dependencies from the appropriate template
3. Set up environment variables
4. Configure Supabase and Clerk
5. Start building!

For more details, see:
- [CLI Tools Setup](./CLI_TOOLS_SETUP.md)
- [Project Setup Template](./PROJECT_SETUP_TEMPLATE.md)
- [Deployment Guide](./DEPLOYMENT_GUIDE.md)
