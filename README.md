This repo reproduces server side queries with TanStack not being authenticated,
even when called with a valid token.

Setup

```sh
npm install
npx convex dev
```

In a new terminal:

```sh
npx convex env set SITE_URL=http://localhost:3000
echo "VITE_CONVEX_SITE_URL=$(npx convex env get CONVEX_SITE_URL)" >> .env.local
echo "SITE_URL=http://localhost:3000" >> .env.local
```

Repro steps:

1. Open http://localhost:3000/sign-up
2. Create a user and log in
3. Click "Server" at the top
4. Reload the page

Expected:

View the page with empty todos

Actual:

Unauthenticated error from Convex function

**Notes**

- The `todos:get` function throws on unauth to make this error obvious
- I ran this against a built from source backend and logged the request received
  at /api/query_at_ts - the Authorization header with valid bearer token is
  present
- What I saw was token validation kicking off, and then the udf being executed
  right after, while validation and oidc discovery were still running
- It's possible this is a race condition due to oidc discovery taking longer
  than normal with Better Auth (currently) - the well-known discovery endpoint
  returns a 302 because the actual endpoint is nested, and the jwks endpoint is
  not static
- In the backend logs I inserted (with AI, I don't write Rust), I did see jwt validation
  succeeding, but not until well after the function had already errored out
