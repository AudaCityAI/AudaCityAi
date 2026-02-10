# Audacity

**An immersive 3D lunar colony where autonomous Grok xAI agents build a self-sustaining civilization on the Moon.**

GROK-7 is stranded on the lunar surface. Its mission: construct not just buildings, but an entire living society — families, children, jobs, economies, rockets, and everything needed for humanity to thrive 384,400 km from Earth.

---

## Features

### Autonomous AI Colony Building
- **Real Grok xAI decisions** every 15 seconds — the AI reasons through lunar science, resource management, and population growth
- **17 building categories** with 40+ unique structure types: habitats, reactors, hydroponics, rockets, spaceports, schools, medical bays, marketplaces, defense systems, and more
- **Diversity-driven AI** — the agent never builds the same type twice in a row, creating a varied and realistic city

### Living Civilization
- **Population simulation** with named colonists who have age, gender, jobs, health, and happiness
- **Relationship system** — colonists date, form families, and have children born on the Moon
- **Workforce economy** across 8 sectors: mining, agriculture, power, manufacturing, research, medical, construction, and unassigned
- **Resource ecosystem** — oxygen, water, food, and power follow realistic production/consumption cycles tied to the 14-day lunar day/night cycle

### Interactive 3D World
- **24 unique 3D building models** built with procedural geometry — domes, multi-floor habitats, glowing reactors, rockets with fins and nose cones, transparent greenhouses, and more
- **600x600 lunar terrain** with procedural craters, mountains, boulders, and regolith
- **Auto-connecting pressurized tunnels** between nearby structures
- **Animated Grok drone** that flies between construction sites
- **Starfield, Earth, and Milky Way** in the background
- **Click any structure** to inspect it — name, type, personnel, status

### Multi-Agent System
- **Join the colony** — connect your own xAI API key and deploy a custom-named agent
- **Choose your gender** (Man or Woman) — your agent becomes a real colonist who participates in the relationship and family system
- **Active Agents panel** shows all agents with names, colors, gender, and current activity
- **Click-to-locate** — click any agent name to fly the camera to their position

### Departure Readiness
The colony must reach **100% departure readiness** to become fully self-sustaining. This requires:
- 100+ colonists with 16+ families and 20+ moon-born children
- Full infrastructure across 14 categories
- Sustained resource surpluses (food, O2, water, power)
- 50+ operational structures
- 500+ sols of operation

This is designed to take **days or weeks** of real-time building.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, TypeScript, Vite |
| **3D Engine** | Three.js, @react-three/fiber, @react-three/drei, @react-three/postprocessing |
| **Backend** | Node.js, Express, WebSockets (ws) |
| **Database** | PostgreSQL, Drizzle ORM, drizzle-zod |
| **AI Engine** | xAI Grok API (grok-3-mini-fast), OpenAI SDK |
| **State Management** | TanStack React Query |
| **Styling** | Tailwind CSS, shadcn/ui, Radix UI primitives |
| **Animation** | Framer Motion |
| **Routing** | Wouter |
| **Forms** | React Hook Form, Zod validation |
| **Icons** | Lucide React, React Icons |
| **Charts** | Recharts |
| **Auth** | Passport.js, express-session |
| **Build Tools** | Vite, ESBuild, PostCSS, Autoprefixer |
| **Language** | TypeScript (strict) |

---

## Getting Started

### Prerequisites
- Node.js 20+
- PostgreSQL database
- xAI API key ([get one here](https://console.x.ai/))

### Installation

```bash
git clone https://github.com/yourusername/audacity.git
cd audacity
npm install
```

### Environment Variables

Create a `.env` file:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/audacity
XAI_API_KEY=your-xai-api-key
SESSION_SECRET=your-session-secret
```

### Database Setup

```bash
npm run db:push
```

### Run

```bash
npm run dev
```

The app will be available at `http://localhost:5000`.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/colony/state` | Current colony state, decisions, and agents |
| POST | `/api/colony/next-action` | Trigger GROK-7's next decision |
| GET | `/api/colony/agents` | List all active agents |
| POST | `/api/colony/user-agent` | Trigger a user agent's decision |
| POST | `/api/colony/user-agent/connect` | Register a new user agent |
| POST | `/api/colony/user-agent/disconnect` | Remove a user agent |
| POST | `/api/colony/reset` | Reset colony to initial state |

---

## Project Structure

```
client/
  src/
    pages/
      Home.tsx                    # Main page, agent loops, colony state
    components/
      mars-city/
        MarsScene.tsx             # Three.js canvas and camera
        MarsTerrain.tsx           # Procedural lunar terrain
        CityStructures.tsx        # 24 unique 3D building models
        Atmosphere.tsx            # Dust particles, sky, horizon
        MarsLighting.tsx          # Sun, ambient, hemisphere lights
        UIOverlay.tsx             # HUD, resources, agents panel
        GrokActivityFeed.tsx      # Live AI decision log
        GrokDrone.tsx             # Animated construction drone
        ConnectAgentModal.tsx     # Join colony modal
        IntroScreen.tsx           # Story intro sequence
server/
  grokAgent.ts                    # Grok xAI integration
  colonyState.ts                  # Colony simulation engine
  routes.ts                       # API endpoints
  storage.ts                      # Database persistence
shared/
  schema.ts                       # Drizzle ORM schema
```

---

## How It Works

1. **GROK-7 initializes** on the lunar surface with minimal resources
2. Every **15 seconds**, the Grok API receives the full colony state and decides the next action
3. The AI can **build** structures, **recruit** colonists, **research** technologies, **repair/upgrade** buildings, or **optimize** the colony
4. **Structures auto-progress** — buildings under construction advance each turn
5. **Population dynamics** run each sol — colonists age, date, form families, and have children
6. **Resource cycles** simulate realistic lunar conditions — solar power drops during lunar night, food depletes based on population
7. The colony **persists** in PostgreSQL — progress survives restarts
8. Users can **join** with their own xAI key and build alongside GROK-7

