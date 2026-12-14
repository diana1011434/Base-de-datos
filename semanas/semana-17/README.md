# Semana 17: Parcial final

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Evaluación final integradora del curso.

**Parcial final (15 %)**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-17

## Objetivos

- Demostrar el dominio de la administración de bases de datos vista en el curso.
- Revisar tu desempeño y planear tu formación como DBA.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| 15 min | Indicaciones |
| 100 min | Parcial final individual (teórico y práctico en el servidor) |
| 5 min | Cierre |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| 40 min | Revisión del parcial y notas definitivas |
| 40 min | Ruta profesional: certificaciones de Microsoft, Oracle y la nube |
| 40 min | Evaluación del curso por parte de los estudiantes |

## Explicación

### Qué entra

Todo el curso: rol del DBA, Linux, arquitectura e instalación, instanciación, estructuras lógicas, particionamiento, seguridad, respaldo y restauración, optimización, monitoreo y alta disponibilidad.

### Cómo prepararte

Repite los quices, rehaz en tu servidor un ciclo completo (crear base, usuarios, índices, respaldo, daño y restauración) y repasa los scripts de cada semana.

## Diagrama: Mapa del curso

```mermaid
mindmap
  root((Administración de BD))
    Plataforma
      Linux
      Instalación
    SQL
      DDL DML
      Consultas avanzadas
    Estructura
      Archivos
      Índices y vistas
      Particiones
    Seguridad
      Roles y permisos
      Auditoría y cifrado
    Continuidad
      Respaldo y restauración
      Alta disponibilidad
    Desempeño
      Planes y concurrencia
      Monitoreo
```

## Ejercicios de práctica (6)

Intenta cada uno antes de abrir la solución.

### Básico

1. Ordena una restauración: diferencial, log, completo, tail-log.

<details><summary>Ver solución</summary>

Tail-log (antes), completo, diferencial, logs.

</details>

2. ¿Qué rol de base permite solo leer todas las tablas?

<details><summary>Ver solución</summary>

db_datareader.

</details>

### Intermedio

3. Caso: la aplicación está lenta desde ayer. Escribe tus 5 primeros pasos.

<details><summary>Ver solución</summary>

Revisar esperas, bloqueos, consultas más costosas, cambios recientes (índices, estadísticas, despliegues) y recursos del servidor.

</details>

4. Caso: borraron una tabla a las 9:42. Hay completo de anoche y logs cada 15 minutos. ¿Cómo la recuperas?

<details><summary>Ver solución</summary>

Restaura en una base paralela completo + logs con STOPAT 9:41 y copia la tabla.

</details>

### Avanzado

5. Escribe el script de seguridad completo para un nuevo analista que solo debe ver reportes de ventas sin datos personales.

<details><summary>Ver solución</summary>

Login, usuario, rol con SELECT sobre vistas del esquema reportes y DENY sobre las tablas con datos personales.

</details>

6. Presenta en 5 minutos cómo administrarías la base de tu proyecto en producción (instalación, seguridad, respaldos, monitoreo y disponibilidad).

<details><summary>Ver solución</summary>

Usa el tablero de monitoreo y el plan de respaldos que ya diseñaste.

</details>

## Taller en clase

1. Ciclo completo en tu servidor: crea una base, un rol con permisos, un índice, un respaldo completo y de log; borra datos y restaura al minuto anterior.
2. Repasa los quices de las 16 semanas.

## Evidencia de aprendizaje

Parcial final (15 %). Límite de calificaciones del tercer corte y definitivas según el calendario académico.

## Videos y recursos

- [Ruta de aprendizaje de SQL Server (Microsoft Learn)](https://learn.microsoft.com/es-es/training/browse/?products=sql-server)
- [Buscar en YouTube: administracion sql server repaso](https://www.youtube.com/results?search_query=administracion+sql+server+repaso)
