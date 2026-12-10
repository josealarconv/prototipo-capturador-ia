<!-- v1.0 — 2026-08-17 -->

# CLAUDE.md — Prototipo Capturador IA

## Qué es este repositorio

**Un prototipo de laboratorio, no una aplicación de producción.**

Su único propósito es validar un patrón de captura de datos asistida por IA, para luego ser **extraído y trasplantado** a otros proyectos existentes que ya usan GitHub + Vercel + Firebase.

Si una decisión facilita la prueba pero dificulta el trasplante, **se elige la que facilita el trasplante.**

La especificación completa está en `docs/ESPECIFICACION.md`. **Léela antes de escribir código.** Este archivo solo resume las reglas de trabajo.

---

## Stack

- React
- Vercel (plan gratuito) — incluye API routes
- Persistencia en el prototipo: **memoria local**, no base de datos
- IA: **Gemini, llamadas reales**, nunca simuladas
- Destino futuro: Firestore (algunos proyectos con Storage, otros sin él)

---

## Entorno de trabajo

El desarrollo ocurre en **una carpeta local en la computadora de Jose**. Desde ahí:

```
Carpeta local  →  GitHub  →  Vercel
   (código)      (control)   (despliegue)
```

- Claude Code trabaja **directamente sobre la carpeta local**.
- Los cambios se suben a GitHub en una rama, nunca directo a `main`.
- Vercel está conectado al repositorio y despliega automáticamente.
- **Cada PR genera su propia URL de preview.** Ahí es donde Jose prueba, incluso desde el teléfono, antes de aprobar.
- El merge a `main` actualiza el despliegue de producción.

Consecuencia práctica: **nada se prueba en local por parte de Jose.** Se prueba en el preview. El trabajo no está terminado hasta que existe un PR con preview funcionando.

`.env.local` vive solo en la carpeta local y está en `.gitignore`. La key de producción se configura en el dashboard de Vercel.

---

## Reglas arquitectónicas — no negociables

### 1. Aislamiento en capas

```
/lib
  /adaptadores
    persistencia.js    <- CRUD: memoria | Firestore | otro
    archivos.js        <- almacenar: Base64 | Storage | R2
    ia.js              <- modelo: Gemini | Claude | otro
  /esquemas
    transacciones.js
    terceros.js
    capturas.js
  /procesamiento
    imagen.js
    voz.js
```

- **Ningún componente de UI importa Firebase, Gemini ni ninguna librería externa directamente.** Todo pasa por `/lib/adaptadores`.
- Cada adaptador expone la misma interfaz sin importar su implementación interna.
- Cambiar de memoria local a Firestore debe requerir tocar **un solo archivo**.

### 2. Esquemas como configuración

Los campos de cada tabla se declaran como objetos de configuración. **No se codifican a mano dentro de los formularios.**

### 3. El prompt se genera desde el esquema

El prompt de extracción **nunca se escribe fijo**. Se construye a partir de la definición del esquema. Esto es lo que permite trasplantar el prototipo a proyectos con campos distintos.

### 4. La API key jamás va en el navegador

Toda llamada a Gemini pasa por una API route de Vercel que lee `process.env.GEMINI_API_KEY`. Ni siquiera en desarrollo local se expone en el cliente.

### 5. Atomicidad

Si una captura implica varios registros interdependientes, **o se crean todos o no se crea ninguno**. Nunca registros parciales. En memoria local, replicar el comportamiento todo-o-nada de un batch write de Firestore.

---

## Propiedad de documentos

Los documentos del repositorio tienen dueño. **No todos son editables por Claude Code.**

| Documento | Dueño | Puede editarlo Claude Code |
|---|---|---|
| `docs/ESPECIFICACION.md` | Jose + arquitecto (chat) | **No.** Proponer el cambio en el PR y esperar decisión. |
| `docs/PROTOCOLO_FASES.md` | Jose + arquitecto (chat) | **No.** Igual. |
| `CLAUDE.md` | Jose + arquitecto (chat) | **No.** Igual. |
| `docs/ESTADO.md` | Claude Code | **Sí.** Es su responsabilidad mantenerlo. |
| `docs/DECISIONES.md` | Claude Code | **Sí**, pero solo añadiendo. Nunca borrar ni reescribir entradas previas. |

Razón: los tres primeros están copiados en el conocimiento del Proyecto de Claude, que **no se sincroniza automáticamente con el repositorio**. Si Claude Code los edita por su cuenta, el arquitecto queda trabajando con una versión obsoleta sin saberlo.

Si un cambio en esos documentos es necesario, **escribirlo como propuesta en la descripción del PR**, no aplicarlo.

## Sello de versión

Todo documento gobernado lleva esta cabecera:

```
<!-- v1.0 — 2026-08-17 -->
```

Al modificar un documento propio (`ESTADO.md`, `DECISIONES.md`), incrementar su versión.

`ESTADO.md` debe declarar en su cabecera **las versiones vigentes de los tres documentos gobernados**. Eso permite al arquitecto detectar desfase sin leer el repositorio.

---

## Flujo de trabajo

- **Una fase por PR.** El orden está en la sección 13 de la especificación.
- Crear rama, abrir PR, no hacer merge directo a `main`.
- Cada PR debe quedar probable en el preview de Vercel.
- No adelantar fases posteriores sin que se pidan.
- Antes de empezar una fase, si algo de la especificación es ambiguo, **preguntar en vez de asumir**.

### Al cerrar cada fase — obligatorio

Antes de dar una fase por terminada, seguir `docs/PROTOCOLO_FASES.md`:

1. Actualizar `docs/ESTADO.md` — fase actual, completado, siguiente, decisiones abiertas, problemas conocidos
2. Añadir a `docs/DECISIONES.md` lo que se haya decidido durante la implementación (**solo se añade, nunca se borra**)
3. Incluir ambos en el mismo PR de la fase

Sin esto, Jose no puede pasar el testigo a un chat nuevo y se pierde el contexto.

---

## Preferencias de trabajo

- Explicaciones en **lenguaje llano**, sin jerga innecesaria. El director del proyecto no escribe código directamente.
- Al terminar una fase, explicar **qué se puede probar y cómo**, en pasos concretos.
- Comentarios en el código en español.
- Preferir soluciones simples y legibles sobre soluciones ingeniosas.
- Si una librería externa es necesaria, decir por qué y qué pesa.

---

## Recordatorios técnicos

- **Base64 infla el archivo ~33%.** El límite real de archivo es ~700 KB, no 1 MB.
- Firestore limita **1 MB por documento**, no por registro. Por eso los adjuntos van en subcolección, uno por página.
- Las imágenes se comprimen a **< 200 KB** antes de convertir.
- La Web Speech API no funciona en Firefox. Necesita fallback.
- La detección de duplicados de transacciones **no usa IA** — es una consulta por monto + tercero + ventana de 24 h.
- `capturas_ia` caduca a los **90 días**.

---

## Advertencia de alcance

Este prototipo usa Base64 porque valida el escenario de Firebase sin Storage.

**No replicar este patrón en proyectos con datos personales sensibles.** Base64 embebido complica el control de acceso granular, la auditoría y la eliminación selectiva. Para expedientes legales o documentos de identidad: storage real con URLs firmadas.
