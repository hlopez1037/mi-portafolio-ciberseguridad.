# 🔍 Consultas SQL para Auditoría y Seguridad (Guía Completa)

Recopilación completa de consultas SQL con filtros de comparación, rangos, patrones y operadores lógicos aplicados a investigaciones de seguridad en las tablas `log_in_attempts` y `employees`.

---

## 🛠️ Todas las Consultas y Operadores en un Solo Bloque

```sql
-- ============================================================================
-- 1. OPERADORES DE COMPARACIÓN (=, <>, >, <, >=, <=)
-- ============================================================================

-- Igual (=): Buscar empleados de un departamento exacto
SELECT *
FROM employees
WHERE department = 'Finance';

-- Diferente (<> o !=): Excluir conexiones de un país específico
SELECT *
FROM log_in_attempts
WHERE country <> 'USA';

-- Mayor que (>): Intentos de inicio de sesión después de las 18:00:00
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00';

-- Menor que (<): Registros anteriores a una fecha específica
SELECT *
FROM log_in_attempts
WHERE login_date < '2022-05-01';

-- Mayor o igual (>=) y Menor o igual (<=): Filtrar por cantidad o rango numérico
SELECT *
FROM log_in_attempts
WHERE failed_attempts >= 5
  AND event_id <= 1000;


-- ============================================================================
-- 2. RANGOS Y PATRONES DE BÚSQUEDA (BETWEEN y LIKE)
-- ============================================================================

-- BETWEEN: Filtrar un rango inclusivo de fechas
SELECT *
FROM log_in_attempts
WHERE login_date BETWEEN '2022-05-01' AND '2022-05-09';

-- LIKE con % (varios caracteres): Oficinas que empiezan con 'East' (East-100, East-205...)
SELECT *
FROM employees
WHERE office LIKE 'East%';

-- LIKE con _ (un solo carácter): Fechas del 01 al 09 de mayo de 2022
SELECT *
FROM log_in_attempts
WHERE login_date LIKE '2022-05-0_';


-- ============================================================================
-- 3. OPERADORES LÓGICOS (AND, OR, NOT) — ACTIVIDAD DE PORTAFOLIO
-- ============================================================================

-- AND: Intentos de inicio de sesión fallidos (0) después de las 18:00:00
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00'
  AND success = 0;

-- OR: Actividad ocurrida el 8 de mayo O el 9 de mayo de 2022
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
   OR login_date = '2022-05-09';

-- NOT + LIKE: Intentos de acceso originados fuera de México (excluye MEX, Mexico)
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';

-- AND + LIKE: Empleados de Marketing ubicados en el edificio Este
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';

-- OR: Empleados pertenecientes a Finanzas O Ventas
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';

-- NOT: Empleados que NO pertenecen al departamento de TI (pendientes de actualización)
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
