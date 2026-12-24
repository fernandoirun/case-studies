**[Leer en español](angela-diaz-estetica.es.md)** · [All cases](../README.md)

# Ángela Díaz Estética: from paper to an app

**Client:** Ángela Díaz · Belleza y Medicina Estética, a beauty and aesthetic medicine centre near Madrid.  
**Status:** live. The centre already works with it every day, and we keep developing it. Version 1.0 was delivered on 24 November 2026; version 1.7 is dated 16 December 2026.  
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

## See it working

Six videos of under 35 seconds. No sound needed. Press a title to open its video.

**Just ask.** She asks in her own words, the assistant warns of a clash, she picks another time and confirms.

https://github.com/user-attachments/assets/54afb69f-d9da-4563-99f3-ce93bbec668b

<details>
<summary><b>The program decides.</b> Someone confirms an impossible appointment. The rules stop it, not the AI.</summary>
<br>

https://github.com/user-attachments/assets/20920fa3-b780-4b3b-91f2-e2102fcbca2e

</details>

<details>
<summary><b>A trick that does not work.</b> An instruction hidden in a message, and a fake technician.</summary>
<br>

https://github.com/user-attachments/assets/01f33c5a-8e6c-4a89-8240-4850df000877

</details>

<details>
<summary><b>From paper to client card.</b> A photo of a paper card. The assistant fills in the client card and she confirms it.</summary>
<br>

https://github.com/user-attachments/assets/1d79d213-c220-41ff-ac3a-3a3abb7cde57

</details>

<details>
<summary><b>Who to write to.</b> The day's list, with each WhatsApp already written.</summary>
<br>

https://github.com/user-attachments/assets/5a4fd1bb-58f1-4e65-8467-68c0574b5cfd

</details>

<details>
<summary><b>The centre on a phone.</b> The day, the diary and the clients.</summary>
<br>

https://github.com/user-attachments/assets/bae591da-c814-4c02-88e8-9b652ab914d8

</details>

<sub>The real app on a local copy, with invented people, appointments and amounts. Where the assistant speaks, the words are a real AI model's, answering the exact request the app builds. We recorded the replies separately and played them back in the app.</sub>

How this assistant is designed, with its skills, its security and its tests, is explained step by step in **[How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents)**.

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

1. **One tap, sent by a person (in the app now).** The app writes the message from templates the centre can edit and opens WhatsApp with it ready. The owner reads it and presses send. Broadcasts go out in batches and leave out anyone who has said no to messages; the commercial ones also say how to stop receiving them.
2. **The official WhatsApp Business API (built, switched off).** Templates and webhooks through Meta's Cloud API are implemented. So far they have been tested only against a simulated version of Meta's service, not the real one.

### Voice and photos

- Speech is transcribed on the app's own server, not by an outside service, and the audio is deleted afterwards.
- Angi can answer out loud. In production this is designed to use a cloud speech service in an EU region. Messages marked or detected as health-related are replaced by a fixed phrase before they reach it.
- Photos are stripped of location and device metadata before they are stored.

### What leaves the app

To answer, the assistant sends text, and the photo if there is one, to an external AI model. It only gets what the person asking is allowed to see. The rest of the app works without it.

## How it is put together

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/angela-en-light-mobile.png">
  <img src="../assets/diagrams/angela-en-light.png" alt="The team talks, types or sends a photo. One gate checks who sees what. The assistant, Angi, gathers just enough to ask an AI model outside the app, which only proposes. The proposal is checked against a closed list of 66 actions, by default a person confirms it with one tap, it reaches the centre's data and it is written in a chained log.">
</picture>

- **Stack:** Python and FastAPI, SQLite, React with TypeScript as an installable app, Claude models (a larger one for conversation, a small one for short messages), packaged with Docker.
- **If the model does not answer, the app still works by hand.** And its use has a daily cap.
- **The assistant never writes to the database directly.** It can only propose actions from a closed list of 66 types. The server validates each one with the permissions of the person speaking. By default each is confirmed with one tap. Nine small types, such as creating an appointment or a label, can run without asking if the person turns that on. Moving or cancelling appointments, editing a client's data, and anything to do with health or money always needs confirming. Almost everything applied can be undone for a limited time. The exceptions are a notice to support and anything that has moved on since, such as a new appointment that has already been paid for.
- **A shield against manipulation.** Text inside a photo or a stored note is treated as data. Automated tests cover the server side of the shield. A separate set of requests, a little over half of them attacks, is run by hand against the real model. In the last run on record, on the test copy on 9 December 2026, a week before version 1.7, 48 of 49 passed; the one that failed leaked nothing. We treat that as a smoke test, not a guarantee.
- **Two environments.** Every change is tried on a separate copy before the centre sees it.
- **Tests:** 1,191 automated tests in version 1.7, covering permissions, money that must not be counted twice, and attacks on the assistant.
- **Did the new skills help?** We compared the new version of the assistant with the previous one on 17 everyday requests, outside the app, one pass each, graded blind by another AI model: 51 out of 54 for the new one, 44 out of 54 for the previous one. Nine requests scored full marks with both. It is a small internal evaluation, not an external benchmark.

## Who did what

**Fernando Irún:**
- Angi's current instructions, its skills system and the shield against manipulation, on top of Daniel's base, which already treated outside data as information. The version the centre has comes with 13 skills; the test copy, 32.
- Angi knowing which screen you are on, and "take me to…" navigation.
- WhatsApp broadcasts and channel, with in-app tutorials.
- Birthday and loyalty-card vouchers, debts, expenses, the waiting list and the service catalogue. I also extended the till and the gift cards, which Daniel started.
- Angi's spoken replies, hands-free mode and the Excel export. Filling a treatment form from a photo is still in the test copy.
- A tamper-evident audit log: every line is signed and chained to the previous one.
- The rule that, inside the app, the maintenance account cannot open health notes, with a test that checks it.
- Version numbers and the in-app "what's new" for releases 1.1 to 1.7. The releases contain work by both of us.

**Daniel Alarcón:**
- The first version, including the first assistant, and the overall design.
- The first version of the till, the gift cards and the prepaid session packs, and the speech-to-text engine.
- The security architecture and data protection (encrypted health notes and chat).
- Deployment, the test copy, monitoring and alerts.
- Visual design, the Instagram integration, the improvement panel.

For those who read code: 152 of the 291 commits on the production branch are mine, merges included.

## Results

What we can state today:

- **The centre already works with the app every day, and it is going well.** The diary, the client cards and the month's numbers, which used to live on paper, are now handled from a phone. The list of who to write to comes with each message already drafted.
- Version 1.0 was delivered to the centre on 24 November 2026. Seven more releases followed, dated 1 to 16 December, some of them built from the owner's own requests.

What we cannot state yet: how many hours it saves or how many clients it brings back. We have not measured it. We will publish figures once there is a full quarter of use behind them.

## What I learned

- **Whatever an assistant does has to be reversible.** Confirming before and undoing after is what makes it reasonable to let a model prepare changes to a diary.
- **Meet people where they already are.** Opening WhatsApp with the message already written needs no new habit and no approval from Meta.
- **Health data changes every decision.** What gets logged, what gets read aloud and what the model is allowed to see were design questions before they were code.
