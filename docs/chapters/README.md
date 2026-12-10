# Capítulos

Zócalo es una colección de librerías independientes (ADR-023). Cada capítulo describe una librería, o
una librería con sus partes, con el mismo nombre que su módulo en el código. El número es fijo; uno
nuevo va al final.

Cada uno tiene `summary.md` (se lee primero), `rules.md` (las reglas vigentes, con sus escenarios) y
`screens.md` (qué se tiene que poder hacer en cada pantalla y qué maqueta vale). Describen el estado
actual; la historia está en los commits.

Las reglas no nombran ningún rubro: dicen «la aplicación» (la que toma la librería), «el negocio»
(quien la usa) y «la instalación» (la de un negocio). Donde una regla necesita algo que solo la
aplicación sabe, lo dice y lo nombra: es lo que pone la aplicación al usar la librería (abajo).

## Cómo se toma una librería

- **Cada aplicación toma solo las librerías que usa.** Lo que no toma no está: ni en sus pantallas, ni
  en su servidor. Una librería necesita las que dice en «Depende de»; una que nombra otra sin
  necesitarla dice qué pasa sin ella.
- **Por cada pieza que toma (una librería, o una parte suya como «Usuarios completo»), la aplicación
  decide si va fija o como extensión,** y lo escribe en su plan: si quien usa la aplicación tiene que
  poder elegir, va como extensión; si es infraestructura o seguridad, va fija. Las extensiones
  necesitan la librería de extensiones (07). Qué es cada forma, qué es «con» y «sin» una pieza y el
  molde que cumple una pieza para poder ir como extensión: [07 · R13](07-extension-store/rules.md).
- **Cada capítulo lo dice en su sección «Fija o como extensión»** y en la línea del mismo nombre de su
  resumen. Las que dicen «fija» no cumplen el molde de una extensión: la aplicación que las toma, las
  toma fijas.

## Las librerías

| Capítulo | Qué hace | Depende de | Fija o como extensión | Estado |
|---|---|---|---|---|
| 00 · El marco ([`00-app`](00-app/summary.md)) | El marco, el menú, el foco y «Otras cosas», la luz de conexión, la versión nueva, el manual, los formatos y los colores | — | Fija | Reglas aprobadas |
| 01 · Entrar ([`01-sign-in`](01-sign-in/summary.md)) | Entrar con Google, con la huella y la computadora con el celular; salir; la sesión; el marco vacío al que se llega | 00, 02 | Fija | Aprobado; programado en la primera aplicación |
| 02 · Personas ([`02-users`](02-users/summary.md)) | Personas, roles, permisos y sesiones | 01, 05 | La base, fija; la parte «Usuarios completo», fija o como extensión | Aprobado; programado en la primera aplicación |
| 03 · Celular y computadora ([`03-device-link`](03-device-link/summary.md)) | Vincular, el lector de códigos y las fotos para la computadora; la parte «Espejo» | 01, 02 | La base, fija; «Espejo», fija o como extensión («Para vos») | Aprobado |
| 04 · Configuración del dispositivo ([`04-device-settings`](04-device-settings/summary.md)) | Lo que cada persona elige para sí misma, y lo suyo | 01, 02 | La base, fija; «Configuración completa», fija o como extensión («Para vos») | Aprobado; programado en la primera aplicación |
| 05 · Quién hizo qué ([`05-audit-log`](05-audit-log/summary.md)) | El registro de cada acción y cómo se consulta | 01 | Fija | Aprobado; programado en la primera aplicación |
| 06 · Administración ([`06-administration`](06-administration/summary.md)) | Lo que un Administrador fija para todos, y las anomalías | 02, 05 | La base, fija; «Administración completa», fija o como extensión | Aprobado; programado en la primera aplicación |
| 07 · Extensiones ([`07-extension-store`](07-extension-store/summary.md)) | La tienda, instalar y desinstalar, el catálogo, los paquetes firmados y el molde de una extensión | 02, 06 | Fija; sin ella, todo va fijo | Reglas y maqueta 1.5 aprobadas |
| 08 · Sin conexión ([`08-offline`](08-offline/summary.md)) | Entrar y trabajar sin internet, y lo que el servidor revisa al volver | 01, 02, 04, 06 | Fija o como extensión | Etapa a programada en la primera aplicación; etapa b aprobada |
| 09 · Mejoras y errores ([`09-tickets`](09-tickets/summary.md)) | Avisar de un error o pedir una mejora | 01, 02 | Fija o como extensión | Aprobado |
| 10 · La IA ([`10-ai`](10-ai/summary.md)) | La clave, los modelos, el tope y los interruptores de la IA | 02, 06 | Fija o como extensión | Reglas aprobadas |
| 11 · Conectar una IA ([`11-mcp`](11-mcp/summary.md)) | Una IA de afuera usa la aplicación por MCP, como la persona que la conectó | 02, 04, 05, 06 | Fija o como extensión | Reglas y maqueta 1.5 aprobadas |
| 12 · Procesos ([`12-processes`](12-processes/summary.md)) | Los procesos del negocio, dibujados | 02, 05, 06 | Fija o como extensión | Aprobado |
| 13 · Atajos de teclado ([`13-keyboard-shortcuts`](13-keyboard-shortcuts/summary.md)) | La navegación con las flechas, las letras con Alt, las teclas de cada pantalla y cambiarlas, en la computadora | 00, 04 | Fija o como extensión («Para vos») | Reglas aprobadas; falta su maqueta 1.5 |

Toda librería con pantallas se muestra dentro del marco (00). Qué agrega cada pieza que puede ir como
extensión, en [07 · R7.2](07-extension-store/rules.md).

Qué funciona sin internet y qué no: [what-needs-internet.md](what-needs-internet.md).

## Lo que pone la aplicación

Lo que la aplicación le da a cada librería al usarla, sin tocar sus reglas (ADR-020, ADR-023). Cada
cosa tiene un nombre, que las reglas citan entre comillas: «El menú». Algo que una aplicación necesita
poner y no está en la lista se agrega acá, en la librería que lo usa, antes de usarlo.

### 00 · El marco

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| El menú | Sus partes, sus pestañas, la pestaña fija del celular y las pantallas que suma a Administración | 00 · R1.1; 06 · R1.10 |
| Los números del menú | Lo que cuenta el número de cada parte y pestaña suya | 00 · R1.9 |
| Los importes sensibles | Qué importes oculta el ojo de la barra de arriba, y cuáles se ven siempre | 00 · R1.13 |
| La marca | El logo, el nombre y el nombre de la instalada; las paletas son de la librería de Configuración (04 · R11) | 00; 04 · R4.5, R4.7 |
| Los formatos | Cuántos decimales lleva cada importe y sus unidades | 00 · R8.2, R8.3 |
| Lo privado | Una sola lista de los datos personales de afuera; cada uso la cita y dice qué deja pasar: qué se tapa, qué no se anota con su valor, qué no va en la copia y qué no sale hacia una IA, además de lo que esconde un permiso. La usan también 05, 08, 09 y 11 | 00 · R9.4; 05 · R2.5; 08 · R6.3; 09 · R3.1; 11 · R4.2 |
| Los colores con significado | Los elementos que tienen su color, siempre el mismo | 00 · R11.10 |

### 01 · Entrar

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| La entrada | Los textos y la imagen de la entrada | 01 · R7.1 |

### 02 · Personas

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los permisos | Sus grupos y sus permisos, y cuáles incluyen a otros | 02 · R7.1; 05 · R3.1 |
| Los permisos del Superadministrador | Los permisos que solo tiene ese rol | 02 · R7.4; 06 · R1.4; 10 · R2.4 |
| Los roles fijos | Sus roles fijos, con sus permisos | 02 · R8 |

### 03 · Celular y computadora

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| El lector | Qué pantallas piden un código y cuáles leen de corrido | 03 · R9 |
| Las fotos | Qué pantallas le piden una foto al celular, de qué tamaño, y qué fotos pide cada dispositivo al espejar | 03 · R6.2, R10 |

### 05 · Quién hizo qué

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los grupos de Quién hizo qué | Un grupo por cada parte suya | 05 · R2.1 |

### 06 · Administración

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los ajustes para todos | Sus ajustes, en sus grupos, con rango y valor de arranque, y cuáles van en la base | 06 · R1.3, R23.1 |
| Los tipos de anomalía | Sus tipos, con lo que muestran y cómo se cierran | 06 · R9.8 |
| Lo que resuelve una anomalía | Lo que ofrece cada tipo para resolverla | 06 · R9.10 |

### 07 · Extensiones

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Fija o como extensión | Por cada pieza que toma, si va fija o como extensión, en su plan | 07 · R13.1 |
| Las extensiones de la aplicación | Sus extensiones propias, con lo que agregan y lo que necesitan | 07 · R7.2 |
| Lo que está en curso | Lo que impide desinstalar cada extensión suya | 07 · R4.3 |
| Cómo se llama el negocio | Cómo nombra a su negocio en los textos que la librería escribe con «el negocio» | 07 · R1.5 |

### 08 · Sin conexión

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Lo que se hace sin conexión | Qué se hace sin conexión, qué revisa el servidor de cada cosa y qué hace el rechazo | 08 · R4.1, R8, R11.5 |
| La copia | Qué cosas y qué datos van en la copia del dispositivo | 08 · R6.2 |
| Las excepciones de la copia | Cada dato privado que sí va en la copia, con su porqué | 08 · R6.3 |

### 10 · La IA

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los usos de la IA | Qué hace la IA en cada uso, su modelo y su camino sin IA | 10 · R1.7 |

### 11 · Conectar una IA

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Las funciones para una IA conectada | Las funciones de leer y de cambiar, lo que nunca sale y qué textos son de afuera | 11 · R4, R6, R9.1 |

### 12 · Procesos

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los procesos que trae | Los procesos del sistema, dibujados, y de qué pieza depende cada uno | 12 · R6.1, R6.5 |

### 13 · Atajos de teclado

| Qué | Qué pone la aplicación | Dónde lo usa |
|---|---|---|
| Los atajos de arranque | Las teclas de arranque de las acciones de sus pantallas | 13 · R4.1 |

04 · Configuración del dispositivo y 09 · Mejoras y errores no piden nada propio: usan «La marca», «Los
formatos» y «Lo privado» del marco.

## Las maquetas

Las maquetas de las pantallas de Zócalo son las de la versión 1.5 de la primera aplicación hecha con
Zócalo, y por ahora viven en su repositorio, junto con el kit visual. Se mudan a Zócalo como una tarea
del plan ([roadmap](../project/roadmap.md), etapa 2c); hasta entonces, cada `screens.md` dice qué
pantalla vale y no enlaza archivos. El lenguaje visual está en
[visual-language.md](../design/visual-language.md).
