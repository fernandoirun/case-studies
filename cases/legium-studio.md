**[Leer en español](legium-studio.es.md)** · [All cases](../README.md)

# legium.studio: the public website

**Site:** [legium.studio](https://legium.studio)
**Status:** live.
**Team:** designed and built by Daniel Alarcón. Fernando Irún worked on being found: search engines, AI assistants and pages per trade.

## The problem

A new studio has no reputation yet. The owner of a small business who lands on the site has one question, "is this for someone like me?", and about ten seconds of patience. Before that, they have to find the site at all, more and more often by asking an AI assistant instead of a search engine.

## What it is

A hand-written static site with a single goal: ask for a visit.

- Small 3D scenes, one per trade, that show the work being done instead of describing it.
- Plain language, no jargon, written for the person who runs the business.
- No framework and no build step. Pages load fast and there is very little to break.

## What I did

- **Structured data** (JSON-LD) on every page, so search engines understand what Legium is, where it works and what it offers.
- **`/llms.txt`**: a plain summary of the site for AI assistants, so that when someone asks one about automation for small businesses in Madrid, it has accurate material to quote.
- **Sitemap and IndexNow**, so new pages are picked up within hours.
- **"What we do" and "Questions" pages**, answering what owners actually ask before they call.
- **19 pages by trade and by question** (electricians, beauty centres, workshops, renovations and more), each written around that trade's real week.
- **The beauty-centre page**, written and published from what we learned at Ángela Díaz Estética.

## How it is put together

- **Stack:** HTML, CSS and plain JavaScript, Three.js for the 3D scenes, models generated from scripts in Blender, a small Python build helper with no dependencies, hosted on Cloudflare Pages.

## Who did what

**Daniel Alarcón:** the design, the 3D scenes and almost all of the site's code.

**Fernando Irún:** the search and AI-assistant layer and the trade pages listed above.

## Results

The pages are live. It is too early to publish traffic or enquiry figures, so there are none here.

## What I learned

- **Write for the question, not the keyword.** Each trade page starts from what that owner says on the phone.
- **AI assistants are a new front door.** A site that explains itself clearly to a model gets described correctly to the people who ask it.
