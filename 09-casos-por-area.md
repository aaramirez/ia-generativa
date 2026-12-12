---
titulo: "Casos por área"
curso: "IA generativa"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/ia-generativa/09-casos-por-area.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Casos por área

*Ventas, atención, finanzas, operaciones, personas, legal y dirección usan la IA generativa de maneras distintas, pero los casos que funcionan se parecen: el dato sale de un sistema de la empresa, la IA redacta y una persona revisa antes de que llegue a alguien. Este capítulo recorre esos casos área por área y termina con un método para elegir el primero en la tuya.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/09-casos-por-area.html.

El informe mensual que acompaña este curso no lo escribe solo un área. Ventas informa cuánto vendió y qué propuestas tiene abiertas; atención, cuántos casos resolvió y por qué se quejaron los clientes; finanzas, cómo cerró el mes; operaciones, qué incidentes hubo; personas, cuántos ingresos y salidas; legal y compras, qué contratos vencen. Y la dirección recibe todos esos informes y tiene que prepararse para la reunión del lunes.

En los capítulos anteriores aprendiste técnicas: pedir bien, trabajar con tus documentos, redactar, leer imágenes, calcular con herramientas y automatizar. Este capítulo cambia de eje: en lugar de técnicas, áreas. Para cada una verás qué tareas se están haciendo hoy con IA, en qué sistema vive el dato que hace falta y qué revisa la persona antes de que el resultado salga. Los casos son genéricos, armados a partir de prácticas comunes en empresas de servicios; las herramientas que se nombran son ejemplos del mercado.

## El patrón que se repite en todas las áreas

Si miras de cerca los casos que funcionan, en cualquier área, encuentras la misma división del trabajo que viste en el capítulo 1: los sistemas de la empresa ponen los hechos, la IA pone el lenguaje y una persona pone el criterio.

> **Imagínalo así.** Piensa en la cocina de un restaurante. Los ingredientes llegan de la despensa, pesados y etiquetados: nadie los inventa. El ayudante de cocina pica, mezcla y arma el plato muy rápido. Y antes de que el plato salga a la mesa, el jefe de cocina lo mira, lo prueba y decide si sale. La despensa son los sistemas de la empresa; el ayudante, la IA; el jefe de cocina, tú. Si el ayudante saca platos sin que nadie los mire, tarde o temprano llega a una mesa algo que no debía.

*Diagrama: **El patrón de un caso que funciona.** Sigue los números. Copias el dato del sistema que lo guarda (①). Lo pones en el pedido con el contexto (②). La IA devuelve un borrador (③). Tú lo revisas contra el sistema y contra las reglas de tu área (④). Recién entonces lo envías o lo registras (⑤), y anotas cuánto tiempo tomó y qué tuviste que corregir (⑥). A la derecha, las cuatro fases; la de revisión es la que no se salta.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/09-casos-por-area.html#09-diagrama-1))

A ese punto de control, donde una persona aprueba antes de que el resultado salga, se le llama **humano en el circuito** (*human in the loop*). No significa revisar todo con lupa: significa decidir dónde está el control y qué mira la persona. El capítulo 2 te dio la rutina según lo que está en juego; aquí verás qué mira cada área.

*Diagrama: **Siete áreas, sus casos y sus sistemas.** Cada tarjeta es un área. Arriba, dos o tres tareas en las que la IA ya ayuda; abajo, en la franja de color, el sistema de donde sale el dato que la IA necesita y adonde vuelve el resultado. Fíjate en que ninguna tarjeta tiene a la IA como fuente de los datos: siempre es un sistema.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/09-casos-por-area.html#09-diagrama-2))

> **Laboratorio interactivo: Un caso por área**
>
> Elige un área y recorre su caso en cuatro pasos: el dato que sale del sistema, el pedido, la respuesta de la IA y la revisión humana. En el paso de la respuesta, intenta encontrar tú lo que hay que corregir antes de pasar a la revisión. Al final, mira cuánto tiempo toma la tarea con IA y sin ella, contando la revisión.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/09-casos-por-area.html#09-lab-1

## Ventas y mercadeo: propuestas, seguimiento y campañas

El área comercial vive en el **CRM** (*customer relationship management*, gestión de la relación con clientes), el sistema donde se registran los clientes, las oportunidades, las llamadas y las propuestas. Salesforce, HubSpot, Zoho CRM y Microsoft Dynamics son ejemplos del mercado, y casi todos ya traen funciones de IA incorporadas.

Los casos más comunes:

- **Propuestas comerciales** a partir de una plantilla aprobada y de las notas de la reunión con el cliente. La IA adapta el texto al problema del cliente; los precios y condiciones se copian de la lista oficial.
- **Correos de seguimiento** después de una llamada o una visita, con los acuerdos y los próximos pasos. Es uno de los primeros casos más frecuentes: se repite mucho y se revisa con solo leerlo.
- **Preparar una visita**: un resumen de la cuenta a partir del historial del CRM (compras, reclamos abiertos, última conversación).
- **Campañas**: variantes del asunto de un correo o del texto de un anuncio para una **prueba A/B** (*A/B test*), en la que dos versiones se envían a grupos distintos para ver cuál funciona mejor.

Lo que revisa la persona: que ningún precio, descuento o plazo salga de la IA y no de la lista oficial, que no haya promesas que el área de operaciones no puede cumplir y que los textos de campaña respeten la marca y las reglas de publicidad.

## Atención al cliente: respuestas sugeridas, resúmenes de casos y calidad

Atención trabaja sobre una **plataforma de atención** o mesa de ayuda (*help desk*), donde cada contacto es un **caso** o **ticket** (*ticket*). Zendesk, Freshdesk y ServiceNow son ejemplos del mercado, y suelen integrarse con la central telefónica y con el chat.

- **Respuestas sugeridas** (*agent assist*): mientras el agente atiende, la IA propone una respuesta basada en la base de conocimiento de la empresa. El agente la edita y decide si la envía.
- **Resumen del caso**: al cerrar una llamada o al pasar el caso a otra área, la IA resume qué pidió el cliente, qué se hizo y qué falta, en lugar de que el agente lo escriba.
- **Clasificar y priorizar** los casos que llegan por correo: tema, urgencia y tono.
- **Calidad**: con las llamadas transcritas (capítulo 6), la IA revisa todas las conversaciones contra una lista de criterios, en lugar de la pequeña muestra que se escucha a mano, y señala las que una persona debe escuchar.

Lo que revisa la persona: que la respuesta coincida con la política vigente, no con lo que «suena razonable», y que los datos del cliente (saldo, fechas, número de caso) vengan del sistema.

> **Un caso real.** **El chatbot que inventó una política.** En 2022, un cliente de Air Canada le preguntó al chatbot de la aerolínea por las tarifas especiales por duelo. El chatbot le dijo que podía comprar el pasaje a precio normal y pedir el reembolso de la diferencia dentro de los 90 días. La política real no lo permitía. Cuando el cliente reclamó, la aerolínea argumentó ante un tribunal de Columbia Británica que el chatbot era responsable de sus propias respuestas. En febrero de 2024, el tribunal rechazó ese argumento: la empresa responde por todo lo que dice su sitio, incluido el chatbot, y tuvo que pagar la diferencia. Una respuesta automática dirigida a clientes es una respuesta de la empresa.

## Finanzas y cobranzas: conciliaciones, reportes y explicaciones de variaciones

Finanzas trabaja sobre el **ERP** (*enterprise resource planning*, planificación de recursos empresariales), el sistema que integra contabilidad, facturación, compras e inventario. SAP, Oracle y Odoo son ejemplos del mercado. Es el área donde la regla del capítulo 7 pesa más: los números salen del sistema o de un cálculo con herramienta, nunca de la memoria del modelo.

- **Conciliaciones**: emparejar los pagos del extracto bancario con las facturas. El sistema empareja lo exacto; la IA ayuda con lo que no coincide letra por letra, como un pago con la referencia mal escrita, y propone posibles coincidencias para que una persona las confirme.
- **Reportes de cierre**: redactar el comentario que acompaña las cifras, a partir de la tabla que ya calculó el sistema.
- **Explicar variaciones**: por qué un gasto se desvió del presupuesto, comparando con el mes anterior y señalando las facturas que más pesan (lo viste en el capítulo 7).
- **Cartas de cobranza** con el tono adecuado a cada etapa de la mora (capítulo 5).

Lo que revisa la persona: cada cifra contra el sistema, con la rutina de muestra del capítulo 7, y que ninguna explicación afirme una causa que nadie comprobó.

## Operaciones y técnica: procedimientos, incidentes y reportes de campo

Operaciones trabaja con sistemas de **órdenes de trabajo** y de **gestión de servicios de campo** (*field service management*), que asignan visitas a los técnicos y registran lo que hicieron, además de las herramientas de monitoreo de sus equipos.

- **Procedimientos**: convertir un manual de cuarenta páginas en una lista de pasos para una tarea concreta, o escribir el procedimiento a partir de lo que un técnico experto cuenta en voz alta.
- **Reportes de incidentes**: armar la línea de tiempo de una falla a partir de los mensajes del chat del equipo y las alertas, y redactar el informe posterior.
- **Reportes de campo**: el técnico dicta un audio al salir de la visita y la IA lo convierte en un reporte con los campos de la orden de trabajo. Con una foto, la IA lee la etiqueta de un equipo o el número de serie (capítulo 6).

Lo que revisa la persona: que ningún paso de un procedimiento se haya inventado o cambiado de orden, sobre todo si tiene que ver con seguridad eléctrica, alturas o cortes de servicio, y que el reporte de campo diga lo que el técnico hizo y no lo que «suele hacerse».

## Personas: descripciones de cargo, inducción y capacitación

El área de personas trabaja con un sistema de gestión de personal (*HRIS*, *human resources information system*) y, para la selección, con un **ATS** (*applicant tracking system*, sistema de seguimiento de candidatos).

- **Descripciones de cargo** a partir de las responsabilidades reales del puesto, con lenguaje claro e inclusivo.
- **Inducción**: el plan de la primera semana de una persona nueva, o un asistente que responde preguntas sobre el reglamento interno usando solo ese documento (capítulo 4).
- **Capacitación**: preguntas de repaso, casos de práctica y resúmenes a partir de un manual.

Aquí hay un límite claro: la IA ayuda a escribir sobre las personas, pero no debe decidir sobre ellas. Ordenar candidatos, puntuar evaluaciones de desempeño o sugerir despidos con un modelo trae riesgos de **sesgo** (*bias*), porque el modelo aprendió de decisiones pasadas con sus prejuicios. En 2018, Amazon abandonó una herramienta experimental de selección cuando descubrió que penalizaba los currículos que incluían la palabra en inglés «women's» (de mujeres), como en «capitana del club de ajedrez de mujeres», porque había aprendido de diez años de contrataciones mayoritariamente masculinas. Los detalles, y lo que dicen las regulaciones, están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## Legal y compras: revisar contratos y comparar ofertas

Legal y compras trabajan con documentos largos y con plazos. Algunas empresas usan un sistema de **gestión del ciclo de vida de contratos** (*contract lifecycle management*, CLM) y una plataforma de compras; muchas, solo carpetas compartidas.

- **Revisar un contrato** contra la plantilla estándar de la empresa: la IA lista las cláusulas que cambian, las que faltan y las que agregó la otra parte, con la página de cada una.
- **Extraer fechas y condiciones** de una carpeta de contratos a una tabla: vencimiento, renovación automática, plazo de aviso, penalidades.
- **Comparar ofertas**: una tabla con tres cotizaciones lado a lado, citando la página de donde sale cada dato (capítulo 4).

Lo que revisa la persona: todo lo que tenga consecuencia legal lo decide un abogado; la IA prepara el terreno y señala dónde mirar. Y antes de subir un contrato a un asistente, la regla del capítulo 4: si es confidencial, solo en la herramienta que la empresa aprobó para eso.

### Práctica (en el navegador): Un caso de tu área, de punta a punta

Vas a recorrer el patrón completo con un asistente gratuito cualquiera y datos inventados. Elige el caso de tu área (o el más parecido) de la sección «Pedidos para copiar» de este capítulo.

1. Arma el dato «del sistema»: inventa una tabla o un texto corto con lo que tendrías en tu sistema (un historial de cliente, cinco facturas, las notas de una visita). Nada real.
2. Usa el pedido para copiar de tu área, con tu dato inventado.
3. Antes de leer la respuesta con calma, escribe en una línea qué vas a revisar: qué cifras, qué promesas, qué datos de personas.
4. Revisa la respuesta contra tu dato y contra esa línea. Marca cada cosa que tuviste que corregir.
5. Anota cuántos minutos tomó todo, contando la revisión, y cuánto te habría tomado sin IA.

**Qué observar:** lo más útil de la práctica es el paso 4. Fíjate si la IA agregó algo que no estaba en tu dato (un descuento, una fecha, una causa) y si lo habrías detectado sin la lista del paso 3. Si la revisión te tomó casi tanto como hacer la tarea, ese caso no es un buen primer caso: busca uno que se revise más rápido.

## Dirección: tableros explicados y preparación de reuniones

La dirección recibe información de todas las áreas, casi siempre en un tablero de **inteligencia de negocios** (*business intelligence*, BI). Power BI, Tableau y Looker Studio son ejemplos del mercado, y varios ya permiten hacerle preguntas al tablero en lenguaje natural.

- **Tableros explicados**: un párrafo que acompaña cada gráfico y dice qué cambió, cuánto y qué lo explica, escrito a partir de los datos del tablero.
- **Preparar una reunión**: con los informes mensuales de todas las áreas, la IA arma un resumen de una página, los tres temas que más se repiten y las preguntas difíciles que alguien podría hacer.
- **Comunicar**: el mensaje al equipo después de una decisión, adaptado a cada audiencia (capítulo 5).

Lo que revisa la persona: un resumen de resúmenes pierde matices, así que las cifras que van a sostener una decisión se buscan en el informe original o en el tablero, nunca solo en el resumen.

## Cómo encontrar el primer caso en tu área

Después de este recorrido, la pregunta práctica es por dónde empezar. Un buen primer caso cumple tres condiciones:

1. **Es frecuente**: se repite cada semana o cada día, así que el ahorro se nota y se aprende rápido.
2. **Es de bajo riesgo**: si sale mal, el error se corrige antes de que llegue a alguien, sin daño para un cliente ni para la empresa.
3. **Es fácil de revisar**: con leer el resultado sabes si está bien, sin rehacer la tarea.

A eso se suma una condición práctica: que el material exista y se pueda usar. Una tarea que necesita datos que no puedes subir a la herramienta, o que no están escritos en ningún lado, no sirve como primer caso aunque cumpla lo demás.

*Diagrama: **La matriz de casos.** El eje horizontal es el riesgo si el resultado sale mal; el vertical, las horas al mes que la tarea consume. Arriba a la izquierda, frecuentes y de bajo riesgo: ahí está el primer caso. Arriba a la derecha, valiosas pero delicadas: para más adelante, con revisión fuerte. Abajo a la izquierda, rápidas de probar pero de poco impacto. Abajo a la derecha, mejor no empezar. La marca ✓ señala las tareas fáciles de revisar.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/09-casos-por-area.html#09-diagrama-3))

Para ubicar tus tareas en la matriz necesitas un inventario. Durante una semana, anota cada tarea repetitiva que haces, cuántas veces y cuánto te toma. Al final de la semana tienes la lista con números, no con impresiones.

> **Laboratorio interactivo: La matriz de casos**
>
> Elige tu área y mira sus tareas ubicadas por horas al mes y por riesgo. Toca una tarea para seleccionarla y ajusta cuántas veces al mes la haces, cuántos minutos te toma y qué tan riesgosa es en tu caso. Mira cómo se mueve en la matriz y cuál queda recomendada como primer caso.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/09-casos-por-area.html#09-lab-2

### Práctica (en el navegador): Tu inventario con puntaje

Vas a calcular un puntaje simple para elegir tu primer caso, en cualquier hoja de cálculo (Excel, Google Sheets o LibreOffice Calc). Primero pruébalo con estos datos de ejemplo; después, con tus tareas reales de una semana.

Pega esta tabla desde la celda A1 (con separador de punto y coma):

```
Tarea;Veces al mes;Minutos cada vez;Riesgo (1 bajo a 3 alto);Facilidad de revisión (1 difícil a 3 fácil)
Correo de seguimiento a clientes;40;10;1;3
Resumen del informe mensual;1;120;2;2
Respuesta a reclamos formales;12;25;3;1
Acta de la reunión semanal;4;40;1;3
Cálculo de comisiones;1;180;3;1
```

1. En F1 escribe «Horas al mes» y en F2 la fórmula `=B2*C2/60`. Cópiala hacia abajo.
2. En G1 escribe «Puntaje» y en G2 la fórmula `=F2*E2/D2`. Cópiala hacia abajo.
3. Ordena la tabla por Puntaje, de mayor a menor.
4. Reemplaza las filas con tus propias tareas y repite.

**Qué observar:** con los datos de ejemplo, el correo de seguimiento queda primero (20 puntos) y el acta de la reunión segunda (8), aunque el cálculo de comisiones es la tarea más larga: es de riesgo alto y difícil de revisar. El puntaje premia lo frecuente, lo seguro y lo fácil de revisar, que es justo lo que pide un primer caso. Si tu hoja usa coma como separador de argumentos, las fórmulas no cambian porque no tienen comas. Es una regla simple, no una ley: úsala para ordenar la conversación, no para reemplazarla.

> **En la práctica.** **El primer caso de un área de atención.** Un equipo de atención hizo el inventario de una semana y encontró que lo que más tiempo consumía no eran las llamadas difíciles, sino escribir el resumen de cada caso al cerrarlo: unas 600 veces por semana, tres minutos cada una. Era frecuente, de bajo riesgo (el resumen es interno) y fácil de revisar (el agente acaba de atender la llamada y sabe qué pasó). Empezaron por ahí, con un pedido fijo y una revisión de diez segundos por resumen. Las respuestas sugeridas a clientes, más valiosas pero más delicadas, quedaron para el segundo trimestre.

Encontrar el caso es solo el comienzo: falta probarlo, medirlo y llevarlo al equipo, que es el tema del próximo capítulo. Si te interesa cómo una empresa completa encuentra y prioriza casos en todas sus áreas, con caso de negocio y retorno de la inversión, está el curso [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html).

## Pedidos para copiar

### Prompt para la IA: Ventas: correo de seguimiento

```
Eres ejecutivo de cuentas. Escribe un correo de seguimiento a [nombre y cargo del cliente] después de nuestra reunión de hoy. Notas de la reunión: [pega tus notas]. Incluye los acuerdos y los próximos pasos con sus fechas, tal como aparecen en las notas. No menciones precios, descuentos ni plazos que no estén en las notas: si hacen falta, escribe [CONFIRMAR]. Máximo 150 palabras, tono cordial y directo.
```

### Prompt para la IA: Atención: resumen del caso

```
Resume este caso para el registro interno en cuatro líneas: qué pidió el cliente, qué se hizo, qué quedó pendiente y quién lo tiene. Usa solo lo que aparece en la conversación; si algo no está claro, escribe [NO CONSTA].
[pega la transcripción o las notas, sin datos personales que no hagan falta]
```

### Prompt para la IA: Finanzas: explicar una variación

```
Te paso la tabla de gastos por categoría de este mes y del anterior, ya calculada por el sistema. No recalcules nada. Redacta un párrafo por cada categoría que varió más de [10 %], con la diferencia en monto y porcentaje tal como aparece en la tabla. Si la tabla no permite saber la causa, escribe «causa por confirmar» en lugar de suponerla.
[pega la tabla]
```

### Prompt para la IA: Operaciones: reporte de campo

```
Convierte este dictado de un técnico en un reporte con estos campos: equipo, falla encontrada, trabajo realizado, materiales usados, pendiente y riesgo para el cliente. Usa solo lo que dice el dictado; si un campo no aparece, escribe [SIN DATO]. No agregues pasos que el técnico no mencionó.
[pega la transcripción]
```

### Prompt para la IA: Legal y compras: comparar con la plantilla

```
Compara el contrato adjunto con nuestra plantilla estándar, también adjunta. Haz una tabla con las cláusulas que cambian, las que faltan y las que se agregaron, con la página de cada una en los dos documentos. No opines sobre si conviene aceptarlas: solo señala las diferencias.
```

### Prompt para la IA: Dirección: preparar la reunión

```
Te adjunto los informes mensuales de [áreas]. Prepárame una página con: los cinco hechos más importantes del mes (con el informe y la página de donde sale cada uno), los tres temas que aparecen en más de un informe y cinco preguntas difíciles que podría hacer alguien en la reunión. No calcules cifras nuevas.
```

## Lo que te llevas

El mejor primer caso es frecuente, de bajo riesgo y fácil de revisar. En todas las áreas, los casos que funcionan siguen el mismo patrón: el dato sale de un sistema de la empresa, la IA redacta y una persona revisa antes de que el resultado llegue a alguien. Lo que cambia de un área a otra es el sistema de donde sale el dato y lo que la persona tiene que mirar.

### Pruébate

- **¿Qué tres piezas aparecen en todos los casos que funcionan, en cualquier área?**
  Respuesta: Un sistema de la empresa que pone el dato, la IA que redacta o transforma, y una persona que revisa antes de que el resultado salga.
- **¿Qué significa «humano en el circuito»?**
  Respuesta: Que hay un punto definido donde una persona revisa y aprueba el resultado de la IA antes de que se envíe o se registre. No es revisar todo con lupa, sino decidir dónde está el control y qué se mira.
- **En el caso del chatbot de la aerolínea, ¿qué argumento rechazó el tribunal?**
  Respuesta: Que el chatbot era responsable de sus propias respuestas. El tribunal decidió que la empresa responde por todo lo que dice su sitio, incluido el chatbot.
- **¿Por qué la IA puede ayudar a escribir una descripción de cargo, pero no conviene que ordene candidatos?**
  Respuesta: Porque ordenar candidatos es decidir sobre personas, y el modelo puede reproducir los sesgos de las decisiones pasadas con las que aprendió. Escribir un texto se revisa leyéndolo; una decisión sesgada es mucho más difícil de detectar.
- **¿Cuáles son las tres condiciones de un buen primer caso?**
  Respuesta: Que sea frecuente, de bajo riesgo y fácil de revisar. Además, el material que necesita tiene que existir y poder usarse con la herramienta.
- **La tarea que más horas te consume es el cálculo de comisiones. ¿Por qué no sería tu primer caso?**
  Respuesta: Porque es de riesgo alto (afecta el pago de personas) y difícil de revisar (habría que rehacer el cálculo). Un primer caso debe poder revisarse rápido y fallar sin daño.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una conciliación bancaria automática y qué reglas usan los sistemas contables para emparejar pagos con facturas?
   Pista: busca «conciliación bancaria» junto con «reglas de emparejamiento».
2. ¿Qué clasifica como «alto riesgo» el Reglamento de Inteligencia Artificial de la Unión Europea, y por qué aparecen allí la selección de personal y la evaluación de crédito?
3. ¿Cómo se calcula el tamaño de muestra de llamadas que un área de calidad tiene que escuchar para estimar un porcentaje con un margen de error dado?
4. ¿Qué es la prueba de «cuatro ojos» (*four-eyes principle*) en finanzas y en qué se parece al humano en el circuito?
5. ¿Qué es el NPS (*Net Promoter Score*) y cómo se usa para medir la atención al cliente?

### Para saber más

- [IA en la empresa: encontrar y priorizar casos de uso](https://aaramirez.github.io/adopcion-de-ia/temario.html) · curso
- [IA responsable: sesgo, privacidad y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso
- [Cómo construir chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html) · curso
