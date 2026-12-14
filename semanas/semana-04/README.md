# Semana 4: Instalación de SQL Server e instancias

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Instalar SQL Server en Linux, configurarlo y conectarse. Entrega de la fase 1 del proyecto.

**Fase 1 del proyecto (10 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-4

## Objetivos

- Instalar y configurar SQL Server en Ubuntu Server.
- Conectarse con sqlcmd y con una herramienta gráfica.
- Entregar y sustentar la fase 1 del proyecto.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Requisitos de hardware y software |
| 80 min | Instalación guiada de SQL Server en la máquina virtual |
| 25 min | Conexión con sqlcmd y con SSMS o Azure Data Studio |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 20 min | Organización de equipos |
| 80 min | Entrega y sustentación de la fase 1 |
| 20 min | Retroalimentación |

## Explicación

### Instalación en Linux

Se agrega el repositorio de Microsoft, se instala el paquete `mssql-server` y se ejecuta `mssql-conf setup` para elegir la edición y la contraseña del usuario `sa`.

### Configuración

`mssql-conf` permite cambiar el puerto (1433 por defecto), la memoria máxima, la carpeta de datos y de respaldos. Recuerda abrir el puerto en el firewall solo para las IP necesarias.

### Conectarse

`sqlcmd -S localhost -U sa` desde la terminal. Desde Windows, SQL Server Management Studio o Azure Data Studio con la IP de la máquina virtual.

### Buenas prácticas

No uses `sa` para el trabajo diario: crea un login propio. Separa los archivos de datos, log y respaldos en discos distintos cuando sea posible.

## Instalación de SQL Server en Ubuntu (resumen)

Sigue la guía oficial de Microsoft para la versión exacta de tu Ubuntu.

```bash
# 1. Clave y repositorio de Microsoft (ver guía oficial)
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg

# 2. Instalar el motor
sudo apt update
sudo apt install -y mssql-server

# 3. Configurar edición y contraseña de sa
sudo /opt/mssql/bin/mssql-conf setup

# 4. Verificar el servicio
systemctl status mssql-server --no-pager

# 5. Herramientas de línea de comandos y conexión
sudo apt install -y mssql-tools18 unixodbc-dev
sqlcmd -S localhost -U sa -C -Q "SELECT @@VERSION"
```

## Taller en clase

1. Instala SQL Server en tu máquina virtual y toma capturas de cada paso.
2. Conéctate con sqlcmd y ejecuta `SELECT @@VERSION`.
3. Conéctate desde Windows con SSMS o Azure Data Studio.
4. Cambia con `mssql-conf` la carpeta por defecto de los respaldos.

## Reto de la semana

Instala una segunda instancia con Docker (`mcr.microsoft.com/mssql/server`) en otro puerto y conéctate a las dos.

## Evidencia de aprendizaje

Entrega y sustentación de la fase 1 del proyecto (10 %).

## Lectura

Guía de inicio rápido: instalar SQL Server en Ubuntu (Microsoft Learn).

## Videos y recursos

- [Inicio rápido: SQL Server en Ubuntu](https://learn.microsoft.com/es-es/sql/linux/quickstart-install-connect-ubuntu)
- [Configurar con mssql-conf](https://learn.microsoft.com/es-es/sql/linux/sql-server-linux-configure-mssql-conf)
- [Buscar en YouTube: instalar sql server en ubuntu server](https://www.youtube.com/results?search_query=instalar+sql+server+en+ubuntu+server)
