# Conclusiones

## Conclusiones generales

El desarrollo de Nexa permitió abordar la problemática relacionada con la continuidad de la información durante los procesos comerciales y logísticos de empresas importadoras, distribuidoras y mayoristas, considerando las necesidades de las personas que participan en las actividades de almacén, despacho, entrega y abastecimiento empresarial.

La investigación de usuarios permitió identificar dificultades relacionadas con la coordinación de actividades, la consulta de información, la identificación de productos y lotes y la comunicación de incidencias durante las diferentes etapas de un pedido. A partir de estos resultados, se definieron los requisitos y recorridos de usuario que orientaron el diseño y desarrollo de Nexa.

Como resultado del proyecto, se desarrollaron dos aplicaciones móviles complementarias: Nexa Operations Mobile, orientada a las actividades operativas de las empresas distribuidoras, y Nexa Buyer Mobile, dirigida a los compradores empresariales. Ambas aplicaciones se integran con Nexa API, conservando responsabilidades diferenciadas según las actividades y autorizaciones de sus usuarios.

El desarrollo también comprendió la implementación de Nexa Website como medio de presentación de la propuesta de valor del producto, así como la utilización de servicios de infraestructura, mecanismos de integración continua y herramientas de distribución de aplicaciones móviles.

Las entrevistas de validación permitieron recoger apreciaciones favorables sobre la utilidad de las funcionalidades desarrolladas e identificar oportunidades de mejora relacionadas con la navegación, la presentación de información y la facilidad de uso. Estos resultados proporcionan una base para orientar la evolución del producto según las necesidades observadas.

## Contraste del Problem Statement

El Problem Statement de Nexa plantea que la información necesaria para continuar una actividad puede perder claridad cuando un pedido cambia de contexto o responsabilidad durante los procesos de preparación, despacho, entrega y recepción de mercadería.

Los resultados obtenidos durante la investigación y las entrevistas de validación respaldan la relevancia de esta problemática. Los participantes describieron actividades que requieren consultar existencias, identificar productos, verificar cantidades y condiciones de conservación, coordinar solicitudes de abastecimiento y conocer el estado de las entregas.

En las actividades de almacén, los participantes destacaron la importancia de contar con información sobre productos, lotes, cantidades disponibles y fechas de vencimiento. Asimismo, señalaron que las referencias poco descriptivas y la pérdida del contexto durante la navegación pueden dificultar la continuidad de sus actividades.

Desde la perspectiva de los compradores empresariales, se identificó la utilidad de disponer de información comercial, consultar las condiciones de las solicitudes de compra y conocer los acontecimientos relacionados con las entregas. Los participantes también expresaron la necesidad de mantener mecanismos de comunicación directa con sus proveedores ante situaciones extraordinarias.

Estos resultados refuerzan la pertinencia de la propuesta de Nexa como solución orientada a conservar información comprensible y accesible durante las actividades comerciales y logísticas. También evidencian que la continuidad de la información depende tanto de su disponibilidad como de la facilidad con la que los usuarios pueden interpretarla y utilizarla.

## Contraste de las Lean UX Assumptions

Las assumptions formuladas durante el proceso de Lean UX permitieron establecer las creencias iniciales relacionadas con el modelo de negocio, los usuarios, los beneficios esperados y las funcionalidades propuestas.

La investigación, el desarrollo de las aplicaciones y las entrevistas de validación proporcionaron información para contrastar estas creencias con las necesidades y apreciaciones de los participantes.

*Contraste de las Lean UX Assumptions con los resultados del proyecto.*

| Familia de assumptions | Resultados obtenidos | Conclusión |
| :--- | :--- | :--- |
| Business Assumptions (BA1–BA6) | Los participantes identificaron necesidades de coordinación, consulta de información y acceso a funcionalidades móviles durante sus actividades laborales. También destacaron la utilidad de consultar datos de lote, vencimiento y conservación cuando corresponda. | Se mantiene la pertinencia de la propuesta de valor y del uso de aplicaciones móviles como complemento de las actividades empresariales. Las assumptions relacionadas con adopción organizacional, monetización y repetibilidad del servicio requieren evidencia comercial adicional. |
| Business Outcome Assumptions (BOA1–BOA4) | Las aplicaciones proporcionan mecanismos de consulta, seguimiento y registro de información relacionados con la continuidad operativa y comercial. Los participantes expresaron una percepción favorable sobre su utilidad. | Los resultados respaldan cualitativamente la dirección de la solución. La reducción del esfuerzo operativo, las aclaraciones manuales y el retrabajo requieren mediciones comparativas. |
| User Assumptions (UA1–UA6) | La investigación permitió reconocer necesidades diferenciadas según las responsabilidades de los actores. Las entrevistas de validación ampliaron la comprensión de las actividades habituales del personal de almacén y de los compradores empresariales. | Se mantiene la necesidad de ofrecer experiencias diferenciadas según las responsabilidades, autorizaciones y condiciones de trabajo de los usuarios. |
| User Outcome and Benefit Assumptions (UOBA1–UOBA6) | Los participantes valoraron la consulta de existencias, la identificación de productos, la información comercial y el seguimiento de entregas. También identificaron dificultades relacionadas con la interpretación de referencias y la navegación. | Los beneficios esperados cuentan con señales cualitativas favorables. Su alcance puede fortalecerse mediante mejoras en la claridad de la información, la continuidad de las tareas y la comunicación de estados. |
| Feature Assumptions (FA1–FA3) | Se desarrollaron funcionalidades relacionadas con las actividades de almacén, despacho, ejecución de entregas y recepción de mercadería, complementadas con mecanismos de consulta y recuperación de información. | Se mantiene la dirección funcional de las aplicaciones y se identifican ajustes de experiencia de usuario necesarios para favorecer el cumplimiento de los beneficios esperados. |

## Contraste de las Lean UX Hypothesis Statements

Las tres hipótesis principales de Nexa relacionan las necesidades de los segmentos objetivo con los resultados de negocio y beneficios que se esperan obtener mediante las aplicaciones móviles.

*Contraste de las hipótesis con las evidencias obtenidas.*

| Hipótesis | Resultados obtenidos | Conclusión |
| :--- | :--- | :--- |
| H1 — Continuidad Warehouse & Dispatch | Los participantes valoraron la consulta de existencias, la identificación de lotes y la información disponible durante la preparación de pedidos. Se identificaron oportunidades de mejora en la presentación de referencias técnicas y la conservación del contexto durante la navegación. | Los resultados cualitativos respaldan la utilidad de disponer de información operativa desde un dispositivo móvil. Se recomienda ajustar la presentación de información y la navegación para fortalecer la continuidad de las actividades de almacén y despacho. |
| H2 — Delivery Attempt y evidencia atribuible | Se documentaron funcionalidades relacionadas con la consulta de entregas asignadas, inicio de tránsito, registro de resultados, incidencias y evidencias. Las comprobaciones de integración permitieron examinar recorridos específicos de entrega y recuperación de operaciones. | Se mantiene la hipótesis como dirección de aprendizaje del producto. La comprobación del beneficio esperado requiere evaluar la correcta asociación de entregas, intentos y evidencias, así como la reducción de aclaraciones posteriores. |
| H3 — Recepción y discrepancia B2B Buyer | Los compradores valoraron favorablemente la consulta de pedidos, información comercial e historial de entregas. También destacaron la importancia de verificar las condiciones de la mercadería recibida y contar con información comprensible para comunicarse con el proveedor. | Los resultados cualitativos respaldan la necesidad de proporcionar contexto comercial y logístico al comprador. Se recomienda fortalecer la diferenciación entre solicitudes, pedidos y entregas, así como la claridad de la información presentada durante la recepción. |

El contraste de las hipótesis permite mantener la orientación general de Nexa y establecer ajustes relacionados con las necesidades observadas. Los beneficios cuantitativos asociados con la reducción de esfuerzo, errores y aclaraciones deben comprobarse mediante experimentos comparativos.

## Contraste de los criterios de éxito

Los criterios de éxito establecidos mediante Lean UX e Impact Mapping permiten relacionar las funcionalidades propuestas con los cambios esperados en las actividades de los usuarios.

*Contraste de los criterios de éxito con los resultados obtenidos.*

| Business Goal | Criterios de éxito establecidos | Resultados de la validación |
| :--- | :--- | :--- |
| Goal 1 — Warehouse & Dispatch Operations | Reducir al menos un 30 % el esfuerzo de reconstrucción de contexto y alcanzar al menos un 80 % de escenarios correctos de identificación de producto, lote, cantidad y condición. | Los participantes valoraron la disponibilidad de información operativa e identificaron mejoras necesarias para facilitar la identificación de productos y lotes. Los indicadores cuantitativos no fueron medidos. |
| Goal 2 — Driver Delivery Execution | Alcanzar al menos un 85 % de Delivery Attempts con asociación correcta entre Delivery, Attempt, resultado y evidencia, y reducir al menos un 30 % la reconstrucción o aclaración posterior. | Las comprobaciones técnicas documentaron funcionalidades de entrega, registro de resultados y conservación de evidencias en escenarios específicos. Los indicadores cuantitativos no fueron medidos. |
| Goal 3 — B2B Buyers | Alcanzar al menos un 80 % de escenarios Buyer con contexto suficiente y reducir al menos un 30 % las aclaraciones manuales ante demoras, excepciones o diferencias. | Los participantes destacaron la utilidad de la información comercial y el seguimiento de entregas. También formularon recomendaciones para mejorar la comprensión de las condiciones de compra y la comunicación con el proveedor. Los indicadores cuantitativos no fueron medidos. |

Las entrevistas permitieron identificar señales cualitativas sobre la utilidad de las aplicaciones y las dificultades experimentadas durante su exploración. Estos resultados orientan la definición de experimentos que permitan medir los beneficios esperados en condiciones representativas de trabajo.

## Resultados de diseño, implementación e integración

La aplicación de prácticas de Domain-Driven Design y el modelo C4 permitió establecer una estructura para representar las responsabilidades del dominio, los límites entre componentes y las relaciones entre los productos digitales de Nexa.

El diseño de las aplicaciones mediante Style Guidelines, arquitectura de información, wireframes, mock-ups, wireflows, User Flows y prototipos permitió transformar las necesidades identificadas durante la investigación en propuestas de interacción adaptadas a las responsabilidades de los usuarios.

Nexa Operations Mobile fue desarrollada utilizando Kotlin y Jetpack Compose, mientras que Nexa Buyer Mobile fue desarrollada utilizando Flutter y Dart. La utilización de tecnologías diferentes permitió construir experiencias adaptadas a sus respectivos contextos de uso, manteniendo la integración de ambas aplicaciones con Nexa API mediante servicios REST.

Entre los principales resultados de implementación y verificación se encuentran los siguientes:

- Desarrollo de interfaces y funcionalidades relacionadas con inventario, recepción, preparación de pedidos, despacho y ejecución de entregas.
- Desarrollo de funcionalidades de catálogo, solicitudes de compra, consulta de pedidos, información crediticia, seguimiento y recepción de mercadería.
- Incorporación de mecanismos de autenticación, autorización y recuperación de acceso.
- Consulta de información previamente almacenada ante interrupciones de conectividad, respetando las restricciones de acceso y confirmación de operaciones.
- Ejecución de pruebas automatizadas, análisis estático y comprobaciones mediante emuladores Android.
- Comprobación de un recorrido integrado de compra, despacho, entrega y recepción en un entorno local de validación.
- Comprobación de la creación y modificación de borradores de solicitudes de compra mediante Nexa API, incluyendo la verificación de su persistencia en PostgreSQL.
- Publicación de Nexa Website mediante GitHub Pages y utilización de Render y Neon como servicios de infraestructura.
- Distribución de las aplicaciones Android mediante Firebase App Distribution.

Las versiones Nexa Operations Mobile 3.0.3 y Nexa Buyer Mobile 2.0.2 proporcionan compilaciones destinadas a actividades de instalación, prueba y validación.

Las comprobaciones realizadas permitieron identificar la importancia de mantener una integración consistente entre las aplicaciones y los servicios del servidor, especialmente en operaciones relacionadas con inventario, crédito, solicitudes de compra y entregas. La confirmación de los resultados de negocio corresponde a Nexa API, mientras que las aplicaciones móviles proporcionan los mecanismos de interacción adecuados para cada usuario.

## Resultados de la validación con usuarios

Las seis entrevistas de validación permitieron contrastar las funcionalidades de Nexa Operations Mobile y Nexa Buyer Mobile con las experiencias laborales de los participantes de Warehouse & Dispatch Operations y B2B Buyers.

Los participantes de Warehouse & Dispatch Operations destacaron la utilidad de consultar existencias, cantidades disponibles, lotes, fechas de vencimiento y preparaciones de pedidos. También valoraron favorablemente la organización general de la aplicación y las opciones relacionadas con el registro de discrepancias.

Los participantes de B2B Buyers resaltaron la utilidad del catálogo de productos, los mecanismos de búsqueda y filtrado, la consulta de información comercial y crediticia, el acceso a documentos y el seguimiento de entregas.

La evaluación heurística permitió identificar cinco problemas relacionados con la experiencia de usuario.

*Principales resultados de la evaluación heurística.*

| Aplicación | Problemas identificados | Severidad |
| :--- | :--- | :--- |
| Nexa Operations Mobile | Presentación excesiva de referencias técnicas en transferencias de existencias. | 2 — Problema menor |
| Nexa Operations Mobile | Regreso inesperado a la pantalla principal durante la navegación. | 2 — Problema menor |
| Nexa Buyer Mobile | Presentación de condiciones de entrega mediante una estructura JSON. | 2 — Problema menor |
| Nexa Buyer Mobile | Comunicación y recuperación de errores mediante mensajes poco consistentes con el idioma de la interfaz. | 2 — Problema menor |
| Nexa Buyer Mobile | Identificación limitada de determinados productos del catálogo de pruebas. | 1 — Problema superficial |

Los resultados muestran que las principales oportunidades de mejora se relacionan con la claridad de la información, la conservación del contexto y la facilidad para reconocer las acciones disponibles.

Adicionalmente, los participantes propusieron funcionalidades y mejoras relacionadas con la consulta de temperaturas de conservación, productos favoritos, documentación comercial, seguimiento visual de entregas y comunicación con los distribuidores.

Estas apreciaciones constituyen información relevante para la priorización de futuras mejoras del producto, considerando su utilidad para los usuarios y su coherencia con los objetivos de Nexa.

## Trabajo colaborativo y aprendizaje

La aplicación de Scrum permitió organizar el desarrollo del proyecto mediante cuatro sprints, distribuyendo responsabilidades entre los integrantes y estableciendo objetivos relacionados con la investigación, el diseño, la implementación y la validación.

El uso de Jira, GitHub y GitHub Actions facilitó el seguimiento de actividades, el control de versiones, la revisión de cambios y la ejecución de verificaciones técnicas. Asimismo, la documentación de las contribuciones y evidencias permitió mantener la trazabilidad entre las actividades planificadas y los resultados obtenidos.

Durante el desarrollo del proyecto, los integrantes fortalecieron sus conocimientos sobre diseño de soluciones, arquitectura de software, desarrollo móvil, integración de servicios, almacenamiento local, seguridad, pruebas y despliegue de aplicaciones.

La retrospectiva grupal permitió reconocer la importancia de identificar anticipadamente las dependencias entre funcionalidades, incorporar pruebas de integración desde etapas tempranas, mejorar las estimaciones de trabajo y mantener una comunicación constante entre los integrantes.

El desarrollo de Nexa también permitió comprender que la ingeniería de software comprende actividades que trascienden la implementación del código, incluyendo la investigación de necesidades, el análisis de alternativas, la evaluación de resultados, la comunicación de decisiones y el aprendizaje continuo.

# Recomendaciones

A partir de los resultados obtenidos durante el desarrollo y la validación de Nexa, se establecen recomendaciones orientadas a fortalecer la calidad de las aplicaciones, mejorar la experiencia de usuario y continuar evaluando los beneficios esperados de la solución.

## Mejoras de experiencia de usuario

- Simplificar la presentación de información técnica en Nexa Operations Mobile, priorizando nombres comerciales, códigos SKU, lotes y atributos relevantes para las actividades de almacén.
- Mejorar el comportamiento de la navegación hacia atrás, conservando los criterios de búsqueda, filtros y progreso de las tareas cuando corresponda.
- Reorganizar la presentación de las condiciones de entrega en Nexa Buyer Mobile mediante campos descriptivos y comprensibles para el comprador.
- Mejorar la consistencia del idioma de la interfaz, especialmente en los mensajes de recuperación y las indicaciones necesarias para continuar una operación.
- Fortalecer la identificación visual de los productos mediante información descriptiva, imágenes representativas y alternativas adecuadas cuando estas no se encuentren disponibles.
- Reforzar la diferenciación entre solicitudes de compra, pedidos y entregas, facilitando la comprensión de sus respectivos estados y acciones.

## Calidad, integración y confiabilidad

- Ampliar las pruebas de integración de los recorridos comerciales y logísticos, comprobando su ejecución completa mediante las aplicaciones y los servicios desplegados.
- Fortalecer las pruebas en dispositivos físicos Android, considerando diferentes versiones del sistema operativo y condiciones de conectividad.
- Continuar mejorando los mecanismos de recuperación ante interrupciones, conservando la información autorizada y comunicando claramente el resultado de las operaciones.
- Mantener la verificación de las restricciones de acceso, la protección de información y la separación de responsabilidades entre las aplicaciones móviles y Nexa API.
- Incorporar verificaciones automatizadas desde etapas tempranas del desarrollo para detectar problemas de integración y reducir el retrabajo.
- Fortalecer el seguimiento de la disponibilidad y el comportamiento de los servicios utilizados por las aplicaciones.

## Validación y evolución del producto

- Realizar evaluaciones mediante tareas representativas de las actividades habituales de los usuarios, registrando tiempos de ejecución, errores, solicitudes de asistencia y resultados obtenidos.
- Establecer líneas base que permitan contrastar los indicadores definidos mediante Lean UX e Impact Mapping con el comportamiento observado durante la utilización de las aplicaciones.
- Evaluar la incorporación de mecanismos que faciliten las compras recurrentes, la consulta consolidada de información comercial y la comunicación con los proveedores.
- Considerar mejoras en la presentación de las características de conservación de los productos y en la visualización del progreso de las entregas.
- Continuar recopilando retroalimentación de usuarios y organizaciones para evaluar la pertinencia de las funcionalidades y orientar la evolución del producto.

## Roadmap de los productos digitales

Las siguientes líneas de evolución se proponen considerando los resultados de la investigación, las comprobaciones técnicas y las recomendaciones obtenidas durante las entrevistas de validación.

*Líneas recomendadas para la evolución de los productos digitales de Nexa.*

| Horizonte | Producto digital | Prioridades recomendadas |
| :--- | :--- | :--- |
| Corto plazo | Nexa Operations Mobile | Refinar la navegación, conservar el contexto de las tareas y mejorar la presentación de productos, lotes y referencias operativas. |
| Corto plazo | Nexa Buyer Mobile | Mejorar la presentación de las condiciones de compra, los mensajes de recuperación y la identificación de productos. |
| Corto plazo | Nexa API | Fortalecer las verificaciones de integración, la disponibilidad de servicios y la confirmación de operaciones comerciales y logísticas. |
| Mediano plazo | Nexa Operations Mobile | Ampliar las comprobaciones de continuidad operativa, recuperación ante interrupciones y recorridos integrados de almacén, despacho y entrega. |
| Mediano plazo | Nexa Buyer Mobile | Evaluar mejoras relacionadas con compras recurrentes, orientación al usuario, información comercial y seguimiento visual de entregas. |
| Mediano plazo | Nexa Website | Fortalecer la comunicación de la propuesta de valor y evaluar la claridad de la información presentada a los visitantes. |
| Largo plazo | Nexa | Evaluar la adopción de la solución en organizaciones representativas, medir los beneficios operativos y comerciales y priorizar nuevas capacidades según la evidencia obtenida. |

La evolución de Nexa deberá mantener una relación consistente entre las necesidades de los usuarios, las decisiones de producto, la arquitectura de software y las evidencias obtenidas mediante pruebas y actividades de validación.
