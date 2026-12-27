# Transcripción de notas manuscritas de Appian — páginas 9 a 16

> Transcripción fiel de lo legible, conservando los términos en inglés. Se han normalizado solo grafías evidentes cuando la palabra pretendida es inequívoca. Lo dudoso se marca como `[ilegible/dudoso: …]`.

## Página 9 — AI prompts, creación de objetos, naming y vistas de gestión

### Transcripción

2. Effective prompts
   - Action you want
   - Target object by name
   - Expected outcome

3. Chat with AI to learn more about existing application, brainstorming, troubleshooting and more

Create new objects individually

Create new objects from other object

Name Convention

App Prefix + name

Folder

Security
- Administrator
- Users

UUIDs

Manage Objects

Build view `[dudoso: la primera palabra parece “Build”]`

Board

Board: Organize user story from your application into status column `[dudoso: “status columns”]`

All Objects Tab: list every design object `[dudoso: “Tab lists”]`

### Diagramas

Sin diagramas. Es una lista de epígrafes y notas breves.

## Página 10 — Organize objects into folders / Knowledge Center

### Transcripción

Organize objects into folders

Has hierarchy: Parent folders and folder type

First create folder hierarchy before build your app

Folder types
- Process Model Folder
- Knowledge Center
- Rule Folder
- Document Folder

When you create an app, the parent folders are created:
- Process Models
- Knowledge Center
- Rule & Constant `[dudoso: probablemente “Rules & Constants”]`

Child Folder

Subfolders to further organize the object in your application

Common practice to create subfolder in Rule & content `[dudoso: escrito “content”; en la lista anterior parece “Constant”]` for constant, Expression, Interfaces and query expressions.

Knowledge Center

Stores document folders and files for the application

Artifacts like icons & logos

Application Document: Supporting documentation of the application

### Diagramas

Sin diagramas. La jerarquía de carpetas se expresa como lista.

## Página 11 — Security Inheritance y gestión de objetos

### Transcripción

Security Inheritance

Objects in document and rule folders automatically inherit the security permission from the folder.

Process Model **DO NOT PROVIDE SECURITY INHERITANCE**.

Find Objects and update their properties

All objects tab: filter by object, search and switch the hierarchical view

To manage, select the checkbox next to an object; various buttons will display above the object list

Settings menu to modify properties

- Check dependents and precedents
- Move `[dudoso: podría ser “Remove”]` from application and Add existing
- Delete an object
- Update object properties
- New `[tachado en el original]`
- Versions

### Diagramas

Sin diagramas. La frase “DO NOT PROVIDE SECURITY INHERITANCE” está escrita en mayúsculas y subrayada, como advertencia destacada.

## Página 12 — Manage Application, otras vistas y workspaces

### Transcripción

Manage Application

The application view

Security: Determines which group can view and interact with the application

Default: only application creator (who is added to the application administrator group) and system administrator have access to the application.

Properties: name, prefix, description, user group and Administrator group

Delete: Delete an application does not delete the objects inside it

Import / Export: application are imported and exported between environments

Other views

Packages
- View packages in the environment

Deploy
- Tracks your environment incoming and outcoming `[dudoso: “outgoing”]` deployment history

Monitor
- Health of your environment

Users
- List of users in the environment.

Other Workspace

Process HQ
- Can create reports and dashboards, identify insights

### Diagramas

Sin diagramas. Estructura de epígrafes con definiciones breves.

## Página 13 — Administrator Console, Cloud Database y otros accesos

### Transcripción

Administrator Console

System administrator configure system, authentication (including users) and integration settings and to monitor system activity

Cloud Database

Access the relational database for your application `[“application” aparece tachado/corregido]`; Appian cloud site

Others

Depends of your organization, you can have access to Case Management Studio and Appian docCenter

### Diagramas

Sin diagramas. Página breve; el resto de la hoja está en blanco.

## Página 14 — Application Security Overview (portada)

### Transcripción

Application Security Overview

### Diagramas

Sin diagramas. Es una página de título/separador, escrita en rojo/rosa en la zona central; el resto está en blanco.

## Página 15 — Layered Security, usuarios y grupos del sistema

### Transcripción

Ensure the right people has access to the right data at the right time

Layered Security in Appian

Authentication
- User Log in: Appian credentials, LDAP, SAML, OpenID Connect.

Object Based Security
- Every design object has a “Role map”

Data Security
- Sync data including record level and field level permissions.

Working with users

System Administrator
- Full key `[ilegible/dudoso: podría ser “Full …”]` Default access to environment and Administrator console

Basic User
- No default access; must be explicitly granted via group membership; these are the business users and developers

Securing with groups

System Groups
- Default Appian groups that control access to key platform areas and administration capabilities: Appian designer, Process HQ, tempo `[dudoso: escrito “tempo”]` and more

### Diagramas

Sin diagramas. Las capas de seguridad se presentan como epígrafes sucesivos, no como dibujo de capas.

## Página 16 — Custom Groups y niveles de permiso

### Transcripción

Custom Groups

Groups created to organize users
- Role base Groups: base on user's business role
- Functional Group: Provides specific access to certain element or data
  - ex. Contract reviewer
  - Social security number Viewer

Not all objects require set permissions to interact with. Ex. Expression rules, constants, and interfaces are supporting objects used from others objects

Sites, Process models and record types require permissions to see, trigger, and access data.

### Tabla de niveles de permiso

| Permission Level | Capability | Example |
|---|---|---|
| Administrator | Full rights: Edit, delete, and modify security | lead developer |
| Editor | Can view/modify property/content, but cannot delete or change security. Must be editor to upload or modify documents in knowledge center | Developers team |
| Viewer | End-users interaction or read only view for designers | All-users |
| Deny | Explicitly blocks access even if the user are in another group | — |

### Diagramas

Tabla manuscrita de tres columnas —Permission Level, Capability y Example— con cuatro filas: Administrator, Editor, Viewer y Deny. La celda de ejemplo de Deny queda vacía.

---

# Temas y conceptos clave de este bloque (páginas 9–16)

- **Uso de AI en Appian:** prompts efectivos (acción, objeto destino por nombre y resultado esperado) y chat con AI para conocer una aplicación existente, brainstorming y troubleshooting.
- **Creación y gestión de objetos:** crear objetos individualmente o desde otro objeto; vistas Build, Board y All Objects; buscar/filtrar, vista jerárquica, seleccionar con checkbox y menú Settings.
- **Naming convention:** App Prefix + name; mención a UUIDs.
- **Organización en carpetas:** crear primero la jerarquía; tipos de carpeta (Process Model Folder, Knowledge Center, Rule Folder, Document Folder); carpetas padre creadas con la app y child folders/subfolders, en especial para constants, expressions, interfaces y query expressions.
- **Knowledge Center:** guarda document folders y files, artifacts como icons & logos y la documentación de apoyo de la aplicación.
- **Security inheritance:** los objetos en document/rule folders heredan permisos de la carpeta; los process models no proporcionan herencia de seguridad (advertencia subrayada).
- **Dependencias y ciclo de vida del objeto:** dependents/precedents, añadir objetos existentes, eliminar objetos, actualizar propiedades y versiones.
- **Manage Application:** seguridad de la aplicación y acceso por defecto (creador/administrador de la aplicación y system administrator), propiedades (name, prefix, description, user group, administrator group), borrar la aplicación sin borrar sus objetos, e import/export entre entornos.
- **Vistas del entorno:** Packages, Deploy (historial de despliegues entrantes/salientes), Monitor (salud del entorno) y Users.
- **Otros workspaces/herramientas:** Process HQ (reports, dashboards, insights), Administrator Console (sistema, autenticación, integraciones y actividad), Cloud Database (base de datos relacional en Appian Cloud), Case Management Studio y Appian docCenter según la organización.
- **Application Security Overview / Layered Security:** acceso de las personas adecuadas a los datos adecuados en el momento adecuado; Authentication (Appian credentials, LDAP, SAML, OpenID Connect), Object Based Security (role map por objeto) y Data Security (permisos a nivel de record y de campo en datos sincronizados).
- **Tipos de usuario:** System Administrator frente a Basic User sin acceso por defecto, con acceso concedido explícitamente mediante grupos.
- **Grupos:** System Groups por defecto y Custom Groups, divididos en role-based groups y functional groups (ejemplos: Contract reviewer, Social security number Viewer).
- **Objetos que requieren permisos frente a supporting objects:** sites, process models y record types requieren permisos para ver, disparar y acceder a datos; expression rules, constants e interfaces se usan desde otros objetos.
- **Niveles de permiso:** Administrator, Editor, Viewer y Deny, con sus capacidades y ejemplos (lead developer, developers team, all-users).

## Dudas de lectura a confirmar

- Página 9: “Build view” y la redacción exacta de Board/All Objects Tab.
- Página 10: “Rule & Constant(s)” frente a “Rule & content” al hablar de subcarpetas.
- Página 11: “Move from application” frente a “Remove from application”.
- Página 15: la expresión tras System Administrator (“Full key” `[dudoso]`) y “tempo”.
