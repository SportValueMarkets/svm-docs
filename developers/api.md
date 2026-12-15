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

The SVM MCP server lets AI apps, such as Claude or ChatGPT, read SVM's data and, if you connect them, your own account. It's read-only, so it can't place trades, move money or change anything.

* **MCP URL:** `https://api.sportvalue.app/mcp`
* **Connection:** Streamable HTTP
* **Access:** no API key is needed for public data. To read your account, connect the app by signing in.

AI apps can use it to:

* search the sports data: sports, players, teams, fixtures, player stats and match reports, and how each sport is scored
* find prediction games and read their markets and latest odds
* search for SVM's listed players, and read player and team indexes and their price history
* see player rankings and the trader leaderboards, find traders and view their public profiles
* once you've connected your account: read your account, portfolio, index positions and game positions

### Connect your account

An AI app that supports MCP sign-in asks you to sign in to SVM the first time it needs your account. SVM shows you the name the app gives itself and the address it will send you back to. Select **Connect** to allow it, or **Don't connect** to refuse. A connection lasts 30 days, then the app asks again.

To see the apps you've connected, or to disconnect one, go to your profile and open **Connected apps**.

## Sports Data

You can get sports data through the SVM API and the MCP server.
