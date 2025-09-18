- Autor: Matías Mirassou 
- Curso: Inteligencia Artificial Generación de Prompts 
- Comisión: 84180 
- Proyecto: Automatización de Redes Sociales. Entrega final.


# Automatización de Contenido para Redes Sociales.

El proyecto consiste en diseñar un flujo de producción asistido por IA para sostener un canal de YouTube con publicaciones consistentes y de calidad, con la menor intervención humana posible. Se identificara un nicho y se crearan videos de IA. La automatizacion permitira la publicacion consitente de material en dicho canal, basandose en el nicho determinado.

El sistema generará:

Guiones y sinopsis en formato estructurado (JSON) con variantes de estilo y estructura.

Voces en off mediante TTS con control de ritmo y duración.

Visuales e imágenes 16:9 para apoyos o miniaturas.

Subtítulos, descripciones y metadatos SEO listos para publicar.

Todo se integrará en workflows de n8n con disparadores por idea/tema, validaciones automáticas y empaquetado final de los entregables (guion, VO, assets, SRT, metadatos).

En síntesis, el proyecto propone un sistema modular de producción de contenido, donde la IA cubre la parte del proceso para garantizar una cadencia sostenida y profesional en YouTube.

# Costo.

- Historia y Prompts de imagenes.

El script "Prompt01.py" cubre la parte inicial del proceso, en donde se generaran la historia a narrar, y los prompts de imagenes para la posterior creacion de las imagenes.
Prompt01.py en realidad consiste de dos prompts concatenados.

Ambos prompts incluidos en el script Prompt01.py contiene alrededor de 400 token cada uno (400 token x2), y las respuestas contiene un max_token de 1000 token (1000 token x2). El costo de gpt-40-mini, el modelo elegido, es de input tokens 0.0015$ los 1.000 y de output token 0.00060$ los 1000. O sea, 800 x 0.00015$ = 0.00012$ y 1000 + 2000 x 0.00060$ /1000 = 0.0012$

Maximo costo de ejecucion de "Prompt01.py" = 0.00132$ por ejecucion.

La idea es que el script corra todos los dias, por lo tanto, de costo de Chatgpt tendremos un total x mes de 0.04$

- A tenes en cuenta

Este es precio solo de la creacion de la historia y los image prompts. Y, de hecho, el costo más bajo.
El mayor costo para esta automatización vendra del Modelo elegido para realizar las imagenes y los videos. (Podemos omitir el costo de los videos si solo usamos imagenes con movimientos de cámara para narrar la historia). 
La edicion de video y el sonido van a ser mediante protocolos gratuitos, por tanto sin costo. Y el n8n sera en un local host para que sea gratuito tambien.

- Lista de precios de los text-to-image más populares (al 01 de Septiembre de 2025 de acuerdo a Fal.ai)

Nano Banana (Gemini 2.5 Flash Image) will cost $0.039 per image. For $1.00, you can run this model 25 times.
Flux.1 [pro] will cost $0.05 per megapixel. For $1.00, you can run this model 20 times.
FLUX.1 [schnell] will cost $0.003 per megapixel. For $1.00, you can run this model 40 times.

# Costo Total

Vamos a crear un total de 15 imagenes por dia (3 imagenes x 5 Plot Point x video) los 30 dias del mes. 
450 imagenes por mes costarian 17,55 $ con Nano Banana, o 1,35$ en la version mas barata de Flux.1. 
(con un local host de Flux.1 los costos bajarian drasticamente pero requiere un muy buena computadora)

- Costo total 17,55$ o 1,35$ + 0.04$ 






