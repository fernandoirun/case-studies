**[Read in English](nexo.md)** · [Todos los casos](../README.es.md)

# Nexo: el back office propio de Legium

Con varios clientes es fácil que se pierda una decisión tomada en una llamada o un correo que espera respuesta. Para eso está Nexo, la aplicación con la que llevamos [Legium](legium.es.md) a diario. La ha diseñado y construido sobre todo Daniel Alarcón. Yo, Fernando Irún, hice dos funciones y unos arreglos.

<p>
  <img src="../assets/nexo/project.png" align="top" width="345" alt="El proyecto de un cliente y sus ocho fases">
  <img src="../assets/nexo/site-check.png" align="top" width="345" alt="La lista de comprobaciones de una web antes de la revisión">
</p>

<sub>La aplicación de verdad en una copia local, con clientes y proyectos inventados.</sub>

Cada proyecto tiene sus fases, sus comprobaciones, sus decisiones y sus incidencias, y hay cambios que esperan a que alguien los autorice. Desde el móvil mandas una nota, un audio o una foto y va a su proyecto. También tiene un asistente que contesta preguntas y dice de dónde lo ha sacado.

## El resumen del día

<p>
  <img src="../assets/nexo/daily-summary.png" align="top" width="700" alt="El resumen del día: lo que se ha hecho hoy y lo que se propone para mañana, lo más urgente primero">
</p>

De esto hice el backend, la página y las pruebas. Enseña lo que se ha hecho hoy, lo que está esperando a alguien y lo que se propone para mañana, y sale de lo que Nexo ya registra, sin rellenar nada. Los días pasados guardan lo que había pendiente entonces.

## Respuestas de correo

Está hecho y con pruebas, pero en su propia rama. La versión principal ha avanzado y hay que poner la rama al día antes de unirla.

La idea es que Nexo mire el buzón cada 15 minutos y lea solo los correos con una etiqueta concreta. El asistente elige una de 23 plantillas, la rellena con lo que sabe del proyecto y enseña el borrador, y alguien lo lee y pulsa «Sí, enviar». Si queda un hueco sin rellenar, el servidor no lo envía. Lo mismo, rehecho desde cero y público, es [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

## Dos arreglos de diciembre de 2026

El bloqueo con huella o cara ya existía, pero cortaba el trabajo en marcha. Ahora te pide otra vez la huella, la cara o un código al volver, y lo que estaba en marcha sigue un tiempo limitado.

El otro fue en una demo de voz de las que construyó Daniel, donde el agente a veces se quedaba callado. En 2 de 12 llamadas de prueba a uno de los papeles, el modelo terminó su turno sin hablar ni hacer nada. El servidor ahora se da cuenta y le pide que conteste, un número limitado de veces. También podía decir «apuntado» sin haber guardado nada, y en ese caso lo guarda el servidor. Los dos arreglos de voz tienen su prueba.

## Por dentro

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/nexo-es-light-mobile.png">
  <img src="../assets/diagrams/nexo-es-light.png" alt="Daniel y Fernando entran con doble factor en una aplicación web, con una API, una base de datos, un asistente que cita de dónde sale cada respuesta y un resumen diario.">
</picture>

Python con FastAPI, SQLite, React con TypeScript y Docker. El asistente usa modelos Claude y las demos de voz, Gemini Live. En diciembre de 2026 tenía más de 1.700 funciones de prueba de backend.

## Quién hizo qué

**Daniel Alarcón** es el autor principal: la arquitectura, el método, el asistente, el flujo de publicación y la mayoría de las funciones.

**Fernando Irún:** el resumen del día, las respuestas de correo (aún sin unir) y los arreglos del bloqueo y de la voz. El 18 de diciembre de 2026, 10 de los 1.121 commits de la versión principal llevaban mi nombre, sin contar las respuestas de correo.
