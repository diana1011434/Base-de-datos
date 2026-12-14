# Semana 12: Socialización del segundo corte y seguridad avanzada

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Retroalimentación del parcial 2; autenticación, políticas de contraseña, auditoría y cifrado.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-12

## Objetivos

- Revisar los resultados del segundo corte.
- Configurar políticas de contraseña y auditoría.
- Conocer las opciones de cifrado de SQL Server.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 40 min | Socialización: parcial 2 y fase 2 |
| 20 min | Autenticación de SQL Server vs. Windows/AD |
| 45 min | Políticas de contraseña y auditoría |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 35 min | Cifrado: TDE, Always Encrypted, cifrado de conexiones; enmascaramiento dinámico |
| 60 min | Taller: auditoría del proyecto |
| 15 min | Quiz |

## ¿Dónde se usa esto?

- **Auditorías:** Entes de control y auditores piden saber quién leyó o cambió datos sensibles y cuándo.
- **Datos en reposo:** Si alguien roba el disco o un respaldo, el cifrado (TDE) impide leer los datos.

## Explicación

### Autenticación

Con autenticación de Windows/Active Directory, las contraseñas las administra el directorio corporativo. La de SQL Server guarda las credenciales en la instancia y debe usar `CHECK_POLICY`.

### Auditoría

**SQL Server Audit** registra quién hizo qué y cuándo (inicios de sesión fallidos, cambios de permisos, lecturas de tablas sensibles). Es exigida por normas como la Ley 1581 de 2012 de protección de datos personales.

### Cifrado

**TDE** cifra los archivos en disco y los respaldos. **Always Encrypted** cifra columnas para que ni el DBA vea los datos. Las conexiones se cifran con TLS.

### Enmascaramiento

**Dynamic Data Masking** muestra datos parcialmente ocultos (`XXXX-1234`) a usuarios sin permiso `UNMASK`.

## Diagrama: Capas de seguridad

```mermaid
flowchart TD
  A["Red: firewall, puerto 1433 restringido"] --> B["Instancia: logins, políticas de contraseña"]
  B --> C["Base: usuarios, roles, permisos"]
  C --> D["Objeto: GRANT/DENY por tabla o columna"]
  D --> E["Datos: cifrado TDE, Always Encrypted, enmascaramiento"]
  E --> F["Auditoría: quién hizo qué y cuándo"]
```

## Diagrama: Jerarquía de cifrado de TDE

Respalda el certificado: sin él no podrás restaurar la base en otro servidor.

```mermaid
flowchart TD
  SMK["Service Master Key"] --> DMK["Database Master Key (master)"]
  DMK --> CERT["Certificado"]
  CERT --> DEK["Database Encryption Key"]
  DEK --> DB[("Archivos de la base cifrados")]
```

## Código de ejemplo

```sql
-- Auditoría de inicios de sesión fallidos
USE master;
CREATE SERVER AUDIT aud_seguridad
    TO FILE (FILEPATH = '/var/opt/mssql/audit/');
ALTER SERVER AUDIT aud_seguridad WITH (STATE = ON);
CREATE SERVER AUDIT SPECIFICATION spec_logins
    FOR SERVER AUDIT aud_seguridad
    ADD (FAILED_LOGIN_GROUP)
    WITH (STATE = ON);

-- Enmascaramiento dinámico de una columna
USE Tienda;
ALTER TABLE ventas.clientes
    ALTER COLUMN documento ADD MASKED WITH (FUNCTION = 'partial(0,"XXXXXX",4)');

-- Leer la auditoría
SELECT event_time, action_id, server_principal_name, succeeded
FROM sys.fn_get_audit_file('/var/opt/mssql/audit/*.sqlaudit', DEFAULT, DEFAULT);
```

## Ejemplos resueltos

### Ejemplo 1: Auditoría de accesos a una tabla

Registra cada SELECT y UPDATE sobre clientes.

```sql
USE master;
CREATE SERVER AUDIT aud_tienda TO FILE (FILEPATH = '/var/opt/mssql/audit/');
ALTER SERVER AUDIT aud_tienda WITH (STATE = ON);

USE Tienda;
CREATE DATABASE AUDIT SPECIFICATION aud_clientes
FOR SERVER AUDIT aud_tienda
ADD (SELECT, UPDATE ON dbo.clientes BY public)
WITH (STATE = ON);

-- Leer lo registrado
SELECT event_time, server_principal_name, statement
FROM sys.fn_get_audit_file('/var/opt/mssql/audit/*.sqlaudit', DEFAULT, DEFAULT);
```

**Por qué funciona:** la carpeta de auditoría debe existir y pertenecer al usuario mssql.

### Ejemplo 2: Enmascaramiento dinámico

Los usuarios sin permiso UNMASK ven el dato oculto.

```sql
ALTER TABLE clientes ALTER COLUMN correo
    ADD MASKED WITH (FUNCTION = 'email()');
-- Un usuario sin UNMASK ve: aXXX@XXXX.com
```

## Ejercicios de práctica (7)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué protege TDE y qué no protege?

<details><summary>Ver solución</summary>

Protege los archivos y respaldos en disco; no protege de un usuario con permisos que consulta la tabla.

</details>

2. Activa la política de expiración de contraseña en un login.

<details><summary>Ver solución</summary>

`ALTER LOGIN ana_ventas WITH CHECK_EXPIRATION = ON;`

</details>

### Intermedio

3. Habilita TDE en una base de prueba.

<details><summary>Ver solución</summary>

```sql
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Clave#Maestra2027';
CREATE CERTIFICATE cert_tde WITH SUBJECT = 'TDE Tienda';
USE Tienda;
CREATE DATABASE ENCRYPTION KEY WITH ALGORITHM = AES_256
  ENCRYPTION BY SERVER CERTIFICATE cert_tde;
ALTER DATABASE Tienda SET ENCRYPTION ON;
```

</details>

4. Respalda el certificado de TDE con su llave privada.

<details><summary>Ver solución</summary>

`BACKUP CERTIFICATE cert_tde TO FILE = '…cer' WITH PRIVATE KEY (FILE = '…pvk', ENCRYPTION BY PASSWORD = '…');`

</details>

5. Enmascara el teléfono dejando visibles los 3 últimos dígitos.

<details><summary>Ver solución</summary>

`MASKED WITH (FUNCTION = 'partial(0,"XXXXXXX",3)')`

</details>

### Avanzado

6. Diseña la política de seguridad de tu proyecto (una página): roles, contraseñas, auditoría, cifrado y revisión periódica.

<details><summary>Ver solución</summary>

Relaciona cada medida con un riesgo concreto.

</details>

7. Detecta intentos fallidos de inicio de sesión en el errorlog.

<details><summary>Ver solución</summary>

`EXEC xp_readerrorlog 0, 1, N'Login failed';`

</details>

## Taller en clase

1. Activa una auditoría de inicios de sesión fallidos y provoca tres intentos fallidos; revisa el registro.
2. Aplica enmascaramiento a dos columnas sensibles de tu proyecto.
3. Redacta la política de contraseñas y de acceso de tu proyecto (una página).
4. Relaciona tu proyecto con la Ley 1581 de 2012: ¿qué datos personales maneja y cómo los proteges?

## Reto de la semana

Configura TDE en una base de prueba y verifica que el respaldo no se puede restaurar en otra instancia sin el certificado.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

SQL Server Audit y cifrado (Microsoft Learn).

## Videos y recursos

- [SQL Server Audit (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/security/auditing/sql-server-audit-database-engine)
- [Enmascaramiento dinámico de datos](https://learn.microsoft.com/es-es/sql/relational-databases/security/dynamic-data-masking)
- [Buscar en YouTube: sql server auditoria](https://www.youtube.com/results?search_query=sql+server+auditoria)
- [Buscar en YouTube: transparent data encryption sql server](https://www.youtube.com/results?search_query=transparent+data+encryption+sql+server)
