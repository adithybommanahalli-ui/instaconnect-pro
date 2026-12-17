# GMinsta — Share moments, beautifully

GMinsta is a React and TypeScript app for sharing photos, following creators, exchanging messages and discovering posts through hashtags. The current feed and authentication provider use the Express API, with MongoDB for storage and Socket.io for real-time messages.

## Illustrated walkthrough

[![Follow a photo from upload to discovery](docs/walkthrough.gif)](https://raw.githubusercontent.com/adithybommanahalli-ui/instaconnect-pro/main/docs/walkthrough.mp4)

[Download the 12-second video with sound (MP4)](https://raw.githubusercontent.com/adithybommanahalli-ui/instaconnect-pro/main/docs/walkthrough.mp4)

## ✨ Features

- 🔐 Email/password authentication
- 🖼️ Photo posts with captions and auto-extracted `#hashtags`
- ❤️ Likes and 💬 comments with notifications
- 👥 Follow / unfollow, suggested users
- 💬 Real-time direct messaging (Socket.io) with sent/delivered/read status
- 🔔 Notifications feed (likes, comments, follows)
- 🔎 Search users and hashtags
- 🧭 Explore grid of latest posts
- 🌗 Dark, glassmorphism + gradient UI design system

## 🧱 Tech Stack

**Frontend**
- React 18 + TypeScript + Vite
- Tailwind CSS + shadcn/ui (Radix UI primitives)
- TanStack React Query
- React Router
- Recharts, Embla Carousel, Sonner (toasts)

**Backend**
- **Express server** — Node.js, Express, MongoDB (Mongoose), JWT auth, Socket.io (see `server/`)

## 📁 Project Structure

```
.
├── src/                  # React frontend
│   ├── components/       # UI components (incl. shadcn/ui in components/ui)
│   ├── pages/             # Route pages (Feed, Profile, Messages, etc.)
│   ├── providers/         # Auth context/provider
│   ├── integrations/      # Supabase client + generated types
│   ├── lib/                # API client, socket client, utils
│   └── hooks/              # Custom hooks
├── server/                # Standalone Express + MongoDB backend
│   └── src/
│       ├── config/         # DB connection
│       ├── models/         # Mongoose schemas
│       ├── controllers/    # Route handlers
│       ├── routes/          # Express routers
│       ├── middleware/      # Auth, error handling, uploads
│       └── socket/           # Socket.io handlers
├── supabase/              # Supabase config + SQL migrations
└── public/                # Static assets
```

## 🚀 Getting Started (Frontend)

```bash
npm install
npm run dev
```

The app runs at `http://localhost:8080`.

### Environment variables

The [API client](src/lib/api.ts) defaults to `http://localhost:5000`. Start the Express server in a second terminal for sign-in and feed requests. To change the API address, set `VITE_API_URL` in `.env.local` at the repository root and restart Vite.

```
VITE_API_URL=http://localhost:5000
```

## 🖥️ Running the Local Backend (Express + MongoDB)

```bash
cd server
cp .env.example .env   # edit JWT_SECRET, etc.
npm install
npm run dev
```

This starts the API + WebSocket server at `http://localhost:5000`. See [`server/README.md`](server/README.md) for full API reference, Socket.io events, and data models.

Requires a local MongoDB instance (default URI: `mongodb://127.0.0.1:27017/gminsta`).

## 🗄️ Supabase files

The repository also includes a Supabase client and schema. The [authentication provider](src/providers/AuthProvider.tsx) and [feed](src/pages/Feed.tsx) call the Express client. Switching them to Supabase would require changes to those integrations.

The `supabase/migrations` folder contains the full schema (profiles, posts, likes, comments, follows, messages, notifications) with Row Level Security policies and storage buckets for post images and avatars. Apply migrations via the Supabase CLI or Lovable Cloud's built-in database tooling.

## 🧪 Testing

```bash
npm run test        # run once
npm run test:watch  # watch mode
```

Uses Vitest + Testing Library with jsdom.

## 🛠️ Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build |
| `npm run build:dev` | Development-mode build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |
| `npm run test` | Run tests with Vitest |

## 📄 License

This project is for educational/portfolio purposes.

CSE Department · GM University Davangere

## Author

Aditya Basavaraj
