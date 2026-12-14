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

## Explicación

### ¿Por qué particionar?

Una tabla enorme se divide en partes según una columna (normalmente la fecha). Se puede respaldar, mover o borrar una partición completa en segundos, y las consultas por rango leen solo las particiones necesarias.

### Función y esquema

La **función** define los límites (por ejemplo, años). El **esquema** dice en qué grupo de archivos va cada partición. La tabla se crea sobre el esquema.

### Particionamiento lógico

Sin particionar físicamente, también se pueden separar datos históricos en tablas o bases distintas. El particionamiento no reemplaza un buen índice.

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
