## Repositorio del proyecto

El código fuente del proyecto se encuentra alojado en GitHub:

https://github.com/GretaPennini/portal-veterinario

## Organización de las ramas

| Rama | Finalidad |
| --- | --- |
| main | Versiones estables del proyecto. |
| develop | Integración de los cambios realizados durante el desarrollo. |
| feature/estructura-inicial | Preparación de la estructura inicial. |
| feature/base-de-datos | Diseño y creación de la base de datos. |
| feature/casos-de-uso | Incorporación del diagrama de casos de uso. |
| feature/casos-de-uso-png | Incorporación del diagrama de casos de uso en PNG. |
| feature/autenticacion | Desarrollo de la autenticación de usuarios. |
| feature/mascotas | Desarrollo del módulo de mascotas. |
| feature/clinicas | Desarrollo del módulo de clínicas veterinarias. |
| feature/historial | Desarrollo del historial veterinario. |
| feature/citas | Desarrollo de la gestión de citas. |
| feature/tienda | Desarrollo de la tienda online. |

Se podrán crear nuevas ramas según las necesidades del proyecto.

## Estructura inicial de directorios

```text
portal-veterinario/
├── app/
│   ├── controllers/
│   ├── models/
│   └── views/
├── config/
├── database/
│   └── creacion_base_datos.sql
├── docker/
│   ├── Dockerfile
│   └── php.ini
├── docs/
│   └── diagramas/
├── public/
│   └── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── img/
│   └── index.php
├── tests/
├── .dockerignore
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## Finalidad de los directorios

| Directorio | Contenido previsto |
| --- | --- |
| app/controllers | Controladores de la aplicación. |
| app/models | Modelos y gestión de datos. |
| app/views | Vistas de la aplicación. |
| config | Archivos de configuración. |
| database | Scripts y documentación de la base de datos. |
| docker | Configuración del entorno Docker y PHP. |
| docs | Documentación técnica y diagramas. |
| docs/diagramas | Diagramas del proyecto. |
| public | Archivos de acceso público. |
| public/assets | Hojas de estilo, JavaScript e imágenes. |
| tests | Pruebas de la aplicación. |

## Archivos principales

| **Archivo** | **Finalidad** |
| --- | --- |
| README.md | Presentación e información general del proyecto. |
| CONTRIBUTING.md | Normas de colaboración en el repositorio. |
| CHANGELOG.md | Registro de cambios del proyecto. |
| .gitignore | Exclusión de archivos del control de versiones. |
| .dockerignore | Exclusión de archivos durante la construcción de imágenes Docker. |
| .env.example | Plantilla de variables de entorno. |
| docker/Dockerfile | Instrucciones para construir la imagen Docker. |
| docker/php.ini | Configuración de PHP. |
| docker-compose.yml | Configuración de los servicios del entorno. |
| database/creacion_base_datos.sql | Script de creación de la base de datos. |
| public/index.php | Archivo inicial de prueba de la aplicación. |

## Directorios vacíos

Se utilizan archivos .gitkeep para mantener los directorios vacíos en el repositorio, ya que Git no realiza el seguimiento de carpetas vacías.

Estos archivos podrán eliminarse cuando se incorpore contenido a los directorios correspondientes.

## Herramientas de organización de GitHub

- Issues: gestión y seguimiento de tareas.
- Labels: clasificación de tareas.
- Milestones: agrupación de tareas por entregas.
- Pull Requests: revisión e integración de cambios.
- Wiki: documentación técnica colaborativa.
- Projects: organización visual de las tareas, pendiente de configuración.

## Estado actual

La estructura inicial se encuentra integrada en la rama `develop`.

El entorno Docker está configurado con PHP, Apache, MariaDB 10.11 y phpMyAdmin.

Se han incorporado los recursos de Bootstrap, el script SQL de creación de la base de datos y los diagramas de casos de uso, entidad-relación, clases y despliegue.

## Tareas relacionadas

- [Issue #2 - Revisar la estructura inicial del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/2)
- [Pull Request #1 - Estructura inicial](https://github.com/GretaPennini/portal-veterinario/pull/1)