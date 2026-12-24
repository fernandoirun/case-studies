**[Leer en español](purchasing-desk.es.md)** · [All cases](../README.md)

# A purchasing desk for a school department

**Client:** the head of a department at a vocational school. Described here without identifying the person or the school.  
**Status:** in use.  
**Team:** built by Daniel Alarcón. Fernando Irún contributed early automation experiments.

<p>
  <img src="../assets/purchasing-desk/orders.png" align="top" width="540" alt="Every purchase with its seven steps, who asked for it and what comes next">
  <img src="../assets/purchasing-desk/orders-mobile.png" align="top" width="155" alt="The same list on a phone">
</p>

<p>
  <img src="../assets/purchasing-desk/today.png" align="top" width="345" alt="The start page: today, this week and the drafts waiting">
  <img src="../assets/purchasing-desk/inbox.png" align="top" width="345" alt="The inbox: what each email asks for and the draft prepared">
</p>

<sub>The app's real screens, run without its server and fed with invented teachers, suppliers and purchases. The names of the department and the user have been replaced too.</sub>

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
- **Drafts first, sent by a person.** The assistant prepares the reply or the quote request as a real draft in the mailbox. It goes out only when the department head presses Send, and the app first checks that it is exactly the draft they read.
- **Order sheets filled in** from the request and the chosen offer.
- **One spreadsheet per school year** where every item carries a code (request and line), so each box can be traced back to the teacher who asked.
- **Dictation** for notes and replies.

## How it is put together

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/purchasing-en-light-mobile.png">
  <img src="../assets/diagrams/purchasing-en-light.png" alt="An email arrives in the mailbox. The model sorts it: which purchase, which step. The year's sheet keeps one code per item. The model prepares an email draft or an order sheet. The department head reads it and presses Send. The program checks it is the same draft that was read and the email goes out.">
</picture>

- **Stack:** Python with its own small web server, Claude as the model, Whisper for dictation, nightly backups.
- **History:** it started as a chain of n8n flows with a chat bot, and its core moved to a Python web app once the process was clear.
- **Guardrail:** the assistant writes drafts and fills in documents. Sending is always a button pressed by a person.
- **Checked against planted instructions.** In October 2026 one prompt-injection test was run on the real mail triage, and it did not follow the planted instructions. One test is not proof of immunity.
- **The user can ask for changes to the app.** The assistant works on a separate copy and the change waits for approval. Protected parts, such as sending mail, need Daniel.

## Who did what

**Daniel Alarcón** designed and built it.

**Fernando Irún** built some of the early n8n flows while we were working out how to automate the process. The application is Daniel's, which is why this case is here as Legium's work rather than mine.

## Results

It is in use. We have not measured time saved, so we do not quote a figure.

## What I learned

- **Start with flows, finish with code.** Visual automation tools are a fast way to discover the process. Once it is known, a small purpose-built app is easier to trust and maintain.
- **Traceability is the feature.** The code on every line of the spreadsheet matters more to the user than anything the model writes.
