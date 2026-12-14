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

## Explicación

### Línea base

Medir la instancia en condiciones normales (CPU, memoria, lecturas, conexiones, tiempos de las consultas clave) permite saber cuándo algo está fuera de lo normal.

### DMV

Las vistas de administración dinámica (`sys.dm_*`) muestran el estado en tiempo real: sesiones, consultas costosas, esperas (`sys.dm_os_wait_stats`), bloqueos y uso de índices.

### Query Store

Guarda el historial de consultas y sus planes. Permite ver qué consulta empeoró y forzar el plan anterior.

### Alertas y automatización

El Agente de SQL Server (o cron en Linux) ejecuta trabajos y envía alertas: disco casi lleno, respaldo fallido, errores de severidad alta. Herramientas como Grafana o Zabbix centralizan los tableros.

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
