# 82. Astryx — principios, trabajo con IA y revisión de calidad


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


Las guías de criterio de Astryx: sus principios de diseño, la guía oficial para configurar herramientas de IA que generen código de componentes correcto, la autoevaluación «is my code good» (una revisión repetible para agentes, con evidencia por cada afirmación) y la guía de primeros pasos (getting started).


## Qué incluye


- La guía `astryx docs principles` íntegra.
- La guía `astryx docs working-with-ai` íntegra.
- La guía `astryx docs is-my-code-good` íntegra (checklist de revisión para agentes).
- La guía `astryx docs getting-started` íntegra.


## Cuándo usarla


Al empezar un proyecto Astryx (getting started), al configurar un agente para que genere UI correcta (working with AI), y como checklist de revisión antes de entregar cualquier pantalla (is-my-code-good) guiada por los principios del sistema.


## Requisitos y configuración


Node.js y el CLI (habilidad 73). Lectura viva: `npx astryx docs <principles|working-with-ai|is-my-code-good|getting-started>`.


## Flujo de trabajo


1. Leer los principios antes de diseñar; son el criterio ante cualquier empate de decisiones.
2. Configurar la herramienta de IA según la guía oficial (skill de agente de `init` + comandos del CLI).
3. Antes de entregar, pasar la revisión de `is-my-code-good` exigiendo evidencia por cada afirmación.
4. Cerrar con `npx astryx doctor --built <dir>` sin errores.


## Reglas de calidad


- Toda afirmación de calidad necesita evidencia (la guía de revisión lo exige expresamente).
- El código generado por IA se revisa contra la documentación viva del CLI, no contra la memoria del modelo.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — principios, trabajo con IA y revisión de calidad".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: Las guías de criterio de Astryx: sus principios de diseño, la guía oficial para configurar herramientas de IA que generen código de componentes correcto, la autoevaluación «is my code good» (una revisión repetible para agentes, con evidencia por cada afirmación) y la guía de primeros pasos (getting started).

Qué debes tener en cuenta:

- Usa la revisión «is my code good» como puerta de calidad de cada entrega.
- La guía working-with-ai es la forma oficial de conectar agentes a Astryx: CLI + skill instalada por `init`.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Pasa la revisión «is my code good» a esta pantalla y dame la evidencia de cada punto."
- "Configura este proyecto para que un agente genere código Astryx correcto, según la guía oficial."


## Referencia completa (contenido íntegro de la fuente)


### Principios de diseño

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs principles`.

package: @astryxdesign/cli

# Principles

Core design principles and rules for building with the design system.

## Design Philosophy

A design system that prioritizes consistency, adaptability, and developer experience. Every decision flows from a few core ideas:

- Components over primitives: use components for everything they cover before reaching for raw HTML
- Semantic tokens over hardcoded values: colors, spacing, and radii are named by purpose, not appearance
- Theme-agnostic code: your app code never references specific colors or measurements, so themes and dark mode work automatically
- Open internals: every primitive is exported and composable, so you can build on top of it without fighting it

## Rules

Eight rules that keep app code on-system.

1. Use components for everything they cover
2. Page layout is frame-first: pick the shell and budget regions before writing content (see `npx astryx docs layout`)
3. Dense data renders as rows (`Table`, `List`/`Item`), edge-to-edge with dividers; `Card` is for widgets, galleries, and discrete items; settings groups use `Section`
4. StyleX or Tailwind for custom styling; both are first-class (see `npx astryx docs styling`)
5. Semantic tokens, not hardcoded values (see `npx astryx docs tokens`)
6. CSS custom properties for colors, not hex values
7. Form inputs are controlled (value + onChange)
8. Use `useLinkComponent`() for navigation so consumers can plug in their framework router via `LinkProvider`

## Styling Approach

The design system supports multiple styling approaches. Every component accepts an `xstyle` prop for StyleX style overrides via `stylex.create()`. For layout and wrapper styling outside of components, use StyleX or Tailwind utilities; both resolve to the same design tokens.

See `npx astryx docs styling` for the complete guide with examples.

## Anti-Patterns

Patterns that break theming, routing, or layout, and what to use instead.

x Inline styles on raw elements. Use xstyle on components
x Hardcoded colors (#fff). Use var(--color-*) or Tailwind semantic classes (text-primary, bg-surface)
x Hardcoded spacing (16px). Use spacing tokens or Tailwind spacing utilities
x Hardcoded <a> elements. Use `useLinkComponent`() so consumers can swap in their framework router via `LinkProvider`
x Wrapping every list item or page section in a `Card`. Decide the frame first; dense data renders as rows (see `npx astryx docs layout`)
x `Badge` as decoration. Reserve `Badge` for counts and enumerated states; use `StatusDot` or `Token` for status
x Inventing props. Read component docs first

## Design Tokens

The design system provides semantic design tokens for spacing, color, radius, shadow, typography, and size. Tokens adapt to the active theme and color mode. Run `npx astryx docs tokens` for the full reference with all values.

Read one section: npx astryx docs principles <section>
List its sections: npx astryx docs principles --index
Up: npx astryx docs guides
Previous: npx astryx docs is-my-code-good
Next: npx astryx docs styling-overview


### Trabajar con IA (working-with-ai)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs working-with-ai`.

package: @astryxdesign/cli

# Working with AI

How to set up AI coding tools to generate correct component code.

## Overview

The design system is built to be AI-friendly: consistent naming, predictable prop patterns, and a CLI that feeds structured documentation directly into AI context windows. But models still need the right context to avoid falling back to generic React patterns or inventing props.

The CLI includes a built-in agent docs system that generates context files for your AI tool of choice. One command sets up everything your AI needs to write correct component code.

## Set up agent docs

Tell your AI to install the CLI and set itself up:

Paste this into your AI:
```text
Install @astryxdesign/cli and run `npx astryx init --features agents` to set up your Astryx context. Read the generated file.
```

That's it. The `init --features agents` command generates everything your AI needs (component count and workflow, behavioral rules, CLI reference, and package guidance from installed integrations) from the installed project. After a dependency bump, `npx astryx upgrade --from <old version>` reports a stale block and adding `--apply` refreshes it.

By default this writes the instructions to `AGENTS.md` (the tool-agnostic standard most agents read), in the project root: the nearest folder whose `package.json` declares an Astryx package, else the nearest with any `package.json`. The search stops at the repository root. In the home folder, or in a settings folder in it outside a project, init writes no agent docs: every folder of the home folder whose name starts with a dot (`~/.claude`, `~/.gemini`, `~/.codex`) is a settings folder, and such a folder itself never counts as a project, even with a `package.json`; a project below it with its own `package.json`, such as an agent worktree, is set up normally. Claude Code skips `AGENTS.md` when the project has a `CLAUDE.md` or `.claude/CLAUDE.md`, so init also writes them to that file, even when it imports `AGENTS.md`: Claude Code does not follow that import in a session started in a subfolder. When both files exist, root `CLAUDE.md` gets the copy and a copy in `.claude/CLAUDE.md` is removed, unless the project ignores `CLAUDE.md`, in which case a `.claude/CLAUDE.md` the project commits keeps a copy. Gemini CLI reads only `GEMINI.md`, so init adds a one-line import of `AGENTS.md` there, unless `GEMINI.md` already imports it. `upgrade` keeps the copies in sync. The block between the Astryx markers belongs to Astryx: init and `upgrade` write, refresh, and remove it whatever the project's ignore rules or generated markers say, and never change the text around it. To target a specific tool's file instead:

Manual options:
```bash
npx astryx init --features agents --agent claude    # CLAUDE.md if present, else .claude/CLAUDE.md
npx astryx init --features agents --agent cursor    # .cursorrules if present, else AGENTS.md
npx astryx init --features agents --agent codex     # AGENTS.md (Copilot, Codex, etc.)
npx astryx init --features agents --agent hermes    # .hermes.md or HERMES.md if present, else AGENTS.md
npx astryx init --features agents --agent muse      # AGENTS.md (Muse)
npx astryx init --features agents --agent all       # every agent file present except GEMINI.md, else AGENTS.md and .claude/CLAUDE.md
```

With `--agent all`, `GEMINI.md` keeps its one-line import of `AGENTS.md`. With `--agent claude` or `--agent all`, as by default, when `CLAUDE.md` gets the instructions, `.claude/CLAUDE.md` gets none and a copy already there is removed, unless the project ignores `CLAUDE.md`: a fresh clone does not have it, so a `.claude/CLAUDE.md` the project commits gets a copy too, with `--agent claude` and `--agent all` alike. `init --remove-agents` removes them at the project root and in the folder it runs in.

For agents that work outside any one project, your global install keeps one short Astryx skill, `~/.agents/skills/astryx/SKILL.md`, linked into the skill folders agent tools read, such as `~/.claude/skills/astryx`. It tells agents Astryx is there and when to use it; `npx astryx init --user` writes it now or, with `--remove-agents`, turns it off. Inside a project, agents follow that project's own agent docs. See `npx astryx docs global/computer-agent-guide`.

## What Gets Generated

The generated context teaches your AI a 3-step workflow before writing any UI code:

1. `npx astryx build "<idea>"`: get the page template to start from (always one: the closest match, or the app shell), two other templates, the components for the parts it lacks, and block examples to read for reference
2. `npx astryx template <name> <path>`: scaffold that template into the project, keep its frame and spacing, and replace its content
3. `npx astryx component <Name>`: read the import, usage and props for every component used (one call can name several; `--detail full` prints the whole doc)

It also includes rules that prevent common mistakes (start every page from a template, no raw divs, no style={{}}, use tokens not magic values), a CLI quick reference, and package-labeled integration guidance when an installed integration declares `agentDocs`. After setup, you shouldn't need to manually correct your AI on these conventions; the agent docs handle it at the system level.

## Cursor Setup

Cursor reads project rules from `.cursor/rules/`. To keep the Astryx context in a rule of its own, write it there. Give a path relative to the project root, such as `.cursor/rules/astryx.mdc`; an absolute path is refused.

Install as a Cursor project rule:
```bash
npx astryx init --features agents --agent-docs-path .cursor/rules/astryx.mdc
```

Rerunning the same command rewrites only the Astryx block, so frontmatter you add above it (such as `alwaysApply: true`) stays.

## Checking Your Setup

Paste this into your AI before writing any component code. If your AI can't answer these questions, it'll know to install the agent docs first.

Paste this into your AI:
```text
Before writing any Astryx code, check your knowledge:

1. What is the correct import path for Button?
2. How do you make a Dialog non-dismissible?
3. What prop does Selector use for its items?

If you don't know all three, run `npx astryx init --features agents` to generate agent docs, then read the generated file.
```

## The astryx Pattern

AI agents frequently invoke the CLI with incorrect paths (e.g. node_modules/@astryxdesign/cli/bin/docs.mjs instead of astryx.mjs), leading to silent failures. Adding an npm script alias with the correct path eliminates this entirely.

package.json:
```json
"scripts": {
  "astryx": "node node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs"
}
```

With this alias, agents run `npm run astryx -- component --list` instead of guessing the binary path. The `--` separator is standard npm convention for passing flags to scripts.

Reliable CLI invocation:
```bash
npm run astryx -- component --list
npm run astryx -- component Dialog --dense
npm run astryx -- docs styling --full --detail brief
npm run astryx -- docs tokens --dense
```

## Shorter output: --detail and --dense

For a shorter read, add `--detail brief` (one line per section). A component read is short by default; `--detail brief` cuts it to a one-line signature. `--dense` swaps in a shorter text where a doc ships one. Use them when pasting CLI output into a web-based AI tool like ChatGPT or Claude.

Short output for pasting into AI conversations:
```bash
npx astryx docs styling --full --detail brief
npx astryx component Dialog --detail brief
npx astryx docs principles --dense
```

## If your AI tool needs MCP

Start with the CLI: an agent that can run commands runs astryx directly, guided by the agent docs that init writes. Use the Model Context Protocol (MCP) only when your AI tool cannot run commands, or reaches tools only through MCP.

Astryx serves MCP two ways. In a project, connect the CLI itself: `npx astryx mcp` serves every astryx command as a tool, and each answer is for the version of Astryx the project has, with its theme and integrations. With nothing installed, connect the docs site: it runs the same server for the latest published release, with only the commands that read the docs.

The CLI server runs on standard input and output, so your AI tool starts it in the project folder. Each command that answers with --json is one tool, named by its words (theme build is theme_build), and its inputs are the command's arguments and options under their CLI names. A tool call runs the command with --json and answers with its output unchanged, so a tool answers as the command does, and a new command or option is a tool input at once. The server also gives the agent the project's agent docs, the text init writes, when the project has none yet.

Claude Code (.mcp.json), Cursor (.cursor/mcp.json) and Cline:
```json
{
  "mcpServers": {
    "astryx": {
      "command": "npx",
      "args": ["@astryxdesign/cli", "mcp"]
    }
  }
}
```

Claude Code can also write that entry from the terminal:

```bash
claude mcp add astryx -- npx @astryxdesign/cli mcp
```

Codex (~/.codex/config.toml):
```toml
[mcp_servers.astryx]
command = "npx"
args = ["@astryxdesign/cli", "mcp"]
```

The hosted server is the CLI server with `--docs-only`, run by the docs site: its tools are search, build, component, hook, docs, template, discover, theme list and theme targets, and each answers as that command does with --json, for the latest published release, not for your project. It takes one JSON-RPC message per request, and no input that names a folder, a file to write or a package to read. Its entry is a remote HTTP server, and the exact shape differs per client, so use the snippet for the tool you run. An entry with an unrecognized transport is skipped with a warning rather than an error, which reads as a server that connects but exposes no tools.

Claude Code (.mcp.json):
```json
{
  "mcpServers": {
    "astryx": {
      "type": "http",
      "url": "https://astryx.atmeta.com/mcp"
    }
  }
}
```

Claude Code can also write that entry from the terminal:

```bash
claude mcp add --transport http astryx https://astryx.atmeta.com/mcp
```

Cline (cline_mcp_settings.json) - type is streamableHttp:
```json
{
  "mcpServers": {
    "astryx": {
      "type": "streamableHttp",
      "url": "https://astryx.atmeta.com/mcp"
    }
  }
}
```

Cursor (.cursor/mcp.json) - remote servers take no type field:
```json
{
  "mcpServers": {
    "astryx": {
      "url": "https://astryx.atmeta.com/mcp"
    }
  }
}
```

Claude Desktop is the exception: claude_desktop_config.json holds local stdio servers, so a remote server is added through Settings, then Connectors, then Add custom connector, pasting the URL above.

Once connected, your AI tool can search for components by natural language (e.g. "dropdown menu", "success message") and read full documentation, props and template source without running the CLI.

## In global mode

In global mode: your global install keeps one Astryx skill in your home folder, linked into the folders agent tools read, so agents outside any project know Astryx is there; inside a project, its own agent docs come first. See `npx astryx docs global` and `npx astryx docs global/computer-agent-guide`.

Read one section: npx astryx docs working-with-ai <section>
List its sections: npx astryx docs working-with-ai --index
Up: npx astryx docs guides
Previous: npx astryx docs use-integrations


### Revisión de calidad (is-my-code-good)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs is-my-code-good`.

Is my Astryx code good?
Check whether a product surface fits its app and uses Astryx well, require evidence for every claim, and improve it with
a repeatable agent review.

package: @astryxdesign/cli

understand-the-app    Understand the app - Do not judge a file or surface in isolation. First learn the app context that
                      makes a pattern correct, inconsistent, or incomplete.
choose-the-review     Choose the review - Review one exact revision and one named product surface, route, or component
                      in its app context. Pick the smallest review that can answer your question.
apply-the-rubric      Apply the shared rubric - Mark each category `good`, `needs work`, or `not inspected`. Cite the
                      route, sibling surface, project guidance, theme, component catalog, or user requirement behind
                      every context-dependent result; cite a file and line for every source...
collect-the-evidence  Collect the evidence - Record the exact revision, named surface, route, and source files in scope.
                      If the files are outside version control, record a content hash for each file and say that no
                      project revision was available.
ask-an-agent          Ask an agent - Start with a read-only pass so the original findings stay visible. Replace every
                      angle-bracket value in this prompt.
verify-and-repeat     Verify, improve, and repeat - Reject a `good` result without app-context, source, and rendered
                      evidence. Open every cited route, sibling file, guidance file, and source location, and reproduce
                      every named visible state.

Read one section: npx astryx docs is-my-code-good <section>
Read everything:  npx astryx docs is-my-code-good --full
Up: npx astryx docs guides
Previous: npx astryx docs getting-started
Next: npx astryx docs principles


### Primeros pasos (getting-started)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs getting-started`.

package: @astryxdesign/cli

# Getting Started

Add the design system to your project and start building.

## Quick Start with AI

Paste this into your AI coding tool and let it handle the setup:

Set up the design system:
```text
Install @astryxdesign/core, @stylexjs/stylex, @astryxdesign/theme-neutral, and @astryxdesign/cli in this project, then run `npx astryx init` to set up agent docs. Read the generated files to learn the conventions.
```

Then give it a look. Every app gets a theme whether or not anyone picks one, so it is worth one question at setup rather than revisiting screens later that were built around the wrong look:

Give it a look:
```text
Ask me what look and feel this app should have. Run `npx astryx theme list`, install the closest theme package, and run `theme add <slug>`; use `--package` when owners share a slug. Import `themes` and `defaultThemeSlug` from the generated module once and pass `themes[defaultThemeSlug]` to `<Theme>`. Customize with `defineTheme({extends: importedTheme, ...})`. Use `theme eject` only when I ask for an independent source fork. Default to neutral if I have no preference, and show me the result before moving on.
```

## Install

Astryx requires React 19 or later: `react` and `react-dom` >= 19.0.0 are peer dependencies of `@astryxdesign/core`.

Add the core package and its `@stylexjs/stylex` peer dependency, plus a theme and the CLI.

Terminal:
```bash
npm install @astryxdesign/core@0.7.34 @stylexjs/stylex @astryxdesign/theme-neutral@0.7.34 @astryxdesign/cli@0.7.34
```

Then run `npx astryx init` to install the AI agent cheat sheet: AGENTS.md, plus a GEMINI.md import of it, and the same block in CLAUDE.md when the project has one. It's non-interactive; no prompts; so it's safe for AI agents, CI, and scripts. Add `--all` for pointers to the theme and page-building workflows.

Terminal:
```bash
npx astryx init
```

## Upgrade

Upgrade every Astryx package your app lists in one command, to the same release. Each theme names the exact Core release it works with, so a theme left on an older release no longer matches the new Core.

Terminal:
```bash
npm install @astryxdesign/core@latest @astryxdesign/theme-neutral@latest @astryxdesign/cli@latest
npx astryx upgrade --from <old Core version> --apply
```

Add every other Astryx package your app lists to the same command, and pass the Core version you had before to `--from`. If your package manager holds new releases back, exempt the whole `@astryxdesign/*` scope; in pnpm, `minimumReleaseAgeExclude: ['@astryxdesign/*']`. Exempting only some of its packages installs packages from different releases side by side.

## Install once, use everywhere

Install the CLI once for your computer too, and the astryx command works in any folder, for you and for any coding agent, even before a project exists. Inside a project, the project's own version still answers, so a global install never changes what your team and CI get. Keep it in the project as well; that is the recommended setup.

Terminal:
```bash
npm install -g @astryxdesign/cli
```

Project, global, or both: `npx astryx docs global/project-global-or-both`. Everything else about global mode: `npx astryx docs global`.

## Add base CSS and a theme

Import the reset and base styles in your global CSS. Then run `npx astryx theme add neutral`; the generated app module imports the theme’s production CSS and font CSS.

globals.css:
```css
@import '@astryxdesign/core/reset.css';
@import '@astryxdesign/core/astryx.css';
```

Run `npx astryx theme list` to see every theme.

App root:
```tsx
import {Theme} from '@astryxdesign/core/theme';
import {themes, defaultThemeSlug} from './astryx-themes';

<Theme theme={themes[defaultThemeSlug]}><App /></Theme>
```

- `@astryxdesign/theme-neutral`: muted and minimal; a good starting point
- `@astryxdesign/theme-butter`: warm, golden tones with blue accents
- `@astryxdesign/theme-chocolate`: rich chocolate and caramel tones
- `@astryxdesign/theme-gothic`: dark-only theme with ink and noir influences
- `@astryxdesign/theme-matcha`: earthy greens and botanical tones
- `@astryxdesign/theme-stone`: warm neutrals inspired by sandstone
- `@astryxdesign/theme-y2k`: playful early-2000s pop aesthetic

These stylesheets are cascade-layered: the reset loads in @layer reset and component styles in @layer astryx-base. If your project has existing global CSS, a legacy reset, or Tailwind, declare the layer order explicitly and assign every stylesheet to a layer deliberately: unlayered styles and later layers both override astryx-base regardless of specificity. Before building screens, read the two cascade layer sections of `npx astryx docs migration/migration-setup`.

Run `npx astryx docs use-a-theme` for the full theming guide.

## Add your first component

Import each component from its own entry, the path `npx astryx component <Name>` prints. This keeps bundles small and makes intent clear.

app/page.tsx:
```tsx
import {Button} from '@astryxdesign/core/Button';
import {VStack} from '@astryxdesign/core/VStack';

export default function Page() {
  return (
    <VStack gap={2}>
      <Button label="Hello Astryx" onClick={() => alert('Hi!')} />
    </VStack>
  );
}
```

## Customize with StyleX

Astryx components support various styling solutions, from plain CSS and `className` to Tailwind and CSS-in-JS. See `npx astryx docs styling` for the full guide. Astryx also has a deep integration with [StyleX](https://stylexjs.com/), an atomic CSS-in-JS library: create styles with `stylex.create()` and pass them to components with the `xstyle` prop.

Style overrides:
```tsx
import * as stylex from '@stylexjs/stylex';

const overrides = stylex.create({
  save: { alignSelf: 'flex-end', marginTop: 16 },
});

<Button label="Save" xstyle={overrides.save} />
```

## Example Apps

For a full working project, clone one of the example apps from the repo. These are complete setups with routing, theming, and components wired together.

Example            | Stack                              | Path                                                                                                 
------------------ | ---------------------------------- | -----------------------------------------------------------------------------------------------------
Next.js            | Next.js + theme CSS                | [apps/example-nextjs](https://github.com/meta/astryx/tree/main/apps/example-nextjs)                  
Next.js + StyleX   | Next.js + StyleX for custom styles | [apps/example-nextjs-stylex](https://github.com/meta/astryx/tree/main/apps/example-nextjs-stylex)    
Next.js + Tailwind | Next.js + Tailwind bridge          | [apps/example-nextjs-tailwind](https://github.com/meta/astryx/tree/main/apps/example-nextjs-tailwind)
Vite + Tailwind    | Vite + Tailwind bridge             | [apps/example-vite-tailwind](https://github.com/meta/astryx/tree/main/apps/example-vite-tailwind)    

Clone and run an example:
```bash
git clone https://github.com/meta/astryx.git
cd astryx/apps/example-nextjs
npm install
npm run dev
```

## Explore the CLI

The CLI is your reference for components, tokens, templates, and docs. For reliable invocation (especially with AI assistants), add this script to your package.json:

package.json:
```json
"scripts": {
  "astryx": "node node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs"
}
```

Then discover what's available:

Terminal:
```bash
npx astryx component          # list all components
npx astryx component Button   # import, usage and props for Button (--detail full adds theming)
npx astryx docs               # list all doc topics
npx astryx template --list    # available page templates
npx astryx docs tokens        # spacing, color, radius reference
```

Read one section: npx astryx docs getting-started <section>
List its sections: npx astryx docs getting-started --index
Up: npx astryx docs guides
Previous: npx astryx docs browser-support
Next: npx astryx docs is-my-code-good



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
