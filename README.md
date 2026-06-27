# opencode-token-reduce

A drop-in [OpenCode](https://opencode.ai) configuration template that reduces AI token usage by pairing **Serena** (efficient code analysis and editing) with **Context7** (live documentation lookup) under strict efficiency rules.

Clone it, open it with OpenCode, and every session starts with a pre-configured token-reducing environment.

## Quick Start

```bash
opencode
```

The `enforce` agent loads automatically, runs the mandatory workflow (dependency check, Serena setup, Context7 setup, git remote setup, README priming, compliance validation), and enforces all token-reduction rules for the rest of the session.

