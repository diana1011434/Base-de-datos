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

## ¿Dónde se usa esto?

- **Servicios 24/7:** Pagos en línea, hospitales y aerolíneas no pueden detenerse: usan réplicas que toman el control si el servidor principal falla.
- **Nube:** Azure SQL y Amazon RDS ofrecen alta disponibilidad administrada, pero los conceptos son los mismos.

## Explicación

### Log shipping

Envía y restaura automáticamente los respaldos de log en un servidor secundario. Sencillo y barato; la conmutación es manual y se pierde lo que no alcanzó a enviarse.

### Grupos de disponibilidad Always On

Réplicas sincrónicas (sin pérdida de datos) o asincrónicas (a distancia). La conmutación puede ser automática y las réplicas secundarias sirven para lecturas y respaldos. En Linux se apoyan en Pacemaker.

### Replicación

Copia datos (no toda la base) a otros servidores: útil para reportes o sucursales, no es una solución de recuperación completa.

### Escoger

Se escoge según el RPO, el RTO y el presupuesto. Ninguna solución de alta disponibilidad reemplaza los respaldos: un DELETE accidental también se replica.

## Diagrama: Grupo de disponibilidad Always On

```mermaid
flowchart LR
  APP["Aplicación"] --> LIS["Listener"]
  LIS --> P[("Primaria<br>lectura y escritura")]
  P -- "envía el log (sincrónico)" --> S1[("Secundaria 1<br>conmutación automática")]
  P -- "envía el log (asincrónico)" --> S2[("Secundaria 2<br>otra sede, reportes")]
```

## Diagrama: Comparación de soluciones

```mermaid
flowchart TD
  A["Alta disponibilidad"] --> B["Log shipping: respaldos de log copiados y restaurados; conmutación manual"]
  A --> C["Replicación: copia tablas o datos a otros servidores"]
  A --> D["Always On AG: réplicas de bases con conmutación automática"]
  A --> E["Failover cluster: la instancia completa cambia de nodo"]
```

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

## Ejemplos resueltos

### Ejemplo 1: Estado de un grupo de disponibilidad

Consulta qué réplica es primaria y si están sincronizadas.

```sql
SELECT ar.replica_server_name,
       ars.role_desc,
       drs.synchronization_state_desc,
       drs.log_send_queue_size
FROM sys.dm_hadr_availability_replica_states ars
JOIN sys.availability_replicas ar ON ar.replica_id = ars.replica_id
JOIN sys.dm_hadr_database_replica_states drs ON drs.replica_id = ars.replica_id;
```

Salida / resultado:

```text
sql01  PRIMARY    SYNCHRONIZED  0
sql02  SECONDARY  SYNCHRONIZED  0
```

**Por qué funciona:** log_send_queue_size alto indica que la secundaria va atrasada.

## Ejercicios de práctica (6)

Intenta cada uno antes de abrir la solución.

### Básico

1. Diferencia entre alta disponibilidad y recuperación ante desastres.

<details><summary>Ver solución</summary>

Alta disponibilidad: seguir funcionando ante una falla local en segundos. Recuperación: volver a operar después de un desastre mayor, quizá en otra sede.

</details>

2. ¿Qué hace el listener?

<details><summary>Ver solución</summary>

Es el nombre y la IP a los que se conecta la aplicación; siempre apunta a la réplica primaria.

</details>

### Intermedio

3. ¿Qué solución recomiendas para una tienda pequeña con RTO de 4 horas y presupuesto bajo?

<details><summary>Ver solución</summary>

Log shipping o respaldos frecuentes con restauración probada.

</details>

4. ¿Por qué la réplica sincrónica puede hacer más lentas las transacciones?

<details><summary>Ver solución</summary>

Porque la primaria espera la confirmación de la secundaria antes de confirmar cada transacción.

</details>

### Avanzado

5. Configura log shipping entre dos contenedores Docker de SQL Server (respaldo, copia y restauración con NORECOVERY).

<details><summary>Ver solución</summary>

Respaldo completo restaurado con NORECOVERY en el secundario y luego cada respaldo de log restaurado en orden.

</details>

6. Plan de continuidad de tu proyecto: escenario de falla, solución elegida, RPO/RTO y pasos de conmutación.

<details><summary>Ver solución</summary>

Incluye quién decide la conmutación y cómo se vuelve a la normalidad.

</details>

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
- [Buscar en YouTube: always on availability groups explicacion](https://www.youtube.com/results?search_query=always+on+availability+groups+explicacion)
- [Buscar en YouTube: log shipping sql server](https://www.youtube.com/results?search_query=log+shipping+sql+server)
