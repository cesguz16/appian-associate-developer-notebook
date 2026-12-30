# Appian AI: Add AI to Your Process Models

Resumen de estudio en español a partir de notas manuscritas, con los términos de Appian en inglés y complementado con la documentación oficial enlazada al final.

## Introducción: qué aporta Appian AI

Appian AI se integra en las aplicaciones y en los process models con tres capacidades principales: **AI skills**, **AI agents** y **DocCenter**. Las ideas de partida son:

- **Easy to get started**: un AI agent, una AI skill o un modelo de DocCenter pueden encargarse de tareas como clasificar documentos, hacer triaje de emails o extraer información clave de archivos.
- **Built into your apps**: con objetivos y estructura definidos, la IA puede enrutar tareas y escalar problemas a personas cuando hace falta, de modo que el control sigue en manos humanas.
- **Knows your data**: la IA es tan buena como los datos con los que trabaja. Como Appian conecta los datos a través de **Data Fabric**, la IA puede obtener la información correcta en el momento correcto.
- **Safe by design**: Appian incluye gobernanza integrada para controlar cómo se usan los datos, quién los ve y adónde van.
- **Measurable**: se puede ver cómo rinde la IA, con *audit trails* de las decisiones y dashboards para seguir el rendimiento.
- **Built to scale**: está pensada para uso real, con procesamiento a escala.

## Tareas deterministas frente a dinámicas

- **Deterministic**: predecible. Reglas y flujo fijo; ante la misma entrada, el mismo resultado. Es el terreno clásico del process model y las expression rules.
- **Dynamic**: flexible, se adapta a los datos y al contexto en cada ejecución. Ahí es donde la IA aporta valor: cuando el camino no puede definirse por completo de antemano.

## Las tres capacidades

### AI skill

Una **AI skill** resuelve una **tarea cognitiva concreta en un solo paso**: se le da una entrada específica y se espera una salida directa, sin usar herramientas externas. Ejemplos: traducir un email y resumirlo, clasificar un documento o extraer datos de un texto.

En un process model se invoca con smart services específicos según el tipo de skill.

### AI agent

Un **AI agent** es automatización **multi-paso orientada a un objetivo**: requiere razonamiento. Se le da una meta y usa herramientas —process models, record types u otros agentes— para razonar sobre los resultados y decidir los siguientes pasos hasta alcanzarla.

Hay dos tipos de agente:

- **Process agent**: automatiza tareas rutinarias sin interrupciones como parte de un workflow. Corre autónomo dentro de un process model mediante el smart service **Execute AI Agent**.
- **Chat agent**: interactúa con las personas usuarias mediante conversación natural en una interfaz, como asistente virtual. No se ejecuta con Execute AI Agent.

### DocCenter

**DocCenter** se especializa en **extracción y clasificación de documentos** con modelos entrenables y alta precisión. Desde un proceso se invoca mediante el subprocess o modelo de extracción correspondiente, en lugar de un smart service único de skill.

## Nodos de proceso relacionados

| Capacidad de IA | Nodos de proceso relacionados |
|---|---|
| AI skill | Classify Email, Classify Document, Execute Generative AI Skill |
| AI agent | Execute AI Agent |
| DocCenter | Subprocess que llama al modelo de extracción de DocCenter |

## Ideas para no confundir

- **AI skill = un paso** con entrada y salida definidas; **AI agent = varios pasos** persiguiendo un objetivo con herramientas. Si el flujo se puede definir por completo, probablemente basta una skill dentro de un proceso determinista.
- **Process agent** vive en el process model (Execute AI Agent, sin interrupción humana); **chat agent** vive en la interfaz conversando con la persona usuaria. No son intercambiables.
- **DocCenter** no es una AI skill más: es la capacidad especializada en documentos (clasificación y extracción con modelos entrenables), y desde el proceso se llama vía subprocess.
- La IA no sustituye el diseño del proceso: enruta y escala a personas cuando hace falta, y la gobernanza controla qué datos usa, quién los ve y adónde van.

## Documentación oficial

- [About AI Agents](https://docs.appian.com/suite/help/26.6/about-ai-agents.html)
- [Create and Configure an AI Agent](https://docs.appian.com/suite/help/26.6/create-and-configure-ai-agent.html)
- [AI Skill Object](https://docs.appian.com/suite/help/26.6/ai-skill-object.html)
- [Execute Generative AI Skill Smart Service](https://docs.appian.com/suite/help/26.9/Execute_Generative_AI_Skill_Smart_Service.html)
- [Process Nodes and Smart Services](https://docs.appian.com/suite/help/26.12/Smart_Services.html)
