**[Leer en español](purchasing-desk.es.md)** · [All cases](../README.md)

# A purchasing desk for a school department

The client is the head of a department at a vocational school (we don't say who or which one). Besides teaching, this person buys the materials for all the teachers, and everything comes in through one inbox. The usual problem is that a box arrives three weeks later and nobody remembers who asked for it.

Daniel Alarcón designed and built the app, and it's in use. I'm Fernando Irún and I only did some of the early n8n flows, when we were still working out how to automate this.

<p>
  <img src="../assets/purchasing-desk/orders.png" align="top" width="540" alt="Every purchase with its seven steps, who asked for it and what comes next">
  <img src="../assets/purchasing-desk/orders-mobile.png" align="top" width="155" alt="The same list on a phone">
</p>

<p>
  <img src="../assets/purchasing-desk/today.png" align="top" width="345" alt="The start page: today, this week and the drafts waiting">
  <img src="../assets/purchasing-desk/inbox.png" align="top" width="345" alt="The inbox: what each email asks for and the draft prepared">
</p>

<sub>The app's real screens, run without its server and with invented teachers, suppliers and purchases. The names of the department and the user are changed too.</sub>

## The seven steps

A teacher asks for something by email. Then you request quotes, choose the cheapest valid one, get it approved by the school administrator, place the order, check the delivery note and give the material to the teacher. There are dozens of these at the same time.

The app reads each email and works out which purchase it belongs to and which step it's in. The assistant leaves the reply or the quote request as a draft in the mailbox, and when the department head presses Send the app checks first that it's exactly the draft they read. It fills in the order sheets too, and notes can be dictated. Every item has a code in the spreadsheet of that school year, and with the code you know who asked for each box, which for the user matters more than anything the model writes.

The user can also ask for changes to the app. They're made on a separate copy and wait for approval, and if they touch protected parts, like sending mail, they need Daniel.

## Inside

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/purchasing-en-light-mobile.png">
  <img src="../assets/diagrams/purchasing-en-light.png" alt="An email arrives, the model sorts it and prepares a draft or an order sheet, and it goes out when the department head reads it and presses Send.">
</picture>

It started as n8n flows with a chat bot. They were quick to make and they helped us understand the process, but a small app is easier to maintain, so the core moved to Python with its own small web server. Claude is the model, Whisper does the dictation and there's a backup every night.

In October 2026 we tried once to slip instructions into the real mail triage, and it didn't follow them.
