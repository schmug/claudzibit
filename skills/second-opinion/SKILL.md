---
name: second-opinion
description: Get multiple AI perspectives (Gemini + Codex) on a question. Use for architectural decisions, security reviews, or when you want validation from other AIs.
---

# Second Opinion — Multi-AI Consultation

Query both Gemini and Codex with the same question to compare perspectives. Pass your question as $ARGUMENTS, optionally followed by file paths for context.

## Usage

```
/second-opinion What's the best error handling strategy for this API?
/second-opinion Is this auth flow secure? server/auth.ts
/second-opinion Should we use WebSockets or SSE here? server/realtime.ts client/src/hooks/useStream.ts
```

## Workflow

### Step 1: Verify CLI Availability

Check which CLIs are available by running `command -v gemini` and `command -v codex`. At least one must be installed. If neither is found, tell the user to install them and stop. If only one is found, proceed with that one and note which CLI is missing.

### Step 2: Model Selection

For each available CLI, check its configured model:
- Read `~/.gemini/settings.json` for the Gemini model
- Read `~/.codex/config.toml` for the Codex model

If either is missing, ask the user which frontier model to use for that CLI via AskUserQuestion. Reuse prior session choices if available.

### Step 3: Context Gathering

Parse $ARGUMENTS — the question is the text, any paths at the end are context files. If file paths are provided, read them and prepare a context block (limit to ~200 lines per file, extract only the relevant sections for longer files).

Format the prompt:
```
Question: [the question]

Context:
--- [filename] ---
[file contents]
---
```

### Step 4: Query AIs in Parallel

**IMPORTANT: Run both queries as parallel Bash tool calls in a single message** to minimize wall-clock time. Do NOT run them sequentially.

Query Gemini:
```bash
echo "FORMATTED_PROMPT" | timeout 120 gemini -m GEMINI_MODEL 2>/dev/null
```

Query Codex:
```bash
TMPFILE=$(mktemp /tmp/codex-second-opinion-XXXXXX.txt) && timeout 120 codex exec -m CODEX_MODEL "FORMATTED_PROMPT" -o "$TMPFILE" 2>/dev/null; cat "$TMPFILE" 2>/dev/null; rm -f "$TMPFILE"
```

If only one CLI is available, just run that one.

### Step 5: Present Comparative Results

Format the response with clear sections:

```
## Gemini's Take (model: X)
[response summary]

## Codex's Take (model: Y)
[response summary]

## My Synthesis
[where they agree, where they differ, and your own recommendation]
```

If only one CLI was available, present that response and note the missing perspective.

## Rules

- **Run queries in parallel** — use parallel Bash tool calls, not sequential
- Query both AIs even if one fails — present whatever you get
- If a CLI errors out or times out, note it and continue with the other
- Always use `timeout 120` to prevent indefinite hangs
- Always use `mktemp` for Codex temp files — never use a fixed path
- Keep context focused — don't include entire large files, extract the relevant sections
- Always add your own synthesis — don't just relay responses
- Do NOT use auto-approval flags on either CLI
- Clean up any temp files
