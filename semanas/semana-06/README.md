# Semana 6: Socialización del primer corte y consultas avanzadas

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Retroalimentación del parcial y la fase 1; JOIN, agregación y subconsultas para el trabajo del DBA.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-6

## Objetivos

- Revisar los resultados del primer corte y plan de mejora.
- Escribir consultas con JOIN, GROUP BY, HAVING y subconsultas.
- Usar consultas para generar reportes de administración.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 40 min | Socialización: parcial 1 y fase 1, errores frecuentes |
| 20 min | Repaso de JOIN |
| 45 min | Laboratorio de consultas |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | GROUP BY, HAVING, subconsultas, CTE |
| 60 min | Taller de reportes |
| 15 min | Quiz |

## Explicación

### JOIN

`INNER JOIN`: solo filas con coincidencia. `LEFT JOIN`: todas las de la izquierda, con NULL si no hay pareja (útil para encontrar “huérfanos”). La condición va en `ON`.

### Agregación

`COUNT`, `SUM`, `AVG`, `MAX`, `MIN` con `GROUP BY`. `WHERE` filtra filas antes de agrupar; `HAVING` filtra grupos después.

### Subconsultas y CTE

Una subconsulta es un SELECT dentro de otro. Una CTE (`WITH nombre AS (...)`) hace más legibles las consultas largas.

### Consultas del DBA

También se consultan las vistas del sistema: tamaño de tablas, sesiones activas, últimos respaldos. Es el mismo SQL aplicado a los metadatos.

## Código de ejemplo

```sql
-- Top 3 clientes por valor comprado
WITH compras AS (
    SELECT v.id_cliente, SUM(d.cantidad * p.precio) AS total
    FROM dbo.ventas v
    JOIN dbo.detalle_venta d ON d.id_venta = v.id
    JOIN dbo.productos p ON p.codigo = d.codigo_producto
    GROUP BY v.id_cliente
)
SELECT TOP 3 c.nombre, c.apellido, co.total
FROM compras co JOIN dbo.clientes c ON c.id = co.id_cliente
ORDER BY co.total DESC;

-- Consulta de DBA: tablas y número de filas
SELECT t.name AS tabla, SUM(p.rows) AS filas
FROM sys.tables t JOIN sys.partitions p ON p.object_id = t.object_id AND p.index_id IN (0, 1)
GROUP BY t.name ORDER BY filas DESC;
```

## Taller en clase

1. Reporte de ventas por ciudad del cliente.
2. Productos que nunca se han vendido (LEFT JOIN).
3. Proveedores cuyo total vendido supera el promedio (subconsulta).
4. Escribe una CTE que muestre, por mes, el número de ventas y el valor total.

## Reto de la semana

Muestra para cada cliente su compra más reciente y cuántos días han pasado desde ella.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

Referencia de SELECT en Transact-SQL (Microsoft Learn).

## Videos y recursos

- [SELECT en Transact-SQL](https://learn.microsoft.com/es-es/sql/t-sql/queries/select-transact-sql)
- [Buscar en YouTube: sql joins group by having explicacion](https://www.youtube.com/results?search_query=sql+joins+group+by+having+explicacion)
