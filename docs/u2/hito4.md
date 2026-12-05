# Hito 4 · CRUD, filtros, orden, paginación e índices

**Grupo:** ______  **Emprendimiento:** ______  **Colección (hito 3):** ______

## 1. Endpoints

| Verbo | Ruta | Protegida | Respuestas |
|---|---|---|---|
| GET | `/api/<recurso>` | No | 200 · 400 |
| GET | `/api/<recurso>/:id` | No | 200 · 400 · 404 |
| POST | `/api/<recurso>` | | 201 · 400 |
| PATCH | `/api/<recurso>/:id` | | 200 · 400 · 404 |
| DELETE | `/api/<recurso>/:id` | | |

## 2. Parámetros de la lista

| Parámetro | Ejemplo | Filtro de MongoDB que arma el servicio |
|---|---|---|
| (igualdad) | `?____=` | `{ ____: valor }` |
| (rango o texto) | `?____=` | `{ ____: { $gte: ... } }` o `{ ____: { $regex: ..., $options: "i" } }` |
| `sort` | `?sort=-____` | campos permitidos: ____ |
| `page`, `limit` | `?page=2&limit=10` | `skip((page-1)*limit).limit(limit)`; máximo de `limit`: ____ |

Campos que se pueden cambiar con `PATCH` (lista blanca): ____

## 3. Índice

Consulta más frecuente del workload (hito 2): ________________________________

```js
// models/<recurso>.js
schema.index({ ____: 1, ____: -1 });
```

## 4. explain

Pegue la consulta y el `winningPlan` (o una captura de Compass → Explain Plan):

```
db.<coleccion>.find({ ... }).sort({ ... }).explain("executionStats")
```

- Etapa ganadora: `IXSCAN` / `COLLSCAN`
- `totalDocsExamined`: ____  ·  `nReturned`: ____
