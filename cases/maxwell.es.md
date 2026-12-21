**[Read in English](maxwell.md)** · [Todos los casos](../README.es.md)

# Maxwell: la oficina técnica de un instalador eléctrico

**Cliente:** MAXWELL, S.L., una empresa familiar de instalaciones eléctricas de Madrid, en activo desde 1974. Primer cliente de Legium.
**Estado:** en producción. La herramienta de esquemas funciona desde julio de 2026 y la aplicación web completa desde septiembre de 2026.
**Equipo:** construido y dirigido por Daniel Alarcón. Fernando Irún en producto y en la parte comercial.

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
- **Del boceto al esquema.** La foto de un esquema unifilar dibujado a mano vuelve como un dibujo limpio (PDF y DXF) en el formato propio de la empresa, aprendido de unos 530 dibujos oficiales suyos. Tarda alrededor de tres minutos, y una persona lo aprueba antes de que llegue al cliente.

## Cómo está montado

```
 aplicación web (Dirección · Oficina · Obra)
        │
        ▼
 ┌──────────────────────┐      ┌────────────────────────┐
 │ web                  │◄────►│ worker                 │
 │ obras · presupuestos │      │ ejecuta las tareas del │
 │ trámites · roles     │      │ asistente y el motor   │
 └──────────────────────┘      │ de diagramas           │
                               └───────────┬────────────┘
                                           │ red cerrada
                                           ▼
                               proxy con lista de destinos ──► modelo de lenguaje
```

- **Stack:** Python, un motor de diagramas construido sobre PyMuPDF, Docker Compose en un único servidor, Claude como modelo principal con un segundo motor que se puede elegir desde la pantalla de administración.
- **El asistente funciona en una red cerrada.** Solo puede llegar a internet a través de un proxy con una lista fija de destinos, y las búsquedas web pasan por un filtro de datos personales.
- **Pruebas:** 3.056 pruebas automáticas a noviembre de 2026, más un conjunto de regresión de 25 casos para el motor de diagramas.
- **Una auditoría de seguridad y usabilidad** en septiembre de 2026 dio 40 hallazgos, todos corregidos.

## Quién hizo qué

**Daniel Alarcón** diseñó y construyó la aplicación: la aplicación web, el motor de diagramas, la infraestructura y el trabajo de seguridad.

**Fernando Irún:**
- Se incorporó con el proyecto ya en marcha, aprendiendo primero el proceso del cliente y el código.
- Aportaciones de producto al flujo de presupuestos.
- La propuesta comercial para ofrecer el módulo de mantenimiento anual a otros instaladores: plan, oferta de una página y herramienta de precios.

## Resultados

Lo que podemos afirmar hoy:

- La oficina trabaja con la aplicación todos los días, y sustituyó al programa de escritorio anterior en septiembre de 2026.
- Un boceto a mano se convierte en un esquema limpio en unos tres minutos de máquina, revisado por una persona.
- En móvil, las páginas cargan un 24 % más rápido tras la optimización de noviembre de 2026 (medido antes y después sobre las mismas páginas).

Lo que todavía no podemos afirmar: el total de horas ahorradas por semana. No lo hemos medido, así que no damos ninguna cifra.

## Lo que aprendí

- **El primer cliente enseña el método.** Cómo entrevistamos, cómo mapeamos la semana y cómo entregamos en versiones pequeñas viene de este proyecto.
- **El formato del sector importa más que la calidad del modelo.** Los esquemas se aceptaron porque se parecen exactamente a los dibujos de la propia empresa.
- **Ser la segunda persona en un proyecto es una habilidad.** Leer el código y al cliente antes de proponer cambios nos evitó arreglar lo que no estaba roto.
