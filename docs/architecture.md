# Arquitectura del sistema

## 1. Infraestructura

El proyecto se aloja en un servidor VPS denominado
sauron, con Debian 13 como sistema operativo.

Docker permite ejecutar los servicios de forma
aislada, mientras que Docker Compose centraliza
la configuración de los contenedores.

## 2. Componentes

### Nextcloud

Aplicación web que permite almacenar, compartir
y gestionar archivos de forma centralizada.

### PostgreSQL

Sistema gestor de bases de datos relacional que
almacena información relacionada con usuarios,
configuración y metadatos de la aplicación.

### Docker Engine

Motor responsable de gestionar los contenedores,
las imágenes, las redes y los volúmenes.

## 3. Diagrama de arquitectura

```mermaid
flowchart TD
    U[Usuario] -->|HTTP o HTTPS| NC

    subgraph VPS["VPS sauron - Debian 13"]
        subgraph Docker["Docker Engine"]
            subgraph Red["Red interna Docker"]
                NC[Nextcloud]
                DB[(PostgreSQL)]
                NC -->|TCP 5432 por defecto| DB
            end

            NC --> V1[(Datos Nextcloud)]
            DB --> V2[(Datos PostgreSQL)]
        end
    end
```

## 4. Comunicación entre servicios

Nextcloud recibe las peticiones del navegador web.

Cuando necesita consultar o almacenar información,
se comunica con PostgreSQL mediante la red Docker.

PostgreSQL utiliza normalmente el puerto TCP 5432.

No es necesario publicar el puerto de PostgreSQL
en Internet para que ambos servicios se comuniquen.

## 5. Persistencia de datos

La configuración debe incluir almacenamiento
persistente para evitar la pérdida de datos al
recrear los contenedores.

Nextcloud conserva los archivos y la configuración
de la aplicación.

PostgreSQL conserva los datos de la base de datos.

## 6. Seguridad

- Aislamiento de servicios mediante Docker.
- Protección de las credenciales.
- Restricción de puertos publicados.
- Acceso mediante HTTPS cuando esté configurado.
- Copias de seguridad de los datos persistentes.
- Actualización controlada de los servicios.

## 7. Inventario técnico pendiente de validación

- Versiones exactas de las imágenes.
- Nombres de los contenedores.
- Nombres de las redes Docker.
- Nombres y rutas de los volúmenes.
- Puerto de acceso web.
- Dominio y proxy inverso, si están configurados.

## 8. Flujo de comunicación

El siguiente diagrama representa el flujo lógico
de una petición de consulta de archivos realizada
por un usuario de Nextcloud autenticado.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant N as Nextcloud
    participant P as PostgreSQL
    participant V as Almacenamiento persistente

    U->>N: Solicitud de archivos
    N->>N: Comprobar sesión y permisos
    N->>P: Consultar metadatos
    P-->>N: Devolver información
    N->>V: Consultar archivos
    V-->>N: Información disponible
    N-->>U: Mostrar archivos
```

Nextcloud actúa como intermediario entre el usuario,
la base de datos y el almacenamiento persistente.

El usuario no necesita acceder directamente
a PostgreSQL ni al sistema de archivos del servidor.

[Volver al inicio](README.md)
