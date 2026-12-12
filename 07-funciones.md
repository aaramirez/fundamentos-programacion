---
titulo: "Funciones: darle nombre a un paso"
curso: "Fundamentos de programación"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/07-funciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones: darle nombre a un paso

*Amparo cobra decenas de ventas al día y siempre hace lo mismo: mira si toca descuento, suma el impuesto y anota el total. En el programa, esos pasos estaban copiados una vez por venta. En este capítulo les das un nombre: una función es un bloque de código con nombre, que recibe datos, devuelve un resultado y se usa todas las veces que haga falta sin volver a escribirlo. Vas a ver cómo se define y se llama, cómo se comunican las partes de un programa, qué ve cada una y qué pasa en la memoria cuando una función llama a otra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/07-funciones.html.

## Definir y llamar una función

En el capítulo 5 la caja de Tienda Amparo aprendió a repetir con un bucle. Pero hay otra clase de repetición que un bucle no resuelve: los mismos pasos que aparecen en lugares distintos del programa. Cobrar una venta es uno de ellos. Amparo lo hace con cada clienta, y siempre igual: mira si la venta llega a 20 USD para darle el 5 % de descuento, le suma el 12 % de impuesto y anota el total.

> **Imagínalo así.** En un recetario de cocina, la receta del arroz con pollo no explica otra vez cómo se hace el sofrito: dice «prepara el sofrito (página 12)». El sofrito tiene su propia receta, con su nombre, escrita una sola vez, y cualquier plato del libro la puede usar. Una función es eso: unos pasos con nombre que el resto del programa usa sin repetirlos.

Una **función** (*function*) es un bloque de código con nombre. Tiene dos momentos. Primero se **define** (*define*): se escribe su nombre y sus pasos. Después se **llama** (*call*, también se dice *invocar*): se escribe su nombre con paréntesis, y en ese momento la computadora ejecuta sus pasos. Así se ve en Python:

```
def saludar():
    print("Bienvenida a Tienda Amparo")
    print("Hoy hay pan fresco")

print("Abre la caja")
saludar()
saludar()
print("Cierra la caja")
```

```
Abre la caja
Bienvenida a Tienda Amparo
Hoy hay pan fresco
Bienvenida a Tienda Amparo
Hoy hay pan fresco
Cierra la caja
```

La palabra `def` (de *define*) empieza la definición. Le siguen el nombre de la función, unos paréntesis y dos puntos. Las líneas de abajo, con cuatro espacios de **sangría** (*indentation*), son el **cuerpo** (*body*) de la función: sus pasos. Es la misma regla de los bloques del `if` y del `while` que viste en los capítulos 4 y 5: lo que está sangrado pertenece a lo de arriba.

Fíjate en el orden de la salida. Cuando Python lee el `def`, no imprime nada: solo aprende que existe una función llamada `saludar`. El programa empieza a hacer algo en `print("Abre la caja")`. Luego encuentra `saludar()`, salta al cuerpo de la función, ejecuta sus dos líneas y **vuelve** justo después de donde estaba. Lo hace dos veces, una por llamada, y sigue con «Cierra la caja». Definir es escribir la receta; llamar es cocinarla.

Las funciones más útiles no hacen siempre lo mismo: reciben un dato y devuelven un resultado. Esta calcula el total de una venta con su impuesto:

```
def con_impuesto(monto):
    impuesto = monto * 0.12
    return monto + impuesto

total = con_impuesto(20)
print(total)
```

```
22.4
```

Entre los paréntesis de la definición va `monto`: el dato que la función necesita para trabajar. La última línea del cuerpo empieza con `return`, que devuelve el resultado a quien llamó. Y en la llamada, `con_impuesto(20)`, el `20` es el dato concreto de esta vez. Las dos secciones que siguen explican cada pieza.

*Diagrama: **Las partes de una función.** Arriba, la definición de `con_impuesto`, con su cuerpo sangrado marcado por una llave. En medio, su primera línea desarmada en piezas de colores: `def` (define), el nombre, el parámetro entre paréntesis y los dos puntos que abren el cuerpo. Abajo, la llamada `total = con_impuesto(20)`. Sigue las dos flechas de la izquierda: la azul sube con el 20, que entra como `monto`; la verde baja desde `return` con 22.4, que se guarda en `total`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-1))

Un consejo que viene del capítulo 3: el nombre es la primera documentación. Una función hace algo, así que su nombre suele ser un verbo o decir qué entrega: `saludar`, `cobrar`, `con_impuesto`. En Python se escriben en minúsculas con guiones bajos entre palabras.

### En otros lenguajes

La misma función en JavaScript y en Go. Cambia la palabra que la define (`function`, `func`) y Go pide decir el tipo de cada dato (`float64` es un número real), pero las piezas son las mismas: nombre, parámetro, cuerpo y `return`.

```
function conImpuesto(monto) {
  return monto + monto * 0.12;
}
console.log(conImpuesto(20));   // 22.4
```

```
package main

import "fmt"

func conImpuesto(monto float64) float64 {
	return monto + monto*0.12
}

func main() {
	fmt.Println(conImpuesto(20)) // 22.4
}
```

## Parámetros y argumentos: cómo se comunican las partes de un programa

Una función no adivina con qué datos trabajar. Alguien se los tiene que dar en cada llamada, y para eso tiene casillas.

> **Imagínalo así.** Piensa en el formulario de pedido que Amparo le manda a su proveedor. El formulario impreso tiene casillas fijas: producto, cantidad, fecha de entrega. Cada semana llena las mismas casillas con datos distintos. Las casillas son los parámetros; lo que escribe en ellas cada vez son los argumentos.

Un **parámetro** (*parameter*) es un nombre que va entre los paréntesis de la definición: una casilla que la función usa como una variable. Un **argumento** (*argument*) es el valor concreto que se pone en esa casilla al llamarla. En `con_impuesto(20)`, `monto` es el parámetro y `20` es el argumento. Con más de un parámetro, se separan con comas:

```
def mostrar_venta(numero, monto, moneda="USD"):
    print("Venta", numero, "->", monto, moneda)

mostrar_venta(1, 12.50)
mostrar_venta(2, 3.75, "dólares")
mostrar_venta(monto=8.20, numero=3)
```

```
Venta 1 -> 12.5 USD
Venta 2 -> 3.75 dólares
Venta 3 -> 8.2 USD
```

Hay tres formas de llenar las casillas, y las tres aparecen en ese programa:

- **Por posición** (*positional arguments*): el primer argumento va al primer parámetro, el segundo al segundo. Es la forma más común, y la de las dos primeras llamadas.
- **Por nombre** (*keyword arguments*): se escribe el nombre del parámetro, un signo igual y el valor. Así el orden deja de importar, como en la tercera llamada, y la llamada se lee mejor cuando hay muchos datos.
- **Con un valor por omisión** (*default value*): `moneda="USD"` en la definición quiere decir «si no me dan la moneda, usa USD». Por eso la primera y la tercera llamada muestran USD aunque no lo escribieron, y la segunda muestra «dólares».

Fíjate en que Python imprime `12.5` y no `12.50`. Para la computadora son el mismo número; los dos decimales son una cuestión de formato, y la última sección del capítulo los resuelve con una función.

*Diagrama: **Parámetros y argumentos como un formulario.** Arriba, la definición de `mostrar_venta`. A la derecha, sus tres casillas en morado: `numero`, `monto` y `moneda`. Cada fila es una llamada: a la izquierda lo que escribe, a la derecha lo que recibe cada casilla, en verde. Las casillas punteadas son las que nadie llenó y toman su valor por omisión, `"USD"`. La tercera fila da los argumentos en otro orden, por nombre, y llegan igual a su casilla.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-2))

¿Qué pasa si faltan argumentos? Python no inventa el que falta: se detiene con un error que dice cuál es. Si llamas `mostrar_venta(4)`, la última línea del mensaje es:

```
TypeError: mostrar_venta() missing 1 required positional argument: 'monto'
```

Se lee así: a `mostrar_venta` le falta un argumento obligatorio, el de la casilla `monto`. `moneda` no se queja porque tiene valor por omisión. Leer mensajes de error completos es el tema del capítulo 12; por ahora basta con saber que la última línea suele decir lo importante.

Los parámetros son la puerta de entrada de una función. Una función bien hecha trabaja solo con lo que entra por ahí: así, para entenderla, basta con leer su definición, sin buscar en el resto del programa de dónde salen sus datos.

## Devolver un resultado frente a mostrarlo

Hay dos maneras de que una función entregue lo que calculó, y confundirlas es uno de los tropiezos más comunes de quien empieza.

> **Imagínalo así.** Le pides a alguien que sume la cuenta. Puede decirla en voz alta, «son tres dólares», y tú la oyes, pero no te queda nada en la mano. O puede anotarla en un papelito y dártelo: con ese papel puedes seguir sumando, guardarlo o pasárselo a otro. Mostrar es decirlo en voz alta; devolver es entregar el papel.

`print` **muestra** un valor: lo escribe en la pantalla para que lo lea una persona. `return` **devuelve** un valor (*return value*, valor de retorno): se lo entrega a la parte del programa que llamó a la función, que lo puede guardar en una variable y seguir usándolo. Este programa los pone lado a lado:

```
def impuesto_mostrado(monto):
    print(monto * 0.12)

def impuesto(monto):
    return monto * 0.12

a = impuesto_mostrado(25.00)
b = impuesto(25.00)
print("a vale", a)
print("b vale", b)
print("b más 25 =", b + 25.00)
```

```
3.0
a vale None
b vale 3.0
b más 25 = 28.0
```

La primera línea de la salida, `3.0`, la escribió `impuesto_mostrado` por dentro. Pero a la variable `a` no le llegó nada. Cuando una función termina sin `return`, Python devuelve igual un valor especial, **`None`** (*None*, «ninguno»), que significa «nada». Por eso `a vale None`. Si intentaras `a + 25.00`, el programa se detendría con un error, porque no se le puede sumar un número a la nada. En cambio, `b` tiene el 3.0 y se puede seguir calculando con él.

*Diagrama: **Mostrar frente a devolver.** A la izquierda, `print`: el 3.0 sale hacia la pantalla y la flecha naranja punteada muestra que a la variable `a` no le llega nada, solo `None`. A la derecha, `return`: la flecha verde trae el 3.0 de vuelta hasta `b`, que sigue en el cálculo `b + 25.00`. Abajo, la regla: `print` es para la persona; `return`, para el programa.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-3))

Dos detalles más de `return`. Primero, termina la función en el acto: si hay líneas debajo de un `return` que se ejecutó, nunca corren. Segundo, una función puede tener varios `return`, por ejemplo uno en cada rama de un `if`, y la que se ejecute primero decide el resultado.

¿Cuándo usar cada uno? La regla práctica: las funciones que **calculan** devuelven, y solo unas pocas funciones, en el borde del programa, **muestran**. Una función que devuelve sirve para todo: para mostrar el resultado, para guardarlo, para compararlo o para pasárselo a otra función. Una que solo muestra sirve para una sola cosa.

### Práctica (en el navegador): Mira volver el valor en Python Tutor

Python Tutor (pythontutor.com) es un sitio gratuito y sin registro que dibuja la ejecución de un programa paso a paso. Vas a ver con tus ojos qué recibe cada variable.

1. Abre [pythontutor.com/python-compiler.html](https://pythontutor.com/python-compiler.html) y elige Python 3 en el menú del lenguaje, si no está elegido.
2. Borra el ejemplo y pega el programa de `impuesto_mostrado` y `impuesto` de esta sección.
3. Pulsa **Visualize Execution** y avanza con **Next**.
4. Cuando la flecha entre en `impuesto_mostrado`, mira el recuadro que aparece a la derecha, con el nombre de la función. Avanza hasta que diga **Return value**.
5. Haz lo mismo con `impuesto` y compara el valor de retorno de las dos.

**Qué observar:** cada llamada abre un recuadro propio, con su `monto`. El de `impuesto_mostrado` termina con `Return value: None`, aunque el 3.0 ya salió en la salida de abajo; el de `impuesto` termina con `Return value: 3.0`. Después, en el recuadro del programa (*Global frame*), `a` aparece con `None` y `b` con `3.0`. El sitio puede cambiar el aspecto de sus botones, pero siempre muestra los recuadros y el valor de retorno.

## Variables locales y globales: qué ve cada parte

En Python Tutor viste que cada llamada abre su propio recuadro. Ese recuadro tiene sus propias variables, y lo que pasa adentro se queda adentro.

> **Imagínalo así.** Amparo hace las cuentas difíciles en una hoja suelta: anota el descuento, el impuesto, tacha, corrige. Cuando tiene el resultado, lo pasa al cuaderno y tira la hoja. La hoja suelta es de esa cuenta y de nadie más. En cambio, el letrero de la pared con el horario de la tienda lo ve todo el mundo. Las variables locales son la hoja suelta; las globales, el letrero.

Una **variable local** (*local variable*) es una que se crea dentro de una función: un parámetro, o una variable a la que se le asigna un valor en el cuerpo. Existe solo mientras la función está corriendo y solo se ve desde adentro. Una **variable global** (*global variable*) es una que se crea fuera de toda función, en el programa principal, y se puede leer desde cualquier parte. La zona del programa donde un nombre se puede usar se llama su **alcance** (*scope*).

```
IMPUESTO = 0.12

def con_impuesto(monto):
    impuesto = monto * IMPUESTO
    return monto + impuesto

print(con_impuesto(10.00))
print(impuesto)
```

```
11.2
Traceback (most recent call last):
  ...
NameError: name 'impuesto' is not defined
```

`IMPUESTO` es global: la función la lee sin problema. `monto` e `impuesto` son locales. Cuando `con_impuesto` termina, desaparecen, y por eso la última línea falla: afuera, el nombre `impuesto` no existe. Es una protección, no una molestia. Puedes llamar `total` a una variable dentro de diez funciones distintas y ninguna pisa a las otras.

Para lograrlo, cada llamada recibe un **marco** (*frame*): un espacio en la memoria con sus variables locales. Los marcos se apilan como platos en la **pila de llamadas** (*call stack*). Cuando el programa llama a una función, su marco se pone arriba; cuando la función termina, su marco se quita, y el de abajo sigue donde se había quedado. El marco de arriba es siempre el de la función que está trabajando.

*Diagrama: **La pila de llamadas de `cobrar(25.00)`, en siete momentos.** Cada columna es un instante, de izquierda a derecha, y los marcos se apilan de abajo hacia arriba. El marco de color es el que acaba de cambiar. En el momento 3, `cobrar` espera mientras trabaja `con_descuento`; en el 4, ese marco ya salió y solo quedó su resultado, 23.75, guardado en `neto`. En el 7 queda solo el programa, con `total = 26.6`. Ninguna variable local sobrevive a su marco.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-4))

El laboratorio ejecuta ese mismo programa paso a paso. Fíjate en tres cosas: cuántos marcos hay en cada paso, qué variables tiene cada uno y qué pasa con ellas cuando una función devuelve su valor.

> **Laboratorio interactivo: La pila de llamadas: sigue una función que llama a otra y mira cómo entran y salen los marcos con sus variables**
>
> El programa cobra una venta de 25,00 USD: `cobrar` llama a `con_descuento` y después a `con_impuesto`. Avanza con «Siguiente» y mira crecer y bajar la pila, de uno a tres marcos y de vuelta a uno. La lectura dice en cada paso quién trabaja y qué variables ve. Después edita el código, cambia la venta por `12.50` y compara: sin descuento, `con_descuento` devuelve el mismo monto que recibió.
>
> Cada recuadro con nombre es un **marco**: una llamada en curso, con sus variables. Abajo, la misma pila dibujada como una torre.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-lab-1

¿Y si una función quiere **cambiar** una variable global? Aquí hay una trampa. Este programa intenta llevar el total del día en una global:

```
total_del_dia = 0

def registrar(monto):
    total_del_dia = total_del_dia + monto

registrar(12.50)
```

```
UnboundLocalError: cannot access local variable 'total_del_dia' where it is not associated with a value
```

Como la función le **asigna** un valor a `total_del_dia`, Python decide que es una variable local, una hoja suelta nueva. Y en esa hoja todavía no hay nada que sumar. Python tiene una palabra, `global`, para decir «esta asignación es al letrero de la pared», pero la costumbre es evitarla: una función que cambia variables globales es difícil de seguir, porque para entenderla hay que leer todo el programa. Lo limpio es que el dato entre por un parámetro y salga por `return`:

```
def registrar(total, monto):
    return total + monto

total_del_dia = 0
total_del_dia = registrar(total_del_dia, 12.50)
total_del_dia = registrar(total_del_dia, 3.75)
print(total_del_dia)
```

```
16.25
```

Las globales sí son buena idea para los datos fijos que todo el programa comparte, como `IMPUESTO`. Por costumbre se escriben en mayúsculas, para avisar que nadie debería cambiarlas. Se llaman **constantes** (*constants*), aunque Python no impide modificarlas.

## Paso por valor y paso por referencia, y qué hace cada lenguaje

Cuando le pasas una variable a una función, ¿la función recibe la variable o solo su valor? Parece una pregunta de abogado, pero decide si una función puede cambiar lo que tú tenías. Y cada lenguaje responde a su manera.

> **Imagínalo así.** Si le das a alguien una fotocopia de tu factura, puede rayarla todo lo que quiera: tu original queda intacto. Si en cambio le das la llave de tu casa, lo que mueva adentro lo vas a encontrar movido cuando vuelvas. La fotocopia es pasar el valor; la llave es pasar una referencia.

En el **paso por valor** (*pass by value*), la función recibe una copia del dato: su parámetro es una caja nueva con el mismo contenido. En el **paso por referencia** (*pass by reference*), recibe un acceso a la misma caja de quien la llamó: si cambia su contenido, el cambio se ve afuera.

En Python, con números y textos, el resultado práctico es el del paso por valor:

```
def subir_precio(precio):
    precio = precio * 1.10
    return precio

pan = 0.25
nuevo = subir_precio(pan)
print("pan sigue valiendo", pan)
print("el precio nuevo es", nuevo)
```

```
pan sigue valiendo 0.25
el precio nuevo es 0.275
```

La explicación exacta es un poco más fina, y la da el tutorial oficial de Python: los argumentos se pasan «por valor», pero ese valor es siempre una **referencia a un objeto** (*object reference*), no el objeto. Dicho con una imagen: en Python las variables son etiquetas atadas a valores. Al llamar `subir_precio(pan)`, la etiqueta `precio` se ata al mismo 0.25 que `pan`. Cuando la función hace `precio = precio * 1.10`, no cambia el 0.25: desata la etiqueta `precio` y la ata a un valor nuevo, 0.275. La etiqueta `pan` sigue donde estaba.

La diferencia se nota con los datos que se pueden modificar por dentro, como las listas que verás en el capítulo 9. Si una función recibe una lista y le agrega un elemento, quien la llamó ve la lista con el elemento nuevo, porque las dos etiquetas están atadas a la misma lista. Por ahora basta con la regla de la sección anterior: si una función tiene que producir un valor nuevo, que lo devuelva con `return`.

*Diagrama: **Tres formas de pasar un argumento.** A la izquierda, la copia del valor de Go y C: dos cajas separadas, y cambiar `precio` no toca `pan`. En el centro, Python: dos etiquetas atadas al mismo 0.25; la asignación ata `precio` a un 0.275 nuevo y `pan` sigue en 0.25. A la derecha, dos nombres que apuntan a una misma colección: lo que se le agrega por un nombre se ve por el otro. Abajo, lo que vale en los tres casos para números y textos.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-5))

Otros lenguajes lo dicen así:

- **Go**: su documentación oficial lo resume en una frase, «todo en Go se pasa por valor». Si una función tiene que cambiar la variable de quien la llama, recibe un **puntero** (*pointer*): la dirección de esa variable en la memoria, que se escribe con `&`.
- **JavaScript**: los números y los textos se comportan como copias. Los objetos (los registros y las listas de JavaScript) se pasan como en Python: la función recibe una referencia al mismo objeto y puede cambiar su contenido.
- **C++** tiene paso por referencia de verdad: con un `&` en el parámetro, la función recibe la variable misma, y asignarle un valor cambia la de afuera.

### En otros lenguajes

La misma prueba en JavaScript y en Go. En los dos, `pan` sigue valiendo 0.25 después de llamar a la función. En Go, la segunda función recibe un puntero (`*float64`) y la llamada le pasa la dirección de `pan` con `&pan`: esa sí la cambia.

```
function subirPrecio(precio) {
  precio = precio * 1.10;
  return precio;
}
let pan = 0.25;
let nuevo = subirPrecio(pan);
console.log(pan, nuevo);   // 0.25 0.275
```

```
func subirConPuntero(precio *float64) {
	*precio = *precio * 1.10
}

// en main:
pan := 0.25
subirConPuntero(&pan)
fmt.Println(pan) // 0.275
```

## Funciones que ya trae el lenguaje y funciones propias

Llevas seis capítulos llamando funciones sin saberlo. `print`, `input` y `float` son funciones: tienen nombre, reciben argumentos entre paréntesis y, salvo `print`, devuelven un valor.

> **Imagínalo así.** Una cocina nueva ya trae horno, licuadora y cuchillos: no los fabricas tú. Pero la salsa de la casa, esa que solo se hace en tu cocina, la inventas tú y le pones nombre. Un lenguaje es igual: trae herramientas listas y te deja hacer las tuyas.

Las **funciones integradas** (*built-in functions*) vienen con el lenguaje y se usan sin hacer nada. Además, Python trae una **biblioteca estándar** (*standard library*): cientos de funciones más, agrupadas en **módulos** (*modules*) por tema, que se piden con `import`. Las que defines tú con `def` son **funciones propias** (*user-defined functions*). Se llaman igual, con su nombre y paréntesis, y para quien las usa no hay diferencia.

```
import math

print(round(9.191666, 2))         # redondea a 2 decimales
print(max(12.50, 25.00, 3.75))    # el mayor de los argumentos
print(min(12.50, 25.00, 3.75))    # el menor
print(abs(-3.75))                 # el valor absoluto
print(len("Tienda Amparo"))       # cuántos caracteres tiene
print(float("8.20") + 1)          # convierte texto en número
print(type(25.00))                # el tipo de un valor
print(math.ceil(9.19))            # redondea hacia arriba
```

```
9.19
25.0
3.75
3.75
13
9.2
<class 'float'>
10
```

`round(9.191666, 2)` da 9.19: es el promedio de las ventas del día de ejemplo, redondeado como lo escribe la ficha de la tienda. `max` y `min` encuentran la mayor y la menor de varias ventas en una línea, sin escribir el `if` del capítulo 5. Y `math.ceil` viene del módulo `math`: la primera línea, `import math`, lo pide, y después cada función del módulo se llama con el nombre del módulo, un punto y el de la función.

Antes de escribir una función, conviene preguntarse si ya existe. La lista completa de las integradas está en la documentación oficial de Python, en español, y cada lenguaje tiene la suya: JavaScript trae `Math.max` y `Math.round`; Go, `math.Max` y `fmt.Println`. Una función que ya trae el lenguaje está probada por millones de programas; la tuya, todavía no.

Un cuidado: los nombres de las funciones integradas no están reservados. Si llamas `max` a una variable, la función desaparece de tu vista:

```
max = 25.00
print(max(12.50, 3.75))
```

```
TypeError: 'float' object is not callable
```

El mensaje dice que un número real (*float*) no se puede llamar como función. Pasó porque la etiqueta `max` ahora está atada a 25.00. No uses como nombres de variables `max`, `min`, `sum`, `len`, `list`, `type` ni `input`.

## Reutilizar: escribir una vez, llamar muchas

Ya tienes todas las piezas. Falta usarlas en la caja de Amparo, donde los mismos pasos estaban copiados una vez por venta.

> **Imagínalo así.** Amparo tiene un sello de goma con el nombre de la tienda. Antes lo escribía a mano en cada bolsa de papel; ahora lo estampa. Si un día cambia la dirección, encarga un sello nuevo y todas las bolsas que vienen salen bien. Copiar a mano es repetir el código; el sello es la función.

Este es el programa que cobra tres ventas, sin funciones. La regla del descuento, `if venta >= 20` con su `0.05`, está escrita tres veces:

```
venta1 = 12.50
if venta1 >= 20:
    venta1 = venta1 - venta1 * 0.05
total1 = venta1 + venta1 * 0.12

venta2 = 25.00
if venta2 >= 20:
    venta2 = venta2 - venta2 * 0.05
total2 = venta2 + venta2 * 0.12

# … venta3 = 3.75, igual …
print(f"Venta 1: {total1:.2f} USD")
```

La `f` antes de las comillas y el `{total1:.2f}` meten el valor de `total1` en el texto con dos decimales: es la cadena formateada del capítulo 3. El programa completo imprime `Venta 1: 14.00 USD`, `Venta 2: 26.60 USD`, `Venta 3: 4.20 USD` y `Total a cobrar: 44.80 USD`. La venta de 25,00 USD llega a 20, así que baja a 23,75 con el descuento y sube a 26,60 con el impuesto, que se calcula sobre el monto ya descontado.

Copiar y pegar funciona hasta el día en que cambia la regla. Si Amparo decide dar 10 % en lugar de 5 %, hay que encontrar y cambiar los tres `0.05`, y basta con olvidar uno para que una venta salga mal sin que nadie lo note. Los programadores tienen un principio para esto, **DRY** (*Don't Repeat Yourself*, «no te repitas»): cada regla debe estar escrita en un solo lugar. Cambiar la forma del código sin cambiar lo que hace se llama **refactorizar** (*refactoring*). La versión refactorizada usa tres funciones:

```
def con_descuento(monto):
    if monto >= 20:
        monto = monto - monto * 0.05
    return monto

def con_impuesto(monto):
    return monto + monto * 0.12

def formatear(monto):
    return f"{monto:.2f} USD"

total1 = con_impuesto(con_descuento(12.50))
total2 = con_impuesto(con_descuento(25.00))
total3 = con_impuesto(con_descuento(3.75))
print("Venta 1:", formatear(total1))
```

Las dos versiones imprimen exactamente lo mismo, letra por letra. La línea `con_impuesto(con_descuento(12.50))` se lee de adentro hacia afuera: primero se calcula `con_descuento(12.50)`, y su resultado entra como argumento de `con_impuesto`. Así se encadenan funciones que devuelven valores, algo imposible con funciones que solo muestran.

¿Se ahorraron muchas líneas? No tantas: 16 antes, 15 después, sin contar comentarios ni líneas en blanco. La ganancia de verdad es otra. Cada venta nueva cuesta una línea en lugar de cuatro, la regla del descuento vive en un solo lugar y cada paso tiene un nombre que dice qué hace. Quien lea `con_impuesto(con_descuento(25.00))` entiende el cobro sin mirar adentro de las funciones.

*Diagrama: **Refactorizar la caja.** A la izquierda, antes: tres bloques naranjas iguales, uno por venta, y cuatro `print`; abajo, la cuenta: 16 líneas y el `0.05` repetido tres veces. A la derecha, después: tres funciones verdes escritas una vez y tres llamadas, una por venta; 15 líneas y el `0.05` una sola vez. La flecha del medio dice lo que no cambia: la salida.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-diagrama-6))

> **Laboratorio interactivo: Refactoriza la caja: convierte el código repetido en tres funciones y comprueba que el resultado es el mismo**
>
> El editor trae el programa de las tres ventas sin funciones. Ejecútalo una vez para ver la salida que hay que conservar. Después escribe tus funciones y vuelve a ejecutar: el laboratorio compara tu salida con la original línea por línea y cuenta tus `def`. Cuando lo logres, pulsa «Cambiar el descuento a 10 %» y mira en cuántos lugares hubo que cambiarlo, antes y después.
>
> Escribe tus funciones en el editor y pulsa «Ejecutar». Las tres cifras de abajo se actualizan: salida igual a la original, funciones y líneas.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/07-funciones.html#07-lab-2

### Práctica (en la terminal): Las dos cajas en tu computadora

Vas a correr las dos versiones del programa y comprobar que imprimen lo mismo; después cambias la regla del descuento en un solo lugar. Necesitas Python 3.11 o más nuevo y la carpeta `caja-tienda` del [proyecto del curso](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip), descomprimida. Abre la terminal en la carpeta donde quedó `caja-tienda`.

```
# Windows
cd caja-tienda
py cap07_funciones/01_sin_funciones.py
py cap07_funciones/08_caja_con_funciones.py

# macOS y Linux
cd caja-tienda
python3 cap07_funciones/01_sin_funciones.py
python3 cap07_funciones/08_caja_con_funciones.py
```

1. Corre los dos programas y compara las cuatro líneas de cada uno.
2. Abre `cap07_funciones/08_caja_con_funciones.py` en tu editor. En `con_descuento`, cambia `0.05` por `0.10` y guarda.
3. Vuelve a correr `08_caja_con_funciones.py`.

**Qué observar:** antes del cambio, las dos salidas son idénticas: 14.00, 26.60, 4.20 y un total de 44.80 USD. Después, solo cambia la venta 2, que baja a 25.20 USD, y el total pasa a 43.40 USD. Hiciste un cambio en un solo lugar y alcanzó a todas las ventas que pasan por la función. En `01_sin_funciones.py` habrías tenido que hacer el mismo cambio tres veces.

> **En la práctica.** **Las funciones en un sistema de verdad.** El programa de una caja registradora comercial, el que imprime el ticket en un supermercado, tiene miles de funciones, escritas por muchas personas a lo largo de años. Nadie lo entiende entero. Lo que permite trabajar en él es justamente esto: funciones cortas con nombres que dicen qué hacen, que reciben sus datos por parámetros y devuelven un resultado. Las herramientas acompañan la idea. Editores como Visual Studio Code tienen una acción de refactorización, «Extraer método», que convierte unas líneas marcadas en una función nueva y pone la llamada en su lugar. Los analizadores de código, como pylint para Python, avisan cuando encuentran bloques duplicados. Y en la revisión de código entre compañeros, «esto está repetido, sácalo a una función» es de los comentarios más frecuentes.

## Lo que te llevas

**Una función, una tarea, con un nombre que diga cuál.** Una función es un bloque de código con nombre: se define una vez con `def` y se llama todas las veces que haga falta, escribiendo su nombre con paréntesis. Los parámetros son sus casillas de entrada y los argumentos, lo que cada llamada pone en ellas, por posición, por nombre o con un valor por omisión. `return` devuelve el resultado a quien llamó, para que lo siga usando; `print` solo lo muestra, y una función sin `return` devuelve `None`. Cada llamada tiene su marco en la pila de llamadas, con sus variables locales, que desaparecen cuando termina; las globales se leen desde todas partes, pero conviene no cambiarlas desde una función. En Python, con números y textos, una función no puede cambiar la variable de quien la llamó; cada lenguaje tiene su regla, y Go la resume en «todo se pasa por valor». Antes de escribir una función, mira si el lenguaje ya la trae. Y cuando veas los mismos pasos copiados, dales un nombre: refactorizar a funciones deja cada regla en un solo lugar. En el capítulo siguiente, las funciones salen de partir un problema grande en problemas pequeños.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre definir una función y llamarla?**
  Respuesta: Definirla es escribir su nombre y sus pasos con `def`; no ejecuta nada. Llamarla es escribir su nombre con paréntesis, y en ese momento sus pasos se ejecutan.
- **En `mostrar_venta(monto=8.20, numero=3)`, ¿cuáles son los parámetros y cuáles los argumentos?**
  Respuesta: Los parámetros son `monto` y `numero`, las casillas de la definición. Los argumentos son 8.20 y 3, los valores de esta llamada, pasados por nombre.
- **Una función calcula el impuesto con `print(monto * 0.12)` y no tiene `return`. ¿Qué guarda `x = impuesto(10)`?**
  Respuesta: Guarda `None`. El impuesto se muestra en la pantalla, pero la función no devuelve nada, y Python devuelve `None` por omisión.
- **¿Por qué falla `print(impuesto)` fuera de la función `con_impuesto`?**
  Respuesta: Porque `impuesto` es una variable local: existe solo en el marco de la llamada y desaparece cuando la función termina. Afuera, ese nombre no está definido.
- **Después de `nuevo = subir_precio(pan)`, ¿cuánto vale `pan` si valía 0.25?**
  Respuesta: Sigue valiendo 0.25. La función ató su parámetro a un valor nuevo, pero eso no cambia la variable de quien la llamó; el valor nuevo vuelve por `return` y queda en `nuevo`.
- **¿Qué ganas al pasar el descuento a una función `con_descuento` si casi no ahorras líneas?**
  Respuesta: La regla queda en un solo lugar: cambiarla es un solo cambio, sin riesgo de olvidar una copia. Además, cada venta nueva cuesta una línea, y el nombre dice qué hace el paso.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué `round(2.675, 2)` da 2.67 y no 2.68 en Python?
   Pista: busca «floating point arithmetic issues» en la documentación de Python y «redondeo del banquero».
2. ¿Por qué en Python los nombres se escriben `con_impuesto` y en JavaScript `conImpuesto`?
   Pista: busca la guía de estilo PEP 8 y «camelCase frente a snake_case».
3. ¿Qué es una función pura y por qué muchos programadores prefieren escribirlas?
   Pista: busca «pure function» y «efectos secundarios».
4. ¿Para qué sirven `*args` y `**kwargs` en una definición de Python?
   Pista: busca «listas de argumentos arbitrarios» en el tutorial de Python.
5. ¿Qué hace la palabra `nonlocal` y en qué se diferencia de `global`?
   Pista: busca «funciones anidadas» y «nonlocal» en la referencia del lenguaje.

## Para saber más

### Para saber más

- [Definiendo funciones](https://docs.python.org/es/3/tutorial/controlflow.html) · el tutorial oficial de Python, en español: definición, valores por omisión, argumentos por nombre y la nota sobre el paso de argumentos
- [Funciones incorporadas](https://docs.python.org/es/3/library/functions.html) · la lista completa de las funciones que trae Python, en español
- [Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Functions) · la guía de MDN sobre funciones en JavaScript, con alcance y paso de parámetros, en español
- [Un tour por Go: funciones](https://go.dev/tour/basics/4) · el tour oficial de Go, con ejemplos que corren en la página, en inglés
- [Python Tutor](https://pythontutor.com/) · visualiza la pila de llamadas de cualquier programa corto, gratis y sin registro
