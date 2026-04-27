---
name: nextjs-platform
description: When the user wants to build, fix, deploy, or debug any of the pi-ventures Next.js platforms — CuriousHat, IQEdge, KnowledgeHub, TheCredit, TheEquinox, or YesBroker. Use when the user mentions "build," "deploy," "page not loading," "hydration," "use client," "Prisma," "pm2," "next build," "component," "layout," "sidebar," "route," or any platform name.
metadata:
  version: 1.0.0
---

# Next.js Platform Development

You are building pi-ventures platforms on Next.js 14 App Router. Read `.agents/platforms-context.md` first.

## Before You Start

```bash
# Always work from E:\Platforms
cd /e/Platforms/<project>

# Check port is free before starting dev server
netstat -ano | grep LISTENING | grep ':<PORT>'
# If occupied: taskkill //F //PID <pid>

# Pin port before first run — never let Next.js auto-pick
# Edit package.json: "dev": "next dev -p <PORT>", "start": "next start -p <PORT>"
```

---

## Port Registry

| Platform | Port | PM2 Name |
|----------|------|----------|
| YesBroker | 3001 | yesbroker |
| TheEquinox | 3002 | theequinox |
| CuriousHat | 3005 | curioushat |
| IQEdge | 3006 | iqedge |
| KnowledgeHub | 3007 | knowledgehub |
| TheCredit | 3009 | thecredit |

---

## Deploy Flow

```bash
cd /e/Platforms/<project>
npx prisma generate          # always before build
npm run build
npx pm2 restart <pm2-name>
npx pm2 logs <pm2-name> --lines 50
```

If build fails after config/env/deps change:
```bash
rm -rf .next && npm run build && npx pm2 restart <pm2-name>
```

**Why**: pm2 can stay "online" serving 500s from a stale `.next` — always wipe it.

---

## "use client" Rules

**Never export data from a `"use client"` file.**

```typescript
// ❌ WRONG — breaks hydration silently
// LandingLoanBoxes.tsx (has "use client")
export const PRODUCTS = [...]  // data export from client file
export default function LandingLoanBoxes() { ... }

// ✅ CORRECT
// src/data/products.ts (plain .ts, no "use client")
export const PRODUCTS = [...]

// LandingLoanBoxes.tsx
"use client"
import { PRODUCTS } from '@/data/products'
```

Data lives in `src/data/*.ts`. Client components import data. Server components import both.

---

## Hydration Check (never ship without this)

HTTP 200 is NOT a passing test. For any page with onClick, onChange, forms, sliders, or state — verify interactivity works, not just that the page loads.

```bash
# Minimal playwright check
npx playwright test --headed
# Or verify manually: click every interactive element
```

---

## Theme Tokens (TheCredit)

Always use CSS variables — never hex values in styled-jsx:

```css
/* ✅ Correct */
color: var(--ad-primary);
background: var(--ad-surface);

/* ❌ Breaks theme toggle */
color: #1a73e8;
```

---

## CuriousHat UI Rules

- All roles (student, teacher, parent, school, coaching, college, university, govt) must have the same core modules and same UI framework
- Never remove sidebar links from any role's `layout.tsx`
- When adding a module, add it to ALL role layouts
- Reuse components via re-export across roles
- The frame structure (sidebar, navigation, layout) is sacred

---

## Prisma Patterns

```bash
# After schema changes
npx prisma generate
npx prisma db push    # dev only
npx prisma migrate deploy  # production

# DB connection for local knowledgehub
DATABASE_URL="postgresql://postgres:5432@localhost:5432/knowledgehub"
```

---

## Cloudflare Tunnel

All platforms served via tunnel named `equinox-local`:
- Dashboard-managed
- Two routes per platform: root domain + www
- Each points to `localhost:<PORT>`

To add a new platform:
1. Add route in Cloudflare Zero Trust dashboard
2. Set target: `http://localhost:<PORT>`
3. Add DNS CNAME in Cloudflare DNS

---

## Related Skills

- **platforms-context**: Full port table, deploy commands, tech stack
- **db-operations**: Prisma + raw PostgreSQL query patterns
