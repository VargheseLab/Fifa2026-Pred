# Fifa2026-Pred

## Main files and start

- `Main-Analysis.ipynb` — entry point; contains the match metadata and the LLM prompts of every agent.
- `predictions_ledger.jsonl` — the central prediction ledger with full commit history (including
  bookmaker data) for every match forecast in this prospective live study, recorded before the
  official kick-off. Unchanged; no forecasts were re-generated at any point.
- `evaluation_ledger-v2-correction.ipynb` — current analysis (n = 47 after the integrity audit),
  including the inferential testing and the overround sensitivity analysis.
- `evaluation_ledger.ipynb` — **DEPRECATED.** Retained unchanged as the record of the analysis
  reported in the submitted manuscript. Superseded by the v2 notebook above.

The DAG-based implementantion uses 4 Agents to predict a football game, using Google GenAI package to access Gemini 3.1. Pro.
All LLM calls are executed via the method ask_agent_with_search(prompt) in in subfolder DIC_LLM.
You have to use and load your own API key from your OS environment or use another wrapper than the DIC_LLM/ask_agent_with_search method. In this code the key is loaded via api_key = os.environ.get("GEMINI_API_KEY") in DIC_LLM agent_module.py