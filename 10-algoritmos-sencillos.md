---
titulo: "Algoritmos sencillos: buscar, contar y ordenar"
curso: "Fundamentos de programación"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos sencillos: buscar, contar y ordenar

*Con las ventas en una lista y los productos en registros, la caja de Tienda Amparo ya puede contestar preguntas: ¿está este producto?, ¿cuál fue la venta mayor y en qué lugar quedó?, ¿cuántas ventas pasaron de 5 USD?, ¿cómo quedan de menor a mayor? Este capítulo presenta los algoritmos clásicos que responden esas preguntas: la búsqueda lineal, el mayor con su posición, contar y filtrar, el intercambio de dos valores y el ordenamiento por selección. Al final cuenta, con el programa, cuántos pasos da cada uno, y muestra por qué con el doble de datos uno tarda el doble y el otro, cuatro veces más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html.

## Buscar un elemento: la búsqueda lineal

En el capítulo 9, las ventas del día quedaron en una lista y los productos de la tienda, en una lista de registros. Ahora la caja tiene que hacer algo con ellos. La primera pregunta es la más común en cualquier programa: ¿está este dato? Una clienta pide café y Amparo quiere saber si el código P05 está en su lista.

> **Imagínalo así.** Buscas una llave en un manojo donde ninguna tiene etiqueta. No hay atajo: tomas la primera y la pruebas; si no abre, pasas a la siguiente, y así hasta que una abre o se acaba el manojo. Si la llave está, a veces la encuentras al primer intento y a veces al último. Si no está, lo sabes solo después de probarlas todas.

La **búsqueda lineal** (*linear search*), también llamada **secuencial** (*sequential search*), es ese método escrito para una computadora: mirar los elementos uno por uno, desde el principio, hasta encontrar el buscado o llegar al final. Como en el capítulo 1, un **algoritmo** es una receta precisa que termina, y esta es de las más simples que existen. Con las funciones del capítulo 7, queda así:

```
codigos = ["P01", "P02", "P03", "P04", "P05", "P06", "P07", "P08"]

def buscar(lista, buscado):
    for i in range(len(lista)):
        if lista[i] == buscado:
            return i
    return -1

print(buscar(codigos, "P05"))
print(buscar(codigos, "P09"))
```

```
4
-1
```

El recorrido es por posiciones, como en el capítulo 9, porque la respuesta es una posición: P05 está en la 4, la quinta. Dos detalles hacen funcionar el algoritmo. El primero es el `return` dentro del bucle: en cuanto encuentra el código, la función devuelve la posición y termina, sin mirar los que siguen. El segundo es qué devolver cuando no está. Por costumbre se devuelve `-1`, una posición que no puede existir, y quien llama a la función sabe que `-1` quiere decir «no está». Ese `return -1` va después del bucle, no dentro: solo se llega a él si el bucle miró todos los elementos sin encontrar nada.

*Diagrama: **La búsqueda lineal.** A la izquierda, su diagrama de flujo: `i` empieza en 0; si `i` ya no es menor que el largo, se devuelve -1; si lo es, se pregunta si `lista[i]` es el buscado: si sí, se devuelve `i`, y si no, `i` aumenta en uno y se vuelve a preguntar. A la derecha, el ejemplo: buscar P05 mira P01, P02, P03 y P04, y lo encuentra en la quinta mirada, en la posición 4, sin mirar P06, P07 ni P08. Buscar P09 mira los ocho y devuelve -1.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-1))

La misma idea sirve para buscar en registros. Para encontrar el producto con código P05 en el inventario, se recorre la lista y se compara el campo de cada registro: `if inventario[i]["codigo"] == buscado`. Es, en esencia, lo que hace un sistema de caja al leer un código de barras: recibe un código y busca el registro que lo tiene, con su nombre y su precio. Los sistemas con miles de productos usan atajos para no mirarlos todos, y son tema de otro curso.

Como buscar es tan común, los lenguajes ya traen la búsqueda hecha. En Python, `"P05" in codigos` responde `True` o `False`, y `codigos.index("P05")` da la posición, 4. Pero si el elemento no está, `index` no devuelve -1: se detiene con `ValueError: 'P09' is not in list`. Por dentro, las dos hacen una búsqueda lineal: miran uno por uno.

### En otros lenguajes

La misma función en JavaScript y en Go, y la que cada lenguaje ya trae:

```
function buscar(lista, buscado) {
  for (let i = 0; i < lista.length; i++) {
    if (lista[i] === buscado) return i;
  }
  return -1;
}
codigos.indexOf("P05");   // 4, y -1 si no está
```

```
func buscar(lista []string, buscado string) int {
	for i := 0; i < len(lista); i++ {
		if lista[i] == buscado {
			return i
		}
	}
	return -1
}
// slices.Index(codigos, "P05") da 4, y -1 si no está
```

El bucle cambia de ropa, pero los pasos son los mismos: una posición que empieza en 0, una comparación, un `return` temprano y un -1 al final.

## Buscar el mayor, el menor y su posición

El capítulo 9 encontró la venta mayor con `max(ventas)`: 25,00 USD. Pero a veces el valor no basta y hace falta saber dónde está. Si la lista fuera de unidades vendidas por producto, el mayor diría «se vendieron 115», y lo que Amparo quiere saber es **cuál** producto fue. Para eso hace falta la posición.

> **Imagínalo así.** En una fila de personas, quieres saber quién es la más alta. La primera da un paso al frente: por ahora es la campeona. Cada persona que sigue se compara con la campeona; si es más alta, toma su lugar al frente. Al terminar la fila, quien está al frente es la más alta, y sabes en qué lugar de la fila estaba.

El algoritmo guarda la posición del **campeón provisional** y la cambia cada vez que aparece uno mejor:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]

def posicion_del_mayor(lista):
    pos = 0
    for i in range(1, len(lista)):
        if lista[i] > lista[pos]:
            pos = i
    return pos

m = posicion_del_mayor(ventas)
print("Mayor:", ventas[m], "en la posición", m)
```

```
Mayor: 25.0 en la posición 4
```

Es el mismo patrón del máximo del capítulo 9, con una diferencia: en lugar de guardar el valor, guarda la posición, y el valor se lee cuando hace falta con `lista[pos]`. Como el campeón empieza en la posición 0, el bucle arranca en la 1: no tiene sentido comparar el primero consigo mismo. El menor se busca igual, cambiando `>` por `<`, y da 1,10 USD en la posición 3. El programa `02_mayor_y_menor.py` del proyecto tiene las dos funciones.

*Diagrama: **El mayor y su posición, con un campeón provisional.** Arriba, las ventas en las posiciones 0 a 5, con la 4 resaltada. Abajo, la tabla de las vueltas: el campeón empieza en la posición 0 (12.50); 3.75, 8.20 y 1.10 no lo superan; 25.00, en la posición 4, sí, y pasa a ser el campeón; 4.60 no lo supera. Resultado: 25.00 en la posición 4. Al costado, el menor con `<`: 1.10 en la posición 3; su campeón cambió dos veces.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-2))

¿Qué pasa si hay un empate, dos ventas iguales que son las mayores? Con `>`, el campeón solo cambia si el nuevo es estrictamente mayor, así que gana el primero que apareció. Con `>=` ganaría el último. Ninguna de las dos es la correcta en sí: es una decisión, y el programa debe tomarla a propósito.

### Práctica (en el navegador): Mira cambiar al campeón en Python Tutor

Vas a ejecutar paso a paso la búsqueda del menor en Python Tutor, un sitio gratuito y sin registro que dibuja las variables de un programa mientras corre.

1. Abre pythontutor.com y elige la opción para visualizar código de Python (*Visualize Python code*).
2. Borra el ejemplo que trae el cuadro de código y escribe (o copia) este programa:

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]

def posicion_del_menor(lista):
    pos = 0
    for i in range(1, len(lista)):
        if lista[i] < lista[pos]:
            pos = i
    return pos

print(posicion_del_menor(ventas))
```

3. Pulsa el botón para visualizar la ejecución (*Visualize Execution*) y avanza con *Next*. Cada vez que la flecha pase por `pos = i`, anota el valor de `i`.
4. Cambia `<` por `<=`, vuelve a visualizar y repite.

**Qué observar:** la lista aparece como una fila de cajas numeradas desde 0, como en el capítulo 9. Con `<`, la línea `pos = i` se ejecuta dos veces, con `i = 1` (3.75 es menor que 12.50) y con `i = 3` (1.10 es menor que 3.75), y el programa muestra 3. Con `<=` pasa lo mismo, porque no hay ventas repetidas. Si cambias la última venta por 1.10, `<` sigue dando 3 y `<=` da 5: en un empate, el signo decide quién gana.

## Contar los que cumplen una condición y filtrar

Otra familia de preguntas pide cuántos elementos cumplen algo, o cuáles. ¿Cuántas ventas fueron de 5 USD o más? ¿Cuáles llevan el descuento del capítulo 4, el de 20 USD o más?

> **Imagínalo así.** Al final del día, Amparo revisa los recibos uno por uno. Los de 5 USD o más los pone en otra pila, y mientras lo hace va contando con los dedos. Al terminar tiene dos resultados: un número, el conteo, y una pila nueva con los recibos que cumplen. La pila original no se rompió ni se reordenó: solo se miró.

**Contar** con una condición es un acumulador que sube solo cuando la condición se cumple. **Filtrar** (*filter*) es armar una lista nueva, que empieza vacía, y agregarle con `append` solo los elementos que pasan. La condición que decide, una pregunta que se responde con verdadero o falso, se llama **predicado** (*predicate*):

```
ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
grandes = 0
ventas_grandes = []
for venta in ventas:
    if venta >= 5:
        grandes = grandes + 1
        ventas_grandes.append(venta)
print(grandes, ventas_grandes)
print(ventas)
```

```
3 [12.5, 8.2, 25.0]
[12.5, 3.75, 8.2, 1.1, 25.0, 4.6]
```

Tres ventas de 5 USD o más: 12,50, 8,20 y 25,00. La última línea muestra que la lista original sigue igual. El molde sirve para cualquier pregunta de este tipo: basta cambiar el predicado. Con `venta >= 20`, el de la regla del descuento, la lista filtrada queda `[25.0]`. Con los registros del capítulo 9, `producto["existencias"] < 5` arma la lista de productos para reponer.

*Diagrama: **Contar y filtrar con una condición.** Arriba, las seis ventas. Cada una pasa por la misma pregunta, `venta >= 5`: 12.50, 8.20 y 25.00 dicen sí; 3.75, 1.10 y 4.60 dicen no y quedan atenuadas. Abajo a la izquierda, contar: un contador que sube de 0 a 3. A la derecha, filtrar: una lista que empieza vacía y termina con 12.50, 8.20 y 25.00. Al pie, el mismo molde con `venta >= 20` deja solo 25.00, y la lista original no cambia.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-3))

Filtrar es una de las operaciones más usadas en cualquier sistema. Es el filtro de una hoja de cálculo que muestra solo las filas de un cliente, la cláusula `WHERE` de SQL que trae de la base de datos solo las facturas vencidas, y los filtros de precio y marca de una tienda en línea. Cada uno, por dentro, aplica un predicado a cada elemento.

## Intercambiar dos valores sin perder ninguno

El último ingrediente antes de ordenar es una operación pequeña que tiene una trampa: intercambiar los valores de dos variables, o de dos posiciones de una lista.

> **Imagínalo así.** Tienes un vaso de jugo y uno de leche, y quieres el jugo en el vaso de la leche y la leche en el del jugo. Si echas el jugo sobre la leche, arruinas los dos. Hace falta un tercer vaso vacío: pasas el jugo al vaso extra, la leche al vaso del jugo y, por último, el jugo del vaso extra al de la leche.

La forma ingenua pierde un valor:

```
a = 12.50
b = 3.75
a = b      # a vale 3.75; el 12.50 ya se perdió
b = a      # b vale 3.75 otra vez
```

La primera asignación reemplaza el 12,50 por 3,75, y después ya no hay de dónde recuperarlo: las dos variables terminan valiendo 3,75. Es lo que dice la regla de la asignación del capítulo 3: el valor viejo se pierde. La solución es el tercer vaso, una **variable auxiliar** (*temporary variable*):

```
a = 12.50
b = 3.75
aux = a
a = b
b = aux
print(a, b)
```

```
3.75 12.5
```

Python permite además escribirlo en una sola línea: `a, b = b, a`. Funciona porque Python calcula primero todo el lado derecho, la pareja `(b, a)`, y recién después asigna. Para dos posiciones de una lista se escribe igual: `ventas[0], ventas[3] = ventas[3], ventas[0]`. Go acepta la misma forma, `a, b = b, a`, y JavaScript una muy parecida, `[a, b] = [b, a]`. En lenguajes que no la tienen, como C, se usa la auxiliar.

*Diagrama: **Intercambiar dos valores sin perder ninguno.** Arriba, la forma equivocada: `a` vale 12.50 y `b` vale 3.75; después de `a = b`, las dos valen 3.75, y después de `b = a` siguen así: el 12.50 se perdió en el primer paso. Abajo, con una variable auxiliar, como un tercer vaso: `aux = a` guarda 12.50; `a = b` deja 3.75 en `a`; `b = aux` deja 12.50 en `b`. Al pie, la forma corta de Python: `a, b = b, a`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-4))

## Ordenar por selección: el primer algoritmo de ordenamiento

Con buscar el menor y saber intercambiar, ya se puede ordenar. **Ordenar** (*sort*) es poner los elementos de una lista de menor a mayor, o al revés. Sirve para mostrar el reporte del día de la venta más chica a la más grande, para ver de un vistazo los extremos y, como verás en «Para investigar», para buscar mucho más rápido.

> **Imagínalo así.** Una maestra ordena a sus alumnos por estatura. Busca al más bajo de todos y lo pone primero. De los que quedan, busca al más bajo y lo pone segundo. Repite hasta que no queda nadie. En cada vuelta elige, entre los que faltan, al que va en el siguiente lugar. Ese «elegir» es lo que le da nombre al método.

El **ordenamiento por selección** (*selection sort*) hace exactamente eso. En pseudocódigo, como en el capítulo 1:

```
para cada posición i, desde la primera hasta la penúltima:
    buscar la posición del menor entre i y el final
    si no es i, intercambiar ese menor con el elemento de la posición i
```

Es la búsqueda del menor de la sección anterior, repetida, más un intercambio. En Python, con dos contadores para ver cuánto trabaja:

```
def ordenar_por_seleccion(lista):
    comparaciones = 0
    intercambios = 0
    n = len(lista)
    for i in range(n - 1):
        pos_menor = i
        for j in range(i + 1, n):
            comparaciones = comparaciones + 1
            if lista[j] < lista[pos_menor]:
                pos_menor = j
        if pos_menor != i:
            lista[i], lista[pos_menor] = lista[pos_menor], lista[i]
            intercambios = intercambios + 1
    return comparaciones, intercambios
```

El programa `05_seleccion.py` llama a esta función con las ventas del día e imprime la lista después de cada vuelta:

```
Antes:   [12.5, 3.75, 8.2, 1.1, 25.0, 4.6]
Vuelta 1 -> [1.1, 3.75, 8.2, 12.5, 25.0, 4.6]
Vuelta 2 -> [1.1, 3.75, 8.2, 12.5, 25.0, 4.6]
Vuelta 3 -> [1.1, 3.75, 4.6, 12.5, 25.0, 8.2]
Vuelta 4 -> [1.1, 3.75, 4.6, 8.2, 25.0, 12.5]
Vuelta 5 -> [1.1, 3.75, 4.6, 8.2, 12.5, 25.0]
Después: [1.1, 3.75, 4.6, 8.2, 12.5, 25.0]
Comparaciones: 15 | intercambios: 4
```

Sigue las vueltas. En la primera, el menor de toda la lista es 1,10, en la posición 3, y se intercambia con la posición 0. En la segunda, el menor de lo que falta es 3,75, que ya está en la posición 1: no hace falta intercambiar, y la lista no cambia. En la tercera, 4,60 pasa de la posición 5 a la 2. Y así. Después de cada vuelta, la parte izquierda de la lista ya está ordenada y no se vuelve a tocar. Con 6 ventas bastan 5 vueltas: cuando los cinco primeros están en su lugar, el que queda es el mayor. En total, 15 comparaciones y 4 intercambios.

*Diagrama: **El ordenamiento por selección, vuelta por vuelta.** Seis filas: la lista al inicio y después de cada una de las cinco vueltas. En cada fila, los dos elementos que se intercambian están resaltados y la parte ya ordenada, a la izquierda, en verde, creciendo una casilla por vuelta. A la derecha, qué encontró cada vuelta (el menor de lo que falta), cuántas comparaciones hizo (5, 4, 3, 2 y 1) y qué intercambió; en la vuelta 2 no hizo falta. Al pie, los totales: 15 comparaciones y 4 intercambios.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-5))

> **Laboratorio interactivo: Ordenamiento en cámara lenta: mira cada comparación y cada intercambio de la selección sobre las ventas del día**
>
> Las seis ventas como barras de distinta altura. Avanza con «Siguiente» o pulsa «Reproducir»: cada paso es una comparación (el elemento que se compara contra el menor encontrado hasta ahora) o el intercambio del final de una vuelta; la leyenda dice qué marca cada color, y la parte verde ya está ordenada. Los contadores suman las comparaciones y los intercambios, y la lectura explica cada paso. Cambia los datos a «Ya ordenadas» o «Al revés» y compara los contadores. Abajo, el mismo algoritmo en un editor de Python, que da las mismas cifras.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-lab-1

Prueba los tres juegos de datos del laboratorio y anota los contadores. Con las ventas del día, 15 comparaciones y 4 intercambios. Con la lista ya ordenada, 15 comparaciones y ningún intercambio. Al revés, 15 comparaciones y 3 intercambios. Las comparaciones no cambian nunca: la selección siempre revisa todo lo que falta, aunque la lista ya esté en orden. Es un algoritmo honesto pero terco: no se da cuenta de que no tenía nada que hacer.

### Práctica (en el navegador): De mayor a menor, y una lista ya ordenada

Vas a modificar el algoritmo en el editor del laboratorio anterior, «Ordenamiento en cámara lenta».

1. Pulsa «Ejecutar» sin cambiar nada y anota las comparaciones y los intercambios.
2. En la línea 9, cambia `<` por `>` y ejecuta otra vez. Mira cómo queda la lista en la última vuelta.
3. Pulsa «Restaurar». En la primera línea, cambia la lista por `[1.10, 3.75, 4.60, 8.20, 12.50, 25.00]`, ya ordenada, y ejecuta.
4. Para terminar, debajo de todo agrega la línea `print(sorted([12.50, 3.75, 8.20, 1.10, 25.00, 4.60]))` y ejecuta.

**Qué observar:** en el paso 1, 15 comparaciones y 4 intercambios, como en la animación. En el paso 2 la lista queda de mayor a menor, `[25.0, 12.5, 8.2, 4.6, 3.75, 1.1]`: un solo signo cambia el sentido, porque ahora cada vuelta elige el mayor de lo que falta. En el paso 3 se imprimen cinco vueltas sin ningún cambio y el programa termina con 15 comparaciones y 0 intercambios. En el paso 4, `sorted`, la función de ordenar que trae Python, da `[1.1, 3.75, 4.6, 8.2, 12.5, 25.0]` en una línea. En un programa real se usa `sorted`; escribir la selección sirve para entender qué hay detrás.

## Contar pasos: por qué con el doble de datos tarda el doble, o más

La búsqueda lineal y la selección funcionan. La pregunta que sigue es cuánto trabajo cuestan, y cómo cambia ese trabajo cuando la lista crece. Con 8 productos y 6 ventas, cualquier algoritmo termina en un instante. Con el catálogo de un supermercado, no.

> **Imagínalo así.** En una fiesta, si quieres saludar a cada invitado una vez, con 10 invitados das 10 saludos y con 20, 20. Pero si cada invitado tiene que darle la mano a cada uno de los otros, con 10 invitados hay 45 apretones, y con 20, 190: el doble de gente, cuatro veces más apretones. Lo que importa no es cuánta gente hay, sino cómo crece el trabajo con ella.

Medir en segundos sirve de poco para comparar algoritmos: el mismo programa tarda distinto en un teléfono que en un servidor, y aun en la misma computadora cambia de una corrida a otra. Por eso se cuentan **pasos** (*steps*): las operaciones básicas que repite el algoritmo. En la búsqueda, un paso es mirar un elemento. En la selección, un paso es comparar dos. El programa `06_contar_pasos.py` agrega un contador a cada algoritmo y los corre sobre catálogos de prueba, con los códigos P1, P2, P3… hasta el tamaño pedido:

```
Búsqueda lineal (pasos):
  10 elementos -> el primero: 1 | el del medio: 5 | el último: 10 | uno que no está: 10
  20 elementos -> el primero: 1 | el del medio: 10 | el último: 20 | uno que no está: 20
  100 elementos -> el primero: 1 | el del medio: 50 | el último: 100 | uno que no está: 100
  1000 elementos -> el primero: 1 | el del medio: 500 | el último: 1000 | uno que no está: 1000
Ordenar por selección (comparaciones):
  10 elementos -> 45
  20 elementos -> 190
  100 elementos -> 4950
  1000 elementos -> 499500
```

La búsqueda tiene un **mejor caso** (*best case*): el buscado es el primero y basta un paso, sea la lista de 10 o de 1 000. Y tiene un **peor caso** (*worst case*): el buscado es el último, o no está, y hay que mirarlos todos. Nadie elige dónde está lo que busca, así que el que importa para planificar es el peor: con el doble de datos, la búsqueda da el doble de pasos, y con diez veces más, diez veces más. Ese crecimiento al mismo ritmo que los datos se llama **lineal** (*linear*), y de ahí viene el nombre de la búsqueda.

La selección crece más rápido. Con 10 elementos hace 45 comparaciones; con 20, 190, unas 4,2 veces más; con 1 000, casi medio millón. Es la fiesta de los apretones: cada elemento se compara con todos los que quedan después de él. Con las 6 ventas son 5 + 4 + 3 + 2 + 1 = 15, y con 1 000 elementos son 999 + 998 + … + 1. Cuando los datos se duplican, el trabajo se multiplica por cuatro, poco más o poco menos. Ese crecimiento se llama **cuadrático** (*quadratic*).

*Diagrama: **Contar pasos, medidos con el programa.** Una tabla con cuatro tamaños: con 10 elementos, la búsqueda da 10 pasos en el peor caso y la selección hace 45 comparaciones; con 20, 20 y 190; con 100, 100 y 4 950; con 1 000, 1 000 y 499 500. A la derecha, el doble de datos: la búsqueda pasa de 10 a 20 pasos, el doble, y la selección de 45 a 190, unas 4,2 veces más.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-diagrama-6))

> **Laboratorio interactivo: Contador de pasos: busca un producto en listas de 10, 100 y 1 000 elementos y grafica cuántos pasos dio**
>
> Tres catálogos de prueba, de 10, 100 y 1 000 códigos. Elige qué buscar (el primero, uno del medio, el último o uno que no está) y pulsa «Buscar»: la tira muestra, mirada por mirada, la búsqueda en la lista de 10, y la gráfica, los pasos de las tres listas. Abajo, un editor de Python cuenta los pasos con el mismo programa del texto; cambia el código buscado en la línea 13 y compara con la gráfica.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/10-algoritmos-sencillos.html#10-lab-2

¿Y entonces? ¿Hay que usar siempre el algoritmo más rápido? No. Con las 6 ventas de Amparo, la selección hace 15 comparaciones, algo que una computadora resuelve en mucho menos de un milisegundo. Escribir algo más elaborado para ese caso no ahorra nada que se note y agrega lugares donde equivocarse. La cuenta cambia cuando los datos crecen: con un millón de elementos, la selección haría unas quinientas mil millones de comparaciones, y ahí sí hace falta otra cosa. La regla práctica es la del patrón de este capítulo: resolver primero con lo más simple que funcione, medir con datos de verdad y cambiar el algoritmo solo si la medida dice que hace falta.

### Práctica (en la terminal): Mide tú los pasos, y agrega un tamaño

Vas a correr el programa que midió las cifras de esta sección y a pedirle un tamaño más. Necesitas la carpeta `caja-tienda` del proyecto ([caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)), abierta en una terminal.

```
# Windows
py cap10_algoritmos_sencillos/06_contar_pasos.py

# macOS y Linux
python3 cap10_algoritmos_sencillos/06_contar_pasos.py
```

1. Corre el programa y compara su salida con la tabla de esta sección.
2. Abre `06_contar_pasos.py` en un editor de texto. En la segunda línea que empieza con `for n in`, la de la selección, cambia `[10, 20, 100, 1000]` por `[10, 20, 100, 1000, 2000]`. Guarda.
3. Antes de correrlo otra vez, anota cuántas comparaciones esperas para 2 000 elementos. Después, córrelo.

**Qué observar:** la salida es la misma de la tabla, número por número, porque contar pasos no depende de la computadora. Con 2 000 elementos, la selección hace 1 999 000 comparaciones: el doble que 1 000 en datos, y cuatro veces más en trabajo (499 500 por cuatro es 1 998 000, casi lo mismo). En una computadora de escritorio, el programa sigue terminando en menos de un segundo; pero si la lista fuera cien veces más grande, la cuenta se multiplicaría por diez mil.

## Ordenamientos rápidos y análisis de complejidad están en Algoritmos y estructuras de datos

La selección es el primer algoritmo de ordenamiento que se enseña porque se entiende de un vistazo, no porque sea bueno con muchos datos. Hay métodos que ordenan un millón de elementos con unas veinte millones de comparaciones en lugar de quinientas mil millones, como el **ordenamiento por mezcla** (*merge sort*) o el **ordenamiento rápido** (*quicksort*), que parten la lista en mitades. La función `sorted` de Python usa uno de esa familia. Y hay una búsqueda que encuentra un elemento entre un millón con unas veinte miradas, siempre que la lista esté ordenada. Cómo funcionan, y la notación con que se describe el crecimiento del trabajo, la **complejidad** (*complexity*) de un algoritmo, están en [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/temario.html). Las funciones de ordenar y buscar que trae cada lenguaje están en su curso, como [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html).

De este capítulo queda lo que sirve en cualquier lenguaje: los cinco moldes (buscar, el mayor con su posición, contar y filtrar, intercambiar y ordenar) y la costumbre de preguntar cuánto crece el trabajo cuando crecen los datos. El capítulo siguiente presenta otra forma de repetir, en la que una función se llama a sí misma.

> **En la práctica.** **El reporte que tardaba toda la mañana.** En muchas empresas hay un reporte que funcionaba bien el primer año y que, con el tiempo, empezó a tardar minutos, después horas. La causa suele ser la misma: un algoritmo cuadrático escondido, como un bucle que, por cada cliente, recorre la lista completa de facturas para encontrar las suyas. Con cien clientes y mil facturas son cien mil miradas, y nadie lo nota; con diez mil clientes y un millón de facturas son diez mil millones. El arreglo casi nunca es una computadora más grande: es cambiar el algoritmo, por ejemplo, recorrer las facturas una sola vez y repartirlas por cliente. Encontrarlo no requiere adivinar: se mide cuánto tarda cada parte y se mira cómo crece al duplicar los datos.

## Lo que te llevas

**Resolver primero con el algoritmo más simple que funcione, y medir antes de optimizar.** La búsqueda lineal mira los elementos uno por uno y devuelve la posición del buscado, o -1 si no está; en el peor caso los mira todos. El mayor y el menor con su posición guardan un campeón provisional y lo cambian cuando aparece uno mejor. Contar y filtrar aplican un predicado a cada elemento: el conteo sube con cada sí y el filtro arma una lista nueva sin tocar la original. Intercambiar dos valores pide un lugar donde guardar uno mientras tanto, o la asignación doble de Python. El ordenamiento por selección repite la búsqueda del menor y un intercambio, y con n elementos hace siempre la misma cantidad de comparaciones: 15 con 6 ventas, 499 500 con 1 000. Contar pasos, en lugar de segundos, muestra cómo crece el trabajo: la búsqueda crece al mismo ritmo que los datos y la selección, al cuadrado. Para pocos datos, lo simple alcanza; cuando los datos crecen, la medida dice si hace falta algo mejor.

## Pruébate

### Pruébate

- **¿Por qué el `return -1` de la búsqueda lineal va después del bucle y no dentro?**
  Respuesta: Porque solo se puede decir «no está» después de mirar todos los elementos. Si estuviera dentro, en el lugar de un `else`, la función devolvería -1 en cuanto el primer elemento no coincidiera.
- **En una lista de 500 elementos, ¿cuántos pasos da la búsqueda lineal en el mejor caso y cuántos en el peor?**
  Respuesta: En el mejor caso, 1: el buscado es el primero. En el peor, 500: el buscado es el último o no está.
- **¿Por qué `posicion_del_mayor` empieza el bucle en la posición 1?**
  Respuesta: Porque el campeón provisional empieza siendo el elemento de la posición 0, y compararlo consigo mismo no cambia nada.
- **¿Qué valores tienen `a` y `b` después de `a = b` y `b = a`, si empezaron en 12.50 y 3.75?**
  Respuesta: Las dos valen 3.75. La primera asignación borró el 12.50 y ya no hay de dónde recuperarlo; para intercambiar hace falta una variable auxiliar o `a, b = b, a`.
- **¿Cuántas comparaciones hace la selección con 6 elementos ya ordenados, y cuántos intercambios?**
  Respuesta: 15 comparaciones y ningún intercambio. La selección compara siempre lo mismo, sin importar el orden inicial; lo que cambia es cuántas veces intercambia.
- **Si una lista pasa de 100 a 200 elementos, ¿cuánto crece el trabajo de la búsqueda lineal en el peor caso y cuánto el de la selección?**
  Respuesta: La búsqueda, el doble: de 100 a 200 pasos. La selección, unas cuatro veces: de 4 950 a 19 900 comparaciones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda binaria y por qué solo funciona si la lista está ordenada?
   Pista: busca «búsqueda binaria» y piensa en cómo se busca una palabra en un diccionario de papel.
2. ¿Qué quiere decir la notación «O grande», como O(n) u O(n²), y qué dice de la búsqueda lineal y de la selección?
   Pista: busca «notación O grande» (*Big O notation*).
3. ¿Qué es un ordenamiento estable y por qué importa al ordenar registros por un campo?
   Pista: busca «ordenamiento estable» en la guía de ordenamiento de la documentación de Python.
4. ¿Qué algoritmo usa la función `sorted` de Python y quién lo diseñó?
   Pista: busca «Timsort» y «Powersort».
5. ¿En qué se parecen y en qué se diferencian el ordenamiento por selección, el de burbuja y el de inserción?
   Pista: compáralos en visualgo.net, en la sección de ordenamiento.

## Para saber más

### Para saber más

- [Guía para ordenar](https://docs.python.org/es/3/howto/sorting.html) · cómo se ordenan listas y registros con sorted y sort en Python, en la documentación oficial, en español
- [VisuAlgo: ordenamiento](https://visualgo.net/en/sorting) · animaciones de la selección y de otros algoritmos de ordenamiento, con los pasos contados, gratuito y sin registro, en inglés
- [Array.prototype.indexOf()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) · la búsqueda lineal que trae JavaScript, en la documentación de MDN, en español
- [Paquete slices](https://pkg.go.dev/slices) · las funciones de Go para buscar (Index, Contains) y ordenar (Sort) en un slice, en inglés
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro para seguir paso a paso cualquier algoritmo de este capítulo, en inglés
