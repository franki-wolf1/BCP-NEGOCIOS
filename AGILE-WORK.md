# Gestión de PBIs/Issues en JIRA – Nivel 0

## Propósito
Definir los tipos de elementos (issues) que se gestionan en JIRA para proyectos ágiles, indicando su concepto, duración sugerida y ejemplos prácticos.

---

## Tipos de Issues

### 1. **Epic**
- **Concepto:** Unidad de ejecución incremental y de gran envergadura que no puede completarse en un solo ciclo de desarrollo ágil.
- **Características:** La entrega End-to-End debe realizarse en ciclos cortos (ideal ≤ 2 Q).
- **Ejemplo:** Implementar plataforma de análisis de datos.

### 2. **Story**
- **Concepto:** Representa una entrega de valor de software, datos, integración, etc., alineada al propósito del Squad.
- **Duración sugerida:** Dentro de un sprint.
- **Ejemplo:**
  - HU: Como Data Science, quiero desarrollar un modelo analítico que identifique patrones en transacciones para mejorar la eficiencia.

### 3. **Business Story**
- **Concepto:** Representa una entrega de valor que no implica software, pero sí cumple el propósito del Squad.
- **Ejemplo:**
  - BS1: Administrar Lead de Clientes.
  - BS2: Nuevo plan de beneficios para empleados.

### 4. **Task (Habilitador)**
- **Concepto:** Sirve para habilitar una Story o Business Story.
- **Ejemplo:**
  - Tener Arquitectura.
  - Hacer el Refactoring.
  - Crear y actualizar Mallas.

### 5. **Spike**
- **Concepto:** Actividad de investigación o exploración orientada para resolver Stories o Tasks.
- **Ejemplo:**
  - Prueba de concepto.
  - Evaluación de nueva tecnología.

### 6. **Request**
- **Concepto:** Cualquier pedido temporal o puntual que no esté directamente en el objetivo del equipo.
- **Ejemplo:**
  - Reinstalación para el sistema X.
  - Consultoría.

### 7. **Error (Bug)**
- **Concepto:** Son todos aquellos errores pre-productivos (Dev, UAT) que se detectan durante el desarrollo.
- **Ejemplo:**
  - Error en funcionalidad Front.
  - Problema en pantallas del Front.

### 8. **Error en Producción**
- **Concepto:** Actividades realizadas para solucionar problemas en producción que afectan al cliente.
- **Ejemplo:**
  - No carga consulta de saldo.
  - Definición de un criterio de corrección.

---

## Duración sugerida
- Sprint: ≤ 1 Sprint para Stories, Tasks, Spikes, Requests, Bugs.
