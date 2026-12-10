# Constitución de Zócalo

Lo que no se negocia. Todo capítulo, diseño, tarea y línea de código de Zócalo se revisa contra
este documento; si algo lo contradice, se cambia ese algo o se cambia la constitución con la
aprobación de Carlos.

Zócalo es la base sobre la que se arma una aplicación de gestión: lo que no depende del rubro
(entrar, usuarios y permisos, el celular y la computadora, la auditoría, la administración, las
extensiones, sin conexión, los avisos, la IA y los procesos). Una aplicación hecha con Zócalo toma
esta constitución como suya y le suma lo de su rubro en la propia.

## Principios

### I. La documentación manda y no depende del código

Lo fijo son las reglas de negocio; el código puede rehacerse en cualquier momento. La
documentación tiene que alcanzar para que alguien que nunca vio el código construya de nuevo
un sistema que cumpla todas las reglas, funcionales y no funcionales.

- **Zócalo no conoce a la aplicación.** Ningún capítulo, diseño ni archivo de Zócalo nombra un rubro
  ni una aplicación hecha con él. Lo que cambia de una aplicación a otra se suma en un punto con
  nombre («Lo que pone la aplicación», en el [índice de capítulos](../chapters/README.md)); un punto
  nuevo se agrega ahí antes de usarlo.

- **El orden de autoridad.** Ante una diferencia, manda lo de más arriba y se corrige lo de abajo:
  1. Las reglas (`docs/chapters/`).
  2. Las maquetas aprobadas, en cómo se ve y cómo se usa.
  3. El diseño técnico (`docs/technical/`).
  4. Las pruebas, que se escriben desde los escenarios y antes que el código.
  5. El código, que se escribe para pasar las pruebas ya armadas.

  Una prueba nunca se cambia para que pase el código; si una prueba está mal, se corrige contra
  la regla.
- **La documentación principal está en `docs/`, fuera de `src/`.** Si se borra `src/`, no se
  pierde nada del negocio ni del diseño técnico. Dentro de `src/` puede haber documentación que
  ayude a entender el código, nunca una regla que no esté también en `docs/`.
- **Los capítulos (`docs/chapters/`) dicen qué tiene que pasar y nunca cómo está hecho:** no
  nombran archivos, tablas, rutas ni componentes, y no dicen si algo está construido. El diseño
  técnico de cada módulo vive en `docs/technical/modules/`.
- **No se escribe código de un módulo sin sus reglas, sus pantallas y su diseño técnico
  aprobados por Carlos.**
- **Ningún cambio queda solo en el código.** Si otro agente reconstruyera el sistema leyendo solo
  `docs/`, le tiene que salir igual.
- **El estado no se escribe a mano:** sale de las pruebas, que nombran el escenario que cubren.

### II. La vara es el papel

Una pantalla más lenta que anotarlo a mano está mal, aunque sea más completa.

- El orden de la pantalla es el orden de la tarea.
- Nada obligatorio que el papel no tenga.
- Se aprende sin manual: cada pantalla se explica sola y su estado vacío dice qué hacer.
- Todo se hace con el mouse (o el dedo); con la extensión «Atajos de teclado», también con el
  teclado. Sin ella, el teclado hace solo lo del navegador (Tab, Enter, Espacio y Esc en lo nativo).
- Sin ventanas de confirmación, salvo para lo que no se puede recuperar.
- Los errores van en el lugar, en castellano, y dicen qué hacer.
- Buscar responde en menos de 100 ms; lo que tarda muestra su avance.

### III. Una sola aplicación para el celular y la computadora

La funcionalidad es exactamente la misma en los dos; cambia solo la disposición. Hay una sola
versión de cada pantalla, en HTML semántico, y el CSS la acomoda a cada ancho. La estética es lo
que más va a cambiar: se cambia tocando CSS, sin tocar la lógica (ADR-002). En el celular se usa
con una mano y sin desplazarse al costado; en la computadora, con el mouse (y, con «Atajos de
teclado», con el teclado) y aprovechando todo el ancho.

El celular usa datos móviles, que se pagan. La aplicación abierta y sin usarse no le pide nada al
servidor, y oculta no pide nada nunca. Todo pedido que la aplicación haga sola (por un
temporizador, al abrir, al volver la conexión o a la vista) se anota antes en
`docs/technical/mobile-data.md`, con lo que pesa, también lo que baje de afuera, y lo aprueba
Carlos. La aplicación anota los suyos en el suyo. El de Zócalo llega con el diseño técnico (plan,
etapa 2c).

### IV. El trabajo no para

Con la extensión «Sin conexión» instalada, lo que la aplicación declara que se hace sin conexión
(08, «Lo que se hace sin conexión») sigue andando sin internet en el dispositivo que lo tenga
habilitado. Lo hecho sin conexión vive en el dispositivo hasta que el servidor lo confirma, y
repetirlo no lo duplica. La administración y los procesos necesitan conexión. Un dispositivo que no
habilitó el trabajo sin conexión, o una instalación sin la extensión, no guarda nada (ADR-007). **El
núcleo se hace preparado para sumarla sin rehacer nada:** lo que la aplicación declara para sin
conexión se programa para poder trabajar así el día que se instale.

### V. La base guarda el presente; la auditoría, la historia

- **PostgreSQL tiene solo el estado actual**, lo más chico posible, para que sea rápido y sus
  copias sean livianas. Lo que deja de valer se borra.
- **Toda acción queda en la auditoría** con quién la hizo, cuándo y qué cambió. La auditoría
  solo recibe filas y no se modifica (ADR-004).
- **Todo número calculado dice de dónde sale**, con los números de origen; la historia de un
  número se lee de la auditoría.

### VI. La hora es la del servidor

Las fechas y horas las pone siempre el servidor. El reloj de un dispositivo puede estar atrasado
o sin pila: solo se usa como cronómetro. Lo hecho sin conexión toma la hora del servidor más lo
que midió el cronómetro; si eso no se puede saber, lleva la hora del dispositivo con una marca de
«hora no confirmada» (ADR-007).

### VII. Primero la prueba, y «hecho» solo con evidencia

- Cada escenario de un capítulo tiene una prueba que lo nombra (`users-E05`), escrita antes que
  el código.
- **Las pruebas usan el módulo como lo usa el resto del sistema:** el servidor por su API y su
  fachada, la aplicación por lo que ve y toca la persona. No prueban cómo está hecho por dentro,
  así un refactor no rompe ninguna prueba.
- **Pruebas unitarias rápidas:** todas juntas en menos de 30 segundos, sin Docker.
- **Cobertura del 100 % de líneas y ramas.** Una línea que ninguna prueba necesita, sobra. La
  única excepción es lo que solo habla con el hardware del navegador, en una lista corta que se
  prueba de punta a punta (ADR-005).
- **El código de las pruebas y el de producción es el mismo.** Lo que cambia entre ambientes sale
  del `.env`.
- Las pruebas de punta a punta son pocas, porque tardan: solo los caminos principales y lo que una
  unitaria no puede probar (el navegador de verdad con el servidor y Caddy, varios dispositivos, el
  hardware). Cada camino corre en el ancho donde pasa (el celular, la computadora o los dos), y
  todas juntas tienen que tardar lo mínimo posible.
- **Lo que una unitaria no puede probar, se prueba en un navegador de verdad**, siempre con el
  menor tiempo posible: en las pruebas de captura, que ya tienen la pantalla armada, o en una de
  punta a punta si hace falta el servidor. La unitaria corre en un navegador simulado que no dibuja
  la página: un toque llega al botón aunque algo lo tape. Por eso toda pieza que se muestra encima
  de otra o en su lugar (un aviso sobre un marco, «Reintentar» en el lugar del botón de Google) se
  prueba además tocándola en el navegador de verdad, que comprueba que el toque le llegue.

### VIII. Seguro por defecto

Ni datos de un negocio ni secretos entran en el repositorio. El `.env` lleva solo lo que cambia
entre ambientes, sin valores por omisión. Sin contraseñas: Google en la computadora y la huella
en el celular (ADR-006). Las sesiones se cierran a distancia. Siempre HTTPS. En el servidor la
aplicación corre sin privilegios y no publica más puertos que el de la web. El diseño técnico de
cada módulo tiene su sección «Seguridad».

### IX. Disponibilidad antes que escala, sin cerrarle la puerta a la escala

Un negocio chico, de pocas personas, es el caso de arranque: importa que esté disponible. A futuro
puede ser uno de hasta 100 personas, con su propia instalación. La arquitectura atiende eso sin
cambios de fondo, y lo que no escalaría a varias copias del servidor (sesiones en memoria, avisos en
tiempo real, el archivo de auditoría) queda detrás de una interfaz que se puede cambiar sin tocar el
negocio. La infraestructura no cuesta nada hasta que la aplicación esté en producción.

### X. Cada idioma en su lugar, con las palabras del negocio

- **Código en inglés:** nombres de variables, funciones, tipos, archivos, carpetas, tablas,
  columnas, rutas de la API y sus parámetros. También los nombres de archivos y carpetas de la
  documentación.
- **Castellano en todo lo demás:** el contenido de la documentación, los comentarios, los
  commits, los mensajes de error y los textos de la aplicación.
- **Las palabras del negocio:** las de quien usa la aplicación, no las de la informática («Quién
  hizo qué» y no «auditoría» en la pantalla). Cada palabra tiene una sola traducción, la del
  [glosario](glossary.md); una palabra nueva se agrega ahí antes de usarla. La aplicación suma las de
  su rubro en su propio glosario.
- En pantallas e historias se nombra el rol, no la persona.

### XI. La documentación describe el presente

- **Lo que decide Carlos se escribe donde corresponde,** como estado actual: una regla, en el
  capítulo que toca; cómo se trabaja, en esta constitución; una decisión técnica, en su ADR. Si
  cambia, se reescribe el texto: no se agregan enmiendas ni se guardan versiones viejas.
- **Sin fechas ni historia.** Cuándo y por qué cambió algo está en los commits, y cada commit
  explica el porqué.
- **El porqué que sigue valiendo sí se escribe:** un ADR dice las opciones descartadas y por qué;
  un capítulo puede decir qué no se hace y por qué, para que nadie lo vuelva a proponer.

### XII. Cómo se escribe el código

En este orden, y ante un empate se mira la siguiente:

1. **Simple:** los nombres de carpetas, archivos, tipos, funciones y variables funcionan como el
   índice de un libro: leyéndolos se sabe dónde está cada cosa. Baja complejidad, funciones
   cortas, un archivo por responsabilidad. Los comentarios dicen el porqué, no el qué.
2. **Rápido, sobre todo en disco y red:** nada de consultas dentro de un bucle (todo en lote),
   una cantidad fija de consultas por pedido, índices para cada búsqueda frecuente, nada que
   consulte la red con un temporizador, y cada módulo de la aplicación se baja recién cuando se
   abre.
3. **Sin repetir:** lo mismo dos veces por la misma razón se junta; solo se repite si eso hace
   más simple o más rápido el código. Es una regla del código, no de las pantallas: una misma
   función puede estar en dos menús si a quien la usa le sirve encontrarla en los dos. Lo que no se
   repite es la lógica: está una sola vez y cada lugar la usa. Cómo se ve puede ser distinto en cada
   lugar. Lo que usan el servidor y la aplicación (una
   regla de negocio, la forma de la API) está una sola vez en `src/shared/`.
4. **Menos líneas y declarativo:** entre dos soluciones iguales en lo anterior, la de menos
   líneas. Nunca a costa de que se entienda.

Además:

- **Organizado por funcionalidad, no por capa técnica.** Un módulo tiene el mismo nombre en el
  capítulo, en el servidor y en la aplicación.
- **Lo transversal, en capas enchufables** (ADR-020): el teclado, trabajar sin conexión, el
  vínculo entre el celular y la computadora, «Algo salió mal», el medidor de datos y la anotación
  de la auditoría viven en sus propias carpetas, se enganchan en puntos con nombre del centro del código y
  el centro del código no las conoce («núcleo» es solo del negocio: lo que tiene toda instalación). Todo lo tecnológico se diseña como un aspecto, sin nada del negocio, para
  que lo use cualquier aplicación agregándole sus capas; se programa como capa, no con programación
  orientada a aspectos.
- **Carpetas chicas, agrupadas por concepto.** Siempre que varios archivos comparten un concepto,
  van juntos en una subcarpeta con ese nombre, aunque la carpeta no esté cerca del tope: el tope
  es un límite, no la señal para agrupar. Como mucho 20 archivos por carpeta, sin contar las
  pruebas. Vale para el código, no para la documentación.
- **Cada archivo se explica solo.** Empieza con un comentario que dice de qué se encarga y por qué
  existe, sin repetir lo que ya dice su nombre. Quien cambia el código, cambia ese comentario si
  deja de ser cierto. Las pruebas no lo llevan: su primer `describe` dice qué prueban.
- **Los tiempos y los topes, con nombre y en un solo lugar:** cada módulo tiene los suyos en su
  `settings.ts`, en el servidor y en la aplicación, y la plataforma y las piezas de la interfaz, en
  el suyo. Cada uno dice, en su comentario, de qué regla sale. Nadie escribe un número de
  milisegundos, minutos o reintentos en otro archivo; las pruebas los cambian ahí.
- **La regla de negocio nunca está en el mismo archivo que la tecnología.** El archivo de reglas
  no importa el framework web, la base ni el navegador.
- **Patrones solo donde sacan acoplamiento real**, de esta lista: fachada por módulo, estrategia
  donde hay variantes, comando para lo que se manda y se puede repetir, máquina de estados para
  cada proceso con pasos, y eventos dentro del proceso para que un módulo reaccione a otro sin
  conocerlo. Un patrón fuera de la lista necesita un ADR.
- **Los límites se controlan con herramientas** en `pnpm check`, no con la buena voluntad.

### XIII. Los números del negocio los fija el Administrador

Ningún número del negocio queda fijo en el código: umbrales, topes, tamaños, porcentajes, plazos. Cada
uno tiene un valor de arranque y lo cambia un Administrador en Administración (capítulo 06), con las
reglas de cualquier ajuste para todos. Los que el núcleo necesita cambiar seguido están en la
Administración del núcleo; los demás se cambian con la extensión «Administración completa» instalada,
y sin ella valen con su valor de arranque (06 · R23). Vale para Zócalo y para todo lo que sume la
aplicación: el capítulo que trae un número del negocio lo suma a Administración («Los ajustes para
todos»). Los tiempos técnicos (cuánto dura «Deshacer», cuánto se espera una respuesta, los
reintentos) quedan fijos en el código, con nombre y en un solo lugar (XII).

### XIV. La IA se usa donde se justifica, con el gasto topeado

Una funcionalidad puede usar Claude, con una clave de API, cuando lo necesita o cuando mejora de
verdad gracias a él. El analista lo propone al analizar cada capítulo, con qué gana quien la usa y
cuánto costaría; decide Carlos. El gasto total tiene un tope por mes, en dólares, que fija
Administración: al llegar al 80 % avisa; alcanzado el tope, lo que usa IA deja de usarla y avisa,
hasta el mes siguiente.

**La aplicación funciona entera sin IA:** la IA es una facilidad de uso, nunca el único camino. Todo
lo que hace con IA se puede hacer también a mano, y nada de la tarea principal del negocio depende de
ella (principio IV). Toda la IA es la extensión «IA» (capítulos 07 y 10): sin ella, nada usa IA. Con ella, Administración tiene un interruptor general, que prende o apaga toda la IA, y
uno por cada funcionalidad que la usa; cada uno muestra cuánto lleva gastado y deja elegir con qué
modelo trabaja. Apagada, la funcionalidad sigue andando por su camino sin IA. Una aplicación que tenga algo
que sin IA solo puede esperar una versión nueva lo dice como excepción en su propia constitución.

## Restricciones técnicas

- **Cada tecnología elegida tiene su ADR**, con las opciones, sus pros y contras, y el porqué.
  Sumar una tecnología nueva (lenguaje, base, biblioteca de peso, servicio) necesita su ADR antes
  de usarla.
- **Un solo servidor y una sola aplicación, todo en TypeScript**, partidos en los mismos módulos
  (ADR-001, ADR-002). Otro lenguaje solo con un ADR que muestre una ventaja que TypeScript no
  da.
- **Una sola base PostgreSQL** con un esquema por módulo; **la auditoría en SQLite**, aparte
  (ADR-004). El esquema cambia con una migración nueva; nunca se edita una aplicada.
  Después de cada migración, `pnpm db:types` vuelve a generar los tipos de las tablas (ADR-018).
- **El equipo de arranque:** una computadora vieja con internet intermitente, con o sin Bluetooth, y
  un celular Android. El único lector de códigos es la cámara del celular. La aplicación puede pedir
  más, en su propia constitución.

## Cómo se trabaja

**Todo se sube directo a `main`**, sin ramas ni pull requests.

### Los capítulos

Cada módulo del negocio es un capítulo en `docs/chapters/`, con un número fijo:

| Archivo | Qué tiene |
|---|---|
| `summary.md` | Una página para entrar rápido: cada regla en una línea, lo que más pesa y lo que falta decidir. Es lo primero que se lee |
| `rules.md` | Las reglas vigentes, con sus escenarios numerados (`E01`, `E02`…) en forma *dado / cuando / entonces*, incluidos los de error, de borde y de seguridad |
| `screens.md` | Las pantallas del capítulo: qué muestra cada una, qué puede hacer cada rol, en qué orden, sus atajos de arranque (con «Atajos de teclado») y en el celular. Describe la funcionalidad, no el aspecto; si hay una maqueta aprobada, dice cuál |

`rules.md` tiene siempre lo vigente: cada cambio lo actualiza en el mismo commit. No hay otro
documento de requerimientos (ni `spec.md` ni plantillas de Spec Kit): una regla está en un solo
lugar.

### Las etapas del proyecto

Zócalo sigue las mismas etapas que una aplicación hecha con él: **en cascada para las decisiones y
por entregas para la construcción.** Primero se decide todo (qué hace, cómo se ve y cómo se
construye) y recién después se programa. Cada etapa termina con la aprobación de Carlos, que es el
dueño de Zócalo y el arquitecto en jefe; cada rol lo hace un subagente, con el contexto limpio y su
rol en el encargo.

**Antes de la etapa 1, el alcance.** El agente le lista a Carlos todo lo que falta analizar (en el
[plan](roadmap.md)), para que decida qué entra.

| Etapa | Rol | Qué hace | Deja | Aprueba Carlos |
|---|---|---|---|---|
| 1. Análisis | Analista de negocio | Escribe las reglas y las pantallas por su funcionalidad, como dice «Los capítulos», sin palabras de ningún rubro. Le pregunta a Carlos **todo** lo que haga falta: cada caso, cada borde, cada error, cada permiso, y lo que cruza capítulos. Toda regla que define Carlos la cuestiona: le ofrece las alternativas mejores que encuentre y las desventajas de aplicarla tal cual. Las preguntas van todas juntas, en tandas, hasta que no quede nada sin respuesta | `rules.md`, `screens.md` y `summary.md` de cada capítulo, con sus escenarios y sus puntos «Lo que pone la aplicación» | Sí, cada capítulo |
| 1b | Revisor del análisis, con el contexto limpio | Busca lo que no cierra entre capítulos: reglas que se contradicen, datos que nadie define, pantallas que faltan, permisos sin dueño, y un punto de enganche que falta o sobra | Sus hallazgos, resueltos en los capítulos | Sí |
| 2. Diseño gráfico | Diseñador | Las maquetas de las pantallas de Zócalo, con el [lenguaje visual](../design/visual-language.md) y el logo y los colores de ejemplo de una aplicación; lo que es de cada aplicación queda en un lugar marcado | `docs/design/` | Sí |
| 3. Diseño técnico | Arquitecto, con los revisores de performance, de diseño y de seguridad | El diseño técnico: entidades, API, eventos, permisos, la lógica de cada pantalla separada de su vista, la sección «Seguridad», cómo se engancha la aplicación en cada punto con nombre, y las tareas con sus dependencias. Un ADR por cada decisión técnica | La [arquitectura](../technical/architecture.md), los ADR y `docs/technical/modules/<module>.md` | Sí |
| 4. Construcción, por entregas | Desarrollador, con los revisores del código y de seguridad | Primero las pruebas, una por escenario, todas fallando; después el código que las hace pasar, con cobertura total. Zócalo se prueba con una aplicación de prueba mínima, que llena cada punto con nombre, además de con las aplicaciones de verdad | Pruebas y código | Sí: cierra la entrega |
| 5. Manual | Redactor | El manual de lo que trae Zócalo, para que cada aplicación lo tome y le sume lo suyo | `docs/manual/` | Sí |

**Lo que ya está hecho** no vuelve a la etapa 1: sus reglas aprobadas valen.

**La vista es intercambiable.** Toda la lógica y el estado de una pantalla (qué datos muestra, qué
acciones tiene, qué tecla hace qué, qué es privado) están fuera de los componentes gráficos, en una
capa que no dibuja nada. Los componentes gráficos solo muestran lo que esa capa les da y le avisan lo
que toca la persona, en sus propios archivos (ADR-019).

La sección «Seguridad» del diseño contesta siempre: qué datos toca, quién puede hacer cada cosa,
qué entra de afuera y cómo se valida, qué secretos usa y qué queda en la auditoría.

### Cómo lo toma una aplicación

- **La aplicación nombra la regla de Zócalo, no la repite:** «Zócalo 02 · R7.4». Su capítulo con el
  mismo tema guarda solo lo que pone ella en los puntos con nombre y sus reglas propias.
- **Un cambio de regla de Zócalo es un cambio de regla de cada aplicación que lo usa:** se decide acá,
  y cada aplicación lo toma al pasar a la versión de Zócalo que lo trae (ADR-022).
- **Lo que una aplicación necesita y Zócalo no trae** se pide como un punto con nombre nuevo, o como
  una regla de Zócalo si sirve a cualquier rubro; nunca se resuelve copiando y cambiando lo de Zócalo.

### Qué tamaño tiene un pedido

Un pedido que llega fuera de las etapas (un error, un cambio de Carlos sobre algo ya hecho) no las
recorre todas. Antes de tocar nada se decide el tamaño y se le dice a Carlos en una línea:

| Tamaño | Cuándo | Qué hace falta antes del código |
|---|---|---|
| Arreglo | El código no cumple lo que la documentación ya dice | Nada más que anotar la tarea |
| Ajuste | Un color, un texto, el orden de un menú | El documento actualizado; el pedido vale como aprobación |
| Cambio de regla | Una regla nueva o distinta en un capítulo que existe | Etapa 1 y 3, solo en lo que cambia |
| Cambio de interfaz | Una pantalla que cambia de un modo que Carlos tiene que ver | Etapa 2, solo esa pantalla, en la maqueta final |
| Funcionalidad nueva | Algo que no existe, que toca más de un capítulo o lleva más de un día | Las etapas 1 a 4, solo para eso |

Ante la duda, vale el más grande.

### Trabajo en paralelo

Varias sesiones pueden trabajar a la vez en módulos distintos. Para que no hagan lo
mismo ni se pisen:

- **Se toma la tarea antes de empezar.** La sesión cambia el estado del módulo en el
  [plan](roadmap.md) a «En curso: paso N», hace commit y sube, **antes de tocar nada
  más**. Si al subir otra sesión ya lo había tomado, el push falla: se trae `main` y se elige otro.
  Al cerrar el módulo, el estado pasa a «Cerrado».
- **Solo se toma un módulo libre cuyos módulos previos estén cerrados** (columna «Depende de» del
  plan). Dos módulos donde uno depende del otro no van a la vez.
- **El código común tiene un dueño por vez.** Cambiar `src/shared/`, `src/server/platform/`,
  `src/app/platform/`, `src/app/views/basic/ui/` o `src/app/views/basic/styles/` es una tarea
  propia del plan, que se toma igual que un módulo. Quien lo necesita y no lo tiene, lo anota y
  espera, o trabaja en otra parte.
- **Los documentos del proyecto** (esta constitución, la arquitectura, los ADR, el plan salvo la
  columna de estado) se tocan como el código común: con la tarea «Documentos del proyecto»
  tomada.
- **En los archivos compartidos cada módulo toca solo lo suyo:** en el
  [glosario](glossary.md), su sección; en [qué necesita internet](../chapters/what-needs-internet.md),
  sus filas. No se editan las líneas de otro módulo.
- **Antes de subir,** siempre: traer `main` (`git pull --rebase`), volver a correr los controles
  que le tocan al cambio («Antes de subir», abajo) y recién entonces subir.
- **Carlos atiende una cosa por vez:** cada sesión le dice en qué módulo y en qué paso está, al
  principio de cada mensaje.

### Antes de subir

`pnpm check` corre los tipos, los límites de tamaño y complejidad, qué puede importar a qué, las
pruebas unitarias con su cobertura, las dependencias con fallas conocidas y que los enlaces de la
documentación funcionen (ADR-016). No se sube nada que no pase los controles que le tocan:

| Qué cambia | Qué se corre |
|---|---|
| Solo archivos `.md` | `pnpm links && pnpm secrets` |
| Cualquier otro archivo (código, configuración, `package.json`, `.github/`, imágenes) | `pnpm check` entero |

Mientras el código no se mude a Zócalo (plan, etapa 2c), el repositorio tiene solo documentación y
todavía no tiene `pnpm`: antes de subir se controla que sus enlaces relativos lleven a un archivo que
existe y que no entre ningún secreto.

## Cómo se cambia

Se cambia con la aprobación de Carlos, en el mismo commit que explica por qué.
