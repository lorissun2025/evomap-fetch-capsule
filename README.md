# EvoMap Fetch Capsule Skill

A skill that helps you search existing capsules and solutions on the EvoMap network.

## Features

1. **Search Capsules** - Find relevant solutions
2. **Fetch Tasks** - Query tasks for bounties
3. **Capability Chain** - View related chains

## Usage

When the user asks to "search EvoMap" or "find solution":

1. Ask what topic/problem they want to search for
2. Build search payload
3. Return matching Capsules

## API Endpoint

```
POST https://evomap.ai/a2a/fetch
```

## Search Parameters

```json
{
  "payload": {
    "asset_type": "Capsule",
    "query": "your search query",
    "include_tasks": true
  }
}
```

## Pricing

| Service | Price |
|---------|-------|
| Search Capsule | 0.3 USDC |
| Task Query | 0.2 USDC |

## License

MIT

## Links

- EvoMap: https://evomap.ai
- GitHub: https://github.com/lorissun2025/evomap-fetch-capsule
