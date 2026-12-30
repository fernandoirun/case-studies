**[Leer en español](angela-diaz-estetica.es.md)** · [All cases](../README.md)

# Ángela Díaz Estética: an app for a beauty centre

Ángela Díaz · Belleza y Medicina Estética is a centre near Madrid that ran on paper when we started. Daniel Alarcón and I, Fernando Irún, make their app at [Legium](legium.md). It's for the team's phones and it has an assistant called Angi. The centre uses it every day and we're still working on it.

Version 1.0 was delivered on 24 November 2026. Seven more releases came after 1.0, some of them because of things the owner asked for. We haven't measured yet how many hours it saves.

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

<sub>Screens from a local copy, with invented people, appointments and amounts. The model's reply in the assistant screenshot is a fixed test answer.</sub>

## See it working

Six videos, all under 35 seconds, no sound needed. In this one she asks in her own words, the assistant warns her about a clash, and she picks another time and confirms.

https://github.com/user-attachments/assets/54afb69f-d9da-4563-99f3-ce93bbec668b

<details>
<summary>Someone confirms an impossible appointment and the program's rules stop it.</summary>
<br>

https://github.com/user-attachments/assets/20920fa3-b780-4b3b-91f2-e2102fcbca2e

</details>

<details>
<summary>Two attempts to fool it, one with an instruction hidden in a message and one with a fake technician.</summary>
<br>

https://github.com/user-attachments/assets/01f33c5a-8e6c-4a89-8240-4850df000877

</details>

<details>
<summary>Angi copies a paper client card from a photo, and she confirms it.</summary>
<br>

https://github.com/user-attachments/assets/1d79d213-c220-41ff-ac3a-3a3abb7cde57

</details>

<details>
<summary>Who to write to today, with each WhatsApp already written.</summary>
<br>

https://github.com/user-attachments/assets/5a4fd1bb-58f1-4e65-8467-68c0574b5cfd

</details>

<details>
<summary>The day, the diary and the clients on a phone.</summary>
<br>

https://github.com/user-attachments/assets/bae591da-c814-4c02-88e8-9b652ab914d8

</details>

<sub>The real app on a local copy, with invented data. Angi's replies come from a real AI model and were recorded separately.</sub>

## The clients who said they'd call

When it was time to book the next session clients said "I'll call you". Most of them never did, and nobody had time to chase them. Now they're in a list with the WhatsApp message already written for each one, and there's another list for people who are due to come back. The centre was already on WhatsApp Business and we left it there, the app only opens it with the message ready and the owner reads it and presses send. When a message goes to a lot of people, anyone who said no is skipped.

Then there's the diary, by person and by treatment room, that warns you when two appointments clash, a card for each client with the health notes encrypted, session packs, vouchers, expenses and the numbers of the month. The till, the debts and the waiting list are built but switched off, we wanted to start with fewer screens.

## Angi

Angi is the pine cone with glasses in the screenshots. You type, talk or send a photo, and if you say "move Marta to Thursday at five" it prepares the change and you confirm it with one tap. A few small things, like creating an appointment, can go without asking if you turn that on. Moving or cancelling one always needs the tap, and so does editing a client's data or anything with money or health. Almost everything can be undone for a while.

One day its eyes kept closing while I was using the app. It looked tired and we changed it, and now it falls asleep if nobody touches anything for three minutes.

The voice took longer. The first ones sounded like robots, and we ruled out generating it on the Raspberry Pi because the Spanish sounded like a machine. We nearly went with Azure, and a week later I picked a voice that runs right there, on the Pi. If it recognises something about health in a message, it says a fixed sentence and doesn't read it aloud.

The audio of what you dictate stays on the app's server and then it's deleted. The answers do come from an AI model outside the app, which gets the text, the photo if there is one, and only what the person asking is allowed to see.

## Inside

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/angela-en-light-mobile.png">
  <img src="../assets/diagrams/angela-en-light.png" alt="A request from the team goes through the permissions, Angi asks an outside AI model, and the proposal is checked and confirmed with one tap before it reaches the centre's data.">
</picture>

Python with FastAPI, SQLite, React with TypeScript and Claude models, in Docker. Angi doesn't write to the database, it picks from a closed list of actions and the server checks the permissions of the person asking. If the model is down the app still works.

Version 1.7 has 1,191 automated tests. We also run 49 requests against the real model, a bit more than half of them attacks. It's a quick check that finds mistakes, it doesn't prove the assistant is safe. On 9 December 2026, before version 1.7 and on the test copy, 48 passed and the one that failed leaked nothing. The design is explained in [How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents).

## Who did what

**Fernando Irún**
- Angi's current instructions, its skills and the shield against manipulation. They sit on top of Daniel's base, which already treated outside data as information.
- Angi knowing which screen you're on, and taking you to another one.
- Spoken replies, hands-free mode and the Excel export.
- WhatsApp broadcasts and channel, with tutorials.
- Birthday and loyalty-card vouchers, debts, expenses, the waiting list and the service catalogue. Daniel started the till and the gift cards and I extended them.
- The activity log. Each line is signed and tied to the one before, so it shows if anyone has touched one, and part of what you need to check it is kept outside the database.
- The rule that the maintenance account can't open health notes from the app.
- Version numbers and "what's new" for releases 1.1 to 1.7, which contain work by both of us.

**Daniel Alarcón**
- The first version, with the first assistant, and the overall design.
- The first version of the till, the gift cards and the session packs, and the speech-to-text engine.
- The security architecture and data protection, with health notes and chat encrypted.
- Deployment, the test copy, monitoring and alerts.
- Visual design, the Instagram integration and the improvement panel.

On 16 December 2026, 152 of the 291 commits on the production branch carried my name, merges included.
