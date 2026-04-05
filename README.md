# Clinical AI Agent with Rare Disease Scanner

A medical AI system that conducts structured patient evaluations, coordinates imaging consultations, synthesizes diagnoses, and automatically screens for rare diseases via RAG over 340k+ clinical case reports with human-in-the-loop follow-up.

## Architecture

The repository contains two separate projects:

| Project | Description | Package Manager |
|---------|-------------|-----------------|
| `copilotkit-app/` | Turborepo monorepo: Next.js app + LangGraph Python agent + MCP server | pnpm |
| `frontend/` | Standalone Next.js 15 app (patient registry + AI chat) | npm |

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Next.js Frontend                        │
│  Patient Registry │ AI Chat │ Rare Disease Panel │ Imaging   │
└────────────────────────┬────────────────────────────────────┘
                         │ CopilotKit v2 (bidirectional state)
┌────────────────────────▼────────────────────────────────────┐
│                   LangGraph Python Agent                     │
│                                                              │
│  Phase 1: Patient Intake                                     │
│  Phase 2: Imaging Review                                     │
│  Phase 3: Documentation                                      │
│  Phase 4: Initial Diagnosis                                  │
│  Phase 5: Deliver Diagnosis                                  │
│  Phase 6: Rare Disease Scan ← FAISS RAG + KG + HITL          │
│  Phase 7: Final Synthesis                                    │
└────────────────────────┬────────────────────────────────────┘
                         │
     ┌───────────────────┼───────────────────┐
     ▼                   ▼                   ▼
┌─────────┐      ┌──────────────┐    ┌──────────────┐
│ FAISS   │      │ kg.feather   │    │ UMLS→MONDO   │
│ Index   │      │ (Biomedical  │    │ Mapping JSON │
│ 340k+   │      │  Knowledge   │    │              │
│ cases)  │      │  Graph)      │    │              │
└─────────┘      └──────────────┘    └──────────────┘
```

### Phase 6: Rare Disease Scanner

After the initial diagnosis is delivered, the system automatically:

1. **Embeds** the case summary with `abhinand/MedEmbed-large-v0.1` and retrieves top-10 matches from a FAISS index of 340k+ clinical case reports
2. **Deduplicates** to ~5 unique diseases and maps UMLS CUIs → MONDO IDs via pre-generated JSON
3. **Extracts symptoms** from the biomedical knowledge graph (`kg.feather`), deduplicating via parent-child phenotype relationships
4. **Scores coherence** using Jaccard symptom overlap + an isolated LLM judgment (`plausible`/`implausible`/`uncertain` at `temperature=0.3`)
5. **Classifies missing symptoms** as `askable` (patient-reportable) vs `diagnostic_tests` (requires labs/imaging)
6. **Surfaces interactive questions** in the UI when askable symptoms are detected — the doctor/patient answers, the agent re-scans, and the loop continues until no askable symptoms remain

## Initialization

### Prerequisites

- **Node.js 18+** and **pnpm** (for `copilotkit-app/`)
- **Node.js 18+** and **npm** (for `frontend/`)
- **Python 3.12+** with **uv** package manager
- **OpenAI-compatible LLM endpoint** (the agent connects to a local Qwen server at `localhost:8080` by default)
- **Supabase project** (for patient registry and auth)

### 1. Clone and Extract Data Files

```bash
git clone <repo-url>
cd Main

# Unzip the FAISS index and metadata (required for Phase 6)
unzip shareable.zip -d shareable/
```

The following large data files must be present at the repo root (they are gitignored):

| File | Purpose |
|------|---------|
| `kg.feather` | Biomedical knowledge graph (disease-phenotype relations) |
| `mondo_exactmatch_umls.sssom.tsv` | UMLS CUI → MONDO ID mapping source |
| `shareable/faiss_index/` | FAISS vector index of 340k+ clinical cases |
| `shareable/metadata.pkl` | Metadata for FAISS index entries |

### 2. Set Up the LangGraph Agent

```bash
cd copilotkit-app

# Install all workspace dependencies
pnpm install

# Generate the UMLS → MONDO mapping (one-time)
cd apps/agent
uv run src/create_umls_mondo_mapping.py

# Set environment variables
cat > .env << 'EOF'
OPENAI_API_KEY=your-key-here
EOF

# Return to monorepo root
cd ../..
```

### 3. Set Up the Frontend

```bash
cd frontend

# Install dependencies
npm install

# Set environment variables
cp .env.example .env  # or create manually
```

Required environment variables for `frontend/`:

```
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
LANGGRAPH_DEPLOYMENT_URL=http://localhost:8123
LANGSMITH_API_KEY=your-key  # optional
```

### 4. Start Everything

**Option A: Start all services from the monorepo**

```bash
cd copilotkit-app
pnpm dev        # Starts app (3000) + agent (8123) + mcp
pnpm dev:app    # Frontend only
pnpm dev:agent  # Agent only
```

**Option B: Start the standalone frontend**

```bash
cd frontend
npm run dev     # Starts on port 3000 (or next available)
```

### 5. Verify

- Open `http://localhost:3000` — you should see the patient registry / doctor dashboard
- Select a patient to enter the AI chat
- The agent will walk through Phases 1–5 (intake → diagnosis)
- After Phase 5, Phase 6 (Rare Disease Scan) triggers automatically
- If askable symptoms are detected, a `RareDiseasePanel` slides up from the bottom with interactive questions

## Project Structure

```
Main/
├── copilotkit-app/                    # Turborepo monorepo
│   ├── apps/
│   │   ├── app/                       # Next.js frontend (CopilotKit showcase)
│   │   ├── agent/                     # LangGraph Python agent
│   │   │   ├── main.py                # Agent entry point, state schema, workflow
│   │   │   ├── pyproject.toml         # Python dependencies
│   │   │   └── src/
│   │   │       ├── medical.py         # Medical tools (diagnosis, imaging, notes)
│   │   │       ├── rare_disease_scanner.py  # Phase 6 scanner module
│   │   │       ├── create_umls_mondo_mapping.py  # One-time mapping generator
│   │   │       └── umls_to_mondo_mapping.json  # Generated mapping (gitignored)
│   │   └── mcp/                       # MCP server
│   ├── package.json
│   └── turbo.json
├── frontend/                          # Standalone Next.js 15 app
│   ├── app/
│   │   ├── page.tsx                   # Doctor dashboard
│   │   ├── layout.tsx                 # Root layout (dark theme)
│   │   ├── chat/[patientId]/page.tsx  # Per-patient AI chat
│   │   └── api/copilotkit/            # CopilotKit API route
│   ├── components/
│   │   ├── ui/                        # shadcn/ui primitives
│   │   └── copilotkit/
│   │       ├── rare-disease-panel.tsx # HITL UI for Phase 6
│   │       └── ImageChatPopup.tsx     # Imaging consultation UI
│   ├── lib/copilotkit/
│   │   └── generative-ui-hooks.tsx    # CopilotKit config + frontend tools
│   └── utils/supabase/                # Supabase client setup
├── kg.feather                         # Biomedical KG (gitignored)
├── mondo_exactmatch_umls.sssom.tsv    # UMLS→MONDO mapping (gitignored)
├── shareable.zip                      # FAISS index archive (gitignored)
└── shareable/                         # Extracted FAISS index + metadata (gitignored)
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15, React 19, TailwindCSS 4, shadcn/ui, Framer Motion |
| Agent | LangGraph, LangChain, CopilotKit v2 |
| LLM | Qwen (via local OpenAI-compatible endpoint at `localhost:8080`) |
| RAG | FAISS (CPU), `abhinand/MedEmbed-large-v0.1` |
| Knowledge Graph | `kg.feather` (disease-phenotype positive relations) |
| Database | Supabase (patient registry, auth, RLS) |
| Monorepo | Turborepo + pnpm workspaces |

## Key Design Decisions

- **Default to `implausible`**: Most cases will NOT have a rare disease. The scanner outputs a "consider this possibility" flag for the doctor, not a diagnosis.
- **Isolated LLM for judgment**: Phase 6 uses a separate LLM instance with `temperature=0.3` for deterministic clinical assessment, independent of the main agent's creative temperature.
- **Bidirectional state sync**: CopilotKit v2 agent state pattern — state lives in the Python agent, frontend reads via `agent.state` and writes via `agent.setState()`.
- **HITL loop**: The scanner can be called multiple times. Each iteration incorporates user answers to askable questions until no askable symptoms remain.
