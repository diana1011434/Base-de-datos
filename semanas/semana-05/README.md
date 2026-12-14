# Semana 5: Parcial 1: repaso de SQL y administración básica

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Repaso de DDL y DML, y primer parcial del curso.

**Parcial 1 (10 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-5

## Objetivos

- Repasar las sentencias DDL y DML que usará un DBA.
- Demostrar lo aprendido en el primer corte.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Dudas del corte |
| 50 min | Repaso práctico en la consola: SELECT, INSERT, UPDATE, DELETE, CREATE TABLE |
| 40 min | Simulacro de preguntas del parcial |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 15 min | Indicaciones |
| 90 min | Parcial individual (teórico y práctico) |
| 15 min | Cierre |

## Explicación

### Qué entra

Conceptos de SGBD, instancia y rol del DBA; comandos de Linux; arquitectura y bases del sistema de SQL Server; instalación; DDL y DML básicos.

### DML con cuidado

`UPDATE` y `DELETE` sin `WHERE` afectan **todas** las filas. Antes de ejecutarlos, prueba el `WHERE` con un `SELECT`. En producción, hazlo dentro de una transacción.

### Integridad básica

`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK` y `DEFAULT` hacen que el motor rechace datos inválidos.

## Código de ejemplo

```sql
-- Probar primero con SELECT
SELECT * FROM dbo.productos WHERE stock = 0;

-- Luego modificar dentro de una transacción
BEGIN TRANSACTION;
UPDATE dbo.productos SET precio = precio * 1.05 WHERE nit_proveedor = '900123-1';
SELECT codigo, nombre, precio FROM dbo.productos WHERE nit_proveedor = '900123-1';
-- Si todo está bien:
COMMIT;
-- Si algo salió mal:
-- ROLLBACK;
```

## Taller en clase

1. En la consola: crea la tabla `empleados` con todas las restricciones vistas e inserta 5 registros.
2. Sube 10 % el precio de los productos de un proveedor y verifica antes y después.
3. Intenta violar cada restricción y anota el mensaje de error.

## Evidencia de aprendizaje

Parcial del primer corte (10 %).

## Lectura

Parras, Introducción al lenguaje SQL (en el repositorio).

## Videos y recursos

- [Referencia de Transact-SQL](https://learn.microsoft.com/es-es/sql/t-sql/language-reference)

## Código en este repositorio

- [Parras_Introduccion-al-lenguaje-SQL.pdf](../../Parras_Introduccion-al-lenguaje-SQL.pdf)
