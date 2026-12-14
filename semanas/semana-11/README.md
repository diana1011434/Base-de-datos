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

## Explicación

### Login y usuario

El **login** permite entrar a la instancia (autenticación de SQL Server o de Windows/Active Directory). El **usuario** se crea en cada base y se asocia a un login: sin usuario, el login no ve la base.

### Roles

Los roles agrupan permisos. Fijos de servidor: `sysadmin`, `securityadmin`… Fijos de base: `db_owner`, `db_datareader`, `db_datawriter`. Lo ideal es crear roles propios por función del negocio.

### GRANT, DENY, REVOKE

`GRANT` concede; `DENY` niega explícitamente y **gana** sobre cualquier GRANT; `REVOKE` quita un GRANT o un DENY anterior.

### Mínimo privilegio

Cada usuario recibe solo lo que necesita para su trabajo. Nadie trabaja como `sa` ni como `db_owner` en el día a día.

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
