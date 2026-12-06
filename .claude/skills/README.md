# Claude Code skills

Installed from upstream on 2026-12-02. Each folder keeps its upstream LICENSE.

| Skill | Source | Extra setup |
|---|---|---|
| `design-taste-frontend` | [leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill) | Node 22+ and Chrome/Edge/Chromium for its checker. Adds a Stop hook that runs `scripts/gate.mjs` when a `.taste-skill/build.json` build exists. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `scripts/impeccable` downloads its engine binary on first run (checksum-verified). Optional CLI: `npx impeccable detect <path>`. |
| `playwright-cli` | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | `npm install -g @playwright/cli@latest` (or use `npx playwright cli` with Playwright 1.59+). |
| `img2threejs` | [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | Python 3 for `forge/` tools, Node 18+. Upstream recommends `npx --yes img2threejs@latest install` for a shared user-level install. |
| `awesome-design-md` | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | None. Upstream is a collection of DESIGN.md files, not a skill; `SKILL.md` here is a thin index written for this project. |
