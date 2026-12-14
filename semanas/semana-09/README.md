# Semana 9: Particionamiento de tablas

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Dividir tablas muy grandes para administrarlas mejor. Entrega de la fase 2 del proyecto.

**Fase 2 del proyecto (10 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-9

## Objetivos

- Explicar cuándo conviene particionar una tabla.
- Crear una función y un esquema de partición en SQL Server.
- Entregar y sustentar la fase 2 del proyecto.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | La tabla de ventas con 500 millones de filas |
| 40 min | Función de partición, esquema de partición, tabla particionada |
| 50 min | Taller: particionar ventas por año |
| 15 min | Indicaciones de la fase 2 |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 20 min | Organización |
| 80 min | Entrega y sustentación de la fase 2 |
| 20 min | Retroalimentación |

## ¿Dónde se usa esto?

- **Datos históricos:** Una empresa de logística acumula miles de millones de envíos. Particionar por año permite archivar o borrar un año en segundos.
- **Mantenimiento por partes:** Se reconstruyen índices o se respaldan solo las particiones recientes.

## Explicación

### ¿Por qué particionar?

Una tabla enorme se divide en partes según una columna (normalmente la fecha). Se puede respaldar, mover o borrar una partición completa en segundos, y las consultas por rango leen solo las particiones necesarias.

### Función y esquema

La **función** define los límites (por ejemplo, años). El **esquema** dice en qué grupo de archivos va cada partición. La tabla se crea sobre el esquema.

### Particionamiento lógico

Sin particionar físicamente, también se pueden separar datos históricos en tablas o bases distintas. El particionamiento no reemplaza un buen índice.

## Diagrama: Tabla particionada por año

Una consulta por fechas de 2026 solo lee la partición 3 (eliminación de particiones).

```mermaid
flowchart LR
  F["Función de partición<br>límites: 2025, 2026, 2027"] --> S["Esquema de partición<br>a qué grupo va cada una"]
  S --> T["Tabla facturas_hist"]
  T --> P1["P1: antes de 2025"]
  T --> P2["P2: 2025"]
  T --> P3["P3: 2026"]
  T --> P4["P4: 2027 en adelante"]
```

## Código de ejemplo

```sql
-- 1. Función: límites por año
CREATE PARTITION FUNCTION pf_ventas_anio (DATE)
AS RANGE RIGHT FOR VALUES ('2025-01-01', '2026-01-01', '2027-01-01');

-- 2. Esquema: dónde va cada partición
CREATE PARTITION SCHEME ps_ventas_anio
AS PARTITION pf_ventas_anio ALL TO ([PRIMARY]);

-- 3. Tabla particionada
CREATE TABLE ventas.facturas_hist (
    id INT NOT NULL,
    fecha DATE NOT NULL,
    total DECIMAL(14,2) NOT NULL,
    CONSTRAINT PK_facturas_hist PRIMARY KEY (id, fecha)
) ON ps_ventas_anio (fecha);

-- ¿Cuántas filas hay en cada partición?
SELECT $PARTITION.pf_ventas_anio(fecha) AS particion, COUNT(*) AS filas
FROM ventas.facturas_hist GROUP BY $PARTITION.pf_ventas_anio(fecha);
```

## Ejemplos resueltos

### Ejemplo 1: Archivar un año completo con SWITCH

Mueve una partición a una tabla de archivo sin copiar datos.

```sql
-- Tabla vacía con la misma estructura, en el mismo grupo de archivos
CREATE TABLE ventas.facturas_archivo_2025 (
    id INT NOT NULL, fecha DATE NOT NULL, total DECIMAL(14,2) NOT NULL,
    CONSTRAINT PK_arch2025 PRIMARY KEY (id, fecha)
);
-- La partición 2 (año 2025) pasa a la tabla de archivo: operación de metadatos
ALTER TABLE ventas.facturas_hist SWITCH PARTITION 2 TO ventas.facturas_archivo_2025;
```

**Por qué funciona:** SWITCH no mueve filas: cambia a qué tabla pertenecen las páginas. Tarda milisegundos.

## Ejercicios de práctica (7)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué define la función de partición y qué el esquema?

<details><summary>Ver solución</summary>

La función, los límites; el esquema, en qué grupo de archivos va cada partición.

</details>

2. Con RANGE RIGHT y límite 2026-01-01, ¿en qué partición queda la fecha 2026-01-01?

<details><summary>Ver solución</summary>

En la partición de la derecha (la que empieza en 2026).

</details>

### Intermedio

3. Crea la función y el esquema para particionar por trimestre de 2027.

<details><summary>Ver solución</summary>

Límites 2027-04-01, 2027-07-01, 2027-10-01 con RANGE RIGHT.

</details>

4. Consulta cuántas filas hay en cada partición.

<details><summary>Ver solución</summary>

`SELECT partition_number, rows FROM sys.partitions WHERE object_id = OBJECT_ID('ventas.facturas_hist') AND index_id IN (0,1);`

</details>

5. En la consola del sitio, simula la partición separando las ventas de febrero y marzo en dos tablas.

<details><summary>Ver solución</summary>

Ejemplo “Simular partición” de esta semana.

</details>

### Avanzado

6. Agrega un nuevo año a la función con SPLIT RANGE.

<details><summary>Ver solución</summary>

`ALTER PARTITION SCHEME ps NEXT USED [PRIMARY]; ALTER PARTITION FUNCTION pf() SPLIT RANGE ('2028-01-01');`

</details>

7. Explica por qué la clave primaria de una tabla particionada debe incluir la columna de partición.

<details><summary>Ver solución</summary>

Para que el índice único esté alineado con las particiones y SQL Server pueda garantizar la unicidad dentro de cada una.

</details>

## Taller en clase

1. Particiona por año la tabla de mayor volumen de tu proyecto.
2. Inserta datos de prueba de varios años y verifica en qué partición quedó cada uno.
3. Explica en qué casos de tu proyecto NO conviene particionar.

## Reto de la semana

Usa `SWITCH PARTITION` para archivar en otra tabla los datos de un año completo.

## Evidencia de aprendizaje

Entrega y sustentación de la fase 2 del proyecto (10 %).

## Lectura

Tablas e índices con particiones (Microsoft Learn).

## Videos y recursos

- [Tablas e índices con particiones](https://learn.microsoft.com/es-es/sql/relational-databases/partitions/partitioned-tables-and-indexes)
- [Buscar en YouTube: particionamiento de tablas sql server](https://www.youtube.com/results?search_query=particionamiento+de+tablas+sql+server)
- [Buscar en YouTube: particionamiento de tablas sql server](https://www.youtube.com/results?search_query=particionamiento+de+tablas+sql+server)
