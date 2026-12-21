**[Leer en español](maxwell.es.md)** · [All cases](../README.md)

# Maxwell: an electrical installer's technical office

**Client:** MAXWELL, S.L., a family electrical installation company in Madrid, working since 1974. Legium's first client.
**Status:** in production. The diagram tool has run since July 2026 and the full web app since September 2026.
**Team:** built and led by Daniel Alarcón. Fernando Irún on product and the commercial side.

## The problem

Behind every electrical job there is an office doing the same things again and again:

- A quote typed up from notes and price lists.
- Legalisation paperwork for each installation (technical design reports and installation certificates).
- Single-line diagrams sketched by hand on site, then redrawn cleanly, one by one.
- Yearly low-voltage maintenance visits that someone has to remember.

It is skilled work wrapped in hours of retyping.

## What we built

"Obras Maxwell", a web app for the whole office.

- **Jobs, quotes and clients** in one place, with the documents and photos of each job.
- **Procedures and legalisation**: the paperwork for each installation, prepared from the job's data.
- **Yearly maintenance** for low-voltage installations, with its own calendar.
- **Roles**: Management, Office and Site each see what they need.
- **An assistant** that does office tasks at the press of a button and corrects diagrams.
- **Sketch to diagram.** A photo of a hand-drawn single-line diagram comes back as a clean drawing (PDF and DXF) in the company's own format, learned from about 530 of its official drawings. It takes around three minutes, and a person approves it before it goes to the client.

## How it is put together

```
 web app (Management · Office · Site)
        │
        ▼
 ┌──────────────────────┐      ┌────────────────────────┐
 │ web                  │◄────►│ worker                 │
 │ jobs · quotes ·      │      │ runs the assistant's   │
 │ paperwork · roles    │      │ tasks and the diagram  │
 └──────────────────────┘      │ engine                 │
                               └───────────┬────────────┘
                                           │ closed network
                                           ▼
                               allow-list proxy ──► language model
```

- **Stack:** Python, a diagram engine built on PyMuPDF, Docker Compose on a single server, Claude as the main model with a second engine that can be selected from the admin screen.
- **The assistant runs in a closed network.** It can only reach the internet through a proxy with a fixed list of destinations, and web searches pass through a filter for personal data.
- **Tests:** 3,056 automated tests as of November 2026, plus a 25-case regression set for the diagram engine.
- **A security and usability audit** in September 2026 produced 40 findings, all fixed.

## Who did what

**Daniel Alarcón** designed and built the application: the web app, the diagram engine, the infrastructure and the security work.

**Fernando Irún:**
- Joined once the project was under way, first learning the client's process and the codebase.
- Product input on the quoting workflow.
- The commercial proposal to offer the yearly-maintenance module to other installers: plan, one-page offer and pricing tool.

## Results

What we can state today:

- The office works on the app every day, and it replaced the previous desktop program in September 2026.
- A hand sketch becomes a clean diagram in about three minutes of machine time, reviewed by a person.
- On mobile, pages load about 24% faster after the November 2026 optimisation (measured before and after on the same pages).

What we cannot state yet: total hours saved per week. We have not measured it, so we do not quote a figure.

## What I learned

- **The first client teaches the method.** How we interview, map the week and ship in small versions all comes from this project.
- **Domain format matters more than model quality.** The diagrams were accepted because they look exactly like the company's own drawings.
- **Being the second person on a project is a skill.** Reading the code and the client before proposing changes saved us from fixing what was not broken.
