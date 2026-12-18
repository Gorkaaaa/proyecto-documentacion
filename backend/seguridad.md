# Seguridad

Es importante pensar en la seguridad desde el principio. Estos son los fallos más comunes.

## Ataques frecuentes

- **Inyección SQL**: se mete código SQL en un formulario para atacar la base de datos.
- **XSS**: se inyecta JavaScript en la página de otros usuarios.
- **CSRF**: se hace que el usuario ejecute una acción sin querer.
- **Fuerza bruta**: probar muchas contraseñas hasta acertar.

## Buenas prácticas

1. Validar siempre los datos que llegan del usuario.
2. Usar consultas preparadas en vez de unir textos en SQL.
3. Guardar las contraseñas con hash (bcrypt), nunca en texto plano.
4. Usar HTTPS.
5. No subir claves ni contraseñas a Git (usar `.gitignore` y variables de entorno).
6. Mantener las dependencias actualizadas.

## Autenticación

- Sesiones con cookies.
- Tokens JWT.
- Verificación en dos pasos.

Lista de los riesgos principales: [OWASP Top 10](https://owasp.org/www-project-top-ten/).
