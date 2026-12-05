# Kit · Laboratorio de la Unidad 2 · Parte 2 (hitos 4–6)

Se copia dentro del **mismo repositorio** de la Parte 1. No trae código de la aplicación: lo escriben ustedes, como en clase.

| Archivo | Qué hacen con él |
|---|---|
| `docs/u2/hito4.md` | Hito 4: endpoints del CRUD, parámetros de consulta, índice y salida de `explain` |
| `docs/u2/hito5.md` | Hito 5: tabla de capas y una ventaja explicada con su código |
| `docs/u2/hito6.md` | Hito 6: qué va a cada base, endpoints que usan las dos y orden de las escrituras |
| `postman/GXX_LabU2_Parte2.postman_collection.json` | Cambien las variables `recurso` y `padre`, los cuerpos, y completen las pruebas (15+ aserciones) |

## Estructura esperada al final

```
src/
  routes/<recurso>.routes.js          → solo rutas y middlewares de Express
  controllers/<recurso>.controller.js → solo HTTP (req, res)
  services/<recurso>.service.js       → reglas; usa repositorios, NO el modelo
  repositories/<recurso>.repository.js→ único archivo que usa el modelo de Mongoose
  models/<recurso>.js                 → esquema, validaciones, virtual, pre("validate") e índice
```

## Comprobar que los servicios no usan el modelo

```bash
grep -rn 'require("../models' src/services   # no debe devolver nada
```

## Correr la colección dos veces

```bash
postman collection run postman/GXX_LabU2_Parte2.postman_collection.json --env-var baseUrl=http://localhost:3000
postman collection run postman/GXX_LabU2_Parte2.postman_collection.json --env-var baseUrl=http://localhost:3000
```

## Cerrar cada hito

```bash
git add . && git commit -m "feat(u2): hito N ..."
git tag u2-hito-N
git push && git push --tags
```
