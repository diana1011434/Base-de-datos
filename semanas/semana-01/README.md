# Semana 1: Fundamentos de la administración de bases de datos

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Presentación del curso, SQL Server y el proyecto. ¿Qué hace un DBA y por qué las organizaciones lo necesitan?

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-1

## Objetivos

- Conocer la planeación, la evaluación y el proyecto del curso.
- Diferenciar base de datos, SGBD e instancia.
- Ejecutar las primeras consultas sobre una base de datos de práctica.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 20 min | Presentación: docente, estudiantes, reglas y aula virtual |
| 35 min | Datos, base de datos, SGBD, instancia; el rol del DBA |
| 50 min | Consola SQL: primeras consultas sobre la base Tienda |
| 15 min | Conformación de equipos del proyecto |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 15 min | Repaso |
| 40 min | SQL Server: ediciones, herramientas (SSMS, Azure Data Studio, sqlcmd) |
| 50 min | Caso de uso del proyecto: lectura y análisis |
| 15 min | Quiz |

## ¿Dónde se usa esto?

- **Bancos:** Un banco no puede perder una sola transacción ni detenerse en horario laboral: el DBA garantiza respaldos, alta disponibilidad y seguridad.
- **Salud:** Las historias clínicas son datos sensibles: el DBA controla quién las ve y audita cada acceso.
- **Comercio electrónico:** En días de descuentos las consultas se multiplican; el DBA afina índices y monitorea para que la tienda no se caiga.

## Material de clase

- [Clase de apertura: del problema real al SGBD](../../material/semana-01/clase-de-apertura.pdf) (PDF, 3.9 MB)
- [Presentación del curso](../../material/semana-01/presentacion-del-curso.pdf) (PDF, 2.2 MB)
- [El arquitecto de datos: fundamentos de bases relacionales](../../material/semana-01/el-arquitecto-de-datos.pdf) (PDF, 2.2 MB)
- [Audio: la arquitectura invisible de los datos](../../material/semana-01/arquitectura-invisible-de-los-datos.m4a) (audio, 52.9 MB)

## Explicación

### Base de datos y SGBD

Una **base de datos** es un conjunto organizado de datos relacionados. El **SGBD** (SQL Server, Oracle, PostgreSQL, MySQL) es el software que los guarda, protege y permite consultarlos con SQL.

### Instancia

Una **instancia** es el motor en ejecución (procesos y memoria) que atiende las bases de datos. Un servidor puede tener varias instancias; cada una, varias bases.

### El DBA

El administrador de bases de datos garantiza cuatro cosas: **disponibilidad** (que funcione), **integridad** (que los datos sean correctos), **seguridad** (que solo acceda quien debe) y **desempeño** (que responda rápido).

### SQL

Lenguaje estándar. **DDL** define estructuras (CREATE, ALTER, DROP). **DML** manipula datos (SELECT, INSERT, UPDATE, DELETE). **DCL** controla permisos (GRANT, REVOKE). **TCL** maneja transacciones (COMMIT, ROLLBACK).

## Diagrama: Modelo de la base de práctica “Tienda”

Es la base que usa la consola SQL de este sitio en todas las semanas.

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

## Diagrama: Del usuario a los datos

```mermaid
flowchart LR
  U["Usuario o aplicación"] -->|"SQL"| I["Instancia de SQL Server<br>(procesos + memoria)"]
  I --> B1[("Base Tienda")]
  I --> B2[("Base Nómina")]
  I --> S[("Bases del sistema:<br>master, model, msdb, tempdb")]
  D["DBA"] -. "instala, asegura, respalda,<br>monitorea, afina" .-> I
```

## Primeras consultas

```sql
-- ¿Qué bases de datos hay en la instancia? (SQL Server)
SELECT name, create_date, state_desc FROM sys.databases;

-- Usar una base y consultar
USE Tienda;
SELECT TOP 5 nombre, precio
FROM dbo.productos
ORDER BY precio DESC;

-- Versión del motor
SELECT @@VERSION;
```

## Ejemplos resueltos

### Ejemplo 1: Primer reporte para la gerencia

¿Cuántos productos tiene cada proveedor y cuál es su precio promedio?

```sql
SELECT pr.nombre AS proveedor,
       COUNT(p.codigo) AS productos,
       ROUND(AVG(p.precio), 0) AS precio_promedio
FROM proveedores pr
LEFT JOIN productos p ON p.nit_proveedor = pr.nit
GROUP BY pr.nombre
ORDER BY productos DESC;
```

Salida / resultado:

```text
proveedor                 | productos | precio_promedio
Tecnoandina SAS           | ...       | ...
```

**Por qué funciona:** pruébala en la consola de esta semana: LEFT JOIN incluye proveedores sin productos.

## Ejercicios de práctica (9)

Intenta cada uno antes de abrir la solución.

### Básico

1. Diferencia entre base de datos, SGBD e instancia.

<details><summary>Ver solución</summary>

Base: los datos organizados. SGBD: el software. Instancia: el motor en ejecución que atiende las bases.

</details>

2. Nombra 4 responsabilidades del DBA.

<details><summary>Ver solución</summary>

Disponibilidad, integridad, seguridad y desempeño (también respaldo, instalación, monitoreo).

</details>

3. En la consola: muestra todos los productos ordenados por precio de mayor a menor.

<details><summary>Ver solución</summary>

`SELECT * FROM productos ORDER BY precio DESC;`

</details>

4. Clasifica en DDL, DML, DCL o TCL: CREATE, UPDATE, GRANT, ROLLBACK, DELETE, ALTER.

<details><summary>Ver solución</summary>

DDL, DML, DCL, TCL, DML, DDL.

</details>

### Intermedio

5. Clientes nacidos después del año 2000.

<details><summary>Ver solución</summary>

```sql
SELECT nombre, apellido, fecha_nac FROM clientes
WHERE fecha_nac >= '2000-01-01';
```

</details>

6. Productos con stock menor a 20, con el nombre del proveedor.

<details><summary>Ver solución</summary>

```sql
SELECT p.nombre, p.stock, pr.nombre AS proveedor
FROM productos p JOIN proveedores pr ON pr.nit = p.nit_proveedor
WHERE p.stock < 20;
```

</details>

7. ¿Cuántos clientes hay por ciudad?

<details><summary>Ver solución</summary>

```sql
SELECT ciudad, COUNT(*) AS clientes FROM clientes GROUP BY ciudad;
```

</details>

### Avanzado

8. El producto más caro de cada proveedor.

<details><summary>Ver solución</summary>

```sql
SELECT pr.nombre, p.nombre, p.precio
FROM productos p JOIN proveedores pr ON pr.nit = p.nit_proveedor
WHERE p.precio = (SELECT MAX(p2.precio) FROM productos p2 WHERE p2.nit_proveedor = p.nit_proveedor);
```

</details>

9. Escribe un informe de una página: ¿qué pasaría en una clínica si no hubiera DBA durante un mes?

<details><summary>Ver solución</summary>

Piensa en respaldos que fallan sin que nadie lo note, discos llenos, usuarios con permisos excesivos y consultas lentas.

</details>

## Taller en clase

1. Con la consola de este sitio, consulta: todos los productos, los clientes de Bogotá y los productos con stock menor a 20.
2. Escribe con tus palabras qué hace un DBA en un banco, en un hospital y en una tienda en línea.
3. Lee el caso de uso del proyecto e identifica las entidades principales.
4. Investiga las ediciones de SQL Server (Express, Developer, Standard, Enterprise) y cuál usarías para practicar.

## Reto de la semana

Encuentra con SQL el producto más caro de cada proveedor.

## Evidencia de aprendizaje

Conformación de equipos y análisis del caso del proyecto.

## Trabajo autónomo

Crea una máquina virtual en VirtualBox para la semana 2 (2 CPU, 4 GB de RAM, 40 GB de disco).

## Videos y recursos

- [Documentación de SQL Server](https://learn.microsoft.com/es-es/sql/sql-server/)
- [Buscar en YouTube: que es un administrador de bases de datos DBA](https://www.youtube.com/results?search_query=que+es+un+administrador+de+bases+de+datos+DBA)
- [Buscar en YouTube: que hace un administrador de bases de datos DBA](https://www.youtube.com/results?search_query=que+hace+un+administrador+de+bases+de+datos+DBA)
- [Buscar en YouTube: sql server introduccion](https://www.youtube.com/results?search_query=sql+server+introduccion)

## Código en este repositorio

- [Caso de Uso.pdf](../../Caso%20de%20Uso.pdf)
- [Parras_Introduccion-al-lenguaje-SQL.pdf](../../Parras_Introduccion-al-lenguaje-SQL.pdf)
- [Presentación BD.pptx](../../Presentación%20BD.pptx)
