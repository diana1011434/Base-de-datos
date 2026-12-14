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

## ¿Dónde se usa esto?

- **Errores que cuestan:** Un UPDATE sin WHERE en producción puede cambiar el precio de todos los productos. Los DBA prueban con SELECT y usan transacciones.

## Material de clase

- [Taller integral: migración, limpieza, normalización y seguridad](../../material/semana-05/taller-integral.pdf) (PDF, 1.0 MB)

## Explicación

### Qué entra

Conceptos de SGBD, instancia y rol del DBA; comandos de Linux; arquitectura y bases del sistema de SQL Server; instalación; DDL y DML básicos.

### DML con cuidado

`UPDATE` y `DELETE` sin `WHERE` afectan **todas** las filas. Antes de ejecutarlos, prueba el `WHERE` con un `SELECT`. En producción, hazlo dentro de una transacción.

### Integridad básica

`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK` y `DEFAULT` hacen que el motor rechace datos inválidos.

## Diagrama: Familias de SQL

```mermaid
flowchart TD
  S["SQL"] --> DDL["DDL: CREATE, ALTER, DROP, TRUNCATE"]
  S --> DML["DML: SELECT, INSERT, UPDATE, DELETE"]
  S --> DCL["DCL: GRANT, DENY, REVOKE"]
  S --> TCL["TCL: BEGIN, COMMIT, ROLLBACK"]
```

## Diagrama: Modelo de la base Tienda

```mermaid
erDiagram
  PROVEEDORES ||--o{ PRODUCTOS : suministra
  CLIENTES ||--o{ VENTAS : realiza
  VENTAS ||--|{ DETALLE_VENTA : contiene
  PRODUCTOS ||--o{ DETALLE_VENTA : aparece_en
  PROVEEDORES {
    string nit PK
    string nombre
    string ciudad
  }
  CLIENTES {
    int id PK
    string nombre
    string apellido
    string ciudad
    date fecha_nac
  }
  PRODUCTOS {
    int codigo PK
    string nombre
    decimal precio
    int stock
    string nit_proveedor FK
  }
  VENTAS {
    int id PK
    int id_cliente FK
    date fecha
  }
  DETALLE_VENTA {
    int id_venta PK, FK
    int codigo_producto PK, FK
    int cantidad
  }
```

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

## Ejemplos resueltos

### Ejemplo 1: Actualizar con seguridad

Patrón: SELECT para verificar, transacción, comprobar y confirmar.

```sql
-- 1. ¿Qué filas voy a cambiar?
SELECT codigo, nombre, precio FROM productos WHERE nit_proveedor = '900123-1';
-- 2. Cambiar dentro de una transacción
BEGIN TRANSACTION;
UPDATE productos SET precio = precio * 1.10 WHERE nit_proveedor = '900123-1';
-- 3. Verificar
SELECT codigo, nombre, precio FROM productos WHERE nit_proveedor = '900123-1';
-- 4. Confirmar o deshacer
COMMIT;      -- o ROLLBACK;
```

**Por qué funciona:** mientras no hagas COMMIT, puedes volver atrás con ROLLBACK.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. Inserta un cliente nuevo de Bogotá.

<details><summary>Ver solución</summary>

```sql
INSERT INTO clientes (id, nombre, apellido, ciudad, fecha_nac)
VALUES (7, 'Daniela', 'Ruiz', 'Bogotá', '2002-04-18');
```

</details>

2. Diferencia entre DELETE, TRUNCATE y DROP.

<details><summary>Ver solución</summary>

DELETE borra filas (con WHERE, se registra fila por fila); TRUNCATE vacía la tabla; DROP elimina la tabla.

</details>

3. Cambia la ciudad del cliente 4 a Medellín.

<details><summary>Ver solución</summary>

`UPDATE clientes SET ciudad = 'Medellín' WHERE id = 4;`

</details>

### Intermedio

4. Crea la tabla empleados con PK, NOT NULL, UNIQUE, CHECK y DEFAULT.

<details><summary>Ver solución</summary>

Ver el ejemplo “Crear tabla” de la consola de esta semana.

</details>

5. Agrega una columna correo a clientes.

<details><summary>Ver solución</summary>

`ALTER TABLE clientes ADD COLUMN correo TEXT;` (SQL Server: sin COLUMN).

</details>

6. Borra las ventas sin detalle (huérfanas).

<details><summary>Ver solución</summary>

```sql
DELETE FROM ventas WHERE id NOT IN (SELECT id_venta FROM detalle_venta);
```

</details>

### Avanzado

7. Sube 5 % los productos con stock mayor a 50 y baja 5 % los de stock menor a 10, en una sola transacción.

<details><summary>Ver solución</summary>

BEGIN; dos UPDATE con sus WHERE; verifica; COMMIT.

</details>

8. Intenta violar cada restricción de la base Tienda y documenta el mensaje de error de cada una.

<details><summary>Ver solución</summary>

PK repetida, FK inexistente, CHECK de precio o cantidad, NOT NULL en nombre.

</details>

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
- [Buscar en YouTube: sql DDL DML diferencias](https://www.youtube.com/results?search_query=sql+DDL+DML+diferencias)
- [Buscar en YouTube: transacciones sql commit rollback](https://www.youtube.com/results?search_query=transacciones+sql+commit+rollback)

## Código en este repositorio

- [Parras_Introduccion-al-lenguaje-SQL.pdf](../../Parras_Introduccion-al-lenguaje-SQL.pdf)
