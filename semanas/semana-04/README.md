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

## ¿Dónde se usa esto?

- **Instalar bien desde el inicio:** Una instancia instalada con la configuración por defecto (memoria sin límite, datos y log en el mismo disco, contraseña débil) es la causa de muchos incidentes.
- **Docker para practicar:** Muchos equipos levantan SQL Server en un contenedor en segundos para pruebas.

## Material de clase

- [Laboratorio: SQL Server sobre Ubuntu Server en VirtualBox](../../material/semana-04/laboratorio-sql-server-linux.pdf) (PDF, 4.5 MB)
- [Manual de instalación de SQL Server en Windows](../../material/semana-04/manual-instalacion-windows.pdf) (PDF, 0.1 MB)
- [Guía oficial: instalar SQL Server en Ubuntu](https://learn.microsoft.com/es-es/sql/linux/quickstart-install-connect-ubuntu) (enlace oficial)
- [Descargar SQL Server (edición Developer o Express)](https://www.microsoft.com/es-es/sql-server/sql-server-downloads) (enlace oficial)
- [Descargar SQL Server Management Studio (SSMS)](https://learn.microsoft.com/es-es/ssms/install/install) (enlace oficial)
- [Extensión de SQL Server para Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) (enlace oficial)
- [SQL Server en Docker (guía oficial)](https://learn.microsoft.com/es-es/sql/linux/quickstart-install-connect-docker) (enlace oficial)

## Explicación

### Instalación en Linux

Se agrega el repositorio de Microsoft, se instala el paquete `mssql-server` y se ejecuta `mssql-conf setup` para elegir la edición y la contraseña del usuario `sa`.

### Configuración

`mssql-conf` permite cambiar el puerto (1433 por defecto), la memoria máxima, la carpeta de datos y de respaldos. Recuerda abrir el puerto en el firewall solo para las IP necesarias.

### Conectarse

`sqlcmd -S localhost -U sa` desde la terminal. Desde Windows, SQL Server Management Studio o Azure Data Studio con la IP de la máquina virtual.

### Buenas prácticas

No uses `sa` para el trabajo diario: crea un login propio. Separa los archivos de datos, log y respaldos en discos distintos cuando sea posible.

## Diagrama: Pasos de la instalación en Ubuntu

```mermaid
flowchart TD
  A["Actualizar el sistema"] --> B["Agregar la llave y el repositorio de Microsoft"]
  B --> C["apt install mssql-server"]
  C --> D["mssql-conf setup: edición y contraseña de sa"]
  D --> E["Verificar el servicio con systemctl"]
  E --> F["Instalar mssql-tools18"]
  F --> G["Conectarse con sqlcmd"]
  G --> H["Crear un login propio y dejar de usar sa"]
```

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

## Ejemplos resueltos

### Ejemplo 1: Configuración posterior a la instalación

Ajustes recomendados con mssql-conf y T-SQL.

```bash
# Límite de memoria del motor (MB) para dejar memoria al sistema
sudo /opt/mssql/bin/mssql-conf set memory.memorylimitmb 3072
# Carpeta por defecto de respaldos
sudo /opt/mssql/bin/mssql-conf set filelocation.defaultbackupdir /var/opt/mssql/backup
sudo systemctl restart mssql-server

# Firewall: solo la red del laboratorio puede llegar al puerto 1433
sudo ufw allow from 192.168.56.0/24 to any port 1433
# Conexión de prueba
sqlcmd -S localhost -U sa -C -Q "SELECT @@SERVERNAME, @@VERSION"
```

**Por qué funciona:** cada cambio de mssql-conf requiere reiniciar el servicio.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué comando muestra si SQL Server está corriendo?

<details><summary>Ver solución</summary>

`systemctl status mssql-server`

</details>

2. ¿Qué edición de SQL Server es gratuita para desarrollo con todas las funciones?

<details><summary>Ver solución</summary>

Developer.

</details>

3. ¿Qué puerto debes abrir en el firewall?

<details><summary>Ver solución</summary>

1433 (TCP), solo para las IP necesarias.

</details>

### Intermedio

4. Levanta SQL Server con Docker.

<details><summary>Ver solución</summary>

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Cambiar#2027" \
  -p 1433:1433 --name sql1 -d mcr.microsoft.com/mssql/server:2022-latest
```

</details>

5. Crea un login para ti con política de contraseñas y dale el rol sysadmin solo en tu laboratorio.

<details><summary>Ver solución</summary>

```sql
CREATE LOGIN dba_lab WITH PASSWORD = 'Cambiar#2027', CHECK_POLICY = ON;
ALTER SERVER ROLE sysadmin ADD MEMBER dba_lab;
```

</details>

6. Muestra la configuración de memoria máxima desde T-SQL.

<details><summary>Ver solución</summary>

`SELECT value_in_use FROM sys.configurations WHERE name = 'max server memory (MB)';`

</details>

### Avanzado

7. Instala una segunda instancia en Docker en el puerto 1434 y conéctate a ambas desde Azure Data Studio.

<details><summary>Ver solución</summary>

`-p 1434:1433` y en la conexión usa `localhost,1434`.

</details>

8. Documenta tu instalación como manual paso a paso para otra persona (con capturas).

<details><summary>Ver solución</summary>

Incluye requisitos, comandos, verificación y problemas encontrados.

</details>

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
- [Buscar en YouTube: instalar sql server ubuntu paso a paso](https://www.youtube.com/results?search_query=instalar+sql+server+ubuntu+paso+a+paso)
- [Buscar en YouTube: sql server docker](https://www.youtube.com/results?search_query=sql+server+docker)
