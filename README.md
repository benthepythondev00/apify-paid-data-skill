# Apify paid data skill

Give an agent a source and a question. It picks one of 988 public Apify Actors from `benthepythondev`, checks its current input schema and prepares a JSON request for review. The free preview works without credentials.

## Install

```sh
npx skills add benthepythondev00/apify-paid-data-skill --skill apify-paid-data
```

For manual installation, copy the complete [apify-paid-data folder](skills/apify-paid-data) into your agent's skills directory. The package contains Markdown and two JSON catalogs.

## Find a source

Search by site name or task. For example, from the repository root, use `jq` to find Actors that return reviews.

```sh
jq -r '.[] | select((.actor + " " + .name) | test("reviews"; "i")) | [.actor, (.pricingModel // "PAY_PER_EVENT"), .store] | @tsv' skills/apify-paid-data/references/*.json
```

- [978 pay-per-event Actors](skills/apify-paid-data/references/catalog.json) include a `post` URL for an optional x402 run.
- [10 Actors with no Actor fee](skills/apify-paid-data/references/free.json) are marked `FREE`. [Apify platform usage](https://docs.apify.com/actors/monetize) may still cost money. These entries support previews and link to Apify for execution.

Prices change. For example, [WoRMS](https://apify.com/benthepythondev/worms-marine-species-scraper) is scheduled to switch to pay per event on December 14, 2026 at 08:53:54 UTC. Check current prices before every run.

## Try a preview

> Use apify-paid-data to preview a Zumper search for up to five rentals in Austin, Texas, at $1,800 per month or less. Show the input, price model and store link. Stop before sending the search.

The agent should select [Zumper Rental Scraper](https://apify.com/benthepythondev/zumper-rental-scraper), check the live schema and propose a search with `locations: ["austin-tx"]`, `maxPrice: 1800` and `maxListings: 5`. A preview returns a plan without fetching listings.

## Costs and access

The skill is free. The publisher of this skill offers the listed paid Actors. An optional paid run through the skill requires explicit approval and a compatible x402 client on Base. The catalog uses a USD 1 run ceiling. A payment channel can require a larger deposit. Review the [Apify payment details](https://agi.apify.com/) and the Actor's current store pricing before approving a run.

The [instructions](skills/apify-paid-data/SKILL.md) cover validation and result retrieval. On December 13, 2026, we checked each public listing, active pricing model and default build input schema. Each paid route returned an unsigned HTTP 402 challenge. No Actor was run during these checks. Results and coverage can vary.
