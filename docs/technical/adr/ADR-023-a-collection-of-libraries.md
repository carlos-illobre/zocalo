# ADR-023: Zócalo, una colección de librerías

**Estado:** aceptado. Cambia lo que ADR-022 llama «plataforma», «núcleo» y «puntos con nombre»; lo
demás de ADR-022 sigue valiendo.

## Contexto

Zócalo resuelve dos problemas distintos:

1. **Reutilizar código entre aplicaciones:** entrar con Google o con la huella, las sesiones, roles y
   permisos, Quién hizo qué, el vínculo y el espejo, el tiempo real, la base, el kit visual. Que nada se
   programe dos veces.
2. **Personalizar cada aplicación según quien la usa:** que un empleado la tenga simple para no
   marearse y un administrador la tenga completa para controlar más.

Pensado como una plataforma donde todo se engancha en puntos con nombre, una aplicación tenía que
adoptar el marco entero para reutilizar una sola pieza: una aplicación de una sola persona, como la
segunda que se está armando, tendría que montar Personas, el vínculo y la tienda para entrar con
Google.

## Opciones

| Opción | A favor | En contra |
|---|---|---|
| Una plataforma con un núcleo fijo y puntos con nombre | La aplicación escribe poco para arrancar | Para reutilizar una pieza hay que adoptar todo; el núcleo le sobra a una aplicación chica |
| Una plataforma donde todo, también entrar, es una extensión | La más flexible | Nadie puede instalar la primera extensión sin haber entrado; si se desinstala la única forma de entrar, nadie vuelve a entrar; las extensiones dependen unas de otras con versiones |
| **Una colección de librerías independientes, y una de ellas son las extensiones** | Cada aplicación toma solo lo que usa; reutilizar no obliga a personalizar ni al revés | Cada aplicación escribe un poco más para armar las piezas, y cada librería necesita una forma de uso estable |

## Decisión

- **Zócalo es una colección de librerías independientes,** en un solo repositorio y con una sola
  versión. Cada librería resuelve una cosa, puede traer sus pantallas y tiene su capítulo con sus
  reglas. Ninguna conoce a una aplicación.
- **Cada aplicación toma solo las librerías que usa.** Lo que no usa no se compila ni llega a su
  servidor; en el taller (el repositorio, la máquina de quien programa, la nube) está Zócalo entero
  como submódulo, que es solo texto y no corre (ADR-022).
- **Las extensiones son una librería más:** la tienda, instalar y desinstalar, el catálogo y los
  paquetes firmados (ADR-021). La toma la aplicación que quiera personalizarse así.
- **Cada aplicación decide, por cada pieza, si va fija o como extensión.** La misma librería puede ir
  fija en una aplicación y como extensión en otra; el código es uno solo. La regla para decidirlo: si
  quien usa la aplicación tiene que poder elegir, va como extensión; si es infraestructura o seguridad
  (entrar, las sesiones, la base, el servidor, Quién hizo qué, roles y permisos), va fija. Qué va de
  cada forma lo dice cada aplicación en su plan, no Zócalo.
- **Una librería que puede ir como extensión cumple el molde de una extensión** (capítulo 07): dice qué
  necesita, qué pantallas suma, qué pasa sin ella y qué pasa con sus datos al desinstalarla.
- **A Zócalo va lo que vale la pena reutilizar:** lo que ya usa más de una aplicación y lo genérico
  que ya está hecho (entrar, sesiones, roles y permisos, Quién hizo qué, el vínculo y el espejo, sin
  conexión, el tiempo real, la base, el servidor, las imágenes y la cámara, las extensiones, el kit
  visual, los controles y la base del despliegue). Lo que solo usa una aplicación y es de su rubro se
  queda en ella hasta que otra lo necesite.

## Consecuencias

- Los capítulos de Zócalo describen cada librería: qué hace, sus reglas, sus pantallas y cómo se usa
  fija o como extensión. Dejan de hablar de un núcleo y de puntos con nombre de una aplicación
  genérica.
- Cada aplicación arma sus pantallas y su menú y llama a las librerías; la marca, los permisos y lo
  del rubro los pone ella al usarlas.
- El diseño de la separación de la primera aplicación se hace sobre este corte.
