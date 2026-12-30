**[Leer en español](legium.es.md)** · [All cases](../README.md)

# Legium: how we work

[Legium](https://legium.studio) is an automation studio in Madrid. Two people, [Daniel Alarcón](https://github.com/DAJA24) and [Fernando Irún](https://github.com/fernandoirun), since 2026.

We take on the work nobody wants to do, so that the company has more time for its business and its customers. We do it with custom software, for things like quotes that have to be copied out in the evening, the list of who to call back or the email with the invoice that has to go to three people.

## Clients

We work with small businesses where the paperwork falls on somebody who has another job: the installer, the beauty centre, the person who runs a department. They don't need to know about technology. We ask them to tell us how their week goes.

## Steps and price

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/legium-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/legium-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/legium-en-light-mobile.png">
  <img src="../assets/diagrams/legium-en-light.png" alt="Four steps. We visit, for free, and you get the notes. We sort it out: a trial with your data, you choose which task we start with, and you get a written plan with price and dates. We test it with you before it goes live. It runs, your team knows how to use it, and we keep checking it. If you are not convinced at any step, we stop there.">
</picture>

- The visit is free and commits you to nothing.
- The price is fixed before we start. Half at the start, half on delivery.
- If a better AI comes out later, we test it with your work and, if it suits you, we swap it in.

## Rules

1. The assistant only prepares things. Sending, ordering, charging or touching health data waits for a person to say yes.
2. The application still works by hand if the AI fails.
3. We don't trust what comes from outside. An email or a photo can contain a false instruction, and sooner or later one will get through, so the assistant can't do anything important without permission.
4. If we don't know something or haven't measured it, the case says so.

The guide [How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents) explains how we do this in the software.

## Who does what

**Daniel** designs the architecture and has written most of the code: the Maxwell office, the diagram engine, the purchasing desk, and most of our own back office and this studio's website.

**Fernando** works on the beauty centre's assistant (its instructions, skills, spoken replies and the shield against manipulation, on top of Daniel's first version), on WhatsApp, documentation, releases and the commercial side.

We build the beauty centre's app together.

Each case explains in detail who did what.

## Projects

- **[Ángela Díaz Estética](angela-diaz-estetica.md)**. A beauty centre that ran on paper.
- **[Maxwell](maxwell.md)**. An electrical installer's technical office.
- **[Purchasing desk](purchasing-desk.md)**. A department of a vocational school.
- **[Nexo](nexo.md)**. The software for our own office, which we use every day.
- **[legium.studio](legium-studio.md)**. The public website.

If something like this happens in your company, write to legium@legium.studio to ask for a visit, or start with the [ten questions before you let an agent in](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/5-for-companies.md).
