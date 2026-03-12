# FAQ Bot — Ebooks de Bienestar Psicológico para n8n

Workflow de n8n que implementa un chatbot conversacional entrenado para responder preguntas frecuentes sobre una tienda de ebooks de bienestar psicológico.

## Características

- **Webhook HTTP** como punto de entrada (POST)
- **Agente con IA** usando GPT-4o-mini con system prompt especializado
- **Memoria de conversación** por sesión (Buffer Window)
- **Manejo de errores** con respuesta amigable al usuario
- Responde en **español** con tono empático y profesional

## Temas que cubre el bot (FAQs)

| Categoría | Ejemplos de preguntas |
|---|---|
| Catálogo | ¿Qué ebooks tienen? ¿Quiénes escriben los ebooks? |
| Precios | ¿Cuánto cuestan? ¿Hay descuentos? |
| Pagos | ¿Qué métodos de pago aceptan? ¿Dan factura? |
| Descarga y formatos | ¿En qué formatos están? ¿Puedo leer en el celular? |
| Devoluciones | ¿Tienen garantía? ¿Cómo pido reembolso? |
| Suscripciones | ¿Qué incluye la suscripción? ¿Puedo cancelarla? |
| Privacidad | ¿Tienen DRM? ¿Cómo protegen mis datos? |
| Soporte | ¿Cómo contactarlos? |

## Importar a n8n

1. Abre tu instancia de n8n
2. Ve a **Workflows → Import from File**
3. Selecciona el archivo `faq-wellness-ebooks-bot.json`
4. Configura tus credenciales de **OpenAI API**
5. Activa el workflow

## Configurar credenciales

En el nodo **OpenAI Chat Model**, vincula tus credenciales de OpenAI:
- Ve a **Credentials → New → OpenAI API**
- Ingresa tu `OPENAI_API_KEY`

## Endpoint del Webhook

Una vez activo, el bot estará disponible en:

```
POST https://tu-instancia-n8n.com/webhook/wellness-faq
```

### Payload de ejemplo

```json
{
  "message": "¿Qué formatos tienen los ebooks?",
  "session_id": "usuario-123"
}
```

### Respuesta de ejemplo

```json
{
  "status": "success",
  "response": "Ofrecemos nuestros ebooks en tres formatos: PDF (ideal para computadora), EPUB (compatible con la mayoría de lectores electrónicos) y MOBI (optimizado para Kindle). Al comprar un título recibes acceso a todos los formatos disponibles.",
  "timestamp": "2026-03-12T10:30:00.000Z"
}
```

## Personalización

Para adaptar el bot a tu tienda, edita el **system prompt** en el nodo `Agente FAQ Bienestar`:
- Actualiza precios y políticas reales
- Agrega o elimina categorías de ebooks
- Cambia el nombre del bot (actualmente **WellBot**)
- Ajusta datos de contacto y redes sociales

## Modelo de IA

Por defecto usa `gpt-4o-mini`. Puedes cambiarlo a:
- `gpt-4o` para respuestas más elaboradas
- `claude-sonnet-4-6` usando el nodo de Anthropic
