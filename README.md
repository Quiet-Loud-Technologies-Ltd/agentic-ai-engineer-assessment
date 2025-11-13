# Agentic AI Engineer — Take-Home Assessment

Duration: 3 days  
Submission: Public GitHub Repo Link

## Objective

Build a minimal Multi-Agent Event Concierge that:

- Understands user queries
- Asks clarifying questions
- Uses RAG + vector search
- Learns user preferences (without fine‑tuning)
- Maintains conversation memory
- Uses at least two tools
- Coordinates between multiple agents
- Handles errors & avoids hallucinations

## Requirements

### 1. Agentic Core Loop

Model → Tool → Model → Final Answer  
Use guardrails to avoid hallucinated tool calls.

### 2. Tools (minimum 2)

- **EventSearchTool** – performs vector similarity search
- **UserProfileTool** – stores/retrieves user preferences

### 3. RAG + Vector DB

Include a dataset of **5–20 mock events**, with embeddings and metadata.

### 4. Memory

Track:

- Interests
- Preferences
- Previous conversation context

Memory may be Redis, JSON, or local storage.

### 5. Multi-Agent Design

At minimum:

- **Concierge Agent** (user‑facing)
- **EventSearch Agent** (RAG / retrieval)

### 6. Prompt Stability

Provide one example showing:

- A prompt change that caused instability
- How you fixed it

### 7. Error Handling

Your system must gracefully handle:

- Missing/invalid tool output
- Unexpected user queries
- Retrieval failures
- Model reasoning mistakes

### 8. Demo Conversation

Include a short transcript showing:

- Reasoning
- Clarifying questions
- RAG retrieval
- Preference learning

## Bonus (Optional)

- LangGraph
- Persistent memory
- Simple UI (CLI, HTML)
- Reasoning logs

## Additional Task — Voice Scaling (Concept)

Explain in **1 page** how your agent would scale to a voice system:

- Consider using ready tools
- Architecture & latency
- Session continuity
- Privacy + PII concerns

## Submission Instructions

### You must submit through GitHub:

1. Push your solution to a **public GitHub repository**
2. Include:

   - README.md
   - `/data` folder with events
   - All source code
   - `VOICE_SCALING.md`
   - Demo conversation

3. Send us the **GitHub link** before the deadline.

## Evaluation Criteria

- Agentic Design — 35%
- RAG + Vector DB Usage — 25%
- Code Quality & Modularity — 20%
- UX Realism & Interaction Flow — 5%
- Innovation — 15%
