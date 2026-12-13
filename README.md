# Apify paid data skill

Give an agent a source and a question. It picks one of 97 public Apify Actors from `benthepythondev`, checks its current input schema and prepares a JSON request for review. The free preview works without credentials.

## Install

```sh
npx skills add benthepythondev00/apify-paid-data-skill --skill apify-paid-data
```

For manual installation, copy the complete [apify-paid-data folder](skills/apify-paid-data) into your agent's skills directory. The package contains Markdown and a [JSON catalog](skills/apify-paid-data/references/catalog.json).

## Try a preview

> Use apify-paid-data to preview a Zumper search for up to five rentals in Austin, Texas, at $1,800 per month or less. Show the input, price model and store link. Stop before sending the search.

The agent should select [Zumper Rental Scraper](https://apify.com/benthepythondev/zumper-rental-scraper), check the live schema and propose a search with `locations: ["austin-tx"]`, `maxPrice: 1800` and `maxListings: 5`. A preview returns a plan without fetching listings.

## Costs and access

The skill is free. The publisher of this skill offers the listed paid Actors. An optional run requires explicit approval and a compatible x402 client on Base. The catalog uses a USD 1 run ceiling. A payment channel can require a larger deposit. Review the [Apify payment details](https://agi.apify.com/) and the Actor's current store pricing before approving a run.

The [instructions](skills/apify-paid-data/SKILL.md) cover validation and result retrieval. The catalog was checked on 2026-12-13 against public listings, default builds and unsigned HTTP 402 challenges. These checks do not establish paid run success or data coverage.
