# 00 · El marco de la aplicación: resumen

La librería del marco: lo que vale para toda pantalla de la aplicación que la toma. Reglas completas
en [rules.md](rules.md).

**Estado:** aprobado.

**Fija o como extensión:** va fija; no depende de otra librería y las que tienen pantallas la
necesitan. Lo que da una pieza que no está (no tomada, o extensión sin instalar) no aparece, sin hueco
ni «Pronto»; con la librería de extensiones, Más → Extensiones es la tienda (07); sin «Mejoras y
errores», «Algo salió mal» solo dice qué pasó y sigue; sin «Sin conexión», nada se guarda en el
dispositivo; sin «Atajos de teclado», todo se hace con el mouse (R12).

**Lo que pone la aplicación:** sus partes del menú y sus pestañas («El menú»), lo que cuenta el número
de cada una («Los números del menú»), sus formatos de importes y cantidades («Los formatos»), lo
que se tapa en una captura («Lo privado»), sus colores con significado («Los colores con
significado») y su logo, su nombre y sus paletas («La marca»).

## Cada regla en una línea

- **El ojo:** uno solo, en la barra de arriba, oculta como «$ ••••» los importes sensibles que marca
  la aplicación, en todas las pantallas; queda como lo dejó la persona en ese dispositivo, también al
  volver a entrar; no está para quien no puede ver ninguno; no es un permiso; oculta solo la pantalla: lo que se manda o se imprime sale completo (R1.13 a R1.16).
- **Marco:** las partes del menú y sus pestañas las pone la aplicación, con Más siempre al final
  (Procesos · Mejoras y errores · Usuarios · Configuración · Administración · Extensiones · Manual);
  las pestañas son la vista, no la forma (pueden ser pestañas, cajones u objetos, cada una con su
  número); en el celular, cinco partes como mucho, una pestaña fija de la aplicación que nunca va a
  «Más», y las pestañas que no entran van a un «Más» al final de la tira; lo que falta dice
  «Pronto»; siempre abre en la primera opción y no recuerda nada; un número al lado de una opción dice
  cuánto hay para mirar (el de Más, solo lo que pide hacer algo: las anomalías y, para quien puede instalar, los pedidos de extensiones; Mejoras y errores lleva el suyo sin
  sumarse); una sola acción principal por pantalla, la que más se destaca (en una lista con una acción
  por renglón, solo la del primero); el menú de la persona tiene «Avisar» y «Salir» (R1).
- **Una sola aplicación** que se adapta a cualquier pantalla (R1.5).
- **El foco y «Otras cosas»:** al abrir una pantalla en la computadora, el cursor está en su caja
  principal; lo que se usa menos va en «Otras cosas» del renglón, de la ficha o de la pantalla, que se
  abre tocándolo (el de una ficha puede ser su dorso, que se da vuelta) y se cierra tocando afuera; un
  filtro que se toca de una vez, o una acción principal de «Otras cosas» que el capítulo nombra, puede
  estar además a la vista. Sin «Atajos de teclado» (13), todo se hace con el mouse o el
  dedo, y el teclado hace solo lo del navegador: Tab, Enter y Espacio sobre un botón, Enter en la
  búsqueda (así anda el lector de códigos de mostrador) y Esc en lo que cierra el navegador (R2).
- **Celular:** el cursor nunca arranca en una caja de texto (R2.12).
- **Textos:** cortos en la computadora y en el celular; lo que explica va en una ayuda «?» o en un
  desplegable, al lado de lo que explica, igual en los dos; lo que una regla obliga a mostrar
  (aviso, error, estado, bloqueo) se ve siempre, corto; una lista vacía muestra su título y la
  acción, con la explicación en «?»; los números que filtran muestran solo los que tienen algo, salvo
  un selector, que muestra todas sus opciones, también las que están en 0; la excepción es la
  entrada, que vende la aplicación (R3, 01 · R7.1).
- **Conexión:** una luz con tres estados y el detalle de lo pendiente (en la computadora, en el menú
  solo la luz, y su tarjeta al tocarla, mientras hay algo pendiente o con el vínculo caído después de
  usarlo, salvo «Desconectar» tocado ahí; cerrada a mano, no vuelve hasta que cambie el estado; en el
  celular, solo cuando no está todo en línea), en rojo si algo lleva demasiado sin mandarse; sin
  conexión, lo que no anda se pone gris (se lee, no se toca) y solo deja salir y avisar; sin
  consultas propias (R4).
- **Versión nueva:** recién abierta se actualiza sola; en uso avisa y se puede cerrar; en segundo
  plano y sin nada a medio hacer, se actualiza sola; si el servidor ya no la entiende, se bloquea con
  «Actualizar» (R5).
- **Manual:** desde la entrada y desde Más → Manual; selector de dispositivo, buscador, capítulos
  plegables en el orden que elige la aplicación, «pronto» para lo que falta, también en producción;
  cada paso con su captura, lo señalado en un color propio del manual; necesita internet (R6).
- **Esperas:** nada antes de 300 ms, marca de espera después, qué se está haciendo pasado 1 s;
  búsquedas con 150 ms de espera y cancelando la anterior (R7).
- **Formatos:** todo número calculado dice cómo se calcula; punto de miles y coma decimal, los
  importes con «$»; cuántos decimales y las unidades, los pone la aplicación; la hora del servidor en
  la zona del negocio, igual para todos; las fechas, en las listas «hoy», «ayer» y dd/mm (dd/mm/aa si
  no es del año actual), y en fichas, planillas e impresos dd/mm/aaaa; cada persona elige solo el
  formato de la hora (R8).
- **Si algo falla:** «Algo salió mal» con un botón para avisarlo, con la captura tapada (lo privado
  que marca la aplicación) y los últimos pasos; el aviso va a Mejoras y errores (09) y, sin mandar,
  no se borra al salir (R9).
- **Ambiente de pruebas:** cinta de obra amarilla y negra fija y cartel (R10).
- **Modo claro y oscuro, y las paletas:** un botón de sol y luna siempre a la vista (menú lateral en
  la computadora, cabecera en el celular, un rincón en la entrada); arranca como el dispositivo y, una
  vez tocado, el dispositivo recuerda la elección (no la persona, no se espeja); el cambio es un
  fundido, en el acto sin animaciones; cada color tiene su versión oscura con el mismo significado;
  con «Atajos de teclado», Alt O lo cambia en la computadora; «Volver a como viene» de Configuración lo devuelve a como está el
  dispositivo; cada paleta (04 · R11) tiene su claro y su oscuro, y modo y paleta se eligen por
  separado; los colores con significado de la aplicación y las señales se reconocen en todas las
  paletas, y el texto pasa 4,5:1 en todas; lo impreso sale siempre en claro y con colores neutros
  (R11).

## Lo que falta decidir

- Nada.
