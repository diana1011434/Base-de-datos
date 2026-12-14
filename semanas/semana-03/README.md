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

## Explicación

### Funciones administrativas

Planear la capacidad, definir políticas de respaldo y seguridad, documentar, atender auditorías, coordinar con desarrollo e infraestructura, gestionar licencias.

### Funciones técnicas

Instalar y actualizar el motor, crear bases y objetos, administrar usuarios y permisos, respaldar y restaurar, monitorear, afinar consultas e índices, asegurar alta disponibilidad.

### Bases del sistema

`master`: configuración de la instancia y logins. `model`: plantilla de las bases nuevas. `msdb`: trabajos del Agente y su historial de respaldos. `tempdb`: objetos temporales; se recrea al reiniciar.

### Archivos

Cada base tiene al menos un archivo de datos (`.mdf`) y uno de log de transacciones (`.ldf`). El log registra cada cambio antes de aplicarlo: es la clave de la recuperación.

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
