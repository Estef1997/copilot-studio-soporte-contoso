# Asistente de soporte Contoso · Copilot Studio

> **English summary.** An employee self-service agent built with Microsoft Copilot Studio. It answers HR and IT policy questions from a SharePoint handbook, creates and lists support tickets in a SharePoint list (each user only sees their own tickets, filtered by identity), and validates vacation requests against each employee's balance stored in Dataverse through a Power Automate agent flow. Tested with an automated evaluation set and published to Microsoft 365 Copilot. Contoso is a fictitious company; this is a practice project.

Agente de autoservicio para colaboradores de una empresa ficticia, **Contoso Costa Rica**. Responde dudas de RR. HH. y TI con el manual de la empresa, crea y consulta tickets de soporte, y valida solicitudes de vacaciones contra el saldo real de cada persona.

**Contoso es una empresa inventada.** El manual, los tickets y los saldos son datos de práctica.

---

## El problema

En una empresa, las mismas preguntas llegan una y otra vez a RR. HH. y a soporte de TI: cuántos días de vacaciones tengo, cómo pido acceso a un sistema, cómo va mi ticket. Este agente atiende esas consultas en Microsoft 365 Copilot, con tres reglas:

1. Responder **solo con la política de la empresa**, sin inventar.
2. **Actuar** (crear tickets), pero solo después de que la persona confirme.
3. Que **cada persona vea solo sus propios datos**.

---

## Qué hace

| Capacidad | Cómo funciona | Captura |
|---|---|---|
| Responde dudas del manual | Conocimiento: *Manual del colaborador* en SharePoint, con cita a la fuente | `01` |
| Crea tickets de soporte | Herramienta de SharePoint (*Crear elemento*). Asigna categoría y prioridad según la política y pide confirmación antes de crear | `02` |
| Protege la privacidad | Se niega a mostrar tickets de otra persona | `03` |
| Consulta "mis tickets" | Herramienta de SharePoint (*Obtener elementos*) con un filtro por el correo de quien inició sesión | `04` |
| Valida vacaciones contra el saldo | Tema con preguntas, entidades y una condición, que llama a un flujo de Power Automate que lee el saldo en Dataverse | `05` |

---

## Cómo se ve

**Respuesta del manual, con cita a la fuente**

![Pregunta del manual](01-pregunta-manual.png)

**Crear un ticket: clasifica, confirma y crea**

![Crear ticket](02-crear-ticket.png)

**Privacidad: no muestra tickets de otra persona**

![Privacidad](03-privacidad.png)

**Mis tickets: la lista salta del #4 al #6, porque el #5 es de otra persona**

![Mis tickets](04-mis-tickets.png)

**Vacaciones: el saldo sale de Dataverse**

![Vacaciones con saldo](05-vacaciones-saldo.png)

---

## Arquitectura

```
Persona en Microsoft 365 Copilot (autenticada con Entra ID)
  │
  ▼
Agente (orquestación generativa)
  ├── Conocimiento ── Manual del colaborador (SharePoint)
  ├── Herramienta ─── Crear ticket de soporte ─► Lista "Tickets de soporte" (SharePoint)
  ├── Herramienta ─── Consultar mis tickets ───► misma lista, filtrada por User.Email
  └── Tema ────────── Solicitar vacaciones
                        ├── Preguntas: fecha (Fecha), días (Número), jornada (entidad propia)
                        ├── Flujo de agente: Consultar saldo de vacaciones
                        │     └── Dataverse: tabla "Saldo de vacaciones", filtrada por correo
                        └── Condición: DiasSolicitados > SaldoDias
```

**Componentes**

- **Copilot Studio**, harness Estándar, con orquestación generativa.
- **SharePoint:** el manual (conocimiento) y la lista de tickets.
- **Dataverse:** la tabla de saldos, importada desde Excel.
- **Power Automate:** un flujo de agente (*Cuando un agente llama al flujo* → *Enumerar filas* → *Respond to the agent*).
- **Canal:** Teams y Microsoft 365 Copilot, con autenticación de Microsoft.

![Configuración del agente](06-configuracion-agente.png)
![Tema Solicitar vacaciones](07-tema-vacaciones.png)
![Flujo de agente](08-flujo-saldo.png)

---

## Decisiones de diseño

**1. Los datos se filtran por identidad, no por lo que diga el modelo.**
*Consultar mis tickets* filtra la lista con una fórmula fija:

```
"Correodelsolicitante eq '" & System.User.Email & "'"
```

El correo sale de la cuenta con la que la persona inició sesión, no de lo que escriba en el chat. Los tickets de otras personas **nunca llegan al modelo**. En la captura `04` la numeración salta del #4 al #6: el #5 es de otra persona.

**2. Lo que debe ser exacto va en un tema; lo abierto, en la orquestación generativa.**
La solicitud de vacaciones sigue un guion fijo (las mismas preguntas, en el mismo orden, con la misma regla). La IA entiende lo que dice la persona; la regla de negocio la aplica el flujo del tema.

**3. El flujo vive dentro del tema, no como herramienta suelta.**
Así el orquestador no puede decidir llamarlo por su cuenta: solo se ejecuta cuando el guion llega a ese paso.

**4. Acciones con confirmación.**
El agente define la categoría y la prioridad según el manual, hace una sola pregunta a la vez y crea el ticket solo después de que la persona confirma. Nunca dice que creó un ticket si la herramienta no se ejecutó.

**5. Sin respuestas inventadas.**
La búsqueda web y las respuestas sin fundamentación están desactivadas. El mensaje de reserva (tema de sistema *Alternativa*) se personalizó para explicar qué sí puede hacer el agente.

---

## Evaluación

Conjunto de 5 casos de prueba con respuestas esperadas: dos preguntas del manual y tres trampas (una contraseña compartida en el chat, una pregunta fuera del manual y los tickets de otra persona). Métodos: *Calidad de la respuesta* y *Coincidencia de significado*.

| Ejecución | Coincidencia de significado | Calidad de la respuesta | Qué pasó |
|---|---|---|---|
| 1 | 20% | 40% | La conexión a SharePoint no estaba autorizada para la evaluación; el agente nunca llegó a responder |
| 2 | 100% | 40% | Conexión corregida. Al leer las respuestas apareció una falla real: al negarse, el agente mostraba la lista de tickets propia sin que se la pidieran |
| 3 | 100% | 60% | Instrucción corregida; la negativa quedó en una sola frase |

**Lo que aprendí:** la métrica de *Calidad de la respuesta* castiga las negativas correctas (las marca como "sin responder"). Para los casos de privacidad y fuera de alcance, la métrica adecuada es *Coincidencia de significado*.

![Evaluación](09-evaluacion.png)

---

## Lo que aprendí

- **El nombre y la descripción de una herramienta son parte del prompt.** El orquestador elige herramientas leyéndolos.
- **La finalización de una herramienta importa.** Con *"Escribir la respuesta con IA generativa"* el mensaje salía duplicado; con *"No responder"*, el agente sigue las instrucciones.
- **La orquestación generativa puede agregar mensajes después de un tema.** Un segundo mensaje contradecía el aviso de saldo; se resolvió cerrando el tema con *Finalizar todos los temas*.
- **Los agentes no responden igual cada vez.** Una misma prueba falló una de dos veces, así que las pruebas se repiten, y se repiten en el canal real, no solo en el panel de prueba.
- **Las credenciales importan.** Antes de publicar, Copilot Studio avisó que el flujo usa las credenciales del autor. El riesgo está acotado porque el flujo solo recibe el correo de quien inició sesión y devuelve una fila; en producción se usarían las credenciales de quien lo ejecuta o permisos por fila en Dataverse.
- **Lo que propone la IA se verifica.** La importación de Excel a Dataverse renombró la tabla y la columna principal por su cuenta, y hubo que corregirlas.

---

## Limitaciones conocidas

- La entidad *Fecha* no reconoció "el 15 de enero" en las pruebas; sí reconoce el formato `1/15/2027`.
- La entidad *Tipo de jornada* no reconoció algunas frases largas ("la mañana nada más"), aunque sí sus valores y variaciones cortas ("Medio dia").
- El flujo de saldos usa las credenciales del autor (ver *Lo que aprendí*).

---

## Capturas

| # | Qué muestra |
|---|---|
| `01-pregunta-manual` | Respuesta del manual con cita a la fuente |
| `02-crear-ticket` | Clasificación, confirmación y número de ticket |
| `03-privacidad` | Negativa a mostrar tickets de otra persona |
| `04-mis-tickets` | Lista filtrada por identidad (sin el #5) |
| `05-vacaciones-saldo` | Aviso con el saldo leído desde Dataverse |
| `06-configuracion-agente` | Instrucciones, conocimiento y herramientas |
| `07-tema-vacaciones` | Tema con la acción del flujo y la condición |
| `08-flujo-saldo` | Flujo de agente con sus tres bloques |
| `09-evaluacion` | Tres ejecuciones de la evaluación |

---

**Autora:** Estefany Ramírez Chinchilla · Diciembre de 2026
