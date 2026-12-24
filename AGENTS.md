# AGENTS.md — RinKaname/tomoewatanabe-gemma4-agentic

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Architecture & Project Notes

- The AI agent features an episodic memory system using an add_journal_entry tool to log emotional and narrative summaries, which are saved to journal.json and directly ingested into ChromaDB.
- The application runs on Kaggle, which has ephemeral storage; local data like the ChromaDB memory database, local calendar JSON, and journal JSON must be exported/downloaded via the Gradio UI to persist across sessions.
- The AI agent includes a calculate_portfolio_fragility tool to evaluate nonlinear systemic risk based on an O(L) and O(L^2) portfolio fragility model for leveraged assets.
- The short-term memory (chat history) is explicitly limited to the last 5 turns (10 messages) to prevent context window overflow, relying on the ChromaDB RAG system for long-term memory.
- The project uses the yfinance library to fetch financial data, including stock information, option pricing, and fundamental financial statements (Income Statement, Balance Sheet, Cash Flow).
- The AI agent includes a local built-in calendar tool set (get_current_datetime, add_calendar_event, get_calendar_events) for event management.
- The Gradio interface utilizes a gr.Blocks layout containing a 'Chat' tab and a 'Data & Memory Management' tab for data backups and exports.
- The project uses chromadb and sentence-transformers to implement long-term conversational memory (RAG) by embedding and storing chat history.
- The AI agent uses the google/gemma-4-e2b-it model.
- Tool outputs are truncated to a maximum of 8,000 characters to maintain context efficiency.
- The primary notebook file containing the AI agent tools and interface is tomoe_watanabe_gemma4.ipynb.
- The repository contains a Jupyter Notebook featuring a Gradio chat interface.
