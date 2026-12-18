# CSS avanzado

CSS se encarga del aspecto de la página: colores, tamaños, posiciones...

## Selectores

```css
/* por etiqueta */
p { color: #333; }
/* por clase */
.boton { background: royalblue; }
/* por id */
#cabecera { height: 80px; }
```

## Flexbox

Sirve para colocar elementos en una fila o columna.

```css
.menu {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

## Grid

Para diseños en filas y columnas a la vez.

```css
.galeria {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

## Variables CSS

```css
:root { --color-principal: #0a66c2; }
a { color: var(--color-principal); }
```

## Responsive

Con `@media` se cambia el diseño según el tamaño de pantalla.

```css
@media (max-width: 600px) {
  .galeria { grid-template-columns: 1fr; }
}
```

## Transiciones

La propiedad transition permite animar cambios, por ejemplo al pasar el ratón por encima.
