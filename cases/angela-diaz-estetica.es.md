**[Read in English](angela-diaz-estetica.md)** · [Todos los casos](../README.es.md)

# Ángela Díaz Estética: un centro que funcionaba en papel

**Cliente:** Ángela Díaz · Belleza y Medicina Estética, un centro de belleza y medicina estética cerca de Madrid.
**Estado:** en producción desde el 24 de noviembre de 2026. La versión 1.7 salió el 16 de diciembre de 2026.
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

El centro funcionaba en papel: la agenda, las fichas de clientes y todo lo que había entre medias.

- Encontrar un hueco libre o el historial de una clienta o un cliente obligaba a buscar a mano.
- Quienes decían «ya te llamo» para reservar su siguiente sesión, en su mayoría no llamaban, y nadie tenía tiempo de ir detrás.
- No había una forma rápida de ver cómo había ido el mes.
- La dueña rinde al máximo cara a cara con las clientas. Cada minuto de gestión es un minuto menos con ellas.

## Lo que construimos

Una aplicación web instalable que el equipo usa desde el móvil, con un asistente llamado Angi.

- **Agenda** por persona y por cabina, con bloqueos, días cerrados, lista de espera y avisos de solapamiento.
- **Fichas de clientes** con etiquetas e historial de tratamientos. Las notas de salud están cifradas.
- **Caja**, bonos, tarjetas regalo, deudas y gastos.
- **«Los números»**: ingresos y clientes por periodo, cuánto se llena la agenda, clientes que han vuelto e informe en PDF.
- **Seguimiento**: dos listas, «Les toca volver» y «Ya te llamo». Cada entrada trae un mensaje de WhatsApp ya escrito. La aplicación no prepara dos recordatorios de «volver» para la misma persona en siete días.
- **Angi, el asistente.** Se le puede escribir, hablar o enviar una foto. «Pasa a Marta al jueves a las cinco», o la foto de una ficha escrita a mano, se convierte en una acción preparada.

### WhatsApp, de dos maneras

El centro ya vivía en WhatsApp Business, así que la aplicación trabaja con él y no a su alrededor.

1. **Un toque, enviado por una persona (en uso).** La aplicación redacta el mensaje a partir de plantillas que el centro puede editar y abre WhatsApp con él listo. La dueña lo lee y pulsa enviar. Los envíos masivos salen por tandas.
2. **La API oficial de WhatsApp Business (construida, a la espera de activación).** Las plantillas y los webhooks mediante la Cloud API de Meta están implementados y apagados hasta que aprueben la cuenta de empresa del centro.

### Voz y fotos

- La voz se transcribe en el propio servidor de la aplicación, no en un servicio externo, y el audio se borra después.
- Angi puede contestar en voz alta. Nada relacionado con la salud se lee nunca en voz alta.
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
- **El asistente nunca toca la base de datos.** Solo puede proponer acciones de una lista fija. Cada una se valida, se muestra a la persona, se confirma con un toque y se puede deshacer.
- **Un escudo contra la manipulación.** El texto que aparece dentro de una foto o de un mensaje de un cliente se trata como datos. Una batería de ataques de prueba se ejecuta como parte de la suite de pruebas.
- **Dos entornos.** Una copia de preproducción con datos inventados, donde se prueba cada cambio antes de que lo vea el centro.
- **Pruebas:** unas 950 pruebas automáticas, que cubren permisos, dinero que no debe contarse dos veces y ataques al asistente.

## Quién hizo qué

**Fernando Irún** (304 de los 540 commits del historial de la aplicación):
- Las 17 habilidades de Angi, el nuevo prompt y el escudo contra la manipulación.
- Que Angi sepa en qué pantalla estás, y la navegación tipo «llévame a…».
- Los envíos masivos y el canal de WhatsApp, con tutoriales dentro de la aplicación.
- Tarjetas regalo, bonos, la caja y el catálogo de productos.
- La salida de voz y la exportación a Excel. El modo manos libres y rellenar una ficha a partir de una foto están en pruebas.
- Los números de versión y las «Novedades» dentro de la aplicación en las versiones de la 1.1 a la 1.7.

**Daniel Alarcón:**
- La primera versión y el diseño general.
- La arquitectura de seguridad y la protección de datos (notas de salud y chat cifrados).
- El despliegue, el entorno de preproducción, la monitorización y las alertas.
- El diseño visual, la integración con Instagram y el panel de mejoras.

## Resultados

Lo que podemos afirmar hoy:

- El centro trabaja con la aplicación desde el 24 de noviembre de 2026, y en tres semanas salieron siete versiones a partir de lo que pidió el equipo.
- En una comparación a ciegas con un mismo conjunto de peticiones del día a día, el asistente actual sacó 51 puntos sobre 54 frente a los 44 sobre 54 del anterior. Es una evaluación interna nuestra, no una referencia externa.

Lo que todavía no podemos afirmar: horas ahorradas ni clientes recuperados. La aplicación registra los clientes que vuelven y estima el tiempo ahorrado, y publicaremos esas cifras cuando haya un trimestre completo de uso real detrás.

## Lo que aprendí

- **Un asistente se gana la confianza si se puede deshacer.** El equipo empezó a dictarle a Angi cuando vio que cualquier acción se podía revertir.
- **Ve a donde la gente ya está.** Abrir WhatsApp con el mensaje escrito funcionó mejor que cualquier integración «más lista» desde el primer día.
- **Los datos de salud cambian cada decisión.** Qué se registra, qué se lee en voz alta y qué puede ver el modelo fueron preguntas de diseño antes de ser código.
