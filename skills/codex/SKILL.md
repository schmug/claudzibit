---
name: codex
description: Quick consultation with OpenAI Codex CLI. Use when you want another AI's perspective on code, architecture, or any technical question.
---

# Codex AI Consultation

Query OpenAI Codex for a second opinion. Pass your question as $ARGUMENTS.

## Usage

```
/codex What's the most efficient way to batch database inserts with Drizzle?
/codex Suggest alternative approaches for this caching strategy
/codex Review this module for potential memory leaks src/workers/pool.ts
```

## Workflow

### Step 1: Verify CLI Availability

Run `command -v codex` to check that the Codex CLI is installed. If it is not found, tell the user to install it (`npm install -g @openai/codex`) and stop.

### Step 2: Model Selection

Check which model is configured. Read `~/.codex/config.toml` to find the current `model` setting. If the file doesn't exist or no model is configured, ask the user which OpenAI model to use via AskUserQuestion (provide the latest frontier options you're aware of, plus an "Other" escape hatch). Pass the chosen model with `-m MODEL_NAME`.

If the user has used this skill before in the same session and already selected a model, reuse that choice without asking again.

### Step 3: Context Gathering

If $ARGUMENTS references specific files or code paths, read those files first. Prepare a combined prompt that includes:
1. The user's question (extracted from $ARGUMENTS)
2. Relevant file contents as labeled code blocks

Keep context focused — include only the relevant sections of large files, not entire files unless they are short.

### Step 4: Run Query

Use `mktemp` to create a unique temporary file, avoiding collisions with concurrent invocations:

```bash
TMPFILE=$(mktemp /tmp/codex-result-XXXXXX.txt) && timeout 120 codex exec -m MODEL_NAME "THE FULL PROMPT WITH CONTEXT" -o "$TMPFILE" 2>/dev/null; cat "$TMPFILE" 2>/dev/null; rm -f "$TMPFILE"
```

The `timeout 120` wrapper prevents hanging if the CLI stalls. If the command times out, inform the user.

### Step 5: Present Results

Present Codex's response to the user. Add your own perspective — note where you agree, disagree, or have additional context.

## Rules

- Always suppress stderr to avoid UI noise
- Always use `timeout 120` to prevent indefinite hangs
- Always use `mktemp` for temp files — never use a fixed path like `/tmp/codex-result.txt`
- For file context, include relevant snippets directly in the prompt string
- Keep prompts focused — don't dump entire files unless necessary
- If Codex returns an error or empty response, inform the user and suggest they check `codex` CLI auth
- Do NOT use `--dangerously-bypass-approvals-and-sandbox` — this is read-only consultation
- Clean up temp files after reading (the `rm -f` in the command handles this)
