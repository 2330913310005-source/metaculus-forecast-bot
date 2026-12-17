# Setup: your Metaculus forecasting bot

This repo is the official Metaculus bot template with a few changes:

- **Stronger models by default** (via OpenRouter): Claude Sonnet 5.5 writes the
  forecasts, Perplexity Sonar Pro searches the news, Claude Haiku 5.5 does the
  cheap parsing. The template's own defaults are older GPT-4o models.
- **Switches seasons on its own.** A daily workflow upgrades `forecasting-tools`,
  which is where Metaculus publishes the new tournament IDs. When Spring 2027
  opens, the bot moves to it without you doing anything.
- **Settings without code.** Models, ensemble size and tournament IDs can be
  changed as GitHub repository Variables (list below).
- **Metaculus Cup run is off by default** to save money. Turn it on with a
  variable if you want it.

The bot runs every 20 minutes on GitHub Actions, forecasts each new question in
the FutureEval bot tournament and MiniBench once, and skips questions it already
did.

## What you need to do (about 15 minutes, once)

1. **Make a Metaculus account** at https://www.metaculus.com, then create a
   **bot account and token** at https://www.metaculus.com/futureeval/participate/
2. **Fill in the participation form** (3 required questions; required before
   your bot's forecasts count, and it is also where you apply for free LLM
   credits): https://forms.gle/aQdYMq9Pisrf1v7d8
3. **Get an OpenRouter API key** at https://openrouter.ai/keys and add some
   credit (see costs below), unless the free credits from step 2 arrive first.
4. **Add two secrets to this repo**: Settings → Secrets and variables → Actions
   → *New repository secret*
   - `METACULUS_TOKEN` — the bot token from step 1
   - `OPENROUTER_API_KEY` — the key from step 3
5. **Turn on Actions**: open the *Actions* tab and click
   *I understand my workflows, go ahead and enable them*.
6. **Test it**: Actions → *Test Bot* → *Run workflow*. It forecasts on the
   practice tournament (no prizes, nothing counts). After 3–5 minutes, check
   it worked: on Metaculus go to Settings → My Forecasting Bots → *Switch to bot
   account*, then open https://www.metaculus.com/tournament/bot-testing-area/

That's it. The *Forecast on new AI tournament questions* workflow then runs by
itself.

## What it costs

Entry is free. You pay only for the AI model calls. A rough estimate with the
default settings is about **$0.10–0.15 per question**, so roughly
**$80–130 per four-month season** (about 300–400 tournament questions plus about
60 MiniBench questions every two weeks). This is an estimate, not a measured
number: check your spending on https://openrouter.ai/activity after the first
few days.

To spend less, set the variable `BOT_PREDICTIONS_PER_QUESTION` to `3` (default
is 5), or set `BOT_MAIN_MODEL` to a cheaper model.

To stop the bot: Actions → *Forecast on new AI tournament questions* → `...`
(top right) → *Disable workflow*.

## Optional settings (repository Variables)

Settings → Secrets and variables → Actions → *Variables* tab → *New repository
variable*. Leave any of them unset to keep the default.

| Variable | Default | What it does |
|---|---|---|
| `BOT_MAIN_MODEL` | `openrouter/anthropic/claude-sonnet-5.5` | Model that writes each forecast |
| `BOT_RESEARCHER_MODEL` | `openrouter/perplexity/sonar-pro` | Web-search model for news. Also accepts `asknews/news-summaries`, `keenable` or `no_research` |
| `BOT_CHEAP_MODEL` | `openrouter/anthropic/claude-haiku-5.5` | Summarising and parsing |
| `BOT_PREDICTIONS_PER_QUESTION` | `5` | How many forecasts are averaged per question |
| `AIB_TOURNAMENT_ID` | from forecasting-tools | Force a specific seasonal tournament |
| `MINIBENCH_TOURNAMENT_ID` | from forecasting-tools | Force a specific MiniBench |
| `METACULUS_CUP_ENABLED` | off | `true` runs the bot on the Metaculus Cup every 2 days |
| `REVIEW_BOT_ENABLED` | off | `true` runs a weekly free score review of resolved questions |

Model names are OpenRouter IDs with `openrouter/` in front; the full list is at
https://openrouter.ai/models

## Prizes

Prizes are paid to you, the person behind the bot account, after each season
ends. Metaculus contacts winners for payment details. Check the current season's
rules on its tournament page before relying on a payout.
