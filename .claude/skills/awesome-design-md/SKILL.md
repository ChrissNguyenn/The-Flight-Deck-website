---
name: awesome-design-md
description: Library of 84 ready-made DESIGN.md design systems (colors, type, spacing, components) analysed from real brand websites such as Apple, Stripe, Linear, Airbnb and SpaceX. Use when the user wants a page to look like a known brand, asks for a design reference or DESIGN.md, or needs a starting design system to adapt.
license: MIT
---

# Awesome DESIGN.md

A curated set of DESIGN.md files from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
(MIT, see `LICENSE`). Each file is a plain-markdown design system extracted from a real website:
YAML front matter with tokens (colors, typography, radii, spacing) followed by prose rules for
layout, components, imagery and do/don't guidance.

## How to use

1. Pick the reference that fits the brief. If the user names a brand, use that folder. If they
   describe a mood ("calm premium", "dark developer tool", "bold automotive"), skim the
   `description:` line of a few candidates with
   `grep -h '^description:' <skill>/design-md/*/DESIGN.md` and pick the closest.
2. Read `<skill>/design-md/<brand>/DESIGN.md` in full before building.
3. Adapt, don't clone: borrow the structure, rhythm and token logic, but keep the project's own
   brand name, logo, copy, imagery and colours. Never reproduce another company's logo or
   trademarked assets.
4. To give the project its own design system, write a new `DESIGN.md` at the project root that
   follows the same format, with the project's own tokens.

The per-brand `README.md` files only point to previews on getdesign.md.

## Available references

`1win`, `airbnb`, `airtable`, `aljazeera`, `apple`, `binance`, `bmw`, `bmw-m`, `bugatti`, `cal`, `claude`, `clay`, `clickhouse`, `cohere`, `coinbase`, `composio`, `cursor`, `dell-1996`, `dji`, `elevenlabs`, `expo`, `ferrari`, `figma`, `framer`, `hashicorp`, `hp`, `ibm`, `intercom`, `jobright`, `kraken`, `lamborghini`, `linear.app`, `lovable`, `mastercard`, `mercury`, `meta`, `minimax`, `mintlify`, `miro`, `mistral.ai`, `mongodb`, `mydealz`, `nerdwallet`, `nike`, `nintendo-2001`, `notion`, `nvidia`, `ollama`, `opencode.ai`, `oracle`, `oura`, `pinterest`, `playstation`, `posthog`, `raycast`, `renault`, `replicate`, `resend`, `revolut`, `runwayml`, `sanity`, `sap`, `sentry`, `shopify`, `slack`, `spacex`, `spotify`, `starbucks`, `stripe`, `supabase`, `superhuman`, `tesla`, `theverge`, `together.ai`, `uber`, `vercel`, `vodafone`, `voltagent`, `warp`, `webflow`, `wired`, `wise`, `x.ai`, `zapier`
