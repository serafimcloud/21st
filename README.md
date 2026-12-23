<p align="center">
  <a href="https://21st.dev"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg"><img src=".github/assets/logo-light.svg" height="32" alt="21st"></picture></a>
</p>

<p align="center">
  <a href="https://21st.dev"><img src=".github/assets/marks.png" width="152" alt=""></a>
</p>

<h1 align="center">Show your agent what good looks like</h1>

<p align="center">
  Find real screens, save what you like with a reason,
  and compare what your agent makes on a canvas.
</p>

<p align="center">
  <a href="https://21st.dev">Open 21st</a> ·
  <a href="#connect-your-agent">Connect your agent</a> ·
  <a href="https://21st.dev/docs">Docs</a> ·
  <a href="https://21st.dev/changelog">Changelog</a> ·
  <a href="https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp">Community on X</a>
</p>

<p>
  <a href="https://21st.dev/ai">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/hero-phone.webp">
      <img src=".github/assets/hero.webp" width="100%" alt="A coding agent asked to draw two directions for a launch page. It read the saved Taste, found inspiration and put both directions on a 21st canvas.">
    </picture>
  </a>
</p>

[21st](https://21st.dev) is a library of real interfaces for people who build with coding agents. Your agent searches it, remembers what you like and shows you directions before it writes code.

## What it does

### <a href="https://21st.dev/docs/inspiration"><img src=".github/assets/icon-inspiration.png" height="22" align="top" alt=""></a> Inspiration

Landing pages, components, videos, effects, icons and themes in one place. Search a moment, like "Send invitations". [Docs](https://21st.dev/docs/inspiration)

<p>
  <a href="https://21st.dev/docs/inspiration">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/inspiration-phone.webp">
      <img src=".github/assets/inspiration.webp" width="100%" alt="Searching 21st for the moment “Send invitations”. One result is picked and saved to Personal Taste.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/docs/taste"><img src=".github/assets/icon-taste.png" height="22" align="top" alt=""></a> Taste

Save what you like and say why. Your agent reads it before it designs. [Docs](https://21st.dev/docs/taste)

<p>
  <a href="https://21st.dev/docs/taste">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/taste-phone.webp">
      <img src=".github/assets/taste.webp" width="100%" alt="A landing page saved to Taste with the note “Keep this calm spacing” and the reason “it reads well on a phone”.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/docs/canvas"><img src=".github/assets/icon-iteration.png" height="22" align="top" alt=""></a> Iteration

Directions side by side on a canvas. Comment on a spot, get the next version. [Docs](https://21st.dev/docs/canvas)

<p>
  <a href="https://21st.dev/docs/canvas">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/iteration-phone.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset=".github/assets/iteration.webp">
      <img src=".github/assets/iteration-loop.webp" width="100%" alt="Two directions of a launch page side by side on a canvas. A comment on the second one asks for a smaller headline, and version 2 follows.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/design-bug-bot"><img src=".github/assets/icon-design-bug-bot.png" height="22" align="top" alt=""></a> Design Bug Bot

Reviews the interface code in your pull requests, scores the change and suggests the fix. Your own agent can run the reviews for free. [Turn it on](https://21st.dev/docs/design-bug-bot)

<p>
  <a href="https://21st.dev/design-bug-bot">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/design-bug-bot-phone.webp">
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/design-bug-bot-dark.webp">
      <img src=".github/assets/design-bug-bot-light.webp" width="100%" alt="A Design Bug Bot review of a pull request: design score 90, two of three findings fixed, the third with its patch.">
    </picture>
  </a>
</p>

## Connect your agent

```bash
npx -y @21st-dev/cli@latest setup
```

One command connects Claude Code, Codex, Cursor and VS Code, and signs you in once in the browser. It needs Node 18 or newer.

<p>
  <a href="https://github.com/21st-dev/claude-code-plugin"><img src=".github/assets/agent-claude-code.svg" height="28" alt="Claude Code"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/21st-dev/codex-plugin"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/agent-codex-dark.svg"><img src=".github/assets/agent-codex-light.svg" height="28" alt="Codex"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://cursor.com/marketplace"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/agent-cursor-dark.svg"><img src=".github/assets/agent-cursor-light.svg" height="28" alt="Cursor"></picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://21st.dev/docs/connect"><img src=".github/assets/agent-vscode.svg" height="28" alt="VS Code"></a>
</p>

Restart your agent, then ask in your own words:

- "Find a pricing section with a yearly switch"
- "Draw two directions for our launch page"
- "Check my last commit for UI bugs"

If something does not work, `npx -y @21st-dev/cli@latest doctor` says what is wrong and how to fix it.

### Or install a plugin

Each one brings the 21st MCP server and its skills. Taste and canvases come with the command above.

| Agent | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add 21st-dev/claude-code-plugin`<br>`/plugin install 21st@21st` |
| Codex | `codex plugin marketplace add 21st-dev/codex-plugin`<br>`codex plugin add 21st@21st` |
| Cursor | "21st" in the [Cursor Marketplace](https://cursor.com/marketplace) |
| OpenCode | `opencode plugin add github:21st-dev/opencode-21st` |
| Any agent with skills | `npx skills add 21st-dev/skill` |

Any other MCP client works with the address `https://21st.dev/api/mcp`.

## Install a component

Every component on 21st has its React source and a prompt for your agent. [Browse them](https://21st.dev/community/components), or add one from the terminal:

```bash
npx @21st-dev/cli login
npx @21st-dev/cli add shadcn/accordion
```

Files, dependencies and theme variables land in your project like any other shadcn component. Search is free. Opening a component's code uses an unlock: Starter has 2 a day, Professional has no limit. [Plans](https://21st.dev/pricing)

## Publish yours

Ask your agent: "Publish this component to 21st". Or do it from the terminal:

```bash
npx @21st-dev/cli publish ./button.tsx --description "A button with three sizes"
```

It makes a draft for review. The [publishing guide](https://help.21st.dev/cli/publish) has every option.

## About the code in this repository

This is the open source version of 21st from the first half of 2025, built with Next.js, Supabase, Clerk and Cloudflare R2. The site has moved on since then, so the code here does not match what you see on 21st.dev. It stays here under the [MIT license](./LICENSE).

## More open repositories

- [cli](https://github.com/21st-dev/cli): how to use 21st from the terminal
- [magic-mcp](https://github.com/21st-dev/magic-mcp): the 21st MCP server for your editor, formerly Magic MCP
- [claude-code-plugin](https://github.com/21st-dev/claude-code-plugin), [codex-plugin](https://github.com/21st-dev/codex-plugin), [opencode-21st](https://github.com/21st-dev/opencode-21st): plugins
- [skill](https://github.com/21st-dev/skill): skills for any agent
- [agent-elements](https://github.com/21st-dev/agent-elements): React components for agent chats
- [copy-bench](https://github.com/21st-dev/copy-bench): can a model rebuild a moving component from a recording?

## Help

Something is broken or missing? Write to [support](https://21st.dev/mcp/support) or open an issue here.

Made by [Serafim](https://x.com/serafim) and the 21st team, with thanks to everyone who has published a component.
