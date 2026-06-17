# Tourvisto — Travel Agency Platform

A full-stack travel agency web app with a public booking site and an admin dashboard. Admins generate AI-powered trip itineraries using Gemini, which are then published for users to browse and book via Stripe.

## Features

### Public Site
- Browse featured destinations and all available trips (paginated)
- View full trip detail: day-by-day itinerary, weather info, best time to visit
- Book trips via Stripe payment links
- Confetti payment success page
- Google OAuth sign-in

### Admin Dashboard
- Stats cards: total users, total trips, active users (with month-over-month comparison)
- User growth chart (column + spline area) and trip trends chart by travel style
- Data grids: latest user signups and trips by interest
- AI trip generator — pick country, duration, travel style, interests, budget, group type; Gemini 2.0 Flash writes the itinerary and Unsplash fetches images
- Full trips and users management tables

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 + React Router v7 (SSR, framework mode) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Auth & Database | Appwrite (Google OAuth, collections) |
| AI | Google Gemini 2.0 Flash |
| Images | Unsplash API |
| Payments | Stripe (products, prices, payment links) |
| UI Components | Syncfusion (charts, grids, maps, dropdowns) |
| Error Monitoring | Sentry |
| Build Tool | Vite |

## Project Structure

```
app/
├── appwrite/         # Appwrite client, auth, dashboard, trips queries
├── lib/              # Stripe client, utility functions
├── constants/        # Nav items, chart config, form options, world map
├── routes/
│   ├── admin/        # Dashboard, trips, create-trip, all-users (protected)
│   ├── root/         # Public travel page, trip detail, sign-in, payment success
│   └── api/          # create-trip API route (Gemini + Stripe + Appwrite)
components/           # Header, TripCard, StatsCard, NavItems, Sidebar, etc.
```

## Getting Started

### Prerequisites

- Node.js 18+
- Accounts for: Appwrite, Google AI Studio, Stripe, Unsplash

### 1. Clone and install

```bash
git clone https://github.com/ankita-058/travel-agency-dashboard.git
cd travel-agency-dashboard
npm install
```

### 2. Set up Appwrite

Create a project, a database, and two collections:

**`users` collection**

| Attribute | Type | Required |
|-----------|------|----------|
| `accountId` | String | Yes |
| `email` | String | Yes |
| `name` | String | Yes |
| `imageUrl` | String | No |
| `joinedAt` | String | Yes |
| `status` | String | No |
| `itineraryCount` | Integer | No |

**`trips` collection**

| Attribute | Type | Required |
|-----------|------|----------|
| `tripDetails` | String (JSON) | Yes |
| `createdAt` | String | Yes |
| `imageUrls` | String[] | No |
| `userId` | String | Yes |
| `payment_link` | String | No |

Also enable **Google OAuth** in Appwrite: Auth → OAuth2 Providers → Google.

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
# Appwrite
VITE_APPWRITE_PROJECT_ID=
VITE_APPWRITE_API_ENDPOINT=https://cloud.appwrite.io/v1
VITE_APPWRITE_API_KEY=
VITE_APPWRITE_DATABASE_ID=
VITE_APPWRITE_USERS_COLLECTION_ID=
VITE_APPWRITE_TRIPS_COLLECTION_ID=

# Google Gemini AI
GEMINI_API_KEY=

# Stripe
STRIPE_SECRET_KEY=

# Unsplash
UNSPLASH_ACCESS_KEY=

# App base URL (used for Stripe redirect after payment)
VITE_BASE_URL=http://localhost:5173

# Syncfusion (required in production, optional in dev trial mode)
VITE_SYNCFUSION_LICENSE_KEY=
```

Where to get each key:
- **Appwrite**: Console → your project → API Keys / Settings
- **Gemini**: [aistudio.google.com](https://aistudio.google.com) → Get API Key
- **Stripe**: [dashboard.stripe.com](https://dashboard.stripe.com) → Developers → API Keys → Secret key
- **Unsplash**: [unsplash.com/developers](https://unsplash.com/developers) → New Application → Access Key
- **Syncfusion**: [syncfusion.com](https://www.syncfusion.com) → community license (free for individuals)

### 4. Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server (with Sentry instrumentation) |
| `npm run build` | Build for production |
| `npm start` | Serve production build |
| `npm run typecheck` | Run TypeScript type checking |

## Routes

| Path | Access | Description |
|------|--------|-------------|
| `/` | Public | Travel page — featured destinations + all trips |
| `/sign-in` | Public | Google OAuth sign-in |
| `/travel/:id` | Public | Trip detail with itinerary and booking |
| `/travel/:id/success` | Public | Payment success with confetti |
| `/dashboard` | Admin | Stats, charts, recent trips and users |
| `/trips` | Admin | All trips table |
| `/trips/:id` | Admin | Trip detail view |
| `/create-trip` | Admin | AI trip generator form |
| `/all-users` | Admin | All users table |
