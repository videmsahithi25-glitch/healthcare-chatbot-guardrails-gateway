# Healthcare Chatbot with Guardrails & LLM Gateway

A production-minded healthcare assistant built with LangChain's `create_agent`, combining safety guardrails with automatic multi-provider fallback for resilience against rate limits and outages.

## Features

**Safety Guardrails**
- 🚫 Blocks off-topic or harmful requests (custom `HealthcareSafetyFilter` middleware)
- 🔒 Redacts patient PII (emails, credit card numbers) before requests reach the model
- ✋ Requires human approval before booking appointments (human-in-the-loop)
- ⚕️ Validates outputs include appropriate medical disclaimers

**LLM Gateway (Resilience)**
- 🔄 Automatic fallback across providers (OpenAI → Groq) via LiteLLM
- Primary model: `gpt-4o-mini`. If it fails (rate limit, quota, outage), automatically falls back to `groq/llama-3.3-70b-versatile`, then `groq/openai/gpt-oss-20b`
- Verified fallback triggers correctly under a real provider failure (primary out of tokens/quota)
- No manual intervention needed when a provider is unavailable

## Tech Stack
- [LangChain](https://python.langchain.com/) (`create_agent`, middleware system)
- [LiteLLM](https://docs.litellm.ai/) + `langchain-litellm` (unified multi-provider API + fallback routing)
- OpenAI (`gpt-4o-mini`) and Groq (`llama-3.3-70b-versatile`, `openai/gpt-oss-20b`) as providers
- `InMemorySaver` for conversation checkpointing

## How It Works
1. User message enters the agent
2. `HealthcareSafetyFilter` checks for off-topic/harmful content — blocks and redirects if flagged
3. `PIIMiddleware` redacts emails and masks credit card numbers from the input
4. The model (routed through LiteLLM's fallback chain) processes the request and can call tools: `search_symptoms`, `get_medication_info`, or `book_appointment`
5. `book_appointment` calls require human approval before executing
6. `MedicalOutputValidator` ensures the final response includes a medical disclaimer

## Example
**Input:** "What are symptoms of Type 2 Diabetes?"
**Output:** A structured symptom overview with a consult-a-doctor disclaimer — automatically routed to a fallback model when the primary provider ran out of quota.

## Setup

1. Clone the repo and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file in the project root with your API keys:
   ```
   OPENAI_API_KEY=sk-...
   GROQ_API_KEY=gsk_...
   ```

3. Run the notebook `HealthcareChatbotGuardrails.ipynb` cell by cell.

## Notes
This is a learning/portfolio project demonstrating agentic AI safety patterns and provider resilience — not a substitute for real medical advice or a production-certified healthcare system.
