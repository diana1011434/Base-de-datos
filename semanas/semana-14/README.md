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

## Explicación

### Plan de ejecución

El optimizador estima el costo de varias formas de ejecutar la consulta y escoge una. En el plan busca: **Table/Index Scan** sobre tablas grandes, **Key Lookup** repetidos, ordenamientos costosos y diferencias grandes entre filas estimadas y reales.

### Heurísticas

Filtra temprano; no uses `SELECT *`; evita funciones sobre columnas en el WHERE; crea índices de cobertura; mantén las estadísticas actualizadas; revisa la fragmentación de índices.

### ACID

**Atomicidad** (todo o nada), **Consistencia** (reglas siempre válidas), **Aislamiento** (las transacciones no se pisan), **Durabilidad** (lo confirmado no se pierde).

### Concurrencia

Los bloqueos evitan problemas como la **actualización perdida** o las lecturas sucias. Más aislamiento da más seguridad pero más espera. Un **deadlock** ocurre cuando dos transacciones se esperan mutuamente; el motor cancela una.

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
