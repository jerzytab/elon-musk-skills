# Musk Algorithm

A Claude Code skill that applies the 5-step engineering algorithm to coding work, so the agent questions and deletes before it builds:

1. **Question every requirement**: trace it to a real problem.
2. **Delete the part or process**: remove complexity, not guarantees.
3. **Simplify and optimize**: only what survived step 2.
4. **Accelerate cycle time**: speed up the measured bottleneck.
5. **Automate**: last, once the process is proven.

Claude uses the `musk-algorithm` skill for architecture, new features, and explicit refactors. It is not meant for trivial bugfixes or one-line edits.

The plugin contains instructions only: no hooks, scripts, or MCP servers.

Full documentation: https://github.com/jerzytab/elon-musk-skills

## Examples

See [EXAMPLES.md](https://github.com/jerzytab/elon-musk-skills/blob/main/EXAMPLES.md) for sample prompts covering all five steps, with the typical response and the better one.

## Privacy

This plugin does not collect, store, or send any data. It contains only instructions that Claude reads, and it does not connect to any service.

## Support

Report problems, questions, and security issues at https://github.com/jerzytab/elon-musk-skills/issues.

If the skill does not start on its own, run `/elon-musk-skills:musk-algorithm` or ask Claude to use the `musk-algorithm` skill.

## Disclaimer

This is an independent project. It is not affiliated with, sponsored by, or endorsed by Elon Musk or his companies.
