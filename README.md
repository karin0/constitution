# CONSTITUTION

The rules for changing this repository are in [AGENTS.md](AGENTS.md).

## Install

```bash
git clone https://github.com/karin0/constitution ~/.constitution
mkdir -p ~/.claude/rules
ln -s ~/.constitution/CONSTITUTION.md ~/.constitution/WRITING.md ~/.claude/rules/
```

Pi:

```bash
ln -s ~/.constitution/CONSTITUTION.md ~/.pi/agent/AGENTS.md
```

DeepSeek Harness:

```bash
ln -s ~/.constitution/CONSTITUTION.md ~/.dsh/AGENTS.md
```

Antigravity:

```bash
# agy truncates rule files over 24 KB.
(set -C; cat > ~/.gemini/config/GEMINI.md) <<'EOF'
Read and strictly enforce `~/.constitution/CONSTITUTION.md` and `~/.constitution/WRITING.md` in every task.
EOF
```
