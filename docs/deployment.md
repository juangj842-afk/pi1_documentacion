# Guía de despliegue

## 1. Requisitos previos

- Servidor Debian 13.
- Acceso SSH al servidor.
- Usuario con permisos de administración.
- Docker Engine instalado.
- Docker Compose instalado.
- Conectividad a Internet.
- Espacio de almacenamiento suficiente.

## 2. Acceso al servidor

Desde el equipo cliente:

```bash
ssh USUARIO@IP_SERVIDOR
```

## 3. Comprobación de dependencias

```bash
docker --version
docker compose version
sudo systemctl is-active docker
```

El servicio Docker debe encontrarse activo.

Si Docker no está instalado, consultar:

https://docs.docker.com/engine/install/debian/

## 4. Preparación del directorio

```bash
mkdir -p ~/stacks/nextcloud-postgresql
cd ~/stacks/nextcloud-postgresql
```

## 5. Archivo Compose

El archivo compose.yaml debe definir los servicios
Nextcloud y PostgreSQL, sus redes, variables de
entorno y almacenamiento persistente.

Se utilizará una copia saneada de la configuración
real del proyecto.

Consultar el ejemplo de referencia:

https://github.com/docker/awesome-compose/tree/master/nextcloud-postgres

## 6. Variables de entorno

Las credenciales deben almacenarse fuera del
repositorio público.

Las principales variables utilizadas habitualmente
por PostgreSQL y Nextcloud son:

| Variable | Finalidad |
| --- | --- |
| POSTGRES_DB | Nombre de la base de datos |
| POSTGRES_USER | Usuario de la base de datos |
| POSTGRES_PASSWORD | Contraseña de la base de datos |
| POSTGRES_HOST | Servidor PostgreSQL para Nextcloud |

La configuración concreta debe coincidir con
el archivo Compose utilizado.

## 7. Validación de la configuración

Desde el directorio del stack:

```bash
docker compose config --quiet
```

Si no aparecen errores y el código de salida es 0,
la configuración Compose es válida.

## 8. Descarga de imágenes

```bash
docker compose pull
```

## 9. Despliegue de servicios

```bash
docker compose up -d
```

La opción -d permite ejecutar los servicios
en segundo plano.

## 10. Comprobación de contenedores

```bash
docker compose ps -a
```

Los servicios deben permanecer en ejecución.

## 11. Consulta de registros

```bash
docker compose logs --tail=50
```

Permite detectar posibles errores de configuración,
conectividad o inicialización.

## 12. Acceso a Nextcloud

Consultar el puerto publicado:

```bash
docker compose ps
```

Acceder mediante el navegador utilizando
la dirección y el puerto configurados.

Si el servicio está publicado mediante un proxy
inverso HTTPS, utilizar el dominio correspondiente.

## 13. Gestión del stack

Detener temporalmente los servicios:

```bash
docker compose stop
```

Iniciar los servicios detenidos:

```bash
docker compose start
```

## 14. Precauciones

No utilizar docker compose down -v sin comprobar
previamente qué volúmenes serán eliminados.

Realizar copias de seguridad antes de modificar
las versiones de Nextcloud o PostgreSQL.

No almacenar contraseñas reales en GitHub.

## 15. Validación pendiente

Incorporar el archivo Compose real saneado,
las versiones exactas, las variables necesarias
y las comprobaciones realizadas en el servidor.

## 16. Verificaciones técnicas

### Comprobar el servicio Docker

```bash
sudo systemctl is-active docker
```

Resultado esperado: active.

### Validar la configuración Compose

```bash
docker compose config --quiet
```

Resultado esperado: ejecución sin errores.

### Comprobar los contenedores

```bash
docker compose ps -a
```

Los servicios deben permanecer en ejecución.

### Consultar las imágenes utilizadas

```bash
docker compose config --images
```

Permite identificar las imágenes definidas
en el archivo Compose.

### Consultar los registros

```bash
docker compose logs --tail=50
```

Permite identificar errores relacionados con
la aplicación y la base de datos.

### Comprobar el almacenamiento

```bash
df -h
docker system df
```

Permite identificar el espacio disponible
y el almacenamiento utilizado por Docker.

### Criterio de aceptación

El despliegue se considera operativo cuando
Nextcloud es accesible, permite iniciar sesión
y realizar operaciones con archivos, mientras
PostgreSQL permanece disponible.

### Estado de la validación

Pendiente de incorporar los resultados reales
obtenidos durante las pruebas en sauron.

[Volver al inicio](README.md)
