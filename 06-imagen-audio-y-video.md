---
titulo: "Imagen, audio y video"
curso: "IA generativa"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Imagen, audio y video

*Los asistentes ya no solo leen y escriben texto: generan y editan imágenes, leen fotos de pizarras, transcriben reuniones, hablan con voces sintéticas y producen videos cortos. Saber describir con precisión lo que quieres es la habilidad que sirve para todas esas herramientas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html.

El informe mensual ya tiene texto. Ahora le faltan otras cosas: una imagen para la portada, la foto de la pizarra donde el equipo planificó el mes (tomada de lado, con reflejo), la grabación de una llamada con un cliente que hay que resumir y un pedido de la gerencia: «¿Podemos tener un video de un minuto con los resultados para la reunión general?».

Hace pocos años, cada una de esas tareas requería una herramienta distinta y a alguien que supiera usarla. Hoy muchas se hacen desde el mismo asistente, porque los modelos se volvieron **multimodales** (*multimodal*): leen y producen texto, imágenes, audio y, cada vez más, video. Este capítulo recorre qué funciona en cada medio, cómo funciona por dentro lo justo para usarlo bien y dónde están los límites.

## Describir una imagen para generarla

Los generadores de imágenes que se usan hoy (por ejemplo los integrados en ChatGPT, Gemini, Copilot y Meta AI, o herramientas dedicadas como Midjourney, Adobe Firefly, Ideogram o los modelos abiertos de la familia Stable Diffusion y FLUX) funcionan casi todos con la misma idea: los **modelos de difusión** (*diffusion models*).

> **Imagínalo así.** Piensa en un restaurador de fotos antiguas que recibe una imagen tan dañada que solo se ve ruido, como la nieve de un televisor sin señal. Su oficio es quitar un poco de ruido cada vez, guiándose por lo que le dijeron que había en la foto: «una mujer con una computadora, en una oficina, de día». Después de muchas pasadas, aparece una imagen nítida. El modelo de difusión es ese restaurador, con una diferencia: la foto original nunca existió. La imagen que «restaura» la inventa a partir de tu descripción.

*Diagrama: **Cómo nace una imagen generada.** Tu descripción (①) se convierte en números que guían al modelo (②). El modelo parte de una imagen de puro ruido (③) y la limpia en muchos pasos (④), cada vez un poco más parecida a lo que describiste, hasta la imagen final (⑤). Abajo, lo que no describiste: el modelo lo decide al azar, y por eso cada intento sale distinto.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html#06-diagrama-1))

La consecuencia práctica está en la franja de abajo del diagrama: **todo lo que no describes, lo decide el modelo**. Si pides «una persona trabajando en una oficina», el modelo elige la edad, la ropa, el ángulo de la cámara, la luz, el estilo y el formato. Cada vez elige distinto. Una buena descripción para generar imágenes, que a veces se llama *prompt* de imagen, se arma con piezas:

| Pieza | Qué decide | Ejemplo |
|---|---|---|
| Sujeto y acción | Qué hay y qué hace | «una técnica revisando una caja de fibra en un poste» |
| Entorno | Dónde ocurre | «en una calle de barrio, con casas bajas» |
| Estilo | Cómo se ve | «fotografía realista», «ilustración plana», «acuarela» |
| Composición | Desde dónde se mira | «plano general», «primer plano», «vista desde abajo» |
| Luz y paleta | El ambiente | «luz de atardecer», «tonos azules y blancos» |
| Formato | La forma del lienzo | «horizontal 16:9», «cuadrado», «vertical para celular» |
| Texto | Palabras dentro de la imagen | «sin texto» o el texto exacto entre comillas |

El formato se expresa como **relación de aspecto** (*aspect ratio*): 16:9 es el de una pantalla o una lámina de presentación; 1:1, el de una publicación cuadrada; 9:16, el de una historia en el celular. Pedirlo desde el inicio evita recortar después y perder lo importante.

> **Laboratorio interactivo: Arma una imagen por piezas**
>
> Activa las piezas de la descripción una por una y elige su valor. Lo que no está activado lo decide el modelo: pulsa «Generar otra vez» y mira qué cambia y qué se queda fijo. Arriba aparece el pedido completo que estás armando.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html#06-lab-1

Lo que muestra el laboratorio es la habilidad central de este capítulo: con dos piezas, cada intento es una sorpresa; con seis, los intentos se parecen entre sí y a lo que tenías en la cabeza. Hay dos piezas que todavía fallan con frecuencia y conviene revisar siempre: el **texto dentro de la imagen** (los modelos recientes escriben mucho mejor que los de hace dos años, pero se siguen colando letras cambiadas) y los **detalles contables**, como el número de dedos, de ventanas o de personas.

### Práctica (en el navegador): Una portada en cuatro intentos

Vas a generar la imagen de portada del informe mensual agregando piezas en cada intento. Usa cualquier asistente gratuito que genere imágenes (por ejemplo Copilot, Gemini, ChatGPT o Meta AI; la disponibilidad y los límites diarios de la versión gratuita cambian).

1. Primer intento: «Una imagen de un equipo de trabajo».
2. Segundo: agrega entorno y estilo: «… en una oficina luminosa, ilustración plana».
3. Tercero: agrega composición, luz y formato: «… plano general, luz de mañana, tonos azules, formato horizontal 16:9».
4. Cuarto: agrega texto: «… con el título "Informe de mayo" arriba a la izquierda».
5. Pide dos veces el cuarto pedido y compara.

**Qué observar:** el primer intento sale genérico y cada pieza que agregas reduce la sorpresa. En el cuarto, revisa letra por letra el título: es donde más se equivocan. Compara las dos versiones finales: lo que describiste se mantiene y lo que no, cambia. Si la imagen va a un documento oficial, revisa también que no aparezca ningún logotipo o marca real.

## Editar imágenes: quitar, cambiar, ampliar

Generar desde cero es solo una parte. En el trabajo, muchas veces lo útil es **editar** una imagen que ya tienes. Los editores con IA (el «relleno generativo» de Adobe Photoshop, las funciones de Canva, los editores de fotos del celular o el propio asistente de chat) hacen cuatro operaciones básicas:

- **Rellenar una zona** (*inpainting*): marcas una parte de la imagen y describes qué poner. Quitar un cable que cruza la foto de un producto o cambiar el color de una camiseta.
- **Ampliar el lienzo** (*outpainting*): el modelo inventa lo que habría fuera del marco. Útil para convertir una foto vertical en una portada horizontal.
- **Quitar el fondo**: separa el sujeto del fondo. Es la más madura de todas.
- **Aumentar la resolución** (*upscaling*): agranda una imagen pequeña inventando detalle plausible.

Fíjate en una palabra que se repite: **inventa**. Rellenar, ampliar y aumentar la resolución no recuperan lo que había, sino que generan algo que encaja. Para una portada, eso es perfecto. Para una foto que es **evidencia** (la instalación terminada que un técnico reporta, el daño de un equipo para un reclamo al seguro, el estado de un local al entregarlo), editar es alterar la prueba. Esa foto no se edita con IA, ni siquiera para «mejorarla».

## Leer imágenes: pizarras, capturas y documentos escaneados

La otra dirección es igual de útil: darle una imagen al asistente y pedirle que la lea. Aquí hay dos tecnologías con historias distintas.

El **reconocimiento óptico de caracteres** (*optical character recognition*, OCR) existe hace décadas: detecta las letras en una imagen y las convierte en texto. Es muy bueno con documentos impresos y limpios, y es lo que usan los escáneres de oficina y las apps bancarias que leen un cheque. Los **modelos de visión y lenguaje** (*vision-language models*) son más recientes: además de leer las letras, interpretan lo que ven. Entienden que una flecha une dos ideas, que algo tachado ya no vale o que un número en una columna es un monto.

Esa interpretación es la gran ventaja y también el riesgo. Cuando una palabra no se lee bien, el OCR clásico deja un símbolo raro; un modelo de visión y lenguaje tiende a escribir la palabra que tendría sentido. Si en la pizarra dice «15/6» con un 5 borroso, puede leer «16/6» con total seguridad. Por eso el pedido debe incluir una regla: «si algo no se lee con claridad, escribe [ilegible] o márcalo con signo de pregunta».

> **Laboratorio interactivo: De la pizarra a la lista de tareas**
>
> La foto es de la pizarra de una reunión de planificación. Avanza por los cuatro pasos (leer, interpretar, ordenar y revisar) y, en el último, resuelve tú las dudas que el asistente marcó. Prueba también con la foto con reflejo y mira qué cambia en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html#06-lab-2

### Práctica (en el navegador): Tu letra, leída por una máquina

Vas a ver cómo lee un asistente una nota escrita a mano. Necesitas un papel, tu celular y cualquier asistente gratuito que acepte imágenes.

1. Escribe a mano una lista de cinco tareas con fecha y responsable inventados. Haz una de las fechas a propósito poco legible y tacha una tarea.
2. Tómale una foto con el celular y súbela al asistente con este pedido: «Convierte esta foto en una tabla de tareas con responsable y fecha. Si algo no se lee con claridad, márcalo con [?] en lugar de adivinarlo. Ignora lo tachado».
3. Repite con otra foto tomada de lado y con poca luz.

**Qué observar:** con buena luz, el asistente lee casi todo y respeta lo tachado. Fíjate en la fecha poco legible: ¿la marcó con [?] o la «adivinó»? Con la foto de lado y oscura aparecen más errores, y a veces el asistente los escribe con la misma seguridad que el resto. Esa es la razón de comparar siempre la tabla con la foto antes de enviarla.

## Transcribir reuniones y llamadas

La transcripción es probablemente la tarea multimodal que más tiempo ahorra en una empresa. El **reconocimiento automático del habla** (*automatic speech recognition*, ASR) convierte la voz en texto. Lo hacen las plataformas de reuniones (Teams, Meet, Zoom), aplicaciones dedicadas y modelos abiertos como Whisper, que se puede instalar en una computadora propia sin enviar el audio a ningún servicio externo.

*Diagrama: **La voz en las dos direcciones.** Arriba, de la voz al texto: el audio (①) pasa por el reconocimiento del habla (②), que entrega texto con **marcas de tiempo** (*timestamps*) y hablantes separados (③), y un modelo de lenguaje lo resume (④). Abajo, del texto a la voz: un guion (⑤) pasa por la **síntesis de voz** (⑥) y sale audio (⑦); si además recibe unos segundos de grabación de una persona, imita su voz (⑧). A la derecha, el cuidado que pide cada camino.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html#06-diagrama-2))

Lo que más afecta la calidad de una transcripción no es la herramienta sino el audio. Un micrófono cerca de quien habla, una persona a la vez y poco ruido de fondo valen más que cambiar de proveedor. Los errores típicos son siempre los mismos: nombres propios, siglas, cifras y palabras de la jerga de tu área. Muchas herramientas aceptan un **vocabulario personalizado** (*custom vocabulary*), una lista de términos que el sistema debe reconocer, y la diferencia se nota de inmediato.

> **En la práctica.** **La calidad de una llamada.** Un área de atención al cliente transcribe las llamadas y usa un modelo de lenguaje para resumir cada una en tres líneas: motivo, solución y si quedó algo pendiente. Los supervisores ya no escuchan llamadas al azar: leen los resúmenes, filtran los que quedaron con pendientes y escuchan solo esos. Dos cuidados hicieron que funcionara. Las llamadas tienen datos personales, así que se procesan en una plataforma contratada por la empresa con las condiciones de privacidad acordadas, no en un asistente gratuito. Y el resumen nunca reemplaza la grabación: cuando hay un reclamo, se escucha el audio.

Grabar exige permiso. En una reunión interna, avisa antes de activar la transcripción; en una llamada con clientes, la empresa debe informar que se graba. Y si la conversación tiene datos personales o confidenciales, aplica lo que viste en el capítulo 4: no se suben a cualquier servicio.

## Voz sintética y doblaje

El camino inverso es la **síntesis de voz** (*text-to-speech*, TTS): convertir texto en audio hablado. Las voces sintéticas de hoy hacen pausas, entonan preguntas y suenan naturales en muchos idiomas. Sirven para versiones en audio de procedimientos, mensajes de la central telefónica, narración de capacitaciones o accesibilidad para personas con baja visión. Hay ejemplos del mercado como ElevenLabs, las voces de Microsoft Azure y Google Cloud, y las funciones de voz de los propios asistentes.

Dos variantes merecen atención:

- La **clonación de voz** (*voice cloning*): con una grabación corta de una persona, el sistema imita su voz diciendo cualquier cosa.
- El **doblaje automático** (*AI dubbing*): traduce lo que dice una persona en un video y lo pone en su propia voz, en otro idioma, a veces ajustando el movimiento de los labios.

Las dos son útiles (una capacitación grabada una vez y doblada a tres idiomas) y las dos abren la puerta al fraude. Con unos segundos de audio de un directivo, sacados de una entrevista pública, se puede fabricar una llamada que pide una transferencia urgente.

> **Un caso real.** **La videollamada en la que nadie era real.** En 2024 se hizo público el caso de una empresa multinacional cuyo empleado de finanzas en Hong Kong transfirió unos 25 millones de dólares después de una videollamada con quien parecía ser el director financiero y otros colegas. Todos los participantes, menos él, eran imitaciones generadas con IA a partir de videos públicos. La defensa que recomiendan los equipos de seguridad no es tecnológica sino de procedimiento: ninguna transferencia ni cambio de datos bancarios se aprueba solo por una llamada o un video; se confirma por un segundo canal conocido, por ejemplo devolviendo la llamada al número registrado.

## Video: lo que funciona hoy y lo que todavía no

El video generado avanza muy rápido, y conviene tener expectativas realistas. Hay herramientas que generan video a partir de texto (*text-to-video*) o animan una imagen fija (*image-to-video*), como Sora, Veo, Runway o Kling, y otras que producen un **avatar** (*avatar*), una persona sintética que habla a cámara leyendo un guion, como Synthesia o HeyGen. Son ejemplos del mercado; cambian de versión cada pocos meses.

Lo que funciona bien hoy, en general:

- **Clips cortos** de pocos segundos para acompañar una presentación: un paisaje, un producto girando, una escena ambiental.
- **Avatares** que leen un guion para capacitaciones o comunicados internos, con un aspecto que todavía se nota sintético.
- **Subtítulos automáticos** y traducción de subtítulos, que en realidad son transcripción y traducción.
- **Editar video por su transcripción**: borras frases del texto y se borran del video.

Lo que todavía falla con frecuencia: historias largas con coherencia de principio a fin, el mismo personaje idéntico en varias escenas, texto legible dentro del video, manos y objetos que interactúan, la física de lo que cae o se rompe, y reproducir con exactitud un producto o una marca reales. Además, generar video cuesta mucho más tiempo y dinero que generar una imagen.

*Diagrama: **Qué tan maduro está cada camino.** Las filas son lo que le das a la IA y las columnas, lo que te devuelve. El color dice la madurez para usar en el trabajo: verde, lista con revisión normal; azul, útil con revisión cuidadosa; naranja, experimental o con resultados irregulares; gris, poco uso en la oficina. Lee la última columna: todo lo que termina en video es lo más nuevo.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/06-imagen-audio-y-video.html#06-diagrama-3))

Para el video de un minuto que pidió la gerencia, la respuesta realista es una mezcla: las gráficas y el guion los haces con IA, la narración puede ser tu voz o una voz sintética, y el montaje lo armas con una herramienta de edición, usando clips generados solo como apoyo visual.

## Derechos, marcas y caras reales

Tres reglas cortas, porque el detalle está en el curso [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html):

- **Caras y voces reales**: no generes ni edites imágenes, voces o videos de personas reales (compañeros, clientes, figuras públicas) sin su permiso.
- **Marcas y obras**: no pidas imágenes «al estilo de» una marca, un personaje o un artista vivo para un material de la empresa. Las reglas sobre derechos de autor de lo generado todavía se discuten.
- **Transparencia**: si una imagen o un video generados pueden pasar por reales, dilo.

La tecnología también ayuda a la transparencia. El estándar **C2PA** (de la *Coalition for Content Provenance and Authenticity*, coalición para la procedencia y autenticidad del contenido) permite que un archivo lleve **credenciales de contenido** (*content credentials*): un registro firmado de qué herramienta lo creó y qué ediciones tuvo. Varios generadores las agregan, y algunos fabricantes ponen además **marcas de agua invisibles** (*watermarks*) en lo que generan, como SynthID de Google.

### Práctica (en el navegador): ¿De dónde salió esta imagen?

Vas a revisar si una imagen generada lleva credenciales de contenido. Usa la imagen que generaste en la primera práctica (descárgala) y el verificador público de Content Credentials, que no pide registro.

1. Abre [contentcredentials.org/verify](https://contentcredentials.org/verify) y arrastra la imagen.
2. Lee lo que muestra: si encontró credenciales, qué aplicación la creó y en qué fecha.
3. Toma una captura de pantalla de esa misma imagen y verifica la captura.

**Qué observar:** según el generador, la imagen original puede mostrar credenciales que dicen que fue creada con IA, o no mostrar nada si esa herramienta no las agrega. La captura de pantalla casi nunca las conserva: es un archivo nuevo. Por eso la ausencia de credenciales no prueba que una imagen sea real; su presencia sí es una buena pista de su origen.

## Pedidos para copiar

### Prompt para la IA: Imagen por piezas

```
Genera una imagen con estas características:
Sujeto y acción: [qué hay y qué hace]
Entorno: [dónde]
Estilo: [fotografía realista / ilustración plana / acuarela…]
Composición: [plano general / primer plano / vista desde arriba]
Luz y paleta: [luz y colores]
Formato: [horizontal 16:9 / cuadrado / vertical 9:16]
Texto: [sin texto / el texto exacto entre comillas]
Evita: logotipos, marcas y personas reconocibles.
```

### Prompt para la IA: Leer una foto sin adivinar

```
Convierte la imagen adjunta en [una lista de tareas / una tabla / texto]. Reglas: transcribe solo lo que se ve; si una palabra o un número no se lee con claridad, escribe [?] en su lugar; ignora lo tachado; al final, lista todo lo que marcaste con [?] para que yo lo revise.
```

### Prompt para la IA: Resumen de una transcripción de llamada

```
Resume esta transcripción de una llamada en tres líneas: motivo del contacto, solución dada y pendientes (con responsable si se mencionó). Usa solo lo que está en la transcripción. Si algo no quedó claro en el audio (por ejemplo una cifra o un nombre), dilo.
[pega aquí la transcripción]
```

### Prompt para la IA: Guion para un video corto

```
Escribe el guion de un video de 60 segundos para presentar [tema] a [público]. Divídelo en escenas de 5 a 10 segundos; para cada una, indica la narración, lo que se ve en pantalla y si conviene una gráfica, una imagen generada o una toma real. No inventes cifras: usa solo estas: [datos].
```

## Lo que te llevas

Describir con precisión lo que quieres ver es la habilidad que sirve para cualquier herramienta de imagen. Lo que no describes, lo decide el modelo. Y en los dos sentidos, de la imagen o el audio al texto y del texto a la imagen o la voz, el modelo completa lo que falta con algo plausible: revisa siempre contra la foto, la grabación o la persona real.

### Pruébate

- **¿Por qué dos imágenes generadas con el mismo pedido corto salen tan distintas?**
  Respuesta: Porque todo lo que el pedido no describe (edad, ropa, ángulo, luz, estilo, formato) lo decide el modelo al azar en cada intento. Cuantas más piezas describes, menos sorpresa.
- **¿Qué es la relación de aspecto y por qué conviene pedirla desde el inicio?**
  Respuesta: Es la forma del lienzo, como 16:9 (horizontal), 1:1 (cuadrado) o 9:16 (vertical). Pedirla al inicio evita recortar después y perder lo importante.
- **¿Por qué no se debe editar con IA la foto de un daño o de una instalación terminada?**
  Respuesta: Porque rellenar, ampliar o «mejorar» inventan contenido que encaja. En una foto que es evidencia, eso es alterar la prueba.
- **¿Qué diferencia hay entre el OCR clásico y un modelo de visión y lenguaje al leer una palabra borrosa?**
  Respuesta: El OCR deja un símbolo raro o un error visible; el modelo de visión y lenguaje tiende a escribir la palabra que tendría sentido, con seguridad, aunque no sea la que está escrita.
- **¿Qué mejora más una transcripción: cambiar de herramienta o mejorar el audio?**
  Respuesta: Mejorar el audio: micrófono cerca, una persona a la vez, poco ruido. Un vocabulario personalizado con nombres y siglas también ayuda mucho.
- **Recibes una videollamada del director financiero que pide una transferencia urgente. ¿Qué haces?**
  Respuesta: No apruebas nada por esa llamada. Confirmas por un segundo canal conocido, por ejemplo devolviendo la llamada al número registrado, porque la voz y la cara se pueden imitar con IA.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «espacio latente» (*latent space*) y por qué los modelos de difusión trabajan ahí en lugar de hacerlo directamente sobre los píxeles?
   Pista: busca «latent diffusion».
2. ¿Cómo funciona una marca de agua invisible como SynthID y por qué puede debilitarse al recortar o comprimir una imagen?
3. ¿Qué es la frecuencia de muestreo de un audio (16 kHz, 44,1 kHz) y qué frecuencia usan los sistemas de reconocimiento del habla?
4. ¿Cómo se mide la calidad de un sistema de reconocimiento del habla y qué es la tasa de error por palabra?
   Pista: busca «word error rate».
5. ¿Qué dice la ley de tu país sobre usar la imagen o la voz de una persona sin su autorización?
6. ¿Por qué generar diez segundos de video exige tanto más cómputo que generar una imagen?
   Pista: piensa en cuántos fotogramas por segundo tiene un video.

### Para saber más

- [Verificador de Content Credentials](https://contentcredentials.org/verify) · herramienta
- [C2PA: el estándar de procedencia del contenido](https://c2pa.org/) · lectura
- [Modelo de difusión, en Wikipedia](https://es.wikipedia.org/wiki/Modelo_de_difusi%C3%B3n) · lectura
- [IA responsable: derechos de autor, deepfakes y transparencia](https://aaramirez.github.io/ia-responsable/temario.html) · curso
