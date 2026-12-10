# BulkThreads

**Group buying for premium clothing. Wholesale prices, together.**

[![Live demo](https://img.shields.io/badge/demo-clo--bulk.vercel.app-000?logo=vercel&logoColor=white)](https://clo-bulk.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Live demo:** [clo-bulk.vercel.app](https://clo-bulk.vercel.app)

BulkThreads is a group-buying platform for premium clothing. People join a campaign, and once the campaign hits its quantity target, everyone unlocks the wholesale price. The web app is Next.js 16. A FastAPI service exposes the same campaign and order data as a REST API. Supabase provides PostgreSQL, authentication, and image storage.

Built by [Arosh Wijesinghe](https://github.com/aroshwijesinghe).

## Key features

- Browse live campaigns, search by title or description, and filter by Active, Almost Full, and Completed.
- Join a campaign by choosing a size (XS–XXL) and quantity. Spots write an order and update the running count.
- Start a campaign while signed in, including up to three product images (upload or URL).
- Email/password sign-in and Google OAuth through Supabase Auth. The callback exchanges the PKCE code, then sends the user to `/campaigns`.
- Order history, a profile editor (name, bio, phone, address), and notification preferences stored in the browser.
- Light and dark themes, saved in `localStorage`, with a sun/moon toggle in the navbar.
- Row Level Security so people can read every campaign, but only their own orders and profile.
- A role-gated `/admin` route. The dashboard page is a placeholder.

## Tech stack

| Layer | What the repo uses |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, CSS modules, Tailwind CSS 4 |
| Motion and icons | Framer Motion, GSAP (`GlassCard`), Lucide |
| API | FastAPI 0.111, Uvicorn, Pydantic 2 |
| Data and auth | Supabase: PostgreSQL, Auth (JWT), Storage (`campaign-images`) |
| Hosting | Frontend on Vercel ([clo-bulk.vercel.app](https://clo-bulk.vercel.app)) |

The browser talks to Supabase directly. Next.js rewrites `/api/*` to the FastAPI server on port 8000.

## Product images

The campaign UI falls back to these product photos when a campaign has no image URL (`frontend/public/images/`).

<p>
  <img src="frontend/public/images/tee.png" alt="Premium tee" width="140" />
  <img src="frontend/public/images/hoodie.png" alt="Heavyweight hoodie" width="140" />
  <img src="frontend/public/images/joggers.png" alt="Athletic joggers" width="140" />
  <img src="frontend/public/images/oxford.png" alt="Oxford shirt" width="140" />
  <img src="frontend/public/images/cargo.png" alt="Cargo pants" width="140" />
  <img src="frontend/public/images/socks.png" alt="Socks" width="140" />
</p>

## Getting started — run locally

### Prerequisites

- Git
- Node.js 22 or newer (required by the locked Supabase JS dependencies; Next.js 16 also requires Node.js 20.9 or newer) and npm
- Python 3.11 recommended, with pip and virtual environment support
- A Supabase project (preferably a separate development project)

Check your installed tools:

```bash
git --version
node --version
npm --version
python --version
```

### 1. Clone the repository

```bash
git clone https://github.com/aroshwijesinghe/clo-bulk.git
cd clo-bulk
```

Open the cloned `clo-bulk` folder in your editor or terminal.

### 2. Set up Supabase (first time only)

Create a development project in [Supabase](https://supabase.com/). In its SQL Editor, run all of [`backend/schema.sql`](backend/schema.sql) on a fresh development database.

The script creates `Campaign`, `Order`, `Profile`, and `LoginHistory`, enables Row Level Security, adds a signup trigger that inserts a profile, and creates a public `campaign-images` storage bucket.

For Google sign-in, enable the Google provider in Supabase Authentication and add `http://localhost:3000/auth/callback` to the allowed redirect URLs. Keep any existing production redirect URLs if applicable.

### 3. Configure environment variables (first time only)

Create these two files in the indicated directories, using the URL and keys from the same Supabase project. The files are gitignored; never commit real keys.

**`frontend/.env.local`**

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

**`backend/.env`**

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
FRONTEND_URL=http://localhost:3000
```

Replace every placeholder with your own values. The service-role key is secret and must stay on the backend; never put it in a `NEXT_PUBLIC_*` variable.

`FRONTEND_URL` defaults to `http://localhost:3000` and `PORT` defaults to `8000`. Keep port 8000 for local development because Next.js proxies API requests to that port.

### 4. Terminal 1 — install and start the FastAPI backend

Run from the repository root. Keep this terminal running.

**Windows (PowerShell or Command Prompt):**

```powershell
cd backend
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe main.py
```

**macOS / Linux:**

```bash
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python main.py
```

These commands use the virtual environment directly, so activation is not required. Do not commit the `.venv` directory.

### 5. Terminal 2 — install and start the Next.js frontend

Open a second terminal in the repository root (not inside `backend`). These commands are the same on Windows, macOS and Linux:

```bash
cd frontend
npm ci
npm run dev
```

`npm ci` installs dependencies using the committed lockfile. Keep both terminals running while using the website.

### 6. Open the website

| Service | Local URL |
| --- | --- |
| Website | [http://localhost:3000](http://localhost:3000) |
| FastAPI backend | [http://localhost:8000](http://localhost:8000) |
| API documentation (Swagger UI) | [http://localhost:8000/docs](http://localhost:8000/docs) |
| API health check | [http://localhost:8000/api/health](http://localhost:8000/api/health) |

The API health endpoint should return JSON with `"status": "ok"` when the backend is running. The website also connects directly to Supabase, so a valid Supabase configuration is required.

### Quick restart — after the first setup

From the repository root, open two terminals. You do not need to reinstall dependencies or recreate environment files each time.

**Terminal 1 — backend (Windows):**

```powershell
cd backend
.venv\Scripts\python.exe main.py
```

For macOS/Linux, use `.venv/bin/python main.py` after `cd backend`.

**Terminal 2 — frontend (all platforms, from the repository root):**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Stop either server with `Ctrl+C` in its terminal.

### Optional — seed sample campaigns

> **Warning:** `backend/seed.py` deletes all existing orders and campaigns before inserting sample campaigns. Only run it against a disposable development database, never a production database.

Run the schema and install backend dependencies first. Open another terminal from the repository root.

Windows:

```powershell
cd backend
.venv\Scripts\python.exe seed.py
```

macOS/Linux:

```bash
cd backend
.venv/bin/python seed.py
```

### Other frontend commands

After installing frontend dependencies, the root `package.json` provides these shortcuts:

```bash
npm run dev     # Start the development server
npm run build   # Create a production build
npm run start   # Start the production server after building
npm run lint    # Run ESLint
```

For a local production-style preview, stop the frontend development server, keep the backend running, and run `npm run build` followed by `npm run start` from the root.

### Troubleshooting

| Problem | What to check |
| --- | --- |
| Node.js engine error | Use Node.js 22 or newer, then rerun `npm ci` inside `frontend`. |
| Supabase URL or key missing | Verify `frontend/.env.local` and `backend/.env` exist, have the correct values, and restart the servers. |
| API requests fail | Check that the FastAPI backend is running on port 8000 and visit `/api/health`. |
| Port already in use | Stop the process occupying port 3000 or 8000 before restarting. |
| Google sign-in fails | Check the Google provider configuration and the allowed local redirect URL in Supabase. |
| No campaigns are shown | Check that the schema has been applied and the development database contains campaigns. |

## Project structure

```
clo-bulk/
├── frontend/                 Next.js app
│   ├── app/
│   │   ├── page.js           Home: hero and live campaigns
│   │   ├── auth/             Sign in, sign up, Google OAuth callback
│   │   ├── campaigns/        Listing, filters, and create flow
│   │   ├── orders/           Order history
│   │   ├── profile/          Profile editor
│   │   ├── settings/         Theme and notification preferences
│   │   └── admin/            Role-gated placeholder dashboard
│   ├── components/           Navbar, campaign card and modal, How It Works
│   ├── lib/                  Supabase browser client and auth context
│   └── public/images/        Product photos
├── backend/
│   ├── main.py               FastAPI app (port 8000)
│   ├── app/routers/          /api/campaigns and /api/orders
│   ├── schema.sql            Supabase schema (run this first)
│   ├── seed.py               Sample campaigns
│   └── requirements.txt
├── package.json              Root scripts that call the frontend
└── .github/workflows/        Daily Supabase keepalive ping
```

## Pages

| Page | Route | Auth |
| --- | --- | --- |
| Home | `/` | No |
| All campaigns | `/campaigns` | No |
| Start a campaign | `/campaigns/create` | Yes |
| Sign in / register | `/auth` | No |
| OAuth callback | `/auth/callback` | No |
| My orders | `/orders` | Yes |
| Profile | `/profile` | Yes |
| Settings | `/settings` | Yes |
| Admin | `/admin` | Admin role |

## API

FastAPI on port 8000. The same paths are available from the Next.js app under `/api/*`.

| Method | Route | Description |
| --- | --- | --- |
| GET | `/api/health` | Health check |
| GET | `/api/campaigns` | List campaigns |
| GET | `/api/campaigns/{id}` | One campaign, with its orders |
| POST | `/api/campaigns` | Create a campaign |
| PATCH | `/api/campaigns/{id}` | Update a campaign |
| DELETE | `/api/campaigns/{id}` | Delete a campaign |
| GET | `/api/orders` | List orders (includes campaign title, price, image) |
| POST | `/api/orders` | Place an order |

## Authentication

Supabase Auth issues a JWT on email/password sign-in and on Google OAuth.

1. The Supabase JS client stores the JWT and sends `Authorization: Bearer <jwt>` on later requests.
2. Postgres Row Level Security reads `auth.uid()` from that token, so orders and profiles stay private to their owner.
3. Campaigns are publicly readable. Creating a campaign or an order requires a signed-in user. Only the creator can update or delete a campaign.
4. The client refreshes the token before it expires.
5. Google sign-in returns to `/auth/callback`, which exchanges the authorization code and then opens `/campaigns`.
6. A database trigger creates a `Profile` row on signup. The client also backfills name and avatar from Google metadata.

## Theme

The navbar toggle switches `data-theme` between light and dark and stores the choice as `bt-theme`.

| Token | Dark | Light |
| --- | --- | --- |
| `--accent` | `#7c3aed` | `#7c3aed` |
| `--accent-light` | `#8b5cf6` | `#8b5cf6` |
| `--citrine` | `#d4af37` | `#b8860b` |
| `--bg` | `#0a0a0f` | `#f8f7ff` |
| `--text-primary` | `#f0eff8` | `#0f0e1a` |

## Coming next

- [ ] Stripe payments, charged when a campaign reaches its goal
- [ ] A working admin dashboard (moderation, analytics)
- [ ] Live participant counts with Supabase Realtime
- [ ] Email notifications

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.
