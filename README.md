# Kuriftu AI

An AI-powered hotel reservation system with voice-enabled booking capabilities. Built with Next.js, Express, Prisma, and LiveKit.

## Features

- **Hotel Booking Interface**: Browse rooms, check availability, and make reservations
- **Voice AI Agent**: Hands-free booking via LiveKit voice integration
- **Admin Dashboard**: Manage rooms, bookings, and view analytics
- **Real-time Communication**: WebRTC-based voice interactions

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS 4
- **Backend**: Express.js, Prisma ORM, SQLite
- **Voice Agent**: Python, LiveKit Agents
- **Authentication**: JWT-based auth

## Local Development Setup

### Prerequisites

- Node.js 20+
- Python 3.11-3.12 (for voice agent)
- npm or yarn

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/HailuBoc/kuriftu-ai.git
cd kuriftu-ai

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install

# Setup database
npx prisma generate
npx prisma migrate dev
npx prisma db seed
cd ..
```

### 2. Configure Environment Variables

Copy `.env.local.example` to `.env.local` and update the values:

```bash
cp .env.local.example .env.local
```

Required variables:
- `DATABASE_URL` - SQLite database path
- `JWT_SECRET` - Secret for JWT tokens
- `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` - From LiveKit Cloud

### 3. Start the Services

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

**Terminal 3 - Voice Agent (optional):**
```bash
cd livekit-agent
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -e .
python -m kuriftu_agent.agent dev
```

### 4. Access the App

- Frontend: http://localhost:3003
- Backend API: http://localhost:4000

## Deployment

### Frontend (Vercel)
```bash
vercel --prod
```

### Backend (Render/Railway/etc.)
Deploy the `backend` folder as a Node.js service.

### Voice Agent (LiveKit Cloud)
```bash
cd livekit-agent
lk cloud auth
lk agent create
```

## Project Structure

```
kuriftu-ai/
├── src/                 # Next.js frontend
├── backend/             # Express API + Prisma
├── livekit-agent/       # Python voice agent
└── public/              # Static assets
```

## License

MIT
