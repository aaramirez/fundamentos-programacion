---
titulo: "Colecciones: arreglos, tablas y registros"
curso: "Fundamentos de programación"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Colecciones: arreglos, tablas y registros

*Hasta aquí, cada dato de la caja de Tienda Amparo vivía en su propia variable. Eso alcanza para tres ventas, pero no para un día entero, y menos para un inventario de ocho productos con cuatro datos cada uno. En este capítulo guardas muchos valores bajo un solo nombre: las ventas del día en una secuencia, donde cada una tiene su posición; las unidades vendidas por día y por producto en una tabla de filas y columnas, y cada producto en un registro con campos que tienen nombre. Y aprendes el gesto que se repite en todo programa que maneja datos: recorrer la colección y aplicar la misma operación a cada elemento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html.

## Por qué una colección: cien ventas no caben en cien variables

En el capítulo 5, la caja de Amparo sumó las ventas del día con un bucle `for`, y para eso usó unos corchetes que el capítulo prometió explicar más adelante. Este es ese momento. Hasta ahora, cada dato tenía su propia variable: `venta1`, `venta2`, `total`. Con tres ventas funciona. Pero un sábado Tienda Amparo hace ochenta, y nadie quiere escribir ochenta nombres.

> **Imagínalo así.** Amparo no anota cada venta en un papelito suelto. Las anota en una página del cuaderno, una debajo de otra, y cuando quiere el total pasa el dedo por la columna. La página es una sola cosa con muchos renglones: si mañana vende más, usa más renglones, pero sigue siendo una página. Una colección es esa página.

Una **colección** (*collection*) es un valor que contiene otros valores, llamados sus **elementos** (*elements*), y que se maneja con un solo nombre. Mira la diferencia con las seis ventas del día de ejemplo:

```
venta1 = 12.50
venta2 = 3.75
venta3 = 8.20
venta4 = 1.10
venta5 = 25.00
venta6 = 4.60
total = venta1 + venta2 + venta3 + venta4 + venta5 + venta6
```

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
total = sum(ventas)
```

Las dos formas dan el mismo total, 55,15 USD. La primera tiene tres problemas. Ocupa una línea por venta. La suma hay que escribirla a mano, nombre por nombre, y es fácil olvidar uno. Y lo peor: el programa sabe exactamente cuántas ventas hay. Si mañana son siete, hay que cambiar el código. La segunda forma no tiene ninguno de esos problemas: la lista crece y la línea del total sigue igual.

*Diagrama: **Seis variables frente a una lista.** A la izquierda, seis cajas sueltas, de `venta1` a `venta6`, y la suma escrita término por término: con cien ventas harían falta cien nombres. A la derecha, una sola caja llamada `ventas`, dividida en seis compartimentos con los mismos montos, y la suma en una línea, `sum(ventas)`, que no cambia aunque la lista crezca.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-1))

Este capítulo presenta las tres formas de colección que aparecen en cualquier lenguaje, con nombres distintos según cuál uses. La **secuencia** guarda valores en orden, uno detrás de otro, como las ventas del día. La **tabla** los guarda en filas y columnas, como las unidades vendidas cada día de cada producto. El **registro** junta varios datos de una misma cosa, cada uno con su nombre, como el código, el nombre, el precio y las existencias de un producto. Con esas tres piezas se arma casi cualquier dato de un programa real.

## Secuencias: cada elemento en una posición, contando desde cero

La forma más común de colección es la que pone los elementos en fila.

> **Imagínalo así.** En muchos edificios de habla hispana, la planta baja es el piso 0. El «primer piso» queda un piso arriba, y en el ascensor el botón de la calle dice 0 o PB. Quien vive en el tercero sube tres pisos desde la calle. Las secuencias de casi todos los lenguajes cuentan igual: el primer elemento está en la posición 0, porque está a cero pasos del comienzo.

Una **secuencia** (*sequence*) es una colección donde cada elemento ocupa una **posición** o **índice** (*index*), un número entero que dice dónde está. En muchos lenguajes la secuencia básica se llama **arreglo** (*array*); en Python se llama **lista** (*list*) y se escribe entre corchetes, con los elementos separados por comas. Para leer un elemento se escribe el nombre de la lista y, entre corchetes, su posición. La cantidad de elementos es el **largo** (*length*), y la da la función `len`:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
print(len(ventas))
print(ventas[0])
print(ventas[5])
ventas[3] = 1.60
print(ventas)
```

```
6
12.5
4.6
[12.5, 3.75, 8.2, 1.6, 25.0, 4.6]
```

Lee la salida con calma. Hay seis ventas, y están en las posiciones 0 a 5: la primera es `ventas[0]` y la última es `ventas[5]`. La regla vale para cualquier secuencia: **la última posición es el largo menos uno**. La cuarta línea cambia un elemento: Amparo anotó mal la cuarta venta, que era 1,60 y no 1,10, y `ventas[3] = 1.60` la corrige. Es una asignación como las del capítulo 3, solo que la caja que cambia es un compartimento de la lista. Las demás ventas no se mueven.

Un detalle de presentación: Python muestra `12.5` y no `12.50`. Para la computadora son el mismo número, y Python lo escribe con los decimales justos. Cuando importa cómo se ve, como en un recibo, se le da formato con `f"{monto:.2f}"`, como en el capítulo 3.

Para agregar una venta al final se usa `ventas.append(6.30)`. El punto quiere decir «a esta lista, haz esto»: `append` es una función que pertenece a la lista. Después de esa línea, `len(ventas)` da 7 y la nueva venta queda en la posición 6.

¿Qué pasa si pides una posición que no existe? Con seis ventas, la posición 6 está fuera de la lista:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
print(ventas[6])
```

```
IndexError: list index out of range
```

Python se detiene con un **error de índice** (*IndexError*). La última línea del mensaje, la que dice qué pasó, es la de arriba: «índice de la lista fuera de rango». Es uno de los errores más frecuentes de quien empieza, y casi siempre tiene la misma causa: olvidar que se cuenta desde cero y pedir la posición `len(ventas)`, que es justo la primera que no existe. Asignar fuera de rango también falla: `ventas[6] = 6.30` da `IndexError` con el mensaje «list assignment index out of range». Asignar solo cambia compartimentos que ya existen; para crecer está `append`.

*Diagrama: **La secuencia con sus posiciones.** La lista `ventas` como una fila de seis cajas, con su posición encima de cada una: de 0 a 5. Abajo, tres flechas: `ventas[0]` da 12.50, el primero; `ventas[5]` da 4.60, el último, y `ventas[6]` apunta a una caja punteada, fuera de la fila, que da `IndexError`. Al pie, `len(ventas)` da 6: seis elementos, posiciones de 0 a 5.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-2))

Los lenguajes difieren en un punto importante: si la secuencia puede crecer. En C, en Java y en Go, un **arreglo** tiene un tamaño fijo, que se decide al crearlo. Para tener una secuencia que crece, Java ofrece `ArrayList` y Go ofrece el *slice*. La lista de Python y el arreglo de JavaScript crecen solos. La idea de la posición, en cambio, es la misma en todos.

> **Laboratorio interactivo: Una secuencia como fila de cajas: lee, cambia y recorre posiciones y mira qué pasa al salirte del rango**
>
> Arriba, la lista `ventas` como una fila de cajas numeradas desde 0, con dos lugares de más a la derecha, vacíos. Mueve la posición y pulsa «Leer», «Cambiar» (con el valor de la casilla) o «Agregar al final». Lleva la posición a 6 o 7 para salirte de la lista. «Recorrer con for» visita las cajas una por una y suma el total. Debajo de los botones ves la línea de Python equivalente y lo que respondería Python. Más abajo, un editor con el mismo programa del texto, que termina con un error a propósito en la línea 7.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-lab-1

### En otros lenguajes

La misma lista en JavaScript y en Go:

```
const ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60];
console.log(ventas.length);   // 6
console.log(ventas[0]);       // 12.5
console.log(ventas[6]);       // undefined
```

```
ventas := []float64{12.50, 3.75, 8.20, 1.10, 25.00, 4.60}
fmt.Println(len(ventas)) // 6
fmt.Println(ventas[0])   // 12.5
fmt.Println(ventas[6])   // panic: runtime error: index out of range [6] with length 6
```

Las tres cuentan desde cero y las tres tienen una forma de pedir el largo (`len`, `.length`). Lo que cambia es la reacción al salirse del rango: Python y Go se detienen con un error que lo dice, y JavaScript devuelve `undefined`, un valor que significa «no hay nada», y sigue adelante. Eso parece más amable, pero el problema aparece después, lejos de su causa, cuando alguien intenta sumar ese `undefined`.

## Recorrer una secuencia con un bucle

Tener los datos juntos sirve de poco si para usarlos hay que escribir `ventas[0]`, `ventas[1]`, `ventas[2]`… uno por uno. Lo que hace poderosa a una colección es que se puede **recorrer** (*traverse*, o *iterate*): visitar cada elemento, en orden, con un bucle, y hacer con cada uno lo mismo.

> **Imagínalo así.** Una cajera que cuenta los billetes del día no inventa un método para cada billete. Toma el primero, lo suma, lo deja a un lado, toma el siguiente y repite, hasta que la pila se acaba. El método es uno solo y no depende de cuántos billetes haya.

Python tiene dos formas de recorrer una lista. La primera entrega directamente cada elemento:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
for venta in ventas:
    print("Venta de", venta, "USD")
```

En cada vuelta, la variable `venta` toma el siguiente elemento de la lista: primero 12.5, después 3.75, y así hasta 4.6. Cuando la lista se acaba, el bucle termina solo. No hay posiciones a la vista, y por eso no hay manera de salirse del rango.

La segunda forma recorre las posiciones. La función `range(len(ventas))`, que viste en el capítulo 5, produce los números 0, 1, 2, 3, 4 y 5, justo las posiciones válidas:

```
for i in range(len(ventas)):
    print("Posición", i, "->", ventas[i])
```

```
Posición 0 -> 12.5
Posición 1 -> 3.75
Posición 2 -> 8.2
Posición 3 -> 1.1
Posición 4 -> 25.0
Posición 5 -> 4.6
```

¿Cuál usar? La primera cuando solo importa el elemento, que es lo más común: sumar, contar, mostrar. La segunda cuando importa dónde está cada uno: para decir «la venta mayor está en la posición 4», para comparar un elemento con el siguiente o para cambiar elementos dentro de la lista. El capítulo 10 usa las dos.

El patrón que más se repite al recorrer es el **acumulador** del capítulo 5: una variable que empieza en un valor neutro, antes del bucle, y que cada vuelta actualiza. La figura muestra el total de la caja vuelta por vuelta, como una tabla de traza del capítulo 6.

*Diagrama: **Recorrer una lista con un bucle.** A la izquierda, el diagrama de flujo de `for venta in ventas`: `total` empieza en 0; mientras quede otra venta en la lista, `venta` toma la siguiente y `total` la suma; cuando no quedan, se muestra el total. A la derecha, la tabla de las vueltas: 12.50, 16.25, 24.45, 25.55, 50.55 y 55.15. En la sexta vuelta se acaban las ventas y el programa muestra 55.15.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-3))

### Práctica (en el navegador): Recorre las ventas con sus posiciones y sal del rango a propósito

Vas a escribir un recorrido por posiciones en el editor del laboratorio «Una secuencia como fila de cajas», en esta misma página, y a romperlo con un solo número.

1. En el editor del laboratorio, borra todas las líneas menos la primera, la que crea la lista `ventas`.
2. Debajo, escribe estas dos líneas (la segunda empieza con cuatro espacios): `for i in range(len(ventas)):` y ` print("Venta", i + 1, "de", len(ventas), ":", ventas[i])`. Pulsa «Ejecutar».
3. Cambia `range(len(ventas))` por `range(len(ventas) + 1)` y ejecuta otra vez.
4. Vuelve a dejarlo como estaba y agrega, antes del `for`, la línea `ventas.append(6.30)`. Ejecuta.

**Qué observar:** en el paso 2 aparecen seis líneas, de «Venta 1 de 6» a «Venta 6 de 6»: la posición `i` va de 0 a 5, y por eso se muestra `i + 1` para hablar como las personas. En el paso 3 aparecen las mismas seis líneas y después un `IndexError` en la línea del `print`: el bucle llegó a `i = 6`, que no existe. En el paso 4 aparecen siete líneas sin cambiar el bucle: `len(ventas)` ya vale 7. Un recorrido escrito con `len` se adapta solo al tamaño de la lista.

## Funciones de agregación sobre colecciones: suma, conteo, máximo y mínimo

Muchas preguntas sobre una colección se responden con un solo número. ¿Cuánto vendí hoy? ¿Cuántas ventas hice? ¿Cuál fue la mayor? ¿Y la menor?

> **Imagínalo así.** El cierre de caja convierte un día entero en unos pocos números que caben en un renglón: el total, cuántas ventas hubo, la mayor del día. Nadie lee las ochenta ventas al final de la jornada; se lee el resumen.

Una **función de agregación** (*aggregate function*) recibe muchos valores y devuelve uno solo que los resume. Las cuatro básicas son la **suma**, el **conteo**, el **máximo** y el **mínimo**. Cada una se puede escribir con un recorrido y un acumulador:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
total = 0
cuantas = 0
mayor = ventas[0]
menor = ventas[0]
for venta in ventas:
    total = total + venta
    cuantas = cuantas + 1
    if venta > mayor:
        mayor = venta
    if venta < menor:
        menor = venta
print(round(total, 2), cuantas, mayor, menor)
```

```
55.15 6 25.0 1.1
```

Fíjate en cómo empieza cada acumulador. La suma y el conteo empiezan en 0, el valor que no cambia nada al sumarlo. El mayor y el menor, en cambio, empiezan en el primer elemento de la lista, no en 0. Si `menor` empezara en 0, ninguna venta sería menor que 0 y el programa diría que la venta más chica del día fue de 0 USD, una venta que nunca existió. El valor inicial de un acumulador es parte del algoritmo, y equivocarlo da resultados que parecen razonables pero están mal.

Como son tan comunes, casi todos los lenguajes las traen hechas. En Python son funciones que ya viste con valores sueltos en el capítulo 7, y que también aceptan una lista:

```
print(sum(ventas), len(ventas), max(ventas), min(ventas))
promedio = sum(ventas) / len(ventas)
print(round(promedio, 2))
```

```
55.15 6 25.0 1.1
9.19
```

El **promedio** (*average*) no es una función aparte: es la suma dividida por el conteo. El valor exacto es 9,191666…, y redondeado a dos decimales, 9,19 USD por venta.

*Diagrama: **Funciones de agregación: muchos valores entran, uno sale.** Arriba, la lista `ventas`. De ella bajan cuatro flechas: `sum(ventas)` da 55.15, `len(ventas)` da 6, `max(ventas)` da 25.00 y `min(ventas)` da 1.10. Abajo, el promedio se arma con dos de ellas: la suma entre el conteo da 9.191666…, que redondeado es 9.19.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-4))

Las mismas cuatro operaciones aparecen en todas partes con otros nombres. En una hoja de cálculo son `SUMA`, `CONTAR`, `MAX` y `MIN`. En las bases de datos, el lenguaje SQL las llama `SUM`, `COUNT`, `MAX` y `MIN`, y las usa para que un sistema de facturación diga cuánto se vendió en el mes sin traer cada factura a la pantalla. El tablero de ventas de un comercio, el resumen de una cuenta bancaria y el reporte de fin de día de Amparo son agregaciones.

Hay un caso que conviene pensar desde ya: la lista vacía. Un día sin ventas, `ventas = []`, `sum(ventas)` da 0 y `len(ventas)` da 0, lo cual tiene sentido. Pero `max(ventas)` se detiene con `ValueError: max() iterable argument is empty`, porque no hay un mayor entre nada. Y el promedio intenta dividir 0 entre 0, que da `ZeroDivisionError: division by zero`. Un programa de verdad tiene que decidir qué hacer ese día. El capítulo 12 trata esos errores y el capítulo 13 escribe la prueba que lo vigila.

## Tablas: arreglos de dos dimensiones

La lista de ventas tiene una sola dirección: una venta detrás de otra. Pero muchos datos tienen dos. Amparo quiere saber cuántas unidades vendió de cada producto cada día, y eso es una cuadrícula.

> **Imagínalo así.** Las hojas de cuadros del cuaderno, o una hoja de cálculo: cada dato está en el cruce de una fila y una columna. En el juego de la batalla naval, «B4» dice la fila y la columna de una casilla. Para encontrar un dato en una tabla hacen falta dos coordenadas, y el orden en que se dicen importa.

Una **tabla**, **arreglo de dos dimensiones** (*two-dimensional array*) o **matriz** (*matrix*), organiza los datos en **filas** (*rows*) y **columnas** (*columns*). En Python se arma con una lista de listas: una lista grande cuyos elementos son, cada uno, una fila. Estas son las unidades vendidas de cuatro productos en tres días:

```
productos = ["Pan", "Leche", "Huevos", "Café"]
dias = ["lunes", "martes", "miércoles"]
tabla = [
    [38, 8, 3, 2],   # lunes
    [35, 10, 4, 1],  # martes
    [42, 6, 5, 3],   # miércoles
]
print(tabla[1][2])
```

```
4
```

`tabla[1]` es la fila 1, la del martes: `[35, 10, 4, 1]`, una lista común. Y `tabla[1][2]` es la posición 2 de esa fila: los huevos del martes, 4 unidades. Se dice siempre **primero la fila, después la columna**. El texto después de `#` es un **comentario** (*comment*): Python lo ignora, y aquí sirve para que la persona sepa qué día es cada fila.

Con la tabla se responden tres preguntas distintas, cada una con su recorrido:

```
print("Martes:", sum(tabla[1]))
suma = 0
for f in range(len(tabla)):
    suma = suma + tabla[f][2]
print("Huevos:", suma)
total = 0
for fila in tabla:
    for unidades in fila:
        total = total + unidades
print("Total:", total)
```

```
Martes: 50
Huevos: 12
Total: 157
```

Sumar una fila es fácil, porque una fila es una lista: `sum(tabla[1])`. Sumar una columna cuesta un poco más: la columna no está guardada como lista, así que hay que recorrer las filas y tomar de cada una la misma posición, la 2. Y el total pide dos bucles, uno dentro del otro, como los bucles anidados del capítulo 5: el de afuera recorre las tres filas y el de adentro, los cuatro valores de cada fila. Son doce sumas.

*Diagrama: **Una tabla de dos dimensiones.** Tres filas (lunes, martes y miércoles, en las posiciones 0 a 2) y cuatro columnas (Pan, Leche, Huevos y Café, en las posiciones 0 a 3). La celda de martes y Huevos está resaltada: `tabla[1][2]` vale 4. A la derecha, la suma de cada fila: 51, 50 y 56. Abajo, la suma de cada columna: 115, 24, 12 y 6. En la esquina, el total: 157 unidades, que da lo mismo por filas que por columnas.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-5))

Las tablas están en todas partes. Una hoja de cálculo es una tabla. Una foto digital también: una cuadrícula de puntos de color, los **píxeles** (*pixels*), y cada programa de edición la recorre con dos bucles, como el del total. Y las tablas de una base de datos tienen filas y columnas, aunque, como verás en la sección siguiente, sus columnas tienen nombre.

> **Laboratorio interactivo: La tabla de ventas por día y por producto: suma una fila, una columna y el total**
>
> La tabla del texto, con cada celda editable. Toca el nombre de un día para sumar su fila, el de un producto para sumar su columna, o «Sumar toda la tabla». Cambia cualquier número y mira cómo se recalculan la suma de su fila, la de su columna y el total. Debajo aparece el código de Python que hace cada suma. «Copiar la tabla al editor» escribe la tabla tal como la dejaste en el editor de abajo, para que la corras en Python y compares las cifras.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-lab-2

### Práctica (en el navegador): De unidades a dinero: cuánto dejó cada producto

Vas a agregar al programa de la tabla una cuenta nueva, en el editor del laboratorio anterior: cuánto dinero dejó cada producto en los tres días.

1. Pulsa «Restaurar» en el editor del laboratorio para partir del programa original.
2. Debajo de la tabla, agrega la línea `precios = [0.25, 1.10, 2.40, 3.80]`, los precios de Pan, Leche, Huevos y Café.
3. Al final del programa, escribe este bucle, que recorre las cuatro columnas y, para cada una, suma la columna como en el texto y la multiplica por su precio. Respeta los espacios del principio de cada línea: cuatro y ocho.

```
for c in range(4):
    suma = 0
    for f in range(len(tabla)):
        suma = suma + tabla[f][c]
    print(productos[c], round(suma * precios[c], 2))
```

4. Ejecuta. Si sale un `IndexError`, revisa que el bucle de las filas use `range(len(tabla))` y que la lista de precios tenga cuatro números.

**Qué observar:** cuatro líneas, una por producto: `Pan 28.75`, `Leche 26.4`, `Huevos 28.8` y `Café 22.8`, que suman 106,75 USD. El pan es el que más unidades vende, 115, pero el que más dinero deja es el huevo, por poco. La tabla de unidades y la lista de precios se combinan porque comparten las posiciones: la columna 2 de la tabla y la posición 2 de los precios hablan del mismo producto. Si alguien cambia el orden de una sin cambiar el de la otra, las cuentas salen mal sin ningún error. La sección siguiente resuelve ese riesgo.

## Registros: varios datos de una misma cosa, cada uno con su nombre

Un producto de la tienda no es un número: es un código, un nombre, un precio y unas existencias. Esos cuatro datos van juntos y describen una sola cosa.

> **Imagínalo así.** En la última página del cuaderno, Amparo tiene una ficha por producto: «Café (250 g). Código P05. Precio 3,80. Quedan 12». Nadie lee esa ficha por posición, como «el tercer dato»: se busca el renglón que dice «Precio». Cada dato tiene su etiqueta.

Un **registro** (*record*) junta varios datos de una misma cosa, y cada dato, llamado **campo** (*field*), tiene su nombre. Cada lenguaje los escribe a su manera: en C y en Go se llaman estructuras (`struct`), en JavaScript, objetos, y en una base de datos, cada fila de una tabla es un registro. En Python, la forma más simple de escribir un registro es un **diccionario** (*dictionary*): entre llaves, cada campo con su nombre entre comillas, dos puntos y su valor. Así es el inventario de la tienda, como una lista de registros:

```
inventario = [
    {"codigo": "P01", "nombre": "Pan", "precio": 0.25, "existencias": 120},
    {"codigo": "P02", "nombre": "Leche", "precio": 1.10, "existencias": 30},
    # … P03 a P08, igual …
]
```

El archivo `06_registros_productos.py` del proyecto tiene los ocho productos completos. Para leer un campo se escribe su nombre entre corchetes, en lugar de una posición:

```
cafe = inventario[4]
print(cafe["nombre"], "cuesta", cafe["precio"], "USD y quedan", cafe["existencias"])
vendidos = 9
cafe["existencias"] = cafe["existencias"] - vendidos
print("Vendidos:", vendidos, "| quedan:", cafe["existencias"])
```

```
Café (250 g) cuesta 3.8 USD y quedan 12
Vendidos: 9 | quedan: 3
```

`inventario[4]` es una posición de la lista: el quinto producto, el café. `cafe["precio"]` es un campo del registro, que se lee por su nombre. Las dos cosas se combinan: la lista ordena los productos y cada registro dice qué es cada dato. El programa del proyecto sigue con un recorrido que suma el valor del inventario y avisa cuando un producto baja de las existencias mínimas, 5 unidades:

```
valor = 0
for producto in inventario:
    valor = valor + producto["precio"] * producto["existencias"]
    if producto["existencias"] < 5:
        print("Reponer:", producto["codigo"], producto["nombre"], "- quedan", producto["existencias"])
print("Valor del inventario:", round(valor, 2), "USD")
```

```
Reponer: P05 Café (250 g) - quedan 3
Valor del inventario: 243.9 USD
```

Con 3 paquetes, el café cayó por debajo del mínimo y aparece el aviso. El valor del inventario, 243,90 USD, es la suma de precio por existencias de los ocho productos, con el café ya descontado.

*Diagrama: **Un registro y una lista de registros.** A la izquierda, la ficha del café con sus cuatro campos: `codigo` P05, `nombre` Café (250 g), `precio` 3.80 y `existencias` 12; `cafe["precio"]` da 3.80. A la derecha, el inventario completo como una tabla de ocho filas, con las posiciones 0 a 7. La fila 4, la del café, está resaltada y unida a la ficha. Cada fila es un registro; cada columna, un campo con nombre.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html#09-diagrama-6))

¿Por qué no usar cuatro listas, una de códigos, otra de nombres, otra de precios y otra de existencias? Se puede, y se llaman **listas paralelas** (*parallel arrays*). Funcionan mientras las cuatro estén alineadas, pero si alguien ordena la de precios sin ordenar las otras, el café queda con el precio del pan, y nada avisa. Es el mismo riesgo de la práctica anterior. Un registro mantiene juntos los datos de cada producto: se mueven juntos y no se pueden desalinear.

### En otros lenguajes

El registro del café en JavaScript, como objeto, y en Go, como estructura:

```
const cafe = { codigo: "P05", nombre: "Café (250 g)", precio: 3.80, existencias: 12 };
console.log(cafe.precio);  // 3.8
```

```
type Producto struct {
	Codigo      string
	Nombre      string
	Precio      float64
	Existencias int
}

cafe := Producto{"P05", "Café (250 g)", 3.80, 12}
fmt.Println(cafe.Precio) // 3.8
```

En JavaScript y en Go el campo se lee con un punto, `cafe.precio`, en lugar de corchetes. Go además pide declarar antes qué campos tiene un producto y de qué tipo es cada uno; si escribes un campo que no existe, el programa ni siquiera arranca. La idea es la misma en los tres: datos con nombre que viajan juntos.

Los registros también son la forma en que los sistemas se pasan datos entre sí. Cuando una aplicación del teléfono le pide a un servidor la lista de productos de una tienda en línea, la respuesta casi siempre llega en **JSON** (*JavaScript Object Notation*), un formato de texto que se escribe casi igual que la lista de diccionarios de arriba: corchetes para las listas, llaves para los registros y cada campo con su nombre.

### Práctica (en la terminal): La tabla y el inventario en tu computadora

Vas a correr los dos programas de este capítulo que más datos manejan. Necesitas Python 3.11 o más nuevo y la carpeta `caja-tienda` del proyecto ([caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)), abierta en una terminal como en el capítulo 3.

```
# Windows
py cap09_colecciones/05_tabla_por_dia.py
py cap09_colecciones/06_registros_productos.py

# macOS y Linux
python3 cap09_colecciones/05_tabla_por_dia.py
python3 cap09_colecciones/06_registros_productos.py
```

1. Corre el primer programa y busca las tres líneas de los días y las cuatro de los productos.
2. Corre el segundo y busca el aviso de reponer.
3. Abre `06_registros_productos.py` en un editor de texto, cambia la línea `vendidos = 9` por `vendidos = 5`, guarda y vuelve a correrlo.

**Qué observar:** el primer programa muestra los totales por día (51, 50 y 56), por producto (115, 24, 12 y 6) y el total, 157, las cifras del laboratorio. El segundo muestra `Reponer: P05 Café (250 g) - quedan 3` y `Valor del inventario: 243.9 USD`. Al vender 5 en lugar de 9 quedan 7 paquetes, más que el mínimo de 5: el aviso desaparece y el valor sube a 259.1. El programa no tiene una línea que diga «avisa del café»: el aviso sale del recorrido, que pregunta lo mismo a cada registro.

## Las listas, tuplas y diccionarios de Python a fondo están en Programación en Python

Este capítulo usó lo mínimo de cada colección: crear, leer por posición o por nombre, cambiar, agregar al final y recorrer. Python tiene mucho más, y es propio de Python: tomar un tramo de una lista con `ventas[1:4]`, insertar y quitar elementos en el medio, las **tuplas** (*tuples*), que son listas que no se pueden cambiar, los diccionarios usados como tablas de búsqueda rápida, los conjuntos y las formas cortas de armar una lista a partir de otra. Todo eso está en [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html). Las colecciones más elaboradas, como las pilas, las colas, los árboles y los grafos, y cómo se guardan en la memoria, están en [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/temario.html).

Lo que importa llevarse de aquí no depende del lenguaje: una secuencia tiene posiciones que empiezan en cero, una tabla se lee con fila y columna, un registro se lee por el nombre de sus campos, y las tres se recorren con un bucle. El capítulo siguiente usa esas piezas para los primeros algoritmos clásicos: buscar, contar y ordenar.

> **En la práctica.** **La hoja de cálculo que se vuelve programa.** Casi todo negocio empieza con sus datos en una hoja de cálculo: una fila por venta, por cliente o por producto, y una columna por dato. Cuando alguien escribe un programa para procesarla, lo primero que hace es exportarla como **CSV** (*comma-separated values*, valores separados por comas), un archivo de texto con una línea por fila. El programa la lee como una lista de registros, con un campo por columna, y la recorre: suma una columna, filtra las filas que cumplen algo, avisa de lo que falta. Por eso conviene que la hoja tenga una sola fila de encabezados, un dato por celda y nada de celdas combinadas: así se traduce directo a la lista de registros de este capítulo.

## Lo que te llevas

**Una colección y una operación que se aplica a cada elemento.** Cuando los datos son muchos, no se guardan en muchas variables: se guardan en una colección con un solo nombre. Una secuencia, que Python llama lista, pone los elementos en posiciones que empiezan en 0, así que la última es el largo menos uno, y pedir una más da `IndexError`. Una tabla es una lista de listas: se lee con `tabla[fila][columna]`, una fila se suma de una vez y una columna pide recorrer las filas. Un registro junta los datos de una misma cosa con un nombre para cada campo, y una lista de registros es una tabla cuyas columnas tienen nombre. Las cuatro agregaciones básicas, suma, conteo, máximo y mínimo, convierten una colección en un número, y cada una es un recorrido con un acumulador que empieza en el valor correcto. Cualquiera que sea el tamaño de la colección, el código es el mismo: un bucle que visita cada elemento y le aplica la misma operación.

## Pruébate

### Pruébate

- **Una lista tiene 8 elementos. ¿Cuál es su primera posición y cuál la última?**
  Respuesta: La primera es 0 y la última es 7: el largo menos uno. Pedir la posición 8 da `IndexError`.
- **¿Qué diferencia hay entre `ventas[3] = 1.60` y `ventas.append(1.60)`?**
  Respuesta: La primera cambia el elemento que ya está en la posición 3, y el largo no cambia. La segunda agrega un elemento nuevo al final, y el largo aumenta en uno.
- **¿Por qué el acumulador del menor empieza en `ventas[0]` y no en 0?**
  Respuesta: Porque si empieza en 0 y todas las ventas son positivas, ninguna es menor que 0 y el resultado sería 0, una venta que no existe. Empezar en el primer elemento garantiza que el resultado sea uno de la lista.
- **En la tabla de unidades, ¿qué es `tabla[2][0]` y cuánto vale?**
  Respuesta: La fila 2 es el miércoles y la columna 0 es el pan: 42 unidades.
- **¿Por qué sumar una fila es más fácil que sumar una columna?**
  Respuesta: Porque cada fila es una lista guardada como tal y `sum` la suma de una vez. Una columna no existe como lista: hay que recorrer las filas y tomar de cada una la misma posición.
- **¿Qué ventaja tiene una lista de registros sobre cuatro listas paralelas?**
  Respuesta: Los datos de cada producto viajan juntos. Con listas paralelas, si se ordena o se borra en una y no en las otras, los datos se desalinean sin que nada avise.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué argumentos dio Edsger Dijkstra para numerar desde 0, y qué lenguajes cuentan las posiciones desde 1?
   Pista: busca su nota «EWD831» y los arreglos de Fortran, Lua y R.
2. ¿Cómo hace una lista de Python para crecer si la memoria de la computadora se reserva en bloques de un tamaño fijo?
   Pista: busca «arreglo dinámico» (*dynamic array*) y «capacidad».
3. Una foto de 12 megapíxeles, ¿cuántas filas y columnas tiene, y cuántos números guarda cada píxel?
   Pista: busca «resolución de una imagen» y «canales RGB».
4. ¿Qué es una matriz dispersa y por qué se guarda de otra manera que una tabla común?
   Pista: busca «matriz dispersa» (*sparse matrix*).
5. ¿Qué reglas tiene el formato JSON que un diccionario de Python no tiene?
   Pista: compara la especificación en json.org con la documentación del módulo `json` de Python.

## Para saber más

### Para saber más

- [Estructuras de datos](https://docs.python.org/es/3/tutorial/datastructures.html) · el capítulo del tutorial oficial de Python sobre listas, tuplas y diccionarios, en español
- [Funciones incorporadas](https://docs.python.org/es/3/library/functions.html) · la referencia de len, sum, max, min y round en la documentación oficial de Python, en español
- [Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array) · el arreglo de JavaScript en la documentación de MDN, en español
- [Slices en el tour de Go](https://go.dev/tour/moretypes/7) · cómo funcionan los arreglos y los slices de Go, con ejemplos que se ejecutan en la página, en inglés
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro que dibuja cada lista y cada diccionario como cajas con flechas, en inglés
