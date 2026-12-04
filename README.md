# TP 13 · Salas de estudio: buscar y consultar reservas desde la web y la API

Aplicación Node.js + Express + MongoDB Atlas para reservar salas de estudio. Esta versión continúa el TP 12 y agrega **búsqueda por parte del nombre del estudiante, filtro exacto por sala, ordenamiento y paginación**, tanto desde la página web (`GET /reservas`) como desde la API (`GET /api/reservas/consulta`). Ambas entradas comparten los mismos criterios y el mismo servicio: la web **no** llama por HTTP a la API.

- **Autor/a:** `Pablo D. Maltese`
- **Repositorio:** `https://github.com/ariannesystems/tp-13-salas-consultas-web-mongodb.git`
- **Base de datos:** Atlas Free · base `reservas_salas_u13` · colección `reservas`

---

## 1. Requisitos

- Node.js con soporte para `--env-file` (versión 20.6 o superior).
- Una cuenta de MongoDB Atlas (plan Free) con un clúster y un usuario de base de datos.
- Postman, para probar la API (opcional pero recomendado).

## 2. Instalación

```bash
# 1. Clonar el repositorio y entrar a la carpeta
git clone https://github.com/ariannesystems/tp-13-salas-consultas-web-mongodb.git
cd tp-13-salas-consultas-web-mongodb

# 2. Instalar dependencias exactas del lockfile
npm ci

# 3. Crear el archivo de configuración privado
cp .env.example .env
#    Editar .env y reemplazar los marcadores por los datos reales

# 4. Verificar el proyecto
npm run check

# 5. Comprobar la conexión con Atlas
node --env-file=.env scripts/comprobar-conexion.js

# 6. Iniciar la aplicación
node --env-file=.env src/index.js
```

La aplicación queda disponible en `http://localhost:3000`.

## 3. Configuración sin secretos

El repositorio incluye `.env.example` con **marcadores**, nunca con credenciales reales. El archivo `.env` con los datos verdaderos está en `.gitignore` y no se sube a Git.

```env
# .env.example  (ajustar los nombres a los de tu proyecto)
PORT=3000
MONGODB_URI=mongodb+srv://<USUARIO>:<CONTRASEÑA>@<CLUSTER>.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB=reservas_salas_u13
MONGODB_COLECCION=reservas
```

> Se conservan del TP 12 el host, las opciones de conexión y la solución de DNS.

Archivos que **no** se entregan: `.env`, credenciales y `node_modules`.

## 4. Estructura de archivos relevantes

```
src/
  index.js                      Arranque del servidor
  servicios/
    criterios-reservas.js       leerCriterios: validación compartida web/API
    reservas-mongo.js           consultar, buscar y escrituras (CRUD)
  controladores/
    reservas.js                 Controlador web y controlador de API
  rutas/
    reservas-api.js             Rutas /api/reservas (incluye /consulta antes de /:id)
views/
  reservas/lista.ejs            Listado con formulario de búsqueda y paginación
scripts/
  comprobar-conexion.js         Prueba de conexión a Atlas
```

## 5. Datos de práctica

Si la base está vacía, se crean desde el formulario seis reservas ficticias. Fecha `2026-11-18` ilustrativa y turno `Mañana` en todas. Estado inicial `pendiente`. No se duplican altas ni se vacía la colección.

| Estudiante | Email | Sala | Personas | ID registrado |
|---|---|---|---|---|
| Ana Alba | ana.alba@example.com | Sala Norte | 1 | `6b095659fb0619a327b6d125` |
| Ana Berta | ana.berta@example.com | Sala Norte | 2 | `6b09568cfb0619a327b6d126` |
| Ana Clara | ana.clara@example.com | Sala Norte | 3 | `6b0956bcfb0619a327b6d127` |
| Ana Diana | ana.diana@example.com | Sala Sur | 4 | `6b09571bfb0619a327b6d128` |
| Bruno Ejemplo | bruno@example.com | Sala Norte | 2 | `6b095744fb0619a327b6d129` |
| Carla (A+B) | carla@example.com | Sala Sur | 1 | `6b095775fb0619a327b6d12a` |

Las reglas de sala, turno, email y personas (de 1 a 6) siguen vigentes para las escrituras.

**Datos adicionales que cambian los conteos:** `Ninguno`

---

## 6. Criterios de consulta permitidos

Los mismos criterios se aceptan por query string en la web y en la API. Los lee y valida una única función compartida, `leerCriterios`.

| Criterio | Regla | Valor predeterminado |
|---|---|---|
| `q` | Fragmento **literal** del nombre del estudiante. Se aplica `trim`. Vacío significa todos. Máximo 60 caracteres. Ignora mayúsculas, **no** ignora tildes. | vacío |
| `sala` | **Igualdad exacta** después de `trim`. Vacío significa todas. Máximo 80 caracteres. | vacío |
| `orden` | `estudiante`, `personas-asc` o `personas-desc`. Desempate por `_id`. Un valor vacío es inválido. | `estudiante` |
| `pagina` | Entero entre 1 y 1000. | `1` |
| `limite` | Entero entre 1 y 20. | `2` |

### Se rechaza con error 400

- Parámetros repetidos (por ejemplo, dos filas `q`).
- Valores que no son texto (arreglos u objetos como `q[a]=1`).
- Claves desconocidas.
- `pagina` o `limite` fuera de rango o no enteros (`0`, `1.5`, `21`).
- `orden` con un valor distinto de los tres permitidos, incluido el vacío.
- `q` de más de 60 caracteres o `sala` de más de 80.

### Seguridad

- El filtro de MongoDB se construye **en el servidor**. Nunca se pasa `req.query` directamente a MongoDB y no se aceptan operadores (`$ne`, `$regex`, etc.) desde la URL.
- Los signos especiales de `q` (`+`, `[`, `.`, `*`, `(`, `)`, etc.) se escapan antes de armar la expresión regular, así que se tratan como **texto literal**.
- Las tres opciones de `orden` se traducen a campos conocidos de ordenamiento; el usuario nunca elige el campo.
- No se filtra el arreglo en el navegador: toda la consulta ocurre en la base.

## 7. Búsqueda frente a filtro

| | **Búsqueda** (`q`) | **Filtro** (`sala`) |
|---|---|---|
| Campo | `estudiante` | `sala` |
| Coincidencia | **Parcial**: el texto puede aparecer en cualquier parte del nombre | **Exacta**: el valor debe ser idéntico |
| Mayúsculas | Las ignora (`ana` encuentra `Ana`) | Distingue el valor guardado |
| Tildes | No las ignora | No aplica |
| Ejemplo | `q=ana` → Ana Alba, Ana Berta, Ana Clara, Ana Diana | `sala=Sala Norte` → solo reservas de esa sala |
| Implementación | Expresión regular con el texto escapado y opción `i` | Igualdad directa sobre el campo |

**Por qué no se reemplazan entre sí:** un filtro exacto no permite encontrar "Ana Berta" escribiendo "ber", y una búsqueda parcial no sirve para separar `Sala Norte` de otra sala con un nombre parecido. Cuando se envían los dos criterios, se **combinan** con `AND`: `q=ana` más `sala=Sala Norte` devuelve las reservas cuyo estudiante contiene "ana" **y** cuya sala es exactamente `Sala Norte`.

## 8. Paginación

1. Se cuenta el total de coincidencias con **el mismo filtro** que la consulta.
2. Se ordena según `orden`, con desempate por `_id` para que las páginas sean estables.
3. Se salta `(pagina - 1) * limite` documentos y se limita a `limite`.
4. `paginas = Math.ceil(total / limite)`.

`datos.length` no es el total: el total viene del conteo con el mismo filtro. Cambiar de página no cambia la búsqueda: los enlaces **Anterior** y **Siguiente** conservan `q`, `sala`, `orden` y `limite` con `URLSearchParams`. El formulario permite elegir `limite` y **no envía `pagina`**, por lo que cada envío nuevo vuelve a la página 1.

---

## 9. Contratos de las rutas

### 9.1 Web

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/reservas` | Listado con búsqueda, filtro, orden y paginación (acepta los criterios de la sección 6) |
| GET | `/reservas/nueva` | Formulario de alta |
| POST | `/reservas` | Crea una reserva |
| GET | `/reservas/:id` | Detalle |
| GET / POST | `/reservas/:id/editar` | Edición completa |
| GET / POST | `/reservas/:id/estado` | Cambio parcial de estado |
| GET / POST | `/reservas/:id/eliminar` | Confirmación y borrado |

Comportamiento del listado:

- **Con resultados:** muestra las tarjetas de `resultado.datos`, el total de coincidencias y `Página X de Y`.
- **Total 0:** muestra "No hay coincidencias para estos criterios" y el enlace **Limpiar criterios**.
- **Total mayor a 0 pero página vacía:** informa que la página está fuera de resultados y ofrece **Volver a la primera página** con los mismos criterios.
- **Anterior / Siguiente:** solo aparecen cuando corresponden. Nunca se muestra algo como "Página 99 de 2".
- **Error de entrada:** responde **400 HTML** con la página de error general y un mensaje seguro, con enlace al listado.

### 9.2 API

| Método | Ruta | Descripción | Estado |
|---|---|---|---|
| GET | `/api/reservas/consulta` | **Nueva.** Búsqueda, filtro, orden y paginación | 200 / 400 |
| GET | `/api/reservas` | Listado completo (heredada, sin cambios) | 200 |
| GET | `/api/reservas/:id` | Detalle (heredada, sin cambios) | 200 / 404 |
| POST | `/api/reservas` | Alta (heredada) | 201 / 400 |
| PUT | `/api/reservas/:id` | Edición completa (heredada) | 200 / 400 / 404 |
| PATCH | `/api/reservas/:id` | Cambio parcial (heredada) | 200 / 400 / 404 |
| DELETE | `/api/reservas/:id` | Borrado (heredada) | 200 o 204 / 404 |

> Verificar los métodos y códigos de las rutas heredadas contra el código del TP 12 antes de entregar. `/consulta` está declarada **antes** de `/:id` para que Express no interprete la palabra "consulta" como un identificador.

#### Respuesta de `GET /api/reservas/consulta`

```http
GET /api/reservas/consulta?q=ana&sala=Sala%20Norte&orden=personas-asc&pagina=1&limite=2
```

```json
{
  "datos": [
    {
      "id": "<ID>",
      "estudiante": "Ana Alba",
      "email": "ana.alba@example.com",
      "sala": "Sala Norte",
      "fecha": "2026-11-18",
      "turno": "Mañana",
      "personas": 1,
      "estado": "pendiente"
    },
    {
      "id": "<ID>",
      "estudiante": "Ana Berta",
      "email": "ana.berta@example.com",
      "sala": "Sala Norte",
      "fecha": "2026-11-18",
      "turno": "Mañana",
      "personas": 2,
      "estado": "pendiente"
    }
  ],
  "pagina": 1,
  "limite": 2,
  "total": 3,
  "paginas": 2
}
```

| Campo | Significado |
|---|---|
| `datos` | Reservas de la página actual |
| `pagina` | Página devuelta |
| `limite` | Cantidad máxima por página |
| `total` | Coincidencias totales para los criterios, en todas las páginas |
| `paginas` | `Math.ceil(total / limite)`; es `0` cuando `total` es `0` |

Reglas de estado:

- Una consulta **sin coincidencias** responde **200** con `datos: []`, `total: 0` y `paginas: 0`.
- Una **página válida fuera del resultado** responde **200** con `datos: []`; no es un 404.
- El detalle `/api/reservas/:id` **no cambia**.

#### Respuesta de error (400)

```json
{
  "error": "El parámetro pagina debe ser un entero entre 1 y 1000."
}
```

> Ajustar la forma del objeto de error a la que usa tu API heredada.

### 9.3 Cambio del arreglo al objeto

Durante el **Paso 1** (buscar, filtrar y ordenar, todavía sin páginas), `buscar` devolvía un **arreglo** de reservas. Al completar el **Paso 2** (paginación) pasó a devolver el **objeto final** `{ datos, pagina, limite, total, paginas }`. Ese objeto es el contrato definitivo de `/consulta`. El controlador web entrega `resultado.datos` a las tarjetas y el resto de los metadatos a la vista; el controlador de API entrega el objeto completo.

---

## 10. Pruebas

Colección de Postman: **TP 13 - Reservas**. Solicitud `GET http://localhost:3000/api/reservas/consulta`, con *Body: none* y una fila de *Params* por criterio. No se usa raw JSON. Postman codifica los valores de la URL.

> Al escribir la URL a mano, el signo `+` hay que enviarlo como `%2B`; de lo contrario se interpreta como un espacio.

| # | Caso | Entrada | Resultado esperado | Evidencia |
|---|---|---|---|---|
| 1 | Sin criterios | *(sin Params)* | 200 · `total 6` · `pagina 1` · `limite 2` · `paginas 3` · 2 fichas | `Ok` |
| 2a | Búsqueda | `q=ana` | `total 4` | `Ok` |
| 2b | Búsqueda + filtro | `q=ana` · `sala=Sala Norte` | `total 3` | `Ok` |
| 3a | Orden y página 1 | `q=ana` · `sala=Sala Norte` · `orden=personas-asc` · `pagina=1` · `limite=2` | Personas 1 y 2 | `Ok` |
| 3b | Página 2 | igual, con `pagina=2` | Persona 3 · mismo `total` | `Ok` |
| 3c | Web equivalente | `/reservas?q=ana&sala=Sala+Norte&orden=personas-asc&limite=2` | Mismos IDs que la API | `Ok` |
| 4 | Nueva búsqueda desde página 2 | Cambiar la búsqueda y enviar | Vuelve a página 1; Siguiente conserva `q`, `sala`, `orden`, `limite`; Limpiar deja límite 2 | `Ok` |
| 5a | Literal con signos | `q=A%2BB` (sin sala) | 1 ficha (`Carla (A+B)`) | `Ok` |
| 5b | Corchete | `q=[` | 200 · 0 coincidencias · sin error | `Ok` |
| 5c | Comodín | `q=.*` | 200 · 0 coincidencias (no trae todo) | `Ok` |
| 6 | Sin coincidencias | `q=ZZZsincoincidencias` | `total 0` · `paginas 0` · `datos []`; la web muestra el mensaje y conserva los criterios | `Ok` |
| 7 | Página fuera de rango | `q=ana` · `sala=Sala Norte` · `pagina=3` · `limite=2` | 200 · `datos []` · `total 3` · `paginas 2`; la web ofrece la primera página con los mismos criterios | `Ok` |
| 8a | Error `pagina` | `pagina=0` | API 400 JSON · web 400 HTML | `Ok` |
| 8b | Error `pagina` decimal | `pagina=1.5` | API 400 JSON · web 400 HTML | `Ok` |
| 8c | Error `limite` | `limite=21` | API 400 JSON · web 400 HTML | `Ok` |
| 8d | Error `orden` | `orden=inventado` | API 400 JSON · web 400 HTML | `Ok` |
| 8e | `q` repetido | dos filas `q` activas | API 400 JSON · web 400 HTML | `Ok` |
| 8f | Clave desconocida | `campo=valor` | API 400 JSON · web 400 HTML | `Ok` |
| 8g | Recuperación | Volver a una entrada válida | 200 normal | `Ok` |
| 9a | `q` y `sala` vacíos | `q=` · `sala=` | Sin esas restricciones (`total 6`) | `Ok` |
| 9b | Sala inexistente | `sala=Inexistente` | 200 · `total 0` | `Ok` |
| 9c | Orden vacío | `orden=` | 400 (es inválido) | `Ok` |
| 10a | Heredadas | `GET /api/reservas` · `GET /api/reservas/:id` | Mismos contratos que el TP 12 | `Ok` |
| 10b | CRUD con reserva adicional ficticia | Alta, edición completa, cambio parcial y borrado; verificar por API | Funciona; los seis datos de consulta se conservan | `Ok` |
| 10c | Reinicio | Reiniciar con la misma base y repetir una consulta | Mismo resultado | `Ok` |

### Evidencias que se adjuntan

- Misma consulta en web y API, con los IDs comparados.
- Página siguiente con los criterios conservados.
- Caso literal con signos (`A+B`, `[` y `.*`).
- Consulta sin coincidencias.
- Página fuera de rango.
- Error de entrada (API en JSON y web en HTML).
- Continuidad del CRUD.

Carpeta o enlaces de las capturas: `<COMPLETAR>`

---

## 11. Notas de diseño

- **Un solo punto de validación:** `leerCriterios` se usa tanto en el controlador web como en el de API, así que ambos aceptan y rechazan exactamente lo mismo.
- **Un solo servicio:** la web y la API llaman a `buscar` en `reservas-mongo.js`. No hay llamadas HTTP internas.
- **Errores:** la API responde 400 con JSON; la web responde 400 con la página de error general, con un mensaje seguro y un enlace al listado. No se conserva un texto inválido dentro del formulario de búsqueda, pero los criterios válidos se mantienen al navegar.
- **Fuera de alcance:** autenticación, nuevas entidades, índices avanzados, frontend con `fetch` y retorno personalizado tras editar.
