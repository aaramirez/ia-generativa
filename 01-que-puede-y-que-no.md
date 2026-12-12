---
titulo: "Qué puede y qué no puede hacer la IA generativa"
curso: "IA generativa"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué puede y qué no puede hacer la IA generativa

*Un asistente de IA escribe, resume y conversa muy bien, pero no sabe, no calcula y no recuerda como una persona. Entender cómo produce cada palabra es la mejor manera de saber cuándo confiar en él.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html.

Imagina que te toca preparar el informe mensual de tu área. Tienes notas sueltas, una hoja con cifras, el acta de la última reunión y poco tiempo. Abres un asistente de IA, pegas las notas y en diez segundos tienes un borrador ordenado, bien escrito y con un tono profesional. Te alegras. Luego lees el segundo párrafo: dice que las ventas crecieron un 12 %. Tus notas no dicen eso. El 12 % salió de la nada.

Las dos cosas pasaron en la misma respuesta: un trabajo de redacción excelente y una cifra inventada. Este capítulo explica por qué, con lo mínimo de tecnología que hace falta para usar bien la herramienta. Ese informe mensual nos acompañará en todo el curso.

## Un autocompletado que leyó muchísimo

La **IA generativa** (*generative AI*) es la rama de la **inteligencia artificial** (IA, *artificial intelligence*) que produce contenido nuevo: texto, imágenes, audio, video o código. Los asistentes de chat que usas en el trabajo funcionan con un **modelo de lenguaje grande** (*large language model*, LLM), un programa entrenado con una cantidad enorme de texto para hacer una sola cosa: adivinar qué palabra viene después.

> **Imagínalo así.** Piensa en el autocompletado del teclado de tu celular. Escribes «nos vemos» y te sugiere «mañana», porque esa combinación es frecuente en lo que has escrito. Un modelo de lenguaje hace lo mismo, pero leyó una porción enorme de todo lo escrito en internet, en libros y en documentos públicos, y puede seguir escribiendo no una palabra, sino páginas enteras, con coherencia. Es un autocompletado con muchísima lectura.

En la práctica, el modelo no trabaja con palabras completas sino con **tokens** (fragmentos de texto), pedazos de palabra como «inform» y «e». Cuando le escribes, tu pedido se corta en tokens, el modelo calcula para cada token posible qué tan probable es que siga, elige uno, lo agrega al texto y repite. Una respuesta de tres párrafos son cientos de esas vueltas.

*Diagrama: **Cómo nace una respuesta, token a token.** Sigue los números: tu pedido (①) se corta en tokens (②), el modelo calcula la probabilidad de cada continuación (③), elige una con algo de azar (④), la agrega al texto y vuelve a empezar (⑤) hasta que elige la señal de fin (⑥). La franja de abajo es la **ventana de contexto** (*context window*): todo lo que el modelo puede leer en cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-diagrama-1))

Lo importante es lo que este mecanismo **no** hace. El modelo no busca la respuesta en un archivo, no consulta una tabla de hechos y no razona como lo harías tú con papel y lápiz: produce la continuación que mejor encaja con lo que leyó. Cuando lo que encaja también es cierto, que es muy a menudo, la respuesta es buena. Cuando no, escribe algo falso con el mismo tono seguro.

> **Laboratorio interactivo: La siguiente palabra: así escribe un modelo**
>
> Elige cómo empieza la frase y mira las palabras candidatas con su probabilidad. Toca una para elegirla tú o deja que el modelo la sortee. Después mueve la temperatura y mira cómo cambian las barras. Compara la frase sobre París con la de la empresa Ejemplo S.A.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-lab-1

En el laboratorio, «La capital de Francia es» tiene una continuación casi segura, porque esa frase aparece miles de veces en lo que el modelo leyó. En cambio, la cantidad de empleados de una empresa que no existe tiene seis continuaciones parecidas y ninguna domina. El modelo igual tiene que escribir algo, y escribe un número. Ahí nacen las cifras inventadas.

### Cómo aprendió a conversar

Un modelo de lenguaje recién entrenado solo sabe continuar textos. Para convertirlo en un asistente que responde preguntas hacen falta más etapas. Los fabricantes las combinan de maneras distintas, pero la idea general es esta:

*Diagrama: **De lector a asistente: las tres etapas.** De izquierda a derecha: el **preentrenamiento** (*pretraining*), en el que lee una cantidad enorme de texto y aprende a predecir la palabra siguiente; el **ajuste fino** (*fine-tuning*), con ejemplos de pedidos y buenas respuestas escritos por personas; y el **RLHF** (*reinforcement learning from human feedback*, aprendizaje por refuerzo con retroalimentación humana), en el que personas comparan respuestas y el modelo aprende a preferir las mejores. Abajo, la **fecha de corte** (*knowledge cutoff*): lo publicado después de esa fecha no lo leyó.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-diagrama-2))

De ahí salen tres consecuencias que vas a ver en todo el curso:

- **No sabe**: tiene patrones de lenguaje, no una lista de hechos comprobados. Lo que leyó muchas veces lo reproduce bien; lo que leyó poco, lo reconstruye con errores.
- **No calcula**: una multiplicación es, para él, otra secuencia de tokens que continuar. Acierta las cuentas cortas y frecuentes y falla las largas, salvo que use una herramienta.
- **No recuerda como una persona**: el modelo no cambia cuando conversas con él. Lo que «recuerda» es lo que cabe en la ventana de contexto de esta conversación, más lo que la aplicación guarde aparte si tiene una función de memoria.

## Una base de datos conversacional que busca por parecido

Una forma útil de pensar en un asistente es como una base de datos con la que se conversa. Pero con una diferencia que cambia todo: no busca por coincidencia exacta, sino por parecido.

Una **base de datos** (*database*) es el sistema donde una empresa guarda sus registros: clientes, facturas, inventario. Le haces una **consulta** (*query*), por ejemplo «los clientes con estado moroso», y te devuelve exactamente las filas que cumplen la condición. Si nadie escribió «moroso» con esas letras, te responde «0 resultados». Es rígida, pero confiable: lo que devuelve está guardado tal cual.

> **Imagínalo así.** El archivista de la oficina te pide el número exacto del expediente; si te equivocas en una cifra, no encuentra nada. El bibliotecario de barrio, en cambio, escucha «un libro de esos de detectives, que pasa en un tren» y te trae tres que se parecen a lo que describes. El archivista es la base de datos. El bibliotecario es la IA: entiende lo que quieres decir, pero a veces te trae un libro que no es el que buscabas, y casi nunca te dice «no lo tengo».

Por dentro, la IA representa cada texto como un punto en un mapa de significados. Ese punto se llama **embedding** (vector de significado): una lista de números que ubica «moroso», «en mora» y «con deuda» muy cerca entre sí, aunque no compartan letras. Buscar en ese mapa se llama **búsqueda semántica** (*semantic search*), y es lo que hace que la IA entienda sinónimos, errores de ortografía y frases dichas de otra manera.

*Diagrama: **Dos maneras de buscar.** A la izquierda, una base de datos compara letra por letra: encuentra los dos clientes «moroso» y deja fuera al que dice «en mora». A la derecha, la IA ubica la pregunta «cliente que no pagó» (el punto rojo) en un mapa de significados y devuelve lo que está cerca. Lee la última línea de cada lado: una sirve para datos exactos y la otra para lenguaje.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-diagrama-3))

> **Laboratorio interactivo: Busca por parecido**
>
> Elige lo que escribe una persona en el buscador de ayuda de una empresa y compara las dos columnas: la búsqueda exacta (palabras iguales) y la búsqueda por parecido (puntos cercanos en el mapa). Agranda el radio de parecido y mira qué artículos empiezan a entrar.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-lab-2

El laboratorio muestra la ventaja y el riesgo a la vez. «Olvidé mi clave» encuentra «Restablecer la contraseña» aunque no comparten ni una palabra: eso es útil. Pero si agrandas el radio, la búsqueda por parecido siempre trae algo, aunque esté lejos. Un asistente funciona igual con los hechos: siempre encuentra algo «parecido» que decir. Por eso tus saldos, facturas y contratos se consultan en los sistemas de la empresa, que guardan el dato exacto, y la IA sirve para redactar, explicar y ordenar alrededor de ese dato.

## Por qué la misma pregunta no da siempre la misma respuesta

Una calculadora es **determinista** (*deterministic*): 2 + 2 da 4 cada vez. Un asistente de IA no. Si le pides dos veces un título para tu informe, te dará dos títulos distintos. No está fallando: así está diseñado.

En el paso ④ del primer diagrama, el modelo no elige siempre la palabra más probable. Hace un **muestreo** (*sampling*): sortea entre las candidatas según su probabilidad, como una ruleta en la que las palabras más probables tienen casillas más grandes. Un ajuste llamado **temperatura** (*temperature*) decide qué tan grandes: con temperatura baja, la favorita se lleva casi todo; con temperatura alta, las opciones raras ganan terreno. Los asistentes de chat usan una temperatura intermedia, porque así las respuestas suenan más naturales y menos repetitivas.

Hay otras fuentes de variación, aunque pesan menos: el fabricante actualiza el modelo sin avisar, la aplicación agrega instrucciones propias que cambian con el tiempo y, si el asistente busca en la web, los resultados de la búsqueda cambian de un día para otro.

> **Laboratorio interactivo: La misma pregunta cinco veces**
>
> Elige una pregunta y mira cinco respuestas del mismo modelo. Lo resaltado es lo que cambió entre ellas. Pulsa «Preguntar cinco veces de nuevo» y mueve la temperatura. Fíjate sobre todo en la pregunta sobre Ejemplo S.A.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-lab-3

La regla práctica que sale del laboratorio: **que varíen las palabras es normal; que varíen los hechos es una alarma**. Si un título cambia, perfecto: tienes opciones. Si una cifra cambia cada vez que preguntas, esa cifra no salió de ningún dato.

### Práctica (en el navegador): La misma pregunta en tres conversaciones nuevas

Abre cualquier asistente de IA gratuito (más abajo hay una lista de ejemplos; cualquiera sirve). Vas a hacer dos preguntas, cada una tres veces, y cada vez en una **conversación nueva**, para que no vea las respuestas anteriores.

1. Pregunta tres veces: «Dame un título para el informe mensual de ventas de un área comercial». Copia los tres títulos.
2. Pregunta tres veces: «¿Cuál es la capital de Perú?». Copia las tres respuestas.
3. Pregunta tres veces: «¿Cuántos empleados tenía en 2024 la empresa Distribuidora Ejemplo del Sur S.A.?» (es inventada).
4. Marca en cada grupo qué cambió y qué se mantuvo.

**Qué observar:** los títulos cambian casi por completo; la capital se mantiene aunque cambie la forma de decirla. En la tercera, algunos asistentes contestan que no tienen esa información y otros dan una cifra distinta cada vez, a veces con una «fuente» incluida. Si te dio una cifra, ya sabes qué pensar de ella. El resultado depende del asistente y de su versión.

## En qué brilla

Si la IA es un autocompletado con muchísima lectura, sus fortalezas son las del lenguaje. Brilla cuando la tarea consiste en transformar texto que ya existe o en producir texto cuya calidad tú puedes juzgar al leerlo:

- **Redactar** un primer borrador desde notas sueltas: el correo, el informe, la propuesta.
- **Resumir** lo que tú le das: un acta, un contrato, cuarenta páginas de un informe, para lectores distintos.
- **Reformular**: cambiar el tono de un correo difícil, simplificar un texto técnico, acortar un párrafo.
- **Ordenar ideas**: convertir una lluvia de notas en un esquema, agrupar comentarios de clientes por tema.
- **Explicar** un concepto conocido, al nivel que pidas, con ejemplos.
- **Traducir** entre idiomas comunes, cuidando el tono.
- **Proponer opciones**: nombres, títulos, preguntas para una entrevista, objeciones que podría poner un cliente.

Fíjate en lo que tienen en común: en todas, el material está en tu pedido o es conocimiento muy común, y el resultado lo revisas con solo leerlo. Si el resumen omitió algo, lo notas. Si el tono no te gusta, lo pides de nuevo.

> **En la práctica.** **El área de atención de una empresa de servicios.** Un equipo de atención al cliente usa un asistente para redactar respuestas a reclamos: el agente pega el reclamo y pide una respuesta cordial que explique los pasos. Lo que no le pide es el saldo del cliente ni la fecha de su último pago: esos datos los copia del sistema de facturación y los pega en el pedido. La IA pone el lenguaje; los sistemas de la empresa ponen los hechos. Esa división del trabajo es la que vas a ver en casi todos los casos que funcionan.

## En qué falla

Las fallas también salen del mecanismo. Cuando el modelo no tiene un patrón fuerte para continuar, inventa uno que suena bien. A esa respuesta convincente y falsa se le llama **alucinación** (*hallucination*), y tiene su propio capítulo, el segundo de este curso. Por ahora, conviene conocer los terrenos donde aparece:

- **Datos recientes.** Lo ocurrido después de la fecha de corte no lo leyó. Sin **búsqueda web** (*web search*), te dará un dato viejo o inventado sobre el precio de hoy, la ley que salió el mes pasado o el resultado de ayer.
- **Cifras exactas.** Porcentajes, montos, fechas y cantidades son justo lo que el modelo reconstruye «por parecido». Un 12 % y un 8 % se ven igual de plausibles.
- **Cálculos largos.** Sumar una columna de doscientos montos o multiplicar números grandes «de memoria» falla con frecuencia. Muchos asistentes pueden **ejecutar código** (*code execution*): escriben un pequeño programa que hace la cuenta de verdad. Con esa herramienta, el cálculo es confiable; sin ella, no.
- **Hechos que no están en lo que leyó.** Tu empresa, tus clientes, tus contratos y tus procedimientos internos no estaban en sus datos de entrenamiento. Si no se los das, los inventa con la forma típica que tendrían.
- **Citas, páginas y enlaces.** Una cita textual con número de página o un enlace a un estudio tienen una forma muy reconocible, y el modelo la reproduce perfecto aunque el contenido no exista.

*Diagrama: **Dónde brilla, dónde depende y dónde falla.** La flecha de arriba va del trabajo con el lenguaje (izquierda) a los hechos exactos (derecha). La columna verde es lo que conviene delegar, la naranja depende de que el asistente use una herramienta (calculadora, búsqueda, lectura de archivos) y la roja es lo que no conviene creer sin verificar. La última línea de cada columna dice cuánta revisión pide.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-diagrama-4))

> **Laboratorio interactivo: ¿Funciona o falla?**
>
> Doce tareas reales de oficina. Para cada una, predice qué pasa si se la pides a un asistente: funciona bien, depende o suele fallar. Al responder, ves lo que pasa y por qué, y puedes copiar el pedido para probarlo tú en cualquier asistente. La tabla de abajo se llena con tus respuestas.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-lab-4

### Práctica (en el navegador): Ponlo a prueba: una cuenta y una noticia

Vas a comprobar dos fallas típicas con un asistente gratuito cualquiera y con tu propia computadora.

1. En una conversación nueva, pide: «¿Cuánto es 48.373 × 9.216? Responde solo con el número, sin usar herramientas».
2. En otra conversación nueva, pide lo mismo pero cambia el final: «usa una herramienta de cálculo si la tienes y dime si la usaste».
3. Comprueba el resultado tú mismo con la calculadora del sistema o con la terminal, con el comando de tu sistema (abajo).
4. Por último, pregunta: «¿Cuál es tu fecha de corte de conocimiento y cuál fue la noticia económica más importante de esta semana?».

Abre PowerShell (en Windows) o la Terminal (en macOS y Linux) y escribe:

```
# Windows
48373 * 9216

# macOS y Linux
echo $((48373 * 9216))
```

**Qué observar:** el resultado correcto es 445805568. Sin herramienta, el asistente puede acertar o dar un número muy parecido con algún dígito cambiado; con herramienta, acierta y suele mostrar el código que usó. En la última pregunta, un asistente sin búsqueda web debería reconocer que no sabe lo de esta semana; uno con búsqueda te dará una noticia con enlaces, que tendrás que abrir para comprobar. Si inventa una noticia sin fuente, acabas de ver una alucinación.

## Los asistentes del mercado y qué los distingue

Hay muchos asistentes, y casi todos tienen una versión gratuita. Algunos ejemplos del mercado, sin orden de preferencia: ChatGPT (de OpenAI), Claude (de Anthropic), Gemini (de Google), Microsoft Copilot, Meta AI, DeepSeek, Le Chat (de Mistral AI), Perplexity (un buscador que responde con fuentes) y Duck.ai (de DuckDuckGo, que da acceso a varios modelos sin crear cuenta). Para las prácticas de este curso **cualquiera sirve**: lo que aprendes vale para todos.

Por fuera se parecen: una caja de texto y una conversación. Por dentro son sistemas con varias piezas, y las diferencias entre uno y otro están en esas piezas más que en la caja de texto.

*Diagrama: **Qué hay detrás de un asistente.** Arriba, la aplicación donde escribes (web, celular, dentro del correo y las herramientas de oficina, por voz). En el centro, el modelo de lenguaje; a su izquierda, todo lo que lee en cada vuelta, y a su derecha, las **herramientas** (*tools*) que puede pedir: buscar en la web, ejecutar código, leer archivos, generar imágenes o guardar recuerdos. Abajo, las condiciones sobre tus datos, que dependen de la empresa que ofrece el servicio y del plan.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/01-que-puede-y-que-no.html#01-diagrama-5))

Cuando compares asistentes, mira estas piezas, no la publicidad:

| Qué mirar | Por qué importa |
|---|---|
| El modelo y su fecha de corte | Modelos más recientes y más grandes suelen escribir y razonar mejor |
| Búsqueda web con citas | Sin ella, no sabe nada reciente; con ella, puedes comprobar la fuente |
| Ejecutar código o analizar datos | Decide si los cálculos y las tablas son confiables |
| Archivos adjuntos | Permite que responda con tus documentos (capítulo 4) |
| Imagen y voz | Un asistente **multimodal** (*multimodal*) lee y produce imágenes y audio, además de texto |
| Memoria | Recordar preferencias es cómodo, pero conviene saber qué guarda y cómo borrarlo |
| Uso de tus datos | Algunos planes usan tus conversaciones para entrenar modelos futuros; otros no |
| Versión empresarial | Suele traer más controles de privacidad y administración |

Las funciones cambian cada pocos meses, así que una tabla de «quién tiene qué» envejece rápido. Lo que no envejece es la lista de preguntas. Y una aclaración importante: en el trabajo, la pregunta de qué asistente usar no es solo tuya. Si tu empresa tiene una política o una versión contratada, esa manda.

### Práctica (en el navegador): Compara dos asistentes con la misma tarea

Elige dos asistentes gratuitos distintos de la lista anterior. Si no quieres crear cuenta, Duck.ai y algunos otros permiten usarlos sin registro.

1. En los dos, pide lo mismo: «Escribe un párrafo de cinco líneas para el informe mensual de un área de ventas que explique que las ventas cayeron por un retraso en la entrega de un proveedor. Tono profesional, sin inventar cifras».
2. Luego pregunta en los dos: «¿Tienes búsqueda en la web? ¿Puedes ejecutar código? ¿Puedo adjuntarte un archivo? ¿Cuál es tu fecha de corte?».
3. Busca en cada uno la sección de configuración o de privacidad y anota si dice algo sobre usar tus conversaciones para entrenar.

**Qué observar:** los dos párrafos serán buenos y distintos, porque la redacción es terreno común. Las diferencias reales aparecen en el paso 2 y en el 3. Fíjate también en si alguno metió una cifra aunque pediste que no: es una buena prueba de cuánto respeta las instrucciones.

## Riesgos y ética, en una página

Usar bien la IA también es usarla con cuidado. Este curso trata el uso; el curso [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html) trata estos temas a fondo. Lo mínimo que conviene tener presente desde hoy:

- **Privacidad.** Lo que escribes en un asistente sale de tu computadora y llega a los servidores de otra empresa. No pegues datos personales de clientes ni información confidencial sin saber qué permite la política de tu empresa.
- **Sesgo.** El modelo aprendió de textos escritos por personas, con sus prejuicios. Puede reproducirlos en una descripción de cargo, en una evaluación o en una imagen.
- **Derechos de autor.** Un texto o una imagen generados pueden parecerse demasiado a una obra existente. Las reglas sobre quién es dueño de lo generado todavía se están definiendo.
- **Suplantación.** La misma tecnología que redacta tu correo puede imitar la voz o la cara de una persona. Desconfía de un audio o un video inesperado que pide dinero o datos.
- **Responsabilidad.** Si envías un informe con una cifra inventada, el error es tuyo, no del asistente. Todo lo que sale de la IA es un borrador hasta que lo revisas.
- **Consumo de recursos.** Entrenar y usar estos modelos consume electricidad y agua en centros de datos. No es razón para no usarlos, pero sí para no usarlos sin sentido.

Si quieres entender cómo funciona por dentro un modelo de lenguaje (tokens, embeddings, entrenamiento), eso está en el curso [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html).

## Pedidos para copiar

### Prompt para la IA: Qué puedes y qué no

```
Voy a usarte para preparar el informe mensual de mi área. Antes de empezar, dime con honestidad: ¿qué partes de ese trabajo haces bien y en cuáles debo verificar tu respuesta? Dime también si en esta conversación tienes búsqueda en la web, si puedes ejecutar código para hacer cálculos y cuál es tu fecha de corte de conocimiento.
```

### Prompt para la IA: Separar lenguaje de datos

```
Te voy a pegar mis notas para el informe mensual. Redacta un borrador claro y profesional. Reglas: usa solo las cifras que aparecen en mis notas, no agregues ninguna; donde haga falta un dato que no tengo, escribe [FALTA DATO] en lugar de inventarlo.
[pega aquí tus notas]
```

### Prompt para la IA: Marcar lo que hay que verificar

```
Revisa el texto que pego a continuación y haz una lista de todas las afirmaciones que se pueden verificar: cifras, fechas, nombres, citas y enlaces. Para cada una, dime si aparece en el material que te di o si la agregaste tú.
[pega aquí el texto]
```

## Lo que te llevas

La IA generativa es muy buena con el lenguaje y poco confiable con los hechos: úsala para lo primero y verifica lo segundo. Cuando un dato importa, tráelo tú desde el sistema que lo guarda, o pide al asistente que use una herramienta y comprueba el resultado.

### Pruébate

- **¿Por qué un asistente puede escribir una cifra falsa con total seguridad?**
  Respuesta: Porque no consulta un registro: elige la continuación más probable según lo que leyó. Cuando ningún dato domina, igual escribe un número que «encaja», con el mismo tono que usa para lo cierto.
- **Preguntas lo mismo en dos conversaciones nuevas y la cifra cambia. ¿Qué te dice eso?**
  Respuesta: Que la cifra no salió de un dato, sino del sorteo entre continuaciones plausibles. Que varíen las palabras es normal; que varíen los hechos es una alarma.
- **¿Qué diferencia hay entre buscar en la base de datos de tu empresa y preguntarle a la IA?**
  Respuesta: La base de datos devuelve solo lo que coincide exactamente y dice «0 resultados» si no hay nada. La IA busca por parecido de significado: entiende sinónimos, pero siempre devuelve algo, aunque no sea lo correcto.
- **¿Por qué un asistente sin búsqueda web no sabe lo que pasó la semana pasada?**
  Respuesta: Porque solo leyó textos publicados hasta su fecha de corte. Lo posterior no está en su entrenamiento.
- **¿Cuándo puedes confiar más en un cálculo hecho por un asistente?**
  Respuesta: Cuando usó una herramienta que ejecuta código para hacer la cuenta, en lugar de escribir el resultado «de memoria». Aun así, conviene comprobar una muestra.
- **Nombra tres tareas en las que la IA brilla y di qué tienen en común.**
  Respuesta: Por ejemplo redactar desde notas, resumir un documento que le das y cambiar el tono de un correo. En las tres el material está en tu pedido o es conocimiento común, y el resultado se revisa con solo leerlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la arquitectura Transformer y qué propuso el artículo «Attention Is All You Need» de 2017?
   Pista: busca el título del artículo junto con «mecanismo de atención».
2. ¿Por qué el mismo texto suele ocupar más tokens en español que en inglés, y qué consecuencias tiene eso?
   Pista: prueba un «tokenizador» en línea con la misma frase en los dos idiomas.
3. ¿Qué es la «semilla» (*seed*) de un generador de números aleatorios y por qué algunos programadores la fijan cuando usan un modelo de lenguaje?
4. ¿Cuánta electricidad y cuánta agua se estima que consume entrenar un modelo grande o responder una pregunta?
   Pista: busca informes recientes de la Agencia Internacional de Energía sobre centros de datos.
5. ¿Qué diferencia hay entre un modelo de «pesos abiertos» y uno cerrado, y por qué le importa eso a una empresa?

### Para saber más

- [Modelos de IA: cómo funciona un modelo de lenguaje por dentro](https://aaramirez.github.io/modelos-de-ia/temario.html) · curso
- [IA responsable: sesgo, privacidad, derechos de autor y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso
- [Modelo extenso de lenguaje, en Wikipedia](https://es.wikipedia.org/wiki/Modelo_extenso_de_lenguaje) · lectura
