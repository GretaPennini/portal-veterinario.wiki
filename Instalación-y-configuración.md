## Requisitos previos

- Git.
- Editor de código.
- Acceso al repositorio de GitHub.
- Docker y Docker Compose.

## Clonar el repositorio

```
git clone https://github.com/GretaPennini/portal-veterinario.git
cd portal-veterinario
git switch develop
```

## Actualizar el repositorio local

```
git pull --ff-only origin develop
```

## Variables de entorno

El archivo .env.example servirá como plantilla para configurar las variables de entorno necesarias.

Para crear el archivo de configuración local:

```
cp .env.example .env
```

Se deberán configurar las variables correspondientes a la base de datos.

El archivo .env no deberá subirse al repositorio, ya que podrá contener información confidencial.

## Configuración de Docker

El entorno Docker se encuentra configurado mediante los siguientes archivos:

- `docker/Dockerfile`
- `docker/php.ini`
- `docker-compose.yml`
- `.dockerignore`
- `.env.example`

El entorno está compuesto por tres servicios:

| **Servicio** | **Finalidad** |
|---|---|
| web | Servidor Apache con PHP. |
| db | Servidor de base de datos MariaDB 10.11. |
| phpmyadmin | Administración de la base de datos. |

## Instalación de dependencias

Los recursos de Bootstrap se encuentran incorporados en el directorio `public/assets/`.

Las dependencias adicionales se definirán durante el desarrollo de la aplicación.

## Configuración de la base de datos

La base de datos se configura mediante las variables de entorno definidas en el archivo `.env`.

El script de creación se encuentra en:

`database/creacion_base_datos.sql`

Docker ejecutará automáticamente el script durante la inicialización de la base de datos, siempre que el volumen de datos no haya sido inicializado previamente.

Los datos se almacenarán en el volumen persistente `db_data`.

## Puesta en marcha de la aplicación

Desde el directorio raíz del proyecto, ejecutar:

```
docker compose up -d --build
```

Para comprobar el estado de los contenedores:

```
docker compose ps
```
### Servicios disponibles

| **Servicio** | **Dirección** |
|---|---|
| Aplicación web | http://localhost:8100 |
| phpMyAdmin | http://localhost:8101 |
| MariaDB | localhost:3307 |

Para detener el entorno:

```
docker compose down
```
## Estado actual

El entorno de desarrollo se encuentra configurado mediante Docker y Docker Compose.

Se dispone de un archivo `public/index.php` de prueba para comprobar la conexión a la base de datos.

La configuración de HTTPS y las funcionalidades definitivas de la aplicación quedan pendientes para las siguientes fases.

## Tareas relacionadas

- [Issue #3 - Definir las tecnologías del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/3)
- [Issue #4 - Definir la arquitectura del proyecto](https://github.com/GretaPennini/portal-veterinario/issues/4)
- [Issue #6 - Crear el script SQL de la base de datos](https://github.com/GretaPennini/portal-veterinario/issues/6)