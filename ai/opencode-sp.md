Sí, lo estás entendiendo bien. Lo que describes se conoce como "context engineering "y es hoy una de las habilidades centrales al trabajar con agentes. Tu intuición del balance es correcta, pero conviene afinarla en algunos puntos.

**El problema tiene dos lados:**

  - Poca información: el agente asume, inventa APIs, ignora convenciones del proyecto o reimplementa algo que ya existe.
  - Demasiada información o información irrelevante: el contexto es finito, y además el rendimiento tiende a degradarse a medida que se llena (el modelo "pierde" detalles, se distrae con ruido, mezcla instrucciones viejas con nuevas). Más contexto no es siempre mejor; lo que importa es la relevancia y densidad.

Un matiz importante: no se trata solo de "darle información al agente", sino también de decidir cuándo y cómo la obtiene. Los agentes pueden explorar el repo por su cuenta (leer archivos, hacer grep). A menudo es mejor darle un buen punto de partida y buenas reglas que volcarle todo de antemano.

**Cómo se traduce esto en herramientas como OpenCode**

Los mecanismos suelen ser de este tipo:

  1. Archivo de reglas del proyecto (tipo `AGENTS.md`) — contexto persistente que se carga siempre. Convenciones, comandos de build/test, arquitectura general. Debe ser corto y de alto valor, porque cuesta tokens en cada conversación.
  2. Referencias a archivos concretos (con `@archivo` o similar) — contexto puntual y dirigido para la tarea actual.
  3. Agentes/subagentes especializados — cada uno con su propio contexto y su propio prompt. Sirven para aislar tareas y evitar que una tarea "contamine" a otra.
  4. Comandos personalizados y skills — instrucciones reutilizables que se cargan solo cuando se necesitan, en vez de estar siempre presentes.
  5. Gestión de sesiones y compactación — empezar sesiones nuevas para tareas distintas, o resumir/compactar cuando la conversación se alarga.
  6. Modos plan vs. build — separar la fase de analizar y planear de la de escribir código ayuda a que el contexto de cada fase sea más limpio.
  7. MCP y herramientas — ojo, cada herramienta conectada también consume contexto (sus descripciones), así que conectar muchas tiene un costo.

Un principio práctico: pensar en capas según la frecuencia de uso. Lo que siempre aplica va en las reglas del proyecto; lo que aplica a ciertas tareas va en comandos/skills; lo que aplica solo a esta tarea va en la conversación o en referencias puntuales.

Dos cosas más que suelen pasar desapercibidas — la calidad de la especificación importa tanto como el contexto: criterios claros de "terminado", ejemplos y tests que el agente pueda ejecutar para verificar su propio trabajo.

Reiniciar o dividir tareas a tiempo suele ser mejor que insistir en una sesión larga y saturada.