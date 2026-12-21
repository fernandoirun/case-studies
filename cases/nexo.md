**[Leer en español](nexo.es.md)** · [All cases](../README.md)

# Nexo: Legium's own back office

**Client:** ourselves. Nexo is the internal app Legium runs on.
**Status:** in daily use.
**Team:** designed and built mainly by Daniel Alarcón. Fernando Irún built two features.

## The problem

A two-person studio with several clients loses things in the gaps: a decision made on a call, a client email that needs an answer, what each of us did yesterday. We wanted one place that holds every client project and follows the same method each time.

## What it does

- **Projects per client**, each with stages and checks, following Legium's method.
- **Capture from the phone**: a note, a voice memo, a photo or a document goes straight into the right project. Voice is transcribed on our own server.
- **Decisions, tasks and incidents**, with changes that need a person's authorisation.
- **A security standard per project**: a checklist every client deployment is scored against.
- **An internal assistant** that answers questions about a project and cites where each answer comes from.
- **Clients and inbox** (a small CRM).

## The two features I built

### Daily summary

One screen that answers "where are we?": what was done today across projects, what is waiting on someone, and suggested next steps for tomorrow, including client follow-ups from the CRM. Backend, page and tests.

### Email replies prepared by the assistant

When a client email arrives, Nexo picks one of 23 reply templates, fills it in from the project's context, and shows the draft. A person reads it and presses "Yes, send". Nothing goes out otherwise.

This feature is finished and tested on its own branch, and is in review before it joins the main version.

The same idea, rebuilt from scratch as a public demo you can run: [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

## How it is put together

```
 phone / desktop (installable web app, two-factor sign-in)
        │
        ▼
 API ──► database with full-text search (daily backups)
  │
  ├──► assistant (tools scoped per question, answers cite sources)
  └──► notifications
```

- **Stack:** Python and FastAPI, SQLite, React with TypeScript, Claude models, Docker.
- **Tests:** more than 1,500 automated backend tests.

## Who did what

**Daniel Alarcón** is the main author: the architecture, the method, the assistant, the publishing pipeline and most of the features.

**Fernando Irún:** the daily summary and the prepared email replies, plus their documentation. By commit count that is a small part of a large project, and it is the part described in detail above.

## What I learned

- **Build your own tools with the same rules you sell.** Human approval before anything is sent applies to us too.
- **Contributing to someone else's large codebase is its own discipline.** Read first, follow the existing patterns, bring tests.
