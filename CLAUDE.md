# Zócalo

La base de las aplicaciones de gestión de Carlos: lo que no depende del rubro. **La documentación
manda; el código es secundario.**

**En pausa:** sus reglas valen como están y no se cambian hasta retomarlo (el [plan](docs/project/roadmap.md)).

## Por dónde empezar

1. [docs/project/constitution.md](docs/project/constitution.md): lo que no se negocia, cómo se
   escribe el código, las etapas y cómo lo toma una aplicación. **Leela antes de tocar nada.**
2. [docs/project/roadmap.md](docs/project/roadmap.md): en qué etapa está Zócalo, qué módulo sigue y
   las tareas.
3. [docs/project/glossary.md](docs/project/glossary.md): cómo se dice cada palabra en el código. Una
   palabra que no está, se agrega antes de usarla.
4. [docs/chapters/](docs/chapters/README.md): el `summary.md` del capítulo que vas a tocar; el
   `rules.md`, solo en la parte que vas a cambiar. El índice tiene la lista de «Lo que pone la
   aplicación».
5. [docs/technical/architecture.md](docs/technical/architecture.md) y los ADR.

## Reglas que no se olvidan

- **Zócalo no conoce a la aplicación:** ningún capítulo, diseño ni archivo nombra un rubro ni una
  aplicación hecha con él. Lo que cambia de una aplicación a otra va en un punto con nombre («Lo que
  pone la aplicación»), que se agrega al índice de capítulos antes de usarlo.
- **Idiomas:** el código en inglés (variables, funciones, tipos, archivos, carpetas, tablas,
  columnas, rutas y parámetros de la API), también los nombres de archivos y carpetas de la
  documentación. El contenido de la documentación, los comentarios, los commits y los textos que
  ve la persona, en castellano.
- **La documentación vive en `docs/`, fuera de `src/`.** En `src/` solo documentación que ayude a
  entender el código.
- **En cascada, por etapas:** primero el análisis, después la maqueta, después el diseño técnico, y
  recién entonces el código, por entregas (constitución, «Las etapas del proyecto»). No se programa
  sin las reglas, la maqueta final y el diseño técnico aprobados por Carlos.
- **Toda regla que define Carlos se cuestiona:** cada vez, se le ofrecen las alternativas mejores
  que se encuentren y las desventajas de aplicarla tal cual; decide él.
- **La documentación describe el presente:** sin fechas, sin numerar decisiones y sin historia.
  Lo que decide Carlos se escribe donde corresponde (capítulo, constitución o ADR) como estado
  actual. La historia está en los commits, y cada commit explica el porqué.
- **El analista de negocio pregunta todo:** casos, bordes, errores y permisos, todas juntas y en
  tandas hasta que no quede nada sin respuesta.
- **El orden de autoridad:** reglas, maquetas, diseño técnico, pruebas y código. Las pruebas se
  escriben antes que el código y no se cambian para que el código pase.
- **Un cambio de regla de Zócalo toca a cada aplicación que lo usa:** se decide acá, y cada aplicación
  lo toma al pasar a la versión que lo trae (constitución, «Cómo lo toma una aplicación»).
- **Antes de subir:** si solo cambian archivos `.md`, que los enlaces relativos lleven a un archivo
  que existe y que no entre ningún secreto; con el código, `pnpm check` (constitución, «Antes de
  subir»). Todo directo a `main`, sin ramas ni pull requests. En una sesión en la nube que arranca en
  una rama `claude/…`, se sube igual a `main` (`git push origin HEAD:main`).
- **Internet:** los sitios externos se consultan directamente, sin pedir permiso.

## Qué no decide el agente

El alcance, las fechas y las prioridades. Un requerimiento nuevo, o uno que cambia, se le pregunta a
Carlos. Si Carlos no contestó una pregunta, o la respuesta no quedó clara, se le vuelve a preguntar:
nada queda supuesto.
