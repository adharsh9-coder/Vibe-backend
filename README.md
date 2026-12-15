# Vibe-Adaptive Advertisement Optimizer — Backend

Closed-loop backend for generating and iteratively optimizing product advertisements by aligning visual aesthetics and marketing copy with audience sentiment via **Proximal Policy Optimization (PPO)**.

Instead of relying on static A/B testing or click-through rate (CTR) alone, this service orchestrates multimodal ad generation, ingests engagement feedback, computes sentiment-weighted rewards, and updates prompt weights across iterations.

---

## System Architecture

The backend is structured around an autonomous master controller coordinating two decoupled stages:

```mermaid
flowchart TD
    A[Product Inputs & Brand Assets] --> B[Master Controller]
    subgraph Part 1: Ad Generation Engine
        B --> C[Prompt & Tone Setup - LangChain]
        C --> D[Structured Copy Gen - Llama 3.1 / Groq]
        D --> E[Style Retrieval - CLIP Embeddings & Style Bank]
        E --> F[Img2Img Visual Gen - ComfyUI / SD 1.5]
    end
    F --> G[(Supabase - Ads & State)]
    F --> H[Social Media Engagement Simulator API]
    subgraph Part 2: RL Feedback & Tuning Loop
        H --> I[Sentiment Scoring - RoBERTa / VADER]
        I --> J[Weighted Reward Computation]
        J --> K[PPO Policy & Critic Update]
        K --> L[Prompt Weight Tuning]
    end
    L --> B
    H --> G
```

### Core Modules

| Module | Responsibility | Stack |
| :--- | :--- | :--- |
| **Master Controller** | Runs closed-loop optimization cycles, tracks iteration state, and coordinates generation-to-reward handoffs. | Python |
| **Text Generator** | Builds tone-conditioned prompts and enforces structured JSON ad copy (3 variants, 3 captions each). | LangChain, Groq API (Llama 3.1) |
| **Visual Pipeline** | Retrieves brand-aligned reference styles via CLIP embeddings and runs img2img generation. | CLIP, ComfyUI, Stable Diffusion 1.5 |
| **Engagement Integration** | Sends generated creatives to the standalone [Social Media Engagement Simulator API](<https://github.com/adharsh9-coder/Social_Ai_Agent.git>) (`POST /simulate`) and ingests Graph API–shaped metrics. | FastAPI client / HTTP |
| **RL Feedback & Tuning Loop** | Scores comments with RoBERTa/VADER, combines sentiment with likes and CTR into a scalar reward, and updates prompt parameters via PPO. | PyTorch / TensorFlow, RoBERTa, VADER, PPO |
| **Persistence Layer** | Stores campaign runs, ad variants, engagement logs, and reward history. | Supabase (PostgreSQL) |

---

## Key Engineering Decisions & Trade-offs

* **Decoupled feedback service:** Isolating the Social Media Engagement Simulator as an independent FastAPI microservice behind a Graph API–compatible JSON schema lets the backend swap synthetic feedback for live Instagram/Facebook Graph API data without changing database tables or reward logic.
* **Fast structured inference vs. model size:** Using Groq-hosted Llama 3.1 with strict JSON output formatting keeps copy generation latency low inside multi-iteration RL loops where slow LLM calls bottleneck policy updates.
* **Style-bank retrieval over full visual fine-tuning:** Pairing CLIP embeddings with a curated style bank and ComfyUI img2img preserves brand visual consistency without retraining diffusion weights per product line.
* **Composite reward shaping:** Combining RoBERTa/VADER comment sentiment with likes and CTR penalizes clickbait creatives that drive clicks alongside negative audience reactions.

---

## Data Flow & Storage Schema (Supabase)

Each iteration persists structured metrics returned from the engagement service:

* `total_no_of_likes` (`int4`) — aggregate likes across simulated/real users
* `total_no_of_ctr` (`float8`) — click-through rate percentage
* `reactions` (`jsonb`) — reaction distribution (`love`, `like`, `wow`, `haha`, `sorry`, `angry`)
* `comments` (`jsonb`) — array of raw comment strings fed into sentiment scoring

---

## Local Setup

### Prerequisites
* Python 3.10+
* Running ComfyUI instance with Stable Diffusion 1.5 checkpoint loaded
* Supabase project credentials
* Groq API key
* URL of a running Social Media Engagement Simulator API instance

### Installation

```bash
git clone [https://github.com/adharsh9-coder/Vibe-backend.git](https://github.com/adharsh9-coder/Vibe-backend.git)
cd Vibe-backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the project root (do not commit secrets):

```env
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_or_anon_key
SIMULATOR_API_URL=https://<your-space>.hf.space/simulate
COMFYUI_API_URL=[http://127.0.0.1:8188](http://127.0.0.1:8188)
```

### Running the Backend

```bash
# Replace with your actual entry point (e.g., uvicorn main:app --reload or python master_controller.py)
<your-start-command>
```

---

## Known Limitations & Planned Improvements

* **Synthetic distribution drift:** Simulated personas can converge on repetitive phrasing across many RL epochs; adding comment-diversity penalties and periodic human-labeled calibration checks mitigates reward hacking.
* **LLM reliability & rate limits:** High-frequency loop iterations require exponential backoff, fallback routing (e.g., via an LLM gateway), and strict schema validation with retries for malformed JSON outputs.
* **Containerization:** Adding a `Dockerfile` and `docker-compose.yml` to standardize backend + ComfyUI + simulator orchestration across environments.
