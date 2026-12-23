# Real LLM Setup (User Must Complete)

> Status: **REAL_LLM_STATUS = BLOCKED_NO_API_KEY** (2026-10-05 check: GEMINI_API_KEY / GOOGLE_API_KEY / OPENAI_API_KEY / ANTHROPIC_API_KEY absent from process / User / Machine environments and `.env`; checked presence only, not values).
> As instructed, the agent **will not** create accounts, purchase credits, create paid resources, sign into accounts, or create keys. Team members must perform the following steps themselves.
> Company policy: API keys are internal credentials and must not be pasted into conversations, source code, logs, or commits.

## 1. Obtain Google Token Credit (Per Official Document `玉山挑戰賽_Google Token Credit領取方式_v1.pdf`)
1. Complete the Google Cloud Skills Boost courses specified in the document.
2. During **9/20–10/19**, send a course completion screenshot to `intelligent-finance@esunbank.com`, using the required subject line `課程完成證明截圖-Team_XXXXX` (original wording retained).
3. Obtain the serial from the competition page.
4. After creating a Billing Account in Google Cloud Console, redeem at `console.cloud.google.com/billing/redeem`.
   **Activate by 11/30; expires 12/31**. Credit applies only to LLMs on Google Cloud.
5. Create a Gemini API key (or configure Vertex AI) in that account yourself. Refer to Google Cloud billing for charges and limits.

## 2. Store the Key (Only in `.env` or Environment Variables)

Create `.env` in the project root (already in `.gitignore`) with one line:

```
GEMINI_API_KEY=<your key>
```

(`GOOGLE_API_KEY` is also supported.) The program reads only `.env` / environment variables; logs automatically redact key values.

## 3. Configure the Model and Price (Do Not Let the Program Guess)

Edit `config/llm_narrative_v1.yaml`:
```yaml
provider: google
model: <exact model ID, such as the stable version named in Google documentation>
price_usd_per_1m_tokens:   # Use Google's official pricing; if unset, cost report shows PRICE_NOT_CONFIGURED
  input: <number>
  output: <number>
```

## 4. Run 10–20 Days of Narrative Replay Review (Narrative Only; No Effect on Orders)

```
.venv\Scripts\python.exe agent\ops\llm_review.py --llm-config config\llm_narrative_v1.yaml --days 15
```

Outputs:
- `reports/round05_llm_narrative_review.csv`: daily provider, model, prompt_version, calls, tokens, latency, schema / grounding / numeric / source / reviewer, fallback, Template vs LLM order equivalence, and deterministic checks A–I.
- `reports/round05_llm_cost.csv`: daily actual token counts (provider usage) × configured price, and 24-day estimate.
- `reports/human_review/YYYY-MM-DD_review.md`: side-by-side Template vs LLM, facts, sources, check results, and human checkboxes.

Any day with portfolio / orders / cash differing from Template → nonzero exit (INVARIANCE FAILURE); **do not enable**.

## 5. Enablement Criteria (All Must Hold Before Competition LLM Narratives May Be Used)

Schema failure 0% | D-Plan validation 100% | portfolio / order invariance 100% | numeric grounding 100% | hallucinated ticker 0 | hallucinated source 0 | acceptable fallback rate, p95 latency, daily tokens and cost | **human review confirms narrative quality is clearly superior to Template**. Otherwise, retain Template narratives for competition.

Enable after passing: `scripts\competition_dry_run.ps1 -Mode competition -TeamId TEAM_XXX -LlmConfig config\llm_narrative_v1.yaml`.
Within 15 minutes of the deadline, the system automatically disables the LLM; any LLM failure falls back to Template (D-Plan must still PASS).
