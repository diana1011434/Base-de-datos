# Semana 11: Seguridad: logins, usuarios, roles y privilegios

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Quién entra y qué puede hacer. Segundo parcial del curso.

**Parcial 2 (10 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-11

## Objetivos

- Diferenciar login (instancia) y usuario (base de datos).
- Administrar permisos con GRANT, DENY y REVOKE, y roles fijos y propios.
- Aplicar el principio de mínimo privilegio.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Caso: filtración de datos por un usuario con demasiados permisos |
| 40 min | Logins, usuarios, roles fijos de servidor y de base, roles propios |
| 50 min | Laboratorio: matriz de permisos |
| 15 min | Repaso para el parcial |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 15 min | Indicaciones |
| 90 min | Parcial individual (teórico y práctico) |
| 15 min | Cierre |

## ¿Dónde se usa esto?

- **Filtraciones de datos:** La mayoría de fugas de información vienen de cuentas con más permisos de los necesarios o contraseñas débiles.
- **Ley 1581 de 2012:** En Colombia la protección de datos personales obliga a las organizaciones a controlar quién accede a ellos.

## Explicación

### Login y usuario

El **login** permite entrar a la instancia (autenticación de SQL Server o de Windows/Active Directory). El **usuario** se crea en cada base y se asocia a un login: sin usuario, el login no ve la base.

### Roles

Los roles agrupan permisos. Fijos de servidor: `sysadmin`, `securityadmin`… Fijos de base: `db_owner`, `db_datareader`, `db_datawriter`. Lo ideal es crear roles propios por función del negocio.

### GRANT, DENY, REVOKE

`GRANT` concede; `DENY` niega explícitamente y **gana** sobre cualquier GRANT; `REVOKE` quita un GRANT o un DENY anterior.

### Mínimo privilegio

Cada usuario recibe solo lo que necesita para su trabajo. Nadie trabaja como `sa` ni como `db_owner` en el día a día.

## Diagrama: Login, usuario y rol

Los permisos se dan al rol; las personas se agregan al rol.

```mermaid
flowchart LR
  L["Login (nivel instancia)<br>ana_ventas"] --> U["Usuario (nivel base)<br>en Tienda"]
  U --> R["Rol de base<br>rol_ventas"]
  R --> P1["SELECT en ventas"]
  R --> P2["INSERT en ventas"]
  R -. "DENY" .-> P3["productos.precio_costo"]
```

## Diagrama: Principio de mínimo privilegio

```mermaid
flowchart TD
  A["¿Qué necesita hacer?"] --> B{"¿Solo leer reportes?"}
  B -- Sí --> C["db_datareader o SELECT en vistas"]
  B -- No --> D{"¿Registrar datos?"}
  D -- Sí --> E["INSERT/UPDATE en tablas puntuales"]
  D -- No --> F{"¿Administrar?"}
  F -- Sí --> G["db_owner solo en su base"]
```

## Código de ejemplo

```sql
-- 1. Login en la instancia con política de contraseñas
CREATE LOGIN ana WITH PASSWORD = 'Cambiar#2027', CHECK_POLICY = ON, CHECK_EXPIRATION = ON;

-- 2. Usuario en la base
USE Tienda;
CREATE USER ana FOR LOGIN ana;

-- 3. Rol propio por función
CREATE ROLE rol_consulta;
GRANT SELECT ON SCHEMA::ventas TO rol_consulta;
DENY SELECT ON ventas.clientes(documento) TO rol_consulta;   -- columna sensible
ALTER ROLE rol_consulta ADD MEMBER ana;

-- 4. Verificar permisos efectivos
EXECUTE AS USER = 'ana';
SELECT * FROM fn_my_permissions('ventas.facturas', 'OBJECT');
REVERT;
```

## Ejemplos resueltos

### Ejemplo 1: Seguridad por roles

Crea el login, el usuario y un rol con permisos mínimos.

```sql
CREATE LOGIN ana_ventas WITH PASSWORD = 'V3ntas#2027', CHECK_POLICY = ON;
USE Tienda;
CREATE USER ana_ventas FOR LOGIN ana_ventas;
CREATE ROLE rol_ventas;
GRANT SELECT, INSERT ON SCHEMA::ventas TO rol_ventas;
DENY SELECT ON dbo.productos(precio_costo) TO rol_ventas;
ALTER ROLE rol_ventas ADD MEMBER ana_ventas;

-- Probar con su identidad
EXECUTE AS USER = 'ana_ventas';
SELECT * FROM fn_my_permissions(NULL, 'DATABASE');
REVERT;
```

**Por qué funciona:** DENY gana sobre GRANT; EXECUTE AS permite comprobar los permisos sin conocer la contraseña.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. Diferencia entre login y usuario.

<details><summary>Ver solución</summary>

El login entra a la instancia; el usuario representa ese login dentro de una base.

</details>

2. ¿Qué gana si un rol tiene GRANT y otro DENY sobre el mismo objeto?

<details><summary>Ver solución</summary>

DENY.

</details>

3. Quita el permiso de borrar en clientes a rol_ventas.

<details><summary>Ver solución</summary>

`REVOKE DELETE ON clientes FROM rol_ventas;`

</details>

### Intermedio

4. Crea un rol rol_reportes que solo pueda leer vistas del esquema reportes.

<details><summary>Ver solución</summary>

`CREATE ROLE rol_reportes; GRANT SELECT ON SCHEMA::reportes TO rol_reportes;`

</details>

5. Lista los miembros de cada rol de la base.

<details><summary>Ver solución</summary>

```sql
SELECT r.name AS rol, m.name AS miembro
FROM sys.database_role_members rm
JOIN sys.database_principals r ON r.principal_id = rm.role_principal_id
JOIN sys.database_principals m ON m.principal_id = rm.member_principal_id;
```

</details>

6. Deshabilita el login sa y verifica.

<details><summary>Ver solución</summary>

`ALTER LOGIN sa DISABLE; SELECT name, is_disabled FROM sys.sql_logins;`

</details>

### Avanzado

7. Matriz de permisos de tu proyecto: roles en filas, tablas en columnas y S/I/U/D en cada celda. Implementa el script.

<details><summary>Ver solución</summary>

Un CREATE ROLE y sus GRANT por cada fila de la matriz.

</details>

8. Encuentra los usuarios con permisos de db_owner o sysadmin y justifica si deben tenerlos.

<details><summary>Ver solución</summary>

Consulta sys.server_role_members y sys.database_role_members.

</details>

## Taller en clase

1. Diseña la matriz de roles y permisos de tu proyecto (roles × objetos × permisos).
2. Implementa en tu servidor los logins, usuarios y roles de la matriz.
3. Prueba con `EXECUTE AS` que cada usuario puede solo lo que debe.
4. En el laboratorio, construye un caso en que un DENY bloquee un permiso heredado de un rol.

## Reto de la semana

Crea una vista que oculte el documento del cliente y da permiso solo sobre la vista, no sobre la tabla.

## Evidencia de aprendizaje

Parcial del segundo corte (10 %).

## Lectura

Seguridad en SQL Server: entidades de seguridad y permisos (Microsoft Learn).

## Videos y recursos

- [Entidades de seguridad (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/security/authentication-access/principals-database-engine)
- [Buscar en YouTube: sql server login usuario roles permisos](https://www.youtube.com/results?search_query=sql+server+login+usuario+roles+permisos)
- [Buscar en YouTube: sql server logins usuarios roles permisos](https://www.youtube.com/results?search_query=sql+server+logins+usuarios+roles+permisos)
- [Buscar en YouTube: principio de minimo privilegio bases de datos](https://www.youtube.com/results?search_query=principio+de+minimo+privilegio+bases+de+datos)
