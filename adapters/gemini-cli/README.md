# Gemini CLI adapter

Install from the framework source checkout with `npm run framework -- --agent gemini-cli --target "<project>"`.

Start Gemini CLI in the project root. Gemini CLI loads project context and workspace skills for trusted folders. The project's `GEMINI.md` imports `.ai/AGENTS.md`. If you customize `context.fileName`, include `GEMINI.md` in the configured names. Use `/memory show` to inspect the imported guidance and `/skills list` to find `senior-engineering-framework`. See [Gemini CLI project context](https://geminicli.com/docs/cli/gemini-md/).
