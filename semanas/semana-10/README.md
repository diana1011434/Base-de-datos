# Semana 10: Semana de receso: repaso autónomo

**Administración de Bases de Datos con SQL** · TIC42790 · Ing. Diana Carolina Arias Sosa

> Semana sin clase presencial según el calendario académico. Repasa y prepara el segundo parcial.

**Receso**

Versión interactiva (laboratorio y quiz): https://diana1011434.github.io/Base-de-datos/#semana-10

## Objetivos

- Repasar instanciación, estructuras lógicas y particionamiento.
- Preparar el parcial 2.
- Ajustar el proyecto con la retroalimentación de la fase 2.

## Agenda presencial

### Sesión 1

| Tiempo | Actividad |
|---|---|
| Libre | Rehaz los quices de las semanas 6 a 9 |
| Libre | Practica en la consola del sitio: vistas, índices y transacciones |

### Sesión 2

| Tiempo | Actividad |
|---|---|
| Libre | Corrige la fase 2 del proyecto según la retroalimentación |
| Libre | Lee la guía de seguridad de SQL Server para la semana 11 |

## ¿Dónde se usa esto?

- **Preparar el segundo corte:** Esta semana conectas lo visto: modelo, objetos, índices y particiones. Llegarás a seguridad con la base de tu proyecto lista.

## Explicación

### Lista de repaso

CREATE DATABASE con archivos; esquemas; restricciones; índices agrupados y no agrupados; vistas; sinónimos; secuencias; particionamiento.

### Autoevaluación

Debes poder explicar sin mirar: diferencia entre .mdf y .ldf; cuándo un índice no se usa; para qué sirve una vista en seguridad; qué es una función de partición.

## Diagrama: Mapa del primer y segundo corte

```mermaid
mindmap
  root((DBA hasta ahora))
    Plataforma
      Linux
      Instalación
      Instancias
    Lenguaje
      DDL y DML
      JOIN y agregación
      Transacciones
    Objetos
      Archivos y filegroups
      Esquemas y restricciones
      Índices y vistas
      Particiones
```

## Ejercicios de práctica (6)

Intenta cada uno antes de abrir la solución.

### Básico

1. ¿Qué archivo de SQL Server crece si haces muchas transacciones sin respaldar el log?

<details><summary>Ver solución</summary>

El .ldf (log de transacciones).

</details>

2. Escribe el comando que muestra el estado del servicio mssql-server.

<details><summary>Ver solución</summary>

`systemctl status mssql-server`

</details>

### Intermedio

3. Total vendido por proveedor en la base Tienda.

<details><summary>Ver solución</summary>

```sql
SELECT pr.nombre, SUM(d.cantidad * p.precio) AS total
FROM proveedores pr
JOIN productos p ON p.nit_proveedor = pr.nit
JOIN detalle_venta d ON d.codigo_producto = p.codigo
GROUP BY pr.nombre ORDER BY total DESC;
```

</details>

4. Crea una vista v_ventas_detalle con fecha, cliente, producto, cantidad y subtotal.

<details><summary>Ver solución</summary>

JOIN de las cuatro tablas dentro de CREATE VIEW.

</details>

### Avanzado

5. Propón los índices que necesita la base de tu proyecto según sus 5 consultas más frecuentes y justifica cada uno.

<details><summary>Ver solución</summary>

Columna de WHERE/JOIN primero, columnas del SELECT en INCLUDE.

</details>

6. Diseña el particionamiento de la tabla más grande de tu proyecto: columna, límites y grupos de archivos.

<details><summary>Ver solución</summary>

Particiona por fecha con RANGE RIGHT y deja una partición vacía al final para crecer.

</details>

## Taller en clase

1. Escribe de memoria el script de creación de una base con dos archivos de datos y uno de log.
2. Crea tres índices para tres consultas distintas y justifícalos.
3. Repasa el vocabulario de la semana 11: login, usuario, rol, permiso.

## Evidencia de aprendizaje

No hay evaluación esta semana.

## Trabajo autónomo

Dedica al menos 4 horas: 2 a repasar y 2 al proyecto.

## Videos y recursos

- [Documentación de SQL Server](https://learn.microsoft.com/es-es/sql/sql-server/)
- [Buscar en YouTube: sql server repaso administracion](https://www.youtube.com/results?search_query=sql+server+repaso+administracion)
