**[Leer en español](nexo.es.md)** · [All cases](../README.md)

# Nexo: Legium's own back office

**Client:** ourselves. Nexo is the internal app Legium runs on.  
**Status:** in daily use.  
**Team:** designed and built mainly by Daniel Alarcón. Fernando Irún built two features, one of them not merged yet, and later fixes to the app lock and the voice demos.

<p>
  <img src="../assets/nexo/project.png" align="top" width="345" alt="A client project and its eight stages">
  <img src="../assets/nexo/site-check.png" align="top" width="345" alt="The checklist a website goes through before review">
</p>

<sub>The real application on a local copy filled with invented clients and projects.</sub>

## The problem

A small studio with several clients loses things in the gaps: a decision made on a call, a client email that needs an answer, what each of us did yesterday. We wanted one place that holds every client project and follows the same method each time.

## What it does

- **Projects per client**, each with stages and checks, following Legium's method.
- **Capture from the phone**: a note, a voice memo, a photo or a document goes straight into the right project. Voice is transcribed on our own server.
- **Decisions, tasks and incidents**, with changes that need a person's authorisation.
- **A security standard**: a written minimum that client systems are reviewed against.
- **An internal assistant** that answers questions about a project and cites where each answer comes from.
- **Clients and inbox** (a small CRM).

## What I built

### Daily summary

<p>
  <img src="../assets/nexo/daily-summary.png" align="top" width="700" alt="The daily summary: what was done today and what is suggested for tomorrow, most urgent first">
</p>

One screen that answers "where are we?": what was done today across projects, what is waiting on someone, and suggested next steps for tomorrow, including client follow-ups from the CRM. Backend, page and tests. Nobody fills it in: it is built from what the app already records. Past days keep a snapshot of what was pending then. A later feature, the live team activity feed, reuses part of it.

### Email replies prepared by the assistant

Nexo is designed to check the mailbox every 15 minutes and read only the emails under one label. For each one the assistant picks one of 23 reply templates, fills it in from the project's context and shows the draft. A person reads it and presses "Yes, send". If a placeholder is still empty, the server refuses to send.

This feature is built, with tests, on its own branch. It is not merged yet: the main version has moved on and the branch needs updating first.

The same idea, rebuilt from scratch as a public demo you can run: [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

### Fixes to the app lock and the voice demos

The fingerprint and face sign-in, the app lock and the voice demos already existed, and Daniel built the demos. In December 2026 I worked on two problems:

- **The lock interrupted running work.** For accounts that turn the lock on, coming back after a short absence asks for fingerprint, face or a code again, but work already running can continue for a limited time. The server enforces the limits, not only the screen.
- **The voice agent sometimes went quiet.** In 2 of 12 test calls to one role in a demo, the model ended its turn without speaking or acting. The server now detects that and prompts it to answer, with a limit. In that demo, if the agent says "noted" without saving, the server saves the answer itself. Both cases have tests.

## How it is put together

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/nexo-en-light-mobile.png">
  <img src="../assets/diagrams/nexo-en-light.png" alt="Daniel and Fernando sign in with two factors to a web app. An API serves projects, decisions, tasks and clients from a database with full-text search and daily backups. The assistant uses only the tools it needs, asks an AI model to write the answer and cites its sources. A daily summary and the notifications say what is waiting for someone.">
</picture>

- **Stack:** Python and FastAPI, SQLite, React with TypeScript, Claude models for the assistant, Gemini Live for the live voice demos, Docker.
- **Tests:** more than 1,700 backend test functions across the whole project (counted in the code, December 2026).

## Who did what

**Daniel Alarcón** is the main author: the architecture, the method, the assistant, the publishing pipeline and most of the features.

**Fernando Irún:** the daily summary, the prepared email replies (not merged yet) and the lock and voice fixes, with their documentation. 10 of the 1,121 commits in the main version carry my name. It is a small part of a large project, and it is the part described in detail above.

## What I learned

- **Build your own tools with the same rules you sell.** Human approval before anything is sent applies to us too.
- **Contributing to someone else's large codebase is its own discipline.** Read first, follow the existing patterns, bring tests.
