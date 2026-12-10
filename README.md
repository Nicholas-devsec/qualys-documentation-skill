# Qualys live docs skill

An agent skill that answers Qualys questions from live official documentation, with citations.

The skill holds no Qualys facts. It tells the agent where to look and how to judge what it finds, so answers come from pages read at the time of the question.

## Requirements

The agent needs live web search and web page fetching. Without them, the skill can only suggest links. Check that your tool and your organization's settings allow both.

## Get the files

Every install method below starts here:

```bash
git clone https://github.com/Nicholas-devsec/qualys-documentation-skill.git
cd qualys-documentation-skill
```

## GitHub Copilot

Works with the locations Copilot reads skills from ([cloud agent](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills), [CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)).

**For yourself, in all projects:**

```bash
mkdir -p ~/.copilot/skills
cp -r qualys-live-docs ~/.copilot/skills/
```

**For one repository:** copy the `qualys-live-docs` folder into that repository's `.github/skills/` and commit it, so the file ends up at `.github/skills/qualys-live-docs/SKILL.md`.

**Check that it loaded:**

- Copilot CLI: run `/skills reload`, then `/skills get qualys-live-docs`.
- VS Code: start a new chat and look for `qualys-live-docs` in the `/` menu.

## Microsoft Copilot

Zip the **contents** of the skill folder, so that `SKILL.md` is at the top level of the zip:

```bash
cd qualys-live-docs
zip -r ../qualys-live-docs-microsoft.zip SKILL.md references
cd ..
```

Then upload `qualys-live-docs-microsoft.zip`:

- **Microsoft 365 Copilot Chat** ([docs](https://learn.microsoft.com/en-us/plugins/build-copilot-chat-skills)): **Agents** > **More agents** > the drop-down beside **Add** > **Upload skill**. Skills need Microsoft Copilot (Premium); they are not available in Copilot Chat (Basic).
- **Copilot Cowork** ([docs](https://learn.microsoft.com/en-us/copilot/cowork/cowork-customize)): **Plugins** > **Add** > **Upload**.
- **Copilot Studio** ([docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)): open your agent, then **Build** > **Skills** > **Add skill** > **Upload a skill**.

## Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r qualys-live-docs ~/.claude/skills/
```

For one project only, copy the folder into that project's `.claude/skills/` instead. If the skill doesn't appear, run `/reload-skills` ([docs](https://code.claude.com/docs/en/skills)).

## Claude (web or desktop)

Here the zip must contain the **folder** itself, which is the opposite of Microsoft Copilot:

```bash
zip -r qualys-live-docs-claude.zip qualys-live-docs
```

Turn on code execution under **Settings** > **Capabilities**. Then open **Plugins** > **Add** > **Upload plugin**, or **Customize** > **Skills** if your sidebar shows that instead ([docs](https://support.claude.com/en/articles/12512180-use-skills-in-claude)). On organization plans, an admin may need to enable skills first.

## Update

Run `git pull`, then repeat your install steps. For a folder install, delete the old `qualys-live-docs` folder first. For an upload, delete the old zip, build a new one and replace the uploaded skill.

## Use

Ask a question that mentions Qualys or one of its products, for example:

- "How do I suppress a QID for one asset?"
- "Is this version of the KnowledgeBase API still supported?"

## Layout

```
qualys-live-docs/
├── SKILL.md                  # rules and workflow
└── references/
    └── entry-points.md       # starting URLs, treated as hints
```

Install steps were checked against vendor documentation on 2026-12-09. Menus change, so follow the linked page if yours differs.

This is an unofficial project and is not affiliated with Qualys, GitHub, Microsoft or Anthropic.
