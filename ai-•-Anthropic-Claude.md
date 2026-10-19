# Claude.ai

Knowledges for power users

&nbsp;

## Required set-up 

### Coworker folder access on  macOS

Since macOS 27 we have, to prevent Ai agent to access more then they should, Apple requires us to list every application we allow access to our local data.

1. System Settings ➥ Privacy & Security ➥ Full Disk Access
1. Click <kbd>[+]</kbd> to add **Claude** app to the list and enable the full disk access `Switch` ✅.

## Tips & Tricks

### Keyboard shortcuts for local application

| Action | Windows key(s) |  MacOS key(s)
| :--- | :--- | :--- 
| Popup widget | ? | 2x <kbd>⌥Option</kbd> fast clicks

&nbsp;

## Agent skills

> Source: « [_**What are skills**_](https://www.youtube.com/watch?v=bjdBVZa66oU) » _free Youtube tutorial_.

Skils are Markdown files located on your local Claude application (hidden) repository on  macOS.

| Product | Repository | Author
| :--- | :--- | :---
| Claude.ai | `/mnt/skills/*.md` | Anthropic only
| Claude Code (CLI) | `~/.claude/skills/*.md` | User
| Claude Design | [claude.com/skills](https://claude.com/skills) | Anthropic & Community

### Skills mardown template

Template
> ```
> ---
> name: frontend-design
> description: Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, artifacts, posters, or applications (examples include websites, landing pages, dashboards, React components, HTML/CSS layouts, or when styling/beautifying any web UI). Generates creative, polished code and UI design that avoids generic AI aesthetics.
> license: Complete terms in LICENSE.txt
> ---
> 
> This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.
>
> The user provides frontend requirements: a component, page, application, or interface to build. They may include context about the purpose, audience, or technical constraints.
>
> ## Design Thinking
> …
> ```

As reference, see the Anthropic [_Brand Guidelines_](/anthropics/skills/blob/main/skills/brand-guidelines/SKILL.md?plain=1) and [_Frontend Design_](/anthropics/skills/blob/main/skills/frontend-design/SKILL.md?plain=1) skill files on Github.

## Creating artefacts
ToDo...