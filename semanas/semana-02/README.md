# Semana 2: Linux para bases de datos

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Lo esencial de Linux que necesita un DBA: archivos, permisos, servicios y recursos del servidor.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-2

## Objetivos

- Moverse por el sistema de archivos de Linux desde la terminal.
- Administrar permisos, usuarios y servicios con `systemctl`.
- Revisar memoria, disco y procesos del servidor.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | ¿Por qué los servidores de bases de datos suelen correr en Linux? |
| 35 min | Estructura de directorios, comandos básicos, sudo |
| 55 min | Laboratorio: terminal simulada |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | Permisos (chmod, chown), servicios (systemctl), recursos (free, df, top) |
| 60 min | Instalar Ubuntu Server en la máquina virtual |
| 15 min | Quiz |

## Explicación

### Directorios clave

`/etc`: configuración. `/var`: datos variables y logs. `/opt`: software adicional (SQL Server se instala en `/opt/mssql` y sus datos en `/var/opt/mssql`). `/home`: usuarios.

### Comandos básicos

`pwd`, `ls -l`, `cd`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `tail -f` (seguir un log), `nano`. `sudo` ejecuta como administrador.

### Permisos

Cada archivo tiene dueño, grupo y permisos de lectura, escritura y ejecución: `rwxr-x---`. Los archivos de datos de SQL Server pertenecen al usuario `mssql`.

### Servicios y recursos

`systemctl status|start|stop|restart mssql-server`. Recursos: `free -h` (memoria), `df -h` (disco), `top` o `htop` (procesos).

## Código de ejemplo

```bash
# Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# Revisar recursos del servidor
free -h          # memoria
df -h            # espacio en disco
top              # procesos (q para salir)

# Carpeta para respaldos con dueño mssql
sudo mkdir -p /var/opt/mssql/backup
sudo chown mssql:mssql /var/opt/mssql/backup
sudo chmod 750 /var/opt/mssql/backup

# Estado del servicio de SQL Server
systemctl status mssql-server

# Últimas líneas del log de errores del motor
sudo tail -n 30 /var/opt/mssql/log/errorlog
```

## Taller en clase

1. Completa el reto guiado de la terminal simulada.
2. Instala Ubuntu Server 24.04 en VirtualBox y toma capturas de cada paso.
3. Crea un usuario `dba`, dale permisos de sudo y crea la carpeta de respaldos con los permisos correctos.
4. Escribe un archivo con los comandos que más usarás como DBA y su descripción.

## Reto de la semana

Escribe un script de bash que muestre en una sola salida: fecha, memoria libre, espacio en disco y estado del servicio de SQL Server.

## Evidencia de aprendizaje

Capturas de la instalación de Ubuntu Server y del taller de comandos.

## Lectura

Documentación de Ubuntu Server y guía de SQL Server en Linux (Microsoft Learn).

## Videos y recursos

- [SQL Server en Linux (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/linux/sql-server-linux-overview)
- [Ubuntu Server: guía oficial](https://ubuntu.com/server/docs)
- [Buscar en YouTube: comandos basicos linux terminal ubuntu server](https://www.youtube.com/results?search_query=comandos+basicos+linux+terminal+ubuntu+server)
