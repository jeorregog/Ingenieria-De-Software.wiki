# Historias de Usuario

| ID     | Historia de Usuario | Prioridad (MoSCoW) | Criterios de Aceptación |
|-----------------------------------|----------------------|--------------------|--------------------------|
| HU 01    | Como **usuario**, quiero enviar un mensaje en Facebook/Instagram/Twitter para recibir una respuesta del chatbot. | M | El chatbot debe recibir y procesar mensajes de distintas redes sociales. |
| HU 02    | Como **chatbot**, quiero analizar el mensaje usando NLP para identificar intención y entidades. | M | El sistema clasifica correctamente al menos 80% de los mensajes en pruebas. |
| HU 03    | Como **usuario**, quiero recibir una respuesta automática si existe en la base de conocimiento. | M | El chatbot responde de forma coherente en menos de 3 segundos. |
| HU 04    | Como **community manager**, quiero recibir los casos no entendidos para responder manualmente. | M | Los mensajes no reconocidos se notifican automáticamente al CM. |
| HU 05    | Como **administrador**, quiero configurar integraciones con APIs de redes sociales. | M | El chatbot se conecta a cuentas autorizadas y recibe eventos en tiempo real. |
| HU 06    | Como **administrador**, quiero entrenar al chatbot agregando nuevas respuestas. | M | Nuevas intenciones se guardan y están disponibles tras el entrenamiento. |
| HU 07    | Como **administrador**, quiero revisar métricas básicas (número de conversaciones, % éxito). | M | Reportes muestran métricas en un dashboard. |
| HU NF 01    | Como **usuario**, quiero que el sistema esté disponible 24/7 para no perder mensajes. | M | Uptime mínimo 99% garantizado. |
| HU 08    | Como **community manager**, quiero visualizar el historial de conversación antes de responder. | S | El CM puede ver las últimas interacciones del usuario. |
| HU 09    | Como **usuario**, quiero que el chatbot soporte multimedia (imágenes, emojis, enlaces). | S | El sistema procesa y muestra contenido multimedia sin error. |
| HU 10    | Como **administrador**, quiero definir flujos conversacionales preconfigurados. | S | Se pueden crear y editar flujos en el panel. |
| HU 11    | Como **usuario**, quiero recibir respuestas personalizadas según la red social usada. | S | Mensajes adaptados a Facebook, Instagram o Twitter. |
| HU 12    | Como **administrador**, quiero exportar conversaciones en CSV/Excel para análisis. | S | Exportación disponible desde el panel de administración. |
| HU NF 02    | Como **administrador**, quiero que los datos de usuario estén cifrados en tránsito y en reposo. | S | Mensajes y credenciales deben ir cifrados (HTTPS + AES). |
| HU 13    | Como **usuario**, quiero que el chatbot reconozca mi idioma automáticamente. | C | El sistema detecta idioma y responde en el mismo. |
| HU 14    | Como **administrador**, quiero configurar respuestas rápidas o plantillas. | C | Se pueden guardar y reutilizar mensajes frecuentes. |
| HU 15    | Como **community manager**, quiero recibir notificaciones en tiempo real al escalar un caso. | C | El CM recibe alertas inmediatas vía email o panel. |
| HU 16    | Como **administrador**, quiero definir horarios de disponibilidad para respuestas automáticas. | C | El chatbot puede responder con mensajes diferentes según el horario. |
| HU NF 03    | Como **usuario**, quiero que las respuestas sean rápidas (menos de 2 segundos promedio). | W | El sistema debe mantener un tiempo de respuesta bajo carga. |
| HU NF 04    | Como **administrador**, quiero que el sistema escale horizontalmente ante más usuarios. | W | El chatbot soporta al menos el doble de la carga base sin caída. |

