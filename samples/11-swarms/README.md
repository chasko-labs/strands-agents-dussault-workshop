# Swarms

Swarms let agents hand off to each other autonomously - there's no predefined execution order. Each agent decides who to pass control to next based on what it discovers. When one agent hands off to another, it's a full transfer of control, not a function call that waits for a return.

## Files

- **debugging_swarm.py** - An incident triage system with four agents: triage, log analyst, metrics analyst, and deployment reviewer.
- **mixed_patterns.py** - Composing patterns: a Swarm as a node inside a Graph, and an Agent as a tool inside a Graph node.

## Running

```bash
python debugging_swarm.py
python mixed_patterns.py
```

## Key Concepts

- **Autonomous handoff**: Agents decide who gets control next based on what they discover.
- **Shared context**: Each agent sees everything prior agents contributed.
- **Full transfer**: Unlike agents-as-tools (request/response), a handoff means the current agent's turn is done.
- **Safety bounds**: `max_handoffs`, `max_iterations`, `execution_timeout`, `node_timeout`
- **Pattern mixing**: Swarms, graphs, and agents-as-tools can compose freely.
