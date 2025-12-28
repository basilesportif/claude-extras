# Clerk + Cloudflare Authentication Setup

Add Clerk authentication to a React frontend with a Cloudflare Worker backend. This provides JWT-based authentication with email allowlist authorization.

## Step 1: Create a Clerk Application

1. Go to https://clerk.com and sign up or log in
2. Click **"Create Application"**
3. Name your application (e.g., "My App Admin")
4. Choose authentication methods:
   - **Email** (recommended)
   - **Google** (optional)
   - **GitHub** (optional)
5. Click **"Create Application"**

## Step 2: Get Your API Keys

After creating the application:

1. In the Clerk Dashboard, go to **"API Keys"** in the left sidebar
2. Copy these two keys:
   - **Publishable Key**: `pk_live_xxxxx` or `pk_test_xxxxx` (safe to expose in frontend)
   - **Secret Key**: `sk_live_xxxxx` or `sk_test_xxxxx` (NEVER expose, backend only)

## Step 3: Configure Environment Variables

### 3a. Create `.env.example` (commit this to git)
This documents required variables without exposing secrets:

```bash
# Clerk Authentication
CLERK_SECRET_KEY=sk_live_xxxxx
CLERK_PUBLISHABLE_KEY=pk_live_xxxxx

# Cloudflare (optional)
CLOUDFLARE_ACCOUNT_ID=xxxxx
```

### 3b. Create `.env` (never commit this)
Copy the example and fill in real values:

```bash
cp .env.example .env
# Then edit .env with your actual keys
```

### 3c. Add `.env` to `.gitignore`
```bash
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
echo "*.local" >> .gitignore
```

**Verify it's ignored before committing:**
```bash
git check-ignore .env  # Should print ".env"
```

## Step 4: Install Dependencies

### Frontend (React app)
```bash
cd your-frontend
npm install @clerk/clerk-react
```

### Backend (Cloudflare Worker)
```bash
cd your-worker
npm install @clerk/backend
```

## Step 5: Frontend Setup

### 5a. Wrap your app with ClerkProvider (`main.tsx`)
```typescript
import React from 'react'
import ReactDOM from 'react-dom/client'
import { ClerkProvider } from '@clerk/clerk-react'
import App from './App'

const CLERK_PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY

if (!CLERK_PUBLISHABLE_KEY) {
  throw new Error('Missing VITE_CLERK_PUBLISHABLE_KEY')
}

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ClerkProvider publishableKey={CLERK_PUBLISHABLE_KEY}>
      <App />
    </ClerkProvider>
  </React.StrictMode>
)
```

### 5b. Add sign-in UI and auth state (`App.tsx`)
```typescript
import { SignInButton, SignedIn, SignedOut, useAuth, useUser, UserButton } from '@clerk/clerk-react'

// Email allowlist for authorization (also enforced on backend)
const ALLOWED_EMAILS = ['admin@example.com', 'user@example.com']

function AuthenticatedApp() {
  const { getToken } = useAuth()
  const { user, isLoaded } = useUser()

  // Pass getToken to your API module for authenticated requests
  useEffect(() => {
    setGetToken(getToken)
  }, [getToken])

  if (!isLoaded) return <div>Loading...</div>

  // Optional: Frontend email check for better UX
  const userEmail = user?.primaryEmailAddress?.emailAddress?.toLowerCase()
  if (!ALLOWED_EMAILS.includes(userEmail || '')) {
    return <div>Access Denied - Email not authorized</div>
  }

  return (
    <div>
      <header>
        <UserButton afterSignOutUrl="/" />
      </header>
      <YourProtectedContent />
    </div>
  )
}

export default function App() {
  return (
    <>
      <SignedOut>
        <SignInButton mode="modal">
          <button>Sign In</button>
        </SignInButton>
      </SignedOut>
      <SignedIn>
        <AuthenticatedApp />
      </SignedIn>
    </>
  )
}
```

### 5c. Create authenticated API client (`api.ts`)
```typescript
type GetTokenFn = () => Promise<string | null>

let getToken: GetTokenFn = async () => null

export function setGetToken(fn: GetTokenFn) {
  getToken = fn
}

const API_URL = import.meta.env.VITE_API_URL

export async function fetchWithAuth(path: string, options: RequestInit = {}): Promise<Response> {
  const token = await getToken()

  const headers: Record<string, string> = {
    'Content-Type': 'application/json',
  }

  if (token) {
    headers['Authorization'] = `Bearer ${token}`
  }

  return fetch(`${API_URL}${path}`, {
    ...options,
    headers,
  })
}

// Example: fetch protected data
export async function getProtectedData() {
  const response = await fetchWithAuth('/api/protected')
  if (!response.ok) throw new Error('Unauthorized')
  return response.json()
}
```

## Step 6: Backend Setup (Cloudflare Worker)

### 6a. Define environment types (`index.ts`)
```typescript
import { verifyToken, createClerkClient } from '@clerk/backend'

export interface Env {
  CLERK_SECRET_KEY: string
  // Add your other bindings (D1, KV, etc.)
}

// Email allowlist - the real security enforcement
const ALLOWED_EMAILS = ['admin@example.com', 'user@example.com']
```

### 6b. Create auth verification function
```typescript
async function verifyAuth(request: Request, env: Env): Promise<string | null> {
  // 1. Extract Bearer token
  const authHeader = request.headers.get('Authorization')
  if (!authHeader?.startsWith('Bearer ')) {
    return null
  }
  const token = authHeader.slice(7)

  try {
    // 2. Verify token signature with Clerk
    const verified = await verifyToken(token, {
      secretKey: env.CLERK_SECRET_KEY,
    })
    const userId = verified.sub

    // 3. Fetch user email from Clerk
    const clerk = createClerkClient({ secretKey: env.CLERK_SECRET_KEY })
    const user = await clerk.users.getUser(userId)
    const email = user.primaryEmailAddress?.emailAddress?.toLowerCase()

    if (!email) return null

    // 4. Check email allowlist
    if (!ALLOWED_EMAILS.includes(email)) {
      console.error('Email not in allowlist:', email)
      return null
    }

    return userId
  } catch (error) {
    console.error('Auth verification failed:', error)
    return null
  }
}
```

### 6c. Protect your endpoints
```typescript
async function handleProtectedEndpoint(request: Request, env: Env): Promise<Response> {
  const userId = await verifyAuth(request, env)
  if (!userId) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { 'Content-Type': 'application/json' },
    })
  }

  // User is authenticated and authorized
  return new Response(JSON.stringify({ data: 'secret stuff', userId }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  })
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url)

    if (url.pathname === '/api/protected') {
      return handleProtectedEndpoint(request, env)
    }

    return new Response('Not Found', { status: 404 })
  },
}
```

## Step 7: Configure Cloudflare Worker

### 7a. Update `wrangler.toml`
```toml
name = "your-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

# Don't put secrets here! Use wrangler secret put
```

### 7b. Upload secrets to Cloudflare
```bash
# Upload Clerk secret key
echo "your_clerk_secret_key" | npx wrangler secret put CLERK_SECRET_KEY
```

Or create a deployment script (`scripts/deploy-worker.sh`):
```bash
#!/bin/bash
set -e

# Load .env file
if [ -f .env ]; then
  export $(grep -v '^#' .env | xargs)
fi

# Upload secrets
echo "$CLERK_SECRET_KEY" | npx wrangler secret put CLERK_SECRET_KEY

# Deploy
npx wrangler deploy
```

## Step 8: Configure Frontend Build

For Vite, create a build script that injects the publishable key:

```bash
#!/bin/bash
# scripts/deploy-frontend.sh
set -e

if [ -f .env ]; then
  export $(grep -v '^#' .env | xargs)
fi

cd frontend
VITE_CLERK_PUBLISHABLE_KEY=$CLERK_PUBLISHABLE_KEY npm run build
npx wrangler pages deploy dist --project-name=your-frontend
```

## Step 9: CORS Configuration

Add CORS headers to your worker for cross-origin requests:

```typescript
const corsHeaders = {
  'Access-Control-Allow-Origin': 'https://your-frontend.pages.dev',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
}

// Handle preflight
if (request.method === 'OPTIONS') {
  return new Response(null, { status: 204, headers: corsHeaders })
}
```

## Security Checklist

- [ ] `CLERK_SECRET_KEY` is NEVER in frontend code or git
- [ ] `.env` is in `.gitignore`
- [ ] Backend verifies token AND checks email allowlist
- [ ] CORS is configured to only allow your frontend origin
- [ ] All protected endpoints call `verifyAuth()` before returning data

## Testing Locally

### Frontend
```bash
cd frontend
echo "VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxx" > .env
echo "VITE_API_URL=http://localhost:8787" >> .env
npm run dev
```

### Worker
```bash
cd worker
echo "CLERK_SECRET_KEY=sk_test_xxx" > .dev.vars
npx wrangler dev
```

## Clerk Dashboard Settings

For production, configure these in Clerk Dashboard:

1. **Allowed Origins** (Settings > Domains):
   - Add your frontend URLs (e.g., `https://your-app.pages.dev`)

2. **Session Token Lifetime** (Settings > Sessions):
   - Default is fine, but can extend for better UX

3. **Email Templates** (Customization > Emails):
   - Customize sign-in emails to match your brand
