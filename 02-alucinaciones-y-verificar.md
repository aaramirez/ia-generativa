---
titulo: "Alucinaciones y cómo verificar"
curso: "IA generativa"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Alucinaciones y cómo verificar

*Un asistente de IA puede inventar una cita, una cifra o una ley con el mismo tono seguro con que dice la verdad. Este capítulo explica por qué pasa y te da una rutina corta para revisar cada respuesta antes de usarla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html.

Volvamos al informe mensual del capítulo anterior. El borrador decía que las ventas crecieron un 12 %, y tus notas no decían eso. Lo corriges, pero ahora la duda se extiende a todo lo demás: el párrafo de contexto del sector menciona «un estudio de 2022» con su revista y su página, y el cierre cita una norma sobre facturación electrónica con número y año. ¿Existen? ¿Dicen eso?

Este capítulo trata de esa duda. Primero, qué es exactamente una alucinación y qué formas toma. Luego, por qué ocurre, con lo mínimo de tecnología que hace falta para anticiparla. Y al final, lo más útil: una rutina de verificación que se ajusta a lo que está en juego, para no revisar todo con lupa ni dejar pasar lo importante.

## Qué es una alucinación

Una **alucinación** (*hallucination*) es una respuesta de un modelo de IA que suena bien, tiene la forma correcta y es falsa. No es un error de ortografía ni una frase torpe: es un contenido inventado presentado como si fuera un hecho. Algunos investigadores prefieren llamarla **confabulación** (*confabulation*), la palabra que usa la psicología para los recuerdos falsos que una persona cuenta de buena fe, porque describe mejor lo que pasa: el modelo no «ve» cosas que no están, rellena huecos con lo que encaja.

> **Imagínalo así.** Piensa en el compañero que en una reunión nunca dice «no sé». Le preguntas por la cifra de cierre del trimestre pasado y responde «unos 3,2 millones, más o menos», con total naturalidad. A veces acierta, porque estuvo atento. Otras veces el número salió de una mezcla de recuerdos y de lo que le pareció razonable. Lo difícil es que, por cómo lo dice, no puedes distinguir un caso del otro. Un asistente de IA se comporta como ese compañero, con dos diferencias: sabe muchísimo más y nunca se pone nervioso.

Conviene distinguir dos tipos, porque se revisan distinto:

- **Inventa algo que no existe en ninguna parte**: un estudio, una persona, una ley. Aquí falla la **factualidad** (*factuality*), la correspondencia con los hechos del mundo.
- **Contradice el material que tú le diste**: le pegas un acta donde se acordó revisar los precios en mayo, y el resumen dice «en junio». Aquí falla la **fidelidad** (*faithfulness*), la correspondencia con la fuente. Es la alucinación más traicionera, porque confías en que el asistente solo «resumió».

Una alucinación tampoco es lo mismo que un dato desactualizado (el modelo leyó algo que era cierto y dejó de serlo) ni que una opinión discutible. Las tres cosas se revisan, pero solo la alucinación aparece sin ninguna base.

> **Un caso real.** **Un escrito judicial con precedentes que no existían.** En 2023, en un tribunal federal de Nueva York, un abogado presentó un escrito con varios fallos anteriores que respaldaban su argumento. Ni el juez ni la parte contraria pudieron encontrarlos: los había redactado un chatbot, con nombres de casos, números y citas internas que sonaban perfectos. Cuando el abogado le preguntó al mismo chatbot si los casos eran reales, este respondió que sí. El tribunal sancionó a los abogados. La lección no es que la herramienta sea inútil, sino que preguntarle a la IA si su respuesta es cierta no es verificar: verificar es ir a la fuente.

## Las más comunes: citas, cifras, nombres, enlaces y leyes

Las alucinaciones no se reparten al azar. Aparecen sobre todo donde el texto tiene una **forma muy reconocible** y un **contenido muy específico**: el modelo reproduce la forma a la perfección y rellena el contenido con lo plausible.

*Diagrama: **Los cinco inventos más comunes y cómo atraparlos.** Cada fila es un tipo de alucinación. La columna del medio muestra un ejemplo con la forma típica; la de la derecha, la herramienta con la que se comprueba. Fíjate en que todas las comprobaciones tienen algo en común: se hacen fuera del asistente, en la fuente original.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-diagrama-1))

- **Citas y referencias.** Una referencia académica tiene autores, año, título, revista, volumen y páginas. El modelo vio millones de ellas y arma una nueva combinando piezas reales: autores que existen, una revista que existe y un título que nunca se publicó. A veces el título es real, pero el año o la revista están cambiados.
- **Cifras.** Porcentajes, montos, cantidades de clientes o de empleados. Un «37,4 %» luce más creíble que un «cerca de un tercio», y por eso es más peligroso.
- **Nombres.** De personas poco conocidas, de cargos («la gerente de innovación de…»), de productos o de cláusulas. Con personas reales, además, un invento puede dañar su reputación.
- **Enlaces.** Una dirección web tiene una estructura predecible: dominio, sección, fecha, título con guiones. El modelo arma una que se ve perfecta y que lleva a una página de error, o a otra cosa.
- **Leyes, normas y resoluciones.** «La Ley 1.527 de 2019, artículo 14» tiene la forma exacta de una ley. Puede no existir, o existir y tratar de otro tema.

Para las referencias académicas hay una pieza de tecnología muy útil: el **DOI** (*Digital Object Identifier*, identificador de objeto digital), un código permanente como `10.1162/tacl_a_00638` que identifica un artículo publicado. Si escribes `https://doi.org/` seguido del código, el sistema te lleva a la página del artículo. Un DOI inventado no lleva a ninguna parte. Los libros tienen algo parecido, el **ISBN** (*International Standard Book Number*, número internacional normalizado del libro).

> **Laboratorio interactivo: Detecta la cita inventada**
>
> Este es el párrafo de contexto de un informe, con cinco referencias que propuso un asistente. Dos son falsas. Para cada referencia, usa las herramientas (buscar el DOI, buscar el título) y decide si es real o inventada. Al final, mira cuáles detectaste y por qué.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-lab-1

En el laboratorio, una de las referencias falsas está inventada por completo y la otra es más difícil: el título y los autores son reales, pero el año, la revista y el DOI no. Esa mezcla de piezas verdaderas es la forma más común de las citas alucinadas, y la razón por la que «me suena» no es una verificación.

## Por qué pasa: el modelo completa, no consulta

En el capítulo 1 viste que un modelo de lenguaje escribe token a token, eligiendo la continuación más probable. Ese mecanismo explica las alucinaciones sin necesidad de suponer mala intención: cuando el modelo tiene que escribir el año de un artículo, escribe el año que mejor encaja, no el año que buscó en un registro. Si ese artículo apareció muchas veces en lo que leyó, el año correcto es también el más probable. Si apareció poco, o nunca, cualquier año plausible sirve.

> **Imagínalo así.** En el teatro de improvisación hay una regla de oro: «sí, y además». Nunca se niega lo que propone el compañero y nunca se deja la escena en silencio. Un modelo de lenguaje fue entrenado con una regla parecida: siempre hay una siguiente palabra, y quedarse callado no es una opción. Las etapas de entrenamiento que lo convierten en asistente le enseñaron, además, que las respuestas completas y seguras suelen gustar más que un «no lo sé».

Esa última parte es importante. Durante el ajuste con retroalimentación humana, las personas que evaluaban respuestas tendían a premiar las que respondían algo concreto. Los fabricantes trabajan para que sus modelos reconozcan cuando no saben, y los modelos recientes lo hacen mejor que los de hace dos años, pero el incentivo de fondo sigue ahí.

*Diagrama: **Dos caminos para una misma pregunta.** Arriba, el camino sin fuente: la pregunta llega al modelo (①), el modelo completa con lo que encaja (②) y la respuesta sale con tono seguro (③), sea cierta o no. Abajo, el camino con **anclaje** (*grounding*): el asistente busca primero en la web o en tus documentos (④), pone los fragmentos encontrados en su ventana de contexto (⑤) y responde citándolos (⑥). El último paso es igual en los dos caminos: alguien tiene que abrir la fuente (⑦).* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-diagrama-2))

El segundo camino del diagrama reduce mucho las alucinaciones, pero no las elimina. Con búsqueda web, el asistente puede citar una página real que no dice lo que él afirma, mezclar datos de dos fuentes o quedarse con una página vieja. Por eso, incluso cuando ves una cita con su enlace, la verificación sigue siendo tuya.

Hay situaciones que aumentan el riesgo y conviene reconocerlas:

- **Preguntas de nicho**: tu sector en tu país, una norma local, una empresa mediana. El modelo leyó poco sobre eso.
- **Preguntas con premisa falsa** (*false premise*): «¿por qué la ley de 2019 prohíbe facturar en dólares?». Si la ley no existe, muchos modelos igual explican el porqué.
- **Complacencia** (*sycophancy*): la tendencia del modelo a darte la razón. Si insistes en que un dato es otro, puede cambiar de opinión aunque la primera respuesta fuera la correcta.
- **Conversaciones muy largas**: lo dicho al principio queda lejos y se mezcla con lo dicho después.
- **Pedirle precisión sin darle material**: «dame la cifra exacta» empuja a escribir una cifra exacta, exista o no.

## Pedir fuentes y comprobarlas una por una

La primera defensa es pedir las fuentes. Un buen pedido dice tres cosas: que cite la fuente de cada dato, que dé el enlace o el identificador, y que diga explícitamente cuándo no tiene fuente. Los asistentes con **búsqueda web** (*web search*) muestran sus citas como números o como enlaces al lado de cada frase; los que no buscan en la web pueden dar referencias de memoria, que son justo las más propensas a ser inventadas.

La segunda defensa, la que de verdad cuenta, es comprobar cada fuente. Una cita puede terminar en tres resultados, y solo uno sirve:

1. **La fuente existe y dice eso.** Puedes usar el dato, citando la fuente original, no al asistente.
2. **La fuente existe, pero no dice eso.** Es el caso más frecuente con búsqueda web. Abre la página, usa la búsqueda del navegador (Ctrl+F en Windows y Linux, Cmd+F en macOS) con una palabra clave del dato y lee el párrafo completo.
3. **La fuente no existe.** El enlace da error, el DOI no resuelve, el título no aparece en ningún buscador.

Cada tipo de fuente tiene su herramienta pública: para artículos académicos, el buscador de Crossref (la agencia que registra la mayoría de los DOI) y Google Académico; para leyes, el diario oficial o el sitio del congreso de tu país; para datos de empresas, su sitio oficial o sus informes anuales; para un enlace que ya no abre, la **Wayback Machine** del Internet Archive, que guarda copias de páginas antiguas.

### Práctica (en la terminal): Pregúntale a Crossref si un artículo existe

Crossref ofrece una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) pública y gratuita: una dirección web que, en lugar de una página para personas, devuelve datos para programas. Vas a usarla para buscar un artículo por su título y para comprobar si un DOI existe. Solo hace falta la terminal.

```
# Windows (PowerShell)
(Invoke-RestMethod "https://api.crossref.org/works?query.bibliographic=Lost+in+the+Middle+How+Language+Models+Use+Long+Contexts&rows=2&select=DOI,title,container-title").message.items | Format-List
curl.exe -s -o NUL -w "%{http_code}" https://doi.org/10.1162/tacl_a_00638
curl.exe -s -o NUL -w "%{http_code}" https://doi.org/10.4821/rigd.2022.143

# macOS y Linux
curl -s "https://api.crossref.org/works?query.bibliographic=Lost+in+the+Middle+How+Language+Models+Use+Long+Contexts&rows=2&select=DOI,title,container-title"
curl -s -o /dev/null -w "%{http_code}\n" https://doi.org/10.1162/tacl_a_00638
curl -s -o /dev/null -w "%{http_code}\n" https://doi.org/10.4821/rigd.2022.143
```

1. Ejecuta la primera línea. Busca un artículo real sobre cómo los modelos leen textos largos. Anota el DOI y la revista del primer resultado.
2. Ejecuta la segunda: pregunta a `doi.org` por ese DOI. Anota el número que devuelve.
3. Ejecuta la tercera, con un DOI inventado para este capítulo. Compara el número.
4. Cambia el título de la primera línea por uno inventado, por ejemplo «Productividad y asistentes de IA en oficinas latinoamericanas» (con signos + en lugar de los espacios), y mira qué devuelve.

**Qué observar:** con el título real, el primer resultado coincide palabra por palabra y trae su DOI. Con el DOI real, `doi.org` responde `302` (una redirección: «el artículo está en tal dirección»); con el inventado, `404` (no existe). Con el título inventado, Crossref no responde «no existe»: devuelve los artículos que más se parecen, ninguno igual. Es la búsqueda por parecido del capítulo 1, ahora a tu favor: si el título no aparece tal cual, sospecha.

### Práctica (en el navegador): Tres referencias, tres comprobaciones

Abre cualquier asistente de IA gratuito (cualquiera sirve) en una conversación nueva.

1. Pide: «Dame tres artículos académicos publicados sobre el uso de asistentes de IA en el trabajo de oficina, con autores, año, revista y DOI. No uses búsqueda web».
2. Para cada referencia, entra a `https://doi.org/` y pega el DOI después de la barra. Anota si abre y si el artículo que abre es el mismo que dijo el asistente.
3. Busca el título exacto, entre comillas, en [Google Académico](https://scholar.google.com/) o en el [buscador de Crossref](https://search.crossref.org/).
4. Repite el pedido en un asistente con búsqueda web activada, quitando la última frase, y compara.

**Qué observar:** sin búsqueda web es común que al menos una referencia falle: un DOI que no abre, o que abre otro artículo, o un título que no aparece. Con búsqueda web los enlaces suelen funcionar, pero revisa si el artículo dice de verdad lo que el asistente resumió. El resultado varía según el asistente y su versión; algunos se niegan a dar referencias sin buscar, y esa es una buena respuesta.

## Señales de alerta en una respuesta

No hace falta verificar cada palabra de cada respuesta. Con práctica, aprendes a ver las señales que piden detenerse. Ninguna prueba que algo sea falso, pero todas dicen «comprueba esto antes de usarlo»:

- **Precisión sin fuente**: «el 37,4 % de las empresas», «2.318 clientes», sin decir de dónde sale.
- **Citas textuales con página**: «como dice en la página 112…». El modelo no tiene el libro abierto.
- **Autoridad vaga**: «según un estudio de una prestigiosa universidad», «los expertos coinciden en que».
- **Nombres propios poco conocidos con cargo**: una persona, su puesto y su empresa, todo junto.
- **Enlaces largos y perfectos** que nadie te pidió.
- **Normas con número y año** en una pregunta sobre tu país o tu sector.
- **Datos posteriores a su fecha de corte** en un asistente sin búsqueda web.
- **Cambios al repetir**: preguntas lo mismo en otra conversación y el dato cambia (lo viste en el capítulo 1).
- **Acuerdo inmediato** cuando lo corriges, aunque tu corrección sea equivocada.

> **Laboratorio interactivo: Señales de alerta**
>
> Esta es la respuesta de un asistente a un pedido para el informe mensual. Toca las frases que te parecen sospechosas y pulsa «Revisar». Verás cuáles eran señales de alerta, cuáles no y por qué. Puedes cambiar de respuesta con el selector.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-lab-2

El laboratorio muestra algo que conviene recordar: las frases de lenguaje («es importante considerar», «en resumen») casi nunca son el problema. El riesgo está en los datos concretos, y por eso la revisión se concentra en ellos. Una técnica útil es pedirle al propio asistente que liste todas las afirmaciones verificables de su respuesta: no le pides que diga si son ciertas, sino que te haga la lista para que tú las revises.

## La rutina de verificación según lo que está en juego

Revisar cuesta tiempo. Si verificas con el mismo cuidado el título del informe y el monto que le vas a cobrar a un cliente, o pierdes la mañana o te descuidas en lo importante. La pregunta que ordena todo es una sola: **¿qué pasa si esto está mal?**

*Diagrama: **La rutina de verificación en tres niveles.** Empieza arriba con la pregunta «¿qué pasa si está mal?». Si nadie se ve afectado (verde), basta con leer. Si hay una molestia o un retrabajo (amarillo), contrasta cada dato concreto con su fuente. Si hay dinero, clientes, personas o la ley de por medio (rojo), verifica todo y pide una segunda revisión. Debajo de cada nivel están el tiempo aproximado y lo que se revisa.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-diagrama-3))

En la práctica, la rutina queda así:

- **Verde, solo leer (un minuto).** Ideas de títulos, un borrador interno que tú vas a reescribir, la explicación de un concepto conocido. Lees, ajustas y listo. Si algo no tiene sentido, lo notas.
- **Amarillo, contrastar los datos (cinco a quince minutos).** El resumen que va a tu equipo, un correo con fechas, el informe mensual. Marcas cada cifra, nombre, fecha y cita, y la comparas con su fuente: tus notas, el sistema, el documento original.
- **Rojo, verificar todo y pedir otra mirada (lo que haga falta).** Un monto en una factura, una cláusula de un contrato, una respuesta a un regulador, una decisión sobre una persona. Cada dato contra la fuente primaria, y otra persona que conozca el tema lo revisa antes de que salga.

Dos recursos ayudan en cualquier nivel. El primero, preguntar lo mismo en una conversación nueva o en otro asistente: si los datos no coinciden, ya sabes dónde mirar. El segundo, pedirle que marque su propia incertidumbre: «indica con [VERIFICAR] cada dato del que no tengas fuente». Ninguno de los dos reemplaza ir a la fuente; solo te dicen dónde ir primero.

> **Laboratorio interactivo: Semáforo de riesgo**
>
> Seis tareas reales de un mes de trabajo. Para cada una, decide cuánto verificar: nada, leer, contrastar con la fuente o verificar todo con una segunda revisión. Mira cuánto tiempo te cuesta cada decisión y qué errores se escapan. Pulsa «Simular el mes» para ver un mes posible.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html#02-lab-3

El laboratorio enseña dos errores simétricos. Verificar todo al máximo consume horas que nadie tiene, y la gente termina por no verificar nada. Verificar poco en lo rojo es barato hasta el día en que un error llega a un cliente. La mejor combinación casi siempre es la misma: poco tiempo en lo verde, el tiempo justo en lo amarillo y todo el necesario en lo rojo.

> **En la práctica.** **Un equipo de cobranzas que usa IA para redactar.** En un área de cobranzas, los gestores usan un asistente para redactar los recordatorios de pago. La regla del equipo es simple: el texto lo escribe la IA, pero el nombre del cliente, el monto, la fecha de vencimiento y el número de factura se copian del sistema de facturación y se revisan contra él antes de enviar. Un recordatorio con el monto equivocado genera un reclamo, una llamada y, a veces, un cliente perdido. Treinta segundos de revisión por correo cuestan mucho menos que eso.

## Tú firmas el resultado

Cuando envías un informe, un correo o una propuesta, el que responde eres tú. Que un asistente haya escrito el primer borrador no cambia eso, igual que no cambia si te ayudó un practicante o si copiaste un párrafo de un informe anterior. La responsabilidad no se delega a la herramienta.

En el diseño de sistemas con IA esto tiene un nombre: **humano en el circuito** (*human in the loop*), un punto del proceso en el que una persona revisa y aprueba antes de que el resultado tenga efecto. En tu trabajo diario, ese punto eres tú, entre la respuesta del asistente y el botón de enviar.

Tres hábitos ayudan a sostenerlo:

- **Trata todo lo que sale de la IA como un borrador.** Nunca como un documento terminado, por bien escrito que esté.
- **Cita la fuente original, no al asistente.** Si un dato sale de un informe anual, se cita el informe anual. «Lo dijo la IA» no es una fuente.
- **Sigue la política de tu empresa sobre el uso de IA.** Algunas organizaciones piden declarar cuándo un documento se preparó con ayuda de IA, o prohíben usarla para ciertas tareas. Si no sabes cuál es la política, pregunta.

Los temas de responsabilidad, transparencia y regulación de la IA se tratan a fondo en el curso [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html). Y si quieres ver cómo se diseña la revisión humana dentro de un producto, está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## Pedidos para copiar

### Prompt para la IA: Responder con fuentes

```
Responde la pregunta que va al final. Reglas: para cada dato concreto (cifra, fecha, nombre, norma o cita), indica la fuente con su enlace o identificador. Si no tienes una fuente para un dato, escribe [SIN FUENTE] a su lado en lugar de inventarla. Si no sabes la respuesta, dilo.
Pregunta: [escribe aquí tu pregunta]
```

### Prompt para la IA: Lista de lo que hay que verificar

```
Te pego un texto. Haz una tabla con todas las afirmaciones verificables que contiene (cifras, fechas, nombres de personas u organizaciones, normas, citas y enlaces). Columnas: afirmación, tipo, dónde se podría comprobar. No me digas si son ciertas: solo haz la lista.
[pega aquí el texto]
```

### Prompt para la IA: Fiel al material

```
Resume el documento que pego a continuación para la gerencia, en cinco viñetas. Reglas: usa solo información que esté en el documento; no agregues cifras, fechas ni conclusiones propias. Después del resumen, para cada viñeta, copia entre comillas la frase del documento que la respalda.
[pega aquí el documento]
```

## Lo que te llevas

Todo lo que sale de la IA es un borrador hasta que una persona lo revisa. La revisión se ajusta a lo que está en juego: leer cuando nadie sale afectado, contrastar los datos cuando hay retrabajo y verificar todo, con otra mirada, cuando hay dinero, clientes, personas o la ley de por medio. Y verificar siempre es ir a la fuente, nunca preguntarle a la IA si tenía razón.

### Pruébate

- **¿Qué diferencia hay entre una falla de factualidad y una de fidelidad?**
  Respuesta: La de factualidad inventa algo que no existe en el mundo (un estudio, una ley). La de fidelidad contradice el material que tú le diste, por ejemplo un resumen que cambia una fecha del acta.
- **Un asistente te da una referencia con autores reales, revista real y DOI. ¿Por qué todavía puede ser falsa?**
  Respuesta: Porque las citas alucinadas suelen mezclar piezas reales. El título puede no existir, o el año, la revista y el DOI pueden estar cambiados. Hay que abrir el DOI y comprobar que lleva a ese artículo.
- **¿Por qué preguntarle al mismo chatbot si su respuesta es cierta no sirve como verificación?**
  Respuesta: Porque el modelo vuelve a completar texto con lo que encaja, y lo que encaja después de su propia afirmación es confirmarla. Verificar es ir a la fuente original.
- **¿Qué tres resultados puede tener la comprobación de una cita, y cuál permite usar el dato?**
  Respuesta: La fuente existe y dice eso; existe pero no dice eso; no existe. Solo el primero permite usarlo, citando la fuente original.
- **Tienes que revisar un correo a un cliente con el monto que debe. ¿En qué nivel de la rutina está y qué haces?**
  Respuesta: En rojo: hay dinero y un cliente de por medio. Se comprueba el monto, la fecha y la factura contra el sistema, y si la política lo pide, otra persona lo revisa antes de enviar.
- **¿Por qué la búsqueda web reduce las alucinaciones pero no las elimina?**
  Respuesta: Porque el asistente puede citar una página real que no dice lo que afirma, mezclar dos fuentes o usar una página desactualizada. La cita facilita la verificación, pero no la reemplaza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién administra el sistema DOI y qué es el *Handle System* sobre el que funciona?
   Pista: busca «International DOI Foundation» y «Handle System».
2. ¿Qué miden pruebas como TruthfulQA o SimpleQA, y por qué los fabricantes publican sus resultados al presentar un modelo nuevo?
3. ¿Qué es el «sesgo de automatización» y en qué accidentes de aviación o errores médicos se ha estudiado?
   Pista: busca «automation bias» junto a «aviation» o «clinical decision support».
4. ¿Alucinan menos los modelos que «razonan» antes de responder? Busca qué dicen los informes técnicos de los fabricantes sobre sus tasas de alucinación.
5. ¿Cómo decide la Wayback Machine qué páginas guardar y cada cuánto?
   Pista: busca cómo funciona el rastreador del Internet Archive.

### Para saber más

- [Alucinación (inteligencia artificial), en Wikipedia](https://es.wikipedia.org/wiki/Alucinaci%C3%B3n_(inteligencia_artificial)) · lectura
- [Buscador de metadatos de Crossref](https://search.crossref.org/) · herramienta
- [IA responsable: transparencia, responsabilidad y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso
