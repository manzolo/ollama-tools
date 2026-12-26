# ollama-tools

Three Bash launchers that point a coding agent's CLI at another backend. They were part of
[BashCollection](https://github.com/manzolo/BashCollection) and were moved here in December 2026.
**This repository is archived: the scripts are kept as they were, and are not maintained.**

| Script | What it does |
|---|---|
| `ollama-claude.sh` | runs the Claude CLI against an Ollama server (local or remote) |
| `ollama-codex.sh` | runs the Codex CLI against an Ollama server |
| `openrouter-claude.sh` | runs the Claude CLI through OpenRouter |

Each one keeps its settings in `~/.config/manzolo/<name>/`, picks the model from the live catalogue
(with `fzf` when it is there) and has `--help` and `--version`.

```bash
bash ollama-claude.sh --help
bash tests/backend-tests.sh    # needs docker, curl and jq: a mock Ollama answers on port 11434
```

The API key of OpenRouter is read from `OPENROUTER_API_KEY` or asked once and saved in the
configuration of the user; none is in this repository.

## License

MIT, see [LICENSE](LICENSE). No warranty.
