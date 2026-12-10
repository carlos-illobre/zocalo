# 07 · Extensiones: reglas

La librería de las extensiones: la tienda donde se ven las extensiones de la aplicación y se bajan e
instalan, o se desinstalan, en este negocio, para todo el negocio o solo para quien la instala; el
catálogo del que se bajan; los paquetes firmados; y el molde que cumple una librería para poder ir
como extensión. La toma la aplicación que quiere que cada negocio, o cada persona, elija qué tiene. El
resumen está en [summary.md](summary.md); las pantallas, en [screens.md](screens.md).

**Fija o como extensión.** Cada aplicación decide, por cada pieza que toma de Zócalo (una librería
entera, o una parte suya como «Usuarios completo»), si va **fija** (la tiene toda instalación y no se
desinstala) o **como extensión** (se instala y se desinstala desde la tienda). Lo dice la aplicación,
no Zócalo (R13). **Lo fijo de la aplicación** es lo que ella toma fijo más lo suyo que no es una
extensión. Cómo se usa cada pieza fija o como extensión lo dice la sección «Fija o como extensión» de
las reglas de cada capítulo.

## 1. La tienda y el permiso

- **R1.1** **La tienda es fija** en la aplicación que toma esta librería: sin ella no se suma ninguna
  extensión. Lo fijo de la aplicación no aparece en la tienda y no se desinstala. **Si la aplicación
  no toma esta librería,** todo lo que toma va fijo: no hay tienda, ni Más → Extensiones, ni catálogo.
- **R1.2** **Más → Extensiones** (00 · R12.3) lo ve **toda persona que entró.** Qué puede hacer cada
  una depende de para quién es la extensión (R11): las **«Para vos»** las instala y las desinstala
  cualquiera, solo para sí; las **«Para todo el negocio»** necesitan **«Instalar extensiones»**,
  del grupo Extensiones (02 · R7.1), que al instalar el sistema tienen el Administrador y el
  Superadministrador, y los roles fijos de la aplicación no (02 · R8.2). Quien no lo tiene ve esas extensiones con
  «Pedírsela al administrador» (R12) en vez de «Instalar».
- **R1.3** **En el celular y en la computadora,** con las mismas reglas (00 · R1.5). Todo necesita
  conexión: sin ella, la tienda se ve gris con «Sin conexión» y vuelve sola al volver la conexión
  (00 · R4.4). Si el que no contesta es el catálogo de extensiones (R7.1), la tienda dice «La tienda
  no contesta; lo instalado sigue andando» y no se puede instalar; desinstalar, sí.
- **R1.4** **Cada ambiente tiene sus extensiones:** lo instalado en pruebas no pasa a producción, ni
  al revés.
- **R1.5** **Cómo se llama el negocio en los textos:** donde Zócalo dice «el negocio», la aplicación
  pone cómo se nombra el suyo («Cómo se llama el negocio»), y la tienda lleva el nombre de la
  aplicación. Los textos cambian con eso: «Para todo el negocio» (R11) y «La tienda no contesta; lo
  instalado sigue andando» (R1.3) dicen el nombre que pone la aplicación. Las reglas siguen
  diciendo «el negocio».

## 2. Qué se ve

- **R2.1** **La lista** muestra todas las extensiones de la aplicación, las de Zócalo y las suyas (R7.2), instaladas y sin instalar,
  cada una con su ícono, su nombre, su descripción corta, su precio, para quién es («Para vos» o
  «Para todo el negocio», R11) y si está instalada. Solo están las que andan con la versión de
  la aplicación de esta instalación (R7.4). Las nuevas van arriba, con la marca «Nueva» (R7.7).
- **R2.2** **La ficha de una extensión** muestra además su descripción larga; qué agrega (sus
  pantallas, sus permisos y sus ajustes); qué necesita (otras extensiones, internet, la IA); y
  capturas de lo que agrega; cuánto pesa la descarga. Tiene «Instalar» o «Desinstalar», según esté,
  o «Pedírsela al administrador» (R1.2).
- **R2.3** **El precio** se ve en la lista y en la ficha. Hoy todas dicen «Gratis» (R8.1).

## 3. Instalar

- **R3.1** **«Instalar»,** en la ficha, sin confirmación: instalar se deshace desinstalando. Si la
  extensión trae algo que corre en el servidor y su código todavía no está ahí (R4.7), antes avisa
  «Se reinicia el servidor unos segundos; lo que se está haciendo no se pierde» con «Instalar» y
  «Cancelar»: es la única vez que pregunta.
- **R3.2** **Si necesita otras extensiones que no están instaladas,** antes dice cuáles y las instala
  todas juntas con «Instalar las N» («Instalar las 2»). Se instalan todas o ninguna.
- **R3.3** **Al instalar una «Para todo el negocio»,** sus permisos se les suman al Administrador y al Superadministrador
  (02 · R7.4); a los roles fijos de la aplicación, no (02 · R8.3). Sus pantallas propias llegan con
  ella; sus números se ven y se cambian con «Administración completa» y, sin ella, valen con su valor de
  arranque (06 · R23.7). Sus tipos de anomalía empiezan a contar desde ese momento.
- **R3.4** **Lo instalado se ve en todos los dispositivos** con su próximo pedido al servidor, sin
  recargar la aplicación ni avisar (00 · R12.6): en los de todos, si es «Para todo el negocio»; en
  los de quien la instaló, si es «Para vos». Las pantallas de una extensión las baja cada dispositivo
  la primera vez que se abren; con «Sin conexión» (08) instalada, quedan guardadas para usarlas sin
  conexión.
- **R3.5** **Volver a instalar una extensión** la deja como estaba al desinstalarla, con sus datos
  (R4.5), salvo que se hayan borrado (R4.6).
- **R3.6** **Al instalar se baja del catálogo de extensiones** (R7.1): la ficha muestra «Descargando…»
  con su avance, después «Instalando…». El servidor verifica que el paquete esté firmado por
  quien publica la aplicación y entero, que ande con su versión y que estén las extensiones que necesita; crea sus
  tablas y la engancha. Si algo falla, queda como estaba, sin nada a medias, y dice «No se pudo
  instalar <extensión>» con «Probar de nuevo». Mientras se instala, las otras personas siguen
  trabajando; si hace falta reiniciar (R3.1), ven «Reconectando…» unos segundos (00 · R4).

## 4. Desinstalar

- **R4.1** **«Desinstalar»,** en la ficha (una «Para todo el negocio», con «Instalar extensiones»;
  una «Para vos», quien la tiene, solo para sí), con una confirmación que dice qué deja de verse (sus
  pantallas, sus permisos y sus ajustes) y que sus datos se guardan. **Es la acción principal de la
  ficha de una extensión instalada, pero se ve suave:** no va con el color de la acción principal
  (00 · R1.12) sino con uno suave de advertencia, para no invitar a desinstalar.
- **R4.2** **No se desinstala una extensión que otra instalada necesita:** dice cuál, para
  desinstalar primero esa.
- **R4.3** **No se desinstala con algo en curso:** dice qué hay que terminar antes. Qué es «en curso»
  lo dice el capítulo de cada extensión: en Zócalo, una persona activa con un rol que no es fijo
  (02 · R8.9) o un borrador de un proceso (12 · R8.2); los de la aplicación, en su capítulo (
  «Lo que está en curso»). Puede ser algo activo que solo existe con la extensión, o un documento
  abierto que lo usa: mientras esté, la extensión no se desinstala, y la ficha dice cuántos hay y dónde.
- **R4.4** **Lo desinstalado deja de verse en todos los dispositivos** con su próximo pedido. Sus
  permisos dejan de valer y de verse; los roles los conservan y vuelven a valer al instalarla de nuevo. Quien tiene abierta una pantalla de la extensión ve «Ya no está instalada» y a los 5 segundos vuelve a la primera opción del menú, como al perder un permiso (02 · R7.7).
- **R4.5** **Los datos de una extensión desinstalada se conservan,** sin verse, y vuelven al
  instalarla de nuevo.
- **R4.6** **Borrar los datos de una extensión** lo hace solo el Superadministrador, aparte, solo con la
  extensión desinstalada, desde su ficha, con «Borrar sus datos» y una confirmación que dice qué se borra y que no se
  recupera. Quién hizo qué no se borra nunca (05 · R7.2).
- **R4.7** **Cuando nadie la tiene instalada,** su código se borra del servidor: volver a instalarla
  la baja de nuevo (R3.6). Si trae algo que corre en el servidor, desinstalarla también lo reinicia
  unos segundos, con el mismo aviso de R3.1.

## 5. Dos personas a la vez

- **R5.1** **Si dos personas instalan o desinstalan lo mismo a la vez,** vale la primera; la segunda ve
  el estado nuevo y decide de nuevo, como un ajuste (06 · R2).

## 6. Lo fijo sin cada extensión

- **R6.1** **Lo fijo de la aplicación funciona solo, sin ninguna extensión,** y nunca depende de una.
- **R6.2** **Lo que da una extensión que no está instalada no aparece,** para nadie: ni en el menú, ni
  en Más, ni en las pestañas, ni dentro de las pantallas; sin hueco, sin «Pronto» y sin «Instalá…»
  (00 · R12.2). Fuera de la tienda, quien no puede instalar no se entera de las extensiones que no están.
- **R6.3** **Cada capítulo dice cómo andan sus pantallas sin cada extensión** que lo completa, en su
  sección «Fija o como extensión».

## 7. Las extensiones

- **R7.1** **Solo extensiones propias de la aplicación,** que se bajan de su **catálogo de
  extensiones**: un servicio en la nube de quien publica la aplicación, que guarda cada extensión como
  un paquete firmado. El servidor del negocio trae solo lo fijo de la aplicación y lo que se instaló. No se sube ni
  se baja ninguna de otro lado. Las de terceros y las que arme una IA no están: quedan para más
  adelante.
- **R7.2** **Las piezas de Zócalo que pueden ir como extensión,** porque cumplen el molde (R13.3).
  La aplicación que toma una como extensión la publica en su catálogo; la que la toma fija, o no la
  toma, no la tiene en la tienda:

  | Pieza | Qué agrega | Necesita |
  |---|---|---|
  | Usuarios completo | Los roles armables y las sesiones y huellas de cada persona (02 · R8.7) | — |
  | Configuración completa | Colores, animaciones, formato de la hora, nombre del dispositivo (04 · R12.3) | — |
  | Administración completa | Todos los ajustes y el historial de las anomalías (06 · R23.4) | — |
  | Espejo | El celular y la computadora con la misma pantalla (03 · R6) | — |
  | IA | La clave, el tope y los usos de la IA de lo instalado (10) | — |
  | Sin conexión | Entrar y trabajar sin conexión (08) | — |
  | Mejoras y errores | Avisar un error o pedir una mejora (09) | — |
  | Procesos | Los procesos del negocio, dibujados (12) | — |
  | Conectar una IA | Que una IA de afuera use la aplicación por MCP (11) | — |
  | Atajos de teclado | La navegación con las flechas, las letras con Alt y las teclas de cada pantalla, que cada persona puede cambiar, en la computadora (13) | — |

  Las extensiones propias de la aplicación se suman a las suyas, en su capítulo («Las extensiones de
  la aplicación»).
- **R7.3** **Cada extensión depende solo de lo fijo de la aplicación** y de las que dice que necesita
  (R7.2); si una que necesita va fija, ya está. Una
  parte de una extensión puede pedir además otra, sin necesitarla para lo demás: esa parte está solo
  con la otra instalada, y lo dice su capítulo.
- **R7.4** **Van en tren con la aplicación:** cada versión de la aplicación se publica con su juego de
  extensiones, con el mismo número; las de Zócalo, con la versión de Zócalo que trae. La tienda
  muestra solo las de la versión de esta instalación; una extensión nueva aparece, sin instalar, con
  la versión nueva de la aplicación (00 · R5). Un arreglo de una extensión llega con la próxima
  versión.
- **R7.5** **Lo instalado se pone al día solo,** a la «Hora de actualizar» (06 · R23.10): el servidor
  baja lo fijo nuevo y la misma versión de cada extensión instalada, y si algo no contesta bien
  vuelve todo junto a lo anterior.
- **R7.6** **Corren adentro del servidor del negocio,** junto a lo fijo, porque son de la aplicación;
  ninguna se sale de lo que su ficha dice que agrega. Una extensión que necesite su propio programa
  corriendo aparte no existe hoy (ADR-021, «Lo que falta decidir»).
- **R7.7** **Una extensión nueva se ve como nueva:** aparece en la tienda con la marca «Nueva»
  durante 30 días desde que llega con su versión, arriba de la lista. Además, Más → Extensiones
  muestra un punto, para cada persona, hasta que esa persona abre la tienda. El punto no es un
  número y no se suma al de Más (00 · R1.9).
- **R7.8** **Ninguna extensión se instala sola, nunca:** siempre la instala una persona, con
  «Instalar». Una nueva llega sin instalar, y ponerse al día (R7.5) solo cambia la versión de lo que
  ya estaba instalado.

## 8. El precio

- **R8.1** **Cada extensión tiene un precio,** que hoy es $ 0 para todas: se ven «Gratis» y no se
  cobra nada.
- **R8.2** **El día que se cobre,** comprar una extensión lo hace solo el Superadministrador.

## 9. Quién hizo qué

- **R9.1** **Se anota** instalar, desinstalar y borrar los datos de una extensión, con quién lo hizo y
  cuál (05). Mirar la tienda no se anota.

## 10. Seguridad

- **R10.1** **El servidor controla el permiso en cada pedido** de la tienda, no solo la aplicación.
- **R10.2** **Lo de una extensión que no está instalada no responde,** para nadie: el servidor lo
  trata como si no existiera, también para una IA conectada (11).
- **R10.3** **No se puede subir código** a la tienda: solo se instalan paquetes del catálogo de
  extensiones firmados por quien publica la aplicación (R7.1). Uno sin firma, con otra firma o dañado no se instala, y
  queda anotado el intento.
- **R10.4** **Una IA conectada no instala ni desinstala extensiones** (11 · R6.2).

## 11. Para vos o para todo el negocio

- **R11.1** **Cada extensión dice para quién es.** **«Para vos»:** la instala cualquier persona, solo
  para ella, en todos sus dispositivos; no toca datos de los demás ni trae permisos. Son
  «Configuración completa» (04 · R12.3), «Espejo» (03 · R11.2) y «Atajos de teclado» (13 · R1.1). **«Para todo el negocio»:** las
  demás; cambian lo que ven todos y necesitan «Instalar extensiones».
- **R11.2** **Una «Para vos» instalada** se ve en la lista como «Instalada para vos»; quien no la
  tiene la ve sin instalar, aunque otros la tengan. Una «Para todo el negocio» se ve igual para
  todos.
- **R11.3** **Quien da de baja a una persona** no le toca sus «Para vos»: vuelven si vuelve (02 · R4).

## 12. Pedírsela al administrador

- **R12.1** **Quien no tiene «Instalar extensiones»** ve en la ficha de una «Para todo el negocio»
  «Pedírsela al administrador», con un renglón opcional para decir para qué. Después la ficha dice
  «Pedida».
- **R12.2** **Quienes tienen «Instalar extensiones»** ven el número de pedidos sin contestar en Más →
  Extensiones y en Más, donde se suma a las anomalías abiertas (00 · R1.9); quien no tiene ese
  permiso no lo ve. Arriba de la lista, cada extensión pedida con quiénes la pidieron, cuándo y para
  qué, con «Instalar» (R3) y «Ahora no». Varios pedidos de la misma extensión son un solo renglón.
- **R12.3** **Al contestar,** quien la pidió ve en la ficha «Instalada» o «El administrador dijo que
  no por ahora», y puede volver a pedirla. Una extensión que se instala por otro camino deja sus
  pedidos contestados.
- **R12.4** **Se anotan** pedir, instalar por un pedido y «Ahora no», con quién y cuándo (05).

## 13. Fija o como extensión

- **R13.1** **Cada aplicación decide, por cada pieza que toma, si va fija o como extensión,** y lo
  escribe en su plan. La regla para decidirlo: si quien usa la aplicación tiene que poder elegir, va
  como extensión; si es infraestructura o seguridad (entrar, las sesiones, roles y permisos, Quién hizo
  qué), va fija. La misma pieza puede ir fija en una aplicación y como extensión en otra.
- **R13.2** **Una pieza fija está siempre,** en toda instalación y para todas las personas, desde que
  la aplicación la trae: no aparece en la tienda y no se desinstala. Vale lo que su capítulo dice de
  ella instalada; una «Para vos» fija la tiene cada persona, sin instalarla.
- **R13.3** **El molde de una extensión:** una pieza que puede ir como extensión dice en su capítulo,
  en la sección «Fija o como extensión», qué necesita (otras piezas, internet, la IA), qué pantallas,
  permisos y ajustes suma, para quién es (R11), qué pasa sin ella y qué pasa con sus datos al
  desinstalarla. Una pieza que no lo dice va solo fija.
- **R13.4** **«Con» y «sin» una pieza:** una pieza **está** cuando la aplicación la tomó fija, o como
  extensión y está instalada (para una «Para vos», instalada por esa persona). «Sin» una pieza vale
  igual para la aplicación que no la tomó y para la que la tomó como extensión sin instalar. En los
  escenarios de todos los capítulos, las piezas que se nombran van como extensión, salvo que el
  escenario diga otra cosa.

## Escenarios

### La tienda y el permiso

- **E01** **Dado** una persona con el rol Administrador, **cuando** abre Más, **entonces** ve
  «Extensiones» y la tienda.
- **E02** **Dado** una persona con solo un rol fijo de la aplicación, **cuando** abre Más → Extensiones,
  **entonces** ve la tienda: «Espejo» con «Instalar» y «Procesos» con «Pedírsela al administrador».
- **E03** **Dado** la tienda abierta, **cuando** se corta la conexión, **entonces** se ve gris con
  «Sin conexión» y no se puede instalar ni desinstalar; vuelve sola al volver la conexión.
- **E04** **Dado** «Procesos» instalada en pruebas, **cuando** se abre la tienda en producción,
  **entonces** «Procesos» no está instalada ahí.
- **E47** **Dado** una aplicación que llama a su negocio «el estudio», **cuando** se abre la tienda y
  el catálogo no contesta, **entonces** las extensiones dicen «Para todo el estudio» y el aviso dice
  «La tienda de <nombre de la aplicación> no contesta; lo instalado sigue andando».

### Qué se ve

- **E05** **Dado** la tienda, **cuando** se abre, **entonces** están las extensiones de Zócalo y las de
  la aplicación de esta versión (R7.2), cada una con su ícono, su nombre, su descripción corta,
  «Gratis» y si está instalada.
- **E06** **Dado** la ficha de una extensión que necesita «IA», **cuando** se abre, **entonces** dice qué
  agrega, que necesita «IA» e internet, y tiene capturas.
- **E07** **Dado** la tienda, **cuando** se busca algo fijo de la aplicación, **entonces** no está:
  no se instala ni se desinstala.

### Instalar

- **E08** **Dado** «Mejoras y errores» sin instalar, **cuando** se toca «Instalar», **entonces** se
  instala sin preguntar y Más tiene Mejoras y errores.
- **E09** **Dado** una extensión que necesita «IA», las dos sin instalar, **cuando** se toca «Instalar»
  en esa extensión, **entonces** dice que necesita «IA» y ofrece «Instalar las 2», que instala las dos.
- **E10** **Dado** «Instalar las 2» y una falla al instalar la segunda, **cuando** termina,
  **entonces** no quedó ninguna instalada y dice que no se pudo.
- **E11** **Dado** «Procesos» recién instalada, **cuando** se miran los roles, **entonces** sus permisos
  los tienen Administrador y Superadministrador, y los roles fijos de la aplicación no.
- **E12** **Dado** «Procesos» instalada y «Administración completa» sin instalar, **cuando** se arma un
  proceso, **entonces** valen los números de arranque de los procesos (06 · R22.3, R22.4).
- **E13** **Dado** la computadora instala «Procesos», **cuando** el celular de otra persona hace su
  próximo pedido, **entonces** ve «Procesos» en Más, sin recargar.

### Desinstalar

- **E14** **Dado** «Procesos» instalada, **cuando** se toca «Desinstalar», **entonces** pide
  confirmar, diciendo que deja de verse Más → Procesos con sus permisos y que los dibujos se guardan.
- **E15** **Dado** «IA» y una extensión que la necesita, instaladas, **cuando** se quiere desinstalar
  «IA», **entonces** no deja y dice qué extensión la necesita.
- **E16** **Dado** un borrador de un proceso, **cuando** se quiere desinstalar «Procesos», **entonces**
  no deja y dice qué borrador hay que terminar.
- **E17** **Dado** «Procesos» desinstalada, **cuando** se vuelve a instalar, **entonces** están los
  mismos procesos, con sus dibujos.
- **E18** **Dado** un rol armado con un permiso de «Procesos» y «Procesos» desinstalada, **cuando** se
  vuelve a instalar, **entonces** el rol vuelve a tener ese permiso.
- **E19** **Dado** «Procesos» instalada, **cuando** se busca «Borrar sus datos», **entonces** no está:
  primero hay que desinstalarla.
- **E20** **Dado** «Procesos» desinstalada, **cuando** el Superadministrador toca «Borrar sus datos» y se confirma,
  **entonces** los procesos se borran y al reinstalarla no hay ninguno; en Quién hizo qué siguen los
  cambios de los procesos y queda quién borró los datos.

### Dos a la vez, lo fijo y el precio

- **E21** **Dado** dos Administradores con la ficha de «Procesos» abierta, **cuando** uno la instala y
  el otro toca «Instalar» después, **entonces** el segundo ve que ya está instalada.
- **E22** **Dado** ninguna extensión instalada, **cuando** se usa todo lo fijo de la aplicación,
  **entonces** todo anda.
- **E23** **Dado** cualquier extensión, **cuando** se mira su precio, **entonces** dice «Gratis» y al
  instalarla no se pide ningún pago.

### Quién hizo qué y seguridad

- **E24** **Dado** un Administrador que instala «Procesos» y la desinstala, **cuando** se abre Quién
  hizo qué, **entonces** están las dos cosas, con quién y cuándo.
- **E25** **Dado** «Procesos» sin instalar, **cuando** llega al servidor un pedido de los procesos,
  **entonces** lo contesta como si no existiera, también para un Superadministrador.
- **E31** **Dado** «Procesos» sin instalar y sin su código en el servidor, **cuando** se toca
  «Instalar», **entonces** avisa que el servidor se reinicia unos segundos; al confirmar, la ficha
  muestra «Descargando…» y «Instalando…», y las otras personas ven «Reconectando…» unos segundos.
- **E32** **Dado** una descarga cortada a la mitad, **cuando** termina, **entonces** «Procesos» no
  quedó instalada ni a medias y la ficha dice «No se pudo instalar Procesos» con «Probar de nuevo».
- **E33** **Dado** un paquete que no está firmado por quien publica la aplicación, **cuando** el servidor lo baja,
  **entonces** no lo instala y queda anotado el intento.
- **E34** **Dado** el catálogo de extensiones sin contestar, **cuando** se abre la tienda, **entonces**
  dice «La tienda no contesta; lo instalado sigue andando», sin «Instalar», y todo lo
  instalado anda.
- **E35** **Dado** una instalación en la versión 3 de la aplicación, **cuando** se abre la tienda,
  **entonces** solo están las extensiones de la versión 3; **y cuando** se actualiza a la 4 a la
  «Hora de actualizar», **entonces** lo instalado pasa a su versión 4, y si algo no contesta bien,
  todo vuelve a la 3.
- **E36** **Dado** «Procesos» instalada, **cuando** se desinstala, **entonces** su código se borra del
  servidor y sus dibujos se guardan; al reinstalarla se baja de nuevo y los dibujos están.
- **E37** **Dado** una persona con solo un rol fijo de la aplicación, **cuando** instala «Configuración
  completa», **entonces** elige sus colores en todos sus dispositivos y los demás siguen sin la
  extensión.
- **E38** **Dado** «Espejo» instalada por Ana, **cuando** Luis abre la tienda, **entonces** ve «Espejo»
  sin instalar.
- **E39** **Dado** una persona sin «Instalar extensiones», **cuando** toca «Pedírsela al administrador»
  en «Procesos» y escribe «para dibujar cómo se abre el local», **entonces** la ficha dice «Pedida» y
  los Administradores ven un 1 en Más → Extensiones y lo suman en Más, y el pedido arriba de la
  lista, con quién, cuándo y para qué; ella no ve ningún número por su pedido.
- **E40** **Dado** dos personas que pidieron «Procesos», **cuando** un Administrador abre la tienda,
  **entonces** ve un solo renglón con las dos; **y cuando** toca «Instalar», **entonces** a las dos
  les dice «Instalada».
- **E41** **Dado** un pedido de «Procesos», **cuando** un Administrador toca «Ahora no»,
  **entonces** quien la pidió ve «El administrador dijo que no por ahora» y puede volver a pedirla.
- **E42** **Dado** una persona con solo un rol fijo de la aplicación, **cuando** manda al servidor el
  pedido de instalar «Procesos», **entonces** se rechaza y queda anotado el intento.
- **E26** **Dado** una persona sin «Instalar extensiones», **cuando** manda al servidor el pedido de
  instalar una extensión, **entonces** se rechaza y queda anotado el intento.
- **E27** **Dado** la tienda, **cuando** se quiere subir un archivo para instalar algo, **entonces**
  no hay forma: solo están las extensiones de R7.2.
- **E28** **Dado** una IA conectada, **cuando** pide instalar una extensión, **entonces** no hay
  ninguna función para eso.
- **E29** **Dado** «Procesos» desinstalada y un Administrador sin el rol Superadministrador, **cuando** abre su ficha, **entonces** no tiene «Borrar sus datos».
- **E30** **Dado** una persona con Más → Procesos abierto, **cuando** otra desinstala «Procesos», **entonces** con su próximo pedido ve «Ya no está instalada» y a los 5 segundos vuelve a la primera opción del menú.

### Lo nuevo, la acción de la ficha y el número de Más

- **E43** **Dado** una extensión que llegó hace 10 días con la versión nueva, **cuando** se abre la
  tienda, **entonces** está arriba de la lista con la marca «Nueva» y sin instalar; **y dado** que
  llegó hace 31 días, está en su lugar, sin la marca.
- **E44** **Dado** una extensión nueva y una persona que no abrió la tienda desde que llegó, **cuando**
  abre Más, **entonces** Extensiones tiene un punto; **y cuando** abre la tienda y vuelve a Más,
  **entonces** el punto ya no está, para ella; las demás lo siguen viendo hasta abrirla.
- **E45** **Dado** una extensión nueva sin instalar, **cuando** pasa la «Hora de actualizar», **entonces**
  sigue sin instalar: solo se pone al día lo que ya estaba instalado.
- **E46** **Dado** la ficha de una extensión instalada, **cuando** se la mira, **entonces** «Desinstalar»
  es su acción principal pero se ve con un color suave de advertencia, no con el de la acción
  principal.

### Fija o como extensión

- **E48** **Dado** una aplicación que toma «Procesos» fija, **cuando** se abre la tienda, **entonces**
  «Procesos» no está; **y cuando** un Administrador abre Más, **entonces** está Procesos, sin haber
  instalado nada.
- **E49** **Dado** una aplicación que no toma «Procesos», **cuando** se abre la tienda o Más,
  **entonces** «Procesos» no está en ningún lado, sin hueco ni «Pronto».
- **E50** **Dado** una aplicación que no toma esta librería, **cuando** se abre Más, **entonces** no
  está Extensiones, y todo lo que la aplicación toma está para quien tiene su permiso.
- **E51** **Dado** una aplicación que toma «Atajos de teclado» fija, **cuando** cualquier persona entra
  en la computadora, **entonces** tiene los atajos sin instalarlos, y la tienda no los muestra.
