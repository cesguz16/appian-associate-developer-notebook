# Tipos de usuario y roles en Appian

Guía rápida de repaso con ejemplo. La idea central: **tipo de cuenta + rol de sistema + grupo de aplicación = acceso real**.

![Infografía: tipos de usuario y roles en Appian](assets/appian-tipos-usuario-roles.svg)

## 1. Solo hay dos tipos de usuario

| Tipo | Para quién | Qué implica |
|---|---|---|
| **Basic User** | Usuarios de negocio, desarrolladores y soporte | No tiene acceso amplio por defecto; se le concede mediante roles y grupos. |
| **System Administrator** | Administradores de la plataforma | Máximo nivel de derechos: Admin Console, usuarios, roles y configuración del entorno. |

Un desarrollador **no** necesita ser System Administrator.

## 2. Roles de sistema

Los roles se asignan mediante **system groups** y determinan a qué zonas de Appian puede acceder una persona:

- **Application User:** Tempo, sites e interfaces embebidas; sin acceso a Designer ni Admin Console.
- **Tempo User:** acceso específico a Tempo, con control más fino que Application User.
- **Designer:** acceso a Appian Designer. Para crear o modificar process models también necesita **Process Model Creators**.
- **Process HQ User:** acceso a Process HQ; crear vistas, informes o dashboards requiere permisos adicionales.
- **Data Governor:** gestiona qué record types están disponibles en Process HQ y asigna data stewards.
- **Service Account:** cuenta técnica para invocar web APIs con API keys u OAuth; no inicia sesión interactiva.
- **Database Administrator / Editor / Viewer:** solo en Appian Cloud, para la base de datos mediante phpMyAdmin.

## 3. Ejemplo: aplicación de créditos (CR)

| Persona | Combinación | Resultado |
|---|---|---|
| Ana, analista | Basic User + Application User + `CR Analysts` | Usa el site, ve records y completa tareas. |
| Luis, desarrollador | Basic User + Designer + Process Model Creators + `CR Developers` | Construye la aplicación en DEV sin ser System Administrator. |
| Marta, plataforma | System Administrator | Administra el entorno y los usuarios. |
| Integración externa | Service Account + acceso mínimo a la API | Invoca web APIs sin login interactivo. |

## Trampas de examen

- **Basic User ≠ usuario sin permisos.** Significa que sus permisos vienen de roles y grupos.
- **Designer ≠ System Administrator.** Designer construye aplicaciones; System Administrator administra la plataforma.
- **Application User ≠ grupo de aplicación.** El primero es un rol de sistema; `CR Analysts` es un grupo propio de la aplicación.
- El rol de sistema abre la zona —Designer, Tempo, Process HQ—; el grupo de aplicación y el role map de cada objeto deciden qué puede ver o modificar dentro.

## Documentación oficial

- [User Roles](https://docs.appian.com/suite/help/24.4/User_Roles.html)
- [Manage Users](https://docs.appian.com/suite/help/26.6/User_Management.html)
- [Object Security](https://docs.appian.com/suite/help/25.4/object-security.html)
