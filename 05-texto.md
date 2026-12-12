---
titulo: "Texto: redactar, resumir, traducir y revisar"
curso: "IA generativa"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/ia-generativa/05-texto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Texto: redactar, resumir, traducir y revisar

*El texto es el terreno natural de la IA generativa: correos, informes, actas y presentaciones salen en segundos. El truco está en usarla como primer borrador y como revisora, sin entregarle el criterio ni la última palabra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/05-texto.html.

Llegó el día de escribir el informe mensual. Tienes las notas de las últimas cuatro semanas, el acta de la reunión de equipo, un correo largo de la gerencia con preguntas y la tarea de mandarle a un cliente importante un resumen de lo que cambió. Son cuatro textos distintos para cuatro lectores distintos, y todos salen del mismo material.

Este es el trabajo donde la IA generativa rinde más, porque es trabajo con el lenguaje: transformar texto que ya existe en otro texto. En el capítulo 1 viste que un modelo de lenguaje es un autocompletado con muchísima lectura, y que es bueno con las palabras y poco confiable con los hechos. Este capítulo convierte esa idea en una forma de trabajar: la IA hace el primer borrador y una primera revisión; tú pones los hechos, el criterio y la firma.

## Dónde vive la IA que escribe

Antes de las técnicas, conviene saber con qué herramientas se hace este trabajo hoy, porque no todo pasa en la ventana de un chat:

- **Asistentes de chat** como los del capítulo 1 (ChatGPT, Claude, Gemini, Copilot, Le Chat y otros): pegas el material, pides y copias el resultado.
- **Asistentes dentro de las herramientas de oficina**: Microsoft 365 Copilot en Word y Outlook, Gemini en Google Docs y Gmail, o las funciones de redacción de Notion y de otros editores. Son ejemplos del mercado; trabajan sobre el documento abierto, sin copiar y pegar.
- **Traductores automáticos** como DeepL o Google Traductor, que usan **traducción automática neuronal** (*neural machine translation*, NMT): modelos entrenados con millones de pares de frases traducidas.
- **Correctores**: el corrector clásico del procesador de textos compara cada palabra con un diccionario y aplica reglas; los correctores con IA leen la frase completa y proponen cómo reescribirla.
- **Transcriptores de reuniones**, integrados en Teams, Meet o Zoom, que convierten el audio en texto. Los verás de cerca en el capítulo 6.

Todos se apoyan en el mismo mecanismo y en la misma limitación: el modelo lee lo que cabe en su **ventana de contexto** (*context window*), lo que le das más las instrucciones, y escribe a partir de eso. Si un dato no está ahí, lo reconstruye por parecido. Las técnicas de este capítulo son, en el fondo, maneras de poner en la ventana lo que hace falta y de revisar lo que sale.

## Redactar desde notas sueltas

Las notas sueltas son el mejor material para la IA: tienen los hechos, que son tuyos, y les falta la forma, que es lo que ella hace bien.

> **Imagínalo así.** Piensa en un buen asistente de redacción al que le pasas tus apuntes escritos en una servilleta. Te devuelve un texto limpio y ordenado. Pero si en la servilleta faltaba una cifra, un asistente apurado la «completa» con algo razonable para que el párrafo suene bien. Tu trabajo es darle la servilleta completa y pedirle que deje un hueco visible donde falte algo, en lugar de rellenarlo.

Un borrador útil sale de un pedido que dice cuatro cosas: **para quién** es el texto, **para qué** (informar, pedir una decisión, disculparse), **qué tan largo** y **qué reglas** tiene que cumplir. La regla más valiosa es la que ya viste en el capítulo 1: «usa solo las cifras de mis notas y escribe [FALTA DATO] donde haga falta algo que no tengo». El capítulo 3 trata a fondo cómo armar un buen pedido; aquí lo aplicamos al texto.

*Diagrama: **Del montón de notas a la versión que envías.** Sigue los números. Tus notas y el pedido (①) entran al asistente, que devuelve un borrador (②). Tú lo revisas en tres pasadas (③): los hechos contra tus fuentes, el tono para el lector y lo que falta. Las correcciones vuelven al asistente en la misma conversación (④) y, cuando el texto pasa las tres pasadas, lo ajustas a mano y lo envías tú (⑤). La franja de abajo dice quién es responsable de cada tramo.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/05-texto.html#05-diagrama-1))

Hay un detalle que separa un borrador útil de uno inflado: **la proporción entre lo que das y lo que pides**. Si entregas cinco notas de una línea y pides dos páginas, el modelo tiene que llenar el espacio, y lo llena con frases genéricas («en un contexto cada vez más desafiante…») o con datos que suenan bien. Si quieres un texto largo, da material largo. Si tienes poco material, pide un texto corto.

En la práctica, conviene pedir en dos pasos. Primero el **esquema**: los títulos y una línea por sección. Lo corriges, porque ahí se decide qué se dice y en qué orden. Después pides el texto sección por sección. Es más rápido corregir un esquema de diez líneas que reescribir tres páginas que tomaron un rumbo equivocado.

## Resumir para distintos lectores

Resumir es la tarea estrella de la IA en la oficina, y también la que más se usa mal. Un resumen no es una versión corta del texto: es una selección de lo que le importa a un lector concreto. El mismo informe de cuatro páginas produce resúmenes distintos para la gerencia, para el equipo y para un cliente.

Hay dos maneras técnicas de resumir. El **resumen extractivo** (*extractive summarization*) copia las frases más importantes tal como están en el original. El **resumen abstractivo** (*abstractive summarization*) lo reescribe con palabras nuevas. Los modelos de lenguaje hacen sobre todo el segundo, y por eso sus resúmenes se leen tan bien. El costo es que, al reescribir, pueden mezclar dos ideas en una, suavizar una advertencia o agregar una conclusión que el original no sacaba.

*Diagrama: **Un informe, tres lectores.** En el centro, el informe con sus temas. Cada columna es un lector y dice qué busca, qué conserva su resumen, qué deja fuera y qué extensión tiene. Fíjate en la fila de abajo: lo que se deja fuera cambia más que lo que se conserva, y el resumen para el cliente nunca lleva datos internos.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/05-texto.html#05-diagrama-2))

Para que el resumen sirva, dile al modelo quién lo va a leer y qué decisión va a tomar con él. «Resume este informe» produce un resumen promedio que no le sirve a nadie en particular. «Resume este informe para el gerente comercial, que tiene que decidir si amplía la campaña; cinco líneas, con las cifras que lo justifican» produce algo que se usa.

> **Laboratorio interactivo: Un informe, tres resúmenes**
>
> A la izquierda, las 12 ideas del informe mensual de un área comercial. Elige el lector y la extensión, y mira qué ideas conserva el resumen (se encienden) y cuáles deja fuera. Después desactiva la regla «no agregues nada que no esté en el informe» y busca la frase que aparece de la nada.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/05-texto.html#05-lab-1

El laboratorio muestra los dos riesgos de un resumen. El primero es la **omisión silenciosa**: el resumen corto para la gerencia deja fuera la advertencia sobre el proveedor, y nada en el texto te avisa. El segundo es el **agregado**: sin la regla, el resumen incluye una conclusión optimista que el informe no dice. Los dos se controlan igual: leyendo el resumen al lado del original, al menos la primera vez que usas un pedido.

### Práctica (en el navegador): Tres resúmenes del mismo texto y su extensión real

Vas a resumir un texto público para tres lectores y comprobar si el asistente respeta la extensión que pediste. Usa cualquier asistente gratuito y un artículo largo de Wikipedia, por ejemplo el de «Telefonía móvil» o cualquiera de tu interés.

1. Copia unas mil palabras del artículo y pídele al asistente: «Resume este texto en 60 palabras para un gerente que no conoce el tema».
2. En la misma conversación, pide un resumen de 120 palabras para un equipo técnico y otro de 40 palabras para un cliente.
3. Copia cada resumen y cuenta sus palabras con el comando de tu sistema (lee lo que tengas en el portapapeles).

```
# Windows (PowerShell)
Get-Clipboard | Measure-Object -Word

# macOS
pbpaste | wc -w

# Linux (necesita el paquete xclip)
xclip -selection clipboard -o | wc -w
```

Por último, marca en el artículo original qué ideas aparecen en cada resumen.

**Qué observar:** los resúmenes no tienen la misma información en menos palabras: cada uno elige ideas distintas según el lector. La cuenta de palabras rara vez coincide exacta con lo que pediste, porque el modelo no cuenta palabras mientras escribe: se aproxima. Si necesitas una extensión precisa (un límite de caracteres en un formulario), compruébala siempre tú.

## Actas y tareas a partir de una reunión

Una reunión de una hora produce tres cosas útiles: decisiones, tareas y pendientes. Todo lo demás es conversación. Convertir esa hora en un acta clara es un trabajo que la IA hace muy bien, siempre que tenga el material.

El material suele ser una **transcripción** (*transcript*): el texto de lo que se dijo, producido por **reconocimiento automático del habla** (*automatic speech recognition*, ASR). Las plataformas de reuniones la generan solas si alguien la activa, y muchas ya ofrecen el resumen y el acta con un botón. Lo que hay detrás es una cadena de pasos, y cada paso puede introducir un error distinto.

*Diagrama: **De la reunión al acta.** De izquierda a derecha: el audio (①) se convierte en texto (②); la **diarización** (*speaker diarization*) separa quién habló en cada momento (③); el modelo de lenguaje extrae decisiones, tareas y pendientes (④) y arma el acta (⑤), que el responsable de la reunión revisa antes de enviarla (⑥). Debajo de cada paso está su error típico: nombres y cifras mal oídos, frases atribuidas a otra persona, ideas convertidas en acuerdos.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/05-texto.html#05-diagrama-3))

El error más peligroso es el del paso ④: convertir una idea en un acuerdo. Alguien dijo «quizás podríamos revisar los precios», y el acta dice «Se acordó revisar los precios». Por eso un buen pedido para actas separa tres listas: lo que se **decidió**, lo que se **propuso** sin decidir y las **tareas**, cada una con responsable y fecha. Si una tarea no tiene responsable o fecha en la transcripción, el acta debe decirlo («responsable: sin definir»), no inventarlo.

> **En la práctica.** **El acta que revisa quien convocó.** Un área de operaciones adoptó una regla simple: el acta generada por IA la revisa y la envía quien convocó la reunión, en las 24 horas siguientes. La revisión toma cinco minutos y se concentra en dos cosas: que cada tarea tenga el responsable correcto y que ninguna propuesta aparezca como decisión. Al principio, casi la mitad de las actas tenía al menos una corrección; con un pedido mejor y un glosario de nombres y siglas del área, las correcciones bajaron a pocas. Grabar una reunión requiere avisar a los participantes; tu empresa tiene reglas sobre eso.

## Traducir y adaptar el tono

Traducir y cambiar el tono son la misma operación vista de dos maneras: decir lo mismo con otras palabras para otro lector. Los traductores automáticos son muy buenos con el sentido general; los asistentes de chat agregan algo más: puedes decirles para quién es el texto y cómo debe sonar.

Tres cuidados hacen la diferencia en el trabajo:

- **Un glosario.** Los nombres de tus productos, cargos y procesos tienen una traducción oficial en tu empresa (o no se traducen). Ponla en el pedido: «"Plan Hogar" no se traduce; "corte por mora" se traduce como *service suspension for non-payment*».
- **La variante del idioma.** El español de México, el de Argentina y el de España no usan las mismas palabras ni el mismo trato. Si el cliente trata de «usted», el texto también. Adaptar un texto a un país se llama **localización** (*localization*).
- **Las cifras y fechas.** Al traducir, revisa los separadores (1.250,50 frente a 1,250.50) y el orden de las fechas (05/04 puede ser 5 de abril o 4 de mayo).

El **tono** (*tone*) es lo que más se ajusta en el día a día: el correo que escribiste molesto, la respuesta a un reclamo, la negativa a un proveedor. La IA puede moverlo de muy formal a cercano sin cambiar el contenido. O casi: cuando se le pide «más amable», a veces agrega una disculpa que admite una culpa o una promesa que tú no haces.

> **Laboratorio interactivo: El tono de un correo difícil**
>
> Elige un correo y mueve el control de formal a cercano. Los datos que no pueden cambiar (monto, fecha, acción) están marcados en cada versión, y la lectura cuenta palabras, largo de las frases y trato. Lleva el control a los extremos y busca lo que el asistente agregó sin que se lo pidieras.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/05-texto.html#05-lab-2

La lección del laboratorio es que el tono no es solo «más o menos amable»: cambia el trato (usted o tú), el largo de las frases, el orden de la información y hasta lo que se promete. Por eso, cuando pidas un cambio de tono, agrega una regla: «no cambies ningún dato, no agregues promesas ni disculpas que no estén en el original».

## Revisar: ortografía, claridad y lo que falta

La IA también sirve en el otro extremo del trabajo: no para escribir, sino para revisar lo que escribiste tú. Es una revisora incansable y sin vergüenza de decirte que un párrafo no se entiende. Le puedes pedir tres revisiones distintas, y conviene pedirlas por separado:

1. **Corrección**: ortografía, gramática y puntuación. Pide la lista de cambios con el antes y el después, no el texto reescrito: así ves cada cambio y no se cuela uno que altera el sentido. Es el equivalente al **control de cambios** (*track changes*) de los procesadores de texto.
2. **Claridad**: frases demasiado largas, palabras técnicas sin explicar, párrafos que dicen lo mismo dos veces, el orden de las ideas.
3. **Lo que falta**: «¿Qué preguntas le quedarían a un gerente después de leer esto?». Esta es la revisión más valiosa, porque es la que tú no puedes hacer bien sobre tu propio texto.

Los asistentes tienden a ser complacientes: si les preguntas «¿está bien mi informe?», suelen decir que sí, con algún retoque. Para una revisión útil, pide un rol exigente («revisa como un gerente escéptico que busca huecos») y un formato que obligue a encontrar algo («dame los tres puntos más débiles, en orden de importancia»).

> **Un caso real.** **El informe que se corrigió de más.** En un área de finanzas, una analista pidió a un asistente que «mejorara la redacción» del informe trimestral y pegó el resultado sin compararlo. El texto quedó más fluido, pero una frase que decía «los ingresos no crecieron lo esperado» pasó a decir «los ingresos crecieron menos de lo esperado», que afirma un crecimiento que no hubo. Nadie lo notó hasta la reunión de dirección. Desde entonces, el equipo pide la corrección como lista de cambios y revisa cada uno. Es un error pequeño de lenguaje con una consecuencia de hechos: justo la frontera que la IA no ve.

## Mantener tu voz y no sonar a máquina

Después de unas semanas leyendo textos generados, se aprende a reconocerlos. Tienen frases de apertura grandilocuentes («En el dinámico entorno actual…»), conectores de relleno («Es importante destacar que…», «Cabe mencionar…»), listas de tres adjetivos, demasiadas viñetas y negritas, cierres que resumen lo que ya se dijo y despedidas de plantilla. Nada de eso es un error, pero un correo con todo eso suena a que no lo escribiste tú, y el lector lo nota.

> **Imagínalo así.** Es como un traje de tienda: queda bien a casi todos y no le queda perfecto a nadie. El texto que sale de la IA está cortado a la medida del promedio de lo que leyó. Para que suene a ti hay que hacerle arreglos de sastre: tus palabras, tu largo de frase, tu manera de despedirte.

La técnica más efectiva es **mostrar en lugar de describir**: pega dos o tres correos que escribiste tú y pide que imite ese estilo. Funciona mejor que «escribe de manera natural», porque «natural» para el modelo es el promedio. Si escribes mucho con IA, arma una **guía de estilo personal** (*style guide*) de diez líneas («frases cortas, trato de usted con clientes, nunca "espero que estés bien", despedida "Saludos"») y guárdala en las instrucciones de un proyecto o espacio de trabajo, como viste en el capítulo 4.

El último paso siempre es tuyo: leer el texto en voz alta. Lo que no dirías, lo cambias. Y una cuestión de honestidad: en algunos contextos (un trabajo académico, un artículo firmado, ciertos documentos legales) se espera que digas que usaste IA. Si tu empresa tiene una regla sobre eso, síguela.

### Práctica (en el navegador): Tu voz frente a la voz promedio

Vas a comparar un correo escrito «a lo genérico» con uno escrito a partir de tu estilo. Usa cualquier asistente gratuito y dos o tres correos tuyos que no tengan datos personales ni confidenciales (o borra esos datos antes).

1. En una conversación nueva, pide: «Escribe un correo para avisar a mi equipo que la reunión del lunes se mueve al martes a las 10».
2. En otra conversación nueva, pega tus correos y pide: «Este es mi estilo de escritura. Escribe en este mismo estilo un correo para avisar a mi equipo que la reunión del lunes se mueve al martes a las 10».
3. Subraya en el primer correo las frases que nunca escribirías tú.
4. Pídele al asistente en la segunda conversación: «Describe mi estilo en cinco reglas». Guarda esas reglas.

**Qué observar:** el primer correo suele ser más largo y tener frases de plantilla («Espero que se encuentren bien»). El segundo se parece más a ti en el largo, el saludo y la despedida. Las cinco reglas son el inicio de tu guía de estilo: revísalas, porque a veces el asistente describe lo que cree que debería ser tu estilo, no lo que es.

## Pedidos para copiar

### Prompt para la IA: Borrador desde notas

```
Redacta el informe mensual del área [nombre del área] para [lector], que lo usará para [decisión o propósito]. Extensión: [número] palabras. Tono: profesional y directo.
Reglas: usa solo los hechos y cifras de mis notas; donde falte un dato, escribe [FALTA DATO]; no agregues conclusiones que no estén en las notas.
Primero dame solo el esquema con títulos y una línea por sección. Espera mi visto bueno antes de redactar.
[pega aquí tus notas]
```

### Prompt para la IA: Resumen para un lector

```
Resume el documento que pego para [lector], que necesita [qué decisión o qué saber]. Máximo [número] palabras.
Conserva: [lo que no puede faltar]. Deja fuera: [lo que no le interesa o es interno].
No agregues nada que no esté en el documento. Al final, lista en una línea los temas del documento que dejaste fuera.
[pega aquí el documento]
```

### Prompt para la IA: Acta de reunión

```
Con la transcripción que pego, arma el acta de la reunión en cuatro partes: 1) decisiones tomadas, 2) propuestas que se discutieron sin decidir, 3) tareas en una tabla con responsable y fecha, 4) pendientes. Si una tarea no tiene responsable o fecha en la transcripción, escribe «sin definir». No conviertas propuestas en decisiones.
[pega aquí la transcripción]
```

### Prompt para la IA: Cambiar el tono sin cambiar los datos

```
Reescribe este correo con un tono [formal / cordial / cercano] para [lector]. Trato de [usted / tú].
No cambies ningún dato (montos, fechas, nombres, acciones), no agregues disculpas ni promesas que no estén en el original y mantén la extensión parecida.
[pega aquí el correo]
```

### Prompt para la IA: Revisión exigente

```
Revisa el texto que pego como un [cargo del lector] escéptico. No lo reescribas. Dame:
1) los errores de ortografía y gramática como lista «antes → después»;
2) las tres frases menos claras y por qué;
3) las preguntas que le quedarían al lector después de leerlo.
[pega aquí el texto]
```

## Lo que te llevas

La IA hace el primer borrador; tú pones el criterio y la última palabra. Dale el material completo, dile para quién es el texto, pídele que marque lo que falta en lugar de inventarlo y revisa en tres pasadas: los hechos, el tono y lo que falta.

### Pruébate

- **¿Por qué pedir dos páginas a partir de cinco notas cortas suele dar un mal texto?**
  Respuesta: Porque el modelo tiene que llenar el espacio y lo llena con frases genéricas o con datos que suenan bien pero que no estaban en tus notas. La extensión pedida debe ser proporcional al material.
- **¿Qué diferencia hay entre un resumen extractivo y uno abstractivo, y cuál hace sobre todo un asistente de chat?**
  Respuesta: El extractivo copia las frases importantes del original; el abstractivo las reescribe. Los asistentes hacen sobre todo el abstractivo, que se lee mejor pero puede mezclar ideas, suavizar advertencias o agregar conclusiones.
- **¿Cuál es el error más peligroso al generar un acta con IA y cómo se previene?**
  Respuesta: Convertir una propuesta en una decisión. Se previene pidiendo listas separadas de decisiones, propuestas y tareas, y con la revisión de quien convocó la reunión.
- **Pides que un correo suene más amable. ¿Qué tienes que revisar en la versión nueva?**
  Respuesta: Que no haya cambiado ningún dato y que no haya agregado disculpas que admiten culpa o promesas que no haces.
- **¿Por qué conviene pedir la corrección como una lista de cambios y no como el texto reescrito?**
  Respuesta: Porque así ves cada cambio por separado y detectas uno que altera el sentido, como pasar de «no crecieron» a «crecieron menos».
- **¿Qué funciona mejor para que un texto suene a ti: pedir que «suene natural» o pegar ejemplos de lo que escribes?**
  Respuesta: Pegar ejemplos. «Natural» para el modelo es el promedio de lo que leyó; tus ejemplos le muestran tu largo de frase, tu trato y tus despedidas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué tan confiables son los detectores de texto generado por IA y por qué varias universidades dejaron de usarlos?
   Pista: busca estudios sobre falsos positivos con textos de personas que no escriben en su idioma materno.
2. ¿Qué es ROUGE y cómo se mide automáticamente la calidad de un resumen?
   Pista: busca «ROUGE métrica resumen automático».
3. ¿Qué es el fenómeno «lost in the middle» en los modelos de lenguaje y cómo afecta a los resúmenes de documentos largos?
4. ¿Qué norma internacional regula los servicios de traducción profesional y qué exige que haga un revisor humano?
   Pista: busca «ISO 17100».
5. ¿Qué dice la ley de tu país sobre grabar una reunión o una llamada de trabajo, y qué hay que avisar a los participantes?

### Para saber más

- [FundéuRAE: dudas de español resueltas](https://www.fundeu.es/) · consulta
- [Resumen automático, en Wikipedia](https://es.wikipedia.org/wiki/Resumen_autom%C3%A1tico) · lectura
- [Traducción automática, en Wikipedia](https://es.wikipedia.org/wiki/Traducci%C3%B3n_autom%C3%A1tica) · lectura
- [IA responsable: derechos de autor, transparencia y privacidad](https://aaramirez.github.io/ia-responsable/temario.html) · curso
