**[Read in English](maxwell.md)** · [Todos los casos](../README.es.md)

# Maxwell: la oficina técnica de una instaladora eléctrica

MAXWELL, S.L. es una empresa familiar de Madrid que hace instalaciones eléctricas desde 1974. Fue el primer cliente de [Legium](legium.es.md), y buena parte de cómo trabajamos sale de aquí, por ejemplo lo de empezar por un mapa de la semana.

La aplicación la diseñó y la construyó Daniel Alarcón (la web, el motor de diagramas, la infraestructura y la seguridad), que es quien dirige el proyecto. Yo, Fernando Irún, llegué con todo en marcha y estoy en los presupuestos de mantenimiento, la documentación y la parte comercial.

<p>
  <img src="../assets/maxwell/sketch-to-plan.png" align="top" width="530" alt="A la derecha, un boceto de muestra de un esquema unifilar, al estilo de los de obra; a la izquierda, el plano limpio">
  <img src="../assets/maxwell/diagram-review-mobile.png" align="top" width="150" alt="Revisar un plano desde el móvil: darlo por bueno o pedir una corrección">
</p>

<p>
  <img src="../assets/maxwell/official-form.png" align="top" width="345" alt="Una memoria técnica oficial rellenada por la aplicación, con la lista de lo que está hecho y lo que falta">
  <img src="../assets/maxwell/building.png" align="top" width="345" alt="Un edificio con mantenimiento anual: fecha de la próxima revisión, viviendas, cuadros y precio">
</p>

<p>
  <img src="../assets/maxwell/quotes.png" align="top" width="345" alt="Presupuestos en curso, con su estado y la siguiente llamada pendiente">
  <img src="../assets/maxwell/assistant.png" align="top" width="345" alt="El asistente abierto junto a la lista de obras">
</p>

<sub>La aplicación de verdad en una copia local, con una empresa inventada («Instalaciones Ejemplo») y clientes, obras e importes inventados. El boceto es una muestra y el NIF del formulario está tapado.</sub>

## Míralo funcionando

Aquí se pasa a limpio un boceto, con las dudas señaladas. Son cuatro vídeos de menos de 35 segundos y no hace falta sonido.

https://github.com/user-attachments/assets/2b013f45-2bd3-4f8e-8273-c377749ee9ec

<details>
<summary>Un audio desde la obra se convierte en un borrador de presupuesto, con los precios que hay que repasar.</summary>
<br>

https://github.com/user-attachments/assets/ecabf5b5-8522-4aec-b173-584c0bf7bd7e

</details>

<details>
<summary>Los impresos oficiales, rellenos y con el origen de cada dato.</summary>
<br>

https://github.com/user-attachments/assets/277e5a6e-7f57-478d-81d7-78510d3e6a30

</details>

<details>
<summary>La revisión anual punto por punto, y el libro de registro que sale de lo apuntado en la visita.</summary>
<br>

https://github.com/user-attachments/assets/8a514195-5317-409a-b130-81855171109c

</details>

<sub>La aplicación real en una copia local, con empresa, personas y obras inventadas. Aquí no hay ninguna IA trabajando en directo. Su parte estaba preparada de antes, y no se ve cuánto tarda ni cuánto acierta.</sub>

## De un boceto a un plano

En obra, el esquema unifilar se dibuja a mano, y luego alguien lo tenía que volver a dibujar en limpio, uno a uno. Ahora se le hace una foto y vuelve en PDF y en DXF, con el formato de los cerca de 530 planos oficiales de la empresa y la geometría exacta de sus ficheros CAD. Al final el formato importa tanto como el modelo, porque la oficina revisa un plano como los suyos de siempre.

Tardaba unos tres minutos cuando lo medimos, con un modelo anterior. Lo aprueba una persona antes de enviarlo y sigue siendo un borrador hasta que la oficina del cliente lo acepta. Qué parte hace la IA y cuál el programa lo cuento en [el primer capítulo de mi guía](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/es/1-anatomia.md).

La oficina usa la herramienta de esquemas desde julio de 2026 y la aplicación completa desde septiembre, cuando congelamos nuestra versión anterior para Windows. Casi todas las semanas hay mejoras.

## El resto de la oficina

Las obras, los presupuestos y los clientes están en el mismo sitio, con los documentos y las fotos de cada obra, y con esos datos se preparan las memorias técnicas y los certificados. El mantenimiento anual de baja tensión tiene su calendario, que antes dependía de que alguien se acordara. Dirección, Oficina y Obra ven cada una lo suyo, y hay un asistente que hace tareas de oficina con un botón y corrige esquemas.

## Mi parte

Empecé por aprender el proceso del cliente y leer el código, y eso nos evitó tocar cosas que ya funcionaban. Después ayudé a desarrollar y documentar los presupuestos de los contratos de mantenimiento de baja tensión, con un prototipo que calcula el precio anual con las plantas, los cuadros y las viviendas del edificio.

También seguí la reforma del REBT, que todavía no está en vigor y que, según el borrador, exigiría contrato de mantenimiento a más edificios. Y preparé el plan y la oferta de una página del mantenimiento anual.

## Por dentro

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/maxwell-es-light-mobile.png">
  <img src="../assets/diagrams/maxwell-es-light.png" alt="Un boceto llega desde la obra a la aplicación web, el modelo lo lee, el motor de planos lo dibuja y una persona lo aprueba antes de sacar el PDF y el DXF.">
</picture>

Python, Docker, un motor de diagramas propio y Claude como modelo principal, con 3.056 pruebas automáticas en noviembre de 2026. El asistente sale a internet por un control que revisa antes las búsquedas, por si llevan datos personales, y arranca con una lista corta de herramientas. Si un esquema falla por la infraestructura, espera en una cola hasta que una petición pequeña comprueba que el servicio ha vuelto.
