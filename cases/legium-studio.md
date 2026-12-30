**[Leer en español](legium-studio.es.md)** · [All cases](../README.md)

# legium.studio: the public website

[legium.studio](https://legium.studio) is our own site. Daniel Alarcón designed and built most of it. My part (I'm Fernando Irún) was getting it found, on search engines and also on AI assistants, because more and more people ask one of those instead.

<p>
  <img src="../assets/legium-studio/home.png" align="top" width="520" alt="Home page: do what only you can do, Legium does the rest">
  <img src="../assets/legium-studio/home-mobile.png" align="top" width="150" alt="The home page on a phone">
</p>

<p>
  <img src="../assets/legium-studio/how-we-work.png" align="top" width="520" alt="How we work, in four steps">
</p>

<sub>The public site as it was on 22 December 2026.</sub>

## My part

I wrote the first version of 19 pages, 10 by trade (plumbing, clinics, restaurants...) and 9 by question, on Daniel's page template. The trade pages start from what that owner says on the phone, and if we have no project in a trade, the page only says that it can be done. Later Daniel reworked them, with an animated example in each header and interactive comparisons. The first version of "What we do" and "Questions" is mine too, and so is the beauty-centre page.

For search engines, every page in the sitemap has structured data (JSON-LD), generated from one company file, and there's an IndexNow script that we run after a release to tell them what changed. They can still take a while. AI assistants have `/llms.txt`, a plain summary of the site.

To see how they describe us there's a list of 12 questions that we ask in a logged-out browser. So far we've only repeated some of them. We write down the failures too.

## Daniel's part

The design, the animated scenes, the publish script with its safety checks, the contact form, the rework of the trade and question pages, and most of the code.

## Inside

It's a static site with no framework and no npm, only HTML, CSS and plain JavaScript, on Cloudflare Pages. The content is in JSON and small Python scripts generate the pages and check them before release. It's too early for traffic figures.
