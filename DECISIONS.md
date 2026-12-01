# Decisions

## 2026-12-01: Problem choice

**Decision:** Build WarrantyLens, a supplier warranty recovery agent.

**Why:** Clear business value (recovering money already spent on repairs). Large manufacturers have enterprise tools for this, but those need clean data; mid-size manufacturers with messy warranty data are underserved. The problem genuinely needs an agent: multi-step lookups, missing data and exceptions.

## 2026-12-01: Synthetic data and invented supplier names

**Decision:** Use synthetic claims, vehicles, parts, suppliers and contracts.

**Why:** Results must be reproducible on any machine, and no real company data is available or needed.

## 2026-12-01: Human approval before any recovery claim is sent

**Decision:** The agent drafts recovery claims; a human approves each one before it goes to a supplier.

**Why:** Sending a claim to a supplier is a business action with real consequences. A wrong claim damages the supplier relationship.

## 2026-12-01: LLM decides the path, tools do exact work

**Decision:** Date checks, contract rules and money calculations live in tools (code), not in the model.

**Why:** These have exact answers. Code is accurate and costs no tokens; the model is used for messy notes, choosing the next step and handling exceptions.

## 2026-12-01: Python with an OpenAI-compatible endpoint

**Decision:** Python, using the OpenAI SDK against an OpenAI-compatible endpoint configured in `.env`.

**Why:** Python is fast to build in and common for agent and eval work. An OpenAI-compatible endpoint keeps the model provider swappable through configuration only.
