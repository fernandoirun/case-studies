**[Read in English](purchasing-desk.md)** · [Todos los casos](../README.es.md)

# Una mesa de compras para un departamento de instituto de FP

**Cliente:** la jefatura de un departamento de un instituto de FP. Se describe aquí sin identificar a la persona ni al centro.
**Estado:** en uso.
**Equipo:** construido por Daniel Alarcón. Fernando Irún aportó los primeros experimentos de automatización.

## El problema

Quien lleva la jefatura de un departamento compra los materiales que necesita todo el profesorado para dar clase, además de dar clase. Cada compra es una pequeña cadena:

1. Un profesor o una profesora pide material por correo.
2. Se piden presupuestos a los proveedores.
3. Se elige la oferta válida más barata.
4. La administración del centro la aprueba.
5. Se hace el pedido.
6. Se comprueba el albarán contra el pedido.
7. El material llega a quien lo pidió.

Decenas de estas cadenas avanzan en paralelo por una sola bandeja de entrada. El fallo habitual es sencillo: tres semanas después llega una caja y nadie recuerda para quién era.

## Lo que construimos

Una mesa de correo con un asistente.

- **La bandeja de entrada, ordenada.** Cada correo se clasifica según a qué compra y a qué paso pertenece.
- **Borradores, nunca envíos.** El asistente prepara la respuesta o la petición de presupuesto y la deja como borrador. Quien lleva la jefatura la lee y la envía.
- **Hojas de pedido rellenadas** a partir de la petición y de la oferta elegida.
- **Una hoja de cálculo por curso escolar** en la que cada artículo lleva un código (petición y línea), de modo que cada caja se puede rastrear hasta quien la pidió.
- **Dictado** para notas y respuestas.

## Cómo está montado

```
 buzón ──► clasificar ──► ¿qué compra? ¿qué paso?
                               │
                               ▼
                 borrador de respuesta / hoja de pedido / fila de la hoja de cálculo
                               │
                               ▼
                 quien lleva la jefatura revisa y envía
```

- **Stack:** Python con su propio servidor web pequeño, Claude como modelo, Whisper para el dictado y copias de seguridad nocturnas.
- **Historia:** empezó como una cadena de flujos de n8n con un chatbot y pasó a una única aplicación web cuando el proceso estuvo claro.
- **Salvaguarda:** el asistente no tiene permiso para enviar correo ni hacer pedidos. Escribe borradores y rellena documentos.

## Quién hizo qué

**Daniel Alarcón** lo diseñó y lo construyó.

**Fernando Irún** construyó algunos de los primeros flujos de n8n mientras averiguábamos cómo automatizar el proceso. Nada de ese código está en la versión actual, y por eso este caso figura aquí como trabajo de Legium y no mío.

## Resultados

Está en uso. No hemos medido el tiempo ahorrado, así que no damos ninguna cifra.

## Lo que aprendí

- **Empieza con flujos y termina con código.** Las herramientas de automatización visual son una forma rápida de descubrir el proceso. Una vez que se conoce, una aplicación pequeña hecha a medida da más confianza y es más fácil de mantener.
- **La trazabilidad es la función.** Para quien lo usa, el código de cada línea de la hoja de cálculo importa más que cualquier cosa que escriba el modelo.
