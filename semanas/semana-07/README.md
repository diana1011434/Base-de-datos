# Semana 7: Instanciación: creación de bases, archivos, tablas y relaciones

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Crear una base de datos como lo hace un DBA: archivos, grupos de archivos, esquemas, tablas y restricciones.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-7

## Objetivos

- Crear una base de datos definiendo sus archivos de datos y de log.
- Organizar objetos en esquemas.
- Crear tablas relacionadas con todas sus restricciones de integridad.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | ¿Qué pasa en el disco cuando escribes CREATE DATABASE? |
| 40 min | CREATE DATABASE con archivos, crecimiento y grupos de archivos |
| 50 min | Taller: crear la base del proyecto |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | Esquemas, tablas, tipos de datos, claves y restricciones |
| 60 min | Laboratorio: restricciones en acción |
| 15 min | Quiz |

## ¿Dónde se usa esto?

- **Planear antes de crear:** En producción una base se crea pensando en su crecimiento: tamaño inicial, crecimiento en MB y discos separados para datos y log.
- **Integridad en el motor:** Aunque la aplicación tenga errores, las restricciones de la base impiden guardar datos inválidos.

## Explicación

### CREATE DATABASE

Define el nombre, los archivos (`.mdf`, `.ndf`, `.ldf`), su tamaño inicial y su crecimiento. Un crecimiento en MB fijos es más predecible que en porcentaje.

### Grupos de archivos

Permiten repartir tablas e índices en distintos discos y respaldar por partes. El grupo `PRIMARY` existe siempre.

### Esquemas

Contenedores lógicos de objetos: `ventas.facturas`, `rrhh.empleados`. Facilitan dar permisos por área.

### Tipos y restricciones

Escoge el tipo más pequeño que sirva (`INT`, `DECIMAL(12,2)` para dinero, `NVARCHAR` para texto con tildes, `DATE`). Las restricciones protegen la integridad aunque la aplicación falle.

## Diagrama: Archivos y grupos de archivos de una base

```mermaid
flowchart TD
  DB[("Base Tienda")] --> FG1["Grupo PRIMARY"]
  DB --> FG2["Grupo HISTORICO"]
  DB --> LOG["Log: Tienda_log.ldf"]
  FG1 --> F1["Tienda.mdf"]
  FG2 --> F2["Tienda_hist.ndf (otro disco)"]
```

## Diagrama: Esquemas y tablas

En SQL Server se crean como ventas.clientes y ventas.facturas.

```mermaid
erDiagram
  CLIENTES ||--o{ FACTURAS : genera
  CLIENTES {
    int id PK
    string documento UK
    string nombre
    string ciudad
  }
  FACTURAS {
    int id PK
    int id_cliente FK
    datetime fecha
    decimal total
  }
```

## Código de ejemplo

```sql
CREATE DATABASE Tienda
ON PRIMARY (
    NAME = Tienda_datos,
    FILENAME = '/var/opt/mssql/data/Tienda.mdf',
    SIZE = 100MB, FILEGROWTH = 50MB
)
LOG ON (
    NAME = Tienda_log,
    FILENAME = '/var/opt/mssql/data/Tienda_log.ldf',
    SIZE = 50MB, FILEGROWTH = 25MB
);
GO
USE Tienda;
GO
CREATE SCHEMA ventas;
GO
CREATE TABLE ventas.clientes (
    id INT IDENTITY(1,1) CONSTRAINT PK_clientes PRIMARY KEY,
    documento VARCHAR(15) NOT NULL CONSTRAINT UQ_clientes_doc UNIQUE,
    nombre NVARCHAR(60) NOT NULL,
    ciudad NVARCHAR(40) NOT NULL CONSTRAINT DF_clientes_ciudad DEFAULT N'Bogotá',
    fecha_nac DATE NULL CONSTRAINT CK_clientes_edad CHECK (fecha_nac < GETDATE())
);
CREATE TABLE ventas.facturas (
    id INT IDENTITY PRIMARY KEY,
    id_cliente INT NOT NULL CONSTRAINT FK_facturas_clientes
        REFERENCES ventas.clientes(id),
    fecha DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    total DECIMAL(14,2) NOT NULL CHECK (total >= 0)
);
```

## Ejemplos resueltos

### Ejemplo 1: Restricciones con nombre

Nombrar las restricciones facilita leer los errores y mantenerlas.

```sql
ALTER TABLE ventas.facturas
    ADD CONSTRAINT CK_facturas_total CHECK (total >= 0);

ALTER TABLE ventas.facturas
    ADD CONSTRAINT FK_facturas_clientes
    FOREIGN KEY (id_cliente) REFERENCES ventas.clientes(id)
    ON DELETE NO ACTION ON UPDATE CASCADE;

-- Ver las restricciones de una tabla
SELECT name, type_desc FROM sys.objects
WHERE parent_object_id = OBJECT_ID('ventas.facturas');
```

**Por qué funciona:** ON DELETE NO ACTION impide borrar un cliente que tiene facturas.

## Ejercicios de práctica (7)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué extensión tienen el archivo primario, los secundarios y el log?

<details><summary>Ver solución</summary>

.mdf, .ndf, .ldf.

</details>

2. ¿Qué tipo de dato usarías para: documento, nombre con tildes, fecha de nacimiento, valor en pesos?

<details><summary>Ver solución</summary>

VARCHAR(15), NVARCHAR(60), DATE, DECIMAL(14,2).

</details>

### Intermedio

3. Crea la base Colegio con un archivo de datos de 50 MB que crece 25 MB y un log de 20 MB.

<details><summary>Ver solución</summary>

Ver el código de ejemplo de la semana y ajusta nombres y tamaños.

</details>

4. Crea el esquema academico y las tablas estudiantes y matriculas con sus restricciones.

<details><summary>Ver solución</summary>

PK en ambas, FK de matriculas a estudiantes, CHECK en la nota (0 a 5).

</details>

5. Agrega una restricción UNIQUE al correo de estudiantes.

<details><summary>Ver solución</summary>

`ALTER TABLE academico.estudiantes ADD CONSTRAINT UQ_est_correo UNIQUE (correo);`

</details>

### Avanzado

6. Agrega un grupo de archivos HISTORICO y crea en él la tabla matriculas_2025.

<details><summary>Ver solución</summary>

`ALTER DATABASE Colegio ADD FILEGROUP HISTORICO; ALTER DATABASE Colegio ADD FILE (…) TO FILEGROUP HISTORICO; CREATE TABLE … ON HISTORICO;`

</details>

7. Escribe el script completo (idempotente) que cree la base de tu proyecto solo si no existe.

<details><summary>Ver solución</summary>

`IF DB_ID('Proyecto') IS NULL CREATE DATABASE Proyecto …`

</details>

## Taller en clase

1. Crea en tu servidor la base del proyecto con archivos de datos y de log definidos y crecimiento en MB.
2. Crea al menos dos esquemas y las tablas del modelo con todas sus restricciones nombradas.
3. Verifica los archivos creados con `sys.master_files`.
4. En la consola de este sitio, intenta violar cada restricción y documenta los mensajes.

## Reto de la semana

Agrega un segundo grupo de archivos para las tablas históricas y mueve una tabla a ese grupo.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

CREATE DATABASE y CREATE TABLE en Transact-SQL (Microsoft Learn).

## Videos y recursos

- [CREATE DATABASE (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/t-sql/statements/create-database-transact-sql)
- [Buscar en YouTube: crear base de datos sql server archivos mdf ldf](https://www.youtube.com/results?search_query=crear+base+de+datos+sql+server+archivos+mdf+ldf)
- [Buscar en YouTube: crear base de datos sql server filegroups](https://www.youtube.com/results?search_query=crear+base+de+datos+sql+server+filegroups)
- [Buscar en YouTube: restricciones sql primary foreign check](https://www.youtube.com/results?search_query=restricciones+sql+primary+foreign+check)
