# ADR-021: Una instalación por negocio, y las extensiones bajadas de un catálogo

**Estado:** aceptado

## Contexto

Una aplicación hecha con Zócalo se ofrece a más de un negocio, con un núcleo que toda instalación tiene
y extensiones que cada negocio instala o desinstala desde la tienda (capítulo 07). Hoy todas las
extensiones son propias y gratis; más adelante se podrán cobrar. Hay que decidir dónde corre cada
negocio, cómo le llegan las versiones nuevas y las extensiones, cómo se verificará la licencia el día
que se cobre y cómo se prueba un sistema que anda con cualquier combinación de extensiones.

## Opciones

| Para | Opción | A favor | En contra |
|---|---|---|---|
| Dónde corre | **Un servidor por negocio** | Los datos de cada uno, aislados; una caída afecta a uno solo; la arquitectura sirve tal cual (ADR-001) | Cada servidor se actualiza, se respalda, se vigila y se paga por separado; las versiones se pueden desparejar |
| | Un servidor para muchos negocios | Un solo mantenimiento | Cada dato tiene que decir de qué negocio es y nunca mezclarse; una caída o un error afecta a todos |
| | Un servidor en el negocio | Gratis y cerca | Depende del internet intermitente del lugar (ADR-014) |
| Quién lo aloja | **Quien publica la aplicación, en la nube, a nombre del negocio** | Una sola forma de instalar, actualizar y respaldar | Quien publica opera todos los servidores |
| | El negocio contrata su máquina | Sin costo para quien publica | Cada máquina distinta; actualizar y respaldar depende de cada una |
| Cómo llegan las extensiones | Adentro de cada versión; la tienda las prende y las apaga | Sin código que se baje aparte ni firmas; instalar es instantáneo | El código de lo no instalado está igual en cada servidor |
| | **Paquetes firmados que se bajan del catálogo de extensiones** | Cada servidor tiene solo lo que usa; prepara el camino para terceros | Un servicio central más, la clave que firma se vuelve crítica, instalar tarda y puede fallar a mitad |
| Versiones de las extensiones | **En tren con el núcleo: el mismo número** | Sin cruce de compatibilidades; se prueba un juego por versión | Un arreglo de una extensión espera la próxima versión |
| | Independientes, cada una con los núcleos con que anda | Se arregla una extensión sola | Cruce de compatibilidades; hace falta el día que haya terceros |
| Dónde corren | **Adentro del servidor del negocio** | Rápido y simple; son propias | Una extensión que falla puede tirar el servidor |
| | Cada una en su contenedor | Aislada; lo que pedirán las de terceros | Más memoria por servidor; un servicio más por extensión |
| Al instalar o desinstalar | **Reiniciar el servidor, unos segundos** | La extensión arranca limpia, como en una actualización | Las pantallas abiertas ven «Reconectando…» |
| | Engancharla sin reiniciar | Invisible | Mucho más difícil de hacer bien, sobre todo al desinstalar |
| La licencia, el día que se cobre | **Firmada por quien publica y verificable sin internet, y las extensiones pagas en un repositorio privado** | Anda sin internet; atada a la instalación, con vencimiento que se renueva; el código pago no queda a la vista | Hay que renovarla; el control vive en el servidor del negocio |
| | Verificar en línea en cada arranque | Se corta al instante | Depende de internet y de un servidor central |
| | Cobrar el servicio en vez del código | Sin control de licencia | No cobra por extensión |

## Decisión

- **Una instalación por negocio:** su propio servidor, con sus contenedores, su base, su auditoría y
  sus archivos. Los datos no dicen de qué negocio son, porque en cada instalación hay uno solo. Quien
  publica la aplicación aloja cada servidor en la nube, a nombre del negocio.
- **Una imagen igual para todos, que se actualiza sola:** cada servidor baja la versión nueva fuera del
  horario del negocio, a la «Hora de actualizar» de Administración (06 · R23.10; de arranque, las 3), y
  vuelve a la anterior si no contesta bien, con el mismo mecanismo de ADR-014.
- **Un control central de salud:** cada servidor avisa a quien publica que está vivo y con qué
  versión, sin mandar nada del negocio. Las copias de la base, la auditoría y los archivos de cada
  servidor son automáticas.
- **Las extensiones se bajan del catálogo de extensiones:** un servicio en la nube de quien publica la
  aplicación, junto al control central de salud, con una base chica y un almacenamiento de archivos,
  que guarda cada versión de cada extensión como un paquete (su código del servidor, sus pantallas,
  los cambios de su base y una ficha con su nombre, su versión, lo que necesita, sus permisos, su
  peso, su precio y si es «Para vos» o «Para todo el negocio»). Cada paquete va firmado con la clave
  privada de quien publica, que no vive en ningún servidor de un negocio; el servidor verifica la firma
  con la clave pública antes de instalar, y uno sin firma, con otra o dañado no se instala.
- **El servidor de cada negocio tiene el núcleo y lo instalado,** nada más. Instalar baja el paquete,
  lo verifica, comprueba que sea de su versión y que estén las que necesita, crea las tablas de la
  extensión en su esquema y la engancha; todo o nada (07 · R3.6). Si la extensión trae código del
  servidor que no estaba, el servidor se reinicia unos segundos. Cuando nadie la tiene instalada, su
  código se borra; sus datos quedan (07 · R4.5, R4.7).
- **Van en tren con el núcleo:** cada versión de la aplicación se publica con su juego de extensiones,
  con el mismo número; las de Zócalo, con la versión de Zócalo que trae (ADR-022). La tienda muestra
  solo las de la versión de la instalación. A la «Hora de actualizar» se bajan juntos el núcleo y lo
  instalado, y si algo no contesta bien vuelve todo junto.
- **Corren adentro del servidor del negocio,** junto al núcleo. Lo de una extensión no instalada no
  existe en el servidor (07 · R10.2). Cada módulo dice al registrarse de qué extensión es; el centro
  del código no conoce a las extensiones, que se enganchan en puntos con nombre (ADR-020).
- **Las pantallas** de una extensión las baja cada dispositivo la primera vez que se abren; con «Sin
  conexión» quedan guardadas.
- **Sin el catálogo** no se instala, y lo instalado sigue andando, porque ya está en el servidor.
- **Las «Para vos»** se instalan por persona: el servidor tiene su código mientras alguien la tenga, y
  la extensión se ve solo para quienes la instalaron (07 · R11).
- **Ninguna extensión se instala sola:** la instala siempre una persona; ponerse al día solo cambia la
  versión de lo instalado (07 · R7.8).
- **La licencia, el día que se cobre:** un archivo firmado por quien publica, que el servidor verifica
  sin internet con su clave pública, atado a la instalación y con vencimiento que se renueva. El código
  de las extensiones pagas va en un repositorio privado, porque el de Zócalo es público. Hoy no se
  construye: todas las extensiones son gratis.
- **Las pruebas:** el núcleo solo, el núcleo con todas las extensiones, y cada extensión sola sobre el
  núcleo. No se prueban todas las combinaciones: cada extensión depende solo del núcleo y de las que
  declara (07 · R7.3).

## Consecuencias

- El mantenimiento crece con cada negocio: por eso todo (actualizar, respaldar, vigilar) es
  automático y central.
- Agregar una extensión es armar su paquete en cada versión y publicarlo en el catálogo; quitarla de
  una instalación borra su código de ese servidor.
- El catálogo es un servicio más que vigilar; si se cae, nadie instala, pero nada deja de andar.
- La clave privada que firma es lo más delicado del sistema: se guarda fuera de los servidores de los
  negocios y de los repositorios.
- El día que haya extensiones de terceros, las versiones independientes y el contenedor propio de
  cada extensión vuelven a estar en la mesa.
- Un error de una extensión apagada no puede tocar una instalación que no la tiene: sus rutas no
  existen ahí.

## Lo que falta decidir

- Dónde viven el control central de salud y el catálogo, y qué avisa si un servidor no responde.
- Cómo se guarda y se usa la clave privada que firma los paquetes.
- Quién opera el catálogo y firma las extensiones de Zócalo: quien publica cada aplicación, con las de
  Zócalo adentro de su catálogo (como hoy), o un catálogo central de Zócalo.
- **Una extensión que necesite su propio programa corriendo aparte, en otro contenedor,** se diseña
  cuando aparezca un caso real. Hoy todas corren dentro del servidor.
