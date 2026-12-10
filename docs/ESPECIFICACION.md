<!-- v1.0 — 2026-08-17 -->

# PROTOTIPO — Capturador IA Universal

> **Naturaleza de este proyecto**
>
> Esto **no es una aplicación de producción**. Es un **prototipo de laboratorio** cuyo único objetivo es validar un patrón de captura de datos asistida por IA, para luego ser **trasplantado y adaptado** a proyectos existentes.
>
> Todo lo que se construya aquí debe escribirse pensando en que será extraído de este repositorio y montado en otro. Si una decisión de diseño facilita la prueba pero dificulta el trasplante, se prefiere la que facilita el trasplante.

---

## 1. Objetivo del prototipo

Validar un componente único —el **Capturador IA**— que permite al usuario registrar información en distintas tablas usando cuatro vías de entrada intercambiables:

1. **Texto libre** (escrito o dictado con el teclado del sistema)
2. **Voz** (transcrita a texto en el navegador, nunca se guarda audio)
3. **Fotografía** (cámara del dispositivo)
4. **Archivo** (imagen de galería, screenshot, o PDF)

La IA interpreta el input, extrae datos estructurados y crea uno o varios registros en estado pendiente de confirmación.

### Qué se busca validar

- Que la conversión a Base64 sea viable dentro del límite de 1 MB por documento de Firestore.
- Que la compresión y validación de imágenes en el navegador produzca archivos legibles para la IA.
- Que un mismo capturador pueda enrutar a tablas de naturaleza distinta.
- Que el flujo de confirmación diferida sea cómodo y confiable.
- **Qué tan bien lee Gemini un ticket real, arrugado, mal fotografiado.** Este es el punto de mayor incertidumbre.

### Qué NO se busca validar aquí

Latencia real de Firestore, reglas de seguridad, cuotas, autenticación, multiusuario. Todo eso se prueba en el proyecto destino.

---

## 2. Portabilidad — requisito de primer orden

El prototipo debe poder trasplantarse a proyectos con distintas configuraciones:

| Escenario del proyecto destino | Adaptación requerida |
|---|---|
| Firebase **sin** Storage (plan Spark) | Ruta por defecto: Base64 embebido |
| Firebase **con** Storage (plan Blaze) | Sustituir la capa de persistencia de archivos por subida a Storage + guardar URL |
| Otro proveedor de storage (R2, Supabase, S3) | Misma sustitución, distinta implementación |
| Tablas con otros campos | Redefinir el esquema y el prompt, sin tocar la UI |

### Cómo se logra

**Toda la lógica vive detrás de tres capas aisladas.** Ninguna otra parte del código puede saltárselas.

```
/lib
  /adaptadores
    persistencia.js      <- CRUD: memoria local | Firestore | otro
    archivos.js          <- almacenar archivo: Base64 | Storage | R2
    ia.js                <- llamada al modelo: Gemini | Claude | otro
  /esquemas
    transacciones.js     <- definición de campos + reglas de validación
    terceros.js
    capturas.js
  /procesamiento
    imagen.js            <- compresión, mejora, métricas de calidad
    voz.js               <- Web Speech API
```

**Reglas duras:**

- Ningún componente de UI importa Firebase, Gemini ni nada externo directamente. Todo pasa por `/lib/adaptadores`.
- Los esquemas de tabla se declaran como objetos de configuración, no se codifican a mano en formularios.
- El prompt de extracción se genera a partir del esquema, no se escribe fijo.
- Cada adaptador expone la misma interfaz sin importar su implementación interna.

Con esto, trasplantar el prototipo consiste en: copiar `/lib` y los componentes, reemplazar el contenido de dos o tres archivos de adaptador, y ajustar los esquemas.

---

## 3. Configuración técnica del prototipo

| Elemento | Decisión |
|---|---|
| Persistencia de datos | **Memoria local** (objeto en estado de React). Al refrescar, vuelve a los datos semilla. |
| Persistencia de archivos | **Base64 en memoria**, replicando exactamente el flujo de Firestore |
| Modelo de IA | **Gemini, llamada real desde el primer día** |
| Ubicación de la API key | **API route de Vercel**, nunca en el navegador |
| Despliegue | Vercel, plan gratuito |
| Framework | React |

### Manejo de la API key

Archivo `api/extraer.js` (o `app/api/extraer/route.js` según la versión de Next):

- Recibe del cliente: tipo de entrada, contenido, esquema destino, contexto de pantalla
- Lee `process.env.GEMINI_API_KEY`
- Llama a Gemini y devuelve el JSON extraído
- La key se carga en Vercel → Settings → Environment Variables
- En local: `.env.local`, incluido en `.gitignore`

---

## 4. Modelo de datos

### 4.1 `transacciones`

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string | |
| `tipo` | enum | `ingreso` \| `gasto` \| `transferencia` |
| `fecha` | date | |
| `monto` | number | |
| `concepto` | string | |
| `categoria` | string | |
| `cuenta` | string | En transferencia: cuenta origen |
| `cuenta_destino` | string | Solo en transferencia |
| `tercero_id` | ref | Nulo en transferencia |
| `nota` | string | Texto libre |
| `adjuntos` | subcolección | Ver 4.4 |
| `estado` | enum | `borrador` \| `confirmado` \| `requiere_atencion` |
| `alerta` | object \| null | `{ tipo, mensaje, registro_relacionado_id }` |
| `origen` | enum | `manual` \| `ia` |
| `captura_id` | ref | Nulo si fue manual |
| `procedencia_datos` | object | Por campo: `dictado` \| `escrito` \| `foto` \| `pdf`. Señal de confiabilidad. |

### 4.2 `terceros`

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string | |
| `nombre` | string | |
| `rol` | array | `cliente` y/o `proveedor` — una entidad puede ser ambos |
| `identificacion` | string | |
| `telefono` | string | |
| `email` | string | |
| `notas` | string | |
| `estado` | enum | Igual que transacciones |
| `origen`, `captura_id` | | Igual que transacciones |

### 4.3 `capturas_ia`

Bitácora de todo intento de captura asistida, exitoso o fallido.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string | |
| `fecha` | timestamp | |
| `tipo_entrada` | enum | `texto` \| `voz` \| `foto` \| `pdf` |
| `input_crudo` | string | Texto, o referencia al adjunto. **No duplicar el Base64 aquí.** |
| `respuesta_modelo` | string | JSON crudo devuelto por la IA |
| `modelo_usado` | string | |
| `contexto_sugerido` | string | Pantalla donde estaba el usuario |
| `destino_final` | string | Tabla donde realmente se escribió |
| `contexto_anulado` | boolean | Si difiere del sugerido |
| `estado_intento` | enum | `exitoso` \| `parcial` \| `fallido` |
| `motivo_fallo` | string | Explicación accionable, no genérica |
| `registros_creados` | array | `[{ tabla, id, estado }]` — **una captura puede producir varios registros** |
| `consolidada_en` | ref \| null | Si dos capturas terminaron en un mismo registro |
| `caduca_en` | date | **90 días.** Sin esto, la bitácora crece sin control. |

### 4.4 Subcolección `adjuntos`

Un documento por página o archivo. Firestore limita **1 MB por documento**, no por registro — así cada página tiene su propio presupuesto.

| Campo | Tipo |
|---|---|
| `orden` | number |
| `tipo` | `imagen` \| `pdf` |
| `contenido_base64` | string |
| `peso_bytes` | number |
| `etiqueta` | string — ej. "frente", "reverso", "página 2 de 3" |

---

## 5. Cadena de procesamiento en el navegador

Todo ocurre **antes** de tocar la base de datos.

### 5.1 Texto

- Límite: **5.000 caracteres**. Muy por debajo del riesgo (1 MB ≈ 500.000 caracteres).
- Contador visible al acercarse al límite.

### 5.2 Voz

- **Web Speech API** (`webkitSpeechRecognition`) — transcripción en vivo, gratis, sin audio guardado.
- El textarea queda **siempre editable** como red de seguridad: permite corregir errores del transcriptor antes de enviar.
- Soporte: Chrome y Safari sí, Firefox no. **Verificar en iPhone real**, especialmente dentro de una PWA.
- Fallback: si la API no está disponible, ocultar el botón. El micrófono del teclado del sistema ya funciona en cualquier textarea sin código.

### 5.3 Imagen

Orden estricto:

```
capturar → mejorar → validar calidad → comprimir → convertir Base64 → enviar a IA
```

**Mejorar** (canvas HTML):
- Ajuste de contraste y brillo
- Escala de grises
- Binarización para tickets y documentos — mejora legibilidad y reduce peso drásticamente

**Validar calidad** (canvas, sin costo de IA):
- Brillo promedio → detecta fotos oscuras o quemadas
- Varianza del Laplaciano → detecta desenfoque
- Resolución mínima
- Resultado: semáforo al usuario, con opción de repetir antes de gastar una llamada al modelo

**Comprimir**:
- Objetivo: **< 200 KB** por imagen
- Librería sugerida: `browser-image-compression`
- **Base64 infla ~33%.** El límite real de archivo es ~700 KB, no 1 MB.

### 5.4 PDF

- **No se puede comprimir en el navegador como una imagen.** Depende de su contenido.
- PDF de texto puro, 3 páginas: 100–200 KB → entra bien
- PDF escaneado como imágenes: 5–10 MB → no entra
- **Validar el peso antes de convertir.** Si supera ~700 KB, rechazar con mensaje claro y sugerir alternativa.

### 5.5 Screenshot — tratar como carril propio

Una captura de pantalla (app del banco, Zelle, confirmación de compra) ya viene nítida, plana y con texto digital. **No aplicar corrección de perspectiva ni binarización agresiva.** Comprime mejor y la IA la lee con más facilidad que una foto de cámara.

### 5.6 Documentos multipágina

- Botón **"agregar otra página"**, no un solo campo de archivo
- Miniaturas numeradas, reordenables, eliminables
- Límite razonable: **4 páginas**
- **Validar cada página al capturarla, no al final** — el usuario todavía tiene el papel en la mano
- **Enviar todas las páginas en una sola llamada a Gemini**, indicando que pertenecen al mismo documento. Así el modelo entiende que el total está en la página 2 y no lo confunde con un subtotal.

### 5.7 Ranuras etiquetadas (reutilizable)

Patrón portable: un catálogo de tipos de documento define cuántas capturas se esperan y cómo se llaman.

```js
{ tipo: "licencia",  ranuras: ["frente", "reverso"] }
{ tipo: "recibo",    ranuras: ["única"] }
{ tipo: "factura",   ranuras: "variable", max: 4 }
```

El cargador muestra ranuras nombradas, el usuario sabe qué falta, y el sistema puede validar si el conjunto está completo. **Independiente de dónde se guarde el archivo** — se trasplanta tal cual.

---

## 6. El Capturador IA (componente)

### 6.1 Diseño

Inspirado en las interfaces de chat de IA, por familiaridad del usuario:

- Caja de texto minimalista
- Botón **`+`** → menú: cámara, galería, PDF
- Botón **micrófono** afuera, acceso directo
- En móvil: **cámara con acceso directo**, sin pasar por el menú (caso más frecuente: parado en la caja)
- Móvil: barra fija abajo. Escritorio: anclada al ancho del contenido o panel lateral.
- **No es un modal.** Siempre visible, sin fricción de apertura. Ahí está su valor.
- Recordar la última vía usada y ofrecerla primero. Quien dicta, dicta siempre.

### 6.2 Enrutamiento contextual — modelo de dos capas

1. El capturador envía la pantalla actual como **sugerencia** de destino
2. La IA **puede anularla** si el contenido claramente indica otra tabla
3. Si la anula, **debe decirlo en el mensaje de resultado**: *"Detecté un proveedor, no una transacción — lo registré en terceros."* Sin esto, el usuario espera algo que no aparece en su pantalla.
4. Ambos valores quedan en `capturas_ia` para auditar aciertos

### 6.3 Comportamiento optimista

Al enviar, la tarjeta aparece **de inmediato** en la lista con spinner, y se rellena al terminar. **No esperar la respuesta antes de mostrar algo** — se siente lento y se pierde la sensación de captura instantánea.

---

## 7. Estados y mensajes de resultado

### Estados de registro

| Estado | Significado |
|---|---|
| `borrador` | La IA lo procesó, falta revisión del usuario |
| `confirmado` | Validado por el usuario |
| `requiere_atencion` | Falta un dato crítico (ej. el monto) |

### Mensajes al usuario

| Caso | Mensaje | Detalle |
|---|---|---|
| **Éxito completo** | "Gasto registrado: $50, Seven Eleven, gasolina." | **Con el dato concreto**, nunca genérico. Verificable de un vistazo. |
| **Éxito parcial** | "Registrado, pero no pude leer el monto. Toca para completarlo." | Estado `requiere_atencion` |
| **Fallo recuperable** | "No pude leer la imagen, está muy borrosa. ¿Tomas otra foto o lo escribes?" | **Sugerir vía alternativa** |
| **Fallo técnico** | "No se pudo conectar. Tu captura está guardada, reintenta." | **No perder el input.** Nada peor que dictar 30 segundos y que se evapore. |

> El prompt debe exigir a la IA un campo de **motivo** cuando no logre extraer algo. *"No encontré el monto"* es accionable; *"no pude procesar"* no lo es.

---

## 8. Atomicidad — regla estricta

**Si una captura implica varios registros y alguno es imprescindible para otro, o se crean todos o no se crea ninguno.**

Ejemplo: registrar una venta a un cliente nuevo genera un `tercero` y una `transaccion`. La transacción necesita el ID del tercero. Si algo falla:

- No se escribe nada
- La captura queda en `capturas_ia` con `estado_intento: fallido` y su motivo
- El usuario ve qué pasó y decide

Implementación en Firestore: `batch write` o transacción. En el prototipo con memoria local, replicar el mismo comportamiento todo-o-nada.

**No inventar registros parciales.**

---

## 9. Confirmación de registros múltiples

- La **campanita cuenta registros pendientes, no capturas.** Una captura que generó dos registros suma dos.
- En el panel, los registros de una misma captura se muestran **agrupados**, con nota de procedencia común
- Botón **"confirmar ambos"** para el caso frecuente en que todo está bien
- Al abrir un registro para confirmar: **mostrar la foto original al lado de los campos extraídos.** Confirmar debe ser cuestión de un vistazo.

---

## 10. Duplicados

### 10.1 Terceros — resolver ANTES de crear

Problema objetivo: "Home Depot" vs "The Home Depot" vs "HomeDepot" son la misma entidad. Las tablas de terceros se ensucian rapidísimo.

- Antes de crear un tercero nuevo, buscar coincidencias probables por similitud de nombre
- Si hay match, **sugerir el existente** en vez de crear duplicado

### 10.2 Transacciones — registrar SIEMPRE, advertir después

Problema ambiguo: dos cafés de $7 en el mismo lugar el mismo día pueden ser perfectamente reales.

- **Detección sin IA**: consulta por mismo monto + mismo tercero + ventana de 24 h. Más barato, rápido y confiable que preguntarle al modelo.
- Se crea el registro igual, con el objeto `alerta` adjunto
- Al confirmar, el usuario ve el aviso y un enlace directo al registro sospechoso

**Acciones ofrecidas:**

1. **Confirmar de todos modos** — son dos consumos reales
2. **Descartar este** — fue un doble envío
3. **Ver el otro registro** — comparar antes de decidir
4. **Consolidar** — ver 10.3

### 10.3 Consolidación campo por campo

Caso real: el usuario registró el café en la mañana con nota *"consumo de café"*, y en la tarde lo volvió a registrar creyendo que no lo había hecho, esta vez con el ticket en mano: *"consumo de café, ticket #4, Starbucks de la esquina"*. Ambos registros tienen información válida, uno más completo que el otro.

**No se fusiona el registro completo. Se resuelve campo por campo.**

- Interfaz de dos columnas con los valores de cada registro
- **Solo se muestran los campos en conflicto** — normalmente uno o dos, no los seis
- Donde coinciden, no se pregunta nada
- **Campo `nota`**: opción adicional de **concatenar ambas**. Es el único campo donde sumar información no rompe nada.
- **Campo `monto`**: elección binaria, sin fusión posible. Si una captura vino de foto del ticket, **marcarla como sugerida** — lo leído del papel vale más que lo dictado de memoria.
- El registro descartado se elimina; en `capturas_ia` se marca `consolidada_en` apuntando al superviviente, para que la bitácora no quede apuntando a un registro inexistente.

### 10.4 Reintento inmediato

Si el usuario reintenta dentro de **2 minutos**, ofrecer **enriquecer el registro anterior** en vez de crear uno nuevo. En esa ventana la intención casi siempre es corregir, no agregar.

---

## 11. Prompt de extracción

**Se genera a partir del esquema, no se escribe fijo.** Esto es lo que hace portable el prototipo.

Debe incluir:

- Los campos esperados con sus tipos y valores permitidos
- La fecha actual, para resolver "ayer", "anteayer", "el lunes"
- El contexto de pantalla como sugerencia anulable
- La lista de terceros existentes, para sugerir coincidencias
- Instrucción de **responder solo JSON**, sin preámbulo ni backticks
- Campo obligatorio de **motivo** cuando no logre extraer algo
- Campo de **confianza** por dato extraído

Estructura de respuesta esperada:

```json
{
  "tabla_destino": "transacciones",
  "contexto_anulado": false,
  "registros": [
    {
      "tabla": "transacciones",
      "campos": { "tipo": "gasto", "monto": 50, "...": "..." },
      "confianza": { "monto": "alta", "fecha": "media" }
    }
  ],
  "campos_faltantes": ["categoria"],
  "motivo": null
}
```

**Multimodal**: Gemini recibe imágenes y audio en Base64 dentro de `inline_data` con su `mime_type`. El mismo string que se guarda es el que se envía — un solo procesamiento sirve para ambas cosas. El array de `parts` acepta varias imágenes en una llamada.

---

## 12. Datos semilla del demo

Para que al abrir la maqueta se pueda probar todo de inmediato:

- ~15 transacciones (mezcla de ingresos, gastos y una transferencia)
- ~6 terceros, con al menos uno que sea cliente y proveedor a la vez
- Un par de nombres deliberadamente similares para probar detección de duplicados
- 2–3 capturas en la bitácora, incluida una fallida
- Un registro en `requiere_atencion` y otro con `alerta` de duplicado

Al refrescar, todo vuelve al estado inicial. **Es intencional.**

---

## 13. Orden de construcción sugerido

1. Capa de adaptadores con implementación en memoria + datos semilla
2. Esquemas de tabla como configuración
3. Listado de transacciones con estados y badges
4. Capturador — solo texto, con llamada real a Gemini vía API route
5. Confirmación de registro individual
6. Procesamiento de imagen completo (mejora, validación, compresión, Base64)
7. Voz con Web Speech API
8. PDF con validación de peso
9. Multipágina y ranuras etiquetadas
10. Bitácora `capturas_ia` con vista de historial
11. Detección de duplicados y consolidación campo por campo
12. Módulo de terceros y enrutamiento contextual

---

## 14. Checklist de trasplante

Al llevar este prototipo a un proyecto real:

- [ ] Reemplazar `adaptadores/persistencia.js` por Firestore
- [ ] Decidir ruta de archivos: Base64 (Spark) o Storage/R2 (Blaze u otro) → reemplazar `adaptadores/archivos.js`
- [ ] Ajustar esquemas a los campos del proyecto destino
- [ ] Verificar que el prompt se regenera correctamente desde los nuevos esquemas
- [ ] Añadir autenticación y reglas de seguridad
- [ ] Configurar caducidad real de `capturas_ia` (Cloud Function o TTL de Firestore)
- [ ] Revisar límites de cuota del plan destino
- [ ] Si hay datos sensibles: **no usar Base64**. Storage con URLs firmadas, control de acceso por archivo y logs de acceso.

> **Nota sobre datos sensibles.** Base64 en Firestore es adecuado para adjuntos ligeros de conveniencia (un ticket de gasolina). **No** es adecuado para documentos de expediente legal o datos personales sensibles: complica el control de acceso granular, la auditoría de quién vio qué, y la eliminación selectiva. En esos casos, storage real desde el inicio.
