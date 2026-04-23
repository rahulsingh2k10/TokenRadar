# TokenRadar
TokenRadar is a local dashboard for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) token usage, costs, and session history. It reads the JSONL transcripts Claude Code writes to `~/.claude/projects/`, stores them in a local SQLite cache, and serves a web UI with charts, budget tracking, AI-powered insights, and anomaly detection.
