# MeritLens

[Simplified Chinese](README.md) | English

MeritLens helps shoppers decide what to buy, whether to upgrade, or when to wait. This local v0.1 review draft starts with mainland China unless you specify another market.

## Try it

Ask an agent with access to this repository to follow [SKILL.md](SKILL.md). The instructions and reference guides are in Chinese.

> Follow SKILL.md in this directory. I commute by bus and dislike sealed ear tips. Which AirPods 4 version should I choose under CNY 1,400 including delivery? Consider other brands too.

The agent checks alternatives, separates specifications from independent measurements and complaints, and looks for recent, follow-up and negative reviews. It rules out options beyond a hard cap and can defer a decision when price or safety remains uncertain. See the [public research example](tests/public/airpods.md).

You can also investigate one product, compare models within a brand, start with a use case, check recurring faults or assess an upgrade. Electronics and appliances have dedicated guides. Other categories use a general workflow.

## Data and limits

Source verification relies on the host's web access. Use permitted public pages or authorized material only. Access gaps are disclosed. No bypassing restrictions, live price aggregation, monitoring or transactions.

Preferences are off by default. An optional [profile](references/profile.md) requires explicit confirmation and a private file outside the repository. JSON is plaintext with no built-in encryption or sync. [Finora and GiftMuse](references/integrations.md) use consented summaries only, with no automatic connection.

## Verification

Run `python -B -X utf8 -m unittest discover -s tests -v` from the repository root. These standard-library checks cover routing text, key rules and sample separation. Review [synthetic prompts](tests/synthetic/cases.md) separately, then verify public claims against their original sources. Static checks cannot establish live access or recommendation quality.
