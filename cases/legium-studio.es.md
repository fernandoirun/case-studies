**[Read in English](legium-studio.md)** · [Todos los casos](../README.es.md)

# legium.studio: la web pública

La web de Legium, [legium.studio](https://legium.studio), es sobre todo de Daniel Alarcón. Suyos son el diseño, las escenas animadas, el script de publicación con sus comprobaciones, el formulario de contacto y la mayor parte del código. Yo, Fernando Irún, trabajé en que la encuentren.

<p>
  <img src="../assets/legium-studio/home.png" align="top" width="520" alt="Portada: haz lo que solo tú sabes hacer, Legium hace lo demás">
  <img src="../assets/legium-studio/home-mobile.png" align="top" width="150" alt="La portada en un móvil">
</p>

<p>
  <img src="../assets/legium-studio/how-we-work.png" align="top" width="520" alt="Cómo trabajamos, en cuatro pasos">
</p>

<sub>La web tal como estaba el 22 de diciembre de 2026.</sub>

Está escrita en lenguaje llano para el dueño de un negocio, que quiere saber enseguida si es para alguien como él, y las escenas animadas enseñan el trabajo en marcha.

## Lo que hice yo

Cada vez más gente le pregunta a un asistente de IA en vez de a un buscador. Para ellos hay un `/llms.txt`, un resumen de la web en texto plano. Las páginas del sitemap llevan datos estructurados (JSON-LD), que salen todos de una única ficha de empresa, y después de publicar se lanza un script de IndexNow para avisar a los buscadores de lo que ha cambiado, aunque pueden tardar en indexarlo.

También hice la primera versión de 19 páginas, 10 por oficio y 9 por pregunta, sobre la plantilla de Daniel. Las de oficio parten de lo que ese dueño dice por teléfono, y donde no tenemos ningún proyecto la página solo dice que se puede hacer. Después Daniel las rehízo en parte, con un ejemplo animado en la cabecera y comparaciones interactivas. Mías son también la primera versión de «Qué hacemos» y de «Preguntas» y la página de centros de belleza.

Para ver cómo nos describen los asistentes y los buscadores hay 12 preguntas fijas, que se hacen en un navegador sin sesión. De momento solo se han repetido algunas. Los fallos también se apuntan. De tráfico es demasiado pronto para dar cifras.

## Por dentro

HTML, CSS y JavaScript sin librerías, en Cloudflare Pages. El contenido está en JSON, y unos scripts de Python generan las páginas y las revisan antes de publicar.
