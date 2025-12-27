# Deploying TanStack Start Applications

Complete guide to deploying TanStack Start to various providers.

---

## Deployment Basics

TanStack Start builds to a standard Node.js server by default, but provides presets for edge and serverless platforms.

### Build Command

```bash
# Build for production
npm run build

# Start production server
npm run start
```

### Configuring Presets

presets are configured in `app.config.ts`:

```tsx
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'node-server', // default
    // or 'vercel', 'netlify', 'cloudflare-workers', 'bun'
  },
})
```

---

## Cloudflare Workers / Pages

Cloudflare is a premier partner for TanStack Start.

### 1. Configuration

```tsx
// app.config.ts
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'cloudflare-workers',
  },
})
```

### 2. Dependencies

```bash
npm install -D wrangler
```

### 3. Deploy Script

```json
// package.json
{
  "scripts": {
    "build": "tanstack-start build",
    "deploy": "npm run build && wrangler deploy"
  }
}
```

### 4. Wrangler Config

Create `wrangler.toml`:

```toml
name = "my-tanstack-app"
main = ".output/server/index.mjs"
compatibility_date = "2024-04-01"

[site]
bucket = ".output/public"

[vars]
DATABASE_URL = "..."
```

### 5. Troubleshooting Cloudflare

- **Node.js Compat:** Ensure you enable Node.js compatibility if using Node APIs.
  ```toml
  compatibility_flags = [ "nodejs_compat" ]
  ```
- **AsyncLocalStorage:** Required for request context.
  ```toml
  compatibility_flags = [ "nodejs_compat", "nodejs_als" ]
  ```

---

## Vercel

### 1. Configuration

```tsx
// app.config.ts
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'vercel',
  },
})
```

### 2. Vercel Config (Optional)

Create `vercel.json` for headers/redirects:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/api/index" }
  ]
}
```

### 3. Environment Variables

Set environment variables in the Vercel Dashboard.
- `DATABASE_URL`
- `SESSION_SECRET`

### 4. Edge vs Serverless

By default, the Vercel preset functions as a Serverless function (Node.js). To run on Edge:

```tsx
// app.config.ts
export default defineConfig({
  server: {
    preset: 'vercel-edge',
  },
})
```

---

## Netlify

### 1. Configuration

```tsx
// app.config.ts
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'netlify',
  },
})
```

### 2. Netlify Config

Create `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = ".output/public"

[functions]
  directory = ".output/server"
  included_files = [".output/server/**"]
```

---

## Docker / Node.js Server

Best for self-hosting (Railway, Fly.io, AWS EC2, DigitalOcean).

### 1. Configuration

```tsx
// app.config.ts
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'node-server', // This is the default
  },
})
```

### 2. Dockerfile

```dockerfile
# Base stage
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./

# Dependencies
FROM base AS deps
RUN npm ci

# Builder
FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Runner
FROM base AS runner
ENV NODE_ENV=production
COPY --from=builder /app/.output ./.output

EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```

### 3. Running

```bash
docker build -t my-app .
docker run -p 3000:3000 -e DATABASE_URL=... my-app
```

---

## Bun

### 1. Configuration

```tsx
// app.config.ts
import { defineConfig } from '@tanstack/start/config'

export default defineConfig({
  server: {
    preset: 'bun',
    // output: {
    //   dir: '.output',
    //   serverFile: 'index.mjs',
    // }
  },
})
```

### 2. Running

```bash
bun run build
bun run .output/server/index.mjs
```

---

## Static Export (SPA Mode)

If you are using SPA mode, you don't need a server runtime. You can deploy to any static host (S3, GitHub Pages, etc.).

### 1. Build

```bash
npm run build
# Output is in .output/public
```

### 2. Configuration for SPA

Ensure you handle 404s by redirecting to `index.html` (or `_shell.html` if generated).

**Netlify `_redirects`:**
```
/*  /index.html  200
```

**Vercel `vercel.json`:**
```json
{
  "rewrites": [{ "source": "/:path*", "destination": "/index.html" }]
}
```

---

## Deployment Checklist

1.  **Environment Variables:** Ensure all `process.env` variables are set in the production environment.
2.  **Database Access:** Ensure your production environment allows access to your database (allow-list IPs if needed).
3.  **Build Command:** Verify the build command is `npm run build`.
4.  **Output Directory:** Most usage points to `.output/public` for assets and `.output/server` for the server entry.
5.  **Node Version:** Use Node.js 18 or 20 (LTS).

## Troubleshooting Deployment

### "500 Internal Server Error" immediately

- Check server logs.
- Verify `SESSION_SECRET` is set.
- Check database connection string.

### Images/Assets 404

- Ensure your preset is correctly copying `public/` folder to the output.
- For Docker, ensure you copy the `.output` folder correctly.

### Hydration Mismatch in Production

- Often caused by Cloudflare/Edge runtime differences (e.g. `Date` quirks).
- Ensure you aren't using `window` in server code.
- Use `useHydrated` for platform-specific rendering.
