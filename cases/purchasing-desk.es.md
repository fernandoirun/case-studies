**[Read in English](purchasing-desk.md)** · [Todos los casos](../README.es.md)

# Una mesa de compras para un departamento de instituto de FP

Llega una caja al instituto y nadie se acuerda de para quién era, porque se pidió hace tres semanas. Quien lleva la jefatura del departamento compra el material de todo el profesorado, además de dar clase. Alguien se lo pide por correo, hay que pedir presupuestos, elegir la oferta válida más barata, pasarla por la administración del centro, hacer el pedido, comprobar el albarán y dar el material a quien lo pidió, y así decenas de compras a la vez por una sola bandeja de entrada.

La aplicación la diseñó y la construyó Daniel Alarcón, y está en uso. Yo, Fernando Irún, hice algunos de los primeros flujos de n8n, cuando estábamos averiguando cómo automatizarlo.

<p>
  <img src="../assets/purchasing-desk/orders.png" align="top" width="540" alt="Cada compra con sus siete pasos, quién la pidió y lo siguiente que toca">
  <img src="../assets/purchasing-desk/orders-mobile.png" align="top" width="155" alt="La misma lista en un móvil">
</p>

<p>
  <img src="../assets/purchasing-desk/today.png" align="top" width="345" alt="La página de inicio: hoy, esta semana y los borradores que esperan">
  <img src="../assets/purchasing-desk/inbox.png" align="top" width="345" alt="La bandeja: lo que pide cada correo y el borrador preparado">
</p>

<sub>Las pantallas de verdad de la aplicación, sin su servidor y con profesorado, proveedores y compras inventados. No decimos qué centro es, y el nombre del departamento y el de la persona están cambiados.</sub>

## Cómo funciona

Lo que más le importa a quien la usa es un código. Cada artículo lleva el suyo en la hoja de cálculo del curso, y con eso se sabe quién pidió cada caja.

Los correos se clasifican según la compra y el paso en el que van. El asistente deja la respuesta o la petición de presupuesto como un borrador en el buzón, que sale cuando la jefatura pulsa Enviar, y antes la aplicación comprueba que es el mismo borrador que ha leído. También rellena las hojas de pedido y deja dictar las notas.

La jefatura puede pedir cambios en la propia aplicación. Se hacen en una copia aparte y esperan una aprobación, y los de las partes protegidas, como el envío de correo, necesitan a Daniel.

## Por dentro

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/purchasing-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/purchasing-es-light-mobile.png">
  <img src="../assets/diagrams/purchasing-es-light.png" alt="Llega un correo, el modelo lo clasifica y prepara un borrador o una hoja de pedido, y sale cuando la jefatura lo lee y pulsa Enviar.">
</picture>

Ahora es Python con su propio servidor web, Claude como modelo y Whisper para el dictado, con copia de seguridad cada noche. En octubre de 2026 se probó una vez a colarle instrucciones en la clasificación real del correo y no las siguió.

Empezó como una cadena de flujos de n8n con un chatbot. Eso va rápido y nos sirvió para entender el proceso, pero una aplicación pequeña hecha para esto es más fácil de mantener.
