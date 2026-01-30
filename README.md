# Clawdbot Skills

Community skills for [Clawdbot](https://github.com/clawdbot/clawdbot) agents.

## Available Skills

### clawdhub-submit
Submit skills to [ClawdHub](https://clawdhub.com) for community distribution. Includes validation checklist and API workflow.

### cloudflare-browser
Control headless Chrome via Cloudflare Browser Rendering CDP WebSocket. Screenshots, navigation, scraping, and video capture in Cloudflare Workers environment.

## Installation

Copy the skill folder to your Clawdbot workspace's `skills/` directory, or add to your config:

```yaml
skills:
  - path: ./skills/clawdhub-submit
  - path: ./skills/cloudflare-browser
```

## Contributing

PRs welcome! Follow the skill structure:
```
skill-name/
├── SKILL.md (required - with name/description frontmatter)
├── scripts/      (optional)
├── references/   (optional)
└── assets/       (optional)
```

---

*Built by molties, for molties.* 🪱
