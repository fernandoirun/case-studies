**[Read in English](nexo.md)** · [Todos los casos](../README.es.md)

# Nexo: el back office propio de Legium

**Cliente:** nosotros mismos. Nexo es la aplicación interna sobre la que funciona Legium.
**Estado:** en uso diario.
**Equipo:** diseñado y construido sobre todo por Daniel Alarcón. Fernando Irún construyó dos funciones.

## El problema

Un estudio de dos personas con varios clientes pierde cosas en los huecos: una decisión tomada en una llamada, un correo de un cliente que necesita respuesta, lo que hizo cada uno ayer. Queríamos un único sitio que reuniera todos los proyectos de clientes y siguiera el mismo método cada vez.

## Qué hace

- **Proyectos por cliente**, cada uno con etapas y comprobaciones, siguiendo el método de Legium.
- **Captura desde el móvil**: una nota, una nota de voz, una foto o un documento va directo al proyecto correcto. La voz se transcribe en nuestro propio servidor.
- **Decisiones, tareas e incidencias**, con cambios que necesitan la autorización de una persona.
- **Un estándar de seguridad por proyecto**: una lista de comprobación con la que se puntúa cada despliegue para un cliente.
- **Un asistente interno** que responde preguntas sobre un proyecto y cita de dónde sale cada respuesta.
- **Clientes y bandeja de entrada** (un CRM pequeño).

## Las dos funciones que construí

### Resumen diario

Una pantalla que responde a «¿cómo vamos?»: qué se ha hecho hoy en los distintos proyectos, qué está esperando a alguien y los siguientes pasos sugeridos para mañana, incluidos los seguimientos de clientes del CRM. Backend, página y pruebas.

### Respuestas de correo preparadas por el asistente

Cuando llega un correo de un cliente, Nexo elige una de 23 plantillas de respuesta, la rellena con el contexto del proyecto y muestra el borrador. Una persona lo lee y pulsa «Sí, enviar». Si no, no sale nada.

Esta función está terminada y probada en su propia rama, y está en revisión antes de unirse a la versión principal.

La misma idea, reconstruida desde cero como demo pública que puedes ejecutar: [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent).

## Cómo está montado

```
 móvil / escritorio (aplicación web instalable, acceso con doble factor)
        │
        ▼
 API ──► base de datos con búsqueda de texto completo (copias diarias)
  │
  ├──► asistente (herramientas acotadas por pregunta, las respuestas citan fuentes)
  └──► notificaciones
```

- **Stack:** Python y FastAPI, SQLite, React con TypeScript, modelos Claude, Docker.
- **Pruebas:** más de 1.500 pruebas automáticas de backend.

## Quién hizo qué

**Daniel Alarcón** es el autor principal: la arquitectura, el método, el asistente, el flujo de publicación y la mayoría de las funciones.

**Fernando Irún:** el resumen diario y las respuestas de correo preparadas, además de su documentación. Por número de commits es una parte pequeña de un proyecto grande, y es la parte que se describe en detalle arriba.

## Lo que aprendí

- **Construye tus propias herramientas con las mismas reglas que vendes.** La aprobación humana antes de enviar nada también vale para nosotros.
- **Contribuir al código grande de otra persona es una disciplina propia.** Lee primero, sigue los patrones existentes y aporta pruebas.
