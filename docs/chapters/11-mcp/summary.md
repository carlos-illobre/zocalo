# 11 · Conectar una IA: resumen

La librería «Conectar una IA»: una IA de afuera, la de la persona, se conecta a la aplicación por MCP (el protocolo estándar para que
una IA use las funciones de otro sistema) y hace lo que la persona le pide. Reglas completas en
[rules.md](rules.md); las pantallas, en [screens.md](screens.md).

**Estado:** reglas y maqueta 1.5 aprobadas.

**Lo que pone la aplicación:** sus funciones para una IA conectada, qué datos no salen nunca y qué
textos son de afuera («Las funciones para una IA conectada»).

**Fija o como extensión:** «Conectar una IA», entera, va fija o como extensión («Para todo el
negocio»), como decida la aplicación; necesita Personas (02), Configuración (04), Quién hizo qué (05)
y Administración (06). Se construye después de las que necesita, primero solo para leer.

## Cada regla en una línea

- **Qué es:** cualquier asistente que hable MCP, probado con Claude; la IA y su costo son de la
  persona, no usa la clave ni el tope de Administración, y lo que lee sale hacia esa IA (R1).
- **Permiso:** «Conectar una IA»; la IA actúa con los permisos de la persona en ese momento, y se
  puede limitar a «Solo leer» (R2).
- **Conectar:** por HTTPS al servidor del negocio, autorizando con Google en ese momento en una
  página de la aplicación con tres avisos, cada uno en un renglón corto con su «?»; dura los días que fija Administración; la persona la ve y la
  corta en Configuración → Lo tuyo; quien tiene «Cambiar los ajustes» ve y corta las de todos; se
  corta también con la baja y al desinstalar (R3).
- **Leer:** las funciones que pone la aplicación y las anomalías abiertas; nunca los datos
  privados de afuera, las claves, las sesiones ni las huellas (R4).
- **Interruptor:** en Administración → IA conectadas, prendido de arranque; apagado, ninguna IA anda,
  sin cortar las conexiones (R5).
- **Cambiar algo, después:** las funciones que pone la aplicación; nunca administrar personas,
  cambiar ajustes ni instalar extensiones; siempre con la confirmación de la misma persona en la
  aplicación (huella en el celular), con un número en el marco que lleva a «Lo que pide la IA», y
  vence a los 10 minutos de arranque (R6).
- **Límites:** 30 pedidos por minuto y 100 renglones por respuesta de arranque; la conexión dura
  30 días; todo en Administración (R7, R3.4).
- **Quién hizo qué:** todo, también lo que solo lee, «vía IA» y con el nombre de la IA (R8).
- **Lo de afuera:** los textos de afuera son datos marcados y recortados; nada sale de la aplicación;
  nada cambia sin confirmar (R9).
- **Sin conexión y seguridad:** la IA va al servidor, no al negocio; la IA nunca recibe la sesión; el
  servidor controla todo en cada pedido (R10, R11).

## Lo que falta decidir

Nada.
