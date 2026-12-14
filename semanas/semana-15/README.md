# Semana 15: Monitoreo de bases de datos e instancias

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Medir para anticiparse: líneas base, vistas de administración dinámica y alertas. Entrega de la fase 3 del proyecto.

**Fase 3 del proyecto (15 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-15

## Objetivos

- Definir una línea base de rendimiento de la instancia.
- Monitorear con DMV, Query Store y alertas del Agente.
- Entregar y sustentar la fase 3 del proyecto.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Si no se mide, no se puede mejorar |
| 35 min | Qué monitorear: CPU, memoria, disco, esperas, bloqueos, crecimiento, respaldos |
| 55 min | Laboratorio: tablero de monitoreo |
| 15 min | Indicaciones de la fase 3 |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 20 min | Organización |
| 80 min | Entrega y sustentación de la fase 3 |
| 20 min | Retroalimentación |

## ¿Dónde se usa esto?

- **Anticiparse:** Un DBA que monitorea sabe que el disco se llenará en 20 días; uno que no, se entera cuando la base se detiene.
- **Línea base:** Sin saber cómo se comporta el servidor un martes normal, no puedes decir si hoy está lento.

## Explicación

### Línea base

Medir la instancia en condiciones normales (CPU, memoria, lecturas, conexiones, tiempos de las consultas clave) permite saber cuándo algo está fuera de lo normal.

### DMV

Las vistas de administración dinámica (`sys.dm_*`) muestran el estado en tiempo real: sesiones, consultas costosas, esperas (`sys.dm_os_wait_stats`), bloqueos y uso de índices.

### Query Store

Guarda el historial de consultas y sus planes. Permite ver qué consulta empeoró y forzar el plan anterior.

### Alertas y automatización

El Agente de SQL Server (o cron en Linux) ejecuta trabajos y envía alertas: disco casi lleno, respaldo fallido, errores de severidad alta. Herramientas como Grafana o Zabbix centralizan los tableros.

## Diagrama: Qué monitorear

```mermaid
mindmap
  root((Monitoreo))
    Servidor
      CPU
      Memoria
      Disco y espacio
    Instancia
      Esperas
      Sesiones y bloqueos
      Errorlog
    Base
      Crecimiento de archivos
      Uso del log
      Fragmentación de índices
    Operación
      Respaldos exitosos
      Trabajos del agente
```

## Código de ejemplo

```sql
-- Principales esperas de la instancia
SELECT TOP 10 wait_type, wait_time_ms / 1000 AS segundos, waiting_tasks_count
FROM sys.dm_os_wait_stats
WHERE wait_type NOT LIKE '%SLEEP%'
ORDER BY wait_time_ms DESC;

-- Consultas que más CPU consumen
SELECT TOP 5 qs.total_worker_time / qs.execution_count AS cpu_promedio,
       qs.execution_count, SUBSTRING(st.text, 1, 200) AS consulta
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY cpu_promedio DESC;

-- ¿Cuándo fue el último respaldo de cada base?
SELECT d.name, MAX(b.backup_finish_date) AS ultimo_respaldo
FROM sys.databases d
LEFT JOIN msdb.dbo.backupset b ON b.database_name = d.name
GROUP BY d.name;

-- Activar Query Store
ALTER DATABASE Tienda SET QUERY_STORE = ON;
```

## Ejemplos resueltos

### Ejemplo 1: Esperas principales de la instancia

Las esperas dicen en qué se le va el tiempo al motor.

```sql
SELECT TOP 10 wait_type,
       wait_time_ms / 1000 AS espera_s,
       waiting_tasks_count
FROM sys.dm_os_wait_stats
WHERE wait_type NOT LIKE 'SLEEP%' AND wait_type NOT LIKE '%QUEUE%'
ORDER BY wait_time_ms DESC;
```

Salida / resultado:

```text
PAGEIOLATCH_SH  -> espera de disco (lecturas)
LCK_M_X         -> bloqueos
CXPACKET        -> paralelismo
```

### Ejemplo 2: Alerta de espacio con el agente

Correo al operador si el log supera el 80 %.

```sql
EXEC msdb.dbo.sp_add_alert
    @name = N'Log de Tienda al 80 %',
    @performance_condition = N'Databases|Percent Log Used|Tienda|>|80';
EXEC msdb.dbo.sp_add_notification
    @alert_name = N'Log de Tienda al 80 %', @operator_name = N'DBA', @notification_method = 1;
```

**Por qué funciona:** el operador DBA y Database Mail deben configurarse antes.

## Ejercicios de práctica (7)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué mide PAGEIOLATCH?

<details><summary>Ver solución</summary>

Espera para leer páginas del disco a memoria.

</details>

2. Comando Linux para ver en vivo CPU y memoria.

<details><summary>Ver solución</summary>

`top` o `htop`.

</details>

### Intermedio

3. Porcentaje de uso del log de cada base.

<details><summary>Ver solución</summary>

`DBCC SQLPERF(LOGSPACE);`

</details>

4. Fragmentación de los índices de la base.

<details><summary>Ver solución</summary>

```sql
SELECT OBJECT_NAME(object_id) tabla, index_id, avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED')
WHERE avg_fragmentation_in_percent > 30;
```

</details>

5. Guarda cada hora el tamaño de las bases en una tabla de historial (línea base).

<details><summary>Ver solución</summary>

Tabla dba.historial_tamano y un trabajo del agente con INSERT … SELECT FROM sys.master_files.

</details>

### Avanzado

6. Tablero de monitoreo de tu proyecto: 6 indicadores, su umbral y la acción a tomar.

<details><summary>Ver solución</summary>

Ej.: espacio en disco > 80 % → ampliar o depurar; respaldo fallido → reintentar y avisar.

</details>

7. Con la tabla de historial, proyecta en cuántos días se llenará el disco.

<details><summary>Ver solución</summary>

Crecimiento promedio diario = (tamaño hoy − tamaño hace 30 días) / 30; días = espacio libre / crecimiento.

</details>

## Taller en clase

1. Define la línea base de tu servidor: mide durante 15 minutos CPU, memoria y las 5 consultas principales.
2. Crea un trabajo que revise el último respaldo de cada base y alerte si tiene más de 24 horas.
3. Activa Query Store y analiza la consulta más costosa del proyecto.
4. En el laboratorio, provoca cada problema y anota qué consulta usarías para diagnosticarlo.

## Reto de la semana

Monta un tablero con Grafana o Azure Data Studio que muestre en vivo tres métricas de tu instancia.

## Evidencia de aprendizaje

Entrega y sustentación de la fase 3 del proyecto (15 %).

## Lectura

Supervisión y optimización del rendimiento (Microsoft Learn).

## Videos y recursos

- [Supervisión del rendimiento (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/performance/monitor-and-tune-for-performance)
- [Query Store](https://learn.microsoft.com/es-es/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- [Buscar en YouTube: monitoreo sql server dmv](https://www.youtube.com/results?search_query=monitoreo+sql+server+dmv)
- [Buscar en YouTube: wait statistics sql server](https://www.youtube.com/results?search_query=wait+statistics+sql+server)
