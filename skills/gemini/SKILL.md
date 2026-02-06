---
name: gemini
description: Quick consultation with Google Gemini AI. Use when you want another AI's perspective on code, architecture, or any technical question.
---

# Gemini AI Consultation

Query Google Gemini for a second opinion. Pass your question as $ARGUMENTS.

## Usage

```
/gemini What's the best way to handle optimistic updates in React Query?
/gemini Review this authentication flow for security issues
/gemini Compare the tradeoffs of these two approaches src/db/query.ts
```

## Workflow

### Step 1: Verify CLI Availability

Run `command -v gemini` to check that the Gemini CLI is installed. If it is not found, tell the user to install it (`npm install -g @anthropic-ai/gemini-cli`) and stop.

### Step 2: Model Selection

Check which model is configured. Read `~/.gemini/settings.json` to find the current model setting. If the file doesn't exist or no model is configured, ask the user which Gemini model to use via AskUserQuestion (provide the latest frontier options you're aware of, plus an "Other" escape hatch). Pass the chosen model with `-m MODEL_NAME`.

If the user has used this skill before in the same session and already selected a model, reuse that choice without asking again.

### Step 3: Context Gathering

If $ARGUMENTS references specific files or code paths, read those files first. Prepare a combined prompt that includes:
1. The user's question (extracted from $ARGUMENTS)
2. Relevant file contents as labeled code blocks

Keep context focused — include only the relevant sections of large files, not entire files unless they are short.

### Step 4: Run Query

For short prompts (no file context):
```bash
timeout 120 gemini -m MODEL_NAME "THE USER'S QUESTION" 2>/dev/null
```

For prompts with file context, pipe via stdin to avoid shell escaping issues:
```bash
echo "QUESTION_AND_CONTEXT" | timeout 120 gemini -m MODEL_NAME 2>/dev/null
```

The `timeout 120` wrapper prevents hanging if the CLI stalls. If the command times out, inform the user.

### Step 5: Present Results

Present Gemini's response to the user. Add your own perspective — note where you agree, disagree, or have additional context.

## Rules

- Always suppress stderr (`2>/dev/null`) to avoid loading/progress noise
- Always use `timeout 120` to prevent indefinite hangs
- Keep prompts focused — don't dump entire files unless necessary
- If Gemini returns an error or empty response, inform the user and suggest they check `gemini` CLI auth (`gemini` with no args to re-authenticate)
- Do NOT use `--yolo` or auto-approval flags — this is read-only consultation
