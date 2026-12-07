## Propuesta de arquitectura

La estructura inicial del repositorio se ha organizado tomando como referencia el patrón MVC (Modelo-Vista-Controlador).

Para su desarrollo se han seleccionado PHP, MariaDB y PDO, junto con HTML5, CSS3, JavaScript y Bootstrap para la interfaz. Se prevé incorporar Laravel como Framework backend durante la fase de desarrollo.

## Componentes previstos

| Componente | Responsabilidad |
| --- | --- |
| Frontend | Interfaz e interacción con los usuarios. |
| Backend | Lógica de negocio y procesamiento de peticiones. |
| Base de datos | Almacenamiento y gestión de la información. |

## Organización MVC

- Modelo: gestión de los datos y comunicación con la base de datos.
- Vista: presentación de la información al usuario.
- Controlador: procesamiento de peticiones y coordinación entre modelos y vistas.

## Diagrama de arquitectura

Pendiente de elaboración

## Documentación pendiente

- Identificar los componentes de la aplicación.
- Definir la comunicación entre los componentes.
- Organizar los módulos y sus responsabilidades.
- Elaborar el diagrama de arquitectura.
- Justificar las decisiones adoptadas.
- Incorporar Laravel y adaptar la estructura inicial del proyecto al framework.
- Validar la arquitectura con el equipo.

## Estado actual 

Se ha preparado la estructura de directorios siguiendo el patrón MVC y se han seleccionado las tecnologías del proyecto.

El entorno de desarrollo está configurado mediante Docker, con servicios de PHP, Apache, MariaDB y phpMyAdmin.

La implementación de la arquitectura se realizará durante las siguientes fases del desarrollo.

## Tareas relacionadas

- [Issue #2 - Revisar la estructura inicial del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/2)
- [Issue #3 - Definir las tecnologías del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/3)
- [Issue #4 - Definir la arquitectura del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/4)