---
titulo: "Análisis descendente: de un problema grande a pasos pequeños"
curso: "Fundamentos de programación"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis descendente: de un problema grande a pasos pequeños

*Al cerrar la tienda, Amparo quiere un reporte: cuántas ventas hubo, cuánto suman, cuál fue la mayor, cuál la menor y cuánto se vendió en promedio. Es el problema más grande que ha enfrentado la caja hasta ahora, y escribirlo de corrido, línea tras línea, es la forma más segura de perderse. En este capítulo aprendes a hacerlo como lo hacen los programadores: partes el enunciado en subproblemas, refinas cada uno hasta que sea obvio y conviertes cada paso en una función. Al final tienes el reporte completo, un árbol que explica cómo está hecho y un criterio para saber cuándo un paso ya es del tamaño justo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html.

## El problema: el reporte de fin de día de la tienda

Son las ocho de la noche y Tienda Amparo cierra. Amparo abre el cuaderno en la página del día y hace sus cuentas: cuenta los renglones, los suma, busca la venta más grande y la más chica, y saca el promedio. Si encuentra un renglón con un monto absurdo, como un cero escrito por error, lo tacha y no lo cuenta. Tarda un buen rato y, cuando está cansada, se equivoca.

Quiere que la caja lo haga por ella. Dicho como un encargo, el problema es este:

> Al final del día, el programa pide las ventas una por una hasta que se escribe «fin». Rechaza las de 0 o menos. Después muestra un reporte con cuántas ventas se registraron, cuántas se rechazaron, el total, la mayor, la menor y el promedio, cada monto con dos decimales.

Con las ventas del día de ejemplo, 12,50, 3,75, 8,20, 1,10, 25,00 y 4,60 USD, el reporte debe decir: 6 ventas registradas, 0 rechazadas, total 55,15 USD, mayor 25,00 USD, menor 1,10 USD y promedio 9,19 USD (el valor exacto es 9,191666…, redondeado a dos decimales).

> **Imagínalo así.** Cuando alguien te dice «organiza el cumpleaños de la abuela», no empiezas comprando globos. Primero lo partes: invitados, lugar, comida, torta. Después cada parte se parte otra vez: la comida es decidir el menú, comprar y cocinar. Sigues partiendo hasta que cada tarea es algo que sabes hacer sin pensarlo, como «llamar a la tía Rosa». El reporte de Amparo se resuelve igual.

El capítulo 2 presentó el modelo de entrada, proceso y salida. Aquí la entrada y la salida están claras desde el principio: entran ventas y sale un reporte. Lo que no está claro es el centro. ¿Qué pasos hay entre una cosa y la otra? Este capítulo responde esa pregunta con un método.

*Diagrama: **El problema del reporte en el modelo de entrada, proceso y salida.** A la izquierda, en naranja, la hoja del cuaderno con las seis ventas del día y la palabra `fin`. A la derecha, en verde, el reporte que se espera, con sus seis líneas y las cifras exactas. En el centro, un recuadro punteado vacío con una pregunta: ¿qué pasos hay aquí dentro? Las flechas dicen el orden: primero entran las ventas, al final sale el reporte.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-1))

Una aclaración antes de empezar. Todavía no tienes listas (llegan en el capítulo 9), así que el programa no puede guardar todas las ventas para mirarlas después. Las procesa como el cierre de caja del capítulo 5: pide una, la usa y pide la siguiente. Esa restricción va a importar en la quinta sección.

## Análisis descendente: del enunciado a una lista de subproblemas

Frente a un problema grande, la tentación es abrir el editor y empezar a escribir por la primera línea. Funciona con programas de cinco líneas. Con uno de cincuenta, a la mitad ya no recuerdas qué venía después.

El **análisis descendente** (*top-down design*, diseño de arriba hacia abajo) es el método contrario. Se empieza por el problema entero, escrito en una frase, y se pregunta: ¿en qué partes más chicas se divide? Cada parte es un **subproblema** (*subproblem*): un problema más pequeño que, resuelto junto con los demás, resuelve el de arriba. Después se hace lo mismo con cada subproblema, nivel por nivel, de lo general a lo particular.

El nombre «descendente» viene de la forma de trabajar: se baja desde el problema completo hacia los detalles. La idea se volvió una práctica estándar en los años setenta. En 1971, el suizo Niklaus Wirth, que después creó el lenguaje Pascal, publicó un artículo que se sigue citando, «Program Development by Stepwise Refinement» (desarrollo de programas por refinamiento paso a paso), en la revista Communications of the ACM.

Para el reporte, la primera pregunta es: ¿qué hay que hacer para cerrar el día? Volviendo a leer el enunciado, salen cuatro cosas:

```
Cerrar el día y dar el reporte:
    pedir cada venta, hasta «fin»
    revisar que la venta sea válida
    llevar las cuentas: sumar, contar, mayor, menor y rechazadas
    imprimir el reporte
```

Es **pseudocódigo** (*pseudocode*), como en el capítulo 1: el algoritmo en palabras, sin preocuparse por la forma exacta de Python. Fíjate en lo que **no** hace este primer nivel. No dice cómo se pide una venta, ni cómo se decide si es válida, ni cómo se calcula el promedio. Solo nombra las partes y dice en qué orden van. Cada una es una promesa: «esto se resuelve después».

Esa forma de pensar tiene una ventaja enorme: en cada momento te ocupas de una sola cosa. Mientras decides las cuatro partes, no piensas en decimales. Cuando bajes a imprimir el reporte, ya no pensarás en cómo se pidieron las ventas.

Existe también el camino inverso, el **diseño ascendente** (*bottom-up design*): se empieza por piezas chicas que seguro harán falta, como una función que da formato a un monto, y se arma el programa juntándolas. En la práctica, los programadores combinan los dos. Pero cuando el problema es nuevo y no sabes por dónde empezar, de arriba hacia abajo es el camino más seguro, porque nunca pierdes de vista para qué sirve cada pieza.

## Refinamiento paso a paso: detallar hasta que cada paso sea una instrucción

Tienes cuatro partes con nombre. Ahora toca bajar un nivel en cada una. El **refinamiento paso a paso** (*stepwise refinement*) consiste en tomar un paso y reescribirlo con más detalle, sin cambiar lo que hace, y repetir hasta que cada línea sea algo que la computadora entiende.

> **Imagínalo así.** Piensa en las indicaciones para llegar a la tienda. Para alguien del barrio basta con «la tienda de Amparo». Para alguien de otra ciudad: «baja en la parada del mercado, camina dos cuadras hacia la iglesia, es la de la puerta verde». Para un repartidor nuevo, con el mapa en la mano: calle, número, entre qué esquinas. Las tres indicaciones llevan al mismo lugar; cada una tiene más detalle que la anterior. Refinar es pasar de la primera a la última.

El cierre del día, refinado en tres niveles, queda así. En el primero, en palabras, son dos pasos: registrar las ventas del día e imprimir el reporte. En el segundo, cada paso se abre:

```
Empezar con el total, la cantidad, la mayor, la menor y las rechazadas en cero.
Pedir una venta.
Mientras no sea «fin»:
    si es válida:
        sumarla al total, contarla y ver si es la mayor o la menor
    si no:
        contarla como rechazada
    pedir la siguiente
Imprimir el reporte con lo que se juntó.
```

Algunas de estas líneas ya son instrucciones de Python con otra ropa: «sumarla al total» es `total = total + monto`, el acumulador del capítulo 5. Otras todavía no: «pedir una venta», «es válida» e «imprimir el reporte» esconden varios pasos. Esas son las que se siguen refinando. El tercer nivel ya es código, y las líneas que esconden pasos se escriben como llamadas a funciones que todavía no existen:

```
def cerrar_dia():
    total = 0
    cantidad = 0
    rechazadas = 0
    mayor = 0
    menor = 0
    texto = pedir_venta()
    while texto != "fin":
        monto = float(texto)
        if es_valida(monto):
            total = total + monto
            cantidad = cantidad + 1
            if cantidad == 1:
                mayor = monto
                menor = monto
            mayor = max(mayor, monto)
            menor = min(menor, monto)
        else:
            rechazadas = rechazadas + 1
        texto = pedir_venta()
    imprimir_reporte(cantidad, rechazadas, total, mayor, menor)
```

`max` y `min` son las funciones integradas del capítulo 7. El `if cantidad == 1` resuelve un detalle: con la primera venta todavía no hay con qué comparar, así que la primera es a la vez la mayor y la menor.

*Diagrama: **Refinamiento paso a paso del cierre del día.** Tres columnas, de izquierda a derecha, unidas por flechas que dicen «refinar». Nivel 1, en palabras: dos pasos. Nivel 2, más detalle: el mismo algoritmo con el bucle, la decisión y los acumuladores, todavía en español. Nivel 3, en azul: el código de Python, abreviado (faltan las líneas de la menor y el caso de la primera venta). Compara una línea de la columna del medio con su vecina de la derecha: dicen lo mismo con distinta precisión.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-3))

¿Cuándo se para de refinar? Cuando cada paso es una instrucción del lenguaje o la llamada a una función que ya existe. `es_valida(monto)` todavía no existe, así que hay que refinarla. Pero su refinamiento es inmediato: una venta es válida si es mayor que cero, `return monto > 0`. Ahí se para. Con «imprimir el reporte», en cambio, hay que bajar un nivel más: escribir un encabezado, dar formato a cada monto y calcular el promedio.

Si dibujas todos los niveles juntos, con cada paso conectado a los pasos en que se dividió, aparece un árbol. La raíz es el problema entero; las hojas, los pasos que ya no hace falta partir.

*Diagrama: **El árbol de refinamiento del reporte.** Arriba, la raíz, `cerrar_dia()`. En el segundo nivel, sus cuatro partes: tres son funciones y una, la de sumar, contar, mayor y menor, va punteada porque ya son instrucciones sueltas. En el tercer nivel, las tres partes de `imprimir_reporte`. El azul marca los pasos que se parten; el verde, las hojas. Léelo hacia abajo preguntando «¿cómo?» y hacia arriba preguntando «¿para qué?».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-2))

## Del árbol de subproblemas a las funciones

El árbol no es solo un dibujo para entender el problema: es el plano del programa. La regla es directa. Cada caja del árbol es una función, y cada línea que baja de una caja a otra es una llamada: la función de arriba llama a las de abajo.

*Diagrama: **Del árbol a las funciones.** A la izquierda, el árbol en pequeño: `cerrar_dia` y sus tres funciones hijas. A la derecha, el código, con una definición por caja y el mismo color. En el cuerpo de `cerrar_dia` aparecen en negrita las llamadas a `pedir_venta`, `es_valida` e `imprimir_reporte`: son las ramas del árbol. Abajo, la única línea que no está dentro de una función, `cerrar_dia()`, arranca todo.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-4))

Esto sugiere una forma de trabajar muy práctica: escribir el programa con la misma forma del árbol, nivel por nivel, y hacerlo correr desde el primer día. Para eso se usan **esqueletos** (*stubs*, también llamados funciones de relleno): funciones que ya tienen su nombre y sus parámetros, pero cuyo cuerpo es provisional. En lugar de hacer su trabajo, avisan que falta y devuelven un valor que permite seguir. Este es el primer nivel del reporte, con `cerrar_dia` escrita y sus tres funciones hijas como esqueletos:

```
def pedir_venta():
    print("(por refinar: pedir una venta)")
    return "fin"

def es_valida(monto):
    return True  # por refinar

def imprimir_reporte(cantidad, rechazadas, total, mayor, menor):
    print("(por refinar: imprimir el reporte)")

# … aquí va cerrar_dia, completa, como en la sección anterior …

cerrar_dia()
```

```
(por refinar: pedir una venta)
(por refinar: imprimir el reporte)
```

No calcula nada todavía, pero corre de principio a fin. El esqueleto de `pedir_venta` devuelve `"fin"`, así que el bucle termina en la primera vuelta; el de `imprimir_reporte` avisa en lugar de imprimir. Lo importante es que la estructura ya está probada: las funciones se llaman en el orden correcto y con los argumentos que esperan. A partir de aquí, refinas una función a la vez y vuelves a correr. Si algo falla, sabes que está en lo último que tocaste.

El laboratorio arma el programa a partir del árbol. Cada paso que tocas pasa de esqueleto a función refinada, y el código de abajo cambia en el momento.

> **Laboratorio interactivo: Árbol de refinamiento: despliega cada paso del reporte en subpasos y mira cómo el árbol se convierte en código**
>
> Empiezas solo con la raíz. Toca «Cerrar el día» para refinarla: aparecen sus subpasos y el programa gana la función `cerrar_dia` completa, con las demás como esqueletos. Sigue refinando en el orden que quieras y ejecuta el programa en cada etapa: siempre corre, aunque esté a medias. La lectura cuenta cuántas funciones están refinadas, cuántos niveles del árbol se ven y qué falta. Con el árbol completo, el resultado debe ser el mismo reporte del enunciado.
>
> Toca un paso para refinarlo o plegarlo. «Por refinar» es un esqueleto que devuelve un valor provisional; «refinado» es el código de verdad.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-lab-1

### Práctica (en el navegador): Refina el reporte en otro orden y rómpelo a propósito

Vas a usar el laboratorio de esta sección para ver qué aporta cada función y qué pasa con un dato inválido. No necesitas instalar nada.

1. En el laboratorio, pulsa **Plegar todo**. Toca solo «Cerrar el día» y después «Imprimir el reporte». Ejecuta el programa.
2. Ahora toca «Pedir cada venta» y vuelve a ejecutar. Compara las dos salidas.
3. Pulsa **Refinar todo**. En la caja «Entradas», cambia la segunda venta, `3.75`, por `0`, y la cuarta, `1.10`, por `-3`. Ejecuta.
4. Por último, cambia una venta por la palabra `cinco` y ejecuta.

**Qué observar:** en el paso 1, el reporte se imprime con todo en cero: el esqueleto de `pedir_venta` devuelve «fin» y el bucle nunca da una vuelta. En el paso 2 aparecen las seis ventas, porque ahora `pedir_venta` lee las entradas; y como `formatear` y `promedio` siguen siendo esqueletos, los montos salen sin formato y el promedio da 0. En el paso 3, el reporte dice 4 registradas y 2 rechazadas, con un total de 50.30 USD y una menor de 4.60 USD: `es_valida` hizo su trabajo. En el paso 4, el programa se detiene con un `ValueError` en la línea de `float(texto)`: `es_valida` decide sobre números, pero nadie revisó que el texto fuera un número. Ese error se maneja en el capítulo 12.

## Datos que pasan de un paso al siguiente

Partir un problema en funciones crea una pregunta nueva: si cada función solo ve sus variables locales, como viste en el capítulo 7, ¿cómo llega a `imprimir_reporte` el total que se calculó en `cerrar_dia`?

> **Imagínalo así.** Piensa en una cadena de trabajo en una panadería: uno amasa, otro forma los panes, otro hornea. Nadie entra a la mesa del otro a buscar lo que necesita. Cada uno recibe lo que le pasa el de antes y le entrega su parte al siguiente, en una bandeja. Si sabes qué entra y qué sale de cada mesa, sabes cómo funciona la panadería entera.

La respuesta está en las dos puertas de una función: los parámetros, por donde entran los datos, y `return`, por donde sale el resultado. El camino de los datos entre las funciones se llama **flujo de datos** (*data flow*), y en el reporte es así:

1. `pedir_venta()` no recibe nada y devuelve un texto, por ejemplo `"12.50"`.
2. `float(texto)` lo convierte en el número `12.5`, que se guarda en `monto`.
3. `es_valida(monto)` recibe el número y devuelve `True` o `False`.
4. `cerrar_dia` guarda las cuentas en sus propias variables locales: `total`, `cantidad`, `mayor`, `menor` y `rechazadas`. Son los acumuladores del capítulo 5.
5. Cuando el bucle termina, `cerrar_dia` le pasa los cinco valores a `imprimir_reporte` como argumentos.
6. `imprimir_reporte` le pasa cada monto a `formatear`, que devuelve un texto como `"55.15 USD"`, y le pasa el total y la cantidad a `promedio`, que devuelve el número.

Esta es la parte de abajo del árbol, ya refinada:

```
def promedio(total, cantidad):
    if cantidad == 0:
        return 0
    return total / cantidad

def formatear(monto):
    return f"{monto:.2f} USD"

def imprimir_reporte(cantidad, rechazadas, total, mayor, menor):
    encabezado()
    print("Ventas registradas:", cantidad)
    print("Ventas rechazadas:", rechazadas)
    print("Total:", formatear(total))
    print("Mayor:", formatear(mayor))
    print("Menor:", formatear(menor))
    print("Promedio:", formatear(promedio(total, cantidad)))
```

Con las ventas del día de ejemplo, el programa completo imprime:

```
Tienda Amparo · Reporte de fin de día
-------------------------------------
Ventas registradas: 6
Ventas rechazadas: 0
Total: 55.15 USD
Mayor: 25.00 USD
Menor: 1.10 USD
Promedio: 9.19 USD
```

Fíjate en el `if cantidad == 0` de `promedio`. Un día sin ventas, el promedio sería una división entre cero, y Python se detendría con un error. Poner ese cuidado dentro de la función tiene una ventaja: quien la usa no tiene que acordarse. Así, con solo «fin» en la entrada, el reporte dice 0 en todo, sin fallar.

*Diagrama: **Los datos que pasan de un paso al siguiente.** Arriba, una vuelta del bucle: `pedir_venta` entrega el texto `"12.50"`, `float` lo convierte en 12.5, `es_valida` responde `True` (verde, hacia los acumuladores) o `False` (naranja, hacia `rechazadas`), y una flecha punteada vuelve a empezar. Abajo, al terminar: los cinco valores bajan a `imprimir_reporte`, que pide ayuda a `formatear` y a `promedio` y escribe en la pantalla. Las flechas azules son argumentos que entran; las verdes, valores que salen con `return`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-5))

Lo que entra y lo que sale de una función, junto con su nombre, es su **interfaz** (*interface*): el contrato con quien la usa. La de `promedio` dice: «dame un total y una cantidad, y te devuelvo el promedio; si la cantidad es cero, te devuelvo cero». Quien llama a `promedio` no necesita saber nada más. El capítulo 13 convierte esas frases en especificaciones y pruebas.

¿Por qué no usar variables globales y ahorrarse los parámetros? Porque entonces, para entender `imprimir_reporte`, tendrías que buscar en todo el programa quién toca `total` y cuándo. Con parámetros, todo lo que la función usa está escrito en su primera línea.

Y la restricción del principio: sin listas, la lectura y las cuentas tienen que ir juntas, dentro del mismo bucle, porque cada venta se usa y se olvida. Con las listas del capítulo 9, el árbol se puede partir de otra forma: una función lee todas las ventas y las devuelve juntas, y otras calculan el total, la mayor o el promedio sobre esa colección.

### Práctica (en la terminal): El reporte en tu computadora

Vas a correr el esqueleto y el reporte completo, primero escribiendo las ventas a mano y después pasándoselas de una vez. Necesitas Python 3.11 o más nuevo y la carpeta `caja-tienda` del [proyecto del curso](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip). Abre la terminal en la carpeta donde quedó `caja-tienda`.

```
# Windows
cd caja-tienda
py cap08_descomposicion/01_esqueleto.py
py cap08_descomposicion/02_reporte_fin_de_dia.py
"12.50", "0", "-3", "25.00", "fin" | py cap08_descomposicion/02_reporte_fin_de_dia.py

# macOS y Linux
cd caja-tienda
python3 cap08_descomposicion/01_esqueleto.py
python3 cap08_descomposicion/02_reporte_fin_de_dia.py
printf '12.50\n0\n-3\n25.00\nfin\n' | python3 cap08_descomposicion/02_reporte_fin_de_dia.py
```

1. Corre el esqueleto y lee sus dos líneas.
2. Corre el reporte. Cuando pida «Venta (o fin):», escribe las seis ventas del día de ejemplo, una por línea, y al final `fin`.
3. Corre la última línea: le pasa cinco entradas de una vez, por una **tubería** (*pipe*), sin que tengas que escribirlas.

**Qué observar:** el esqueleto corre aunque no calcula nada. El reporte con las ventas de ejemplo da 6 registradas, total 55.15 USD, mayor 25.00, menor 1.10 y promedio 9.19 USD, lo mismo que el laboratorio. Con la tubería, el programa no se detiene a esperar: lee cada línea como si la hubieras escrito, y el reporte dice 2 registradas, 2 rechazadas, total 37.50 USD, mayor 25.00, menor 12.50 y promedio 18.75 USD. Los «Venta (o fin):» salen todos seguidos en una línea, porque las respuestas no las escribiste tú y no hubo un Enter tuyo entre una y otra.

## Cuándo un paso es demasiado grande y cuándo demasiado pequeño

El análisis descendente dice que hay que partir, pero no dice cuánto. Si partes poco, quedan funciones enormes; si partes de más, el programa se llena de funciones que no aportan nada. No hay una regla exacta, pero sí señales que ayudan.

> **Imagínalo así.** Una receta que dice «haz la cena» no sirve: es demasiado grande. Una que dice «toma la cuchara con la mano derecha, levántala diez centímetros, gírala» tampoco: es tan detallada que se pierde de vista qué estás cocinando. Una buena receta tiene pasos como «sofríe la cebolla hasta que esté transparente»: cada uno se entiende de un vistazo y dice para qué es.

Un paso es **demasiado grande** cuando:

- No lo puedes describir en una frase sin usar «y»: «pide las ventas **y** las valida **y** las suma **y** imprime».
- No cabe entero en la pantalla, y para leerlo tienes que subir y bajar.
- Necesitas comentarios para separar sus partes: `# ahora calculo el promedio`. Ese comentario está pidiendo ser el nombre de una función.
- Para probarlo, tienes que probarlo todo junto, porque sus partes no se pueden usar por separado.

Un paso es **demasiado pequeño** cuando su nombre no dice más que su código. Una función `sumar_uno(n)` que hace `return n + 1` obliga a quien lee `cantidad = sumar_uno(cantidad)` a ir a buscarla para descubrir algo que `cantidad = cantidad + 1` decía solo. Por eso, en el árbol del reporte, sumar, contar y actualizar la mayor y la menor no tienen función propia: son instrucciones sueltas dentro del bucle, ya obvias.

El tamaño justo se parece a `es_valida` y a `promedio`: una sola tarea, un nombre que la dice, y un cuerpo que se entiende de un vistazo. Esta función tiene una sola línea y se gana su lugar igual, porque el día que la regla cambie (por ejemplo, si Amparo decide rechazar también las ventas de más de 500 USD), el cambio se hace en un solo sitio, con un nombre que dice qué se está cambiando.

*Diagrama: **El tamaño de un paso.** Tres columnas. A la izquierda, en naranja, `hacer_todo()`: una sola función que pide, valida, suma, formatea e imprime, con sus comentarios separando las partes. En el centro, en verde, `es_valida` y `promedio`: una tarea cada una. A la derecha, punteada, `sumar_uno(n)`: un nombre que no agrega nada a `n + 1`. Abajo, las dos preguntas que deciden: ¿se entiende de un vistazo? ¿El nombre dice más que el código?* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-6))

Una prueba práctica: lee en voz alta el cuerpo de la función de arriba, `cerrar_dia`, usando solo los nombres de las funciones que llama. Si suena como el pseudocódigo del primer nivel, el tamaño está bien.

## Controlar la complejidad: que cada parte quepa en la cabeza

¿Por qué tanto trabajo, si el programa completo del reporte tiene poco más de cuarenta líneas de código y se podría escribir de un tirón? Porque los programas crecen, y la cabeza de quien los escribe no.

> **Imagínalo así.** Cuando manejas un auto, pisas el freno y el auto frena. No piensas en el líquido de frenos, las pastillas ni los discos. Alguien los diseñó para que no tuvieras que pensar en ellos. El pedal es una cara simple que esconde una máquina complicada. Una buena función es un pedal.

Esa idea tiene nombre: **abstracción** (*abstraction*). Cuando `imprimir_reporte` llama a `formatear(total)`, no sabe ni le importa cómo se consiguen los dos decimales. Le basta con el nombre y la interfaz: entra un número, sale un texto. Gracias a eso, al leer `imprimir_reporte` piensas en seis líneas, no en seis líneas más los detalles de cada función que llaman.

La **complejidad** (*complexity*) de un programa, en este sentido, es cuánto hay que tener en la cabeza a la vez para entender una parte. El análisis descendente la controla de tres formas:

- **Cada parte se entiende sola.** Para entender `promedio` no hace falta leer `cerrar_dia`. Para entender `cerrar_dia` no hace falta leer `promedio`: basta con su nombre.
- **Los cambios quedan localizados.** Si Amparo quiere que el reporte diga también cuántas ventas llevaron descuento (las de 20 USD o más), el cambio toca dos lugares conocidos: un contador más en `cerrar_dia` y una línea más en `imprimir_reporte`. Lo demás no se entera.
- **Los errores tienen dónde esconderse, y dónde encontrarlos.** Si el promedio sale mal, el sospechoso principal es `promedio`, y se puede probar sola, con números inventados, sin escribir ventas. Probar una función a la vez es lo que hace el capítulo 13.

Hay un límite que esta forma de trabajar respeta: las personas solo pueden pensar en unas pocas cosas a la vez. Un programa de cuarenta líneas cabe en la cabeza; uno de cinco mil, no. Pero cinco mil líneas partidas en funciones de diez, con nombres claros y bien agrupadas, sí se pueden recorrer: en cada momento solo miras una función y los nombres de las que llama.

> **En la práctica.** **Partir el trabajo en un equipo.** En una empresa de software, el análisis descendente no se queda en el código: es la forma de repartir el trabajo. Un pedido grande, como «queremos un reporte de ventas en la app», se parte en historias de usuario y en tareas, cada una del tamaño de lo que una persona hace en uno o dos días, y se reparte en el equipo. Es el mismo árbol, con nombres de personas en las hojas. El curso de Ingeniería de software lo trata en su capítulo de [metodologías](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html). Lo mismo pasa al trabajar con un asistente de inteligencia artificial: pedirle «hazme el sistema de la tienda» de una vez suele dar un programa largo que nadie revisa bien; pedirle una función a la vez, con su interfaz clara, da piezas que se pueden leer y probar. Cómo trabajar así está en [Programar con IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html).

## Lo que te llevas

**Si un paso no se entiende de un vistazo, todavía se puede partir.** El análisis descendente empieza por el problema entero, escrito en una frase, y lo parte en subproblemas; el refinamiento paso a paso detalla cada uno, sin cambiar lo que hace, hasta que cada línea es una instrucción o la llamada a una función que ya existe. Dibujados juntos, los niveles forman un árbol: cada caja es una función y cada línea que baja es una llamada. Con esqueletos, el programa corre desde el primer nivel y se refina una función a la vez. Los datos viajan entre funciones solo por sus dos puertas, los parámetros y `return`, y esa interfaz es lo único que necesita saber quien usa una función. Un paso es demasiado grande si no cabe en una frase sin «y», y demasiado pequeño si su nombre no dice más que su código. Todo esto sirve para lo mismo: que cada parte quepa en la cabeza. En el capítulo siguiente, las ventas dejan de pasar de una en una y se guardan juntas en una colección.

## Pruébate

### Pruébate

- **¿Qué es un subproblema en el análisis descendente?**
  Respuesta: Un problema más pequeño que, resuelto junto con los demás, resuelve el problema de arriba. Por ejemplo, «imprimir el reporte» es un subproblema de «cerrar el día y dar el reporte».
- **¿Cuándo se deja de refinar un paso?**
  Respuesta: Cuando ya es una instrucción del lenguaje o la llamada a una función que existe. `es_valida` se refina una vez, con `return monto > 0`, y ahí se para.
- **¿Para qué sirve un esqueleto (*stub*)?**
  Respuesta: Para que el programa corra antes de estar terminado. Tiene el nombre y los parámetros de la función, y un cuerpo provisional que avisa que falta y devuelve un valor que deja seguir.
- **¿Cómo llega el total calculado en `cerrar_dia` hasta `imprimir_reporte`?**
  Respuesta: Como argumento: `cerrar_dia` llama a `imprimir_reporte(cantidad, rechazadas, total, mayor, menor)`, y el total entra por el parámetro `total`. Ninguna de las dos mira las variables de la otra.
- **¿Por qué `promedio` revisa si la cantidad es cero?**
  Respuesta: Porque un día sin ventas la división sería entre cero, y el programa se detendría con un error. Al ponerlo dentro de la función, nadie que la use tiene que acordarse.
- **¿Por qué no hay una función `sumar_uno`?**
  Respuesta: Porque su nombre no diría más que `cantidad = cantidad + 1`, y obligaría a ir a buscarla para entender algo obvio. Es un paso demasiado pequeño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el artículo de George A. Miller de 1956 sobre «el número mágico siete» y por qué se cita al hablar de programas?
   Pista: busca «The Magical Number Seven, Plus or Minus Two» y estudios más recientes sobre la memoria de trabajo.
2. ¿Qué es la programación estructurada y qué tuvo que ver la carta de Edsger Dijkstra sobre la instrucción `goto`?
   Pista: busca «Go To Statement Considered Harmful» (1968).
3. ¿En qué se diferencian la cohesión y el acoplamiento de un módulo, y por qué se busca alta cohesión y bajo acoplamiento?
   Pista: busca «cohesion and coupling» en diseño de software.
4. ¿Qué son los diagramas de estructura (*structure charts*) y cómo se dibujan los datos que pasan entre módulos?
   Pista: busca «structure chart» y «diseño estructurado».
5. ¿Qué es un objeto simulado (*mock*) en las pruebas, y en qué se parece a un esqueleto?
   Pista: busca «stub frente a mock».

## Para saber más

### Para saber más

- [Program Development by Stepwise Refinement](https://people.inf.ethz.ch/wirth/Articles/StepwiseRefinement.pdf) · el artículo de Niklaus Wirth de 1971, en el sitio de la ETH de Zúrich, en inglés
- [Top-down and bottom-up design](https://en.wikipedia.org/wiki/Top-down_and_bottom-up_design) · los dos caminos del diseño, su historia y dónde se usa cada uno, en Wikipedia, en inglés
- [Definiendo funciones](https://docs.python.org/es/3/tutorial/controlflow.html) · el tutorial oficial de Python, para repasar parámetros y valores de retorno, en español
- [Python Tutor](https://pythontutor.com/) · pega el reporte de este capítulo y mira cómo viajan los datos entre los marcos, gratis y sin registro
