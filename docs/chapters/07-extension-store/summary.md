# 07 · Tienda de extensiones: resumen

Donde se ven las extensiones de la aplicación y se bajan e instalan, o se desinstalan, en este
negocio, para todo el negocio o solo para quien la instala. Reglas
completas en [rules.md](rules.md); las pantallas, en [screens.md](screens.md).

**Estado:** reglas aprobadas; falta su maqueta 1.5 (etapa 2).

**Lo que pone la aplicación:** sus extensiones («Las extensiones de la aplicación») y lo que cada
una considera en curso para no desinstalarse («Lo que está en curso»).

**Entrega:** núcleo: sin la tienda no se suma ninguna extensión.

## Cada regla en una línea

- **Núcleo y extensiones:** el núcleo lo tiene toda instalación y no se desinstala; las extensiones
  son todo lo demás y las versiones completas de lo simplificado; cada capítulo dice lo suyo en
  «El núcleo y las extensiones» (R1.1).
- **Dónde y quién:** Más → Extensiones, para todos; las «Para vos» las instala cualquiera, solo para
  sí; las «Para todo el negocio», con «Instalar extensiones» (Administrador y Superadministrador),
  y quien no lo tiene se la pide al administrador; celular y computadora; necesita conexión; cada
  ambiente tiene las suyas (R1, R11, R12).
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
- **Sin cada extensión:** el núcleo anda solo; lo que no está instalado no aparece, sin hueco ni
  «Pronto» (R6).
- **Las extensiones:** las nueve de Zócalo más las de la aplicación, todas propias, en su catálogo y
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

- **Quién opera el catálogo de extensiones y firma las de Zócalo.** Hoy dice «quien publica la
  aplicación» (R7.1): cada aplicación tiene su catálogo, con las de Zócalo adentro. La otra opción es
  un catálogo central de Zócalo para sus extensiones genéricas. Falta que Carlos lo decida.
