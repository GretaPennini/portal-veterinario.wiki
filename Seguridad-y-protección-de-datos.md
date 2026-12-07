## Descripción

La seguridad y la protección de datos serán aspectos fundamentales del portal veterinario, debido al tratamiento de información personal de los usuarios.

## Medidas de seguridad previstas

- Autenticación de usuarios.
- Control de acceso mediante roles y permisos.
- Almacenamiento seguro de contraseñas mediante password_hash() y password_verify() de PHP.
- Gestión de sesiones mediante PHP.
- Validación de los datos introducidos en los formularios tanto en el cliente como en el servidor.
- Prevención de inyecciones SQL mediante consultas preparadas con PDO.
- Protección frente a ataques XSS y CSRF.
- Protección de las credenciales mediante variables de entorno.
- Utilización del protocolo HTTPS.
- Realización de copias de seguridad.
- Registro de accesos a la información veterinaria.

## Protección de datos

- Cumplimiento del Reglamento General de Protección de Datos (RGDP).
- Cumplimiento de la Ley Orgánica de Protección de Datos y Garantía de los Derechos Digitales (LOPDGDD):
- Acceso al historial veterinario mediante autorización del propietario.
- Protección de la información personal de los usuarios.

## Documentación pendiente

- Identificar los riesgos de seguridad.
- Concretar los permisos asociados a cada rol.
- Implementar los mecanismos de autenticación y gestión de sesiones.
- Implementar las medidas de prevención de vulnerabilidades.
- Configurar HTTPS.
- Definir la política de copias de seguridad.
- Validar las medidas propuestas con el equipo.
- Realizar las pruebas de seguridad correspondientes.

## Estado actual

Medidas de seguridad iniciales definidas y documentadas durante la P2, pendientes de implementación y validación durante las siguientes fases del proyecto.

## Tarea relacionada

[Issue #10 - Definir las medidas de seguridad del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/10)