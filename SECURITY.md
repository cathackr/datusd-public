# Politica de seguridad

## Reportar vulnerabilidades

Si encontras una vulnerabilidad de seguridad en DatUSD, **no la reportes como issue publico**.

Contactanos directamente:

- **GitHub**: [@cathackr](https://github.com/cathackr) (mensaje privado)

Incluir en tu reporte:

1. Descripcion de la vulnerabilidad
2. Pasos para reproducirla
3. Impacto potencial
4. Sugerencia de fix (si la tenes)

Nos comprometemos a responder en 48 horas y a publicar un fix lo antes posible.

## Alcance

Las siguientes areas estan dentro del alcance:

- Autenticacion y autorizacion (JWT, bcrypt)
- Inyeccion SQL en endpoints de la API
- XSS en el frontend
- Exposicion de datos personales de usuarios
- Vulnerabilidades en la integracion con Circle API
- Configuraciones inseguras del servidor

## Buenas practicas implementadas

- Passwords hasheadas con bcrypt (10 rounds)
- JWT con expiracion para sesiones
- Parametros `$N` en todas las queries SQL (no concatenacion)
- CORS configurado con origen especifico
- Variables sensibles en .env (nunca en el codigo)
- .gitignore excluye .env, node_modules, datos locales
- SSL/TLS para conexion a base de datos en produccion

## Versiones soportadas

| Version | Soporte |
|---------|---------|
| main    | Activo  |

Solo la branch `main` recibe actualizaciones de seguridad.
