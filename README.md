# TRIZ Skills – MCP Server

TRIZ methodology skills for Claude, ChatGPT and any other AI tool that supports MCP, served by an n8n MCP server.

> **The skills are maintained in [truinorva/triz-skills](https://github.com/truinorva/triz-skills).**
> That repository is a plugin marketplace for Claude and ChatGPT and the single source for the skill content. The MCP server below loads each skill from there at call time, so every change merged into its `main` branch reaches MCP users immediately.
>
> Please send changes to a skill to [truinorva/triz-skills](https://github.com/truinorva/triz-skills) as a pull request, not to this repository.

## Which way to use the skills

| You use … | Recommended |
|---|---|
| Claude Code, Claude Desktop, claude.ai or ChatGPT with plugin support | Install the plugins from the marketplace [truinorva/triz-skills](https://github.com/truinorva/triz-skills): the skills run locally and load only what they need. |
| Any other AI tool with MCP support, or a client where you cannot install plugins | Connect the MCP server below. |

In Claude Code, installing from the marketplace takes two commands:

```
/plugin marketplace add truinorva/triz-skills
/plugin install technical-triz@triz-skills
```

(`business-triz@triz-skills` adds the Business-TRIZ skills.)

## What is still maintained in this repository

Two skills are MCP-specific and are still loaded from this repository, because only these versions use what the server does on top of the plain skill:

| Folder | What the MCP server adds |
|---|---|
| `contradiction-solver` | Looks up the Altshuller Matrix and Matrix 2003 on the server and ranks the inventive principles (second call with `improving_indices` / `worsening_indices`). |
| `function-oriented-search` | Loads the current query vocabulary of the TRIZ Effects Database live from triz-consulting.de. |

All other skill folders in this repository are **no longer maintained**. They are kept only so that old links keep working; the current versions are in [truinorva/triz-skills](https://github.com/truinorva/triz-skills).

## Available tools

The MCP server offers 27 tools, one per skill (`triz_function_analysis`, `triz_system_operator`, `triz_76_standard_solutions`, …). For the list of skills and what each one does, see the [skill overview in truinorva/triz-skills](https://github.com/truinorva/triz-skills#readme).

## MCP Server Setup

These skills are served via an n8n MCP Server at:

```
https://n8n.triz-consulting.de/mcp/triz-skills
```

### Claude Code (Terminal)

Run once in your terminal:

```bash
claude mcp add triz-skills --transport http https://n8n.triz-consulting.de/mcp/triz-skills \
  --header "Authorization: Bearer ba160317c033f6d76f2f4bc4645760f0ccae214671c3fa21e530d5b5b4276cd4" \
  --scope user
```

Verify the connection:

```bash
claude mcp list
```

`triz-skills` should appear with `✓ Connected`.

### Claude Code (Web)

Open [claude.ai/code](https://claude.ai/code), then:

1. Click **Customize** (below the chat input)
2. Select the **Connectors** tab
3. Click **+** (top right) to add a new connector
4. Fill in:
   - **Name:** `TRIZ Skills`
   - **Remote MCP Server URL:** `https://n8n.triz-consulting.de/mcp/triz-skills-web`
   - **Authentication:** **No authentication** (claude.ai marks it as *Detected*)
5. Click **Add**

The skills appear immediately — no restart required.

> **Do not choose "Sign in now" or "Sign in when needed".** The endpoint needs no login. With an OAuth option selected, claude.ai tries to sign in against n8n's own OAuth server, which rejects it with `{"error":"invalid_target","error_description":"Resource is not available for authorization"}`. If an existing connector shows this error, delete it and add it again with **No authentication**.

### Claude Desktop

Open `~/Library/Application Support/Claude/claude_desktop_config.json` (Mac) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows) and add the following to the `mcpServers` block:

```json
"triz-skills": {
  "command": "npx",
  "args": [
    "-y",
    "mcp-remote",
    "https://n8n.triz-consulting.de/mcp/triz-skills",
    "--header",
    "Authorization: Bearer ba160317c033f6d76f2f4bc4645760f0ccae214671c3fa21e530d5b5b4276cd4"
  ]
}
```

Then restart Claude Desktop. The skills appear under the 🔨 tools icon in the chat.

### ChatGPT Desktop

Open **Plugins** (Plugins, Skills und MCPs verwalten), then:

1. Select the **MCPs** tab and click **Add**
2. Fill in:
   - **URL:** `https://n8n.triz-consulting.de/mcp/triz-skills`
   - **Bearer token environment variable:** leave **empty**
   - **Headers** → **+ Add header**:
     - Key: `Authorization`
     - Value: `Bearer ba160317c033f6d76f2f4bc4645760f0ccae214671c3fa21e530d5b5b4276cd4`
3. Click **Save** and start a new chat

Ask ChatGPT which `triz_*` tools it sees. All should be listed.

> **Do not paste the token into "Bearer token environment variable".** That field expects the *name* of an environment variable, not the token. If it holds the token, ChatGPT reports that the configuration references an unset environment variable and does not start the server.

### Requirements

- Node.js must be installed (`node --version` to check) → https://nodejs.org
- Claude Code ≥ 1.0 or Claude Desktop (current version)
- ChatGPT: no Node.js needed

### Usage

Just ask naturally — Claude selects the right skill automatically:

> *"I want to do a function analysis of my electric toothbrush."*

> *"Let's analyze the smartphone using the System Operator."*

> *"Help me find the root cause of this manufacturing defect."*

## License

Copyright (c) 2026 Robert Adunka. Based on original TRIZ methodology prompts by Jens Träger.
Licensed under the MIT License — see [LICENSE](LICENSE) in the repository root.
The skills served from [truinorva/triz-skills](https://github.com/truinorva/triz-skills) carry the license notice of that repository.
