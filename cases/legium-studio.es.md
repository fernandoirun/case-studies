**[Read in English](legium-studio.md)** · [Todos los casos](../README.es.md)

# legium.studio: la web pública

**Sitio:** [legium.studio](https://legium.studio)
**Estado:** publicada.
**Equipo:** diseñada y construida por Daniel Alarcón. Fernando Irún trabajó en que la encuentren: buscadores, asistentes de IA y páginas por oficio.

## El problema

Un estudio nuevo todavía no tiene reputación. El dueño de una pequeña empresa que llega a la web tiene una sola pregunta, «¿esto es para alguien como yo?», y unos diez segundos de paciencia. Antes de eso, tiene que encontrar la web, y cada vez más a menudo lo hace preguntando a un asistente de IA en lugar de a un buscador.

## Qué es

Una web estática escrita a mano con un único objetivo: pedir una visita.

- Pequeñas escenas en 3D, una por oficio, que muestran el trabajo en marcha en lugar de describirlo.
- Lenguaje llano, sin jerga, escrito para quien lleva el negocio.
- Sin framework y sin paso de compilación. Las páginas cargan rápido y hay muy poco que se pueda romper.

## Lo que hice

- **Datos estructurados** (JSON-LD) en todas las páginas, para que los buscadores entiendan qué es Legium, dónde trabaja y qué ofrece.
- **`/llms.txt`**: un resumen en texto plano de la web para asistentes de IA, de modo que cuando alguien le pregunte a uno por automatización para pequeñas empresas en Madrid, tenga material preciso que citar.
- **Sitemap e IndexNow**, para que las páginas nuevas se recojan en cuestión de horas.
- **Páginas «Qué hacemos» y «Preguntas»**, que responden a lo que los dueños preguntan de verdad antes de llamar.
- **19 páginas por oficio y por pregunta** (electricistas, centros de belleza, talleres, reformas y más), cada una escrita en torno a la semana real de ese oficio.
- **La página de centros de belleza**, escrita y publicada a partir de lo que aprendimos en Ángela Díaz Estética.

## Cómo está montado

- **Stack:** HTML, CSS y JavaScript sin librerías, Three.js para las escenas 3D, modelos generados con scripts en Blender, un pequeño ayudante de compilación en Python sin dependencias, alojado en Cloudflare Pages.

## Quién hizo qué

**Daniel Alarcón:** el diseño, las escenas 3D y casi todo el código de la web.

**Fernando Irún:** la capa de buscadores y asistentes de IA y las páginas por oficio indicadas arriba.

## Resultados

Las páginas están publicadas. Es demasiado pronto para dar cifras de tráfico o de consultas, así que aquí no hay ninguna.

## Lo que aprendí

- **Escribe para la pregunta, no para la palabra clave.** Cada página de oficio parte de lo que ese dueño dice por teléfono.
- **Los asistentes de IA son una puerta de entrada nueva.** Una web que se explica con claridad a un modelo acaba descrita correctamente a quienes se lo preguntan.
