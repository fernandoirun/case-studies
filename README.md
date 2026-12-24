**[Leer en español](README.es.md)**

# Case studies

Real projects from [Legium](https://legium.studio), the automation studio I founded with [Daniel Alarcón](https://github.com/DAJA24). We take the repetitive work a small business does every week and build the software that prepares it, with a person deciding on everything that matters. **[What Legium is and how we work](cases/legium.md)**.

Each case covers the problem, what we built, how it is put together (with a diagram for the apps), what I did and what Daniel did, and what we can and cannot yet say about results.

- **[Ángela Díaz Estética](cases/angela-diaz-estetica.md)**. Beauty and aesthetic medicine centre. In daily use, and we keep developing it. Built together with Daniel. *My part:* the assistant, WhatsApp, spoken replies and releases.
- **[Maxwell](cases/maxwell.md)**. Electrical installer, technical office. In use since July 2026. *My part:* maintenance quoting, documentation and commercial side.
- **[Purchasing desk for a school department](cases/purchasing-desk.md)**. Vocational school. In use. *My part:* some of the early automation flows.
- **[Nexo, Legium's own back office](cases/nexo.md)**. Internal tool. In daily use. *My part:* daily summary, prepared email replies (not merged yet), fixes to the app lock and voice demos.
- **[legium.studio](cases/legium-studio.md)**. Public website. Live. *My part:* search and AI-assistant visibility, first version of the trade pages.

<p>
  <a href="cases/maxwell.md"><img src="assets/maxwell/sketch-to-plan.png" align="top" width="345" alt="Maxwell: a sample sketch turned into a clean electrical diagram"></a>
  <a href="cases/purchasing-desk.md"><img src="assets/purchasing-desk/orders.png" align="top" width="295" alt="Purchasing desk: every purchase with its seven steps"></a>
</p>

<p>
  <a href="cases/nexo.md"><img src="assets/nexo/daily-summary.png" align="top" width="310" alt="Nexo: the daily summary"></a>
  <a href="cases/legium-studio.md"><img src="assets/legium-studio/home.png" align="top" width="295" alt="legium.studio: the home page"></a>
  <a href="cases/angela-diaz-estetica.md"><img src="assets/angela-diaz-estetica/today-mobile.png" align="top" width="86" alt="Ángela Díaz Estética: the day on a phone"></a>
</p>

**Videos:** [six of the beauty centre](cases/angela-diaz-estetica.md#see-it-working) and [four of the electrical installer](cases/maxwell.md#see-it-working), each under 35 seconds. No sound needed. **How the agents are designed:** [How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents).

## What you will not find here

- **Client code.** It belongs to the clients and stays private.
- **Real data.** The app screens are the real ones, taken on local copies filled with invented people, companies and amounts. Only legium.studio is shown as published.
- **Invented numbers.** Where we have a measurement, it is cited with how it was taken. Where we do not have one yet, the case says so.

Maxwell and Ángela Díaz Estética agreed to appear here by name. The other client is described without identifying them.

## Code you can read

The client work is private, so these are the public repositories that show how I write and think:

- [husk](https://github.com/fernandoirun/husk): a minimal agent kernel with a sandbox, safety caps and an audit trail.
- [husksec](https://github.com/fernandoirun/husksec): a security layer on husk where scope is the authorisation boundary.
- [self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack): the same pattern built as a whole service, with n8n, Postgres, backups and alerts. One command brings it up.
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent): the "agent prepares, a person approves" pattern from these cases, as a small tested demo.

## The pattern behind every case

1. **Sit with the people who do the work.** The first deliverable is a written map of how the week actually goes.
2. **Automate the repeated part, keep the judgement human.** The assistant prepares; a person confirms, and can undo. Only small things may run without asking, and only if that person turns it on.
3. **Treat everything from outside as untrusted.** We handle emails, photos and documents as data, not instructions, and design for the day the model gets fooled.
4. **Ship small versions.** Each release has a number and a "what's new" the client can read.

Contact: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio
