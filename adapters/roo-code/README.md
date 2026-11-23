# Roo Code adapter

Install from the framework source checkout with `npm run framework -- --agent roo --target "<project>"`.

Open the project root in Roo Code. Keep `roo-cline.useAgentRules` enabled so Roo loads the root `AGENTS.md` across modes. The file points Roo to `.ai/AGENTS.md`. If your workspace disables that setting, put the same pointer in a workspace rule under `.roo/rules/`. Roo can also discover the bridge under `.roo/skills/senior-engineering-framework/`. See [Roo Code custom instructions](https://roocodeinc.github.io/Roo-Code/features/custom-instructions/).
