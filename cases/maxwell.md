**[Leer en español](maxwell.es.md)** · [All cases](../README.md)

# Maxwell: an electrical installer's technical office

**Client:** MAXWELL, S.L., a family electrical installation company in Madrid, working since 1974. Legium's first client.  
**Status:** live and in use by the office. The diagram tool has run since July 2026 and the full web app since September 2026.  
**Team:** built and led by Daniel Alarcón. Fernando Irún on maintenance quoting, documentation and the commercial side.

<p>
  <img src="../assets/maxwell/sketch-to-plan.png" align="top" width="530" alt="On the right, a sample sketch of a single-line diagram, in the style of the ones made on site; on the left, the clean drawing">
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

<sub>The real application on a local copy, with an invented company (“Instalaciones Ejemplo”) and invented clients, jobs and amounts. The sketch is a sample made for the demo. The tax number on the form is covered.</sub>

## See it working

Four videos of under 35 seconds. No sound needed. Press a title to open its video.

**From sketch to drawing.** A sketch goes in, a clean diagram comes out, and every doubt is flagged.

https://github.com/user-attachments/assets/04d386de-d31b-4504-8f9e-cb839e2be62e

<details>
<summary><b>From voice note to quote.</b> A voice note from the site becomes a draft quote, with the prices to check.</summary>
<br>

https://github.com/user-attachments/assets/9cf15592-19df-42c2-a9a7-26fd37ce7b48

</details>

<details>
<summary><b>The official forms.</b> Filled in by the program, saying where each figure comes from.</summary>
<br>

https://github.com/user-attachments/assets/7a2e4450-7431-43cd-b082-edae1cdd2b91

</details>

<details>
<summary><b>Yearly inspections.</b> What is due, point by point, and the logbook, which the program puts together from what is written down during the visit.</summary>
<br>

https://github.com/user-attachments/assets/c829db66-779b-4713-917b-e6aa80f38109

</details>

<sub>The real app on a local copy, with an invented company, people and jobs. The sketch is a sample made for the demo, in the style of the ones that come from site. No AI model runs live in these videos: the screens and the documents come from the real app, and the AI's part was prepared beforehand. They show how people work with it, not how long it takes or how often it is right.</sub>

What the AI does here and what the program does is explained in **[How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/1-anatomy.md)**.

## The problem

Behind every electrical job there is an office doing the same things again and again:

- A quote typed up from notes and price lists.
- Certification paperwork for each installation (technical design reports and installation certificates).
- Single-line diagrams sketched by hand on site, then redrawn cleanly, one by one.
- Yearly low-voltage maintenance visits that someone has to remember.

It is skilled work wrapped in hours of retyping.

## What we built

"Obras Maxwell", a web app for the whole office.

- **Jobs, quotes and clients** in one place, with the documents and photos of each job.
- **Procedures and certification**: the paperwork for each installation, prepared from the job's data.
- **Yearly maintenance** for low-voltage installations, with its own calendar.
- **Roles**: Management, Office and Site each see what they need.
- **An assistant** that does office tasks at the press of a button and corrects diagrams.
- **Sketch to diagram.** A photo of a hand-drawn single-line diagram comes back as a clean drawing (PDF and DXF). It follows the format of the company's roughly 530 official drawings and reuses exact geometry taken from the original CAD files. Generating one took about three minutes when we measured it, with an earlier model. A person approves it before it is sent, and it stays a draft until the client's office accepts it.

## How it is put together

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/maxwell-en-light-mobile.png">
  <img src="../assets/diagrams/maxwell-en-light.png" alt="A sketch, a photo or a voice note arrives from the site in the web app. The assistant works apart, behind an access control with a limited list of tools. Sketches go to a service of their own: the AI model reads them and the diagram engine draws the exact geometry. A person settles the doubts and approves, and the diagram goes out in PDF and DXF.">
</picture>

- **Stack:** Python, our own diagram engine, Docker, and Claude as the main model.
- **The assistant is designed to reach out as little as possible.** Its internet access goes through a control, searches are checked first for personal data, and the model starts with a restricted list of tools. None of those layers is enough on its own.
- **Tests:** 3,056 automated tests as of November 2026, plus a 25-case regression set for the diagram engine.
- **Internal reviews** of security, function, look and ease of use. What they find is fixed and tested again.
- **The diagram bot recovers on its own.** If a job fails because of infrastructure, it waits in a queue, and a small, cheap request checks that the service is back before an expensive one is made.

## Who did what

**Daniel Alarcón** designed and built the application: the web app, the diagram engine, the infrastructure and the security work.

**Fernando Irún:**
- Joined once the project was under way, first learning the client's process and the codebase.
- Helped develop and document the quoting side for low-voltage maintenance contracts, including a prototype that works out the yearly price from the floors, electrical panels and homes in a building.
- Followed the planned reform of Spain's low-voltage regulation (REBT). The draft would require maintenance contracts for more buildings; it is not in force yet.
- The commercial side of the yearly maintenance module: plan and one-page offer.

## Results

What we can state today:

- **The office works with the app, and it is going well.** It gets improvements most weeks, and it took over from our own earlier Windows version, frozen in September 2026.
- A hand sketch becomes a clean diagram in minutes (about three when measured, with an earlier model), reviewed by a person.
- On mobile, pages loaded about 24% faster after the November 2026 optimisation, by our own measurement.

What we cannot state yet: total hours saved per week. We have not measured it, so we do not quote a figure.

## What I learned

- **The first client teaches the method.** How we interview, map the week and ship in small versions was shaped by this project.
- **Format matters as much as the model.** The diagrams follow the style of the company's own drawings, so the office can review them without learning anything new.
- **Being the second person on a project is a skill.** Reading the code and the client before proposing changes saved us from fixing what was not broken.
