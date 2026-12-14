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

## ¿Dónde se usa esto?

- **Servidores en la nube:** La mayoría de servidores de bases de datos en AWS, Azure y Google Cloud corren Linux: el DBA debe moverse en la terminal.
- **Contenedores:** Docker, muy usado para bases de datos, nació en Linux.

## Material de clase

- [SQL Server 2022 en entornos Linux](../../material/semana-02/sql-server-en-linux.pdf) (PDF, 1.5 MB)
- [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads) (enlace oficial)
- [Descargar Ubuntu Server LTS](https://ubuntu.com/download/server) (enlace oficial)

## Explicación

### Directorios clave

`/etc`: configuración. `/var`: datos variables y logs. `/opt`: software adicional (SQL Server se instala en `/opt/mssql` y sus datos en `/var/opt/mssql`). `/home`: usuarios.

### Comandos básicos

`pwd`, `ls -l`, `cd`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `tail -f` (seguir un log), `nano`. `sudo` ejecuta como administrador.

### Permisos

Cada archivo tiene dueño, grupo y permisos de lectura, escritura y ejecución: `rwxr-x---`. Los archivos de datos de SQL Server pertenecen al usuario `mssql`.

### Servicios y recursos

`systemctl status|start|stop|restart mssql-server`. Recursos: `free -h` (memoria), `df -h` (disco), `top` o `htop` (procesos).

## Diagrama: Árbol de directorios importante para el DBA

```mermaid
flowchart TD
  R["/"] --> E["/etc: configuración"]
  R --> V["/var"]
  R --> O["/opt"]
  R --> H["/home: usuarios"]
  V --> VL["/var/log: logs del sistema"]
  V --> VO["/var/opt/mssql"]
  VO --> D["data: .mdf y .ldf"]
  VO --> L["log: errorlog"]
  VO --> B["backup: respaldos"]
  O --> OM["/opt/mssql: binarios del motor"]
```

## Diagrama: Permisos rwx

```mermaid
flowchart LR
  P["-rwxr-x---"] --> U["dueño: rwx = 7"]
  P --> G["grupo: r-x = 5"]
  P --> O["otros: --- = 0"]
  U --> N["chmod 750"]
```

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

## Ejemplos resueltos

### Ejemplo 1: Diagnóstico rápido del servidor

Comandos que un DBA ejecuta al iniciar el turno.

```bash
# ¿Cuánto lleva encendido y cuál es la carga?
uptime
# Memoria y disco
free -h
df -h /var/opt/mssql
# ¿Está vivo el motor?
systemctl is-active mssql-server
# Últimos errores del motor
sudo tail -n 20 /var/opt/mssql/log/errorlog
# Procesos que más memoria consumen
ps aux --sort=-%mem | head -5
```

Salida / resultado:

```text
 08:00:01 up 12 days, load average: 0.35
Mem: 7.7Gi total, 2.1Gi free
/dev/sda2  40G  21G  19G  53% /
active
```

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué hace cada comando: pwd, ls -l, cd .., mkdir respaldos, rm archivo?

<details><summary>Ver solución</summary>

Muestra la carpeta actual; lista con detalles; sube un nivel; crea la carpeta; borra el archivo.

</details>

2. ¿Qué permisos da chmod 640 a un archivo?

<details><summary>Ver solución</summary>

Dueño lectura y escritura, grupo lectura, otros nada.

</details>

3. ¿Cómo ves las últimas 50 líneas de un log y lo sigues en vivo?

<details><summary>Ver solución</summary>

`tail -n 50 -f archivo.log`

</details>

### Intermedio

4. Crea el usuario dba, agrégalo al grupo sudo y cámbiate a él.

<details><summary>Ver solución</summary>

```bash
sudo adduser dba
sudo usermod -aG sudo dba
su - dba
```

</details>

5. Crea /var/opt/mssql/backup con dueño mssql y permisos 750.

<details><summary>Ver solución</summary>

```bash
sudo mkdir -p /var/opt/mssql/backup
sudo chown mssql:mssql /var/opt/mssql/backup
sudo chmod 750 /var/opt/mssql/backup
```

</details>

6. Busca en el errorlog las líneas que contengan “Error”.

<details><summary>Ver solución</summary>

`sudo grep -i "error" /var/opt/mssql/log/errorlog`

</details>

### Avanzado

7. Script que avise si el disco supera el 80 %.

<details><summary>Ver solución</summary>

```bash
#!/bin/bash
uso=$(df --output=pcent /var/opt/mssql | tail -1 | tr -dc '0-9')
if [ "$uso" -gt 80 ]; then echo "ALERTA: disco al $uso %"; else echo "Disco OK ($uso %)"; fi
```

</details>

8. Programa con cron la ejecución del script anterior cada hora.

<details><summary>Ver solución</summary>

`crontab -e` y agrega `0 * * * * /home/dba/disco.sh >> /home/dba/disco.log`.

</details>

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
- [Buscar en YouTube: comandos linux basicos para principiantes](https://www.youtube.com/results?search_query=comandos+linux+basicos+para+principiantes)
- [Buscar en YouTube: permisos linux chmod chown](https://www.youtube.com/results?search_query=permisos+linux+chmod+chown)
