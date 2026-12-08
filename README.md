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

## Getting started

### Prerequisites

- Node.js 18 or newer, and npm 9 or newer
- Python 3 with pip
- A Supabase project

### 1. Create the database

Tables are not created by the app. In the Supabase SQL Editor, run all of [`backend/schema.sql`](backend/schema.sql).

That script creates `Campaign`, `Order`, `Profile`, and `LoginHistory`, enables Row Level Security, adds a signup trigger that inserts a profile, and creates a public `campaign-images` storage bucket.

### 2. Environment variables

Both `.env` files are gitignored. Create them locally. Do not commit keys.

`frontend/.env.local`

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

`backend/.env`

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
FRONTEND_URL=http://localhost:3000
```

`FRONTEND_URL` is optional and defaults to `http://localhost:3000`. `PORT` defaults to `8000`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

App: [http://localhost:3000](http://localhost:3000)

From the repo root, after that install, `package.json` also exposes:

```bash
npm run dev     # next dev
npm run build
npm run start
npm run lint
```

### 4. Backend

```bash
cd backend
pip install -r requirements.txt
python main.py
```

API: [http://localhost:8000](http://localhost:8000) (interactive docs at `/docs`).

Optional sample campaigns. Run `schema.sql` first, or the seed fails.

```bash
cd backend
python seed.py
```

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
