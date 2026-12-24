# skinsmoney-ai-skill

An agent-agnostic skill for integrating partners' applications with SkinsMoney.
The skill is [SKILL.md](SKILL.md).
It covers the public partner API, including deposits, whitelabel trades, purchases,
wallet queries, IPN signatures, retries, and reversals.

The format is Markdown with standard Agent Skills frontmatter. It does not require
Amp, Claude, Codex, a particular model, an MCP server, or a language-specific SDK.
An agent without skill discovery can read the file directly as integration context.

## Try the flows without an account

Clone [skinsmoney-examples](https://github.com/SkinsMoney/skinsmoney-examples) and run `bash test.sh python` from its root. The Python 3.10+ runner also supports `node`, `php` and `go`. It simulates a hosted deposit, skin delivery, declines and reversals, then checks signed IPNs locally. No real trade takes place. Deposit test mode on the live API does not cover purchases.

Try the [browser demo](https://skinsmoney.gg/en/demo) without an account. To exercise your own integration over HTTP, verify your email and open the [purchase sandbox](https://skinsmoney.gg/en/partner/sandbox). You get 100 virtual USD, test credentials and a private inbox for signed notifications. You don’t need a live website.

## Install

Use the [skills.sh](https://skills.sh) CLI:

```sh
npx skills add SkinsMoney/skinsmoney-ai-skill
```

Or clone directly into your project's skills directory:

```sh
# Codex / agents using .agents/skills
git clone https://github.com/SkinsMoney/skinsmoney-ai-skill .agents/skills/integrating-skinsmoney

# Claude Code
git clone https://github.com/SkinsMoney/skinsmoney-ai-skill .claude/skills/integrating-skinsmoney
```

For other agents, use their supported skills directory. Any agent that reads Markdown
can also use [SKILL.md](SKILL.md) directly. Reload skills or start a new session after
installation.

## Example prompts

- "Use integrating-skinsmoney to add a hosted deposit flow and verify deposit IPNs."
- "Integrate SkinsMoney purchases with our backend. Reconcile timeouts using custom IDs."
- "Review our SkinsMoney webhook handler for duplicate credits and seller reversals."
- "Implement whitelabel CS2 deposits using the documented inventory item IDs."

## Sources and maintenance

Public documentation: https://doc.skinsmoney.gg/

OpenAPI: https://doc.skinsmoney.gg/openapi/openapi.yaml

The packaging follows the small, Markdown-based approach of
[simpay-ai-skill](https://github.com/SimPaypl/simpay-ai-skill). The integration rules
are specific to SkinsMoney; SimPay's endpoint names and notification rules do not apply.

When updating, check endpoint methods, field casing, signature ordering, optional
fields, acknowledgements, and status semantics against the current documentation.
Preserve the distinction between public documentation and source-only observations.
Never include credentials or production customer payloads in examples.

## License

MIT. See [LICENSE](LICENSE).
