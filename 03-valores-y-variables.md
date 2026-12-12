---
titulo: "Valores, tipos y variables"
curso: "Fundamentos de programación"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Valores, tipos y variables

*Un programa trabaja con datos: cuántos panes se vendieron, cuánto costó cada uno, si la clienta ya pagó, cómo se llama el producto. En este capítulo conoces los valores simples que maneja cualquier lenguaje (enteros, reales, booleanos y texto), qué es un tipo y por qué el mismo signo suma en un caso y pega en otro. Después guardas esos valores en variables, cajas con nombre que pueden cambiar de contenido, y aprendes a leer la asignación, el gesto básico de todo programa. Al final, la caja de Tienda Amparo pide tres ventas con input, calcula el impuesto y muestra el total.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html.

## Valores simples: enteros, reales, booleanos, caracteres y texto

Abre el cuaderno de Amparo Galindo en cualquier página. En un renglón dice: «Pan, 4 unidades, 0,25 USD cada uno, pagado». En ese renglón hay cuatro datos, y no son de la misma clase. El 4 se cuenta con los dedos. El 0,25 se mide y lleva decimales. «Pagado» es un sí o un no. «Pan» es una palabra. Un programa necesita distinguir esas clases de datos, porque con cada una se hacen cosas distintas.

> **Imagínalo así.** En la cocina no se guarda todo en el mismo recipiente. Los huevos van en el cartón, la leche en la botella y el arroz en el frasco. Cada recipiente admite una sola clase de cosa, y cada cosa se maneja a su manera: los huevos se cuentan, la leche se mide. Los datos de un programa también vienen en clases distintas, y cada clase se guarda y se maneja a su modo.

Cada dato que un programa maneja es un **valor** (*value*): el 4, el 0,25, el «Pan». Cuando un valor está escrito tal cual dentro del código, se llama **literal** (*literal*). Casi todos los lenguajes tienen los mismos valores simples:

- **Enteros** (*integers*): números sin decimales, positivos, negativos o cero. Las unidades vendidas, las existencias de un producto, el número de una venta. En Python se escriben como siempre: `4`, `120`, `-3`.
- **Reales** (*floating-point numbers*, números de punto flotante): números con parte decimal. Los precios y los montos. En el código el separador decimal es un **punto**, no una coma: `0.25`, `12.50`, `3.80`. Si escribes `0,25`, Python entiende otra cosa (dos números separados por una coma).
- **Booleanos** (*booleans*): solo dos valores posibles, verdadero o falso. ¿Pagó? ¿Hay existencias? En Python se escriben `True` y `False`, con mayúscula inicial y sin comillas. El capítulo 4 los usa para decidir.
- **Texto** o **cadena de caracteres** (*string*): una secuencia de letras, números y signos. El nombre de un producto, un mensaje. Va entre comillas, dobles o simples: `"Pan"` o `'Pan'`. Las comillas no son parte del texto: le dicen a Python dónde empieza y dónde termina.
- **Caracteres** (*characters*): una sola letra o signo, como `"P"` o `"ñ"`. En lenguajes como C o Java hay un tipo aparte para ellos, `char`, que se escribe con comillas simples. Python no lo tiene: un carácter es un texto de largo 1.

Mira lo que pasa con las comillas. `4` es un número: se puede sumar. `"4"` es un texto que contiene el dígito 4: para Python, es tan número como la palabra «cuatro». Esa diferencia, que en el cuaderno no existe, en un programa lo cambia todo.

*Diagrama: **Los valores del cuaderno de Amparo.** Arriba, un renglón del cuaderno escrito a mano: «Pan, 4 unidades, 0,25 USD c/u, pagado». Cada dato baja con una flecha a un frasco, uno por clase de valor, con su nombre en Python. Texto (`str`): `"Pan"`, «va entre comillas». Entero (`int`): el 4, «se cuenta». Real (`float`): el 0.25, «se mide, con punto decimal». Booleano (`bool`): `True`, «sí o no». Al pie, una nota: un carácter, como `"P"`, es un texto de largo 1; y `4` no es lo mismo que `"4"`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-1))

Python tiene una función que dice de qué clase es un valor: `type`. Este programa, el primero de la carpeta del capítulo, la usa con los cuatro datos del renglón:

```
cantidad = 4
precio = 0.25
pagado = True
producto = "Pan"

print(cantidad, type(cantidad))
print(precio, type(precio))
print(pagado, type(pagado))
print(producto, type(producto))
```

```
4 <class 'int'>
0.25 <class 'float'>
True <class 'bool'>
Pan <class 'str'>
```

Las palabras `int`, `float`, `bool` y `str` son los nombres que Python les da a esas clases: *integer*, *float* (por punto flotante), *boolean* y *string*. Otros lenguajes usan nombres parecidos. Las líneas con `=` guardan cada valor en una variable; de eso se ocupa la tercera sección.

## Qué es un tipo: qué valores admite y qué operaciones permite

Esas clases de valores tienen un nombre técnico: **tipos de datos** (*data types*), o simplemente tipos. Un tipo dice dos cosas: qué valores admite y qué se puede hacer con ellos.

> **Imagínalo así.** Una calculadora de bolsillo y un procesador de textos tienen las dos una tecla «+». En la calculadora, 12 + 3 da 15. En el procesador de textos, escribir «12», luego «+» y luego «3» deja en la pantalla «12+3»: el texto se juntó, no se sumó. La tecla es la misma; lo que hace depende de qué tienes entre manos. Con los tipos pasa igual.

El tipo `int` admite los números enteros y permite sumar, restar, multiplicar, dividir y comparar. El tipo `str` admite cualquier texto y permite pegar dos textos, repetir uno, pasarlo a mayúsculas o buscar una palabra adentro. Las operaciones se escriben con **operadores** (*operators*), signos como `+`, `-`, `*` (multiplicar) y `/` (dividir). Un valor, o varios valores unidos por operadores, forman una **expresión** (*expression*): un pedazo de código que Python calcula hasta obtener un valor.

Fíjate en lo que hace el mismo signo con tipos distintos:

```
print(12 + 3)        # enteros: suma
print("12" + "3")    # textos: los pega
print("Pan" * 3)     # texto por entero: lo repite
print(7 / 2)         # división: siempre da un real
print(7 // 2)        # división entera: cuántas veces cabe
print(7 % 2)         # resto de la división entera
print(0.1 + 0.2)     # los reales se guardan con una pequeña imprecisión
```

```
15
123
PanPanPan
3.5
3
1
0.30000000000000004
```

Lo que va después de `#` es un **comentario** (*comment*): una nota para las personas, que Python ignora. Las tres divisiones merecen una línea cada una. `/` es la división de siempre y da un real aunque los dos números sean enteros. `//` da la parte entera: en 7 caben dos veces 2, más 3 enteras, así que da 3. `%` da lo que sobra, el **resto** (*remainder*): 1.

La última línea sorprende a todo el mundo la primera vez. La computadora guarda los reales en binario, con una cantidad fija de cifras, y muchos números que en decimal son exactos, como 0,1, en binario no lo son. El error es diminuto, pero aparece al mostrar el resultado. Por eso, cuando un programa muestra dinero, lo redondea a dos decimales; la sección de entrada y salida lo hace.

¿Y si mezclas tipos que no combinan? Python se niega y avisa. La última línea del mensaje dice:

```
print("12.50" + 1)
```

```
TypeError: can only concatenate str (not "int") to str
```

Un **error de tipo** (*type error*): no se puede pegar un número a un texto. Python no adivina si quisiste sumar o pegar; prefiere detenerse. Entre `int` y `float` sí hay acuerdo: `0.25 * 4` da `1.0`, un real.

*Diagrama: **Un tipo son sus valores y sus operaciones.** Una tabla de tres filas con el signo `+` en el centro. Primera fila, dos enteros: `12 + 3` da `15`, «suma». Segunda fila, dos textos: `"12" + "3"` da `"123"`, «pega». Tercera fila, un texto y un entero: `"12.50" + 1` termina en una marca naranja y `TypeError`, «no combinan». A la derecha, una columna aparte con un entero y un real: `0.25 * 4` da `1.0`, «se entienden: el resultado es real».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-2))

### En otros lenguajes

La idea de tipo existe en todos; lo que cambia es cuán estricto es cada uno. JavaScript, el lenguaje de las páginas web, prefiere adivinar antes que detenerse, y convierte un tipo en otro por su cuenta:

```
console.log("12" + 3);   // 123: convierte el 3 en texto y pega
console.log("12" * 3);   // 36: convierte "12" en número y multiplica
```

Go, en el otro extremo, no mezcla ni siquiera enteros con reales. Este programa no llega a ejecutarse:

```
precio := 0.25
cantidad := 4
fmt.Println(precio * cantidad)
// invalid operation: precio * cantidad (mismatched types float64 and int)
```

En Go hay que convertir a mano, con `float64(cantidad)`. Además, Go fija el tipo de cada variable desde que la creas, y el programa no compila si después intentas guardarle un valor de otro tipo: eso es **tipado estático** (*static typing*). Python y JavaScript revisan el tipo de cada valor mientras el programa corre, y una misma variable puede guardar un número y luego un texto: **tipado dinámico** (*dynamic typing*). Ninguno es mejor en todo: el estático atrapa errores antes de ejecutar; el dinámico permite escribir menos.

## Variables: un nombre para un valor que puede cambiar

Amparo no anota «0,25» suelto en el margen: anota «precio del pan: 0,25». El número solo no dice nada; con su rótulo, se entiende. Además, el precio puede subir mañana, y el rótulo seguirá siendo el mismo.

> **Imagínalo así.** En la trastienda de Amparo hay cajas de cartón con un nombre escrito con marcador: «pan», «jabón», «gaseosa». Para saber cuánto jabón queda, no hace falta recordar en qué estante está: basta con buscar la caja que dice «jabón» y mirar adentro. El contenido cambia todos los días; el nombre de la caja, no.

Una **variable** (*variable*) es eso: un nombre que el programa le da a un valor guardado en la memoria. En el capítulo 2 viste que la memoria guarda los datos mientras el programa corre; una variable es la forma de encontrarlos sin saber en qué lugar exacto de la memoria quedaron. En Python, una variable nace la primera vez que le guardas algo:

```
precio = 0.25
```

Esa línea crea una caja con el rótulo `precio` y mete adentro el valor `0.25`. Desde entonces, cada vez que el programa escribe `precio`, Python va a la caja y usa lo que hay. Si después escribes `precio = 0.30`, el 0.25 sale de la caja y entra el 0.30: el valor anterior se pierde.

*Diagrama: **La variable como caja con nombre.** Tres cajas de cartón dibujadas en fila, cada una con su rótulo pegado al frente y su valor adentro: `producto` con `"Pan"`, `precio` con `0.25` y `cantidad` con `4`. Debajo de cada caja, su tipo en letra pequeña. A la derecha, la caja `precio` en dos momentos: antes, con `0.25`; una flecha con la línea `precio = 0.30`; después, con `0.30`, y el 0.25 tachado cayendo fuera de la caja: «el valor anterior se pierde».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-3))

Python es un poco más sutil por dentro (sus variables se parecen más a etiquetas atadas a los valores que a cajas que los contienen), pero para todo este curso la caja con nombre funciona y da las respuestas correctas.

El nombre de una variable se llama **identificador** (*identifier*). Python pone pocas reglas:

- Lleva letras, dígitos y guiones bajos (`_`), sin espacios: `precio_pan` sirve; `precio pan`, no.
- No empieza con un dígito: `venta1` sirve; `1venta`, no.
- Distingue mayúsculas de minúsculas: `Total` y `total` son dos variables distintas.
- No puede ser una **palabra reservada** (*keyword*), una de las 35 palabras que el lenguaje usa para sí mismo, como `if`, `else`, `for` o `True`. Los editores de código las pintan de otro color. `print` no es reservada, pero si llamas `print` a una variable, pierdes la función: mejor no.

Si usas una variable que nunca creaste, o escribes mal su nombre, Python se detiene con un `NameError`. La última línea del mensaje dice:

```
precio = 0.25
print(prezio)
```

```
NameError: name 'prezio' is not defined. Did you mean: 'precio'?
```

El mensaje dice qué nombre no encontró y, si conoce uno parecido, lo sugiere.

Ahora mira las cajas cambiar. El laboratorio ejecuta un programa corto de la caja, línea por línea. Antes de avanzar, intenta adivinar: cuando la cantidad pasa de 4 a 6, ¿el total se actualiza solo?

> **Laboratorio interactivo: Cajas con nombre: ejecuta línea por línea y mira cómo cambia el contenido de cada variable**
>
> Pulsa «Ejecutar paso a paso» y avanza con «Siguiente». La flecha marca la línea que se va a ejecutar; debajo aparece cada variable con su valor, y la que acaba de cambiar se resalta. La lectura dice qué caja cambió en el último paso y qué tenía antes. Fíjate en el total después de la línea 6.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-lab-1

Si esperabas que el total pasara solo a 1.5 cuando la cantidad cambió a 6, no eres la primera persona. En una hoja de cálculo pasaría: una celda con la fórmula `=B1*B2` se recalcula cada vez que cambia `B1`. Una variable no es una fórmula. La línea 5 calculó `precio * cantidad` una vez, con la cantidad que había en ese momento, y guardó el resultado, 1.0. Para que el total refleje la cantidad nueva, alguien tiene que volver a calcularlo: eso hace la línea 7.

### Práctica (en el navegador): Predice el estado antes de ejecutar

Vas a cambiar el programa del laboratorio «Cajas con nombre» y predecir el resultado antes de verlo.

1. En el laboratorio, pulsa «Editar el código».
2. Cambia la línea 3 por `cantidad = 10` y borra la línea 7 (la segunda `total = precio * cantidad`).
3. Antes de ejecutar, escribe en un papel qué valor tendrán `cantidad` y `total` al final.
4. Pulsa «Ejecutar paso a paso» y luego ⏭ para ir al último paso.
5. Vuelve a editar, agrega al final la línea `print(producto + cantidad)` y ejecuta otra vez hasta el final.

**Qué observar:** al final, `cantidad` vale 12 y `total` vale 2.5, el precio de 10 panes: sin la línea 7, nadie recalculó el total después del cambio. La línea que agregaste se detiene con un `TypeError` resaltado en naranja, porque intenta pegar un texto (`"Pan"`) con un entero (12). Es el mismo error de tipo de la sección anterior, ahora dentro de un programa.

## La asignación no es una igualdad: `x = x + 1`

En el colegio, `x = x + 1` es un disparate: ningún número es igual a sí mismo más uno. En un programa es la línea más común que existe. La razón es que el signo `=` no significa lo mismo.

> **Imagínalo así.** Amparo lleva el total del día con lápiz, en la última línea del cuaderno. Cada vez que vende algo, hace la cuenta (lo que había más la venta nueva), borra el total viejo y escribe el nuevo en el mismo lugar. No está afirmando que dos cosas sean iguales: está actualizando un renglón. El `=` de un programa es esa goma y ese lápiz.

En Python, `=` es el operador de **asignación** (*assignment*): «calcula lo de la derecha y guárdalo en la caja de la izquierda». Se lee en dos tiempos, y el orden importa:

1. Primero, Python calcula la expresión de la derecha, con los valores que tienen las cajas **en ese momento**.
2. Después, guarda el resultado en la variable de la izquierda, y lo que había antes se pierde.

Con eso, `total = total + 3.75` se lee así: toma lo que hay en `total`, súmale 3.75 y guarda el resultado otra vez en `total`. Así lleva la caja la cuenta de tres ventas:

```
total = 0
total = total + 12.50
total = total + 3.75
total = total + 8.20
print("Total de tres ventas:", total)
```

```
Total de tres ventas: 24.45
```

La caja `total` empieza en 0 y crece con cada línea: 12.5, luego 16.25, luego 24.45. Por eso el lado izquierdo de una asignación siempre es un nombre: `total + 1 = total` no tiene sentido, porque `total + 1` no es una caja donde se pueda guardar algo, y Python lo rechaza con un `SyntaxError`.

*Diagrama: **La asignación en dos tiempos.** La línea `total = total + 3.75` en letra grande, con el lado derecho y el izquierdo marcados. Tiempo 1, a la derecha: una flecha sale de la caja `total`, que tiene `12.5`, y lleva una copia del valor a una cuenta: `12.5 + 3.75 = 16.25`. Tiempo 2, a la izquierda: una flecha lleva el `16.25` de vuelta a la caja `total`, y el 12.5 sale tachado. Abajo, la regla: «primero se calcula la derecha, con lo que hay ahora; después se guarda en la izquierda».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-4))

Como sumar algo a una variable es tan frecuente, Python tiene un atajo: `total += 3.75` hace exactamente lo mismo que `total = total + 3.75`. También existen `-=`, `*=` y `/=`. Este curso usa casi siempre la forma larga, porque se lee mejor cuando uno empieza.

¿Y la igualdad de verdad, la de «¿son iguales?»? Se escribe con dos signos: `==`. `total == 24.45` no cambia nada; pregunta si `total` vale 24.45 y responde con un booleano. Es el tema del capítulo 4, y confundir `=` con `==` es uno de los errores más comunes en cualquier lenguaje.

### En otros lenguajes

La asignación existe en todos, con pocas diferencias de escritura. En JavaScript, la primera vez se anuncia la variable con `let`; en Go, la primera vez se usa `:=` y las siguientes, `=`:

```
let total = 0;
total = total + 12.5;
```

```
total := 0.0
total = total + 12.5
```

Algunos lenguajes viejos, como Pascal, escribían la asignación `:=` justamente para que nadie la confundiera con la igualdad.

## El estado del programa: el valor de todas las variables en un instante

Si detienes un programa en medio de su ejecución y miras todas sus cajas, ves su **estado** (*state*): el valor de cada variable en ese instante, más la línea por la que va. Cada asignación cambia el estado; las demás líneas, como un `print`, lo dejan igual.

> **Imagínalo así.** Un partido de fútbol tiene un marcador y un reloj. Si alguien llega al estadio en el minuto 60, mira el tablero y sabe todo lo que necesita: cuánto va cada equipo y cuánto falta. No necesita haber visto los goles. El estado de un programa es su tablero: con él, puedes seguir desde ahí sin mirar lo que pasó antes.

Una forma de ver el estado es una tabla: una fila por línea ejecutada y una columna por variable. Es lo mismo que mostró el laboratorio «Cajas con nombre», puesto en papel. El capítulo 6 convierte esta tabla en una herramienta para encontrar errores; por ahora basta con saber leerla.

*Diagrama: **El estado del programa, línea por línea.** Una tabla con el programa del laboratorio «Cajas con nombre». A la izquierda, cada línea del código; a la derecha, una columna por variable: `producto`, `precio`, `cantidad`, `pagado` y `total`. Cada fila muestra el estado después de ejecutar esa línea, y la celda que acaba de cambiar está resaltada. Las celdas vacías son cajas que todavía no existen. En la fila 6, `cantidad` pasa de 4 a 6 y `total` sigue en 1.0; en la fila 7, `total` pasa a 1.5. La fila 9, el `print`, no cambia nada y muestra `Pan 6 1.5 True`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-5))

Pensar en el estado sirve para dos cosas. La primera, predecir: si sabes el estado antes de una línea, puedes calcular el estado después sin ejecutar nada. La segunda, encontrar errores: cuando un resultado sale mal, la pregunta útil es «¿en qué línea el estado dejó de ser el que yo esperaba?». Los programadores lo hacen todo el tiempo, con herramientas que muestran el estado paso a paso, como la traza de esta página o Python Tutor, que se usa en la práctica de abajo.

### Práctica (en el navegador): La misma cuenta en Python Tutor

Python Tutor (pythontutor.com) es un sitio gratuito, sin registro, que dibuja el estado de un programa paso a paso. Vas a ver ahí la cuenta de las tres ventas.

1. Entra en pythontutor.com/python-compiler.html. Si el sitio te pregunta el lenguaje, elige Python.
2. Borra lo que haya en el recuadro y escribe las cinco líneas del ejemplo de esta sección, de `total = 0` al `print`.
3. Pulsa **Visualize Execution** (o el botón equivalente si el sitio cambió de nombre).
4. Avanza con **Next** y mira el panel de la derecha, donde el sitio dibuja la variable `total` (*Frames*, marcos).
5. Al llegar al final, retrocede con **Prev** hasta la línea 3.

**Qué observar:** `total` aparece una sola vez y su valor cambia en cada paso: 0, 12.5, 16.25, 24.45. Nunca hay dos `total`: la asignación reemplaza el contenido de la misma caja. Al retroceder ves el estado de cualquier instante anterior, algo que un programa de verdad no puede hacer; por eso estas herramientas sirven tanto para aprender.

## Entrada y salida: pedir un dato, convertirlo y mostrar un resultado

Hasta aquí los valores estaban escritos en el código. Pero Amparo no quiere cambiar el programa cada vez que vende algo: quiere que el programa le **pregunte** el monto. En el capítulo 2 viste el modelo de entrada, proceso y salida. Ahora toca escribirlo.

> **Imagínalo así.** En la caja registradora, la cajera teclea el precio, la máquina hace la cuenta y el visor muestra el total. Lo que se teclea entra como una fila de dígitos; la máquina los convierte en un número antes de sumar. Un programa hace lo mismo, con un detalle que la caja registradora esconde: la conversión hay que pedirla.

La **entrada** (*input*) son los datos que el programa recibe; la **salida** (*output*), lo que muestra. En Python, la salida ya la conoces: `print`. La entrada se pide con `input`:

```
venta = input("Venta 1: ")
```

`input` muestra el mensaje que le pasas, espera a que la persona escriba algo y pulse Enter, y devuelve lo que escribió. Lo importante es el tipo de lo que devuelve: **siempre un texto**. Si la persona escribe 12.50, `venta` guarda `"12.50"`, con comillas. Para hacer cuentas, hay que convertirlo con `float`, que recibe un texto y devuelve el real que representa; `int` hace lo mismo con los enteros. Esa **conversión de tipo** (*type conversion*) suele escribirse en la misma línea:

```
venta = float(input("Venta 1: "))
```

Python ejecuta primero lo de adentro, `input`, y le pasa el texto a `float`. Si la persona escribe algo que no es un número, como «doce», `float` no puede convertirlo y el programa se detiene con un `ValueError`. Por ahora es aceptable; en el capítulo 12 el programa aprenderá a pedir el dato otra vez.

**Los editores de esta página y la caja «Entradas».** En tu computadora, `input` detiene el programa y espera a que escribas en la terminal. En los editores de esta página no hay terminal: debajo del código hay una caja que dice «Entradas para `input()`, una por línea». Antes de pulsar «Ejecutar», escribes ahí lo que la persona teclearía, un dato por renglón. Cada llamada a `input` toma el siguiente renglón: la primera, el primero; la segunda, el segundo. En la salida, el editor muestra el mensaje de `input` seguido del dato que tomó, como si alguien lo hubiera tecleado. Si el programa llama a `input` más veces que renglones hay, se detiene con un `EOFError` (*end of file*, fin del archivo: no hay más que leer) y el mensaje te recuerda escribir las entradas.

Para mostrar el resultado con dos decimales, Python tiene las **cadenas formateadas** (*f-strings*, de *formatted string literals*): un texto con una `f` delante de las comillas, que puede llevar expresiones entre llaves. `:.2f` después de la expresión pide «como real, con dos decimales»:

```
subtotal = 24.45
impuesto = subtotal * 0.12
print(impuesto)
print(f"Impuesto: {impuesto:.2f} USD")
```

```
2.9339999999999997
Impuesto: 2.93 USD
```

Ahí está otra vez la imprecisión de los reales: la cuenta exacta da 2,934, y la computadora guardó un número diminutamente menor. Con `:.2f`, el resultado se muestra redondeado y nadie ve la diferencia.

*Diagrama: **Entrada, conversión, proceso y salida.** Una fila de cinco pasos unidos por flechas. Entrada: el teclado (o la caja «Entradas» del editor) con `12.50`. `input()`: devuelve el texto `"12.50"`, entre comillas, en una etiqueta del color del texto. `float()`: lo convierte en el real `12.5`, con el color de los números. Proceso: la suma y el impuesto, `subtotal * 0.12`. Salida: `print` con la cadena formateada, que muestra `Total: 27.38 USD`. Debajo de `float()`, una rama naranja: si llega «doce», `ValueError`. Debajo de `input()`, otra rama naranja: si no quedan entradas, `EOFError`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-diagrama-6))

Con eso ya se puede escribir la primera calculadora de la caja: tres ventas, el impuesto de 12 % (inventado para el curso) y el total. El laboratorio la trae lista, con las tres ventas en la caja «Entradas».

> **Laboratorio interactivo: La calculadora de la caja: suma tres ventas, calcula el impuesto y muestra el total**
>
> El programa pide tres ventas con `input()`, suma el subtotal, calcula el impuesto de 12 % y muestra el total con dos decimales. Ejecútalo con las entradas que trae (12.50, 3.75 y 8.20) y compara con el texto. Después usa los botones para romperlo a propósito: escribir «doce» en una entrada, borrar la tercera entrada o quitar el `float()`. La lectura explica qué pasó en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html#03-lab-2

Con 12.50, 3.75 y 8.20, el subtotal es 24,45 USD, el impuesto 2,93 USD y el total 27,38 USD. Si quitas el `float()`, el programa no se detiene donde uno esperaría: `"12.50" + "3.75" + "8.20"` es una suma válida de textos, que pega los tres en `"12.503.758.20"`. El error llega una línea después, al multiplicar ese texto por 0.12. Un dato del tipo equivocado puede viajar varias líneas antes de causar un problema, y el error aparece lejos de su causa.

### Práctica (en la terminal): La calculadora en tu computadora

Vas a correr la misma calculadora fuera del navegador. Necesitas Python 3.11 o más nuevo y el proyecto del curso: descarga [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip), descomprímelo y abre una terminal dentro de la carpeta `caja-tienda` (en Windows 11, clic derecho dentro de la carpeta › Abrir en Terminal; en macOS, clic derecho sobre la carpeta › Servicios › Nueva Terminal en la carpeta). Si nunca usaste una terminal, el curso [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html) la explica.

```
# Windows
py cap03_valores_y_variables/05_calculadora_de_caja.py

# macOS y Linux
python3 cap03_valores_y_variables/05_calculadora_de_caja.py
```

1. Corre el comando de tu sistema. El programa escribe `Venta 1:` y se queda esperando.
2. Escribe `12.50` y pulsa Enter. Haz lo mismo con `3.75` y `8.20`.
3. Corre el programa otra vez y, en la primera venta, escribe `doce`.

**Qué observar:** con los tres montos, la terminal muestra `Subtotal: 24.45 USD`, `Impuesto (12 %): 2.93 USD` y `Total: 27.38 USD`, igual que el laboratorio. Aquí no hay caja «Entradas»: el programa se detiene en cada `input` hasta que escribes y pulsas Enter. Con «doce», el programa termina con `ValueError: could not convert string to float: 'doce'` y una línea que señala el `float(input(...))` del archivo: el mismo error del editor, dicho por el Python de tu computadora.

## Nombrar bien: el nombre como primera documentación

A Python le da lo mismo que una variable se llame `total` o `x7`. A las personas, no. Un programa se escribe una vez y se lee muchas: lo lee quien lo escribió dentro de un mes, lo lee quien lo tiene que arreglar, lo lee quien lo revisa.

> **Imagínalo así.** Imagina la trastienda de Amparo con las cajas rotuladas «caja 1», «caja 2» y «caja 3». Para encontrar el jabón habría que abrirlas todas. Con «jabón», «pan» y «gaseosa», basta con leer. Los rótulos no cambian lo que hay adentro; cambian el tiempo que tarda cualquiera en encontrarlo.

Compara dos versiones del mismo cálculo:

```
a = 24.45
b = a * 0.12
c = a + b
```

```
IMPUESTO = 0.12
subtotal = 24.45
impuesto = subtotal * IMPUESTO
total = subtotal + impuesto
```

Las dos dan lo mismo. La segunda se explica sola: no necesita un comentario que diga qué es `b`, porque el nombre ya lo dice. Por eso se dice que el nombre es la primera **documentación** (*documentation*) del código. Algunas costumbres ayudan:

- **Que diga qué guarda, no cómo se calculó**: `total`, no `suma_de_a_y_b`.
- **Palabras completas**: `cantidad` se lee mejor que `cant`, y `cant` mejor que `c`. Una letra sola casi nunca alcanza para decir qué guarda una caja.
- **Varias palabras, unidas con guion bajo y en minúsculas**: `precio_unitario`, `total_del_dia`. Ese estilo se llama *snake_case* (de serpiente, por la forma) y es el que recomienda la guía de estilo oficial de Python, el PEP 8 (*Python Enhancement Proposal* 8, propuesta de mejora de Python número 8).
- **Las constantes, en mayúsculas**: un valor que el programa no piensa cambiar, como la tasa del impuesto, es una **constante** (*constant*). Python no impide cambiarla, pero escribirla `IMPUESTO` avisa a quien lee: «esto no se toca». Además, si el impuesto cambia, se corrige en un solo lugar.
- **Sin tildes ni eñes**: Python acepta `años` como nombre de variable, pero otros lenguajes y herramientas no; este curso escribe `anios` o, mejor, otra palabra: `antiguedad`.

### En otros lenguajes

Cada lenguaje tiene su costumbre. JavaScript escribe las palabras pegadas con mayúscula en cada una salvo la primera, `precioUnitario`, el estilo *camelCase* (de camello, por las jorobas). Go usa el mismo, y la mayúscula inicial cambia el significado: en Go, `Total` se puede usar desde otros paquetes del programa y `total` no. Las reglas cambian; la idea de que el nombre diga lo que guarda es la misma.

### Práctica (en el navegador): Ponle nombres a una calculadora sin nombres

Vas a escribir en el editor del laboratorio «La calculadora de la caja» un programa con nombres malos y arreglarlo. Este es el programa:

```
a = float(input("? "))
b = a * 0.05
print(a - b)
```

1. En el laboratorio, borra todo el código y escribe esas tres líneas.
2. En la caja «Entradas», deja una sola línea con `25.00` y pulsa «Ejecutar». Anota el resultado.
3. Sin mirar este texto, escribe en un papel qué hace el programa y qué significan `a`, `b` y `0.05`.
4. Reescríbelo con nombres que lo expliquen: una constante para el 0.05 y variables para la venta, el descuento y el monto a cobrar. Cambia también el mensaje de `input`. Ejecuta otra vez con 25.00.
5. Pulsa «Restaurar» para volver al programa original del laboratorio.

**Qué observar:** las dos versiones muestran `23.75`, porque Python no lee los nombres. Con la tuya, cualquier persona entiende sin ayuda que es una venta de 25,00 USD con 5 % de descuento, la regla de la tienda para ventas de 20 USD o más. El capítulo 4 agrega la parte que falta: que el programa decida solo si el descuento corresponde.

> **En la práctica.** **El dinero y los reales.** Viste que `0.1 + 0.2` no da exactamente `0.3`. Para mostrar un total en pantalla, redondear a dos decimales alcanza. Pero un sistema que suma millones de pagos al día no puede permitirse que los centavos se desvíen, ni siquiera un poco. Por eso los sistemas de cobro de verdad casi nunca guardan el dinero como un real. Unos lo guardan como un entero de centavos: 12,50 USD se guarda como `1250`, y los enteros son exactos. Muchas pasarelas de pago, como la de Stripe, piden los montos así en su interfaz de programación. Otros usan un tipo decimal exacto, como el módulo `decimal` de Python o el tipo `NUMERIC` de las bases de datos. En este curso, la caja de Amparo usa reales y redondea al mostrar, porque es más fácil de leer; un sistema de facturación real, no.

## Lo que te llevas

**Darle un nombre a cada valor que importa.** Un programa trabaja con valores, y cada valor tiene un tipo: entero (`int`) para lo que se cuenta, real (`float`) para lo que se mide, booleano (`bool`) para un sí o un no, y texto (`str`) entre comillas; un carácter es un texto de largo 1. El tipo dice qué operaciones se permiten: `+` suma números, pega textos y se niega a mezclar los dos, con un `TypeError`. Los reales llevan una pequeña imprecisión, así que el dinero se muestra redondeado. Una variable es una caja con nombre: nace con la primera asignación y su contenido cambia con cada una. El `=` no es una igualdad: primero se calcula la derecha, con lo que hay en las cajas en ese momento, y después se guarda en la izquierda, por eso `total = total + venta` tiene sentido. Una variable no es una fórmula de hoja de cálculo: no se recalcula sola. El estado del programa es el valor de todas sus variables en un instante, y seguirlo línea por línea explica casi cualquier resultado. `input` siempre devuelve texto, que se convierte con `float` o `int`; en los editores de la página, lo que `input` lee sale de la caja «Entradas». Y los nombres son la primera documentación: `subtotal` e `IMPUESTO` se explican solos. En el capítulo siguiente, el programa empieza a decidir.

## Pruébate

### Pruébate

- **¿De qué tipo es cada uno de estos valores: `120`, `1.35`, `"P05"`, `False`?**
  Respuesta: `120` es un entero (`int`); `1.35` es un real (`float`); `"P05"` es un texto (`str`), porque va entre comillas, aunque tenga dígitos; `False` es un booleano (`bool`).
- **¿Qué muestra `print("3" + "4")` y qué muestra `print(3 + 4)`?**
  Respuesta: El primero muestra `34`, porque `+` entre textos los pega; el segundo, `7`, porque entre enteros suma.
- **Después de `cantidad = 4`, `total = 0.25 * cantidad` y `cantidad = 6`, ¿cuánto vale `total`?**
  Respuesta: Vale `1.0`. El total se calculó cuando la cantidad era 4; cambiar la cantidad después no lo recalcula. Una variable no es una fórmula.
- **¿Cómo se lee `existencias = existencias - 3`?**
  Respuesta: Toma el valor que hay ahora en `existencias`, réstale 3 y guarda el resultado otra vez en `existencias`. Primero se calcula la derecha; después se guarda en la izquierda.
- **Un programa hace `venta = input("Venta: ")` y luego `venta * 0.12`. ¿Por qué falla y cómo se arregla?**
  Respuesta: Porque `input` siempre devuelve un texto, y un texto no se puede multiplicar por un real (`TypeError`). Se arregla convirtiendo la entrada: `venta = float(input("Venta: "))`.
- **En el editor de la página, un programa llama tres veces a `input` y la caja «Entradas» tiene dos líneas. ¿Qué pasa?**
  Respuesta: Las dos primeras llamadas toman una línea cada una; la tercera no encuentra nada y el programa se detiene con un `EOFError`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma IEEE 754 y por qué casi todos los lenguajes guardan los reales del mismo modo?
   Pista: busca «IEEE 754 punto flotante doble precisión».
2. ¿Qué es el desbordamiento de enteros (*integer overflow*) y en qué lenguajes puede ocurrir?
   Pista: busca «integer overflow» junto con el nombre de un lenguaje, como C o Go.
3. ¿Qué es el valor `None` de Python y para qué sirve un valor que representa «nada»?
   Pista: busca «Python None» en la documentación oficial.
4. ¿Por qué Python permite letras con tilde en los nombres de variables y qué propuesta lo decidió?
   Pista: busca «PEP 3131».
5. En JavaScript, ¿qué diferencia hay entre declarar una variable con `let`, con `const` y con `var`?
   Pista: busca «let const var» en MDN.

## Para saber más

### Para saber más

- [Una introducción informal a Python](https://docs.python.org/es/3/tutorial/introduction.html) · el tutorial oficial, en español: números, textos y la primera asignación
- [Aritmética de coma flotante: problemas y limitaciones](https://docs.python.org/es/3/tutorial/floatingpoint.html) · por qué 0.1 + 0.2 no da 0.3, explicado por la documentación de Python, en español
- [PEP 8, la guía de estilo de Python](https://peps.python.org/pep-0008/) · cómo nombrar variables y constantes, en inglés
- [Gramática y tipos de JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Grammar_and_types) · variables, tipos y conversiones en JavaScript, en MDN, en español
- [Basic types, en el tour de Go](https://go.dev/tour/basics/11) · los tipos de Go y sus conversiones, con un editor para probar, en inglés
