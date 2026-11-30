# Upscaler skills

This repository has public skills that let an AI coding agent work with the [Upscaler](https://app.upscaler.app) platform. With them, your agent can search Upscaler documents, author asset definitions, write register entries, draft records and answer compliance questions from the terminal or the IDE.

## Supported agents

Each skill is Markdown instructions with optional scripts. No part of a skill is specific to one agent, so any agent that reads Markdown context can use it. We tested these install paths:

| Agent | Where the agent loads skills from |
| --- | --- |
| [Claude Code](https://claude.ai/code) and [Claude.ai](https://claude.ai) | Plugin marketplace: add `https://github.com/upscaler-io/upscaler-skills`, then install `upscaler-skills` |
| [Cursor](https://cursor.com) | `.cursor/rules/*.mdc`, from the packaged `cursor-rules.zip` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | `GEMINI.md` at the project or user level, from the packaged `gemini-context.zip` |
| [OpenAI Codex CLI](https://github.com/openai/codex) | `AGENTS.md` at the project or user level, or `.agents/skills/` |
| [ChatGPT](https://chatgpt.com) (workspace plans) | Plugin marketplace: a workspace admin imports `https://github.com/upscaler-io/upscaler-skills`. Fallback: upload the packaged zip of each skill |
| Any other agent | Paste the content of `SKILL.md` into the system prompt or rules file of the tool |

The source of each skill is its `SKILL.md`. Every install route below makes that content available to your agent.

## What's in a skill

```
skills/my-skill/
├── SKILL.md              # YAML front matter (name, description) and instructions
├── scripts/              # helper scripts that the skill runs (optional)
└── references/           # long documents that the agent reads when it needs them (optional)
```

The instructions call the public interfaces of Upscaler: the CLI, the REST API and the MCP server. They do not call any agent host. That is why the same skill works in Claude, Cursor, Gemini and Codex.

## Available skills

The library has one hub skill and three spoke skills. `upscaler-ask` is the hub. It answers the questions of a compliance manager. When the user wants an artifact, it routes the request to a spoke skill. Every skill uses the Upscaler MCP server first and the `upscaler` CLI second. If neither is set up, the skill prints install instructions and stops. The shared connection steps are in [`references/upscaler-access.md`](references/upscaler-access.md).

| Skill | Role | Description |
| --- | --- | --- |
| [`upscaler-ask`](skills/upscaler-ask/) | Hub | The entry point for the questions of a compliance manager. It answers questions about controls, evidence, risks, policies and training in short prose with citations. It routes to a spoke skill when the question implies a workflow. |
| [`upscaler-author-asset`](skills/upscaler-author-asset/) | Spoke | It authors valid Upscaler asset definitions, such as policies, procedures, registers, records and training courses, with the correct content types, block types and form-field grammar. It also updates an existing document by reading it, changing it and writing it back. |
| [`upscaler-write-entry`](skills/upscaler-write-entry/) | Spoke | It creates or updates an entry (`i_*`) in an existing register (`rg_*`). It resolves the fields, generates sample values, and uploads files to top-level fields and to nested form-table fields. It proposes each write and waits for your confirmation. |
| [`upscaler-run-record`](skills/upscaler-run-record/) | Spoke | It creates a record (`r_*`) from a record definition (`rd_*`) and drafts its tasks in workflow order. It fills the form of each task with values from the parent asset and the assets it references, saves each task as a draft, and verifies the draft. The agent saves drafts only. A human reviews and completes each task in the app. It uses the same form-filling steps as `upscaler-write-entry`. |

`upscaler-ask` handles questions and the three spokes above. Some requests need a workflow that this library does not cover, for example an evidence pack, a gap review of a design document, the configuration of an installed framework, a management review or a status report. For such a request, `upscaler-ask` answers the parts that are plain lookups and says that the rest is out of scope. It does not build part of the artifact.

To propose a new skill, read [CONTRIBUTING.md](CONTRIBUTING.md).

## Installation

Use the route for your agent. The marketplace routes and the `npx skills` route install all skills in one step and keep them up to date.

### Claude Code plugin (recommended)

All skills are in one Claude Code plugin, `upscaler-skills`, in the `upscaler` marketplace. Run these commands in Claude Code:

```
/plugin marketplace add upscaler-io/upscaler-skills
/plugin install upscaler-skills@upscaler
```

After the install, you can run a skill by its namespaced name, for example `/upscaler-skills:upscaler-author-asset`. Claude Code also starts a skill when its description matches your prompt. Each commit on `main` is a new version. To pin a version, append `@v1.2.1` or another git ref to the marketplace add command.

The plugin also includes the Upscaler MCP server ([`.mcp.json`](.mcp.json), endpoint `https://ai.upscaler.app/mcp`). So the install also sets up the connection to the platform. The first time a skill calls an `upscaler_*` tool, Claude Code opens the OAuth sign-in in your browser. You then pick the organization to authorize. You do not need a separate `claude mcp add`.

### Claude app (claude.ai and Claude Desktop)

You can install the same plugin in the app. You do not need a terminal.

1. Open the **Customize** menu and go to the **Plugins** tab.
2. In the **Personal plugins** section, click the **+** button, then **Add marketplace**.
3. Choose the **GitHub repository** option and enter `https://github.com/upscaler-io/upscaler-skills`. The short form `upscaler-io/upscaler-skills` also works.
4. The `upscaler-skills` plugin shows in the catalog of that marketplace. Install it from there.

Here too, the plugin includes the Upscaler MCP server. The first time a skill calls the platform, the OAuth sign-in opens and you pick the organization to authorize.

### OpenAI Codex CLI plugin (recommended)

The repository also has a [Codex plugin manifest](.codex-plugin/plugin.json). Codex reads `.codex-plugin/plugin.json` at the repository root and bundles every skill under `skills/`. Run these commands in Codex CLI:

```bash
codex plugin marketplace add upscaler-io/upscaler-skills
codex plugin install upscaler-skills
```

To pin a tag or a commit, add `--ref <git-ref>` to the marketplace add command. After the install, restart Codex so that it loads the new skills.

### Any agent with `npx skills` (Vercel skills.sh)

The [`skills` CLI](https://github.com/vercel-labs/skills) from Vercel installs the same skills into more than 18 agents, for example Claude Code, Cursor, Codex, Gemini CLI, Cline and OpenCode:

```bash
# Install all skills
npx skills add upscaler-io/upscaler-skills

# Or install one skill
npx skills add upscaler-io/upscaler-skills --skill upscaler-author-asset
```

`npx skills` finds the plugin manifest in `.claude-plugin/` and gets each skill from `skills/`.

### Cursor and Gemini CLI (download a package)

Cursor and Gemini CLI cannot load Agent Skills. So each release has a package for each of them. The package converts the skills to the format of that agent. It also rewrites each reference link so that the link points inside the package.

```bash
# Cursor: unzip at your project root. The files go to .cursor/rules/
curl -sSL -o cursor-rules.zip https://github.com/upscaler-io/upscaler-skills/releases/latest/download/cursor-rules.zip
unzip -o cursor-rules.zip -d /path/to/your/project

# Gemini CLI: unzip at your project root. You get GEMINI.md and the documents it links
curl -sSL -o gemini-context.zip https://github.com/upscaler-io/upscaler-skills/releases/latest/download/gemini-context.zip
unzip -o gemini-context.zip -d /path/to/your/project
```

Each Cursor rule is agent-requested. Cursor compares the rule's `description` with your prompt and loads the rule when they match. An Agent Skills host picks a skill in the same way.

Each release also has `GEMINI.md` as a separate file. You can append it to a `GEMINI.md` that you already have:

```bash
curl -sSL https://github.com/upscaler-io/upscaler-skills/releases/latest/download/GEMINI.md >> GEMINI.md
```

In that case, get the reference documents it links from the zip or from a clone.

The release file names do not change between releases, so the URLs above always get the newest build.

### ChatGPT plugin marketplace (recommended)

ChatGPT imports plugin marketplaces from GitHub. It reads the same `.claude-plugin/marketplace.json` catalog that Claude uses. A workspace admin imports it once for the whole workspace:

1. In ChatGPT, go to **Admin**, then **Plugins**, then **Add**, then **Import marketplace**.
2. In **Source**, enter `https://github.com/upscaler-io/upscaler-skills`. Leave **Path** empty, because the catalog is at the repository root. To pin a release, enter a tag such as `v1.2.1` in **Branch, tag, or commit**.
3. Click **Import marketplace** and authorize GitHub.
4. In **Import results**, open `upscaler-skills` and set its installation policy.
5. Members install `upscaler-skills` from the Plugins directory of the workspace.

ChatGPT syncs the marketplace once a day. To get a new release sooner, go to **Admin**, then **Plugins**, then **Marketplaces**, then **upscaler**, and click **Sync now**. For live workspace data, connect the Upscaler connector (`https://ai.upscaler.app/mcp`) in ChatGPT. The `upscaler` CLI fallback does not work inside ChatGPT.

### ChatGPT (upload packaged zips)

Use this route when you cannot import a marketplace, for example when you are not a workspace admin. ChatGPT installs each uploaded skill as a self-contained folder. So each package includes the shared references from the repository root.

You do not need a terminal. Every release has a prebuilt zip for each skill:

1. Open the [latest release](https://github.com/upscaler-io/upscaler-skills/releases/latest) and download the `chatgpt-*.zip` files that you want. Start with `chatgpt-upscaler-ask.zip`, the hub.
2. In ChatGPT, go to **Settings**, then **Skills**, then **Upload from your computer**, and upload each zip.

To build the packages from source, for example to get changes that are not released yet:

```bash
git clone https://github.com/upscaler-io/upscaler-skills.git
cd upscaler-skills
python3 scripts/build_chatgpt_skills.py
```

The script writes one zip for each skill to `dist/chatgpt/`. Each zip has the shared references that its skill links, such as the connection order and the form-filling steps, under `references/shared/`, and the script rewrites the links. In ChatGPT, go to **Settings**, then **Skills**, then **Upload from your computer**, and upload each zip that you want. Start with `upscaler-ask.zip`, the hub. Uploaded skills do not update. After you pull changes, run the script again and upload the zips again.

This route has two limits. First, the skills use the Upscaler MCP server first, so connect the Upscaler connector in ChatGPT for live workspace data. The `upscaler` CLI fallback does not work inside ChatGPT. Second, the hub can route only to the spokes that you also uploaded.

### Manual install (clone and copy)

If you do not want to use a plugin manager, clone the repository and copy a skill into the rules directory of your agent:

```bash
git clone https://github.com/upscaler-io/upscaler-skills.git
cd upscaler-skills
```

<details>
<summary><strong>Claude Code and Claude.ai</strong></summary>

Copy the skill directory:

```bash
# User level (all projects)
cp -r skills/upscaler-author-asset ~/.claude/skills/

# Project level (one repository)
cp -r skills/upscaler-author-asset /path/to/your/project/.claude/skills/
```

Restart Claude Code, or run `/reload`. Claude Code then starts the skill when its description matches your prompt.
</details>

<details>
<summary><strong>Cursor</strong></summary>

Use the released `cursor-rules.zip` above when you can. To build the rules from a clone:

```bash
python3 scripts/build_editor_bundles.py cursor
unzip -o dist/editors/cursor-rules.zip -d /path/to/your/project
```

The packager converts the front matter of each skill to the Cursor keys (`description`, `globs`, `alwaysApply`). It also rewrites each reference link so that the link points inside `.cursor/rules/`. See the [Cursor rules docs](https://docs.cursor.com/context/rules).
</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Use the released `gemini-context.zip` above when you can. To build the context file from a clone:

```bash
python3 scripts/build_editor_bundles.py gemini
unzip -o dist/editors/gemini-context.zip -d /path/to/your/project
```

For a user-level install, append `dist/editors/GEMINI.md` to `~/.gemini/GEMINI.md`. See the [Gemini CLI docs](https://github.com/google-gemini/gemini-cli).
</details>

<details>
<summary><strong>OpenAI Codex CLI</strong></summary>

The repository has a [Codex plugin manifest](.codex-plugin/plugin.json) at its root, so Codex CLI can load it as a plugin. Run these commands in Codex:

```bash
codex plugin marketplace add upscaler-io/upscaler-skills
codex plugin install upscaler-skills
```

To pin a tag or a commit, add `--ref <git-ref>` to `codex plugin marketplace add`.

To install the skills without a marketplace, copy them into a Codex skill directory:

```bash
# User level (all sessions)
cp -r skills/upscaler-author-asset ~/.codex/skills/

# Repository level. Codex finds .agents/skills/ in each directory from the current directory up to the repository root
mkdir -p /path/to/your/project/.agents/skills
cp -r skills/upscaler-author-asset /path/to/your/project/.agents/skills/
```

For a one-time use, append the content of `SKILL.md` to `AGENTS.md`:

```bash
cat skills/upscaler-author-asset/SKILL.md >> /path/to/your/project/AGENTS.md
```

See the [Codex plugin docs](https://developers.openai.com/codex/plugins/build), [Agent Skills in Codex](https://developers.openai.com/codex/skills) and the [AGENTS.md convention](https://agents.md).
</details>

<details>
<summary><strong>Any other agent</strong></summary>

If your tool accepts a system prompt, a project rules file or Markdown context, paste the content of `SKILL.md` there. The instructions do not depend on one agent.
</details>

## Usage

After the install, ask in your own words. The agent compares your request with the description of each skill and uses the skill that matches. For example:

- *"Search Upscaler for all open risk register entries"*
- *"Add a row to the risk register for the new vendor"*
- *"Draft a privileged-access procedure"*
- *"Complete the Findings task on record r_…"*

The `SKILL.md` of each skill lists its exact triggers and examples.

## Related projects

- [upscaler-cli](https://github.com/upscaler-io/upscaler-cli) is the open-source
  `upscaler` command. The skills use it when the MCP server is not configured.
  It has the MIT license. Install it with `pip install upscaler-cli`.

## Contributing

To add a skill or improve one, start with [CONTRIBUTING.md](CONTRIBUTING.md). To propose an idea, use the [new-skill issue template](.github/ISSUE_TEMPLATE/new_skill.yml).

## Support

To report a bug in a skill or ask for a new skill, [open an issue](https://github.com/upscaler-io/upscaler-skills/issues). For questions about the Upscaler platform, email [support@upscaler.io](mailto:support@upscaler.io).

## License

[MIT](LICENSE)
