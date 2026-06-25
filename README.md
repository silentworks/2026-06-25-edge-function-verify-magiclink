# Edge Function & Magic Link Verifier

Single-page HTMX app that generates magic link token hashes via a Supabase edge function and verifies them client-side using `supabase.auth.verifyOtp`.

## Local Development

### Prerequisites

- Docker
- Supabase CLI (`npx supabase`)

### Setup

```bash
# Start Supabase local services
npx supabase start

# Seed the database with 2 test users (alice@example.com, bob@example.com)
npx supabase db reset

# Serve the HTML page
npx serve . &
# Or: python3 -m http.server 3000

# Open in browser
open http://127.0.0.1:3000
```

### Workflow

1. Enter a user ID in the **Call Edge Function** form and submit — the edge function looks up the user by ID and returns a generated magic link token hash.
2. Copy the `hashed_token` value, paste it into the **Token Hash** field in the **Verify Magic Link** form, and click Verify.
3. On success, the verify form is hidden and session status is displayed with a **Sign Out** button.
4. On page refresh, `getSession` checks for an existing session — if found, the signed-in section is shown immediately.

## Using with Hosted Supabase

Update these values in `index.html`:

### Supabase URL & Anon Key

```js
const sbClient = supabase.createClient(
  'https://<project>.supabase.co',       // your project URL
  '<your-supabase-anon-key>'             // anon key from Settings > API
)
```

### HTMX Headers

```html
<body hx-headers='{"apikey": "<your-supabase-anon-key>"}'>
```

### Edge Function URL

```html
<form hx-get="https://<project>.supabase.co/functions/v1/get-token-hash"
```

### Deploy the Edge Function

```bash
npx supabase functions deploy get-token-hash
```

## Seed Users

`supabase/seed.sql` creates two pre-confirmed users (`alice@example.com`, `bob@example.com`) with verified emails. Run `npx supabase db reset` to re-apply the seed.
