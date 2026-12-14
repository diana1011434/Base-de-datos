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

## Explicación

### Base de datos y SGBD

Una **base de datos** es un conjunto organizado de datos relacionados. El **SGBD** (SQL Server, Oracle, PostgreSQL, MySQL) es el software que los guarda, protege y permite consultarlos con SQL.

### Instancia

Una **instancia** es el motor en ejecución (procesos y memoria) que atiende las bases de datos. Un servidor puede tener varias instancias; cada una, varias bases.

### El DBA

El administrador de bases de datos garantiza cuatro cosas: **disponibilidad** (que funcione), **integridad** (que los datos sean correctos), **seguridad** (que solo acceda quien debe) y **desempeño** (que responda rápido).

### SQL

Lenguaje estándar. **DDL** define estructuras (CREATE, ALTER, DROP). **DML** manipula datos (SELECT, INSERT, UPDATE, DELETE). **DCL** controla permisos (GRANT, REVOKE). **TCL** maneja transacciones (COMMIT, ROLLBACK).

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

## Código en este repositorio

- [Caso de Uso.pdf](../../Caso%20de%20Uso.pdf)
- [Parras_Introduccion-al-lenguaje-SQL.pdf](../../Parras_Introduccion-al-lenguaje-SQL.pdf)
- [Presentación BD.pptx](../../Presentación%20BD.pptx)
