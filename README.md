# BarberFlow AI Studio 💈
## Sistema Orquestado de Inteligencia Artificial para Marketing, Diseño Visual y Locución de Barberías

**Curso:** Inteligencia Artificial: Generación de Prompts (Coderhouse)  
**Autor:** Andres Coronel  
**Comisión:** 86075  
**Entrega:** Trabajo Final Integrador  

---

## 1. Resumen
**BarberFlow AI Studio** es una solución tecnológica interactiva diseñada para automatizar por completo el desarrollo de campañas publicitarias en barberías boutique y tradicionales. A través de una arquitectura orquestada de Inteligencia Artificial (texto, imagen y audio), el sistema toma entradas sencillas del usuario y genera de manera inmediata copys de marketing estructurados bajo el método AIDA, prompts fotográficos técnicos, piezas gráficas premium y locuciones de voz realistas (MP3). Todo esto integrado en una sola interfaz interactiva y amigable basada en Jupyter Notebook y potenciada con controles visuales.

---

## 2. Introducción

### Nombre del Proyecto
**BarberFlow AI Studio** — *Orquestación Multimodal Inteligente para Estética Masculina*.

### Presentación del Problema a Abordar
El sector de la estética masculina y las barberías boutique experimenta un crecimiento competitivo acelerado. Sin embargo, los barberos y dueños de locales tradicionales suelen enfrentar dos barreras insalvables:
1. **Falta de recursos económicos y tiempo:** No cuentan con el presupuesto para contratar agencias de marketing o diseñadores gráficos independientes, ni con el tiempo para planificar publicaciones estructuradas debido a su alta carga operativa diaria.
2. **Deficiencia estética y comunicativa:** El contenido que publican suele ser improvisado, fotos tomadas con teléfonos móviles en malas condiciones de luz o textos repetitivos que no logran atraer nuevos clientes o cubrir las "horas muertas" de los días de menor concurrencia (típicamente martes y miércoles).

**Relevancia de la solución:**  
Desarrollar una herramienta que resuelva de manera integrada la redacción comercial, el arte visual y el material sonoro para anuncios permite a cualquier barbero diseñar campañas publicitarias de nivel profesional en menos de 10 segundos, incrementando la captación de clientes de forma gratuita y escalable.

### Desarrollo de la Propuesta de Solución
La propuesta vincula tres modelos de inteligencia artificial en una secuencia orquestada (Prompt Chaining):

1. **Modelo Texto-Texto (Generación de Copy):** El modelo Gemini 3.5 Flash recibe los datos del negocio y genera tres opciones de copys publicitarios de alto impacto estructurados bajo la metodología persuasiva **AIDA** (Atención, Interés, Deseo, Acción).
2. **Modelo Texto-Texto (Traductor Estético):** Un segundo modelo Gemini procesa el copy seleccionado para transformarlo en un prompt en inglés con parámetros de fotografía publicitaria (tipo de lente, iluminación cinematográfica, estilo de cámara) optimizado para modelos de difusión de imagen.
3. **Modelo Texto-Imagen (Pieza Gráfica):** La API libre de Pollinations AI procesa el prompt técnico, renderizando una imagen comercial de alta definición al instante.
4. **Modelo Texto-Audio (Locución Promocional):** La librería gTTS (Google Text-to-Speech) sintetiza el texto del anuncio en un archivo MP3 en español latino para su uso en historias de Instagram o videos promocionales.

```mermaid
graph TD
    A[Usuario: Formulario Interactivo UI] -->|Nombre, Oferta, Tono| B[Gemini 3.5 Flash: Generación de Copys AIDA]
    B -->|Texto del Copy| C[Gemini 3.5 Flash: Generación de Prompt en Inglés]
    C -->|Prompt Fotográfico Técnico| D[Pollinations AI: Renderizado de Imagen]
    B -->|Texto Limpio del Anuncio| E[gTTS API: Generación de Locución de Audio MP3]
    D -->|assets/campaña_promo.png| F[Salida: Previsualización de Campaña Completa]
    E -->|assets/campaña_audio.mp3| F
```

### Justificación de la Viabilidad del Proyecto
La viabilidad técnica es del **100%** gracias a una cuidadosa selección de recursos de libre acceso:
* **Gemini 3.5 Flash:** El modelo de Google proporciona un procesamiento contextual extremadamente veloz a un costo de tokens nulo bajo la capa gratuita en Google AI Studio.
* **Pollinations AI:** Actúa como motor gráfico libre de límites de uso y sin necesidad de registrar credenciales API, lo que reduce la fricción y simplifica la integración.
* **gTTS y ipywidgets:** Librerías estándar de Python de código abierto que corren directamente en Google Colab o entornos locales sin cargos ocultos.

---

## 3. Objetivos
* **Orquestar un flujo multimodal (Texto, Imagen y Audio):** Integrar la generación de textos comerciales, diseño gráfico publicitario y locuciones de voz en un único flujo de trabajo automatizado.
* **Proveer una Interfaz de Usuario (UI) Interactiva:** Desarrollar un panel gráfico con widgets interactivos dentro de la notebook para que usuarios no técnicos operen el sistema.
* **Garantizar Cero Costos de Infraestructura:** Utilizar APIs abiertas y gratuitas, asegurando la viabilidad económica en etapas de validación comercial.
* **Reducir el Tiempo de Creación:** Bajar el tiempo promedio de planificación de campañas de marketing de 1 hora a menos de 10 segundos.

---

## 4. Metodología
El desarrollo se realizó mediante los siguientes pasos sistemáticos:
1. **Diseño de los Prompts y Roles (Role Prompting):** Definición de las instrucciones del sistema para asegurar que Gemini actúe con el rigor técnico de un publicista senior y director de arte.
2. **Implementación del Chaining (Encadenamiento):** Programación en Python para pasar de manera transparente las variables textuales de una fase a la siguiente.
3. **Manejo de Respuestas Limpias:** Desarrollo de scripts regex para limpiar los caracteres especiales de los copys y aislar el texto puro antes de mandarlo a la síntesis de voz (gTTS).
4. **Construcción de la Interfaz:** Implementación de `ipywidgets` con lógica de callbacks sobre un botón de generación unificado.
5. **Guardado en Assets:** Almacenamiento local automático de todas las salidas gráficas y sonoras creadas por el sistema en la carpeta `assets/` para facilitar su exportación.

---

## 5. Herramientas y Tecnologías
* **API de Gemini (google-generativeai):** Modelos de lenguaje natural.
* **Pollinations AI Image Generator:** Renderizador de imágenes basado en Stable Diffusion / Flux.
* **gTTS (Google Text-to-Speech):** Motor de locución por síntesis de voz.
* **Pillow y Requests:** Procesamiento y descarga de assets binarios.
* **ipywidgets:** Creación de componentes web y UI interactiva en la notebook.
* **Técnicas de Fast Prompting utilizadas:**
  * *Role Prompting:* Define el comportamiento del modelo ("Director de Marketing", "Director de Arte").
  * *Structured Output:* Salida formateada con etiquetas Markdown claras.
  * *Prompt Chaining:* Vincula la salida textual como parámetro de entrada para la generación visual.

---

## 6. Implementación y Código

El código de la notebook interactiva ejecuta el flujo orquestado dentro de un controlador de botón de la siguiente manera (código simplificado de la lógica principal):

```python
# Model 1 (Copywriter)
model_copy = genai.GenerativeModel(model_name="gemini-3.5-flash")
response_copy = model_copy.generate_content(prompt_copy)
copy_generado = response_copy.text

# Model 1 (Director de Arte) - Prompt Chaining
model_visual = genai.GenerativeModel(model_name="gemini-3.5-flash")
response_visual = model_visual.generate_content(prompt_visual_input)
prompt_imagen_limpio = response_visual.text.strip()

# Model 2 (Generador de Imagen)
img_response = requests.get(f"https://image.pollinations.ai/prompt/{prompt_imagen_limpio}...")

# Model 3 (Locución)
tts = gTTS(text=texto_limpio, lang='es', tld='com.mx')
tts.save("assets/campaña_audio.mp3")
```

### Ejecución de Muestra (Salidas del Sistema)

#### Prompt de Imagen Generado por el Sistema:
> *`Cinematic commercial photography of a modern luxury barber shop. A vintage brown leather barber chair sits in the center of the frame. In the background, professional barber tools are neatly organized on a sleek black marble counter. Warm lighting from glowing edison bulbs creates a cozy and premium atmosphere. Shot on 35mm lens, f/1.8, shallow depth of field, 8k.`*

#### Imagen Publicitaria de Salida:
![Imagen Publicitaria Generada](assets/campaña_promo.png)

#### Locución Publicitaria de Salida (Audio):
🎙️ [Escuchar Locución en Audio MP3 (Click aquí)](assets/campaña_audio.mp3)

---

## 7. Resultados
La implementación de **BarberFlow AI Studio** logró:
* **Copys AIDA Persuasivos:** Generación de textos segmentados con ganchos eficaces, emojis seleccionados y llamadas a la acción directas que evitan el "bloqueo creativo" del usuario.
* **Estética Visual Premium:** Imagen fotorrealista con iluminación cálida que capta el estilo rústico y moderno característico de las barberías de lujo.
* **Sincronización Multimodal:** El audio lee exactamente el copy publicitario en un acento neutro comercial y la imagen refleja fielmente los elementos estipulados en la oferta.

El sistema demostró funcionar de forma robusta frente a reintentos del servidor, manejando de forma limpia las conexiones con la API mediante la supresión de alertas innecesarias en la notebook.

---

## 8. Conclusiones
* Se lograron cumplir al 100% los objetivos propuestos para el trabajo final.
* La técnica de **Prompt Chaining** demostró ser la metodología óptima frente a prompts únicos de gran tamaño (Mega-Prompts), ya que modularizar las tareas en etapas cortas (Generación de Copy -> Generación de Prompt Visual) garantiza que los dos entregables tengan una calidad excelente y consistente.
* La adición del tercer canal (**Texto-Audio**) mediante gTTS y la interfaz gráfica de `ipywidgets` eleva el valor comercial y académico del proyecto, convirtiéndolo en un software interactivo real para PyMEs y no solo en un script de desarrollo.

---

## 9. Referencias
1. Google. (2025). *Gemini API Quickstart for Python*. Google AI Studio Documentation.
2. Pollinations AI. (2025). *Image Generation API Reference*.
3. Deno & Python Developers. (2025). *gTTS (Google Text-to-Speech) Library Documentation*.
4. Project Jupyter. (2025). *Interactive HTML Widgets for Jupyter Notebooks*.
