# APIs REST

Una API permite que dos programas se comuniquen. En REST se usan las peticiones HTTP.

## Métodos HTTP

| Método | Acción | Ejemplo |
|--------|--------|---------|
| GET | Obtener datos | `GET /usuarios` |
| POST | Crear | `POST /usuarios` |
| PUT | Actualizar | `PUT /usuarios/5` |
| DELETE | Borrar | `DELETE /usuarios/5` |

## Reglas básicas

- Cada recurso tiene su propia URL.
- Se responde normalmente en formato JSON.
- Se usan los códigos de estado correctos (200, 201, 404...).
- La API no guarda el estado del cliente (*stateless*).

## Ejemplo con Express

```js
const express = require("express");
const app = express();

app.get("/usuarios", (req, res) => {
  res.json([{ id: 1, nombre: "Ana" }]);
});

app.listen(3000);
```

## Probar una API

Se puede probar con `curl`, Postman o desde el navegador con `fetch`.
