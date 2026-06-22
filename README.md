# LangGraph Blog Writing Agent (with Research + AI Images)

An advanced **LLM-powered blog generation system** built using **LangGraph + OpenAI + Tavily + Gemini**, with a Streamlit UI for interactive blog creation, editing, and export.

This system generates **structured technical blogs end-to-end**, including:

- Automated planning
- Web research (when needed)
- Parallel section writing
- Citation-aware generation
- AI-generated diagrams/images
- Markdown export + downloadable bundles

---

# Key Features

### Intelligent Blog Planning

- Converts a topic into a structured blog plan
- Automatically splits into writing tasks
- Defines tone, audience, and blog type

### Adaptive Research Engine

- Uses Tavily search for real-time web data
- Supports:
  - Closed-book (no internet)
  - Hybrid (partial research)
  - Open-book (news-based blogs)

### Parallel Section Generation

- Each section is generated independently using LangGraph fan-out workers
- Ensures high-quality structured writing

### Citation-Aware Writing

- Strict evidence-based writing in open-book mode
- Supports grounded responses with source URLs

### AI Image Generation (Gemini)

- Automatically detects where images are needed
- Generates diagrams using Gemini 2.5 Flash Image
- Inserts images into final markdown

### Export System

- Markdown export
- Images folder export
- Full ZIP bundle download

### Streamlit UI

- Real-time execution tracking
- Plan visualization
- Evidence viewer
- Markdown preview renderer
- Image gallery
- Logs/debug panel
- Past blog loader

---

# System Architecture

User Input
↓
Router Node (decides research mode)
↓
Research Node (Tavily, optional)
↓
Orchestrator (creates structured blog plan)
↓
Fan-out Workers (parallel section generation)
↓
Reducer Pipeline:
├── merge_content
├── decide_images
├── generate_and_place_images (Gemini)
↓
Final Markdown + Images + ZIP Export

---

# Project Structure

├── bwa_backend.py # LangGraph backend (core engine)
├── frontend.py # Streamlit UI
├── images/ # Generated AI images
├── .env # API keys
├── requirements.txt # Dependencies
└── README.md

---

# ⚙️ Installation Guide

## 1. Clone Repository

```bash
git clone <your-repo-url>
cd <your-repo>
```

## 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 4. Setup Environment Variables

Create a .env file in root directory:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_gemini_api_key
```

## 5. Run Application

```bash
streamlit run frontend.py
```

# Core Workflow Details

## 1. Research Node

Determines blog mode:

| Mode        | Description                |
| ----------- | -------------------------- |
| closed_book | No external data needed    |
| hybrid      | Mix of LLM + web data      |
| open_book   | Fully web-grounded content |

## 2. Research Node

- Executes multiple search queries
- Extracts structured evidence
- Deduplicates URLs
- Filters outdated data (open-book mode)

## 3. Orchestrator

Creates structured plan:

- Blog title
- Audience
- Tone
- Task breakdown (5–9 sections)

Each task includes:

- Goal
- Bullet points
- Word target
- Citation requirements
- Code requirements (optional)

## 4. Worker Nodes

Each section is generated independently:

- Writes Markdown section
- Uses evidence if required
- Ensures structured output
- Enforces citation rules

## 5. Reducer Pipeline

### Step 1: Merge Content

Combines all sections into a single document

### Step 2: Decide Images

- Detects where diagrams are needed
- Inserts placeholders like:

<pre class="overflow-visible! px-0!" data-start="4390" data-end="4409"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[[IMAGE_1]]</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

### Step 3: Generate Images

- Calls Gemini image model
- Saves images locally
- Replaces placeholders in markdown

# Example Use Cases

- Technical blog writing automation
- Dev documentation generation
- AI-assisted tutorials
- Research-based article writing
- Content creation pipelines
- Educational content generation

# Author Notes

This system is designed as a **modular AI content generation engine** , where each component can be extended independently:

- Router → smarter decision logic
- Planner → better outlines
- Workers → specialized writing agents
- Reducer → multimodal enrichment layer

# License

MIT License

# If you like this project

Give it a star ⭐ and contribute improvements!
