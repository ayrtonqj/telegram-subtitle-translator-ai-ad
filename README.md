# 🤖 Bot Traductor de Subtítulos Multi-IA

¡Bienvenido al **Bot Traductor de Subtítulos Multi-IA**! Este es un bot de Telegram diseñado para traducir tus archivos de subtítulos de forma inteligente utilizando modelos de Inteligencia Artificial de última generación, preservando intactos todos los estilos, tiempos (timings), efectos de karaoke y etiquetas de formato original.

> 📢 **Nota sobre la IA:** Actualmente, el bot utiliza **Google Gemini** como el motor de traducción activo. Muy pronto se agregarán opciones adicionales con otros proveedores líderes como OpenAI (GPT), Anthropic (Claude) y DeepSeek para que puedas elegir tu preferido.

Puedes interactuar con el bot directamente en Telegram: [@traductorqjbot](https://t.me/traductorqjbot)

---

## ✨ Características Principales

*   **Traducción inteligente:** A diferencia de traductores genéricos, el bot procesa los subtítulos en lotes contextualizados para mantener la coherencia de la traducción de principio a fin. *Nota: Al basarse en Inteligencia Artificial, las traducciones no son siempre 100% exactas y pueden contener pequeños errores contextuales o matices según el modelo elegido.*
*   **Preservación de formato:** Mantiene intactos los colores, cursivas, negritas, posiciones, efectos de karaoke y cabeceras de estilo en archivos `.srt` y `.ass`.
*   **Soporte multiformato:** Traduce archivos `.srt`, `.ass`, `.ssa`, `.sub` y contenedores de video `.mkv`.
*   **Ajuste de personajes:** En archivos avanzados `.ass`, es capaz de reconocer los nombres de los personajes para adaptar el tono y la consistencia del diálogo.
*   **Cola de procesamiento inteligente:** Las solicitudes se gestionan de forma asíncrona optimizando el orden de traducción de los archivos.

---

## 💬 Comandos Públicos

Interactúa con el bot en un chat privado utilizando los siguientes comandos:

| Comando | Descripción |
| :--- | :--- |
| **`/start`** | Mensaje de bienvenida y guía rápida de inicio. |
| **`/help`** | Ayuda detallada y formato de uso del bot. |
| **`/config`** | Configura tus preferencias: idioma destino, remezclado de video y prioridad de pistas. |
| **`/traducir`** | Inicia el proceso de traducción respondiendo directamente a un archivo de subtítulo o video. |
| **`/mystats`** | Consulta tu cuota diaria disponible, velocidad promedio de procesamiento y tu historial de uso. |
| **`/premium`** | Información detallada sobre el Plan Premium y cómo activarlo. |

---

## 🚀 Cómo funciona

1.  Envía tu archivo de subtítulo (`.srt`, `.ass`, `.ssa`, `.sub`) o tu video (`.mkv`) en un chat privado con el bot [@traductorqjbot](https://t.me/traductorqjbot).
2.  Configura el idioma destino usando `/config` (o el bot te preguntará automáticamente al recibir el archivo).
3.  Responde al archivo enviado con el comando `/traducir` o presiona el botón interactivo de traducción.
4.  El bot procesará el archivo en la cola y te enviará el archivo traducido de vuelta en pocos minutos.

---

## 💎 Planes de Uso

El bot ofrece dos planes diseñados para cubrir distintos tipos de necesidades y cuotas según el uso:

### 👤 Plan Gratuito
Ideal para usuarios casuales que necesitan traducciones rápidas de subtítulos tradicionales.
*   **Límite de uso:** Cuota diaria limitada a **4 archivos o créditos** de traducción (donde 1 crédito equivale a 600 líneas de subtítulos).
*   **Formatos soportados:** Archivos de subtítulos directos (`.srt`, `.ass`, `.ssa`, `.sub`).
*   **Idiomas de destino:** Traducción limitada a los idiomas principales: Español (`es`), Inglés (`en`) y Portugués (`pt`).
*   **Cola de procesamiento:** Prioridad estándar, con un límite de **1 traducción simultánea** por usuario de forma activa.

### 💎 Plan Premium
Ideal para cinéfilos y creadores de contenido que buscan la máxima potencia, soporte de video y velocidad.
*   **Límite de uso:** Cuota diaria extendida a **12 archivos o créditos** de traducción (donde 1 crédito equivale a 600 líneas de subtítulos).
*   **Soporte completo de Video (MKV):** Envía tus videos `.mkv` directamente al bot. El bot extraerá la pista de subtítulos, la traducirá y te devolverá el subtítulo independiente o el archivo de video remezclado (remuxed) con el subtítulo traducido ya integrado.
*   **Idiomas ilimitados:** Traduce a cualquier idioma de destino compatible con los modelos de IA configurados en el bot.
*   **Cola prioritaria:** Las tareas ingresan a una cola prioritaria y permiten procesar hasta **2 traducciones simultáneas** por usuario.

Puedes consultar todos los detalles del estado de tu plan actual y activar tu suscripción Premium directamente desde el bot con el comando `/mystats` y `/premium`.
