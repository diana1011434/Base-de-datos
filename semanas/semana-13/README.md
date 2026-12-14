# Semana 13: Integridad de datos: respaldo y restauración

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Tipos de respaldo, modelos de recuperación y cómo volver a un estado sano después de un desastre.

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-13

## Objetivos

- Diferenciar respaldos completos, diferenciales y de log.
- Escoger el modelo de recuperación según el RPO y el RTO.
- Restaurar una base a un punto en el tiempo.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Caso: ransomware en una entidad pública |
| 40 min | Tipos de respaldo, modelos de recuperación, RPO y RTO |
| 50 min | Laboratorio: estrategia de respaldo |
| 15 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 10 min | Repaso |
| 25 min | RESTORE con NORECOVERY, STOPAT; verificación |
| 70 min | Laboratorio en el servidor: respaldar, dañar y restaurar |
| 15 min | Quiz |

## Explicación

### Tipos de respaldo

**Completo**: toda la base. **Diferencial**: lo que cambió desde el último completo. **De log**: las transacciones desde el último respaldo de log; permite volver a un minuto exacto.

### Modelos de recuperación

**SIMPLE**: el log se limpia solo, no hay respaldos de log; solo vuelves al último completo o diferencial. **FULL**: permite respaldos de log y restauración a un punto en el tiempo.

### RPO y RTO

**RPO**: cuántos datos puedes perder (define la frecuencia de respaldos). **RTO**: cuánto tiempo puede estar caído el sistema (define cómo y dónde restauras).

### Regla 3-2-1

Tres copias, en dos medios distintos, una fuera del sitio. Un respaldo que nunca se ha probado restaurando no es un respaldo.

## Código de ejemplo

```sql
ALTER DATABASE Tienda SET RECOVERY FULL;

-- Domingo: completo
BACKUP DATABASE Tienda TO DISK = '/var/opt/mssql/backup/tienda_full.bak'
    WITH COMPRESSION, CHECKSUM, INIT;
-- Cada noche: diferencial
BACKUP DATABASE Tienda TO DISK = '/var/opt/mssql/backup/tienda_dif.bak'
    WITH DIFFERENTIAL, COMPRESSION, CHECKSUM, INIT;
-- Cada hora: log
BACKUP LOG Tienda TO DISK = '/var/opt/mssql/backup/tienda_log_1400.trn' WITH CHECKSUM;

-- Verificar que el respaldo se puede leer
RESTORE VERIFYONLY FROM DISK = '/var/opt/mssql/backup/tienda_full.bak';

-- Restaurar a las 14:37 (antes del DELETE accidental)
RESTORE DATABASE Tienda FROM DISK = '/var/opt/mssql/backup/tienda_full.bak' WITH NORECOVERY, REPLACE;
RESTORE DATABASE Tienda FROM DISK = '/var/opt/mssql/backup/tienda_dif.bak' WITH NORECOVERY;
RESTORE LOG Tienda FROM DISK = '/var/opt/mssql/backup/tienda_log_1500.trn'
    WITH STOPAT = '2027-05-10 14:37:00', RECOVERY;
```

## Taller en clase

1. Define el RPO y el RTO de tu proyecto y diseña su estrategia de respaldo.
2. En tu servidor: haz un respaldo completo, inserta datos, haz un respaldo de log, borra una tabla “por error” y restaura al minuto anterior.
3. Programa los respaldos con trabajos del Agente de SQL Server o con cron en Linux.
4. Documenta el procedimiento de restauración paso a paso para que otra persona lo pueda seguir.

## Reto de la semana

Restaura la base con otro nombre (`WITH MOVE`) para recuperar solo una tabla borrada sin afectar la base en producción.

## Evidencia de aprendizaje

Quiz, actividad de práctica o taller evaluativo (trabajo en clase).

## Lectura

Copia de seguridad y restauración de bases de datos de SQL Server (Microsoft Learn).

## Videos y recursos

- [Copia de seguridad y restauración (Microsoft Learn)](https://learn.microsoft.com/es-es/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases)
- [Buscar en YouTube: backup restore sql server full diferencial log](https://www.youtube.com/results?search_query=backup+restore+sql+server+full+diferencial+log)
