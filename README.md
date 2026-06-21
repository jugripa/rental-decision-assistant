# Rental Decision Assistant

A **multi-agent AI system** that helps renters in Toronto make informed decisions by revealing the "invisible data" behind rental listings — true costs, neighborhood safety, transit access, and landlord communication.

> 🏆 Built during the **Product Compass Buildathon**. One of the few teams to ship a working end-to-end prototype and demo it live.

## Live Demo

🔗 [View on Product Compass Gallery](https://go.productcompass.pm/gallery/3cd856e4-dd2a-471a-84d4-edb3e3369c89)

## Architecture

The system uses three specialized AI agents orchestrated through n8n:

```
┌─────────────────────────────────────────────────┐
│                   Lovable (Frontend)             │
│              Conversational UI + Supabase         │
└──────────────┬──────────────────┬────────────────┘
               │   API Callbacks  │
┌──────────────▼──────────────────▼────────────────┐
│                n8n (Backend Engine)                │
│                                                   │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │  🔍 Scout   │  │  📊 Analyst  │  │ 💬 Asst  │ │
│  │  (Search)   │→ │  (Context)   │→ │ (Action) │ │
│  │  Apify API  │  │  Open Data   │  │  Reports │ │
│  └─────────────┘  └──────────────┘  └──────────┘ │
└───────────────────────────────────────────────────┘
```

### The Three Agents

| Agent | Role | Data Source |
|:------|:-----|:-----------|
| **🔍 The Scout** | Searches and retrieves rental listings matching user criteria | Apify Kijiji Scraper |
| **📊 The Analyst** | Enriches listings with neighborhood context, safety scores, and true cost calculations | Toronto Open Data, CMHC Stats |
| **💬 The Assistant** | Compares saved listings, generates reports, and drafts landlord communications | LLM reasoning |

### Key Technical Challenge

The frontend (Lovable) used an isolated internal Supabase instance that the n8n backend couldn't directly access. We solved this by passing state through API callbacks — each agent enriched the payload with relevant data, using both deterministic logic (cost calculations, data lookups) and probabilistic reasoning (preference matching, recommendation ranking).

## Project Structure

```
├── docs/
│   ├── AI_Renter_Agent_PRD.md                    # Full Product Requirements Document
│   ├── Renters_MultiAI_Agent_System_Idea.md       # Initial architecture & feasibility
│   ├── PRD _ Rental Decision Support Assistant.md  # Extended PRD with user flows
│   └── prd_guide.md                               # PRD methodology reference
├── workflows/
│   ├── 1_Main_Orchestrator.json     # n8n: Main routing and conversation logic
│   ├── 2_Search_Feed.json           # n8n: Apify integration + data enrichment
│   └── 3_Tradeoff_Analysis.json     # n8n: Listing comparison and reporting
└── README.md
```

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- Apify account (for Kijiji scraper)
- Supabase project (for state management)
- Google Maps API key (for transit/distance calculations)

### Environment Variables
Configure these in your n8n instance:
- `SUPABASE_PROJECT_ID`
- `GOOGLE_MAPS_API_KEY`
- `N8N_SECRET_TOKEN`

### Import Workflows
Import the three JSON files from `workflows/` into your n8n instance.

## Development Approach

This project was built using **spec-driven development**:
1. An [AI PRD Creator Agent](https://github.com/jugripa/ai-prd-creator) generated the initial PRD
2. An [n8n Workflow Builder Agent](https://github.com/jugripa/n8n-workflow-builder-agent) architected the backend via MCP
3. The frontend was built on Lovable and connected through API callbacks

**Development time:** 8 hours (Buildathon constraint)

## License

MIT
