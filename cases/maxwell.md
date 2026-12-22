**[Leer en español](maxwell.es.md)** · [All cases](../README.md)

# Maxwell: an electrical installer's technical office

**Client:** MAXWELL, S.L., a family electrical installation company in Madrid, working since 1974. Legium's first client.  
**Status:** in production. The diagram tool has run since July 2026 and the full web app since September 2026.  
**Team:** built and led by Daniel Alarcón. Fernando Irún on maintenance quoting, documentation and the commercial side.

<p>
  <img src="../assets/maxwell/sketch-to-plan.png" align="top" width="530" alt="On the right, a single-line diagram sketched by hand; on the left, the clean drawing the app made from it">
  <img src="../assets/maxwell/diagram-review-mobile.png" align="top" width="150" alt="Reviewing a diagram from a phone: approve it or ask for a correction">
</p>

<p>
  <img src="../assets/maxwell/official-form.png" align="top" width="345" alt="An official design report filled in by the app, with the list of what is done and what is missing">
  <img src="../assets/maxwell/building.png" align="top" width="345" alt="A building under yearly maintenance: next inspection date, homes, panels and price">
</p>

<p>
  <img src="../assets/maxwell/quotes.png" align="top" width="345" alt="Quotes in progress, with their status and the next call to make">
  <img src="../assets/maxwell/assistant.png" align="top" width="345" alt="The assistant open next to the list of jobs">
</p>

<sub>The real application on a local copy, with an invented company (“Instalaciones Ejemplo”) and invented clients, jobs and amounts. The tax number on the form is covered.</sub>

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
- **Sketch to diagram.** A photo of a hand-drawn single-line diagram comes back as a clean drawing (PDF and DXF). It follows the format of the company's roughly 530 official drawings and reuses exact geometry taken from the original CAD files. Generating one took about three minutes when we measured it, with an earlier model. A person approves it before it is sent, and it stays a draft until the client's office accepts it.

## How it is put together

```
 web app (Management · Office · Site)
        │
        ▼
 ┌──────────────────────┐      ┌────────────────────────┐
 │ web                  │◄────►│ worker                 │
 │ jobs · quotes ·      │      │ runs the assistant's   │
 │ paperwork · roles    │      │ tasks                  │
 └──────────▲───────────┘      └───────────┬────────────┘
            │                              │ closed network
            │ diagram records              ▼
            │                  access proxy ──► language model
 ┌──────────┴───────────┐
 │ diagram bot          │
 │ separate service on  │──► PDF + DXF ──► a person reviews it
 │ the same server      │
 └──────────────────────┘
```

- **Stack:** Python, a diagram engine built on PyMuPDF, Docker Compose on a single server, Claude as the main model with a second engine that can be selected from the admin screen.
- **The web app's assistant runs in a closed network.** It reaches the internet only through a proxy that decides access site by site, web searches pass through a filter for personal data, and the model starts with a restricted list of tools.
- **Tests:** 3,056 automated tests as of November 2026, plus a 25-case regression set for the diagram engine.
- **An internal audit** in September 2026 covered security, function, look and ease of use. Its 40 findings were fixed, and security work continues.
- **The diagram bot recovers on its own.** If a job fails because of infrastructure, it waits in a queue, and a small, cheap request checks that the service is back before an expensive one is made.

## Who did what

**Daniel Alarcón** designed and built the application: the web app, the diagram engine, the infrastructure and the security work.

**Fernando Irún:**
- Joined once the project was under way, first learning the client's process and the codebase.
- Helped develop and document the quoting side for low-voltage maintenance contracts, including a prototype that works out the yearly price from the floors, electrical panels and homes in a building.
- Followed the planned reform of Spain's low-voltage regulation (REBT). The draft would require maintenance contracts for more buildings; it is not in force yet.
- The commercial proposal to offer the yearly-maintenance module to other installers: plan and one-page offer.

## Results

What we can state today:

- The office uses the app, and it gets improvements most weeks. It took over from our own earlier Windows version, frozen in September 2026.
- A hand sketch becomes a clean diagram in minutes (about three when measured, with an earlier model), reviewed by a person.
- On mobile, pages loaded about 24% faster after the November 2026 optimisation, by our own measurement.

What we cannot state yet: total hours saved per week. We have not measured it, so we do not quote a figure.

## What I learned

- **The first client teaches the method.** How we interview, map the week and ship in small versions was shaped by this project.
- **Domain format matters more than model quality.** The diagrams were accepted because they look exactly like the company's own drawings.
- **Being the second person on a project is a skill.** Reading the code and the client before proposing changes saved us from fixing what was not broken.
