# AutoAds for AI agents

Connect [AutoAds](https://auto-ads.io) to your AI agent and ask for ads, landing pages, funnels, Facebook and Google campaigns, and emails. Everything is built in your own AutoAds account, with your credits. Uploads, deletes and messages to contacts wait for your approval inside AutoAds.

Full steps for every tool: https://auto-ads.io/en/claude

## Claude Code: the connection and the guide in one step

```
/plugin marketplace add Richerltd1/autoads-agent
/plugin install autoads@autoads
```

Or from your terminal:

```
claude plugin marketplace add Richerltd1/autoads-agent
claude plugin install autoads@autoads
```

Then start a new Claude Code session (or run `/reload-plugins` in the one you have open), type `/mcp`, choose `plugin:autoads:autoads` and sign in to AutoAds in the browser.

## The guide alone, for any agent that reads skills

```
npx skills add Richerltd1/autoads-agent
```

You still need the connection itself: add `https://mcp.auto-ads.io` in your tool (steps at https://auto-ads.io/en/claude).

## What the agent learns

The working rules that never change: who it works for, the first calls, what it must always and never do. Prices, limits and tool details come from the live guide on the server (`get_autoads_guide`), so they are always current.

## Something not working?

Ask the agent to open a support request, or use Contact on https://auto-ads.io.

---

Claude is a trademark of Anthropic. AutoAds is not affiliated with Anthropic.
