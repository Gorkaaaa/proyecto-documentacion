# Bases de datos

Las bases de datos guardan la información de la aplicación (usuarios, productos, pedidos...).

## Relacionales (SQL)

Los datos se guardan en tablas con filas y columnas. Ejemplos: MySQL, PostgreSQL y SQLite.

```sql
CREATE TABLE usuarios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE
);

SELECT * FROM usuarios WHERE nombre = 'Ana';
```

## No relacionales (NoSQL)

Guardan los datos de otra forma, por ejemplo documentos JSON. El más conocido es MongoDB.

```json
{
  "nombre": "Ana",
  "email": "ana@correo.com"
}
```

## Comparación

| SQL | NoSQL |
|-----|-------|
| Estructura fija | Estructura flexible |
| Relaciones entre tablas | Documentos independientes |
| MySQL, PostgreSQL | MongoDB, Redis |

## Operaciones CRUD

- **C**reate: insertar.
- **R**ead: consultar.
- **U**pdate: actualizar.
- **D**elete: borrar.

## ORM

Un ORM como Sequelize o Eloquent permite usar la base de datos con objetos en vez de escribir SQL.
