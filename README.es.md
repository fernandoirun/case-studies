**[Read in English](README.md)**

# Casos de estudio

Proyectos reales de [Legium](https://legium.studio), el estudio de automatización que fundé con [Daniel Alarcón](https://github.com/DAJA24). Cogemos el trabajo repetitivo que una pyme hace cada semana y construimos el software que se lo deja preparado. Sobre nosotros hay más en **[Legium: cómo trabajamos](cases/legium.es.md)**.

Cada caso cuenta el problema, lo que construimos, cómo está montado (con un dibujo en las aplicaciones), qué hice yo y qué hizo Daniel, y los resultados que tenemos hasta ahora.

- **[Ángela Díaz Estética](cases/angela-diaz-estetica.es.md)**. Centro de belleza y medicina estética. En uso a diario, y la seguimos desarrollando. La hacemos juntos Daniel y yo. *Mi parte:* el asistente, WhatsApp, las respuestas habladas y las versiones.
- **[Maxwell](cases/maxwell.es.md)**. Instaladora eléctrica, oficina técnica. En uso desde julio de 2026. *Mi parte:* presupuestos de mantenimiento, documentación y parte comercial.
- **[Mesa de compras de un departamento de instituto de FP](cases/purchasing-desk.es.md)**. Instituto de FP. En uso. *Mi parte:* algunos de los primeros flujos de automatización.
- **[Nexo, el back office propio de Legium](cases/nexo.es.md)**. Herramienta interna. En uso diario. *Mi parte:* resumen diario, respuestas de correo preparadas (aún sin unir) y arreglos del bloqueo y de las demos de voz.
- **[legium.studio](cases/legium-studio.es.md)**. Web pública. Publicada. *Mi parte:* visibilidad en buscadores y asistentes de IA, primera versión de las páginas por oficio.

<p>
  <a href="cases/maxwell.es.md"><img src="assets/maxwell/sketch-to-plan.png" align="top" width="345" alt="Maxwell: un boceto de muestra convertido en un plano eléctrico limpio"></a>
  <a href="cases/purchasing-desk.es.md"><img src="assets/purchasing-desk/orders.png" align="top" width="295" alt="Mesa de compras: cada compra con sus siete pasos"></a>
</p>

<p>
  <a href="cases/nexo.es.md"><img src="assets/nexo/daily-summary.png" align="top" width="310" alt="Nexo: el resumen del día"></a>
  <a href="cases/legium-studio.es.md"><img src="assets/legium-studio/home.png" align="top" width="295" alt="legium.studio: la portada"></a>
  <a href="cases/angela-diaz-estetica.es.md"><img src="assets/angela-diaz-estetica/today-mobile.png" align="top" width="86" alt="Ángela Díaz Estética: el día en el móvil"></a>
</p>

También hay vídeos, [seis del centro de estética](cases/angela-diaz-estetica.es.md#míralo-funcionando) y [cuatro de la instaladora eléctrica](cases/maxwell.es.md#míralo-funcionando), de menos de 35 segundos y sin necesidad de sonido. Cómo están pensados los agentes lo cuento en [Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md).

## Código y datos

El código de los clientes es suyo y sigue siendo privado. Las pantallas de las aplicaciones son las de verdad, en copias locales con personas, empresas e importes inventados. Solo legium.studio sale tal como está publicada.

Cuando un caso da una medición, también dice cómo la tomamos. Si algo no lo hemos medido todavía, lo dice.

Maxwell y Ángela Díaz Estética aceptaron aparecer aquí con su nombre. El otro cliente se describe sin identificarlo.

## Código público

El trabajo para clientes es privado, pero estos repositorios míos son públicos:

- [husk](https://github.com/fernandoirun/husk): un núcleo de agente mínimo con sandbox, límites de seguridad y registro de auditoría.
- [husksec](https://github.com/fernandoirun/husksec): un agente para pruebas de seguridad autorizadas, hecho sobre husk, cuyos escáneres solo se lanzan contra los objetivos apuntados en un fichero.
- [self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack/blob/main/README.es.md): el patrón de estos casos, en el que el agente prepara y una persona aprueba, montado como un servicio completo, con n8n, Postgres, copias y avisos. Se levanta con una orden.
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent): una demo pequeña y con pruebas de ese mismo patrón.

## Cómo trabajamos

1. Nos sentamos con las personas que hacen el trabajo. Lo primero que entregamos es un mapa por escrito de cómo es su semana.
2. Automatizamos lo que se repite. El asistente prepara el trabajo, y una persona lo confirma y lo puede deshacer. Solo lo pequeño puede ir sin preguntar, y solo si esa persona lo activa.
3. Los correos, las fotos y los documentos que llegan de fuera los tratamos como datos, no como órdenes. Aun así, algún día pueden engañar al modelo, y por eso limitamos lo que puede hacer.
4. Entregamos versiones pequeñas, cada una con su número y unas «Novedades» que el cliente puede leer.

Contacto: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio
