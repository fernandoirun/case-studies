**[Leer en español](nexo.es.md)** · [All cases](../README.md)

# Nexo: Legium's own back office

We use Nexo every day to run [Legium](legium.md). All our client projects are there, and it helps us not to lose a decision made on a call or an email that needs an answer. You can send a note, a voice memo or a photo from the phone and it goes to the right project, and there's an assistant that answers questions about a project and says where each answer comes from. Some changes wait until a person authorises them.

Daniel Alarcón is the main author. The architecture, the method, the assistant, the publishing pipeline and most of the features are his. I'm Fernando Irún, and I made the daily summary, the email replies (not merged yet) and the lock and voice fixes. On 18 December 2026, 10 of the 1,121 commits in the main version carried my name, not counting the email replies.

<p>
  <img src="../assets/nexo/project.png" align="top" width="345" alt="A client project and its eight stages">
  <img src="../assets/nexo/site-check.png" align="top" width="345" alt="The checklist a website goes through before review">
</p>

<sub>The real application on a local copy, with invented clients and projects.</sub>

## Daily summary

<p>
  <img src="../assets/nexo/daily-summary.png" align="top" width="700" alt="The daily summary: what was done today and what is suggested for tomorrow, most urgent first">
</p>

What was done today, what is waiting on someone and what is suggested for tomorrow. I did the backend, the page and the tests. It uses what Nexo already records and we don't have to fill anything in, and if you open a past day you see what was pending then.

## Email replies

Nexo is designed to check the mailbox every 15 minutes and read only the emails under one label. The assistant picks one of 23 templates, fills it in from the project and shows the draft, and a person reads it and presses "Yes, send". If a placeholder is still empty, the server refuses to send.

It's built and tested, but it's still on its own branch. The main version has moved on and we have to update the branch before merging it. I rebuilt the same idea from scratch as a public demo, [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

## The lock and the voice

In December 2026 the app lock was stopping work that was still running. Now when you come back it asks for your fingerprint, face or a code again, but the running work can go on for a limited time.

The voice demos are Daniel's, and in one of them the agent sometimes went quiet. In 2 of 12 test calls to one role, the model ended its turn without speaking or doing anything. The server detects that now and asks it to answer, a limited number of times. It could also say "noted" without saving, and in that case the server saves the answer. Both voice fixes have a test.

## Inside

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/nexo-en-light-mobile.png">
  <img src="../assets/diagrams/nexo-en-light.png" alt="Daniel and Fernando sign in with two factors to a web app, with an API, a database, an assistant that cites its sources and a daily summary.">
</picture>

Python and FastAPI, SQLite, React with TypeScript, Docker. Claude models for the assistant and Gemini Live for the voice demos. The whole project had more than 1,700 backend test functions in December 2026.
