**[Leer en español](maxwell.es.md)** · [All cases](../README.md)

# Maxwell: an electrical installer's technical office

MAXWELL, S.L. is a family company in Madrid that has done electrical installations since 1974, and they were [Legium](legium.md)'s first client. Daniel Alarcón leads the project and he designed and built their application, with the diagram engine, the infrastructure and the security. I'm Fernando Irún. I joined when it was already under way, and I work on maintenance quotes, documentation and the commercial side.

The office has used the diagram tool since July 2026 and the full app since September, when we froze our older Windows version. It gets improvements most weeks.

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

<sub>The real application on a local copy, with an invented company (“Instalaciones Ejemplo”) and invented clients, jobs and amounts. The sketch is a sample and the tax number on the form is covered.</sub>

## See it working

A sketch turned into a clean diagram, with every doubt flagged. There are three more below, all under 35 seconds and with no need for sound.

https://github.com/user-attachments/assets/04d386de-d31b-4504-8f9e-cb839e2be62e

<details>
<summary>A voice note from the site becomes a draft quote, with the prices to check.</summary>
<br>

https://github.com/user-attachments/assets/9cf15592-19df-42c2-a9a7-26fd37ce7b48

</details>

<details>
<summary>The official forms, filled in, and where each figure comes from.</summary>
<br>

https://github.com/user-attachments/assets/7a2e4450-7431-43cd-b082-edae1cdd2b91

</details>

<details>
<summary>The yearly inspection point by point, and the logbook made from the notes of the visit.</summary>
<br>

https://github.com/user-attachments/assets/c829db66-779b-4713-917b-e6aa80f38109

</details>

<sub>The real app on a local copy, with an invented company, people and jobs. No AI model runs live in these videos. The AI's part was prepared beforehand, and you can't see how long it takes or how often it's right.</sub>

## The diagrams

Single-line diagrams are sketched by hand on site, and then somebody had to redraw them, one by one. Now you take a photo of the sketch and you get a clean diagram back, in PDF and DXF. When we measured it, with an earlier model, one took about three minutes. A person approves it before it's sent, and it's a draft until the client's office accepts it.

It follows the format of the company's roughly 530 official drawings and uses exact geometry from their CAD files, and the office can review it like any other of their drawings. I think that matters as much as the model. Which part of this is the AI and which part is the program is in the [first chapter of my guide](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/1-anatomy.md).

## The rest of the office

Quotes were typed up from notes and price lists, and the yearly maintenance visits depended on somebody remembering them. Now jobs, quotes and clients are in one place with the documents and photos of each job, the certification papers are prepared from that data, and maintenance has its own calendar. Management, Office and Site each see what they need. There's an assistant too, for office tasks and for correcting diagrams.

## Inside

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/maxwell-en-light-mobile.png">
  <img src="../assets/diagrams/maxwell-en-light.png" alt="A sketch arrives from the site in the web app, the model reads it, the diagram engine draws it and a person approves it before the PDF and DXF go out.">
</picture>

Python, Docker, our own diagram engine, and Claude as the main model. The assistant only reaches the internet through a control that checks searches for personal data, and it starts with a short list of tools. If a diagram fails because of the infrastructure, it waits in a queue until a small request shows that the service is back. In November 2026 it had 3,056 automated tests.

## My part

First I learned the client's process and read the code, and that saved us from changing things that worked. Then I helped develop and document the quotes for low-voltage maintenance contracts, including a prototype that works out the yearly price from the floors, electrical panels and homes in a building, and I prepared the plan and the one-page offer for yearly maintenance.

I also followed the planned reform of the Spanish low-voltage regulation (REBT). The draft would require a maintenance contract in more buildings, but it isn't in force yet.
