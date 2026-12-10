# Plan de Zócalo

Lo previsto, por etapa y por módulo. Lo que falta se hace en las etapas de trabajo de la
[constitución](constitution.md) («Las etapas del proyecto»). Este archivo es la fuente de verdad de las
tareas: los issues de GitHub no se usan.

Zócalo nació separando lo genérico de la primera aplicación hecha con él (ADR-022). Las
reglas de cada capítulo ya estaban aprobadas allá y valen acá; el código, el kit visual, las maquetas
y los diseños técnicos de los módulos siguen en la primera aplicación hasta que se muden (etapa 2c, abajo).
Mientras tanto, «Hecho» quiere decir hecho y probado por Carlos en la primera aplicación.

**Zócalo está en pausa.** La primera aplicación se construye entera por su cuenta, con estas reglas
como referencia congelada, y los módulos pasan a Zócalo de a uno cuando otra aplicación los necesite.
El pase a una colección de librerías (ADR-023) quedó a medio hacer en la rama `pausa-librerias`.

## Etapas de trabajo

| Etapa | Qué abarca | Estado |
|---|---|---|
| 1. Análisis | Las reglas y las pantallas de los catorce capítulos | Aprobado |
| 2. Diseño gráfico | La maqueta de todas las pantallas, con el [lenguaje visual](../design/visual-language.md). La tienda de extensiones (07) y conectar una IA (11), hechas en la maqueta 1.5. Pendientes: atajos de teclado (13) y lo que cambia en las versiones simplificadas de 02, 04 y 06 | La maqueta final está en la primera aplicación; se muda con T002 |
| 2c. Separar Zócalo | Lo genérico pasa de la primera aplicación a Zócalo: la documentación, el kit visual y las maquetas genéricas, los diseños técnicos y el código | En pausa: la documentación, hecha (T001); lo demás, cuando otra aplicación necesite un módulo |
| 3. Diseño técnico | El diseño de Zócalo como plataforma: cómo se engancha la aplicación en cada punto con nombre, la aplicación de prueba mínima y las entregas | Pendiente |
| 4. Construcción | Las entregas, en el orden que fije Carlos. La primera es mudar el código (T004) sin cambiar lo que hace | Pendiente |
| 5. Manual | El manual de lo que trae Zócalo, que cada aplicación toma | Pendiente |

## Módulos

El mismo nombre se usa en el capítulo (`docs/chapters/NN-<module>/`), en el diseño técnico
(`docs/technical/modules/<module>.md`) y en el código (`src/server/modules/<module>/`,
`src/app/modules/<module>/`).

| # | Módulo | Qué cubre | Depende de | Estado |
|---|---|---|---|---|
| 00 | `app` | Las reglas generales: el marco, el menú, el foco y «Otras cosas», la conexión, la versión nueva, el manual, las esperas, los formatos, los colores | — | Reglas aprobadas; cada regla se construye con el primer módulo que la necesita |
| 01 | `sign-in` | Entrar (Google, la huella del celular, la computadora con el celular) y salir | 00 | Hecho |
| 02 | `users` | **a.** Personas y sesiones. **b.** Roles y permisos | a: 01; b: 02a | a y b hechas |
| 03 | `device-link` | **a.** Vínculo y espejo entre el celular y la computadora. **b.** El lector de códigos y las fotos para la computadora | a: 01, 02b; b: 03a | a y b hechas |
| 04 | `device-settings` | **a.** Las preferencias del dispositivo. **b.** Lo tuyo: mis celulares, mis sesiones, el nombre del dispositivo | a: 01, 08a; b: 04a, 02b | a y b hechas |
| 05 | `audit-log` | Quién hizo qué: guardarlo y consultarlo | 01 | Hecho |
| 06 | `administration` | **a.** Los ajustes para todos. **b.** Las anomalías | a: 02b, 05; b: 06a | a y b hechas |
| 07 | `extension-store` | La tienda de extensiones: verlas, instalarlas, desinstalarlas y pedirlas | 02b, 06a | Reglas y maqueta 1.5 aprobadas |
| 08 | `offline` | **a.** Entrar sin conexión con la huella. **b.** Trabajar sin conexión en lo que declare la aplicación | a: 01; b: lo que declare la aplicación | a: hecha; b: reglas aprobadas |
| 09 | `tickets` | Avisar de un error o pedir una mejora | 01 | Reglas aprobadas |
| 10 | `ai` | La clave, los interruptores, el tope del gasto y el chat con la IA, para los usos que ponga la aplicación | 06a, 07 | Reglas aprobadas |
| 11 | `mcp` | Conectar una IA de afuera por MCP, que usa las funciones de la aplicación como la persona que la conectó | 07, 02b, 05 | Reglas y maqueta 1.5 aprobadas |
| 12 | `processes` | Los procesos del negocio, dibujados | 02b | Reglas aprobadas |
| 13 | `keyboard-shortcuts` | La navegación con las flechas, las letras con Alt, las teclas de cada pantalla y cambiarlas, en la computadora | 00, 07 | Reglas aprobadas; falta su maqueta 1.5 |

## El núcleo y las extensiones

**El núcleo** es lo que tiene toda instalación y no se desinstala. **Las extensiones** son lo demás,
más las versiones completas de lo que el núcleo trae simplificado: se instalan y se desinstalan desde
la tienda (07). Cada aplicación suma las suyas (07 · R7.2, «Las extensiones de la aplicación»).

| # | Módulo | Núcleo | Extensión |
|---|---|---|---|
| 00 | `app` | Entero | — |
| 01 | `sign-in` | Entero, salvo entrar sin conexión | — |
| 02 | `users` | Simplificado: personas, con los roles fijos | Usuarios completo |
| 03 | `device-link` | El vínculo, el lector de códigos y las fotos para la computadora | Espejo |
| 04 | `device-settings` | Simplificado: instalar y lo mío | Configuración completa |
| 05 | `audit-log` | Entero | — |
| 06 | `administration` | Simplificado: lo mínimo e indispensable y las anomalías abiertas | Administración completa, a la que cada aplicación le suma sus ajustes (ADR-022) |
| 07 | `extension-store` | Entero | — |
| 08 | `offline` | — | Sin conexión |
| 09 | `tickets` | — | Mejoras y errores |
| 10 | `ai` | — | IA |
| 11 | `mcp` | — | Conectar una IA |
| 12 | `processes` | — | Procesos |
| 13 | `keyboard-shortcuts` | — (sin ella, todo con el mouse y el teclado del navegador) | Atajos de teclado |

## Etapa 2c: separar Zócalo

- [x] T001 [agente] La documentación genérica: los capítulos 00 a 12, reescritos sin palabras de un
  rubro y con sus puntos «Lo que pone la aplicación»; qué necesita internet; la constitución, el
  glosario, la arquitectura, los ADR (001 a 022) y el lenguaje visual. La primera aplicación quedó con lo suyo y
  nombra las reglas de Zócalo.
- [ ] T007 [agente] El diseño técnico de la separación, con sus revisiones de diseño y de seguridad,
  que aprueba Carlos: qué va en Zócalo y qué queda en cada aplicación, el kit visual con Zócalo
  (ADR-022), la aplicación de ejemplo, cómo se fija la versión, que al servidor vaya solo el núcleo y
  qué controles corren. T002 y T004
  dependen de esta.
- [ ] T002 [agente] Mudar el kit visual y las maquetas genéricas desde `docs/design/` de la primera aplicación (el
  kit de la versión 1.5, sus muestrarios, sus notas de diseño y las maquetas de las pantallas de los
  capítulos de Zócalo), con el logo y los colores de ejemplo en un lugar marcado. El kit viaja con
  Zócalo (ADR-022). Depende de T007.
- [ ] T003 [agente] El diseño técnico de los módulos genéricos: se rehace sin palabras de un rubro, con
  el de cada módulo (etapa 3), tomando el de la primera aplicación (`docs/technical/modules/`, con sus
  revisiones, los pedidos que la aplicación hace sola, `mobile-data.md`, y la revisión de la separación
  de la vista). No se muda tal cual.
- [ ] T004 [agente] Mudar el código (etapa 3, primera entrega): la plataforma del servidor y de la
  aplicación, las piezas de la vista, los módulos de los capítulos 00 a 13, las capas enchufables
  (`packages/`) y los controles de `pnpm check`, con una aplicación de prueba mínima que llena cada
  punto con nombre. La primera aplicación pasa a usar Zócalo como submódulo sin cambiar lo que hace. Depende de T005
  y T007.
- [x] T005 [carlos] Decidir dónde se publica el paquete de Zócalo y cómo se prueba un cambio en Zócalo
  y en una aplicación a la vez: Zócalo adentro de cada aplicación como submódulo de git, fijado en una
  etiqueta de versión, sin publicar un paquete (ADR-022). Antes se había elegido el registro de
  paquetes de GitHub; se cambió porque pide una clave para instalar aunque sea público.
- [x] T006 [carlos] Decidir si «Administración completa» es una extensión de Zócalo (sí, y cada
  aplicación le suma sus ajustes: ADR-022) y quién firma las extensiones de Zócalo (cada aplicación,
  en su catálogo: ADR-021).
