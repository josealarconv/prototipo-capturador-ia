<!-- v1.0 — 2026-08-17 -->

# Protocolo de Fases y Traspaso de Contexto

Este documento define cómo se cierra una fase y cómo se abre un chat nuevo sin perder contexto.

Lo aplican las tres partes: Jose, el chat de Claude (arquitecto) y Claude Code (desarrollador).

---

## Principio fundamental

**El repositorio es la única fuente de verdad.**

Ningún acuerdo, decisión o estado vive únicamente en una ventana de chat. Si algo se decidió y no está en el repo, **no se decidió**.

Las ventanas de chat son desechables. El repo persiste.

---

## Los tres documentos vivos

| Documento | Qué contiene | Frecuencia de cambio |
|---|---|---|
| `docs/ESPECIFICACION.md` | **Qué** se construye. Modelo de datos, límites técnicos, comportamiento esperado. | Rara. Solo si cambia el diseño. |
| `docs/ESTADO.md` | **Dónde vamos.** Fase actual, qué está hecho, qué falta, qué está roto. | Cada fase. |
| `docs/DECISIONES.md` | **Por qué.** Registro de decisiones tomadas y su razón. | Cuando se decide algo. **Solo se añade, nunca se borra.** |

`ESTADO.md` debe caber en una pantalla. Si crece más, algo se está documentando en el lugar equivocado.

---

## Plantilla de `ESTADO.md`

```markdown
# Estado del prototipo

**Actualizado:** [fecha]
**Rama principal:** `main` en [commit corto]
**Fase actual:** [número y nombre]

## Completado
- Fase 1 — Adaptadores y datos semilla
- Fase 2 — Esquemas de tabla

## En curso
Fase 3 — Listado de transacciones.
PR #4 abierto, pendiente de prueba en preview.

## Siguiente
Fase 4 — Capturador solo texto con llamada real a Gemini.

## Decisiones abiertas
Ninguna. / [O la lista de lo que espera decisión de Jose.]

## Problemas conocidos
Ninguno. / [O lo que está roto y no bloquea.]

## Notas para quien retome
[Lo que no es obvio leyendo el código.]
```

---

## Ritual de cierre de fase

**1. Claude Code termina la fase**
Actualiza `ESTADO.md`, añade a `DECISIONES.md` lo que se haya decidido durante la implementación, y abre el PR.

**2. Jose prueba**
En la URL de preview de Vercel. Aprueba o pide ajustes.

**3. Merge a `main`**

**4. Jose pasa el testigo al chat**
Copia el contenido de `ESTADO.md` actualizado y lo pega en el chat de Claude.

**5. Revisión del arquitecto**
El chat revisa si la fase abrió decisiones nuevas, si algo contradice la especificación, y prepara la instrucción para la siguiente fase.

**6. Se cierra el chat y se abre uno nuevo en el mismo proyecto**

---

## Cómo abrir un chat nuevo

El primer mensaje del chat nuevo es siempre el mismo patrón:

> Retomamos el prototipo. Este es el estado actual:
>
> *[pegar contenido de `ESTADO.md`]*
>
> Vamos con la fase [N].

Eso es todo. La especificación y las decisiones ya están en el conocimiento del proyecto; solo hace falta el estado, que es lo que cambia.

---

## Sobre el conocimiento del proyecto

Los archivos subidos al Proyecto de Claude **no se sincronizan solos con el repo.** Son copias estáticas.

- `ESPECIFICACION.md` — subir una vez. Volver a subir solo si cambia el diseño.
- `DECISIONES.md` — volver a subir cada 3 o 4 fases, cuando haya acumulado material.
- `ESTADO.md` — **no subirlo.** Cambia demasiado. Se pega en el primer mensaje de cada chat.

---

## Propiedad de documentos y desincronización

**El problema:** los archivos subidos al Proyecto de Claude son copias estáticas. Si Claude Code edita un documento en el repositorio, el arquitecto queda opinando sobre una versión vieja sin darse cuenta.

**La solución tiene dos partes.**

### 1. Propiedad

| Documento | Dueño | ¿Está en el Proyecto de Claude? |
|---|---|---|
| `ESPECIFICACION.md` | Jose + arquitecto | Sí |
| `PROTOCOLO_FASES.md` | Jose + arquitecto | Sí |
| `CLAUDE.md` | Jose + arquitecto | Sí |
| `ESTADO.md` | Claude Code | **No.** Se pega en cada chat. |
| `DECISIONES.md` | Claude Code | Sí, resubido periódicamente |

Claude Code **no edita los tres primeros.** Si detecta que algo debe cambiar, lo escribe como propuesta en el PR y Jose lo decide en el chat.

### 2. Sello de versión

Cada documento gobernado lleva en su primera línea:

```
<!-- v1.0 — 2026-08-17 -->
```

Y `ESTADO.md` declara en su cabecera las versiones vigentes:

```markdown
**Documentos vigentes:** ESPECIFICACION v1.2 · PROTOCOLO v1.0 · CLAUDE v1.1
```

Como Jose pega `ESTADO.md` al abrir cada chat, el arquitecto compara esas versiones contra las de su Contexto y **declara el desfase de entrada** si no coinciden. Jose resube el archivo y se continúa.

### Ritual de actualización

Cuando el arquitecto y Jose deciden cambiar un documento gobernado:

1. El arquitecto entrega la versión nueva completa, con versión incrementada
2. Jose la guarda en el repositorio **y** la resube al Contexto del Proyecto — **los dos sitios, en el mismo momento**
3. Se le indica a Claude Code que el documento cambió

**Nunca actualizar solo uno de los dos sitios.** Es la única regla que evita todo este problema.

---

## Cuándo abrir un chat nuevo

- **Al cerrar cada fase**, por defecto.
- **A mitad de fase**, si la conversación se alargó mucho o cambió de tema por completo.
- **Nunca** sin pasar el testigo. Un chat nuevo sin `ESTADO.md` empieza ciego.

---

## Regla de desfase

Si `ESTADO.md` declara un commit distinto al que está realmente en `main`, quien lo reciba **declara el desfase de entrada** en vez de asumir que el documento está al día.

Esto aplica al chat, a Claude Code y a Jose por igual.
