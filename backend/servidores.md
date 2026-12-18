# Servidores

Un servidor es un ordenador (o programa) que recibe peticiones de los clientes y devuelve una respuesta.

## Servidores web

- **Apache**: muy usado, sencillo de configurar.
- **Nginx**: rápido, se usa mucho como proxy inverso.
- **Node.js**: permite crear el servidor con JavaScript.

## Ejemplo con Node.js

```js
const http = require("http");

const servidor = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Hola desde el servidor");
});

servidor.listen(3000);
```

## Códigos de estado HTTP

- `200`: todo correcto.
- `301`: redirección.
- `404`: no se encuentra el recurso.
- `500`: error del servidor.

## Dónde se despliega

- Hosting compartido.
- VPS (servidor virtual).
- Plataformas en la nube como AWS o Vercel.

## Variables de entorno

La configuración (puertos, claves) se guarda en un archivo .env que no se sube a Git.
