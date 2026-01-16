# Fase 3: Análisis Funcional y Técnico

---

## 1. Introducción

La **Fase 3: Análisis Funcional y Técnico** tiene como propósito profundizar en la **comprensión de requisitos**, definir la **solución a alto nivel** y validar la **viabilidad técnica** del proyecto.

Esta fase actúa como puente entre la planificación y el diseño detallado, permitiendo identificar problemas o cambios de alcance antes de invertir en construcción.

Duración estimada: **4 a 8 semanas**, dependiendo de la complejidad del proyecto y la madurez de los requisitos preliminares.

---

## 2. Objetivos de la Fase 3

| Objetivo | Descripción | Responsable |
|---|---|---|
| **Requisitos detallados** | Documentar requisitos funcionales y no funcionales con precisión y trazabilidad. | Product Owner + Analista |
| **Especificación funcional** | Describir el comportamiento esperado del sistema mediante casos de uso, flujos y prototipos. | Analista + Product Owner |
| **Especificación técnica** | Definir arquitectura, tecnologías, patrones e integración técnica. | Líder Técnico + Architect |
| **Matriz de trazabilidad** | Vincular requisitos contractuales → análisis → diseño → tests → producción. | Analista + Responsable Proyecto |
| **Plan de integración** | Identificar sistemas existentes y definir puntos de integración técnica. | Líder Técnico + Especialista Infraestructura |
| **Validación de viabilidad** | Confirmar que la solución es técnicamente viable, segura y cumple normativa. | Líder Técnico + Especialista Seguridad + Cumplimiento |
| **Plan de datos** | Definir modelo de datos, migraciones y gestión de información. | Líder Técnico + Architect |
| **Análisis de riesgos técnicos** | Identificar riesgos técnicos y definir estrategias de mitigación. | Líder Técnico + Especialista Seguridad |

---

## 3. Actividades principales

### 3.1 Elicitación y detalle de requisitos

**Objetivo:** Capturar requisitos completos, precisos y validados con stakeholders.

**Actividades:**
- Realizar sesiones de elicitación con áreas del organismo (usuarios finales, administración, soporte).
- Documentar requisitos funcionales por proceso/módulo (narrativas, casos de uso).
- Documentar requisitos no funcionales (rendimiento, seguridad, disponibilidad, escalabilidad, usabilidad).
- Identificar restricciones legales, normativas y técnicas.
- Documentar supuestos y dependencias externas.
- Validar requisitos con stakeholders (walk-through).

**Duración:** 2-3 semanas

**Entregables:** 
- Documento de Requisitos Detallado (funcionales y no funcionales).
- Documento de Supuestos y Restricciones.

---

### 3.2 Especificación funcional y prototipos

**Objetivo:** Describir el comportamiento esperado del sistema de forma clara y validable.

**Actividades:**
- Crear casos de uso detallados (actores, precondiciones, flujos principales/alternativos, postcondiciones).
- Documentar flujos de negocio por módulo o proceso.
- Crear prototipos de interfaces (wireframes, mockups) para validar UX.
- Definir reglas de negocio y validaciones.
- Documentar volúmenes de datos, transacciones esperadas.

**Duración:** 2-3 semanas

**Entregables:**
- Especificación Funcional (casos de uso, flujos, reglas de negocio).
- Prototipos de Interfaces (wireframes, mockups).
- Documento de Volúmenes y Rendimiento Esperado.

---

### 3.3 Análisis técnico y arquitectura conceptual

**Objetivo:** Definir la arquitectura técnica y tecnologías a utilizar.

**Actividades:**
- Evaluar alternativas tecnológicas (frameworks, bd, cloud, on-premise, etc.).
- Documentar arquitectura conceptual (capas, módulos, componentes).
- Definir patrones de diseño y estándares de codificación.
- Identificar dependencias técnicas (librerías, herramientas, integraciones).
- Evaluar necesidades de escalabilidad, redundancia y disaster recovery.
- Documentar decisiones técnicas y justificaciones (ADR - Architecture Decision Records).

**Duración:** 2-3 semanas

**Entregables:**
- Especificación Técnica (arquitectura, tecnologías, patrones).
- Arquitectura Conceptual (diagramas).
- Documento de Decisiones Arquitectónicas (ADRs).

---

### 3.4 Análisis de integración y datos

**Objetivo:** Planificar integración con sistemas existentes y gestión de datos.

**Actividades:**
- Identificar sistemas existentes a integrar (compatibilidades, APIs, protocolos).
- Definir puntos de integración y flujos de datos.
- Documentar modelo de datos (entidades, relaciones, restricciones).
- Planificar migraciones de datos iniciales (si aplica).
- Definir gobernanza de datos (calidad, retención, backup).
- Evaluar necesidades de sincronización en tiempo real.

**Duración:** 1-2 semanas

**Entregables:**
- Plan de Integración (sistemas, APIs, protocolos).
- Modelo de Datos (DER, especificaciones).
- Plan de Migraciones y Carga Inicial de Datos.

---

### 3.5 Validación de seguridad y cumplimiento

**Objetivo:** Asegurar que la solución cumple requisitos de seguridad y normativa.

**Actividades:**
- Realizar análisis de amenazas (STRIDE, OWASP Top 10).
- Documentar requisitos de seguridad (autenticación, autorización, encriptación, auditoría).
- Validar cumplimiento de normativa (RGPD, LSSI-CE, AEPD, requisitos sectoriales).
- Definir políticas de acceso y gestión de secretos.
- Planificar auditorías de seguridad y pruebas de penetración.
- Documentar medidas de seguridad en cada capa (datos, aplicación, infraestructura).

**Duración:** 1-2 semanas

**Entregables:**
- Especificación de Requisitos de Seguridad.
- Matriz de Cumplimiento Normativo.
- Plan de Seguridad y Mitigación de Amenazas.

---

### 3.6 Matriz de trazabilidad (Requirements Traceability Matrix)

**Objetivo:** Vincular requisitos con análisis, diseño, tests y producción.

**Actividades:**
- Crear matriz de trazabilidad: requisitos contractuales → requisitos detallados → casos de uso → historias de usuario.
- Definir criterios de aceptación para cada requisito.
- Mapear requisitos con funcionalidades del sistema.
- Vincular requisitos con casos de test.
- Registrar impacto de cambios en requisitos.

**Duración:** 1-2 semanas

**Entregables:**
- Matriz de Trazabilidad Requisitos (RTM).
- Documento de Criterios de Aceptación por Requisito.

---

### 3.7 Análisis de riesgos técnicos

**Objetivo:** Identificar y planificar mitigación de riesgos técnicos.

**Actividades:**
- Revisar riesgos previos a la luz del análisis técnico.
- Identificar nuevos riesgos técnicos (complejidad, dependencias, tecnología nueva, rendimiento).
- Documentar supuestos técnicos y validaciones necesarias.
- Definir POCs (Proof of Concept) para tecnologías críticas.
- Actualizar plan de mitigación y contingencia.

**Duración:** 1 semana

**Entregables:**
- Registro de Riesgos Técnicos actualizado.
- Plan de POCs (si aplica).
- Documento de Validaciones Técnicas Necesarias.

---

### 3.8 Viabilidad y recomendaciones

**Objetivo:** Validar que la solución es viable y hacer recomendaciones finales.

**Actividades:**
- Evaluar viabilidad: técnica, de recursos, temporal, presupuestaria.
- Identificar gaps entre requisitos y capacidad del equipo/infraestructura.
- Hacer recomendaciones de alcance, calendario o recursos.
- Presentar hallazgos al comité de seguimiento.
- Proponer cambios o ajustes necesarios.

**Duración:** 1 semana

**Entregables:**
- Informe de Viabilidad.
- Documento de Recomendaciones y Cambios Propuestos.

---

## 4. Entregables de la Fase 3

| Entregable | Responsable | Criterios de Aceptación |
|---|---|---|
| **Documento de Requisitos Detallado** | Product Owner + Analista | Cobertura 100% de requisitos preliminares; validado con stakeholders. |
| **Especificación Funcional** | Analista + Product Owner | Casos de uso, flujos y reglas documentadas; prototipos validados. |
| **Especificación Técnica** | Líder Técnico + Architect | Arquitectura clara; tecnologías definidas; ADRs documentados. |
| **Matriz de Trazabilidad (RTM)** | Analista + Responsable Proyecto | Vínculo 1:N entre requisitos y análisis/diseño/tests. |
| **Plan de Integración** | Líder Técnico + Especialista Infra | Sistemas identificados; APIs/protocolos definidos. |
| **Modelo de Datos** | Líder Técnico | DER completo; restricciones definidas. |
| **Especificación de Seguridad** | Especialista Seguridad + Líder Técnico | Requisitos, amenazas y mitigaciones documentados. |
| **Matriz de Cumplimiento Normativo** | Especialista Cumplimiento | Regulaciones identificadas; solución alineada. |
| **Documento de Viabilidad** | Responsable Proyecto + Líder Técnico | Viabilidad confirmada o cambios recomendados. |
| **Registro de Decisiones de Análisis** | Responsable Proyecto | Decisiones clave documentadas y difundidas. |

---

## 5. Criterios de validación y aceptación de la fase

La fase se considera completada cuando:

1. **Requisitos detallados y validados** con 100% de cobertura del alcance contractual.
2. **Especificación funcional** con casos de uso, flujos y prototipos aprobados por Product Owner.
3. **Especificación técnica** con arquitectura, tecnologías y ADRs documentados y aprobados por Líder Técnico.
4. **Matriz de trazabilidad** completa y validada entre requisitos y artefactos downstream (diseño, tests).
5. **Seguridad y cumplimiento** validados por especialistas; riesgos identificados y mitigaciones documentadas.
6. **Viabilidad técnica, de recursos y temporal confirmada**.
7. **Todos los entregables** completos y aprobados por comité.

---

## 6. Hito de cierre: Validación de Fase 3

**Reunión formal:** Comité de Seguimiento

**Participantes:** Director Org., Responsable Proyecto, Líder Técnico, Product Owner, Analista, QA, Especialista Seguridad, Especialista Cumplimiento.

**Revisión de:**
- Requisitos detallados y matriz de trazabilidad.
- Especificación funcional y prototipos.
- Especificación técnica y arquitectura.
- Plan de integración y modelo de datos.
- Requisitos de seguridad y cumplimiento normativo.
- Viabilidad técnica y recomendaciones.

**Decisión:**
- ✅ **APROBADO**: Avanzar a Fase 4 - Diseño.
- ⚠️ **APROBADO CON CONDICIONES**: Avanzar con validaciones en paralelo.
- ❌ **NO APROBADO**: Requiere análisis adicional antes de diseño.

**Salida:** Acta de Validación de Fase 3 + autorización formal para Fase 4.

---

## 7. Línea de tiempo indicativa

| Semana | Actividad Principal | Hitos |
|---|---|---|
| **Semana 1-2** | Elicitación de requisitos; Especificación funcional (borrador) | Requisitos preliminares detallados |
| **Semana 2-3** | Análisis técnico; Prototipos y validación | Especificación técnica y prototipos |
| **Semana 4** | Plan de integración; Modelo de datos | Integración y datos definidos |
| **Semana 5** | Seguridad y cumplimiento; Análisis de riesgos | Plan de seguridad y cumplimiento |
| **Semana 6** | Matriz de trazabilidad; Viabilidad | RTM completada |
| **Semana 7-8** | Consolidación y validación de fase | Acta de Validación Fase 3 |

Duración total estimada: 6-8 semanas (ajustable según complejidad del proyecto).

---

## 8. Recursos requeridos (estimación)

| Rol | Dedicación estimada en la fase |
|---|---|
| Responsable Proyecto | 80-100% |
| Product Owner | 70-80% (sesiones de validación) |
| Líder Técnico | 80-100% |
| Analista Funcional | 80-100% (roles clave) |
| Architect | 60-80% |
| QA | 40-50% (para criterios aceptación) |
| Especialista Seguridad | 50-70% |
| Especialista Cumplimiento | 40-60% |
| Especialista Infraestructura/DevOps | 30-40% |
| Referentes Funcionales (Org.) | 30-50% (sesiones de validación) |

---

## 9. Riesgos típicos de la fase

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Requisitos incompletos o ambiguos | Alta | Alto | Elicitación exhaustiva; validación iterativa; prototipos tempranos. |
| Cambio de requisitos durante la fase | Media | Alto | Congelar requisitos; gestión de cambios formal; comité de cambios. |
| Arquitectura no viable o escalable | Media | Alto | POCs tempranos; validación técnica con Líder Técnico y Architect. |
| Subestimación de complejidad técnica | Media | Alto | Análisis profundo; benchmark de tecnologías; equipo sénior. |
| Integración más compleja de lo esperado | Media | Alto | Early investigation de APIs; contacto con proveedores de sistemas. |
| Falta de disponibilidad de usuarios/stakeholders | Alta | Medio | Calendario bloqueado en Fase 1; comunicación proactiva. |
| Requisitos de seguridad no considerados | Media | Alto | Análisis de amenazas (STRIDE); participación temprana de seguridad. |

---

## 10. Lecciones aprendidas típicas

- **Prototipos tempranos** evitan sorpresas en diseño y construcción.
- **Validación temprana de arquitectura** (POCs, spikes) reduce riesgos técnicos posteriores.
- **Trazabilidad completa** desde el inicio facilita gestión de cambios y garantía de calidad.
- **Participación activa del PO y stakeholders** en especificación funcional reduce retrabajos.
- **Análisis de seguridad desde análisis** (no como afterthought) mejora la calidad.
- **Documentación colaborativa** (wikis, figuras) mejora comprensión y aceptación.

---

## 11. Entrada a Fase 4

Con la **Fase 3 aprobada**, se procede a la **Fase 4: Diseño de la Solución**, que detalla:
- Diseño detallado de componentes y módulos.
- Diseño de interfaces de usuario (UI/UX).
- Diseño de bases de datos (scripts DDL, índices).
- Diseño de integraciones.
- Plan de testing por componente.

---
