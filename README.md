# xPrice plugin for Claude

Compare prices across online stores in Romania and Italy from a conversation with Claude: find where a product is cheapest, check whether a discount is real against the product's price history and browse verified deals with coupon codes.

This is the plugin for [xPrice](https://xprice.app), a price tracking service. No account or sign-in is needed.

## What it does

Ask in your own words, in any language:

- "Is this a good price?" followed by a product link, for example an LG OLED TV on PC Garage
- "Where are the OnePlus Nord Buds 4 Stellar Black earbuds cheapest and is there a coupon code?"
- "Can I get this cheaper at another store?" followed by a product link
- "Show me the best electronics deals in Romania today"

Claude answers with current prices per store, the price history behind them and links to the stores.

## What is in the plugin

| Part | What it is for |
|---|---|
| `skills/compare-prices` | Finding a product and comparing what each store charges |
| `skills/check-price-history` | Judging a price or a discount against the recorded prices |
| `skills/find-deals` | Current verified price drops and coupon codes |
| `.mcp.json` | The xPrice connector, a remote MCP server at `https://mcp.xprice.app/claude` |

The connector has five read-only tools: `search_products`, `get_product`, `get_price_history`, `get_deals` and `list_deal_categories`. The skills tell Claude when to use which and how to present the result.

The plugin contains no code. It runs nothing on your computer, installs nothing and has no hooks.

## What data it sends

When Claude uses a tool, the tool's arguments are sent to `mcp.xprice.app`:

- the product name you are looking for, or the product link you pasted
- the country (`ro` or `it`), a deal category, a number of results and a number of days

Nothing else from your conversation is sent and the plugin does not read your files, your memory or your other chats. xPrice does not receive your name, your email address or your Claude account. Requests are counted per tool for rate limiting and service statistics.

The plugin sends data to no service other than `mcp.xprice.app`.

## Links and coupons

Every product comes with two links:

- a link to its page on xPrice, with the full price history and all stores
- a link to the offer at the store, which passes through `xprice.app/out/`

The store links can be affiliate links: xPrice may earn a commission from the store when you buy after following one, at no cost to you. This does not change the order of the results, which is by price.

Coupon codes are collected from the stores and from affiliate networks. A code is only shown with an offer of the store it works at.

## Coverage

Online stores in Romania (prices in RON) and Italy (prices in EUR). Prices are the ones xPrice last recorded for each store; each offer carries the date it was checked. A store's own page is the final word on its price and stock.

## Install

Add the plugin from the Claude directory, then connect the xPrice connector when Claude asks for it.

To try it from a copy of this repository in Claude Code:

```
claude --plugin-dir ./xprice-plugin
```

## Support

- Website: https://xprice.app
- Privacy policy: https://xprice.app/en/politica-de-confidentialitate/
- Questions and problems: https://xprice.app/en/contact/ or contact@xprice.ro

## License

MIT. See [LICENSE](LICENSE).
