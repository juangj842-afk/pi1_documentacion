# Nextcloud con PostgreSQL

## 1. Descripción del proyecto

Este proyecto tiene como objetivo disponer de una
plataforma de almacenamiento y gestión de archivos
en la nube mediante Nextcloud.

La infraestructura se aloja en un servidor VPS
denominado sauron, utilizando Debian 13 como sistema
operativo y Docker Compose para gestionar los servicios.

Nextcloud utiliza PostgreSQL como sistema gestor
de bases de datos.

## 2. Objetivos

- Centralizar el almacenamiento de archivos.
- Facilitar el acceso remoto a la información.
- Gestionar usuarios y permisos.
- Garantizar la persistencia de los datos.
- Facilitar el despliegue mediante contenedores.
- Mantener una documentación técnica organizada.

## 3. Tecnologías utilizadas

| Tecnología | Finalidad |
| --- | --- |
| Debian 13 | Sistema operativo del servidor |
| Docker | Virtualización mediante contenedores |
| Docker Compose | Gestión de servicios |
| Nextcloud | Plataforma de almacenamiento |
| PostgreSQL | Sistema gestor de bases de datos |
| GitHub | Control de versiones |
| Markdown | Documentación técnica |
| GitBook | Publicación de documentación |
| Mermaid | Diagramas como código |

## 4. Documentación del proyecto

- [Arquitectura técnica](architecture.md)
- [Guía de despliegue](deployment.md)
- [Manual de usuario](user_manual.md)

## 5. Repositorio de referencia

https://github.com/docker/awesome-compose

## 6. Estado del proyecto

Documentación en desarrollo, pendiente de
validación completa de la infraestructura.

## 7. Guía de documentación según el perfil

La documentación está organizada para facilitar
el acceso a la información según las necesidades
de cada perfil profesional.

| Perfil | Documentación recomendada |
| --- | --- |
| Administrador de sistemas | [Arquitectura](architecture.md) y [Despliegue](deployment.md) |
| Desarrollador | [Arquitectura](architecture.md) y [Despliegue](deployment.md) |
| Usuario final | [Manual de usuario](user_manual.md) |
| Evaluador | Documentación completa |

### Administrador de sistemas

Debe consultar los requisitos previos,
la configuración de los servicios, las redes,
el almacenamiento y los procedimientos
de verificación y mantenimiento.

### Desarrollador

Debe comprender la arquitectura del sistema,
las dependencias y el flujo de comunicación
entre los diferentes componentes.

### Usuario final

Puede utilizar el manual de usuario sin
necesitar conocimientos de Docker, Linux
o PostgreSQL.

### Evaluador

Puede consultar la documentación completa
para comprobar el funcionamiento, la organización
y la reproducibilidad del proyecto.
