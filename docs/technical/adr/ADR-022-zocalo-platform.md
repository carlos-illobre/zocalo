# ADR-022: Zócalo, una plataforma para varias aplicaciones

**Estado:** aceptado

## Contexto

Buena parte de una aplicación de gestión para un negocio chico no tiene nada del rubro: entrar, las
personas y sus permisos, quién hizo qué, el vínculo del celular con la computadora, la configuración
del dispositivo, los ajustes para todos, trabajar sin conexión, avisar errores, los procesos, la tienda
de extensiones, la IA, conectar una IA y el marco de la aplicación. Zócalo nace de separar eso de la
primera aplicación que lo tenía adentro, para usarlo en las que vengan y para que sus extensiones se
instalen en cualquiera de ellas.

## Opciones

| Opción | A favor | En contra |
|---|---|---|
| Prepararlo dentro de la primera aplicación, en su capa, y separarlo cuando llegue otra | No se paga hoy algo que quizá no llegue | Lo genérico vive mezclado con el rubro en el repositorio y en la documentación |
| **Una plataforma aparte desde ahora, Zócalo, en su repositorio** | Lo genérico nace sin palabras de ningún rubro; la segunda aplicación no lee reglas ajenas | Se diseña para aplicaciones que no existen; dos números de versión; un repositorio más; la primera aplicación se demora mientras se separa |
| Todo en cada aplicación, y copiar cuando haga falta | Lo más rápido hoy | Cada arreglo se hace dos veces |

## Decisión

- **Zócalo** (`carlos-illobre/zocalo`, público) es la plataforma: el centro del código, el marco de la
  aplicación, los capítulos genéricos (sus reglas y sus pantallas), el lenguaje visual y sus piezas, la
  tienda y el catálogo de extensiones, y las extensiones genéricas. No conoce a ninguna aplicación: cada
  una se engancha en sus puntos con nombre (ADR-020; la lista, en los
  [capítulos](../../chapters/README.md), «Lo que pone la aplicación») y pone su logo, sus colores, su
  menú, sus permisos y lo suyo en cada extensión genérica.
- **Cada aplicación se arma sobre Zócalo** y documenta solo lo suyo, nombrando la regla de Zócalo
  cuando la necesita («Zócalo 02 · R7.4»). Usa Zócalo **con número de versión**: elige
  cuándo pasa a una versión nueva.
- **Lo de Zócalo:**
  - **En el núcleo:** el marco (00), entrar (01), Usuarios simplificado (02), el vínculo del celular,
    con el lector de códigos y las fotos (03), la configuración del dispositivo simplificada (04), Quién
    hizo qué (05), la administración simplificada (06) y la tienda (07).
  - **Extensiones:** Usuarios completo, Configuración completa, Administración completa (a la que
    cada aplicación le suma sus ajustes), Espejo, Sin conexión (08), Mejoras y errores (09), IA (10), Conectar una IA (11), Procesos (12) y Atajos de teclado (13).
- **Cada aplicación tiene a Zócalo adentro, fijado en una versión** (un submódulo de git sobre una
  etiqueta `v0.x.y` de `main`), y lo usa como código fuente por el espacio de trabajo: no se publica
  ningún paquete en un registro. Pasar de versión es mover el submódulo a otra etiqueta; para probar un
  cambio en Zócalo y en la aplicación a la vez, se cambia en el submódulo y se prueba ahí mismo. Así no
  hay nada publicado que se pueda falsificar, ni claves para instalar, ni diferencia entre lo que se
  prueba y lo que se despliega. Lo que se pierde: que otros lo instalen como un paquete común; si hace
  falta, se suma npm sin cambiar el resto.
- **En el servidor de cada instalación va solo el núcleo** (el de Zócalo y el de la aplicación): cada
  extensión vive en su carpeta, se arma aparte como paquete firmado para el catálogo y llega al
  servidor recién cuando se instala (ADR-021). Un control falla si la imagen del servidor trae código de
  una extensión.
- **El kit visual viaja con Zócalo,** con la misma versión que el código: la paleta, la letra, los
  íconos, las piezas y los marcos de la maqueta, y las maquetas de las pantallas de Zócalo. Cada
  aplicación arma sus maquetas sobre el kit de la versión de Zócalo que usa, y su visor publicado lo
  toma de la carpeta de Zócalo, en la versión fijada, como el código. Así el
  kit no se copia, una aplicación ve un cambio del kit recién al pasar de versión, y la maqueta y la
  aplicación pueden compartir la paleta y las piezas en vez de mantenerlas a mano por separado. Para ver
  las maquetas en la propia máquina hay que bajar las dependencias.
- **Las versiones:** las extensiones de Zócalo van en tren con Zócalo, y las de cada aplicación, con
  esa aplicación. Cada versión de una aplicación dice con qué versión de Zócalo anda, y el catálogo
  instala el juego que corresponde (ADR-021).

## Consecuencias

- Hay un repositorio por aplicación más el de Zócalo, cada uno con su documentación, su plan y sus
  pruebas. Una regla genérica se cambia en Zócalo; un cambio de Zócalo llega a una aplicación cuando
  esa aplicación pasa a esa versión.
- Lo ya programado de lo genérico vive todavía en la primera aplicación y se muda a Zócalo sin cambiar
  sus reglas (plan, etapa 3), con un diseño técnico de la separación aprobado antes: qué va en el
  Zócalo y qué en la aplicación, el kit, la aplicación de ejemplo, cómo se fija la versión y qué controles
  corren en cada repositorio.
- Los diseños técnicos de los módulos genéricos no se mudan tal cual: se rehacen sin palabras de un
  rubro en Zócalo, con el diseño técnico de cada módulo (etapa 3).
- Las extensiones genéricas se prueban en Zócalo con una aplicación mínima de ejemplo, además de en
  cada aplicación.

## Lo que falta decidir

Nada.
