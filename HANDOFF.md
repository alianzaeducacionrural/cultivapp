# HANDOFF · app

> Si eres un chat nuevo: lee este archivo completo y luego los demás .md del proyecto antes de seguir.

<!-- handoff:auto:start -->
## Estado (automático, 2026-11-28T21:34:01.998Z)

- Carpeta del proyecto: c:\Users\alejo\Downloads\Plataforma Claudia\app
- Contexto de la sesión: 24% (241058 de 1000000 tokens)
- Costo de la sesión: $8.12
- Git (solo esta carpeta): 0 archivos sin commit · 0 commits por subir · 0 commits de otras carpetas
- Servidores locales: ninguno

## Plan por fases

### Fase 1 · Construcción de la app real (100%)
Cómo: App instalable sin framework, con datos en el celular y sincronización con Supabase.
- [x] Base: estilos, iconos, manifest y service worker
- [x] Datos y sincronización (local, login, cola de envío, Supabase)
- [x] Pantallas del estudiante
- [x] Pantallas del docente (panel, alumnos, editor de guías, dudas)
- [x] SQL de Supabase e instrucciones para la compañera

### Fase 2 · Pruebas y entrega (25%)
Cómo: Probado en navegador en modo demostración y sin internet; falta probar con la nube real y en un celular.
- [x] Probar flujos de estudiante, docente y modo sin internet (navegador)
- [ ] Probar con Supabase real y en celular
- [ ] Cargar las guías Escuela Nueva reales
- [ ] Guion corto para la sustentación


## Ideas para el programa

- **Leer las guías en voz alta con la voz del celular** (propuesta): Ayuda a quien lee poco; el diseño ya tiene el botón Escuchar y funciona sin internet.
- **Modo de letra grande** (propuesta): Algunas personas mayores o con poca vista lo necesitan.
- **Entrar con foto de perfil en vez de escribir el usuario** (propuesta): Si escribir es difícil para algún estudiante, podría tocar su foto y poner solo una clave corta.
- **Dividir cada guía larga en unidades cortas dentro de la app** (propuesta): Las guías originales tienen entre 29 y 65 páginas; en el celular y sin internet se leen mejor por partes.
- **Quitar también 'Escuchar la guía' de la propuesta** (propuesta): Ya no está en el diseño ni en el prototipo; la propuesta aún lo menciona en las secciones 4 y 6.
- **Subir las guías en PDF** (propuesta): Hoy las guías se escriben en pasos cortos; si el docente prefiere subir el PDF, se agrega con Supabase Storage.
- **Foto en la actividad** (propuesta): Estaba en el diseño; quedaría para una segunda versión.

## Tareas del usuario

- [ ] Conseguir las guías reales de cultivos y pasármelas
- [ ] Que tu compañera cree cuentas gratuitas en Supabase y Vercel (te dejo los pasos)
- [ ] Confirmar la fecha exacta de la sustentación
- [ ] Decidir si la app lleva el nombre o el escudo de la I.E. Rioarriba
- [ ] Revisar el diseño y decirme qué cambiar (colores, nombre, pantallas)
- [ ] Que tu compañera elija el estilo A, B o C y me diga cambios
- [ ] Adaptar las guías al modelo Escuela Nueva y pasarlas (idealmente en unidades cortas)
- [ ] Crear cuentas gratuitas de Supabase y Vercel (te dejo los pasos)
- [ ] Crear cuentas gratis de Supabase y Vercel (pasos en app/INSTRUCCIONES.md)
- [ ] Pasar las guías adaptadas a Escuela Nueva, en pasos cortos, para cargarlas
- [ ] Probar la app en un celular real, también en modo avión

## Agentes

_Ninguno._

## Enlaces

- https://claude.ai/artifact/7y17CyXEgXWeNA5nhDGKN9 — prototipo de diseño interactivo de CultivApp (privado). Más enlaces en "Resumen y decisiones". Aún no hay URL de despliegue.
<!-- handoff:auto:end -->

## Resumen y decisiones

**Qué es:** CultivApp, app para la sustentación de la tesis de una compañera de trabajo ("Estrategia Pedagógica Mediada por Tecnologías Digitales 4.0 para Fortalecer el Aprendizaje Autónomo y el Emprendimiento Rural"). Estudiantes de zonas rurales y docentes. La compañera la presenta; la sustentación es en menos de una semana (fecha exacta sin confirmar). Los documentos de origen están en la carpeta de arriba (`RESUMEN E IDEA APLICACION.docx`, `Guías/`, `Propuesta-CultivApp.pdf`, `CultivApp-diseno-verde.pdf`); este `app/` es la aplicación.

**Decisiones y por qué**
- **PWA instalable, sin tienda, sin framework** (HTML/CSS/JS plano): se comparte por enlace, funciona sin internet y la compañera puede hospedarla gratis en sus cuentas. Sin librerías para no depender de nada al estar offline.
- **Tecnología 4.0 = Apps + Cloud Computing** (Supabase + Vercel). Sin IA ni Big Data en esta versión.
- **Offline primero:** todo se lee y escribe en `localStorage`; los cambios van a una cola (`outbox`) y se suben a Supabase cuando hay señal. El service worker (`sw.js`) guarda los archivos de la app y las fuentes.
- **Modo demostración:** si `config.js` no tiene URL ni clave de Supabase, la app corre solo en el celular con datos de ejemplo (docente `profe`/`profe123`, estudiantes `maria.rios`, `juan.gomez`, `ana.londono`/`finca2026`). Es lo que sirve para sustentar sin depender de internet.
- **Login con usuario y contraseña para todos:** en Supabase se guarda como `usuario@cultivapp.app` (dominio configurable en `config.js`; nunca se envían correos). El docente crea las cuentas de los estudiantes desde la app (usuario y clave `fincaNNNN` generados). El primer docente se crea a mano (ver `INSTRUCCIONES.md`).
- **Cuentas en la nube de la compañera**, no del usuario; el usuario le da los pasos (`INSTRUCCIONES.md`).
- **Diseño aprobado:** estilo "Pop" con verde de campo (verde #138A5E, lima #C8F169, rosa #E0366B; títulos Bricolage Grotesque, texto Atkinson Hyperlegible), botones grandes, icono más texto, una acción principal por pantalla, pensado para baja escolaridad. Todo el CSS está en `styles.css` y reproduce el diseño.
- **Cultivos reales:** plátano, cacao y limón Tahití (son las guías que tiene la compañera). Se quitaron café, aguacate y huerta.
- **Guías = modelo Escuela Nueva**, adaptadas por los docentes. En la app una guía son pasos cortos + tareas + preguntas de autoevaluación (no PDF). Las guías originales de la carpeta `Guías/` (29 a 65 páginas, de un proyecto del Cauca) son solo para consultar.
- **Sin nombre ni escudo de la I.E.** por ahora; la propuesta y el PDF de diseño quedaron generales.
- **Quitado el botón "Escuchar la guía"** del diseño y de la app (el usuario lo pidió). La propuesta (`Propuesta-CultivApp.pdf`, secciones 4 y 6) todavía lo menciona.
- Documentos entregados: propuesta de 2 páginas (sin secciones "Siguientes pasos" ni "Alcance") y PDF de diseño de 1 página limpio, para compartir.

**Qué se construyó (carpeta `app/`)**
- `index.html`, `styles.css`, `config.js`, `store.js` (datos, sesión, cola, sincronización por REST directo a Supabase, sin librería), `app.js` (pantallas y rutas con `#/...`), `sw.js`, `manifest.webmanifest`, `icons/`, `fonts/`, `supabase/schema.sql` (tablas y permisos), `INSTRUCCIONES.md`.
- Estudiante: entrar, inicio con guías, guía por pasos, actividad con tareas, autoevaluación con nota, tareas, mi nota, preguntar al profe.
- Docente: panel con avance, alumnos (crear cuenta), guías (editor completo: cultivo, pasos, tareas, preguntas), dudas (responder).

**Qué se probó y qué no**
- Probado en un navegador (tamaño celular) en modo demostración: los flujos de estudiante y docente, crear estudiante y que entre, crear guía, responder duda, y recargar sin red con el service worker.
- **NO probado:** la parte con Supabase real (login, sincronización, crear estudiantes en la nube), la instalación en un celular real y el modo avión en un celular.

## Cómo continuar

1. **Probar con Supabase real** (lo más importante): seguir `INSTRUCCIONES.md` con un proyecto de prueba, llenar `config.js` y recorrer: docente entra, crea estudiante, estudiante entra, marca tareas sin red y al volver la señal el chip dice "Todo al día", docente ve el avance y responde una duda.
2. **Cargar las guías Escuela Nueva reales** cuando los docentes las pasen, en pasos cortos, desde "Guías" en la app (o editando los datos de ejemplo). Las 3 guías de la demostración son inventadas y generales.
3. **Probar en un celular** (Android y, si se puede, iPhone): instalar, usar en modo avión, volver a conectar.
4. **Escribir el guion corto de la sustentación**, incluyendo una demostración en modo avión y la respuesta a la pregunta del jurado: la tesis menciona App Inventor/Wysiwyg como método de construcción, pero CultivApp es una PWA.
5. Decidir con la compañera si la propuesta se actualiza (quitar "Escuchar la guía" de las secciones 4 y 6; decir que las guías van en pasos cortos y no en PDF).
6. Fecha de la sustentación: confirmar.

**Trampas que ya aparecieron**
- Supabase con correos de dominios inventados: el dominio `cultivapp.app` puede ser rechazado por algunos proyectos; si pasa, cambiar `EMAIL_DOMAIN` en `config.js` (y crear de nuevo el docente con ese dominio).
- Crear estudiantes desde la app necesita **"Confirm email" apagado** y **"Allow new users to sign up" prendido** en Supabase, o falla.
- El docente no se crea desde la app: se crea a mano en Supabase (Auth) y se inserta su perfil con SQL.
- Las respuestas del docente a una duda se guardan con `PATCH`, no con upsert, porque la política de seguridad de Postgres rechaza un upsert del docente sobre filas de otro usuario.
- Un cambio en el estado local de la app queda en el navegador (`localStorage`, clave `cultivapp.v1`): para volver a los datos de demostración hay que borrar los datos del sitio.
- Cuando se cambian los archivos de la app, el service worker sirve primero la copia vieja: hay que abrir dos veces con internet (o subir la versión de `CACHE` en `sw.js`).
- Si el docente cierra sesión con cambios sin enviar, esos cambios quedan en la cola y se envían cuando ese mismo usuario vuelva a entrar.
- Para generar PDFs con Edge desde la terminal hay que usar PowerShell (`Start-Process`), no Bash (las rutas con espacios fallan). Los fuentes HTML de los PDFs estaban en una carpeta temporal y pueden haberse perdido.
- `.claude/agents/lector.md` quedó con `name: Explore`, que choca con el agente integrado; conviene devolverlo a `lector`.

**Enlaces usados**
- Prototipo de diseño interactivo (11 pantallas, privado del usuario): https://claude.ai/artifact/7y17CyXEgXWeNA5nhDGKN9 . Ya no es lo que se usa: la app real está en `app/`. Conserva las pantallas de la versión previa (sin el botón "Escuchar").
- Repositorio en GitHub (privado, cuenta `alianzaeducacionrural`, rama `main`): https://github.com/alianzaeducacionrural/cultivapp . Tiene la carpeta `app/` completa, el manual en `manual/Manual-CultivApp.pdf` y el esquema de Supabase.
- Pendiente: no hay URL de despliegue todavía (Vercel y Supabase no se han creado). Vercel puede conectarse a ese repositorio.
