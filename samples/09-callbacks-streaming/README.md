# Callbacks and Streaming

By default, Strands streams model output token-by-token to the console. Callback handlers let you customize this behavior - suppress tool output, format text differently, or route events to a logging system. For programmatic consumption, async iterators give you structured access to every event the agent produces. For serving agents over HTTP, you can stream responses using Server-Sent Events.

## Files

- **callbacks_streaming.py** - Custom callback handlers that control what gets printed during agent execution.
- **async_streaming.py** - Async iterator pattern for consuming agent events programmatically.
- **fastapi_streaming.py** - Streams agent responses over HTTP using FastAPI and Server-Sent Events.

## Running

```bash
python callbacks_streaming.py
python async_streaming.py

# For the FastAPI example:
pip install fastapi uvicorn
uvicorn fastapi_streaming:app --reload
```

Then test:

```bash
curl -X POST http://localhost:8000/stream \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is 1024 * 768?"}'
```
