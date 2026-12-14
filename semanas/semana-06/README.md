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

## ¿Dónde se usa esto?

- **Reportes de negocio:** Ventas por ciudad, mejores clientes, productos sin rotación: todo sale de JOIN y GROUP BY.
- **Detectar problemas de datos:** Un LEFT JOIN con IS NULL encuentra registros huérfanos que dañan los reportes.

## Material de clase

- [Masterclass SQL: del modelo a la consulta](../../material/semana-06/masterclass-sql.pdf) (PDF, 2.0 MB)
- [25 casos de uso en SQL Server para resolver](../../material/semana-06/25-casos-sql-server.pdf) (PDF, 4.0 MB)
- [Guía para socializar los talleres](../../material/semana-06/guia-socializacion.pdf) (PDF, 3.9 MB)

## Explicación

### JOIN

`INNER JOIN`: solo filas con coincidencia. `LEFT JOIN`: todas las de la izquierda, con NULL si no hay pareja (útil para encontrar “huérfanos”). La condición va en `ON`.

### Agregación

`COUNT`, `SUM`, `AVG`, `MAX`, `MIN` con `GROUP BY`. `WHERE` filtra filas antes de agrupar; `HAVING` filtra grupos después.

### Subconsultas y CTE

Una subconsulta es un SELECT dentro de otro. Una CTE (`WITH nombre AS (...)`) hace más legibles las consultas largas.

### Consultas del DBA

También se consultan las vistas del sistema: tamaño de tablas, sesiones activas, últimos respaldos. Es el mismo SQL aplicado a los metadatos.

## Diagrama: Tipos de JOIN

```mermaid
flowchart LR
  I["INNER JOIN<br>solo coincidencias"] --- L["LEFT JOIN<br>todo lo de la izquierda"]
  L --- R["RIGHT JOIN<br>todo lo de la derecha"]
  R --- F["FULL JOIN<br>todo de ambos lados"]
```

## Diagrama: Orden lógico de una consulta

Por eso en WHERE no puedes usar un alias del SELECT ni una función de agregación.

```mermaid
flowchart LR
  F["FROM / JOIN"] --> W["WHERE"] --> G["GROUP BY"] --> H["HAVING"] --> S["SELECT"] --> O["ORDER BY"]
```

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

## Ejemplos resueltos

### Ejemplo 1: Ventas por ciudad del cliente

JOIN de cuatro tablas y agregación.

```sql
SELECT c.ciudad,
       COUNT(DISTINCT v.id) AS ventas,
       SUM(d.cantidad * p.precio) AS total
FROM clientes c
JOIN ventas v ON v.id_cliente = c.id
JOIN detalle_venta d ON d.id_venta = v.id
JOIN productos p ON p.codigo = d.codigo_producto
GROUP BY c.ciudad
ORDER BY total DESC;
```

**Por qué funciona:** COUNT(DISTINCT v.id) evita contar varias veces la misma venta cuando tiene varios productos.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. Lista cada venta con el nombre del cliente.

<details><summary>Ver solución</summary>

`SELECT v.id, c.nombre FROM ventas v JOIN clientes c ON c.id = v.id_cliente;`

</details>

2. ¿Cuántas ventas hizo cada cliente (incluidos los que no compraron)?

<details><summary>Ver solución</summary>

`LEFT JOIN` de clientes a ventas y `COUNT(v.id)`.

</details>

3. Diferencia entre WHERE y HAVING.

<details><summary>Ver solución</summary>

WHERE filtra filas antes de agrupar; HAVING filtra grupos.

</details>

### Intermedio

4. Productos que nunca se han vendido.

<details><summary>Ver solución</summary>

```sql
SELECT p.nombre FROM productos p
LEFT JOIN detalle_venta d ON d.codigo_producto = p.codigo
WHERE d.id_venta IS NULL;
```

</details>

5. Clientes cuyo total comprado supera 1.000.000.

<details><summary>Ver solución</summary>

GROUP BY cliente con HAVING SUM(cantidad × precio) > 1000000.

</details>

6. Producto más vendido en unidades.

<details><summary>Ver solución</summary>

`SELECT codigo_producto, SUM(cantidad) u FROM detalle_venta GROUP BY codigo_producto ORDER BY u DESC LIMIT 1;` (SQL Server: TOP 1).

</details>

### Avanzado

7. Con una CTE, ventas por mes y la variación respecto al mes anterior.

<details><summary>Ver solución</summary>

Usa LAG(total) OVER (ORDER BY mes) para el mes anterior.

</details>

8. Ranking de clientes por total comprado con ROW_NUMBER o RANK.

<details><summary>Ver solución</summary>

`RANK() OVER (ORDER BY total DESC)` sobre una CTE de totales.

</details>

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
- [Buscar en YouTube: sql joins explicacion visual](https://www.youtube.com/results?search_query=sql+joins+explicacion+visual)
- [Buscar en YouTube: group by having sql ejercicios](https://www.youtube.com/results?search_query=group+by+having+sql+ejercicios)
