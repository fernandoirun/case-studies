**[Leer en español](angela-diaz-estetica.es.md)** · [All cases](../README.md)

# Ángela Díaz Estética: a clinic that ran on paper

**Client:** Ángela Díaz · Belleza y Medicina Estética, a beauty and aesthetic medicine centre near Madrid.
**Status:** in production since 24 November 2026. Version 1.7 shipped on 16 December 2026.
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

The centre ran on paper: the diary, the client cards and everything in between.

- Finding a free slot or a client's history meant searching by hand.
- Clients who said "I'll call you" to book their next session mostly never did, and nobody had the time to chase them.
- There was no quick way to see how the month had gone.
- The owner is at her best face to face with clients. Every minute on admin is a minute away from that.

## What we built

An installable web app the team uses from their phones, with an assistant called Angi.

- **Diary** per person and per treatment room, with blocks, closed days, a waiting list and clash warnings.
- **Client cards** with tags and treatment history. Health notes are encrypted.
- **Till**, vouchers, gift cards, debts and expenses.
- **"The numbers"**: income and clients per period, how full the diary is, clients who came back, and a PDF report.
- **Follow-up**: two lists, "due to come back" and "said they'd call". Each entry comes with a WhatsApp message already written. The app does not prepare two "come back" reminders for the same client within seven days.
- **Angi, the assistant.** You can type, talk or send a photo. "Move Marta to Thursday at five", or a photo of a handwritten form, becomes a prepared action.

### WhatsApp, two ways

The centre already lived on WhatsApp Business, so the app works with it rather than around it.

1. **One tap, sent by a person (in use).** The app writes the message from templates the centre can edit and opens WhatsApp with it ready. The owner reads it and presses send. Broadcasts go out in batches.
2. **The official WhatsApp Business API (built, waiting for activation).** Templates and webhooks through Meta's Cloud API are implemented and switched off until the centre's business account is approved.

### Voice and photos

- Speech is transcribed on the app's own server, not by an outside service, and the audio is deleted afterwards.
- Angi can answer out loud. Anything health-related is never read aloud.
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
- **The assistant never touches the database.** It can only propose actions from a fixed list. Each one is validated, shown to the person, confirmed with one tap, and reversible.
- **A shield against manipulation.** Text inside a photo or a client message is treated as data. A battery of attack prompts runs as part of the test suite.
- **Two environments.** A pre-production copy with invented data is where every change is tried before the centre sees it.
- **Tests:** around 950 automated tests, covering permissions, money that must not be counted twice, and attacks on the assistant.

## Who did what

**Fernando Irún** (304 of the 540 commits in the app's history):
- Angi's 17 skills, the new prompt and the manipulation shield.
- Angi knowing which screen you are on, and "take me to…" navigation.
- WhatsApp broadcasts and channel, with in-app tutorials.
- Gift cards, vouchers, the till, the product catalogue.
- Voice output and Excel export. Hands-free mode and filling a form from a photo are in testing.
- Version numbers and the in-app "what's new" for releases 1.1 to 1.7.

**Daniel Alarcón:**
- The first version and the overall design.
- The security architecture and data protection (encrypted health notes and chat).
- Deployment, the pre-production environment, monitoring and alerts.
- Visual design, the Instagram integration, the improvement panel.

## Results

What we can state today:

- The centre has worked on the app since 24 November 2026, and seven versions followed in three weeks from what the team asked for.
- In a blind comparison on a fixed set of everyday requests, the current assistant scored 51 out of 54 against 44 out of 54 for the previous one. This is our own internal evaluation, not an external benchmark.

What we cannot state yet: hours saved or clients recovered. The app records returning clients and estimates time saved, and we will publish those figures once there is a full quarter of real use behind them.

## What I learned

- **An assistant earns trust by being undoable.** People started dictating to Angi once they saw that every action could be reversed.
- **Meet people where they already are.** Opening WhatsApp with the message written beat any "smarter" integration on day one.
- **Health data changes every decision.** What gets logged, what gets read aloud and what the model is allowed to see were design questions before they were code.
