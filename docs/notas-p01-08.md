# Transcripción de notas manuscritas de Appian — páginas 1–8


Criterio: transcripción fiel del contenido legible, conservando los términos en inglés. Se normaliza la ortografía cuando la palabra pretendida es clara; lo dudoso se marca como `[ilegible/dudoso]` o con una nota entre corchetes. No se añade información externa.

## Página 1 — Appian Architecture: Introduction to Appian Apps

### Título/tema
- **Appian Architecture: Introduction to Appian Apps**
- **What is an Appian application**

### Transcripción
- **Appian Designer:** Workspace where you build applications.
- **Design Objects:** Building blocks that make up an application.
- **Application:** Container that holds design objects to achieve a business use case.
- **Plan View:** Where you use Composer to create a plan and generate design objects.
- **Build View:** Where you create and configure design objects.
- **Groups:** Manage users' access and permissions.
- **Record Types:** Connect to and model your data and configure how your data is viewed, acted upon, and secured.
- **Interfaces:** Determine what users see and interact with in your app.
- **Sites:** Provide the user-facing entry points to an application.
- **Process Model:** Automate business workflows by defining the sequence of tasks, decisions, and data flow.

### Diagramas
- Sin diagramas; lista de definiciones.

## Página 2 — Plan your Application / Appian Delivery Methodology

### Título/tema
- **Plan your Application**
- **Appian Delivery Methodology**

### Transcripción y diagrama descrito
Diagrama de flujo con cuatro círculos en secuencia:

`Idea → Initiate → Build → Release → Optimize → Business Outcome`

Debajo, una flecha de retorno desde **Optimize** hacia **Build**, y otra referencia hacia **Initiate**, con la etiqueta:

- **Next problem to solve**

Tabla de tres columnas. La primera cabecera parece decir **Team**, aunque por el contenido podría ser **Term** `[dudoso]`; las otras cabeceras son **Definition** y **Example**.

| Team/Term `[dudoso]` | Definition | Example |
|---|---|---|
| User Persona | Representation of group of people who interact with the application | Registrar `[dudoso: escrito “Registier”]`, managers |
| Requirement | Gathered from user cases, define what application needs to do | Display vehicles |
| User Story | Describe how the user interact with the application | As a registrar I need to search for, filter and sort a list of vehicles |

## Página 3 — Secure your Application: Groups

### Título/tema
- **Secure your Application: Groups**

### Transcripción
- In your application each persona should be translate into a group.
- In Appian, security is managed by assigning permission to a group.
- Groups help you organize users who will need similar permissions and functionality in an application.

#### Types of groups
- **User group:** Parent group containing all users of the application.
- **Administrators groups:** Users who can administer the application; they can create, modify, delete and secure application objects.
- **Role-based group:** Groups for business users depending [on] the application.

- **Permission Level:** viewer, administrator
- Set functionality
- Task Assignment
- Security Inheritance
- System Group

### Diagramas
- Dos candados dibujados en la esquina superior derecha, como ilustración del tema de seguridad.

## Página 4 — Manage Your Data: Record Type / Automate Your Process Model

### Título/tema
- En la parte superior aparece tachado: **Record Type Capabilities** `[tachado]`.
- **Manage Your Data: Record Type**
- Más abajo: **Automate Your Process Model**

### Transcripción
#### Data Fabric
- Unify your enterprise data from different system into one place.

#### Data Modelling
- Entity Relationship Diagram — **ERD**

#### Record Type
- Data fabric is build as record types with various sources.

#### Record Type Capabilities
- Connect to a source data
- Model your data
- View your data: To see in portal or sites for users
- Take Action `[escrito “Tene Action”, dudoso]`: Record action connect to a process model.
- Secure Data: Allow to the right people to see the right data.

#### Automate Your Process Model
La página se divide en dos columnas.

Columna izquierda:
- Process modeling
- BPMN
- Workflow Nodes
  - Events
  - Gateways
  - Activities
  - Human Task

Columna derecha:
- **Smart Service**
  - Specialized business services often automated.
- Add AI to your Process Model
- AI Agent
- AI Skills
- Configure and add as a smart service

### Diagramas
- Sin diagrama de flujo; distribución en dos columnas para process modeling y smart services.

## Página 5 — Design User Experiences: Interfaces, Sites and Portals

### Título/tema
- **Design User Experiences: Interfaces, Sites and Portals**

### Transcripción
- Developers build user [with UI: inserción manuscrita] interface design object then configure sites and portals.

#### Mockup the design in Composer
- UX preview in plan display generated mockups of your application.

#### Interfaces
- Design object where you build the UI.
- Modes
- Palette
- Preview Option
- Live View
- Configuration Panel

#### Ways to build an Interface
- AI mode
- Design mode
- Expression mode

#### How Data Flows
- Rule inputs

#### Reporting
- Enterprise data available through your data fabric.
- Be aware of what kind of reports your business user will need.

### Diagramas
- Sin diagramas; lista jerárquica de conceptos.

## Página 6 — Reporting, Sites and Portals, User Experience Design

### Título/tema
Continuación de la página anterior: reporting, sites/portals y diseño de experiencia de usuario.

### Transcripción
- Developers
- Add to interface in Appian design
- There are many components to include
- Charts, grid, KPIs
- Business Users and developer Design reports in Process HQ `[dudoso: escrito “process hq”]`.
- In Process HQ `[dudoso]`, business users can create their own reports and dashboards.
- As developer you can also build your reports and dashboards and include them to application or share with business users.

#### Site and portals
- Where your users engage with the user experiences.
- **Sites:** Custom experience for signed-in users.
- **Portals:** Public websites that allow users without Appian login interact with the application.

#### User Experience Design
- Make functional, efficient, intuitive and beautiful.
- SAIL Design System

### Diagramas
- Sin diagramas.

## Página 7 — Create an Application: First Steps

### Título/tema
Página de portada/separador:

- **Create an Application**
- **First Steps**

### Transcripción
- Solo contiene el título anterior; el resto de la página está en blanco.

### Diagramas
- Ninguno.

## Página 8 — Overview Appian Designer / Manage Objects

### Título/tema
- **Overview Appian Designer**
- **Manage Objects**
- **Create New Objects**

### Transcripción
#### New Application
- `[código de ejemplo omitido]` `[código dudoso]`

Tabla de permisos:

| User or group | Permission Level |
|---|---|
| `[código de ejemplo omitido] Administrators` `[código dudoso]` | Administrator |
| `[código de ejemplo omitido] Users` `[código dudoso]` | Viewer |

- [Editor, Deny]

#### Manage Objects
- Types of design object
- **Group:** Representation of personas.
- **Record Type:** Connect to and model data.
- **Process Model:** Automate business workflow.
- **Expression Rule:** Perform a wide range of functions.
- **Interfaces:** What user see and interact with your app.
- **Site & Portals:** Provide user-facing entry point.
- **AI Agent:** Configure AI functionality.

#### Create New Objects
- Build with Composer
  - Composer execute changes under your user account.
  - For multi-object requests `[dudoso: palabra manuscrita poco clara]` proposes a task plan.

### Diagramas
- Tabla sencilla de grupo/usuario frente a nivel de permiso.
- Una flecha o marca de sangría bajo “Build with Composer” que agrupa las dos notas sobre Composer.

---

# Temas y conceptos clave del bloque (páginas 1–8)

## Temas
1. Arquitectura e introducción a las aplicaciones Appian.
2. Qué es una aplicación Appian y qué objetos de diseño la componen.
3. Planificación de la aplicación y Appian Delivery Methodology.
4. Personas, requirements y user stories.
5. Seguridad de la aplicación mediante groups.
6. Gestión de datos con Data Fabric y Record Types.
7. Automatización con Process Models, BPMN, workflow nodes y smart services.
8. IA en procesos: AI Agent y AI Skills como smart service.
9. Diseño de experiencias: Interfaces, Sites y Portals.
10. Reporting y dashboards a partir de la data fabric.
11. User Experience Design y SAIL Design System.
12. Primeros pasos para crear una aplicación en Appian Designer.
13. Gestión y creación de objetos, incluido Build with Composer.

## Conceptos clave
- Appian Designer; Plan View; Build View; Composer.
- Application como contenedor de design objects para un business use case.
- Design objects: Groups, Record Types, Process Models, Expression Rules, Interfaces, Sites, Portals y AI Agents.
- Appian Delivery Methodology: Initiate, Build, Release, Optimize; business outcome; next problem to solve.
- User Persona, Requirement y User Story, con ejemplo de registrar/managers y vehículos.
- Seguridad por grupos: cada persona se traduce en un grupo; permisos asignados a grupos.
- Tipos de grupo: user group padre, administrators group y role-based groups; permission levels viewer/administrator y menciones a editor/deny.
- Task assignment, security inheritance y system group.
- Data Fabric: unificación de datos empresariales de distintos sistemas.
- Data modelling y ERD.
- Capacidades del Record Type: conectar a la fuente, modelar, ver datos en sites/portals, record actions conectadas a process models y seguridad de datos.
- Process modeling con BPMN: events, gateways, activities y human tasks.
- Smart services como servicios de negocio especializados, a menudo automatizados.
- Interfaces como objeto de diseño de la UI; palette, preview, live view y configuration panel.
- Modos de construcción de interfaces: AI mode, Design mode y Expression mode.
- Rule inputs como parte de cómo fluyen los datos en una interfaz.
- Reporting: charts, grids, KPIs, reports y dashboards; Process HQ `[dudoso]`.
- Sites para usuarios con sesión iniciada; Portals como sitios públicos sin login de Appian.
- UX funcional, eficiente, intuitiva y atractiva; SAIL Design System.
- Nueva aplicación con grupos Administrators/Users y niveles Administrator/Viewer.
- Composer ejecuta cambios bajo la cuenta del usuario y, para peticiones multi-objeto `[dudoso]`, propone un task plan.

## Dudas de lectura importantes
- Página 2: la primera cabecera de la tabla puede ser **Team** o **Term**; el ejemplo parece **Registrar**, pero está escrito de forma dudosa.
- Página 4: **Take Action** se interpreta a partir de una grafía dudosa (“Tene Action”).
- Página 6: **Process HQ** es la lectura más probable de “process hq”, pero conviene confirmarla.
- Página 8: el código de aplicación/grupos se lee como `[código de ejemplo omitido]`, sin certeza total; también es dudosa la palabra en “multi-object requests”.
