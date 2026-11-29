## Repositorio del proyecto

El código fuente del proyecto se encuentra alojado en GitHub:

https://github.com/GretaPennini/portal-veterinario

## Organización de las ramas

| Rama | Finalidad |
| --- | --- |
| main | Versiones estables del proyecto. |
| develop | Integración de los cambios realizados durante el desarrollo. |
| feature/estructura-inicial | Preparación de la estructura inicial. |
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
├── docs/
├── public/
│   └── assets/
│       ├── css/
│       ├── js/
│       └── img/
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
| docs | Documentación técnica y diagramas. |
| public | Archivos de acceso público. |
| public/assets | Hojas de estilo, JavaScript e imágenes. |
| tests | Pruebas de la aplicación. |

## Archivos principales

| Archivo | Finalidad |
| --- | --- |
| README.md | Presentación e información general del proyecto. |
| CONTRIBUTING.md | Normas de colaboración en el repositorio. |
| CHANGELOG.md | Registro de cambios del proyecto. |
| .gitignore | Exclusión de archivos del control de versiones. |
| .dockerignore | Exclusión de archivos durante la construcción de imágenes Docker. |
| .env.example | Plantilla de variables de entorno. |
| Dockerfile | Instrucciones para construir la imagen Docker. |
| docker-compose.yml | Configuración de los servicios del entorno. |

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

La estructura inicial se encuentra pendiente de revisión y aprobación por el equipo antes de integrarse en `develop`.

Los archivos de configuración de Docker se han creado, pero permanecen vacíos hasta que se decidan las tecnologías y la arquitectura definitivas.

## Tareas relacionadas

- [Issue #2 - Revisar la estructura inicial del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/2)
- [Pull Request #1 - Estructura inicial](https://github.com/GretaPennini/portal-veterinario/pull/1)