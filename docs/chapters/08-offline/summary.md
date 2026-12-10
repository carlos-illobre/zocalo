# 08 · Sin conexión: resumen

La librería «Sin conexión»: trabajar sin internet, en dos etapas. Reglas completas en [rules.md](rules.md).

**Estado:** etapa a (entrar sin conexión), aprobada. Etapa b (trabajar sin conexión): reglas y
pantallas aprobadas (etapa 1).

**Lo que pone la aplicación:** qué se hace sin conexión y qué hace el rechazo con cada cosa («Lo
que se hace sin conexión») y qué va en la copia («La copia»), con los datos privados que van igual y su porqué («Las
excepciones de la copia»).

**Fija o como extensión:** «Sin conexión», entera, las dos etapas, va fija o como extensión («Para todo el negocio»), como decida la aplicación; necesita entrar (01), Personas (02), Configuración (04) y las anomalías (06); lo fijo de la aplicación está hecho para sumarla sin rehacer nada; como extensión, desinstalarla avisa, y lo que llegue sin mandar después se revisa como si siguiera instalada: lo que no pasa va a «Hecho sin conexión», que sigue mientras tenga algo abierto (R14; constitución, IV).

## Cada regla en una línea

- **La idea:** el sistema no frena, revisa: sin conexión deja entrar a quien conoce y, al volver la
  conexión, el servidor lo confirma.
- **La opción:** «Trabajar sin conexión», en Configuración del celular y de la computadora (04 · R5);
  solo con el permiso (al instalar, el rol Administrador). En el celular, solo si la huella está
  vinculada (sin ella, apagada y dice por qué); la computadora no pide huella y no deja entrar sin
  conexión. Se apaga sola si la cuenta se da de baja o pierde el permiso (R1).
- **Entrar sin conexión:** con la huella (las horas se cuentan con el tiempo medido en el celular,
  no con su reloj), solo la cuenta vinculada a ese celular, si estaba activa
  en el último contacto, hasta 24 horas después de ese contacto y no si la sesión se cerró desde
  otro dispositivo (R2).
- **Al volver la conexión:** el servidor revisa la prueba de la huella; si pasa, se sigue sin volver
  a entrar; si no, aparece la entrada encima, sin perder nada (R3).

## Lo decidido de la etapa b: trabajar sin conexión

### Qué se puede hacer

- **Sin conexión se puede** hacer lo que la aplicación marca, cada cosa en su capítulo, y mandar un
  aviso de error o mejora (09). **Necesita conexión** todo lo demás.
- **Hasta el tope de horas** que fija Administración (06) desde el último contacto con el servidor, de
  arranque 24; pasado eso, solo se ve.
- **La computadora también puede tener «Trabajar sin conexión»,** con el mismo permiso: no para entrar
  sin conexión, que sigue siendo solo con la huella del celular, sino para seguir con la sesión ya
  abierta, con las mismas reglas y el mismo tope.

### Lo que se guarda en el dispositivo

- **La copia,** con lo mínimo para trabajar, que pone la aplicación, sin lo que esconde un permiso de
  ver ni datos privados que no hacen falta; muestra de cuándo es. Se baja sola solo por Wi-Fi. Pasados
  los días que fija Administración (06), de arranque 3, avisa de cuándo es y ofrece «Ponerla al día
  con datos», que dice cuánto va a bajar.
- **Las fotos no se guardan:** se ven solo las que el dispositivo ya había mostrado.
- **Va cifrado.** En el celular, con una clave que solo da la huella; un celular que no puede cifrar
  así no puede prender «Trabajar sin conexión», y dice por qué. En la computadora, la clave la da el
  servidor al entrar.
- **Si la copia no entra en el dispositivo,** no se baja y avisa; se sigue con la que había.
- **Al apagar la opción, dar de baja la cuenta o denunciar el celular perdido,** la copia se borra del
  dispositivo apenas este se entera. Lo que estaba sin mandar no se borra: se manda, y va a las
  anomalías si corresponde.
- **Perder lo no enviado** (el celular roto o borrado) es un riesgo aceptado.

### Mandar lo hecho

- **Sale solo, apenas vuelve la conexión,** también con datos móviles, en el orden en que se hizo.
- **El servidor no frena, revisa:** lo que pasa se aplica tal cual, con los valores con que se hizo;
  lo que no pasa va a las anomalías.
- **La hora es la del servidor:** la del último contacto más el tiempo que midió el cronómetro del
  dispositivo, que no depende de su reloj. Si el cronómetro no alcanza, va la hora del reloj con
  «hora no confirmada»; si esa hora es imposible (anterior al último contacto o posterior a la
  llegada), se toma la hora de llegada y suma la anomalía «Hora imposible».
- **Si dos dispositivos tocan lo mismo,** se aplica en el orden de la hora en que se hizo; lo que ya
  no tiene sentido al llegar no se aplica y va a las anomalías, con los dos lados a la vista. Si dos
  corrigen lo mismo, se aplica la primera.
- **Lo que su capítulo marca** se aplica y suma una anomalía.
- **Lo hecho con un permiso que la persona perdió mientras tanto** queda sin aplicar, a revisar. Lo
  hecho sin un permiso que nunca tuvo se rechaza.
- **Lo que su capítulo dice que se pierde al llegar** se pierde, con aviso a quien lo hizo.
- **Lo hecho por alguien dado de baja,** o desde un celular denunciado, queda sin aplicar hasta que
  quien tiene «Revisar las anomalías» lo acepta o lo rechaza (nadie decide lo propio), de a uno o todo el envío junto. Lo aceptado se aplica en ese
  momento, con la fecha en que se hizo.
- **En espejo y sin internet,** si solo uno de los dos dispositivos tiene la opción, lo hecho se
  guarda en ese y sale por ese.
- **«Salir» con cosas sin mandar** avisa cuántas hay y deja salir: quedan guardadas y cifradas, y se
  mandan cuando esa persona vuelve a entrar en ese dispositivo con conexión. Lo mismo si la sesión
  vence.

### Lo que ve la persona

- **La luz de conexión** dice cuánto hay por enviar (00). En cada lista, lo propio sin
  mandar lleva la marca «Sin mandar»; lo de los demás se ve como estaba en el último
  contacto, con su hora.
- **Si algo lleva sin mandarse** más de las horas que fija Administración (06), de arranque 4, la luz
  se pone en rojo y pide buscar internet.
- **Cuando se rechaza algo,** quien lo hizo ve, la próxima vez que abre, un aviso que no
  se va solo: qué fue, por qué no pasó y qué hizo el sistema. Lo aceptado no avisa.

### Anomalías (06) y Quién hizo qué (05)

- **«Hecho sin conexión»** es un tipo propio de anomalía, agrupado por envío (dispositivo, persona,
  hora en que se hizo y hora de llegada). Cada cosa dice por qué no pasó y tiene «Aceptar» y «Rechazar»,
  sueltos o para todo el envío. Qué hace rechazar lo dice el capítulo de cada cosa.
- **Cada acción hecha sin conexión** lleva esa marca, con la hora en que se hizo y la de llegada;
  aceptar o rechazar se anota con quién lo hizo.

## Lo que falta decidir

Nada.
