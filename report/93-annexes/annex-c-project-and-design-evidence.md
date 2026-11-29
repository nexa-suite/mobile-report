# Anexo C: Evidencia de proyecto y diseño

Este anexo reúne las referencias a los principales artefactos elaborados durante el ciclo de vida de Nexa, incluyendo las actividades de investigación, especificación de requisitos, diseño de software, diseño de interfaces, gestión del proyecto, implementación, pruebas, despliegue y validación.

Los registros permiten identificar el propósito de cada artefacto, su ubicación dentro del informe y los recursos utilizados para su elaboración o consulta.

## Evidencia de investigación y especificación de requisitos

Las actividades de investigación permitieron identificar las características de los segmentos objetivo, comprender sus necesidades y establecer los requisitos de los productos digitales que forman parte de Nexa.

*Registro de artefactos de investigación y especificación de requisitos.*

| Evidencia | Propósito | Sección del informe | Referencia |
| --- | --- | --- | --- |
| Lean UX Process | Definir la problemática, los supuestos, las hipótesis y la propuesta de valor del producto. | 1.2.2 | Lean UX Canvas y registros de investigación. |
| Análisis competitivo | Identificar las características, fortalezas y oportunidades de diferenciación frente a soluciones existentes. | 2.1 | Competitive Analysis Landscape. |
| Needfinding Interviews | Recopilar información sobre las actividades, necesidades, dificultades y características de los segmentos objetivo. | 2.2 | Registro audiovisual de nueve entrevistas consolidadas en el Anexo A. |
| User Personas | Representar las características, necesidades, objetivos y comportamientos de los usuarios. | 2.3.1 | Fichas de los segmentos objetivo. |
| User Task Matrix | Identificar y comparar las actividades realizadas por los usuarios según su frecuencia e importancia. | 2.3.2 | Matriz de tareas de los segmentos objetivo. |
| User Journey Mapping | Representar los recorridos de los usuarios y sus experiencias durante las actividades comerciales y operativas. | 2.3.3 | User Journey Maps. |
| Empathy Mapping | Sintetizar las percepciones, necesidades, frustraciones y expectativas de los usuarios. | 2.3.4 | Empathy Maps. |
| Big Picture EventStorming | Representar los principales acontecimientos y procesos del dominio del negocio. | 2.3.5 | Diagramas de EventStorming. |
| Ubiquitous Language | Establecer una terminología compartida para la comprensión de los conceptos y reglas del dominio. | 2.3.6 | Glosario de términos del dominio de Nexa. |
| User Stories | Especificar las necesidades funcionales, técnicas y de investigación junto con sus criterios de aceptación. | 2.4.1 | Historias de usuario, Technical Stories y Spike Stories. |
| Impact Mapping | Relacionar los objetivos de negocio, actores, impactos esperados y entregables de la solución. | 2.4.2 | Impact Map de Nexa. |
| Product Backlog | Organizar, priorizar y estimar los elementos correspondientes al desarrollo de las aplicaciones móviles. | 2.4.3 | [Product Backlog — Jira Software](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2/backlog). |

## Evidencia de arquitectura y diseño de software

El diseño de software de Nexa aplica Domain-Driven Design y C4 Model para representar las responsabilidades del sistema, los límites del dominio, las relaciones entre componentes y las decisiones de arquitectura.

*Registro de artefactos de arquitectura y diseño de software.*

| Evidencia | Propósito | Sección del informe | Referencia |
| --- | --- | --- | --- |
| Candidate Context Discovery | Identificar posibles límites del dominio a partir de los procesos y acontecimientos del negocio. | 2.5.1.1 | Diagramas de descubrimiento de contextos. |
| Domain Message Flows Modeling | Representar la colaboración entre los contextos mediante los principales procesos del negocio. | 2.5.1.2 | Domain Stories y diagramas de interacción. |
| Bounded Context Canvases | Documentar el propósito, responsabilidades, reglas, capacidades y dependencias de los contextos delimitados. | 2.5.1.3 | Bounded Context Canvases. |
| Context Mapping | Representar las relaciones estructurales y dependencias entre los Bounded Contexts. | 2.5.2 | Context Map de Nexa. |
| C4 Context Diagram | Representar el sistema, sus usuarios y sus relaciones con sistemas externos. | 2.5.3.1 | Diagrama de contexto de software. |
| C4 Container Diagram | Representar los productos digitales, servicios y responsabilidades principales de la arquitectura. | 2.5.3.2 | Diagrama de contenedores de Nexa. |
| C4 Deployment Diagram | Representar la distribución de los componentes de software sobre los entornos de ejecución e infraestructura. | 2.5.3.3 y 4.1.4 | Diagramas de despliegue. |
| Tactical-Level Domain-Driven Design | Documentar las responsabilidades, elementos y relaciones correspondientes a las capas de cada Bounded Context. | 2.6 | Modelos tácticos del dominio. |
| C4 Component Diagrams | Representar la organización interna de los componentes de software y sus dependencias. | 2.6 | Diagramas de componentes. |
| UML Class Diagrams | Representar las clases, atributos, operaciones y relaciones del modelo de dominio. | 2.6 | Diagramas de clases por Bounded Context. |
| Database Design Diagrams | Representar la estructura de persistencia, relaciones y restricciones asociadas a los modelos de datos. | 2.6 | Diagramas de base de datos. |

## Evidencia de diseño de interfaces y experiencia de usuario

El diseño de interfaces comprende las decisiones relacionadas con la identidad visual, organización de información, navegación e interacción de Nexa Website, Nexa Operations Mobile y Nexa Buyer Mobile.

*Registro de artefactos de diseño de interfaces y experiencia de usuario.*

| Evidencia | Propósito | Sección del informe | Referencia |
| --- | --- | --- | --- |
| Style Guidelines | Establecer los lineamientos de identidad visual, tipografía, color, espaciado y comportamiento de los componentes. | 3.1.1 | [Nexa Design Lab](https://github.com/nexa-suite/design-lab). |
| Organization Systems | Definir los criterios de organización y agrupación de la información presentada a los usuarios. | 3.1.2.1 | Esquemas de organización de las interfaces. |
| Labeling Systems | Establecer etiquetas comprensibles y consistentes para las funcionalidades y contenidos. | 3.1.2.2 | Sistema de etiquetas de la experiencia de usuario. |
| SEO Tags and Meta Tags | Documentar los elementos descriptivos y de identificación de los productos digitales. | 3.1.2.3 | Metadatos de Nexa Website y elementos de identificación de las aplicaciones. |
| Searching Systems | Definir los mecanismos de búsqueda, filtrado y recuperación de información. | 3.1.2.4 | Diseño de los sistemas de búsqueda. |
| Navigation Systems | Representar los mecanismos de navegación entre las secciones de los productos digitales. | 3.1.2.5 | Diagramas y esquemas de navegación. |
| Landing Page Wireframes | Representar la estructura y distribución inicial de los contenidos del sitio web. | 3.1.3.1 | Wireframes de las experiencias desktop y mobile. |
| Landing Page Mock-ups | Representar la propuesta visual del sitio web público. | 3.1.3.2 | [Nexa Website](https://nexa-suite.github.io/website/) y registros audiovisuales del Anexo A. |
| Mobile Applications Wireframes | Representar la estructura de las pantallas de Operations Mobile y Buyer Mobile. | 3.1.4.1 | [Nexa Mobile — Figma](https://www.figma.com/design/6V8PMiotchS4rY9tX97JtF/Nexa-Mobile?node-id=33-2). |
| Mobile Applications Wireflow Diagrams | Representar las secuencias de interacción asociadas a los objetivos de los usuarios. | 3.1.4.2 | Wireflows de las aplicaciones móviles. |
| Mobile Applications Mock-ups | Presentar la propuesta visual de las aplicaciones móviles y sus principales estados de interfaz. | 3.1.4.3 | [Nexa Mobile — Figma](https://www.figma.com/design/6V8PMiotchS4rY9tX97JtF/Nexa-Mobile?node-id=33-2). |
| Mobile Applications User Flow Diagrams | Representar los recorridos de interacción, incluyendo rutas principales y alternativas. | 3.1.4.4 | [Nexa Mobile — User Flows](https://www.figma.com/design/6V8PMiotchS4rY9tX97JtF/Nexa-Mobile?node-id=33-2). |
| Mobile Applications Prototyping | Presentar los recorridos y mecanismos de interacción correspondientes a las propuestas de diseño. | 3.1.4.5 | [Nexa Mobile — Figma](https://www.figma.com/design/6V8PMiotchS4rY9tX97JtF/Nexa-Mobile?node-id=34-211) y registros audiovisuales del Anexo A. |

El archivo de diseño de Nexa Mobile permite consultar las propuestas visuales de las aplicaciones y los recorridos considerados durante su construcción. Las grabaciones de prototipos y las evidencias de ejecución permiten distinguir entre las propuestas de interacción y las interfaces disponibles en el software implementado.

## Evidencia de gestión del proyecto

La gestión del proyecto se realizó mediante Jira Software, utilizando el Product Backlog y los Sprint Backlogs para organizar los elementos de trabajo, asignar responsabilidades y registrar el seguimiento de las actividades.

*Registro de evidencias de planificación y seguimiento.*

| Evidencia | Propósito | Sección del informe | Referencia |
| --- | --- | --- | --- |
| Product Backlog | Consultar los elementos de trabajo, prioridades, estimaciones y organización de los Sprints. | 2.4.3 | [Jira Software — Proyecto NX](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2/backlog). |
| Sprint Planning | Documentar los objetivos, compromisos y planificación de los cuatro Sprints del proyecto. | 4.2.1.1, 4.2.2.1, 4.2.3.1 y 4.2.4.1 | Registros de planificación del equipo. |
| Aspect Leaders and Collaborators | Identificar los responsables y colaboradores de los principales aspectos del desarrollo. | 4.2.1.2, 4.2.2.2, 4.2.3.2 y 4.2.4.2 | Leadership-and-Collaboration Matrix (LACX). |
| Sprint Backlog 1 | Registrar la organización inicial de las historias y actividades correspondientes al Sprint 1. | 4.2.1.3 | [Jira Software — Proyecto NX](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2/backlog). |
| Sprint Backlog 2 | Consultar los elementos, asignaciones y modificaciones de alcance del Sprint 2. | 4.2.2.3 | [Tablero Sprint 2](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2?filter=Sprint%20%3D%2034). |
| Sprint Backlog 3 | Consultar las historias y subtareas relacionadas con la ampliación de las funcionalidades móviles. | 4.2.3.3 | [Jira Software — Proyecto NX](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2/backlog). |
| Sprint Backlog 4 | Consultar la planificación de las actividades relacionadas con almacén, despacho, entregas, seguimiento comercial y validación técnica. | 4.2.4.3 | [Jira Software — Proyecto NX](https://nexa-suite.atlassian.net/jira/software/projects/NX/boards/2/backlog). |
| Project Report Collaboration Insights | Identificar los aportes de los integrantes durante la elaboración y actualización del informe. | Project Report Collaboration Insights | [Nexa Mobile Report](https://github.com/nexa-suite/mobile-report). |

*Registros representativos del seguimiento de historias y actividades en Jira.*

| Identificador | Propósito de la evidencia | Referencia |
| --- | --- | --- |
| NX-296 | Registro de la variación de alcance correspondiente al Sprint 2. | [Consultar NX-296](https://nexa-suite.atlassian.net/browse/NX-296). |
| NX-40 | Registro de una historia y sus subtareas durante Sprint 3. | [Consultar NX-40](https://nexa-suite.atlassian.net/browse/NX-40). |
| NX-48 | Registro de una historia y sus subtareas durante Sprint 3. | [Consultar NX-48](https://nexa-suite.atlassian.net/browse/NX-48). |
| NX-62 | Registro de una historia y sus subtareas durante Sprint 4. | [Consultar NX-62](https://nexa-suite.atlassian.net/browse/NX-62). |
| NX-108 | Registro de una Technical Story y sus subtareas durante Sprint 4. | [Consultar NX-108](https://nexa-suite.atlassian.net/browse/NX-108). |

Los registros de Jira permiten consultar la composición de los Sprints, las responsabilidades asignadas, las estimaciones y el historial de las actividades. Las capturas incluidas en el informe representan el estado observado del tablero durante las respectivas actividades de seguimiento.

## Evidencia de implementación, pruebas y colaboración

Las evidencias de implementación comprenden los registros de control de versiones, las publicaciones de software, las comprobaciones automatizadas y las capturas de ejecución de los productos digitales.

*Registro de evidencias de implementación y comprobación técnica.*

| Evidencia | Propósito | Sección del informe | Referencia |
| --- | --- | --- | --- |
| Software Configuration Management | Documentar las herramientas, convenciones, organización de repositorios y configuración de despliegue. | 4.1 | [Organización nexa-suite](https://github.com/nexa-suite). |
| Development Evidence | Identificar los cambios de implementación mediante commits, ramas y Pull Requests. | 4.2.3.4 y 4.2.4.4 | [Nexa Mobile](https://github.com/nexa-suite/mobile) y [Nexa API](https://github.com/nexa-suite/api). |
| Testing Suite Evidence | Documentar las pruebas automatizadas y comprobaciones relacionadas con las funcionalidades desarrolladas. | 4.2.3.5 y 4.2.4.5 | [Mobile — GitHub Actions](https://github.com/nexa-suite/mobile/actions) y [API — GitHub Actions](https://github.com/nexa-suite/api/actions). |
| Execution Evidence — Operations Mobile | Presentar las interfaces y comprobaciones relacionadas con inventario, preparación de pedidos, despacho, cargas y entregas asignadas. | 4.2.3.6 y 4.2.4.6 | [Nexa Mobile — Releases](https://github.com/nexa-suite/mobile/releases). |
| Execution Evidence — Buyer Mobile | Presentar las interfaces y comprobaciones relacionadas con catálogo, solicitudes de compra, pedidos, información crediticia y seguimiento de entregas. | 4.2.3.6 y 4.2.4.6 | [Nexa Mobile — Releases](https://github.com/nexa-suite/mobile/releases). |
| Services Documentation Evidence | Identificar los contratos REST, parámetros, respuestas y comprobaciones de las operaciones documentadas. | 4.2.3.7 y 4.2.4.7 | [Swagger UI](https://nexa-api-69bj.onrender.com/swagger-ui/index.html). |
| Software Deployment Evidence | Documentar la publicación de las aplicaciones móviles, los servicios REST y el sitio web público. | 4.2.3.8 y 4.2.4.8 | GitHub Releases, Firebase App Distribution, Render, Neon y GitHub Pages. |
| Team Collaboration Insights | Registrar las actividades de integración, revisión de código y colaboración de los integrantes durante el desarrollo. | 4.2.3.9 y 4.2.4.9 | [Mobile — Pull Requests](https://github.com/nexa-suite/mobile/pulls) y [API — Pull Requests](https://github.com/nexa-suite/api/pulls). |

## Evidencia de despliegue e integración de servicios

La infraestructura de Nexa comprende servicios de alojamiento, persistencia, documentación de servicios REST, distribución de aplicaciones móviles, notificaciones y publicación del sitio web público.

*Servicios y plataformas utilizados durante el desarrollo y despliegue.*

| Servicio | Propósito | Referencia |
| --- | --- | --- |
| Render | Alojamiento y ejecución de Nexa API. | [Nexa API](https://nexa-api-69bj.onrender.com). |
| Neon | Administración de los recursos PostgreSQL utilizados para la persistencia de información del sistema. | [Neon](https://neon.com/). |
| Brevo | Integración de servicios de correo electrónico. | [Brevo](https://www.brevo.com/). |
| Swagger UI | Presentación interactiva de la documentación de los servicios REST. | [Nexa API — Swagger UI](https://nexa-api-69bj.onrender.com/swagger-ui/index.html). |
| OpenAPI | Especificación de los contratos de servicio utilizados por los productos digitales. | [Nexa API — OpenAPI](https://nexa-api-69bj.onrender.com/v3/api-docs/complete). |
| Firebase App Distribution | Distribución de compilaciones Android destinadas a actividades de instalación y validación. | [Firebase App Distribution](https://firebase.google.com/products/app-distribution). |
| Firebase Cloud Messaging | Integración de los mecanismos de notificación de las aplicaciones móviles. | [Firebase Cloud Messaging](https://firebase.google.com/products/cloud-messaging). |
| GitHub Releases | Publicación de versiones del código fuente y paquetes Android distribuibles. | [Nexa Mobile — Releases](https://github.com/nexa-suite/mobile/releases). |
| GitHub Pages | Publicación del sitio web estático de Nexa. | [Nexa Website](https://nexa-suite.github.io/website/). |

*Registro de evidencias de despliegue e integración correspondientes a Sprint 4.*

| Evidencia | Registro | Referencia |
| --- | --- | --- |
| Disponibilidad de Nexa API | Comprobación del endpoint de disponibilidad del servicio público. | [API Readiness](https://nexa-api-69bj.onrender.com/actuator/health/readiness). |
| Documentación de servicios REST | Consulta de la definición OpenAPI de Nexa API v3.0.3 realizada el 25 de noviembre de 2026. | [OpenAPI](https://nexa-api-69bj.onrender.com/v3/api-docs/complete). |
| Consulta de información crediticia | Respuesta HTTP 200 de la consulta autorizada de exposición crediticia del comprador. | Evidencia de Swagger UI en la sección 4.2.4.7. |
| Documentación de cargas de despacho | Consulta del contrato de creación y organización de cargas de entrega. | Evidencia de Swagger UI en la sección 4.2.4.7. |
| Persistencia de solicitudes de compra | Consulta del registro persistido de un borrador de compra en PostgreSQL. | Evidencia de Neon en la sección 4.2.4.8. |
| Distribución de Buyer Mobile | Registro de Buyer Mobile 2.0.1, build 6, en Firebase App Distribution al 25 de noviembre de 2026. | Evidencia de distribución en la sección 4.2.4.8. |
| Distribución de Operations Android | Registro de Operations Android 3.0.2, build 16, en Firebase App Distribution al 25 de noviembre de 2026. | Evidencia de distribución en la sección 4.2.4.8. |
| Integración de notificaciones | Respuesta HTTP 200 obtenida mediante una comprobación de Firebase Cloud Messaging en modo de validación. | Evidencia documentada en la sección 4.2.4.8. |
| Publicación de Nexa Website | Disponibilidad del sitio web público mediante GitHub Pages. | [Nexa Website](https://nexa-suite.github.io/website/). |

*Nota.* Los registros de despliegue corresponden a los entornos y versiones observados durante las comprobaciones. Las publicaciones posteriores del código fuente no sustituyen la evidencia de distribución o despliegue de las versiones utilizadas en dichas actividades.

## Evidencia de validación de la experiencia de usuario

Las actividades de validación permitieron recoger apreciaciones de los usuarios sobre la facilidad de uso, presentación de información, navegación y utilidad de las funcionalidades de Nexa Operations Mobile y Nexa Buyer Mobile.

*Registro de actividades y artefactos de validación.*

| Evidencia | Propósito | Sección del informe | Registro |
| --- | --- | --- | --- |
| Diseño de entrevistas de validación | Establecer las preguntas y actividades orientadas a evaluar la experiencia de uso de las aplicaciones móviles. | 4.3.1 | Diseño de sesiones de validación. |
| Validación de Operations Mobile | Recopilar apreciaciones sobre inventario, identificación de productos, recepción, preparación de pedidos y transferencias de existencias. | 4.3.2 | Tres entrevistas correspondientes al segmento Warehouse & Dispatch Operations. |
| Validación de Buyer Mobile | Recopilar apreciaciones sobre catálogo, solicitudes de compra, pedidos, información comercial y seguimiento de entregas. | 4.3.2 | Tres entrevistas correspondientes al segmento B2B Buyers. |
| Evaluación heurística | Identificar problemas de usabilidad, navegación, presentación de información y recuperación de errores. | 4.3.3 | Cinco problemas heurísticos documentados mediante seis evidencias visuales. |
| Video App Validation | Consolidar las entrevistas y apreciaciones de los participantes sobre ambas aplicaciones móviles. | Video App Validation | Registro audiovisual del 29 de noviembre de 2026, con una duración de 01:04:46. |
| Video About the Product | Presentar la propuesta de valor y las principales funcionalidades de los productos digitales. | Video About the Product | Registro audiovisual del 29 de noviembre de 2026, con una duración de 01:05. |
| Video About the Team | Presentar las contribuciones, aprendizajes y retrospectiva grupal de los integrantes del equipo. | Video About the Team | Registro audiovisual del 29 de noviembre de 2026, con una duración de 09:27. |

*Referencias audiovisuales publicadas en Nexa Website.*

| Recurso | Referencia |
| --- | --- |
| About the Product | [Video en YouTube](https://www.youtube.com/watch?v=qTQ4l5uV2Kk) |
| About the Team | [Video en YouTube](https://www.youtube.com/watch?v=UZU3CmXbXUY) |

