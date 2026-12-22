**[Read in English](maxwell.md)** · [Todos los casos](../README.es.md)

# Maxwell: la oficina técnica de un instalador eléctrico

**Cliente:** MAXWELL, S.L., una empresa familiar de instalaciones eléctricas de Madrid, en activo desde 1974. Primer cliente de Legium.  
**Estado:** en producción. La herramienta de esquemas funciona desde julio de 2026 y la aplicación web completa desde septiembre de 2026.  
**Equipo:** construida y dirigida por Daniel Alarcón. Fernando Irún en los presupuestos de mantenimiento, la documentación y la parte comercial.

<p>
  <img src="../assets/maxwell/sketch-to-plan.png" align="top" width="530" alt="A la derecha, un esquema unifilar dibujado a mano; a la izquierda, el plano limpio que hizo la aplicación">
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

<sub>La aplicación de verdad en una copia local, con una empresa inventada («Instalaciones Ejemplo») y clientes, obras e importes inventados. El NIF del formulario está tapado.</sub>

## El problema

Detrás de cada obra eléctrica hay una oficina que hace una y otra vez las mismas cosas:

- Un presupuesto escrito a partir de notas y listas de precios.
- Legalizaciones (memorias técnicas de diseño y certificados de instalación) de cada instalación.
- Esquemas unifilares dibujados a mano en obra y luego redibujados en limpio, uno a uno.
- Visitas anuales de mantenimiento de baja tensión que alguien tiene que acordarse de hacer.

Es un trabajo cualificado envuelto en horas de reescribir.

## Lo que construimos

«Obras Maxwell», una aplicación web para toda la oficina.

- **Obras, presupuestos y clientes** en un único sitio, con los documentos y las fotos de cada obra.
- **Trámites y legalizaciones**: la documentación de cada instalación, preparada a partir de los datos de la obra.
- **Mantenimiento anual** de instalaciones de baja tensión, con su propio calendario.
- **Roles**: Dirección, Oficina y Obra ven cada uno lo que necesita.
- **Un asistente** que hace tareas de oficina con un botón y corrige esquemas.
- **Del boceto al esquema.** La foto de un esquema unifilar dibujado a mano vuelve como un dibujo limpio (PDF y DXF). Sigue el formato de los cerca de 530 planos oficiales de la empresa y reutiliza geometría exacta sacada de los ficheros CAD originales. Generar uno tardaba unos tres minutos cuando lo medimos, con un modelo anterior. Una persona lo aprueba antes de enviarlo, y sigue siendo un borrador hasta que la oficina del cliente lo acepta.

## Cómo está montado

```
 aplicación web (Dirección · Oficina · Obra)
        │
        ▼
 ┌──────────────────────┐      ┌────────────────────────┐
 │ web                  │◄────►│ worker                 │
 │ obras · presupuestos │      │ ejecuta las tareas     │
 │ trámites · roles     │      │ del asistente          │
 └──────────▲───────────┘      └───────────┬────────────┘
            │                              │ red cerrada
            │ registro de esquemas         ▼
            │                  proxy de acceso ──► modelo de lenguaje
 ┌──────────┴───────────┐
 │ bot de esquemas      │
 │ servicio aparte en   │──► PDF + DXF ──► lo revisa una persona
 │ el mismo servidor    │
 └──────────────────────┘
```

- **Stack:** Python, un motor de diagramas construido sobre PyMuPDF, Docker Compose en un único servidor, Claude como modelo principal con un segundo motor que se puede elegir desde la pantalla de administración.
- **El asistente de la aplicación web funciona en una red cerrada.** Solo sale a internet por un proxy que decide el acceso sitio a sitio, las búsquedas web pasan por un filtro de datos personales y el modelo arranca con una lista limitada de herramientas.
- **Pruebas:** 3.056 pruebas automáticas a noviembre de 2026, más un conjunto de regresión de 25 casos para el motor de diagramas.
- **Una auditoría interna** en septiembre de 2026 revisó seguridad, funcionamiento, aspecto y facilidad de uso. Sus 40 hallazgos se corrigieron, y el trabajo de seguridad continúa.
- **El bot de esquemas se recupera solo.** Si un trabajo falla por la infraestructura, espera en una cola, y una petición pequeña y barata comprueba que el servicio ha vuelto antes de lanzar una cara.

## Quién hizo qué

**Daniel Alarcón** diseñó y construyó la aplicación: la aplicación web, el motor de diagramas, la infraestructura y el trabajo de seguridad.

**Fernando Irún:**
- Se incorporó con el proyecto ya en marcha, aprendiendo primero el proceso del cliente y el código.
- Ayudé a desarrollar y documentar la parte de presupuestos para los contratos de mantenimiento de baja tensión, con un prototipo que calcula el precio anual según las plantas, los cuadros eléctricos y las viviendas del edificio.
- Seguí la reforma prevista del Reglamento Electrotécnico para Baja Tensión (REBT). El borrador exigiría contrato de mantenimiento a más edificios; todavía no está en vigor.
- La propuesta comercial para ofrecer el módulo de mantenimiento anual a otros instaladores: plan y oferta de una página.

## Resultados

Lo que podemos afirmar hoy:

- La oficina usa la aplicación, y recibe mejoras casi todas las semanas. Tomó el relevo de nuestra propia versión anterior para Windows, congelada en septiembre de 2026.
- Un boceto a mano se convierte en un esquema limpio en minutos (unos tres cuando lo medimos, con un modelo anterior), revisado por una persona.
- En móvil, las páginas cargaban cerca de un 24 % más rápido tras la optimización de noviembre de 2026, según nuestra propia medición.

Lo que todavía no podemos afirmar: el total de horas ahorradas por semana. No lo hemos medido, así que no damos ninguna cifra.

## Lo que aprendí

- **El primer cliente enseña el método.** Este proyecto dio forma a cómo entrevistamos, cómo mapeamos la semana y cómo entregamos en versiones pequeñas.
- **El formato del sector importa más que la calidad del modelo.** Los esquemas se aceptaron porque se parecen exactamente a los dibujos de la propia empresa.
- **Ser la segunda persona en un proyecto es una habilidad.** Leer el código y al cliente antes de proponer cambios nos evitó arreglar lo que no estaba roto.
