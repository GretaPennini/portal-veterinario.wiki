## Descripción

El plan de pruebas permitirá comprobar el correcto funcionamiento de la aplicación, detectar errores y verificar el cumplimiento de los requisitos establecidos.

Las pruebas se realizarán de forma continua durante el desarrollo. Cada funcionalidad deberá superar las pruebas correspondientes antes de integrarse en la rama `develop`.

## Tipos de pruebas previstos

| Tipo de prueba | Finalidad |
| --- | --- |
| Funcionales | Comprobar el funcionamiento de las funcionalidades. |
| Unitarias | Comprobar componentes individuales. |
| Integración | Verificar la comunicación entre los componentes. |
| Seguridad | Comprobar las medidas de seguridad y los permisos. |
| Accesibilidad | Verificar los requisitos de accesibilidad. |
| Usabilidad | Evaluar la facilidad de uso de la aplicación. |
| Compatibilidad | Comprobar el funcionamiento en diferentes navegadores y dispositivos. |

## Casos de prueba

Durante la P2 se han definido los primeros casos de prueba y sus resultados esperados, recogidos en el apartado 3.7 de la memoria del proyecto.

Entre ellos se incluyen:

- Registro e inicio de sesión de usuarios.
- Validación de datos y detección de correos electrónicos duplicados.
- Registro y consulta de mascotas.
- Control de acceso según roles y permisos.
- Autorización y revocación del acceso al historial entre clínicas.
- Gestión de citas veterinarias.
- Cálculo de fechas de próximas vacunas.
- Comprobación del stock y gestión de pedidos, en caso de implementarse la tienda.

## Herramientas de pruebas previstas

- PHPUnit.
- Postman o Insomnia.
- Herramientas de desarrollo del navegador (DevTools).
- Validador W3C.
- Lighthouse.
- Cuestionario SUS para evaluar la usabilidad.
- GitHub Issues.
- GitHub Actions (opcional).

## Entorno de pruebas

Se utilizará el entorno Docker Compose del proyecto con una base de datos MariaDB independiente para las pruebas.

Los datos utilizados serán ficticios, evitando el uso de información personal real.

## Registro de resultados

| Fecha | Tipo de prueba | Pruebas ejecutadas | Superadas | Falladas | Observaciones |
| --- | --- | --- | --- | --- | --- |
| Pendiente | | | | | |

Los resultados se registrarán conforme se realicen las pruebas durante el desarrollo.

## Gestión de incidencias

Los errores detectados durante las pruebas se registrarán mediante Issues en GitHub para facilitar su seguimiento y resolución.

Cada incidencia deberá incluir su descripción, gravedad, procedimiento de reproducción, resolución y estado.

## Documentación pendiente

- Ampliar los casos de prueba.
- Confirmar las herramientas de pruebas.
- Preparar el entorno específico de pruebas.
- Ejecutar las pruebas previstas.
- Registrar los resultados y las incidencias.
- Validar el cumplimiento de los requisitos.

## Estado actual

Plan inicial de pruebas elaborado y documentado durante la P2 en el apartado 3.7 de la memoria del proyecto.

Pendiente de ejecución, registro de resultados y validación durante las siguientes fases del desarrollo.


## Tarea relacionada

[Issue #9 - Preparar el plan de pruebas del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/9)