Most open source agent tools sit at one of two extremes. The small ones hardcode the API into the loop. The message format, the tool schema, and the provider client are baked into the core, so a different API, or a different way of storing a turn, means editing the system itself. The large ones hide that same loop under layers of abstraction. The code is hard to read, and customizing one piece means learning the whole stack.

Pangolin stays in the middle, and it is still in beta (`0.1.0b1`). The runtime is small and fixed. Each replaceable piece speaks a Protocol, and the edges between pieces are shared data types. Memory, skills, tools, guardrails, or the API client can be swapped without rewriting the rest, and without a framework you have to reverse engineer first. There is even a `Smoke Test Client` that you can use to test non-API components you develop without using up your tokens on failed turns.

`PangolinRuntime` runs the turn. `PangolinComposer` turns provider streams into messages. It is not recommended to change these but you can if you want.

## Start here

| If you want to... | Read |
|---|---|
| Wire an app with the factories and built-ins | [[1. Pangolin Use]] |
| See who calls whom, and which type crosses each edge | [[2. Pangolin Architecture]] |
| Write your own memory | [[Pangolin Memory]] |
| Write your own skills | [[Pangolin Skills Managers]] |
| Write your own toolbox, or a session-aware tool | [[Pangolin Toolboxes]] |
| Write your own guardrail | [[Pangolin Guardrails]] |
| Connect a new LLM API | [[Pangolin API Provider Client]] |

Use the library first. Open a component page only when you are implementing that protocol. Those pages are not the app tutorial.

## What you get without writing a component

Pass a factory a URL, model, and key. Memory defaults to an in-memory session. Skills, tools, and guardrails stay off until you pass them in. Provider SDKs are optional extras. The library was intentionally kept light on required dependencies and does not install openai, anthropic, or google-genai for you.

```python
from pangolin.api_providers.open_ai_provider import openai_agent_runtime
from pangolin import cli

session = openai_agent_runtime(
    url="https://api.openai.com/v1",
    model="gpt-4o-mini",
    key="your-key-here",
)
cli(session)
```

Tools, skills, SQLite memory, and a no-network smoke test are on [[1. Pangolin Use]]. Longer samples are in the repo `examples/` folder.

## Install

Python >= 3.14. Not on PyPI yet.

```
git clone https://github.com/NerdCult/pangolin.git
cd pangolin
python -m pip install -e .
```

Install the provider package you actually call. Current extras are in the repo README.

## Status

Early preview. The shape should hold: protocols, shared types, one runtime, one composer. Protocols may still grow async variants and extra event hooks. Things will break. Feedback welcome.

## License

[PolyForm Noncommercial 1.0.0](https://github.com/NerdCult/pangolin/blob/main/LICENSE). Personal, educational, research, and other non-commercial use is covered. Commercial use needs written approval from Gene B. Denney. Contact and the full terms are in the [README](https://github.com/NerdCult/pangolin#readme).