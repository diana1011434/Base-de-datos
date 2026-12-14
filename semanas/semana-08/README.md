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

## ¿Dónde se usa esto?

- **Consultas lentas:** La causa número uno de lentitud es la falta de índices adecuados.
- **Seguridad con vistas:** Recursos humanos ve los salarios; el resto ve una vista sin esa columna.

## Material de clase

- [Taller de administración de SQL Server: instancias, estructuras, particiones y seguridad](../../material/semana-08/taller-dba-sql-server.html) (página web, 0.0 MB)

## Explicación

### Índices

Un índice es una estructura (árbol B) que permite encontrar filas sin leer toda la tabla. El **agrupado** ordena físicamente la tabla (uno por tabla, normalmente la PK). Los **no agrupados** son estructuras aparte que apuntan a las filas.

### Costo de los índices

Aceleran las lecturas, pero cada INSERT, UPDATE y DELETE también debe actualizarlos. Indexa columnas usadas en WHERE, JOIN y ORDER BY, no todas.

### Vistas

Una vista es una consulta guardada con nombre. Simplifica consultas complejas y permite dar acceso a ciertas columnas sin dar acceso a la tabla.

### Sinónimos y secuencias

Un **sinónimo** es un alias para un objeto (incluso de otra base o servidor). Una **secuencia** genera números consecutivos independientes de una tabla, útil para consecutivos de facturas.

## Diagrama: Índice como árbol B

Para encontrar el 620 se leen 3 páginas, no la tabla completa.

```mermaid
flowchart TD
  R["raíz: 500"] --> A["1 - 499"]
  R --> B["500 - 999"]
  A --> A1["hojas: 1 ... 250"]
  A --> A2["hojas: 251 ... 499"]
  B --> B1["hojas: 500 ... 750"]
  B --> B2["hojas: 751 ... 999"]
```

## Diagrama: Scan contra Seek

```mermaid
flowchart LR
  Q["WHERE ciudad = 'Cali'"] --> S1["Sin índice: Table Scan<br>lee todas las filas"]
  Q --> S2["Con índice en ciudad: Index Seek<br>va directo a las filas"]
```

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

## Ejemplos resueltos

### Ejemplo 1: Medir el efecto de un índice

Compara lecturas antes y después.

```sql
SET STATISTICS IO ON;
SELECT id, total FROM ventas.facturas WHERE id_cliente = 4521;
-- Table 'facturas'. Scan count 1, logical reads 1840

CREATE NONCLUSTERED INDEX IX_facturas_cliente
    ON ventas.facturas (id_cliente) INCLUDE (total);

SELECT id, total FROM ventas.facturas WHERE id_cliente = 4521;
-- Table 'facturas'. Scan count 1, logical reads 3
```

**Por qué funciona:** el índice de cobertura (INCLUDE) contiene todo lo que pide la consulta: no hay que ir a la tabla.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué columnas suelen necesitar índice?

<details><summary>Ver solución</summary>

Las usadas en WHERE, JOIN y ORDER BY con alta selectividad, y las FK.

</details>

2. Crea una vista con nombre y ciudad de los clientes.

<details><summary>Ver solución</summary>

`CREATE VIEW v_clientes AS SELECT nombre, ciudad FROM clientes;`

</details>

3. ¿Qué es un sinónimo?

<details><summary>Ver solución</summary>

Un alias para un objeto, incluso de otra base o servidor.

</details>

### Intermedio

4. Crea un índice compuesto para la consulta: WHERE ciudad = ? ORDER BY apellido.

<details><summary>Ver solución</summary>

`CREATE INDEX IX_cli_ciudad_apellido ON clientes(ciudad, apellido);`

</details>

5. Reescribe para que use el índice: `WHERE YEAR(fecha) = 2027`.

<details><summary>Ver solución</summary>

`WHERE fecha >= '2027-01-01' AND fecha < '2028-01-01'`

</details>

6. Crea una secuencia para el consecutivo de facturas que empiece en 1000.

<details><summary>Ver solución</summary>

`CREATE SEQUENCE seq_factura START WITH 1000 INCREMENT BY 1;`

</details>

### Avanzado

7. Encuentra índices que nunca se usan.

<details><summary>Ver solución</summary>

```sql
SELECT OBJECT_NAME(i.object_id) tabla, i.name
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1 AND s.index_id IS NULL;
```

</details>

8. Vista con WITH SCHEMABINDING e índice agrupado (vista indexada) para el total de ventas por producto.

<details><summary>Ver solución</summary>

La vista debe usar COUNT_BIG(*) y nombres de dos partes; luego CREATE UNIQUE CLUSTERED INDEX sobre ella.

</details>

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
- [Buscar en YouTube: indices sql server clustered nonclustered](https://www.youtube.com/results?search_query=indices+sql+server+clustered+nonclustered)
- [Buscar en YouTube: vistas sql server](https://www.youtube.com/results?search_query=vistas+sql+server)
