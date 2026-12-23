# Awesome AI Design Skills

A curated list of skills, plugins and rule files that make AI coding agents design better, and stop shipping the same purple-gradient, Inter-everywhere, three-card landing page.

Everything here works with at least one agent that reads `SKILL.md` files (Claude Code, Codex, Cursor, Gemini CLI and others). Each entry is open source or free to use.

Want to add a skill? Open a PR (not an issue). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Table of Contents

- [What is AI slop in design?](#what-is-ai-slop-in-design)
- [Build With Taste](#build-with-taste)
- [Audit & De-Slop Existing UI](#audit--de-slop-existing-ui)
- [Motion & Interaction](#motion--interaction)
- [Design Systems & DESIGN.md](#design-systems--designmd)
- [Design Process & Exploration](#design-process--exploration)
- [Guidelines & Review](#guidelines--review)
- [Collections](#collections)
- [Reading](#reading)
- [Make Your Own](#make-your-own)

## What is AI slop in design?

When an agent gets no design direction, it falls back on the most common choices in its training data. The result is easy to spot: Inter for every word, a purple-to-blue gradient, a centered hero over three rounded cards, glassy navbars, emoji as icons, and copy like "Elevate your workflow." Newer models dodge the purple and land on a second set of defaults instead, like cream backgrounds with a terracotta accent and an italic serif.

The skills below fight this in different ways. Some give the agent a point of view before it builds, some audit and rewrite what it already built, and some teach one craft (motion, type, a design system) in depth.

## Build With Taste

Skills that steer the agent before and while it builds a new page or app.

| Skill | Description | Install |
| --- | --- | --- |
| [Hallmark](https://github.com/Nutlope/hallmark) | Builds pages from a catalog of fifty themes, lays them out around what the visitor came to do, and lints the result in a real browser before handing it back. Also has `audit` and `redesign` modes. | `npx skills add nutlope/hallmark -g` |
| [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic's official skill for picking a bold aesthetic direction and avoiding generic AI defaults in type, color and layout. The baseline most other skills build on. | `npx skills add https://github.com/anthropics/skills --skill frontend-design` |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Takes a brief and your assets, picks a layout, writes the copy and checks the page in a browser. Includes a companion copywriting skill. | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| [MengTo Skills](https://github.com/MengTo/Skills) | Skills from Meng To's own landing pages, games and films, including Three.js scenes and pixel-game effects, each with a working example. | Link a `SKILL.md` from the repo |

## Audit & De-Slop Existing UI

Skills that find the AI tells in something already built and fix them.

| Skill | Description | Install |
| --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | A design vocabulary for your agent: commands like `bolder`, `polish` and `typeset` for targeted changes, plus `critique` and `audit` to catch slop before it ships. Supports many agents. | `npx impeccable install` |
| [DeSlop](https://github.com/nate-zz/DeSlop) | Audits visual, copy and structure tells with file and line references, writes a short design brief for you to approve, then restyles tokens first and verifies with before/after screenshots. | `git clone https://github.com/nate-zz/DeSlop.git ~/.claude/skills/deslop` |
| [unslop](https://github.com/heydamir/unslop) | Turns vibecoded, AI-looking UI into an interface with its own character, from the designer behind the Unslopping series on X. | `claude plugin install unslop --marketplace heydamir/unslop` |
| [avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | Flags the classic AI defaults and the newer "tasteful" ones (cream and terracotta, monochrome) and rewrites the UI around a direction drawn from your product. | `npx skills add funboy322/avoid-ai-design` |

## Motion & Interaction

| Skill | Description | Install |
| --- | --- | --- |
| [Emil Kowalski's Skills](https://github.com/emilkowalski/skills) | Animation and design engineering skills from the creator of Sonner and Vaul, including `apple-design` (Apple's WWDC fluid-interface principles for the web), `review-animations` and `fix-layout-shift`. | `npx skills@latest add emilkowalski/skills` |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | Official GSAP skills that teach agents to use timelines, ScrollTrigger, plugins and React integration correctly and performantly. | `npx skills add https://github.com/greensock/gsap-skills` |

## Design Systems & DESIGN.md

| Skill | Description | Install |
| --- | --- | --- |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | Ready-to-use `DESIGN.md` files extracted from real product sites. Drop one in your project so the agent matches that design language. | Copy a `DESIGN.md` into your project |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | A searchable design knowledge base (styles, palettes, font pairings, UX rules) that the agent queries to generate a design system for your project before building. | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` |

## Design Process & Exploration

| Skill | Description | Install |
| --- | --- | --- |
| [Design and Refine](https://github.com/0xdesign/design-plugin) | Generates several distinct versions of a component or page in your real codebase, lets you compare them side by side in the browser, and refines toward the one you pick. | `/plugin marketplace add 0xdesign/design-plugin` |
| [Designer Skills Pack](https://github.com/Owl-Listener/designer-skills) | A large set of skills and commands covering the whole design process, from research to handoff, with a start-here command for people who don't code. | `/plugin marketplace add Owl-Listener/designer-skills` |

## Guidelines & Review

| Skill | Description | Install |
| --- | --- | --- |
| [Web Design Guidelines](https://github.com/vercel-labs/agent-skills) | Vercel's skill for reviewing UI code against their web interface guidelines, alongside React and composition best-practice skills. | `npx skills add vercel-labs/agent-skills` |
| [Composition Design Review](https://github.com/Orkas-AI/Orkas-VideoStudio/tree/main/packages/skills/composition-design-review) | Reviews prepared video composition previews using the full frame index, inspects flagged frames for legibility and layout problems, and returns one prioritized repair list. | `npm install -g @orkas-ai/video-studio` then `ovs skills --install --target codex` |

## Collections

Other lists worth browsing.

| Collection | Description |
| --- | --- |
| [awesome-design-skills](https://github.com/bergside/awesome-design-skills) | A pack of style-specific design skill files (glassmorphism, neobrutalism, editorial and more) you can install in one command. |
| [Awesome Design Resources](https://github.com/hqasmei/awesome-design-resources) | The sister list: component libraries, inspiration, courses and tools for developers learning design. |

## Reading

| Article | Description |
| --- | --- |
| [Improving frontend design through Skills](https://claude.com/blog/improving-frontend-design-through-skills) | Anthropic on why agents default to generic UI and how naming specific defaults to avoid, in a skill, fixes it. |

## Make Your Own

The best design skill is often one that encodes your own taste. A skill is just a folder with a `SKILL.md` file:

```markdown
---
name: my-design-taste
description: Apply my typography, color and layout rules when building or styling any UI.
---

- Body text max-width 65ch, 16–18px.
- One display face, one text face. Never Inter for headings.
- No gradients unless the brand uses them.
- ...
```

Start from what you'd tell a junior designer, then add every default you catch the agent falling back on.

## License

[MIT](LICENSE)
