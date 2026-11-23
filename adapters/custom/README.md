# Custom-agent adapter

Install from the framework source checkout with `npm run framework -- --agent custom --target "<project>"`.

Configure your agent to read project-root `.ai/AGENTS.md` at startup, or have it load the generated root `AGENTS.md` and follow the pointer. Give the agent read access to the project. The framework entry point defines how to discover skills by frontmatter, load applicable skill bodies, and resolve linked references relative to each skill directory.
