# 🧠 TonBrain — AI-Powered TON Blockchain Analytics & Trading Assistant

> **TokenTon26 Hackathon Submission — AI Track**

## Live Demo
**[https://riven-tonbrain.surge.sh](https://riven-tonbrain.surge.sh)**

## What is TonBrain?

TonBrain is an intelligent analytics platform for the TON blockchain that combines real-time on-chain data with AI-powered analysis. It provides traders, developers, and users with actionable insights through natural language interaction.

## Features

### 📊 Dashboard
- Real-time TON price tracking with interactive charts
- AI trend analysis using SMA crossovers, RSI, and volatility metrics
- Network statistics (latest masterchain block, active jettons)
- Market insights generated from live data

### 🧠 AI Chat Assistant
- Natural language interface for TON blockchain queries
- Context-aware responses using live price and trend data
- Covers: DeFi, staking, wallets, NFTs, smart contracts, fees, bridges, security
- Suggested quick queries for discoverability

### 🪙 Token Explorer
- Top TON jettons ranked by holder count
- Sparkline charts showing 7-day trends
- Verification status badges
- Responsive sortable table

### 🛡️ Smart Contract Risk Analyzer
- Paste any TON address for instant AI risk assessment
- Risk score (0-100) with color-coded severity levels
- Factor-by-factor breakdown: balance, status, interfaces, activity, naming
- Account metadata display (status, balance, interfaces)
- AI-generated risk summary

### 💼 Portfolio Tracker
- Enter any wallet address to view all TON holdings
- TON balance + all jetton holdings with USD valuations
- Total portfolio value calculation
- Token breakdown with price per unit

### 🔍 Transaction Decoder
- Paste transaction hash or event ID
- Human-readable decoded output
- Supports: TON transfers, jetton transfers, NFT transfers, contract deploys, smart contract calls
- Full metadata display with action details

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | SvelteKit 2 + Svelte 5 (Runes) |
| Charts | Chart.js (interactive) + Custom SVG Sparklines |
| Blockchain | TON API (tonapi.io/v2) |
| AI Engine | Custom pattern-based analysis (no external AI API) |
| Styling | Custom CSS design system with CSS variables |
| Deploy | Surge.sh (static SPA) |

## AI Engine (No External API)

TonBrain's AI runs entirely client-side with zero external AI API dependencies:

- **Risk Scoring**: Multi-factor analysis of contract status, balance, interfaces, activity, naming
- **Trend Detection**: Simple Moving Average crossovers (SMA5/SMA10/SMA20), RSI calculation, volatility measurement
- **Sentiment Simulation**: Volume/price action based market sentiment
- **Natural Language**: Pattern-matched responses with context injection from live data
- **Transaction Decoding**: Action-type parser converting raw blockchain events to human-readable text
- **Market Insights**: Dynamic commentary generation from real-time network data

## Architecture

```
src/
├── lib/
│   ├── ai/
│   │   └── engine.js          # AI analysis engine (risk, trends, chat, decode)
│   ├── api/
│   │   ├── ton.js             # TON API client (tonapi.io/v2)
│   │   └── mock.js            # Fallback mock data
│   ├── components/
│   │   ├── Header.svelte      # Navigation with tab switching
│   │   ├── StatCard.svelte    # Animated stat display cards
│   │   ├── PriceChart.svelte  # Chart.js price visualization
│   │   ├── Sparkline.svelte   # SVG sparkline component
│   │   ├── ChatPanel.svelte   # AI chat interface
│   │   ├── TokenList.svelte   # Jetton explorer table
│   │   ├── RiskAnalyzer.svelte    # Contract risk assessment
│   │   ├── PortfolioTracker.svelte # Wallet portfolio view
│   │   ├── TxDecoder.svelte   # Transaction decoder
│   │   └── InsightsPanel.svelte   # AI market insights
│   ├── stores/
│   │   └── app.js             # Svelte stores + data fetching
│   └── utils/
│       └── helpers.js         # Formatting, validation, utilities
├── routes/
│   ├── +layout.svelte         # App shell with header/footer
│   ├── +layout.js             # SPA config
│   └── +page.svelte           # Main page with tab routing
└── app.css                    # Global design system
```

## TON Integration

All blockchain data comes from **TON API** (tonapi.io/v2):
- Account info and balances
- Jetton (token) listings and metadata
- Transaction events and decoding
- Network statistics (masterchain head)
- Rate data (TON/USD)

Graceful fallback to realistic mock data when API is unavailable.

## Design

- Dark mode with TON blue (#0098EA) accent
- Custom font pairing: Space Grotesk (display) + JetBrains Mono (data)
- Noise texture overlay for depth
- Staggered entrance animations
- Responsive across desktop, tablet, and mobile
- Glass-morphism header with backdrop blur

## Getting Started

```bash
npm install
npm run dev
```

## Build & Deploy

```bash
npm run build    # Builds to dist/
npx surge ./dist riven-tonbrain.surge.sh
```

## License

MIT

---

Built with ⚡ by Riven for TokenTon26 Hackathon
