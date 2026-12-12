---
titulo: "Qué es un error y cómo leerlo"
curso: "Fundamentos de programación"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/12-errores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un error y cómo leerlo

*Todo programa falla alguna vez, también los de quienes programan hace veinte años. La diferencia entre quien empieza y quien tiene oficio no es que uno se equivoque menos, sino que el segundo lee el mensaje de error completo, entiende qué le dice y busca la causa con método. En este capítulo conoces las tres familias de errores, aprendes a leer un mensaje de error de Python de abajo hacia arriba, depuras paso a paso el total de la caja de Amparo que no cuadra con su cuaderno y haces que la caja no se caiga cuando alguien escribe doce en lugar de 12.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/12-errores.html.

## Tres familias: errores de sintaxis, de ejecución y de lógica

En los capítulos anteriores ya te encontraste con varios errores: una comilla que faltaba en el capítulo 1, una posición fuera de la lista en el capítulo 9, el `RecursionError` del capítulo 11. Este capítulo los ordena. Todos los errores de programación, en cualquier lenguaje, caen en una de tres familias.

> **Imagínalo así.** Piensa en una receta de cocina. Si la receta tiene una frase que no se entiende, como «batir los huevos con el», el cocinero ni siquiera empieza: pide que la corrijan. Si la receta está bien escrita, pero en el paso 4 dice «agrega el azúcar» y no hay azúcar en la cocina, el cocinero empieza, hace los tres primeros pasos y se detiene ahí. Y si la receta dice «sal» donde debía decir «azúcar», el cocinero la sigue entera sin quejarse, el pastel sale del horno… y sabe horrible. Nadie avisó nada.

**Errores de sintaxis** (*syntax errors*). El programa no respeta las reglas de escritura del lenguaje: falta un paréntesis, unas comillas, los dos puntos de un `if`. Antes de ejecutar una sola línea, Python lee el archivo completo y lo traduce a sus propias instrucciones. Si encuentra algo que no entiende, no ejecuta nada. Este programa, `01_error_de_sintaxis.py`, tiene un `print` en la primera línea, y aun así no lo muestra:

```
print("Abriendo la caja")

venta = 25.00
if venta >= 20
    venta = venta * 0.95
print("A cobrar:", venta)
```

```
  File "…\cap12_errores\01_error_de_sintaxis.py", line 6
    if venta >= 20
                  ^
SyntaxError: expected ':'
```

(En este capítulo la ruta de los archivos va acortada con `…`; en tu terminal aparece completa.) El mensaje dice qué esperaba Python, los dos puntos, y la marca `^` señala dónde: al final de la línea 6.

**Errores de ejecución** (*runtime errors*). El programa está bien escrito, empieza a correr y, en algún paso, se encuentra con algo imposible: dividir entre cero, usar una variable que no existe, sumar un texto con un número. En ese momento se detiene. En Python, estos errores se llaman **excepciones** (*exceptions*). El programa `02_error_de_ejecucion.py` calcula el promedio de un día en que todavía no hubo ventas:

```
def promedio(ventas):
    return sum(ventas) / len(ventas)

ventas_del_dia = []
print("Ventas registradas:", len(ventas_del_dia))
print("Promedio:", promedio(ventas_del_dia))
print("Esta línea nunca se imprime")
```

```
Ventas registradas: 0
Traceback (most recent call last):
  File "…\cap12_errores\02_error_de_ejecucion.py", line 11, in <module>
    print("Promedio:", promedio(ventas_del_dia))
                       ~~~~~~~~^^^^^^^^^^^^^^^^
  File "…\cap12_errores\02_error_de_ejecucion.py", line 6, in promedio
    return sum(ventas) / len(ventas)
           ~~~~~~~~~~~~^~~~~~~~~~~~~
ZeroDivisionError: division by zero
```

La primera línea sí se imprimió: el programa corrió hasta la línea 11, entró en `promedio` y ahí, al dividir 0 entre 0, se detuvo. La última línea nunca llegó.

**Errores de lógica** (*logic errors*). Son los peores, porque el programa no se queja. Corre de principio a fin y muestra un resultado, pero el resultado está mal. Este, `03_error_de_logica.py`, suma las ventas del día:

```
def total_del_dia(ventas):
    for venta in ventas:
        total = 0
        total = total + venta
    return total

ventas = [12.50, 3.75, 8.20, 1.10, 25.00, 4.60]
print("Total del día:", round(total_del_dia(ventas), 2))
print("El cuaderno dice: 55.15")
```

```
Total del día: 4.6
El cuaderno dice: 55.15
```

Python no ve ningún problema: cada línea es válida y se puede ejecutar. El error está en lo que el programa hace, que no es lo que Amparo quería. Solo se descubre comparando con lo que se esperaba, y para eso sirven las trazas del capítulo 6 y las pruebas del capítulo 13. Más adelante en este capítulo vas a encontrar la causa con método.

*Diagrama: **Las tres familias de errores.** Tres columnas, cada una con la receta de la analogía arriba. Sintaxis: «la receta no se entiende»; cuándo aparece, antes de ejecutar; quién avisa, Python, con `SyntaxError`; cuántas líneas corren, ninguna; ejemplo, el `if` sin dos puntos. Ejecución: «falta el azúcar en el paso 4»; aparece mientras corre; avisa Python, con una excepción como `ZeroDivisionError`; corren las líneas hasta la del error; ejemplo, el promedio de un día sin ventas. Lógica: «sal en lugar de azúcar»; aparece cuando alguien compara el resultado; no avisa nadie; corre todo; ejemplo, el total que da 4,6 en lugar de 55,15. Una flecha abajo va de izquierda a derecha: cada vez más difícil de encontrar.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-diagrama-1))

Los nombres cambian de un lenguaje a otro, pero las familias no. Un lenguaje **compilado** (*compiled*) como Go o Rust encuentra todos los errores de sintaxis, y además varios que en Python aparecerían al ejecutar (como sumar un texto con un número), antes de producir el programa. Ninguno encuentra solo los errores de lógica.

## Leer un mensaje de error sin miedo: qué pasó, dónde y por qué

Un mensaje de error asusta al principio porque es largo, está en inglés y aparece en un color de alarma. Pero no es un regaño: es el mejor dato que tienes para encontrar el problema, escrito por el propio lenguaje.

> **Imagínalo así.** Cuando un paquete no llega, la empresa de envíos no escribe solo «falló». Escribe: «No entregado. Motivo: la dirección no existe. Dónde: calle 8, número 14, en el barrio tal. Último intento: hoy a las 10:20». Con eso sabes qué pasó, dónde y casi siempre por qué. Un mensaje de error de Python es esa misma nota, y como la nota, se lee empezando por el motivo.

En Python, el mensaje completo de un error de ejecución se llama **traceback** (rastreo): el rastro de lo que el programa estaba haciendo cuando falló. Tiene tres partes, y conviene leerlas en este orden:

1. **La última línea dice qué pasó.** Tiene el tipo de error, dos puntos y un mensaje: `ZeroDivisionError: division by zero`. El tipo es una categoría (división entre cero) y el mensaje da el detalle.
2. **La línea `File` de más abajo dice dónde.** Trae el archivo, el número de línea y la función: `File "…02_error_de_ejecucion.py", line 6, in promedio`. Debajo, la línea de código tal como está en el archivo.
3. **Las marcas señalan qué parte de la línea.** Desde Python 3.11, debajo del código aparecen marcas que apuntan a la parte exacta que falló. `~` subraya los datos y `^`, la operación que falló: en `sum(ventas) / len(ventas)`, el `^` está justo debajo de la barra de dividir. La forma de las marcas cambia un poco de una versión de Python a otra (casi todos los mensajes de este capítulo son de Python 3.13 y 3.14), pero siempre apuntan al mismo lugar.

¿Y el **por qué**? Esa parte es tuya. El mensaje dice que se dividió entre cero en la línea 6; pensar por qué `len(ventas)` valía 0 en ese momento (porque la lista estaba vacía, porque el día no tuvo ventas) es el trabajo de depurar.

*Diagrama: **Las partes de un mensaje de error.** El traceback del promedio de un día sin ventas, en letra monoespaciada, con rótulos a la derecha. Arriba, `Traceback (most recent call last):`, rotulado «empieza el rastro; la llamada más reciente va al final». Las líneas `File`, rotuladas «dónde: archivo, línea y función». Las líneas de código, «la línea tal como está en el archivo». Las marcas `~~~^~~~`, «qué parte exacta de la línea». La última línea, resaltada, partida en dos rótulos: `ZeroDivisionError`, «el tipo: qué clase de problema», y `division by zero`, «el mensaje: el detalle». Un número grande al costado de cada parte indica el orden de lectura: 1 la última línea, 2 la última línea `File`, 3 las marcas.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-diagrama-2))

Los tipos de error que más vas a ver son pocos. Esta tabla tiene cada uno con un ejemplo de la caja y el mensaje real que da Python:

| Tipo | Qué quiere decir | Ejemplo en la caja | Mensaje |
|---|---|---|---|
| `SyntaxError` | El código no respeta la escritura del lenguaje | `if venta >= 20` sin dos puntos | `expected ':'` |
| `IndentationError` | La sangría no corresponde | Un `if` sin nada sangrado debajo | `expected an indented block after 'if' statement on line 1` |
| `NameError` | Se usa un nombre que no existe | `print(totl)`, con una letra de menos | `name 'totl' is not defined` |
| `TypeError` | La operación no sirve para ese tipo | `"Total: " + 55.15` | `can only concatenate str (not "float") to str` |
| `ValueError` | El tipo está bien, el valor no | `float("doce")` | `could not convert string to float: 'doce'` |
| `ZeroDivisionError` | División entre cero | El promedio de un día sin ventas | `division by zero` |
| `IndexError` | Posición fuera de la lista | `ventas[2]` en una lista de dos ventas | `list index out of range` |
| `KeyError` | Clave que no está en el diccionario | `precios["P09"]`, un código que no existe | `'P09'` |
| `RecursionError` | La pila de llamadas se llenó | Un factorial sin caso base (capítulo 11) | `maximum recursion depth exceeded` |

Dos avisos para leerlos bien. El primero: en los errores de sintaxis, Python señala el lugar **donde se dio cuenta**, que no siempre es donde hay que corregir. Si a `print("Total:", round(55.15, 2)` le falta el último paréntesis, el problema está al final de esa línea, pero lo que Python ve es un paréntesis abierto que nunca se cerró, y lo dice así: `'(' was never closed`, con la marca debajo del paréntesis que abrió, no al final de la línea, que es donde falta el cierre. El segundo: a veces Python agrega una sugerencia al final, como `Did you mean: 'total'?` cuando escribes `totl` y existe una variable `total`. Léela: muchas veces acierta.

### Práctica (en la terminal): Lee dos errores y corrígelos

Con el proyecto `caja-tienda` (descárgalo de [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)) y una terminal abierta en su carpeta, corre los dos programas que fallan a propósito.

```
# Windows
py cap12_errores/01_error_de_sintaxis.py
py cap12_errores/02_error_de_ejecucion.py

# macOS y Linux
python3 cap12_errores/01_error_de_sintaxis.py
python3 cap12_errores/02_error_de_ejecucion.py
```

1. En cada uno, lee primero la última línea y anota el tipo de error.
2. Anota el número de línea de la última línea `File` y búscala en el archivo con tu editor.
3. Corrige el primero agregando los dos puntos al final del `if`, guarda y vuelve a correrlo.
4. En el segundo, cambia `ventas_del_dia = []` por `ventas_del_dia = [12.50, 3.75]`, guarda y vuelve a correrlo.

**Qué observar:** el primero no imprime «Abriendo la caja» aunque el `print` esté antes del error: un error de sintaxis frena todo el archivo. Corregido, muestra la línea de bienvenida y `A cobrar: 23.75` (25 USD con 5 % de descuento). El segundo sí imprime su primera línea y se detiene en la 6, dentro de `promedio`. Con dos ventas imprime el promedio, 8.125, y también la última línea, que antes nunca llegaba.

## La pila de llamadas en el mensaje: leerla de abajo hacia arriba

Cuando el error ocurre dentro de una función que fue llamada por otra, el traceback no muestra una sola línea `File`, sino varias. Es la pila de llamadas del capítulo 7, escrita en el momento exacto del error.

> **Imagínalo así.** Imagina una cadena de encargos. Amparo le pide a su sobrino que cobre una venta. El sobrino, para cobrar, le pide a la vecina que le calcule el impuesto. La vecina busca la tasa del impuesto en la libreta y no la encuentra. ¿Quién falló? La vecina, en el último encargo. Pero para entender qué estaba pasando, sirve saber toda la cadena: Amparo pidió cobrar, el sobrino pidió el impuesto y ahí se cortó.

El programa `04_pila_de_llamadas.py` tiene esa cadena:

```
def con_impuesto(monto):
    return monto + monto * impuesto

def cobrar(venta):
    total = con_impuesto(venta)
    return round(total, 2)

print("A cobrar:", cobrar(12.50))
```

```
Traceback (most recent call last):
  File "…\cap12_errores\04_pila_de_llamadas.py", line 14, in <module>
    print("A cobrar:", cobrar(12.50))
                       ^^^^^^^^^^^^^
  File "…\cap12_errores\04_pila_de_llamadas.py", line 10, in cobrar
    total = con_impuesto(venta)
            ^^^^^^^^^^^^^^^^^^^
  File "…\cap12_errores\04_pila_de_llamadas.py", line 6, in con_impuesto
    return monto + monto * impuesto
                           ^^^^^^^^
NameError: name 'impuesto' is not defined
```

(Este mensaje es de Python 3.12; las versiones más nuevas dibujan algunas marcas un poco distintas.) La primera línea lo advierte: *most recent call last*, «la llamada más reciente, al final». El traceback está escrito en el orden en que se hicieron las llamadas, de la más vieja a la más nueva. Por eso se lee **de abajo hacia arriba**:

- **Abajo, dónde se rompió:** en `con_impuesto`, línea 6, la variable `impuesto` no existe.
- **Un nivel arriba, quién llamó:** `cobrar`, en la línea 10, llamó a `con_impuesto`.
- **Arriba del todo, dónde empezó:** el programa principal (`<module>`, el archivo mismo), en la línea 14, llamó a `cobrar`.

Si pones el traceback al lado del dibujo de la pila del capítulo 7, son la misma información al revés: en la pila, el marco más nuevo está arriba; en el traceback, abajo.

*Diagrama: **El traceback y la pila de llamadas son lo mismo, al revés.** A la izquierda, las tres líneas `File` del traceback de `04_pila_de_llamadas.py`, de arriba abajo: `<module>` línea 14, `cobrar` línea 10, `con_impuesto` línea 6, y la última línea `NameError` resaltada. A la derecha, la pila de marcos en el momento del error, de abajo arriba: el programa, `cobrar` con `venta = 12.5` y, arriba, `con_impuesto` con `monto = 12.5`, marcado en naranja como el que falló. Líneas finas unen cada línea `File` con su marco. Una flecha a la izquierda, de abajo hacia arriba, dice «leer así: dónde se rompió, quién llamó, dónde empezó».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-diagrama-3))

El lugar donde se rompió no siempre es el lugar que hay que corregir. En este caso sí: falta definir `impuesto = 0.12`. Pero en el promedio de un día sin ventas, la división de la línea 6 está bien escrita; el problema es que alguien la llamó con una lista vacía. ¿Se corrige `promedio` para que acepte una lista vacía, o se corrige quien la llama para que no lo haga? Las dos son razonables, y decidir es parte del diseño. El traceback te dice dónde mirar; la decisión sigue siendo tuya.

Un caso más que vas a ver pronto: errores que salen de dentro de Python. Si calculas el promedio con la función `mean` de la biblioteca `statistics` sobre una lista vacía, el traceback termina en un archivo que no escribiste, `statistics.py`, con el error `StatisticsError: mean requires at least one data point`. No vas a corregir la biblioteca de Python. La regla: sube desde abajo hasta la **primera línea `File` que es de tu archivo**; ahí está la llamada que le pasó a la biblioteca un dato que no podía usar.

> **Laboratorio interactivo: Mensaje de error interactivo: haz clic en cada línea y mira a qué parte del código corresponde**
>
> Elige uno de los programas con error y pulsa «Ejecutar y leer el error». El código queda a la vista con sus números de línea, y debajo aparece el mensaje de error real que dio Python, partido en líneas que se pueden tocar. Toca cada una, empezando por la última: la lectura explica qué dice y, si la línea habla de un lugar del código, ese lugar se ilumina arriba. También puedes editar el código y provocar tu propio error.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-lab-1

## Depurar con método: reproducir, aislar, formular una hipótesis y comprobarla

**Depurar** (*debug*) es encontrar la causa de un error y corregirla. Con un mensaje de error a la vista, muchas veces alcanza con leerlo. Con un error de lógica, como el total de 4,6 USD, no hay mensaje: hay que buscar. Y la diferencia entre buscar con método y buscar a ciegas es enorme.

> **Imagínalo así.** Un buen mecánico no empieza a cambiar piezas al azar cuando le dices «el auto hace un ruido raro». Primero sale a manejar contigo hasta escuchar el ruido. Después averigua cuándo pasa: ¿al frenar?, ¿solo en las curvas? Con eso sospecha de algo concreto, por ejemplo las pastillas de freno, y lo revisa. Si no eran, descarta y sospecha de otra cosa. Cambiar piezas hasta que el ruido se vaya es caro, y además nunca sabes cuál era.

El método tiene cuatro pasos. Aplícalos al total de la caja que no cuadra:

1. **Reproducir** (*reproduce*). Haz que el error pase siempre, con los mismos datos. Si no puedes provocarlo a voluntad, no vas a saber si lo arreglaste. Aquí es fácil: con las ventas del día, el programa da 4.6 cada vez.
2. **Aislar** (*isolate*). Achica el problema hasta el caso más pequeño que todavía falla, y encuentra en qué parte del programa está. Con solo dos ventas, `[12.50, 3.75]`, el total debería ser 16,25 y el programa da 3.75. Sigue fallando con dos datos, así que no hace falta mirar seis. Y como la única cuenta está en `total_del_dia`, el error está en esas cinco líneas.
3. **Formular una hipótesis** (*hypothesis*). Mira el resultado con atención y propón una causa concreta. 4.6 es exactamente la última venta; 3.75, la última de la lista corta. Parece que `total` se olvida de lo que llevaba: **hipótesis: `total` vuelve a 0 en cada vuelta del bucle**.
4. **Comprobarla** (*test*). No corrijas todavía: primero confirma que la hipótesis es cierta, mirando el valor de `total` vuelta por vuelta con una de las herramientas de la sección siguiente. Si se confirma, corriges; si no, vuelves al paso 3 con lo que aprendiste.

Después de corregir, repite el caso pequeño y el original: los dos tienen que dar lo esperado. Y anota qué era. El error de este programa es clásico: la línea `total = 0` está **dentro** del bucle, así que se ejecuta en cada vuelta y borra lo acumulado. Va **antes** del bucle, como en el patrón del acumulador del capítulo 5. El programa `06_total_corregido.py` lo tiene así y da 55.15.

*Diagrama: **El ciclo de la depuración.** Cuatro cajas en círculo, unidas por flechas: reproducir («el error pasa siempre con estos datos»), aislar («el caso más pequeño que falla y en qué parte está»), hipótesis («una causa concreta que explica lo que veo») y comprobar («mirar los valores sin cambiar el código»). De comprobar salen dos flechas: «se confirma», hacia una caja verde, corregir y volver a probar el caso pequeño y el original; «no se confirma», de vuelta a hipótesis. Al costado, el ejemplo del total que no cuadra escrito en cada caja: 4.6 con las ventas del día; 3.75 con dos ventas; `total` vuelve a 0; `print` en el bucle.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-diagrama-4))

Tres hábitos completan el método. **Cambia una sola cosa a la vez**: si cambias tres líneas y el error desaparece, no sabes cuál lo arregló, ni si las otras dos rompieron algo. **No te quedes con «ya funciona»** sin saber por qué funciona: un error que se fue sin que entiendas la causa suele volver. Y **lee el error completo antes de cambiar una sola línea**, que es el patrón de este capítulo: la mayoría de las veces el mensaje ya dice lo que buscas.

## Herramientas: `print`, el depurador paso a paso y explicarle el problema a otro

Para el paso de comprobar hace falta ver qué valores tienen las variables mientras el programa corre. Hay tres herramientas, de la más simple a la más poderosa, y una cuarta que no usa la computadora.

**`print`.** La más antigua y la que todos usan: agregar una línea que muestre las variables en el punto que te interesa. El programa `05_depurar_con_print.py` es el total con una línea más dentro del bucle:

```
def total_del_dia(ventas):
    for venta in ventas:
        total = 0
        total = total + venta
        print("  venta:", venta, "-> total:", total)
    return total
```

```
  venta: 12.5 -> total: 12.5
  venta: 3.75 -> total: 3.75
  venta: 8.2 -> total: 8.2
  venta: 1.1 -> total: 1.1
  venta: 25.0 -> total: 25.0
  venta: 4.6 -> total: 4.6
Total del día: 4.6
```

La hipótesis se confirma en la segunda línea: después de sumar 3.75, `total` debería valer 16.25 y vale 3.75. Es una tabla de traza del capítulo 6, escrita por el propio programa. Cuando termines, borra esos `print`: son andamios, no parte del edificio.

**El depurador.** Un **depurador** (*debugger*) es un programa que ejecuta el tuyo bajo control. Le marcas un **punto de parada** (*breakpoint*), una línea donde el programa se detiene antes de ejecutarla, y desde ahí puedes mirar todas las variables, avanzar **paso a paso** (*step*) una línea a la vez o **continuar** (*continue*) hasta el siguiente punto de parada. No hace falta tocar el código. Los editores de código lo traen con botones: Visual Studio Code, PyCharm o Thonny, un editor gratuito pensado para quien aprende a programar, que muestra las variables y las llamadas mientras avanza. Python trae además uno propio que corre en la terminal, `pdb`, y una función, `breakpoint()`, que lo abre en la línea donde la escribas.

> **Laboratorio interactivo: Depurador en la página: pon un punto de parada, avanza línea por línea y encuentra por qué el total de la caja no cuadra**
>
> El programa del total que da 4.6, listo para depurar. Toca el número de una línea para ponerle un punto de parada (aparece un punto rojo; tócalo otra vez para quitarlo) y pulsa «Iniciar». Con «Continuar», el programa corre hasta el siguiente punto de parada; con «Paso», avanza una sola línea. A la derecha (debajo, en el teléfono) ves las variables de cada llamada en ese momento. Cuando encuentres la causa, pulsa «Editar el código», corrígelo y vuelve a iniciar: la lectura avisa cuando el total cuadra con el cuaderno.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-lab-2

### Práctica (en la terminal): El depurador de Python en la terminal

Vas a detener `03_error_de_logica.py` en la línea de la suma con `pdb`, el depurador que trae Python, y mirar `venta` y `total` en dos vueltas seguidas. Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py -m pdb cap12_errores/03_error_de_logica.py

# macOS y Linux
python3 -m pdb cap12_errores/03_error_de_logica.py
```

Cuando aparezca `(Pdb)`, escribe estos comandos de a uno, con Enter después de cada uno:

```
break 8
continue
p venta, total
continue
p venta, total
quit
```

1. `break 8` pone un punto de parada en la línea 8, `total = total + venta`.
2. `continue` corre hasta el punto de parada. La flecha `->` muestra la línea que está por ejecutarse.
3. `p venta, total` muestra los dos valores. Anótalos.
4. El segundo `continue` da una vuelta completa y vuelve a detenerse en la línea 8. Mira otra vez los valores.

**Qué observar:** en la primera parada, `p venta, total` muestra `(12.5, 0)`. En la segunda, `(3.75, 0)`: llegó la segunda venta y `total` está otra vez en 0, aunque en la vuelta anterior había acumulado 12.5. La línea 7, `total = 0`, se ejecutó de nuevo. Es la misma confirmación que dio `print`, sin agregar ni una línea al programa. Si en algún momento te pierdes, `quit` sale del depurador.

**Explicarle el problema a otro.** La cuarta herramienta no necesita computadora. Explica el programa, línea por línea y en voz alta, a otra persona, aunque no sepa programar. Muy seguido, en la mitad de la explicación («y acá `total` empieza en cero… en cada vuelta… ah»), uno mismo encuentra el error. Funciona tan bien que se hace con un objeto: el libro *The Pragmatic Programmer*, de Andrew Hunt y David Thomas (1999), cuenta de un programador que le explicaba sus programas a un patito de goma, y la técnica quedó con ese nombre: **depuración del patito de goma** (*rubber duck debugging*). Obliga a decir cada paso, y los pasos que uno da por sentados son justo donde se esconden los errores.

Hoy, ese otro puede ser también un asistente de inteligencia artificial: le pegas el mensaje de error y el código y te explica qué significa. Es útil, con una condición: lo que proponga hay que entenderlo y comprobarlo, con una traza o una prueba, antes de aceptarlo. Cómo trabajar así está en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html).

## Validar la entrada: no confiar en lo que escribe el usuario

Los errores no salen solo del código. Salen también de los datos. La caja del capítulo 5 pedía ventas con `input()` y las convertía con `float()`. Funciona mientras quien la usa escriba números. Pero un día la sobrina de Amparo escribe «doce», otro día escribe «12,50» con coma, como se escribe en el cuaderno, y otro día, por apurarse, «-3».

> **Imagínalo así.** Amparo no acepta un billete sin mirarlo. Lo toca, lo pone contra la luz, mira que sea de la moneda correcta. No es desconfianza de su clienta, es que un billete falso le arruina la caja del día. Validar es mirar el billete antes de meterlo en la caja.

Mira qué hace cada dato con `float()`:

- `float("doce")` da `ValueError: could not convert string to float: 'doce'`, y el programa se cae.
- `float("12,50")` da el mismo `ValueError`: Python usa punto decimal, no coma.
- `float("-3")` da `-3.0` sin quejarse. Ningún error de Python, pero la regla de la tienda dice que una venta de 0 o menos se rechaza. Si se acepta, el total queda mal: un error de lógica que entró por la puerta de los datos.

**Validar** (*validate*) la entrada es comprobar que un dato sirve antes de usarlo. Hay dos controles, y se hacen en orden: primero el **formato** (¿es un número?) y después las **reglas del negocio** (¿es mayor que 0?). Si el dato no pasa, se le explica a la persona qué estuvo mal y se le vuelve a pedir, en lugar de dejar que el programa se caiga.

Para el formato hay que poder decir: «intenta convertir esto y, si falla, haz otra cosa en lugar de caerte». Python lo hace con `try` y `except`:

```
texto = "doce"
try:
    monto = float(texto)
except ValueError:
    print("«" + texto + "» no es un número")
```

```
«doce» no es un número
```

El bloque `try` (intenta) contiene lo que puede fallar. Si falla con un `ValueError`, Python no detiene el programa: salta al bloque `except ValueError` (excepto si hay un error de valor) y sigue desde ahí. Si no falla, el `except` se salta. Con eso, `07_validar_entrada.py` arma una función que pide un monto hasta que sea válido:

```
def pedir_venta():
    """Pide un monto hasta que sea válido. Devuelve el monto, o None si escriben «fin»."""
    while True:
        texto = input("Monto de la venta (o fin): ").strip()
        if texto == "fin":
            return None
        try:
            monto = float(texto.replace(",", "."))
        except ValueError:
            print("  «" + texto + "» no es un número. Escribe, por ejemplo, 12.50")
            continue
        if monto <= 0:
            print("  Una venta de 0 o menos se rechaza.")
            continue
        return monto
```

Es la misma `pedir_venta` del reporte de fin de día del capítulo 8, que allí solo devolvía lo que se escribía; ahora además revisa lo que recibe. Fíjate en tres decisiones. `strip()` quita los espacios de los bordes, que nadie ve pero que también son texto. `replace(",", ".")` acepta la coma del cuaderno cambiándola por punto, porque es un error tan común que vale la pena perdonarlo. Y la regla de negocio, `monto <= 0`, se revisa después del formato: no tiene sentido preguntar si «doce» es mayor que 0. El resto del programa llama a `pedir_venta()` en un bucle, suma lo que recibe y se detiene con «fin». Con las entradas `12.50`, `doce`, `-3`, `3,75`, una línea vacía y `fin`, acepta dos ventas, explica los tres rechazos y termina con `Ventas: 2 | Total: 16.25`.

*Diagrama: **El diagrama de flujo de validar un dato.** Arriba, «pedir un monto». Un primer rombo: ¿escribió «fin»? Por el sí, terminar. Por el no, intentar convertirlo a número, con el rótulo `try`. Un segundo rombo: ¿se pudo? Por el no, el camino de `except ValueError`: «no es un número», en naranja, que vuelve arriba a pedir otra vez. Por el sí, un tercer rombo: ¿es mayor que 0? Por el no, «se rechaza», en naranja, de vuelta arriba. Por el sí, en verde, «devolver el monto». Al costado, los datos de ejemplo y el camino que sigue cada uno: `12.50` llega al verde; `doce`, al primer rechazo; `-3`, al segundo; `3,75` llega al verde gracias a `replace`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/12-errores.html#12-diagrama-5))

Validar no es solo para lo que escribe una persona. También vale para los datos que recibe una función. El factorial del capítulo 11 se desborda con un número negativo; mejor que rechace el dato apenas llega, con un mensaje que diga qué pasó. Eso es **lanzar** (*raise*) un error a propósito, como hace `08_rechazar_dato_invalido.py`:

```
def factorial(n):
    if n < 0:
        raise ValueError("factorial de un número negativo: " + str(n))
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

Con `factorial(-1)`, en lugar de mil líneas de `RecursionError`, el programa termina con una sola línea clara: `ValueError: factorial de un número negativo: -1`. Lo que una función exige de sus datos se llama su **precondición** (*precondition*), y el capítulo 13 la usa para escribir pruebas.

### Práctica (en la terminal): Pon a prueba la caja con datos malos

Vas a correr la caja que valida y escribirle de todo. Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py cap12_errores/07_validar_entrada.py

# macOS y Linux
python3 cap12_errores/07_validar_entrada.py
```

1. Escribe `12.50` y Enter. Después `doce`, `-3`, `0` y `3,75`, cada uno con su Enter.
2. Aprieta Enter sin escribir nada, y después escribe ` 8.20 ` con espacios antes y después.
3. Escribe `fin` y lee la última línea.

**Qué observar:** `doce` y la línea vacía reciben el aviso de que no son números; `-3` y `0`, el de que una venta de 0 o menos se rechaza. Ninguno detiene el programa: después de cada aviso, la caja vuelve a pedir. `3,75` se acepta gracias a la coma cambiada por punto, y ` 8.20 ` también, porque `strip()` quita los espacios. Al final dice `Ventas: 3 | Total: 24.45`: 12.50 + 3.75 + 8.20.

## Cómo atrapa y lanza errores cada lenguaje: las excepciones de Python están en Programación en Python

Todos los lenguajes tienen que resolver lo mismo: cómo avisar que algo salió mal y cómo dejar que el programa reaccione. Hay dos grandes estilos.

**Excepciones**, como en Python, JavaScript, Java o C#. Una función que no puede seguir **lanza** un error, que sube por la pila de llamadas hasta que alguien lo **atrapa** (*catch*). Si nadie lo atrapa, el programa se detiene con el traceback que aprendiste a leer. En Python se lanza con `raise` y se atrapa con `try` y `except`; en JavaScript, con `throw` y `try`… `catch`. Cambian las palabras; la idea es la misma.

**Errores como valores**, como en Go. No hay excepciones para los errores comunes: una función que puede fallar devuelve dos cosas, el resultado y un error, y quien la llama revisa el error en la línea siguiente. Es más largo de escribir, pero no hay errores que salten por la pila sin que se vean en el código. Para los fallos graves de verdad, como el desbordamiento de pila del capítulo 11, Go detiene el programa entero.

### En otros lenguajes

Convertir «doce» en número, en JavaScript y en Go. En JavaScript, `Number("doce")` no lanza un error: devuelve `NaN` (*Not a Number*, no es un número), así que el ejemplo lo revisa y lanza su propio error:

```
function pedirMonto(texto) {
  const monto = Number(texto);
  if (Number.isNaN(monto)) throw new Error("«" + texto + "» no es un número");
  return monto;
}
try {
  pedirMonto("doce");
} catch (error) {
  console.log("Error:", error.message);   // Error: «doce» no es un número
}
```

```
monto, err := strconv.ParseFloat("doce", 64)
if err != nil {
	fmt.Println("Error:", err)   // Error: strconv.ParseFloat: parsing "doce": invalid syntax
	return
}
fmt.Println(monto)
```

Este capítulo te dio lo común a todos: reconocer la familia de un error, leer su mensaje y validar los datos. Lo propio de Python, las excepciones a fondo (varios `except`, `else` y `finally`, crear tus propios tipos de error), está en [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html). Y cómo se organiza el manejo de errores en una aplicación grande, con registros y mensajes para el usuario, está en [«Ingeniería de software», capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html).

> **En la práctica.** **«No funciona» no es un reporte de error.** En cualquier equipo de software, la primera pregunta ante un problema es la misma: ¿qué dice el mensaje completo? Por eso las aplicaciones en producción guardan cada error con su traceback en un **registro** (*log*), y herramientas de monitoreo del mercado, como Sentry o los servicios de las nubes públicas, los juntan, cuentan cuántas veces pasó cada uno y avisan al equipo. Un buen reporte de error tiene lo mismo que el método de este capítulo: qué se hizo para que pasara (reproducir), qué se esperaba, qué pasó en cambio y el mensaje completo, copiado como texto y no en una foto cortada. Con eso, quien lo recibe puede empezar a depurar sin tener que preguntar nada.

## Lo que te llevas

**Leer el error completo antes de cambiar una sola línea.** Los errores de programación son de tres familias: de sintaxis, que impiden que el programa empiece; de ejecución, que lo detienen en una línea, y de lógica, que lo dejan terminar con un resultado equivocado y que nadie avisa. Un mensaje de error de Python se lee empezando por la última línea, que dice qué pasó (el tipo y el mensaje), sigue por la última línea `File`, que dice dónde, y por las marcas, que señalan la parte exacta. Cuando hay varias líneas `File`, son la pila de llamadas al revés: se leen de abajo hacia arriba, y si el error sale de una biblioteca, se busca la primera línea que es de tu archivo. Depurar con método es reproducir, aislar, formular una hipótesis y comprobarla antes de corregir, cambiando una cosa a la vez. Las herramientas son `print`, el depurador con sus puntos de parada y su paso a paso, y explicarle el problema a otro, aunque sea un patito de goma. Y como los datos también fallan, la entrada se valida: primero el formato, con `try` y `except`, después las reglas del negocio, y una función rechaza con `raise` el dato que no puede usar. En el capítulo siguiente escribes pruebas: programas que buscan los errores de lógica por ti, antes de que los encuentre Amparo.

## Pruébate

### Pruébate

- **Un programa tiene un `print` en la primera línea y un `if` sin dos puntos en la sexta. ¿Qué se ve al correrlo?**
  Respuesta: Solo el mensaje de `SyntaxError`. Python revisa todo el archivo antes de ejecutar, y si hay un error de sintaxis no ejecuta ninguna línea, ni siquiera el `print` de la primera.
- **¿Por qué los errores de lógica son los más difíciles de encontrar?**
  Respuesta: Porque el programa no se queja: corre completo y muestra un resultado. El error solo aparece cuando alguien compara ese resultado con el que esperaba.
- **En un traceback, ¿qué parte lees primero y qué te dice?**
  Respuesta: La última línea: el tipo de error y su mensaje, es decir, qué pasó. Después, la última línea `File`, que dice en qué archivo, línea y función.
- **Un traceback tiene tres líneas `File`: `<module>` en la línea 14, `cobrar` en la 10 y `con_impuesto` en la 6. ¿Dónde ocurrió el error y quién llamó a esa función?**
  Respuesta: Ocurrió en `con_impuesto`, línea 6, la última. La llamó `cobrar` desde su línea 10, y a `cobrar` la llamó el programa principal desde la línea 14.
- **¿Cuáles son los cuatro pasos de depurar con método?**
  Respuesta: Reproducir el error con los mismos datos, aislar el caso más pequeño y la parte del programa donde ocurre, formular una hipótesis concreta y comprobarla antes de corregir.
- **¿Por qué `float("-3")` no da error y aun así hay que validarlo?**
  Respuesta: Porque `-3` es un número válido para Python, pero rompe una regla de la tienda: una venta de 0 o menos se rechaza. Si se acepta, el total queda mal sin que nadie avise.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué tiene que ver una polilla de 1947 con la palabra *bug* para un error de programación?
   Pista: busca «first computer bug 1947 Harvard Mark II Grace Hopper».
2. ¿Qué es un analizador estático (*linter*), como Pylint o Ruff, y qué errores encuentra sin ejecutar el programa?
   Pista: busca «qué es un linter Python».
3. ¿Qué es el código de salida (*exit code*) de un programa y qué número devuelve Python cuando termina con un error?
   Pista: busca «exit code Python sys.exit».
4. ¿Qué es la depuración por bisección y cómo ayuda `git bisect` a encontrar el cambio que introdujo un error?
   Pista: busca «git bisect tutorial».
5. ¿En qué se diferencia escribir un registro (*log*) con el módulo `logging` de usar `print` para depurar?
   Pista: busca «logging vs print Python».

## Para saber más

### Para saber más

- [Errores y excepciones](https://docs.python.org/es/3/tutorial/errors.html) · el capítulo del tutorial oficial de Python sobre errores de sintaxis, excepciones y try, en español
- [pdb, el depurador de Python](https://docs.python.org/es/3/library/pdb.html) · todos los comandos del depurador de la terminal y la función breakpoint(), en español
- [Depurar en Visual Studio Code](https://code.visualstudio.com/docs/python/debugging) · puntos de parada y paso a paso en un editor con botones, en inglés
- [Thonny](https://thonny.org/) · un editor de Python gratuito para quien empieza, con depurador paso a paso que muestra variables y llamadas
