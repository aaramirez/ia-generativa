---
titulo: "Código para no programadores"
curso: "IA generativa"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Código para no programadores

*Renombrar cincuenta archivos, unir tres hojas en una o darle formato a la misma tabla cada mes son tareas que una computadora hace en segundos si alguien le escribe las instrucciones. Hoy ese alguien puede ser un asistente de IA, siempre que le describas bien la tarea y pruebes lo que escribe sobre una copia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html.

Cada mes, antes de escribir una sola línea del informe, alguien del equipo pasa casi una hora en tareas que no requieren pensar. Descarga del sistema tres archivos de ventas, uno por zona, con nombres como `export(3).csv`. Les cambia el nombre para saber cuál es cuál. Los copia uno debajo del otro en una sola hoja, borra los encabezados repetidos, le da formato a la tabla y guarda una copia en la carpeta del mes. El mes siguiente, lo mismo.

En el capítulo anterior la IA te ayudó a calcular con fórmulas. Este capítulo da un paso más: pedirle a la IA un pequeño programa que haga la tarea repetitiva por ti. No vas a aprender a programar. Vas a aprender a describir una tarea para que la IA escriba el programa, a leer lo justo para saber qué va a hacer y, sobre todo, a probarlo sin poner en riesgo tus archivos.

## Qué se puede automatizar sin ser programador

Un **script** (guion o secuencia de instrucciones) es un programa corto que le dice a la computadora, paso a paso, qué hacer con archivos, carpetas, hojas o datos. Una **macro** (*macro*) es lo mismo, pero vive dentro de una aplicación de oficina, como Excel, y actúa sobre el documento abierto. Las dos hacen lo que tú harías con el mouse y el teclado, solo que en segundos, sin cansarse y sin saltarse un paso.

> **Imagínalo así.** Piensa en un practicante muy obediente y completamente literal. Le dejas una nota: «a cada archivo de la carpeta ponle adelante la fecha del mes». Lo hace con mil archivos en un minuto y sin errores de tipeo. Pero si la carpeta tenía también la foto de tu credencial, también le pone la fecha, porque la nota decía «cada archivo». No pregunta, no duda y no avisa. Un script es esa nota: hace exactamente lo que dice, que no siempre es lo que quisiste decir.

Hay varias herramientas para automatizar, de la más simple a la más seria. Conviene conocerlas porque el pedido a la IA cambia según la que uses:

- **Fórmulas** de la hoja de cálculo, que viste en el capítulo 7: calculan, pero no mueven ni crean archivos.
- **Macros**: en Excel de escritorio se escriben en **VBA** (*Visual Basic for Applications*, el lenguaje de macros de Microsoft Office); en Excel para la web, en **Office Scripts**; en Google Sheets, en **Apps Script**, y en LibreOffice, en LibreOffice Basic. Todas ordenan, dan formato, copian entre hojas o generan un documento por fila.
- **Scripts de la línea de comandos**: en Windows, **PowerShell**; en macOS y Linux, la terminal con **Bash** o **zsh**. Son ideales para archivos y carpetas: renombrar, mover, unir, listar.
- **Scripts en Python**, el lenguaje que la IA usa por defecto para casi todo lo que tiene datos. Requieren instalar Python en tu computadora, cosa que en muchas empresas solo puede hacer el área de sistemas.
- **Plataformas de automatización sin código** (*no-code*): Power Automate, Zapier, Make o n8n, como ejemplos del mercado. Encadenan un **disparador** (*trigger*), por ejemplo «llega un correo con adjunto», con una o varias **acciones**, como «guardar el adjunto en la carpeta del mes y avisar en el chat del equipo». Se conectan con otros sistemas mediante sus **API** (*application programming interface*, interfaz de programación), la puerta por la que un programa le habla a otro.

*Diagrama: **Cinco escalones para automatizar.** De izquierda a derecha, las herramientas van de la que menos puede romper a la que más alcance tiene: la fórmula, la macro, el script, el flujo sin código y la aplicación que construye el área de sistemas. Lee cada columna de arriba abajo: dónde vive, un ejemplo del informe mensual, qué puede tocar y quién la mantiene. La franja de abajo marca dónde termina lo que puedes hacer tú solo y empieza lo que conviene hablar con sistemas.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html#08-diagrama-1))

¿Qué tareas son buenas candidatas? Las que cumplen tres condiciones: se repiten (cada día, cada semana, cada cierre de mes), siguen siempre los mismos pasos y tienen una entrada y una salida que puedes describir con un ejemplo. Renombrar archivos, unir varias hojas en una, separar una hoja grande en una por zona, convertir formatos, generar una carta por cliente a partir de una tabla, limpiar columnas o mover adjuntos a una carpeta son ejemplos clásicos. En cambio, una tarea que cada vez requiere decidir algo distinto no es para un script: es para ti, con la IA como ayuda para pensar.

## Pedir un script: la entrada, la salida y un ejemplo

En el capítulo 3 aprendiste que un buen pedido tiene contexto, rol, ejemplos y formato. Un pedido de código es un caso especial: el ejemplo pasa a ser la pieza más importante, porque un programa no entiende intenciones, solo casos concretos.

Un pedido de script completo responde seis preguntas:

1. **Dónde va a correr.** Windows con PowerShell, macOS con la Terminal, Excel de escritorio, Google Sheets. Sin este dato, la IA elige por ti y muchas veces elige Python, que quizá no tengas.
2. **La entrada.** Qué archivos, en qué carpeta, con qué nombres y qué columnas. Lo mejor es pegar las dos o tres primeras filas reales, con los datos cambiados si son sensibles.
3. **La salida.** Qué archivo se crea, con qué nombre, con qué columnas y en qué orden.
4. **Un ejemplo de entrada y su salida esperada.** «Si entra `export(3).csv` con la zona Norte, sale `2026-03_ventas-norte.csv`.» Este ejemplo vale más que tres párrafos de explicación.
5. **Los casos raros.** Qué hacer si falta un archivo, si una fila viene vacía, si ya existe un archivo con ese nombre.
6. **Los límites.** «No borres nada», «no sobrescribas archivos existentes», «antes de cambiar, muestra lo que harías».

Y cierra siempre con dos pedidos: que te explique el script línea por línea en lenguaje simple, y que te diga paso a paso cómo ejecutarlo.

*Diagrama: **Del pedido al script en uso.** Sigue los números. Tú describes la tarea con su ejemplo (①). La IA escribe el script y su explicación (②). Tú lees la explicación y preguntas por las líneas que borran, mueven o sobrescriben (③). Lo ejecutas primero en modo de simulación o sobre una copia (④) y comparas el resultado con tu ejemplo (⑤). Si algo no coincide, vuelves a ② con el mensaje de error exacto. Solo cuando coincide lo usas con los archivos reales, con respaldo (⑥). A la derecha, cuánto tiempo suele tomar cada fase.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html#08-diagrama-2))

> **Laboratorio interactivo: Describe la tarea y córrela sobre archivos de prueba**
>
> La tarea es la del informe mensual: unir los tres archivos de ventas en uno solo. Activa o desactiva las piezas del pedido (dónde corre, la entrada, la salida con ejemplo, los casos raros) y mira cómo cambia el script que escribe el asistente. Después pulsa «Ejecutar sobre los archivos de prueba» y compara el archivo que resulta con el que esperabas.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html#08-lab-1

Fíjate en lo que muestra el laboratorio: con un pedido vago, el script corre sin errores y aun así entrega un archivo equivocado, con los encabezados repetidos en medio de los datos o con el archivo de otro mes mezclado. Un programa que «funciona» no es lo mismo que un programa que hace lo que querías. La única forma de saberlo es compararlo con un ejemplo cuyo resultado ya conoces.

### Práctica (en la terminal): Tu primer script, en una carpeta de prueba

Vas a crear una carpeta con tres archivos vacíos, pedirle a un asistente un comando para renombrarlos y ejecutarlo primero en modo de simulación. Sirve cualquier asistente gratuito. Nada de esto toca tus archivos reales.

Primero abre la terminal (en Windows, PowerShell) y crea la carpeta de prueba con estos comandos, uno por uno:

```
# Windows (PowerShell)
mkdir $HOME\prueba-ia
cd $HOME\prueba-ia
New-Item -ItemType File ventas-norte.csv, ventas-sur.csv, ventas-centro.csv
Get-ChildItem

# macOS y Linux
mkdir ~/prueba-ia
cd ~/prueba-ia
touch ventas-norte.csv ventas-sur.csv ventas-centro.csv
ls
```

1. Pídele al asistente: «Estoy en [Windows con PowerShell / macOS con la Terminal / Linux]. En la carpeta actual tengo ventas-norte.csv, ventas-sur.csv y ventas-centro.csv. Quiero agregar el prefijo 2026-03_ al nombre de cada archivo .csv. Ejemplo: ventas-norte.csv pasa a llamarse 2026-03_ventas-norte.csv. Dame primero un comando que solo muestre lo que haría, sin cambiar nada, y después el comando real. Explícame cada parte».
2. Ejecuta el comando de simulación y lee lo que dice que haría. Después ejecuta el comando real y lista la carpeta de nuevo.
3. Compara con estos comandos, que hacen lo mismo (el primero de cada grupo simula; el segundo cambia los nombres):

```
# Windows (PowerShell)
(Get-ChildItem *.csv) | Rename-Item -NewName { "2026-03_" + $_.Name } -WhatIf
(Get-ChildItem *.csv) | Rename-Item -NewName { "2026-03_" + $_.Name }
Get-ChildItem

# macOS y Linux
for f in *.csv; do echo mv "$f" "2026-03_$f"; done
for f in *.csv; do mv -n "$f" "2026-03_$f"; done
ls
```

**Qué observar:** en Windows, la simulación usa el parámetro `-WhatIf` y escribe una línea que empieza con «WhatIf» por cada archivo, sin cambiar nada; en macOS y Linux, el truco es poner `echo` delante de `mv`, para que el comando se escriba en lugar de ejecutarse. Fíjate en si el asistente te ofreció una simulación sin que tuvieras que explicarle cómo, y en si su comando se parece al de arriba. Si lo ejecutas dos veces, ¿qué pasa con los nombres? Esa pregunta es un caso raro que tu pedido no cubría. Cuando termines, puedes borrar la carpeta `prueba-ia` desde el explorador de archivos.

## Macros de hojas de cálculo y automatizaciones de oficina

La parte del informe que ocurre dentro de la hoja (ordenar por zona, poner los montos con separador de miles, pintar de rojo lo que bajó, crear una pestaña por zona) es terreno de las macros. Hay dos maneras de conseguir una.

La primera es la **grabadora de macros** (*macro recorder*) de Excel o de LibreOffice: la activas, haces la tarea una vez con el mouse y la grabadora escribe el código por ti. Es una buena forma de empezar, pero graba todo literalmente: si hiciste clic en la celda D14, la macro siempre irá a D14, aunque el mes siguiente la tabla tenga más filas. La segunda manera es pedírsela a la IA, describiendo la hoja como aprendiste en el capítulo anterior: nombre de la pestaña, qué hay en cada columna y desde qué fila empiezan los datos. Una tercera, la mejor de las dos, es combinarlas: grabas la macro y le pides a la IA que la explique y la haga funcionar con cualquier cantidad de filas.

Tres cosas propias de las macros que conviene saber antes de usarlas:

- **No tienen «deshacer».** Lo que una macro cambia no se revierte con Ctrl+Z. Antes de correrla, guarda una copia del archivo.
- **Viven dentro del archivo.** Un Excel con macros se guarda con otra extensión (`.xlsm`) y, al abrirlo, el programa te pregunta si quieres habilitarlas.
- **Son una puerta de entrada de virus.** Por eso Office bloquea las macros de los archivos que llegan por correo o se descargan de internet. Nunca habilites las macros de un archivo que no esperabas, aunque parezca venir de alguien conocido.

Fuera de la hoja, las plataformas sin código automatizan lo que pasa entre aplicaciones: guardar los adjuntos de un correo en una carpeta, avisar en el chat del equipo cuando llega un formulario, crear una tarea cuando alguien completa una solicitud. La IA ayuda aquí de dos maneras: describe el flujo que necesitas y te dice qué disparador y qué acciones usar, y muchas de estas plataformas ya incluyen un asistente que arma el flujo a partir de una frase. La lógica de prueba es la misma que con un script: primero con datos de prueba, después con los reales.

### Práctica (en el navegador): Pide una macro y léela antes de usarla

Vas a pedir una macro para la tabla de ventas del capítulo 7 y a revisar qué hace cada línea. No hace falta ejecutarla: el objetivo es aprender a leerla.

1. En un asistente gratuito cualquiera, pide: «Escribe una macro para [Excel de escritorio en VBA / Google Sheets en Apps Script / LibreOffice Calc]. La hoja se llama Ventas y tiene en A1:E1 los encabezados Fecha, Vendedor, Zona, Producto y Monto; los datos empiezan en la fila 2 y la cantidad de filas cambia cada mes. La macro debe ordenar por Zona y luego por Monto de mayor a menor, poner la columna Monto con separador de miles y crear una pestaña nueva por cada zona con sus filas. No debe borrar ni modificar la hoja Ventas salvo para ordenarla».
2. Pide después: «Explícame la macro línea por línea, en lenguaje simple. Marca con [CAMBIA] cada línea que modifica o borra datos, y dime qué pasa si la ejecuto dos veces seguidas».
3. Si usas Google Sheets o LibreOffice y quieres probarla, hazlo en una hoja nueva donde pegues solo los datos de ejemplo del capítulo 7.

**Qué observar:** cuenta cuántas líneas quedaron marcadas con [CAMBIA]: esas son las que hay que entender sí o sí. Fíjate sobre todo en la respuesta sobre ejecutarla dos veces: si la macro intenta crear pestañas que ya existen, suele fallar o duplicarlas, y un buen asistente lo avisa y te propone cómo evitarlo. Si el asistente usó otro lenguaje que el que pediste, díselo: es una señal de que hay que revisar el resto con más cuidado.

## Probar con una copia, nunca con el original

Esta es la regla que separa una automatización útil de un desastre. Un script equivocado no se equivoca una vez: se equivoca con cada archivo, en un segundo, y sin papelera de reciclaje. Cuando un comando de la terminal borra o sobrescribe un archivo, el archivo no va a la papelera: desaparece.

> **Imagínalo así.** Antes de un estreno, la compañía de teatro hace un ensayo general con vestuario, luces y música, pero sin público. Si se cae un decorado, se arregla y no pasa nada. Un script merece lo mismo: un ensayo completo con todo igual que el día real, salvo lo único que no se puede reemplazar, que son tus archivos originales.

La rutina de prueba tiene cuatro piezas, y conviene pedirle a la IA que la incluya desde el principio:

- **Datos de prueba pequeños con resultado conocido.** Tres archivos de cinco filas cada uno, armados por ti, de los que sabes exactamente qué debería salir.
- **Una carpeta de copia.** Copias los archivos reales a una carpeta de trabajo y corres el script ahí. Si algo sale mal, los originales siguen intactos.
- **Un modo de simulación** (*dry run*): el script dice lo que haría sin hacerlo. En PowerShell muchos comandos aceptan `-WhatIf`; en otros casos, pídele a la IA que agregue una opción que solo escriba la lista de cambios.
- **Una comparación al final**: cuántos archivos o filas había antes y cuántos hay después, y si el total de la columna principal es el mismo. Es la misma rutina de comprobación del capítulo 7, aplicada al resultado del script.

> **Laboratorio interactivo: El ensayo general**
>
> El asistente escribió un script para ponerle a cada archivo de la carpeta el nombre de su zona y su mes. Tiene un error que no se ve al leerlo. Elige cómo correrlo (sobre los originales, sobre una copia o en modo de simulación) y mira qué pasa con cada archivo. Después corrige el pedido y vuelve a probar.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html#08-lab-2

El error del laboratorio es de los más comunes: dos archivos terminan con el mismo nombre nuevo y el segundo **sobrescribe** al primero. En los originales, uno de los dos se pierde sin ningún mensaje de error. En la copia, lo notas al contar los archivos. En la simulación, lo ves antes de que pase, porque la lista muestra dos veces el mismo destino.

> **Un caso real.** **Las filas que no cabían.** En octubre de 2020, la agencia de salud pública de Inglaterra descubrió que casi 16.000 casos positivos de covid-19 no se habían informado a tiempo. Un proceso automático pasaba los resultados de los laboratorios, que llegaban como archivos de texto, a una plantilla en un formato antiguo de Excel (`.xls`) que admite como máximo 65.536 filas. Lo que no cabía se descartaba sin aviso. El proceso no daba error: simplemente entregaba menos filas de las que recibía. La lección vale para cualquier automatización, grande o chica: compara siempre cuántos registros entran y cuántos salen.

## Cuándo pedir ayuda al equipo de sistemas

Que la IA te permita escribir un script no significa que todos los scripts te correspondan. Hay automatizaciones personales, que solo tocan tus archivos y que solo usas tú, y hay automatizaciones que tocan sistemas de la empresa o de las que dependen otras personas. Las segundas son terreno del área de sistemas, o al menos hay que hablarlas con ella.

Cuando una automatización crece sin que sistemas lo sepa, se forma lo que en el área de tecnología llaman **TI en la sombra** (*shadow IT*): procesos importantes que dependen de un archivo en la computadora de una persona, que nadie más entiende y que dejan de funcionar el día que esa persona se va de vacaciones o cambia la contraseña.

*Diagrama: **¿Lo hago yo o hablo con sistemas?** Sigue las preguntas de arriba abajo. Basta un «sí» en cualquiera de las cinco para que la respuesta sea hablar con sistemas antes de seguir: escribe en un sistema de la empresa, usa contraseñas o claves de acceso, maneja datos personales o confidenciales, corre solo y sin supervisión, u otras personas dependen del resultado. Si llegas abajo con cinco «no», es una automatización personal: hazla tú, con copia y simulación.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/08-codigo-para-no-programadores.html#08-diagrama-3))

Pedir ayuda no es renunciar a la idea. Llegas con algo muy valioso: la tarea descrita, el ejemplo de entrada y salida y un prototipo que funciona sobre datos de prueba. Para sistemas, eso ahorra semanas de entender qué necesitas. Y hay señales para pedir ayuda que no dependen del riesgo, sino de ti: si el asistente te pide instalar programas, si el script tiene más de una o dos pantallas que no entiendes, o si llevas una hora corrigiendo errores sin avanzar, es momento de buscar a alguien que sepa.

> **En la práctica.** **El informe que se arma solo, con permiso.** En un área comercial, una analista tenía un script de PowerShell, escrito con ayuda de un asistente, que unía los tres archivos de ventas, comprobaba el total contra la suma de los originales y dejaba el resultado en la carpeta del mes. Le ahorraba casi una hora cada cierre. Cuando su jefe pidió que corriera solo cada día 1 y que tomara los datos directamente del sistema de ventas, ella llevó el script y sus archivos de prueba al área de sistemas. Sistemas lo convirtió en una tarea programada con una cuenta de servicio propia y un registro de cada ejecución. La idea y el ejemplo fueron de ella; la conexión con el sistema y el mantenimiento, de sistemas.

## Programar como profesional es otro curso

Este capítulo cubre la automatización personal: scripts cortos, macros y flujos que entiendes y que pruebas tú. Los programadores usan la IA de otra manera y a otra escala: asistentes integrados en su editor de código y **agentes de programación** (*coding agents*) que leen un proyecto completo, proponen cambios en muchos archivos, ejecutan las pruebas y corrigen sus propios errores. Ese trabajo tiene sus propias prácticas (revisión de código, pruebas automáticas, control de versiones) y está en el curso [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html). Si lo que quieres es aprender a programar desde cero, el camino es [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html), y para dominar la terminal, [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html).

## Pedidos para copiar

### Prompt para la IA: Un script con entrada, salida y ejemplo

```
Necesito un script para [Windows con PowerShell / macOS con la Terminal / Linux / Python, si ya lo tengo instalado].
Entrada: [carpeta, nombres de archivo, formato y las primeras filas de ejemplo].
Salida: [qué archivo se crea, con qué nombre y qué columnas].
Ejemplo: si entra [ejemplo de entrada], debe salir [ejemplo de salida].
Casos raros: [archivo que falta, filas vacías, nombres repetidos].
Reglas: no borres ni sobrescribas nada; incluye un modo de simulación que solo muestre lo que haría; al final, muestra cuántos archivos o filas había antes y cuántos hay después.
Explícame el script línea por línea en lenguaje simple y dime paso a paso cómo ejecutarlo.
```

### Prompt para la IA: Leer un script antes de correrlo

```
Te pego un script que [me pasaron / escribí con otro asistente]. No lo cambies todavía. Explícame qué hace, paso a paso, en lenguaje simple. Marca con [CAMBIA] las líneas que modifican, mueven, sobrescriben o borran algo, y con [RED] las que se conectan a internet o a otro sistema. Dime qué pasa si lo ejecuto dos veces seguidas.
[pega aquí el script]
```

### Prompt para la IA: Corregir con el error exacto

```
Ejecuté el script en [sistema] y apareció este mensaje de error, copiado tal cual:
[pega aquí el error completo]
Esto es lo que había en la carpeta antes de ejecutarlo: [lista]. Explícame qué significa el error y corrige el script. Muéstrame solo las líneas que cambiaste y por qué.
```

### Prompt para la IA: Preparar la conversación con sistemas

```
Tengo un script que automatiza [tarea] y quiero que el área de sistemas lo convierta en un proceso de la empresa. Escribe una descripción de una página con: el objetivo, la entrada y la salida con un ejemplo, la frecuencia, los sistemas y datos que toca, los riesgos que ves y las pruebas que ya hice.
[pega aquí el script y tus notas]
```

## Lo que te llevas

Describe la tarea con un ejemplo de entrada y de salida, y prueba siempre sobre una copia. La IA escribe el código en segundos; tu trabajo es describir bien el caso, entender qué líneas cambian algo y ensayar antes de tocar los originales. Y cuando la automatización toca sistemas, datos sensibles o el trabajo de otros, el siguiente paso es hablar con el área de sistemas, con tu prototipo en la mano.

### Pruébate

- **¿Qué pieza de un pedido de script es la más importante y por qué?**
  Respuesta: Un ejemplo concreto de entrada con su salida esperada. Un programa no entiende intenciones, solo casos; el ejemplo le dice exactamente qué hacer y a ti te permite comprobar el resultado.
- **¿Qué es un modo de simulación (*dry run*) y cómo se pide en PowerShell?**
  Respuesta: Es una forma de ejecutar el script para que diga lo que haría sin hacerlo. En PowerShell, muchos comandos aceptan el parámetro -WhatIf; en Bash se suele poner echo delante del comando.
- **¿Por qué un script que corre sin errores puede estar mal?**
  Respuesta: Porque «sin errores» solo significa que la computadora pudo ejecutar las instrucciones, no que esas instrucciones hagan lo que querías. Hay que comparar el resultado con un ejemplo conocido.
- **Una macro de Excel reorganizó mal tu hoja. ¿Puedes deshacerlo con Ctrl+Z?**
  Respuesta: No. Lo que hace una macro no se deshace con Ctrl+Z; por eso se guarda una copia del archivo antes de ejecutarla.
- **Nombra tres señales de que una automatización debe hablarse con el área de sistemas.**
  Respuesta: Por ejemplo: escribe en un sistema de la empresa, usa contraseñas o claves, maneja datos personales o confidenciales, corre sola sin supervisión, u otras personas dependen de su resultado.
- **¿Qué control simple habría detectado a tiempo el caso de las filas que no cabían?**
  Respuesta: Comparar cuántos registros entraban al proceso con cuántos salían. Si salen menos de los que entran, algo se perdió.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una expresión regular (*regular expression*) y por qué aparece tanto en los scripts que renombran archivos o limpian textos?
   Pista: busca «expresiones regulares para principiantes» y prueba un sitio como regex101.
2. ¿Qué es la política de ejecución (*execution policy*) de PowerShell y por qué a veces impide correr un script descargado?
3. ¿Qué es Git y por qué los programadores guardan cada versión de sus scripts en lugar de sobrescribir el archivo?
4. ¿Qué es la automatización robótica de procesos (RPA) y en qué se diferencia de un script o de una macro?
5. ¿Qué es una cuenta de servicio y por qué sistemas no deja que una tarea programada corra con la contraseña de una persona?

### Para saber más

- [Ingeniería de software: programar con asistentes y agentes de IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html) · curso
- [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html) · curso
- [Documentación de Rename-Item en PowerShell](https://learn.microsoft.com/es-es/powershell/module/microsoft.powershell.management/rename-item) · referencia
- [Descripción general de Apps Script](https://developers.google.com/apps-script/overview?hl=es) · referencia
