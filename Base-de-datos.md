## Descripción

La base de datos permitirá almacenar y relacionar la información necesaria para el funcionamiento del portal veterinario.

Se ha diseñado una base de datos relacional utilizando MariaDB 10.11.

## Información prevista

- Usuarios y permisos.
- Propietarios.
- Mascotas.
- Clínicas veterinarias.
- Profesionales veterinarios.
- Historiales veterinarios.
- Vacunas.
- Desparasitaciones.
- Tratamientos.
- Citas.
- Productos y categorías.
- Pedidos y detalles de pedidos.
- Registro de accesos.

## Modelo entidad-relación

El modelo entidad-relación está formado por 21 tablas y 33 claves foráneas.

![Diagrama entidad-relación](https://raw.githubusercontent.com/GretaPennini/portal-veterinario/develop/docs/diagramas/entidad-relacion.png)

## Modelo relacional

El modelo relacional se encuentra disponible en formato DBML, incluyendo las tablas, atributos, claves primarias, claves foráneas y relaciones.

[Consultar modelo DBML](https://github.com/GretaPennini/portal-veterinario/blob/develop/docs/diagramas/entidad-relacion.dbml)

## Diccionario de datos

Pendiente de elaboración

## Script SQL

El script de creación de la base de datos se encuentra almacenado en el directorio `database/` del repositorio.

[Consultar script SQL](https://github.com/GretaPennini/portal-veterinario/blob/develop/database/creacion_base_datos.sql)

El script ha sido ejecutado y comprobado en un contenedor Docker con MariaDB 10.11, verificando la creación de las 21 tablas y las 33 claves foráneas sin errores.

## Documentación pendiente

- Crear el diccionario de datos.
- Revisar y adaptar el diseño si surgen nuevas necesidades durante el desarrollo.

## Estado actual

El diseño de la base de datos y el script SQL se encuentran completados e integrados en la rama `develop`.

## Tareas relacionadas

- [Issue #5 - Diseñar el modelo entidad-relación de la base de datos](https://github.com/GretaPennini/portal-veterinario/issues/5)
- [Issue #6 - Crear el script SQL de la base de datos](https://github.com/GretaPennini/portal-veterinario/issues/6)