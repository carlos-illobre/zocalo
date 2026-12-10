# 07 · Extensiones: resumen

La librería de las extensiones: la tienda donde se ven las extensiones de la aplicación y se bajan e
instalan, o se desinstalan, en este negocio, para todo el negocio o solo para quien la instala; el
catálogo; los paquetes firmados; y el molde que cumple una pieza para poder ir como extensión. Reglas
completas en [rules.md](rules.md); las pantallas, en [screens.md](screens.md).

**Estado:** reglas y maqueta 1.5 aprobadas.

**Lo que pone la aplicación:** sus extensiones («Las extensiones de la aplicación»), lo que cada
una considera en curso para no desinstalarse («Lo que está en curso») y cómo llama a su negocio en
los textos («Cómo se llama el negocio»).

**Fija o como extensión:** la tienda va fija en la aplicación que toma esta librería; si no la toma,
todo lo que toma va fijo y no hay tienda (R1.1). Depende de Personas (02) y Administración (06).

## Cada regla en una línea

- **Fija o como extensión:** cada aplicación decide, por cada pieza que toma (una librería o una parte
  suya), si va fija o como extensión: si quien la usa tiene que poder elegir, extensión; si es
  infraestructura o seguridad, fija. Una fija está siempre, para todos, y no aparece en la tienda. Una
  pieza que puede ir como extensión cumple el molde: qué necesita, qué suma, para quién es, qué pasa
  sin ella y con sus datos al desinstalarla. «Sin» una pieza vale igual si la aplicación no la tomó o
  si no está instalada; cada capítulo dice lo suyo en «Fija o como extensión» (R1.1, R13).
- **Dónde y quién:** Más → Extensiones, para todos; las «Para vos» las instala cualquiera, solo para
  sí; las «Para todo el negocio», con «Instalar extensiones» (Administrador y Superadministrador),
  y quien no lo tiene se la pide al administrador; celular y computadora; necesita conexión; cada
  ambiente tiene las suyas; los textos nombran al negocio como lo llama la aplicación (R1, R11, R12).
- **Qué se ve:** de cada extensión, ícono, nombre, descripción corta y larga, qué agrega, qué
  necesita, precio («Gratis»), si está instalada y capturas (R2).
- **Instalar:** se baja del catálogo de extensiones de la aplicación, firmada, con «Descargando…» e «Instalando…», todo
  o nada; si trae algo del servidor que no estaba, avisa que se reinicia unos segundos; sin otra
  confirmación; si necesita otras, «Instalar las N», todas o ninguna; sus permisos
  van al Administrador y al Superadministrador; se ve en todos los dispositivos con su próximo pedido
  (R3).
- **Desinstalar:** con confirmación; en la ficha, la acción principal, pero con un color suave de advertencia; no si otra la necesita ni con algo en curso; quien la tenía
  abierta ve «Ya no está instalada» y a los 5 s vuelve al menú; los datos se guardan y vuelven al
  reinstalar; borrarlos lo hace solo el Superadministrador, aparte y con confirmación; Quién hizo qué
  no se borra (R4). Dos a la vez: vale la primera (R5).
- **Sin cada extensión:** lo fijo de la aplicación anda solo; lo que no está instalado no aparece, sin hueco ni
  «Pronto» (R6).
- **Las extensiones:** las piezas de Zócalo que la aplicación toma como extensión (de las diez que
  pueden ir así) más las suyas, todas propias, en su catálogo y
  en tren con cada versión; una nueva, con «Nueva» 30 días arriba de la lista y un punto en Más →
  Extensiones hasta abrir la tienda; ninguna se instala sola, nunca; el servidor tiene solo lo instalado, que se pone al día con la versión y vuelve
  atrás junto con ella; al desinstalarla de todos, su código se borra; terceros y las que arme una
  IA, más adelante (R4.7, R7).
- **Para vos o para todos:** «Configuración completa» y «Espejo» son «Para vos»; las demás, «Para
  todo el negocio» (R11). **Pedírsela al administrador:** con un para qué; el administrador ve los
  pedidos juntos y contesta «Instalar» o «Ahora no» (R12).
- **Precio:** cada una tiene uno, hoy $ 0, «Gratis»; el día que se cobre, compra el
  Superadministrador (R8).
- **Quién hizo qué y seguridad:** se anota instalar, desinstalar y borrar datos; lo no instalado no
  responde para nadie; solo paquetes firmados por quien publica la aplicación, no se sube código; una IA conectada no instala (R9, R10).

## Lo que falta decidir

- Qué pasa cuando una aplicación pasa una pieza de extensión a fija, o de fija a extensión, en una
  versión nueva: si queda instalada en las instalaciones que no la tenían, y qué pasa con sus datos y
  sus permisos.
