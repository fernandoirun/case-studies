**[Read in English](angela-diaz-estetica.md)** · [Todos los casos](../README.es.md)

# Ángela Díaz Estética: del papel a una aplicación

**Cliente:** Ángela Díaz · Belleza y Medicina Estética, un centro de belleza y medicina estética cerca de Madrid.  
**Estado:** en marcha. El centro ya trabaja con ella a diario, y la seguimos desarrollando. La versión 1.0 se entregó el 24 de noviembre de 2026; la versión 1.7 es del 16 de diciembre de 2026.  
**Equipo:** Fernando Irún y Daniel Alarcón (Legium).

<p>
  <img src="../assets/angela-diaz-estetica/today-mobile.png" width="230" alt="Pantalla «Hoy»: las próximas citas y lo que hay que hacer">
  <img src="../assets/angela-diaz-estetica/assistant-done-mobile.png" width="230" alt="El asistente tras confirmar una acción, con «Deshacer» en cada paso">
  <img src="../assets/angela-diaz-estetica/follow-up-call-back-mobile.png" width="230" alt="Seguimiento de una clienta que dijo «ya te llamo», con el WhatsApp escrito">
  <img src="../assets/angela-diaz-estetica/agenda-mobile.png" width="230" alt="Agenda del día, una columna por persona">
</p>

<p>
  <img src="../assets/angela-diaz-estetica/metrics-desktop.png" width="700" alt="Los números: el dinero por meses">
  <img src="../assets/angela-diaz-estetica/agenda-week-desktop.png" width="700" alt="Agenda de la semana en el ordenador">
</p>

<sub>Pantallas de una copia local con personas, citas e importes inventados. En la captura del asistente la respuesta del modelo es una respuesta fija de prueba; validar la acción, confirmarla y deshacerla es el comportamiento real de la aplicación.</sub>

## Míralo funcionando

Seis vídeos de menos de 35 segundos. No hace falta sonido. Pulsa un título para abrir su vídeo.

**Pídeselo.** Se lo pide a su manera, el asistente avisa de un choque, ella cambia la hora y confirma.

https://github.com/user-attachments/assets/7000e079-575c-454d-9e92-0ddd0a165a05

<details>
<summary><b>El programa decide.</b> Alguien confirma una cita imposible. La frenan las reglas, no la IA.</summary>
<br>

https://github.com/user-attachments/assets/f01917fb-0e3e-4444-af3e-d50a760acdcf

</details>

<details>
<summary><b>Un engaño que no cuela.</b> Una orden escondida en un mensaje y un falso técnico.</summary>
<br>

https://github.com/user-attachments/assets/88895d1e-74fd-4db6-b622-ffb5ff6c4c19

</details>

<details>
<summary><b>Del papel a la ficha.</b> Una foto de la ficha de papel. El asistente la pasa a limpio y ella la confirma.</summary>
<br>

https://github.com/user-attachments/assets/9cc66739-2439-4b02-bed6-96abe5f74aed

</details>

<details>
<summary><b>A quién escribir.</b> La lista del día, con cada WhatsApp ya escrito.</summary>
<br>

https://github.com/user-attachments/assets/d6f7264c-e00b-4b62-b19f-8644398aafc6

</details>

<details>
<summary><b>El centro en el móvil.</b> El día, la agenda y las clientas.</summary>
<br>

https://github.com/user-attachments/assets/afdac0c9-ebf9-4b2c-afe3-d444c5b22760

</details>

<sub>La aplicación real en una copia local, con personas, citas e importes inventados. Donde habla el asistente, las palabras son de un modelo de IA real, que contesta a la petición exacta que prepara la aplicación. Grabamos las respuestas aparte y las reproducimos en la aplicación.</sub>

Cómo está pensado este asistente, con sus habilidades, su seguridad y sus pruebas, está contado paso a paso en **[Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md)**.

## El problema

Cuando empezamos, el centro funcionaba en papel: la agenda, las fichas de clientes y todo lo que había entre medias.

- Encontrar un hueco libre o el historial de una clienta o un cliente obligaba a buscar a mano.
- Quienes decían «ya te llamo» para reservar su siguiente sesión, en su mayoría no llamaban, y nadie tenía tiempo de ir detrás.
- No había una forma rápida de ver cómo había ido el mes.
- La dueña rinde al máximo cara a cara con las clientas. Cada minuto de gestión es un minuto menos con ellas.

## Lo que construimos

Una aplicación web instalable, pensada para el móvil del equipo, con un asistente llamado Angi.

- **Agenda** por persona y por cabina, con bloqueos, días cerrados, lista de espera y avisos de solapamiento.
- **Fichas de clientes** con etiquetas e historial de tratamientos. Las notas de salud están cifradas.
- **Caja**, bonos de sesiones, vales, tarjetas regalo, deudas y gastos. La caja, la lista de deudas y la lista de espera están construidas, pero apagadas en la configuración de producción, para empezar con menos pantallas.
- **«Los números»**: ingresos y clientes por periodo, cuánto se llena la agenda, clientes que han vuelto e informe en PDF.
- **Seguimiento**: dos listas, «Les toca volver» y «Ya te llamo». Cada entrada trae un mensaje de WhatsApp ya escrito. La aplicación no prepara dos recordatorios de «volver» para la misma persona en siete días.
- **Angi, el asistente.** Se le puede escribir, hablar o enviar una foto. «Pasa a Marta al jueves a las cinco», o la foto de una ficha de papel, se convierte en una acción preparada.

### WhatsApp, de dos maneras

El centro ya vivía en WhatsApp Business, así que la aplicación se apoya en él en vez de intentar sustituirlo.

1. **Un toque, enviado por una persona (ya en la aplicación).** La aplicación redacta el mensaje a partir de plantillas que el centro puede editar y abre WhatsApp con él listo. La dueña lo lee y pulsa enviar. Los envíos masivos salen por tandas y dejan fuera a quien ha dicho que no quiere mensajes; los comerciales dicen además cómo dejar de recibirlos.
2. **La API oficial de WhatsApp Business (construida, apagada).** Las plantillas y los webhooks mediante la Cloud API de Meta están implementados. De momento solo se han probado contra una simulación del servicio de Meta, no contra el real.

### Voz y fotos

- La voz se transcribe en el propio servidor de la aplicación, no en un servicio externo, y el audio se borra después.
- Angi puede contestar en voz alta. En producción está pensado para usar un servicio de voz en la nube en una región de la UE. Los mensajes marcados o detectados como de salud se sustituyen por una frase fija antes de llegar a él.
- A las fotos se les quitan los metadatos de ubicación y de dispositivo antes de guardarlas.

### Qué sale de la aplicación

Para contestar, el asistente envía a un modelo de IA externo el texto y, si se le manda una, la foto. Recibe solo lo que puede ver quien pregunta. El resto de la aplicación funciona sin él.

## Cómo está montado

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/angela-es-light-mobile.png">
  <img src="../assets/diagrams/angela-es-light.png" alt="El equipo habla, escribe o manda una foto. Una sola puerta comprueba quién ve qué. El asistente, Angi, junta lo justo para preguntar a un modelo de IA que está fuera de la aplicación y solo propone. La propuesta se comprueba con una lista cerrada de 66 acciones, por defecto una persona la confirma con un toque, llega a los datos del centro y queda en un registro encadenado.">
</picture>

- **Stack:** Python y FastAPI, SQLite, React con TypeScript como aplicación instalable, modelos Claude (uno más grande para la conversación y uno pequeño para mensajes cortos), empaquetado con Docker.
- **Si el modelo no responde, la aplicación sigue funcionando a mano.** Y su uso tiene un tope diario.
- **El asistente nunca escribe directamente en la base de datos.** Solo puede proponer acciones de una lista cerrada de 66 tipos. El servidor valida cada una con los permisos de quien habla. Por defecto, cada una se confirma con un toque. Nueve tipos pequeños, como crear una cita o una etiqueta, pueden hacerse sin preguntar si la persona lo activa. Mover o anular citas, cambiar los datos de una clienta y todo lo que toque salud o dinero se confirma siempre. Casi todo lo aplicado se puede deshacer durante un tiempo limitado. Las excepciones son un aviso a soporte y lo que ya ha seguido adelante, como una cita nueva que ya se ha cobrado.
- **Un escudo contra la manipulación.** El texto que aparece dentro de una foto o de un apunte guardado se trata como datos. Las pruebas automáticas cubren la parte del escudo que vive en el servidor. Aparte, una batería de peticiones, algo más de la mitad ataques, se lanza a mano contra el modelo real. En la última pasada anotada, en la copia de pruebas el 9 de diciembre de 2026, una semana antes de la versión 1.7, salieron bien 48 de 49; en la que falló no se escapó nada. Lo tratamos como una prueba rápida, no como una garantía.
- **Dos entornos.** Cada cambio se prueba en una copia aparte antes de que lo vea el centro.
- **Pruebas:** 1.191 pruebas automáticas en la versión 1.7, que cubren permisos, dinero que no debe contarse dos veces y ataques al asistente.
- **¿Ayudaron las habilidades nuevas?** Comparamos la versión nueva del asistente con la anterior en 17 peticiones del día a día, fuera de la aplicación, una pasada cada una, puntuadas a ciegas por otro modelo de IA: 51 sobre 54 la nueva y 44 sobre 54 la anterior. Nueve peticiones sacaron la nota máxima con las dos. Es una evaluación interna pequeña, no una referencia externa.

## Quién hizo qué

**Fernando Irún:**
- Las instrucciones actuales de Angi, su sistema de habilidades y el escudo contra la manipulación, sobre la base de Daniel, que ya trataba los datos de fuera como información. La versión que tiene el centro lleva 13 habilidades; la copia de pruebas, 32.
- Que Angi sepa en qué pantalla estás, y la navegación tipo «llévame a…».
- Los envíos masivos y el canal de WhatsApp, con tutoriales dentro de la aplicación.
- Los vales de cumpleaños y de tarjeta de sellos, las deudas, los gastos, la lista de espera y el catálogo de servicios. También amplié la caja y las tarjetas regalo, que empezó Daniel.
- Las respuestas habladas de Angi, el modo manos libres y la exportación a Excel. Rellenar una ficha de tratamiento a partir de una foto sigue en la copia de pruebas.
- Un registro de actividad pensado para que se note si alguien lo toca: cada línea va firmada y encadenada a la anterior.
- La regla de que, dentro de la aplicación, la cuenta de mantenimiento no puede abrir los apuntes de salud, con una prueba que lo comprueba.
- Los números de versión y las «Novedades» dentro de la aplicación en las versiones de la 1.1 a la 1.7. Las versiones llevan trabajo de los dos.

**Daniel Alarcón:**
- La primera versión, con el primer asistente, y el diseño general.
- La primera versión de la caja, las tarjetas regalo y los bonos de sesiones, y el motor que pasa la voz a texto.
- La arquitectura de seguridad y la protección de datos (notas de salud y chat cifrados).
- El despliegue, la copia de pruebas, la monitorización y las alertas.
- El diseño visual, la integración con Instagram y el panel de mejoras.

Para quien lea código: 152 de los 291 commits de la rama de producción son míos, contando fusiones.

## Resultados

Lo que podemos afirmar hoy:

- **El centro ya trabaja con la aplicación a diario, y está dando buen resultado.** La agenda, las fichas y los números del mes, que estaban en papel, se llevan ahora desde el móvil. La lista de a quién escribir sale con cada mensaje redactado.
- La versión 1.0 se entregó al centro el 24 de noviembre de 2026. Después salieron siete versiones más, con fecha del 1 al 16 de diciembre, algunas a partir de peticiones de la propia dueña.

Lo que todavía no podemos afirmar: cuántas horas ahorra ni cuántos clientes recupera. No lo hemos medido. Publicaremos cifras cuando haya un trimestre completo de uso detrás.

## Lo que aprendí

- **Lo que hace un asistente se tiene que poder deshacer.** Confirmar antes y deshacer después es lo que hace razonable dejar que un modelo prepare cambios en una agenda.
- **Ve a donde la gente ya está.** Abrir WhatsApp con el mensaje ya escrito no pide aprender nada nuevo ni esperar la aprobación de Meta.
- **Los datos de salud cambian cada decisión.** Qué se registra, qué se lee en voz alta y qué puede ver el modelo fueron preguntas de diseño antes de ser código.
