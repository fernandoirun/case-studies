**[Leer en español](purchasing-desk.es.md)** · [All cases](../README.md)

# A purchasing desk for a school department

**Client:** the head of a department at a vocational school. Described here without identifying the person or the school.
**Status:** in use.
**Team:** built by Daniel Alarcón. Fernando Irún contributed early automation experiments.

## The problem

A department head buys the materials every teacher needs for class, on top of teaching. Each purchase is a small chain:

1. A teacher asks for material by email.
2. Quotes are requested from suppliers.
3. The cheapest valid offer is chosen.
4. The school administrator approves it.
5. The order is placed.
6. The delivery note is checked against the order.
7. The material reaches the teacher who asked for it.

Dozens of these run in parallel through one inbox. The usual failure is simple: three weeks later a box arrives and nobody remembers who it was for.

## What we built

A mail desk with an assistant.

- **The inbox, sorted.** Each email is classified by which purchase and which step it belongs to.
- **Drafts, never sends.** The assistant prepares the reply or the quote request and leaves it as a draft. The department head reads it and sends it.
- **Order sheets filled in** from the request and the chosen offer.
- **One spreadsheet per school year** where every item carries a code (request and line), so each box can be traced back to the teacher who asked.
- **Dictation** for notes and replies.

## How it is put together

```
 mailbox ──► classify ──► which purchase? which step?
                               │
                               ▼
                 draft reply / order sheet / spreadsheet row
                               │
                               ▼
                 the department head reviews and sends
```

- **Stack:** Python with its own small web server, Claude as the model, Whisper for dictation, nightly backups.
- **History:** it started as a chain of n8n flows with a chat bot, and moved to a single web app once the process was clear.
- **Guardrail:** the assistant has no permission to send mail or place orders. It writes drafts and fills in documents.

## Who did what

**Daniel Alarcón** designed and built it.

**Fernando Irún** built some of the early n8n flows while we were working out how to automate the process. None of that code is in the current version, which is why this case is here as Legium's work rather than mine.

## Results

It is in use. We have not measured time saved, so we do not quote a figure.

## What I learned

- **Start with flows, finish with code.** Visual automation tools are a fast way to discover the process. Once it is known, a small purpose-built app is easier to trust and maintain.
- **Traceability is the feature.** The code on every line of the spreadsheet matters more to the user than anything the model writes.
