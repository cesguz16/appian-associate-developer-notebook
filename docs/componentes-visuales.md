# Componentes visuales de Appian

Basado en notas de estudio (páginas 5–6 y 29–31), complementado con la documentación oficial de Appian.

Idea central: primero eliges el **top-level layout** según el contexto, después organizas el contenido con **layouts internos** y por último añades componentes de visualización, acción, datos o gráficos. No empieces por el componente bonito: empieza por la tarea del usuario.

## 1. Top-level layouts

Solo pueden ir como componente más externo de la interfaz; no se anidan dentro de otro componente.

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Form Layout** | Formularios de inicio y de tarea: cabecera, contenido y botones. | Úsalo cuando el usuario debe capturar o confirmar datos. Una acción principal clara; secundarios diferenciados. |
| **Wizard Layout** | Formularios complejos divididos en pasos secuenciales con indicador de progreso. | Úsalo si el orden importa. Si las secciones son independientes y pueden completarse en cualquier orden, valora tabs dentro de un form. |
| **Header Content Layout** | Páginas de aterrizaje, record views y reports con cabecera card/billboard pegada al borde. | Ideal para consultar, no para capturar muchos datos. Cuida que la cabecera no robe espacio al contenido en móvil. |
| **Pane Layout** | Dos o tres paneles verticales con scroll independiente. | Úsalo cuando comparas o trabajas con columnas largas, p. ej. lista a la izquierda y detalle a la derecha. Evítalo si un columns layout basta. |

Regla de examen: form = capturar en start/task form; wizard = pasos secuenciales; header content = landing/report; pane = paneles con scroll independiente.

## 2. Layouts internos

Organizan y agrupan componentes, controlan espaciado y jerarquía visual.

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Section Layout** | Agrupar contenido bajo un título de sección. | Una sección = un tema. Si todo está en una sola sección gigante, falta estructura. |
| **Columns Layout** | Colocar columnas lado a lado; en pantallas estrechas se apilan. | Úsalo para comparar o aprovechar ancho, no para meter más campos sin criterio. Revisa el orden al apilarse en móvil. |
| **Side by Side Layout** | Poner componentes pequeños en la misma línea, p. ej. icono + texto o campo + botón. | Para elementos cortos y relacionados. Si el contenido crece, pasa a columns o section. |
| **Tab Layout** | Organizar contenido en pestañas seleccionables. | Para secciones independientes del mismo objeto. No escondas en tabs información necesaria para completar la tarea principal. |
| **Box Layout** | Contener contenido dentro de una caja delimitada. | Úsalo para destacar un bloque concreto, no para encajonar toda la página. |
| **Card Layout** | Presentar un bloque como tarjeta, con estilo o enlace. | Bueno para resúmenes y accesos. Si la tarjeta es clicable, que se note y que toda la acción sea predecible. |
| **Billboard Layout** | Fondo de color, imagen o vídeo con contenido superpuesto. | Para cabeceras y mensajes destacados. Contraste suficiente y poco texto; no pongas datos críticos solo sobre una imagen. |

## 3. Componentes Display

Presentan información de solo lectura.

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Image** | Mostrar imagen o documento gráfico. | Que aporte información o identidad; texto alternativo/accesibilidad y tamaño contenido. |
| **Rich Text** | Texto con formato: negrita, cursiva, enlaces, listas e iconos. | Jerarquía clara y frases cortas. No abuses de colores ni de listas largas; demasiados componentes penalizan rendimiento. |
| **KPI** | Mostrar un indicador clave, configurable desde un record type. | Un KPI = una métrica con significado de negocio y contexto, p. ej. solicitudes pendientes hoy. |
| **Tags** | Etiquetas cortas con fondo de color para resaltar atributos, p. ej. estado o prioridad. | Color con significado consistente en toda la app; no uses tags para texto largo. |
| **Gauges** | Porcentaje de avance en formato circular con texto opcional. | Para progreso hacia un objetivo. Acompáñalo del valor numérico para que no dependa solo de lo visual. |
| **Standard Icons** | Iconos estándar para reforzar acciones o estados. | Icono + etiqueta cuando la acción no sea obvia; no dependas solo del icono para comunicar. |

## 4. Componentes Action

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Buttons** | Ejecutar acciones: enviar, cancelar, guardar, navegar o cambiar estado local. | Verbo claro en la etiqueta, una acción primaria por vista y confirmación en acciones destructivas. |
| **Record Action** | Lanzar una acción definida sobre un record, p. ej. editar, aprobar o crear relacionado. | Úsalo para actualizar datos desde la interfaz respetando seguridad del record. Si hay muchas acciones en una interfaz compleja, agrúpalas en menú. |

Diferencia clave: un button actúa en la interfaz o en el formulario; una record action ejecuta la acción configurada en el record type, normalmente respaldada por un proceso.

## 5. Grids & Lists

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Grid** | Mostrar colecciones estructuradas en filas y columnas; la read-only grid admite búsqueda, filtros, selección, ordenación y paginación. | Solo columnas que ayuden a decidir; filtros y orden por defecto pensados para la tarea. No cargues miles de filas sin paginar/filtrar. |
| **Event History List** | Mostrar historial de eventos de un record en orden temporal. | Útil para auditoría y seguimiento. Deja claro qué pasó, quién y cuándo; configura los eventos desde el principio. |

## 6. Chart

| Componente | Para qué se usa | Buena práctica |
|---|---|---|
| **Chart** | Visualizar tendencias, comparaciones o distribución de datos. | Elige el gráfico según la pregunta: tendencia en el tiempo, comparación entre categorías o parte de un todo. Título, unidades y fuente de datos claros; si el usuario necesita el detalle, enlaza a una grid. |

## 7. Herramientas del editor

No son componentes de la interfaz final, pero forman parte de cómo la construyes:

- **Palette:** componentes, patrones y design library para arrastrar a la vista.
- **Live View:** vista central donde ves y colocas la interfaz.
- **Configuration Panel:** configuración del componente seleccionado, rule inputs y variables locales.
- **Preview:** comprobar cómo se verá antes de publicar/usar.
- **Modos AI, Design y Expression:** generar con IA, arrastrar y configurar visualmente, o escribir la expresión SAIL directamente.

## Buenas prácticas generales

1. **Contexto primero:** start/task form, record view, site page o portal page condicionan layout y datos.
2. **Datos con intención:** rule inputs para lo que entra/sale de la interfaz; variables locales para estado temporal de pantalla.
3. **Reutiliza:** anida interfaces y usa patrones/design library en vez de copiar pantallas.
4. **Consistencia SAIL Design System:** mismos colores, estados, etiquetas y patrones en toda la app.
5. **Responsive y accesible:** revisa móvil, orden de apilado, contraste, etiquetas e iconos con texto.
6. **Rendimiento:** limita componentes e interacciones en pantallas con muchos datos; cálculos caros en variables locales, no repetidos en parámetros de componentes.
7. **Reports en su sitio:** Process HQ para que negocio explore datos del data fabric; interface object cuando el report forma parte de una experiencia guiada de la aplicación.

## Frase para recordar

**Top-level layout = contexto; layout interno = estructura; display = leer; action = hacer; grid/list = colección; chart = patrón en los datos.**

## Fuentes oficiales

- Interface Components: https://docs.appian.com/suite/help/26.6/SAIL_Components.html
- Form Layout: https://docs.appian.com/suite/help/26.6/sail/ux-form-layout.html
- Interface Performance Best Practices: https://docs.appian.com/suite/help/25.1/interface-performance.html
