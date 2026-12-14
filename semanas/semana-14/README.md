# Semana 14: Optimización y rendimiento

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Planes de ejecución, estadísticas, transacciones y control de concurrencia.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-14

## Objetivos

- Leer un plan de ejecución e identificar operaciones costosas.
- Aplicar heurísticas de optimización de consultas.
- Explicar ACID, niveles de aislamiento, bloqueos e interbloqueos.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | La consulta que tumbaba el sistema a fin de mes |
| 40 min | Optimizador, plan de ejecución, estadísticas, SARGabilidad |
| 50 min | Taller: afinar 5 consultas lentas |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | Transacciones ACID, bloqueos, niveles de aislamiento, deadlocks |
| 60 min | Laboratorio: concurrencia |
| 15 min | Quiz |

## ¿Dónde se usa esto?

- **Una consulta que tarda 30 segundos:** Con miles de usuarios, una sola consulta mal escrita puede bloquear la aplicación entera. Leer planes de ejecución es la habilidad que más se valora en un DBA.
- **Bloqueos:** Dos cajeros que actualizan el mismo producto al tiempo: el motor usa bloqueos para que el stock no quede mal.

## Material de clase

- [Laboratorio con Oracle XE: optimización del rendimiento (laboratorio B)](../../material/semana-14/laboratorio-oracle-xe.pdf) (PDF, 0.2 MB)

## Explicación

### Plan de ejecución

El optimizador estima el costo de varias formas de ejecutar la consulta y escoge una. En el plan busca: **Table/Index Scan** sobre tablas grandes, **Key Lookup** repetidos, ordenamientos costosos y diferencias grandes entre filas estimadas y reales.

### Heurísticas

Filtra temprano; no uses `SELECT *`; evita funciones sobre columnas en el WHERE; crea índices de cobertura; mantén las estadísticas actualizadas; revisa la fragmentación de índices.

### ACID

**Atomicidad** (todo o nada), **Consistencia** (reglas siempre válidas), **Aislamiento** (las transacciones no se pisan), **Durabilidad** (lo confirmado no se pierde).

### Concurrencia

Los bloqueos evitan problemas como la **actualización perdida** o las lecturas sucias. Más aislamiento da más seguridad pero más espera. Un **deadlock** ocurre cuando dos transacciones se esperan mutuamente; el motor cancela una.

## Diagrama: Ciclo de afinamiento

```mermaid
flowchart LR
  M["Medir: tiempos y lecturas"] --> P["Ver el plan de ejecución"]
  P --> C["Encontrar el operador costoso"]
  C --> A["Ajustar: índice, reescritura, estadísticas"]
  A --> M
```

## Diagrama: Interbloqueo (deadlock)

```mermaid
sequenceDiagram
  participant T1 as Transacción 1
  participant T2 as Transacción 2
  T1->>T1: bloquea fila A
  T2->>T2: bloquea fila B
  T1->>T2: espera B
  T2->>T1: espera A
  Note over T1,T2: SQL Server elige una víctima y la revierte (error 1205)
```

## Código de ejemplo

```sql
SET STATISTICS IO, TIME ON;

-- ✘ Lenta: función sobre la columna, SELECT *
SELECT * FROM ventas.facturas WHERE YEAR(fecha) = 2027;

-- ✔ Rápida: rango SARGable y solo las columnas necesarias
SELECT id, id_cliente, total
FROM ventas.facturas
WHERE fecha >= '2027-01-01' AND fecha < '2028-01-01';

-- Estadísticas y fragmentación
UPDATE STATISTICS ventas.facturas;
SELECT OBJECT_NAME(object_id) AS tabla, index_id, avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED')
WHERE avg_fragmentation_in_percent > 30;
ALTER INDEX ALL ON ventas.facturas REBUILD;

-- Transacción con bloqueo de actualización para evitar la actualización perdida
BEGIN TRAN;
SELECT saldo FROM dbo.cuentas WITH (UPDLOCK) WHERE id = 1;
UPDATE dbo.cuentas SET saldo = saldo - 200000 WHERE id = 1;
COMMIT;
```

## Ejemplos resueltos

### Ejemplo 1: Consultas más costosas de la instancia

Usa las estadísticas del caché de planes.

```sql
SELECT TOP 5
    qs.total_logical_reads / qs.execution_count AS lecturas_prom,
    qs.execution_count,
    SUBSTRING(st.text, 1, 200) AS consulta
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY lecturas_prom DESC;
```

**Por qué funciona:** empieza a afinar por las consultas con más lecturas promedio que se ejecutan muchas veces.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué indica un “Table Scan” en un plan de ejecución sobre una tabla grande?

<details><summary>Ver solución</summary>

Que se lee toda la tabla; probablemente falta un índice o el filtro no lo puede usar.

</details>

2. Nombra los cuatro niveles de aislamiento clásicos.

<details><summary>Ver solución</summary>

READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE.

</details>

3. ¿Qué es una lectura sucia?

<details><summary>Ver solución</summary>

Leer datos que otra transacción cambió pero no ha confirmado.

</details>

### Intermedio

4. Actualiza las estadísticas de la tabla productos.

<details><summary>Ver solución</summary>

`UPDATE STATISTICS dbo.productos WITH FULLSCAN;`

</details>

5. Encuentra las sesiones bloqueadas y quién las bloquea.

<details><summary>Ver solución</summary>

```sql
SELECT session_id, blocking_session_id, wait_type, wait_time
FROM sys.dm_exec_requests WHERE blocking_session_id <> 0;
```

</details>

6. Reescribe sin función sobre la columna: `WHERE UPPER(nombre) = 'ANA'`.

<details><summary>Ver solución</summary>

Con intercalación insensible a mayúsculas basta `WHERE nombre = 'Ana'`, y así puede usar el índice.

</details>

### Avanzado

7. Provoca un interbloqueo con dos ventanas de consulta y captura el gráfico con Extended Events (system_health).

<details><summary>Ver solución</summary>

Actualiza A y luego B en una ventana, B y luego A en la otra; revisa xml_deadlock_report.

</details>

8. Activa READ_COMMITTED_SNAPSHOT y explica qué problema de bloqueos resuelve y qué costo tiene.

<details><summary>Ver solución</summary>

Las lecturas no esperan a las escrituras; el costo es más uso de tempdb para las versiones de filas.

</details>

## Taller en clase

1. Afina las 5 consultas lentas entregadas en clase y mide las lecturas antes y después.
2. Lee el plan de ejecución de la consulta más usada de tu proyecto y propón mejoras.
3. Provoca un deadlock con dos ventanas de consulta y lee el mensaje de error.
4. En la consola del sitio (semana 5), ejecuta las transacciones con COMMIT y ROLLBACK.

## Reto de la semana

Activa `READ_COMMITTED_SNAPSHOT` en una base de prueba y explica cómo cambia el comportamiento de los bloqueos.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

Guía de arquitectura de procesamiento de consultas; bloqueo y control de versiones de filas (Microsoft Learn).

## Videos y recursos

- [Planes de ejecución (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/performance/execution-plans)
- [Guía de bloqueo y versiones de filas](https://learn.microsoft.com/es-es/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
- [Buscar en YouTube: optimizacion de consultas sql server plan de ejecucion](https://www.youtube.com/results?search_query=optimizacion+de+consultas+sql+server+plan+de+ejecucion)
- [Buscar en YouTube: plan de ejecucion sql server](https://www.youtube.com/results?search_query=plan+de+ejecucion+sql+server)
- [Buscar en YouTube: niveles de aislamiento transacciones](https://www.youtube.com/results?search_query=niveles+de+aislamiento+transacciones)
- [Buscar en YouTube: deadlock sql server](https://www.youtube.com/results?search_query=deadlock+sql+server)
