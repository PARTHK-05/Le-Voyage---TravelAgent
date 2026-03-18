# Le Voyage

Le Voyage is an AI powered travel planning platform with three integrated products:

- A React web app for trip planning, discovery, group coordination, saved places, and memory books.
- A Node.js/Express API layer that combines CRUD travel data with AI generated itinerary intelligence.
- A Chrome extension that captures travel places from YouTube and Instagram and saves them into user profiles.

The codebase is organized as a monorepo with `frontend/`, `backend/`, and `extension/` modules.

## Project Status

This repository is in active development. Core planning and AI pipelines are implemented and functional, with some mixed maturity areas (legacy routes, duplicated dependencies, and hardcoded API base URLs) documented below.

## Project Explanation

Le Voyage is designed to reduce the time and effort required to plan meaningful trips. Instead of manually collecting destinations, checking transport options, finding food, and organizing group decisions across multiple apps, this platform brings everything into one AI-assisted workflow.

### What Problem It Solves

Traditional travel planning is fragmented:

- discovery happens on social media
- budgeting happens in notes or spreadsheets
- itinerary planning happens manually
- group coordination happens in chat apps

Le Voyage combines these workflows into a single planning system where users can discover, save, generate, and refine travel plans with collaborative support.

### How Users Experience the Product

1. A user signs up and sets travel preferences.
2. They discover destination ideas in the dashboard through AI prompts.
3. They generate discovery plans and day wise itinerary suggestions.
4. They can ask itinerary specific chat questions for refinement.
5. They store final trips, budgets, and notes in persistent trip workspaces.
6. For social content, they use the Chrome extension to analyze a YouTube/Instagram post and save places directly.
7. They collaborate with others through group trips and pooled budget contributions.
8. After planning or travel, they generate narrative memories in the Memory Book feature.

### End-to-End System Flow

1. Frontend captures user input and sends requests to backend APIs.
2. Backend controllers validate request data and route logic to services or AI agents.
3. AI agents use Groq and Gemini based prompt pipelines to generate travel outputs.
4. Travel helper tools call external providers for transport, food, and accommodation context.
5. MongoDB stores user accounts, saved places, trips, and group trip records.
6. Responses return to frontend for interactive planning UI rendering.
7. Chrome extension uses the same backend for auth, place analysis, and save operations.

### Why the Architecture Matters

- Separation of concerns: routes, controllers, services, and agents are split by responsibility.
- Reusable AI pipeline: planners, discovery, and memory features can evolve independently.
- Multi-surface integration: web app and extension share the same domain data.
- Scalable feature growth: new planner modules can be added without rewriting core auth and trip persistence.

## Key Features

- Authentication with JWT (signup/login) and protected trip APIs.
- AI travel discovery ideas by destination query.
- Theme based discovery plans (heritage, food, adventure, nature, culture, nightlife).
- AI assisted trip generation pipeline:
	- destination discovery
	- food suggestions
	- activity plan and questions
	- final itinerary synthesis with external travel tools
- Saved places workflow:
	- URL/text analysis using LangChain + LangGraph + Gemini
	- metadata scraping and geocoding
	- persistent saved places per user
- Group trip management:
	- create/join groups
	- member pooling and contribution updates
- Memory Book story generation from trip pages using Gemini.
- Travel utility endpoints for trains, buses, food stalls, and accommodation.
- Chrome extension for one click place analysis and save.

## Monorepo Structure

```text
Le-Voyage/
	backend/      Express API, controllers, AI agents, MongoDB models
	frontend/     React + Vite client app
	extension/    Chrome MV3 extension
```

## Architecture Overview

### Frontend (`frontend/`)

- Stack: React 19, Vite 7, React Router, Leaflet, Framer Motion, Tailwind CSS 4.
- Routing includes public landing/auth flows and protected dashboard flows.
- `AuthContext` stores token/user in localStorage and injects JWT into API calls.
- `tripService` includes a local first fallback and remote migration strategy.

### Backend (`backend/`)

- Stack: Node.js, Express 5, MongoDB (Mongoose), JWT auth, Groq SDK, LangChain, LangGraph.
- Controllers split by domain (`auth`, `trip`, `groupTrip`, `places`, `memoryBook`, `ai`, etc.).
- AI agent modules under `backend/agents/` compose multi step prompt workflows.
- Services under `backend/services/` contain shared clients and tool orchestration.

### Extension (`extension/`)

- Chrome Extension Manifest V3.
- Supports YouTube/Instagram page analysis.
- Authenticates against backend and saves analyzed places.
- Opens web dashboard pages for saved content review.

## Tech Stack

### Frontend

- `react`, `react-dom`, `react-router-dom`
- `vite`
- `tailwindcss`
- `framer-motion`, `gsap`
- `leaflet`, `react-leaflet`

### Backend

- `express`, `cors`, `dotenv`
- `mongoose`
- `jsonwebtoken`, `bcryptjs`
- `groq-sdk`
- `@langchain/core`, `@langchain/google-genai`, `@langchain/langgraph`
- `axios`, `cheerio`, `multer`

### Extension

- Vanilla JS + Chrome Extensions API (MV3)

## Prerequisites

- Node.js 18+ (recommended 20+)
- npm 9+
- MongoDB instance (local or cloud)
- API keys for AI and travel data providers (see Environment Variables)
- Google Chrome (for extension usage)

## Quick Start

### 1. Clone and install

```bash
git clone <your-repo-url>
cd Le-Voyage

cd backend
npm install

cd ../frontend
npm install
```

### 2. Configure environment

Create `backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb_connection_string
JWT_SECRET=strong_secret

GROQ_API_KEY=your_groq_api_key
GROQ_API_KEY_DP=your_groq_api_key_for_planner
GEMINI_API_KEY=your_gemini_api_key

GOOGLE_PLACES_API_KEY=your_google_places_key
TAVILY_API_KEY_BUS=your_tavily_bus_key
TAVILY_API_KEY_TRAIN=your_tavily_train_key

SUPABASE_URL=optional_supabase_url
SUPABASE_SERVICE_ROLE_KEY=optional_supabase_service_role_key
```

### 3. Run backend

```bash
cd backend
npm run dev
```

Backend starts at `http://localhost:5000`.

### 4. Run frontend

```bash
cd frontend
npm run dev
```

Frontend starts at `http://localhost:5173`.

## Scripts

### Backend

- `npm run dev`: start backend with nodemon
- `npm start`: start backend with node

### Frontend

- `npm run dev`: start Vite dev server
- `npm run build`: production build
- `npm run preview`: preview production build
- `npm run lint`: run ESLint

## API Surface (Current)

Base URL: `http://localhost:5000`

### Auth

- `POST /api/auth/signup`
- `POST /api/auth/login`

### AI Discovery

- `POST /api/ai/travel-ideas`
- `POST /api/ai/discovery-plan`

### Trip Planning Pipeline

- `POST /api/trip/discover`
- `POST /api/trip/food`
- `POST /api/itinerary/generate`
- `POST /api/chat/chat`

### Places (Extension + Dashboard)

- `POST /api/places/analyze` (public)
- `POST /api/places/save` (auth)
- `GET /api/places/saved` (auth)
- `DELETE /api/places/saved/:placeId` (auth)

### Memory Book

- `POST /api/memory-book/generate-story` (auth)

### Group Trips

- `GET /api/group-trips/mine` (auth)
- `POST /api/group-trips` (auth)
- `POST /api/group-trips/:groupId/join` (auth)
- `POST /api/group-trips/:groupId/pool` (auth)

### User Trips

- `GET /api/trips` (auth)
- `POST /api/trips` (auth)
- `PATCH /api/trips/:tripId` (auth)

### Travel Utilities

- `POST /api/train-search/search`
- `POST /api/bus-search/search-buses`
- `POST /api/food-stalls`
- `POST /api/accommodation/search`

### Legacy/Additional Utility Endpoints

- `GET /api/test-db`
- `POST /api/attractions`
- `POST /api/average-budget`
- `POST /api/group-attractions`
- `POST /api/add-user-interest`
- `GET /api/user-interests`

## Data Models (MongoDB)

- `User`
	- auth fields, preferences, saved destinations
	- embedded `savedPlaces[]` for extension and dashboard flows
- `Trip`
	- owner scoped trip planning data, itinerary, budget, generated plan, memory book
- `GroupTrip`
	- organizer/member model with pooled budget and generated plan artifacts
- `UserInterest`
	- utility model for attraction and interest experiments

## Chrome Extension Setup

1. Ensure backend is running on `http://localhost:5000`.
2. Ensure frontend is running on `http://localhost:5173` (for dashboard deep links).
3. Generate icons in `extension/icons/`:
	 - `icon16.png`, `icon48.png`, `icon128.png`
4. Open `chrome://extensions`.
5. Enable Developer Mode.
6. Click Load unpacked and select `extension/`.

The extension popup supports:

- login
- analyze current YouTube/Instagram page
- save analyzed places
- open the dashboard saved places page

## Engineering Analysis Notes

Based on a full pass over backend, frontend, and extension modules:

1. Overall architecture is modular and easy to navigate (controllers/routes/agents/services split is clear).
2. Frontend and extension currently hardcode API base URLs to localhost; env driven API base config would improve deployability.
3. `backend/package.json` contains duplicate dependency keys (`axios`, `bcryptjs`, `cheerio`, `mongoose`) and should be cleaned.
4. There are legacy/commented sections in AI and planner agents, suggesting ongoing refactoring.
5. Some utility code references Supabase patterns while active backend persistence is MongoDB first.
6. Route file `backend/routes/interests.js` exists but is not mounted in `backend/server.js`.

## Recommended Next Improvements

1. Add `.env.example` files for backend and frontend.
2. Move frontend/extension API base URLs to environment variables.
3. Add API request/response examples with OpenAPI or Postman collection.
4. Add backend test coverage for auth, trip CRUD, group trip logic, and places save flows.
5. Add CI pipeline (lint/build/test) for frontend and backend.

## Known Ports

- Backend: `5000`
- Frontend: `5173`

## License

No license file is currently defined in this repository. Add a `LICENSE` file before public distribution.