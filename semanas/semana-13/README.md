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

## ¿Dónde se usa esto?

- **Ransomware:** Los ataques que cifran servidores se superan solo si hay respaldos recientes, probados y guardados fuera del servidor.
- **RPO y RTO:** El negocio define cuántos datos puede perder (RPO) y cuánto tiempo puede estar caído (RTO); el DBA diseña los respaldos para cumplirlos.

## Material de clase

- [Laboratorio con Oracle XE: respaldo y restauración con RMAN (laboratorio A)](../../material/semana-13/laboratorio-oracle-xe.pdf) (PDF, 0.2 MB)

## Explicación

### Tipos de respaldo

**Completo**: toda la base. **Diferencial**: lo que cambió desde el último completo. **De log**: las transacciones desde el último respaldo de log; permite volver a un minuto exacto.

### Modelos de recuperación

**SIMPLE**: el log se limpia solo, no hay respaldos de log; solo vuelves al último completo o diferencial. **FULL**: permite respaldos de log y restauración a un punto en el tiempo.

### RPO y RTO

**RPO**: cuántos datos puedes perder (define la frecuencia de respaldos). **RTO**: cuánto tiempo puede estar caído el sistema (define cómo y dónde restauras).

### Regla 3-2-1

Tres copias, en dos medios distintos, una fuera del sitio. Un respaldo que nunca se ha probado restaurando no es un respaldo.

## Diagrama: Estrategia semanal de respaldos

```mermaid
flowchart LR
  D["Domingo: COMPLETO"] --> L["Lun a sáb: DIFERENCIAL cada noche"]
  L --> H["Cada 15 min: LOG"]
  H --> R["Restaurar: completo + último diferencial + logs en orden"]
```

## Diagrama: Restauración a un punto en el tiempo

```mermaid
sequenceDiagram
  participant DBA
  participant SQL as SQL Server
  DBA->>SQL: BACKUP LOG (tail-log) WITH NORECOVERY
  DBA->>SQL: RESTORE DATABASE ... completo WITH NORECOVERY
  DBA->>SQL: RESTORE DATABASE ... diferencial WITH NORECOVERY
  DBA->>SQL: RESTORE LOG ... WITH NORECOVERY
  DBA->>SQL: RESTORE LOG ... WITH STOPAT = '10:14', RECOVERY
  SQL-->>DBA: base en línea como estaba a las 10:14
```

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

## Ejemplos resueltos

### Ejemplo 1: Respaldo y restauración completa

Con compresión, suma de verificación y prueba del archivo.

```sql
BACKUP DATABASE Tienda
TO DISK = '/var/opt/mssql/backup/Tienda_full.bak'
WITH COMPRESSION, CHECKSUM, INIT, STATS = 10;

-- ¿El respaldo se puede leer?
RESTORE VERIFYONLY FROM DISK = '/var/opt/mssql/backup/Tienda_full.bak' WITH CHECKSUM;

-- Restaurar como otra base para probar
RESTORE DATABASE Tienda_prueba
FROM DISK = '/var/opt/mssql/backup/Tienda_full.bak'
WITH MOVE 'Tienda' TO '/var/opt/mssql/data/Tienda_prueba.mdf',
     MOVE 'Tienda_log' TO '/var/opt/mssql/data/Tienda_prueba.ldf',
     RECOVERY;
```

Salida / resultado:

```text
Processed 456 pages for database Tienda...
BACKUP DATABASE successfully processed
The backup set on file 1 is valid.
```

**Por qué funciona:** un respaldo que nunca se ha restaurado no es un respaldo confiable.

## Ejercicios de práctica (8)

Intenta cada uno antes de abrir la solución.

### Básico

1. Diferencia entre respaldo completo, diferencial y de log.

<details><summary>Ver solución</summary>

Completo: toda la base. Diferencial: lo cambiado desde el último completo. Log: las transacciones desde el último respaldo de log.

</details>

2. ¿Qué modelo de recuperación permite restaurar a un minuto exacto?

<details><summary>Ver solución</summary>

FULL.

</details>

3. ¿Qué opción deja la base lista para recibir más restauraciones?

<details><summary>Ver solución</summary>

NORECOVERY.

</details>

### Intermedio

4. Si el completo fue el domingo, hay diferenciales diarios y logs cada hora, ¿qué restauras para el miércoles a las 11:30?

<details><summary>Ver solución</summary>

Completo del domingo, diferencial del martes en la noche y los logs del miércoles hasta 11:30 con STOPAT.

</details>

5. Consulta el historial de respaldos de la base en msdb.

<details><summary>Ver solución</summary>

```sql
SELECT database_name, type, backup_start_date, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = 'Tienda' ORDER BY backup_start_date DESC;
```

</details>

6. Script bash que haga el respaldo completo con sqlcmd y lo copie a otra carpeta con la fecha en el nombre.

<details><summary>Ver solución</summary>

```bash
#!/bin/bash
f=/var/opt/mssql/backup/Tienda_$(date +%F).bak
sqlcmd -S localhost -U dba_lab -C -Q "BACKUP DATABASE Tienda TO DISK='$f' WITH COMPRESSION, CHECKSUM"
cp "$f" /mnt/respaldos/
```

</details>

### Avanzado

7. Diseña la estrategia de respaldos de tu proyecto con RPO de 15 minutos y RTO de 1 hora. Incluye horarios, retención y prueba de restauración.

<details><summary>Ver solución</summary>

Completo semanal, diferencial diario, log cada 15 min, copia fuera del servidor y restauración de prueba mensual.

</details>

8. Simula un desastre: borra una tabla por error y recupérala restaurando a un punto anterior en una base paralela.

<details><summary>Ver solución</summary>

Restaura con STOPAT en Tienda_rec y copia la tabla de vuelta con INSERT … SELECT.

</details>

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
- [Buscar en YouTube: backup restore sql server full differential log](https://www.youtube.com/results?search_query=backup+restore+sql+server+full+differential+log)
- [Buscar en YouTube: modelos de recuperacion sql server](https://www.youtube.com/results?search_query=modelos+de+recuperacion+sql+server)
