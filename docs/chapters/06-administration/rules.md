# 06 · Administración: reglas

La librería de la administración: lo que un Administrador fija para todos y cumplen todos los
dispositivos, y las anomalías. Lo que cada persona elige
para sí misma está en Configuración (capítulo 04). Se construye en dos etapas: **a. Ajustes para
todos** (R1 a R7) y **b. Anomalías** (R9), que se construye con el primer capítulo de la aplicación
que suma anomalías. Los ajustes que suma cada librería que la aplicación toma, o la aplicación, llegan con ella: acá están los de Zócalo, con su rango y su valor de arranque; los de la aplicación los pone
ella, cada uno con su regla en el capítulo que lo usa («Los ajustes para todos»).

**Estado:** etapa a, aprobada y programada; la etapa b, aprobada y programada; R11 (la entrada),
aprobada y programada.

**Lo que no está acá, y por qué:**

- **La zona horaria del negocio no se cambia desde la aplicación:** se fija una sola vez, al instalar
  el sistema, porque cambiarla corre el día de todo lo que se cuenta por día. Acá solo se ve (R5).
- **No hay un tiempo de sesión por rol:** en un negocio chico no hace falta; vale el mismo para todos
  (R6.4).
- **No hay «Volver a los valores de arranque»:** cada valor anterior queda en Quién hizo qué (R2.5).

## 1. La pantalla

- **R1.1** **Más → Administración**, en el celular y en la computadora, con las mismas reglas.
- **R1.2** **La ve cualquiera con sesión**, sin permiso: a cualquiera le sirve saber cómo está fijado lo
  que usa. Solo quien tiene «Cambiar los ajustes» (R1.4) puede cambiar algo; sin ese permiso cada
  ajuste se ve con su valor, sin poder tocarlo, y la pantalla dice arriba qué permiso hace falta
  para cambiarlo y quién lo tiene.
- **R1.3** **Cada ajuste dice qué cambia en su ayuda «?»**, al lado del ajuste, y la pantalla dice
  arriba que lo que se fija acá vale para todos. A la vista, cada ajuste muestra su nombre, su valor y
  su rango, corto («1 a 365»); la línea que explica qué cambia va en su «?», no a la vista
  (00 · R3.2). Los ajustes se agrupan por tema: primero los grupos que pone la aplicación («Los
  ajustes para todos») y después los de Zócalo: el negocio (la zona horaria, R5, y los datos del
  negocio que pida la aplicación), el acceso (los tiempos de la sesión, los días del vínculo y la
  entrada, R11), sin conexión (R21), y mejoras y errores y procesos (R22). La IA tiene su pantalla
  (capítulo 10). Cada capítulo que trae un ajuste para todos lo suma acá, en su grupo, con las mismas
  reglas.
- **R1.4** **El permiso es «Cambiar los ajustes»,** en el grupo «Administración», que deja cambiar
  cualquier ajuste de esta pantalla. Como todo permiso nuevo, se le suma solo al rol Administrador
  (02 · R7.4). **No cambia** la clave de la IA (10 · R1.2) ni lo que la aplicación marca como del
  Superadministrador («Los permisos del Superadministrador»), que piden cada uno su permiso,
  solo del rol Superadministrador (02 · R7.4).
- **R1.5** **El servidor controla cada cambio:** sin el permiso, lo rechaza sin cambiar nada,
  diciendo qué permiso hace falta (02 · R7.6), y queda como intento rechazado en Quién hizo qué
  (05 · R1.2).
- **R1.6** **Necesita conexión:** los ajustes están en el servidor. Sin conexión, la pantalla se ve
  gris con lo último que se vio, con «Reintentar», y no deja cambiar nada.
- **R1.7** **Con el celular y la computadora vinculados,** ir a Administración se espeja como
  cualquier pantalla (03 · R6). Un cambio hecho en uno se ve en los dos, porque es el mismo valor
  para todos.
- **R1.8** **En la computadora, con el teclado se llega por grupo, no por ajuste,** con
  «Atajos de teclado» (13): Alt + G, su atajo de arranque (13 · R3.1), lleva la marca a la lista de los
  grupos, donde cada grupo se elige con su letra sola, sin Alt, como en el menú (13 · R2.7); esas
  letras no cuentan en las 8 de la pantalla. Sin «Atajos de teclado», cada grupo se abre tocándolo.
  Adentro del grupo, ↑ y ↓ recorren sus ajustes, y ← y → las opciones de cada uno. Son decenas de
  ajustes en muchos grupos: no entran en las 8 letras fijas de una pantalla ni con una por grupo, y una
  tecla por opción llenaría la pantalla de letras sin ahorrar nada. En el celular no hay atajos
  (13 · R1.2): las letras no existen ahí.
- **R1.9** **En el celular, una página por grupo,** como los Ajustes del teléfono: Administración
  muestra la lista de los grupos (R1.3) y cada grupo se abre en su propia página, con sus ajustes;
  «‹ Atrás» vuelve a la lista. Lo de arriba de la pantalla (que vale para todos y, sin el permiso,
  qué permiso hace falta, R1.2) se ve en la lista de los grupos. Los ajustes, sus reglas y cómo se
  guardan son los mismos que en la computadora; cambia solo dónde está cada uno.
- **R1.10** **Las pantallas de Administración tienen un acceso directo de una a otra,** además del
  menú: los ajustes, Anomalías, IA y las pantallas de Administración que suma la aplicación (
  «El menú»). Desde cualquiera de
  ellas se pasa a las demás de un toque, sin volver a Más. Cada acceso aparece solo para quien puede
  abrir esa pantalla (00 · R1.8), con el número de las anomalías abiertas en el de Anomalías (R9.5).

## 2. Cómo se guarda un ajuste

- **R2.1** **Se guarda al cambiarlo,** sin botón «Guardar». Abajo aparece un aviso con lo que cambió
  y «Deshacer» durante 5 segundos; deshacer vuelve al valor anterior y queda como otro cambio. No
  hay ventana de confirmación, salvo para los ajustes que su capítulo dice que la piden, porque cambian muchas cosas a la vez.
- **R2.2** **Un valor que no vale no se guarda:** se dice en el lugar por qué y cuál es el rango
  (por ejemplo, «Entre 1 y 365 días»), y el ajuste sigue con el valor que tenía. Todo ajuste que
  es un número tiene su rango, escrito en su regla; salvo donde dice otra cosa, es un número
  entero.
- **R2.3** **Si dos personas cambian el mismo ajuste a la vez,** la segunda no pisa a la primera: el
  cambio no se guarda y se ve «Lo cambió <persona> recién: ahora vale <valor>», con el valor nuevo
  ya en la pantalla, para que decida de nuevo. Si cambian ajustes distintos, se guardan los dos.
- **R2.4** **Los dispositivos abiertos reciben el ajuste nuevo con su próximo pedido al servidor:**
  no hay aviso en vivo, para no gastar datos (constitución, III). Mientras tanto, lo que decide el
  servidor (cuándo vence una sesión) ya usa el valor nuevo.
- **R2.5** **Cada cambio va a Quién hizo qué,** con quién lo hizo, el ajuste, el valor anterior y el
  nuevo (05 · R1.1).

## 5. La zona horaria del negocio

- **R5.1** **Se ve, no se cambia:** se fija al instalar el sistema y es la misma para todos (00 ·
  R8.4). La pantalla la muestra con su nombre y la hora actual del negocio («Buenos Aires ·
  14:32»), en el formato de la hora de cada persona (04 · R3).

## 6. Los tiempos de la sesión

- **R6.1** **Son los dos que terminan una sesión** (01 · R3.1): sin uso y desde que se entró.
- **R6.2** **Se eligen de una lista:** sin uso, 15, 30, 60 o 120 minutos; desde que se entró, 4, 8,
  12 o 24 horas. De arranque, 60 minutos y 8 horas.
- **R6.3** **Un cambio vale desde ese momento para todas las sesiones, también las abiertas.** Si se
  acorta y una sesión ya pasó el tiempo nuevo, se termina en su próximo pedido al servidor, y la
  persona ve la entrada encima de lo que tenía, sin perder nada (01 · R3.4). Quien hizo el cambio
  también, si su sesión ya pasó el tiempo nuevo.
- **R6.4** **Valen igual para todas las personas,** cualquiera sea su rol.

## 7. Los días del vínculo

- **R7.1** **Son los días que dura un vínculo entre celular y computadora** desde la última vez que
  los dos estuvieron en espejo (03 · R2.2).
- **R7.2** **De 1 a 365 días;** de arranque, 30.
- **R7.3** **Un cambio vale desde ese momento para todos los vínculos, también los que ya existen.**
  Si se acorta y un vínculo ya pasó el plazo nuevo, se termina en su próximo contacto con el
  servidor, como si hubiera vencido (03 · R2.3).

## 9. Las anomalías

- **R9.1** **Una anomalía es algo que el sistema encontró y alguien tiene que mirar:** una
  diferencia entre el sistema y la realidad, o algo que no pudo hacer solo. Cada capítulo suma las
  suyas (R9.8).
- **R9.2** **Más → Administración → Anomalías**, en el celular y en la computadora. Muestra las
  abiertas, de la más nueva a la más vieja, cada una con su tipo, cuándo pasó, de qué se trata y un
  enlace a lo que la causó, que dice su capítulo. Se
  filtra por tipo y por estado.
- **R9.3** **Un solo permiso:** «Revisar las anomalías», en el grupo «Administración», que deja
  verlas y marcarlas, y aceptar o rechazar lo de «Hecho sin conexión» (R9.9). Se le suma solo al rol
  Administrador (02 · R7.4). Sin él, la opción no está en el menú (02 · R7.7).
- **R9.4** **Los estados:** abierta; **revisada**, cuando alguien la marca «Revisada», con una nota
  si quiere (R9.11); y **cerrada**, cuando deja de valer sola, según lo que diga su capítulo. Una revisada
  se puede volver a abrir. Las revisadas y las cerradas se ven con el filtro.
- **R9.5** **Cuántas hay abiertas se ve en el menú,** en Más y en Administración, para quien tiene
  el permiso; sin abiertas, no hay número. El número llega con los pedidos que ya hace la
  aplicación, sin aviso en vivo (constitución, III).
- **R9.6** **Necesita conexión,** como toda la pantalla (R1.6), y se espeja como cualquiera (R1.7).
- **R9.7** **Marcar una anomalía como revisada o volver a abrirla va a Quién hizo qué,** con la nota
  (05 · R1.1).
- **R9.11** **«Marcar revisada» abre una hoja corta** con la nota, que es opcional, y «Listo», en
  los dos dispositivos: así el teclado del celular no separa la nota del botón. «Listo» la marca
  revisada, con la nota si se escribió; cerrar la hoja sin «Listo» no marca nada. En la computadora,
  con «Atajos de teclado», Alt + M (su atajo de arranque) abre esa hoja para la anomalía elegida.
- **R9.8** **Los tipos de anomalía,** cada uno con lo que muestra y cómo se cierra en su capítulo.
  Los de Zócalo:

  | Capítulo | Tipos |
  |---|---|
  | Sin conexión (08 · R11, R7.6) | «Hecho sin conexión» · «Hora imposible» |
  | La IA (10 · R3.2) | «La IA llegó al 80 % del tope» · «Se alcanzó el tope de la IA» · «La clave de la IA no anda» |

  Los de la aplicación, cada uno en su capítulo, se suman a esta lista («Los tipos de
  anomalía»). Mejoras y errores (09) y Procesos (12) no suman anomalías. **Una «hora no confirmada»
  que es posible no es una anomalía:** queda solo como marca en Quién hizo qué (05 · R2.2); va a las
  anomalías solo la imposible, como «Hora imposible» (08 · R7.6).
- **R9.9** **«Hecho sin conexión» no se marca «Revisada»: se decide.** Junta, por envío, lo que
  llegó hecho sin conexión y el servidor no aplicó, con el dispositivo, la persona, la hora en que
  se hizo y la de llegada; cada cosa dice qué es y por qué no pasó y, si chocó con lo que hizo otro
  dispositivo, muestra los dos lados (08 · R11.1, R11.2). Cada cosa tiene **«Aceptar»** y
  **«Rechazar»,** y el envío entero también, a la vista en el envío («Aceptar las 5», «Rechazar las
  5») además de en su «Otras cosas» (00 · R2.14); rechazar pide confirmación, con lo que va a pasar, y
  una decisión no se deshace (08 · R11.3, R11.8). Decide quien tiene «Revisar las anomalías», y
  nadie acepta ni rechaza lo que hizo él mismo (08 · R11.4). La anomalía se cierra sola cuando todo
  el envío quedó decidido (08 · R11.7).
- **R9.10** **Una anomalía puede ofrecer lo que la resuelve,** para quien tiene el permiso de eso: lo
  dice el capítulo de su tipo («Lo que resuelve una anomalía»).

## 11. La entrada

- **R11.1** **Las horas para entrar sin conexión** (08 · R2.2): cuánto tiempo después del último
  contacto con el servidor se puede entrar con la huella sin internet. Se eligen de una lista: 4, 8,
  12, 24, 48 o 72 horas; de arranque, 24. Más horas es más tiempo en que un celular perdido se abre
  sin que el servidor se entere.
- **R11.2** **Los intentos de entrar por minuto, por dispositivo** (01 · R2.9): uno para Google y otro
  para la huella, enteros de 3 a 60; de arranque, 10 y 20.
- **R11.3** **Los intentos fallidos por hora, por cuenta** (01 · R2.10): un entero de 5 a 100; de
  arranque, 20.
- **R11.4** **Valen desde el próximo intento,** sin cortar ninguna sesión abierta. Las horas sin
  conexión las recibe cada celular con su próximo pedido al servidor (R2.4): uno sin conexión sigue
  con las que tenía.

## 21. Sin conexión

- **R21.1** **Las horas para trabajar sin conexión** son las de entrar (R11.1): un solo ajuste para
  las dos cosas (08 · R4.3).
- **R21.2** **A los cuántos días una copia avisa que está vieja** (08 · R6.6): de 1 a 30; de
  arranque, 3.
- **R21.3** **A las cuántas horas de algo sin mandar la luz se pone en rojo** (08 · R10.3): de 1 a 24;
  de arranque, 4.
- **R21.4** **Cada dispositivo los recibe con su próximo pedido al servidor;** uno sin conexión
  sigue con los que tenía (R11.4).

## 22. Mejoras y errores, y procesos

- **R22.1** **Cuántas fotos puede llevar un aviso** (09 · R9.2): de 0 a 10; de arranque, 3.
- **R22.2** **A los cuántos días de terminado un aviso se borran su captura y sus fotos**
  (09 · R9.1): de 1 a 365; de arranque, 90.
- **R22.3** **Cuántos procesos puede haber** (12 · R2.5): de 1 a 500; de arranque, 50.
- **R22.4** **Cuántos pasos y decisiones puede tener un dibujo** (12 · R7.3): de 10 a 300; de
  arranque, 60.

## 23. Fija o como extensión

- **R23.1** **La base de la librería va fija** en la aplicación que la toma; no cumple el molde de una extensión (07 · R13.3). Es: Más → Administración con la zona horaria, para verla (R5), los ajustes que la aplicación pone en la base, las anomalías, simplificadas (R23.3), y los accesos que la aplicación le suma a la base. Cómo se guarda cada ajuste, igual que siempre (R2). Necesita Personas (02) y Quién hizo qué (05).
- **R23.2** **Los demás ajustes:** valen con su valor de arranque, el de la regla de cada uno, y no se ven ni se cambian sin «Administración completa» (constitución, XIII).
- **R23.3** **Las anomalías, sin «Administración completa»:** las abiertas, de la más nueva a la más vieja, con su detalle, «Marcar revisada» (R9.11) y lo que la resuelve (R9.10); sin filtros, sin ver las revisadas ni las cerradas y sin volver a abrir una.
- **R23.4** **«Administración completa»,** la parte que la aplicación suma fija o como extensión, «Para todo el negocio», sin necesitar otra pieza: todos los demás ajustes, en sus grupos y con sus rangos (R6, R7, R11, R21, R22, los de la aplicación y los de cada pieza que está); los filtros de las anomalías y las revisadas y cerradas, con volver a abrir una (R9); y las pantallas de Administración que la aplicación le suma.
- **R23.5** **La pantalla IA (10 · R1) es de «IA»:** llega con ella, con la clave, el tope, los interruptores y los modelos, aunque no esté «Administración completa». Sin «IA», nada de la aplicación usa IA.
- **R23.7** **Lo que trae cada pieza a Administración:** sus pantallas propias (la de IA, 10; la de las IA conectadas, 11) llegan con ella; sus números, con «Administración completa»; sus tipos de anomalía (R9.8), con ella. «Hecho sin conexión» llega con «Sin conexión» (08).
- **R23.8** **Los ajustes de «Conectar una IA» (11):** los minutos para confirmar lo que pide una IA (11 · R6.4), cuántos pedidos por minuto acepta cada conexión y cuántos renglones trae cada respuesta (11 · R7.1) y cuántos días dura una conexión (11 · R3.4): 10 minutos (de 1 a 60), 30 pedidos por minuto (de 1 a 300), 100 renglones (de 10 a 1.000) y 30 días (de 1 a 365) de arranque.
- **R23.9** **Al desinstalar «Administración completa»,** si va como extensión, los ajustes que se cambiaron siguen valiendo con su valor, sin verse, y se vuelven a ver al instalarla de nuevo.
- **R23.10** **La hora de actualizar:** la hora en punto en que el servidor se pone al día con una versión nueva, fuera del horario del negocio (ADR-021); de arranque, las 3, de 0 a 23. Con «Administración completa».
- **R23.11** **Sin «Atajos de teclado» (13):** todo lo de este capítulo se hace con el mouse o con el dedo, y el teclado hace solo lo del navegador (00 · R2.16). Las teclas que nombra son sus atajos de arranque, que valen con «Atajos de teclado» y que cada persona puede cambiar (13 · R5).

## Escenarios

### La pantalla y el permiso

- **E01** **Dado** cualquier persona con sesión, sin importar sus permisos, **cuando** abre Más,
  **entonces** ve Administración, y al abrirla ve todos los ajustes con su valor.
- **E02** **Dado** una persona sin «Cambiar los ajustes», **cuando** abre Administración, **entonces**
  ningún ajuste se puede tocar y arriba dice que hace falta «Cambiar los ajustes» y qué roles lo
  tienen.
- **E03** **Dado** una persona sin «Cambiar los ajustes», **cuando** le manda al servidor un cambio de
  un ajuste por fuera de la pantalla, **entonces** el servidor lo rechaza diciendo qué permiso falta,
  el ajuste no cambia y queda el intento rechazado en Quién hizo qué.
- **E04** **Dado** un rol nuevo armado sin «Cambiar los ajustes», **cuando** se mira el rol
  Administrador, **entonces** tiene «Cambiar los ajustes» en el grupo «Administración».
- **E05** **Dado** una persona a la que le quitan «Cambiar los ajustes» mientras tiene la pantalla
  abierta, **cuando** intenta cambiar un ajuste, **entonces** no se guarda, se le dice que ya no tiene
  el permiso y la pantalla queda sin poder tocarse (02 · R7.8).
- **E06** **Dado** un dispositivo sin conexión, **cuando** se abre Administración, **entonces** se ve
  gris lo último que se vio, con «Reintentar», y no se puede cambiar nada.
- **E07** **Dado** un dispositivo sin conexión que nunca abrió Administración, **cuando** se abre,
  **entonces** dice que hace falta conexión, con «Reintentar».
- **E08** **Dado** el celular y la computadora vinculados, **cuando** en la computadora se cambia un
  ajuste, **entonces** el celular muestra el valor nuevo.
- **E91** **Dado** Administración en el celular, **cuando** se abre, **entonces** se ve la lista de
  los grupos; **cuando** se toca uno, **entonces** se abre una página con solo los ajustes de ese
  grupo, y «‹ Atrás» vuelve a la lista.
- **E92** **Dado** Administración en la computadora, con «Atajos de teclado», **cuando** se toca Alt + G y después la letra
  de un grupo, sola, sin Alt, **entonces** la marca va a ese grupo y ↑ ↓ recorren sus ajustes; en el
  celular no hay letras.
- **E95** **Dado** el ajuste de los días del vínculo, **cuando** se lo mira, en la computadora o en
  el celular, **entonces** se ve su rango corto, «1 a 365», y su ayuda «?», sin la línea que explica;
  **cuando** se abre la ayuda, **entonces** dice qué cambia.
- **E97** **Dado** quien tiene «Revisar las anomalías», en Anomalías, **cuando** usa el acceso directo
  a los ajustes, **entonces** se abren sin pasar por Más, y desde ahí llega igual a IA y a las
  pantallas que suma la aplicación; quien no tiene «Revisar las anomalías» no ve el acceso a
  Anomalías.

### Guardar

- **E09** **Dado** quien tiene el permiso, **cuando** cambia los días del vínculo, **entonces** se guarda
  sin tocar ningún botón, aparece el aviso con «Deshacer» y en Quién hizo qué queda quién, el ajuste,
  el valor anterior y el nuevo.
- **E10** **Dado** E09, **cuando** toca «Deshacer» antes de los 5 segundos, **entonces** el ajuste
  vuelve al valor anterior y en Quién hizo qué queda otro cambio, del nuevo al anterior.
- **E11** **Dado** E09, **cuando** pasan los 5 segundos, **entonces** el aviso se va y ya no se puede
  deshacer desde ahí.
- **E12** **Dado** dos personas con la pantalla abierta, **cuando** la primera cambia los días del
  vínculo a 15 y después la segunda los cambia a 60 sin haber visto el 15, **entonces** el cambio de
  la segunda no se guarda, ve «Lo cambió <la primera> recién: ahora vale 15 días» y el valor en
  pantalla pasa a 15.
- **E13** **Dado** dos personas con la pantalla abierta, **cuando** una cambia el tiempo sin uso de la
  sesión y la otra los días del vínculo, **entonces** se guardan los dos.
- **E14** **Dado** un dispositivo abierto en otra pantalla, **cuando** alguien cambia un ajuste,
  **entonces** el dispositivo no le pide nada al servidor por eso, y recibe el valor nuevo con su
  próximo pedido.

### La zona horaria

- **E30** **Dado** quien tiene «Cambiar los ajustes», **cuando** abre Administración, **entonces** ve
  la zona horaria del negocio y la hora actual, sin poder cambiarla.
- **E31** **Dado** una persona que eligió a. m./p. m. en su Configuración, **cuando** mira la zona
  horaria, **entonces** la hora del negocio se ve con a. m./p. m.

### Los tiempos de la sesión

- **E32** **Dado** quien tiene el permiso, **cuando** abre el tiempo sin uso, **entonces** solo puede
  elegir 15, 30, 60 o 120 minutos; y el tope, 4, 8, 12 o 24 horas.
- **E33** **Dado** el tiempo sin uso en 60 minutos y una sesión con 40 minutos sin pedidos, **cuando**
  se lo pasa a 30, **entonces** esa sesión termina en su próximo pedido y la persona ve la entrada
  encima de lo que tenía, sin perder nada.
- **E34** **Dado** el tope en 8 horas y una sesión abierta hace 5 horas, **cuando** se lo pasa a 4,
  **entonces** esa sesión termina en su próximo pedido.
- **E35** **Dado** E34 y que la sesión es la de quien hizo el cambio, **cuando** el cambio se guarda,
  **entonces** el cambio queda guardado y su sesión termina en su próximo pedido.
- **E36** **Dado** el tope en 8 horas y una sesión abierta hace 5 horas, **cuando** se lo pasa a 12,
  **entonces** esa sesión sigue hasta las 12 horas desde que se entró.
- **E37** **Dado** un pedido al servidor con un tiempo que no está en la lista (por ejemplo, 45
  minutos), **cuando** llega, **entonces** se rechaza sin cambiar nada.

### Los días del vínculo

- **E38** **Dado** quien tiene el permiso, **cuando** escribe 0, 366, un número con decimales o deja
  vacío, **entonces** no se guarda y se dice «Entre 1 y 365 días».
- **E39** **Dado** los días en 30 y un vínculo que estuvo en espejo por última vez hace 20 días,
  **cuando** se los pasa a 15, **entonces** ese vínculo se termina en su próximo contacto con el
  servidor, como si hubiera vencido.
- **E40** **Dado** los días en 30 y un vínculo que estuvo en espejo por última vez hace 20 días,
  **cuando** se los pasa a 60, **entonces** ese vínculo sigue hasta los 60 días desde ese último
  espejo.

### Las anomalías

- **E45** **Dado** una persona sin «Revisar las anomalías», **cuando** abre Más → Administración,
  **entonces** no ve Anomalías; si la abre por su dirección, ve que no tiene permiso y cuál hace
  falta.
- **E46** **Dado** una persona sin «Revisar las anomalías», **cuando** pide las anomalías o marca una
  por fuera de la pantalla, **entonces** el servidor lo rechaza diciendo qué permiso falta y queda
  el intento en Quién hizo qué.
- **E47** **Dado** dos anomalías abiertas, **cuando** quien tiene el permiso mira el menú,
  **entonces** Más y Administración muestran un 2.
- **E48** **Dado** una anomalía abierta, **cuando** se la marca «Revisada» con una nota,
  **entonces** deja de verse entre las abiertas, el número del menú baja y en Quién hizo qué queda
  quién la revisó y la nota.
- **E93** **Dado** una anomalía abierta, en el celular o en la computadora, **cuando** se toca
  «Marcar revisada», **entonces** se abre una hoja corta con la nota vacía y «Listo»; **cuando** se
  toca «Listo» sin escribir nada, **entonces** queda revisada sin nota.
- **E98** **Dado** una anomalía abierta elegida en la computadora, con «Atajos de teclado», **cuando** se toca Alt + M,
  **entonces** se abre la hoja de «Marcar revisada» de esa anomalía.
- **E94** **Dado** la hoja de «Marcar revisada» abierta con una nota escrita, **cuando** se la cierra
  sin tocar «Listo», **entonces** la anomalía sigue abierta.
- **E49** **Dado** una anomalía revisada, **cuando** se la busca con el filtro y se la vuelve a
  abrir, **entonces** vuelve a las abiertas.
- **E50** **Dado** una anomalía que su capítulo cierra sola, **cuando** eso pasa, **entonces** deja
  de verse entre las abiertas sin que nadie la toque, y se ve con el filtro como cerrada.
- **E51** **Dado** ninguna anomalía abierta, **cuando** se abre Anomalías, **entonces** dice que no
  hay nada para revisar.
- **E52** **Dado** un dispositivo sin conexión, **cuando** se abre Anomalías, **entonces** se ve gris
  lo último que se vio, con «Reintentar», y no se puede marcar nada.

### La entrada

- **E56** **Dado** las horas sin conexión en 8 y un celular que habló con el servidor hace 10 horas,
  **cuando** se abre la entrada sin conexión, **entonces** todo está apagado y dice «Para entrar
  hace falta internet».
- **E57** **Dado** las horas sin conexión en 24 y un celular sin conexión desde hace 2 horas,
  **cuando** alguien con conexión las pasa a 4, **entonces** ese celular sigue con 24 hasta su
  próximo pedido al servidor.
- **E58** **Dado** los intentos con Google en 3 por minuto, **cuando** alguien prueba entrar 4 veces en
  un minuto desde el mismo dispositivo, **entonces** el cuarto no se intenta y la entrada dice cuánto
  falta.
- **E59** **Dado** quien tiene el permiso, **cuando** escribe 2 o 61 en los intentos por minuto, o 4 o
  101 en los fallidos por hora, **entonces** no se guarda y se dice el rango.

- **E73** **Dado** las horas para entrar sin conexión en 24, **cuando** se las pasa a 8,
  **entonces** valen también para trabajar sin conexión: un dispositivo que las recibió deja de
  poder trabajar sin conexión a las 8 horas de su último contacto con el servidor (08 · R4.4).

### «Hecho sin conexión»

- **E74** **Dado** un envío de tres cosas hechas sin conexión por alguien dado de baja, **cuando**
  quien tiene «Revisar las anomalías» abre la anomalía, **entonces** ve el dispositivo, la persona,
  la hora en que se hizo y la de llegada, cada cosa con por qué no pasó, y «Aceptar» y «Rechazar»
  en cada una y, a la vista, «Aceptar las 3» y «Rechazar las 3» del envío entero; no hay «Revisada».
- **E75** **Dado** E74, **cuando** acepta dos y rechaza una, confirmando el rechazo, **entonces** la
  anomalía se cierra sola y queda en Quién hizo qué quién decidió cada cosa (08 · R12.2).
- **E76** **Dado** una persona con «Revisar las anomalías» y un envío con algo que hizo ella misma,
  **cuando** lo abre, **entonces** no puede aceptar ni rechazar lo suyo, y el servidor lo rechaza si
  se lo pide directo.
- **E81** **Dado** algo hecho sin conexión con «hora no confirmada» que cae entre el último
  contacto del dispositivo y su llegada, **cuando** se abre Anomalías, **entonces** no hay ninguna
  anomalía por esa hora; **dado** una hora anterior al último contacto, sí la hay.
- **E82** **Dado** una persona con «Revisar las anomalías», **cuando** mira Más, **entonces**
  Anomalías no es una opción de Más: se llega por Más → Administración → Anomalías, y el número de
  las abiertas se ve en Más y en Administración.

### Fija o como extensión

- **E100** **Dado** «Administración completa» sin instalar, **cuando** un Administrador abre Más → Administración, **entonces** ve la zona horaria, los ajustes que la aplicación pone en la base y Anomalías, y nada más.
- **E101** **Dado** «Administración completa» sin instalar, **cuando** una sesión pasa 70 minutos sin uso, **entonces** se termina con el tiempo de arranque, 60 minutos, aunque nadie lo pueda ver ni cambiar.
- **E102** **Dado** «Administración completa» sin instalar, **cuando** se abre Anomalías, **entonces** se ven solo las abiertas, sin filtros.
- **E103** **Dado** «Administración completa» instalada y una extensión con ajustes instalada, **cuando** se abre Administración, **entonces** están sus ajustes, en su grupo.
- **E104** **Dado** «IA» instalada y «Administración completa» sin instalar, **cuando** se abre Administración, **entonces** está el acceso a IA, con la clave, el tope y los interruptores.
- **E105** **Dado** «IA» sin instalar, **cuando** se abre Administración, **entonces** no hay acceso a IA.
- **E107** **Dado** el tiempo sin uso cambiado a 30 minutos y «Administración completa» desinstalada, **cuando** una sesión pasa 40 minutos sin uso, **entonces** se termina; **y cuando** se instala de nuevo, **entonces** el ajuste se ve en 30.
- **E108** **Dado** la hora de actualizar en las 3, **cuando** sale una versión nueva a las 15, **entonces** el servidor se actualiza a las 3 de la madrugada siguiente.
- **E109** **Dado** «Conectar una IA» recién instalada, **cuando** se mira Administración completa, **entonces** sus ajustes están en 10 minutos, 30 pedidos por minuto, 100 renglones y 30 días.
