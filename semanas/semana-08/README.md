# Semana 8: Estructuras lógicas: índices, vistas, sinónimos y secuencias

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Los objetos que hacen la base más rápida, más segura y más fácil de usar.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-8

## Objetivos

- Crear índices agrupados y no agrupados y explicar cuándo ayudan.
- Crear vistas para simplificar y proteger consultas.
- Usar sinónimos y secuencias.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | El índice de un libro y la guía telefónica |
| 40 min | Índices: agrupado, no agrupado, compuesto, de cobertura |
| 50 min | Laboratorio: table scan contra index seek |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | Vistas, sinónimos, secuencias |
| 60 min | Laboratorio: vistas e índices en la consola |
| 15 min | Quiz |

## Explicación

### Índices

Un índice es una estructura (árbol B) que permite encontrar filas sin leer toda la tabla. El **agrupado** ordena físicamente la tabla (uno por tabla, normalmente la PK). Los **no agrupados** son estructuras aparte que apuntan a las filas.

### Costo de los índices

Aceleran las lecturas, pero cada INSERT, UPDATE y DELETE también debe actualizarlos. Indexa columnas usadas en WHERE, JOIN y ORDER BY, no todas.

### Vistas

Una vista es una consulta guardada con nombre. Simplifica consultas complejas y permite dar acceso a ciertas columnas sin dar acceso a la tabla.

### Sinónimos y secuencias

Un **sinónimo** es un alias para un objeto (incluso de otra base o servidor). Una **secuencia** genera números consecutivos independientes de una tabla, útil para consecutivos de facturas.

## Código de ejemplo

```sql
-- Índice no agrupado compuesto y de cobertura
CREATE NONCLUSTERED INDEX IX_facturas_cliente_fecha
    ON ventas.facturas (id_cliente, fecha)
    INCLUDE (total);

-- Vista: lo que puede ver el área comercial
CREATE VIEW ventas.v_resumen_clientes AS
SELECT c.nombre, c.ciudad, COUNT(f.id) AS facturas, SUM(f.total) AS comprado
FROM ventas.clientes c
LEFT JOIN ventas.facturas f ON f.id_cliente = c.id
GROUP BY c.nombre, c.ciudad;
GO
-- Sinónimo
CREATE SYNONYM dbo.Clientes FOR ventas.clientes;

-- Secuencia para el consecutivo de facturación
CREATE SEQUENCE ventas.seq_factura START WITH 1000 INCREMENT BY 1;
SELECT NEXT VALUE FOR ventas.seq_factura;
```

## Taller en clase

1. Crea los índices que necesitan las consultas más frecuentes de tu proyecto y justifica cada uno.
2. Compara con `SET STATISTICS IO ON` las lecturas de una consulta antes y después del índice.
3. Crea dos vistas para distintos usuarios del sistema.
4. En la consola del sitio (semana 7), crea una vista y un índice y revisa el plan con `EXPLAIN QUERY PLAN`.

## Reto de la semana

Encuentra con las vistas del sistema (`sys.dm_db_index_usage_stats`) los índices que nunca se usan.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

Guía de diseño de índices de SQL Server (Microsoft Learn).

## Videos y recursos

- [Guía de arquitectura y diseño de índices](https://learn.microsoft.com/es-es/sql/relational-databases/sql-server-index-design-guide)
- [Buscar en YouTube: indices clustered nonclustered sql server](https://www.youtube.com/results?search_query=indices+clustered+nonclustered+sql+server)
