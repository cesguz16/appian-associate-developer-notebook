# Transcripción de notas manuscritas de Appian — páginas 17-24


## Página 17 — Introduction to expressions

Página de título, sin más contenido:

> Introduction to expressions

**Diagrama:** ninguno.

## Página 18 — Computing fundamentals / Where expressions are used / The expression rule design object

### Transcripción

**Computing fundamentals**

**Traditional High Code**

- Java, traditional language of programming.

**Appian low code**

- Visual design for interface and process.

**Computing basics**

- Datatype
- Operators
  - Concatenate strings: `&`
- Variable
- Function

**Where Expressions are Used**

- Interfaces: determine if a field is view *[sic]* or hidden.
- Process models: choice *[sic]* a path.
- Record Type: fill specific value to *[sic]* attribute. **[ilegible/dudoso: la preposición y el artículo no se leen con total seguridad]**
- Expression rules: reuse logic from one *[dudoso]* other expression rule. **[la última palabra queda parcialmente cortada por el borde de la página]**

**The expression rule design object**

When you test a *[sic]* expression, Appian show *[sic]*:

- the result,
- time,
- type,
- value.

**Diagrama:** ninguno; es una lista jerárquica.

## Página 19 — Expression Rule Fundamentals / Rule Input / Working with record type

### Transcripción

**Expression Rule Fundamentals**

- Only produce an only *[sic]* result.
- Operators act on specific Data type.
- Casting: Appian changes the output datatype automatically.

**Rule Input**

- RI
- `ri!`

**Working with record type**

**Record Type as datatype**

- Each record type you create has its own datatype.

**Reference Record Fields**

- Record — `recordType!` domain prefix.
- `recordType! [ilegible/dudoso: ¿record name?][recordType! name.fields.fieldName]`

**Diagrama:** ninguno. La última línea es un ejemplo de sintaxis manuscrito; la primera parte no se lee con seguridad, por lo que no se reconstruye.

## Página 20 — Design Record Types: Model and Configure Your Data

Página de título, sin más contenido:

> Desing *[sic]* Record Types  
> Model and Configure Your Data

**Diagrama:** ninguno.

## Página 21 — Record types, object overview, enterprise data y acceso a datos

### Transcripción

Record type are *[sic]* foundational for Appian capabilities:

- [ilegible/dudoso: ¿as tool?] in AI Agent.
- Destination of data extraction on DocCenter.
- Integrate naturally with chatbots.
- AI copilot in process HQ.

**Record type object overview**

- Last sync status
- Summary
- Dependent Objects
- Object Security
- Workspace Configuration
- Dataset in process HQ

- Unify Enterprise Data.
- View and act on data: searchable list, views and actions.
- Accelerate App design.
- Track Business Activity: capture meaningful events to see who did what and when.
- Improve Value with AI.

**Model Enterprise Data**

**How Access data**

- Optimize Data Access — Synced
- Direct Data Access — Unsynced

**Diagrama:** no hay un dibujo propiamente dicho; al final, «Optimize Data Access» y «Direct Data Access» aparecen alineados con «Synced» y «Unsynced», respectivamente.

## Página 22 — Data Source / Data Access / Relationships and custom Record Field

### Transcripción

**Data Source**

- Database
- Process: each running instance is treated as an individual record for the record type.
- Web service
- Salesforce
- Snowflake

**Data Access**

- Optimize Data Access: Synced
- Direct Data Access: Unsynced

Accelerate development with sample Data from AI Copilot.

**Relationship and custom Record Field**

**Types of relationship**

- One to one
- One to many
- Many to one

**Data Model page**

- Structure
- Diagram
- Source
- Relationships

**Custom Record Field**

- For example, age is a custom field calculated based of *[sic]* birth date.

**Use in expression**

- `recordType!`
- `rv!` — inside a record view.
- `fv!` — specific row of data, such as in a grid.

**Diagrama:** ninguno; el contenido está organizado en listas.

## Página 23 — Configure Record list and views / Configure Record Actions

### Transcripción

Hay un título tachado en la primera línea: «Configure Record List and Views» **[lectura aproximada del texto tachado]**. Debajo se reescribe:

**Configure Record list and views**

How users find and view records.

**Record List**

- Browse, search and filter records.

**Record View**

- Display record detail.

**Configure list**

- List option on Record type
- Record link
- Filters
  - Choose which columns matter. **[«which» está añadido sobre una palabra tachada]**
  - Change how fields display.
  - Help users find what they need.
  - Narrow records down with filters.

**Record view**

**Configure Record Actions**

- **List Action:** can start a process directly from a record list.
- **Related Actions:** start process directly from a record and use the information from that record as the context.

**CRUD**

**Diagrama:** ninguno. Solo se aprecia el título inicial tachado y reescrito, y una corrección sobre «Choose which columns matter».

## Página 24 — Apply layered Security / Events Dataset, Smart Search and documents / Record Events

### Transcripción

**Apply layered Security**

- The record type.
- The records and their fields.
- Individual record views and actions.

### Diagrama de seguridad por capas

El diagrama presenta una jerarquía descendente con flechas:

1. **Record type Object Security**  
   Who can see all records in the record type?
2. **Field-Level Security**  
   Who can see which record fields?
3. **Record level Security**  
   Who can see which record?

Desde «Record level Security» salen dos ramas:

- **Record View Security** — Who can see which record view?
- **Record Action Security** — Who can see which action?

### Transcripción (continuación)

**Events Dataset, Smart Search and documents**

**Record Events**

What happens in your application and when.

- Analyzing certain activities using Process HQ.
- Display activities log:
  - time line *[sic]* of events that took place on a record.
- Pick record type.
- Event page.
- Add meaningful milestone or event. **[hay una palabra tachada antes de «meaningful»]**
- Generate event record type: create event history and states *[dudoso]*, event type as lookup, subscriber record type. **[la segunda parte de esta línea es dudosa]**
- Review specific fields.
- Configure Events Early: before Views and actions. **[la última palabra no se lee con total seguridad]**

**Diagrama:** el descrito arriba, de seguridad por capas para record types.

---

# Temas y conceptos clave del bloque (páginas 17-24)

## Bloque 1: Introduction to Expressions (páginas 17-19)

- **High code frente a low code:** Java como lenguaje tradicional; Appian como diseño visual de interfaces y procesos.
- **Computing basics:** datatype, operators, variable y function.
- **Operador de concatenación:** `&` para unir strings.
- **Dónde se usan las expressions:**
  - Interfaces: mostrar u ocultar campos.
  - Process models: elegir un camino.
  - Record types: rellenar el valor de un atributo.
  - Expression rules: reutilizar lógica de otra expression rule.
- **Expression rule design object:** al probar una expresión, Appian muestra resultado, tiempo, tipo y valor.
- **Fundamentos de las expression rules:** producen un único resultado; los operadores actúan sobre tipos de datos concretos; Appian hace casting automático del tipo de salida.
- **Rule inputs:** se referencian con el prefijo `ri!`.
- **Record type como datatype:** cada record type creado tiene su propio datatype.
- **Referencia a campos de record:** prefijo de dominio `recordType!` y sintaxis de acceso a campos mediante `.fields.`.

## Bloque 2: Design Record Types — Model and Configure Your Data (páginas 20-24)

- **Papel central de los record types:** base de capacidades de Appian, incluidos AI Agent, extracción de datos en DocCenter, chatbots y AI Copilot en Process HQ.
- **Record type object overview:** last sync status, summary, dependent objects, object security, workspace configuration y dataset en Process HQ.
- **Valor de los record types:**
  - Unificar datos empresariales (Unify Enterprise Data).
  - Ver y actuar sobre los datos: lista buscable, vistas y acciones.
  - Acelerar el diseño de la aplicación.
  - Registrar la actividad de negocio: quién hizo qué y cuándo.
  - Mejorar el valor con AI.
- **Modelado de datos empresariales y acceso:**
  - Optimize Data Access = Synced.
  - Direct Data Access = Unsynced.
- **Data sources:** database, process (cada instancia en ejecución es un record individual), web service, Salesforce y Snowflake.
- **Sample data con AI Copilot** para acelerar el desarrollo.
- **Relaciones entre record types:** one to one, one to many y many to one.
- **Data Model page:** structure, diagram, source y relationships.
- **Custom record fields:** campos calculados; ejemplo, la edad calculada desde la fecha de nacimiento.
- **Prefijos en expresiones:**
  - `recordType!` para referenciar record types y campos.
  - `rv!` dentro de una record view.
  - `fv!` para una fila concreta de datos, por ejemplo en un grid.
- **Record list frente a record view:** la lista permite explorar, buscar y filtrar; la vista muestra el detalle de un record.
- **Configuración de la lista:** opción de lista del record type, record link, filtros, elección de columnas y forma de mostrar los campos.
- **Record actions:**
  - List actions: inician un proceso desde la lista de records.
  - Related actions: inician un proceso desde un record usando su información como contexto.
  - CRUD como concepto asociado.
- **Seguridad por capas (layered security):**
  - Record type object security: quién ve todos los records del record type.
  - Field-level security: quién ve qué campos.
  - Record-level security: quién ve qué record.
  - Record view security y record action security: quién ve cada vista o acción.
- **Record events:**
  - Qué ocurre en la aplicación y cuándo; análisis con Process HQ.
  - Activity log / timeline de eventos de un record.
  - Configuración: elegir record type, event page, añadir hitos o eventos significativos, generar el event record type, revisar campos específicos.
  - Recomendación anotada: configurar los eventos pronto, antes que las vistas y acciones.

# Dudas de lectura importantes

1. **Página 18:** la frase sobre record types («Fill specific value to attribute») y el final de la frase sobre reutilizar lógica en expression rules quedan parcialmente cortados/dudosos.
2. **Página 19:** el ejemplo completo de sintaxis con `recordType!` no se lee con seguridad en su primera parte; no debe reconstruirse sin contrastarlo.
3. **Página 21:** la primera viñeta sobre AI Agent («[ilegible/dudoso: ¿as tool?] in AI Agent») no es segura.
4. **Página 24:** la línea sobre generar el event record type (event history, event type as lookup, subscriber record type) y la última palabra de «Configure Events Early: before Views and actions» son dudosas.
