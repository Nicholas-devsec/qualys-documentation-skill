# Qualys live docs skill

An agent skill that answers Qualys questions from live official documentation, with citations.

The skill holds no Qualys facts. It tells the agent where to look and how to judge what it finds, so answers come from pages read at the time of the question.

## Requirements

The agent needs live web search and web page fetching. Without them, the skill can only suggest links.

## Install in Claude Code

```bash
git clone https://github.com/Nicholas-devsec/qualys-documentation-skill.git
mkdir -p ~/.claude/skills
cp -r qualys-documentation-skill/qualys-live-docs ~/.claude/skills/
```

To install it for one project only, copy the folder into that project's `.claude/skills/` instead.

### Update

```bash
cd qualys-documentation-skill
git pull
rm -rf ~/.claude/skills/qualys-live-docs
cp -r qualys-live-docs ~/.claude/skills/
```

## Install in Claude (web or desktop)

Zip the skill folder, then upload the zip in the skills settings:

```bash
cd qualys-documentation-skill
zip -r qualys-live-docs.zip qualys-live-docs
```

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

This is an unofficial project and is not affiliated with Qualys.
