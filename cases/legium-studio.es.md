**[Read in English](legium-studio.md)** · [Todos los casos](../README.es.md)

# legium.studio: la web pública

**Sitio:** [legium.studio](https://legium.studio)  
**Estado:** publicada.  
**Equipo:** diseñada y construida sobre todo por Daniel Alarcón. Fernando Irún trabajó en que la encuentren: la capa de buscadores y asistentes de IA, y la primera versión de las páginas de servicios, por oficio y por pregunta.

<p>
  <img src="../assets/legium-studio/home.png" align="top" width="520" alt="Portada: haz lo que solo tú sabes hacer, Legium hace lo demás">
  <img src="../assets/legium-studio/home-mobile.png" align="top" width="150" alt="La portada en un móvil">
</p>

<p>
  <img src="../assets/legium-studio/how-we-work.png" align="top" width="520" alt="Cómo trabajamos, en cuatro pasos">
</p>

<sub>La web pública tal como estaba el 22 de diciembre de 2026.</sub>

## El problema

Un estudio nuevo todavía no tiene reputación. El dueño de una pequeña empresa que llega a la web tiene una sola pregunta, «¿esto es para alguien como yo?», y unos diez segundos de paciencia. Antes de eso, tiene que encontrar la web, y cada vez más a menudo lo hace preguntando a un asistente de IA en lugar de a un buscador.

## Qué es

Una web estática con un único objetivo: pedir una visita.

- Pequeñas escenas animadas que muestran el trabajo en marcha en lugar de describirlo.
- Lenguaje llano, sin jerga, escrito para quien lleva el negocio.
- Sin framework y sin npm. Unos scripts pequeños en Python generan las páginas de servicios, por oficio y por pregunta, montan la carpeta que se publica y la revisan antes de salir.

## Lo que hice

- **Datos estructurados** (JSON-LD) en todas las páginas del sitemap, generados desde una única ficha de empresa, para que los buscadores entiendan qué es Legium, dónde trabaja y qué ofrece.
- **`/llms.txt`**: un resumen en texto plano de la web para asistentes de IA, de modo que cuando alguien le pregunte a uno por automatización para pequeñas empresas en Madrid, tenga material preciso que citar.
- **Fechas del sitemap y un script de IndexNow**, que se lanza a mano tras publicar, para avisar a los buscadores de lo que ha cambiado. Avisar no significa que indexen rápido.
- **Páginas «Qué hacemos» y «Preguntas»**, que responden a lo que los dueños preguntan de verdad antes de llamar.
- **19 páginas, 10 por oficio y 9 por pregunta** (reformas, fontanería, clínicas, talleres, restaurantes y más). Yo hice la primera versión y sus fuentes. Después Daniel las rehízo en parte: un ejemplo animado en cada cabecera, menos repetición y comparaciones interactivas. Donde no tenemos ningún proyecto en ese oficio, la página dice que se puede hacer, no que lo hacemos.
- **La página de centros de belleza**, añadida aparte el 10 de diciembre de 2026.
- **Una comprobación repetible de cómo nos describen**: 12 preguntas fijas hechas a mano a buscadores y asistentes de IA en un navegador sin sesión. Las primeras se hicieron antes de publicar las páginas para buscadores, y parte de la lista se repitió dos días después. Los fallos también se apuntan.

## Cómo está montado

- **Stack:** HTML, CSS y JavaScript sin librerías, scripts en Python solo con la librería estándar, el contenido de las páginas en JSON, alojado en Cloudflare Pages.

## Quién hizo qué

**Daniel Alarcón:** el diseño, las escenas animadas, el script de publicación con sus comprobaciones, el formulario de contacto, la segunda vuelta de las páginas por oficio y por pregunta, y la mayor parte del código de la web.

**Fernando Irún:** la capa de buscadores y asistentes de IA (datos estructurados, llms.txt, fechas del sitemap, IndexNow) y la primera versión de las páginas de servicios, por oficio y por pregunta, sobre la plantilla de Daniel.

## Resultados

Las páginas están publicadas. Es demasiado pronto para dar cifras de tráfico o de consultas, así que aquí no hay ninguna.

## Lo que aprendí

- **Escribe para la pregunta, no para la palabra clave.** Cada página de oficio parte de lo que ese dueño dice por teléfono.
- **Los asistentes de IA son una puerta de entrada nueva, y se abre despacio.** Explicarse con claridad a un modelo hace falta, pero no basta. Por eso comprobamos a mano cómo nos describen y apuntamos también los fallos.
