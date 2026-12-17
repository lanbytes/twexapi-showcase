# twexapi-showcase

Official documentation and developer guide for TwexAPI.

This repository contains a static TwexAPI docs and showcase MVP. It is built with plain HTML, CSS, and JavaScript so it can be opened directly, hosted as static files, or evolved into a larger docs system as the API surface grows.

## Code examples

Ready-to-run Python scripts are in [twitter-api-python-examples](https://github.com/lanbytes/twitter-api-python-examples). They search tweets, export followers, look up profiles in bulk and save X articles as Markdown, using the [Twitter API on RapidAPI](https://rapidapi.com/yeahjjyy/api/twitter-api-search-tweets-followers-profiles). They need only the Python 3 standard library.

## MCP server

TwexAPI also runs a hosted MCP server at `https://api.twexapi.io/mcp` (Streamable HTTP) for Claude, Cursor and other AI clients. Sign in with OAuth, or send a TwexAPI key as a Bearer token.

[![TwexAPI MCP connector](https://glama.ai/mcp/connectors/io.twexapi/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.twexapi/mcp)

## Endpoint guides & pricing

- [Twitter Search API](https://twexapi.io/twitter-search-api) — keyword, hashtag, and date-range search (`~$0.15/1K`)
- [Twitter Scraper API](https://twexapi.io/twitter-scraper) & [Twitter Followers API](https://twexapi.io/twitter-followers-api) — timelines, profiles, replies, and follower exports (`~$0.05/1K`)
- [X MCP Server Guide](https://twexapi.io/twitter-mcp-server) & [twitterapi.io vs TwexAPI](https://twexapi.io/compare/twitterapi-io-vs-twexapi)

## View locally

Open `index.html` in a browser.

For a local HTTP server, run:

```bash
npm run serve
```

Then visit `http://localhost:4173`.

## Verify

No dependencies are required. The test suite uses Node's built-in test runner:

```bash
npm test
```

The tests check the page structure, required TwexAPI content, responsive CSS hooks, JavaScript interactions, README guidance, and that examples do not include real credentials.

## Project files

- `index.html` - single-page developer docs and showcase.
- `styles.css` - responsive layout and visual design.
- `script.js` - copy buttons, mobile navigation, and active section highlighting.
- `tests/` - static verification tests.
