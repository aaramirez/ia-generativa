---
titulo: "De usarla a adoptarla: la IA en tu equipo"
curso: "IA generativa"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De usarla a adoptarla: la IA en tu equipo

*Que tres personas del equipo usen la IA cada una a su manera no es lo mismo que un equipo que trabaja con IA. Este capítulo arma un plan de 30, 60 y 90 días para pasar del uso individual a una práctica compartida, con reglas claras, pedidos en común y resultados medidos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html.

Llegaste al último capítulo con el informe mensual completo: investigado, redactado, ilustrado, calculado y revisado con ayuda de la IA. Te tomó la mitad del tiempo que antes. Ahora mira a tu alrededor. En tu equipo de ocho personas, dos usan un asistente todos los días con sus cuentas personales, una lo probó una vez y lo dejó porque «inventa cosas», y el resto no sabe si está permitido. Cada uno escribe sus pedidos desde cero. Nadie sabe cuánto tiempo se ahorra, ni cuántos errores se colaron.

Eso es **uso**: personas sueltas que usan una herramienta. **Adopción** es otra cosa: el equipo acordó para qué la usa, con qué reglas, con qué pedidos y cómo sabe si está funcionando. Este capítulo trata de ese paso, a la escala de un equipo, que es donde puedes hacer algo el lunes.

## Del uso individual al uso del equipo

El salto del uso individual al del equipo no es tecnológico: es de acuerdos. La herramienta puede ser la misma; lo que cambia es que el conocimiento deja de estar en la cabeza de cada uno.

> **Imagínalo así.** Piensa en la cocina de una casa donde cada persona cocina a su manera, con sus recetas en la memoria. A veces sale rico, a veces no, y si alguien se va de viaje, nadie sabe hacer su plato. Ahora piensa en la cocina de un restaurante: las recetas están escritas, se sabe qué ingredientes no se usan, el jefe prueba cada plato antes de que salga y al final de la semana se mira qué platos funcionaron. Es la misma cocina; lo que cambió son los acuerdos.

*Diagrama: **Cuatro estados de un equipo con IA.** De izquierda a derecha: uso oculto (cada uno por su cuenta, sin decirlo), uso visible (se habla de la IA, pero sin reglas), práctica del equipo (reglas, pedidos compartidos y una métrica) y proceso cambiado (la tarea ya se hace de otra manera y está escrita así). Debajo de cada estado, la señal que lo delata y el riesgo principal. La flecha de abajo marca lo que hace falta para pasar de uno al siguiente.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html#10-diagrama-1))

El estado más común hoy es el primero, el **uso oculto**: las personas usan asistentes por su cuenta porque les ahorra tiempo, pero no lo dicen porque no saben si está permitido. Es el estado más riesgoso: nadie controla qué datos se pegan en esas herramientas, nadie revisa y lo que una persona aprende no le sirve a nadie más.

La tecnología también cambia en el camino. Las cuentas personales gratuitas sirven para aprender, pero un equipo que adopta la IA suele necesitar una **versión empresarial** del asistente: con **inicio de sesión único** (*single sign-on*, SSO), que usa las mismas credenciales de la empresa; un **panel de administración** donde sistemas da y quita licencias; condiciones de contrato que dicen que los datos no se usan para entrenar modelos; y **registros de auditoría** (*audit logs*), que guardan quién usó qué y cuándo. Esa decisión no la toma el equipo solo: es de sistemas y de la empresa. Lo que sí puede hacer el equipo es pedirla con un caso concreto en la mano.

## Reglas de uso: qué se puede, qué no y qué se revisa

Un equipo necesita reglas de uso escritas, cortas y concretas. No un documento de veinte páginas que nadie lee, sino una página que responda tres preguntas: qué se puede hacer, qué no se puede hacer y qué se revisa siempre. Si tu empresa ya tiene una **política de uso de IA**, las reglas del equipo no la reemplazan: la aterrizan a las tareas del área.

Una forma práctica de escribirlas es como un semáforo:

|  | Ejemplos de reglas para un equipo |
|---|---|
| **Verde: se puede** | Redactar borradores, resumir documentos públicos o internos no confidenciales, mejorar textos propios, pedir fórmulas, preparar reuniones |
| **Amarillo: se puede, con revisión** | Todo lo que va a un cliente o a la dirección; cifras (siempre contra el sistema); textos sobre personas; contratos, solo en la herramienta aprobada |
| **Rojo: no se hace** | Pegar datos personales de clientes o empleados en herramientas no aprobadas; enviar sin revisar; decidir sobre personas con IA; usar cuentas personales para información de la empresa |

Dos reglas más completan la página. La primera dice **quién firma**: la persona que envía el resultado responde por él, como viste en el capítulo 2. La segunda dice **cuándo se avisa** que un texto se hizo con IA: algunas empresas lo piden en documentos para clientes y otras no; lo importante es que el equipo lo tenga acordado.

### Práctica (en el navegador): Las reglas de tu equipo en una página

Vas a escribir un primer borrador de las reglas de uso de tu equipo con un asistente gratuito cualquiera, y a revisarlo como lo haría un jefe exigente. No pongas nombres de clientes, sistemas internos ni datos reales: describe tu área en general.

1. Pide: «Soy parte de un equipo de [área] de [tipo de empresa, en general]. Usamos IA para [tres tareas]. Escribe las reglas de uso del equipo en una página, como un semáforo: verde (se puede), amarillo (se puede con revisión) y rojo (no se hace). Agrega quién firma el resultado y qué datos nunca se pegan. Lenguaje simple, máximo 300 palabras».
2. Revisa el borrador con estas preguntas: ¿cada regla se puede cumplir sin preguntar a nadie?, ¿alguna es tan general que no dice nada («usar con responsabilidad»)?, ¿falta alguna tarea que tu equipo hace?, ¿choca con la política de tu empresa, si existe?
3. Pide al asistente que reescriba las reglas que marcaste como vagas, con un ejemplo concreto cada una.

**Qué observar:** el primer borrador suele tener reglas correctas pero vagas, que suenan bien y no ayudan a decidir. La versión buena tiene ejemplos («resumir el acta de la reunión: verde»; «pegar la base de clientes: rojo»). Fíjate también en si el asistente inventó una ley o una norma para darle peso a las reglas: si cita algo, compruébalo como aprendiste en el capítulo 2.

## Medir: tiempo ahorrado, calidad y errores

Sin una medida, la conversación sobre la IA en el equipo es de impresiones: «a mí me ahorra mucho», «a mí me inventa cosas». Con una medida, es de hechos. No hace falta un sistema complejo: hacen falta tres números por tarea y una **línea base** (*baseline*), que es cuánto toma la tarea hoy, sin IA, medida antes de empezar.

- **Tiempo**: minutos que toma la tarea con IA, **contando la revisión**, frente a la línea base. Es el error de medición más común: anotar solo lo que tarda el asistente en responder.
- **Calidad**: una revisión de una muestra (por ejemplo, cinco resultados por semana) con una lista corta de criterios: ¿está completo?, ¿el tono es correcto?, ¿hubo que reescribir mucho?
- **Errores**: cuántos errores se detectaron en la revisión y, más importante, cuántos se escaparon y llegaron a alguien.

*Diagrama: **El ciclo de medir un caso.** Sigue los números: mides la línea base antes de empezar (①), pruebas el caso con IA durante dos a cuatro semanas (②), registras tiempo, calidad y errores (③) y decides con esos números (④): seguir, ajustar el pedido o las reglas, o dejar el caso. Lo que funciona se comparte con el equipo (⑤) y el ciclo empieza con el siguiente caso. A la derecha, qué se anota en cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html#10-diagrama-2))

> **Laboratorio interactivo: La calculadora de tiempo ahorrado**
>
> Las tareas del equipo del informe mensual, con cuántas veces al mes se hacen, cuánto toman sin IA, cuánto con IA y cuánto la revisión. Mueve los minutos de revisión y la proporción de resultados que hay que rehacer, y mira cómo cambia el ahorro neto de cada tarea y del equipo. Busca el punto en que una tarea deja de convenir.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html#10-lab-2

El laboratorio enseña la cuenta que casi nadie hace. El ahorro no es la diferencia entre el tiempo sin IA y el tiempo con IA: es esa diferencia menos la revisión y menos el tiempo de rehacer lo que salió mal. Una tarea corta que se revisa tanto como se escribe no ahorra nada, aunque el asistente responda en cinco segundos. El informe mensual, en cambio, pasa de seis horas a dos y media de trabajo con IA más una de revisión: el ahorro es grande aunque la revisión sea larga.

### Práctica (en el navegador): Tu línea base en una hoja de cálculo

Vas a armar el registro de una semana para medir una tarea antes y después de usar IA, en cualquier hoja de cálculo. Pega esta tabla de ejemplo desde la celda A1 (con separador de punto y coma):

```
Fecha;Tarea;Con IA (sí/no);Minutos de trabajo;Minutos de revisión;Errores encontrados;Errores que llegaron al destino
03/03;Acta de la reunión;no;40;0;0;0
10/03;Acta de la reunión;no;45;0;0;0
17/03;Acta de la reunión;sí;12;8;2;0
24/03;Acta de la reunión;sí;10;6;1;0
```

1. En H1 escribe «Total» y en H2 la fórmula `=D2+E2`. Cópiala hacia abajo.
2. Calcula el promedio de la columna H para las filas sin IA y para las filas con IA (por ejemplo, con `PROMEDIO.SI` o `AVERAGEIF` sobre la columna C, como viste en el capítulo 7).
3. Escribe en una celda el ahorro por vez: el promedio sin IA menos el promedio con IA.
4. Reemplaza los datos con una tarea tuya y regístrala durante dos o tres semanas.

**Qué observar:** con los datos de ejemplo, el acta toma en promedio 42,5 minutos sin IA y 18 con IA, contando la revisión: el ahorro es de 24,5 minutos por vez. Si hubieras anotado solo los minutos de trabajo, el ahorro parecería de 31,5 minutos. La columna de errores que llegaron al destino es la más importante: mientras esté en cero, la revisión está funcionando.

## Compartir pedidos y aprendizajes

En el capítulo 3 empezaste tu biblioteca de pedidos. En un equipo, esa biblioteca se vuelve compartida, y ahí está la mayor parte del valor: cuando alguien encuentra el pedido que hace bien el acta, los otros siete lo usan al día siguiente.

Hay tres maneras de compartir, de la más simple a la más integrada:

- **Un documento compartido** con los pedidos que funcionan, cada uno con su título, para qué sirve, el pedido listo para copiar, un ejemplo de resultado y quién lo mantiene.
- **Los espacios de trabajo del asistente**: proyectos, asistentes personalizados o «gems» con instrucciones y archivos fijos (capítulo 4), compartidos con el equipo en la versión empresarial. Así nadie tiene que pegar el contexto cada vez.
- **La IA dentro de las herramientas** que el equipo ya usa (el correo, la plataforma de atención, el CRM), configurada por sistemas con los pedidos del equipo.

Los aprendizajes se comparten igual que los pedidos: un rato de quince minutos cada dos semanas para mostrar un caso que funcionó, un error que se escapó y cómo se evitó. Los errores enseñan más que los éxitos, siempre que contarlos no tenga castigo.

> **En la práctica.** **Los campeones del equipo.** En un área de cobranzas, la jefa nombró a dos personas como **campeones** (*champions*): las que más usaban la IA y mejor la explicaban. Tenían dos horas a la semana para mantener la biblioteca de pedidos del equipo, ayudar a quien se trababa y juntar las métricas. En dos meses, el equipo pasó de dos personas que usaban la IA a siete, y la biblioteca, de cero pedidos a dieciocho, cada uno con su ejemplo. El factor decisivo, según el equipo, no fue la herramienta, sino que hubiera alguien a quién preguntar.

## El plan de 30, 60 y 90 días

Con todo lo anterior se arma un plan. El formato de 30, 60 y 90 días sirve porque es lo bastante corto para empezar ya y lo bastante largo para medir algo.

*Diagrama: **El plan de 30, 60 y 90 días.** Tres tramos de izquierda a derecha. En los primeros 30 días se prepara: reglas, línea base y un caso con dos o tres personas. Entre el día 31 y el 60 se prueba y se mide: el caso pasa a todo el equipo y se comparten los pedidos. Entre el 61 y el 90 se decide: el caso que funcionó se escribe como el nuevo proceso y se elige el siguiente. Debajo de cada tramo, el entregable que demuestra que se cumplió.* ([ver el diagrama](https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html#10-diagrama-3))

Tres consejos para que el plan funcione:

1. **Un caso a la vez al principio.** Elegido con la matriz del capítulo 9: frecuente, de bajo riesgo y fácil de revisar. Empezar con cinco casos a la vez es la forma más segura de no medir ninguno.
2. **Un responsable con nombre.** Alguien del equipo (muchas veces el campeón) que junta las métricas y lleva el plan, con tiempo asignado para eso.
3. **Una fecha para decidir.** Al día 90, el equipo mira los números y decide. Dejar un caso «en piloto» para siempre es otra forma de no decidir.

> **Laboratorio interactivo: Arma el plan de tu equipo**
>
> Elige los casos con los que empieza tu equipo, las reglas que acuerdan y las métricas que van a registrar. El plan se arma solo en los tres tramos de 30, 60 y 90 días, y el laboratorio te avisa de los problemas típicos: demasiados casos al mismo tiempo, un caso riesgoso al principio, ninguna regla sobre datos o ninguna línea base.
>
> Se usa en la página: https://aaramirez.github.io/ia-generativa/10-adoptar-en-tu-equipo.html#10-lab-1

## Los límites: lo que conviene seguir haciendo sin IA

Adoptar bien la IA incluye decidir dónde no se usa. No por miedo, sino porque en algunas tareas el valor está justamente en que las haga una persona:

- **Las conversaciones difíciles**: una mala noticia a un cliente, una retroalimentación a un colaborador, una negociación tensa. La IA puede ayudarte a prepararlas; tenerlas es tuyo.
- **Las decisiones sobre personas**: contratar, evaluar, despedir. Ya viste en el capítulo 9 por qué.
- **Lo que tienes que aprender**: si eres nuevo en un tema, escribir tú el primer análisis es la forma de entenderlo. Delegarlo desde el primer día te deja sin criterio para revisar después.
- **Lo que se revisa tanto como se hace**: si la revisión toma lo mismo que la tarea, no hay ahorro, solo riesgo.
- **Lo que requiere un dato que no puedes dar**: si la tarea necesita información que no se puede subir a ninguna herramienta, la IA no tiene con qué trabajar.

> **Un caso real.** **Más IA no siempre es mejor servicio.** En 2024, la empresa sueca de pagos Klarna anunció que su asistente de IA atendía dos tercios de los chats de clientes y hacía el trabajo equivalente a 700 agentes. Un año después, en 2025, su director ejecutivo reconoció que el enfoque en reducir costos había bajado la calidad, y la empresa empezó a contratar personas de nuevo para que cualquier cliente pudiera hablar con un humano. La lección para un equipo es la misma a escala pequeña: medir solo el tiempo ahorrado no basta; la calidad y la experiencia de quien recibe el resultado también son métricas.

## Lo que viene después

Este capítulo se quedó a la escala de un equipo, a propósito. Cuando la IA se adopta en toda la empresa aparecen otras preguntas: qué estrategia sigue la organización, en qué nivel de madurez está, quién decide qué herramientas se compran, cómo se forma a cientos de personas y cómo se mide el retorno de la inversión. Ese es el curso [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html), que retoma el camino donde este termina.

### Recuadro: gobierno, sesgo y regulación

Cuando la IA pasa a ser parte de los procesos, la empresa necesita **gobierno de la IA** (*AI governance*): saber qué IA se usa, para qué, con qué datos y bajo qué controles. Necesita vigilar el **sesgo** en todo lo que toca a personas. Y necesita cumplir una **regulación** que está naciendo, con leyes nuevas en varios países y normas internacionales de gestión de la IA. Nada de eso se resuelve dentro de un equipo, pero un equipo con reglas escritas, un inventario de casos y métricas ya tiene la mitad del trabajo hecho. El detalle está en el curso [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## Pedidos para copiar

### Prompt para la IA: Las reglas del equipo

```
Soy parte de un equipo de [área] y usamos IA para [tareas]. Escribe las reglas de uso del equipo en una página, como un semáforo (verde: se puede; amarillo: con revisión; rojo: no se hace), con un ejemplo concreto en cada regla. Incluye quién firma el resultado y qué datos nunca se pegan en una herramienta no aprobada. No cites leyes ni normas.
```

### Prompt para la IA: El plan de 30, 60 y 90 días

```
Ayúdame a armar el plan de 30, 60 y 90 días para que mi equipo de [cantidad] personas adopte la IA en esta tarea: [tarea]. Hoy toma [minutos] y se hace [veces] al mes. Para cada tramo dame: objetivos, actividades, quién las hace, el entregable y la métrica. Empieza con un solo caso y una línea base. Señala los riesgos del plan.
```

### Prompt para la IA: La ficha de un pedido compartido

```
Convierte este pedido que me funciona en una ficha para la biblioteca del equipo, con: título, para qué sirve, cuándo no usarlo, el pedido con los espacios para completar entre corchetes, un ejemplo de resultado y qué revisar antes de enviar.
[pega aquí el pedido y un resultado]
```

### Prompt para la IA: Leer las métricas del mes

```
Te paso el registro de un mes de uso de IA en mi equipo: tarea, minutos de trabajo, minutos de revisión, errores encontrados y errores que llegaron al destino. Usa análisis de datos o ejecuta código para los cálculos. Dime el ahorro neto por tarea contando la revisión, qué tarea conviene extender, cuál conviene ajustar o dejar y por qué.
[pega o adjunta el registro, sin nombres de personas]
```

## Lo que te llevas

Empezar pequeño, medir y compartir lo que funciona. Un equipo adopta la IA cuando acuerda reglas escritas, comparte sus pedidos, mide el tiempo contando la revisión y decide con números qué caso sigue. El plan de 30, 60 y 90 días es el camino más corto para pasar de personas sueltas que usan una herramienta a un equipo que trabaja distinto. Y con eso termina el curso: la IA como compañera de trabajo, no como oráculo.

### Pruébate

- **¿Qué diferencia hay entre uso y adopción de la IA en un equipo?**
  Respuesta: Uso es que algunas personas usan la herramienta por su cuenta. Adopción es que el equipo acordó para qué la usa, con qué reglas y pedidos compartidos, y mide si funciona.
- **¿Por qué el «uso oculto» es el estado más riesgoso?**
  Respuesta: Porque nadie controla qué datos se pegan en las herramientas, nadie revisa los resultados de forma acordada y lo que una persona aprende no le sirve al resto.
- **¿Qué es una línea base y por qué se mide antes de empezar?**
  Respuesta: Es cuánto toma la tarea hoy, sin IA. Sin ella no hay con qué comparar y el ahorro se vuelve una impresión.
- **¿Qué error de medición es el más común al calcular el tiempo ahorrado?**
  Respuesta: Anotar solo el tiempo de trabajo con IA y olvidar el tiempo de revisión y el de rehacer lo que salió mal.
- **¿Por qué conviene empezar el plan con un solo caso?**
  Respuesta: Porque así se puede medir bien, aprender rápido y decidir con números. Con varios casos a la vez, ninguno se mide de verdad.
- **Nombra dos tareas que conviene seguir haciendo sin IA.**
  Respuesta: Por ejemplo, las conversaciones difíciles, las decisiones sobre personas, lo que necesitas aprender, lo que se revisa tanto como se hace o lo que requiere datos que no se pueden dar a ninguna herramienta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma ISO/IEC 42001 y qué le pide a una organización que gestiona sistemas de IA?
   Pista: busca «sistema de gestión de la inteligencia artificial».
2. ¿Qué propone el marco de gestión de riesgos de IA del NIST (AI RMF) y cuáles son sus cuatro funciones?
3. ¿Qué es la curva de adopción de innovaciones de Everett Rogers y qué son los «adoptantes tempranos»?
4. ¿Qué es el efecto Hawthorne y por qué puede inflar los resultados de un piloto recién empezado?
5. ¿Qué es la prevención de pérdida de datos (DLP, *data loss prevention*) y cómo puede bloquear que alguien pegue datos sensibles en un asistente?

### Para saber más

- [IA en la empresa: de los primeros casos al modelo operativo](https://aaramirez.github.io/adopcion-de-ia/temario.html) · curso
- [IA responsable: gobierno, sesgo y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso
- [Agentes personales: agentes de IA que trabajan para ti](https://aaramirez.github.io/agentes-personales/temario.html) · curso
