# Graphs and Workflows

Graphs and workflows give you deterministic control over multi-agent execution. Unlike agents-as-tools (where the orchestrator decides flow dynamically), these patterns let you define the exact execution order, dependencies, and parallel paths upfront.

## Files

- **basic_graph.py** - A research pipeline using the Graph API: research → analysis + summarization (parallel fan-out) → report writing.
- **workflow.py** - Two approaches to structured workflows: manual sequential pipeline and the built-in `workflow` tool.

## Running

```bash
python basic_graph.py
python workflow.py
```

## Key Concepts

- **Nodes**: Each node is an agent (or any callable). Nodes execute when all their incoming edges are satisfied.
- **Edges**: Define dependencies between nodes. An edge from A to B means B waits for A to complete before starting.
- **Parallel fan-out**: Nodes without dependencies on each other run concurrently.
- **Workflow tool**: The built-in `workflow` tool handles dependency resolution, parallel execution, pause/resume, and state management.

| Pattern | Flow Control | Best For |
|---------|-------------|----------|
| Agents as Tools | Orchestrator decides | Separable domains, synthesis |
| Graphs | Defined by edges | Known pipelines, parallelism |
| Swarms | Agents decide | Unknown sequences, exploration |
