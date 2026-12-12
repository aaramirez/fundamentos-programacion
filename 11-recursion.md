---
titulo: "Recursión: una función que se llama a sí misma"
curso: "Fundamentos de programación"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/11-recursion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Recursión: una función que se llama a sí misma

*Hay problemas que se resuelven mejor si se miran como una versión más pequeña de sí mismos: para ordenar cinco productos en el estante, eliges el primero y ordenas los cuatro que quedan. Una función recursiva hace eso: se llama a sí misma con un problema más chico, hasta llegar a uno tan pequeño que la respuesta es obvia. En este capítulo escribes tus primeras funciones recursivas con los datos de la caja de Amparo, miras cómo se apilan sus llamadas en la memoria, rompes una a propósito para ver cómo se desborda la pila y comparas la recursión con el bucle que ya conoces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/11-recursion.html.

## La idea: muñecas rusas y escaleras

En el capítulo 7 viste que una función puede llamar a otra: `cobrar` llamaba a `con_impuesto`, y la pila de llamadas guardaba dónde volver. Este capítulo da un paso que al principio parece un truco: una función que se llama **a sí misma**.

> **Imagínalo así.** Piensa en unas muñecas rusas, las que se abren y tienen otra igual adentro, un poco más chica. Para llegar a la más pequeña no necesitas un método nuevo para cada muñeca: haces siempre lo mismo, abrir la que tienes en la mano. Paras cuando encuentras una que no se abre. O piensa en una escalera: para subir diez escalones, subes uno y después subes los nueve que quedan, que es el mismo problema, con un escalón menos. Cuando quedan cero escalones, ya llegaste.

Eso es la **recursión** (*recursion*): resolver un problema usando la solución de un problema más pequeño del mismo tipo. Una **función recursiva** (*recursive function*) es una función que, dentro de su propio cuerpo, se llama a sí misma con un dato más chico.

Amparo tiene un ejemplo a la mano. Quiere acomodar cinco productos en el estante de la entrada (pan, leche, huevos, arroz y café) y se pregunta de cuántas formas distintas puede ordenarlos. Para el primer lugar tiene 5 opciones. Una vez elegido ese, le quedan 4 productos para los otros cuatro lugares, y eso es el mismo problema, con un producto menos. Con 4 productos, elige uno y quedan 3. Así hasta que no queda ninguno: con cero productos hay una sola forma de ordenarlos, que es no hacer nada.

La respuesta es 5 × 4 × 3 × 2 × 1 = 120 formas. Esa multiplicación tiene nombre: el **factorial** (*factorial*) de 5, que se escribe `5!`. Y la forma de pensarla, «5 opciones, por las formas de ordenar los 4 que quedan», es recursiva.

*Diagrama: **Dos imágenes de la recursión.** A la izquierda, seis muñecas rusas de mayor a menor, cada una con el problema que representa: ordenar 5 productos, 4, 3, 2, 1 y 0. Una flecha va de cada una a la siguiente, el mismo problema con un producto menos, y la última, la que no se abre, es el caso base: 0 productos se ordenan de una sola forma. A la derecha, una escalera de cinco escalones: subir 5 escalones es subir uno y después subir 4. Abajo, la frase que une las dos: resolver un paso y confiar el resto a la misma receta.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-diagrama-1))

La recursión no es una función especial de Python. Es una forma de pensar que existe en casi todos los lenguajes: JavaScript, Go, Java o C la permiten igual, y algunos lenguajes, como Haskell, la usan en lugar de los bucles.

## El caso base y el caso recursivo

Toda función recursiva que funciona tiene dos partes, y se reconocen siempre igual.

> **Imagínalo así.** Vuelve a la escalera. Las instrucciones tienen dos frases. La primera: «si no quedan escalones, ya llegaste». La segunda: «si quedan, sube uno y aplica estas mismas instrucciones a los que faltan». Sin la primera, seguirías levantando el pie para siempre. Sin la segunda, nunca subirías.

- El **caso base** (*base case*) es el problema tan pequeño que se responde sin llamar a nadie. En el estante, cero productos se ordenan de una sola forma. En la escalera, cero escalones significa que ya llegaste.
- El **caso recursivo** (*recursive case*) es el resto: hace una parte del trabajo y le pasa lo que falta a una llamada a la misma función, con un dato más chico. Cinco productos son 5 opciones por las formas de ordenar 4.

En pseudocódigo, antes de escribir una sola línea de Python:

```
función factorial(n):
    si n es 0:
        devolver 1                       ← caso base
    si no:
        devolver n × factorial(n − 1)    ← caso recursivo
```

La regla de oro tiene tres partes, y conviene revisarlas cada vez que escribes una función recursiva:

1. **Hay al menos un caso base**, y se pregunta primero.
2. **Cada llamada recursiva recibe un dato más chico**, que se acerca al caso base: `n − 1` se acerca a 0.
3. **El caso base se alcanza siempre** para los datos que la función acepta. Si alguien pide `factorial(-1)`, restar 1 nunca llega a 0, y ese es el error de la sección «La recursión sin caso base».

*Diagrama: **El diagrama de flujo de una función recursiva.** Arriba, la entrada `factorial(n)`. Un rombo pregunta «¿n es 0?». Por el sí, el caso base: devolver 1, en verde. Por el no, el caso recursivo: calcular `r = factorial(n − 1)` y después devolver `n × r`. Una flecha punteada lleva de la caja del caso recursivo de vuelta a la entrada con el rótulo «la misma función, con n − 1». Al costado, las tres preguntas: ¿hay caso base?, ¿el dato se achica?, ¿siempre se llega?* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-diagrama-2))

Hay una idea más, que es la que hace que la recursión se pueda escribir sin marearse. Cuando escribes el caso recursivo, **no sigas mentalmente todas las llamadas**. Supón que `factorial(n - 1)` ya funciona y devuelve la respuesta correcta para `n - 1`, y pregúntate solo esto: con esa respuesta en la mano, ¿cómo saco la de `n`? Si `factorial(4)` vale 24, entonces `factorial(5)` es 5 × 24. Los programadores le dicen a esto el **salto de fe recursivo** (*recursive leap of faith*), y es el patrón del capítulo: confiar en que la llamada más pequeña funciona y ocuparse solo del paso actual. No es fe ciega: se apoya en que el caso base es correcto y en que cada paso, a partir de uno correcto, da otro correcto.

## Factorial, potencia y suma de una lista

Los tres ejemplos clásicos para aprender recursión caben en la caja de Amparo. Los tres están en la carpeta `cap11_recursion/` del proyecto.

**El factorial.** El pseudocódigo pasa a Python casi palabra por palabra:

```
def factorial(n):
    if n == 0:                       # caso base: se responde sin llamar a nadie
        return 1
    return n * factorial(n - 1)      # caso recursivo: el mismo problema, más pequeño

print("Formas de ordenar 5 productos:", factorial(5))
print("Formas de ordenar los 8 productos:", factorial(8))
```

```
Formas de ordenar 5 productos: 120
Formas de ordenar los 8 productos: 40320
```

Fíjate en que no hace falta un `else`: si `n` es 0, el `return 1` termina la función y la última línea nunca se ejecuta. Con los ocho productos de la tienda, Amparo tendría 40 320 formas de llenar el estante. El factorial crece muy rápido, y por eso aparece cada vez que hay que contar ordenamientos.

**La potencia.** Elevar un número a una potencia es multiplicarlo por sí mismo varias veces: 2⁸ es 2 × 2 × 2 × 2 × 2 × 2 × 2 × 2. Mirada con ojos recursivos, 2⁸ es 2 × 2⁷, y cualquier número elevado a 0 vale 1. ¿Para qué le sirve a Amparo? Si una clienta puede llevar o no llevar cada uno de los 8 productos, cada producto tiene 2 opciones, y las canastas distintas posibles son 2⁸:

```
def potencia(base, exponente):
    if exponente == 0:
        return 1
    return base * potencia(base, exponente - 1)

print("Canastas posibles con 8 productos:", potencia(2, 8))
print("2 elevado a 10:", potencia(2, 10))
```

```
Canastas posibles con 8 productos: 256
2 elevado a 10: 1024
```

El dato que se achica es el exponente: 8, 7, 6… hasta 0. La base no cambia. Una función recursiva puede recibir varios datos; lo importante es que al menos uno se acerque al caso base.

**La suma de una lista.** Las ventas del día de ejemplo son `[12.50, 3.75, 8.20, 1.10, 25.00, 4.60]`. En el capítulo 9 las sumaste con un bucle. La versión recursiva piensa así: el total de la lista es la primera venta más el total del resto. Y una lista vacía suma 0.

```
def suma(ventas):
    if len(ventas) == 0:             # una lista vacía suma 0
        return 0
    return ventas[0] + suma(ventas[1:])

ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
print("Total del día:", round(suma(ventas), 2))
print("Sin redondear:", suma(ventas))
```

```
Total del día: 55.15
Sin redondear: 55.150000000000006
```

`ventas[1:]` es una notación nueva: la **rebanada** (*slice*) de la lista desde la posición 1 hasta el final, es decir, la lista sin su primer elemento. Es una lista nueva, una copia, y la original no cambia. Cada llamada recibe una lista con un elemento menos: seis, cinco, cuatro… hasta la lista vacía.

¿Y ese `55.150000000000006`? No es un error de la recursión. Como viste en el capítulo 3, los números reales se guardan en binario y algunos, como 8.20, no caben exactos. La versión recursiva suma de atrás hacia adelante (primero 4.60 + 0, después 25.00 + 4.60, y así), y en otro orden los pequeños redondeos se acumulan distinto. Por eso el total se muestra con `round(…, 2)`, como en los capítulos anteriores.

### Práctica (en el navegador): Mira los marcos de la suma recursiva en Python Tutor

Vas a pegar la suma recursiva en Python Tutor (pythontutor.com), un visualizador público y gratuito que no pide cuenta, y avanzar paso a paso para ver cada llamada con su propia lista.

```
def suma(ventas):
    if len(ventas) == 0:
        return 0
    return ventas[0] + suma(ventas[1:])

total = suma([12.50, 3.75, 8.20])
print(total)
```

1. Entra en pythontutor.com/python-compiler.html. Si el sitio te pregunta el lenguaje, elige Python.
2. Borra lo que haya en el editor, pega el programa y pulsa **Visualize Execution**.
3. Avanza con **Next** hasta que aparezcan cuatro recuadros de `suma` uno debajo de otro, a la derecha (en la columna *Frames*).
4. Sigue avanzando y mira qué pasa con los recuadros cuando aparece *Return value*.

**Qué observar:** cada llamada tiene su propio recuadro con su propia variable `ventas`, y la lista se achica de una a otra: tres ventas, dos, una y ninguna. El cuarto recuadro, el de la lista vacía, es el caso base: devuelve 0 sin llamar a nadie. Desde ahí los recuadros desaparecen en orden inverso, cada uno con su valor de retorno: 8.2, 11.95 y 24.45. La última línea imprime 24.45. Es la pila de llamadas de la sección siguiente, dibujada por otra herramienta.

### En otros lenguajes

El factorial en JavaScript y en Go. Cambian las llaves, los tipos y la palabra para definir la función; las dos partes, caso base y caso recursivo, son las mismas.

```
function factorial(n) {
  if (n === 0) return 1;
  return n * factorial(n - 1);
}
console.log(factorial(5));   // 120
```

```
func factorial(n int) int {
	if n == 0 {
		return 1
	}
	return n * factorial(n-1)
}
// fmt.Println(factorial(5)) muestra 120
```

## La pila de llamadas en una función recursiva

¿Cómo puede una función llamarse a sí misma sin pisar sus propias variables? Si `factorial(5)` tiene su `n` en 5 y llama a `factorial(4)`, que pone `n` en 4, ¿no se pierde el 5? No se pierde, y la razón es la pila de llamadas del capítulo 7.

> **Imagínalo así.** Imagina que Amparo le pide a su sobrino que cuente los billetes de un fajo. El sobrino separa uno, anota «1 más lo que dé el resto» en un papelito, lo deja sobre la mesa y le pide a otro el resto del fajo. Ese otro hace lo mismo y deja su papelito encima. Cuando por fin alguien recibe un fajo vacío, responde «cero». Entonces se resuelven los papelitos de arriba hacia abajo: cada uno suma su 1 al número que le llegó y lo pasa al de abajo.

Cada vez que se llama a una función, aunque sea la misma, Python crea un **marco** (*stack frame*): un espacio nuevo con sus propias variables locales y la línea a la que debe volver. Los marcos se guardan en la **pila de llamadas** (*call stack*), una pila como la de platos: el último que entra es el primero que sale. Así, `factorial(5)` tiene su marco con `n = 5`, y `factorial(4)` tiene otro marco, con otra `n` que vale 4. Son variables distintas que se llaman igual.

La ejecución de `factorial(5)` tiene dos fases:

- **Bajada, o apilar.** `factorial(5)` no puede terminar todavía: necesita el valor de `factorial(4)`, así que lo llama y queda esperando, con su multiplicación a medias. `factorial(4)` llama a `factorial(3)`, y así hasta `factorial(0)`. En ese momento hay seis marcos de `factorial` apilados, más el del programa.
- **Subida, o desapilar.** `factorial(0)` es el caso base: devuelve 1 y su marco sale de la pila. `factorial(1)` recibe ese 1, termina su cuenta (1 × 1 = 1) y devuelve. `factorial(2)` recibe 1 y devuelve 2; `factorial(3)` devuelve 6; `factorial(4)`, 24, y `factorial(5)`, 120.

Las multiplicaciones no se hacen al bajar, sino al subir: cada marco espera la respuesta del de arriba para terminar la suya.

*Diagrama: **La pila de `factorial(5)`, al bajar y al subir.** A la izquierda, la bajada: seis marcos apilados de abajo arriba, desde `factorial(5)` con `n = 5` hasta `factorial(0)` con `n = 0`, sobre el marco del programa. Cada uno tiene su multiplicación pendiente, como `5 × ?`. A la derecha, la subida: los mismos marcos y, entre ellos, flechas hacia abajo con el valor que devuelve cada uno: 1, 1, 2, 6, 24 y 120. Arriba, una nota: el caso base es el único marco que responde sin esperar a nadie.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-diagrama-3))

Puedes ver las dos fases con `print`. El programa `02_factorial_con_traza.py` agrega un parámetro `nivel` que solo sirve para sangrar los mensajes: cada llamada escribe cuando entra y cuando sale.

```
def factorial(n, nivel):
    sangria = "    " * nivel
    print(sangria + "entra factorial(" + str(n) + ")")
    if n == 0:
        resultado = 1
    else:
        resultado = n * factorial(n - 1, nivel + 1)
    print(sangria + "sale factorial(" + str(n) + ") y devuelve " + str(resultado))
    return resultado

factorial(5, 0)
```

```
entra factorial(5)
    entra factorial(4)
        entra factorial(3)
            entra factorial(2)
                entra factorial(1)
                    entra factorial(0)
                    sale factorial(0) y devuelve 1
                sale factorial(1) y devuelve 1
            sale factorial(2) y devuelve 2
        sale factorial(3) y devuelve 6
    sale factorial(4) y devuelve 24
sale factorial(5) y devuelve 120
```

La salida tiene forma de punta de flecha: entra de arriba hacia la derecha y sale de vuelta hacia la izquierda. La llamada que entró primero es la última que sale.

> **Laboratorio interactivo: Pila de llamadas recursiva: sigue el factorial de 5 y mira cómo se apilan y desapilan las llamadas**
>
> Pulsa «Ejecutar paso a paso» y avanza con «Siguiente». La torre de la derecha (debajo, en el teléfono) muestra las llamadas abiertas, con la más nueva arriba: cada una tiene su propia `n` y espera la respuesta de la de arriba. Al llegar a `factorial(0)`, mira cómo empiezan a salir con su valor de retorno. Puedes cambiar el 5 por otro número con «Editar el código» y volver a ejecutar.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-lab-1

### Práctica (en la terminal): Corre el factorial con traza en tu computadora

Necesitas Python 3.11 o más nuevo y el proyecto `caja-tienda` descomprimido (descárgalo de [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)). Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py cap11_recursion/01_factorial.py
py cap11_recursion/02_factorial_con_traza.py

# macOS y Linux
python3 cap11_recursion/01_factorial.py
python3 cap11_recursion/02_factorial_con_traza.py
```

1. Corre el primero y comprueba los dos resultados: 120 y 40320.
2. Corre el segundo y cuenta las líneas que empiezan con «entra» y las que empiezan con «sale».
3. Abre `02_factorial_con_traza.py` en tu editor, cambia la última línea por `factorial(3, 0)`, guarda y vuelve a correrlo.

**Qué observar:** hay tantas líneas «entra» como «sale», seis de cada una para `factorial(5)` y cuatro para `factorial(3)`: cada llamada que se abre se cierra. La sangría más profunda es la del caso base, `factorial(0)`, que es el único que sale justo después de entrar, sin llamar a nadie. Los valores de retorno aparecen en el orden inverso al de las entradas.

## La recursión sin caso base y el desbordamiento de la pila

¿Qué pasa si se olvida el caso base? Quita las dos primeras líneas del cuerpo del factorial y queda esto:

```
def factorial(n):
    return n * factorial(n - 1)      # falta el caso base: nunca deja de llamarse

print(factorial(5))
```

`factorial(5)` llama a `factorial(4)`, que llama a `factorial(3)`… y al llegar a `factorial(0)` no hay nada que lo detenga: llama a `factorial(-1)`, a `factorial(-2)`, y así para siempre. Ninguna llamada termina, porque todas esperan a la siguiente. Cada una deja su marco en la pila, y la pila crece.

> **Imagínalo así.** Es como apilar platos sucios sin lavar ninguno. Cada plato nuevo va encima del anterior, y ninguno sale porque todos esperan que alguien lave el de arriba. Tarde o temprano la pila toca el techo y alguien tiene que decir «basta».

La memoria de una computadora es grande, pero no infinita, y la parte reservada para la pila de llamadas es bastante más chica que el resto. Cuando un programa intenta apilar más marcos de los que caben, ocurre un **desbordamiento de pila** (*stack overflow*), el error que le da nombre al conocido sitio de preguntas y respuestas para programadores. Para no llegar a romper la memoria, Python cuenta los marcos y se detiene antes, al llegar a un **límite de recursión** (*recursion limit*). En una instalación normal ese límite es 1000: lo puedes consultar con `sys.getrecursionlimit()`, y el programa `05_sin_caso_base.py` lo imprime antes de fallar. Al llegar al límite, Python detiene el programa con un `RecursionError`:

```
Límite de la pila de Python: 1000
Traceback (most recent call last):
  File "…\cap11_recursion\05_sin_caso_base.py", line 12, in <module>
    print(factorial(5))
          ~~~~~~~~~^^^
  File "…\cap11_recursion\05_sin_caso_base.py", line 9, in factorial
    return n * factorial(n - 1)      # falta el caso base: nunca deja de llamarse
               ~~~~~~~~~^^^^^^^
  File "…\cap11_recursion\05_sin_caso_base.py", line 9, in factorial
    return n * factorial(n - 1)      # falta el caso base: nunca deja de llamarse
               ~~~~~~~~~^^^^^^^
  File "…\cap11_recursion\05_sin_caso_base.py", line 9, in factorial
    return n * factorial(n - 1)      # falta el caso base: nunca deja de llamarse
               ~~~~~~~~~^^^^^^^
  [Previous line repeated 996 more times]
RecursionError: maximum recursion depth exceeded
```

(La ruta del archivo está acortada con `…`; en tu terminal aparece completa.) Cómo se lee un mensaje así, línea por línea, es el tema del capítulo 12. Por ahora basta la última línea, *maximum recursion depth exceeded*, «se superó la profundidad máxima de recursión», y la penúltima: Python no repite la misma línea mil veces, sino que avisa que se repitió 996 veces más. Las tres que muestra, más esas 996, son las 999 llamadas a `factorial` que cupieron; con el marco del programa, suman los 1000 del límite.

El caso base que falta no es la única forma de llegar aquí. También pasa cuando el caso base existe, pero el dato no lo alcanza nunca. El factorial correcto, el que pregunta `if n == 0`, se desborda igual si alguien le pide `factorial(-1)`: restar 1 a un número negativo nunca da 0. Y `factorial(2.5)` pasa por 1.5, 0.5 y -0.5 sin tocar el 0. Es la tercera parte de la regla de oro: el caso base se tiene que alcanzar siempre para los datos que la función acepta. En el capítulo 12 vas a ver cómo rechazar un dato así antes de empezar.

El límite se puede subir con `sys.setrecursionlimit()`, pero la documentación de Python advierte que se haga con cuidado: el máximo posible depende de la plataforma, y un límite demasiado alto puede hacer que Python mismo se cierre de golpe. Casi siempre, la solución no es un límite más alto, sino un caso base que funcione o un bucle.

*Diagrama: **La pila que crece hasta el límite.** A la izquierda, una pila de marcos con un caso base: sube hasta `factorial(0)` y vuelve a bajar, sin acercarse a una línea roja horizontal marcada «límite: 1000 marcos». A la derecha, la misma función sin caso base: los marcos siguen de largo por `factorial(0)`, `factorial(-1)`, `factorial(-2)`… hasta tocar la línea roja, donde aparece el recuadro `RecursionError: maximum recursion depth exceeded`. Abajo, cómo lo dice cada lenguaje: Python, `RecursionError`; JavaScript, `RangeError: Maximum call stack size exceeded`; Go, `fatal error: stack overflow`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-diagrama-4))

> **Laboratorio interactivo: Quita el caso base: mira crecer la pila hasta que el programa falla**
>
> Elige la versión con caso base o sin él y un tamaño de pila, y pulsa «Ejecutar». Después mueve el deslizador de pasos o usa los botones para recorrer la ejecución: la torre muestra las llamadas abiertas y la barra, cuánto de la pila está ocupado. Para que la torre quepa en la pantalla, el laboratorio baja el límite de Python de 1000 a 30, 60 o 100. Con caso base, la pila sube y baja; sin él, sube hasta el límite y el programa se detiene con el mismo `RecursionError`.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-lab-2

### Práctica (en la terminal): Desborda la pila a propósito y mira el límite

Con el proyecto `caja-tienda`, corre el factorial sin caso base. Falla a propósito: no rompe nada, Python lo detiene solo.

```
# Windows
py cap11_recursion/05_sin_caso_base.py

# macOS y Linux
python3 cap11_recursion/05_sin_caso_base.py
```

1. Lee la primera línea que imprime, antes del error.
2. Baja hasta el final del mensaje y lee las dos últimas líneas.
3. Abre el archivo en tu editor y, antes del `return`, agrega las dos líneas del caso base: `if n == 0:` y, debajo y con cuatro espacios más de sangría, `return 1`. Guarda y vuelve a correrlo.

**Qué observar:** la primera línea dice que el límite es 1000. El error termina con `[Previous line repeated 996 more times]` y `RecursionError: maximum recursion depth exceeded`: Python no muestra mil veces la misma línea, sino que las resume. Con el caso base de vuelta, el programa imprime 120 después del límite. La única diferencia entre un programa que se desborda y uno que funciona son esas dos líneas.

### En otros lenguajes

Todos los lenguajes tienen una pila de tamaño limitado, y todos se quejan cuando se llena, cada uno a su manera. Corrimos el mismo factorial sin caso base en los tres:

- **JavaScript**, en Node, lanza un error que el programa puede atrapar: `RangeError: Maximum call stack size exceeded`.
- **Go** deja crecer la pila mucho más (en esta máquina, hasta un límite de 1000 millones de bytes, un gigabyte), y al final detiene el programa entero con `fatal error: stack overflow`.
- **Python**, como viste, cuenta llamadas en lugar de bytes y se detiene a las 1000, con `RecursionError`.

## Recursión frente a bucle: el mismo problema de las dos formas

La suma de las ventas ya la sabías hacer con un bucle. Pon las dos versiones una al lado de la otra:

```
def suma_con_bucle(ventas):
    total = 0
    for venta in ventas:
        total = total + venta
    return total

def suma_recursiva(ventas):
    if len(ventas) == 0:
        return 0
    return ventas[0] + suma_recursiva(ventas[1:])
```

Las dos dan 55,15 USD con las ventas del día. Y las piezas se corresponden: el valor inicial del acumulador (`total = 0`) es el caso base (la lista vacía devuelve 0); la vuelta del bucle (`total + venta`) es el caso recursivo (`ventas[0] + …`); y la condición que hace terminar al bucle, que se acaben las ventas, es la misma que hace llegar al caso base.

> **Imagínalo así.** Son dos formas de contar las monedas de un frasco. Con el bucle, Amparo saca una moneda a la vez y suma en voz alta: 12,50, 16,25, 24,45… Con la recursión, se lo pasa a otra persona: «cuéntame el frasco sin esta moneda, y después le sumo la mía». Las dos llegan al mismo número. La primera solo necesita a Amparo; la segunda necesita tantas personas como monedas.

Esa última frase de la analogía es la diferencia práctica. El bucle usa siempre un solo marco, tenga la lista seis ventas o seis mil. La recursión usa un marco por elemento. Por eso, en Python, un problema que necesita muchos niveles conviene escribirlo con un bucle. El programa `06_recursion_frente_a_bucle.py` lo mide con un mes muy movido, 3000 ventas de 1 USD:

```
Con bucle: 55.15
Con recursión: 55.15
3000 ventas con bucle: 3000.0
Traceback (most recent call last):
  …
RecursionError: maximum recursion depth exceeded
```

El bucle suma las 3000 sin problema; la recursión necesita 3001 marcos (uno por venta y otro para la lista vacía) y choca con el límite de 1000. Además, cada `ventas[1:]` copia la lista, así que la versión recursiva también trabaja de más. Algunos lenguajes, sobre todo los funcionales, saben convertir cierto tipo de recursión en un bucle por dentro; Python, a propósito, no lo hace.

*Diagrama: **El mismo problema de las dos formas.** Dos columnas. A la izquierda, el bucle: un solo marco con `total` y `venta`, y una flecha circular que vuelve seis veces, mientras `total` crece de 12,50 a 55,15. A la derecha, la recursión: siete marcos apilados, desde `suma([12.50, …])` con seis ventas hasta `suma([])`, y las sumas que suben al desapilar. Abajo, una tabla con tres filas que las comparan: dónde queda el valor inicial (`total = 0` frente al caso base), dónde se repite (la vuelta frente a la llamada) y cuántos marcos usa (1 frente a uno por venta, más uno).* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html#11-diagrama-5))

¿Entonces para qué sirve la recursión? Para los problemas que tienen forma de muñecas rusas: cosas que contienen cosas del mismo tipo. Una carpeta tiene archivos y otras carpetas, que a su vez tienen archivos y carpetas. Un menú tiene opciones y submenús. Una página web es un árbol de elementos dentro de elementos, como se ve en [«Páginas web»](https://aaramirez.github.io/paginas-web/03-html-semantico.html). Para recorrer esas estructuras, la función recursiva es corta y se lee como la descripción del problema («cuenta los archivos de esta carpeta y súmale los de cada subcarpeta»). Hacer lo mismo con un bucle obliga a llevar a mano una lista de lo que falta visitar, que es justamente una pila. Todo lo que se hace con recursión se puede hacer con un bucle y una pila propia; la pregunta es cuál de las dos versiones se entiende mejor.

Una guía práctica para empezar:

- Si el problema es «repite esto para cada elemento» o «hasta que pase algo», usa un bucle.
- Si el problema es «esto está hecho de versiones más chicas de sí mismo», piensa primero en recursión, y escribe el caso base antes que nada.
- Si la recursión podría bajar miles de niveles, pásala a bucle.

### Práctica (en la terminal): El mismo problema de las dos formas, y el mes muy movido

Con el proyecto `caja-tienda`, corre la comparación. La última línea falla a propósito.

```
# Windows
py cap11_recursion/06_recursion_frente_a_bucle.py

# macOS y Linux
python3 cap11_recursion/06_recursion_frente_a_bucle.py
```

1. Compara las dos primeras líneas: la suma con bucle y la recursiva.
2. Mira qué línea se imprime antes del error y cuál no llega a imprimirse.
3. Abre el archivo y cambia `3000` por `900` en la línea de `muchas`. Guarda y vuelve a correrlo.

**Qué observar:** con las ventas del día, las dos versiones dan 55.15. Con 3000 ventas, el bucle imprime `3000.0` y la recursión termina en `RecursionError`, porque necesita más marcos que el límite de 1000. Con 900 ventas caben en la pila, y las dos versiones imprimen `900.0`. El límite no depende de cuánto valen las ventas, sino de cuántas son: es la cantidad de llamadas abiertas al mismo tiempo.

## Divide y vencerás y recursión avanzada están en Algoritmos y estructuras de datos

Los ejemplos de este capítulo achican el problema de a un paso: `n` pasa a `n - 1`, la lista pierde un elemento. La recursión se vuelve poderosa de verdad cuando el problema se parte **por la mitad**: buscar un producto en una lista ordenada mirando primero el del medio, u ordenar las ventas partiéndolas en dos mitades, ordenando cada una y juntándolas. Esa estrategia se llama **divide y vencerás** (*divide and conquer*), y de ella salen los ordenamientos rápidos que reemplazan a la selección del capítulo 10. También quedan para después las funciones que se llaman varias veces a sí mismas, como la sucesión de Fibonacci, la memoización para que no repitan trabajo y la búsqueda con vuelta atrás. Todo eso, con su análisis de cuánto cuesta, está en [«Algoritmos y estructuras de datos»](https://aaramirez.github.io/algoritmos/temario.html).

> **En la práctica.** **Dónde vive la recursión hoy.** Aunque en el trabajo diario se escriben más bucles que funciones recursivas, la recursión está debajo de muchas herramientas que se usan todos los días. Las estructuras que tienen cosas dentro de cosas del mismo tipo, como las carpetas de un disco, los comentarios con respuestas a respuestas en un foro o los datos en formato JSON (objetos que contienen otros objetos), se recorren naturalmente con una función recursiva. Los compiladores e intérpretes, como el de Python, leen expresiones anidadas como `(2 + 3) * (4 - 1)` con funciones que se llaman a sí mismas para cada paréntesis. Y cuando un programa en producción falla con un desbordamiento de pila, casi siempre la causa es la de este capítulo: un caso base que un dato inesperado nunca alcanza.

## Lo que te llevas

**Confiar en que la llamada más pequeña funciona y ocuparse solo del paso actual.** Una función recursiva se llama a sí misma con un problema más chico del mismo tipo, como las muñecas rusas o la escalera. Tiene siempre dos partes: el caso base, que se responde sin llamar a nadie, y el caso recursivo, que hace un paso y le pasa el resto a la misma función. La regla de oro: hay caso base, cada llamada se acerca a él y siempre se alcanza. El factorial, la potencia y la suma de una lista son los tres ejemplos clásicos, y los tres caben en la caja de Amparo: 120 formas de ordenar cinco productos, 256 canastas posibles y 55,15 USD de ventas. Cada llamada tiene su propio marco en la pila de llamadas, con sus propias variables: los marcos se apilan al bajar y se desapilan al subir, devolviendo cada uno su resultado. Sin caso base, o con uno que el dato nunca alcanza, la pila crece hasta el límite (1000 en Python) y el programa termina con `RecursionError`. Todo lo recursivo se puede escribir con un bucle; el bucle usa un solo marco, y la recursión se lee mejor cuando el problema tiene cosas dentro de cosas. En el capítulo siguiente aprendes a leer completo un mensaje de error como el del desbordamiento, de abajo hacia arriba.

## Pruébate

### Pruébate

- **¿Cuáles son las dos partes de toda función recursiva y qué hace cada una?**
  Respuesta: El caso base, que es el problema tan pequeño que se responde sin llamar a nadie, y el caso recursivo, que hace una parte del trabajo y le pasa el resto a la misma función con un dato más chico.
- **¿Por qué `factorial(5)` vale 120 y qué tiene que ver con el estante de Amparo?**
  Respuesta: Porque 5! = 5 × 4 × 3 × 2 × 1 = 120. Son las formas de ordenar cinco productos: 5 opciones para el primer lugar, por las formas de ordenar los 4 que quedan.
- **Cuando se ejecuta `factorial(5)`, ¿cuántos marcos de `factorial` llega a haber en la pila al mismo tiempo, y cuál devuelve primero?**
  Respuesta: Seis, de `factorial(5)` a `factorial(0)`. Devuelve primero `factorial(0)`, el caso base, y el último en devolver es `factorial(5)`, el primero que entró.
- **El factorial correcto, con `if n == 0`, ¿qué hace con `factorial(-1)`?**
  Respuesta: Se desborda: restar 1 a un número negativo nunca llega a 0, así que el caso base no se alcanza y la pila crece hasta el límite, con `RecursionError`.
- **¿Por qué la suma recursiva de 3000 ventas falla y la del bucle no?**
  Respuesta: Porque la recursión abre un marco por venta, y 3001 marcos superan el límite de 1000 de Python. El bucle usa un solo marco, sin importar cuántas ventas haya.
- **En la suma con bucle y en la recursiva, ¿qué pieza de una corresponde al caso base de la otra?**
  Respuesta: El valor inicial del acumulador, `total = 0`, corresponde al caso base, la lista vacía que devuelve 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la recursión de cola (*tail recursion*) y por qué Python decidió no optimizarla?
   Pista: busca «tail recursion elimination Python Guido van Rossum».
2. ¿Qué diferencia hay entre la memoria de pila (*stack*) y el montón (*heap*) de un programa?
   Pista: busca «stack vs heap memoria programa».
3. ¿Qué es el problema de las torres de Hanói y por qué se resuelve en tres líneas con recursión?
   Pista: busca «torres de Hanói recursión».
4. ¿Qué es un fractal, como el copo de Koch, y qué tiene que ver con una función que se llama a sí misma?
   Pista: busca «copo de nieve de Koch recursión».
5. ¿Qué es la memoización y por qué hace tanto más rápido el Fibonacci recursivo?
   Pista: busca «memoización Fibonacci functools.cache».

## Para saber más

### Para saber más

- [Recursión en el glosario de MDN](https://developer.mozilla.org/es/docs/Glossary/Recursion) · definición breve con ejemplos en JavaScript, en español
- [sys.setrecursionlimit en la documentación de Python](https://docs.python.org/3/library/sys.html#sys.setrecursionlimit) · qué es el límite de recursión y por qué subirlo con cuidado, en inglés
- [Python Tutor](https://pythontutor.com/) · visualizador gratuito que dibuja los marcos de cada llamada paso a paso, sin cuenta
- [Demasiada recursión en MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Errors/Too_much_recursion) · el error de desbordamiento de pila en JavaScript y cómo se corrige, en español
