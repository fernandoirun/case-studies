**[Leer en español](angela-diaz-estetica.es.md)** · [All cases](../README.md)

# Ángela Díaz Estética: from paper to an app

**Client:** Ángela Díaz · Belleza y Medicina Estética, a beauty and aesthetic medicine centre near Madrid.  
**Status:** in use at the centre, and still in development. Version 1.0 was delivered on 24 November 2026; version 1.7 is dated 16 December 2026.  
**Team:** Fernando Irún and Daniel Alarcón (Legium).

<p>
  <img src="../assets/angela-diaz-estetica/today-mobile.png" width="230" alt="Today screen: next appointments and the to-do list">
  <img src="../assets/angela-diaz-estetica/assistant-done-mobile.png" width="230" alt="The assistant after a confirmed action, with undo on each step">
  <img src="../assets/angela-diaz-estetica/follow-up-call-back-mobile.png" width="230" alt="Follow-up for a client who said she would call, with the WhatsApp message written">
  <img src="../assets/angela-diaz-estetica/agenda-mobile.png" width="230" alt="Diary for the day, one column per person">
</p>

<p>
  <img src="../assets/angela-diaz-estetica/metrics-desktop.png" width="700" alt="The numbers: money by month">
  <img src="../assets/angela-diaz-estetica/agenda-week-desktop.png" width="700" alt="Week view of the diary on desktop">
</p>

<sub>Screens from a local copy filled with invented people, appointments and amounts. In the assistant screenshot the model's reply is a fixed test response; validating the action, confirming it and undoing it are the app's real behaviour.</sub>

## The problem

When we started, the centre ran on paper: the diary, the client cards and everything in between.

- Finding a free slot or a client's history meant searching by hand.
- Clients who said "I'll call you" to book their next session mostly never did, and nobody had the time to chase them.
- There was no quick way to see how the month had gone.
- The owner is at her best face to face with clients. Every minute on admin is a minute away from that.

## What we built

An installable web app designed for the team's phones, with an assistant called Angi.

- **Diary** per person and per treatment room, with blocks, closed days, a waiting list and clash warnings.
- **Client cards** with tags and treatment history. Health notes are encrypted.
- **Till**, prepaid session packs, vouchers, gift cards, debts and expenses. The till, the debts list and the waiting list are built but switched off in the default production setup, to start with fewer screens.
- **"The numbers"**: income and clients per period, how full the diary is, clients who came back, and a PDF report.
- **Follow-up**: two lists, "due to come back" and "said they'd call". Each entry comes with a WhatsApp message already written. The app does not prepare two "come back" reminders for the same client within seven days.
- **Angi, the assistant.** You can type, talk or send a photo. "Move Marta to Thursday at five", or a photo of a paper client card, becomes a prepared action.

### WhatsApp, two ways

The centre already lived on WhatsApp Business, so the app works with it rather than around it.

1. **One tap, sent by a person (in the app now).** The app writes the message from templates the centre can edit and opens WhatsApp with it ready. The owner reads it and presses send. Broadcasts go out in batches.
2. **The official WhatsApp Business API (built, switched off).** Templates and webhooks through Meta's Cloud API are implemented. So far they have been tested only against a simulated version of Meta's service, not the real one.

### Voice and photos

- Speech is transcribed on the app's own server, not by an outside service, and the audio is deleted afterwards.
- Angi can answer out loud. In production this is designed to use a cloud speech service in an EU region. Messages marked or detected as health-related are replaced by a fixed phrase before they reach it. The assistant's text itself is processed by an external AI model.
- Photos are stripped of location and device metadata before they are stored.

## How it is put together

```
 phone (installable web app)
        │
        ▼
 ┌────────────────────────────────────────────┐
 │ API                                         │
 │  one permissions gate: who sees what        │
 │  diary · clients · till · numbers           │
 │                                             │
 │  Angi ──► proposes an action from a         │
 │           closed list ──► person confirms   │
 │                           (and can undo)    │
 └───────┬───────────────────────┬─────────────┘
         │                       │
   database (health        language model
   notes encrypted)        (daily cap; the app
                           keeps working by hand
                           if the model is down)
```

- **Stack:** Python and FastAPI, SQLite, React with TypeScript as an installable app, Claude models (a larger one for conversation, a small one for short messages), packaged with Docker.
- **The assistant never writes to the database directly.** It can only propose actions from a closed list of 66 types. The server validates each one with the permissions of the person speaking. By default each is confirmed with one tap. Nine small types, such as creating an appointment or a label, can run without asking if the person turns that on. Moving or cancelling appointments, editing a client's data, health and money always ask first. Applied actions can be undone for a limited time, except a notice to support.
- **A shield against manipulation.** Text inside a photo or a client message is treated as data. Automated tests cover the server side of the shield. A separate set of 33 attack prompts is run by hand against the real model; all 33 passed in pre-production on 9 December 2026. We treat that as a smoke test, not a guarantee.
- **Two environments.** A pre-production copy with invented data is where every change is tried before the centre sees it.
- **Tests:** around 950 automated tests, covering permissions, money that must not be counted twice, and attacks on the assistant.

## Who did what

**Fernando Irún** (308 of the 540 commits across all branches; 152 of 291 on the production branch, merges included):
- Angi's redesigned prompt, its skills system and the manipulation shield. The production version has 13 skills; 17 more were added in pre-production on 9 December.
- Angi knowing which screen you are on, and "take me to…" navigation.
- WhatsApp broadcasts and channel, with in-app tutorials.
- Birthday and loyalty-card vouchers, debts, expenses, the waiting list and the service catalogue. I also extended the till and the gift cards, which Daniel started.
- Angi's spoken replies, hands-free mode and the Excel export. Filling a treatment form from a photo is in pre-production.
- A tamper-evident audit log: every line is signed and chained to the previous one, and the chain is checked every night.
- The rule that Legium's own administrator account cannot see health data, with a test that checks it.
- Version numbers and the in-app "what's new" for releases 1.1 to 1.7. The releases contain work by both of us.

**Daniel Alarcón:**
- The first version, including the first assistant, and the overall design.
- The first version of the till, the gift cards and the prepaid session packs, and the speech-to-text engine.
- The security architecture and data protection (encrypted health notes and chat).
- Deployment, the pre-production environment, monitoring and alerts.
- Visual design, the Instagram integration, the improvement panel.

## Results

What we can state today:

- Version 1.0 was delivered to the centre on 24 November 2026. Seven more releases followed, dated 1 to 16 December, some of them built from the owner's own requests.
- In pre-production, we compared the assistant with and without the new skills on 17 everyday requests, one pass each, graded blind by another AI model: 51 out of 54 with them, 44 out of 54 without. Nine requests scored full marks both ways. It is a small internal evaluation, not an external benchmark.

What we cannot state yet: hours saved, clients recovered or how much the team uses it. We will publish figures once there is a full quarter of real use behind them.

## What I learned

- **An assistant has to be undoable.** Confirming before and undoing after is what makes it reasonable to let a model prepare changes to a diary.
- **Meet people where they already are.** Opening WhatsApp with the message already written needs no new habit and no approval from Meta.
- **Health data changes every decision.** What gets logged, what gets read aloud and what the model is allowed to see were design questions before they were code.
