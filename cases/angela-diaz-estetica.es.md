**[Read in English](angela-diaz-estetica.md)** · [Todos los casos](../README.es.md)

# Ángela Díaz Estética: del papel a una aplicación

**Cliente:** Ángela Díaz · Belleza y Medicina Estética, un centro de belleza y medicina estética cerca de Madrid.  
**Estado:** el centro ya la usa, y sigue en desarrollo. La versión 1.0 se entregó el 24 de noviembre de 2026; la versión 1.7 es del 16 de diciembre de 2026.  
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

El centro ya vivía en WhatsApp Business, así que la aplicación trabaja con él y no a su alrededor.

1. **Un toque, enviado por una persona (ya en la aplicación).** La aplicación redacta el mensaje a partir de plantillas que el centro puede editar y abre WhatsApp con él listo. La dueña lo lee y pulsa enviar. Los envíos masivos salen por tandas.
2. **La API oficial de WhatsApp Business (construida, apagada).** Las plantillas y los webhooks mediante la Cloud API de Meta están implementados. De momento solo se han probado contra una simulación del servicio de Meta, no contra el real.

### Voz y fotos

- La voz se transcribe en el propio servidor de la aplicación, no en un servicio externo, y el audio se borra después.
- Angi puede contestar en voz alta. En producción está pensado para usar un servicio de voz en la nube en una región de la UE. Los mensajes marcados o detectados como de salud se sustituyen por una frase fija antes de llegar a él. El texto del asistente lo procesa un modelo de IA externo.
- A las fotos se les quitan los metadatos de ubicación y de dispositivo antes de guardarlas.

## Cómo está montado

```
 móvil (aplicación web instalable)
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ API                                         │
 │  una sola puerta de permisos: quién ve qué  │
 │  agenda · clientes · caja · números         │
 │                                             │
 │  Angi ──► propone una acción de una lista   │
 │           cerrada ──► una persona confirma  │
 │                       (y puede deshacer)    │
 └───────┬───────────────────────┬─────────────┘
         │                       │
   base de datos           modelo de lenguaje
   (notas de salud         (con tope diario; la app
   cifradas)               sigue funcionando a mano
                           si el modelo no responde)
```

- **Stack:** Python y FastAPI, SQLite, React con TypeScript como aplicación instalable, modelos Claude (uno más grande para la conversación y uno pequeño para mensajes cortos), empaquetado con Docker.
- **El asistente nunca escribe directamente en la base de datos.** Solo puede proponer acciones de una lista cerrada de 66 tipos. El servidor valida cada una con los permisos de quien habla. Por defecto, cada una se confirma con un toque. Nueve tipos pequeños, como crear una cita o una etiqueta, pueden hacerse sin preguntar si la persona lo activa. Mover o anular citas, cambiar los datos de una clienta, la salud y el dinero siempre preguntan antes. Lo aplicado se puede deshacer durante un tiempo limitado, salvo un aviso a soporte.
- **Un escudo contra la manipulación.** El texto que aparece dentro de una foto o de un mensaje de un cliente se trata como datos. Las pruebas automáticas cubren la parte del escudo que vive en el servidor. Aparte, una batería de 33 ataques se lanza a mano contra el modelo real; los 33 se superaron en preproducción el 9 de diciembre de 2026. Lo tratamos como una prueba rápida, no como una garantía.
- **Dos entornos.** Una copia de preproducción con datos inventados, donde se prueba cada cambio antes de que lo vea el centro.
- **Pruebas:** unas 950 pruebas automáticas, que cubren permisos, dinero que no debe contarse dos veces y ataques al asistente.

## Quién hizo qué

**Fernando Irún** (308 de los 540 commits de todas las ramas; 152 de 291 en la rama de producción, contando fusiones):
- El nuevo prompt de Angi, su sistema de habilidades y el escudo contra la manipulación. La versión de producción tiene 13 habilidades; otras 17 se añadieron en preproducción el 9 de diciembre.
- Que Angi sepa en qué pantalla estás, y la navegación tipo «llévame a…».
- Los envíos masivos y el canal de WhatsApp, con tutoriales dentro de la aplicación.
- Los vales de cumpleaños y de tarjeta de sellos, las deudas, los gastos, la lista de espera y el catálogo de servicios. También amplié la caja y las tarjetas regalo, que empezó Daniel.
- Las respuestas habladas de Angi, el modo manos libres y la exportación a Excel. Rellenar una ficha de tratamiento a partir de una foto está en preproducción.
- Un registro de actividad que delata cualquier cambio: cada línea va firmada y encadenada a la anterior, y la cadena se comprueba cada noche.
- La regla de que la cuenta de administración de Legium no puede ver datos de salud, con una prueba que lo comprueba.
- Los números de versión y las «Novedades» dentro de la aplicación en las versiones de la 1.1 a la 1.7. Las versiones llevan trabajo de los dos.

**Daniel Alarcón:**
- La primera versión, con el primer asistente, y el diseño general.
- La primera versión de la caja, las tarjetas regalo y los bonos de sesiones, y el motor que pasa la voz a texto.
- La arquitectura de seguridad y la protección de datos (notas de salud y chat cifrados).
- El despliegue, el entorno de preproducción, la monitorización y las alertas.
- El diseño visual, la integración con Instagram y el panel de mejoras.

## Resultados

Lo que podemos afirmar hoy:

- La versión 1.0 se entregó al centro el 24 de noviembre de 2026. Después salieron siete versiones más, con fecha del 1 al 16 de diciembre, algunas a partir de peticiones de la propia dueña.
- En preproducción comparamos el asistente con y sin las habilidades nuevas en 17 peticiones del día a día, una pasada cada una, puntuadas a ciegas por otro modelo de IA: 51 sobre 54 con ellas y 44 sobre 54 sin ellas. Nueve peticiones sacaron la nota máxima de las dos formas. Es una evaluación interna pequeña, no una referencia externa.

Lo que todavía no podemos afirmar: horas ahorradas, clientes recuperados ni cuánto lo usa el equipo. Publicaremos cifras cuando haya un trimestre completo de uso real detrás.

## Lo que aprendí

- **Lo que hace un asistente se tiene que poder deshacer.** Confirmar antes y deshacer después es lo que hace razonable dejar que un modelo prepare cambios en una agenda.
- **Ve a donde la gente ya está.** Abrir WhatsApp con el mensaje ya escrito no pide aprender nada nuevo ni esperar la aprobación de Meta.
- **Los datos de salud cambian cada decisión.** Qué se registra, qué se lee en voz alta y qué puede ver el modelo fueron preguntas de diseño antes de ser código.
