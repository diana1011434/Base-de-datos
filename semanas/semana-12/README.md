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

## Explicación

### Autenticación

Con autenticación de Windows/Active Directory, las contraseñas las administra el directorio corporativo. La de SQL Server guarda las credenciales en la instancia y debe usar `CHECK_POLICY`.

### Auditoría

**SQL Server Audit** registra quién hizo qué y cuándo (inicios de sesión fallidos, cambios de permisos, lecturas de tablas sensibles). Es exigida por normas como la Ley 1581 de 2012 de protección de datos personales.

### Cifrado

**TDE** cifra los archivos en disco y los respaldos. **Always Encrypted** cifra columnas para que ni el DBA vea los datos. Las conexiones se cifran con TLS.

### Enmascaramiento

**Dynamic Data Masking** muestra datos parcialmente ocultos (`XXXX-1234`) a usuarios sin permiso `UNMASK`.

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
