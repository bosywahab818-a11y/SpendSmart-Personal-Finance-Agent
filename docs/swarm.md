# SpendSmart Swarm

This optional implementation uses the four SpendSmart specialists and the
existing finance and knowledge tools. Following the Swarm Agents Lab,
specialists transfer control directly with LangGraph Swarm handoff tools.
The transaction analyst starts each new conversation. A checkpointer keeps
track of which specialist should receive the next message.

From the repository root, install the Swarm requirements in a virtual environment.
Use the same local `.env` and Groq configuration described in the main README.

```sh
python -m pip install -r requirements-swarm.txt
python spendsmart_swarm.py "Check my configured budget for November 2026"
```

Each CLI run starts a new conversation. For follow-ups in Python, build the
app once and reuse the same thread ID. Use a different ID for each conversation.
History lives in memory for the lifetime of the app.

```python
from spendsmart_swarm import build_swarm, run_swarm

app = build_swarm()
print(run_swarm("Check my November 2026 budget", app=app, thread_id="demo"))
print(run_swarm("What about unusual expenses that month?", app=app, thread_id="demo"))
```

The first run may download the existing RAG embedding model. Try the fictional
sample data first. Groq receives prompts and any finance tool results used to
answer them.
