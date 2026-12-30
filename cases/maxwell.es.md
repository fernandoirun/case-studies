**[Read in English](maxwell.md)** · [Todos los casos](../README.es.md)

# Maxwell: la oficina técnica de una instaladora eléctrica

**Cliente:** MAXWELL, S.L., una empresa familiar de instalaciones eléctricas de Madrid, en activo desde 1974. Primer cliente de Legium.  
**Estado:** en marcha y en uso por la oficina. La herramienta de esquemas funciona desde julio de 2026 y la aplicación web completa desde septiembre de 2026.  
**Equipo:** construida y dirigida por Daniel Alarcón. Fernando Irún en los presupuestos de mantenimiento, la documentación y la parte comercial.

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

<sub>La aplicación de verdad en una copia local, con una empresa inventada («Instalaciones Ejemplo») y clientes, obras e importes inventados. El NIF del formulario está tapado. El boceto es una muestra hecha para la demo.</sub>

## Míralo funcionando

Cuatro vídeos de menos de 35 segundos. No hace falta sonido. Pulsa un título para abrir su vídeo.

La aplicación pasa un boceto a limpio y señala cada duda.

https://github.com/user-attachments/assets/2b013f45-2bd3-4f8e-8273-c377749ee9ec

<details>
<summary>Un audio desde la obra se convierte en un borrador de presupuesto, con los precios que hay que repasar.</summary>
<br>

https://github.com/user-attachments/assets/ecabf5b5-8522-4aec-b173-584c0bf7bd7e

</details>

<details>
<summary>El programa rellena los impresos oficiales y dice de dónde sale cada dato.</summary>
<br>

https://github.com/user-attachments/assets/277e5a6e-7f57-478d-81d7-78510d3e6a30

</details>

<details>
<summary>Qué toca en una revisión anual, punto por punto, y el libro de registro, que el programa prepara con lo que se apunta en la visita.</summary>
<br>

https://github.com/user-attachments/assets/8a514195-5317-409a-b130-81855171109c

</details>

<sub>La aplicación real en una copia local, con empresa, personas y obras inventadas. El boceto es una muestra hecha para la demo, al estilo de los que llegan de obra. En estos vídeos no hay ningún modelo de IA trabajando en directo: las pantallas y los documentos son los de la aplicación real, y la parte de la IA estaba preparada de antes, así que no se ve cuánto tarda ni cuánto acierta.</sub>

En el primer capítulo de **[Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/es/1-anatomia.md)** explico qué parte de esto hace la IA y cuál hace el programa.

## El problema

En la oficina de una instaladora eléctrica, a gente cualificada se le van muchas horas en repetir lo mismo:

- Un presupuesto escrito a partir de notas y listas de precios.
- Legalizaciones (memorias técnicas de diseño y certificados de instalación) de cada instalación.
- Esquemas unifilares dibujados a mano en obra y luego redibujados en limpio, uno a uno.
- Visitas anuales de mantenimiento de baja tensión que alguien tiene que acordarse de hacer.

## La aplicación

«Obras Maxwell», una aplicación web para toda la oficina.

- Obras, presupuestos y clientes en un único sitio, con los documentos y las fotos de cada obra.
- Trámites y legalizaciones, con la documentación de cada instalación preparada a partir de los datos de la obra.
- Mantenimiento anual de instalaciones de baja tensión, con su propio calendario.
- Roles de Dirección, Oficina y Obra, para que cada uno vea lo que necesita.
- Un asistente que hace tareas de oficina con un botón y corrige esquemas.
- Bocetos pasados a limpio. La foto de un esquema unifilar dibujado a mano vuelve como un dibujo limpio (PDF y DXF). Sigue el formato de los cerca de 530 planos oficiales de la empresa y reutiliza geometría exacta sacada de los ficheros CAD originales. Generar uno tardaba unos tres minutos cuando lo medimos, con un modelo anterior. Una persona lo aprueba antes de enviarlo, y sigue siendo un borrador hasta que la oficina del cliente lo acepta.

## Cómo está montado

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/maxwell-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/maxwell-es-light-mobile.png">
  <img src="../assets/diagrams/maxwell-es-light.png" alt="Un boceto, una foto o una nota de voz llega desde la obra a la aplicación web. El asistente trabaja aparte, detrás de un control de acceso con una lista limitada de herramientas. Los bocetos van a un servicio propio: el modelo de IA los lee y el motor de planos dibuja la geometría exacta. Una persona repasa las dudas y aprueba, y sale el plano en PDF y DXF.">
</picture>

- **Stack:** Python, un motor de diagramas propio, Docker y Claude como modelo principal.
- El asistente está pensado para salir lo menos posible. Su acceso a internet pasa por un control, las búsquedas se revisan antes por si llevan datos personales y el modelo arranca con una lista limitada de herramientas. Usamos las tres cosas porque ninguna basta por sí sola.
- **Pruebas:** 3.056 pruebas automáticas a noviembre de 2026, más un conjunto de regresión de 25 casos para el motor de diagramas.
- Las revisiones internas miran la seguridad, el funcionamiento, el aspecto y la facilidad de uso. Lo que sale se corrige y se vuelve a probar.
- El bot de esquemas se recupera solo. Si un trabajo falla por la infraestructura, espera en una cola, y una petición pequeña y barata comprueba que el servicio ha vuelto antes de que se lance otra más cara.

## Quién hizo qué

**Daniel Alarcón** diseñó y construyó la aplicación: la aplicación web, el motor de diagramas, la infraestructura y el trabajo de seguridad.

**Fernando Irún:**
- Me incorporé con el proyecto ya en marcha, y empecé por aprender el proceso del cliente y el código.
- Ayudé a desarrollar y documentar la parte de presupuestos para los contratos de mantenimiento de baja tensión, con un prototipo que calcula el precio anual según las plantas, los cuadros eléctricos y las viviendas del edificio.
- Seguí la reforma prevista del Reglamento Electrotécnico para Baja Tensión (REBT). El borrador exigiría contrato de mantenimiento a más edificios; todavía no está en vigor.
- Preparé la parte comercial del módulo de mantenimiento anual: plan y oferta de una página.

## Resultados

La oficina trabaja con la aplicación, y está dando buen resultado. Recibe mejoras casi todas las semanas, y tomó el relevo de nuestra propia versión anterior para Windows, congelada en septiembre de 2026.

Un boceto a mano se convierte en un esquema limpio en minutos (unos tres cuando lo medimos, con un modelo anterior), revisado por una persona. En móvil, las páginas cargaban cerca de un 24 % más rápido tras la optimización de noviembre de 2026, según nuestra propia medición.

Todavía no hemos medido cuántas horas ahorra en total a la semana.

## Conclusiones

Maxwell fue nuestro primer cliente, y buena parte de nuestro método sale de este proyecto: las entrevistas, el mapa de la semana y entregar en versiones pequeñas.

El formato de los planos resultó igual de importante que el modelo. Los esquemas siguen el estilo de los dibujos de la empresa, y así la oficina los revisa sin aprender nada nuevo.

Yo llegué con el proyecto ya en marcha, así que primero leí el código y conocí al cliente. Hacerlo antes de proponer cambios nos evitó tocar cosas que ya funcionaban.
