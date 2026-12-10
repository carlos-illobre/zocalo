# Capítulos

Un capítulo por módulo de Zócalo, con el mismo nombre que el módulo en el código. El número es fijo y
sigue el orden lógico de la plataforma: lo que tiene toda aplicación primero (00 a 07) y las
extensiones después (08 a 13). Un capítulo nuevo va al final.

Cada uno tiene `summary.md` (se lee primero), `rules.md` (las reglas vigentes, con sus escenarios) y
`screens.md` (qué se tiene que poder hacer en cada pantalla y qué maqueta vale). Describen el estado
actual; la historia está en los commits.

Las reglas no nombran ningún rubro: dicen «la aplicación» (la que se arma con Zócalo), «el negocio»
(quien la usa) y «la instalación» (la de un negocio). Donde una regla necesita algo que solo la
aplicación sabe, lo dice y nombra el punto donde la aplicación lo pone (abajo, «Lo que pone la
aplicación»).

| Capítulo | Qué cubre | Entrega | Estado |
|---|---|---|---|
| 00 · La aplicación ([`00-app`](00-app/summary.md)) | El marco, el menú, el foco y «Otras cosas», la luz de conexión, la versión nueva, el manual, los formatos y los colores | Núcleo | Reglas aprobadas |
| 01 · Entrar ([`01-sign-in`](01-sign-in/summary.md)) | Entrar y salir, y el marco vacío al que se llega | Núcleo | Programado en la primera aplicación y aprobado |
| 02 · Personas ([`02-users`](02-users/summary.md)) | Personas, roles, permisos y sesiones | Núcleo simplificado; «Usuarios completo» | Etapa a programada; etapa b aprobada |
| 03 · Celular y computadora ([`03-device-link`](03-device-link/summary.md)) | Vincular, espejo, lector de códigos, fotos para la computadora | Núcleo; el espejo es «Espejo» | Aprobado |
| 04 · Configuración del dispositivo ([`04-device-settings`](04-device-settings/summary.md)) | Lo que cada persona elige para sí misma, y lo suyo | Núcleo simplificado; «Configuración completa» | Etapa a programada y probada; etapa b aprobada |
| 05 · Quién hizo qué ([`05-audit-log`](05-audit-log/summary.md)) | El registro de cada acción y cómo se consulta | Núcleo | Programado |
| 06 · Administración ([`06-administration`](06-administration/summary.md)) | Lo que un Administrador fija para todos, y las anomalías | Núcleo simplificado; «Administración completa» | Programado |
| 07 · Tienda de extensiones ([`07-extension-store`](07-extension-store/summary.md)) | Ver las extensiones e instalarlas o desinstalarlas | Núcleo | Reglas y maqueta 1.5 aprobadas |
| 08 · Sin conexión ([`08-offline`](08-offline/summary.md)) | Entrar y trabajar sin internet, y lo que el servidor revisa al volver | «Sin conexión» | Etapa a programada; etapa b aprobada |
| 09 · Mejoras y errores ([`09-tickets`](09-tickets/summary.md)) | Avisar de un error o pedir una mejora | «Mejoras y errores» | Aprobado |
| 10 · La IA ([`10-ai`](10-ai/summary.md)) | La clave, los modelos, el tope y los interruptores de la IA | «IA» | Aprobado y programado |
| 11 · Conectar una IA ([`11-mcp`](11-mcp/summary.md)) | Una IA de afuera usa la aplicación por MCP, como la persona que la conectó | «Conectar una IA» | Reglas y maqueta 1.5 aprobadas |
| 12 · Procesos ([`12-processes`](12-processes/summary.md)) | Los procesos del negocio, dibujados | «Procesos» | Aprobado |
| 13 · Atajos de teclado ([`13-keyboard-shortcuts`](13-keyboard-shortcuts/summary.md)) | La navegación con las flechas, las letras con Alt, las teclas de cada pantalla y cambiarlas, en la computadora | «Atajos de teclado» | Reglas aprobadas; falta su maqueta 1.5 |

Qué es del núcleo y qué es una extensión, por capítulo: la sección «El núcleo y las extensiones» de
las reglas de cada uno y la línea «Entrega» de su resumen; la lista de las extensiones de Zócalo, en
[07 · R7.2](07-extension-store/rules.md).

Qué funciona sin internet y qué no: [what-needs-internet.md](what-needs-internet.md).

## Lo que pone la aplicación

Cada punto es un lugar con nombre donde la aplicación pone lo suyo, sin tocar las reglas de Zócalo
(ADR-020). Las reglas lo nombran entre comillas: «punto «El menú»».

| Punto | Qué pone la aplicación | Dónde lo usa Zócalo |
|---|---|---|
| El menú | Sus partes, sus pestañas, la pestaña fija del celular y las pantallas que suma a Administración | 00 · R1.1; 06 · R1.10 |
| Los números del menú | Lo que cuenta el número de cada parte y pestaña suya | 00 · R1.9 |
| Los importes sensibles | Qué importes oculta el ojo de la barra de arriba, y cuáles se ven siempre | 00 · R1.13 |
| La marca | El logo, el nombre y el nombre de la instalada; las paletas son de Zócalo (04 · R11) | 00; 04 · R4.5, R4.7 |
| Cómo se llama el negocio | Cómo nombra a su negocio en los textos que Zócalo escribe con «el negocio» | 07 · R1.5 |
| La entrada | Los textos y la imagen de la entrada | 01 · R7.1 |
| Los formatos | Cuántos decimales lleva cada importe y sus unidades | 00 · R8.2, R8.3 |
| Lo privado | Una sola lista de los datos personales de afuera; cada uso la cita y dice qué deja pasar: qué se tapa, qué no se anota con su valor, qué no va en la copia y qué no sale hacia una IA, además de lo que esconde un permiso | 00 · R9.4; 05 · R2.5; 08 · R6.3; 09 · R3.1; 11 · R4.2 |
| Los colores con significado | Los elementos que tienen su color, siempre el mismo | 00 · R11.10 |
| Los permisos | Sus grupos y sus permisos, y cuáles incluyen a otros | 02 · R7.1; 05 · R3.1 |
| Los permisos del Superadministrador | Los permisos que solo tiene ese rol | 02 · R7.4; 06 · R1.4; 10 · R2.4 |
| Los roles fijos | Sus roles fijos, con sus permisos | 02 · R8 |
| Los ajustes para todos | Sus ajustes, en sus grupos, con rango y valor de arranque | 06 · R1.3 |
| Los tipos de anomalía | Sus tipos, con lo que muestran y cómo se cierran | 06 · R9.8 |
| Lo que resuelve una anomalía | Lo que ofrece cada tipo para resolverla | 06 · R9.10 |
| Los grupos de Quién hizo qué | Un grupo por cada parte suya | 05 · R2.1 |
| El lector | Qué pantallas piden un código y cuáles leen de corrido | 03 · R9 |
| Las fotos | Qué pantallas le piden una foto al celular, de qué tamaño, y qué fotos pide cada dispositivo al espejar | 03 · R6.2, R10 |
| Lo que se hace sin conexión | Qué se hace sin conexión, qué revisa el servidor de cada cosa y qué hace el rechazo | 08 · R4.1, R8, R11.5 |
| La copia | Qué cosas y qué datos van en la copia del dispositivo | 08 · R6.2 |
| Las excepciones de la copia | Cada dato privado que sí va en la copia, con su porqué | 08 · R6.3 |
| Las extensiones de la aplicación | Sus extensiones, con lo que agregan y lo que necesitan | 07 · R7.2 |
| Lo que está en curso | Lo que impide desinstalar cada extensión suya | 07 · R4.3 |
| Los usos de la IA | Qué hace la IA en cada uso, su modelo y su camino sin IA | 10 · R1.7 |
| Las funciones para una IA conectada | Las funciones de leer y de cambiar, lo que nunca sale y qué textos son de afuera | 11 · R4, R6, R9.1 |
| Los procesos que trae | Los procesos del sistema, dibujados, y de qué extensión depende cada uno | 12 · R6.1, R6.5 |
| Los atajos de arranque | Las teclas de arranque de las acciones de sus pantallas | 13 · R4.1 |

## Las maquetas

Las maquetas de las pantallas de Zócalo son las de la versión 1.5 de la primera aplicación hecha con
Zócalo, y por ahora viven en su repositorio, junto con el kit visual. Se mudan a Zócalo como una tarea
del plan ([roadmap](../project/roadmap.md), etapa 2c); hasta entonces, cada `screens.md` dice qué
pantalla vale y no enlaza archivos. El lenguaje visual está en
[visual-language.md](../design/visual-language.md).
