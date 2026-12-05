# BarkahFlow

A point-of-sale application for small shops. A sale starts with a product and a quantity, proceeds through checkout, and becomes an invoice. The same local data model tracks stock, customers, payments, and outstanding debt.

## Getting started

For the web development server, install Node.js 22 and npm. Use a Supabase development project for the authentication and PIN-reset integrations.

```sh
git clone https://github.com/Mount1ssir/barkahflow.git
cd barkahflow
npm ci
```

Create `.env.local` in the project root with the public URL and anonymous key from your development project.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```

Run `npm run dev` and open the local URL printed by Next.js (normally http://localhost:3000). Device integrations such as barcode scanning and biometric authentication need the native runtime. For PIN recovery, apply the SQL in `supabase/migrations/` to the development project in timestamp order and configure the two functions under `supabase/functions/`.

## Run a sale with local storage

The browser uses a mock database driver. It returns empty query results and discards writes. To keep products and invoices between sessions, install Rust and the [Tauri desktop prerequisites](https://v2.tauri.app/start/prerequisites/) for your operating system. Stop the standalone Next.js server and run `npm run tauri -- dev` from the project root. Tauri starts the frontend and opens the desktop window with SQLite enabled.

## Explore the implementation

- [Checkout components](components/pos) implement the cart, product selection, and payment flow.
- [Database driver](src/lib/db.ts) contains the SQLite schema and platform-specific storage logic.
- [Android project](app/android) contains the Capacitor wrapper.
