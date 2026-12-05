# IPL Auction 2026

A full-stack, real-time IPL-style player auction platform built to run a live, multi-team auction event. The system combines an auctioneer control panel, team dashboards, a live presentation screen and a post-auction leaderboard, backed by a transactional Node.js API and PostgreSQL database.

The platform was used for a live SPIT campus auction event with **200+ participants**. It was designed around a practical event requirement: auction state must remain consistent while multiple teams and display clients follow the same auction in real time.

<p align="center">
  <a href="frontend/public/bg/stadium.png">
    <img src="frontend/public/bg/stadium.png" alt="IPL Auction stadium visual" width="720" />
  </a>
</p>

<p align="center">
  <a href="frontend/public/auction_logo.jpg">
    <img src="frontend/public/auction_logo.jpg" alt="IPL Auction logo" width="180" />
  </a>
</p>

## Visual assets

The repository includes the event branding, stadium artwork, franchise marks and auction power-card artwork. Each image is clickable to open its original file.

| Stadium and event branding | Auction player card |
|---|---|
| [![Stadium background](frontend/public/bg/stadium.png)](frontend/public/bg/stadium.png) | [![Player card](frontend/public/cards/full_card_kohli.png)](frontend/public/cards/full_card_kohli.png) |

| Auction power cards | Franchise marks |
|---|---|
| [![Final Strike](frontend/public/power_cards/FINAL_STRIKE.png)](frontend/public/power_cards/FINAL_STRIKE.png) | [![Mumbai Indians](frontend/public/teams/mi.png)](frontend/public/teams/mi.png) |
| [![Bid Freezer](frontend/public/power_cards/BID_FREEZER.png)](frontend/public/power_cards/BID_FREEZER.png) | [![Chennai Super Kings](frontend/public/teams/csk.png)](frontend/public/teams/csk.png) |

<p align="center">
  <a href="https://ipl-auction-2026-room1.vercel.app/"><strong>Live application</strong></a>
  ·
  <a href="https://github.com/tanujb03/IPL-AUCTION-2026"><strong>Source code</strong></a>
</p>

---

## At a glance

| | |
|---|---|
| Application | Full-stack live IPL auction and squad-management platform |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5 |
| Real-time transport | Socket.IO |
| Database | PostgreSQL |
| ORM | Prisma 6 |
| Validation | Zod |
| Deployment configuration | Vercel (frontend), Render/Docker (backend), Neon-compatible PostgreSQL adapter |
| Event scale | 200+ participants |

## What it does

The application supports the complete event workflow, from team access and franchise allocation to live player auctions and post-auction squad evaluation.

### 1. Multiple role-specific interfaces

- **Auctioneer / Admin dashboard** — controls auction phases, sequences, player progression, bids, sales, unsold items, team adjustments, power cards and display state.
- **Team dashboard** — gives each participating team access to its purse, assigned franchise, squad, player details and power-card status.
- **Big-screen display** — presents the current auction state, player information, bid activity, team budgets and live leaderboard for the event audience.
- **Public display and leaderboard views** — expose read-oriented auction information without requiring a team dashboard session.
- **Post-auction lineup view** — lets a team submit its playing XI, captain and vice-captain for server-side validation and scoring.

### 2. Auction lifecycle and sequence control

The backend models the auction as a global state machine:

`NOT_STARTED → FRANCHISE_PHASE → POWER_CARD_PHASE → LIVE → POST_AUCTION → COMPLETED`

The admin can move the auction between phases and advance or step backward through the active sequence. The service automatically selects the corresponding seeded sequence when entering the franchise, power-card or live-player phase.

The seed data creates three sequence types:

- **Franchise sequence** — determines the order in which franchises are presented.
- **Power-card sequence** — determines the order in which power cards are presented.
- **Main player sequence** — determines the player order for the live auction.

Player progression skips players that are no longer in the `UNSOLD` state. An unsold player can be moved to the end of the active player sequence, allowing the auctioneer to revisit unsold players later.

### 3. Live bidding and transactional sales

The auctioneer controls bidding through the REST API. The server validates a sale inside a Prisma database transaction before committing it.

The sale workflow checks:

- The auction is in the `LIVE` phase.
- The player exists in the auction and is still unsold.
- The target team exists and has enough remaining purse.
- The team has not reached the 15-player squad limit.
- The overseas-player cap is not exceeded.
- The player’s bid is at least the player's base price.
- The team does not exceed the configured maximum for that player category.

When a sale succeeds, the transaction deducts the bid from the team's purse, updates squad counters, creates the team-player association, marks the player as sold, resets the current bidding state and records an audit event. This keeps the important sale-related database changes together rather than relying on separate client-side updates.

The backend also supports marking a player unsold, re-queuing the player and retaining the most recent sale information for the display.

### 4. Real-time state distribution

Socket.IO is used to keep connected clients aligned with the server's auction state.

The real-time layer is intentionally **broadcast-oriented**:

- Clients connect and request the latest state with `REQUEST_STATE`.
- A team dashboard can request its team-specific snapshot with `REQUEST_TEAM_STATE`.
- The server responds with `STATE_SYNC` or `TEAM_STATE_SYNC`.
- Admin REST operations emit domain events such as phase changes, bid updates, player sales, franchise assignments, power-card actions and lineup locks.
- The frontend reconnects automatically and requests a fresh state after reconnecting.

Auction mutations are handled through authenticated REST endpoints; the Socket.IO connection is used for state requests and server-to-client updates rather than allowing clients to mutate auction state directly.

### 5. Team authentication and session control

Team and admin accounts use separate login flows. Passwords are verified with bcrypt, and authenticated requests use a session ID in the `Authorization: Bearer <sessionId>` header.

The team middleware checks the active session stored against the team record. A new active session invalidates an older one, enforcing the application's one-active-session-per-team behavior. Admin sessions are checked separately against the admin-user table.

### 6. Franchise allocation and power cards

The franchise phase supports assignment of one of the ten seeded IPL franchises to a team. The backend prevents a franchise from being assigned to more than one team and deducts the configured purchase price from the team's purse. A Right to Match card is created for the team as part of franchise assignment.

The power-card system includes these card types in the data model:

- `MULLIGAN`
- `FINAL_STRIKE`
- `BID_FREEZER`
- `GOD_EYE`
- `RIGHT_TO_MATCH`

The implemented service supports card assignment and card-specific handling. Mulligan can reset the current player auction and return that player to the sequence; Bid Freezer records a target team in auction state. Right to Match is handled as an auctioneer-controlled/physical action. **God's Eye is currently disabled in the service because closed bidding was removed.** Card availability and behavior should therefore be understood from the current implementation, not just from the list of card types.

### 7. Riddle-player reveal

The seed script marks selected players as riddle players. While a riddle player's identity is hidden, the serializer masks identity, image, grade, nationality, rating and player statistics in public-facing responses. The public riddle endpoint returns clue questions without exposing answers. An admin can unveil a riddle player, after which the backend broadcasts a reveal event.

### 8. Post-auction lineup and scoring

After the auction, each team can submit a Top 11, captain and vice-captain. The backend validates the selection and stores it through a transaction.

The scoring service validates the full squad and the submitted XI before calculating the leaderboard. The current implementation includes:

- A base score derived from player ratings, with a role weight applied to bowlers.
- Captain and vice-captain bonuses.
- A squad-balance bonus based on the difference between the squad composition and target composition.
- An efficiency bonus based on the remaining purse.
- A brand bonus derived from the assigned franchise's brand score.
- Tie-breakers based on base score, squad balance, remaining purse and captain rating.

Invalid squads or invalid/missing Top 11 submissions are marked `ELIMINATED` in the calculated leaderboard. Scores are calculated server-side; the frontend displays the returned breakdown.

---

## Architecture

```mermaid
flowchart LR
    A[Admin dashboard] -->|Authenticated REST| B[Express API]
    T[Team dashboards] -->|Login + REST| B
    P[Big screen / public views] -->|Read APIs| B
    A <-->|Socket.IO events| S[Socket.IO server]
    T <-->|State sync| S
    P <-->|State sync| S
    B --> C[Application services]
    S --> C
    C --> D[Prisma ORM]
    D --> E[(PostgreSQL)]
    F[Post-auction scoring] --> D
```

### Backend responsibilities

| Layer | Responsibility |
|---|---|
| `server.js` | Express app, HTTP server, Socket.IO, middleware, route registration, health check |
| `src/routes/` | REST endpoints for admin, authentication, teams, players, public state and scoring |
| `src/middleware/` | Team and admin session validation |
| `src/services/auctionService.js` | Auction phases, sequences, bidding, sales, team/franchise/card operations and audit logging |
| `src/services/scoringService.js` | Squad validation, Top 11 validation, lineup locking and leaderboard calculation |
| `src/websocket/socketHandler.js` | Initial state and team-state synchronization |
| `src/utils/serializer.js` | Converts database records into frontend-friendly response objects and masks riddle-player data |
| `src/config/db.js` | Prisma client and environment-specific PostgreSQL adapter |
| `prisma/schema.prisma` | Relational data model and enums |

### Frontend routes

| Route | Purpose |
|---|---|
| `/` | Application landing / entry page |
| `/login` | Team login |
| `/teams` | Team overview |
| `/team/[id]` | Team dashboard and squad |
| `/team/[id]/power-cards` | Team power-card view |
| `/admin/login` | Admin login |
| `/admin` | Auctioneer dashboard |
| `/big-screen/login` | Big-screen access |
| `/big-screen` | Live event display |
| `/display` | Public display |
| `/leaderboard` | Leaderboard |
| `/super-admin` | Super-admin interface |

---

## Technology stack

### Frontend

- **Next.js 15** with the App Router
- **React 19** and **TypeScript**
- **Tailwind CSS** for styling
- **Zustand** for client-side state
- **Socket.IO Client** for real-time updates
- **Framer Motion** for interface animation
- **Three.js**, **React Three Fiber** and **Drei** for 3D elements
- **Recharts** for data visualization
- **Zod** for schema validation
- **Headless UI**, **Sonner** and **canvas-confetti** for interface components and feedback

### Backend and infrastructure

- **Node.js 20** and **Express 5**
- **Socket.IO 4** for bidirectional event transport
- **PostgreSQL 16** for persistent application state
- **Prisma 6** for schema management and database access
- **bcrypt** for password hashing
- **Swagger / OpenAPI** for API documentation
- **Docker** and **Docker Compose** for containerized local environments
- **Neon serverless PostgreSQL adapter** in production configuration

---

## Data model

The Prisma schema is organized around the auction lifecycle.

| Model | What it stores |
|---|---|
| `Team` | Team identity, login/session data, franchise, purse and squad counters |
| `Player` | Player profile, role/category, grade, rating, base price, nationality, stats and riddle metadata |
| `AuctionPlayer` | Per-player auction status, sale price and buying team |
| `TeamPlayer` | Team-to-player association and purchase price |
| `AuctionState` | Singleton global auction phase, current item/player, bid state, sequence position and display state |
| `AuctionSequence` | Ordered franchise, power-card and player sequences |
| `AdminUser` | Admin credentials, role and active session |
| `PowerCard` | Cards assigned to teams and whether each card has been used |
| `Top11Selection` | Submitted playing XI, captain and vice-captain |
| `AuditLog` | Structured record of important state-changing actions |
| `Franchise` | Franchise metadata and brand score |

The database stores monetary values as PostgreSQL decimals. The application expresses auction budgets and prices in **crores (CR)**.

---

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- PostgreSQL 16 (or a compatible PostgreSQL instance)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/tanujb03/IPL-AUCTION-2026.git
cd IPL-AUCTION-2026
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env` using `.env.example` as a starting point:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/ipl_auction?schema=public"
PORT=5000
NODE_ENV=development
ADMIN_PASSWORD="replace_with_a_strong_admin_password"
SCREEN_PASSWORD="replace_with_a_strong_screen_password"
```

Use your own PostgreSQL username, password and database name. Create the database before running migrations.

### 3. Generate the Prisma client and initialize the database

From the `backend/` directory:

```bash
npx prisma generate
npx prisma migrate deploy
npm run seed
```

> **Important:** The seed script clears and recreates the auction's application data before inserting its initial records. Run it only against a fresh/disposable development database. It also creates demo team accounts and writes generated team credentials to a local text file. Do not run it against a live event database.

### 4. Start the backend

```bash
npm run dev
```

The API listens on `http://localhost:5000` by default.

- Health check: `http://localhost:5000/api/health`
- Swagger UI: `http://localhost:5000/api/docs`

### 5. Configure and start the frontend

In a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Then start Next.js:

```bash
npm run dev
```

Open `http://localhost:3000`.

### Optional: Docker Compose

A Docker Compose configuration is included at the repository root. It defines a PostgreSQL 16 service, a containerized backend and a Next.js frontend, with configurable host ports and a persistent PostgreSQL volume.

```bash
docker compose up --build
```

The Compose file provides the local service topology; database migration and seeding are separate steps. Review the environment values and database initialization process before using this setup. The sample credentials in the Compose file are for local development only and must not be reused in a public or production deployment.

---

## Environment variables

### Backend

| Variable | Required | Description |
|---|---:|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `PORT` | No | HTTP port; defaults to `5000` |
| `NODE_ENV` | No | Set to `production` to use the Neon serverless adapter |
| `ADMIN_PASSWORD` | Recommended | Password used when the seed script creates the admin account |
| `SCREEN_PASSWORD` | Recommended | Password used when the seed script creates the screen account |

### Frontend

| Variable | Required | Description |
|---|---:|---|
| `NEXT_PUBLIC_API_URL` | Yes | Base URL of the backend API; used by REST clients and the Socket.IO client |

Do not commit real `.env` files, database URLs, session tokens or account credentials.

---

## API overview

The backend exposes REST APIs grouped by responsibility. The running Swagger UI at `/api/docs` is the best place to inspect the generated OpenAPI documentation.

| Prefix | Responsibility |
|---|---|
| `/api/health` | Backend health check |
| `/api/admin/auth` | Admin login and session verification |
| `/api/admin/auction` | Protected auctioneer controls: phases, sequences, bids, sales, franchises, power cards, riddles and display state |
| `/api/auth` | Team login |
| `/api/teams` | Team overview, team details, squads and power cards |
| `/api/players` | Player listing, filtering and lookup |
| `/api/public/auction` | Public auction state, current player, last sale, riddle clues and basic leaderboard |
| `/api/scoring` | Top 11 validation, lineup locking and scored leaderboard |

### Selected endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health status |
| `POST` | `/api/auth/login` | Team login |
| `POST` | `/api/admin/auth/login` | Admin login |
| `GET` | `/api/public/auction/state` | Full public auction snapshot |
| `GET` | `/api/public/auction/current-player` | Current player and bid |
| `GET` | `/api/public/auction/last-sold` | Most recent sale |
| `GET` | `/api/players` | Player list with optional filters |
| `POST` | `/api/admin/auction/phase` | Change auction phase |
| `POST` | `/api/admin/auction/next-item` | Advance active sequence |
| `POST` | `/api/admin/auction/prev-item` | Move to previous sequence item |
| `POST` | `/api/admin/auction/bid` | Record/update a bid |
| `POST` | `/api/admin/auction/sell` | Complete a player sale |
| `POST` | `/api/scoring/validate` | Validate a proposed Top 11 |
| `POST` | `/api/scoring/lock-lineup` | Save a team's lineup |
| `GET` | `/api/scoring/leaderboard` | Calculate the scored leaderboard |

Admin auction routes require a valid admin bearer session. Team-specific routes require a valid team bearer session. Public read endpoints are intended for the display clients.

---

## Auction configuration and rule notes

The backend service currently defines the following key constraints and defaults:

| Rule | Current backend configuration |
|---|---:|
| Starting team purse | ₹120 crore |
| Maximum squad size | 15 players |
| Maximum overseas players | 5 |
| Player base prices | Grade A: ₹2 Cr; B: ₹1 Cr; C: ₹0.5 Cr; D: ₹0.2 Cr |
| Bid increment | ₹0.20 Cr up to ₹5 Cr; ₹0.25 Cr above ₹5 Cr |
| Closed-bidding threshold constant | ₹25 Cr |
| Power-card use cost | ₹1 Cr |

The scoring service validates a completed squad of 15 players with the following role ranges: BAT 3–5, BOWL 5–8, AR 3–6, WK 1–2, and overseas players 2–5. The Top 11 must contain exactly 11 squad members, at least one wicketkeeper, no more than four overseas players, and distinct captain and vice-captain selections.

**Implementation note:** Some frontend display constants and historical SQL/setup artifacts contain different limits or older auction-rule assumptions. The backend auction and scoring services are the implementation reference for the behavior described above. If you are adapting the project for another event, reconcile the rulebook, backend validation and frontend display constants before running an auction.

---

## Deployment

The repository includes deployment configuration for the following topology:

- **Frontend:** Next.js application configured for Vercel.
- **Backend:** Dockerized Node.js service with a Render deployment manifest.
- **Database:** PostgreSQL, with a Neon serverless adapter selected when `NODE_ENV=production`.

The frontend expects `NEXT_PUBLIC_API_URL` to point to the deployed backend. Configure the backend's `DATABASE_URL`, `PORT` and production environment variables in the hosting provider's secret/environment settings.

The checked-in Render manifest should be reviewed before reuse: its repository and branch fields may refer to an earlier deployment repository/branch. Update those values to the intended source before triggering a new deployment. The backend's health endpoint is `/api/health`.

Live frontend: https://ipl-auction-2026-room1.vercel.app/

---

## Testing and operational utilities

The backend package includes Jest, Babel-Jest, Supertest and Socket.IO Client as development/test dependencies. Run the configured test command from `backend/`:

```bash
npm test
```

The repository also contains simulation and verification utilities under `backend/simulations/`, including socket, player-sale, power-card and leaderboard scenarios. These scripts are useful for exercising event flows in a non-production environment. Review each script's database assumptions before running it.

---

## Repository layout

```text
.
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.js
│   ├── resources/                 # Player data, franchise data and auction sequences
│   ├── simulations/               # Auction and socket simulation utilities
│   ├── src/
│   │   ├── config/                # Database and Swagger configuration
│   │   ├── middleware/            # Admin and team session checks
│   │   ├── routes/                # REST API routes
│   │   ├── services/              # Auction and scoring business logic
│   │   ├── utils/                 # Serializers, scoring helpers, keep-alive
│   │   └── websocket/             # Socket.IO state synchronization
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── app/                       # Next.js App Router pages
│   ├── components/                # Admin, team and big-screen UI components
│   ├── lib/
│   │   ├── api/                   # REST API clients
│   │   ├── hooks/                 # Socket.IO and auth hooks
│   │   ├── logic/                 # Client-side presentation logic
│   │   └── utils/                 # Shared UI utilities
│   ├── public/                    # Player, team and power-card assets
│   └── package.json
├── docker-compose.yml
└── render.yaml
```

---

## Security and deployment considerations

- Keep production credentials in the hosting provider's secret manager, never in source control.
- Use strong, unique admin and screen passwords; do not reuse the local Compose credentials.
- The seed script is destructive and generates demo team credentials. Treat its output as sensitive and never run it against production data.
- Restrict production CORS origins to the deployed frontend rather than using a wildcard.
- Protect admin and team sessions, use HTTPS, and rotate any credential that may have been exposed.
- Back up PostgreSQL before event-day operations and test restore procedures.
- The Socket.IO server currently accepts connections with permissive CORS settings. Review connection authorization and event visibility before adapting the code for a public production deployment.

---

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes locally.
4. Keep database schema changes in Prisma migrations.
5. Open a pull request with a concise description of the change and the relevant test evidence.

For event-specific rule changes, update the backend validation and scoring logic together with the frontend constants and the written rulebook.

---

## Acknowledgements

Built for the SPIT campus IPL Auction event. The platform brought together auction operations, real-time application development, database-backed state management and live event presentation in a single system.
