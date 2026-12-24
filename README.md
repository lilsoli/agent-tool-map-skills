# Agent Tool Map

Find APIs for a task, compare per-call prices and check the last recorded delivery outcome. The skill returns a shortlist from a public catalog snapshot. It never calls a seller or spends money.

## Try it

Review [the skill](agent-tool-map/SKILL.md) first. With Node.js installed, run the following command in your project and select your agent.

```sh
npx skills add lilsoli/agent-tool-map-skills --skill agent-tool-map
```

You can also [install from the project website](https://skills.agenttoolmap.com/) or copy the `agent-tool-map` folder into your agent's skills directory. Enable read-only HTTPS access to `agenttoolmap.com` if your client requires it. The skill needs no directory key or executable scripts.

- “Find three weather forecast APIs on Base costing at most 0.01 USDC per call. Compare providers whose last recorded purchase succeeded.”
- “帮我找能做图片文字识别的 API，比较价格、支持的网络和最近一次交付记录。”

[Preview a forecast search](https://agenttoolmap.com/api/v1/search?channel=github&q=forecast&subcategory=data.weather&payment=base&currency=USDC&max_price=0.01&delivery=delivered&exclude_testnets=true&sort=price_asc&page_size=5) · [API guide](https://agenttoolmap.com/docs) · [Privacy](https://agenttoolmap.com/about#privacy)

## What to expect

Only public keywords, filters and catalog IDs are needed. Keep secrets and private URLs out of searches. Directory queries are free. Third-party services may charge, and their prices or availability may change. Check with the provider before use.

The GitHub edition and the preview link use the fixed label `channel=github` to count requests by source. Agents may also send `X-Agent-Usage: agent`. These signals contain no user ID. Both can be omitted without affecting search.

目录查询免费，无需密钥。安装后可用中文按用途和预算查找接口。结果来自历史快照，第三方服务可能收费，使用前请向服务商确认价格和可用性。

GitHub 版本和预览链接附带固定的渠道名称，用于汇总各渠道的请求量。Agent 也可自愿声明用途。两项都不包含用户标识，均可省略。

Agent Tool Map filters, relabels, categorizes and ranks directory data from [nohumans.directory](https://nohumans.directory) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Probe and purchase records come from the source.
