**[Leer en español](legium-studio.es.md)** · [All cases](../README.md)

# legium.studio: the public website

**Site:** [legium.studio](https://legium.studio)  
**Status:** live.  
**Team:** designed and built mainly by Daniel Alarcón. Fernando Irún worked on being found: the search and AI-assistant layer, and the first version of the service, trade and question pages.

<p>
  <img src="../assets/legium-studio/home.png" align="top" width="520" alt="Home page: do what only you can do, Legium does the rest">
  <img src="../assets/legium-studio/home-mobile.png" align="top" width="150" alt="The home page on a phone">
</p>

<p>
  <img src="../assets/legium-studio/how-we-work.png" align="top" width="520" alt="How we work, in four steps">
</p>

<sub>The public site as it was on 22 December 2026.</sub>

## The problem

A new studio has no reputation yet. The owner of a small business who lands on the site wants to know quickly if it's for someone like them. And first they have to find it, more and more often by asking an AI assistant instead of a search engine.

## The site

A static site, made so that people ask for a visit.

- Small animated scenes that show the work being done.
- The text is in plain language, written for the person who runs the business.
- It uses no framework and no npm. Small Python scripts generate the service, trade and question pages, assemble the published folder and check it before release.

## My part

- Structured data (JSON-LD) on every page listed in the sitemap, generated from one company file, so search engines understand what Legium is, where it works and what it offers.
- `/llms.txt`, a plain summary of the site for AI assistants, so that when someone asks one about automation for small businesses in Madrid, it has accurate material to quote.
- Sitemap dates and an IndexNow script, run by hand after a release, to tell search engines what changed. They may still take a while to index it.
- The "What we do" and "Questions" pages, which answer what owners ask before they call.
- 19 pages, 10 by trade and 9 by question (renovations, plumbing, clinics, workshops, restaurants and more). I wrote the first version and its sources. Daniel then reworked them: an animated example in each header, less repetition, and interactive comparisons. Where we have no project in a trade, the page only says that it can be done.
- The beauty-centre page, added separately on 10 December 2026.
- A repeatable check of how search engines and AI assistants describe us, with 12 fixed questions asked by hand in a logged-out browser. The first were asked before the search pages went live, and part of the list was repeated two days later. We write down the failures too.

## How it is put together

- **Stack:** HTML, CSS and plain JavaScript, Python scripts using only the standard library, page content in JSON, hosted on Cloudflare Pages.

## Who did what

**Daniel Alarcón:** the design, the animated scenes, the publish script with its safety checks, the contact form, the rework of the trade and question pages, and most of the site's code.

**Fernando Irún:** the search and AI-assistant layer (structured data, llms.txt, sitemap dates, IndexNow) and the first version of the service, trade and question pages, built on Daniel's page template.

## Results

The pages are live, but it is too early to give traffic or enquiry figures.

## Conclusions

The question an owner asks matters more than the keyword, so each trade page starts from what that owner says on the phone.

Showing up in AI assistants takes time. It helps to describe yourself clearly to a model, but that isn't enough, so we also check by hand how they describe us.
