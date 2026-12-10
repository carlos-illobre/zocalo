# 10 · La IA: reglas

La librería «IA»: la clave, los modelos, el tope mensual, los interruptores y cómo sigue todo sin
ella (R4). Qué hace la IA en cada uso lo pone la aplicación («Los usos de
la IA»), y cada uso dice en su capítulo cómo sigue sin IA.

**Estado:** aprobado.

**La idea:** la aplicación funciona entera sin IA (constitución, XIV); la IA ahorra trabajo, con un
tope de gasto que nunca se pasa.

## 1. La pantalla IA

- **R1.1** **Más → Administración → IA** junta todo lo de la IA del sistema: la clave, el
  interruptor general y el de cada funcionalidad (R1.7), el modelo de
  cada uso, el tope mensual y lo gastado en el mes, en total y por uso (R2.1). La ve
  cualquiera con sesión, sin la clave, y necesita conexión (R2.11).
- **R1.2** **La clave de la IA** la pone, la cambia, la quita y la prueba solo quien tiene «Cambiar
  la clave de la IA», del rol Superadministrador (R2.4; 02 · R7.4). Nunca se vuelve a mostrar:
  se ven sus últimos 4 caracteres, con «Cambiar», «Quitar» y «Probar» (R2.3).
- **R1.3** **El modelo de cada uso** se elige de la lista de modelos de Claude, con «Cambiar los
  ajustes» (R2.5). **Estas reglas no le escriben un valor de arranque:** para cada uso va el modelo
  más barato que alcance, y cuál es lo fija el diseño técnico de la aplicación, probándolo con datos
  reales. El modelo se elige en el renglón de su uso (R1.7).
- **R1.4** **El tope mensual de la IA,** en dólares, para todos los usos juntos (R2.6): un
  entero de US$ 1 a US$ 500; de arranque, US$ 20. Al llegar al 80 % avisa, y alcanzado el tope lo
  que usa IA deja de usarla (R2.7, R2.8).
- **R1.6** **Cada cambio va a Quién hizo qué;** la clave, sin la clave (R3.1).
- **R1.7** **La aplicación funciona entera sin IA, y la IA se prende y se apaga acá**
  (constitución, XIV). Arriba hay un **interruptor general,** «Usar la IA», con lo gastado en el mes
  entre todas las funcionalidades frente al tope (R1.4). Debajo, un renglón por cada funcionalidad
  que usa IA, cada uno con su interruptor, lo que lleva gastado en el mes, en dólares, y el modelo
  con que trabaja (R1.3):

  Los usos los pone la aplicación («Los usos de la IA»): cada uno dice qué hace la IA y cómo
  sigue sin ella, en su capítulo. **De arranque están todos prendidos,** el general y los de cada
  uso: sin clave cargada no gastan nada, y al cargarla ya andan. Un uso nuevo suma acá su renglón,
  con su camino sin IA escrito en su capítulo.
- **R1.8** **Con el interruptor general apagado, todas las funcionalidades quedan apagadas,** sin
  perder cómo estaba cada una: sus interruptores se ven como estaban, sin poder tocarse, y al
  prender el general cada una vuelve a su estado. Una funcionalidad usa la IA solo si están
  prendidos el general y el suyo.
- **R1.9** **Apagar vale desde el próximo pedido:** no sale ningún pedido nuevo a Claude por esa
  funcionalidad, y uno que ya salió, termina. Apagar no cambia la clave, el tope ni el modelo, y lo
  gastado en el mes se sigue viendo.
- **R1.10** **Apagada, una funcionalidad sigue por su camino sin IA** (el que dice su capítulo, R1.7), igual
  que con el tope alcanzado (R2.8), con una diferencia: **no es un error.** No suma ninguna
  anomalía de la IA, y cada lugar dice «La IA está apagada» en vez del aviso del tope. Con la
  funcionalidad prendida y sin clave, o con el tope alcanzado, vale lo de siempre (R2.8 a
  R2.10).
- **R1.11** **Los interruptores los cambia quien tiene «Cambiar los ajustes»,** como el modelo y
  el tope, con las reglas de cualquier ajuste (R2): se guardan al tocarlos, con «Deshacer». Cada
  cambio va a Quién hizo qué, con el interruptor, cómo estaba y cómo quedó.

## 2. El servicio, la clave y el tope

- **R2.1** **Toda la IA del sistema se configura en un solo lugar: Más → Administración → IA (R1).**
  Tiene la clave, el interruptor general y el de cada uso (R1.7), el modelo para cada uso y el tope
  mensual, y muestra lo gastado en el mes. Los usos los pone la aplicación («Los usos de la
  IA»); de arranque están todos prendidos (R1.7).
- **R2.2** **El servicio es Claude, con una clave de API** (constitución, XIV). El servidor es el
  único que habla con Claude: la clave se guarda cifrada y nunca llega a la aplicación.
- **R2.3** **La clave nunca se vuelve a mostrar:** se ven solo sus últimos 4 caracteres, con
  «Cambiar», «Quitar» y «Probar». «Probar» le hace a Claude un pedido mínimo y dice el resultado:
  «La clave anda», «La clave no vale», «La cuenta no tiene crédito» o «No se pudo llegar a Claude».
- **R2.4** **La clave la cambia, la quita y la prueba solo quien tiene «Cambiar la clave de la
  IA»,** un permiso propio del grupo «Administración» que no se le suma al rol Administrador. Lo
  tiene el rol **«Superadministrador»**: todo lo del Administrador más este permiso y los que la
  aplicación marque como suyos («Los permisos del Superadministrador»). Al instalar, el rol lo
  recibe el primer Administrador, y esos permisos los da solo quien los tiene (02 · R7.4, R7.14).
- **R2.5** **El modelo de cada uso** se elige de la lista de modelos de Claude, con «Cambiar los
  ajustes» (06), y vale desde el próximo pedido. Para cada uso va el más barato que alcance: el de arranque de cada
  uso lo fija el diseño técnico de la aplicación, probándolo con datos reales.
- **R2.6** **El tope mensual** es un importe en dólares, para todos los usos juntos; lo fija quien
  tiene «Cambiar los ajustes». De arranque, US$ 20. El mes es el del calendario, en la zona del
  negocio. Lo gastado se calcula con lo que consumió cada pedido a Claude, y la pantalla lo muestra
  en total y por uso.
- **R2.7** **Al llegar al 80 % del tope, avisa:** en la pantalla de la IA y con una anomalía
  (R3.2).
- **R2.8** **Alcanzado el tope, lo que usa IA deja de usarla y lo dice,** hasta el mes siguiente o
  hasta que se suba el tope: cada uso sigue por su camino sin IA, el que dice su capítulo. Un pedido
  que ya salió, termina. Nada de lo que no usa IA se frena.
- **R2.9** **Sin clave** pasa lo mismo que con el tope alcanzado, y cada lugar dice «Falta cargar la
  clave de la IA».
- **R2.10** **Si Claude rechaza la clave o la cuenta se queda sin crédito,** lo que usa IA se
  comporta igual, dice cuál fue, y queda una anomalía (R3.2).
- **R2.11** **La pantalla la ve cualquiera con sesión,** como Administración (06 · R1), sin la
  clave. Necesita conexión.
- **R2.12** **La IA se prende y se apaga,** entera o por uso, con los interruptores de
  Administración (R1.7 a R1.11). Apagado, un uso se comporta como con el tope alcanzado
  (R2.8), sin ser un error: no suma las anomalías de la IA (R3.2) y cada lugar dice «La IA está
  apagada». Lo gastado en el mes se sigue contando y mostrando por uso.

## 3. Quién hizo qué y las anomalías

- **R3.1** **A Quién hizo qué** (05 · R1.1): poner, cambiar, quitar y probar la clave de la IA, sin la
  clave; cambiar un modelo o el tope, con el valor anterior y el nuevo; prender o apagar la IA o uno
  de sus usos (R1.11).
- **R3.2** **Las anomalías que se suman** (06 · R9):
  - **«La IA llegó al 80 % del tope»** y **«Se alcanzó el tope de la IA»:** con lo gastado por uso.
    Se cierran solas al empezar el mes siguiente o al subir el tope.
  - **«La clave de la IA no anda»:** Claude la rechazó o la cuenta no tiene crédito. Se cierra sola
    cuando un pedido vuelve a andar.
  - Un uso apagado no suma ninguna de estas (R1.10).

## 4. Fija o como extensión

- **R4.1** **Esta librería es «IA»,** entera. La aplicación la toma fija o como extensión, «Para todo el negocio» (07 · R13). Necesita Personas (02) y Administración (06), e internet para cada uso. Como extensión, al desinstalarla sus datos (la clave, lo gastado y los ajustes) se guardan, como los de toda extensión (07 · R4.5). Sin ella, nada de la aplicación usa IA y
  Administración no tiene la pantalla IA (06 · R23.5). Con ella, la pantalla llega aunque no esté
  «Administración completa».
- **R4.2** **Un uso de la IA puede venir en otra pieza,** que necesita «IA»; como extensión, para instalarse
  (07 · R4.5).

## Escenarios

### La pantalla y los interruptores

- **E62** **Dado** una persona con «Cambiar los ajustes» y sin «Cambiar la clave de la IA»,
  **cuando** abre Más → Administración → IA, **entonces** ve los últimos 4 caracteres de la clave,
  lo gastado en el mes y el tope de US$ 20, cambia el modelo de un uso y el tope, y no ve «Cambiar»,
  «Quitar» ni «Probar» de la clave.
- **E63** **Dado** el Superadministrador, **cuando** cambia la clave de la IA, **entonces** se
  guarda, se ven solo sus últimos 4 caracteres y en Quién hizo qué queda el cambio, sin la clave.
- **E83** **Dado** la pantalla de la IA, **cuando** se la mira, **entonces** arriba está el
  interruptor general con lo gastado en el mes frente al tope («US$ 6,40 de US$ 20»), y debajo un
  renglón por cada uso de la aplicación, cada uno con su interruptor, lo que lleva gastado en el mes
  y su modelo.
- **E84** **Dado** un uso apagado y los demás prendidos, **cuando** quien tiene «Cambiar los
  ajustes» apaga el interruptor general, **entonces** ningún uso le pide nada a Claude y los
  interruptores se ven como estaban, sin poder tocarse; **cuando** lo vuelve a prender, ese uso
  sigue apagado y los demás, prendidos.
- **E85** **Dado** un uso apagado, **cuando** se abre Anomalías, **entonces** no hay ninguna anomalía
  de la IA por eso, y ese uso sigue por su camino sin IA.
- **E86** **Dado** una persona sin «Cambiar los ajustes», **cuando** abre la pantalla de la IA,
  **entonces** ve los interruptores, lo gastado y los modelos sin poder tocarlos; si le manda el
  cambio al servidor, lo rechaza diciendo qué permiso falta.
- **E87** **Dado** quien tiene «Cambiar los ajustes», **cuando** apaga un uso,
  **entonces** se guarda con «Deshacer», queda en Quién hizo qué con cómo estaba y cómo quedó, y lo
  gastado en el mes por ese uso se sigue viendo.
- **E88** **Dado** un pedido a Claude que ya salió, **cuando** se apaga su uso, **entonces** ese
  pedido termina y el siguiente ya no sale.
- **E89** **Dado** una instalación nueva, sin clave de la IA, **cuando** se abre la pantalla de la
  IA, **entonces** el interruptor general y los de todos los usos están prendidos, lo
  gastado es US$ 0 y cada lugar dice «Falta cargar la clave de la IA»; **cuando** se carga la
  clave, todos andan sin tocar ningún interruptor.
- **E90** **Dado** un uso prendido y otro apagado, **cuando** se mira la
  pantalla, **entonces** cada uno muestra su gasto del mes y su modelo por separado.

### La clave, los modelos y el tope

- **E116** **Dado** quien tiene «Cambiar la clave de la IA», **cuando** carga una clave,
  **entonces** queda guardada, se ven solo sus últimos 4 caracteres y Quién hizo qué dice que la
  puso, sin la clave.
- **E117** **Dado** una clave cargada, **cuando** cualquiera pide la pantalla de la IA o lo que sea
  al servidor, **entonces** nunca recibe la clave entera.
- **E118** **Dado** un Administrador sin «Cambiar la clave de la IA», **cuando** abre la pantalla,
  **entonces** cambia los modelos y el tope, y no ve «Cambiar», «Quitar» ni «Probar»; si manda una
  clave al servidor, la rechaza.
- **E119** **Dado** una instalación nueva, **cuando** se miran los roles, **entonces** el primer
  Administrador tiene el rol «Superadministrador», y el rol Administrador no tiene «Cambiar la clave
  de la IA».
- **E120** **Dado** una clave que no vale, **cuando** se toca «Probar», **entonces** dice «La clave
  no vale»; con una cuenta sin crédito, «La cuenta no tiene crédito».
- **E121** **Dado** el tope en US$ 20 y US$ 16 gastados en el mes, **cuando** se abre la pantalla,
  **entonces** avisa que se llegó al 80 %, y hay una anomalía «La IA llegó al 80 % del tope».
- **E122** **Dado** el tope alcanzado, **cuando** se pide algo que usa IA, **entonces** no sale ningún
  pedido a Claude, ese uso sigue por su camino sin IA y dice por qué, y lo que no usa IA anda como
  siempre.
- **E123** **Dado** E122, **cuando** empieza el mes siguiente o se sube el tope, **entonces** la IA
  vuelve a usarse y la anomalía del tope se cierra sola.
- **E124** **Dado** quien tiene «Cambiar los ajustes», **cuando** escribe un tope negativo o un
  texto, **entonces** no se guarda y se dice en el lugar por qué.
- **E125** **Dado** una clave cargada, **cuando** se toca «Quitar», **entonces** lo que usa IA deja
  de usarla y cada lugar dice «Falta cargar la clave de la IA».
- **E126** **Dado** el modelo de un uso, **cuando** se lo cambia, **entonces** el próximo
  pedido de ese uso sale con el nuevo, y queda en Quién hizo qué el anterior y el nuevo.
