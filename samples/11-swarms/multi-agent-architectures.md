# Multi-Agent Architectures

Strands provides three composable multi-agent patterns. Each solves a different coordination problem, and they can nest inside each other.

| Pattern | Structure | Use When |
| --- | --- | --- |
| **Agents as Tools** | Hub-and-spoke. Orchestrator calls specialists | Clear manager-specialist relationship, isolated context |
| **Graph** | DAG with explicit edges | You can draw the workflow on a whiteboard |
| **Swarm** | Autonomous handoffs, no predefined structure | The team needs to figure it out together |

## Agents as Tools

Wrap one agent as a tool for another. Each specialist gets its own isolated context window.

```python
from strands import Agent
from strands_tools import http_request

researcher = Agent(
    name="researcher",
    system_prompt="You are a research specialist.",
    tools=[http_request],
)

writer = Agent(
    name="writer",
    system_prompt="You are a technical writer. Use the researcher to gather facts.",
    tools=[researcher],  # Pass agent directly as a tool
)

writer("Research the FastAPI GitHub repo and write a 3-sentence summary.")
```

## Graph

Explicit control over execution order. Each node is a full agent; edges express dependencies.

```python
from strands import Agent
from strands.multiagent import GraphBuilder

builder = GraphBuilder()
builder.add_node(researcher, "research")
builder.add_node(analyst, "analysis")
builder.add_node(summarizer, "summarize")
builder.add_node(report_writer, "report")

builder.add_edge("research", "analysis")
builder.add_edge("research", "summarize")   # analyst + summarizer run in parallel
builder.add_edge("analysis", "report")
builder.add_edge("summarize", "report")      # report waits for both

graph = builder.build()
result = graph("Research the impact of AI on healthcare")
```

## Agent Swarms

Agents hand off to each other autonomously. The execution path emerges from what each agent discovers.

```python
from strands import Agent
from strands.multiagent import Swarm

debugging_swarm = Swarm(
    [triage, log_analyst, metrics_analyst, deployment_reviewer],
    entry_point=triage,
    max_handoffs=10,
    max_iterations=10,
    execution_timeout=300.0,
)

result = debugging_swarm("Payment service returning 500 errors.")
```

**Safety controls** — always configure these:

| Setting | Purpose |
| --- | --- |
| `max_handoffs` | Total handoff cap |
| `max_iterations` | Total agent execution cap |
| `execution_timeout` | Wall-clock time limit |
| `node_timeout` | Time limit per agent turn |
| `repetitive_handoff_detection_window` | Detect ping-pong loops |

## Composing Patterns

These patterns nest: a swarm can be a node in a graph, a graph can contain agents-as-tools, an agent-as-tool can internally run a graph. Start simple and compose up.
