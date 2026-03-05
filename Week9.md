# Week 9: Authentication & Multi-Database Implementation

## Learning Objectives

By the end of this session, you will be able to:

* Set up Auth0 application and configure authentication for multi-user applications
* Implement sign-up and sign-in API routes using Auth0 Management API with proper error handling
* Create authentication middleware that validates JWT tokens server-side and extracts authenticated user IDs
* Protect API routes from unauthorized access using token validation
* Set up PostgreSQL locally using Docker for relational database development
* Define database schemas using Drizzle ORM with TypeScript type safety
* Run database migrations to create and modify PostgreSQL table structures
* Implement user-owned data patterns that filter all database queries by authenticated user ID
* Build sign-up/sign-in UI components with form validation and authentication state management
* Integrate authentication with PostgreSQL database for secure data access

***

## Lecture Overview: Multi-Database Authentication Architecture

Professional applications use authentication to verify user identity and databases to store data securely. Last week (Week 8) taught you the concepts. Now, today you're building the implementation. You're transforming from understanding authentication theory to securing real applications with Auth0, protecting data with JWT tokens, and structuring databases for multi-user access.

Today, you'll integrate authentication into your Expense Tracker using industry-standard patterns. By the end, you'll have a secure, multi-user application that demonstrates production-ready security practices to potential employers.

**Authentication & Database Architecture Fundamentals:**

* **Authentication Service (Auth0)**: Manages user accounts, passwords, and JWT tokens with OAuth 2.0 standards
* **Expense Data (PostgreSQL)**: Relational database supporting complex queries, user data isolation, and ACID compliance
* **Server-Side Security**: Token validation and user ID extraction preventing client-side spoofing attacks
* **Data Isolation Patterns**: Every database query filters by authenticated userId to prevent unauthorized access

**Why This Architecture:**

Auth0 handles the complexity of secure authentication (password hashing, token generation, user management) so you can focus on building your application. PostgreSQL provides the relational structure needed for expense data with filtering, sorting, and aggregations. Together, they create a secure foundation where users can only access their own data.

***

## **Section 1: Auth0 Setup & Configuration**

#### **The Why**

Authentication is the foundation of every multi-user application, but building it from scratch is dangerous. You'd need to securely hash passwords, generate cryptographically secure tokens, handle password resets, prevent brute-force attacks, and comply with security standards like OAuth 2.0. One mistake leads to data breaches. This is why companies use authentication services instead of building their own.

Auth0 is an authentication platform trusted by over 10,000 companies including Slack, Atlassian, and Mozilla. It handles all the security complexity for you: password hashing with bcrypt, JWT token generation with RS256 signatures, rate limiting against attacks, and OAuth 2.0 compliance. When you use Auth0, you're implementing the same authentication system used by billion-dollar companies, all without spending months building and testing security features.

Learning Auth0 teaches you how modern applications delegate authentication to specialized services. This pattern appears everywhere in professional development: don't rebuild what experts have already solved. Auth0 gives you production-grade security in minutes instead of months, and employers value developers who make smart architectural decisions like this.

**Task:**

* Create a free Auth0 account
* Set up an Auth0 application for your Expense Tracker
* Create an Auth0 API to secure your backend
* Configure authentication settings and security rules
* Generate secure secrets for JWT token signing
* Test Auth0 connection from your local environment

***

<kbd>**`Step 1: Create Auth0 Account`**</kbd>

**Navigate to Auth0:**

1. Go to <https://auth0.com>
2. Click **"Sign Up"** in the top right

**Complete account setup:**

1. **Account Type**: Personal
2. **Application Name:** Expense Tracker
3. **Technology:** Nextjs
4. **Application Type:** Regular Web App

***

<kbd>**`Step 2: Create Auth0 Application`**</kbd>

In Auth0 Dashboard:

1. Click **Applications** → **Applications** (left sidebar)
2. Click + **Create Application**
3. Fill in the form:
   1. **Name: `Expense Tracker`**
   2. **Application Type:** Select **Regular Web Applications**
4. Click **Create**

***

<kbd>**`Step 3: Configure Application Setting`**</kbd>&#x20;

**Configure callback URLs:**

1. Click on your new **Expense Tracker** application
2. Go to the **Settings** tab
3. Scroll down to **Application URIs** section
4. Add the following URLs:

```
Allowed Callback URLs:
http://localhost:3000/api/auth/callback

Allowed Logout URLs:
http://localhost:3000

Allowed Web Origins:
http://localhost:3000
```

5. Scroll down and click **Save Changes**

**What these URLs do:**

* **Callback URL:** Where Auth0 redirects after successful login
* **Logout URL:** Where Auth0 redirects after logout
* **Web Origins:** Allows your frontend to make requests to Auth0

**Why these URLs matter:** Auth0 uses these URLs as a security whitelist. It will ONLY redirect to URLs you've explicitly allowed. This prevents attackers from stealing tokens by redirecting users to malicious sites. In production, you'll add your deployed URLs here (like `https://your-app.vercel.app`).

***

<kbd>**`Step 4: Copy Auth0 Application Credentials`**</kbd>

**Get your application credentials:**

1. Still in **Applications** → **Applications** → **Expense Tracker**
2. Stay on the **Settings** tab
3. You'll see three important values in the **Basic Information** section:
   * **Domain** (e.g., `dev-abc123.us.auth0.com`)
   * **Client ID** (e.g., `TmnOKD907nUD5UGHtOuvVf36V78ex5jg`)
   * **Client Secret** (click **"Show"** to reveal it)

**Copy these to a temporary note, you'll need them soon.**

***

<kbd>**`Step 5: Enable Database Connection for Your Application`**</kbd>&#x20;

Before users can sign up, you need to enable the database connection:

1. In Auth0 Dashboard, click **Authentication** → **Database** (left sidebar)
2. Click on **Username-Password-Authentication**
3. Go to the **Applications** tab
4. Find your **Expense Tracker** application and **toggle it ON**
5. Click **Save**

**What this does:** Allows your application to use email/password authentication. Without this, users can't sign up or sign in with email and password.

***

<kbd>**`Step 6: Enable Password Grant Type`**</kbd>&#x20;

Your sign-in route will use the Resource Owner Password Grant. This must be explicitly enabled:

1. Go back to **Applications** → **Applications** → **Expense Tracker**
2. Go to **Settings** tab
3. Scroll down to **Advanced Settings** (click to expand)
4. Click the **Grant Types** tab
5. Check **Password** (Resource Owner Password)
6. Click **Save Changes**

**What this does:** Allows your backend to exchange email/password directly for tokens. This is required for the sign-in flow you'll build.

***

<kbd>**`Step 7: Set Default Directory`**</kbd>

1. In Auth0 Dashboard, click **Settings** (gear icon at the bottom of left sidebar)
2. Scroll down to **API Authorization Settings** section
3. Set **Default Directory** to `Username-Password-Authentication`
4. Click **Save**

**What this does:** Tells Auth0 which database connection to use when authenticating users with the Password grant.

***

<kbd>**`Step 8: Create Auth0 API`**</kbd>&#x20;

**Why we need an API:** An Auth0 API defines the resource server that your application will access. It generates access tokens with the correct audience claim, enabling secure API authentication.

**Create the API:**

1. In Auth0 Dashboard, click **Applications** → **APIs** (left sidebar)
2. Click **+ Create API**
3. Fill in the form:
   * **Name:** `Expense Tracker API`
   * **Identifier:** `https://expense-tracker-api`
   * **Signing Algorithm:** `RS256` (leave as default)
4. Click **Create**

**Understanding the Identifier:** The identifier is a unique string that represents your API. It can be any URL-like string (doesn't need to be a real website). Common patterns:

* `https://expense-tracker-api`&#x20;
* `https://myapp.com/api`
* `expense-tracker-api`

**Important:** Remember this identifier exactly as you typed it—you'll use it in your `.env.local` file as `AUTH0_AUDIENCE`.

***

<kbd>**`Step 9: Authorized Your Application to Access the API`**</kbd>&#x20;

**CRITICAL STEP:** Your application needs permission to request tokens for your API.

1. You should still be on your **Expense Tracker API** page
2. Click the **Machine to Machine Applications** tab
3. Find your **Expense Tracker** application in the list
4. **Toggle it to ON** (Authorized)
5. The dropdown should expand; leave the default permissions as-is
6. Click **Update** if prompted

**What this does:**

* Enables your application to request access tokens for this API
* Allows the `client_credentials` grant type to work
* Required for backend authentication to function

***

<kbd>**`Step 10: Generate Secure Secrets`**</kbd>&#x20;

You need two additional secrets for JWT token signing and NextAuth encryption.

**Generate secrets using OpenSSL:**

**For JWT\_SECRET:**

```bash
openssl rand -base64 32
```

**For NEXTAUTH\_SECRET:**

```bash
openssl rand -base64 32
```

Copy each output; you'll use them in `.env.local`.

**Example output:**

<pre><code><strong>Kx9mP2nQ5rT8vW1yB4eH7jL0oR3uX6zA9cF2iM5pS
</strong></code></pre>

***

<kbd>**`Step 11: Configure Environment Variables`**</kbd>&#x20;

**Create `.env.local` in your project root:**

```bash
# Auth0 Configuration
AUTH0_DOMAIN=your-domain.us.auth0.com
AUTH0_CLIENT_ID=your-client-id-here
AUTH0_CLIENT_SECRET=your-client-secret-here
AUTH0_AUDIENCE=https://expense-tracker-api

# JWT Secret (generated with openssl)
JWT_SECRET=your-generated-jwt-secret-here

# NextAuth Configuration
NEXTAUTH_SECRET=your-generated-nextauth-secret-here
NEXTAUTH_URL=http://localhost:3000

# Database (you'll add this later in Week 10)
# DATABASE_URL=postgresql://postgres:postgres@localhost:5432/expensetracker
```

**Replace the placeholder values:**

* `AUTH0_DOMAIN`: Your domain from Step 4 (NO `https://` prefix)
* `AUTH0_CLIENT_ID`: Your Client ID from Step 4
* `AUTH0_CLIENT_SECRET`: Your Client Secret from Step 4 (click "Show" to reveal)
* `AUTH0_AUDIENCE`: `https://expense-tracker-api` (exactly as you entered in Step 8)
* `JWT_SECRET`: Output from first `openssl rand -base64 32` command
* `NEXTAUTH_SECRET`: Output from second `openssl rand -base64 32` command

**Important formatting rules:**

* NO quotes around values
* NO `https://` in `AUTH0_DOMAIN`
* NO trailing spaces
* Each variable on its own line
* No spaces around the `=` sign

***

<kbd>**`Step 12: Install Required Packages`**</kbd>&#x20;

**Install dotenv for testing:**

```bash
npm install dotenv
```

This package is only needed for test scripts. Next.js loads `.env.local` automatically.

***

<kbd>**`Step 13: Test Auth0 Configuration`**</kbd>

**Create `scripts/test-auth0.js`:**

```javascript
import dotenv from 'dotenv';
dotenv.config({ path: '.env.local' });

console.log('=== Testing Auth0 Setup for Expense Tracker ===\n');

// Test 1: Check environment variables
console.log('Test 1: Environment Variables');
const required = [
  'AUTH0_DOMAIN',
  'AUTH0_CLIENT_ID',
  'AUTH0_CLIENT_SECRET',
  'AUTH0_AUDIENCE'
];

let allPresent = true;
required.forEach(variable => {
  if (process.env[variable]) {
    console.log(`${variable} is set`);
  } else {
    console.log(`${variable} is MISSING`);
    allPresent = false;
  }
});

if (!allPresent) {
  console.log('\n Some environment variables are missing!');
  process.exit(1);
}

// Test 2: Token exchange (what your app actually uses)
console.log('\nTest 2: Access Token Generation');
const tokenUrl = `https://${process.env.AUTH0_DOMAIN}/oauth/token`;

try {
  const response = await fetch(tokenUrl, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      grant_type: 'client_credentials',
      client_id: process.env.AUTH0_CLIENT_ID,
      client_secret: process.env.AUTH0_CLIENT_SECRET,
      audience: process.env.AUTH0_AUDIENCE
    })
  });

  if (response.ok) {
    const data = await response.json();
    console.log('Successfully obtained access token');
    console.log(`Token type: ${data.token_type}`);
    console.log(`Expires in: ${data.expires_in} seconds`);
    console.log(`Token length: ${data.access_token.length} characters`);
  } else {
    const error = await response.json();
    console.log('Token request failed:');
    console.log(JSON.stringify(error, null, 2));
    console.log('\n Token generation failed');
    
    if (error.error === 'access_denied') {
      console.log('\n Common fix: Make sure you authorized your app in Step 9!');
      console.log('   Go to: Auth0 Dashboard → APIs → Your API → Machine to Machine Applications');
      console.log('   Toggle your application to ON (Authorized)');
    }
    
    process.exit(1);
  }
} catch (error) {
  console.log(' Network error:', error.message);
  process.exit(1);
}

// Test 3: JWT Secret
console.log('\nTest 3: JWT Secret for Token Signing');
if (process.env.JWT_SECRET && process.env.JWT_SECRET.length >= 32) {
  console.log(`JWT_SECRET is set (${process.env.JWT_SECRET.length} characters)`);
} else {
  console.log('JWT_SECRET is missing or too short (needs 32+ characters)');
  console.log('   Generate one with: openssl rand -base64 32');
}

// Test 4: NextAuth Configuration
console.log('\nTest 4: NextAuth Configuration');
if (process.env.NEXTAUTH_SECRET && process.env.NEXTAUTH_SECRET.length >= 32) {
  console.log(`NEXTAUTH_SECRET is set (${process.env.NEXTAUTH_SECRET.length} characters)`);
} else {
  console.log('NEXTAUTH_SECRET is missing or too short (needs 32+ characters)');
  console.log('   Generate one with: openssl rand -base64 32');
}

if (process.env.NEXTAUTH_URL) {
  console.log(`NEXTAUTH_URL is set: ${process.env.NEXTAUTH_URL}`);
} else {
  console.log('NEXTAUTH_URL is not set');
  console.log('   Should be: http://localhost:3000');
}

// Summary
console.log('\n=== Summary ===');
console.log('Auth0 configuration is correct!');
console.log('Your app can authenticate with Auth0');
console.log('Ready to implement sign-up and sign-in\n');

console.log('Next steps:');
console.log('1. Create sign-up API route (users will register via Auth0)');
console.log('2. Create sign-in API route (users will login and get tokens)');
console.log('3. Implement JWT verification in API routes\n');
```

***

**`Step 14: Run the Test`**

**Execute the test script:**

```
node scripts/test-auth0.js
```

**Expected output (all tests passing):**

```
=== Testing Auth0 Setup for Expense Tracker ===

Test 1: Environment Variables
AUTH0_DOMAIN is set
AUTH0_CLIENT_ID is set
AUTH0_CLIENT_SECRET is set
AUTH0_AUDIENCE is set

Test 2: Access Token Generation
Successfully obtained access token
Token type: Bearer
Expires in: 86400 seconds
Token length: 831 characters

Test 3: JWT Secret for Token Signing
JWT_SECRET is set (44 characters)

Test 4: NextAuth Configuration
NEXTAUTH_SECRET is set (44 characters)
NEXTAUTH_URL is set: http://localhost:3000

=== Summary ===
Auth0 configuration is correct!
Your app can authenticate with Auth0
Ready to implement sign-up and sign-in

Next steps:
1. Create sign-up API route (users will register via Auth0)
2. Create sign-in API route (users will login and get tokens)
3. Implement JWT verification in API routes
```

***

## **Section 2: Auth0 Authentication API Routes**

**The Why**

Authentication API routes are the bridge between your frontend and Auth0. When users click "Sign Up" or "Sign In," these routes handle the communication with Auth0's servers, create user accounts, validate passwords, and return JWT tokens. This is where authentication actually happens—the frontend collects credentials, the backend verifies them with Auth0, and tokens prove identity for future requests.

Building these routes teaches you the OAuth 2.0 flow used by every modern application. Whether you're building the next Spotify, Airbnb, or startup idea, this pattern stays the same: collect credentials, validate with an authentication service, return tokens, protect resources. Auth0 handles the cryptographic complexity (password hashing, token signing), while your API routes orchestrate the flow. By the end of this section, you'll have working sign-up and sign-in endpoints that employers recognize as production-ready authentication.

**Task:**

* Create sign-up API route that registers new users in Auth0
* Create sign-in API route that validates credentials and returns JWT tokens
* Implement proper error handling for authentication failures
* Return standardized responses with access tokens and user information
* Test authentication flow with different scenarios (success, wrong password, duplicate email)

***

<kbd>**`Step 1: Create Sign-Up API Route`**</kbd>

Create `app/api/auth/signup/route.ts`:

```typescript
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  try {
    const { email, password, name } = await request.json();

    // Validate input
    if (!email || !password) {
      return NextResponse.json(
        { error: 'Email and password are required' },
        { status: 400 }
      );
    }

    // Password validation (Auth0 requires strong passwords)
    if (password.length < 8) {
      return NextResponse.json(
        { error: 'Password must be at least 8 characters' },
        { status: 400 }
      );
    }

    // Check environment variables
    const domain = process.env.AUTH0_DOMAIN;
    const clientId = process.env.AUTH0_CLIENT_ID;

    if (!domain || !clientId) {
      console.error('Missing AUTH0_DOMAIN or AUTH0_CLIENT_ID');
      return NextResponse.json(
        { error: 'Server configuration error' },
        { status: 500 }
      );
    }

    // Use Auth0's public signup endpoint (no Management API needed!)
    // This is the Database Connections signup endpoint
    const signupUrl = `https://${domain}/dbconnections/signup`;

    const response = await fetch(signupUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        client_id: clientId,
        connection: 'Username-Password-Authentication', // Default Auth0 database connection
        email: email,
        password: password,
        name: name || email.split('@')[0],
      }),
    });

    const data = await response.json();

    if (!response.ok) {
      console.error('Auth0 signup error:', data);
      
      // Handle specific Auth0 errors
      if (data.code === 'invalid_password') {
        return NextResponse.json(
          { error: 'Password is too weak. Include uppercase, lowercase, numbers, and special characters.' },
          { status: 400 }
        );
      }
      
      if (data.code === 'user_exists') {
        return NextResponse.json(
          { error: 'An account with this email already exists.' },
          { status: 409 }
        );
      }

      if (data.code === 'invalid_signup') {
        return NextResponse.json(
          { error: 'Invalid sign up. Check password strength requirements.' },
          { status: 400 }
        );
      }

      return NextResponse.json(
        { error: data.description || data.message || 'Sign-up failed' },
        { status: response.status }
      );
    }

    // Success!
    return NextResponse.json({
      success: true,
      message: 'Account created successfully. Please sign in.',
      userId: data._id,
    });

  } catch (error) {
    console.error('Sign-up error:', error);
    return NextResponse.json(
      { error: 'Sign-up failed. Please try again.' },
      { status: 500 }
    );
  }
}
```

**Understanding the Code:**

**Why validate on the server?** Even though your frontend will have validation, you MUST validate on the server too. Attackers can bypass frontend validation by sending direct API requests. Server-side validation is your last line of defense.

**What is `connection: 'Username-Password-Authentication'`?** Auth0 stores users in "connections" (like database tables). The default connection for email/password users is called `Username-Password-Authentication`. Social logins (Google, GitHub) use different connections. Think of connections as different authentication methods.

**Why use `/dbconnections/signup` instead of Management API?** The `/dbconnections/signup` endpoint is a public endpoint designed for user self-registration. It only requires your Client ID, no special Management API permissions needed. This is the correct endpoint for letting users create accounts.

***

<kbd>**`Step 2: Test Sign-Up Endpoint`**</kbd>&#x20;

**Start your development server:**

```bash
npm run dev
```

**Test with curl:**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SuperStrong123!@#","name":"Test User"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signup" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com","password":"SuperStrong123!@#","name":"Test User"}'
```

**Expected success response:**

```json
{
  "success": true,
  "message": "Account created successfully. Please sign in.",
  "userId": "auth0|64a1b2c3d4e5f6789..."
}
```

**Common Password Requirements:**

Auth0's default password policy typically requires:

* At least 8 characters
* At least one lowercase letter (a-z)
* At least one uppercase letter (A-Z)
* At least one number (0-9)
* At least one special character (!, @, #, $, %, ^, &, \*)

**Example strong passwords:**

* `SuperStrong123!@#`
* `MyPassword2024!`
* `SecurePass#99`

***

**Test validation errors:**

Mac/Linux:

```bash
# Missing password
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signup" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com"}'
```

Expected: `{"error":"Email and password are required"}`

**Test duplicate email:**

Run the same successful sign-up command again:

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SuperStrong123!@#","name":"Test User"}'
```

Expected: `{"error":"Invalid sign up. Check password strength requirements."}`

***

<kbd>**`Step 3: Create Sign-In API Route`**</kbd>&#x20;

**Create `app/api/auth/signin/route.ts`:**

<pre class="language-typescript"><code class="lang-typescript">import { NextRequest, NextResponse } from 'next/server';
import jwt from 'jsonwebtoken';

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json();

    // Validate input
    if (!email || !password) {
      return NextResponse.json(
        { error: 'Email and password are required' },
        { status: 400 }
      );
    }

    // Check environment variables
    const domain = process.env.AUTH0_DOMAIN;
    const clientId = process.env.AUTH0_CLIENT_ID;
    const clientSecret = process.env.AUTH0_CLIENT_SECRET;
    const audience = process.env.AUTH0_AUDIENCE;
    const jwtSecret = process.env.JWT_SECRET;

    if (!domain || !clientId || !clientSecret || !audience || !jwtSecret) {
      console.error('Missing required environment variables');
      return NextResponse.json(
        { error: 'Server configuration error' },
        { status: 500 }
      );
    }

    // Use Auth0's token endpoint with Resource Owner Password Grant
    const tokenUrl = `https://${domain}/oauth/token`;

    const response = await fetch(tokenUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        grant_type: 'password',
        username: email,
        password: password,
        client_id: clientId,
        client_secret: clientSecret,
        audience: audience,
        scope: 'openid profile email',
      }),
    });

    const data = await response.json();

    if (!response.ok) {
      console.error('Auth0 token error:', data);
      
      // Handle specific errors
      if (data.error === 'invalid_grant') {
        return NextResponse.json(
          { error: 'Invalid email or password' },
          { status: 401 }
        );
      }

      if (data.error === 'unauthorized_client') {
        return NextResponse.json(
          { 
            error: 'Password grant not enabled. Check Auth0 Settings → Grant Types',
            details: data.error_description 
          },
          { status: 401 }
        );
      }

      if (data.error === 'access_denied') {
        return NextResponse.json(
          { 
            error: 'Access denied. Check Auth0 Settings → Default Directory',
            details: data.error_description 
          },
          { status: 401 }
        );
      }

      return NextResponse.json(
        { 
          error: data.error_description || 'Authentication failed',
          errorCode: data.error 
        },
        { status: response.status }
      );
    }

    // Decode the ID token to get user info
    const idToken = data.id_token;
    const decoded = jwt.decode(idToken) as any;

    // Create our own JWT for the app
    const appToken = jwt.sign(
      {
        userId: decoded.sub,
        email: decoded.email,
        name: decoded.name || decoded.email?.split('@')[0],
      },
      jwtSecret,
      { expiresIn: '7d' }
    );

    // Return tokens
    return NextResponse.json({
      success: true,
      token: appToken,
      user: {
        id: decoded.sub,
        email: decoded.email,
        name: decoded.name || decoded.email?.split('@')[0],
      },
    });

  } catch (error) {
    console.error('Sign-in error:', error);
    return NextResponse.json(
      { error: 'Authentication failed' },
      { status: 500 }
    );
  }
<strong>}
</strong></code></pre>

**Understanding the Code:**

**What is Resource Owner Password Grant?** This OAuth 2.0 grant type exchanges username and password directly for tokens. It's used when you control both the client (your app) and the resource owner (Auth0).

```typescript
grant_type: 'password',
username: email,
password: password,
```

**What tokens does Auth0 return?**

* `access_token`: For API authorization (proves user is authenticated)
* `id_token`: Contains user info (JWT with email, name, sub)
* `token_type`: "Bearer" (how to send the token in requests)

**Why create our own JWT?** Auth0's tokens are designed for Auth0's services. We create our own simpler JWT that contains just what we need (`userId`, `email`, `name`) and is easier to verify in our API routes.

```typescript
// Decode Auth0's ID token to get user info
const decoded = jwt.decode(idToken);
// decoded.sub = user ID (e.g., "auth0|abc123")
// decoded.email = user email
// decoded.name = user name

// Create our own app JWT
const appToken = jwt.sign({ userId, email, name }, jwtSecret, { expiresIn: '7d' });
```

***

<kbd>**`Step 4: Install JWT Package`**</kbd>&#x20;

```bash
npm install jsonwebtoken
npm install -D @types/jsonwebtoken
```

***

<kbd>**`Step 5: Test Sign-In Endpoint`**</kbd>&#x20;

**Restart your dev server** (to reload environment variables):

```bash
npm run dev
```

**Test successful sign-in (use the account you created in Step 2):**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

**Expected success response:**

```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "auth0|64a1b2c3d4e5f6789...",
    "email": "test@example.com",
    "name": "Test User"
  }
}
```

**Save the token!** Copy the `token` value, you'll need it to test protected API routes in the next section.

**Save the token for testing protected routes!**

Copy the `token` value from the response and save it to an environment variable:

Mac/Linux:

```bash
# Replace YOUR_TOKEN_HERE with the actual token from the response above
export TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

Windows (PowerShell):

```powershell
# Replace YOUR_TOKEN_HERE with the actual token from the response above
$TOKEN = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

**Verify the token is saved:**

Mac/Linux:

```bash
echo $TOKEN
```

Windows (PowerShell):

```powershell
echo $TOKEN
```

You should see your full token printed out.

***

**Test invalid credentials:**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"wrongpassword"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com","password":"wrongpassword"}'

```

```
Expected: `{"error":"Invalid email or password"}`
```

***

<kbd>**`Step 6: Understand JWT Token Structure`**</kbd>

Now that you can obtain tokens, let's understand what's inside them.

**What is a JWT?**

JWT (JSON Web Token) is a compact, URL-safe way to represent claims between two parties. It's the industry standard for stateless authentication.

**JWT Structure:**

A JWT has three parts separated by dots (`.`):

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
│                                      │                                                                              │
└─────────── Header ───────────────────┴─────────────────────── Payload ───────────────────────────────────────────────┴─────────── Signature ───────────
```

**1. Header** - Algorithm and token type:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**2. Payload** - The actual data (claims):

```json
{
  "userId": "auth0|64a1b2c3d4e5f6789",
  "email": "test@example.com",
  "name": "Test User",
  "iat": 1699900000,
  "exp": 1700504800
}
```

**3. Signature** - Cryptographic proof that the token hasn't been tampered with

***

Decode Your Token

**Create `scripts/decode-jwt.js`:**

```javascript
import jwt from 'jsonwebtoken';

// Paste your token here (from the sign-in response)
const token = 'YOUR_TOKEN_HERE';

// Decode without verification (just to see contents)
const decoded = jwt.decode(token, { complete: true });

console.log('=== JWT Token Structure ===\n');

console.log('Header:');
console.log(JSON.stringify(decoded.header, null, 2));

console.log('\nPayload:');
console.log(JSON.stringify(decoded.payload, null, 2));

// Show expiration in human-readable format
if (decoded.payload.exp) {
  const expDate = new Date(decoded.payload.exp * 1000);
  console.log(`\nExpires: ${expDate.toLocaleString()}`);
}

if (decoded.payload.iat) {
  const iatDate = new Date(decoded.payload.iat * 1000);
  console.log(`Issued: ${iatDate.toLocaleString()}`);
}
```

**Replace `'YOUR_TOKEN_HERE'`** with the actual token from your sign-in response.

**Run the script:**

```bash
node scripts/decode-jwt.js
```

**Expected output:**

```
=== JWT Token Structure ===

Header:
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload:
{
  "userId": "auth0|64a1b2c3d4e5f6789",
  "email": "test@example.com",
  "name": "Test User",
  "iat": 1699900000,
  "exp": 1700504800
}

Expires: Wed Nov 20 2024 10:00:00 AM
Issued: Wed Nov 13 2024 10:00:00 AM
```

#### Why JWTs for Authentication?

**Advantages:**

* **Stateless:** Server doesn't need to store session data
* **Scalable:** Works across multiple servers without shared session storage
* **Self-contained:** All user info is in the token
* **Secure:** Cryptographic signature prevents tampering
* **Cross-domain:** Can be used across different domains/services

**How it works in your app:**

1. User signs in → Server creates JWT with user data
2. Client stores JWT (localStorage or cookie)
3. Client sends JWT with each API request (`Authorization: Bearer <token>`)
4. Server verifies JWT signature → trusts the payload
5. Server uses `userId` from payload to fetch user's data

***

## **Section 3:**  Auth0 Middleware (JWT Token Validation)

**The Why**

The biggest security mistake developers make is trusting data from the client. If your API accepts a userId from the request body, an attacker can send someone else's userId and access their data. Authentication middleware solves this by validating JWT tokens server-side and extracting the real userId from the cryptographically signed token. This pattern is used at every company with secure APIs. Learning middleware now prepares you for protecting routes in any framework (Express, FastAPI, Django, Rails).

Middleware sits between the client's request and your API logic, acting as a security guard. It checks credentials (JWT tokens) before letting requests through. Auth0 signed the token with a private key, and middleware verifies the signature using Auth0's public key. If the signature is valid, we know Auth0 created the token and it wasn't tampered with; the userId inside is trustworthy. This prevents attackers from faking tokens or modifying the userId to access other users' data.

**Task:**

* Install JWT verification libraries for Auth0 tokens
* Create reusable authentication middleware function
* Validate JWT tokens using Auth0's public keys (JWKS)
* Extract authenticated userId from verified tokens
* Protect API routes from unauthorized access
* Handle authentication errors gracefully with clear responses

***

<kbd>**`Step 1: Install JWT Verification Library`**</kbd>

Install the libraries for verifying Auth0 JWT tokens:

**Mac/Linux/Windows (PowerShell):**

```bash
npm install jsonwebtoken
npm install -D @types/jsonwebtoken @types/node
```

**Why these libraries:**

* **jsonwebtoken**: Decodes and verifies JWT tokens (checks signatures)
* **@types packages**: Provide TypeScript type definitions for better autocomplete and error checking

***

<kbd>**`Step 2: Create Authentication Middleware`**</kbd>

Create `lib/auth-middleware.ts`:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import jwt from 'jsonwebtoken';

// Authentication middleware function
export async function authenticateRequest(
  request: NextRequest
): Promise<{ userId: string; email: string; name: string } | NextResponse> {
  try {
    // Step 1: Extract token from Authorization header
    const authHeader = request.headers.get('authorization');
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return NextResponse.json(
        { error: 'Missing or invalid authorization header' },
        { status: 401 }
      );
    }

    // Extract token (format: "Bearer TOKEN_HERE")
    const token = authHeader.substring(7); // Remove "Bearer " prefix

    // Step 2: Get JWT secret
    const jwtSecret = process.env.JWT_SECRET;
    
    if (!jwtSecret) {
      console.error('JWT_SECRET is not configured');
      return NextResponse.json(
        { error: 'Server configuration error' },
        { status: 500 }
      );
    }

    // Step 3: Verify our app's JWT token (not Auth0's token)
    const decoded = jwt.verify(token, jwtSecret) as {
      userId: string;
      email: string;
      name: string;
      iat: number;
      exp: number;
    };

    // Step 4: Return user information from verified token
    return {
      userId: decoded.userId,
      email: decoded.email,
      name: decoded.name,
    };

  } catch (error: any) {
    // Handle different types of JWT errors
    if (error.name === 'TokenExpiredError') {
      return NextResponse.json(
        { error: 'Token has expired. Please sign in again.' },
        { status: 401 }
      );
    }

    if (error.name === 'JsonWebTokenError') {
      return NextResponse.json(
        { error: 'Invalid token. Please sign in again.' },
        { status: 401 }
      );
    }

    console.error('Authentication error:', error);
    return NextResponse.json(
      { error: 'Authentication failed' },
      { status: 401 }
    );
  }
}

// Helper function for cleaner route handlers
export async function withAuth(
  request: NextRequest,
  handler: (userId: string, email: string, name: string) => Promise<NextResponse>
): Promise<NextResponse> {
  const authResult = await authenticateRequest(request);
  
  if (authResult instanceof NextResponse) {
    return authResult; // Return error response
  }
  
  // Call the handler with authenticated user data
  return handler(authResult.userId, authResult.email, authResult.name);
}

// Type for authenticated requests (useful for protected routes)
export interface AuthenticatedRequest extends NextRequest {
  auth: {
    userId: string;
    email: string;
    name: string;
  };
}
```

**Understanding the Code:**

**What does jwt.verify() do?**&#x20;

When you call `jwt.verify(token, getKey, options)`, it:

1. Decodes the JWT header to find the Key ID (kid)
2. Calls `getKey()` to fetch Auth0's public key for that kid
3. Uses the public key to verify the token's signature
4. Checks if the token is expired (compares `exp` claim to current time)
5. Checks if issuer and audience match your Auth0 tenant
6. Returns decoded payload if everything is valid

Think of it like verifying a signed document: Auth0 signed with their private key, we verify with their public key.

**Why check `issuer` and `audience`?**

* **issuer**: Ensures the token came from YOUR Auth0 tenant (not someone else's)
* **audience**: Ensures the token was created for YOUR API (not someone else's API)

Without these checks, an attacker could use a token from a different Auth0 tenant or different application.

**What is the `sub` claim?**&#x20;

"Subject" (sub) is the standard JWT claim for user identity. Auth0 formats it like `auth0|507f1f77bcf86cd799439011`. This is the TRUSTED userId we'll use to filter database queries. It came from Auth0's signed token, so we know it's legitimate.

***

<kbd>**`Step 3: Create a Test Protected Route`**</kbd>

Let's create a simple API route to test our middleware.

Create `app/api/protected/route.ts`:

```tsx
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest } from '@/lib/auth-middleware';

export async function GET(request: NextRequest) {
  // Step 1: Authenticate the request
  const authResult = await authenticateRequest(request);

  // Step 2: Check if authentication failed
  if (authResult instanceof NextResponse) {
    // authenticateRequest returned an error response
    return authResult;
  }

  // Step 3: Authentication succeeded - use the authenticated user data
  const { userId, email, name } = authResult;

  // Step 4: Return protected data
  return NextResponse.json({
    message: 'This is protected data',
    user: {
      userId,
      email,
      name,
    },
  });
}
```

**Understanding the Pattern:**

This pattern appears in EVERY protected API route:

```typescript
// 1. Authenticate
const authResult = await authenticateRequest(request);

// 2. Check for errors
if (authResult instanceof NextResponse) {
  return authResult; // Return the error response
}

// 3. Extract userId
const { userId } = authResult;

// 4. Use userId to filter database queries
// This ensures users can ONLY access their own data
```

This three-step pattern prevents IDOR (Insecure Direct Object Reference) vulnerabilities; the #1 API security issue. "Insecure direct object references (IDOR) are a type of access control vulnerability that arises when an application uses user-supplied input to access objects directly." - [PortSwigger](https://portswigger.net/web-security/access-control/idor).

***

<kbd>**`Step 4: Test Protected Route Without Token`**</kbd>

Start your Next.js development server (if not already running):

```bash
npm run dev
```

**Try accessing the protected route without a token:**

**Mac/Linux:**

```bash
curl http://localhost:3000/api/protected
```

**Windows (PowerShell):**

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/protected"
```

**Expected response:**

```json
{
  "error": "Missing or invalide authorization header"
}
```

**HTTP Status Code:** 401 (Unauthorized)

This proves the route is protected and you can't access it without authentication.

***

<kbd>**`Step 5: Test Protected Route With Valid Token`**</kbd>&#x20;

First, sign in to get a token (if you don't have one already):

**Mac/Linux:**

```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

**Windows (PowerShell):**

```bash
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

**Copy the `token` from the response.**

**Now use the token to access the protected route:**

Mac/Linux:

```bash
curl http://localhost:3000/api/protected \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/protected" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

**Replace `YOUR_TOKEN_HERE`** with your actual token.

**Expected response:**

```json
{
  "message": "This is protected data",
  "user": {
    "userId": "auth0|64a1b2c3d4e5f6789...",
    "email": "test@example.com",
    "name": "Test User"
  }
}
```

Success! The middleware validated your token, extracted your userId, and returned it safely.

***

<kbd>**Step 6: Test Token Expiration**</kbd>&#x20;

JWT tokens expire after a certain time (we set it to 7 days in our sign-in route). Let's understand what happens with an invalid token.

**Manually test with an invalid token:**

**Mac/Linux:**

```bash
curl http://localhost:3000/api/protected \
  -H "Authorization: Bearer invalid.token.here"
```

**Windows (PowerShell):**

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/protected" `
  -Headers @{"Authorization"="Bearer invalid.token.here"}
```

**Expected response:**

```json
{
  "error": "Invalid token. Please sign in again."
}
```

This proves the signature verification works, you can't fake a token.

***

<kbd>**`Step 7: Understanding the Security Flow`**</kbd>&#x20;

Here's what happens when you make an authenticated request:

**Client Side:**

1. User signs in → Gets JWT token from `/api/auth/signin`
2. Client stores token (localStorage/cookie)
3. Client includes token in request header: `Authorization: Bearer <token>`

**Server Side (Middleware):**&#x20;

4\. Middleware extracts token from `Authorization` header&#x20;

5\. Middleware verifies token signature using `JWT_SECRET`&#x20;

6\. Middleware checks token expiration (`exp` claim)&#x20;

7\. Middleware extracts `userId`, `email`, `name` from verified token

**API Route:**&#x20;

8\. Uses authenticated `userId` to query database&#x20;

9\. Returns only data belonging to that user

**Why this is secure:**

* **Step 5:** Signature verification proves WE created the token (using JWT\_SECRET)
* **Step 6:** Expiration check prevents old tokens from working forever
* **Step 7:** `userId` came from verified token, not client input
* **Step 8:** Database queries use trusted `userId`, preventing data leaks

**What attackers CANNOT do:**

* Create fake tokens (don't have your `JWT_SECRET`)
* Modify `userId` in token (breaks signature)
* Use expired tokens (middleware rejects them)
* Send someone else's `userId` in request body (middleware ignores it, uses token's `userId`)

***

<kbd>**Step 8: The Security Pattern You Must Remember**</kbd>&#x20;

**Wrong Way (VULNERABLE):**

```typescript
// DON'T DO THIS - VULNERABLE TO ATTACKS!
export async function GET(request: NextRequest) {
  const { userId } = await request.json(); // User can send ANY userId
  
  // Attacker changes request body to someone else's userId
  const expenses = await db.select().from(expenses).where(eq(expenses.userId, userId));
  
  return NextResponse.json({ expenses });
}
```

**Why this is dangerous:**

1. Attacker opens browser dev tools
2. Changes request body: `{"userId": "someone-else-id"}`
3. Gets access to another user's expenses
4. No authentication check. Anyone can request any user's data

**Right Way (SECURE):**

```typescript
// DO THIS - SECURE!
export async function GET(request: NextRequest) {
  // Step 1: Authenticate first
  const authResult = await authenticateRequest(request);
  if (authResult instanceof NextResponse) return authResult;
  
  // Step 2: Get userId from VERIFIED token (not from request body)
  const { userId } = authResult;
  
  // Step 3: Use authenticated userId to filter database query
  const expenses = await db.select().from(expenses).where(eq(expenses.userId, userId));
  
  return NextResponse.json({ expenses });
}
```

**Why this is secure:**

1. Token is cryptographically signed with `JWT_SECRET`
2. Only your server has the `JWT_SECRET` to create valid tokens
3. Middleware verifies the signature using `JWT_SECRET`
4. If signature is valid, we know the `userId` is legitimate
5. Attacker cannot fake a token without your `JWT_SECRET`

***

<kbd>**`Step 9: Create a More Realistic Protected Route`**</kbd>

Let's create a route that demonstrates the actual pattern you'll use for expenses.

**Create `app/api/test-user-data/route.ts`:**

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest } from '@/lib/auth-middleware';

export async function GET(request: NextRequest) {
  // Step 1: Authenticate
  const authResult = await authenticateRequest(request);
  
  // Step 2: Check for authentication errors
  if (authResult instanceof NextResponse) {
    return authResult;
  }
  
  // Step 3: Extract userId (TRUSTED - came from verified token)
  const { userId, email, name } = authResult;
  
  // Step 4: Simulate fetching user-specific data
  // In a real app, this would be a database query filtered by userId
  const userData = {
    userId: userId,
    email: email,
    name: name,
    // This would come from the database in a real app:
    expenseCount: 5,
    totalSpent: 250.00,
    categories: ['Food', 'Transportation', 'Entertainment'],
  };
  
  // Step 5: Return data for THIS user only
  return NextResponse.json({
    message: 'User-specific data retrieved successfully',
    data: userData,
  });
}
```

**Test with User 1:**

Mac/Linux:

```bash
curl http://localhost:3000/api/test-user-data \
  -H "Authorization: Bearer $TOKEN"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/test-user-data" `
  -Headers @{"Authorization"="Bearer $TOKEN"}
```

***

## Section 4: PostgreSQL with Drizzle ORM Setup

**The Why**

Expense data needs relationships, complex queries, and data integrity guarantees that a simple key-value store can't provide. PostgreSQL is the industry standard for relational data. It powers Instagram, Spotify, and Reddit's core databases. Drizzle ORM makes PostgreSQL feel like TypeScript, giving you autocomplete, type checking, and compile-time safety for database queries. Learning SQL through an ORM teaches you database fundamentals while avoiding raw SQL vulnerabilities like SQL injection. This week you're setting up the database foundation that will store all your expense data for the rest of the course.

**Task:**

* Set up PostgreSQL locally using Docker
* Install and configure Drizzle ORM with TypeScript
* Define database schema for expenses table
* Run migrations to create database tables
* Verify database connection and schema
* Understand Drizzle query patterns

***

<kbd>**`Step 1: Set Up PostgreSQL with Docker`**</kbd>

Update your `docker-compose.yml` to add PostgreSQL:

```yaml
version: '3.8'

services:
  localstack:
    image: localstack/localstack:latest
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3
      - DEBUG=1
      - DATA_DIR=/tmp/localstack/data
    volumes:
      - "./localstack-data:/tmp/localstack"
      - "/var/run/docker.sock:/var/run/docker.sock"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4566/_localstack/health"]
      interval: 10s
      timeout: 5s
      retries: 5

  postgres:
    image: postgres:15-alpine
    container_name: expense-tracker-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: expensetracker
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:
```

**Why PostgreSQL 15 Alpine:**

* **postgres:15**: Latest stable PostgreSQL version
* **alpine**: Lightweight Linux distribution (smaller Docker image)
* **Port 5432**: Standard PostgreSQL port
* **Healthcheck**: Ensures container is ready before accepting connections
* **Volume**: Saves data to your computer so it persists across container restarts

Start the PostgreSQL container:

**Mac/Linux/Windows (PowerShell):**

```bash
docker-compose up -d postgres
```

**Verify PostgreSQL is running:**

Mac/Linux/Windows (PowerShell):

```bash
docker-compose ps
```

**Expected output:**

```
NAME                        IMAGE                   STATUS
expense-tracker-postgres    postgres:15-alpine      Up (healthy)
```

***

<kbd>**`Step 2: Add PostgreSQL Connection URL to Environment Variables`**</kbd>

**Add to `.env.local`:**

```bash
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/expensetracker
```

**Understanding the connection string:**

```
postgresql://username:password@host:port/database
           ↑        ↑         ↑    ↑    ↑
           postgres postgres  localhost 5432 expensetracker
```

* **Protocol:** `postgresql://`
* **Username:** `postgres` (default PostgreSQL user)
* **Password:** `postgres` (from docker-compose.yml)
* **Host:** `localhost` (database is on your machine)
* **Port:** `5432` (standard PostgreSQL port)
* **Database:** `expensetracker` (from docker-compose.yml)

***

<kbd>**`Step 3: Install Drizzle ORM and PostgreSQL Driver`**</kbd>

Mac/Linux/Windows (PowerShell):

```bash
npm install drizzle-orm postgres dotenv
npm install -D drizzle-kit tsx
```

**What each package does:**

* `drizzle-orm`: The ORM itself—lets you query PostgreSQL using TypeScript
* `postgres`: JavaScript library that connects to PostgreSQL database
* `dotenv`: Loads environment variables from `.env.local` into `process.env`
* `drizzle-kit`: Command-line tool for creating migrations (schema changes) \[dev dependency]
* `tsx`: TypeScript execution tool for running `.ts` scripts \[dev dependency]

***

<kbd>**`Step 4: Configure Drizzle Kit`**</kbd>

**Create `drizzle.config.ts` in your project root:**

```typescript
import type { Config } from 'drizzle-kit';
import * as dotenv from 'dotenv';

// Load environment variables
dotenv.config({ path: '.env.local' });

export default {
  schema: './lib/db/schema.ts',
  out: './drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
} satisfies Config;
```

**What this configuration does:**

* `schema`: Path to your database schema file (where you define tables)
* `out`: Directory where migration files will be generated
* `dialect`: The database type (PostgreSQL, MySQL, SQLite, etc.)
* `dbCredentials`: Connection string from `.env.local`

***

<kbd>**`Step 5: Define Database Schema`**</kbd>

**Create `lib/db/schema.ts`:**

```typescript
import { pgTable, uuid, varchar, decimal, text, timestamp } from 'drizzle-orm/pg-core';

export const expenses = pgTable('expenses', {
  id: uuid('id').defaultRandom().primaryKey(),
  userId: varchar('user_id', { length: 255 }).notNull(),
  amount: decimal('amount', { precision: 10, scale: 2 }).notNull(),
  category: varchar('category', { length: 100 }).notNull(),
  description: text('description'),
  date: timestamp('date').notNull(),
  receiptUrl: text('receipt_url'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});
```

**Understanding the Schema:**

**SQL Equivalent:**

```sql
CREATE TABLE expenses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id VARCHAR(255) NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  category VARCHAR(100) NOT NULL,
  description TEXT,
  date TIMESTAMP NOT NULL,
  receipt_url TEXT,
  created_at TIMESTAMP DEFAULT NOW() NOT NULL,
  updated_at TIMESTAMP DEFAULT NOW() NOT NULL
);
```

**Why each field matters:**

* `id`: Unique identifier (UUID) so you can reference specific expenses
* `userId`: Links expense to owner—**critical for data isolation** (from Auth0 token)
* `amount`: The money value—`decimal` prevents rounding errors (0.1 + 0.2 = 0.3, not 0.30000000000000004)
* `category`: Enables filtering and grouping ("show me all Food expenses")
* `description`: Optional context ("lunch with team", "taxi to airport")
* `date`: When expense occurred (may differ from when it was entered)
* `receiptUrl`: Links to S3 uploaded receipt image
* `createdAt`: Audit trail—when was this expense added to database
* `updatedAt`: Audit trail—when was this expense last modified

**Data Types Explained:**

* `uuid()`: Universally unique identifier (e.g., `123e4567-e89b-12d3-a456-426614174000`)
* `varchar(length)`: Variable-length string with maximum length
* `decimal(precision, scale)`: Fixed-point number (precision=total digits, scale=decimal places)
* `text()`: Unlimited length string
* `timestamp()`: Date and time (e.g., `2024-11-27 14:30:00`)

***

<kbd>**`Step 6: Create Database Connection Helper`**</kbd>

**Create `lib/db/index.ts`:**

```typescript
// Load environment variables for scripts
// (Next.js automatically loads .env.local, but scripts don't)
import { config } from 'dotenv';
config({ path: '.env.local' });

import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from './schema';

// Check for DATABASE_URL
if (!process.env.DATABASE_URL) {
  throw new Error(
    'DATABASE_URL is not set in environment variables. ' +
    'Make sure .env.local exists with DATABASE_URL=postgresql://postgres:postgres@localhost:5432/expensetracker'
  );
}

// Create PostgreSQL connection
const queryClient = postgres(process.env.DATABASE_URL);

// Create Drizzle database instance
export const db = drizzle(queryClient, { schema });
```

**What this does:**

* **Loads `.env.local` automatically**: The `dotenv.config()` at the top ensures environment variables are loaded both in Next.js API routes and in standalone scripts
* **Validates DATABASE\_URL**: Throws a helpful error if the connection string is missing
* **Creates connection pool**: The `postgres()` function creates a connection pool for efficient database access
* **Exports Drizzle instance**: The `db` object is what you'll use to query the database

**What is a connection pool?**

Opening database connections is slow (like dialing a phone number). A pool keeps connections open and reuses them (like speed dial).

**Without pool:** Open → Query → Close → Open → Query → Close (slow)\
**With pool:** Query → Query → Query (fast—connection stays open)

Think of it like keeping a phone line open for multiple conversations instead of hanging up and redialing every time.

The `postgres` library handles connection pooling automatically.

***

<kbd>**`Step 7: Generate and Run First Migration`**</kbd>

**What are migrations?**

Think of migrations like Git commits for your database schema. Just like Git tracks code changes over time, migrations track database structure changes.

**Without migrations (dangerous):**

* Change schema.ts
* Manually run SQL commands
* Hope you remember what you changed
* Team members have different database structures
* Production database gets out of sync

**With migrations (safe):**

* Change schema.ts
* Generate migration (Drizzle creates SQL from your changes)
* Commit migration to Git
* Team runs same migrations = everyone has same database
* Deploy migrations to production safely

**Why migrations matter:**

* **Version Control**: Track schema changes in Git
* **Team Sync**: Everyone runs same migrations = same database structure
* **Deployment**: Production database gets updated safely
* **Rollback**: Can undo changes if something breaks

***

**Generate the migration SQL from your schema:**

Mac/Linux/Windows (PowerShell):

```bash
npx drizzle-kit generate
```

**Expected output:**

```
Reading schema from lib/db/schema.ts
Generating migration...
✓ Migration generated successfully!
Migration file: drizzle/0000_initial.sql
```

**Check what SQL was generated:**

Mac/Linux:

```bash
cat drizzle/0000_*.sql
```

Windows (PowerShell):

```powershell
Get-Content drizzle/0000_*.sql
```

**Expected SQL (simplified):**

```sql
CREATE TABLE IF NOT EXISTS "expenses" (
  "id" uuid PRIMARY KEY DEFAULT gen_random_uuid() NOT NULL,
  "user_id" varchar(255) NOT NULL,
  "amount" numeric(10, 2) NOT NULL,
  "category" varchar(100) NOT NULL,
  "description" text,
  "date" timestamp NOT NULL,
  "receipt_url" text,
  "created_at" timestamp DEFAULT now() NOT NULL,
  "updated_at" timestamp DEFAULT now() NOT NULL
);
```

This is the actual SQL that will run against your database.

***

**Run the migration to create the table:**

Mac/Linux/Windows (PowerShell):

```bash
npx drizzle-kit push
```

**Expected output:**

```
Reading schema from lib/db/schema.ts
Connecting to database...
✓ Connected successfully
Applying migrations...
✓ Migration 0000_initial.sql applied
✓ Database is up to date!
```

***

<kbd>**`Step 8: Test Database Connection with Simple Query`**</kbd>

**Check that the table was created:**

Mac/Linux/Windows (PowerShell):

```typescript
docker exec -it expense-tracker-postgres psql -U postgres -d expensetracker -c "\dt"
```

**Expected output:**

```
          List of relations
 Schema |   Name   | Type  |  Owner   
--------+----------+-------+----------
 public | expenses | table | postgres
(1 row)
```

**Check the table structure:**

Mac/Linux/Windows (PowerShell):

```
docker exec -it expense-tracker-postgres psql -U postgres -d expensetracker -c "\d expenses"
```

**Expected output:**

```
                                Table "public.expenses"
    Column    |           Type           | Collation | Nullable |      Default       
--------------+--------------------------+-----------+----------+--------------------
 id           | uuid                     |           | not null | gen_random_uuid()
 user_id      | character varying(255)   |           | not null | 
 amount       | numeric(10,2)            |           | not null | 
 category     | character varying(100)   |           | not null | 
 description  | text                     |           |          | 
 date         | timestamp without time zone |        | not null | 
 receipt_url  | text                     |           |          | 
 created_at   | timestamp without time zone |        | not null | now()
 updated_at   | timestamp without time zone |        | not null | now()
Indexes:
    "expenses_pkey" PRIMARY KEY, btree (id)
```

Perfect! Your table exists with all the correct columns and data types.

***

<kbd>**`Step 9: Install Drizzle Studio (Optional Visual Tool)`**</kbd>

Drizzle Studio is a visual database browser (like phpMyAdmin but better).

**Install globally:**

Mac/Linux/Windows (PowerShell):

```bash
npm install -g drizzle-kit
```

**Run Drizzle Studio:**

Mac/Linux/Windows (PowerShell):

```bash
npx drizzle-kit studio
```

**Expected output:**

```
Drizzle Studio is running on http://localhost:4983
```

You'll see:

* Your `expenses` table
* Ability to view data
* Add/edit/delete rows manually
* Explore schema visually

**Stop Drizzle Studio:** Press `Ctrl+C` in the terminal.

***

<kbd>**`Step 10: Test Database Connection with Simple Query`**</kbd>

Let's verify everything works by running a test query.

**Create `scripts/test-db.ts`:**

```typescript
import { db } from '../lib/db/index.js';
import { expenses } from '../lib/db/schema.js';
import { eq } from 'drizzle-orm';

async function testDatabase() {
  console.log('=== Testing Database Connection ===\n');

  try {
    // Test 1: Check connection
    console.log('Test 1: Database Connection');
    console.log('Attempting to connect to database...');
    
    // Try to query the expenses table
    const result = await db.select().from(expenses).limit(1);
    console.log('Successfully connected to database');
    console.log(`Expenses table exists`);
    console.log(`Current row count: ${result.length}\n`);

    // Test 2: Insert a test record
    console.log('Test 2: Insert Test Record');
    const testExpense = {
      userId: 'test-user-123',
      amount: '50.00',
      category: 'Food',
      description: 'Test expense',
      date: new Date(),
      receiptUrl: null,
    };

    const inserted = await db.insert(expenses).values(testExpense).returning();
    console.log('Test expense inserted successfully');
    console.log(`Inserted ID: ${inserted[0].id}\n`);

    // Test 3: Query the test record
    console.log('Test 3: Query Test Record');
    const queried = await db.select().from(expenses).limit(5);
    console.log(`Found ${queried.length} expense(s)`);
    console.log('Sample data:', JSON.stringify(queried[0], null, 2));
    console.log();

    // Test 4: Clean up test data
    console.log('Test 4: Clean Up Test Data');
    const deleted = await db
      .delete(expenses)
      .where(eq(expenses.userId, 'test-user-123'))
      .returning();
    console.log(`Deleted ${deleted.length} test record(s)\n`);

    console.log('=== All Tests Passed! ===');
    console.log('Database connection works');
    console.log('Can insert data');
    console.log('Can query data');
    console.log('Can delete data');
    console.log('\nYour database is ready for use!\n');

    process.exit(0);
  } catch (error) {
    console.error('Database test failed:', error);
    process.exit(1);
  }
}

testDatabase();
```

**Note:** The script is simpler now because `lib/db/index.ts` handles loading `.env.local` automatically. You don't need to load dotenv in every script.

**Run the test:**

Mac/Linux/Windows (PowerShell):

```bash
npx tsx scripts/test-db.ts
```

**Expected output:**

```
=== Testing Database Connection ===

Test 1: Database Connection
Attempting to connect to database...
Successfully connected to database
Expenses table exists
Current row count: 0

Test 2: Insert Test Record
Test expense inserted successfully
Inserted ID: 170b7200-3e16-4de8-8259-16f73237b451

Test 3: Query Test Record
Found 1 expense(s)
Sample data: {
  "id": "170b7200-3e16-4de8-8259-16f73237b451",
  "userId": "test-user-123",
  "amount": "50.00",
  "category": "Food",
  "description": "Test expense",
  "date": "2025-11-27T13:40:04.399Z",
  "receiptUrl": null,
  "createdAt": "2025-11-27T13:40:04.400Z",
  "updatedAt": "2025-11-27T13:40:04.400Z"
}

Test 4: Clean Up Test Data
✓ Deleted 1 test record(s)

=== All Tests Passed! ===
Database connection works
Can insert data
Can query data
Can delete data

Your database is ready for use!
```

***

<kbd>**`Step 11: Understanding Drizzle Query Patterns`**</kbd>&#x20;

**Common Drizzle query patterns you'll use:**

#### Select (Query)

```typescript
// Get all expenses
const allExpenses = await db.select().from(expenses);

// Get expenses with filter
const userExpenses = await db
  .select()
  .from(expenses)
  .where(eq(expenses.userId, 'auth0|123'));

// Get with multiple conditions
const filtered = await db
  .select()
  .from(expenses)
  .where(
    and(
      eq(expenses.userId, 'auth0|123'),
      eq(expenses.category, 'Food')
    )
  );
```

#### Insert

```typescript
// Insert one expense
const newExpense = await db
  .insert(expenses)
  .values({
    userId: 'auth0|123',
    amount: '25.50',
    category: 'Food',
    description: 'Lunch',
    date: new Date(),
  })
  .returning(); // Returns the inserted row

// Insert multiple expenses
const multiple = await db
  .insert(expenses)
  .values([
    { userId: 'auth0|123', amount: '10.00', category: 'Food', date: new Date() },
    { userId: 'auth0|123', amount: '20.00', category: 'Transport', date: new Date() },
  ])
  .returning();
```

#### Update

```typescript
// Update a specific expense
const updated = await db
  .update(expenses)
  .set({ 
    amount: '30.00', 
    updatedAt: new Date() 
  })
  .where(
    and(
      eq(expenses.id, expenseId),
      eq(expenses.userId, authenticatedUserId) // Security: only update user's own expenses
    )
  )
  .returning();
```

#### Delete

```typescript
// Delete a specific expense
const deleted = await db
  .delete(expenses)
  .where(
    and(
      eq(expenses.id, expenseId),
      eq(expenses.userId, authenticatedUserId) // Security: only delete user's own expenses
    )
  )
  .returning();
```

***

#### Drizzle vs Raw SQL

**Drizzle (Type-Safe):**

```typescript
const expenses = await db
  .select()
  .from(expenses)
  .where(eq(expenses.userId, userId));
// TypeScript knows the shape of expenses
// Autocomplete for column names
// Compile-time type checking
// No SQL injection possible
```

**Raw SQL (Error-Prone):**

```typescript
const expenses = await db.execute(
  `SELECT * FROM expenses WHERE user_id = '${userId}'`
);
// No type safety
// No autocomplete
// SQL injection vulnerability!
// Typos only caught at runtime
```

**Why Drizzle is better:**

1. **Type Safety**: TypeScript catches errors before runtime
2. **Autocomplete**: Your IDE suggests column names
3. **SQL Injection Protection**: Query builders prevent injection attacks
4. **Refactoring**: Rename a column, TypeScript finds all usages
5. **Learning**: You learn SQL concepts through TypeScript syntax

***

## Section 5: User Data Isolation Patterns

**The Why**

The most critical security pattern in multi-user applications is data isolation; ensuring users can only access their own data. Every major data breach involves someone accessing data they shouldn't (think Facebook, Equifax, Capital One). The pattern you're learning today, filtering every query by authenticated `userId`, is how companies prevent these breaches. This isn't just about your expense tracker; this pattern applies to every application with user accounts. Master this now, and you'll never accidentally build a security vulnerability into your apps.

**Task:**

* Implement userId filtering in all database queries
* Create expense CRUD API routes with proper isolation
* Prevent users from accessing other users' expenses
* Test data isolation with multiple user accounts
* Understand common security vulnerabilities and how to prevent them

***

<kbd>**`Step 1: The Security Principle - Never Trust the Client`**</kbd>

**Wrong Way (VULNERABLE):**

```typescript
// DON'T DO THIS - VULNERABLE TO ATTACKS!
export async function GET(request: NextRequest) {
  const { userId } = await request.json(); // User can send ANY userId
  
  // Attacker changes request body to someone else's userId
  const userExpenses = await db
    .select()
    .from(expenses)
    .where(eq(expenses.userId, userId));
  
  return NextResponse.json({ expenses: userExpenses });
}
```

**Why this is dangerous:**

* Attacker opens browser dev tools
* Changes request body: `{"userId": "someone-else-id"}`
* Gets access to another user's expenses
* No authentication check; anyone can request any user's data

**Right Way (SECURE):**

```typescript
// DO THIS - SECURE!
import { authenticateRequest } from '@/lib/auth-middleware';
import { eq } from 'drizzle-orm';

export async function GET(request: NextRequest) {
  // Step 1: Authenticate FIRST
  const authResult = await authenticateRequest(request);
  if (authResult instanceof NextResponse) return authResult;
  
  // Step 2: Get userId from VERIFIED token (not from request body)
  const { userId } = authResult;
  
  // Step 3: Use authenticated userId to filter database query
  const userExpenses = await db
    .select()
    .from(expenses)
    .where(eq(expenses.userId, userId));
  
  return NextResponse.json({ expenses: userExpenses });
}
```

**Why this is secure:**

1. Token is cryptographically signed with `JWT_SECRET`
2. Only your server has the `JWT_SECRET` to create valid tokens
3. Middleware verifies the signature using `JWT_SECRET`
4. If signature is valid, we know the userId is legitimate
5. Attacker cannot fake a token without your `JWT_SECRET`

***

<kbd>**`Step 2: Create Expenses CRUD API Routes`**</kbd>

Create `app/api/expenses/route.ts`:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest } from '@/lib/auth-middleware';
import { db } from '@/lib/db';
import { expenses } from '@/lib/db/schema';
import { eq } from 'drizzle-orm';

// GET /api/expenses - Get all expenses for authenticated user
export async function GET(request: NextRequest) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;
    
    // Step 2: Extract authenticated userId
    const { userId } = authResult;
    
    // Step 3: Query database - FILTERED by authenticated userId
    const userExpenses = await db
      .select()
      .from(expenses)
      .where(eq(expenses.userId, userId))
      .orderBy(expenses.date);
    
    // Step 4: Return only THIS user's expenses
    return NextResponse.json({
      expenses: userExpenses,
      count: userExpenses.length,
    });
    
  } catch (error) {
    console.error('Get expenses error:', error);
    return NextResponse.json(
      { error: 'Failed to fetch expenses' },
      { status: 500 }
    );
  }
}

// POST /api/expenses - Create new expense for authenticated user
export async function POST(request: NextRequest) {
  try {
    // Step 1: Authenticate FIRST (before touching request body)
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;
    
    // Step 2: Extract authenticated userId
    const { userId } = authResult;
    
    // Step 3: Get expense data from request body
    const body = await request.json();
    const { amount, category, description, date, receiptUrl } = body;
    
    // Step 4: Validate required fields
    if (!amount || !category || !date) {
      return NextResponse.json(
        { error: 'Amount, category, and date are required' },
        { status: 400 }
      );
    }
    
    // Step 5: Insert expense with AUTHENTICATED userId (not from request body!)
    const newExpense = await db
      .insert(expenses)
      .values({
        userId: userId, // From verified token, not request body
        amount: amount.toString(),
        category,
        description: description || null,
        date: new Date(date),
        receiptUrl: receiptUrl || null,
      })
      .returning();
    
    return NextResponse.json({
      message: 'Expense created successfully',
      expense: newExpense[0],
    }, { status: 201 });
    
  } catch (error) {
    console.error('Create expense error:', error);
    return NextResponse.json(
      { error: 'Failed to create expense' },
      { status: 500 }
    );
  }
}
```

**Understanding the Security Pattern:**

Every operation follows the same pattern:

1. **Authenticate first** (before touching request data)
2. **Extract userId from verified token** (not from request body)
3. **Use authenticated userId to filter queries** (ensures data isolation)

This pattern prevents **IDOR (Insecure Direct Object Reference)** vulnerabilities.

***

**Create GET/PUT/DELETE /api/expenses/\[id] (Single Expense Operations)**

**Create `app/api/expenses/[id]/route.ts`:**

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { authenticateRequest } from '@/lib/auth-middleware';
import { db } from '@/lib/db';
import { expenses } from '@/lib/db/schema';
import { eq, and } from 'drizzle-orm';

// GET /api/expenses/[id] - Get single expense
export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;
    
    const { userId } = authResult;
    const expenseId = params.id;
    
    // Step 2: Query with TWO conditions (id AND userId)
    const expense = await db
      .select()
      .from(expenses)
      .where(
        and(
          eq(expenses.id, expenseId),
          eq(expenses.userId, userId) // Security: only return if owned by user
        )
      )
      .limit(1);
    
    // Step 3: Check if expense exists and belongs to user
    if (expense.length === 0) {
      return NextResponse.json(
        { error: 'Expense not found' },
        { status: 404 }
      );
    }
    
    return NextResponse.json({ expense: expense[0] });
    
  } catch (error) {
    console.error('Get expense error:', error);
    return NextResponse.json(
      { error: 'Failed to fetch expense' },
      { status: 500 }
    );
  }
}

// PUT /api/expenses/[id] - Update expense
export async function PUT(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;
    
    const { userId } = authResult;
    const expenseId = params.id;
    
    // Step 2: Get update data from request body
    const body = await request.json();
    const { amount, category, description, date, receiptUrl } = body;
    
    // Step 3: Update with TWO conditions (id AND userId)
    const updated = await db
      .update(expenses)
      .set({
        ...(amount && { amount: amount.toString() }),
        ...(category && { category }),
        ...(description !== undefined && { description }),
        ...(date && { date: new Date(date) }),
        ...(receiptUrl !== undefined && { receiptUrl }),
        updatedAt: new Date(),
      })
      .where(
        and(
          eq(expenses.id, expenseId),
          eq(expenses.userId, userId) // Security: only update if owned by user
        )
      )
      .returning();
    
    // Step 4: Check if expense was found and updated
    if (updated.length === 0) {
      return NextResponse.json(
        { error: 'Expense not found or unauthorized' },
        { status: 404 }
      );
    }
    
    return NextResponse.json({
      message: 'Expense updated successfully',
      expense: updated[0],
    });
    
  } catch (error) {
    console.error('Update expense error:', error);
    return NextResponse.json(
      { error: 'Failed to update expense' },
      { status: 500 }
    );
  }
}

// DELETE /api/expenses/[id] - Delete expense
export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    // Step 1: Authenticate
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) return authResult;
    
    const { userId } = authResult;
    const expenseId = params.id;
    
    // Step 2: Delete with TWO conditions (id AND userId)
    const deleted = await db
      .delete(expenses)
      .where(
        and(
          eq(expenses.id, expenseId),
          eq(expenses.userId, userId) // Security: only delete if owned by user
        )
      )
      .returning();
    
    // Step 3: Check if expense was found and deleted
    if (deleted.length === 0) {
      return NextResponse.json(
        { error: 'Expense not found or unauthorized' },
        { status: 404 }
      );
    }
    
    return NextResponse.json({
      message: 'Expense deleted successfully',
      expense: deleted[0],
    });
    
  } catch (error) {
    console.error('Delete expense error:', error);
    return NextResponse.json(
      { error: 'Failed to delete expense' },
      { status: 500 }
    );
  }
}
```

**Critical Security Pattern:**

Every operation on a specific expense ID follows the same pattern:

```typescript
.where(
  and(
    eq(expenses.id, expenseId),    // Find by ID
    eq(expenses.userId, userId)     // BUT only if owned by authenticated user
  )
)
```

This pattern prevents IDOR (Insecure Direct Object Reference) vulnerabilities:

* User can't view another user's expense by guessing IDs
* User can't update another user's expense
* User can't delete another user's expense

***

<kbd>**`Step 3: Test Data Isolation with Multiple Users`**</kbd>

Let's create two users and prove they can't access each other's data.

#### Test Setup: Create Two Users and Get Tokens

**Create User 1 (if not already created):**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"test@example.com","password":"SuperStrong123!@#"}'
```

**Save User 1's token:**

```bash
export TOKEN1="USER_1_TOKEN_HERE"
```

**Create User 2 (if not already created):**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user2@example.com","password":"SuperStrong123!@#","name":"User Two"}'

curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"user2@example.com","password":"SuperStrong123!@#"}'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signup" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"user2@example.com","password":"SuperStrong123!@#","name":"User Two"}'

Invoke-RestMethod -Uri "http://localhost:3000/api/auth/signin" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"email":"user2@example.com","password":"SuperStrong123!@#"}'
```

**Save User 2's token:**

```bash
export TOKEN2="USER_2_TOKEN_HERE"
```

***

#### Test 1: Create Expenses for Each User

**User 1 creates an expense:**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/expenses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN1" \
  -d '{
    "amount": 50.00,
    "category": "Food",
    "description": "User 1 lunch",
    "date": "2024-11-27T12:00:00Z"
  }'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"; "Authorization"="Bearer $TOKEN1"} `
  -Body '{"amount":50.00,"category":"Food","description":"User 1 lunch","date":"2024-11-27T12:00:00Z"}'
```

**User 2 creates an expense:**

Mac/Linux:

```bash
curl -X POST http://localhost:3000/api/expenses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN2" \
  -d '{
    "amount": 75.00,
    "category": "Transportation",
    "description": "User 2 taxi",
    "date": "2024-11-27T12:00:00Z"
  }'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"; "Authorization"="Bearer $TOKEN2"} `
  -Body '{"amount":75.00,"category":"Transportation","description":"User 2 taxi","date":"2024-11-27T12:00:00Z"}'
```

***

#### Test 2: Verify Each User Sees Only Their Own Expenses

**User 1 gets their expenses:**

Mac/Linux:

```bash
curl http://localhost:3000/api/expenses \
  -H "Authorization: Bearer $TOKEN1"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses" `
  -Headers @{"Authorization"="Bearer $TOKEN1"}
```

**Expected result:**

```json
{
  "expenses": [
    {
      "id": "uuid-1",
      "userId": "auth0|user1-id",
      "amount": "50.00",
      "category": "Food",
      "description": "User 1 lunch",
      "date": "2024-11-27T12:00:00Z",
      ...
    }
  ],
  "count": 1
}
```

**User 2 gets their expenses:**

Mac/Linux:

```bash
curl http://localhost:3000/api/expenses \
  -H "Authorization: Bearer $TOKEN2"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses" `
  -Headers @{"Authorization"="Bearer $TOKEN2"}
```

**Expected result:**

```json
{
  "expenses": [
    {
      "id": "uuid-2",
      "userId": "auth0|user2-id",
      "amount": "75.00",
      "category": "Transportation",
      "description": "User 2 taxi",
      "date": "2024-11-27T12:00:00Z",
      ...
    }
  ],
  "count": 1
}
```

**Key insight:** Each user sees ONLY their own expense. The database contains both expenses, but the API never returns another user's data because every query includes `WHERE userId = authenticated-user-id`.

***

#### Test 3: Try to Access Another User's Expense (Should Fail)

**Copy User 1's expense ID from the response above, then try to access it as User 2:**

Mac/Linux:

```bash
# Replace EXPENSE_ID with User 1's expense ID
curl http://localhost:3000/api/expenses/EXPENSE_ID \
  -H "Authorization: Bearer $TOKEN2"
```

Windows (PowerShell):

```powershell
# Replace EXPENSE_ID with User 1's expense ID
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/EXPENSE_ID" `
  -Headers @{"Authorization"="Bearer $TOKEN2"}
```

**Expected result:**

```json
{
  "error": "Expense not found"
}
```

**HTTP Status:** 404 (Not Found)

**Why this fails (which is good!):**

* User 2's token contains User 2's userId
* Query is: `WHERE id = expense-id AND userId = user-2-id`
* Expense belongs to User 1, so no match found
* Returns 404 instead of revealing User 1's data

This proves your data isolation works! 🎉

***

<kbd>**Step 4: Verify Database Isolation**</kbd>

Let's check the database directly to see both expenses exist, but the API properly isolates them.

**Check the database:**

Mac/Linux/Windows (PowerShell):

```bash
docker exec -it expense-tracker-postgres psql -U postgres -d expensetracker -c "SELECT id, user_id, amount, category, description FROM expenses;"
```

**Key Insight:** The database contains all expenses, but the API never returns another user's data because every query includes `WHERE userId = authenticated-user-id`.

***

<kbd>**`Step 5: Test Update and Delete Security`**</kbd>

**Test Update (Should Only Work for Own Expenses)**\
**User 1 updates their own expense (should work):**

**Mac/Linux:**

```bash
# Replace EXPENSE_ID with User 1's expense ID
curl -X PUT http://localhost:3000/api/expenses/EXPENSE_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN1" \
  -d '{
    "amount": 60.00,
    "description": "User 1 lunch - updated"
  }'
```

**Windows (PowerShell):**

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/EXPENSE_ID" `
  -Method PUT `
  -Headers @{"Content-Type"="application/json"; "Authorization"="Bearer $TOKEN1"} `
  -Body '{"amount":60.00,"description":"User 1 lunch - updated"}'
```

**Expected result:** Success (200)

**User 2 tries to update User 1's expense (should fail):**

Mac/Linux:

```bash
# Same EXPENSE_ID as above (User 1's expense)
curl -X PUT http://localhost:3000/api/expenses/EXPENSE_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN2" \
  -d '{
    "amount": 999.99,
    "description": "Hacked!"
  }'
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/EXPENSE_ID" `
  -Method PUT `
  -Headers @{"Content-Type"="application/json"; "Authorization"="Bearer $TOKEN2"} `
  -Body '{"amount":999.99,"description":"Hacked!"}'
```

**Expected result:**

```json
{
  "error": "Expense not found or unauthorized"
}
```

**HTTP Status:** 404 (Not Found)

***

#### Test Delete (Should Only Work for Own Expenses)

**User 2 tries to delete User 1's expense (should fail):**

Mac/Linux:

```bash
curl -X DELETE http://localhost:3000/api/expenses/EXPENSE_ID \
  -H "Authorization: Bearer $TOKEN2"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/EXPENSE_ID" `
  -Method DELETE `
  -Headers @{"Authorization"="Bearer $TOKEN2"}
```

**Expected result:**

```json
{
  "error": "Expense not found or unauthorized"
}
```

**User 1 deletes their own expense (should work):**

Mac/Linux:

```bash
curl -X DELETE http://localhost:3000/api/expenses/EXPENSE_ID \
  -H "Authorization: Bearer $TOKEN1"
```

Windows (PowerShell):

```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/expenses/EXPENSE_ID" `
  -Method DELETE `
  -Headers @{"Authorization"="Bearer $TOKEN1"}
```

**Expected result:** Success (200)

***

## **Section 6: Frontend Integration (Sign-Up/Sign-In UI)**

**The Why**

Your authentication backend is working, but users need a way to interact with it. Building sign-up and sign-in forms completes the authentication flow and makes your app usable. This is where everything connects: users create accounts through your UI, which calls your API routes, which talk to Auth0, which returns tokens that protect your data. Simple forms with clear feedback teach you how to handle user input, API responses, and authentication state management.

**Task:**

* Create sign-up page with email/password form
* Create sign-in page with email/password form
* Store JWT tokens in localStorage after successful sign-in
* Display authentication errors to users
* Redirect authenticated users to dashboard page
* Add sign-out functionality
* Create authentication helper functions

***

<kbd>**`Step 1: Create Authentication Helper Function`**</kbd>

**What are Helper Functions?**

Helper functions are reusable pieces of code that do common tasks. Instead of writing the same code over and over in different files, you write it once in a helper function and use it everywhere.

**Without helper functions (repetitive):**

```typescript
// In page1.tsx
const token = localStorage.getItem('accessToken');
if (token) { /* do something */ }

// In page2.tsx
const token = localStorage.getItem('accessToken');
if (token) { /* do something */ }

// In page3.tsx
const token = localStorage.getItem('accessToken');
if (token) { /* do something */ }
```

**With helper functions (clean and consistent):**

```typescript
// In all pages
if (isAuthenticated()) { /* do something */ }
```

**Why create helper functions:**

* **Don't Repeat Yourself (DRY)**: Write the logic once, use it everywhere
* **Easy to Fix Bugs**: Fix in one place, fixes everywhere
* **Easy to Update**: Change how authentication works in one file, not 20 files
* **More Readable**: `isAuthenticated()` is clearer than `!!localStorage.getItem('accessToken')`&#x20;

***

**Create `lib/auth.ts`:**

```typescript
// Helper functions for working with authentication tokens

// Check if user is currently signed in
export function isAuthenticated(): boolean {
  // Check if we have an access token in localStorage
  if (typeof window === 'undefined') return false; // Server-side check
  
  const token = localStorage.getItem('accessToken');
  return !!token; // !! converts to boolean (null becomes false, string becomes true)
}

// Get the current access token
export function getAccessToken(): string | null {
  if (typeof window === 'undefined') return null;
  
  return localStorage.getItem('accessToken');
}

// Get user information from localStorage
export function getUserInfo(): { id: string; email: string; name: string } | null {
  if (typeof window === 'undefined') return null;
  
  const userInfo = localStorage.getItem('userInfo');
  return userInfo ? JSON.parse(userInfo) : null;
}

// Save authentication data after successful sign-in
export function saveAuthData(token: string, user: { id: string; email: string; name: string }): void {
  if (typeof window === 'undefined') return;
  
  localStorage.setItem('accessToken', token);
  localStorage.setItem('userInfo', JSON.stringify(user));
}

// Sign out - remove all tokens and redirect
export function signOut(): void {
  if (typeof window === 'undefined') return;
  
  // Remove all authentication tokens
  localStorage.removeItem('accessToken');
  localStorage.removeItem('userInfo');
  
  // Redirect to sign-in page
  window.location.href = '/signin';
}

// Make an authenticated API request
// This helper automatically adds the Authorization header
export async function authenticatedFetch(
  url: string,
  options: RequestInit = {}
): Promise<Response> {
  const token = getAccessToken();
  
  if (!token) {
    throw new Error('No authentication token available');
  }
  
  // Merge authorization header with any existing headers
  const headers = {
    ...options.headers,
    'Authorization': `Bearer ${token}`,
  };
  
  return fetch(url, {
    ...options,
    headers,
  });
}
```

**Understanding the Code:**

**Why check `typeof window === 'undefined'`?** Next.js renders pages on the server first (Server-Side Rendering). `localStorage` only exists in the browser, not on the server. This check prevents errors during server-side rendering.

**What does `!!` do?** The double exclamation mark converts any value to a boolean:

* `!!null` → `false`
* `!!""` (empty string) → `false`
* `!!"some-token"` → `true`

**Why use `JSON.stringify` and `JSON.parse`?** `localStorage` only stores strings. To store objects (like user info), we convert them:

* Store: `JSON.stringify(object)` → `'{"id":"123","email":"...","name":"..."}'`
* Retrieve: `JSON.parse(string)` → `{id: "123", email: "...", name: "..."}`

***

<kbd>**`Step 2: Create Sign-Up Page`**</kbd>

Create `app/signup/page.tsx`:

```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import Link from 'next/link';

export default function SignUpPage() {
  const router = useRouter();
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    name: '',
  });
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    try {
      const response = await fetch('/api/auth/signup', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(formData),
      });

      const data = await response.json();

      if (!response.ok) {
        setError(data.error || 'Sign up failed');
        setLoading(false);
        return;
      }

      // Success! Redirect to sign-in page
      router.push('/signin?message=Account created successfully. Please sign in.');
    } catch (err) {
      setError('An unexpected error occurred');
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        {/* Header */}
        <div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            Create your account
          </h2>
          <p className="mt-2 text-center text-sm text-gray-600">
            Already have an account?{' '}
            <Link href="/signin" className="font-medium text-blue-600 hover:text-blue-500">
              Sign in
            </Link>
          </p>
        </div>

        {/* Form */}
        <form className="mt-8 space-y-6" onSubmit={handleSubmit}>
          {/* Error Message */}
          {error && (
            <div className="rounded-md bg-red-50 p-4">
              <div className="text-sm text-red-800">{error}</div>
            </div>
          )}

          <div className="rounded-md shadow-sm space-y-4">
            {/* Name Field */}
            <div>
              <label htmlFor="name" className="block text-sm font-medium text-gray-700">
                Full Name
              </label>
              <input
                id="name"
                name="name"
                type="text"
                required
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="John Doe"
                value={formData.name}
                onChange={(e) => setFormData({ ...formData, name: e.target.value })}
              />
            </div>

            {/* Email Field */}
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email address
              </label>
              <input
                id="email"
                name="email"
                type="email"
                autoComplete="email"
                required
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="you@example.com"
                value={formData.email}
                onChange={(e) => setFormData({ ...formData, email: e.target.value })}
              />
            </div>

            {/* Password Field */}
            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Password
              </label>
              <input
                id="password"
                name="password"
                type="password"
                autoComplete="new-password"
                required
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="••••••••"
                value={formData.password}
                onChange={(e) => setFormData({ ...formData, password: e.target.value })}
              />
              <p className="mt-1 text-xs text-gray-500">
                Must be at least 8 characters with uppercase, lowercase, numbers, and special characters
              </p>
            </div>
          </div>

          {/* Submit Button */}
          <div>
            <button
              type="submit"
              disabled={loading}
              className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:bg-gray-400 disabled:cursor-not-allowed"
            >
              {loading ? 'Creating account...' : 'Sign up'}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

**Understanding the Code:**

**Why `'use client'`?** This tells Next.js this is a Client Component (runs in the browser). We need this because we're using React hooks (`useState`, form events) that only work in the browser.

**What does `e.preventDefault()` do?** By default, submitting a form reloads the page. `e.preventDefault()` stops this so we can handle the submission with JavaScript instead.

**Why check `!response.ok`?** HTTP status codes in the 400s and 500s mean errors. `response.ok` is `false` for these statuses, so we can show the error message to the user.

**What is `router.push()`?** Next.js's way of navigating to a new page (like clicking a link, but programmatically).

***

<kbd>**Step 3: Create Sign-In Page**</kbd>

**Create `app/signin/page.tsx`:**

```typescript
'use client';

import { useState, useEffect } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import Link from 'next/link';
import { saveAuthData, isAuthenticated } from '@/lib/auth';

export default function SignInPage() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const [formData, setFormData] = useState({
    email: '',
    password: '',
  });
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const [successMessage, setSuccessMessage] = useState('');

  // Check if already authenticated
  useEffect(() => {
    if (isAuthenticated()) {
      router.push('/dashboard');
    }

    // Check for success message from sign-up
    const message = searchParams.get('message');
    if (message) {
      setSuccessMessage(message);
    }
  }, [router, searchParams]);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');
    setSuccessMessage('');
    setLoading(true);

    try {
      const response = await fetch('/api/auth/signin', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(formData),
      });

      const data = await response.json();

      if (!response.ok) {
        setError(data.error || 'Sign in failed');
        setLoading(false);
        return;
      }

      // Save authentication data
      saveAuthData(data.token, data.user);

      // Redirect to dashboard
      router.push('/dashboard');
    } catch (err) {
      setError('An unexpected error occurred');
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        {/* Header */}
        <div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            Sign in to your account
          </h2>
          <p className="mt-2 text-center text-sm text-gray-600">
            Don't have an account?{' '}
            <Link href="/signup" className="font-medium text-blue-600 hover:text-blue-500">
              Sign up
            </Link>
          </p>
        </div>

        {/* Form */}
        <form className="mt-8 space-y-6" onSubmit={handleSubmit}>
          {/* Success Message */}
          {successMessage && (
            <div className="rounded-md bg-green-50 p-4">
              <div className="text-sm text-green-800">{successMessage}</div>
            </div>
          )}

          {/* Error Message */}
          {error && (
            <div className="rounded-md bg-red-50 p-4">
              <div className="text-sm text-red-800">{error}</div>
            </div>
          )}

          <div className="rounded-md shadow-sm space-y-4">
            {/* Email Field */}
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email address
              </label>
              <input
                id="email"
                name="email"
                type="email"
                autoComplete="email"
                required
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="you@example.com"
                value={formData.email}
                onChange={(e) => setFormData({ ...formData, email: e.target.value })}
              />
            </div>

            {/* Password Field */}
            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Password
              </label>
              <input
                id="password"
                name="password"
                type="password"
                autoComplete="current-password"
                required
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="••••••••"
                value={formData.password}
                onChange={(e) => setFormData({ ...formData, password: e.target.value })}
              />
            </div>
          </div>

          {/* Submit Button */}
          <div>
            <button
              type="submit"
              disabled={loading}
              className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:bg-gray-400 disabled:cursor-not-allowed"
            >
              {loading ? 'Signing in...' : 'Sign in'}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

**Understanding Token Storage:**

**Where tokens are stored:**

* `localStorage.setItem('accessToken', token)` → Browser's local storage
* Persists even after closing browser
* Available to JavaScript on the same domain
* Not sent automatically with requests (we add it manually in headers)

**Token flow:**

1. User signs in → API returns token
2. We save to localStorage: `saveAuthData(token, user)`
3. On future requests, we read from localStorage: `getAccessToken()`
4. We add to request headers: `Authorization: Bearer ${token}`

***

<kbd>**`Step 4: Create Dashboard Page (Protected)`**</kbd>

**Create `app/dashboard/page.tsx`:**

```typescript
'use client';

import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import { isAuthenticated, getUserInfo, authenticatedFetch } from '@/lib/auth';

export default function DashboardPage() {
  const router = useRouter();
  const [user, setUser] = useState<{ id: string; email: string; name: string } | null>(null);
  const [expenses, setExpenses] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const [showForm, setShowForm] = useState(false);
  const [formData, setFormData] = useState({
    amount: '',
    category: 'Food',
    description: '',
    date: new Date().toISOString().split('T')[0],
  });
  const [receipt, setReceipt] = useState<File | null>(null);
  const [formError, setFormError] = useState('');
  const [formLoading, setFormLoading] = useState(false);
  const [uploading, setUploading] = useState(false);

  useEffect(() => {
    if (!isAuthenticated()) {
      router.push('/signin');
      return;
    }

    const userInfo = getUserInfo();
    setUser(userInfo);
    fetchExpenses();
  }, [router]);

  const fetchExpenses = async () => {
    try {
      const response = await authenticatedFetch('/api/expenses');
      
      if (!response.ok) {
        throw new Error('Failed to fetch expenses');
      }

      const data = await response.json();
      setExpenses(data.expenses);
    } catch (error) {
      console.error('Error fetching expenses:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleReceiptChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    
    if (!file) {
      setReceipt(null);
      return;
    }

    // Validate file type
    const validTypes = ['image/png', 'image/jpeg', 'image/jpg', 'image/gif'];
    if (!validTypes.includes(file.type)) {
      setFormError('Please upload a valid image file (PNG, JPG, GIF)');
      return;
    }

    // Validate file size (5MB)
    if (file.size > 5 * 1024 * 1024) {
      setFormError('File size must be less than 5MB');
      return;
    }

    setFormError('');
    setReceipt(file);
  };

  const uploadReceipt = async (file: File): Promise<string> => {
    // Create form data for file upload
    const uploadFormData = new FormData();
    uploadFormData.append('receipt', file);

    const response = await authenticatedFetch('/api/upload-receipt', {
      method: 'POST',
      body: uploadFormData,
    });

    if (!response.ok) {
      const data = await response.json();
      throw new Error(data.error || 'Failed to upload receipt');
    }

    const data = await response.json();
    return data.url;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setFormError('');
    setFormLoading(true);
    setUploading(true);

    try {
      // Step 1: Upload receipt if present
      let receiptUrl = null;
      if (receipt) {
        receiptUrl = await uploadReceipt(receipt);
      }

      // Step 2: Create expense with receipt URL
      const response = await authenticatedFetch('/api/expenses', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          amount: parseFloat(formData.amount),
          category: formData.category,
          description: formData.description,
          date: new Date(formData.date).toISOString(),
          receiptUrl: receiptUrl,
        }),
      });

      if (!response.ok) {
        const data = await response.json();
        setFormError(data.error || 'Failed to create expense');
        setFormLoading(false);
        setUploading(false);
        return;
      }

      // Success! Reset form and refresh expenses
      setFormData({
        amount: '',
        category: 'Food',
        description: '',
        date: new Date().toISOString().split('T')[0],
      });
      setReceipt(null);
      setShowForm(false);
      setFormLoading(false);
      setUploading(false);
      
      // Refresh expenses list
      fetchExpenses();
    } catch (error: any) {
      setFormError(error.message || 'An unexpected error occurred');
      setFormLoading(false);
      setUploading(false);
    }
  };

  const handleDelete = async (expenseId: string) => {
    if (!confirm('Are you sure you want to delete this expense?')) {
      return;
    }

    try {
      const response = await authenticatedFetch(`/api/expenses/${expenseId}`, {
        method: 'DELETE',
      });

      if (!response.ok) {
        throw new Error('Failed to delete expense');
      }

      fetchExpenses();
    } catch (error) {
      console.error('Error deleting expense:', error);
      alert('Failed to delete expense');
    }
  };

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-gray-600">Loading...</div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <main className="max-w-7xl mx-auto px-4 py-8">
        <div className="mb-6">
          <h2 className="text-2xl font-bold text-gray-900">Dashboard</h2>
          {user && (
            <p className="text-gray-600 mt-1">Welcome back, {user.name}!</p>
          )}
        </div>

        {/* Add Expense Button */}
        <div className="mb-6">
          <button
            onClick={() => setShowForm(!showForm)}
            className="px-4 py-2 bg-blue-600 text-white font-medium rounded-md hover:bg-blue-700 transition"
          >
            {showForm ? 'Cancel' : '+ Add Expense'}
          </button>
        </div>

        {/* Add Expense Form */}
        {showForm && (
          <div className="bg-white rounded-lg shadow p-6 mb-6">
            <h3 className="text-lg font-semibold text-gray-900 mb-4">New Expense</h3>
            
            {formError && (
              <div className="mb-4 p-3 bg-red-50 border border-red-200 rounded-md">
                <p className="text-sm text-red-800">{formError}</p>
              </div>
            )}

            <form onSubmit={handleSubmit} className="space-y-4">
              {/* Amount */}
              <div>
                <label htmlFor="amount" className="block text-sm font-medium text-gray-700 mb-1">
                  Amount *
                </label>
                <input
                  type="number"
                  id="amount"
                  step="0.01"
                  min="0"
                  required
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="0.00"
                  value={formData.amount}
                  onChange={(e) => setFormData({ ...formData, amount: e.target.value })}
                />
              </div>

              {/* Category */}
              <div>
                <label htmlFor="category" className="block text-sm font-medium text-gray-700 mb-1">
                  Category *
                </label>
                <select
                  id="category"
                  required
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  value={formData.category}
                  onChange={(e) => setFormData({ ...formData, category: e.target.value })}
                >
                  <option value="Food">Food</option>
                  <option value="Transportation">Transportation</option>
                  <option value="Entertainment">Entertainment</option>
                  <option value="Shopping">Shopping</option>
                  <option value="Healthcare">Healthcare</option>
                  <option value="Utilities">Utilities</option>
                  <option value="Other">Other</option>
                </select>
              </div>

              {/* Description */}
              <div>
                <label htmlFor="description" className="block text-sm font-medium text-gray-700 mb-1">
                  Description
                </label>
                <input
                  type="text"
                  id="description"
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="e.g., Lunch with team"
                  value={formData.description}
                  onChange={(e) => setFormData({ ...formData, description: e.target.value })}
                />
              </div>

              {/* Date */}
              <div>
                <label htmlFor="date" className="block text-sm font-medium text-gray-700 mb-1">
                  Date *
                </label>
                <input
                  type="date"
                  id="date"
                  required
                  className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                  value={formData.date}
                  onChange={(e) => setFormData({ ...formData, date: e.target.value })}
                />
              </div>

              {/* Receipt Upload */}
              <div>
                <label htmlFor="receipt-input" className="block text-sm font-medium text-gray-700 mb-1.5">
                  Receipt (Optional)
                </label>
                <input
                  type="file"
                  id="receipt-input"
                  accept="image/*"
                  onChange={handleReceiptChange}
                  disabled={uploading}
                  className="block w-full text-sm text-gray-900 border border-gray-300 rounded-lg cursor-pointer bg-gray-50 focus:outline-none"
                />
                {receipt && (
                  <p className="mt-2 text-sm text-gray-600">
                    Selected: <span className="font-medium">{receipt.name}</span>
                    {' '}({(receipt.size / 1024).toFixed(2)} KB)
                  </p>
                )}
                <p className="mt-1 text-xs text-gray-500">PNG, JPG, GIF up to 5MB</p>
              </div>

              {/* Submit Button */}
              <div className="flex space-x-3">
                <button
                  type="submit"
                  disabled={uploading}
                  className={`px-4 py-2 font-medium rounded-md transition ${
                    uploading
                      ? 'bg-gray-300 cursor-not-allowed text-gray-600'
                      : 'bg-green-600 text-white hover:bg-green-700'
                  }`}
                >
                  {uploading ? 'Uploading Receipt...' : 'Add Expense'}
                </button>
                <button
                  type="button"
                  onClick={() => {
                    setShowForm(false);
                    setReceipt(null);
                    setFormError('');
                  }}
                  disabled={uploading}
                  className="px-4 py-2 bg-gray-200 text-gray-700 font-medium rounded-md hover:bg-gray-300 transition disabled:opacity-50"
                >
                  Cancel
                </button>
              </div>
            </form>
          </div>
        )}

        {/* Expenses List */}
        <div className="mb-6">
          <h3 className="text-xl font-semibold text-gray-900">Your Expenses</h3>
          <p className="text-sm text-gray-600 mt-1">
            Total: {expenses.length} expense{expenses.length !== 1 ? 's' : ''}
          </p>
        </div>

        {expenses.length === 0 ? (
          <div className="bg-white rounded-lg shadow p-8 text-center">
            <p className="text-gray-600">No expenses yet. Start tracking your spending!</p>
          </div>
        ) : (
          <div className="bg-white rounded-lg shadow overflow-hidden">
            {expenses.map((expense) => (
              <div
                key={expense.id}
                className="p-4 border-b last:border-b-0 hover:bg-gray-50 transition"
              >
                <div className="flex justify-between items-start">
                  <div className="flex-1">
                    <p className="font-semibold text-gray-900">{expense.category}</p>
                    {expense.description && (
                      <p className="text-sm text-gray-600">{expense.description}</p>
                    )}
                    <p className="text-xs text-gray-400 mt-1">
                      {new Date(expense.date).toLocaleDateString()}
                    </p>
                  </div>
                  <div className="flex items-center space-x-4">
                    <p className="text-lg font-bold text-green-600">
                      ${parseFloat(expense.amount).toFixed(2)}
                    </p>
                    <button
                      onClick={() => handleDelete(expense.id)}
                      className="px-3 py-1 bg-red-100 text-red-700 text-sm font-medium rounded hover:bg-red-200 transition"
                    >
                      Delete
                    </button>
                  </div>
                </div>

                {/* Receipt Display Section */}
                {expense.receiptUrl && (
                  <div className="mt-3 border-t border-gray-100 pt-3">
                    <div className="flex items-center gap-3">
                    <a
                        href={expense.receiptUrl}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="flex items-center gap-2 text-sm text-blue-600 hover:text-blue-800 hover:underline"
                      >
                        <svg 
                          className="w-4 h-4" 
                          fill="none" 
                          stroke="currentColor" 
                          viewBox="0 0 24 24"
                        >
                          <path 
                            strokeLinecap="round" 
                            strokeLinejoin="round" 
                            strokeWidth={2} 
                            d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" 
                          />
                          <path 
                            strokeLinecap="round" 
                            strokeLinejoin="round" 
                            strokeWidth={2} 
                            d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" 
                          />
                        </svg>
                        <span>View Receipt</span>
                      </a>
                      <span className="text-xs text-gray-500">• Attached</span>
                    </div>
                  </div>
                )}
              </div>
            ))}
          </div>
        )}
      </main>
    </div>
  );
}
```

**Understanding the Authentication Check:**

```typescript
useEffect(() => {
  if (!isAuthenticated()) {
    router.push('/signin');
    return;
  }
  // ... rest of code only runs if authenticated
}, [router]);
```

This pattern ensures:

1. Check runs when component mounts
2. If no token found → redirect to sign-in
3. If token exists → continue loading page

**Note:** The header with sign-out button is handled by the Navbar component (see Step 7), so we don't include it here.

***

<kbd>**`Step 5: Update Home Page to Link to Dashboard`**</kbd>

**Update `app/page.tsx`:**

```typescript
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import Link from 'next/link';
import { isAuthenticated } from '@/lib/auth';

export default function HomePage() {
  const router = useRouter();

  useEffect(() => {
    // If user is authenticated, redirect to dashboard
    if (isAuthenticated()) {
      router.push('/dashboard');
    }
  }, [router]);

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-500 to-purple-600">
      <div className="text-center">
        <h1 className="text-5xl font-bold text-white mb-4">
          Expense Tracker
        </h1>
        <p className="text-xl text-white mb-8">
          Track your expenses with ease and security
        </p>
        <div className="space-x-4">
          <Link
            href="/signup"
            className="inline-block px-6 py-3 bg-white text-blue-600 font-semibold rounded-lg hover:bg-gray-100 transition"
          >
            Get Started
          </Link>
          <Link
            href="/signin"
            className="inline-block px-6 py-3 bg-transparent border-2 border-white text-white font-semibold rounded-lg hover:bg-white hover:text-blue-600 transition"
          >
            Sign In
          </Link>
        </div>
      </div>
    </div>
  );
}
```

**What this does:**

* If user is already signed in and tries to go to home page (`/`)
* Automatically redirects them to `/dashboard`
* This prevents signed-in users from seeing the landing page

***

<kbd>**`Step 6: Update Home Page to Link to Dashboard`**</kbd>

**Start your development server:**

```bash
npm run dev
```

#### Test 1: Sign Up Flow

1. Navigate to <http://localhost:3000>
2. Click "Get Started"
3. Fill in the sign-up form:
   * Name: Test User
   * Email: [newuser2@example.com](mailto:newuser@example.com)
   * Password: SuperStrong123!@#
4. Click "Sign up"
5. Should see success message
6. Should redirect to sign-in page

#### Test 2: Sign In Flow

1. On sign-in page (or navigate to <http://localhost:3000/signin>)
2. Enter credentials:
   * Email: [newuser2@example.com](mailto:newuser@example.com)
   * Password: SuperStrong123!@#
3. Click "Sign in"
4. Should redirect to dashboard
5. Should see "Welcome, Test User!"
6. Should see your expenses (if any)

#### Test 3: Authentication Protection

1. Sign out by clicking "Sign Out" button
2. Try to navigate directly to <http://localhost:3000/dashboard>
3. Should automatically redirect to sign-in page
4. This proves the authentication check is working

#### Test 4: Token Persistence

1. Sign in again
2. Close the browser completely
3. Open browser and go to <http://localhost:3000/dashboard>
4. Should still be signed in (token persists in localStorage)

#### Test 5: Error Handling

1. Go to sign-in page
2. Enter wrong password
3. Should see error: "Invalid email or password"
4. Try to sign up with existing email
5. Should see error: "An account with this email already exists"

***

<kbd>**`Step 7: Create Dynamic Navigation Bar`**</kbd>&#x20;

Now let's improve the user experience by adding a shared navigation bar that changes based on authentication state.

#### Why a Dynamic Navbar?

**Current problem:**

* Users don't have consistent navigation across pages
* Signed-in users can access the landing page (which doesn't make sense)
* No visual indication of authentication status

**Solution:**

* Shared navbar component across all pages
* Shows different navigation links based on authentication
* Redirects authenticated users away from landing page
* Displays user name and sign-out button when authenticated

***

#### Create Navbar Component

**Create `app/components/Navbar/Navbar.tsx`:**

```typescript
'use client';

import { useEffect, useState } from 'react';
import { usePathname, useRouter } from 'next/navigation';
import Link from 'next/link';
import { isAuthenticated, signOut, getUserInfo } from '@/lib/auth';

export default function Navbar() {
  const pathname = usePathname();
  const router = useRouter();
  const [authenticated, setAuthenticated] = useState(false);
  const [userName, setUserName] = useState('');

  useEffect(() => {
    const checkAuth = () => {
      const auth = isAuthenticated();
      setAuthenticated(auth);
      
      if (auth) {
        const userInfo = getUserInfo();
        setUserName(userInfo?.name || 'User');
      }
    };

    checkAuth();
  }, [pathname]);

  const handleSignOut = () => {
    signOut();
    router.push('/');
  };

  return (
    <nav className="bg-white shadow-sm border-b border-gray-200">
      <div className="max-w-7xl mx-auto px-4 py-4">
        <div className="flex items-center justify-between">
          {/* Logo/Brand */}
          <Link 
            href={authenticated ? '/dashboard' : '/'}
            className="text-xl font-bold text-blue-600 hover:text-blue-700"
          >
            Expense Tracker
          </Link>

          {/* Navigation Links */}
          <div className="flex items-center space-x-6">
            {authenticated ? (
              <>
                {/* Dashboard Link */}
                <Link
                  href="/dashboard"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/dashboard'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Dashboard
                </Link>

                {/* User Name */}
                <span className="text-sm text-gray-600">
                  {userName}
                </span>

                {/* Sign Out Button */}
                <button
                  onClick={handleSignOut}
                  className="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-100 transition"
                >
                  Sign Out
                </button>
              </>
            ) : (
              <>
                {/* Home Link */}
                <Link
                  href="/"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Home
                </Link>

                {/* Sign In Link */}
                <Link
                  href="/signin"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/signin'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Sign In
                </Link>

                {/* Sign Up Link */}
                <Link
                  href="/signup"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/signup'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Sign Up
                </Link>
              </>
            )}
          </div>
        </div>
      </div>
    </nav>
  );
}
```

**Understanding the Code:**

**Why `useEffect` with `[pathname]` dependency?**

```typescript
useEffect(() => {
  const authStatus = isAuthenticated();
  setAuthenticated(authStatus);
  // ...
}, [pathname]); // Re-runs when user navigates to different page
```

This ensures the navbar updates when the user navigates or when authentication state changes.

**Conditional rendering based on authentication:**

```typescript
{authenticated ? (
  // Show: Dashboard | Expenses | User Name | Sign Out
) : (
  // Show: Home | Sign In | Sign Up
)}
```

**Active link highlighting:**

```typescript
className={`px-3 py-2 rounded-md text-sm font-medium transition ${
  pathname === '/dashboard'
    ? 'bg-blue-600 text-white'  // Active page
    : 'text-gray-700 hover:bg-gray-100'  // Inactive page
}`}
```

***

#### Add Navbar to Root Layout

**Update `app/layout.tsx`:**

```typescript
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import Navbar from "../components/Navbar/Navbar";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Expense Tracker",
  description: "Track your expenses with ease and security",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <Navbar />
        {children}
      </body>
    </html>
  );
}
```

**What this does:** The `navbar` now appears on every page in your application, providing consistent navigation throughout the user experience.

***

#### Expenses Page (Redirect to Dashboard)

Since Week 10 consolidates all expense features into the Dashboard, the `/expenses` route now redirects to `/dashboard`.

**Create `app/expenses/page.tsx`:**

```typescript
import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { isAuthenticated } from '@/lib/auth';

export default function ExpensesPage() {
  const router = useRouter();

  useEffect(() => {
    if (!isAuthenticated()) {
      router.push('/signin');
    } else {
      router.push('/dashboard');
    }
  }, [router]);

  return (
    
      Redirecting...
    
  );
}
```

***

#### How the Navigation Works

**When NOT signed in:**

* Navbar shows: **Home | Sign In | Sign Up**
* Clicking "Home" goes to landing page (`/`)
* Clicking brand logo goes to landing page
* If user tries to access `/dashboard` or `/expenses` → redirected to `/signin`

**When signed in:**

* Navbar shows: **Dashboard | Expenses | \[User Name] | Sign Out**
* Clicking brand logo goes to `/dashboard`
* If user tries to access `/` (home) → automatically redirected to `/dashboard`
* Active page is highlighted with blue background

***

<kbd>**Step 6: Create Dynamic Navigation Bar**</kbd>

Now let's improve the user experience by adding a shared navigation bar that changes based on authentication state.

#### Why a Dynamic Navbar?

**Current problem:**

* Users don't have consistent navigation across pages
* Signed-in users can access the landing page (which doesn't make sense)
* No visual indication of authentication status
* Each page has duplicate header code

**Solution:**

* Shared navbar component across all pages
* Shows different navigation links based on authentication
* Redirects authenticated users away from landing page
* Displays user name and sign-out button when authenticated

***

**`Step 7: Create Navbar Component`**

**Create `app/components/Navbar/Navbar.tsx`:**

```typescript
'use client';

import { useEffect, useState } from 'react';
import Link from 'next/link';
import { usePathname, useRouter } from 'next/navigation';
import { isAuthenticated, getUserInfo, signOut } from '@/lib/auth';

export default function Navbar() {
  const pathname = usePathname();
  const router = useRouter();
  const [user, setUser] = useState<{ id: string; email: string; name: string } | null>(null);
  const [authenticated, setAuthenticated] = useState(false);

  useEffect(() => {
    // Check authentication status
    const authStatus = isAuthenticated();
    setAuthenticated(authStatus);

    if (authStatus) {
      const userInfo = getUserInfo();
      setUser(userInfo);
    }
  }, [pathname]); // Re-check when route changes

  const handleSignOut = () => {
    signOut();
  };

  return (
    <nav className="bg-white shadow-lg">
      <div className="max-w-7xl mx-auto px-4">
        <div className="flex justify-between items-center h-16">
          {/* Logo/Brand */}
          <div className="flex items-center">
            <Link href={authenticated ? "/dashboard" : "/"} className="text-xl font-bold text-blue-600">
              Expense Tracker
            </Link>
          </div>

          {/* Navigation Links */}
          <div className="flex items-center space-x-4">
            {authenticated ? (
              <>
                {/* Authenticated Navigation */}
                <Link
                  href="/dashboard"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/dashboard'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Dashboard
                </Link>
                <Link
                  href="/expenses"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/expenses'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Expenses
                </Link>

                {/* User Info & Sign Out */}
                <div className="flex items-center space-x-3 ml-4 pl-4 border-l border-gray-300">
                  {user && (
                    <span className="text-sm text-gray-600">
                      {user.name}
                    </span>
                  )}
                  <button
                    onClick={handleSignOut}
                    className="px-4 py-2 bg-red-600 text-white text-sm font-medium rounded-md hover:bg-red-700 transition"
                  >
                    Sign Out
                  </button>
                </div>
              </>
            ) : (
              <>
                {/* Unauthenticated Navigation */}
                <Link
                  href="/"
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    pathname === '/'
                      ? 'bg-blue-600 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Home
                </Link>
                <Link
                  href="/signin"
                  className="px-4 py-2 bg-blue-600 text-white text-sm font-medium rounded-md hover:bg-blue-700 transition"
                >
                  Sign In
                </Link>
                <Link
                  href="/signup"
                  className="px-4 py-2 bg-gray-200 text-gray-700 text-sm font-medium rounded-md hover:bg-gray-300 transition"
                >
                  Sign Up
                </Link>
              </>
            )}
          </div>
        </div>
      </div>
    </nav>
  );
}
```

**Understanding the Code:**

**Why `useEffect` with `[pathname]` dependency?**

```typescript
useEffect(() => {
  const authStatus = isAuthenticated();
  setAuthenticated(authStatus);
  // ...
}, [pathname]); // Re-runs when user navigates to different page
```

This ensures the navbar updates when the user navigates or when authentication state changes.

**Conditional rendering based on authentication:**

```typescript
{authenticated ? (
  // Show: Dashboard | Expenses | User Name | Sign Out
) : (
  // Show: Home | Sign In | Sign Up
)}
```

**Active link highlighting:**

<pre class="language-typescript"><code class="lang-typescript"><strong>className={`px-3 py-2 rounded-md text-sm font-medium transition ${
</strong>  pathname === '/dashboard'
    ? 'bg-blue-600 text-white'  // Active page
    : 'text-gray-700 hover:bg-gray-100'  // Inactive page
}`}
</code></pre>

***

**`Step 8: Update Receipt Upload API Route`**

Now that we have the dashboard, we need to update the backend API route that handles the file upload to S3.

#### Why Auto-Create the Bucket?

In development, LocalStack containers can be recreated, which means S3 buckets disappear. Manually creating buckets every time is tedious and error-prone. By auto-creating the bucket in code, we ensure:

* Works automatically for all developers
* Survives LocalStack container restarts
* No manual setup required
* Mirrors production best practices (infrastructure as code)

***

#### Create the Upload Receipt Route

**Create `app/api/upload-receipt/route.ts`:**

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { S3Client, PutObjectCommand, CreateBucketCommand, HeadBucketCommand } from '@aws-sdk/client-s3';
import { authenticateRequest } from '@/lib/auth-middleware';

// Configure S3 client for LocalStack
const s3Client = new S3Client({
  region: 'us-east-1',
  endpoint: 'http://localhost:4566', // LocalStack endpoint
  credentials: {
    accessKeyId: 'test', // LocalStack default credentials
    secretAccessKey: 'test',
  },
  forcePathStyle: true, // Required for LocalStack
});

const BUCKET_NAME = 'expense-receipts';

// Helper function to ensure bucket exists
async function ensureBucketExists() {
  try {
    // Check if bucket exists
    await s3Client.send(new HeadBucketCommand({ Bucket: BUCKET_NAME }));
  } catch (error: any) {
    if (error.name === 'NotFound' || error.$metadata?.httpStatusCode === 404) {
      // Bucket doesn't exist, create it
      await s3Client.send(new CreateBucketCommand({ Bucket: BUCKET_NAME }));
      console.log(`✓ Created S3 bucket: ${BUCKET_NAME}`);
    } else {
      throw error;
    }
  }
}

export async function POST(request: NextRequest) {
  try {
    // Step 1: Authenticate user
    const authResult = await authenticateRequest(request);
    if (authResult instanceof NextResponse) {
      return authResult;
    }

    const { userId } = authResult;

    // Step 2: Ensure bucket exists (auto-create if needed)
    await ensureBucketExists();

    // Step 3: Get form data
    const formData = await request.formData();
    const file = formData.get('receipt') as File;

    if (!file) {
      return NextResponse.json(
        { error: 'No file provided' },
        { status: 400 }
      );
    }

    // Step 4: Validate file type
    const validTypes = ['image/png', 'image/jpeg', 'image/jpg', 'image/gif'];
    if (!validTypes.includes(file.type)) {
      return NextResponse.json(
        { error: 'Invalid file type. Only PNG, JPG, and GIF are allowed.' },
        { status: 400 }
      );
    }

    // Step 5: Validate file size (5MB max)
    if (file.size > 5 * 1024 * 1024) {
      return NextResponse.json(
        { error: 'File size exceeds 5MB limit' },
        { status: 400 }
      );
    }

    // Step 6: Generate unique filename
    const timestamp = Date.now();
    const sanitizedFileName = file.name.replace(/[^a-zA-Z0-9.-]/g, '_');
    const key = `receipts/${userId}/${timestamp}-${sanitizedFileName}`;

    // Step 7: Convert file to buffer
    const arrayBuffer = await file.arrayBuffer();
    const buffer = Buffer.from(arrayBuffer);

    // Step 8: Upload to S3
    const command = new PutObjectCommand({
      Bucket: BUCKET_NAME,
      Key: key,
      Body: buffer,
      ContentType: file.type,
    });

    await s3Client.send(command);

    // Step 9: Generate URL (LocalStack URL format)
    const url = `http://localhost:4566/${BUCKET_NAME}/${key}`;

    return NextResponse.json({
      success: true,
      url: url,
      key: key,
    });

  } catch (error: any) {
    console.error('Receipt upload error:', error);
    return NextResponse.json(
      { 
        error: 'Failed to upload receipt',
        details: error.message 
      },
      { status: 500 }
    );
  }
}
```

**Understanding the Code:**

**Auto-Create Bucket Pattern:**

```typescript
async function ensureBucketExists() {
  try {
    await s3Client.send(new HeadBucketCommand({ Bucket: BUCKET_NAME }));
  } catch (error: any) {
    if (error.name === 'NotFound' || error.$metadata?.httpStatusCode === 404) {
      await s3Client.send(new CreateBucketCommand({ Bucket: BUCKET_NAME }));
    }
  }
}
```

This pattern:

1. Tries to check if the bucket exists (`HeadBucketCommand`)
2. If it doesn't exist (404 error), creates it (`CreateBucketCommand`)
3. If it exists, does nothing (idempotent operation)
4. Runs on every upload, but only creates bucket once

**Why This Is Better Than Manual Creation:**

* **Manual:** Developer must remember to run `aws s3 mb` command
* **Manual:** Bucket disappears when LocalStack restarts
* **Manual:** New team members don't know they need to create bucket
* **Auto-create:** Works automatically, no setup needed
* **Auto-create:** Survives LocalStack restarts
* **Auto-create:** Team-friendly, no documentation needed

**File Organization Pattern:**

```typescript
const key = `receipts/${userId}/${timestamp}-${sanitizedFileName}`;
```

This creates a folder structure:

```
expense-receipts/
└── receipts/
    ├── auth0|user1/
    │   ├── 1732723800000-receipt.jpg
    │   └── 1732724100000-invoice.png
    └── auth0|user2/
        └── 1732724200000-ticket.jpg
```

Benefits:

* **Organized by user** (easy to find user's receipts)
* **Timestamped** (prevents filename conflicts)
* **Sanitized** (removes special characters that cause S3 errors)

***

#### Install Required AWS SDK Packages

```bash
npm install @aws-sdk/client-s3
```

This installs the AWS SDK for S3, including:

* `S3Client`: Main S3 client
* `PutObjectCommand`: Upload files
* `HeadBucketCommand`: Check if bucket exists
* `CreateBucketCommand`: Create new buckets

***

#### Test the Auto-Create Feature

**Step 1: Make sure LocalStack is running:**

```bash
docker-compose ps
```

Should show `expense-tracker-localstack` with status "Up (healthy)".

**Step 2: Restart your dev server:**

```bash
npm run dev
```

**Step 3: Upload a receipt:**

1. Go to <http://localhost:3000/dashboard>
2. Click "+ Add Expense"
3. Fill in the form
4. Select a receipt image
5. Click "Add Expense"
