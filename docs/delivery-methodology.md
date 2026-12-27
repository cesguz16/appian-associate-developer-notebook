# Appian Delivery Methodology — resumen de estudio

## Idea central

La metodología tiene **cuatro fases**: **Initiate → Build → Release → Optimize**. No hay una quinta fase llamada “Resultado”; el resultado de negocio es el objetivo que se define y se mide, no una fase adicional.

Frase para recordarla: **Initiate decide · Build construye · Release entrega · Optimize aprende.**

## Artefactos de salida por fase

| Fase | Salida principal | Artefactos de apoyo | Criterio de salida |
|---|---|---|---|
| Initiate | Release plan con el primer incremento definido | Vision board/charter, personas, story map, product backlog priorizado, restricciones no funcionales, prototipos, DoR/DoD, estrategia de pruebas y despliegue | Sabemos qué éxito buscamos, qué construimos primero y cómo trabajaremos |
| Build | Incremento funcional probado en cada sprint | Objetos Appian, packages, test cases y resultados, backlog refinado, feedback de la demo, documentación actualizada | Negocio puede ver y validar valor real |
| Release | Aplicación desplegada en producción | Package/release candidato, plan de despliegue, UAT aprobada, defect log, formación, comunicación, rollback e hypercare | Usuarios reales pueden usarla con soporte preparado |
| Optimize | Backlog de optimización priorizado | Dashboard de KPIs, feedback, incidentes, modelo de soporte, lecciones aprendidas y siguiente problema | Sabemos si se logró el resultado y qué mejora sigue |

## Initiate: documento y herramientas

El documento ejecutivo que debe salir de Initiate es un **release plan vivo de una o dos páginas**, enlazado al backlog. Debe contener objetivo y KPI, alcance del primer release y exclusiones, releases/sprints previstos, épicas o stories principales con puntos y capacidad, dependencias y riesgos, entornos y estrategia de despliegue, criterios de aceptación/UAT y responsables.

No es un Gantt cerrado: es una previsión adaptable de las próximas 3–6 iteraciones, construida con el tamaño del backlog y la velocidad del equipo.

Herramientas recomendadas:

- **Jira:** fuente de verdad del trabajo vivo: épicas, user stories, criterios de aceptación, puntos, sprints, releases, riesgos y bloqueos. Responde a *qué hay que hacer, quién lo hace y en qué estado está*.
- **Confluence:** memoria del proyecto: charter, visión, KPIs, release plan ejecutivo, arquitectura, decisiones, DoR/DoD, actas, retrospectivas, manuales y procedimiento de despliegue/rollback. Responde a *por qué lo hacemos, cómo funciona y qué decidimos*.
- **FigJam o Microsoft Whiteboard:** descubrimiento colaborativo: personas, story map, recorrido del usuario, talleres de design thinking, prototipos ligeros y priorización visual. FigJam es la alternativa más parecida a Miro; Whiteboard encaja si la empresa ya trabaja con Microsoft 365/Teams. Otras opciones: Lucidspark/Lucidchart para procesos y arquitectura, Mural para facilitación, Excalidraw para bocetos rápidos y diagrams.net para arquitectura técnica.
- **Appian Composer / Plan View:** aterriza el diseño en Appian: personas, modelo de datos, pantallas y objetos iniciales como grupos y record types.

Flujo práctico: **FigJam/Whiteboard para explorar → Jira para convertir lo explorado en stories → Confluence para documentar decisiones → Composer para aterrizar el diseño en Appian.**

## Cuándo definir arquitectura y diseño

### Initiate: arquitectura fundacional

Se define lo suficiente para no construir sobre una base equivocada: modelo conceptual de negocio y datos, personas/grupos/seguridad, record types principales y relaciones, integraciones externas, flujos y pantallas críticas, reporting, requisitos no funcionales (usuarios, volumen, rendimiento, accesibilidad y seguridad) y estándares de nombres, estructura y despliegue. Al final de Initiate encaja una revisión de arquitectura de la solución.

### Build: diseño detallado e incremental

En cada sprint se diseña con detalle solo lo que se va a construir: interfaces concretas, process models y reglas, campos/relaciones/consultas, seguridad por objeto y registro, integraciones específicas, pruebas y criterios de aceptación.

Regla práctica: **en Initiate decides la arquitectura que sería cara de cambiar; en Build, el diseño que puede evolucionar story a story.**

## Roles por fase

Los perfiles no aparecen y desaparecen por fase: trabaja un equipo multidisciplinar estable y cambia la intensidad de cada rol.

| Fase | Lideran | Acompañan |
|---|---|---|
| Initiate | Product Owner, analista funcional/BA, arquitecto Appian | SMEs, usuarios, UX, Team Lead, QA/Test Manager |
| Build | Desarrolladores Appian, Team Lead | PO/BA, arquitecto, UX, QA |
| Release | Negocio/PO, QA/UAT, Team Lead o Release Manager | Desarrolladores, arquitecto, plataforma/DevOps, seguridad, soporte, formación |
| Optimize | PO, analista funcional/de procesos, soporte | Desarrolladores, arquitecto, QA, datos/process mining |

Matices importantes:

- En Initiate, design thinking y Lean Six Sigma ayudan, pero no son obligatorios ni suficientes. El funcional necesita descubrimiento de producto, análisis de procesos, gestión de stakeholders, KPIs con línea base y conversión de necesidades en stories priorizadas.
- Conviene separar **Product Owner** (decide y prioriza), **analista funcional/BA** (descubre, detalla y valida) y **SMEs/usuarios** (realidad operativa).
- El arquitecto no actúa solo en Initiate: revisa diseño, rendimiento, seguridad e integraciones en Build y readiness técnica en Release.
- QA no entra al final: ayuda desde Initiate con estrategia y criterios, automatiza y prueba en Build, y valida UAT/regresión en Release.
- En Release, la aceptación es de negocio/PO con usuarios reales; QA no lidera solo.
- En Optimize hacen falta métricas de uso, KPIs, incidentes y feedback; sin datos, se convierte en una lista de opiniones.

## Entregas de valor y DevOps

En Appian no se trabaja con ramas Git por story dentro del entorno. El espacio de trabajo es el **entorno DEV compartido** y la unidad de entrega es el **package**: un conjunto de objetos y configuración asociados a una story o funcionalidad. Varios packages pueden agruparse en una **release** y promocionarse entre entornos, típicamente **DEV → TEST/QA → PROD**.

Equivalencia orientativa con el mundo Git:

| Mundo Git | Equivalente práctico en Appian |
|---|---|
| Feature branch | Package por story/función |
| Release branch | Release que agrupa packages |
| Pull request | Revisión del package + Compare and Deploy |
| Merge | Promoción/despliegue entre entornos |
| Tag | Versión del package/release exportado |
| CI/CD | Deployment APIs + Jenkins/GitHub Actions u otro pipeline |

**Compare and Deploy** permite comparar origen y destino e inspeccionar avisos de seguridad, pruebas fallidas y precedentes ausentes antes de desplegar. Las **deployment APIs** permiten exportar, inspeccionar e importar programáticamente para automatizar el pipeline. Git puede guardar el registro versionado de artefactos exportados, pero no es el espacio vivo donde se fusionan objetos Appian como código tradicional.

Frase para recordarlo: **en Appian no entregas ramas; entregas packages pequeños y frecuentes que atraviesan entornos.**

## Pruebas automáticas

Modelo en tres capas:

1. **Unitarias:** test cases guardados en expression rules, con entradas y salidas esperadas; ejecución por lotes y avisos de cobertura/pruebas fallidas en la inspección del despliegue.
2. **Integración/proceso:** integraciones, flujo de proceso, record actions, web APIs y procesos de prueba cuyos resultados pueden condicionar el pipeline.
3. **UI/end-to-end:** FitNesse for Appian, Cucumber for Appian o Appian Selenium API, simulando a un usuario que navega por records, actions, sites y tareas.

Ubicación en el pipeline: en DEV, pruebas unitarias antes de empaquetar; al desplegar a TEST, inspección del package y regresión; en TEST, integración y E2E; en PROD, smoke tests mínimos tras el despliegue. Un proceso post-despliegue puede ejecutar pruebas de reglas o disparar Jenkins.

Guía práctica: **muchas pruebas rápidas, algunas de integración y pocas E2E sobre flujos críticos; no perseguir el 100 % de cobertura automática.**

## Trampas de examen y errores frecuentes

- Añadir “Resultado” como quinta fase: incorrecto; son cuatro fases.
- Diseñar toda la aplicación en Initiate: incorrecto; Initiate define la base y Build detalla por incrementos.
- Pensar que QA solo participa en Release: incorrecto; la calidad se construye desde Initiate/Build.
- Pensar que el funcional desaparece en Build: incorrecto; PO/BA siguen refinando y validando.
- Equiparar packages con ramas Git fusionables: incorrecto; son unidades de despliegue promocionadas entre entornos.
- Confundir Jira con Confluence: Jira gestiona el trabajo; Confluence guarda conocimiento y decisiones.

## Fuentes oficiales y de comunidad

- Appian Delivery Methodology: https://community.appian.com/delivery-28/the-appian-delivery-methodology-1189
- Delivery Process Overview: https://community.appian.com/delivery-28/delivery-process-overview-1205
- Initiating an Appian Project (Sprint 0): https://community.appian.com/delivery-28/initiating-an-appian-project-sprint-0-1288
- Introduction to Application Building in Appian: https://docs.appian.com/suite/help/25.2/introduction-to-application-building.html
- Appian Composer / Plan View: https://docs.appian.com/suite/help/25.2/plan-view.html
- Process Automation Team Essentials: https://community.appian.com/people-27/process-automation-team-essentials-1200
- How to Select the Right Appian Delivery Partner: https://community.appian.com/vision-26/how-to-select-the-right-appian-delivery-partner-1206
