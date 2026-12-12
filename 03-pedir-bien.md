---
titulo: "Pedir bien: contexto, rol, ejemplos y formato"
curso: "IA generativa"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/ia-generativa/03-pedir-bien.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pedir bien: contexto, rol, ejemplos y formato

*La misma herramienta da respuestas genéricas o respuestas que puedes usar casi tal cual, y la diferencia está sobre todo en el pedido. Este capítulo arma un buen pedido pieza por pieza y enseña a corregir en la conversación en lugar de empezar de cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/03-pedir-bien.html.

Escribes «hazme el informe mensual de ventas» y el asistente te devuelve una página correcta y vacía: «Durante el presente mes, el área comercial ha desarrollado diversas actividades orientadas al cumplimiento de sus objetivos…». No hay ningún error, pero tampoco hay nada que puedas usar. No sabe de qué área hablas, quién lo va a leer, qué pasó este mes ni cómo se ven los informes en tu empresa.

En los dos capítulos anteriores viste qué hace bien la IA y cómo revisar lo que entrega. Este capítulo se ocupa del otro extremo: lo que tú le das. Un asistente es tan bueno como el pedido que recibe, y un buen pedido tiene cuatro piezas que se pueden aprender: contexto, rol, ejemplos y formato.

## Pedirle como a un colega nuevo

Al texto que le escribes a un asistente se le llama **instrucción** o **prompt** (*prompt*, en inglés «indicación» o «pie»). La habilidad de escribirlos bien tiene nombre propio, **ingeniería de instrucciones** (*prompt engineering*), aunque para el trabajo diario no hace falta nada de ingeniería: hace falta saber delegar.

> **Imagínalo así.** Imagina que llega un colega nuevo, muy capaz, que escribe excelente y aprende rápido, pero que hoy es su primer día. No conoce la empresa, no sabe quién es tu jefa, no estuvo en la reunión del lunes y no ha visto ningún informe anterior. Si le dices «hazme el informe», hará lo que pueda con lo que tiene. Si le dices para quién es, qué pasó este mes, cómo quieres que se vea y le muestras el del mes pasado, te entregará algo que se parece mucho a lo que necesitas. Un asistente de IA es ese colega, todos los días: cada conversación nueva es su primer día.

La analogía tiene una consecuencia práctica: casi todo lo que falta en una mala respuesta es algo que tú sabías y no dijiste. Antes de culpar a la herramienta, pregúntate qué le habrías explicado a una persona nueva.

*Diagrama: **Las piezas de un buen pedido.** En el centro, la tarea: lo que quieres que haga, con un verbo claro. Alrededor, las cuatro piezas que la convierten en un buen pedido: el **contexto** (quién eres, para quién es, para qué y con qué material), el **rol** (desde qué mirada debe trabajar), el **ejemplo** (cómo se ve un buen resultado) y el **formato** (estructura, extensión y tono). Debajo de cada pieza, la pregunta que responde.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/03-pedir-bien.html#03-diagrama-1))

Ninguna pieza es obligatoria y no hay que escribirlas en un orden fijo. Un pedido de una línea puede ser perfecto para una tarea simple («traduce esto al inglés»). Las piezas importan cuando la tarea depende de cosas que solo tú sabes.

## El contexto: quién eres, para quién es y para qué

El contexto es la pieza que más mejora una respuesta, porque es la que el modelo no puede adivinar. Cuatro preguntas lo cubren casi siempre:

- **Quién eres y dónde trabajas**: «soy analista del área comercial de una empresa de servicios con 300 clientes empresariales».
- **Para quién es el resultado**: la gerencia, tu equipo, un cliente molesto, alguien que no conoce el tema.
- **Para qué sirve**: decidir si se renueva una campaña, informar sin alarmar, pedir presupuesto.
- **Con qué material**: tus notas, las cifras, el acta, el correo anterior. Pégalo en el pedido.

La última pregunta conecta con el capítulo 2: si le das las cifras, no tiene que inventarlas. Un pedido con material propio es, al mismo tiempo, un pedido mejor y un pedido más seguro.

Por dentro, todo esto va a parar al mismo lugar: la **ventana de contexto** (*context window*), el espacio de texto que el modelo puede leer cada vez que responde. Ahí entran tu pedido, el material que pegas y lo que ya se dijo en la conversación. Lo que no está en la ventana, para el modelo no existe. Más contexto no siempre es mejor: si pegas cuarenta páginas para una pregunta sobre un párrafo, le haces buscar una aguja en un pajar. Da lo que hace falta para la tarea, no todo lo que tienes.

## El rol: «actúa como un analista de cobranzas»

Pedirle que adopte un **rol** (*role*) es decirle desde qué mirada trabajar: «actúa como un analista de cobranzas con experiencia en clientes empresariales», «eres un editor que corrige informes para la gerencia». El rol cambia el vocabulario, las prioridades y lo que el modelo considera importante. Un analista de cobranzas mira los días de mora y el riesgo; un editor mira la claridad y la extensión.

El rol tiene un límite que conviene tener claro: **no le da conocimientos que no tiene**. «Actúa como un abogado» no convierte al asistente en abogado ni hace que sus citas de leyes sean ciertas. Lo que hace es orientar el estilo y el criterio. Por eso el rol funciona mejor combinado con el contexto: «actúa como analista de cobranzas» más tus datos de cartera da mucho más que cualquiera de los dos por separado.

Los asistentes también tienen un rol que tú no escribiste. Antes de tu primer mensaje, la empresa que ofrece el servicio pone una **instrucción de sistema** (*system prompt*): un texto, invisible para ti, que define cómo se comporta el asistente, qué herramientas tiene, qué fecha es hoy y qué no debe hacer. Muchos asistentes te dejan agregar tus propias **instrucciones personalizadas** (*custom instructions*), que se suman a cada conversación: tu cargo, tu área, el tono que prefieres.

*Diagrama: **Lo que el modelo lee antes de responder.** De arriba abajo, en el orden en que se arma la ventana de contexto: la instrucción de sistema del fabricante (①), tus instrucciones personalizadas (②), los archivos o recuerdos que la aplicación agrega (③), la conversación hasta ahora (④) y tu pedido nuevo (⑤). Todo junto entra al modelo (⑥), que produce la respuesta (⑦). Lo que tú escribes es solo la última capa, pero es la que más controlas.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/03-pedir-bien.html#03-diagrama-2))

## Ejemplos: mostrar en lugar de describir

Describir un estilo con palabras es difícil: «breve pero completo, formal pero no rígido». Mostrarlo es fácil: pegas el informe del mes pasado y escribes «hazlo con este formato». A esta técnica se le llama **instrucción con pocos ejemplos** (*few-shot prompting*): le das uno, dos o tres ejemplos del resultado que quieres, y el modelo imita su forma. Pedir sin ejemplos se llama **sin ejemplos** (*zero-shot*).

> **Imagínalo así.** Es la diferencia entre explicarle a alguien cómo se llena un formulario y darle uno ya lleno. Con el formulario lleno, entiende de inmediato qué va en cada casilla, cuánto se escribe y en qué tono, sin que tengas que explicarlo.

Los ejemplos funcionan tan bien que tienen un riesgo: el modelo puede copiarlos demasiado. Si tu único ejemplo habla de la zona norte, la respuesta puede terminar hablando de la zona norte aunque no venga al caso. Tres consejos:

- Usa ejemplos **reales y buenos**: el modelo imita también los defectos.
- Si puedes, da **dos o tres ejemplos distintos**, para que imite la forma y no el contenido.
- **Marca qué es ejemplo y qué es tarea**, por ejemplo entre comillas o con una línea que diga «Ejemplo:» y otra que diga «Ahora, con estos datos:».

## El formato: tabla, viñetas, extensión y tono

El formato es la pieza que convierte una buena respuesta en una respuesta que puedes usar sin retrabajo. Pide explícitamente:

- **La estructura**: viñetas, tabla, párrafos, un correo con asunto, una lista numerada de pasos.
- **La extensión**: «máximo 120 palabras», «tres viñetas de una línea», «una página». Los modelos tienden a escribir de más si no los limitas.
- **El tono**: formal, cercano, neutro, directo. Mejor aún, para quién: «que lo entienda alguien de finanzas sin conocimientos técnicos».
- **Lo que no quieres**: «sin introducción», «sin recomendaciones», «sin emojis».

Hay formatos que tienen detrás una pequeña pieza de tecnología. Los asistentes escriben en **Markdown** (un formato de texto simple en el que `**así**` se ve en negrita y las líneas con `-` son viñetas), y por eso te muestran tablas y títulos. Si vas a llevar una tabla a una hoja de cálculo, pídela en **CSV** (*comma-separated values*, valores separados por comas), un formato de texto plano que cualquier hoja de cálculo abre. Y si el resultado lo va a leer otro programa, se puede pedir en **JSON** (*JavaScript Object Notation*), un formato de datos estructurados; ese uso se trata en el curso [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

> **Laboratorio interactivo: El mismo pedido mejorado en 4 pasos**
>
> Parte del pedido «Hazme el informe mensual de ventas». Activa una a una las piezas (contexto, rol, ejemplo y formato), en el orden que quieras, y mira cómo cambian el pedido, la respuesta y los medidores. Prueba también a quitar el contexto con todo lo demás activado.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/03-pedir-bien.html#03-lab-1

El laboratorio muestra que cada pieza arregla un problema distinto. Sin contexto, la respuesta es genérica y tiende a rellenar con cifras inventadas; con contexto, usa tus datos. El rol mete criterio: causas y una recomendación. El ejemplo trae el estilo de la casa, y el formato lo deja listo para pegar. Ninguna pieza sustituye a las otras, y la más importante, con diferencia, es el contexto.

### Práctica (en el navegador): Cuatro versiones del mismo pedido

Abre cualquier asistente de IA gratuito (cualquiera sirve) y prepara un bloc de notas al lado. Vas a enviar cuatro pedidos, **cada uno en una conversación nueva**, para que no se contaminen entre sí.

1. Envía: «Escribe el informe mensual de ventas de mi área».
2. Envía el mismo pedido agregando el contexto: «Soy analista comercial. El informe es para la gerencia, que decide si mantiene la campaña de abril. Datos: 1.180 unidades vendidas (5 % menos que el mes anterior), un proveedor se retrasó dos semanas, faltan dos vendedores en la zona norte, el cliente más grande renovó su contrato».
3. Agrega al anterior el rol y el formato: «Actúa como un analista comercial con experiencia. Formato: una tabla con dato, variación y causa, y debajo tres viñetas con una recomendación. Máximo 150 palabras».
4. Agrega al anterior un ejemplo: «Usa este estilo para cada fila: “Ventas: 1.240 unidades (−2 %). Causa: menor demanda estacional”».
5. Pon las cuatro respuestas una al lado de la otra.

**Qué observar:** la primera respuesta es genérica y puede traer cifras que no le diste. La segunda ya usa tus datos, pero su forma es imprevisible. La tercera tiene criterio y estructura, y la cuarta se parece a un informe de tu área. Fíjate también en si alguna versión agregó una cifra que no estaba en tus datos: si pasa, el contexto no basta y conviene decir «usa solo estos datos».

## Iterar: corregir en la conversación

La primera respuesta casi nunca es la definitiva, y no tiene por qué serlo. Una de las ventajas de un asistente es que puedes **iterar** (*iterate*): pedir ajustes sobre lo que ya escribió, en la misma conversación, como harías con un colega. «Más corto», «quita la segunda viñeta», «el tono es demasiado alarmista», «agrega una línea sobre el cliente que renovó».

*Diagrama: **El ciclo de un buen pedido.** Empieza arriba a la izquierda: pides (①), lees con criterio (②) y decides. Si falta algo, corriges en la misma conversación (③) y vuelves a leer. Si la conversación se desvió, empiezas una nueva con un pedido mejor (④). Cuando el resultado sirve, guardas el pedido que funcionó (⑤) para la próxima vez. La flecha de abajo es la que más se olvida.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/03-pedir-bien.html#03-diagrama-3))

Iterar bien tiene algunas reglas:

- **Corrige lo concreto**: «el segundo párrafo repite el primero» funciona mejor que «no me gusta».
- **Pide que te pregunte**: si la tarea es compleja, termina el pedido con «antes de empezar, hazme las preguntas que necesites». El asistente te dirá qué le falta, y muchas veces descubres algo que no habías pensado.
- **Edita en lugar de agregar**: muchos asistentes permiten editar tu mensaje anterior o **regenerar** (*regenerate*) la respuesta. Si el problema era tu pedido, edítalo: así la conversación no arrastra la versión mala.
- **Sabe cuándo empezar de cero**: una conversación muy larga, llena de correcciones contradictorias, se vuelve difícil de seguir hasta para el modelo. Si llevas diez ajustes y sigue sin salir, abre una conversación nueva con un pedido que incluya todo lo que aprendiste.

### Práctica (en el navegador): Que el asistente te pregunte primero

Vas a comprobar qué pasa cuando le pides al asistente que pregunte antes de responder. Usa cualquier asistente gratuito.

1. En una conversación nueva, envía: «Necesito preparar una presentación para explicarle a mi equipo un cambio en el proceso de aprobación de compras. Antes de empezar, hazme las preguntas que necesites para hacerla bien. No escribas nada todavía».
2. Responde sus preguntas con datos inventados pero coherentes (cuántas personas, qué cambia, desde cuándo).
3. Pídele el esquema de la presentación.
4. Corrige dos cosas concretas del esquema en la misma conversación, por ejemplo «la diapositiva 3 sobra» y «agrega una con preguntas frecuentes».

**Qué observar:** las preguntas que hace el asistente son, casi siempre, el contexto que te faltó dar. Anótalas: son una lista de comprobación para tus próximos pedidos sobre presentaciones. Observa también si las correcciones del paso 4 se aplican sin que tengas que repetir todo el pedido.

## Tu biblioteca de pedidos

Cuando un pedido funciona, guárdalo. La segunda vez que prepares el informe mensual no tendrás que pensar de nuevo en el contexto, el rol, el ejemplo y el formato: solo cambiarás los datos. Así se arma una **biblioteca de pedidos** (*prompt library*), una colección de plantillas que funcionaron, con huecos marcados para lo que cambia cada vez.

Una buena plantilla tiene:

- Un **nombre** que diga para qué sirve: «Informe mensual para gerencia».
- El pedido completo, con los huecos entre corchetes: `[pega aquí los datos del mes]`.
- Una **nota de uso**: con qué asistente se probó, qué revisar en la respuesta, cuándo se actualizó.

Dónde guardarla depende de tus herramientas: un documento compartido del equipo, tus notas personales o las funciones de los propios asistentes. Varios asistentes del mercado permiten guardar instrucciones reutilizables, como los proyectos de ChatGPT y de Claude o las Gems de Gemini (el capítulo 4 cuenta cómo funcionan los proyectos con archivos). Sea donde sea, trata la biblioteca como un documento vivo: si un pedido deja de funcionar bien, porque cambió el modelo o cambió tu área, se actualiza.

Una biblioteca compartida por el equipo vale más que la suma de las personales: el pedido que afinó una persona le ahorra el trabajo a todas. Cómo hacerlo en un equipo es tema del capítulo 10.

> **Laboratorio interactivo: Arma un pedido con bloques**
>
> Elige para quién es, qué quieres, cómo lo quieres y con qué ejemplo. Escribe tus datos si quieres. Abajo verás el pedido completo, listo para copiar, y una revisión de qué piezas tiene y cuáles le faltan.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/03-pedir-bien.html#03-lab-2

> **En la práctica.** **La biblioteca de un área de atención al cliente.** Un equipo de atención guarda en un documento compartido unos veinte pedidos: respuesta a un reclamo por facturación, explicación de un cargo, disculpa por una falla de servicio, resumen de un caso para escalarlo. Cada pedido tiene el rol («agente de atención con experiencia, cordial y concreto»), el formato (máximo cinco líneas, sin tecnicismos, cerrar con el siguiente paso) y un ejemplo de una buena respuesta escrita por la supervisora. El agente pega el reclamo y los datos del sistema en los huecos. Las respuestas salen más parejas entre agentes, y cuando la supervisora mejora un pedido, mejora el trabajo de todos.

## Pedidos para copiar

### Prompt para la IA: El pedido completo (plantilla)

```
Actúa como [rol: por ejemplo, analista comercial con experiencia].
Contexto: soy [tu cargo] en [tipo de empresa o área]. Esto es para [quién lo lee], que lo usará para [para qué].
Tarea: [qué quieres, con un verbo: redacta, resume, compara, propone].
Material: usa solo estos datos y no agregues cifras:
[pega aquí tus datos]
Ejemplo del estilo que quiero:
[pega aquí un ejemplo]
Formato: [estructura], máximo [N] palabras, tono [tono].
```

### Prompt para la IA: Hazme preguntas primero

```
Quiero que me ayudes con esta tarea: [describe la tarea en una o dos frases]. Antes de empezar, hazme entre tres y cinco preguntas sobre lo que necesitas saber para hacerlo bien. No escribas nada hasta que te responda.
```

### Prompt para la IA: Mejora mi pedido

```
Este es un pedido que le voy a hacer a un asistente de IA. Revísalo como un experto en instrucciones: dime qué contexto, rol, ejemplo o formato le falta, y propón una versión mejorada con huecos entre corchetes para lo que solo yo sé.
[pega aquí tu pedido]
```

## Lo que te llevas

Un buen pedido tiene contexto, un rol, un ejemplo y un formato. El contexto es el que más pesa, porque es lo único que el modelo no puede adivinar. Pide como le pedirías a un colega capaz en su primer día, corrige en la conversación en lugar de empezar de cero y guarda lo que funciona.

### Pruébate

- **¿Por qué el contexto suele ser la pieza que más mejora una respuesta?**
  Respuesta: Porque es lo que el modelo no puede adivinar: quién eres, para quién es, para qué y con qué datos. Además, si le das el material, no tiene que inventarlo.
- **«Actúa como un abogado.» ¿Qué cambia ese rol y qué no cambia?**
  Respuesta: Cambia el vocabulario, las prioridades y el criterio con que redacta. No le da conocimientos que no tiene ni hace ciertas sus citas de leyes.
- **¿Qué es una instrucción con pocos ejemplos y qué riesgo tiene?**
  Respuesta: Es un pedido que incluye uno o varios ejemplos del resultado esperado para que el modelo imite su forma. El riesgo es que copie también el contenido del ejemplo; se reduce con dos o tres ejemplos distintos y marcando qué es ejemplo y qué es tarea.
- **Necesitas pegar una tabla de la respuesta en tu hoja de cálculo. ¿Qué formato pides?**
  Respuesta: CSV, valores separados por comas, que cualquier hoja de cálculo abre directamente.
- **Llevas diez correcciones en la misma conversación y el resultado sigue sin servir. ¿Qué haces?**
  Respuesta: Empiezas una conversación nueva con un pedido que incluya todo lo que aprendiste, en lugar de seguir acumulando correcciones contradictorias.
- **¿Qué es la instrucción de sistema?**
  Respuesta: El texto que la empresa del asistente pone antes de tu primer mensaje, invisible para ti, que define cómo se comporta, qué herramientas tiene y qué no debe hacer.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la técnica de «cadena de pensamiento» (*chain of thought*) y por qué pedirle a un modelo que «piense paso a paso» mejoraba sus respuestas en ciertos problemas?
   Pista: busca el artículo de 2022 de Wei y otros sobre *chain-of-thought prompting*.
2. ¿Por qué algunas guías de los fabricantes recomiendan separar las partes de un pedido con etiquetas como `<datos>` y `</datos>`?
   Pista: busca las guías de instrucciones de los fabricantes de modelos.
3. ¿Qué es la «inyección de instrucciones» (*prompt injection*) y por qué un documento que pegas en un pedido podría cambiar el comportamiento del asistente?
4. ¿Se han filtrado instrucciones de sistema de asistentes conocidos? Busca qué revelaron sobre cómo se configuran estos productos.
5. ¿Quién creó el formato Markdown, en qué año y para qué?
   Pista: busca a John Gruber.

### Para saber más

- [Ingeniería de instrucciones, en Wikipedia](https://es.wikipedia.org/wiki/Ingenier%C3%ADa_de_instrucciones) · lectura
- [Guía de instrucciones de Google para Gemini (en inglés)](https://ai.google.dev/gemini-api/docs/prompting-strategies) · guía
- [Guía de instrucciones de Anthropic para Claude (en inglés)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) · guía
