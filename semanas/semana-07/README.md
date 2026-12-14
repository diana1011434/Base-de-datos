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

## Explicación

### CREATE DATABASE

Define el nombre, los archivos (`.mdf`, `.ndf`, `.ldf`), su tamaño inicial y su crecimiento. Un crecimiento en MB fijos es más predecible que en porcentaje.

### Grupos de archivos

Permiten repartir tablas e índices en distintos discos y respaldar por partes. El grupo `PRIMARY` existe siempre.

### Esquemas

Contenedores lógicos de objetos: `ventas.facturas`, `rrhh.empleados`. Facilitan dar permisos por área.

### Tipos y restricciones

Escoge el tipo más pequeño que sirva (`INT`, `DECIMAL(12,2)` para dinero, `NVARCHAR` para texto con tildes, `DATE`). Las restricciones protegen la integridad aunque la aplicación falle.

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
