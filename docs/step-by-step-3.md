# Build an Application: Step-by-Step #3

Resumen de estudio en español a partir de notas manuscritas, con los términos de Appian en inglés y complementado con la documentación oficial enlazada al final.

## Generar record actions: Create, Update y Delete

Desde el record type se pueden generar las acciones básicas de mantenimiento de datos:

- **Create**: *record list action*, se lanza desde la lista de registros para crear uno nuevo.
- **Update** y **Delete**: *related actions*, se lanzan sobre un registro concreto para modificarlo o eliminarlo.

Al generarlas, Appian crea automáticamente la **interfaz de formulario** a partir de una plantilla y el **process model** asociado, con los smart services necesarios para escribir (**Write Records**) o borrar (**Delete Records**) los datos. Es decir, la acción no es solo un botón: detrás hay un proceso que recibe los datos, muestra el formulario y persiste el cambio.

## El process model generado

### Variables y Parameter

- Una **process variable** guarda datos durante la vida del proceso.
- Si la variable se marca como **Parameter**, su valor puede proporcionarse al arrancar el proceso.
- En una related action, ese valor se pasa desde el **Context** de la acción, normalmente con `rv!record` (el registro completo) o `rv!identifier` (solo su identificador).

### XOR de cancelación

El flujo generado incluye un **gateway XOR** que controla la cancelación: si la variable `pv!cancel` es `true`, el proceso termina sin tocar los datos; si es `false`, continúa hacia la escritura o el borrado. Así, cancelar el formulario no produce cambios.

### Write Records y record events

El smart service **Write Records** se configura en su pestaña **Setup** con los datos del record type que debe insertar o actualizar; al ejecutarse, escribe en la fuente y sincroniza los cambios para que el record type los refleje.

Si el record type tiene **record events** configurados, el mismo nodo puede escribir también el evento de auditoría. Los campos anotados son:

- **Event Type**: qué ha ocurrido (por ejemplo, creación o actualización).
- **User**: quién realizó la acción.
- **Automation Type**: si la acción fue manual o automática.
- **Timestamp**: cuándo ocurrió.
- **Comment**: comentario asociado al evento.

De este modo, el cambio de datos y su registro histórico quedan escritos en la misma operación.

## Crear una related action manualmente

Una related action nueva se configura con:

- **Name** (Display Name): el texto que verá la persona usuaria.
- **Description**: explicación breve de la acción.
- **Process Model**: el proceso que se lanzará.
- **Context**: los valores que se pasan a los parámetros del process model, por ejemplo `rv!record` o `rv!identifier`.

## View and Action Security

La seguridad de vistas y acciones responde a dos preguntas:

- **Who can see this action?** Quién puede verla, por ejemplo solo las personas que pertenecen a un grupo determinado (*only users found in group*).
- **When can they see this action?** Cuándo puede verla, según el estado o los datos del registro concreto.

Además de esta configuración, para que una related action sea visible y utilizable la persona debe poder ver el registro y tener permiso **Initiator** sobre el process model asociado. Si falta cualquiera de las tres condiciones —acceso al registro, Initiator o la regla de seguridad de la acción—, la acción no aparece.

## Ideas para no confundir

- **Create** vive en la lista; **Update** y **Delete** viven en el registro. Por eso las related actions no se ven en el record list: hay que abrir un registro y entrar en su vista **Related Actions** (o añadir accesos directos en otra vista, como Summary).
- **Parameter** es la variable que recibe el dato al arrancar; **Context** es donde la acción define qué valor se le pasa.
- Cancelar no es un error: el XOR con `pv!cancel` es el camino normal para salir sin escribir.
- Write Records escribe datos; el **record event** escribe historia. Pueden ir en el mismo nodo, pero son cosas distintas.

## Documentación oficial

- [Configure Record Actions](https://docs.appian.com/suite/help/26.9/record-actions.html)
- [Write Records Smart Service](https://docs.appian.com/suite/help/25.3/Write_Records_Smart_Service.html)
- [Configure Record Events](https://docs.appian.com/suite/help/26.6/record-events-configuration.html)
