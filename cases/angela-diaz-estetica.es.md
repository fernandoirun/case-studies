**[Read in English](angela-diaz-estetica.md)** · [Todos los casos](../README.es.md)

# Ángela Díaz Estética: la aplicación de un centro de estética

Ángela Díaz · Belleza y Medicina Estética es un centro cerca de Madrid que tenía en papel la agenda, las fichas y los números del mes. Ahora lo lleva desde el móvil, con una aplicación que le hacemos en [Legium](legium.es.md) Daniel Alarcón y yo, Fernando Irún, y con un asistente que se llama Angi. El centro la usa a diario y la seguimos desarrollando.

La versión 1.0 se entregó el 24 de noviembre de 2026. Después de la 1.0 han salido siete versiones más, algunas por cosas que pidió la dueña.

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

<sub>Capturas de una copia local, con personas, citas e importes inventados. En la del asistente, lo que contesta el modelo es una respuesta fija de prueba.</sub>

## Míralo funcionando

Son seis vídeos de menos de 35 segundos y no hace falta sonido. En el primero ella se lo pide a su manera, el asistente avisa de que choca con otra cita, y ella cambia la hora y confirma.

https://github.com/user-attachments/assets/7000e079-575c-454d-9e92-0ddd0a165a05

<details>
<summary>Alguien confirma una cita imposible y las reglas del programa la frenan.</summary>
<br>

https://github.com/user-attachments/assets/f01917fb-0e3e-4444-af3e-d50a760acdcf

</details>

<details>
<summary>Dos intentos de engañarlo: una orden escondida en un mensaje y un falso técnico.</summary>
<br>

https://github.com/user-attachments/assets/88895d1e-74fd-4db6-b622-ffb5ff6c4c19

</details>

<details>
<summary>Una ficha de papel, pasada a limpio desde una foto.</summary>
<br>

https://github.com/user-attachments/assets/9cc66739-2439-4b02-bed6-96abe5f74aed

</details>

<details>
<summary>A quién hay que escribir hoy, con cada WhatsApp ya escrito.</summary>
<br>

https://github.com/user-attachments/assets/d6f7264c-e00b-4b62-b19f-8644398aafc6

</details>

<details>
<summary>El día, la agenda y las clientas en el móvil.</summary>
<br>

https://github.com/user-attachments/assets/afdac0c9-ebf9-4b2c-afe3-d444c5b22760

</details>

<sub>La aplicación real en una copia local, con todo inventado. Las respuestas son de un modelo de IA de verdad, grabadas aparte.</sub>

## La agenda y el «ya te llamo»

Antes, para encontrar un hueco o el historial de una clienta, había que buscar a mano. Ahora hay una agenda por persona y por cabina, que avisa si dos citas se pisan, y cada clienta tiene su ficha con los apuntes de salud cifrados. También lleva los bonos, los vales, los gastos y los números del mes. La caja, las deudas y la lista de espera están hechas pero apagadas, para empezar con menos pantallas.

Las clientas que decían «ya te llamo» para reservar la siguiente sesión normalmente no llamaban, y nadie tenía tiempo de ir detrás. Ahora salen en una lista, con el WhatsApp escrito, y hay otra con las que ya tendrían que volver. El mensaje se abre en el WhatsApp Business que el centro ya usaba, y la dueña lo lee y pulsa enviar. Si es para mucha gente, se salta a quien no quiere mensajes. Las horas que ahorra todo esto todavía no las hemos medido.

## Angi

Es la piña con gafas de las capturas. Le escribes, le hablas o le mandas una foto, y con «pasa a Marta al jueves a las cinco» te deja el cambio preparado para que lo confirmes con un toque. Casi todo se puede deshacer un rato. Alguna cosa pequeña, como crear una cita, la puede hacer sin preguntar si lo activas, pero mover o anular citas, cambiar los datos de alguien o tocar dinero o salud se confirma siempre.

Un día se le cerraban los ojos mientras yo usaba la aplicación. Parecía cansada y lo cambiamos. Ahora se duerme si nadie toca nada en tres minutos.

Con la voz dimos más vueltas. Las primeras sonaban a robot, y hacerla en la Raspberry Pi lo descartamos por lo mismo. Estuvimos a punto de usar Azure y una semana después elegí una que se hace justo ahí, en la Raspberry. Si reconoce algo de salud en un mensaje no lo lee en alto, dice una frase fija.

El audio de lo que le dictas no sale del servidor y se borra. El texto y la foto sí salen, porque para contestar usa un modelo de IA de fuera, al que solo le llega lo que puede ver quien pregunta.

## Quién hizo qué

El 16 de diciembre de 2026, 152 de los 291 commits de la rama de producción llevaban mi nombre, contando fusiones.

**Fernando Irún**
- Las instrucciones actuales de Angi, sus habilidades y el escudo contra la manipulación, sobre la base de Daniel, que ya trataba los datos de fuera como información.
- Que Angi sepa en qué pantalla estás y te lleve a otra.
- Sus respuestas habladas, el modo manos libres y la exportación a Excel.
- Los envíos masivos y el canal de WhatsApp, con tutoriales.
- El registro de actividad. Cada línea va firmada y atada a la anterior, y se nota si alguien toca una. Parte de lo que hace falta para comprobarlo se guarda fuera de la base de datos.
- Los vales de cumpleaños y de tarjeta de sellos, las deudas, los gastos, la lista de espera y el catálogo de servicios. La caja y las tarjetas regalo las empezó Daniel y yo las amplié.
- Que la cuenta de mantenimiento no pueda abrir los apuntes de salud desde la aplicación.
- Los números de versión y las «Novedades» de la 1.1 a la 1.7, que llevan trabajo de los dos.

**Daniel Alarcón**
- La primera versión, con el primer asistente, y el diseño general.
- La primera versión de la caja, las tarjetas regalo y los bonos, y el motor que pasa la voz a texto.
- La arquitectura de seguridad y la protección de datos, con los apuntes de salud y el chat cifrados.
- El despliegue, la copia de pruebas, la monitorización y las alertas.
- El diseño visual, la integración con Instagram y el panel de mejoras.

## Por dentro

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="../assets/diagrams/angela-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="../assets/diagrams/angela-es-light-mobile.png">
  <img src="../assets/diagrams/angela-es-light.png" alt="Lo que pide el equipo pasa por los permisos, Angi pregunta a un modelo de IA de fuera, y la propuesta se comprueba y se confirma con un toque antes de llegar a los datos del centro.">
</picture>

Python con FastAPI, SQLite, React con TypeScript y modelos Claude, en Docker. Angi no escribe en la base de datos, elige de una lista cerrada de acciones y el servidor mira si quien se lo pide tiene permiso. Si el modelo no contesta, la aplicación sigue funcionando.

La versión 1.7 tiene 1.191 pruebas automáticas. Aparte hay una prueba rápida contra el modelo real, con 49 peticiones, algo más de la mitad ataques, que sirve para encontrar fallos y no demuestra que sea seguro. El 9 de diciembre de 2026, antes de la versión 1.7 y en la copia de pruebas, salieron bien 48 y en la que falló no se escapó nada. Cómo está pensado lo explico en [Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md).
