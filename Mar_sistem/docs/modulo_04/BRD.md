# BRD — Business Requirements Document
# AcredIA · SIGESA — Sistema Inteligente de Gestión y Seguimiento de Acreditaciones

> **Versión:** 1.0  
> **Fecha:** Mayo 2026  
> **Equipo:** Marlene Velasquez Arias · Boris Anthony Angulo Urquieta · Aylen Mariangel Gonzales Alvino · Alexander James Alvarez  
> **Docente:** M.Sc. Rodrigo Iver Romero Frias  
> **Institución objetivo:** DUEA — Dirección Universitaria de Evaluación y Acreditación, UMSS, Cochabamba, Bolivia  
> **Lema del producto:** *Smart acreditation. Real impact.*

---

## 1. Resumen Ejecutivo

La Dirección Universitaria de Evaluación y Acreditación (DUEA) de la Universidad Mayor de San Simón (UMSS) gestiona los procesos de acreditación institucional bajo las normativas **CEUB** (Comité Ejecutivo de la Universidad Boliviana) y **ARCU-SUR** (Acreditación Regional de Carreras Universitarias del MERCOSUR). Actualmente, estos procesos se llevan a cabo mediante un **"caos silencioso"**: hojas de Excel aisladas, correos electrónicos, pendrives físicos y mensajes de WhatsApp como canales de coordinación.

**AcredIA / SIGESA** es la respuesta estratégica a este problema. No es un simple repositorio de archivos (como una carpeta de Google Drive), sino un **sistema de gestión activo y automatizado** diseñado para:

- Eliminar la dispersión documental y construir una **Única Fuente de Verdad** (*Single Source of Truth*).
- Reducir la carga operativa de los técnicos de la DUEA.
- Brindar visibilidad gerencial instantánea a la jefatura.
- Facilitar la entrega y validación de evidencias por parte de los coordinadores de carrera.
- Garantizar **cero pérdidas documentales** y la superación exitosa de auditorías externas.

El sistema se posiciona como una solución de **Océano Azul** en el ecosistema local: a diferencia de plataformas globales (QS Stars, THE, AACSB) que puntúan bajo en cumplimiento normativo local (2/10), SIGESA integra nativamente las taxonomías y reglas de negocio del CEUB y ARCU-SUR, eliminando la necesidad de adaptaciones manuales costosas.

---

## 2. Problema y Oportunidad de Negocio

### 2.1 Problema Central

La UMSS enfrenta auditorías de acreditación críticas con plazos inamovibles. El flujo de trabajo actual genera tres categorías de dolor:

**Dolor Operativo (Técnicos DUEA)**
- Pérdida de 20+ minutos por sesión buscando la "versión final" de un documento entre correos y WhatsApp.
- Duplicidad de versiones de archivos sin historial de cambios (*Amnesia de Versiones*).
- Tareas repetitivas manuales: validar datos en Excel, organizar carpetas, generar reportes desde cero.
- Sesiones del sistema actual que expiran repentinamente y lentitud al cargar archivos pesados.

**Dolor Estratégico (Jefatura DUEA)**
- Incertidumbre permanente: no existe visibilidad centralizada del avance de cada carrera.
- Dependencia total de la memoria del equipo técnico para saber si una carrera cumple o no.
- Imposibilidad de generar reportes ejecutivos sin detener el trabajo de los técnicos.

**Dolor Coordinativo (Coordinadores de Carrera)**
- Plazos de acreditación inamovibles con procesos de entrega manuales y dispersos.
- Falta de confirmación automática de que la documentación fue recibida y validada correctamente.
- Información requerida dispersa en múltiples fuentes (RRHH, dirección académica, infraestructura).

### 2.2 Hipótesis de Trabajo Validada

> *"Si proveemos a la Jefatura un panel de control con 'cero curva de aprendizaje' y a los Técnicos un repositorio con control de versiones automatizado, se eliminarán las fricciones operativas y aumentará la tasa de éxito en las acreditaciones."*

Esta hipótesis fue validada mediante entrevistas contextuales, mapeo de procesos (*shadowing*) y pruebas de usabilidad (*Think-Aloud*) realizadas en febrero–marzo 2026 con técnicos de la DUEA, jefatura departamental, directores académicos y coordinadores de carrera.

### 2.3 Oportunidad de Mercado

Los sistemas tradicionales revisados (DEVA UAJMS) actúan como **"cajas muertas"**: solo almacenan documentos pero no gestionan, no notifican ni generan reportes. La brecha identificada es la ausencia de un sistema **activo** que combine repositorio documental + gestión de flujos + cumplimiento normativo local en una sola plataforma para universidades bolivianas.

---

## 3. Usuarios Objetivo

El sistema contempla cuatro perfiles de usuario con roles y necesidades diferenciados:

### 3.1 Usuario Operativo — Técnico DUEA
**Persona representativa:** Ing. Juan Carlos Corrales Terceros, 28 años / Belina Vargas, 38 años  
**Rol en el sistema:** Técnico Validador / Gestor de flujo de procesos  
**Nivel técnico:** Medio-Alto (7/10)  
**Pain Points principales:**
- Pérdida de tiempo en búsqueda de versiones finales de documentos.
- Ausencia de versionamiento estandarizado de archivos.
- Falta de procesos estandarizados de validación.

**Necesidades del sistema:**
- Repositorio centralizado con control de versiones automático.
- Seguimiento automático del cumplimiento de fases.
- Generación de informes y reportes automáticos para supervisores.
- Buscador personalizado por título, carrera, facultad o gestión.

**Quote:** *"No me molesta revisar documentos, me molesta perder 20 minutos buscando cuál es la versión final entre correos y WhatsApp."*

### 3.2 Usuario Estratégico — Jefa DUEA / Administrador
**Persona representativa:** Claudia Sevilla, 62 años  
**Rol en el sistema:** Administrador / Aprobador  
**Nivel técnico:** Bajo-Medio (4/10) — usa correo y ofimática, sin software complejo  
**Pain Points principales:**
- Pierde tiempo pidiendo actualizaciones del progreso a los técnicos.
- Le cuesta verificar si existen demoras en los procesos de acreditación.
- No puede generar reportes gerenciales sin intervención técnica.

**Necesidades del sistema:**
- Dashboard con información clara, actualizada y en formato visual.
- Panel de control de "cero curva de aprendizaje" (botones grandes, lenguaje sin jerga técnica).
- Generación automática de reportes ejecutivos en PDF con un clic.
- Notificaciones automáticas de retrasos y alertas de riesgo.

**Quote:** *"Cuando debo presentar un informe a las autoridades, quiero que la información esté a mi alcance al instante. No podemos depender de la memoria del equipo."*

### 3.3 Usuario Coordinativo — Coordinador de Carrera
**Persona representativa:** Mgr. Jaime Antonio Aramayo Antezana, 55 años  
**Rol en el sistema:** Coordinador de Carrera / Gestor de Procesos  
**Nivel técnico:** Bajo-Medio (3.5/10) — usa Excel, correo y plataformas por obligación  
**Pain Points principales:**
- Retrasos en el envío de documentos de autoevaluación.
- Dificultad para saber exactamente qué falta entregar.
- Tiempo excesivo recopilando información de diferentes unidades académicas.

**Necesidades del sistema:**
- Lista de tareas clara con indicadores de progreso por fase.
- Confirmación inmediata de que los documentos fueron recibidos y validados.
- Interfaz que funcione como un "checklist gerencial" con indicadores de avance (ej. "85% completado").

**Quote:** *"Los plazos de acreditación son inamovibles y mi tiempo es limitado. Necesito una herramienta que me diga exactamente qué falta entregar."*

### 3.4 Usuario Institucional — Rectorado / Autoridades UMSS
**Rol en el sistema:** Observador / Receptor de reportes  
**Necesidades:** Transparencia, trazabilidad inmutable y evidencia de cumplimiento para mantener el prestigio institucional ante organismos acreditadores externos (CEUB, Ministerio de Educación de Bolivia).

---

## 4. Propuesta de Valor

SIGESA / AcredIA se diferencia en cuatro dimensiones clave frente a las alternativas existentes:

| Dimensión | Situación actual | SIGESA |
|---|---|---|
| **Trazabilidad documental** | Archivos en pendrives/Google Drive sin versionado | Historial de versiones inmutable con autor y fecha |
| **Visibilidad gerencial** | Reportes manuales que detienen al equipo técnico | Dashboard en tiempo real con exportación PDF en 2 clics |
| **Cumplimiento normativo** | Adaptación manual a estándares CEUB/ARCU-SUR | Taxonomías y reglas de negocio integradas nativamente |
| **Coordinación entre actores** | WhatsApp y correo como canales de trabajo | Notificaciones automáticas y flujos de aprobación en el sistema |

**Declaración de valor central:**
> AcredIA es el primer sistema activo de gestión de acreditaciones universitarias diseñado específicamente para las normativas bolivianas (CEUB y ARCU-SUR), que convierte el caos documental en procesos claros, rastreables y auditables.

---

## 5. Métricas Clave de Éxito (KPIs)

| Métrica | Línea base actual | Meta con SIGESA |
|---|---|---|
| Tiempo promedio para localizar un documento | 20+ minutos | < 2 minutos |
| Tiempo para generar un reporte ejecutivo | Horas/días (manual) | < 5 minutos (automatizado) |
| Pérdida de documentos en procesos de acreditación | Recurrente (sin métrica) | 0 incidentes por gestión |
| Porcentaje de fases completadas a tiempo | No medible actualmente | Visible en tiempo real por carrera |
| Tasa de éxito en auditorías CEUB/ARCU-SUR | Histórico no sistematizado | Incremento medible post-implementación |
| Adopción del sistema (usuarios activos) | N/A | ≥ 80% de actores clave en los primeros 3 meses |

---

## 6. Panorama Competitivo

Se realizó un benchmarking estratégico comparando SIGESA con soluciones existentes usando el marco de la **Estrategia del Océano Azul**:

| Atributo | SIGESA | QS Quacquarelli | Times Higher Ed. | AACSB Int. | AdvancED (Cognia) |
|---|---|---|---|---|---|
| Prestigio e imagen de marca | Alta | 4/10 | 7/10 | 5/10 | 2/10 |
| **Cumplimiento normativo local (CEUB/ARCU-SUR)** | **9/10** | 2/10 | 2/10 | 2/10 | 5/10 |
| Precisión en análisis de datos | 8/10 | 8/10 | 8/10 | 7/10 | 2/10 |
| Uso de carpetas físicas/papel | 0 (eliminado) | 0 | 0 | 0 | 0 |
| Velocidad de respuesta del proceso | 9/10 | 5/10 | 5/10 | 3/10 | 6/10 |
| Costo de membresía/certificación | Bajo | 6/10 | 6/10 | 8/10 | 5/10 |
| Acompañamiento post-acreditación | 9/10 | 9/10 | 6/10 | 7/10 | 2/10 |

**Hallazgo clave:** Las soluciones globales puntúan 2/10 en cumplimiento normativo local. SIGESA captura el valor que estas plataformas no pueden ofrecer sin costosas adaptaciones manuales, convirtiéndose en la única solución diseñada desde adentro del ecosistema universitario boliviano.

---

## 7. Resumen del Business Model Canvas

### 7.1 Segmentos de Clientes
1. Técnicos operativos de la DUEA (usuarios diarios del sistema)
2. Jefatura y dirección de la DUEA (usuarios de toma de decisiones)
3. Coordinadores de carrera y directores académicos de facultades UMSS
4. Rectorado, Vicerrectorado y Decanos (consumidores de reportes)
5. Organismos externos de acreditación (CEUB, Ministerio de Educación Bolivia, evaluadores ARCU-SUR) como stakeholders indirectos
6. Estudiantes egresados/titulados (consulta pública de estado de acreditación de su carrera)

### 7.2 Propuesta de Valor
1. **Única Fuente de Verdad:** elimina la dispersión documental en un repositorio centralizado con control de versiones.
2. **Cero pérdidas documentales:** historial inmutable de evidencias para superar auditorías.
3. **Visibilidad instantánea:** dashboard gerencial con semáforos de avance por carrera y facultad.
4. **Cumplimiento normativo nativo:** validaciones integradas con los estándares CEUB y ARCU-SUR desde la capa de entrada de datos.
5. **Automatización de tareas burocráticas:** alertas, notificaciones y generación de reportes sin intervención humana.

### 7.3 Canales
1. Acceso web institucional (navegador, sin instalación) con correo institucional UMSS
2. Notificaciones por correo electrónico institucional
3. Integración futura con sistemas académicos internos de la UMSS
4. Capacitación y onboarding presencial en la DUEA

### 7.4 Relación con Clientes
1. Interfaz de "cero curva de aprendizaje" para usuarios con nivel técnico bajo (jefatura, coordinadores)
2. Retroalimentación en tiempo real: confirmaciones de carga, aprobaciones y rechazos con comentarios
3. Soporte técnico interno (equipo de desarrollo SIGESA)
4. Manual de usuario y preguntas frecuentes integradas en el sistema

### 7.5 Fuentes de Ingreso
1. Implementación institucional (acuerdo con UMSS/DUEA)
2. Mantenimiento y soporte técnico anual
3. Módulos adicionales por demanda (ej. integración con sistemas de RRHH universitario)
4. Posible licenciamiento a otras universidades del sistema boliviano (CEUB)

### 7.6 Recursos Clave
1. Plataforma web SIGESA (backend, base de datos, almacenamiento en la nube)
2. Equipo de desarrollo de software (AcredIA team)
3. Taxonomías y reglas de negocio CEUB y ARCU-SUR documentadas e integradas
4. Base de datos de carreras, facultades y fases de acreditación de la UMSS
5. Credenciales de integración con sistemas institucionales de la UMSS

### 7.7 Actividades Clave
1. Desarrollo y mantenimiento de la plataforma web SIGESA
2. Integración de normativas CEUB y ARCU-SUR en el motor de validación
3. Capacitación y onboarding de usuarios técnicos, administrativos y coordinadores
4. Soporte técnico y gestión de incidencias
5. Generación automática de reportes e informes ejecutivos

### 7.8 Socios Clave
1. UMSS / DUEA (cliente primario e institución implementadora)
2. CEUB (organismo normativo boliviano de acreditación)
3. ARCU-SUR / MERCOSUR Educativo (organismo normativo regional)
4. Ministerio de Educación de Bolivia (validación institucional)
5. Proveedores de infraestructura cloud (almacenamiento y hosting)

### 7.9 Estructura de Costos
1. Desarrollo inicial de la plataforma (horas de ingeniería de software)
2. Infraestructura de servidores y almacenamiento en la nube
3. Licencias de herramientas de desarrollo (si aplica)
4. Capacitación y soporte post-lanzamiento
5. Mantenimiento evolutivo y actualizaciones normativas

---

## 8. Requerimientos Funcionales

### 8.1 Módulo de Autenticación y Roles
- **RF-01:** El sistema debe permitir inicio de sesión mediante correo institucional UMSS.
- **RF-02:** El sistema debe asignar roles automáticamente: Administrador (DUEA), Técnico DUEA, Coordinador de Carrera, y Vista Pública (estudiantes/egresados).
- **RF-03:** Cada rol debe tener acceso diferenciado a módulos y acciones del sistema.

### 8.2 Dashboard y Visualización
- **RF-04:** El sistema debe mostrar un **Dashboard de Semáforos** (verde/amarillo/rojo) con el estado de avance de cada carrera en un solo vistazo.
- **RF-05:** El dashboard del administrador debe mostrar: facultades registradas, carreras acreditadas, carreras en proceso, carreras con retrasos, y últimas actividades.
- **RF-06:** El sistema debe permitir filtrar el dashboard por modalidad (CEUB/ARCU-SUR), facultad y carrera.
- **RF-07:** Las visualizaciones deben incluir gráficos de barra de progreso por dimensión/fase de acreditación.

### 8.3 Gestión Documental
- **RF-08:** El sistema debe mantener un **historial de versiones** por documento, registrando autor, fecha y descripción del cambio.
- **RF-09:** El sistema debe permitir la carga de documentos (PDF, DOCX) asociados a fases y subfases específicas de acreditación.
- **RF-10:** El sistema debe validar el formato y tipo de documento según los criterios de cada subfase (CEUB/ARCU-SUR).
- **RF-11:** El sistema debe incluir un **buscador personalizado** por título, carrera, facultad y gestión.
- **RF-12:** Los técnicos deben poder previsualizar documentos PDF directamente en el sistema sin necesidad de descargarlos.

### 8.4 Flujos de Aprobación
- **RF-13:** Los coordinadores deben poder cargar documentos y enviarlos para revisión con un flujo de estados: Pendiente → En Revisión → Aprobado / Rechazado con observaciones.
- **RF-14:** Los técnicos deben poder aprobar o rechazar subfases con comentarios, generando automáticamente una notificación al coordinador responsable.
- **RF-15:** El sistema debe incluir un **modal de confirmación** antes de acciones irreversibles (eliminación de archivos, cierre de fases).

### 8.5 Notificaciones y Alertas
- **RF-16:** El sistema debe enviar alertas automáticas por correo institucional ante: retrasos en entrega, subfases rechazadas, y próximos vencimientos de plazos.
- **RF-17:** El sistema debe mostrar notificaciones in-app con indicadores visuales de tareas urgentes.

### 8.6 Reportes
- **RF-18:** El sistema debe permitir generar un **Informe Ejecutivo** en PDF con un máximo de 2 clics, sin intervención técnica.
- **RF-19:** Los reportes deben incluir: estado por carrera, porcentaje de avance por fase, documentos pendientes, y alertas activas.
- **RF-20:** El administrador debe poder descargar reportes históricos de acreditaciones anteriores.

### 8.7 Gestión de Fases de Acreditación
- **RF-21:** El sistema debe permitir al técnico crear, editar y eliminar fases y subfases de acreditación por carrera y modalidad.
- **RF-22:** Cada subfase debe contener: descripción, formatos requeridos, fechas de inicio y fin, y estado de cumplimiento.
- **RF-23:** El sistema debe generar cronogramas automáticos de actividades al iniciar un nuevo proceso de acreditación.

---

## 9. Requerimientos No Funcionales

- **RNF-01 — Usabilidad:** La interfaz debe ser operable por usuarios con nivel técnico bajo (4/10) sin capacitación previa extensa. Botones grandes, lenguaje claro, sin jerga técnica ("cero curva de aprendizaje").
- **RNF-02 — Rendimiento:** El tiempo de carga de páginas principales no debe superar 3 segundos en condiciones de red institucional estándar.
- **RNF-03 — Disponibilidad:** El sistema debe estar disponible al menos el 99% del tiempo durante horario hábil (lunes a viernes, 8:00–18:00 BOT).
- **RNF-04 — Seguridad:** El acceso debe estar protegido por autenticación con correo institucional. Los documentos deben almacenarse en servidores con cifrado en tránsito (HTTPS) y en reposo.
- **RNF-05 — Escalabilidad:** El sistema debe soportar al menos las 12 facultades de la UMSS y sus carreras de grado sin degradación de rendimiento.
- **RNF-06 — Trazabilidad:** Todas las acciones de usuario (carga, aprobación, rechazo, eliminación) deben quedar registradas en un log de auditoría inmutable.
- **RNF-07 — Compatibilidad:** El sistema debe funcionar en los navegadores Chrome, Firefox y Edge en sus versiones actuales, sin requerir instalación de software adicional.

---

## 10. Priorización de Requerimientos (MoSCoW)

### Must Have (Debe tener — MVP)
- Inicio de sesión con credenciales institucionales y asignación de roles.
- Dashboard de control con estado de acreditación por carrera y facultad.
- Gestión de actividades organizada en fases con seguimiento de cumplimiento.
- Carga de documentos por subfase con confirmación de recepción.
- Base de datos de carreras, facultades y fases preconfiguradas.
- Sistema de aprobación y notificación entre coordinador y técnico.

### Should Have (Debería tener)
- Sección para seleccionar tipo de acreditación (CEUB/ARCU-SUR).
- Perfil de usuario técnico con configuraciones personalizadas.
- Buscador de documentos dentro del sistema.
- Historial de versiones por documento.
- Flujo visual de observaciones y retroalimentación.

### Could Have (Podría tener)
- Chatbot de información y soporte.
- Administración y edición avanzada de fases por el administrador.
- Generación de reportes automáticos de acreditación por carrera.

### Won't Have (No tendrá esta versión)
- Pagos por certificaciones.
- Matrices de evaluación externas.
- Control de respaldos manuales por el usuario.
- Seguimiento de bitácoras internas.
- Generación automática de reportes de seguimiento.

---

## 11. Supuestos, Riesgos, Restricciones y Dependencias

### 11.1 Supuestos
- La DUEA y la UMSS proporcionarán acceso a la información de carreras, facultades y fases de acreditación actuales para la migración inicial de datos.
- Los usuarios contarán con correo electrónico institucional activo para autenticación.
- La UMSS dispone de infraestructura de red que permite acceso web desde los puestos de trabajo de la DUEA y las jefaturas de carrera.
- Las normativas CEUB y ARCU-SUR vigentes al momento de desarrollo no sufrirán cambios estructurales mayores durante la primera versión del sistema.

### 11.2 Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Resistencia al cambio por parte de usuarios senior (nivel técnico bajo) | Alta | Alto | Diseño de "cero curva de aprendizaje" + capacitación presencial + interfaz similar a ofimática familiar |
| Cambios en normativas CEUB/ARCU-SUR que requieran reconfiguración del sistema | Media | Alto | Arquitectura modular que permita actualizar taxonomías sin rediseño completo |
| Falta de compromiso de coordinadores de carrera para adoptar el sistema | Media | Alto | Flujos simplificados + notificaciones automáticas + beneficio directo visible (menos papeles) |
| Pérdida de datos durante migración desde sistemas actuales (Excel/Drive) | Baja | Crítico | Plan de migración por fases con validación manual + respaldos automáticos |
| Sesiones expiradas y lentitud en carga de archivos pesados (problema actual) | Alta | Medio | Optimización de carga de archivos + timeout extendido + pre-visualización sin descarga |

### 11.3 Restricciones
- El sistema debe cumplir estrictamente con las normativas CEUB y ARCU-SUR vigentes en Bolivia.
- La interfaz debe ser accesible sin necesidad de instalar software adicional (solución web pura).
- Los usuarios senior (jefatura, coordinadores) no deben requerir más de una sesión de capacitación para operar las funciones principales.
- El presupuesto de implementación está sujeto a la aprobación institucional de la UMSS.

### 11.4 Dependencias
- **Interna:** Disponibilidad del equipo de desarrollo AcredIA para implementar y mantener el sistema.
- **Institucional:** Apoyo formal de la DUEA y la UMSS para la implementación, onboarding y provisión de datos.
- **Normativa:** Acceso a la documentación oficial actualizada de CEUB y ARCU-SUR para configurar las taxonomías del sistema.
- **Tecnológica:** Proveedor de infraestructura cloud para hosting y almacenamiento de documentos.
- **Operativa:** Existencia y vigencia de correos institucionales UMSS para todos los usuarios del sistema.

---

## 12. Glosario

| Término | Definición |
|---|---|
| **DUEA** | Dirección Universitaria de Evaluación y Acreditación de la UMSS |
| **CEUB** | Comité Ejecutivo de la Universidad Boliviana — organismo normativo nacional de acreditación |
| **ARCU-SUR** | Acreditación Regional de Carreras Universitarias del MERCOSUR — normativa regional |
| **SIGESA** | Sistema Inteligente de Gestión y Seguimiento de Acreditaciones |
| **Single Source of Truth** | Única Fuente de Verdad: repositorio centralizado que elimina versiones duplicadas |
| **Dashboard de semáforos** | Panel de control visual con indicadores verde/amarillo/rojo por estado de avance |
| **Cero curva de aprendizaje** | Principio de diseño UX: interfaz operable sin capacitación técnica extensa |
| **Amnesia de Versiones** | Patrón detectado: pérdida de trazabilidad por ausencia de control de versiones documental |
| **Fase / Subfase** | Unidad estructural del proceso de acreditación definida por CEUB o ARCU-SUR |
| **Coordinador de carrera** | Actor responsable de reunir y entregar la documentación de autoevaluación de su carrera |

---

*Documento generado con base en las Bitácoras del Módulo 1 (Lean Startup) y Módulo 2 (UX/UI) del proyecto AcredIA — UMSS, Cochabamba, Bolivia, 2026.*
