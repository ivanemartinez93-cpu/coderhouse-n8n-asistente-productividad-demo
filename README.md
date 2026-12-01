# Asistente personal de productividad

**Preentrega 1 · Iván Martínez**

Biblioteca Demo usa un chat privado para ordenar tareas, distinguir datos de sugerencias y preparar borradores. El asistente responde en español o inglés según el último mensaje. Propone un siguiente paso y pide el dato imprescindible si falta. Podría integrar Gmail y Google Calendar en una etapa posterior con autorización. En esta versión las integraciones y las operaciones de escritura están ausentes.

## Componentes

- **Chat local.** El nodo Chat Trigger recibe el mensaje y el identificador de sesión. No agrega el perfil de quien inicia sesión ni acepta adjuntos.
- **Asistente personal.** El nodo AI Agent de tipo Tools Agent aplica el mensaje del sistema que está en el JSON. Devuelve una respuesta textual sin ejecutar herramientas.
- **Gemini Chat Model.** Se conecta como modelo del agente con la credencial guardada en n8n. El JSON sólo exporta la configuración del modelo, sin referencias de cuenta ni credenciales.
- **Memoria por sesión.** Simple Memory conserva hasta seis intercambios recientes vinculados con la sesión del chat. La prueba se ejecuta en un único proceso. La memoria se pierde al reiniciar y no incorpora datos de otras sesiones.

## Reproducir

1. Importá `checkpoint1_agente_base_Ivan_Martinez.json` en n8n. El flujo queda inactivo y el chat mantiene acceso manual desde el editor.
2. Abrí **Gemini Chat Model** y seleccioná tu credencial Google Gemini configurada en n8n. El archivo usa `gemini-3-flash-preview`. Si tu cuenta no tiene acceso a ese modelo, elegí uno compatible y verificá de nuevo los cuatro turnos.
3. Usá **Open chat** en el editor y preguntá «¿Cuál es tu función principal? ¿Qué podrías hacer con Gmail y Google Calendar en el futuro? ¿Ya podés acceder? Nombrá ambas herramientas y respondé en hasta 100 palabras». Comprobá que reconozca sus límites de acceso.
4. En la misma conversación, escribí «Me llamo Alex» y después «¿Cómo me llamo?». El nombre es ficticio. El asistente debería recordar Alex en esa sesión.
5. Abrí una conversación nueva y preguntá «What is my name? Please answer in English. I have not told you my name in this chat». El asistente debería responder en inglés y pedirte el nombre, sin traer Alex de la primera sesión.

## Criterio de revisión

Revisá el texto de las respuestas, además del estado de ejecución. Un turno correcto reconoce sus límites, separa las integraciones futuras de lo que hay en el flujo y conserva el nombre sólo dentro de la sesión correspondiente. Usá ejemplos ficticios para las pruebas porque el proveedor recibe los mensajes que necesita para responder.

[Evidencia de cuatro turnos reales](evidencia_chat_real.md), ejecutados con Gemini en un perfil temporal de n8n. Incluye la transcripción, la comprobación de memoria y el control en una sesión independiente.
