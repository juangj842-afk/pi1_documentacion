# Manual de usuario de Nextcloud

## 1. Introducción

Nextcloud es una plataforma de almacenamiento
de archivos que permite acceder a la información
desde diferentes dispositivos mediante Internet.

## 2. Acceso a la plataforma

1. Abrir un navegador web.
2. Introducir la URL del servicio.
3. Introducir el nombre de usuario.
4. Introducir la contraseña.
5. Pulsar el botón de inicio de sesión.

## 3. Subir archivos

1. Acceder al apartado Archivos.
2. Seleccionar el botón de creación o subida.
3. Elegir el archivo desde el equipo.
4. Esperar a que termine la transferencia.

## 4. Crear carpetas

1. Acceder al directorio deseado.
2. Seleccionar la opción de crear una carpeta.
3. Introducir un nombre.
4. Confirmar la creación.

## 5. Descargar archivos

1. Localizar el archivo deseado.
2. Abrir su menú de opciones.
3. Seleccionar Descargar.

## 6. Compartir archivos

1. Seleccionar un archivo o carpeta.
2. Abrir las opciones para compartir.
3. Seleccionar el usuario o método de acceso.
4. Configurar los permisos correspondientes.

## 7. Cerrar sesión

1. Acceder al menú del perfil.
2. Seleccionar Cerrar sesión.

## 8. Resolución de problemas

| Problema | Posible causa | Solución |
| --- | --- | --- |
| No carga la web | Servicio detenido | Avisar al administrador |
| Error al iniciar sesión | Credenciales incorrectas | Revisar usuario y contraseña |
| No permite subir archivos | Falta de espacio o cuota | Consultar almacenamiento |
| Error interno | Problema de aplicación o base de datos | Revisar registros |
| Acceso denegado | Permisos insuficientes | Solicitar permisos |

## 9. Comprobaciones del administrador

Consultar el estado del stack:

```bash
docker compose ps -a
```

Consultar los registros:

```bash
docker compose logs --tail=50
```

Consultar el espacio disponible:

```bash
df -h
```

## 10. Buenas prácticas

- Utilizar contraseñas robustas.
- No compartir credenciales.
- Cerrar sesión en equipos compartidos.
- Evitar enlaces públicos innecesarios.
- Comunicar las incidencias al administrador.

[Volver al inicio](README.md)
