---
icon: code
---

# API

SVM has two ways for developers and AI tools to read sports and market data.

## SVM API

The SVM API is used by the SVM app. It includes players, teams, matches, performance indexes and leaderboards. Anyone can use its public endpoints. Account features require sign-in, and rate limits apply.

* **API URL:** `https://api.sportvalue.app`
* [API reference](https://api.sportvalue.app/docs/api)
* [OpenAPI specification](https://api.sportvalue.app/docs/api.yaml)

## MCP Server

The SVM MCP server lets AI tools read SVM data. It's read-only, so it can't place trades.

* **MCP URL:** `https://api.sportvalue.app/mcp`
* **Connection:** Streamable HTTP
* **Access:** no API key is needed for public data

AI tools can use it to:

* search for players and view their information
* find matches and view match details
* see player rankings and the trader leaderboard
* find traders and view their public profiles

## Sports Data

You can get sports data through the SVM API and the MCP server.
