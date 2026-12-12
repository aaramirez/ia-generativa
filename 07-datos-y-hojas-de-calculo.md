---
titulo: "Datos y hojas de cálculo con IA"
curso: "IA generativa"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos y hojas de cálculo con IA

*Con la IA puedes pedir una fórmula en palabras, limpiar una tabla desordenada o preguntarle a una hoja por sus tendencias. Pero un número que suena bien no es un número correcto: hay que saber cuándo la IA calcula de verdad y comprobar siempre una muestra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html.

El informe mensual tiene una parte que no se escribe: se calcula. Las ventas por zona, el promedio por vendedor, los gastos del mes por categoría y la comparación con el mes anterior salen de dos hojas de cálculo. Una está ordenada. La otra la arman tres personas, cada una a su manera.

En el capítulo 1 viste que la IA es poco confiable con las cifras exactas y que un asistente que «calcula de memoria» puede escribir un total equivocado con total seguridad. Este capítulo no te pide que dejes de usar la IA con números: te enseña a usarla de las dos maneras que sí funcionan. Una es que la IA te escriba la **fórmula** y la hoja de cálculo haga la cuenta. La otra es que la IA **ejecute código** para calcular. En las dos, tú compruebas.

## Las herramientas: dónde viven los datos y dónde calcula la IA

Una **hoja de cálculo** (*spreadsheet*) es una tabla donde cada celda puede tener un dato o una **fórmula** (*formula*), una instrucción que calcula a partir de otras celdas. Las más usadas son Microsoft Excel, Google Sheets y LibreOffice Calc, que es libre y gratuita. Muchos datos de la empresa también viajan como **CSV** (*comma-separated values*, valores separados por comas), un archivo de texto donde cada línea es una fila y las columnas se separan con comas o con punto y coma. Casi todos los sistemas (facturación, inventario, el CRM) exportan a CSV.

La IA entra a este mundo por tres puertas:

1. **El asistente de chat** te explica y te escribe fórmulas, y tú las pegas en tu hoja.
2. **El asistente con análisis de datos**: subes el archivo y el asistente escribe y ejecuta un pequeño programa, casi siempre en el lenguaje **Python** con la biblioteca **pandas**, dentro de un **entorno aislado** (*sandbox*), una computadora temporal que se borra al terminar.
3. **La IA dentro de la hoja**: Copilot en Excel, Gemini en Google Sheets y funciones parecidas en otras herramientas (son ejemplos del mercado). Proponen fórmulas, tablas y gráficos sobre la hoja abierta.

## Pedir una fórmula y entenderla antes de usarla

Pedir una fórmula es la manera más segura de usar la IA con números, porque el cálculo lo hace la hoja, que no se equivoca sumando. Lo que puede salir mal es que la fórmula no haga lo que tú crees.

> **Imagínalo así.** Una fórmula es como una receta que le dejas escrita a alguien que cocina sin pensar. Si la receta dice «dos tazas de harina» y querías decir dos tazas de azúcar, va a cocinar exactamente lo que escribiste, sin preguntar. La hoja de cálculo es ese cocinero. Por eso la receta (la fórmula) hay que leerla antes de usarla, y probarla con algo cuyo resultado ya conoces.

Para que la IA te dé la fórmula correcta a la primera, descríbele tu hoja como se la describirías a un colega que no la ve: qué hay en cada columna (con su letra), en qué filas están los datos, en qué programa trabajas y en qué idioma. El idioma importa: en Excel en español, la función que suma con una condición se llama `SUMAR.SI`; en inglés, `SUMIF`. Y según la **configuración regional** (*locale*) de tu hoja, los argumentos se separan con coma o con punto y coma.

*Diagrama: **Anatomía de una fórmula.** La fórmula de arriba suma las ventas de la zona Norte en marzo. Cada color es una pieza: el rango que se suma, y dos parejas de «dónde buscar» y «qué buscar». Las letras con signo `$` son **referencias absolutas** (*absolute references*), que no se mueven al copiar la fórmula a otra celda. Abajo, la misma fórmula en inglés y lo que le preguntas a la IA para entenderla.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html#07-diagrama-1))

Antes de usar una fórmula que no entiendes, pide que te la explique **pieza por pieza** y pregúntale qué pasa en los casos raros: una celda vacía, un texto donde va un número, una zona escrita «norte» en minúsculas o con un espacio al final. Después pruébala con un caso que puedas verificar a mano: si la tabla tiene tres ventas de la zona Norte, súmalas tú y compara.

> **Laboratorio interactivo: De la pregunta a la fórmula**
>
> Elige una pregunta sobre la tabla de ventas y mira la fórmula que propone el asistente, en español o en inglés. Las filas que la fórmula usa se iluminan. Activa «Primer intento del asistente» y busca por qué da otro resultado. Después cambia un monto de la tabla y mira cómo se recalcula todo.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html#07-lab-1

### Práctica (en el navegador): Una fórmula pedida en palabras

Vas a pedir una fórmula y probarla en una hoja de cálculo real. Usa cualquier asistente gratuito y la hoja que tengas: Excel, Google Sheets o LibreOffice Calc.

Primero copia esta tabla en tu hoja, empezando en la celda A1 (pega y, si hace falta, usa «Datos > Dividir texto en columnas» o el asistente de importación con separador de punto y coma):

```
Fecha;Vendedor;Zona;Producto;Monto
03/03/2026;Ana;Norte;Plan Hogar;420
05/03/2026;Luis;Sur;Plan Pyme;980
11/03/2026;Ana;Norte;Plan Pyme;760
14/03/2026;Marta;Centro;Plan Hogar;390
19/03/2026;Luis;Norte;Plan Hogar;450
24/03/2026;Marta;Sur;Plan Hogar;410
```

1. Pídele al asistente: «En [tu programa, en español o en inglés], tengo en A1:E7 una tabla con Fecha, Vendedor, Zona, Producto y Monto. Dame la fórmula que suma el Monto de la zona Norte del Plan Hogar, y explícamela pieza por pieza».
2. Pega la fórmula en una celda vacía.
3. Calcula a mano el resultado mirando la tabla y compara.

**Qué observar:** el resultado correcto es 870 (420 + 450). Si la fórmula da error, lo más común es el separador (coma o punto y coma) o el nombre de la función en el idioma equivocado: díselo al asistente con el mensaje exacto del error. Fíjate en la explicación: si no la entiendes, pide otra más simple antes de usar la fórmula en tu informe.

## Limpiar y ordenar una tabla desordenada

La segunda hoja del informe, la de gastos, tiene los problemas de cualquier hoja que llenan varias personas: fechas escritas de tres maneras, nombres de proveedor con espacios de más y mayúsculas distintas, montos guardados como texto, filas repetidas, celdas combinadas y una fila de «TOTAL» en medio de los datos. Ninguna fórmula funciona bien así.

Una tabla limpia sigue una regla simple que en análisis de datos se llama **datos ordenados** (*tidy data*): una fila por registro, una columna por dato, un solo tipo de dato por columna y nada más en la tabla (ni totales, ni notas, ni celdas combinadas).

*Diagrama: **Antes y después de limpiar.** A la izquierda, la tabla como llega: cada problema está marcado con un número. A la derecha, la misma tabla ordenada. En el centro, qué hizo la limpieza con cada problema. Fíjate en el ⑤: la fila repetida se eliminó, pero solo después de confirmar que de verdad era un duplicado.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html#07-diagrama-2))

Aquí la IA ayuda de tres maneras, de la más controlada a la más automática:

- **Te dice qué está mal.** Pega las primeras veinte filas y pide: «Lista los problemas de esta tabla que impedirían sumar y filtrar». Es un buen diagnóstico y no toca nada.
- **Te da las fórmulas o los pasos** para arreglar cada problema: `ESPACIOS` (`TRIM`) quita espacios sobrantes, `NOMPROPIO` (`PROPER`) iguala las mayúsculas, `VALOR` (`VALUE`) convierte texto en número. En Excel, la herramienta **Power Query** guarda los pasos de limpieza para repetirlos el mes siguiente.
- **Lo limpia ella** con código, si el asistente tiene análisis de datos, y te devuelve un archivo nuevo.

En los tres casos, una regla: **nunca limpies sobre el original**. Trabaja en una copia o en columnas nuevas, y al final compara: el número de filas antes y después, y la suma de los montos antes y después. Si una fila desapareció, tienes que saber por qué.

## Preguntarle a una hoja: totales, tendencias y comparaciones

Con la tabla limpia, puedes hacerle preguntas: ¿cuánto gastamos por categoría?, ¿qué zona creció más?, ¿qué vendedor está por debajo del promedio? La herramienta clásica para eso es la **tabla dinámica** (*pivot table*), que resume una tabla grande agrupando y sumando. La IA puede armártela, explicarte cómo hacerla o responder directamente si le subes el archivo.

La calidad de la respuesta depende de que la pregunta no tenga dos lecturas. «¿Cuánto vendimos en marzo?» parece clara hasta que preguntas: ¿con o sin impuestos?, ¿por fecha de venta o de factura?, ¿se restan las devoluciones? Si no lo dices, el asistente elige, y puede elegir distinto que tu área de finanzas. Define los términos en el pedido y pide que te muestre la tabla intermedia que usó para responder, no solo la conclusión.

> **En la práctica.** **Explicar una variación.** En un área de finanzas, cada cierre de mes alguien tiene que explicar por qué un gasto se desvió del presupuesto. El analista sube la exportación del sistema contable (sin datos personales) a un asistente con análisis de datos y pide: «Compara este mes con el anterior por categoría, ordena por la diferencia más grande y muéstrame las cinco facturas que más explican cada variación». La IA encuentra en un minuto lo que antes tomaba una hora de filtros. El analista no copia la conclusión: abre las cinco facturas en el sistema y escribe la explicación él mismo.

## Gráficos a partir de una pregunta

Un buen gráfico responde una pregunta. Si le pides a la IA «hazme un gráfico con estos datos», te dará uno cualquiera. Si le dices la pregunta, puede elegir el adecuado:

- **Comparar** categorías (ventas por zona): barras.
- **Ver la evolución** en el tiempo (ventas por mes): líneas.
- **Ver las partes de un total** (gasto por categoría): barras ordenadas o barras apiladas, que se leen mejor que un gráfico de torta cuando hay más de tres o cuatro partes.
- **Ver la relación** entre dos medidas (precio y cantidad vendida): puntos.

Los asistentes con análisis de datos dibujan el gráfico con código (en Python, con bibliotecas como matplotlib) y te lo entregan como imagen; los asistentes dentro de la hoja lo crean como un gráfico editable. En los dos casos revisa lo mismo: que el eje de las barras empiece en cero, que el título diga el período y la unidad, y que no falte ninguna categoría.

## Cuando la IA calcula y cuando hace como que calcula

Esta es la idea central del capítulo. Cuando le pides un número a un asistente, puede pasar una de dos cosas muy distintas, y por fuera se ven casi iguales.

*Diagrama: **Dos caminos para el mismo total.** Arriba, el camino «de memoria»: el modelo lee los montos (①) y escribe el total como escribe cualquier texto, prediciendo dígitos (②); el resultado es plausible y puede estar mal (③). Abajo, el camino con herramienta: el modelo escribe un programa (④), el entorno aislado lo ejecuta y calcula de verdad (⑤), y el modelo redacta la respuesta con el número exacto (⑥). A la derecha, las señales para saber qué camino tomó.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html#07-diagrama-3))

En el camino de arriba, el modelo no suma: escribe la continuación más probable de un texto que termina en «el total es». Con tres números pequeños suele acertar; con cuarenta montos de cuatro cifras, la probabilidad de error es alta. Lo peor es que el error no se nota: el total tiene la cantidad de dígitos esperada, y los porcentajes que salen de él suman 100 %, porque el modelo es coherente consigo mismo aunque esté equivocado.

¿Cómo saber qué camino tomó? Hay señales: el asistente muestra un bloque de código o un aviso como «Analizando» o «Ejecutando código», ofrece descargar un archivo con los resultados, o te dice explícitamente que usó una herramienta. Si no ves ninguna señal, asume el camino de arriba. Y pídelo: «usa análisis de datos o ejecuta código para calcular, y muéstrame el código».

### Práctica (en la terminal): Comprueba un total con tu computadora

Vas a sumar una columna con un comando y comparar ese total con el que te da un asistente sin herramientas.

Primero crea un archivo de texto llamado `gastos.csv` en tu carpeta de usuario con este contenido (cópialo tal cual, con el bloc de notas o cualquier editor):

```
Categoria,Proveedor,Monto
Viajes,Aerolinea Ejemplo,1840
Viajes,Hotel Centro,1235
Oficina,Papeleria Sur,318
Oficina,Muebles Norte,2290
Software,Licencias Ejemplo,1575
Software,Nube Ejemplo,940
Capacitacion,Instituto Ejemplo,1460
Viajes,Taxis Ciudad,287
Oficina,Cafeteria,412
Capacitacion,Curso en linea,659
```

Después abre la terminal en tu carpeta de usuario y suma la columna Monto con el comando de tu sistema:

```
# Windows (PowerShell)
Import-Csv gastos.csv | Measure-Object -Property Monto -Sum

# macOS y Linux
awk -F, 'NR>1 {s+=$3} END {print s}' gastos.csv
```

1. En un asistente gratuito, en una conversación nueva, pega el mismo contenido y pide: «Suma la columna Monto. No uses herramientas ni código: responde solo con el total y el subtotal de cada categoría».
2. En otra conversación nueva, pide lo mismo pero «usa una herramienta de análisis de datos o ejecuta código si la tienes, y muéstrame el código».

**Qué observar:** el total correcto es 11016. Con solo diez filas, es posible que el asistente acierte incluso sin herramienta; revisa también los subtotales por categoría, que es donde más suelen aparecer errores. Si quieres ver la diferencia con más claridad, agrega veinte filas más inventadas y repite. El comando de la terminal siempre da el mismo resultado: eso es calcular.

## Comprobar los números con una muestra

No hace falta rehacer todo el análisis para confiar en él. Hace falta una rutina corta de comprobación, como la que hace un auditor: revisar una **muestra** (*sample*) de los resultados y unos pocos controles que detectan casi cualquier error grande.

1. **El total contra la fuente.** La suma de la columna en tu hoja o en el sistema debe coincidir con el total del análisis. Es el control más barato y el que más errores atrapa.
2. **La cantidad de filas.** Si el archivo tiene 1.250 filas y el análisis habla de 1.180 registros, algo se filtró o se perdió.
3. **Tres a cinco filas al azar**, recalculadas a mano.
4. **Un caso que conoces.** Si sabes que la zona Sur vendió unos 3.000 el mes pasado, búscalo.
5. **Los extremos.** El mayor y el menor: ¿son reales o son un error de carga (un monto con dos ceros de más)?
6. **El sentido común.** Si un gasto «creció 340 %», antes de escribirlo en el informe, confirma que no cambió la forma de registrarlo.

> **Laboratorio interactivo: Encuentra el total mal sumado**
>
> Un asistente analizó los gastos del mes sin usar herramientas. Su informe tiene subtotales, un total y un porcentaje. Toca un subtotal para comprobarlo contra las filas de la tabla: cada comprobación cuesta tiempo, así que elige bien. Cuando encuentres el error, mira qué otras cifras arrastró y compara con el resultado calculado con código.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/07-datos-y-hojas-de-calculo.html#07-lab-2

El laboratorio enseña dos cosas. La primera: el error está en un subtotal, pero el total y los porcentajes son coherentes con ese subtotal equivocado, así que comprobar solo que «los porcentajes suman 100» no sirve. La segunda: comprobar todo cuesta lo mismo que hacerlo de nuevo, y comprobar una muestra bien elegida (el total contra la fuente y la categoría más grande) atrapa la mayoría de los errores en poco tiempo.

Si quieres aprender a analizar datos con más profundidad (estadística, programación en Python, visualización), están los cursos [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) y [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html).

## Pedidos para copiar

### Prompt para la IA: Una fórmula que entienda

```
Trabajo en [Excel / Google Sheets / LibreOffice Calc] en [español / inglés]. Mi tabla está en [rango, por ejemplo A1:E500] con estas columnas: [letra y nombre de cada columna].
Necesito una fórmula que [qué quieres calcular, con sus condiciones].
Dame la fórmula, explícala pieza por pieza y dime qué pasa si hay celdas vacías, textos en lugar de números o espacios de más.
```

### Prompt para la IA: Diagnóstico de una tabla

```
Estas son las primeras filas de una tabla que necesito sumar y filtrar. No la modifiques. Lista todos los problemas que encuentres (fechas, textos, números guardados como texto, duplicados, filas de totales, celdas vacías) y, para cada uno, la fórmula o el paso para corregirlo en [programa].
[pega aquí las filas]
```

### Prompt para la IA: Análisis con cálculo real

```
Analiza el archivo adjunto. Usa análisis de datos o ejecuta código para todos los cálculos y muéstrame el código.
Definiciones: [qué significa cada término, por ejemplo «ventas = monto sin impuestos, por fecha de factura»].
Responde: [tus preguntas]. Para cada resultado, muéstrame la tabla intermedia que usaste, la cantidad de filas que entraron al cálculo y el total de la columna principal, para que yo lo compare con mi hoja.
```

### Prompt para la IA: Elegir el gráfico

```
Quiero un gráfico que responda esta pregunta: [pregunta]. Los datos son [descripción o tabla]. Recomiéndame el tipo de gráfico y explica por qué. Luego genéralo con el eje empezando en cero, un título con el período y la unidad, y sin categorías omitidas.
```

## Lo que te llevas

Pide que la IA calcule con una herramienta y comprueba siempre una muestra de los resultados. Una fórmula que la hoja ejecuta o un código que el asistente ejecuta dan números confiables; un número que el modelo «escribe de memoria» solo da un número plausible. Y antes de que un número entre a tu informe, pasa por tu rutina: el total contra la fuente, las filas, una muestra y un caso que conoces.

### Pruébate

- **¿Por qué pedir una fórmula es más seguro que pedirle a la IA el resultado directamente?**
  Respuesta: Porque la cuenta la hace la hoja de cálculo, que no se equivoca sumando. Lo que hay que revisar es que la fórmula haga lo que quieres, y eso se comprueba leyéndola y probándola con un caso conocido.
- **Una fórmula que te dio el asistente da error al pegarla en tu hoja. ¿Cuáles son las dos causas más comunes?**
  Respuesta: El nombre de la función en otro idioma (por ejemplo SUMIF en lugar de SUMAR.SI) y el separador de argumentos (coma en lugar de punto y coma, según la configuración regional).
- **¿Qué es una tabla con «datos ordenados»?**
  Respuesta: Una fila por registro, una columna por dato, un solo tipo de dato por columna y nada más en la tabla: ni totales intermedios, ni notas, ni celdas combinadas.
- **¿Cómo sabes si un asistente calculó de verdad o escribió el número «de memoria»?**
  Respuesta: Si calculó, suele mostrar el código, un aviso de que está analizando o ejecutando código, o un archivo de resultados. Si no hay ninguna señal, asume que lo escribió de memoria.
- **Los porcentajes de un análisis suman exactamente 100 %. ¿Eso prueba que los subtotales están bien?**
  Respuesta: No. El modelo es coherente consigo mismo: si un subtotal está mal, el total y los porcentajes se calculan sobre ese error y siguen sumando 100 %.
- **¿Cuál es el control más barato para detectar un error en un análisis?**
  Respuesta: Comparar el total del análisis con el total de la columna en la fuente (tu hoja o el sistema). Después, la cantidad de filas y una muestra de filas al azar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué algunos programas muestran 0,1 + 0,2 como 0,30000000000000004?
   Pista: busca «aritmética de punto flotante» e «IEEE 754».
2. ¿Qué es la paradoja de Simpson y cómo puede engañar una comparación de promedios entre grupos?
3. ¿Qué es Power Query y en qué se diferencia de limpiar una tabla con fórmulas?
4. ¿Qué es pandas y por qué casi todos los asistentes lo usan para analizar archivos de datos?
5. ¿Qué es un muestreo aleatorio estratificado y cuándo conviene más que elegir filas al azar?
   Pista: busca cómo lo usan los auditores.
6. ¿Desde qué día empieza Excel a contar sus números de fecha, y por qué un CSV con fechas puede abrirse mal en una computadora configurada para otro país?

### Para saber más

- [Lista de funciones de Google Sheets](https://support.google.com/docs/table/25273?hl=es) · referencia
- [Ayuda de LibreOffice Calc](https://help.libreoffice.org/latest/es/text/scalc/main0000.html) · referencia
- [Ciencia de datos: analizar datos con método](https://aaramirez.github.io/ciencia-de-datos/temario.html) · curso
