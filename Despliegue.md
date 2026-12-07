## Descripción

En esta sección se documentará la infraestructura necesaria para ejecutar y desplegar el portal veterinario. 

## Propuesta inicial

Se utiliza Docker y Docker Compose para facilitar la configuración del entorno y garantizar que todos los integrantes puedan trabajar en condiciones similares.

## Servicios previstos

| **Servicio** | **Tecnología** | **Finalidad** | **Puerto local** |
| --- | --- | --- | --- |
| Servidor web | Apache y PHP | Ejecución y acceso a la aplicación web. | 8100 |
| Base de datos | MariaDB 10.11 |Almacenamiento persistente de la información. | 3307 |
| Admnistración de base de datos | phpMyAdmin | Adminisración de la base de datos | 8101 |

Los servicios se comunican mediante la red interna `app-network`.

## Entornos

- Entorno de desarrollo: configurado mediante Docker Compose.
- Entorno de pruebas: previsto, pendiente de configuración específica.
- Entorno de producción: pendiente de definición.

## Diagrama de despliegue

El diagrama de despliegue se ha elaborado durante la P2 y se encuentra recogido en el apartado 3.5.4 de la memoria del proyecto.

![Diagrama de despliegue](https://github.com/GretaPennini/portal-veterinario/blob/develop/docs/diagramas/diagrama-despliegue.png?raw=true)

[Consultar diagrama de despliegue](https://github.com/GretaPennini/portal-veterinario/blob/develop/docs/diagramas/diagrama-despliegue.png)

## Archivos de configuración

- `docker-compose.yml`: configuración de los servicios, redes y volúmenes.
- `docker/Dockerfile`: configuración de la imagen del servidor web.
- `docker/php.ini`: configuración de PHP.
- `.dockerignore`: exclusión de archivos innecesarios durante la construcción de la imagen.
- `.env.example`: plantilla de las variables de entorno.

Las instrucciones de puesta en marcha se encuentran en el README del repositorio y en la página de instalación y configuración de esta Wiki.

## Documentación pendiente

- Configurar el protocolo HTTPS.
- Preparar el entorno específico de pruebas.
- Definir el entorno de producción.
- Documentar el procedimiento de despliegue en producción.
- Validar la configuración definitiva con el equipo.

## Estado actual

Infraestructura inicial definida y entorno de desarrollo configurado durante la P2.

Diagrama de despliegue elaborado e incorporado al repositorio y a la memoria del proyecto.

Pendiente de completar la configuración y preparar el entorno de producción durante las siguientes fases

## Tareas relacionadas

- [Issue #3 - Definir las tecnologías del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/3)
- [Issue #4 - Definir la arquitectura del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/4)
- [Issue #8 - Diseñar el diagrama de despliegue](https://github.com/GretaPennini/portal-veterinario/issues/8)