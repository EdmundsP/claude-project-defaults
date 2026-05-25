# claude-project-defaults

Claude AI coding guidelines for every new project — derived from Andrej Karpathy's observations on LLM coding pitfalls.

## What's inside

A single `CLAUDE.md` file with four principles that make Claude significantly more useful in coding tasks:

1. **Think Before Coding** — No silent assumptions, surfaces tradeoffs
2. **Simplicity First** — Minimum code that solves the problem
3. **Surgical Changes** — Touch only what's necessary
4. **Goal-Driven Execution** — Verifiable success criteria, not vague instructions

## Add to any project (one command)

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/EdmundsP/claude-project-defaults/main/CLAUDE.md
```

Or with wget:

```bash
wget -O CLAUDE.md https://raw.githubusercontent.com/EdmundsP/claude-project-defaults/main/CLAUDE.md
```

## Add to existing project (append)

```bash
echo "" >> CLAUDE.md && curl https://raw.githubusercontent.com/EdmundsP/claude-project-defaults/main/CLAUDE.md >> CLAUDE.md
```

## Project-specific customization

After pulling in the base file, add your project-specific rules at the bottom:

```markdown
## Project-Specific Guidelines

- Use TypeScript strict mode
- All API endpoints must have tests
- Follow existing error handling patterns in `src/utils/errors.ts`
```

## Credits

Based on [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), derived from Andrej Karpathy's observations on LLM behavior.
