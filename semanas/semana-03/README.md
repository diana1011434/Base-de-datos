# Semana 3: Funciones, habilidades y roles del DBA

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Actividades administrativas y técnicas del DBA, y la arquitectura de SQL Server.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-3

## Objetivos

- Clasificar las funciones del DBA en administrativas y técnicas.
- Describir la arquitectura de SQL Server: motor, bases del sistema, archivos de datos y de log.
- Analizar casos reales de fallas y qué debió hacer el DBA.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Caso: la caída de un sistema de pagos |
| 40 min | Funciones del DBA: planeación, instalación, seguridad, respaldo, monitoreo, afinamiento |
| 50 min | Estudio de casos en equipos |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 40 min | Arquitectura: motor relacional, motor de almacenamiento, buffer pool, bases master, model, msdb, tempdb |
| 55 min | Taller: mapa de la arquitectura |
| 15 min | Quiz |

## ¿Dónde se usa esto?

- **Un día en la vida de un DBA:** Revisar que los respaldos de la noche terminaron, mirar alertas, atender solicitudes de permisos, revisar consultas lentas y planear el crecimiento.
- **Ofertas laborales:** Las vacantes de DBA en Colombia piden SQL Server u Oracle, Linux, respaldo y recuperación, afinamiento y nube.

## Material de clase

- [Libro: administración de bases de datos (avance)](../../material/semana-03/libro-dba.pdf) (PDF, 0.5 MB)

## Explicación

### Funciones administrativas

Planear la capacidad, definir políticas de respaldo y seguridad, documentar, atender auditorías, coordinar con desarrollo e infraestructura, gestionar licencias.

### Funciones técnicas

Instalar y actualizar el motor, crear bases y objetos, administrar usuarios y permisos, respaldar y restaurar, monitorear, afinar consultas e índices, asegurar alta disponibilidad.

### Bases del sistema

`master`: configuración de la instancia y logins. `model`: plantilla de las bases nuevas. `msdb`: trabajos del Agente y su historial de respaldos. `tempdb`: objetos temporales; se recrea al reiniciar.

### Archivos

Cada base tiene al menos un archivo de datos (`.mdf`) y uno de log de transacciones (`.ldf`). El log registra cada cambio antes de aplicarlo: es la clave de la recuperación.

## Diagrama: Arquitectura del motor de SQL Server

Los cambios se escriben primero en el log (write-ahead logging) y luego en los datos.

```mermaid
flowchart TD
  C["Cliente"] -->|"consulta T-SQL"| R["Motor relacional<br>analizador + optimizador"]
  R -->|"plan de ejecución"| A["Motor de almacenamiento"]
  A <--> BP["Buffer pool (memoria)"]
  A --> MDF[("Archivo de datos .mdf/.ndf")]
  A --> LDF[("Log de transacciones .ldf")]
  BP -. "checkpoint" .-> MDF
```

## Diagrama: Funciones del DBA

```mermaid
mindmap
  root((DBA))
    Administrativas
      Planear capacidad
      Políticas
      Documentar
      Auditorías
    Técnicas
      Instalar y actualizar
      Seguridad
      Respaldo y restauración
      Monitoreo
      Afinamiento
      Alta disponibilidad
```

## Código de ejemplo

```sql
-- Archivos de cada base de datos
SELECT DB_NAME(database_id) AS base, name AS archivo, type_desc,
       physical_name, size * 8 / 1024 AS tamano_mb
FROM sys.master_files
ORDER BY base;

-- Configuración de memoria de la instancia
SELECT name, value_in_use
FROM sys.configurations
WHERE name LIKE '%server memory%';

-- Sesiones conectadas en este momento
SELECT session_id, login_name, host_name, program_name, status
FROM sys.dm_exec_sessions
WHERE is_user_process = 1;
```

## Ejemplos resueltos

### Ejemplo 1: Consultas de diagnóstico del DBA

Información de la instancia en SQL Server.

```sql
-- Bases, modelo de recuperación y estado
SELECT name, recovery_model_desc, state_desc FROM sys.databases;

-- Tamaño de cada archivo en MB
SELECT DB_NAME(database_id) AS base, type_desc, size * 8 / 1024 AS mb
FROM sys.master_files;

-- ¿Cuánto lleva encendida la instancia?
SELECT sqlserver_start_time FROM sys.dm_os_sys_info;
```

**Por qué funciona:** las vistas sys.* y sys.dm_* son la “consola de mando” del DBA.

## Ejercicios de práctica (7)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Para qué sirve cada base del sistema: master, model, msdb y tempdb?

<details><summary>Ver solución</summary>

master: configuración y logins; model: plantilla de las nuevas; msdb: trabajos y su historial de respaldos; tempdb: temporales.

</details>

2. ¿Qué se escribe primero, el log o el archivo de datos? ¿Por qué?

<details><summary>Ver solución</summary>

El log: así, si el servidor se apaga, se puede rehacer o deshacer lo pendiente.

</details>

### Intermedio

3. Clasifica en administrativa o técnica: documentar el modelo, crear un índice, definir la política de respaldos, restaurar una base, auditar accesos.

<details><summary>Ver solución</summary>

A, T, A, T, A/T.

</details>

4. Consulta en tu servidor el tamaño en MB de cada base.

<details><summary>Ver solución</summary>

```sql
SELECT DB_NAME(database_id) AS base, SUM(size) * 8 / 1024 AS mb
FROM sys.master_files GROUP BY database_id;
```

</details>

5. Muestra las sesiones de usuario conectadas y desde qué equipo.

<details><summary>Ver solución</summary>

`SELECT session_id, login_name, host_name FROM sys.dm_exec_sessions WHERE is_user_process = 1;`

</details>

### Avanzado

6. Escribe el plan semanal de tareas del DBA de la tienda (lunes a domingo) con responsables y horarios.

<details><summary>Ver solución</summary>

Ejemplo: lunes revisar crecimiento; diario respaldos y alertas; sábado mantenimiento de índices; domingo respaldo completo.

</details>

7. Analiza un caso: el disco del log se llenó y la base dejó de aceptar transacciones. ¿Qué pasó y cómo se previene?

<details><summary>Ver solución</summary>

Modelo FULL sin respaldos de log: el log nunca se vacía. Solución: respaldos de log programados y alertas de espacio.

</details>

## Taller en clase

1. Analiza en equipo tres casos de falla (se entregan en clase) y responde: ¿qué función del DBA falló?, ¿cómo se pudo prevenir?
2. Dibuja el mapa de la arquitectura de SQL Server con sus bases del sistema y archivos.
3. Haz una lista de las habilidades técnicas y blandas de un DBA y califícate de 1 a 5 en cada una.
4. Busca una vacante real de DBA en Colombia y resume sus requisitos.

## Reto de la semana

Propón un plan semanal de tareas para el DBA de la tienda (lunes a domingo).

## Evidencia de aprendizaje

Informe del análisis de casos.

## Lectura

Documentación de arquitectura de SQL Server (Microsoft Learn).

## Videos y recursos

- [Bases de datos del sistema (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/databases/system-databases)
- [Buscar en YouTube: arquitectura sql server explicacion](https://www.youtube.com/results?search_query=arquitectura+sql+server+explicacion)
- [Buscar en YouTube: arquitectura sql server explicacion](https://www.youtube.com/results?search_query=arquitectura+sql+server+explicacion)
- [Buscar en YouTube: bases de datos del sistema sql server](https://www.youtube.com/results?search_query=bases+de+datos+del+sistema+sql+server)
