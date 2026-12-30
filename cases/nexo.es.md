**[Read in English](nexo.md)** · [Todos los casos](../README.es.md)

# Nexo: el back office propio de Legium

**Cliente:** Legium. Nexo es nuestra propia aplicación interna.  
**Estado:** en uso diario.  
**Equipo:** diseñado y construido sobre todo por Daniel Alarcón. Fernando Irún construyó dos funciones, una de ellas aún sin unir a la versión principal, y después arreglos en el bloqueo de la aplicación y en las demos de voz.

<p>
  <img src="../assets/nexo/project.png" align="top" width="345" alt="El proyecto de un cliente y sus ocho fases">
  <img src="../assets/nexo/site-check.png" align="top" width="345" alt="La lista de comprobaciones de una web antes de la revisión">
</p>

<sub>La aplicación de verdad en una copia local, con clientes y proyectos inventados.</sub>

## El problema

En un estudio pequeño con varios clientes es fácil que se pierda una decisión tomada en una llamada, un correo de un cliente que espera respuesta o lo que hizo cada uno el día anterior. Queríamos tener todos los proyectos de clientes en un único sitio y seguir el mismo método cada vez.

## Funciones

- Proyectos por cliente, cada uno con etapas y comprobaciones, siguiendo el método de Legium.
- Captura desde el móvil: una nota, una nota de voz, una foto o un documento va directo al proyecto correcto. La voz se transcribe en nuestro propio servidor.
- Decisiones, tareas e incidencias, con cambios que necesitan la autorización de una persona.
- Un estándar de seguridad, que es un mínimo por escrito con el que se revisan los sistemas de clientes.
- Un asistente interno que responde preguntas sobre un proyecto y cita de dónde sale cada respuesta.
- Clientes y bandeja de entrada (un CRM pequeño).

## Mi parte

### Resumen diario

<p>
  <img src="../assets/nexo/daily-summary.png" align="top" width="700" alt="El resumen del día: lo que se ha hecho hoy y lo que se propone para mañana, lo más urgente primero">
</p>

Una pantalla con lo que se ha hecho hoy en los distintos proyectos, lo que está esperando a alguien y los siguientes pasos sugeridos para mañana, incluidos los seguimientos de clientes del CRM. Hice el backend, la página y las pruebas. Sale de lo que la aplicación ya registra, así que no hay que rellenarlo. Los días pasados guardan una foto de lo que había pendiente entonces. Una función posterior, la actividad del equipo en directo, reutiliza una parte.

### Respuestas de correo preparadas por el asistente

Nexo está pensado para mirar el buzón cada 15 minutos y leer solo los correos con una etiqueta concreta. Para cada uno, el asistente elige una de 23 plantillas de respuesta, la rellena con el contexto del proyecto y muestra el borrador. Una persona lo lee y pulsa «Sí, enviar». Si queda un hueco sin rellenar, el servidor no deja enviar.

Esta función está construida, con pruebas, en su propia rama. Todavía no está unida a la versión principal: esta ha avanzado y antes hay que poner la rama al día.

La misma idea, reconstruida desde cero como demo pública que puedes ejecutar: [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

### Arreglos en el bloqueo de la aplicación y en las demos de voz

La entrada con huella o cara, el bloqueo y las demos de voz ya existían, y las demos las construyó Daniel. En diciembre de 2026 trabajé en dos problemas:

- El bloqueo cortaba el trabajo en marcha. En las cuentas que lo activan, al volver tras una ausencia corta se pide otra vez la huella, la cara o un código, pero lo que ya estaba en marcha puede seguir un tiempo limitado. Estos límites también los aplica el servidor.
- El agente de voz a veces se quedaba callado. En 2 de 12 llamadas de prueba a uno de los papeles de una demo, el modelo terminó su turno sin hablar ni actuar. Ahora el servidor lo detecta y le pide que conteste, con un límite. En esa demo, si el agente dice «apuntado» sin guardar, el servidor guarda la respuesta. Los dos casos tienen pruebas.

## Cómo está montado

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/nexo-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/nexo-es-light-mobile.png">
  <img src="../assets/diagrams/nexo-es-light.png" alt="Daniel y Fernando entran con doble factor en una aplicación web. Una API sirve proyectos, decisiones, tareas y clientes desde una base de datos con búsqueda de texto y copias diarias. El asistente usa solo las herramientas que necesita, le pide a un modelo de IA que redacte la respuesta y cita de dónde sale. Un resumen diario y los avisos dicen qué espera a alguien.">
</picture>

- **Stack:** Python y FastAPI, SQLite, React con TypeScript, modelos Claude para el asistente, Gemini Live para las demos de voz en directo, Docker.
- **Pruebas:** más de 1.700 funciones de prueba de backend en todo el proyecto (contadas en el código, diciembre de 2026).

## Quién hizo qué

**Daniel Alarcón** es el autor principal: la arquitectura, el método, el asistente, el flujo de publicación y la mayoría de las funciones.

**Fernando Irún:** el resumen diario, las respuestas de correo preparadas (aún sin unir) y los arreglos del bloqueo y de la voz, con su documentación. 10 de los 1.121 commits de la versión principal llevan mi nombre. Es una parte pequeña de un proyecto grande, la que se cuenta más arriba.

## Conclusiones

Nexo sigue la misma regla que las herramientas que hacemos para clientes: antes de enviar nada, una persona tiene que dar el visto bueno.

Para aportar algo a un proyecto grande de otra persona, primero hay que leer el código, y luego seguir los patrones que ya hay y añadir pruebas.
