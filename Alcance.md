# Alcance

## Supuestos

- El contenido de SIGEM (PDF / imágenes) es la **única fuente de verdad** para las respuestas del agente; el modelo no debe responder con conocimiento externo a ese repositorio.
- Se cuenta con conectividad a internet razonable (no se diseña para operar 100% offline).
- El agente se apoya en un LLM (vía API) para generación, combinado con un pipeline de recuperación (embeddings + vector store) sobre el contenido indexado de SIGEM.
- Existen (o se pueden definir) perfiles de caracterización de usuario que determinan el lenguaje y formato de respuesta (ej. lenguaje sencillo/técnico, con o sin apoyo de audio).
- El municipio proveerá acceso al contenido actual de SIGEM para la carga inicial del repositorio.
- Habrá al menos un rol de "administrador" responsable de mantener actualizado el contenido.

## Fuera de alcance

- Ejecutar o tramitar el proceso en nombre del usuario (el agente informa y orienta, no realiza el trámite).
- Sustituir asesoría legal profesional; el agente explica normatividad en lenguaje comprensible, no emite conceptos jurídicos vinculantes.
- Procesamiento de pagos o firmas digitales dentro de la plataforma.
- Reconocimiento facial o identificación biométrica de usuarios.
- Integración con otros sistemas de la alcaldía distintos a SIGEM (queda para una fase posterior).
- Traducción a idiomas distintos al español (fuera del alcance del MVP).

## Requisitos no funcionales transversales

- **Fundamentación y trazabilidad de fuente:** toda respuesta generada por el agente debe basarse exclusivamente en contenido indexado de SIGEM, y debe ser posible identificar de qué documento(s) proviene. Aplica a EP04, EP05 y EP06.
- **Tiempo de respuesta:** la respuesta del agente (texto) debe entregarse en un tiempo que no interrumpa la conversación (objetivo referencial: menos de 8 segundos). Aplica a EP02, EP04 y EP05.