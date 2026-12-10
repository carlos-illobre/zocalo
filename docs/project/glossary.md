# Glosario

Las palabras de Zócalo, qué quieren decir y cómo se nombran en el código. Cada palabra tiene una sola
traducción: la de esta tabla. Una palabra nueva se agrega acá antes de usarla en el código
(constitución, principio X). Las palabras del negocio de cada aplicación están en el glosario de esa
aplicación, que suma las suyas a estas.

En el código se escriben en `camelCase` (variables, funciones), `PascalCase` (tipos) o
`snake_case` (tablas y columnas); en las rutas de la API, en plural y con guiones
(`audit-logs`).

## Zócalo y la aplicación

| Castellano | Qué es | En el código |
|---|---|---|
| Zócalo | La base sobre la que se arma una aplicación de gestión: lo que no depende del rubro | `zocalo` |
| La aplicación | Lo que se arma sobre Zócalo para un rubro, con sus capítulos, su marca y sus extensiones | `app` |
| El negocio | Quien usa una instalación de la aplicación: un local, una empresa, un estudio | `business` |
| Datos del negocio | Lo que el negocio guarda en la aplicación: lo que cargan y hacen las personas. No se muestra sin haber entrado y solo queda en un dispositivo como dicen las reglas | `businessData` |
| Lo que pone la aplicación | Un punto con nombre de un capítulo de Zócalo donde la aplicación suma lo suyo (la lista, en los capítulos) | `hook` |

## La aplicación

| Castellano | Qué es | En el código |
|---|---|---|
| Marco | El menú, la luz de conexión y la tarjeta de la persona, alrededor de cada pantalla | `frame` |
| Parte del menú | Cada una de las partes del menú abajo o al costado; la última es siempre Más | `part` (la última, `more`) |
| Opción del menú | Lo que se abre desde una parte: una pestaña, o una opción de Más | `option` |
| Pronto | La marca de lo que todavía no existe, en el ambiente de pruebas | `comingSoon` |
| Minimizar el menú | Dejarlo con solo sus íconos, en la computadora | `collapse` |
| Luz de conexión | Lo que dice si hay conexión y si queda algo por enviar | `connectionLight` |
| Ojo (ocultar los importes) | El botón de la barra de arriba que oculta los importes sensibles en todas las pantallas, y los vuelve a mostrar | `amountsToggle` (oculto: `amountsHidden`) |
| Importe sensible | Un importe que el ojo oculta como «$ ••••»; los marca la aplicación | `sensitiveAmount` |
| Sin mandar / lo pendiente | Lo que queda guardado en el dispositivo por enviar | `unsent` |
| Tarjeta de la persona / menú de la persona | Quién entró, con sus roles, «Avisar» y «Salir» | `personCard` |
| Mejoras y errores | Donde se mandan y se ven los avisos | `tickets` |
| Manual | La ayuda de la aplicación | `manual` |
| Ambiente | Pruebas o producción | `environment` (`testing` / `production`) |
| Versión nueva | Una versión de la aplicación que ya está en el servidor | `update` |
| Algo salió mal | El aviso de un error inesperado, con la captura y los últimos pasos | `crashReport` |
| Preferencia | Un valor de Configuración que se guarda en el dispositivo, para esa persona | `preference` |
| Animaciones | El movimiento por adorno de la aplicación, que se puede apagar | `animations` |
| Formato de la hora | Cómo se escribe la hora: 24 horas o a. m./p. m. | `timeFormat` (`h24`, `h12`) |
| Fecha | Un día, escrito siempre dd/mm/aaaa («09/12/2026»), en pantalla, en las planillas y en lo impreso | `date` |
| Instalar | Dejar la aplicación con su ícono en el dispositivo | `install` |
| Nombre del dispositivo | Cómo se llama un dispositivo para todos los que lo usan («Compu de la entrada») | `deviceName` |
| Se me perdió | Cortar de un toque un celular propio: sus sesiones, las computadoras que hizo entrar y su huella | `how: 'lost'` (el corte, `cutPhone`) |
| Quitar (una huella) | Sacarle la huella a un celular; si es otro, también se cierran sus sesiones y lo que hizo entrar | `how: 'remove'`; el de la mano, `removeHere` |
| Lo tuyo | Lo de la persona de la sesión en Configuración: sus dispositivos, sesiones y huellas, sin permiso; la pantalla le habla a la persona, como en «Para vos» | `mine`; en la API, `/api/me` |
| Clave del dispositivo | El identificador opaco con que la aplicación nombra a otro dispositivo propio para cortarlo: el de su huella o el de su sesión, nunca el del dispositivo | `deviceKey` (`key`) |
| Recibo | Lo que queda en Configuración después de cortar: qué se cortó, hasta «Listo» | `receipt` |
| Modo (claro / oscuro) | Cómo se ve la aplicación, de día o de noche; se cambia con el botón de sol y luna y queda en el dispositivo | `theme` (`light`, `dark`) |
| Colores / paleta | El juego de colores de la aplicación, que se elige en Configuración y queda en el dispositivo: Lavanda, Arcilla, Acero o Bosque | `palette` (`lavender`, `clay`, `steel`, `forest`) |

## Usuarios y acceso

| Castellano | Qué es | En el código |
|---|---|---|
| Persona / usuario | Quien puede entrar | `user` |
| Autorizar | Dar de alta a alguien con su correo | `authorize` |
| Activar / dar de baja | Dejar entrar o no a alguien | `activate` / `deactivate` |
| Rol | Un grupo de permisos con un nombre | `role` |
| Superadministrador | El rol que tiene todos los permisos, también los dos que el Administrador no tiene: cambiar la clave de la IA y los que sume la aplicación; no se borra y siempre lo tiene alguna persona activa | `superAdministrator` |
| Permiso | Algo que se puede hacer; son fijos | `permission` |
| Sesión | Un dispositivo en el que alguien está adentro | `session` |
| Entrar / salir | Abrir o cerrar la propia sesión | `signIn` / `signOut` |
| Cerrar a distancia | Cerrar la sesión de otro dispositivo | `revoke` |
| Llave de prueba | Lo que prueba, sin conexión, de qué sesión salió algo | `proofKey` |
| Dispositivo | Un navegador en un celular o una computadora, con su identificador | `device` |
| Huella | Entrar con el lector del celular, sin contraseña | `passkey` |
| Celular con huella | Un celular vinculado para entrar con la huella | `passkey` |
| Entrando | La espera mientras se abre la sesión, ya confirmado quién es | `entering` |
| Cómo entra | Con Google, con la huella o con el celular (la computadora, por el QR) | `way` (`google`, `passkey`, `phone`) |
| Entrar con el celular | Entrar a la computadora leyendo su código con el celular | `codes` (la carpeta) |
| Código (de entrada) | El código QR que muestra la computadora para entrar; cambia cada minuto | `code` |
| Pantalla (de la entrada) | La entrada abierta en una computadora, que espera un código y recibe los suyos | `screen` |
| Reserva | El código leído por un celular, apartado para él mientras pone la huella | `reservation` |
| Permiso de entrada | Lo que recibe la computadora cuando el celular aprueba, y cambia una vez por su sesión | `permit` |
| Trabajar sin conexión | La opción de un dispositivo, de cada persona, para seguir trabajando sin internet; en el celular deja además entrar con la huella sin conexión (capítulo 15) | `offlineOption` |
| Entrada sin conexión | Entrar con la huella sin conexión; el servidor la confirma al volver la red | `offline sign-in` (`OfflineSignIn`, `offline_sign_ins`) |
| Último contacto | El último pedido con sesión que el servidor aceptó, del que cuentan las 24 horas | `lastContact` |
| Leer / aprobar / «No soy yo» | Lo que hace el celular con un código de entrada | `read` / `approve` / `cancel` |
| Administración | Los ajustes que fija un Administrador y cumplen todos los dispositivos | `administration` |
| Configuración | Lo que elige cada persona para su dispositivo | `deviceSettings` |
| Última entrada | La última vez que una persona entró, por cualquier camino | `lastSignInAt` |
| Nunca entró | Una persona autorizada que todavía no entró ninguna vez | `neverSignedIn` |
| Cortar un celular | Cerrar las sesiones de una persona en un celular y quitarle la huella ahí, de un toque | `cutPhone` (`lost-phones`) |
| Cerrar todas | Cerrar de una vez las sesiones de una persona | `closeAll` |

## Sin conexión

| Castellano | Qué es | En el código |
|---|---|---|
| Copia | Lo que el dispositivo guarda para trabajar sin conexión: lo que pone la aplicación, sin lo privado | `localCopy` |
| Hecho sin conexión | Lo que se hizo sin internet y se manda al volver; también la marca que lleva en Quién hizo qué y el tipo de anomalía de lo que el servidor no aplicó | `offlineWork` |
| Envío | Todo lo que un dispositivo manda junto al volver la conexión | `batch` |
| En revisión | Lo hecho sin conexión que el servidor no aplicó y espera que alguien lo acepte o lo rechace | `inReview` |
| Aceptar / rechazar | Aplicar lo que está en revisión, o dejarlo sin efecto | `accept` / `reject` |
| Hora imposible | La anomalía de algo hecho sin conexión cuya hora del reloj es anterior al último contacto o posterior a la llegada; se toma la hora de llegada | `impossibleTime` |
| Hora no confirmada | La hora de algo hecho sin conexión que no se pudo calcular con la del servidor y salió del reloj del dispositivo | `unconfirmedTime` |

## Celular y computadora

| Castellano | Qué es | En el código |
|---|---|---|
| Vínculo / emparejamiento | Un celular y una computadora de la misma persona, que trabajan juntos | `pairing` |
| Vincular / desvincular | Crear o terminar el vínculo | `pair` / `unpair` |
| Espejo | Los dos vinculados en la misma parte y con el mismo trabajo en curso | `mirror` |
| Canal | La conexión abierta por la que llegan los avisos a un dispositivo | `channel` |
| Lector | El celular leyendo códigos para la computadora | `scanner` |
| Pedido de foto | La computadora pidiéndole al celular una foto, que el celular saca y le manda | `photoRequest` |
| El otro dispositivo | El vinculado, visto desde este: si está, conectado o en pausa | `otherDevice` |
| Indicador del vínculo | El teléfono de latas, con su color y un texto, que dice el estado del vínculo, en los dos | `pairingIndicator` |
| Directo | Vinculados y hablando por el Wi-Fi, sin pasar por el servidor | `direct` |
| Por el servidor | Vinculados y hablando por el servidor, de respaldo | `relayed` |
| Desconectar / reconectar | Seguir cada uno por su lado sin desvincular, y volver al espejo | `pause` / `resume` |
| Reemplazar un vínculo | Vincular con otro dispositivo, que termina el vínculo anterior | `replace` |
| Acción | Algo que hace la persona en la aplicación, con un nombre y su tecla (abrir una pantalla, guardar). No es lo que se espeja | `action` |
| Tema | Algo que una pantalla espera del servidor por el canal | `topic` |
| Campo de la cabecera | Un dato que viaja en la cabecera propia de la aplicación, en las respuestas que ya llegan | `headerField` |
| Presentarse | Que los dos vinculados intercambien su oferta y su respuesta para abrir el directo | `meet` |
| Transporte | Por dónde viajan los mensajes del vínculo: directo o por el servidor | `transport` |
| Confirmación del vínculo | La respuesta del servidor de que el vínculo y la sesión del otro siguen | `pairingCheck` |
| Valor con nombre | Algo que se ve en una pantalla y se espeja | `mirroredStore` |
| Foto (del espejo) | Todos los valores con nombre de una vez, al conectarse; no es una imagen | `snapshot` |
| Parche | Un valor con nombre que cambió | `patch` |
| Diario de la conexión | Las últimas entradas de lo que le pasó al vínculo en un dispositivo, sin datos personales | `linkJournal` |
| Tira del día | Los tramos de hoy por estado del vínculo, en el detalle del indicador | `dayStrip` |

## Administración

| Castellano | Qué es | En el código |
|---|---|---|
| Ajuste (para todos) | Un valor que fija un Administrador en Administración y cumplen todos los dispositivos | `setting` |
| Zona horaria del negocio | La zona de la que salen la hora que se muestra y el día del negocio | `businessTimeZone` |
| Tiempo sin uso | Lo que una sesión aguanta sin pedidos al servidor | `sessionIdle` |
| Tope de la sesión | Lo que dura una sesión desde que se entró, aunque se use | `sessionMax` |
| Días del vínculo | Lo que dura un vínculo desde el último espejo | `pairingDays` |
| Clave de la IA | La clave de API de Claude, que carga solo el Superadministrador | `aiKey` |
| Uso de la IA | Cada cosa para la que el sistema usa la IA: los que pone la aplicación (capítulo 10); cada uno con su interruptor, su gasto y su modelo | `aiUse` |
| Interruptor de la IA | Lo que prende o apaga la IA en Administración: el general, para toda la IA, y uno por cada uso; un uso anda solo con los dos prendidos, y de arranque están todos prendidos | `aiEnabled` (el general), `aiUseEnabled` (el de un uso) |
| Tope de la IA | Lo más que se puede gastar en IA por mes, en dólares, entre todos los usos | `aiMonthlyCap` |
| Anomalía | Algo que el sistema encontró y alguien tiene que mirar | `anomaly` |

## Núcleo y extensiones

| Castellano | Qué es | En el código |
|---|---|---|
| Instalación | El servidor de un negocio, con su base, su auditoría y sus archivos: una por negocio | `installation` |
| Núcleo | Lo que tiene toda instalación y no se desinstala. Es solo del negocio: lo del código que no conoce a las capas enchufables es «el centro del código» (ADR-020) | `core` |
| Extensión | Una funcionalidad que se suma al núcleo desde la tienda y se puede quitar; también la versión completa de lo que el núcleo trae simplificado | `extension` |
| Versión simplificada / completa | De un capítulo partido: lo que trae el núcleo, y lo que suma su extensión | `simplified` / `full` |
| Tienda de extensiones | La pantalla donde se ven las extensiones y se instalan o se desinstalan | `extensionStore` |
| Instalar / desinstalar (una extensión) | Sumar una extensión a esta instalación, o quitarla. Se dice siempre con su objeto («instalar una extensión», «instalar Conteos»), nunca «instalar» solo, para no confundirlo con «Instalar en este dispositivo» (`install`), que deja la aplicación con su ícono | `installExtension` / `uninstallExtension` |
| Rol fijo | Uno de los roles que trae el núcleo y que, sin «Usuarios completo», no se cambian: Superadministrador, Administrador y los que sume la aplicación | `fixedRole` |
| Datos de una extensión | Lo que guardó una extensión, que se conserva al desinstalarla y se borra aparte | `extensionData` |
| Catálogo de extensiones | El servicio en la nube del que cada instalación baja las extensiones | `extensionCatalog` |
| Paquete (de una extensión) | Una versión de una extensión, firmada por quien publica la aplicación, con su código, sus pantallas y los cambios de su base | `extensionPackage` |
| Para vos / Para todo el negocio | Para quién es una extensión: la instala cada persona solo para sí, o vale para todos | `personal` / `businessWide` |
| Pedido de una extensión | Lo que manda quien no puede instalar una extensión «Para todo el negocio», para que la instale el administrador | `extensionRequest` |
| Conectar una IA (MCP) | Que una IA de afuera use las funciones de la aplicación como la persona que la conectó, por el protocolo MCP | `mcp` |
| Conexión de una IA | La autorización que una persona le da a una IA para usar la aplicación en su nombre, que se puede cortar | `aiConnection` |
| Herramienta (de la IA) | Cada función de la aplicación que una IA conectada puede usar | `mcpTool` |
| Vía IA | La marca en Quién hizo qué de lo que hizo una IA por una persona | `viaAi` |
| Confirmación (de la IA) | El sí de la persona, antes de que se haga algo que pidió la IA y que cambia algo | `aiConfirmation` |
| Lo que pide la IA | La lista de pedidos de una IA conectada que esperan la confirmación de la persona, con lo que cambia cada uno | `aiRequests` |
| Atajos de teclado | La extensión «Para vos» que suma la navegación con las flechas, las letras con Alt y las teclas de cada pantalla, en la computadora | `keyboardShortcuts` |
| Atajo | La tecla, o la combinación de teclas, que hace lo mismo que un botón | `shortcut` |
| Atajos de arranque | Los atajos con los que viene la aplicación, antes de que la persona los cambie | `defaultShortcuts` |
| Mapa de atajos | La lista de todos los atajos de la persona, en Configuración, que se puede imprimir | `shortcutMap` |
| Marca (del teclado) | El foco que se mueve con las flechas, distinto del cursor de Tab y del mouse | `focusMark` |
| Cambiarlas de lugar | Darle a una acción la tecla de otra, y a la otra la de la primera | `swapShortcuts` |
| Volver a como viene | Dejar un atajo, o todos, como los de arranque | `resetShortcuts` |

## Auditoría, mejoras y procesos

| Castellano | Qué es | En el código |
|---|---|---|
| Auditoría | El registro de cada acción, con quién la hizo. La pestaña donde se consulta se llama «Quién hizo qué» | `auditLog` |
| Hecho por / hecho a | Quién hizo una acción y a quién o a qué se la hizo | `actor` / `target` |
| Intento rechazado | Una acción que el sistema no dejó hacer, y que igual se anota | `rejected` |
| Evento | Una acción registrada | `event` |
| Aviso | Lo que manda una persona para decir que algo anda mal o pedir una mejora | `ticket` |
| Algo anda mal / quiero una mejora | Los dos tipos de aviso | `bug` / `improvement` |
| Nuevo / visto / en el plan / resuelto / no se hace | Los estados de un aviso | `new`, `seen`, `planned`, `resolved`, `declined` |
| Resolver / reabrir | | `resolve` / `reopen` |
| Me frena el trabajo | La marca que pone quien avisa, para que su aviso vaya primero | `blocking` |
| Captura | La imagen de la pantalla que lleva un aviso, con lo sensible tapado | `screenshot` |
| Últimos pasos | Lo último que se tocó antes de avisar, y en qué pantalla | `lastSteps` |
| Error sin aviso | Un error que la persona no avisó: llega solo su código, sin decir quién fue | `silentError` |
| Unir / separar (un aviso) | Marcar un aviso como repetido de otro, que queda como principal, o deshacerlo. Los dos avisos siguen existiendo | `join` / `split` |
| Proceso | Un proceso del negocio dibujado con sus pasos | `process` |
| Proceso del sistema | Un proceso que viene cargado (abrir y cerrar el local), para adaptarlo | `builtInProcess` |
| Paso | | `step` |
| Decisión / respuesta | La caja del dibujo que pregunta algo («¿Hay conexión?») y cada salida suya | `decision` / `outcome` |
| Flecha | Lo que une un paso con el que sigue | `arrow` |
| Vigente / borrador | La versión que vale y la que se está cambiando | `current` / `draft` |
| Publicar / descartar el borrador | Hacer vigente el borrador, o tirarlo | `publish` / `discardDraft` |
