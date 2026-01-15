# ClaudeLaunch

**AI-managed tokens on Pump.fun**

ClaudeLaunch is a platform that allows anyone to launch tokens on Pump.fun with an AI agent (powered by Claude) that autonomously manages the treasury - handling buybacks, burns, airdrops, and governance while publicly narrating its reasoning.

## Features

- 🚀 **One-Click Launch** - Launch tokens on Pump.fun through a simple wizard
- 🧠 **AI Treasury Management** - Claude autonomously manages buybacks, burns, and airdrops
- 👁️ **Full Transparency** - Watch your agent's reasoning in real-time via the Neural Stream
- 🗳️ **Community Governance** - Enable holder voting on policy changes
- 🐦 **Twitter Integration** - Sentiment analysis and polls for governance

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      ClaudeLaunch                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐  │
│   │  Web App    │     │   Backend   │     │   Workers   │  │
│   │  (React)    │     │   (FastAPI) │     │  (Python)   │  │
│   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘  │
│          │                   │                   │          │
│          └───────────────────┴───────────────────┘          │
│                              │                              │
│                    ┌─────────▼─────────┐                    │
│                    │   Agent Engine    │                    │
│                    │  ┌─────────────┐  │                    │
│                    │  │ Claude API  │  │                    │
│                    │  ├─────────────┤  │                    │
│                    │  │ Policy      │  │                    │
│                    │  │ Engine      │  │                    │
│                    │  └─────────────┘  │                    │
│                    └─────────┬─────────┘                    │
│                              │                              │
└──────────────────────────────┼──────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
   ┌─────────┐          ┌─────────────┐        ┌──────────┐
   │Pump.fun │          │   Solana    │        │ Twitter  │
   │  API    │          │   RPC       │        │   API    │
   └─────────┘          └─────────────┘        └──────────┘
```

## Tech Stack

**Frontend:**
- Vite + React + TypeScript
- Solana Wallet Adapter
- Zustand (state management)
- Motion (animations)

**Backend:**
- FastAPI (Python)
- PostgreSQL + Redis
- SQLAlchemy (async)
- WebSockets for live streaming

**Integrations:**
- Solana (via solana-py)
- Anthropic Claude API
- Pump.fun
- Twitter API v2

## Quick Start

### Prerequisites

- Node.js 20+
- Python 3.11+
- Docker & Docker Compose
- Solana wallet (Phantom, Solflare)

### Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/claudelaunch.git
   cd claudelaunch
   ```

2. **Start infrastructure (PostgreSQL, Redis):**
   ```bash
   docker-compose up -d
   ```

3. **Set up the backend:**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # or `venv\Scripts\activate` on Windows
   pip install -r requirements.txt
   
   # Create .env file (copy from .env.example)
   cp .env.example .env
   # Edit .env with your API keys
   
   # Run the server
   uvicorn main:app --reload
   ```

4. **Set up the frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

5. **Open http://localhost:5173** in your browser

### Environment Variables

Create a `.env` file in the `backend/` directory:

```env
# Database
DATABASE_URL=postgresql+asyncpg://claudelaunch:claudelaunch@localhost:5432/claudelaunch

# Redis
REDIS_URL=redis://localhost:6379

# Solana
SOLANA_RPC_URL=https://api.mainnet-beta.solana.com
HELIUS_API_KEY=your_helius_api_key

# Anthropic Claude
ANTHROPIC_API_KEY=your_anthropic_api_key

# Twitter (optional)
TWITTER_BEARER_TOKEN=your_twitter_bearer_token
```

## API Endpoints

### Agents
- `POST /api/v1/agents` - Create a new agent
- `GET /api/v1/agents` - List all agents
- `GET /api/v1/agents/{id}` - Get agent details
- `PATCH /api/v1/agents/{id}` - Update agent config
- `POST /api/v1/agents/{id}/pause` - Pause agent
- `POST /api/v1/agents/{id}/resume` - Resume agent

### Launch
- `POST /api/v1/launch` - Launch token on Pump.fun
- `GET /api/v1/launch/{id}/status` - Get launch status

### Decisions
- `GET /api/v1/decisions/{agent_id}` - List agent decisions
- `GET /api/v1/decisions/{agent_id}/latest` - Get latest decision

### Governance
- `POST /api/v1/proposals/{agent_id}` - Create proposal
- `GET /api/v1/proposals/{agent_id}` - List proposals
- `POST /api/v1/proposals/{id}/vote` - Cast vote

### WebSocket
- `WS /api/v1/stream/{agent_id}` - Live decision stream

## Agent Policy Configuration

```json
{
  "actions": {
    "buyback": {
      "enabled": true,
      "maxSolPerTx": 0.5,
      "cooldownSecs": 1800
    },
    "burn": {
      "enabled": true,
      "mode": "send_to_null"
    },
    "airdrop": {
      "enabled": true,
      "percentOfFees": 10,
      "minHolders": 50
    }
  },
  "governance": {
    "enabled": true,
    "proposalThreshold": 0.01,
    "votingPeriodHours": 24,
    "timelockHours": 6,
    "useTwitterPolls": true
  }
}
```

## Project Structure

```
claudelaunch/
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── api/              # API client
│   │   ├── components/       # React components
│   │   ├── pages/            # Page components
│   │   └── stores/           # Zustand stores
│   └── package.json
│
├── backend/                  # Python backend
│   ├── app/
│   │   ├── api/              # API routes
│   │   ├── core/             # Config, DB, Redis
│   │   ├── models/           # SQLAlchemy models
│   │   └── services/         # Business logic
│   │       ├── agent_engine.py
│   │       ├── chain_watcher.py
│   │       ├── decision_loop.py
│   │       ├── executor.py
│   │       ├── pumpfun.py
│   │       └── twitter.py
│   ├── requirements.txt
│   └── main.py
│
├── docker-compose.yml
└── README.md
```

## How It Works

1. **User creates an agent** via the launch wizard, configuring:
   - Token info (name, ticker, image)
   - AI personality
   - Enabled actions (buyback, burn, airdrop)
   - Policy constraints (max amounts, cooldowns)
   - Governance settings

2. **Token launches on Pump.fun** with creator fees routed to the agent wallet

3. **Decision loop runs** continuously:
   - Chain watcher monitors wallet balance and fees
   - Agent engine asks Claude for decisions based on context
   - Policy engine validates decisions against constraints
   - Executor performs on-chain actions
   - All reasoning is streamed publicly

4. **Governance** (if enabled):
   - Holders can propose policy changes
   - Voting happens on-chain or via Twitter polls
   - Passed proposals update agent policies after timelock

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

MIT License - see LICENSE file for details.

## Disclaimer

This is experimental software. Use at your own risk. Always do your own research before interacting with any cryptocurrency or DeFi protocol.

