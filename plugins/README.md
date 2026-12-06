**README** · [Arabic](README.ar.md)

# Codex Toolkit

Codex Toolkit is a Codex plugin with 128 skills for programming, design, data analysis, document work, and creative production. It includes configurations for seven MCP servers that run on your computer.

## Install from GitHub

Use a version of the Codex CLI that supports `codex plugin`. Run these commands in order in your terminal.

```sh
codex plugin marketplace add amirdliwati/codex-toolkit
codex plugin add codex-toolkit@toolkit-marketplace
```

Open a new chat and try asking “Use the data-visualization skill to choose a chart for my data.” To verify the installation, run `codex plugin list --marketplace toolkit-marketplace --json` and check that both `installed` and `enabled` are `true`.

## MCP servers

| Servers | Local requirements |
| --- | --- |
| Desktop Commander, Chrome DevTools, Playwright, Three.js DevTools, Affinity | Node.js 22.18 or a later 22.x release, with npm and npx |
| Comfy MCP | uv with the uvx command, plus a ComfyUI environment for tasks that need it |
| Blender MCP | uv, Git, and Blender with the connection enabled as described in the Blender server instructions |

The plugin includes the server launch settings. On first launch, npx and uvx need an internet connection to download packages. Tools that control an application such as Affinity or Blender require the application and its integration to be set up on the same computer.

[Server settings](plugins/codex-toolkit/.mcp.json) · [Skills directory](plugins/codex-toolkit/skills) · [Codex plugin documentation](https://learn.chatgpt.com/docs/plugins)

## Install from a local copy

Open a terminal in the repository directory that contains this file.

```sh
codex plugin marketplace add .
codex plugin add codex-toolkit@toolkit-marketplace
```

### If Windows reports `Filename too long`

Some skill files have long paths. Open PowerShell in a directory with a short path where you have write access. Run these commands to clone the repository and install the plugin.

```powershell
git -c core.longpaths=true clone https://github.com/amirdliwati/codex-toolkit.git ct
Set-Location ct
codex plugin marketplace add .
codex plugin add codex-toolkit@toolkit-marketplace
```

## Plugin contents

The plugin manifest is in `plugins/codex-toolkit/.codex-plugin/plugin.json`, and the marketplace catalog is in `.agents/plugins/marketplace.json`. Each skill has its own directory with instructions and supporting files. Bundled license and notice files are in the directories of the skills they apply to.
