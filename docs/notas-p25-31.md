# Transcripción de notas manuscritas de Appian — páginas 25 a 31

> 
## Página 25 — Report on data in Process HQ; documentos y Smart Search

### Título/tema

**Report on data in process HQ**

### Transcripción

> **Record type**
>
> Workspace page **[ilegible/dudoso: la primera palabra se lee aproximadamente “Woinspace”]**  
> Show this record type as a data set in the data catalog
>
> **Data Catalog**
>
> After making a record type available as a data set, go to Process HQ Data catalog **[ilegible/dudoso: hay una palabra tachada o reescrita junto a “catalog”]** to create reports
>
> **Manage Documents with Record types**
>
> Manage, display and secure documents stored in Appian or in external systems
>
> Can connect external document system via http or plug-ins
>
> **Find Semantically Similar Data with Smart Search**  
> **[en el manuscrito: “Smat Search”]**
>
> AI powered semantic search page  
> Search record based on concept.

### Diagramas

No hay diagrama en esta página.

### Notas de lectura

- “Workspace page” es una lectura probable, pero la grafía manuscrita no es completamente clara.
- En la frase sobre Process HQ parece haber una corrección o tachadura sobre “Data catalog”; no se puede asegurar si formaba parte de otra expresión.

---

## Página 26 — Portada: Build an Application Step by Step #2

### Título/tema

**Build an Application**  
**Step by step #2**

### Transcripción

> Build an Application  
> Step by step #2

### Diagramas

No hay diagrama. Es una página de título/separador, escrita en rojo.

---

## Página 27 — Events, relaciones entre record types y elementos de lista

### Título/tema

**Events** y **Relationships** entre entidades/record types del ejercicio.

### Transcripción

> Events  
> Events
>
> Event History  
> Event type lookup  
> Reply thread  
> Subscriber **[en el manuscrito: “Suscriber”]**
>
> **[Diagrama descrito abajo]**
>
> Rela **[palabra incompleta/tachada]**  
> Relation Ships **[sic]**
>
> Record type lookups
>
> One to many  
> Many to one  
> One to one
>
> Filters  
> Lists  
> Custom da field **[ilegible/dudoso: podría leerse “custom data field”, pero “data” no está completo/claro]**  
> Events

### Diagrama descrito

En el centro de la página hay un esquema de relaciones entre estas entidades:

- **Event type**
- **Event History**
- **Reply thread**
- **Equipment**
- **Equipment Subscriber** **[en el manuscrito: “Equipment Suscriber”]**
- **User**

Las conexiones dibujadas son, de forma aproximada:

- **Event History** está conectado hacia arriba con **Event type**.
- **Event History** está conectado en diagonal con **Reply thread**.
- **Event History** está conectado hacia abajo con **Equipment**.
- **Equipment** está conectado con **Equipment Subscriber**.
- **Equipment Subscriber** está conectado mediante una línea larga, primero horizontal y después vertical, con **User**.

Varias conexiones terminan en marcas parecidas a una “pata de cuervo” o bifurcación, propias de diagramas de cardinalidad. Sin embargo, la orientación y el significado exacto de cada marca no se leen con suficiente seguridad en la imagen; por tanto, la cardinalidad concreta de cada relación queda **[ilegible/dudoso]** y no se asigna aquí.

### Notas de lectura

- “Subscriber” aparece escrito como “Suscriber” en dos lugares.
- “Relationships” aparece separado como “Relation Ships”, precedido por “Rela”, probablemente un inicio de palabra corregido.
- “Custom da field” es dudoso; no debe darse por segura la expansión a “custom data field” sin confirmación.

---

## Página 28 — Portada: Interfaces 101

### Título/tema

**Interfaces 101**  
**Build Your First Interface**

### Transcripción

> Interfaces 101  
> Build Your First  
> Interface

### Diagramas

No hay diagrama. Es una página de título/separador, escrita en rojo.

---

## Página 29 — The Power of Interfaces; SAIL y contextos de uso

### Título/tema

**Welcome to Interfaces 101** y **The Power of Interfaces**.

### Transcripción

> Welcome to Interfaces 101
>
> **The role of the developer**
>
> Appian Composer and AI Copilot
>
> **The Power of Interfaces**
>
> What is an interface
>
> Primary design object — visual structure and user interaction  
> Capture, view and interact with data
>
> **Behind the scene: SAIL**
>
> Self-Assembling Interface Layer
>
> **One object, many context** **[sic; probablemente “contexts”, pero se lee “context”]**
>
> - **Start or task form** **[ilegible/dudoso: la primera parte podría leerse “Start a task form”]**
>   - Allow users to start or complete work providing input within an active process
> - **Record View**
>   - Display detailed summary data of a record specific **[orden literal del manuscrito]**
> - **Site Page**
>   - Acts as a tailored landing page for authenticated application users
> - **Portal Page**
>   - Serves as a public-facing web application
>
> **The power of reusability**
>
> Modular — you can nest one interface into another

### Diagramas

No hay un diagrama gráfico; la información está organizada como lista jerárquica de contextos de uso.

### Notas de lectura

- El encabezado superior está escrito con trazo tenue: “Welcome to Interfaces 101”.
- “Start or task form” / “Start a task form” es dudoso por la grafía de la palabra intermedia.
- “Display detailed summary data of a record specific” se transcribe en el orden visible, aunque gramaticalmente parezca incompleto o invertido.

---

## Página 30 — Starting points, buenas prácticas y layouts

### Título/tema

**Starting Point and Best Practices**; opciones para crear una interfaz y catálogo de layouts.

### Transcripción

> **Starting Point and Best Practices**  
> **[título con trazo tenue]**
>
> **Appian Composer**
>
> - Plan
> - Build
>
> Based on your business need and requirements
>
> **Interface Object option** **[posiblemente “options”; la terminación no es clara]**
>
> - From Scratch
> - Duplicate
> - Template
>
> **Design best practices**
>
> **SAIL Design System**  
> **Components**
>
> **Top-Level Layouts**
>
> - Form Layout
> - Wizard Layout
> - Header Content Layout
> - Pane Layout
>
> **Layouts**
>
> - Section Layout
> - Columns Layout
> - Side by Side Layout
> - Tab Layout
> - Box Layout
> - Card Layout
> - Billboard Layout

### Diagramas

No hay diagrama gráfico; es una lista jerárquica de opciones y tipos de layout.

### Notas de lectura

- “Top-Level Layouts” y “Form Layout” se solapan parcialmente en el manuscrito, pero ambas expresiones son legibles.
- En “SAIL Design System / Components”, “Components” aparece escrito bajo “Design System” y parcialmente solapado con la línea anterior.

---

## Página 31 — Componentes de interfaz y dónde construir reports

### Título/tema

Categorías de componentes SAIL: **Display**, **Action**, **Grids & Lists** y **Chart**; además, **Where to Build Reports**.

### Transcripción

> **Display**
>
> - Image
> - Rich Text
> - KPI
> - Tags
> - Gauges
> - Standard Icons
>
> **Action**
>
> - Buttons
> - Record Action
>
> **Grids & Lists**
>
> - Grid
> - Event History List
>
> **Chart**
>
> - Chart
>
> **[línea horizontal de separación]**
>
> **Where to Build Reports**
>
> - Process HQ
> - Interface Object

### Diagramas

No hay un diagrama de entidades. Solo aparece una línea horizontal que separa el catálogo de componentes de la sección “Where to Build Reports”. Junto a la línea hay una pequeña marca o comilla cuyo significado es **[ilegible/dudoso]**.

### Notas de lectura

- “Chart” aparece dos veces: primero como categoría y después como elemento.
- “Event History List” parece un ejemplo o componente concreto dentro de “Grids & Lists”; la página no añade explicación.

---

# Temas y conceptos clave del bloque (páginas 25–31)

## Record types, datos e informes

- Exponer un **record type** como **data set** en el **Data Catalog**.
- Crear **reports** en **Process HQ** a partir de record types disponibles como data sets.
- Gestionar, mostrar y proteger documentos almacenados en Appian o en sistemas externos mediante record types.
- Conectar sistemas documentales externos vía **HTTP** o **plug-ins**.
- **Smart Search**: búsqueda semántica potenciada por IA para encontrar records por concepto o similitud semántica.

## Ejercicio Build an Application: Step-by-Step #2

- Entidades del modelo: **Events**, **Event History**, **Event Type**, **Reply Thread**, **Subscriber**, **Equipment**, **Equipment Subscriber** y **User**.
- **Record type lookups**.
- Relaciones **one-to-many**, **many-to-one** y **one-to-one**.
- **Filters**, **lists** y un posible **custom data field** **[dudoso]**.

## Interfaces 101

- Papel del developer y uso de **Appian Composer** y **AI Copilot**.
- La interfaz como **primary design object** para estructura visual e interacción del usuario.
- Capturar, ver e interactuar con datos.
- **SAIL = Self-Assembling Interface Layer**.
- Una misma interfaz puede usarse en varios contextos:
  - formulario de inicio o de tarea dentro de un proceso;
  - **Record View**;
  - **Site Page** para usuarios autenticados;
  - **Portal Page** pública.
- Reutilización y modularidad: anidar una interfaz dentro de otra.

## Creación y diseño de interfaces

- En Appian Composer: **Plan** y **Build**, según necesidades y requisitos de negocio.
- Crear un **Interface Object** desde cero (**From Scratch**), duplicando (**Duplicate**) o desde plantilla (**Template**).
- **SAIL Design System** y sus componentes.
- **Top-level layouts**: Form, Wizard, Header Content y Pane.
- **Layouts** internos: Section, Columns, Side by Side, Tab, Box, Card y Billboard.
- Componentes **Display**: Image, Rich Text, KPI, Tags, Gauges y Standard Icons.
- Componentes **Action**: Buttons y Record Action.
- Componentes **Grids & Lists**: Grid y Event History List.
- Componentes **Chart**.
- Lugares para construir reports: **Process HQ** e **Interface Object**.

## Dudas importantes para verificar

1. Página 25: lectura exacta de “Workspace page” y de la corrección junto a “Data catalog”.
2. Página 27: cardinalidad exacta de cada conexión del diagrama de entidades; las marcas son visibles, pero su orientación/significado no es inequívoco.
3. Página 27: si “Custom da field” significa realmente “custom data field”.
4. Página 29: si el contexto se titula “Start or task form” o “Start a task form”.
5. Página 31: significado de la pequeña marca junto a la línea de separación antes de “Where to Build Reports” **[ilegible/dudoso]**.
