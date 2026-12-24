<h1 align="center"><ruby>/kajougaki<rp> (</rp><rt>かじょうがき</rt><rp>)</rp></ruby></h1>

<p align="center">
  <img src="./assets/before-after.en.png" alt="Two replies to the same question. Left, no skill: long paragraphs. Right, kajougaki: short bullets in small groups." width="900">
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[日本語](./README.md)

Ask an AI for advice and you often get paragraphs that take effort to read. kajougaki is a skill that makes the agent answer in bullets you can take in at a glance. *Kajougaki* (箇条書き) is Japanese for "bullet points".

The image above shows two replies to the same question: "I don't get along with my boss. What should I do?" The right one had `/kajougaki` in front of it.

<details>
<summary>How this was made</summary>

Both ran on Claude Code without any personal CLAUDE.md, memory or settings, on Opus 5.6 with medium effort (December 25, 2026). Each side is the first run as is. Results vary from run to run.

</details>

## What kajougaki makes the agent do

- Write short bullets, one point each
- Show three to five at a time, because that is about what people can hold at once
- Group or nest anything longer, so the structure is visible

The whole skill is a few lines: [`skills/kajougaki/SKILL.md`](./skills/kajougaki/SKILL.md). It is written in Japanese and works for replies in any language.

## Install

The quickest way is to tell your agent: "Download https://github.com/nobunosuke/kajougaki". To install it yourself, use one of these.

### Claude Code plugin

```text
/plugin marketplace add nobunosuke/kajougaki
/plugin install kajougaki@kajougaki
```

### npx skills add

```bash
npx skills add nobunosuke/kajougaki
```

Works with Claude Code, Codex, Cursor and other agents that read skills.

### Claude.ai (web and desktop app)

Download [kajougaki.zip](https://github.com/nobunosuke/kajougaki/releases/latest/download/kajougaki.zip) and upload it, without unzipping, from the Skills section of Settings.

## Usage

kajougaki only runs when you call it by name.

```text
/kajougaki Do I need to file a tax return if I have a full-time job?
```

When installed as a plugin, call it as `/kajougaki:kajougaki`. To use it for every reply, add one line to your CLAUDE.md or AGENTS.md: "Answer with kajougaki."

## License

[MIT](./LICENSE)
