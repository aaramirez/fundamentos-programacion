---
titulo: "Seguir un programa a mano: trazas y aserciones"
curso: "Fundamentos de programación"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/06-trazas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguir un programa a mano: trazas y aserciones

*Cuando un programa da un resultado que no esperabas, la tentación es cambiar algo al azar y volver a probar. Este capítulo enseña lo contrario: ejecutar el programa a mano, con lápiz y papel, como lo haría la computadora, línea por línea y sin adivinar intenciones. La herramienta es la tabla de traza, una fila por paso y una columna por variable. Con ella aprendes a predecir antes de ejecutar, a encontrar la primera fila en la que el programa se aparta de lo que esperabas, a escribir en el propio código lo que debería ser cierto con una aserción, a reconocer lo que no cambia en cada vuelta de un bucle y a cazar el error más común de todos: contar uno de más o uno de menos. El caso es un bucle de la caja de Tienda Amparo que cuenta una venta de menos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/06-trazas.html.

## Por qué leer código como lo lee la computadora

En el capítulo 5, la caja de Tienda Amparo aprendió a repetir. Con los bucles llegan los primeros resultados que sorprenden: un total que no cuadra, un contador que se queda corto, un programa que no termina. Este capítulo trata de qué hacer en ese momento.

> **Imagínalo así.** Imagina que le dejas a alguien recién llegado a la tienda una nota: «Suma las ventas del cuaderno». Esa persona no sabe nada de la tienda, así que hace exactamente lo que dice la nota, ni más ni menos. Si la nota dice «empieza en la página 2», empieza en la página 2, aunque las ventas empiecen en la 1. No te va a preguntar qué quisiste decir. Una computadora es esa persona, pero mucho más rápida y mucho más literal.

Quien escribe un programa sabe lo que *quiso* escribir. La computadora no: solo tiene dos cosas, la línea que sigue y el **estado** (*state*), el valor de todas las variables en ese instante, como viste en el capítulo 3. Con esas dos cosas calcula el estado siguiente, y así una línea tras otra. Por eso, cuando un resultado sale mal, releer el código con la intención en la cabeza no sirve de mucho: lees lo que querías, no lo que escribiste. Hay que leerlo como la computadora, sin intención.

Seguir un programa así se llama hacer una **traza** (*trace*): ejecutarlo a mano, paso a paso, anotando cómo cambia el estado. Hecha con lápiz y papel, sin computadora, en América Latina se le dice **prueba de escritorio** (en inglés, *desk check* o *hand tracing*). Es la técnica más vieja de la programación, y sigue siendo la más usada para entender un fragmento corto: en un examen, en una entrevista de trabajo o frente a un error que no se deja ver.

*Diagrama: **Cómo lee el código la computadora.** A la izquierda, un programa de cuatro líneas con una flecha en la línea 3, `total = total + venta`. Encima, tachada, la intención de quien lo escribió («sumar las tres ventas»), que la computadora no ve. A la derecha, lo único que tiene: el estado antes de la línea (`venta` 3.75, `total` 0) y el estado después (`total` 3.75, resaltado). Abajo, tres herramientas que hacen lo mismo que tu lápiz: la prueba de escritorio en papel, los visualizadores paso a paso (el de esta página o Python Tutor) y el depurador de un editor como VS Code o Thonny.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-1))

Hoy hay herramientas que hacen la traza por ti. Los **visualizadores paso a paso**, como el de los laboratorios de este curso o Python Tutor, muestran la línea que sigue y las variables en cada paso. Los **depuradores** (*debuggers*) de los editores, como los de VS Code o Thonny, detienen un programa de verdad en la línea que elijas y dejan mirar su estado; el capítulo 12 los usa. Pero todas esas herramientas hacen lo mismo que una persona con lápiz y papel, y solo sirven si sabes qué mirar. Eso es lo que entrena la traza a mano.

## La tabla de traza: una fila por paso y una columna por variable

Una traza se anota en una tabla. Este programa suma las ventas del día y cuenta cuántas llevan el descuento de 5 % (las de 20 USD o más):

```
total = 0
grandes = 0
for venta in [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]:
    total = total + venta
    if venta >= 20:
        grandes = grandes + 1
print(f"Total: {total:.2f} USD")
print("Con descuento:", grandes)
```

> **Imagínalo así.** Piensa en el libro de caja de Amparo: una columna para la fecha, otra para lo que entró, otra para lo que salió y otra para el saldo. Cada renglón es un día. Si el saldo de hoy no cuadra, no revisa todo el libro: busca el primer renglón donde el saldo dejó de ser el correcto. Una tabla de traza es un libro de caja del programa.

La **tabla de traza** (*trace table*) tiene una columna por variable, más una para la salida, y una fila por paso. Se arma así:

1. Una columna por cada variable del programa, en el orden en que aparecen, y una última para lo que muestra `print`.
2. Una primera fila con el estado inicial: lo que valen las variables antes del bucle.
3. Una fila por cada vuelta del bucle (o por cada línea, si quieres más detalle), con los valores al terminar esa vuelta. Si una variable no cambió, la celda puede quedar vacía; la que cambió se marca.
4. La salida, en una última fila o debajo de la tabla.

Para el programa de arriba, con una fila por vuelta, queda así:

| vuelta | venta | total | grandes |
|---|---|---|---|
| antes |  | 0 | 0 |
| 1 | 12.5 | 12.5 |  |
| 2 | 3.75 | 16.25 |  |
| 3 | 8.2 | 24.45 |  |
| 4 | 1.1 | 25.55 |  |
| 5 | 25.0 | 50.55 | **1** |
| 6 | 4.6 | 55.15 |  |

Salida, después del bucle: `Total: 55.15 USD` y `Con descuento: 1`.

Léela de arriba abajo. En cada vuelta, `total` es el de la fila anterior más la `venta` de esta fila: 12,5 + 3,75 = 16,25; 16,25 + 8,2 = 24,45, y así. `grandes` cambia una sola vez, en la vuelta 5, porque 25,0 es la única venta que llega a 20. La tabla explica la salida sin ejecutar nada.

*Diagrama: **La tabla de traza.** La misma tabla del texto dibujada como una hoja: columnas `vuelta`, `venta`, `total`, `grandes` y salida; una fila «antes» con el estado inicial, seis filas de vueltas y una fila «después» con las dos líneas de la salida. La celda de `grandes` en la vuelta 5 está resaltada: es el único cambio de esa columna. Al costado, cuatro notas: una fila por vuelta (o por línea), una columna por variable más la salida, la celda que cambia se marca y la vacía no cambió, y la fila «antes» es el punto de partida de la vuelta 1.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-2))

Hay dos formas de anotar. La fina tiene una fila por *línea* ejecutada, con su número; sirve para un fragmento corto o para el lugar exacto donde está el error. La gruesa tiene una fila por *vuelta*; sirve para ver el bucle entero de un vistazo. Lo normal es empezar por la gruesa y pasar a la fina cuando ya sabes en qué vuelta mirar.

> **Laboratorio interactivo: Traza guiada: completa la tabla de un bucle y compárala con la ejecución real**
>
> El programa del total y los descuentos, y una tabla vacía con una fila por vuelta. Escribe tú el valor de `total` y de `grandes` al terminar cada vuelta, sin ejecutar nada. Después pulsa «Comprobar con la ejecución real»: Python ejecuta el mismo programa en la página, y la tabla marca en verde lo que coincide y en naranja lo que no, y la lectura dice cuál es la primera diferencia. El segundo programa, «El total que se reinicia», es el de la sección siguiente: llénalo antes de leerla.
>
> Escribe el valor de cada variable **al terminar cada vuelta**. Se aceptan punto o coma decimal.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-lab-1

## Predecir antes de ejecutar: qué esperabas y qué pasó

Una traza rinde más cuando se hace *antes* de ejecutar, porque entonces tienes algo con qué comparar.

> **Imagínalo así.** Antes de pesar un kilo de arroz, Amparo ya sabe más o menos cuánto debería marcar la balanza. Si marca 1,4 kilos, se da cuenta enseguida de que algo anda mal: la balanza, la bolsa o el arroz. Si no tuviera ninguna expectativa, anotaría 1,4 y seguiría. Sin una predicción, un resultado equivocado parece tan bueno como uno correcto.

Mira este programa y, antes de seguir leyendo, escribe en un papel qué total va a mostrar:

```
for venta in [12.50, 3.75, 8.20]:
    total = 0
    total = total + venta
print("Total:", total)
```

Lo más probable es que hayas escrito 24,45: es lo que el programa parece querer hacer. Ejecutado, muestra:

```
Total: 8.2
```

La diferencia entre lo que esperabas y lo que pasó no es un fracaso: es la pista. El método tiene cuatro pasos:

1. **Predecir**: escribe la salida que esperas y, si puedes, la tabla de traza que esperas.
2. **Ejecutar**: córrelo de verdad.
3. **Comparar**: si coincide, tu idea del programa era correcta.
4. Si no coincide, **busca la primera diferencia**: recorre la tabla esperada y la real desde arriba, y la primera fila que no coincide señala la línea que hay que leer.

En el ejemplo, la tabla esperada dice que después de la vuelta 2 `total` vale 16,25. La real dice 3,75. Es la primera fila distinta, así que el error está en lo que pasa durante la vuelta 2. Haz la traza fina de esa vuelta, línea por línea: `venta` toma 3.75; la línea 2 pone `total` en 0; la línea 3 suma 0 + 3,75. Ahí está: `total = 0` está *dentro* del bucle, con sangría, y vacía el acumulador al empezar cada vuelta. Es la alcancía del capítulo 5, que alguien vacía todos los días. Al final solo sobrevive la última venta, 8,2. Corrido un renglón hacia la izquierda, antes del `for`, el programa muestra 24.45.

*Diagrama: **Predecir antes de ejecutar.** A la izquierda, el ciclo de cuatro pasos: predecir, ejecutar, comparar y, si no coincide, buscar la primera diferencia, en naranja, con una flecha punteada que vuelve a predecir. A la derecha, el ejemplo: una tabla con el total esperado (12.5, 16.25, 24.45) y el real (12.5, 3.75, 8.2), con la fila de la vuelta 2 marcada como la primera diferencia. Debajo, el código con la línea `total = 0` resaltada en naranja: está dentro del bucle y vuelve a 0 en cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-3))

Fíjate en que no hizo falta adivinar ni probar cambios al azar. La comparación dijo en qué vuelta mirar, y la traza fina de esa vuelta, en qué línea. Ese orden, primero dónde y después por qué, es el que usan los programadores con experiencia, también con programas de miles de líneas.

### Práctica (en el navegador): Predice y compara en Python Tutor

Vas a predecir el resultado de un bucle y comprobarlo con un visualizador paso a paso público, gratuito y sin registro. Usa el programa del total que se reinicia.

1. En un papel, arma la tabla de traza que esperas: columnas `venta` y `total`, una fila por vuelta, y la salida.
2. Abre [pythontutor.com](https://pythontutor.com/), elige la opción para visualizar código Python y pega el programa de arriba.
3. Pulsa el botón para visualizar la ejecución y avanza con «Next» (siguiente) una línea a la vez. A la derecha, en «Frames», está el estado.
4. Compara cada paso con tu tabla y anota en qué vuelta aparece la primera diferencia.
5. Vuelve a editar el código, mueve `total = 0` antes del `for` (sin sangría) y visualízalo otra vez.

**Qué observar:** con el programa original, en cada vuelta Python Tutor muestra `total` en 0 justo después de la línea 2, y después con el valor de la venta: 12.5, 3.75, 8.2. La salida final es `Total: 8.2`. Con `total = 0` fuera del bucle, `total` crece vuelta a vuelta (12.5, 16.25, 24.45) y la salida es `Total: 24.45`. La herramienta no te dice dónde está el error: te muestra el estado, y tu predicción hace el resto. Es lo mismo que hace el laboratorio «Traza guiada» con su segundo programa.

## Aserciones: escribir en el código lo que debería ser cierto en ese punto

Mientras haces una traza, vas pensando cosas como «aquí `venta` tiene que ser positiva» o «al salir del bucle `cantidad` tiene que valer 6». Esas ideas se pueden escribir dentro del programa, para que la computadora las compruebe cada vez.

> **Imagínalo así.** Al cerrar la caja, Amparo cuenta los billetes y anota en el cuaderno: «en la caja tiene que haber 55,15 USD». Si un día cuenta y no da, no sigue como si nada: se detiene y busca. Esa nota no cambia lo que hay en la caja; solo deja escrito lo que debería haber, para que la diferencia salte a la vista en el momento.

Una **aserción** (*assertion*) es una línea que afirma algo que debería ser cierto en ese punto del programa. En Python se escribe con la palabra `assert` («afirmar»), una condición y, si quieres, un mensaje:

```
total = 0
cantidad = 0
for venta in [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]:
    assert venta > 0, "una venta debe ser mayor que 0"
    cantidad = cantidad + 1
    total = total + venta
assert cantidad == 6, "deberían ser 6 ventas"
print(f"Total: {total:.2f} USD")
```

Si la condición es verdadera, la línea no hace nada y el programa sigue: este muestra `Total: 55.15 USD`. Si es falsa, el programa se detiene en esa línea con un `AssertionError` y el mensaje. Con una venta mal escrita, −2.00, en la tercera posición, la salida es:

```
Traceback (most recent call last):
  File "...\cap06_trazas\04_asercion_que_falla.py", line 5, in <module>
    assert venta > 0, "una venta debe ser mayor que 0"
           ^^^^^^^^^
AssertionError: una venta debe ser mayor que 0
```

El mensaje dice el archivo, la línea, la condición que falló y tu explicación. Sin la aserción, el programa habría seguido y mostrado un total equivocado, 22,45 USD, sin avisar. Una aserción convierte un error silencioso en uno que hace ruido, justo donde ocurre. Es mucho más fácil encontrar un error que detiene el programa en la línea 5 que uno que aparece, mal sumado, en el reporte del final.

*Diagrama: **Qué hace una aserción.** Arriba, la línea `assert venta > 0, "una venta debe ser mayor que 0"` con sus dos partes rotuladas: la condición y el mensaje. Debajo, el rombo de la condición: por el «sí» (con 12.50), la línea no hace nada y el programa sigue; por el «no» (con −2.00), el programa se detiene ahí con `AssertionError`. A la derecha, la salida real del error, con la línea 5 y el mensaje. Abajo, en naranja: con `python -O` las aserciones se apagan y el programa muestra `Total: 22.45 USD`, mal; por eso una aserción vigila errores de quien programa, no los datos que escribe el usuario.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-4))

Hay una regla importante. Python permite apagar todas las aserciones de un programa, ejecutándolo en modo optimizado con la opción `-O` (la letra O mayúscula). En ese modo, las líneas `assert` se saltan como si no existieran. Por eso una aserción sirve para vigilar **errores de quien programa**, cosas que nunca deberían pasar si el código está bien, y no para revisar los **datos que escribe el usuario**, que pueden venir mal en cualquier momento. Una venta de 0 escrita por Amparo en la caja se rechaza con un `if`, como en el capítulo 5; validar la entrada a fondo es tema del capítulo 12. La práctica muestra la diferencia.

### Práctica (en la terminal): Apaga las aserciones con la opción -O

Vas a correr el programa de la venta mal escrita dos veces: una normal y otra con las aserciones apagadas. Necesitas Python y la carpeta del proyecto: descarga [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip), descomprímelo y abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py cap06_trazas/04_asercion_que_falla.py
py -O cap06_trazas/04_asercion_que_falla.py

# macOS y Linux
python3 cap06_trazas/04_asercion_que_falla.py
python3 -O cap06_trazas/04_asercion_que_falla.py
```

1. Corre el primer comando y lee el mensaje completo, de abajo hacia arriba.
2. Corre el segundo, con `-O`, y compara.
3. Abre el archivo en un editor y suma a mano las cuatro ventas de la lista.

**Qué observar:** la primera vez, el programa se detiene con `AssertionError: una venta debe ser mayor que 0` y señala la línea 5, en la tercera vuelta, la de −2.0. Con `-O` no hay ningún error: el programa termina y muestra `Total: 22.45 USD`, que es 12,50 + 3,75 − 2,00 + 8,20, un total con una venta imposible adentro. La aserción no estaba ahí. Por eso las aserciones vigilan el código, y los datos del usuario se revisan con un `if` que nunca se apaga.

### En otros lenguajes

Casi todos los lenguajes tienen alguna forma de aserción, pero no se comportan igual. En JavaScript, `console.assert` escribe un aviso en la consola si la condición es falsa, pero **no detiene** el programa:

```
const venta = -2.00;
console.assert(venta > 0, "una venta debe ser mayor que 0");  // Assertion failed: una venta debe ser mayor que 0
console.log("El programa sigue");                              // El programa sigue
```

Go, a propósito, no tiene aserciones. Sus autores explican en las preguntas frecuentes del lenguaje que prefieren que los programadores manejen y reporten los errores de forma explícita. Lo que se hace es escribir la condición con un `if` y detener el programa con `panic` si no se cumple:

```
venta := -2.00
if !(venta > 0) {
	panic("una venta debe ser mayor que 0")
}
```

La idea es la misma en los tres: escribir en el código lo que debería ser cierto. Cambia qué pasa cuando no lo es. Por eso, al aprender un lenguaje nuevo, vale la pena preguntar qué hace su aserción.

## Lo que no cambia en cada vuelta de un bucle: la idea de invariante

Las aserciones más útiles de un bucle afirman algo que es cierto en *todas* las vueltas. Esa idea tiene nombre.

> **Imagínalo así.** Al final de cada renglón del cuaderno, Amparo tiene escrito el subtotal: lo vendido hasta ese renglón. No importa por qué renglón vaya, la frase «el subtotal es la suma de los renglones de arriba» siempre es cierta. Al principio, sin renglones, el subtotal es 0. Cada renglón nuevo suma su venta y la frase sigue valiendo. Y al llegar al último, el subtotal es el total del día, sin hacer nada más.

Un **invariante de bucle** (*loop invariant*) es una frase sobre las variables que es cierta antes de la primera vuelta y que sigue siendo cierta al terminar cada vuelta. En el bucle del total, el invariante es: «`total` es la suma de las ventas ya vistas». Para confiar en un invariante hay que revisar tres momentos:

1. **Al empezar**: antes del bucle no se vio ninguna venta y `total` vale 0. La suma de nada es 0: la frase es cierta.
2. **En cada vuelta**: una venta pasa de «falta» a «vista» y el cuerpo la suma a `total`. Si la frase era cierta al empezar la vuelta, sigue siéndolo al terminarla.
3. **Al salir**: ya no falta ninguna venta. La frase, que sigue siendo cierta, dice ahora que `total` es la suma de *todas*: el resultado que querías.

Vuelve a la tabla de traza de la segunda sección: en cada fila, `total` es exactamente la suma de las ventas de esa fila y las de arriba. El invariante es lo que la tabla muestra fila tras fila.

*Diagrama: **El invariante del total.** Siete filas, una por momento: antes del bucle y después de cada una de las seis vueltas. En cada fila, las seis ventas del día como cajas, coloreadas las ya vistas y grises las que faltan, y a la derecha el valor de `total`: 0, 12.5, 16.25, 24.45, 25.55, 50.55 y 55.15. La parte coloreada crece una caja por vuelta, y en cada fila `total` es la suma de las coloreadas. A la derecha, los tres momentos: al empezar es cierto, cada vuelta lo mantiene y al salir da el resultado.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-5))

El invariante del máximo es parecido: «`mayor` es la mayor de las ventas vistas hasta aquí». No es fácil comprobar eso con una aserción, porque haría falta guardar todas las ventas vistas, pero sí una parte: la venta de esta vuelta ya fue vista, así que `mayor` no puede ser menor que ella.

```
cantidad = 0
for venta in [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]:
    cantidad = cantidad + 1
    if cantidad == 1:
        mayor = venta
    if venta > mayor:
        mayor = venta
    # Invariante: mayor es la mayor de las ventas vistas hasta aquí
    assert mayor >= venta
print(f"Mayor: {mayor:.2f} USD en {cantidad} ventas")
```

Muestra `Mayor: 25.00 USD en 6 ventas`. Si alguien cambia `>` por `<` en la línea del `if`, el bucle empieza a guardar la venta menor y la aserción salta en la tercera vuelta, cuando llega 8,20 y `mayor` vale 3,75, en lugar de dejar pasar un «mayor» equivocado.

No hace falta escribir un invariante para cada bucle. Pero pensar en él al escribir un bucle, «¿qué es cierto al terminar cada vuelta?», ayuda a elegir bien el valor inicial y la actualización, que son las dos piezas que más fallan. Los invariantes son también la base de las demostraciones de que un algoritmo es correcto, un tema de [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/temario.html).

## Los errores de uno de más o uno de menos

De todos los errores en bucles, hay uno tan común que tiene nombre propio.

> **Imagínalo así.** Una cerca de 10 metros, con un poste cada metro. ¿Cuántos postes hacen falta? La respuesta rápida es 10, y es incorrecta: hacen falta 11, porque hay un poste en cada punta. Hay 10 tramos y 11 postes. Contar tramos cuando había que contar postes da uno de menos. Ese tropiezo, que le pasa a cualquiera, se repite en los bucles todo el tiempo.

Un **error de uno de más o de menos** (*off-by-one error*), también llamado **error del poste de la cerca** (*fencepost error*), es un bucle que da una vuelta de más o una de menos. No hace que el programa se detenga: da un resultado que se ve razonable y está mal. Por eso es peligroso.

Este programa debería pedir las seis ventas del día, contarlas y sumarlas:

```
total = 0
cantidad = 0
for numero in range(1, 6):
    venta = float(input("Venta " + str(numero) + ": "))
    total = total + venta
    cantidad = cantidad + 1
print("Ventas:", cantidad)
print(f"Total: {total:.2f} USD")
```

Con las seis ventas como entrada, muestra:

```
Venta 1: 12.50
Venta 2: 3.75
Venta 3: 8.20
Venta 4: 1.10
Venta 5: 25.00
Ventas: 5
Total: 50.55 USD
```

Contó cinco y dejó afuera la última, 4,60 USD. Una tabla de traza con la columna `numero` lo delata enseguida: vale 1, 2, 3, 4 y 5, y nunca 6. La causa es la regla de `range` del capítulo 5: el tope no se incluye, así que `range(1, 6)` da cinco números. La corrección es `range(1, 7)`, que da del 1 al 6, y el programa muestra `Ventas: 6` y `Total: 55.15 USD`. Mejor aún: con `assert cantidad == 6` al final, un error así se detiene solo en lugar de pasar inadvertido.

Este error sale casi siempre de tres lugares:

- **`<` donde iba `<=`**, o al revés. `while vuelta < 3` da dos vueltas si `vuelta` empieza en 1; `while vuelta <= 3`, tres.
- **Empezar a contar en 0 pensando en 1**, o al revés. `range(6)` da 0 a 5 y `range(1, 7)` da 1 a 6: los dos tienen seis números, pero no los mismos.
- **Olvidar que el tope de `range` no entra**, como en el ejemplo.

*Diagrama: **Los errores de uno de más o uno de menos.** Arriba, la cerca de 10 metros con 11 postes; el último, en naranja, es «el que se olvida». Abajo a la izquierda, `range(1, 6)` como cinco cajas del 1 al 5 y una sexta punteada en naranja, «la venta 6 no se lee», con su resultado (`Ventas: 5`, `Total: 50.55 USD`), y debajo, en verde, `range(1, 7)` con el resultado correcto. Abajo a la derecha, las tres fuentes más comunes (`<` frente a `<=`, empezar en 0 o en 1, el tope de `range`) y la defensa: probar los bordes.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-diagrama-6))

La defensa es probar los **casos borde** (*edge cases*): los que están en las orillas. El primer elemento y el último. Un día con cero ventas y un día con una sola. Un bucle que funciona con seis ventas casi siempre funciona con siete; donde se equivoca es en la primera, en la última y en el día vacío. Al hacer una traza, mira esas filas con más cuidado que las del medio. El capítulo 13 convierte esta costumbre en pruebas automáticas.

> **Laboratorio interactivo: Caza el error: un bucle que cuenta una venta de menos y la traza que lo delata**
>
> El programa de esta sección, con las seis ventas del día en «Entradas». Ejecútalo paso a paso: las fichas de abajo marcan los valores que toma `numero`, y la lectura muestra `numero`, `cantidad` y `total` en cada paso y cuántas entradas lleva leídas. Al final, la lectura dice cuántas ventas contó y cuál quedó sin leer. Pulsa «Editar el código», corrige la cabecera del bucle y vuelve a ejecutarlo hasta que cuente las seis.
>
> Las entradas son las seis ventas del día. Las fichas de abajo marcan los valores que va tomando `numero`.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/06-trazas.html#06-lab-2

> **En la práctica.** **La traza en el trabajo.** En muchas entrevistas para un primer empleo en programación, la prueba no es escribir un programa, sino leer uno corto y decir qué muestra: una prueba de escritorio con alguien mirando. En los equipos de desarrollo, la **revisión de código** (*code review*), en la que otra persona lee tus cambios antes de que entren al sistema, es en buena parte eso mismo: alguien que sigue tu código a mano y pregunta «¿qué pasa si la lista viene vacía?». Las aserciones también viven en los programas grandes, como vigilantes de lo que nunca debería pasar. Y cuando un reporte de ventas de fin de mes sale con un día de menos, lo primero que se revisa, muchas veces, es un bucle con un `<` donde iba un `<=`. Si tu trabajo es pedir o revisar reportes, esa pregunta, «¿incluye el primer día y el último?», ya es una prueba de bordes.

## Lo que te llevas

**Antes de culpar a la computadora, ejecutar el programa a mano.** La computadora no ve la intención de quien programa: solo la línea que sigue y el estado, y los sigue al pie de la letra. Una traza, o prueba de escritorio, ejecuta el programa así, con lápiz y papel, en una tabla con una columna por variable y una fila por vuelta o por línea, empezando por el estado inicial. Rinde más cuando se predice antes de ejecutar: si el resultado real no coincide, la primera fila en la que las dos tablas se separan dice en qué vuelta mirar, y la traza fina de esa vuelta, en qué línea. Una aserción, `assert condición, "mensaje"`, escribe en el código lo que debería ser cierto y detiene el programa con un `AssertionError` justo donde deja de serlo; como `python -O` las apaga, vigilan errores de quien programa, no los datos del usuario. Un invariante de bucle es una frase cierta al empezar y al terminar cada vuelta, como «`total` es la suma de las ventas ya vistas», que al salir del bucle se convierte en el resultado. Y el error más común en bucles es el de uno de más o uno de menos, el de la cerca, que sale de `<` frente a `<=`, de empezar en 0 o en 1 y del tope de `range`; la defensa es mirar los bordes. En el capítulo siguiente, los pasos de la caja empiezan a tener nombre propio: las funciones.

## Pruébate

### Pruébate

- **¿Qué dos cosas necesita la computadora para ejecutar la siguiente línea de un programa?**
  Respuesta: La línea misma y el estado, es decir, el valor de todas las variables en ese instante. No conoce la intención de quien lo escribió.
- **¿Por qué la tabla de traza empieza con una fila «antes»?**
  Respuesta: Porque la primera vuelta parte del estado inicial: sin el valor que tienen las variables antes del bucle, no se puede calcular el estado después de la vuelta 1.
- **Tu tabla esperada y la real coinciden en las vueltas 1 y 2, y difieren desde la 3. ¿Dónde buscas el error?**
  Respuesta: En lo que pasa durante la vuelta 3: haces la traza fina de esa vuelta, línea por línea, porque es la primera en la que el estado se aparta de lo esperado.
- **¿Por qué no se debe usar `assert` para rechazar una venta de 0 que escribe el usuario?**
  Respuesta: Porque las aserciones se pueden apagar con `python -O`, y entonces la venta pasaría sin control. Los datos del usuario se revisan con un `if`.
- **¿Cuál es el invariante del bucle que suma las ventas, y qué dice al salir?**
  Respuesta: «`total` es la suma de las ventas ya vistas». Al salir ya se vieron todas, así que dice que `total` es la suma de todas: el resultado.
- **Un `for numero in range(1, 6)` debía dar seis vueltas. ¿Cuántas da y cómo se corrige?**
  Respuesta: Da cinco, del 1 al 5, porque el tope no se incluye. Se corrige con `range(1, 7)` o con `range(6)` si se cuenta desde 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las ternas de Hoare y qué relación tienen con los invariantes de bucle?
   Pista: busca Tony Hoare, 1969, «An Axiomatic Basis for Computer Programming».
2. ¿Qué es el «diseño por contrato» (*design by contract*) y qué lenguaje lo hizo conocido?
   Pista: busca Bertrand Meyer y Eiffel.
3. ¿Por qué tantos lenguajes cuentan las posiciones desde 0?
   Pista: busca el texto de Edsger Dijkstra «Why numbering should start at zero».
4. ¿Qué es un «punto de parada condicional» (*conditional breakpoint*) en un depurador?
   Pista: búscalo en la documentación de VS Code.
5. ¿Qué hace la variable de entorno `PYTHONOPTIMIZE`?
   Pista: busca en la documentación de la línea de comandos de Python.

## Para saber más

### Para saber más

- [La instrucción assert](https://docs.python.org/es/3/reference/simple_stmts.html) · la referencia oficial de Python: qué hace assert y por qué se apaga con -O, en español
- [La opción -O de Python](https://docs.python.org/3/using/cmdline.html) · la documentación de la línea de comandos de Python, con las opciones de optimización, en inglés
- [console.assert()](https://developer.mozilla.org/es/docs/Web/API/console/assert_static) · la aserción de JavaScript, que avisa sin detener el programa, en MDN, en español
- [Go FAQ: Why does Go not have assertions?](https://go.dev/doc/faq) · la explicación de los autores de Go, en sus preguntas frecuentes, en inglés
- [Python Tutor](https://pythontutor.com/) · un visualizador paso a paso público, gratuito y sin registro, para comprobar tus tablas de traza
