**[Leer en español](README.es.md)**

# Case studies

Real projects from [Legium](https://legium.studio), the automation studio I co-founded with [Daniel Alarcón](https://github.com/DAJA24). We take the repetitive work a small business does every week and build the software that does it, with a person always in charge of the final decision.

Each case covers the problem, what we built, how it is put together, what I did and what Daniel did, and what we can and cannot yet say about results.

| Case | Sector | Status | My role |
|---|---|---|---|
| [Ángela Díaz Estética](cases/angela-diaz-estetica.md) | Beauty and aesthetic medicine clinic | In use, still in development | Co-developer: assistant, WhatsApp, voice replies, releases |
| [Maxwell](cases/maxwell.md) | Electrical installer, technical office | In production since July 2026 | Maintenance quoting, documentation and commercial side |
| [Purchasing desk for a school department](cases/purchasing-desk.md) | Vocational school | In use | Legium project; I built early automation flows |
| [Nexo, Legium's own back office](cases/nexo.md) | Internal tool | In daily use | Daily summary, prepared email replies (not merged yet), fixes to the app lock and voice demos |
| [legium.studio](cases/legium-studio.md) | Public website | Live | Search and AI-assistant visibility, first version of the trade pages |

<p>
  <a href="cases/maxwell.md"><img src="assets/maxwell/sketch-to-plan.png" align="top" width="345" alt="Maxwell: a hand sketch turned into a clean electrical diagram"></a>
  <a href="cases/purchasing-desk.md"><img src="assets/purchasing-desk/orders.png" align="top" width="295" alt="Purchasing desk: every purchase with its seven steps"></a>
</p>

<p>
  <a href="cases/nexo.md"><img src="assets/nexo/daily-summary.png" align="top" width="310" alt="Nexo: the daily summary"></a>
  <a href="cases/legium-studio.md"><img src="assets/legium-studio/home.png" align="top" width="295" alt="legium.studio: the home page"></a>
  <a href="cases/angela-diaz-estetica.md"><img src="assets/angela-diaz-estetica/today-mobile.png" align="top" width="86" alt="Ángela Díaz Estética: the day on a phone"></a>
</p>

## What you will not find here

- **Client code.** It belongs to the clients and stays private.
- **Real data.** The app screens are the real ones, taken on local copies filled with invented people, companies and amounts. Only legium.studio is shown as published.
- **Invented numbers.** Where we have a measurement, it is cited with how it was taken. Where we do not have one yet, the case says so.

Maxwell and Ángela Díaz Estética agreed to appear here by name. The other client is described without identifying them.

## Code you can read

The client work is private, so these are the public repositories that show how I write and think:

- [husk](https://github.com/fernandoirun/husk): a minimal agent kernel with a sandbox, safety caps and an audit trail.
- [husksec](https://github.com/fernandoirun/husksec): a security layer on husk where scope is the authorisation boundary.
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent): the "agent prepares, a person approves" pattern from the cases below, as a small tested demo.

## The pattern behind every case

1. **Sit with the people who do the work.** The first deliverable is a written map of how the week actually goes.
2. **Automate the repeated part, keep the judgement human.** The assistant prepares; a person confirms, and can undo.
3. **Treat everything from outside as untrusted.** Emails, photos and documents are data for the model, never instructions to it.
4. **Ship small versions.** Each release has a number and a "what's new" the client can read.

Contact: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio
