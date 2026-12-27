# Interfaces 101: Build Your First Interface

Resumen de estudio en español a partir de notas manuscritas, con los términos de Appian en inglés. Las lecturas dudosas se marcan como tales en vez de reconstruirse.

## Qué es una interfaz

- La interfaz es el *design object* principal para definir la estructura visual y la interacción del usuario.
- Sirve para capturar, ver e interactuar con datos.
- Detrás está **SAIL** (*Self-Assembling Interface Layer*).
- Un mismo objeto puede usarse en varios contextos:
  - **Start or task form:** permite iniciar o completar trabajo aportando datos dentro de un proceso activo.
  - **Record view:** muestra el detalle resumido de un record concreto.
  - **Site page:** página de aterrizaje personalizada para usuarios autenticados de la aplicación.
  - **Portal page:** experiencia web pública.
- Las interfaces son modulares y reutilizables: una interfaz puede anidarse dentro de otra.

## Punto de partida y buenas prácticas

- **Appian Composer** ayuda en dos momentos: **Plan** y **Build**, partiendo de la necesidad de negocio y los requisitos.
- Un *interface object* puede crearse **from scratch**, **duplicate** o **template**.
- El diseño se apoya en los componentes del **SAIL Design System**.
- *Top-level layouts:* Form Layout, Wizard Layout, Header Content Layout y Pane Layout.
- *Layouts* internos: Section, Columns, Side by Side, Tab, Box, Card y Billboard.
- Categorías de componentes anotadas: Inputs, Selections, Display, Action, Grids and Lists, Chart, Pickers, Browsers y Custom Components.
- **Display:** Image, Rich Text, KPI, Tags, Gauges y Standard Icons.
- **Action:** Buttons y Record Action.
- **Grids & Lists:** Grid y Event History List.
- **Chart:** visualización de patrones y tendencias.
- Para construir reports aparecen dos vías: **Process HQ** y un **interface object**.

## Navegar y construir el Interface Object

- **AI Mode** (en la nota parece leerse «AI Module»): usar Composer para construir.
- **Design Mode:** arrastrar y soltar componentes.
- **Expression Mode:** funcionalidad más avanzada, integración de datos y lógica condicional.
- En Design Mode se trabaja con **Palette**, **Live View** y **Configuration Panel**.
- La barra superior reúne modos, herramientas de *preview* y menús de preview para **Branding**, **Device Width** y **Locale**. También aparece «Interface Control» (lectura dudosa).
- **Form Layout** es la base estándar para la entrada de datos.
- Pestañas de configuración: **Content**, **Styling**, **Data** y **Behavior**.
- Para organizar contenido se combinan Section, Card, Column y Side by Side Layouts.

## Variables y conexión con datos

- Las variables de interfaz sirven para almacenar y mover datos.
- **Rule inputs (`ri!`)** pasan datos dentro y fuera del objeto. Son los parámetros que permiten compartir datos entre objetos, por ejemplo enviar la información de un formulario a un process model.
- **Local variables (`local!`)** guardan datos temporales dentro del contexto de la interfaz.
- Un componente se conecta a datos con dos ideas distintas:
  - **Display Value:** qué valor se muestra.
  - **Save Input To:** dónde se guarda lo que introduce el usuario.
- `a!save(target, value)` guarda un valor en un destino. En `saveInput` pueden combinarse varios saves:

```text
saveInput: {
  a!save(...),
  a!save(...)
}
```

## Comportamiento, validación y botones

- **Required Fields:** campos obligatorios.
- **Conditional Visibility:** mostrar u ocultar con `showWhen`.
- **Validations:** lista de textos de error que protegen la integridad de los datos; si el dato no supera la validación, se muestra el error.
- El botón **Submit** completa la tarea y hace avanzar el proceso.
- El botón **Cancel** aparece anotado, pero su detalle no está desarrollado en las notas.
- En una **record view** se muestra información de un único record.
- En tareas y aprobaciones puede mostrarse información en solo lectura mediante la propiedad *read-only*.
- **Header Content Layout** encaja con un resumen de alto nivel.
- Los *read-only grids* ayudan a presentar listas sin edición.

## Refinar listas y reutilizar

- Una lista puede refinarse ordenando o disponiendo columnas (**Arrange Columns**), filtrando records (**Filter Records**), añadiendo filtros para el usuario (**User Filter**) y ofreciendo una **Record Action**.
- Reutilizar interfaces evita duplicar diseño y comportamiento entre contextos.

## Probar y diagnosticar

- El *preview* permite comprobar la interfaz antes de usarla en su contexto real.
- **Device Width Preview:** revisar distintos anchos de pantalla.
- **Branding Preview:** elegir el site o portal con el que se previsualiza.
- **Locale Preview:** alternar entre los locales soportados por Appian.
- **Performance Details** muestra el tiempo total de evaluación y la contribución individual de cada componente.
- Mientras se construye, el **Rule Input Pane** muestra los valores actuales de los rule inputs y el **Local Variable Pane** los de las variables locales.
- Formas de dar valores a los rule inputs: interactuar con los componentes, editarlos directamente, hacer un *ad hoc test* o usar un *test scenario*.
- Un **test scenario** es un conjunto de valores de rule inputs que se puede guardar y reutilizar.
- Buenas prácticas con escenarios: reutilizarlos y compartirlos para comprobar varios casos de uso, marcar uno como *default* y usar el botón *reset*.
- En troubleshooting aparecen tres niveles: **syntax errors**, **warnings** y **recommendations**.

## Trampas de examen

- `ri!` mueve datos entre objetos; `local!` guarda estado temporal dentro de la interfaz.
- **Display Value** no guarda nada: muestra. **Save Input To** decide dónde queda el dato introducido.
- `showWhen` controla visibilidad; `validations` controla si el dato es aceptable. No son intercambiables.
- Submit no es solo «guardar»: en una tarea, la completa y hace avanzar el proceso.
- Un botón actúa en la interfaz; una record action ejecuta la acción configurada sobre el record type.
- Preview por device width, branding y locale comprueba contextos distintos; no sustituye probar valores con test scenarios.
- Performance Details ayuda a localizar qué componente contribuye más al tiempo de evaluación.

## Documentación oficial

- [Interface Object](https://docs.appian.com/suite/help/26.6/interface_object.html)
- [Interface Components](https://docs.appian.com/suite/help/26.6/SAIL_Components.html)
- [Form Layout](https://docs.appian.com/suite/help/26.6/sail/ux-form-layout.html)
- [Interface Performance Best Practices](https://docs.appian.com/suite/help/25.1/interface-performance.html)
