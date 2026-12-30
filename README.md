**[Leer en español](README.es.md)**

# Case studies

Real projects from [Legium](https://legium.studio), the automation studio I founded with [Daniel Alarcón](https://github.com/DAJA24). We take the repetitive work a small business does every week and build software that prepares it for them. There is more about us in **[Legium: how we work](cases/legium.md)**.

Each case covers the problem, what we built, how it is put together (with a diagram for the apps), what I did and what Daniel did, and the results we have so far.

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

There are also videos, [six of the beauty centre](cases/angela-diaz-estetica.md#see-it-working) and [four of the electrical installer](cases/maxwell.md#see-it-working), each under 35 seconds. No sound needed. The way the agents are designed is in [How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents).

## Code and data

Client code belongs to the clients and stays private. The app screens are the real ones, taken on local copies filled with invented people, companies and amounts. Only legium.studio is shown as published.

When a case gives a measurement, it also says how we took it. If we have not measured something yet, the case says so.

Maxwell and Ángela Díaz Estética agreed to appear here by name. The other client is described without identifying them.

## Public code

The client work is private, but these repositories of mine are public:

- [husk](https://github.com/fernandoirun/husk): a minimal agent kernel with a sandbox, safety caps and an audit trail.
- [husksec](https://github.com/fernandoirun/husksec): an agent for authorised security testing, built on husk, whose scanners only run against the targets listed in a file.
- [self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack): the pattern from these cases, where the agent prepares and a person approves, built as a whole service, with n8n, Postgres, backups and alerts. One command brings it up.
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent): a small tested demo of that same pattern.

## How we work

1. We sit with the people who do the work. The first thing we hand over is a written map of what their week is like.
2. We automate the repeated part. The assistant prepares the work, and a person confirms it and can undo it. Only small things may run without asking, and only if that person turns it on.
3. We handle emails, photos and documents from outside as data, not as instructions. The model can still be fooled some day, so we limit what it can do.
4. We ship small versions, each with a number and a "what's new" the client can read.

Contact: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio
