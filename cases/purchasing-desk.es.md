**[Read in English](purchasing-desk.md)** · [Todos los casos](../README.es.md)

# Una mesa de compras para un departamento de instituto de FP

**Cliente:** la jefatura de un departamento de un instituto de FP. Se describe aquí sin identificar a la persona ni al centro.  
**Estado:** en uso.  
**Equipo:** construido por Daniel Alarcón. Fernando Irún aportó los primeros experimentos de automatización.

<p>
  <img src="../assets/purchasing-desk/orders.png" align="top" width="540" alt="Cada compra con sus siete pasos, quién la pidió y lo siguiente que toca">
  <img src="../assets/purchasing-desk/orders-mobile.png" align="top" width="155" alt="La misma lista en un móvil">
</p>

<p>
  <img src="../assets/purchasing-desk/today.png" align="top" width="345" alt="La página de inicio: hoy, esta semana y los borradores que esperan">
  <img src="../assets/purchasing-desk/inbox.png" align="top" width="345" alt="La bandeja: lo que pide cada correo y el borrador preparado">
</p>

<sub>Las pantallas de verdad de la aplicación, sin su servidor y con profesorado, proveedores y compras inventados. También se han cambiado el nombre del departamento y el de la persona.</sub>

## El problema

Quien lleva la jefatura de un departamento compra los materiales que necesita todo el profesorado para dar clase, además de dar clase. Cada compra es una pequeña cadena:

1. Un profesor o una profesora pide material por correo.
2. Se piden presupuestos a los proveedores.
3. Se elige la oferta válida más barata.
4. La administración del centro la aprueba.
5. Se hace el pedido.
6. Se comprueba el albarán contra el pedido.
7. El material llega a quien lo pidió.

Decenas de estas cadenas avanzan en paralelo por una sola bandeja de entrada. El problema de siempre es que llega una caja tres semanas después y nadie se acuerda de para quién era.

## La aplicación

Una mesa de correo con un asistente.

- Cada correo de la bandeja de entrada se clasifica según a qué compra y a qué paso pertenece.
- El asistente prepara la respuesta o la petición de presupuesto como un borrador real en el buzón. Solo sale cuando quien lleva la jefatura pulsa Enviar, y la aplicación comprueba antes que es exactamente el borrador que ha leído.
- Las hojas de pedido se rellenan a partir de la petición y de la oferta elegida.
- Hay una hoja de cálculo por curso escolar en la que cada artículo lleva un código (petición y línea), y así se sabe quién pidió cada caja.
- Las notas y las respuestas se pueden dictar.

## Cómo está montado

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/purchasing-es-light-mobile.png">
  <img src="../assets/diagrams/purchasing-es-light.png" alt="Llega un correo al buzón. El modelo lo clasifica: qué compra y qué paso. La hoja del curso tiene un código por artículo. El modelo prepara un borrador de correo o una hoja de pedido. Jefatura lo lee y pulsa Enviar. El programa comprueba que es el mismo borrador que se ha leído y sale el correo.">
</picture>

- **Stack:** Python con su propio servidor web pequeño, Claude como modelo, Whisper para el dictado y copias de seguridad nocturnas.
- Empezó como una cadena de flujos de n8n con un chatbot, y su núcleo pasó a una aplicación web en Python cuando el proceso estuvo claro.
- El asistente solo escribe borradores y rellena documentos. El envío lo hace siempre una persona.
- En octubre de 2026 se hizo una prueba de inyección de instrucciones sobre la clasificación real del correo, y no siguió las instrucciones plantadas. Fue una sola prueba, así que no demuestra que la aplicación sea inmune.
- La persona que la usa puede pedir cambios en la aplicación. El asistente trabaja en una copia aparte y el cambio espera una aprobación. Las partes protegidas, como el envío de correo, necesitan a Daniel.

## Quién hizo qué

**Daniel Alarcón** lo diseñó y lo construyó.

**Fernando Irún** construyó algunos de los primeros flujos de n8n mientras averiguábamos cómo automatizar el proceso. La aplicación es de Daniel, y por eso este caso figura aquí como trabajo de Legium y no mío.

## Resultados

Está en uso, pero no hemos medido cuánto tiempo ahorra.

## Conclusiones

Los flujos de n8n nos sirvieron para entender el proceso. Las herramientas de automatización visual van rápido para eso, y cuando el proceso ya se conoce, una aplicación pequeña hecha a medida da más confianza y es más fácil de mantener.

Para la persona que la usa, el código de cada línea de la hoja de cálculo importa más que cualquier cosa que escriba el modelo.
