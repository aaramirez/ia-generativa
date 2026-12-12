---
titulo: "Trabajar con tus documentos"
curso: "IA generativa"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Trabajar con tus documentos

*Un asistente no conoce tu empresa: sus políticas, sus contratos y sus cifras no estaban en lo que leyó. Este capítulo enseña a darle tu material para que responda con él, cite de dónde sacó cada dato y diga «no lo sé» cuando el material no alcanza, sin subir lo que no se debe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html.

El informe mensual tiene una sección sobre gastos del área, y la gerencia pidió que explique si los viáticos del último viaje a la zona norte cumplieron la política de la empresa. Le preguntas al asistente: «¿Cuánto es el viático diario para un viaje nacional según nuestra política?». Te responde, muy seguro, con una cifra y una regla sobre recibos. Ninguna de las dos sale de tu política. Salen de cientos de políticas de viáticos de otras empresas que el modelo leyó alguna vez.

Ahora adjuntas el documento de la política y repites la pregunta pidiendo que cite la página. La respuesta cambia: da la cifra correcta, dice que está en la sección 3 y copia la frase. Este capítulo trata de esa diferencia: cómo darle tu material a la IA, qué pasa por dentro cuando lo haces y qué material no conviene darle.

## Por qué la IA no conoce tu empresa

Un modelo de lenguaje aprendió de lo que estaba disponible para entrenarlo: páginas web públicas, libros, artículos, foros. Los documentos internos de tu empresa no estaban ahí. Ni la política de viáticos, ni el contrato con tu proveedor, ni las cifras del mes pasado, ni el nombre de tu jefa. Y aunque algo de tu empresa fuera público, el modelo lo leyó hasta su fecha de corte, y quizá solo una vez entre miles de millones de textos.

> **Imagínalo así.** Piensa en un consultor brillante que contratas por un día. Sabe muchísimo de gestión, escribe muy bien y entiende rápido. Pero llega sin acceso a la intranet, sin haber leído los manuales y sin conocer a nadie. Si le preguntas «¿cuál es nuestra política de viáticos?», puede contarte cómo son las políticas de viáticos en general, o puede adivinar. Si le das la carpeta con los documentos, en diez minutos te responde con lo que dice tu política y te muestra la página. La carpeta es lo que cambia todo.

En el capítulo 2 viste que darle una fuente al asistente se llama **anclaje** (*grounding*): la respuesta deja de salir solo de lo que el modelo recuerda y pasa a apoyarse en un texto concreto que tú puedes revisar. Tus documentos son la forma más directa de anclaje.

## Adjuntar documentos, hojas y presentaciones

Casi todos los asistentes permiten adjuntar archivos: PDF, documentos de texto, hojas de cálculo, presentaciones, imágenes. Por fuera parece que el asistente «lee el archivo». Por dentro pasan varias cosas, y conocerlas explica la mayoría de los problemas.

*Diagrama: **Qué pasa cuando adjuntas un documento.** Arriba, lo que pasa una sola vez, al subir el archivo; abajo, lo que pasa en cada pregunta. Subes el archivo (①); la aplicación extrae el texto (②), con reconocimiento óptico si es una imagen o un escaneo; lo corta en fragmentos (③) y, si es largo, los guarda en un índice de significados (④). Cuando preguntas (⑤), busca los fragmentos más parecidos a tu pregunta (⑥), los pone en la ventana de contexto junto con tu pedido (⑦) y el modelo responde citándolos (⑧). Debajo de cada paso, en rojo, lo que puede fallar.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-diagrama-1))

Paso a paso:

- **Extraer el texto.** El modelo trabaja con texto (o con imágenes, si es multimodal), no con archivos. Un PDF generado desde un procesador de textos ya trae su texto. Un PDF escaneado es una foto de cada página, y hace falta **OCR** (*optical character recognition*, reconocimiento óptico de caracteres) para convertir la imagen en letras. El OCR se equivoca con escaneos torcidos, sellos, firmas y letra pequeña.
- **Tablas y hojas de cálculo.** Al extraer el texto, una tabla puede perder sus columnas y quedar como una fila de números sueltos. Por eso, para analizar una hoja de cálculo, los asistentes que pueden **ejecutar código** la abren con un programa en lugar de leerla como texto (es el tema del capítulo 7).
- **Presentaciones e imágenes.** El texto de las diapositivas se extrae bien; los gráficos y diagramas solo los «ve» un asistente multimodal, y con menos precisión.
- **¿Cabe todo?** Si el documento es corto, el texto entero entra en la **ventana de contexto** (*context window*) y el modelo lo lee completo. Si es largo, la aplicación lo corta en fragmentos y en cada pregunta busca solo los más relevantes. Esa técnica se llama **generación aumentada por recuperación** (RAG, *retrieval-augmented generation*): primero recupera los fragmentos, después genera la respuesta con ellos. La búsqueda usa los vectores de significado (*embeddings*) que viste en el capítulo 1.

La consecuencia práctica de RAG es importante: cuando el documento es largo, el modelo **no lo leyó entero** para responderte. Leyó los fragmentos que la búsqueda trajo. Si la respuesta estaba en un fragmento que no se recuperó, el asistente no la ve, y puede decir que el documento no habla del tema o, peor, completar con lo que encaja. Cómo se construye un sistema RAG por dentro es tema del curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

> **Laboratorio interactivo: ¿Cabe en la ventana?**
>
> Elige el tamaño del documento y la ventana de contexto del asistente. Mira cuántos tokens ocupa, si cabe entero y, si no cabe, qué parte del documento ve el modelo en cada pregunta. Mueve después el número de fragmentos que recupera.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-lab-1

### Práctica (en la terminal): ¿Cuánto ocupa un documento?

Vas a descargar el texto de un artículo largo y público de Wikipedia, contar sus palabras y estimar cuántos tokens ocupa. Como regla aproximada, en español cuenta 1,5 tokens por palabra. Solo necesitas la terminal; el archivo se guarda en la carpeta donde estés.

```
# Windows (PowerShell)
curl.exe -s -L -o articulo.txt "https://es.wikipedia.org/w/index.php?title=Inteligencia_artificial&action=raw"
(Get-Content articulo.txt -Raw -Encoding UTF8 | Measure-Object -Word).Words
(Get-Item articulo.txt).Length

# macOS y Linux
curl -s -L -o articulo.txt "https://es.wikipedia.org/w/index.php?title=Inteligencia_artificial&action=raw"
wc -w articulo.txt
wc -c articulo.txt
```

1. Ejecuta la primera línea para descargar el texto del artículo «Inteligencia artificial».
2. Ejecuta la segunda: cuenta las palabras. Multiplica por 1,5 para estimar los tokens.
3. Ejecuta la tercera: el tamaño en bytes (más o menos, en letras).
4. Compara tu estimación con la ventana de contexto de un asistente: muchos manejan hoy entre 100.000 y 1.000.000 de tokens, según el modelo y el plan.

**Qué observar:** el artículo tiene unas 16.000 palabras, unos 24.000 tokens: cabe sin problema en cualquier asistente actual. Un manual de 300 páginas, con unas 120.000 palabras, ya serían unos 180.000 tokens, y ahí muchos asistentes pasan a buscar fragmentos en lugar de leerlo entero. El número exacto cambia con cada edición del artículo. Cuando termines, puedes borrar `articulo.txt`.

## Proyectos y espacios de trabajo

Adjuntar un archivo a una conversación tiene un límite evidente: la próxima conversación empieza de cero, y hay que volver a subirlo y volver a explicar el contexto. Para eso existen los **proyectos** (*projects*) o **espacios de trabajo** (*workspaces*): una carpeta dentro del asistente con instrucciones y archivos que se quedan, y que todas las conversaciones de ese proyecto pueden usar.

Algunos ejemplos del mercado, sin orden de preferencia: los Proyectos de ChatGPT y de Claude, las Gems de Gemini y los cuadernos de Microsoft Copilot. NotebookLM, de Google, es un caso particular: está diseñado para responder solo con las fuentes que subes, y cada respuesta trae citas numeradas que llevan al fragmento exacto. Los nombres y las funciones cambian con frecuencia; la idea se mantiene.

*Diagrama: **Cuatro maneras de darle tu material, de la más pasajera a la más permanente.** De izquierda a derecha: pegar el texto en el mensaje, adjuntar un archivo a una conversación, armar un proyecto con instrucciones y archivos, y la memoria del asistente. En cada columna, las tres filas dicen qué dura, quién lo ve y cuándo conviene. Fíjate en la línea de abajo: cuanto más permanente, más importa revisar qué quedó guardado.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-diagrama-2))

Un proyecto bien armado para el informe mensual tendría:

- **Instrucciones**: «Eres analista del área comercial. Los informes son para la gerencia, en tablas y viñetas, máximo una página. Usa solo los datos de los archivos y de mis mensajes; si falta un dato, escribe [FALTA DATO]».
- **Archivos fijos**: el informe del mes pasado (como ejemplo de estilo), la política de viáticos, el glosario de términos del área.
- **Conversaciones**: una por mes, donde pegas los datos nuevos.

Es la biblioteca de pedidos del capítulo 3, con el material adentro.

## Pedir que responda solo con el material y que cite la página

Adjuntar el documento no basta. Si no dices lo contrario, el asistente mezcla lo que dice tu documento con lo que sabe en general, y no te avisa de qué parte viene de dónde. Hay que pedirlo explícitamente, con tres instrucciones:

1. **Que responda solo con el material**: «usa únicamente la información del documento adjunto».
2. **Que cite dónde está cada dato**: la página, la sección o el título. Mejor aún, que copie la frase exacta entre comillas.
3. **Que separe lo que no viene del documento**: «si agregas algo que no está en el documento, márcalo como [FUERA DEL DOCUMENTO]».

La cita textual tiene una ventaja enorme: se comprueba en segundos. Abres el documento, usas la búsqueda (Ctrl+F en Windows y Linux, Cmd+F en macOS), pegas una parte de la frase y miras si está. Si la frase no aparece tal cual, el asistente la reconstruyó o la inventó, y ya sabes qué revisar. Una cita con número de página también puede estar mal: a veces el OCR o la extracción cambian la numeración.

> **Laboratorio interactivo: Con y sin el documento**
>
> Una política de viáticos de cuatro secciones y cinco preguntas sobre ella. Para cada pregunta, compara tres maneras de preguntar: sin el documento, con el documento adjunto, y con el documento pidiendo que responda solo con él y cite. Mira la respuesta, el fragmento que encontró en el documento y los errores.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-lab-2

### Práctica (en el navegador): La misma pregunta, con y sin el documento

Usa el archivo `articulo.txt` de la práctica anterior (o cualquier documento público que tengas, como un reglamento publicado en internet) y cualquier asistente gratuito que acepte archivos adjuntos.

1. En una conversación nueva, **sin adjuntar nada**, pregunta: «¿En qué año y en qué conferencia se acuñó el término “inteligencia artificial”, y quiénes la organizaron?».
2. En otra conversación nueva, adjunta `articulo.txt` y pregunta: «Responde solo con el documento adjunto y copia entre comillas la frase que lo respalda: ¿en qué año y en qué conferencia se acuñó el término “inteligencia artificial”, y quiénes la organizaron?».
3. Busca en el archivo, con Ctrl+F o Cmd+F, una parte de la frase que copió.
4. En la misma conversación, pregunta algo que el artículo seguramente no dice: «Según el documento, ¿cuántas personas trabajan en IA en mi empresa?».

**Qué observar:** en la primera respuesta el dato puede ser correcto, porque es un hecho muy conocido, pero no tienes de dónde verificarlo. En la segunda, la cita debería aparecer en el archivo; como el texto trae las marcas de edición de Wikipedia (corchetes dobles, por ejemplo), busca un pedazo corto de la frase. En el paso 4, un buen pedido hace que el asistente responda que el documento no lo dice; si inventa una cifra, ya sabes por qué conviene el pedido de la sección siguiente. Si el asistente no acepta archivos `.txt`, abre el archivo, copia una parte y pégala en el mensaje.

## Que diga «no lo sé» cuando el material no alcanza

La pregunta más reveladora sobre un documento es una cuya respuesta **no está** en él. Un asistente sin instrucciones tiende a responder de todos modos, completando con lo que sabe de políticas en general, y lo dice con el mismo tono que usa para lo que sí está en el documento.

Para evitarlo, dale una salida explícita: «si el documento no contiene la respuesta, responde exactamente “El documento no lo dice” y no agregues nada más». Parece obvio, pero cambia mucho el comportamiento: le das permiso para no saber, y ese permiso es justo lo que el entrenamiento no le dio (lo viste en el capítulo 2).

Hay respuestas parciales que también conviene marcar: el documento dice el monto del viático pero no si incluye el hospedaje. Pide que lo distinga: «si el documento responde solo una parte, di qué parte responde y qué parte no».

Una última precaución con documentos largos: los modelos tienden a prestar más atención al principio y al final de un texto largo que al medio. Si una respuesta te parece incompleta, pregunta por la sección específica («¿qué dice la sección 4 sobre…?») o adjunta solo la parte que importa.

> **En la práctica.** **El asistente de procedimientos de un área de operaciones.** Un área de operaciones armó un proyecto en un asistente con sus diez procedimientos internos y una instrucción fija: responder solo con los procedimientos, citar el número y la sección, y decir «No está en los procedimientos, consulta con tu supervisor» cuando no encuentra la respuesta. Los técnicos nuevos lo usan para consultas rápidas en lugar de buscar en los PDF. Cada mes, el supervisor revisa las preguntas que quedaron sin respuesta: le muestran qué falta escribir en los procedimientos.

## Qué no subir

Todo lo que adjuntas sale de tu computadora y llega a los servidores de la empresa que ofrece el asistente. Lo que pase después depende del servicio y del plan: cuánto tiempo se guarda, quién puede verlo y si se usa para entrenar modelos futuros. Antes de subir un documento, conviene clasificarlo.

Muchas organizaciones usan una escala de **clasificación de la información** (*information classification*) de cuatro niveles, con nombres que varían:

- **Pública**: ya está publicada o se puede publicar. Un comunicado de prensa, un artículo de la web.
- **Interna**: para uso dentro de la empresa, sin daño grave si se filtra. Un procedimiento general, el organigrama.
- **Confidencial**: su filtración causaría daño. Contratos, cifras financieras no publicadas, estrategias comerciales, datos de clientes.
- **Restringida**: muy sensible y con acceso limitado. Datos personales sensibles (salud, salarios individuales), credenciales, información legal en curso.

Con los **datos personales** (*personal data*, a veces llamados PII, *personally identifiable information*, información de identificación personal) hay que tener un cuidado especial: nombres con números de documento, teléfonos, direcciones, datos de salud o de cuentas bancarias de clientes o compañeros. Además de la política de tu empresa, los protegen leyes de protección de datos en casi todos los países.

*Diagrama: **El semáforo de qué subir.** Las filas son los cuatro niveles de clasificación, de pública a restringida. Las columnas son tres tipos de herramienta: un asistente gratuito para personas, la versión empresarial aprobada por tu empresa y ninguna herramienta de IA. Verde es «se puede», amarillo «solo si la política lo permite, y anonimizado si se puede» y rojo «no». La regla de oro está abajo: ante la duda, pregunta antes de subir.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-diagrama-3))

Tres ideas para decidir:

- **La política de tu empresa manda.** Si tu empresa contrató una versión empresarial con condiciones de privacidad, úsala para el material interno. Si hay una lista de herramientas aprobadas, quédate en ella. Si no sabes cuál es la política, pregunta al área de sistemas o de seguridad de la información.
- **Las versiones gratuitas para personas no son el lugar del material confidencial**, aunque desactives opciones de entrenamiento: no sabes quién más tiene acceso ni cuánto tiempo se guarda.
- **Muchas veces no hace falta el dato real.** Para que te ayude a redactar un correo de cobranza, el asistente no necesita el nombre ni el documento del cliente: escribe «el cliente [NOMBRE]» y lo completas tú después. Eso se llama **anonimizar** (*anonymize*), quitar o reemplazar lo que identifica a una persona, y resuelve la mayoría de los casos.

> **Laboratorio interactivo: ¿Se puede subir?**
>
> Diez archivos de un día de trabajo. Para cada uno, decide si lo subirías a un asistente gratuito, solo a la versión empresarial aprobada, o a ninguno. Al responder, verás su clasificación, el riesgo y cómo podrías usar la IA de todos modos.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/04-trabajar-con-tus-documentos.html#04-lab-3

El tema de la privacidad y la protección de datos personales tiene su propio curso, [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html), y los riesgos éticos de la IA se tratan en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## Asistentes que recuerdan

Algunos asistentes tienen **memoria** (*memory*): guardan datos de tus conversaciones para usarlos en las siguientes. Le contaste que trabajas en el área comercial y que prefieres las tablas, y la próxima vez lo sabe sin que lo repitas. Es cómodo, y tiene la otra cara: lo que guardó también lo puede usar cuando no quieres.

Conviene distinguir tres cosas que a veces se confunden:

- **El historial de conversaciones**: la lista de tus chats anteriores. Lo guarda la aplicación para que puedas volver a ellos.
- **La memoria**: datos sueltos que el asistente decidió (o tú le pediste) recordar de ti, que se agregan a la ventana de contexto de conversaciones nuevas.
- **El entrenamiento**: el uso de tus conversaciones para entrenar modelos futuros. Es independiente de los dos anteriores y depende del plan y de tu configuración.

Cada asistente organiza esto a su manera, pero casi todos tienen en la configuración una sección de privacidad o de personalización donde puedes **ver qué recuerdos guardó y borrarlos**, desactivar la memoria, borrar conversaciones y elegir si tus datos se usan para entrenar. Muchos ofrecen también **conversaciones temporales** (*temporary chats*), que no quedan en el historial ni alimentan la memoria. Revisa esa sección al menos una vez: suele sorprender lo que hay ahí.

Si usas un asistente de la empresa, la memoria y el historial suelen estar bajo las reglas que define la organización, y el área de sistemas puede tener acceso a ellos. Cómo diseñan la memoria los asistentes que trabajan por ti durante días está en el curso [Agentes personales](https://aaramirez.github.io/agentes-personales/temario.html).

## Pedidos para copiar

### Prompt para la IA: Solo con el documento

```
Responde la pregunta usando únicamente el documento adjunto. Para cada dato, indica la sección o página y copia entre comillas la frase exacta que lo respalda. Si el documento no contiene la respuesta, responde «El documento no lo dice» y no agregues nada más. Si responde solo una parte, di qué parte responde y qué parte no.
Pregunta: [escribe aquí tu pregunta]
```

### Prompt para la IA: Instrucciones de un proyecto

```
Eres [rol] del área de [área]. En este proyecto trabajamos [qué tipo de documentos o tareas]. Reglas: usa solo la información de los archivos del proyecto y de mis mensajes; cita el archivo y la sección de cada dato; si falta un dato, escribe [FALTA DATO]; si algo no está en el material, dilo. Formato habitual: [formato].
```

### Prompt para la IA: Anonimizar antes de pedir

```
Te voy a pegar un texto que contiene datos personales. No lo resumas ni lo analices todavía: devuélvelo igual, pero reemplaza cada nombre, número de documento, teléfono, correo y dirección por una etiqueta como [CLIENTE 1], [TELÉFONO 1], manteniendo la misma etiqueta si el dato se repite.
[pega aquí el texto]
```

Ojo con el último pedido: sirve para un texto que ya puedes compartir con ese asistente (por ejemplo, en la versión empresarial aprobada) y que quieres anonimizar antes de pasarlo a otra herramienta o a otra persona. No sirve para «limpiar» un dato antes de dárselo a un asistente gratuito, porque para anonimizarlo ya se lo diste.

## Lo que te llevas

Con tu material y pidiendo citas, la IA pasa de opinar a responder con evidencia. Adjunta el documento, pide que responda solo con él, que copie la frase que respalda cada dato y que diga «no lo dice» cuando no alcanza. Y antes de subir nada, pregúntate en qué nivel está y qué permite la política de tu empresa.

### Pruébate

- **¿Por qué un asistente responde con seguridad una pregunta sobre tu política de viáticos sin haberla leído?**
  Respuesta: Porque completa con lo que encaja según las muchas políticas de otras empresas que leyó al entrenarse. Tu documento interno no estaba en sus datos.
- **Adjuntas un manual de 300 páginas. ¿Lo leyó entero el modelo para responderte?**
  Respuesta: Probablemente no. Si no cabe en la ventana de contexto, la aplicación busca los fragmentos más parecidos a tu pregunta (RAG) y el modelo responde solo con ellos.
- **¿Por qué conviene pedir que copie la frase exacta entre comillas?**
  Respuesta: Porque se comprueba en segundos con la búsqueda del documento. Si la frase no aparece tal cual, el asistente la reconstruyó o la inventó.
- **¿Qué instrucción hace que el asistente diga «no lo sé» cuando el documento no tiene la respuesta?**
  Respuesta: Darle una salida explícita: «si el documento no contiene la respuesta, responde “El documento no lo dice” y no agregues nada más».
- **Quieres ayuda para redactar un correo de cobranza a un cliente con un asistente gratuito. ¿Cómo lo haces sin exponer sus datos?**
  Respuesta: Escribes el pedido sin el nombre, el documento ni el monto reales, con huecos como [NOMBRE] y [MONTO], y los completas tú después.
- **¿Qué diferencia hay entre el historial, la memoria y el uso para entrenamiento?**
  Respuesta: El historial es la lista de tus chats; la memoria son datos sueltos que el asistente guarda para usarlos en conversaciones nuevas; el entrenamiento es el uso de tus conversaciones para entrenar modelos futuros, que depende del plan y de tu configuración.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona por dentro el reconocimiento óptico de caracteres y por qué se equivoca más con escaneos torcidos o de baja resolución?
   Pista: busca «Tesseract OCR» y «binarización de imágenes».
2. ¿Cómo midió el artículo «Lost in the Middle» (2023) que los modelos aprovechan peor lo que está en el medio de un texto largo, y cuánto caía su precisión?
   Pista: busca el título del artículo y mira sus gráficos.
3. ¿Qué dice la ley de protección de datos personales de tu país sobre enviar datos de clientes a servicios en otros países?
   Pista: busca «transferencia internacional de datos personales» junto al nombre de tu país.
4. ¿Qué es una base de datos vectorial y qué productos del mercado se usan para guardar los vectores de un sistema RAG?
5. ¿Qué certificaciones de seguridad (como ISO/IEC 27001 o SOC 2) suelen exigir las empresas a un proveedor de IA, y qué garantizan?
   Pista: busca qué audita cada una.

### Para saber más

- [Generación aumentada por recuperación, en Wikipedia](https://es.wikipedia.org/wiki/Generaci%C3%B3n_aumentada_por_recuperaci%C3%B3n) · lectura
- [NotebookLM: un asistente que responde con tus fuentes](https://notebooklm.google/) · herramienta
- [Protección de datos: privacidad y datos personales](https://aaramirez.github.io/proteccion-de-datos/temario.html) · curso
