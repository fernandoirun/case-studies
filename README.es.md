**[Read in English](README.md)**

# Casos de estudio

Proyectos reales de [Legium](https://legium.studio), el estudio de automatización que cofundé con [Daniel Alarcón](https://github.com/DAJA24). Cogemos el trabajo repetitivo que una pyme hace cada semana y construimos el software que lo hace, siempre con una persona al mando de la decisión final.

Cada caso cuenta el problema, lo que construimos, cómo está montado, qué hice yo y qué hizo Daniel, y qué podemos decir (y qué no) sobre los resultados.

| Caso | Sector | Estado | Mi papel |
|---|---|---|---|
| [Ángela Díaz Estética](cases/angela-diaz-estetica.es.md) | Clínica de belleza y medicina estética | En uso, todavía en desarrollo | Codesarrollo: asistente, WhatsApp, respuestas habladas, versiones |
| [Maxwell](cases/maxwell.es.md) | Instalador eléctrico, oficina técnica | En producción desde julio de 2026 | Presupuestos de mantenimiento, documentación y parte comercial |
| [Mesa de compras de un departamento de instituto de FP](cases/purchasing-desk.es.md) | Instituto de FP | En uso | Proyecto de Legium; hice los primeros flujos de automatización |
| [Nexo, el back office propio de Legium](cases/nexo.es.md) | Herramienta interna | En uso diario | Resumen diario, respuestas de correo preparadas (aún sin unir) y arreglos del bloqueo y de las demos de voz |
| [legium.studio](cases/legium-studio.es.md) | Web pública | Publicada | Visibilidad en buscadores y asistentes de IA, primera versión de las páginas por oficio |

## Lo que no vas a encontrar aquí

- **Código de clientes.** Es de los clientes y sigue siendo privado.
- **Datos reales.** Todas las capturas se hicieron sobre una copia local con personas, citas e importes inventados.
- **Números inventados.** Donde tenemos una medición, se cita con cómo se tomó. Donde todavía no la tenemos, el caso lo dice.

Maxwell y Ángela Díaz Estética aceptaron aparecer aquí con su nombre. El otro cliente se describe sin identificarlo.

## Código que puedes leer

El trabajo para clientes es privado, así que estos son los repositorios públicos que muestran cómo escribo y cómo pienso:

- [husk](https://github.com/fernandoirun/husk): un núcleo de agente mínimo con sandbox, límites de seguridad y registro de auditoría.
- [husksec](https://github.com/fernandoirun/husksec): una capa de seguridad sobre husk en la que el alcance es la frontera de la autorización.
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent): el patrón «el agente prepara, una persona aprueba» de los casos de abajo, como una demo pequeña y con pruebas.

## El patrón detrás de cada caso

1. **Sentarse con quien hace el trabajo.** El primer entregable es un mapa escrito de cómo es de verdad la semana.
2. **Automatizar lo que se repite y dejar el criterio en manos de una persona.** El asistente prepara; una persona confirma y puede deshacer.
3. **Tratar todo lo que viene de fuera como no fiable.** Correos, fotos y documentos son datos para el modelo, nunca instrucciones.
4. **Entregar versiones pequeñas.** Cada versión lleva un número y unas «Novedades» que el cliente puede leer.

Contacto: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio
