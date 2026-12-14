# Semana 16: Alta disponibilidad y repaso integral

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Mantener la base disponible ante fallas: log shipping, réplicas y grupos de disponibilidad. Repaso para el parcial final.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-16

## Objetivos

- Comparar las soluciones de alta disponibilidad de SQL Server.
- Relacionar cada solución con el RPO y el RTO.
- Repasar todo el curso para el parcial final.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | ¿Qué pasa si se apaga el servidor a las 3 p. m. de un viernes? |
| 40 min | Log shipping, replicación, grupos de disponibilidad Always On, clúster de conmutación |
| 50 min | Taller: diseñar la arquitectura de disponibilidad del proyecto |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 15 min | Dudas |
| 90 min | Repaso integral con ejercicios en el servidor y en la consola |
| 15 min | Indicaciones del parcial final |

## Explicación

### Log shipping

Envía y restaura automáticamente los respaldos de log en un servidor secundario. Sencillo y barato; la conmutación es manual y se pierde lo que no alcanzó a enviarse.

### Grupos de disponibilidad Always On

Réplicas sincrónicas (sin pérdida de datos) o asincrónicas (a distancia). La conmutación puede ser automática y las réplicas secundarias sirven para lecturas y respaldos. En Linux se apoyan en Pacemaker.

### Replicación

Copia datos (no toda la base) a otros servidores: útil para reportes o sucursales, no es una solución de recuperación completa.

### Escoger

Se escoge según el RPO, el RTO y el presupuesto. Ninguna solución de alta disponibilidad reemplaza los respaldos: un DELETE accidental también se replica.

## Código de ejemplo

```sql
-- Estado de las réplicas de un grupo de disponibilidad
SELECT ag.name AS grupo, ar.replica_server_name, ars.role_desc,
       ars.synchronization_health_desc, ar.availability_mode_desc
FROM sys.availability_groups ag
JOIN sys.availability_replicas ar ON ar.group_id = ag.group_id
JOIN sys.dm_hadr_availability_replica_states ars ON ars.replica_id = ar.replica_id;

-- Log shipping: el secundario restaura con STANDBY para permitir lecturas
RESTORE LOG Tienda
FROM DISK = '/var/opt/mssql/backup/envio/tienda_log_1500.trn'
WITH STANDBY = '/var/opt/mssql/backup/envio/tienda_undo.tuf';
```

## Taller en clase

1. Diseña la arquitectura de disponibilidad de tu proyecto y justifícala con su RPO y RTO.
2. Tabla comparativa: log shipping, replicación, Always On y clúster (pérdida de datos, tiempo de conmutación, costo, complejidad).
3. Repaso: resuelve un ejercicio de cada semana del curso.

## Reto de la semana

Configura log shipping manual entre dos contenedores de SQL Server con respaldos de log y un script de copia.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

Soluciones de alta disponibilidad de SQL Server en Linux (Microsoft Learn).

## Videos y recursos

- [Alta disponibilidad de SQL Server en Linux](https://learn.microsoft.com/es-es/sql/linux/sql-server-linux-business-continuity-dr)
- [Buscar en YouTube: always on availability groups sql server explicacion](https://www.youtube.com/results?search_query=always+on+availability+groups+sql+server+explicacion)
