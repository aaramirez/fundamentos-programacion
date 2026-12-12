---
titulo: "Qué es programar: algoritmos, programas y lenguajes"
curso: "Fundamentos de programación"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es programar: algoritmos, programas y lenguajes

*Programar no empieza en el teclado. Empieza cuando alguien escribe, paso a paso y sin dejar nada a la imaginación, cómo se resuelve un problema. Esa lista de pasos es un algoritmo, y un programa es ese mismo algoritmo escrito en un idioma que la computadora sabe seguir. En este capítulo escribes tu primer algoritmo en palabras, lo dibujas como diagrama de flujo, conoces de dónde vienen los lenguajes de programación y corres tu primer programa en esta misma página. También conoces a Amparo Galindo y la caja de su tienda, el ejemplo que crece en todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html.

## Un algoritmo como receta: pasos precisos, en orden y que terminan

Amparo Galindo tiene una tienda de barrio. Cada vez que una clienta se acerca al mostrador con lo que va a llevar, Amparo hace lo mismo: mira el precio de cada producto, suma, dice el total, cobra, da el vuelto y anota la venta en su cuaderno. Lo hace sin pensarlo. Pero si un día tuviera que explicárselo a alguien que nunca atendió una tienda, tendría que decirlo todo, en orden y sin saltarse nada.

> **Imagínalo así.** Piensa en una receta de cocina. «Hierve dos tazas de agua. Agrega una taza de arroz y una cucharadita de sal. Tapa la olla y cocina a fuego bajo durante 20 minutos. Apaga el fuego.» Cualquiera que la siga llega al mismo arroz. Una receta que dijera «cocina el arroz hasta que esté listo» no le serviría a quien nunca cocinó arroz: no dice cuánta agua, ni cuánto tiempo, ni qué significa «listo».

Un **algoritmo** (*algorithm*) es eso: una lista de pasos para resolver un problema, escrita de manera que cualquiera que la siga llegue al mismo resultado. Para que una lista de pasos sea un algoritmo, tiene que cumplir tres condiciones:

- **Cada paso es preciso.** No admite dos interpretaciones. «Agrega sal al gusto» no es preciso; «agrega una cucharadita de sal» sí.
- **Los pasos van en orden.** Se sabe cuál va primero y cuál después. No se puede sumar el total antes de saber los precios.
- **Termina.** Después de un número finito de pasos, se llega al final y hay un resultado. Una receta que dijera «revuelve hasta que te canses» podría no terminar nunca.

Así queda la forma de cobrar de Amparo, escrita como algoritmo:

```
Cobrar una venta
1. Anotar el precio de cada producto que lleva la clienta.
2. Sumar los precios. Ese es el total.
3. Si el total es de 20 USD o más, descontarle el 5 %.
4. Decirle el total a la clienta.
5. Recibir el pago y entregar el vuelto.
6. Anotar la venta en el cuaderno.
```

El paso 3 es una regla de la tienda: una venta de 20 USD o más lleva un descuento de 5 %. La regla es inventada para el curso, como el resto de los datos de la tienda.

*Diagrama: **La receta y el algoritmo.** A la izquierda, la receta del arroz, con sus cuatro pasos numerados. A la derecha, el algoritmo de cobrar una venta, con sus seis pasos. Debajo de las dos columnas, las tres condiciones que comparten, cada una con un ejemplo que la cumple y otro que no: preciso («una cucharadita de sal» frente a «sal al gusto»), en orden («sumar después de anotar los precios» frente a «sumar antes») y que termina («cocina 20 minutos» frente a «revuelve hasta que te canses»).* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-1))

Los algoritmos no son cosa de computadoras. Las instrucciones para armar un mueble, el camino que le explicas a alguien para llegar a tu casa y el procedimiento para cambiar una llanta son algoritmos. Lo nuevo es que una computadora puede seguirlos, siempre que se los escribas de una forma que entienda. Y la computadora es la lectora más exigente del mundo: no adivina, no completa lo que falta y no se salta lo que sobra. Hace exactamente lo que dice cada paso.

## Programar frente a codificar: primero se piensa, después se escribe

Un **programa** (*program*) es un algoritmo escrito en un idioma que la computadora puede seguir. Ese idioma es un **lenguaje de programación** (*programming language*). Y el texto que escribes en ese lenguaje se llama **código** (*code*).

Con esas tres palabras se entiende una diferencia que confunde a muchos principiantes. **Codificar** (*coding*) es escribir el código: traducir un algoritmo que ya tienes a un lenguaje de programación. **Programar** (*programming*) es todo el trabajo: entender el problema, inventar el algoritmo, escribirlo como código, probar que hace lo que debe y corregirlo cuando no.

> **Imagínalo así.** Piensa en un discurso para el cumpleaños de tu abuela. Lo difícil no es escribir las frases. Lo difícil es decidir qué contar, en qué orden y qué dejar afuera. Una vez que lo tienes claro, escribirlo es lo más rápido. Pasarlo a otro idioma también es fácil, si el discurso ya está pensado. Programar es pensar el discurso; codificar es escribirlo.

Quien empieza suele saltar directo al código: abre el editor y escribe, a ver qué sale. Funciona con programas de dos líneas, pero en cuanto el problema crece, se pierde. Muchos errores de un programa, y casi siempre los más difíciles, no son errores de escritura. Son errores de razonamiento: un caso que nadie pensó, un paso en el orden equivocado o una regla mal entendida. Esos errores se ven mucho mejor en una lista de pasos en español que en cien líneas de código.

Por eso, en este curso, cada programa nace en palabras. Primero el algoritmo, en una lista o en un diagrama. Después el código. Después la prueba: ejecutar el programa y comparar lo que hizo con lo que esperabas. Si no coincide, vuelves al paso que corresponda, que muchas veces es el primero.

*Diagrama: **El ciclo de programar.** Cuatro cajas en fila, unidas por flechas: entender el problema («¿qué hay que resolver?»), escribir el algoritmo en palabras («¿qué pasos, en qué orden?»), codificar («escribirlo en un lenguaje») y probar («¿hizo lo que esperaba?»). De probar salen dos flechas: una vuelve a codificar, rotulada «error de escritura», y otra vuelve a escribir el algoritmo, rotulada «error de razonamiento». Una llave abarca las cuatro cajas con el rótulo «programar»; otra, más chica, abarca solo «codificar».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-2))

Hoy existen asistentes de inteligencia artificial que escriben código a partir de una descripción en español. No cambian esta idea: la vuelven más importante. El asistente codifica, pero alguien tiene que saber qué pedirle, revisar si lo que propone resuelve el problema y darse cuenta cuando no. Eso es programar. El capítulo 14 vuelve sobre esto, y el curso de Ingeniería de software lo trata a fondo en [Programar con IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html).

## Lenguajes de programación: de las instrucciones de la máquina a lenguajes que se leen casi como texto

Una computadora, por dentro, solo entiende instrucciones muy simples: copiar un número de un lugar a otro, sumar dos números, comparar dos números, saltar a otra instrucción. Cada instrucción es un número, y cada número se guarda como una fila de ceros y unos. Ese idioma se llama **lenguaje de máquina** (*machine code*).

> **Imagínalo así.** Imagina que tuvieras que dar todas las indicaciones de una receta con códigos numéricos: «7 2 230» para «calienta la olla número 2 a 230 grados». Se puede hacer, pero es lento, es fácil equivocarse con un número y nadie más entiende lo que escribiste. Ahora imagina que alguien inventa un traductor que entiende «calienta la olla 2 a 230 grados» y lo convierte en «7 2 230». Escribir recetas se vuelve mucho más fácil. Eso pasó con los lenguajes de programación.

La historia avanzó por escalones:

- **Antes de las computadoras.** En 1843, Ada Lovelace publicó unas notas sobre la máquina analítica, una calculadora mecánica que Charles Babbage diseñó pero nunca terminó. Según el Computer History Museum, las notas traían la primera secuencia publicada de operaciones paso a paso para que una máquina resolviera un problema matemático. Por eso a Lovelace se la suele llamar la primera programadora.
- **Lenguaje de máquina.** Las primeras computadoras electrónicas, en los años cuarenta, se programaban con números, o directamente con cables e interruptores.
- **Lenguaje ensamblador** (*assembly language*). Cada instrucción de la máquina recibe un nombre corto, como `ADD` para sumar o `MOV` para mover. Un programa traduce esos nombres a números. Sigue siendo una instrucción de la máquina por línea, pero ya se puede leer.
- **El primer compilador.** En 1952, el equipo de Grace Hopper desarrolló el A-0, que la Universidad de Yale describe como el primer «compilador». Un **compilador** (*compiler*) es un programa que traduce un lenguaje pensado para personas al lenguaje de la máquina. El capítulo 2 explica cómo trabaja.
- **Lenguajes de alto nivel** (*high-level languages*). En 1957, IBM lanzó Fortran, un lenguaje para cálculos científicos creado por un equipo dirigido por John Backus. Por primera vez, mucha gente escribía fórmulas casi como en un cuaderno de matemáticas y dejaba que el compilador se ocupara de la máquina. Después vinieron cientos de lenguajes: C, Java, JavaScript, Go y, en 1991, Python.

Un lenguaje es «de alto nivel» cuando está lejos de los detalles de la máquina y cerca de cómo piensa una persona. «De bajo nivel» quiere decir lo contrario, no que sea peor: los lenguajes de bajo nivel se siguen usando donde importa cada instrucción, como en el programa que arranca una computadora o en el que controla un aparato pequeño.

*Diagrama: **La escalera de los lenguajes.** Tres escalones, de abajo hacia arriba, con la misma tarea en cada uno: sumar las dos primeras ventas de la tienda. Abajo, el lenguaje de máquina: filas de ceros y unos. En el medio, el ensamblador: tres líneas con instrucciones como `MOV` y `ADD`. Arriba, Python: una sola línea, `print(12.50 + 3.75)`. El código de máquina y el ensamblador son ilustrativos: cambian según el procesador. A la derecha, una flecha sube desde «más cerca de la máquina» hasta «más cerca de las personas». Debajo, una línea de tiempo con cuatro hitos: 1843, las notas de Ada Lovelace; 1952, el A-0 de Grace Hopper; 1957, Fortran; 1991, Python.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-3))

Todo lenguaje de programación tiene una **sintaxis** (*syntax*): las reglas de cómo se escribe, como la ortografía y la gramática de un idioma. Un idioma humano tolera errores: si escribes «ola, ke tal», igual te entienden. Un lenguaje de programación no. Una coma de más o un paréntesis de menos y la computadora no sabe qué hacer. Por eso el primer error que vas a ver, en unas secciones más, es un error de sintaxis.

## Pseudocódigo y diagramas de flujo: escribir el algoritmo antes del código

Ya escribiste un algoritmo en palabras. Hay dos maneras más ordenadas de hacerlo, que los programadores usan desde hace décadas para pensar antes de codificar.

La primera es el **pseudocódigo** (*pseudocode*): el algoritmo escrito en español, pero con una estructura parecida a la de un programa. Cada paso en una línea, con palabras fijas para lo que se repite: «si… entonces», «mientras», «mostrar». No es un lenguaje de programación, así que no tiene una sintaxis oficial: cada libro y cada equipo lo escribe a su manera. Lo importante es que no deje dudas. Este es el algoritmo de cobrar en pseudocódigo:

```
inicio
  anotar el precio de cada producto
  total ← suma de los precios
  si total ≥ 20 entonces
    total ← total − 5 % del total
  mostrar total
  recibir el pago y entregar el vuelto
  anotar la venta en el cuaderno
fin
```

La flecha `←` quiere decir «guarda en»: `total ← suma de los precios` se lee «guarda la suma de los precios con el nombre total». El capítulo 3 explica esa idea a fondo; por ahora basta con leerla así.

La segunda manera es el **diagrama de flujo** (*flowchart*): el algoritmo dibujado con figuras unidas por flechas. Cada figura tiene un significado fijo:

- El **óvalo** marca el inicio y el fin.
- El **rectángulo** es un paso que hace algo: sumar, descontar, anotar.
- El **paralelogramo** (un rectángulo inclinado) es un dato que entra o sale: los precios que se anotan, el total que se muestra.
- El **rombo** es una pregunta con dos salidas, sí o no. Según la respuesta, el camino sigue por una flecha o por la otra.

Las flechas dicen el orden. Se sigue el dibujo con el dedo, desde el óvalo de inicio, hasta llegar al de fin.

*Diagrama: **El diagrama de flujo de cobrar una venta.** De arriba hacia abajo: el óvalo «inicio»; el paralelogramo «anotar el precio de cada producto»; el rectángulo «sumar los precios: total»; el rombo «¿total ≥ 20 USD?». Por el «sí», a la derecha, el rectángulo «descontar el 5 %», que vuelve al camino principal; por el «no», el camino sigue recto. Luego, el paralelogramo «mostrar el total», el rectángulo «cobrar y dar el vuelto», el rectángulo «anotar la venta en el cuaderno» y el óvalo «fin». A la derecha, una leyenda con las cuatro figuras y qué significa cada una.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-4))

¿Cuál conviene usar? El diagrama se entiende de un vistazo y muestra muy bien los caminos que se separan. El pseudocódigo se escribe más rápido, cabe en cualquier lado y se parece más al código que vendrá después. En la práctica, la mayoría de los programadores escribe pseudocódigo en un papel, en una pizarra o como comentarios dentro del propio programa, y dibuja un diagrama cuando necesita explicarle el algoritmo a otra persona.

En el laboratorio, los pasos de cobrar están desordenados. Ordénalos y mira cómo el diagrama se arma con cada cambio. Después, pruébalo con una venta.

> **Laboratorio interactivo: De receta a diagrama: ordena los pasos para cobrar una venta y mira cómo se arma el diagrama de flujo**
>
> Los seis pasos de cobrar están mezclados. Muévelos con las flechas ▲ y ▼ hasta que el orden tenga sentido: el diagrama de flujo se redibuja con cada cambio, y la lectura avisa qué paso está antes de lo que necesita. Después elige una venta y pulsa «Seguir el diagrama»: el recorrido ilumina cada figura y muestra qué pasa con el total. Fíjate en que hay más de un orden correcto.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-lab-1

### Práctica (en el navegador): Dibuja el algoritmo de cerrar la caja en diagrams.net

Al final del día, Amparo cierra la caja: suma todas las ventas del día, cuenta el dinero del cajón y compara las dos cifras. Vas a escribir ese algoritmo en pseudocódigo y dibujarlo como diagrama de flujo con diagrams.net, una herramienta gratuita que funciona en el navegador y no pide registrarse.

1. Escribe en un papel el algoritmo de cerrar la caja, de cinco a ocho pasos. Incluye una pregunta: «¿el dinero del cajón es igual al total de las ventas?», con lo que hace Amparo en cada caso.
2. Abre app.diagrams.net. Si te pregunta dónde guardar, elige «Dispositivo» (*Device*) o «Decidir más tarde» (*Decide later*). Elige un diagrama en blanco.
3. En el panel de la izquierda, en la sección «Diagrama de flujo» (*Flowchart*), arrastra un óvalo para el inicio, rectángulos para los pasos, un rombo para la pregunta y otro óvalo para el fin. Haz doble clic en cada figura para escribirle su texto.
4. Une las figuras con flechas: acerca el ratón al borde de una figura y arrastra desde la flechita azul hasta la siguiente. Escribe «sí» y «no» en las dos flechas que salen del rombo.
5. Sigue el diagrama con el dedo, desde el inicio, por los dos caminos del rombo.

**Qué observar:** si pudiste llegar al fin por los dos caminos, el diagrama está completo. Si en algún punto no sabías hacia dónde seguir, faltaba una flecha o un paso; eso mismo le pasaría a la computadora. Fíjate también en que dibujar te obligó a decidir algo que el algoritmo en palabras quizás no decía: qué hace Amparo cuando el dinero no cuadra. Pensar ese caso antes de codificar es justamente programar.

## Por qué los ejemplos de este curso están en Python, y por qué las ideas sirven en cualquier lenguaje

Hay cientos de lenguajes de programación, y este curso usa uno para sus ejemplos: **Python**, creado por Guido van Rossum. Según la historia que él mismo publicó, empezó a escribirlo en diciembre de 1989 y lo hizo público en febrero de 1991. El nombre no viene de la serpiente: viene de *Monty Python's Flying Circus*, el programa de humor de la BBC que Van Rossum leía mientras lo creaba, como cuenta la documentación oficial.

El curso usa Python por cuatro razones:

- **Se lee casi como texto.** Tiene pocos símbolos y muchas palabras en inglés sencillo, como `print` (imprimir), `if` (si) o `while` (mientras). Un programa corto en Python se parece mucho a su pseudocódigo.
- **Se usa de verdad.** Con Python se hacen sitios web, análisis de datos, inteligencia artificial, automatización de tareas de oficina y programas científicos. No es un lenguaje de juguete para aprender: es una herramienta de trabajo.
- **Es libre y gratuito.** Cualquiera puede descargarlo de python.org, para Windows, macOS o Linux.
- **Corre en el navegador.** Los editores de este curso usan **Pyodide**, una versión de Python preparada para funcionar dentro de una página web. No tienes que instalar nada: el Python que corre en estas páginas está en tu navegador, no en un servidor.

Pero Python es solo el vehículo. Lo que aprendes en este curso es lo que comparten todos los lenguajes: guardar un valor, decidir, repetir, darle nombre a un paso y partir un problema grande en problemas pequeños. Cambia la forma de escribirlo, la sintaxis; la idea es la misma.

### En otros lenguajes

Así se muestra el total de las dos primeras ventas en Python:

```
print("Total:", 12.50 + 3.75, "USD")
```

En JavaScript, el lenguaje de las páginas web, la misma orden se llama `console.log`:

```
console.log("Total:", 12.50 + 3.75, "USD");
```

En Go, un lenguaje creado en Google, hace falta un poco más de ceremonia: decir que el programa es el principal y traer el paquete `fmt`, que es el que sabe escribir en la pantalla:

```
package main

import "fmt"

func main() {
	fmt.Println("Total:", 12.50+3.75, "USD")
}
```

Los tres muestran `Total: 16.25 USD`. Cambian las palabras y los signos; la idea, mostrar un texto y el resultado de una suma, es la misma. Cuando termines este curso, aprender JavaScript o Go será aprender otra sintaxis para ideas que ya conoces. Cada lenguaje tiene su curso en esta biblioteca: [Python](https://aaramirez.github.io/programacion-python/temario.html), [JavaScript](https://aaramirez.github.io/javascript/temario.html), [Go](https://aaramirez.github.io/go/temario.html) y [Rust](https://aaramirez.github.io/rust/temario.html).

## `print` y el primer programa, en esta misma página

Llegó el momento de escribir código. Este es el primer programa de la caja de Amparo:

```
print("Tienda Amparo")
print("Caja abierta")
print("Primera venta del día: 12,50 USD")
```

Al ejecutarlo, muestra:

```
Tienda Amparo
Caja abierta
Primera venta del día: 12,50 USD
```

Cada línea es una **instrucción** (*statement*): una orden para la computadora. Las tres usan `print`, que en Python muestra en la pantalla lo que le pongas entre paréntesis. `print` es una **función** (*function*): una orden con nombre que ya viene con el lenguaje. Para usarla se escribe su nombre y, entre paréntesis, lo que tiene que mostrar. En el capítulo 7 vas a escribir tus propias funciones.

> **Imagínalo así.** Un programa es como una lista de mandados que le dejas a alguien muy obediente y muy literal. Lee la primera línea, la hace; lee la segunda, la hace; y así hasta el final. Si le escribes «compra pan», compra pan. Si le escribes «compra pna», se queda parado en la puerta sin saber qué hacer.

Fíjate en tres detalles:

- **Las comillas.** `"Tienda Amparo"` es una **cadena de texto** (*string*): letras, espacios y signos que Python no interpreta, solo guarda y muestra tal cual. Las comillas marcan dónde empieza y dónde termina. Python acepta comillas dobles (`"…"`) o simples (`'…'`), siempre que abras y cierres con las mismas.
- **El orden.** Las líneas se ejecutan de arriba hacia abajo, una por una. Si cambias el orden de las instrucciones, cambia el orden de lo que aparece.
- **Las mayúsculas importan.** `print` y `Print` son palabras distintas para Python. Solo la primera existe.

¿Y qué pasa cuando algo está mal escrito? Si a la segunda línea le falta la comilla de cierre, Python no ejecuta nada y responde con un **mensaje de error** (*error message*):

```
print("Tienda Amparo")
print("Caja abierta)
```

```
  File "programa.py", line 2
    print("Caja abierta)
          ^
SyntaxError: unterminated string literal (detected at line 2)
```

Asusta la primera vez, pero dice tres cosas útiles. La primera línea dice en qué archivo y en qué línea encontró el problema: la 2. La segunda muestra esa línea, y el signo `^` apunta adonde empieza lo que no entendió. La última dice qué tipo de error es, `SyntaxError`, un **error de sintaxis** (*syntax error*), y por qué: una cadena de texto sin terminar (*unterminated string literal*). Faltó cerrar la comilla. Los mensajes de error de Python están en inglés; con las palabras clave alcanza para entenderlos, y el capítulo 12 enseña a leerlos completos.

*Diagrama: **Las partes de una instrucción `print`.** Arriba, en letra grande, `print("Tienda Amparo")`, con llaves que nombran cada parte: el nombre de la función (`print`), los paréntesis que encierran lo que se va a mostrar, las comillas que abren y cierran la cadena de texto y el texto mismo. Una flecha baja hasta una ventana de salida donde aparece `Tienda Amparo`, sin comillas. Debajo, la misma línea sin la comilla de cierre, con el `^` del mensaje de error señalando el lugar y el texto `SyntaxError`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-5))

Los errores no son un fracaso: son la forma en que la computadora te dice que no entendió. Todo programador ve decenas de mensajes de error por día. La diferencia entre quien empieza y quien tiene experiencia no es que el segundo no se equivoque: es que lee el mensaje con calma, antes de cambiar nada.

El laboratorio es un editor de Python que corre en tu navegador. Cambia el texto, agrega líneas y, sobre todo, rómpelo a propósito para conocer los errores antes de que te encuentren ellos a ti.

> **Laboratorio interactivo: El primer editor: cambia el mensaje de `print`, ejecútalo y rómpelo a propósito para ver qué responde**
>
> El programa de la caja, listo para editar. Pulsa «Ejecutar» y mira la salida. Después cambia los textos, agrega una línea con otro `print` o cambia el orden de las líneas. Los botones de abajo rompen el programa de cuatro maneras distintas; la lectura explica qué error apareció y qué significa. «Restaurar» devuelve el programa original. La primera vez, Python tarda unos segundos en descargarse.
>
> Rómpelo a propósito: cada botón cambia el programa original de una forma y lo ejecuta.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-lab-2

### Práctica (en el navegador): Tu propia tienda en el editor

Vas a usar el editor del laboratorio para escribir un programa con los datos de una tienda o un negocio que conozcas.

1. En el editor del laboratorio, borra todo y escribe una línea con `print` y el nombre de la tienda entre comillas. Pulsa «Ejecutar».
2. Agrega dos líneas más: una con lo que vende y otra con su horario. Ejecuta.
3. Agrega una línea que haga una cuenta: `print("Dos panes:", 0.25 + 0.25)`. Ejecuta.
4. Escribe la misma cuenta, pero entre comillas: `print("0.25 + 0.25")`. Ejecuta.
5. Cambia el orden de dos líneas y vuelve a ejecutar.

**Qué observar:** en el paso 3, Python muestra `Dos panes: 0.5`: hizo la suma y mostró el resultado, sin el cero final, porque para Python 0.5 y 0.50 son el mismo número. En el paso 4 muestra `0.25 + 0.25` tal cual, porque lo que está entre comillas es texto y Python no lo interpreta. Esa es la diferencia entre un texto y un número, que el capítulo 3 desarrolla. En el paso 5, la salida cambia de orden igual que las líneas: el programa se ejecuta de arriba hacia abajo.

## La caja de la tienda: el ejemplo que crece en todo el curso

**Amparo Galindo** es la dueña de **Tienda Amparo**, una tienda de barrio inventada para este curso. Vende ocho productos y lleva todas las cuentas en un cuaderno: cada venta en una línea, el total del día al pie de la página y, en otra hoja, cuánto le queda de cada producto. Quiere que la computadora lleve esas cuentas por ella. Ese programa, la **caja de la tienda**, es el ejemplo que recorre todo el curso.

| Código | Producto | Precio (USD) | Existencias |
|---|---|---|---|
| P01 | Pan | 0.25 | 120 |
| P02 | Leche | 1.10 | 30 |
| P03 | Huevos (docena) | 2.40 | 15 |
| P04 | Arroz (kilo) | 1.35 | 40 |
| P05 | Café (250 g) | 3.80 | 12 |
| P06 | Azúcar (kilo) | 1.20 | 25 |
| P07 | Jabón | 0.90 | 20 |
| P08 | Gaseosa (2 litros) | 1.75 | 18 |

Los precios están en dólares y escritos con punto decimal, como los escribe Python. En el texto del curso, los montos van con coma: 12,50 USD. Las reglas de la tienda también son inventadas: una venta de 20 USD o más lleva un descuento de 5 %, una venta de 0 USD o menos se rechaza, el impuesto es de 12 % y, cuando quedan menos de 5 unidades de un producto, el programa avisa que hay que reponerlo.

La primera versión de la caja ya hace una cuenta. Suma las dos primeras ventas del día:

```
print("Tienda Amparo")
print("Venta 1: 12,50 USD")
print("Venta 2: 3,75 USD")
print("Total:", 12.50 + 3.75, "USD")
```

```
Tienda Amparo
Venta 1: 12,50 USD
Venta 2: 3,75 USD
Total: 16.25 USD
```

La última línea le da a `print` tres cosas separadas por comas: un texto, una suma y otro texto. `print` las muestra en orden, con un espacio entre cada una. Mira la diferencia entre `"Venta 1: 12,50 USD"`, que es texto y se muestra tal cual, con su coma, y `12.50 + 3.75`, que son números, con punto decimal, y que Python suma antes de mostrar.

*Diagrama: **La caja crece capítulo a capítulo.** Una escalera de izquierda a derecha, con el cuaderno de Amparo encima del primer escalón. Cada escalón es una versión de la caja: suma dos ventas (capítulos 1 a 3), decide el descuento (4), cierra la caja con un bucle (5), funciones con nombre (7), el reporte de fin de día (8), los productos en listas y registros (9), buscar y ordenar (10), avisar los errores (12), sus primeras pruebas (13) y la caja completa (14). El primer escalón está resaltado: «aquí estás».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/01-que-es-programar.html#01-diagrama-6))

Cada capítulo agrega algo a la caja, con la idea nueva que enseña:

| Capítulo | Qué gana la caja |
|---|---|
| 1 a 3 | Muestra y suma dos ventas; después, las guarda con nombre y le pregunta los montos a Amparo |
| 4. Condiciones | Decide si una venta lleva descuento o si hay que rechazarla |
| 5. Bucles | Cierra la caja: pide ventas hasta que Amparo escribe «fin» |
| 7. Funciones | Cada tarea con su nombre: calcular el impuesto, aplicar el descuento |
| 8. Descomposición | El reporte de fin de día, partido en pasos pequeños |
| 9. Colecciones | Las ventas del día en una lista y los productos como registros |
| 10. Algoritmos sencillos | Busca un producto y ordena las ventas |
| 12. Errores | Avisa cuando algo sale mal en lugar de detenerse |
| 13. Primera prueba | Un programa que comprueba que la caja suma bien |
| 14. Proyecto final | Registra ventas, controla el inventario y da el reporte del día |

Todo se puede hacer en los editores de las páginas, sin instalar nada. Si prefieres correr los programas en tu computadora, el curso tiene un proyecto descargable con una carpeta por capítulo: [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip). Necesitas Python 3.11 o más nuevo, que se descarga gratis de python.org; la práctica que sigue muestra cómo correrlo.

### Práctica (en la terminal): Corre la caja en tu computadora

Vas a correr los programas del capítulo desde la terminal, la ventana donde se le escriben órdenes a la computadora. Necesitas Python instalado y el proyecto `caja-tienda` descomprimido. Si nunca usaste una terminal, el curso [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html) la explica desde cero.

1. Abre la carpeta `caja-tienda` y abre una terminal en ella. En Windows 11, haz clic derecho en un espacio vacío de la carpeta y elige «Abrir en Terminal». En macOS, haz clic derecho sobre la carpeta en el Finder y elige Servicios › Nueva terminal en la carpeta. En Linux, la mayoría de los exploradores de archivos tiene «Abrir en una terminal» en el menú del clic derecho.
2. Escribe los comandos de tu sistema, uno por uno, y pulsa Enter después de cada uno. El primero muestra la versión de Python; los otros corren los tres programas del capítulo.

```
# Windows
py --version
py cap01_que_es_programar/01_primera_venta.py
py cap01_que_es_programar/02_comilla_que_falta.py
py cap01_que_es_programar/03_dos_ventas.py

# macOS y Linux
python3 --version
python3 cap01_que_es_programar/01_primera_venta.py
python3 cap01_que_es_programar/02_comilla_que_falta.py
python3 cap01_que_es_programar/03_dos_ventas.py
```

3. Abre `02_comilla_que_falta.py` con un editor de texto, como el Bloc de notas o TextEdit, agrega la comilla que falta en la línea 4, guarda y vuelve a correrlo.

**Qué observar:** el primer comando muestra algo como `Python 3.13.1`; el número exacto depende de lo que instalaste, y tiene que ser 3.11 o más. Si dice que no encuentra el comando, Python no está instalado o no quedó en la ruta del sistema. El segundo programa no muestra ninguna línea de la tienda, solo el `SyntaxError` que señala la línea 4: Python no ejecutó ni siquiera la línea 3, que estaba bien. Por qué pasa eso es tema del capítulo 2. Con la comilla en su lugar, el programa muestra sus dos líneas. El tercero termina con `Total: 16.25 USD`, la misma suma que en la página.

> **En la práctica.** **La caja de verdad: los sistemas de punto de venta.** Lo que Amparo quiere ya existe como producto. En casi cualquier comercio, la caja es un **sistema de punto de venta** (*point of sale*, POS): un programa que registra cada venta, calcula el impuesto, descuenta del inventario, imprime el recibo y al final del día da el cierre de caja. Hay sistemas de punto de venta que se instalan en una computadora del local, otros que funcionan en una tableta o un teléfono y guardan los datos en internet, y otros integrados con la terminal de pago con tarjeta. Por dentro, todos están hechos de las mismas piezas que vas a escribir en este curso: valores guardados con nombre, decisiones, bucles, funciones, listas de productos, manejo de errores y pruebas. La diferencia está en el tamaño, no en las ideas.

## Lo que te llevas

**Escribir el algoritmo en palabras antes de escribirlo en código.** Un algoritmo es una lista de pasos precisos, en orden y que termina, y un programa es ese algoritmo escrito en un lenguaje de programación. Programar es todo el trabajo, de entender el problema a probar la solución; codificar es solo escribir el código, y muchos errores nacen antes, en el razonamiento. Los lenguajes subieron por escalones, del lenguaje de máquina al ensamblador y de ahí a los lenguajes de alto nivel, como Fortran en 1957 y Python en 1991, gracias a los compiladores que traducen por nosotros. El pseudocódigo y el diagrama de flujo, con su óvalo, su rectángulo, su paralelogramo y su rombo, sirven para pensar el algoritmo antes de codificarlo. En Python, `print` muestra en pantalla lo que va entre paréntesis; el texto va entre comillas y los números no. Un error de sintaxis no es un fracaso: es un mensaje que dice qué no se entendió y en qué línea. En el capítulo siguiente ves qué hace la computadora, por dentro, cuando ejecuta esas líneas.

## Pruébate

### Pruébate

- **¿Qué tres condiciones debe cumplir una lista de pasos para ser un algoritmo?**
  Respuesta: Cada paso tiene que ser preciso, los pasos tienen que ir en un orden definido y la lista tiene que terminar después de un número finito de pasos, con un resultado.
- **¿Qué diferencia hay entre programar y codificar?**
  Respuesta: Codificar es escribir el código, es decir, traducir a un lenguaje un algoritmo que ya existe. Programar es todo el trabajo: entender el problema, inventar el algoritmo, codificarlo, probarlo y corregirlo.
- **En un diagrama de flujo, ¿qué figura representa una pregunta y cuántas salidas tiene?**
  Respuesta: El rombo, con dos salidas: una para el sí y otra para el no.
- **¿Qué muestran `print("12.50 + 3.75")` y `print(12.50 + 3.75)`?**
  Respuesta: El primero muestra el texto `12.50 + 3.75` tal cual, porque está entre comillas. El segundo muestra `16.25`, porque Python hace la suma.
- **En un mensaje de error de Python, ¿dónde está el tipo de error y dónde la línea en que ocurrió?**
  Respuesta: El tipo de error está en la última línea, por ejemplo `SyntaxError`. La línea aparece al principio, después del nombre del archivo, como `line 2`.
- **¿Por qué un lenguaje como Python se llama «de alto nivel»?**
  Respuesta: Porque está lejos de los detalles de la máquina y cerca de cómo piensa y escribe una persona. Un compilador o un intérprete se ocupa de traducirlo a las instrucciones de la máquina.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el sistema binario y por qué las computadoras guardan todo como ceros y unos?
   Pista: busca «sistema binario» y «bit».
2. ¿Qué era la máquina analítica de Charles Babbage y por qué nunca se terminó de construir?
   Pista: busca en el sitio del Computer History Museum o del Science Museum de Londres.
3. ¿Qué es WebAssembly y cómo hace Pyodide para que Python corra dentro de un navegador?
   Pista: busca «WebAssembly» en MDN y la página «What is Pyodide» en pyodide.org.
4. ¿Qué es Scratch y en qué se diferencia un lenguaje de bloques de uno que se escribe?
   Pista: busca «programación por bloques».
5. ¿Qué es la Python Software Foundation y quién decide cómo cambia Python de una versión a otra?
   Pista: busca «PEP Python» y «Python Steering Council».

## Para saber más

### Para saber más

- [El tutorial de Python](https://docs.python.org/es/3/tutorial/) · el tutorial oficial de Python, traducido al español; su capítulo 3 muestra Python como calculadora
- [Ada Lovelace](https://www.computerhistory.org/babbage/adalovelace/) · la biografía de Ada Lovelace y sus notas sobre la máquina analítica, en el Computer History Museum, en inglés
- [Fortran](https://www.ibm.com/history/fortran) · la historia del primer lenguaje de alto nivel de uso amplio, contada por IBM, en inglés
- [A Brief Timeline of Python](https://python-history.blogspot.com/2009/01/brief-timeline-of-python.html) · las primeras fechas de Python, contadas por su creador, Guido van Rossum, en inglés
