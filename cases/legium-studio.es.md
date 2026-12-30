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

Un estudio nuevo todavía no tiene reputación. El dueño de una pequeña empresa que llega a la web quiere saber enseguida si es para alguien como él. Y antes tiene que encontrarla, cada vez más a menudo preguntando a un asistente de IA en lugar de a un buscador.

## La web

Una web estática, hecha para que quien entre pida una visita.

- Pequeñas escenas animadas en las que se ve el trabajo en marcha.
- El texto está en lenguaje llano, escrito para la persona que lleva el negocio.
- No usa ningún framework ni npm. Unos scripts pequeños en Python generan las páginas de servicios, por oficio y por pregunta, montan la carpeta que se publica y la revisan antes de salir.

## Mi parte

- Datos estructurados (JSON-LD) en todas las páginas del sitemap, generados desde una única ficha de empresa, para que los buscadores entiendan qué es Legium, dónde trabaja y qué ofrece.
- `/llms.txt`, un resumen en texto plano de la web para asistentes de IA. Así, si alguien les pregunta por automatización para pequeñas empresas en Madrid, tienen material preciso que citar.
- Fechas del sitemap y un script de IndexNow, que se lanza a mano tras publicar, para avisar a los buscadores de lo que ha cambiado. Aun así pueden tardar en indexarlo.
- Las páginas «Qué hacemos» y «Preguntas», que responden a lo que los dueños preguntan antes de llamar.
- 19 páginas, 10 por oficio y 9 por pregunta (reformas, fontanería, clínicas, talleres, restaurantes y más). Yo hice la primera versión y sus fuentes. Después Daniel las rehízo en parte: un ejemplo animado en cada cabecera, menos repetición y comparaciones interactivas. Donde no tenemos ningún proyecto en ese oficio, la página solo dice que se puede hacer.
- La página de centros de belleza, añadida aparte el 10 de diciembre de 2026.
- Una comprobación repetible de cómo nos describen los buscadores y los asistentes de IA, con 12 preguntas fijas hechas a mano en un navegador sin sesión. Las primeras se hicieron antes de publicar las páginas para buscadores, y parte de la lista se repitió dos días después. También apuntamos los fallos.

## Cómo está montado

- **Stack:** HTML, CSS y JavaScript sin librerías, scripts en Python solo con la librería estándar, el contenido de las páginas en JSON, alojado en Cloudflare Pages.

## Quién hizo qué

**Daniel Alarcón:** el diseño, las escenas animadas, el script de publicación con sus comprobaciones, el formulario de contacto, la segunda vuelta de las páginas por oficio y por pregunta, y la mayor parte del código de la web.

**Fernando Irún:** la capa de buscadores y asistentes de IA (datos estructurados, llms.txt, fechas del sitemap, IndexNow) y la primera versión de las páginas de servicios, por oficio y por pregunta, sobre la plantilla de Daniel.

## Resultados

Las páginas están publicadas, pero es demasiado pronto para dar cifras de tráfico o de consultas.

## Conclusiones

La pregunta que hace un dueño importa más que la palabra clave, y por eso cada página de oficio parte de lo que ese dueño dice por teléfono.

Aparecer en los asistentes de IA lleva tiempo. Ayuda explicarse con claridad, pero no es suficiente, así que además comprobamos a mano cómo nos describen.
