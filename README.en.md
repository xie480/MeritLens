<h1 align="center">MeritLens</h1>

<p align="center">
  <strong>Make informed purchasing decisions.</strong><br>
  A product research and buying-decision skill for AI agents
</p>

<p align="center"><a href="README.md">简体中文</a> · English</p>

---

Looking at a product but unsure whether something better exists at the same price? MeritLens starts with your needs, checks the exact model, independent tests, negative feedback and product lifecycle, and explains its recommendation. Mainland China is the default market.

## Capabilities

| Use case | What MeritLens does |
| --- | --- |
| Product research | Verify specifications, tests, long-term drawbacks and service risks |
| Within-brand selection | Compare versions, generations and the value of upgrades |
| Same-price alternatives | Discover competing brands and comparable products |
| Needs-based selection | Apply hard budget and compatibility constraints before preferences |
| Risk screening | Prioritize recent, follow-up and negative feedback; distinguish anecdotes from widespread risks |
| Upgrade decisions | Consider support, maintenance expenses and whether to wait |

Includes [category research guides](references/categories/general.md), [purchase profile rules](references/profile.md), [lifecycle assessment](references/evaluation.md) and [cross-skill handoffs](references/integrations.md).

## Quick start

Place this repository where an Agent Skills-compatible host can read it, or ask an agent to follow [SKILL.md](SKILL.md) directly. No separate server, web crawler or database service is required. The skill instructions are in Chinese.

```text
Follow MeritLens SKILL.md: I commute by bus, dislike sealed ear tips,
and have a CNY 1,400 budget including delivery.
Which AirPods 4 version should I choose? Consider other brands too.
```

The agent should verify budget limits, exact models and competing products, cross-checking brand documentation, independent reviews, public communities, complaints and regulator information. It must mark unverified prices or safety claims and may advise waiting.

[View the public research example →](tests/public/airpods.md)

## Data and integration

- By default, no preferences are saved. Explicitly confirmed long-term preferences can be stored in a private JSON file outside the repository. The format does not provide built-in encryption or synchronization.
- Finora budget summaries and GiftMuse gift requirements can be used with consent, without importing full financial or relationship records. No automatic connection is provided.
- Research depends on the host's web access and uses only public or authorized material. No live price aggregation, automatic transactions or bypassing access restrictions.

## Verification

```bash
python -B -X utf8 -m unittest discover -s tests -v
```

Static checks cover routing, core rules and sample isolation. [Synthetic cases](tests/synthetic/cases.md) and a public research example are also included. Static checks do not validate live access, model behavior or real profile persistence.
