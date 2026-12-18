# JavaScript moderno

Desde ES6 (2015) JavaScript tiene muchas mejoras.

## Variables

```js
const nombre = "Ana";   // no se puede reasignar
let edad = 19;          // sí se puede reasignar
```

Hay que evitar `var`.

## Funciones flecha

```js
const sumar = (a, b) => a + b;
```

## Template strings

```js
console.log(`Hola ${nombre}, tienes ${edad} años`);
```

## Arrays: map, filter y reduce

```js
const numeros = [1, 2, 3, 4];
const dobles = numeros.map(n => n * 2);
const pares = numeros.filter(n => n % 2 === 0);
```

## Desestructuración

```js
const { nombre, edad } = usuario;
```

## Async / await

```js
async function cargarDatos() {
  const respuesta = await fetch("https://api.ejemplo.com/datos");
  const datos = await respuesta.json();
  return datos;
}
```

## Módulos

```js
import { sumar } from "./utils.js";
export const PI = 3.14;
```
