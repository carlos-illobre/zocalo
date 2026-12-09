# 06 · Administración: resumen

Lo que un Administrador fija para todos y cumplen todos los dispositivos, en Más → Administración, en
dos etapas: a. ajustes para todos; b. anomalías. Reglas completas en [rules.md](rules.md).

**Estado:** etapa a y etapa b, aprobadas y programadas en el código de la primera aplicación.

**Lo que pone la aplicación:** sus ajustes para todos, en sus grupos («Los ajustes para todos»), lo
que solo cambia el Superadministrador («Los permisos del Superadministrador»), sus pantallas de
Administración («El menú»), sus tipos de anomalía («Los tipos de anomalía») y lo que resuelve cada
uno («Lo que resuelve una anomalía»).

**Entrega:** Núcleo, en su versión simplificada; «Administración completa» es una extensión; la
pantalla IA llega con la extensión «IA» (R23).

## Cada regla en una línea

- **La pantalla:** en el celular y en la computadora; la ve cualquiera con sesión, y la cambia solo
  quien tiene «Cambiar los ajustes», que tiene el rol Administrador, salvo la clave de la IA y lo que
  la aplicación marca como del Superadministrador; agrupada por tema, primero los grupos de la
  aplicación y después el negocio, el acceso, sin conexión, y mejoras y errores y procesos; cada
  capítulo suma acá sus ajustes para todos; a la vista, cada ajuste con su rango corto, y la línea
  que explica qué cambia, en su ayuda «?»; sin conexión, gris; en la computadora, Alt + G lleva a los
  grupos, cada grupo con su letra sola, sin Alt, ↑ ↓ para sus ajustes y ← → para sus opciones; en el
  celular, una página por grupo; las pantallas de Administración tienen un acceso directo de una a
  otra (R1).
- **Guardar:** al cambiarlo, con «Deshacer» 5 segundos y sin confirmación (salvo los que su capítulo
  dice); un número fuera de su rango no se guarda y se dice el rango; si dos cambian lo mismo a la
  vez, el segundo ve el valor nuevo y decide de nuevo; los dispositivos lo reciben con su próximo
  pedido, sin aviso en vivo; cada cambio, con el valor anterior y el nuevo, a Quién hizo qué (R2).
- **La zona horaria:** se fija al instalar; acá solo se ve, con la hora actual del negocio (R5).
- **Los tiempos de la sesión:** sin uso, 15, 30, 60 (de arranque) o 120 minutos; tope, 4, 8 (de
  arranque), 12 o 24 horas; valen en el momento para todas las sesiones y para todos los roles (R6).
- **Los días del vínculo:** de 1 a 365, 30 de arranque; valen en el momento para todos los vínculos
  (R7).
- **Las anomalías:** lo que el sistema encontró y alguien tiene que mirar, en Más → Administración →
  Anomalías, con el permiso «Revisar las anomalías»; abiertas, revisadas (con una nota opcional, en
  una hoja corta con «Listo», Alt + M en la computadora) o cerradas solas; cuántas hay abiertas se ve
  en el menú, en Más y en Administración (no es una opción de Más); cada capítulo suma las suyas, y la
  aplicación, las suyas; «Hecho sin conexión» no se marca revisada: cada cosa se acepta o se
  rechaza, nunca por quien la hizo, y no se deshace; una «hora no confirmada» posible es solo una
  marca, y la imposible sí es anomalía, «Hora imposible»; una anomalía puede ofrecer lo que la
  resuelve (R9).
- **La entrada:** las horas para entrar sin conexión (24 de arranque), los intentos por minuto con
  Google y con la huella (10 y 20) y los fallidos por hora (20) (R11).
- **Sin conexión:** las horas para trabajar son las de entrar; copia vieja a los 3 días; luz roja a
  las 4 horas sin mandar (R21).
- **Mejoras y errores, y procesos:** 3 fotos por aviso, 90 días para borrar capturas, 50 procesos y
  60 pasos por dibujo (R22).
- **Afuera:** cambiar la zona horaria desde la aplicación, un tiempo por rol y «Volver a los valores
  de arranque»; la IA, en su capítulo (10).

## El núcleo y la extensión

- **El núcleo y «Administración completa»:** en el núcleo, la zona horaria, los ajustes que la
  aplicación pone en el núcleo y las anomalías abiertas (detalle, «Marcar revisada» y lo que la
  resuelve); los demás números valen con su valor de arranque. La extensión suma todos los demás
  ajustes, el historial y los filtros de las anomalías. La pantalla IA llega con «IA»; los ajustes de
  «Conectar una IA» (11), con su extensión. Al desinstalar la extensión, lo cambiado sigue valiendo.
  «Hora de actualizar», a las 3 de arranque (R23).

## Lo que falta decidir

- **«Administración completa» no está en la lista de extensiones de Zócalo** de su ADR (ADR-022), que
  sí nombra «Configuración completa» y «Usuarios completo». Acá se la trata como extensión de Zócalo,
  a la que cada aplicación le suma sus ajustes. Falta que Carlos lo confirme.
