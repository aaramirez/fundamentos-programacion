---
titulo: "Bucles: repetir sin copiar"
curso: "Fundamentos de programación"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/05-bucles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Bucles: repetir sin copiar

*Al cerrar el día, Amparo repasa el cuaderno renglón por renglón y suma cada venta. Hace siempre lo mismo, una vez por renglón, hasta que se acaban. Eso es un bucle: un paso que se escribe una sola vez y se repite las veces que haga falta. En este capítulo conoces las dos formas de repetir que tiene casi cualquier lenguaje, while (mientras algo sea cierto) y for (por cada elemento o un número de veces), cómo asegurarte de que un bucle termina, cómo salir antes o saltar una vuelta, y los patrones que más se usan: el acumulador, el contador, el mayor y el menor. Al final, la caja de Tienda Amparo hace su primer cierre del día: pide ventas hasta que escribes fin y muestra el total, la venta mayor y el promedio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/05-bucles.html.

## Por qué repetir con un bucle y no copiando líneas

En el capítulo 3, la caja de Tienda Amparo sumó tres ventas. En el capítulo 4 aprendió a decidir si una venta lleva descuento. Pero un día de verdad no tiene tres ventas: tiene las que tenga. El día de ejemplo del curso tiene seis: 12,50, 3,75, 8,20, 1,10, 25,00 y 4,60 USD.

> **Imagínalo así.** Al cerrar la tienda, Amparo abre el cuaderno y pone el dedo en el primer renglón. Suma la venta, baja el dedo al renglón siguiente, suma, baja, suma. No necesita una instrucción distinta para cada renglón: tiene una sola, «suma la venta de este renglón y baja», y la repite hasta que el dedo llega a un renglón vacío. Un bucle es esa instrucción repetida.

Con lo que sabes hasta ahora, el total del día se escribe así, una línea por venta:

```
total = 0
total = total + 12.50
total = total + 3.75
total = total + 8.20
total = total + 1.10
total = total + 25.00
total = total + 4.60
print(f"Total del día: {total:.2f} USD")
```

```
Total del día: 55.15 USD
```

Funciona, pero tiene tres problemas. El primero: con 200 ventas son 200 líneas. El segundo: mañana habrá otra cantidad de ventas y habrá que reescribir el programa. El tercero: si copias una línea con un error, el error se copia también.

Un **bucle** (*loop*) es un bloque de código que se ejecuta una y otra vez. Cada repetición se llama **vuelta** o **iteración** (*iteration*), y las líneas que se repiten forman el **cuerpo del bucle** (*loop body*). Arriba del cuerpo va la **cabecera** (*header*): la línea que dice cuántas veces, o hasta cuándo, se repite. Como en las condiciones del capítulo 4, el cuerpo se marca con sangría: todo lo que está corrido hacia la derecha, debajo de la cabecera, se repite.

*Diagrama: **Copiar líneas frente a un bucle.** A la izquierda, el total escrito sin bucle: seis líneas casi iguales, una por venta, y debajo, en naranja, los tres problemas (200 ventas son 200 líneas, otro día exige reescribir, un error copiado se repite). A la derecha, el mismo cálculo con un bucle: la cabecera `for`, una sola línea en el cuerpo y una flecha curva que vuelve a la cabecera, «una vuelta por venta». Debajo, lo que se gana: el código es el mismo con 6 ventas o con 200.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-1))

Todos los lenguajes de programación tienen bucles, y casi todos tienen las dos formas que verás a continuación: repetir *mientras* algo sea cierto y repetir *por cada* elemento de un grupo. Cambia la forma de escribirlas; la idea es la misma.

## Repetir mientras algo sea cierto: `while`

La primera forma de repetir hace una pregunta antes de cada vuelta. Si la respuesta es sí, da la vuelta; si es no, sigue con lo que viene después.

> **Imagínalo así.** «Mientras haya clientes en la fila, atiende al siguiente.» Antes de cada cliente, Amparo mira la fila. Si hay alguien, lo atiende y vuelve a mirar. Si la fila está vacía, cierra la caja. Nunca atiende a alguien sin mirar primero, y si al abrir no hay nadie, no atiende a nadie.

En Python se escribe con la palabra `while` (en inglés, «mientras»), una condición y dos puntos. La condición es una expresión booleana, como las del capítulo 4. Este programa pide tres ventas:

```
total = 0
vuelta = 1
while vuelta <= 3:
    venta = float(input("Venta " + str(vuelta) + ": "))
    total = total + venta
    vuelta = vuelta + 1
print(f"Total: {total:.2f} USD")
print("Al salir, vuelta vale", vuelta)
```

Con las entradas 12.50, 3.75 y 8.20, muestra:

```
Venta 1: 12.50
Venta 2: 3.75
Venta 3: 8.20
Total: 24.45 USD
Al salir, vuelta vale 4
```

Sigue el programa línea por línea. `vuelta` empieza en 1. La línea 3 pregunta: ¿1 es menor o igual que 3? Sí, así que entra al cuerpo: pide una venta, la suma y le suma 1 a `vuelta`, que pasa a 2. Al terminar el cuerpo, el programa vuelve a la línea 3 y pregunta otra vez: ¿2 ≤ 3? Sí. Otra vuelta, y `vuelta` pasa a 3. ¿3 ≤ 3? Sí. Otra vuelta, y `vuelta` pasa a 4. ¿4 ≤ 3? No: el bucle termina y el programa sigue en la línea 7.

La variable `vuelta` es un **contador** (*counter*): una variable que lleva la cuenta de las vueltas. Fíjate en la última línea de la salida: al salir, `vuelta` vale 4, no 3. Hicieron falta tres vueltas y cuatro preguntas, porque la última pregunta es la que dice «no».

*Diagrama: **El diagrama de flujo de `while`.** Arriba, la preparación (`total = 0`, `vuelta = 1`). Debajo, el rombo de la pregunta, `vuelta <= 3`. Por el «sí» se baja al cuerpo del bucle (pedir la venta, sumarla, avanzar `vuelta`) y una flecha sube por la izquierda de vuelta al rombo. Por el «no» se sale hacia la derecha, a `print(total)`. A la derecha, la tabla de las cuatro preguntas: con `vuelta` en 1, 2 y 3 la respuesta es sí; con 4 es no. Abajo, la advertencia: si la condición es falsa desde el principio, el cuerpo no se ejecuta nunca.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-2))

Dos detalles importan. El primero: la pregunta va antes de cada vuelta, así que un `while` puede dar cero vueltas. Si `vuelta` empezara en 5, el programa no pediría ninguna venta. El segundo: algo dentro del cuerpo tiene que cambiar la respuesta. Aquí es `vuelta = vuelta + 1`. Sin esa línea, la pregunta daría «sí» para siempre, como verás en la sección del bucle infinito.

## Repetir un número de veces o por cada elemento: `for`

Muchas veces no hace falta una pregunta: ya sabes qué vas a recorrer. Las seis ventas del día, los ocho productos de la tienda, los números del 1 al 6.

> **Imagínalo así.** «Por cada producto del pedido, pásalo por el lector y ponlo en la bolsa.» Quien atiende no cuenta los productos antes de empezar ni pregunta en cada uno si quedan más. Toma el primero, después el siguiente, y cuando no queda ninguno, termina. La lista de productos manda.

Esa es la segunda forma de repetir: `for` (en inglés, «para», en el sentido de «para cada»). En Python se escribe `for`, el nombre de una variable, la palabra `in` («en») y lo que se va a recorrer:

```
total = 0
for venta in [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]:
    total = total + venta
print(f"Total del día: {total:.2f} USD")
```

```
Total del día: 55.15 USD
```

Los corchetes arman una **lista** (*list*): varios valores juntos, en orden, separados por comas. Este capítulo la usa solo para tener algo que recorrer; el capítulo 9 explica las listas a fondo. Lo que importa aquí es el `for`. En la primera vuelta, `venta` vale 12.5; en la segunda, 3.75; en la tercera, 8.2, y así hasta 4.6. Después de la sexta no quedan ventas y el bucle termina. No hay condición escrita ni contador que avanzar: el `for` sabe solo cuándo se acaba la lista.

Para repetir un número de veces se usa `range` (en inglés, «rango»), que da una serie de números enteros:

```
for numero in range(1, 7):
    print("Venta número", numero)
```

```
Venta número 1
Venta número 2
Venta número 3
Venta número 4
Venta número 5
Venta número 6
```

`range(1, 7)` empieza en 1 y se detiene **antes** de 7: da 1, 2, 3, 4, 5 y 6. El segundo número es un tope que nunca se incluye. Si escribes un solo número, `range(6)`, empieza en 0 y da 0, 1, 2, 3, 4 y 5: también seis números. Que el tope quede afuera parece raro al principio, pero tiene una ventaja: `range(6)` da exactamente 6 vueltas, y `range(1, 7)` da 7 − 1 = 6. El capítulo 6 vuelve sobre este detalle, porque es la fuente de uno de los errores más comunes.

*Diagrama: **El flujo de `for` y los números de `range`.** A la izquierda, el diagrama de flujo de `for venta in [...]`: el rombo pregunta si quedan ventas sin visitar; por el «sí», `venta` toma la siguiente y se ejecuta el cuerpo; por el «no», sigue el programa. A la derecha, arriba, la fila de las seis ventas con una flecha en la tercera, 8.20, la que toma `venta` en la vuelta 3. Debajo, `range(1, 7)` como seis cajas del 1 al 6 y una séptima, el 7, punteada y tachada: el tope no entra. Más abajo, `range(6)`, del 0 al 5.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-3))

¿Cuándo `while` y cuándo `for`? Usa `for` cuando sabes qué vas a recorrer: una lista, los números del 1 al 6, las letras de un texto. Usa `while` cuando no sabes cuántas vueltas habrá y solo sabes cuándo parar: «mientras la clienta siga comprando», «mientras no escriba fin». Todo lo que hace un `for` se puede escribir con un `while` y un contador, pero el `for` es más corto y no deja olvidar el avance.

El laboratorio muestra los dos en cámara lenta, con el contador y el acumulador a la vista.

> **Laboratorio interactivo: Bucle en cámara lenta: avanza una vuelta a la vez y mira cómo cambian el contador y el acumulador**
>
> Elige un bucle (el `while` de los tres panes, o un `for` sobre las ventas del día que suma, cuenta o busca la mayor) y avánzalo paso a paso. La tabla de vueltas agrega una fila cada vez que el bucle termina una vuelta, y la lectura dice qué variable cambió y de qué valor a qué valor. Cuenta cuántas veces se ejecuta la cabecera del bucle y cuántas el cuerpo.
>
> La flecha marca la línea que se va a ejecutar; debajo, cada variable con su valor, y lo que acaba de cambiar se resalta.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-lab-1

### En otros lenguajes

La misma idea, con otra ortografía. En JavaScript, el lenguaje de las páginas web, `for…of` recorre una lista y `while` funciona igual que en Python; las llaves `{ }` marcan el cuerpo en lugar de la sangría:

```
let total = 0;
for (const venta of [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]) {
  total = total + venta;
}
console.log("Total del día:", total.toFixed(2));   // Total del día: 55.15
```

En Go hay una sola palabra para repetir, `for`. Con `range` recorre una lista; con solo una condición, hace de `while`:

```
total := 0.0
for _, venta := range []float64{12.50, 3.75, 8.20, 1.10, 25.00, 4.60} {
	total = total + venta
}
vuelta := 1
for vuelta <= 3 {        // el «while» de Go
	vuelta = vuelta + 1
}
```

Tres lenguajes, tres ortografías, el mismo razonamiento: una cabecera que dice qué se recorre o hasta cuándo, y un cuerpo que se repite.

## El bucle infinito y la condición que garantiza que termina

Un algoritmo, decía el capítulo 1, es una receta con pasos que terminan. Un bucle mal armado puede no terminar nunca.

> **Imagínalo así.** Imagina una instrucción en la puerta de la bodega: «Mientras la caja esté llena, saca un paquete». Si alguien se olvida de sacar el paquete y solo mira la caja, la caja sigue llena, la instrucción sigue vigente y esa persona se queda mirando para siempre. No es que esté lento: es que nada cambió para que la instrucción deje de valer.

Un **bucle infinito** (*infinite loop*) es un bucle cuya condición nunca se vuelve falsa. El caso típico es olvidar la línea que avanza:

```
vuelta = 1
while vuelta <= 3:
    print("Vuelta", vuelta)
```

`vuelta` vale 1 y nada la cambia. La pregunta «¿1 ≤ 3?» da «sí» en cada vuelta, y el programa escribe «Vuelta 1» sin parar. La computadora no se da cuenta de que es un error: hace exactamente lo que dice el código.

Para no caer en esto, revisa las **tres piezas** de todo bucle con contador:

1. **Empezar**: el contador tiene un valor antes del bucle (`vuelta = 1`).
2. **Preguntar**: la condición usa ese contador (`vuelta <= 3`).
3. **Avanzar**: el cuerpo cambia el contador en la dirección que acerca la condición a falso (`vuelta = vuelta + 1`).

Una forma de comprobar la tercera pieza es preguntarse: ¿qué es lo que falta para salir, y baja en cada vuelta? En el ejemplo, lo que falta es 3 − `vuelta` + 1: vale 3, después 2, después 1, después 0. Si eso baja siempre y no puede bajar para siempre, el bucle termina. Si en alguna vuelta no baja, puede quedarse dando vueltas. En un `for` sobre una lista, lo que falta es la cantidad de elementos sin visitar, y siempre baja: por eso un `for` sobre una lista siempre termina.

*Diagrama: **El bucle que termina y el bucle infinito.** Arriba, las tres piezas de un bucle con contador: empezar (`vuelta = 1`), preguntar (`while vuelta <= 3:`) y avanzar (`vuelta = vuelta + 1`). A la izquierda, con las tres piezas: `vuelta` vale 1, 2, 3 y 4, y una barra de «lo que falta para salir» se acorta en cada fila hasta llegar a 0, cuando la pregunta da no. A la derecha, en naranja, sin la pieza de avanzar: `vuelta` vale 1 en todas las filas, la barra no se acorta y la pregunta siempre da sí. Abajo, cómo se corta un bucle infinito: en esta página, el componente lo detiene; en la terminal, Ctrl+C.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-4))

¿Qué pasa si igual se te escapa uno? En los editores de esta página, el componente cuenta las líneas que ejecuta el programa y lo detiene cuando pasa de un límite (100 000 líneas en los editores, 400 pasos en los visualizadores paso a paso), con el aviso «¿un bucle que no termina?». En tu computadora no hay ese límite: el programa sigue hasta que lo detienes con **Ctrl+C**, que en Python produce un `KeyboardInterrupt` (interrupción desde el teclado). Las dos prácticas lo muestran.

### Práctica (en el navegador): Rompe a propósito el bucle de los tres panes

Vas a quitar la pieza que avanza el contador y ver cómo el visualizador detiene el bucle infinito.

1. En el laboratorio «Bucle en cámara lenta», elige «while: tres panes» y ejecútalo paso a paso una vez, para ver el bucle sano: tres vueltas y `Total: 0.75`.
2. Pulsa «Editar el código» y borra la línea `vuelta = vuelta + 1`.
3. Pulsa «Ejecutar paso a paso» y después ⏭ (último paso).
4. Vuelve al principio con ⏮, avanza unos pasos y mira la columna `vuelta` de la tabla de vueltas (muestra las últimas ocho).

**Qué observar:** el programa se detiene con «El programa pasó de 400 pasos y se detuvo: ¿un bucle que no termina?». En la tabla, `vuelta` vale 1 en todas las filas y `total` crece sin parar (0.25, 0.5, 0.75, 1.0…): el acumulador sigue trabajando, pero el contador no avanza y la pregunta siempre da sí. No llega a mostrar ningún total, porque el `print` está después del bucle.

### Práctica (en la terminal): Detén un bucle infinito con Ctrl+C

Vas a correr en tu computadora un programa que no termina, a propósito, y detenerlo. Necesitas Python y la carpeta del proyecto: descarga [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip), descomprímelo y abre una terminal en la carpeta `caja-tienda` (la terminal a fondo está en [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html)).

```
# Windows
py cap05_bucles/05_bucle_infinito.py

# macOS y Linux
python3 cap05_bucles/05_bucle_infinito.py
```

1. Mira la terminal unos segundos: aparece «Vuelta 1 - ¿cuándo termino?» cada medio segundo.
2. Pulsa Ctrl+C (en macOS también es Control+C, no Cmd).
3. Abre el archivo en un editor de texto y lee el comentario de la línea 8.

**Qué observar:** la línea se repite siempre con «Vuelta 1», porque a ese bucle le falta la línea `vuelta = vuelta + 1`. Al pulsar Ctrl+C, Python se detiene y muestra un mensaje que termina en `KeyboardInterrupt`, con la línea en la que estaba, casi siempre la de `time.sleep`: la pausa de medio segundo que lleva el programa para no llenar la pantalla. El último `print` del archivo nunca se ejecuta. Si agregas `vuelta = vuelta + 1` al final del cuerpo, con la misma sangría, el programa da tres vueltas y termina solo.

A veces el bucle infinito es a propósito. Un servidor web, el programa que entrega páginas, repite para siempre «espera un pedido, atiéndelo»; el lector de códigos de barras de un supermercado repite «espera un producto, súmalo». En esos casos, el bucle se escribe `while True:` («mientras verdadero», una condición que nunca es falsa) y la salida está adentro, con `break`, que es la sección siguiente.

## Salir antes o saltar una vuelta: `break` y `continue`

La cabecera de un bucle decide cuándo termina, pero a veces la decisión aparece en medio del cuerpo. Para eso están dos instrucciones que existen, con el mismo nombre, en casi todos los lenguajes.

> **Imagínalo así.** Amparo suma el cuaderno renglón por renglón. Si llega a un renglón tachado, una venta que se anuló, no lo suma y pasa al siguiente: salta esa vuelta. Si llega al renglón donde escribió «fin del día», deja de sumar, aunque queden páginas en blanco: sale del bucle. Saltar un renglón es `continue`; dejar de leer es `break`.

**`continue`** («continuar») abandona la vuelta actual y salta a la siguiente: no ejecuta lo que queda del cuerpo. La caja rechaza las ventas de 0 o menos; con `continue`, una venta mal escrita no entra al total:

```
total = 0
for venta in [12.50, 3.75, -2.00, 8.20]:
    if venta <= 0:
        print("Rechazada:", venta)
        continue
    total = total + venta
print(f"Total: {total:.2f} USD")
```

```
Rechazada: -2.0
Total: 24.45 USD
```

En la tercera vuelta, `venta` vale −2.0: la condición se cumple, se muestra el aviso y `continue` salta a la cuarta vuelta sin pasar por la suma. El total es 12,50 + 3,75 + 8,20 = 24,45 USD.

**`break`** («romper») sale del bucle de inmediato, aunque la condición de la cabecera siga siendo verdadera. Es la pieza que faltaba para pedir ventas sin saber cuántas habrá:

```
total = 0
while True:
    texto = input("Venta (o fin): ")
    if texto == "fin":
        break
    total = total + float(texto)
print(f"Total: {total:.2f} USD")
```

Con las entradas 12.50, 3.75 y fin, muestra `Total: 16.25 USD`. El bucle pide un texto; si es «fin», `break` lo corta y el programa sigue en el `print`. Si no, lo convierte en número y lo suma. Fíjate en el orden: primero se compara el texto con «fin», después se convierte. Al revés, `float("fin")` daría un `ValueError`, como viste en el capítulo 3.

La palabra «fin» es un **valor centinela** (*sentinel value*): un valor especial que no es un dato, sino una señal de que los datos se acabaron. Es como el renglón «fin del día» del cuaderno. Un buen centinela no se puede confundir con un dato válido: «fin» nunca es una venta.

*Diagrama: **`break` y `continue` en un diagrama de flujo.** A la izquierda, `continue`: dentro del `for`, el rombo `venta <= 0`; por el «sí», el aviso «Rechazada» y una flecha naranja punteada que vuelve a la cabecera sin pasar por la suma. Por el «no», `total = total + venta` y la vuelta normal. A la derecha, `break`: `while True`, el `input` y el rombo `texto == "fin"`; por el «sí», una flecha naranja sale del bucle hacia `print(total)`; por el «no», la suma y la vuelta al principio. Abajo: `continue` corta una vuelta; `break` corta el bucle entero.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-5))

Úsalos con cuidado. Un bucle con muchos `break` y `continue` repartidos se vuelve difícil de seguir, porque ya no basta con leer la cabecera para saber cuándo termina. Un `break` para un centinela y un `continue` para descartar datos inválidos al principio del cuerpo son los usos más claros.

## Acumuladores y contadores: sumatoria, productoria, conteo, máximo y mínimo

Casi todos los bucles de este capítulo hacen lo mismo con una variable: le dan un valor antes, la cambian en cada vuelta y la usan después. Ese patrón tiene nombre.

> **Imagínalo así.** Una alcancía. Antes de empezar, la vacías. Cada día echas lo que te sobró. A fin de mes, la rompes y cuentas lo que hay. La alcancía no sabe cuántos días van ni qué echaste el martes: solo guarda lo acumulado. Si te olvidas de vaciarla al principio, la cuenta del mes sale con lo del mes anterior.

Un **acumulador** (*accumulator*) es una variable que junta un resultado vuelta a vuelta. Tiene siempre tres momentos: un **valor inicial** antes del bucle, una **actualización** en cada vuelta y un **resultado** después. `total` es un acumulador: empieza en 0, suma cada venta y al final tiene el total del día. Un contador es un acumulador que suma de a 1.

Este programa calcula cuatro resultados en un solo recorrido de las ventas del día:

```
total = 0       # sumatoria: empieza en 0
cantidad = 0    # contador: empieza en 0
grandes = 0     # conteo con condición: ventas de 20 USD o más
for venta in [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]:
    total = total + venta
    cantidad = cantidad + 1
    if venta >= 20:
        grandes = grandes + 1
    if cantidad == 1:   # la primera venta es, por ahora, la mayor y la menor
        mayor = venta
        menor = venta
    if venta > mayor:
        mayor = venta
    if venta < menor:
        menor = venta
print(f"Total: {total:.2f} USD")
print(f"Ventas: {cantidad} - con descuento: {grandes}")
print(f"Mayor: {mayor:.2f} USD - menor: {menor:.2f} USD")
```

```
Total: 55.15 USD
Ventas: 6 - con descuento: 1
Mayor: 25.00 USD - menor: 1.10 USD
```

Cada patrón tiene su valor inicial, y elegirlo mal es el error más común:

- **Sumatoria** (*sum*): empieza en 0, porque sumar 0 no cambia nada.
- **Conteo** (*count*): empieza en 0 y suma 1. Con una condición adelante, cuenta solo los que la cumplen: `grandes` cuenta las ventas que llevan el descuento de 5 % (solo la de 25,00 USD).
- **Productoria** (*product*): multiplica en cada vuelta, así que empieza en 1, porque multiplicar por 1 no cambia nada. Si empezara en 0, todo daría 0.
- **Máximo** y **mínimo** (*maximum*, *minimum*): empiezan con el primer dato. La primera venta es, por ahora, la mayor y la menor; después, cada venta que supera a `mayor` toma su lugar. Si `menor` empezara en 0, ninguna venta sería menor que 0 y el resultado sería 0, una venta que no existe.

La productoria aparece menos en la caja, pero tiene un uso clásico: contar de cuántas formas se puede ordenar algo. Cuatro productos en un estante se pueden ordenar de 1 × 2 × 3 × 4 formas:

```
formas = 1      # productoria: empieza en 1, no en 0
for numero in range(1, 5):
    formas = formas * numero
    print("Hasta el producto", numero, "->", formas, "formas")
```

La última línea que muestra es `Hasta el producto 4 -> 24 formas`.

El **promedio** (*average*) no es un acumulador: se calcula al final, con dos acumuladores, dividiendo el total entre la cantidad: 55,15 / 6 = 9,19 USD (el valor exacto es 9,1916…, redondeado a dos decimales). Hay una trampa: un día sin ventas tiene cantidad 0, y dividir entre 0 detiene el programa con un `ZeroDivisionError`. Por eso el promedio se calcula solo `if cantidad > 0`.

*Diagrama: **El patrón del acumulador.** Arriba, sus tres momentos unidos por flechas: valor inicial antes del bucle, actualización en cada vuelta y resultado después. Debajo, una tabla de seis acumuladores con su valor inicial, su actualización y lo que dan con las ventas del día: sumatoria (`total = 0`, 55.15), conteo (`cantidad = 0`, 6), conteo con condición (`grandes = 0`, 1), productoria (`formas = 1`, 24 con los números del 1 al 4; en naranja, «en 0, todo daría 0»), máximo (la primera venta, 25.00) y mínimo (la primera venta, 1.10). Abajo, en naranja: el promedio se calcula al final, 55.15 / 6 = 9.19, y solo si `cantidad > 0`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-6))

Con todo esto junto, la caja de Tienda Amparo ya puede hacer su primer cierre del día: un `while True` que pide ventas hasta el centinela «fin», un `continue` que rechaza las de 0 o menos, tres acumuladores y el promedio protegido.

> **Laboratorio interactivo: El cierre de caja: un bucle que pide ventas hasta que escribes «fin» y muestra el total, la mayor y el promedio**
>
> El programa completo del cierre, con las seis ventas del día en la caja «Entradas». Ejecútalo y compara con los resultados de esta sección. Después prueba los otros días de ejemplo: con una venta de 0, sin ventas o sin «fin» al final. La lectura cuenta las vueltas, las ventas sumadas y las rechazadas, y explica qué pasó cuando algo sale mal. Por último, cambia el programa: agrega la venta menor o el conteo de las que llevan descuento.
>
> Cada línea de «Entradas» es lo que Amparo escribiría en la caja.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-lab-2

### Práctica (en el navegador): Agrega la venta menor y las ventas con descuento al cierre de caja

Vas a sumar dos acumuladores al programa del laboratorio «El cierre de caja». Estas son las cuatro líneas del mínimo:

```
    if cantidad == 1:
        menor = venta
    if venta < menor:
        menor = venta
```

1. En el editor del laboratorio, pega esas cuatro líneas debajo de las cuatro de `mayor`, con la misma sangría.
2. Al final del programa, dentro del `if cantidad > 0:`, agrega la línea `print(f"Menor: {menor:.2f} USD")` con la misma sangría que los otros `print` de ese bloque.
3. Ejecuta con las seis ventas del día.
4. Ahora agrega un contador `grandes = 0` antes del bucle, súmale 1 dentro del cuerpo cuando `venta >= 20` y muéstralo al final. Ejecuta otra vez.
5. Por último, mueve `grandes = 0` adentro del bucle, como primera línea del cuerpo, y ejecuta.

**Qué observar:** la salida suma `Menor: 1.10 USD` y aparece una casilla «Menor» en la lectura. El contador de ventas con descuento da 1: solo la venta de 25,00 USD llega a 20. Con `grandes = 0` dentro del bucle, el resultado es 0: el contador vuelve a 0 al empezar cada vuelta, también en la última, la del «fin», que lo borra justo antes del `break`. Es la alcancía que se vacía todos los días. El capítulo 6 enseña a encontrar ese error con una traza.

## Bucles anidados: una tabla de filas y columnas

El cuerpo de un bucle puede tener cualquier instrucción, también otro bucle. Así se recorre una tabla.

> **Imagínalo así.** Piensa en un reloj. Por cada vuelta de la aguja de las horas, la de los minutos da una vuelta completa, de 0 a 59. La de las horas no avanza hasta que la de los minutos termina su vuelta. Dos bucles, uno dentro del otro: el de afuera es lento; el de adentro, rápido.

Unos **bucles anidados** (*nested loops*) son un bucle dentro del cuerpo de otro. Por cada vuelta del de afuera, el de adentro da todas las suyas. Amparo quiere una tabla para cobrar rápido: el precio de 1, 2 y 3 unidades de pan, leche y huevos.

```
print("Cant.   Pan Leche Huevos")
for cantidad in range(1, 4):
    fila = str(cantidad) + "    "
    for precio in [0.25, 1.10, 2.40]:
        fila = fila + f"  {cantidad * precio:.2f}"
    print(fila)
```

```
Cant.   Pan Leche Huevos
1      0.25  1.10  2.40
2      0.50  2.20  4.80
3      0.75  3.30  7.20
```

El bucle de afuera recorre las filas: `cantidad` vale 1, después 2, después 3. En cada fila, el de adentro recorre las columnas: `precio` vale 0.25, 1.10 y 2.40, y cada vuelta agrega un número a `fila`. Cuando el de adentro termina, el `print`, que tiene la sangría del bucle de afuera, muestra la fila completa. La variable `fila` vuelve a empezar en cada vuelta de afuera, a propósito: cada fila es nueva.

*Diagrama: **Bucles anidados: una tabla de filas y columnas.** A la izquierda, el código, con el bucle de afuera (`for cantidad in range(1, 4)`) en un recuadro y, dentro, el de adentro (`for precio in [0.25, 1.10, 2.40]`) en otro. A la derecha, la tabla de 3 por 3 con los precios: la flecha de arriba es el bucle de adentro, que recorre una fila; la de la izquierda, el de afuera, que baja de fila en fila. Cada celda trae su número de visita, del ① al ⑨: primero toda la fila 1, después la 2, después la 3. Abajo: 3 × 3 = 9 vueltas del bucle de adentro; con 100 por 100 serían 10 000.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html#05-diagrama-7))

Cuenta las vueltas: 3 de afuera y, por cada una, 3 de adentro, en total 3 × 3 = 9. Los bucles anidados multiplican el trabajo. Con 8 productos y cantidades del 1 al 10 son 80 vueltas, nada para una computadora; con 10 000 clientes comparados contra otros 10 000, son 100 millones. Por qué eso importa, y cómo se evita, es tema de [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/temario.html).

> **En la práctica.** **Los bucles que no ves.** Casi todo el software que usas está hecho de bucles. La caja registradora de un supermercado repite «lee un código, busca el precio, súmalo» hasta que la cajera pulsa la tecla de total, que hace de centinela. La app del banco recorre tus movimientos del mes para sumar los gastos: un acumulador. El cierre de facturación de una empresa de servicios recorre, de noche, todas las cuentas de clientes, y dentro de cada cuenta, todos sus consumos: dos bucles anidados. Un servidor web es un `while True` que espera pedidos. Cuando alguien de sistemas dice que «el proceso se colgó», muchas veces se trata de un bucle que no termina; y cuando dice que «el reporte tarda horas», muchas veces son bucles anidados sobre muchos datos. Saber qué es un bucle te ayuda a entender esas conversaciones aunque nunca escribas uno en el trabajo.

## Lo que te llevas

**El acumulador: un valor inicial, un bucle que lo actualiza y un resultado al final.** Un bucle escribe una vez un paso que se repite: una cabecera dice cuántas veces o hasta cuándo, y el cuerpo, marcado con sangría, se ejecuta en cada vuelta. `while` repite mientras una condición sea cierta y la pregunta antes de cada vuelta, así que puede dar cero vueltas; `for` recorre una lista o los números de `range`, que empieza en el primero y para antes del tope. Un bucle con contador necesita tres piezas, empezar, preguntar y avanzar; sin la última, es un bucle infinito, que en esta página corta el componente y en la terminal se detiene con Ctrl+C. `break` sale del bucle, por ejemplo al llegar al centinela «fin», y `continue` salta una vuelta, por ejemplo una venta rechazada. Los patrones del acumulador, sumatoria y conteo desde 0, productoria desde 1, máximo y mínimo desde el primer dato, resuelven casi todo lo que la caja necesita, y el promedio se calcula al final, solo si hubo ventas. Un bucle dentro de otro recorre una tabla y multiplica las vueltas. En el capítulo siguiente aprendes a seguir estos bucles a mano, con una tabla de traza, para entender qué hacen y encontrar dónde se equivocan.

## Pruébate

### Pruébate

- **¿Cuántas veces se ejecuta el cuerpo de `while vuelta <= 3:` si `vuelta` empieza en 5?**
  Respuesta: Ninguna. La condición se pregunta antes de cada vuelta, y 5 ≤ 3 es falso desde el principio.
- **¿Qué números da `range(2, 5)`?**
  Respuesta: 2, 3 y 4. Empieza en el primero y se detiene antes del tope, que no se incluye.
- **Un `while` no termina nunca. ¿Qué es lo primero que revisas?**
  Respuesta: Que el cuerpo tenga la pieza que avanza: una línea que cambie la variable de la condición en la dirección que la vuelve falsa, como `vuelta = vuelta + 1`.
- **¿Qué diferencia hay entre `break` y `continue`?**
  Respuesta: `break` sale del bucle entero y el programa sigue después de él; `continue` abandona solo la vuelta actual y salta a la siguiente.
- **¿Por qué una productoria empieza en 1 y no en 0?**
  Respuesta: Porque multiplicar por 1 no cambia el resultado, y multiplicar por 0 lo dejaría en 0 para siempre.
- **¿Por qué el cierre de caja calcula el promedio solo si `cantidad > 0`?**
  Respuesta: Porque el promedio es total entre cantidad, y en un día sin ventas eso sería dividir entre 0, que detiene el programa con un `ZeroDivisionError`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el bucle `do … while` de lenguajes como C, Java o JavaScript, y en qué se diferencia de un `while`?
   Pista: busca «do while» en la guía de bucles de MDN.
2. ¿Qué hace la palabra `else` después de un `for` o un `while` en Python, y cuándo se ejecuta?
   Pista: busca «cláusula else en bucles» en el tutorial de Python.
3. ¿Por qué `range(1000000)` no ocupa la memoria de un millón de números?
   Pista: busca «range objeto perezoso» o «lazy sequence».
4. ¿Qué es el «problema de la parada» (*halting problem*) y qué dice sobre la posibilidad de detectar todos los bucles infinitos?
   Pista: busca Alan Turing, 1936.
5. ¿Qué es el «bucle de eventos» (*event loop*) de un navegador o de un servidor?
   Pista: busca «event loop JavaScript».

## Para saber más

### Para saber más

- [Más herramientas para control de flujo](https://docs.python.org/es/3/tutorial/controlflow.html) · el tutorial oficial de Python: while, for, range, break y continue, en español
- [Bucles e iteración](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration) · la guía de MDN sobre los bucles de JavaScript, con do…while, en español
- [A Tour of Go: For](https://go.dev/tour/flowcontrol/1) · el recorrido oficial de Go, que muestra cómo su único for hace también de while, en inglés
- [Python Tutor](https://pythontutor.com/) · pega cualquier bucle de este capítulo y míralo dar vueltas paso a paso, gratis y sin registro
