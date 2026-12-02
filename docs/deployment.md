# Guía de despliegue

## 1. Objetivo

Desplegar Nextcloud y PostgreSQL mediante Docker
Compose utilizando los archivos disponibles en
el repositorio GitHub del proyecto.

## 2. Requisitos previos

- Servidor Debian 13.
- Acceso SSH.
- Git instalado.
- Docker Engine instalado.
- Docker Compose instalado.
- Usuario con permisos para gestionar Docker.
- Conectividad a Internet.
- Espacio de almacenamiento suficiente.
- Puerto TCP 8082 disponible.

Instalación de Docker:

https://docs.docker.com/engine/install/debian/

## 3. Comprobar las dependencias

```bash
git --version
docker --version
docker compose version
sudo systemctl is-active docker
```

## 4. Clonar el repositorio

```bash
mkdir -p ~/stacks
cd ~/stacks
git clone URL_REAL_DEL_REPOSITORIO
cd pi1-documentacion
```

## 5. Configurar las variables de entorno

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

Definir contraseñas seguras para DB_PASSWORD
y ADMIN_PASSWORD.

| Variable | Finalidad | Valor predeterminado |
| --- | --- | --- |
| POSTGRES_VERSION | Imagen PostgreSQL | 17 |
| NEXTCLOUD_VERSION | Imagen Nextcloud | stable-apache |
| DB_NAME | Base de datos | nextcloud |
| DB_USER | Usuario PostgreSQL | nextcloud |
| DB_PASSWORD | Contraseña PostgreSQL | Obligatoria |
| ADMIN_USER | Administrador Nextcloud | admin |
| ADMIN_PASSWORD | Contraseña administrador | Obligatoria |
| NEXTCLOUD_BIND_IP | Dirección de escucha | 127.0.0.1 |
| NEXTCLOUD_PORT | Puerto publicado | 8082 |
| NEXTCLOUD_TRUSTED_DOMAINS | Dominios permitidos | localhost 127.0.0.1 |

Comprobar que Git ignora las credenciales:

```bash
git check-ignore .env
```

No publicar el archivo .env en GitHub.

## 6. Validar Docker Compose

```bash
docker compose config --quiet
docker compose config --services
```

Comprobar la disponibilidad del puerto:

```bash
sudo ss -ltnp 'sport = :8082'
```

## 7. Descargar las imágenes

```bash
docker compose pull --quiet
```

## 8. Desplegar los servicios

```bash
docker compose up -d
docker compose ps -a
```

PostgreSQL debe alcanzar el estado healthy antes
del arranque de Nextcloud.

## 9. Verificar PostgreSQL

```bash
docker compose exec db pg_isready -U nextcloud -d nextcloud
```

Resultado esperado: accepting connections.

Si se han personalizado DB_USER y DB_NAME,
utilizar los valores correspondientes.

## 10. Verificar Nextcloud

```bash
docker compose exec -u www-data nextcloud php /var/www/html/occ status
```

Resultados esperados:

- installed: true
- maintenance: false
- needsDbUpgrade: false

## 11. Verificar el servidor web

```bash
curl -I http://127.0.0.1:8082
```

Resultado esperado: respuesta HTTP 200 o
redirección válida 3xx.

## 12. Acceso remoto mediante SSH

Desde el equipo cliente Windows:

```powershell
ssh -N -L 8082:127.0.0.1:8082 USUARIO@IP_SERVIDOR
```

Acceder mediante el navegador a:

http://localhost:8082

Introducir las credenciales establecidas
en las variables ADMIN_USER y ADMIN_PASSWORD.

## 13. Verificar el almacenamiento persistente

```bash
docker volume ls --filter label=com.docker.compose.project=nextcloud-postgresql
```

El proyecto utiliza dos volúmenes persistentes:

- postgres_data
- nextcloud_data

Para comprobar la persistencia en un entorno
de pruebas, subir un archivo a Nextcloud y
recrear los contenedores:

```bash
docker compose down
docker compose up -d
```

Comprobar que el archivo continúa disponible.

No utilizar docker compose down -v, ya que
eliminaría también los volúmenes del proyecto.

## 14. Verificar la red Docker

```bash
docker network inspect nextcloud-postgresql_nextcloud_net
```

Los dos contenedores deben estar conectados
a la red interna nextcloud_net.

## 15. Resolución de incidencias

Consultar el estado de los servicios:

```bash
docker compose ps -a
```

Consultar los registros:

```bash
docker compose logs --tail=50
```

Consultar el almacenamiento disponible:

```bash
df -h
docker system df
```

## 16. Gestión de los servicios

Detener temporalmente los contenedores:

```bash
docker compose stop
```

Volver a iniciarlos:

```bash
docker compose start
```

Eliminar los contenedores conservando
los volúmenes:

```bash
docker compose down
```

## 17. Criterios de aceptación

El despliegue se considera satisfactorio cuando:

- PostgreSQL acepta conexiones.
- Nextcloud se encuentra instalado.
- Los contenedores permanecen en ejecución.
- La interfaz web es accesible mediante SSH.
- El usuario puede iniciar sesión.
- Se pueden subir y descargar archivos.
- Los datos persisten al recrear los contenedores.

## 18. Limitaciones y precauciones

Las etiquetas de las imágenes pueden recibir
actualizaciones con el tiempo.

Para conseguir una reproducibilidad estricta,
se recomienda fijar las versiones exactas
o los digests de las imágenes verificadas.

Las credenciales de una instalación existente
no se modifican simplemente cambiando el .env.

Realizar copias de seguridad antes de efectuar
actualizaciones o cambios en producción.

## 19. Estado de validación

Pendiente de registrar los resultados reales
del despliegue en un entorno independiente.

[Volver al inicio](README.md)
