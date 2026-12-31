<p align="center">
  <a href="https://friett.github.io/agent-skills/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/header-dark.svg">
      <img src=".github/header-light.svg" alt="Agent skills" width="100%">
    </picture>
  </a>
</p>

<p align="center">Skills for wording, design and interactive maps</p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/agents-dark.svg"><img src=".github/agents-light.svg" alt="Claude, ChatGPT, Cursor, GitHub Copilot, Gemini CLI, OpenCode" height="26"></picture></p>

<p align="center">
  <a href="https://friett.github.io/agent-skills/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/website-dark.svg">
      <img src=".github/website-light.svg" alt="Website" height="40">
    </picture>
  </a>
</p>

| Skill | Description | Source |
|---|---|---|
| [taste](https://friett.github.io/agent-skills/taste/) | Minimal style for wording and design: text, messaging, websites, applications, mobile web apps, slides | [SKILL.md](skills/taste/SKILL.md) |
| [interactive-maps](https://friett.github.io/agent-skills/interactive-maps/) | Interactive maps as a single HTML file, with or without source code: architecture, codebase, use case, process, organisation | [SKILL.md](skills/interactive-maps/SKILL.md) |

Text version for language models: [llms.txt](https://friett.github.io/agent-skills/llms.txt)

## Installation

All agents:

```shell
npx skills@latest add friett/agent-skills
```

Update: `npx skills@latest update`

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/plugin-a-dark.svg"><img src=".github/plugin-a-light.svg" alt="Claude Code" height="22"></picture>

```text
/plugin marketplace add friett/agent-skills
/plugin install friett@friett
```

Automatic updates: `/plugin`, tab Marketplaces, `friett`, Enable auto-update

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/plugin-b-dark.svg"><img src=".github/plugin-b-light.svg" alt="Codex" height="22"></picture>

```shell
codex plugin marketplace add friett/agent-skills
```

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/plugin-c-dark.svg"><img src=".github/plugin-c-light.svg" alt="GitHub Copilot" height="22"></picture>

Command `Chat: Install Plugin from Source`, source `https://github.com/friett/agent-skills`

## Structure

| Path | Content |
|---|---|
| `skills/` | Skills |
| `.claude-plugin/` | Plugin and marketplace manifests |
| `plugin.json` | [Agent Plugins](https://agent-plugins.org) manifest |
| `site/` | Website source |
| `docs/` | Website build, local only |
| `.github/workflows/` | Tests, website build and publication on every push to `main` |
| `tests/` | Tests of validation and code references |
| `.github/` | README images |

## Development

```shell
npm install --prefix skills/interactive-maps/scripts
npm install --prefix site
node --test tests/*.test.mjs
node site/build.mjs
```

## License

[MIT](LICENSE). Fonts: Instrument Serif and Inter (OFL, `site/fonts/`). Map icons:
[Lucide](https://lucide.dev) (ISC). Site icon: [Twemoji](https://github.com/jdecked/twemoji) (CC BY 4.0).
Brand icons: [Simple Icons](https://simpleicons.org) (CC0), [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT).
