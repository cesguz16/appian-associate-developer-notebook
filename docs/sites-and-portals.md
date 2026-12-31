# Build User Experiences: Sites and Portals

Resumen de estudio en español a partir de notas manuscritas, con los términos de Appian en inglés y complementado con la documentación oficial enlazada al final.

## Introducción: conectar usuarios con datos y workflows

Sites y portals conectan a las personas usuarias con los datos y los workflows de la aplicación. La idea de fondo es una **total experience**: una experiencia a medida y sin fricción para cada persona del ecosistema, en cualquier dispositivo.

- **Users who sign in**: los **sites** dan acceso rápido a páginas, tareas e información concretas.
- **Users who don't sign in**: los **portals** permiten interactuar con aplicaciones Appian —enviar formularios o ver información— sin iniciar sesión.

## Elegir la experiencia: site frente a portal

- **Site**: web app que ofrece una experiencia a medida a personas **autenticadas**.
- **Portal**: web app **pública** que permite interactuar con Appian **sin iniciar sesión**.
- **Authentication**: verificar la identidad de la persona, por ejemplo con usuario y contraseña.
- **Service account**: cuenta especial de usuario de Appian que permite al portal interactuar con datos y procesos en nombre de las personas anónimas.

Al evaluar las necesidades:

| | Site | Portal |
|---|---|---|
| Personas | Autenticadas | Anónimas |
| Cuándo | Se requieren tareas; los datos son sensibles | El acceso debe ser público; la facilidad de acceso es prioritaria |

## Crear un site

- **Configuration**: display name y web address identifier.
- **Pages**: páginas y grupos de páginas (page groups).
- **Navigation bar**: layout, style, visuals, identity y toggles.
- **Branding**: colores, formas (shapes), tipografía y vista previa del site (site preview).
- **Troubleshoot**: herramienta de diagnóstico y error log.

## Arquitectura del site

Un site admite hasta **diez ítems de nivel superior** (top-level items), que pueden ser páginas individuales o grupos de páginas. Los tipos de página son:

- **Action**: arranca un proceso de negocio (kick off a business process).
- **Interface**: muestra una interfaz SAIL concreta —landing page o record view— para presentar datos, recoger entrada o visualizar métricas clave.
- **Record list**: lista de registros con búsqueda.
- **Process HQ**: acceso al espacio de Process HQ.

## Seguridad de la experiencia

- **Permission levels**: **Administrator** gestiona y actualiza el site; **Viewer** solo accede a las páginas publicadas.
- **Page visibility**: controla qué personas pueden ver páginas o grupos concretos mediante expresiones de Appian, de modo que un mismo site puede servir contenido distinto a distintas personas (personas).

## Navegación y branding del site

Diseñar el flujo de navegación:

- **Sidebar** para sites complejos, con muchos ítems de nivel superior.
- **Header bar** cuando hay pocas páginas.

Configurar la navigation bar:

- **Layout and style**: header o sidebar; solo aplica al navegador.
- **Color customization**: color de fondo y color de resaltado de la página seleccionada.
- **Identity and recognition**: logo y texto alternativo (alt text).
- **Visual formatting toggles**: mostrar el display name del site en la barra, usar mayúsculas (uppercase capitalization), mostrar el menú de usuario, el enlace de perfil y los enlaces de ajustes de usuario.

La identidad visual (applying visual identity) incluye el color de la barra de carga (loading bar), los toggles de capitalización, las formas (shapes) y el color de acento (accent color).

## Portal Fundamentals

El propósito de los portals es dar acceso público y flexible a una aplicación Appian. Los métodos de acceso son:

- **Public URL**: URL pública directa al portal.
- **Website integration**: integración del portal en un sitio web existente.
- **Progressive Web App (PWA)**: experiencia instalable tipo app.

## Construir un portal

El flujo de trabajo (portal build workspace) es:

1. Recoger requisitos (gather requirements).
2. Crear los objetos de soporte (supporting objects).
3. Crear el objeto portal.
4. Añadir páginas.
5. Configurar permisos.
6. Actualizar el branding.
7. Publicar, probar y desplegar (publish, test, deploy).

Al configurar el objeto portal se trabaja con: **Published**, **Pages**, **Navigation bar**, **Branding**, **Service Access**, **Progressive Web App** y **External Analytics**.

Para trabajar con datos usando record types:

- Lanzar un proceso con **`a!startProcess`**.
- Mostrar datos con **`a!queryRecordType`**.

## Service accounts: el puente de seguridad

En un portal no hay persona autenticada, así que **hay que usar una service account para gestionar la seguridad**: actúa en nombre del portal y es la identidad con la que se accede a datos y procesos. Los requisitos técnicos del flujo de datos son la gestión de permisos (permission management) y las funciones de flujo de datos (data flow functions) anteriores. Dar a esa cuenta más permisos de los necesarios expone datos a cualquiera que abra la URL pública.

## Troubleshooting

### Sites

- Alertas de error por email, pestaña **Troubleshoot** del objeto site, error logs y logs de métricas de uso del site.
- **Permisos y visibilidad**: error común cuando la persona no tiene acceso suficiente. Para entrar en un site hace falta al menos **Viewer** sobre el objeto site, además de Viewer para ver la página concreta y sobre todos los objetos subyacentes, como interfaces o record types.
- **Expresiones e interfaces**: el design error log es el archivo `design-errors.csv`, en el directorio `<Appian-Home>/logs`.

### Portals

La pestaña Troubleshoot del portal reúne: error grid, enlace al portal error log, enlace a la vista de monitorización y descarga del portal server log.

- **Portal errors grid**: muestra hasta **100** de los mensajes de error más recientes de los últimos **90 días**.
- **Portal error log**: CSV descargable con registros de error de las fechas seleccionadas.
- **Portal server log**: log a nivel de sistema del microservicio que ejecuta el portal.
- **Portal monitoring**: métricas de latencia, tráfico y tasa de error de cada portal.

Al interpretar los datos, busca patrones: mensajes de error repetidos, picos en la tasa de error o problemas de latencia. Problemas comunes: errores de conexión y autenticación; fallo al subir archivos porque falta la service account del portal; problemas de data store e integraciones; funciones no soportadas y precedentes ausentes (missing precedents).

## Ideas para no confundir

- **Site = autenticado, tareas y datos sensibles. Portal = anónimo, público y facilidad de acceso.** Si la persona debe iniciar sesión, no es un portal.
- En un portal la seguridad no desaparece: la asume la **service account**, que actúa en nombre de todas las personas anónimas.
- **Viewer** sobre el site no basta: también hacen falta permisos sobre la página y sobre los objetos subyacentes (interfaces, record types).
- **Page visibility** con expresiones adapta el contenido por persona dentro del mismo site; no sustituye a los permisos de objeto.
- Máximo **diez ítems top-level** en la navegación; sidebar para sites complejos, header bar para pocas páginas.
- Para datos en portal: **`a!startProcess`** lanza procesos y **`a!queryRecordType`** muestra datos. No al revés.

## Documentación oficial

- [Site Object](https://docs.appian.com/suite/help/26.9/sites_object.html)
- [Portal Object](https://docs.appian.com/suite/help/26.9/portal-object.html)
- [Create a Portal](https://docs.appian.com/suite/help/25.2/portals-create.html)
- [Designing Sites and Portals](https://docs.appian.com/suite/help/25.4/sail/ux-site-branding.html)
