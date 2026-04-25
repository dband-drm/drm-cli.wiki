[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# drm-cli architecture

In this page, we'll describe the `drm-cli` database structure & the product's folder architecture.

## Content
- [drm-cli ERDs](#drm-cli-erds)
- [drm-cli folder architecture](#drm-cli-folder-architecture)
- [AI layer](#ai-layer-drm-cli-v12)
- [Next steps](#next-steps)

## drm-cli ERDs
To get more details on drm-cli tables structure, see [drm-cli tables structure](https://github.com/dband-drm/drm-cli/wiki/tables)

### Release ERD
![Release ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Release%20ERD.PNG)

### Deployment ERD
![Deployment ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Deployment%20ERD.PNG)

## drm-cli folder architecture
<img src="https://github.com/dband-drm/drm-cli/blob/main/Images/drm-cli%20folder%20architecture.png" width="200" height="662" />

### (folder) bin
This folder is created when the drm_deploy.py or drm_crypto.py are executed and contains runtime generated files.
Among others, it contains:
* Current deployment configuration
* Generated upgrade scripts

### (Python file) drm_deploy.py
This is the main drm-cli deployment utility script.

### (JSON file) drm_deploy.config
This is the drm_deploy.py configuration file.

### (Python file) drm_crypto.py
This is the drm-cli cryptographic utility script.

### (Folder) db
This folder contains the drm-cli database.

### (Folder) deployments
This folder is created when the drm_deploy.py is executed and contains deployment history files.

### (Folder) log
This folder is created when the drm_deploy.py or drm_crypto.py are executed and contains deployment history files.

### (Folder) modules
This folder contains Python modules used by the drm-cli utilities.

## AI layer *[drm-cli v1.2]*

Starting from v1.2.0, `drm-cli` ships an AI integration layer under the `ai/` folder.

### MCP Server (`ai/mcp/mcp-server.js`)
Exposes 8 DRM tools to Claude via the Model Context Protocol (MCP) stdio transport.\
Auto-discovered by Claude Code via `.mcp.json` in the repo root.

Tools exposed: `drm_status`, `drm_list_releases`, `drm_list_connections`, `drm_dryrun`, `drm_deploy`, `drm_align`, `drm_install`, `drm_crypto_encrypt`

### AI Agent (`ai/agent/agent.js`)
A natural language interface to DRM operations. Requires an `ANTHROPIC_API_KEY`.\
Translates plain English instructions into DRM tool calls using an agentic loop (max 10 turns).

Example:
```bash
ANTHROPIC_API_KEY=sk-ant-... node ai/agent/agent.js "list all releases"
ANTHROPIC_API_KEY=sk-ant-... node ai/agent/agent.js "run dryrun for connection dev release 11"
```

### Claude Code Skills (`.claude/commands/`)
Slash commands available inside any Claude Code session in this repo:

| Skill | What it does |
|---|---|
| `/drm-status` | Installation health + last 5 deployments |
| `/drm-release [id]` | List releases or detail one |
| `/drm-plan <conn> <rel>` | Dryrun + structured deployment plan |
| `/drm-deploy <conn> <rel>` | Guided: dryrun → confirm → deploy |

### Shared core (`ai/lib/drm-helpers.js`)
Both the MCP server and agent share this module.\
Handles config loading, SQLite/JSON DB queries, CLI execution, and encryption key forwarding.

## Next steps
- [drm-cli tables structure](https://github.com/dband-drm/drm-cli/wiki/tables)
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
