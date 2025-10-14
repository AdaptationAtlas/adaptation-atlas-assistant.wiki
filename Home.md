Welcome to the adaptation-atlas-assistant wiki!

## Architecture

The current proposed high-level system architecture looks like this:

```mermaid
graph TD
  frontend[React frontend] --> fastapi[FastAPI application] --> agent[LangGraph agent]
  streamlit["Streamlit app (debug)"] --> fastapi
```

The tool structure of the agent is still under development.