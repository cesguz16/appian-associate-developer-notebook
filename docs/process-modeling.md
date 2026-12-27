# Introduction to Process Modeling

Resumen de estudio en español a partir de notas manuscritas, con los términos de Appian en inglés. Las lecturas dudosas se marcan como tales en vez de reconstruirse.

## Fundamentos

- Appian usa **BPMN** para modelar procesos.
- El **process model** es un *design object*: se añaden nodos, se configuran los nodos y se configura el proceso completo.
- Una **process instance** es una única ejecución de ese modelo.
- El Process Modeler se organiza en **Palette**, **Toolbar** y **Canvas**.
- Vistas anotadas: **Analyst View** y **Design View**.

## Nodos comunes

### Events

- Start Event, End Event, Receive Event, Send Message y Timer.
- Entre los eventos aparece también «Rule», pero su lectura o ubicación es dudosa.

### Gateways

- **AND**, **OR**, **XOR** y **Complex**.

### Activities

- **User Input Task:** trabajo que requiere intervención de una persona.
- **Script Task:** actividad de lógica o actualización de datos.
- **Subprocess:** ejecución de otro proceso como parte del flujo.

### Automation Smart Services

Categorías anotadas: Data Service, Integration and API, AI Skill, Robotic Task, Business Rule, Analytics, Communication, Document Generation, Document Management, Identity Management (lectura dudosa), Process Management, Test Management, Social, Document Services, Excel Tools, PDF Tools y Task Services.

## Configuración

- **Process Model Configuration:** General, Variables, Process Start Form y Data Management.
- **Process Node Configuration:** General, Data (Inputs y Outputs), Form, Assignment y Setup.

## Datos y variables

- Una **process variable** es un marcador para datos accesibles durante todo el ciclo de vida del proceso.
- Un **process parameter** es una process variable que puede recibir datos cuando el proceso arranca.
- Un **node input** es un parámetro de la clase de actividad: el dato que el nodo necesita para trabajar.
- Los **node outputs** definen qué hacer después de que el nodo se ejecuta, por ejemplo actualizar el valor de una variable o parámetro del proceso (última palabra dudosa en las notas).
- Aparece el título **Process Details**, sin desarrollar.

## Modularizar el workflow

### Activity Chaining

Permite que una persona pase de un nodo al siguiente sin volver a su lista de tareas.

### Subprocess

- **Synchronous:** el proceso padre espera a que termine el hijo, los datos pueden ir y volver, y se permite *chaining*.
- **Asynchronous:** el padre no espera, los datos solo pasan del padre al hijo y no se permite *chaining*.

## Robustez y mantenimiento

### Seguridad

- Los process models **no heredan** la seguridad de su carpeta padre.
- La seguridad debe apoyarse en grupos.
- Para iniciar una instancia se necesita, como mínimo, permiso **Initiator**.

### Alerts y escalations

- Las alertas avisan cuando una instancia encuentra errores.
- Una *escalation* actúa cuando una tarea sigue incompleta tras un plazo.
- Acciones anotadas: reasignar la tarea, cambiar su prioridad y enviar una alerta o mensaje a otra persona o proceso.

### Gestión de datos del proceso

- **Archiving:** guarda historial y datos para auditoría, pero deja de estar disponible para reporting general.
- **Deletion:** elimina permanentemente todo rastro del proceso; solo conviene cuando nunca se necesitará su historial.
- **Do not automatically clean up:** opción a evitar según las notas.

## Alto volumen y troubleshooting

- Para procesos de alto volumen, Appian ofrece una solución dedicada de **autoscale** en cloud, capaz de ajustar recursos ante necesidades de throughput muy altas y fluctuantes.
- Diagnóstico anotado: revisar permisos del proceso, inspeccionar errores de nodo, validar node inputs, depurar la lógica de gateways y ver el historial del proceso.

## Trampas de examen

- Process model ≠ process instance: diseño frente a ejecución.
- Process parameter es una process variable especial de arranque, no cualquier variable del proceso.
- Node input alimenta al nodo; node output actualiza datos después de ejecutarlo.
- Subprocess síncrono espera y permite datos de vuelta y chaining; el asíncrono no espera, solo pasa datos padre→hijo y no permite chaining.
- La seguridad del process model no se hereda de la carpeta.
- Archiving conserva para auditoría; deletion borra todo rastro. No son equivalentes.
- «Do not automatically clean up» es la opción que las notas dicen evitar.

## Documentación oficial

- [Process Model Object](https://docs.appian.com/suite/help/26.6/Process_Modeler.html)
