---
titulo: "Cómo se ejecuta un programa"
curso: "Fundamentos de programación"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cómo se ejecuta un programa

*Escribes cinco líneas, pulsas «Ejecutar» y aparece el resultado. En el medio pasan muchas cosas. Este capítulo abre la computadora y la reduce a cuatro piezas: procesador, memoria, almacenamiento y entrada y salida. Ejecutas un programa en una computadora de juguete para ver cómo viajan los datos entre la memoria y el procesador, conoces las dos formas de traducir tu código al idioma de la máquina, el intérprete y el compilador, y descubres en qué momento se entera cada uno de un error. Al final conoces el entorno donde se programa: el editor, la consola y dónde corre cada cosa, también en esta página.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html.

## La computadora en cuatro piezas: procesador, memoria, almacenamiento y entrada y salida

En el capítulo 1 escribiste tu primer programa y lo ejecutaste. Ahora la pregunta es qué hizo la computadora con esas líneas. Para responderla no hace falta saber de electrónica. Alcanza con conocer cuatro piezas y qué hace cada una.

> **Imagínalo así.** Piensa en Tienda Amparo un día cualquiera. Amparo es la que hace el trabajo: suma, cobra, decide. Sobre el mostrador tiene lo que está usando en ese momento: el cuaderno abierto en la página del día, la calculadora, el billete que le acaban de dar. Cuando cierra, despeja el mostrador. En la trastienda guarda todo lo demás: los cuadernos de meses anteriores, las cajas de productos, las facturas. Ahí las cosas duran, pero ir a buscarlas toma tiempo. Y la tienda tiene una puerta por donde entran los pedidos de las clientas y salen los productos y los recibos.

Una computadora tiene esas mismas cuatro piezas:

- El **procesador** (*processor*, o CPU, de *central processing unit*, unidad central de procesamiento) es Amparo: el que ejecuta las instrucciones. Hace cosas muy simples, como sumar dos números, compararlos o copiarlos de un lugar a otro, pero muy rápido: un procesador actual ejecuta miles de millones de instrucciones simples por segundo.
- La **memoria** (*memory*, o RAM, de *random access memory*, memoria de acceso aleatorio) es el mostrador: donde están el programa que se está ejecutando y los datos que usa. El procesador la alcanza enseguida. Pero es **volátil** (*volatile*): cuando se apaga la computadora, se borra.
- El **almacenamiento** (*storage*) es la trastienda: el disco de la computadora, que hoy suele ser una unidad de estado sólido (*solid-state drive*, SSD). Ahí viven tus archivos, también los programas que escribes, y no se borran al apagar. Es más lento que la memoria, así que para ejecutar un programa, primero se copia del almacenamiento a la memoria.
- La **entrada y salida** (*input/output*, E/S) es la puerta: todo lo que comunica la computadora con el mundo. Por la entrada llegan datos: el teclado, el ratón, la pantalla táctil, el micrófono, la red. Por la salida se van: la pantalla, los parlantes, la impresora, la red otra vez.

*Diagrama: **La computadora en cuatro piezas.** En el centro, el procesador, unido por flechas de ida y vuelta a la memoria, a su derecha. Abajo, el almacenamiento, unido a la memoria con una flecha que dice «se copia para ejecutar». A la izquierda, la entrada (teclado, ratón, red) con una flecha hacia el procesador, y la salida (pantalla, impresora, red) con una flecha que sale de él. Junto a cada pieza, su papel en la tienda: Amparo, el mostrador, la trastienda y la puerta. Notas debajo: la memoria es rápida y se borra al apagar; el almacenamiento es más lento y guarda los datos aunque se vaya la luz.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-diagrama-1))

Con estas cuatro piezas se entiende lo que pasa cuando haces doble clic en un programa. El archivo del programa está en el almacenamiento. El sistema lo copia a la memoria. El procesador lee de la memoria la primera instrucción y la ejecuta, después la segunda, y así. Si el programa necesita un dato del teclado, lo pide a la entrada. Si tiene que mostrar algo, lo manda a la salida. Y si quiere que algo dure después de apagar, lo guarda en el almacenamiento.

Eso también explica algo que le pasa a todo el mundo alguna vez: si se corta la luz mientras escribes un documento, pierdes lo que no habías guardado. Estaba en la memoria, el mostrador, y no había llegado a la trastienda.

## El modelo entrada, proceso y salida

Casi cualquier programa, del más chico al más grande, se puede describir con tres palabras: recibe algo, lo transforma y entrega un resultado. Es el **modelo entrada, proceso y salida** (*input-process-output model*, o IPO).

> **Imagínalo así.** Una licuadora: entran frutas, leche y hielo; se licúan; sale un batido. Si cambias lo que entra, cambia lo que sale, pero el proceso es el mismo. Y si el proceso está mal, por ejemplo si te olvidas de tapar el vaso, el resultado es un desastre aunque las frutas estuvieran perfectas.

La caja de Amparo encaja en el modelo. La **entrada** son los montos de las ventas, que Amparo escribe con el teclado. El **proceso** es la suma. La **salida** es el total, que aparece en la pantalla. Un cajero automático también: entran la tarjeta, la clave y el monto; el proceso verifica la clave, revisa el saldo y lo descuenta; salen los billetes y el recibo. Y una aplicación de mapas: entran el lugar donde estás y adonde quieres ir; el proceso busca el camino más corto; sale la ruta dibujada.

*Diagrama: **Entrada, proceso y salida.** Tres cajas de izquierda a derecha unidas por flechas: entrada, proceso y salida. Arriba, la caja de la tienda: entran 12,50 y 3,75; el proceso suma; sale «Total: 16.25». Debajo, dos ejemplos más con la misma forma: el cajero automático (tarjeta, clave y monto; verificar y descontar; billetes y recibo) y la aplicación de mapas (dónde estás y adónde vas; buscar el camino; la ruta). Una nota: el proceso es el algoritmo, y es lo que escribe quien programa.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-diagrama-2))

El modelo sirve para empezar a pensar cualquier programa. Antes de escribir una línea, conviene responder tres preguntas: ¿qué datos necesito?, ¿qué tengo que hacer con ellos?, ¿qué tengo que mostrar? Si no sabes responder alguna, todavía no entiendes el problema, y es mejor darte cuenta ahora que después de cien líneas.

Las cuatro piezas de la computadora participan en las tres etapas. Los datos llegan por la entrada, se guardan en la memoria, el procesador los transforma y el resultado sale por la salida. El laboratorio lo muestra con una computadora de juguete, mucho más simple que una real, pero con las mismas piezas.

La computadora de juguete tiene una memoria de ocho **celdas** (*cells*), numeradas del 0 al 7. El número de cada celda es su **dirección** (*address*), como el número de una casilla de correo. En las primeras seis celdas está el programa, una instrucción por celda; en las dos últimas, los datos. Esa es una idea central de las computadoras de hoy: el programa y los datos viven juntos en la misma memoria. El procesador tiene tres casilleros propios, que se llaman **registros** (*registers*): el **contador de programa** (*program counter*), que dice en qué celda está la próxima instrucción; el **registro de instrucción**, que guarda la instrucción que se está ejecutando, y el **acumulador** (*accumulator*), donde se hacen las cuentas.

El programa tiene cinco instrucciones y una sexta que le dice que pare:

```
celda 0   LEER 6      lee un número de la entrada y lo guarda en la celda 6
celda 1   LEER 7      lee otro número y lo guarda en la celda 7
celda 2   CARGAR 6    copia el número de la celda 6 al acumulador
celda 3   SUMAR 7     suma al acumulador el número de la celda 7
celda 4   MOSTRAR     manda el acumulador a la salida
celda 5   PARAR       termina
```

> **Laboratorio interactivo: La computadora de juguete: ejecuta un programa de cinco instrucciones y mira cómo se mueven los datos entre memoria y procesador**
>
> Pulsa «Paso» para avanzar: cada instrucción tiene dos tiempos, buscarla en la memoria y ejecutarla. Las celdas y los registros que cambian se iluminan, y la lectura dice qué dato viajó y de dónde a dónde. Cambia las dos ventas de la entrada y vuelve a empezar. Después elige otra versión del programa: con dos instrucciones cambiadas de orden o sin la instrucción PARAR, y mira qué sale. La computadora es una simulación: las reales tienen miles de millones de celdas y cientos de instrucciones distintas.
>
> El contador dice en qué celda está la próxima instrucción.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-lab-1

## Código fuente, intérprete y compilador: dos formas de llegar a la máquina

Hay un problema. El procesador solo entiende instrucciones como las de la computadora de juguete, escritas como números. Pero tú escribiste `print("Tienda Amparo")`. Alguien tiene que traducir.

El texto que escribes en un lenguaje de programación se llama **código fuente** (*source code*): la fuente de la que sale todo lo demás. Se guarda en un archivo de texto común; en Python, con la extensión `.py`. Para que la computadora lo ejecute, hay dos formas de traducirlo.

> **Imagínalo así.** Imagina que Amparo recibe una carta en japonés con instrucciones para preparar un pedido grande. Tiene dos opciones. La primera: llamar a un intérprete que le vaya leyendo la carta en voz alta, frase por frase, en español; Amparo hace cada cosa en cuanto la escucha. La segunda: mandar la carta a un traductor, esperar a que la devuelva traducida completa y recién entonces ponerse a trabajar. Con el intérprete empieza enseguida, pero necesita al intérprete al lado cada vez. Con el traductor espera al principio, pero después tiene la traducción para siempre, y el traductor, al leer todo, le avisa antes de empezar si una frase no tiene sentido.

Un **intérprete** (*interpreter*) es un programa que lee tu código fuente y lo ejecuta, instrucción por instrucción. No produce ningún archivo nuevo: cada vez que quieras correr el programa, necesitas el código fuente y el intérprete. Un **compilador** (*compiler*), en cambio, traduce todo el código fuente de una vez, antes de ejecutar nada, y produce un **archivo ejecutable** (*executable*): el programa ya traducido al idioma de la máquina. Después, ese archivo se ejecuta solo, sin el compilador y sin el código fuente. Cuando haces doble clic en una aplicación instalada, estás ejecutando un archivo que alguien compiló.

La diferencia más visible está en los errores. El compilador lee el programa entero antes de ejecutarlo, así que encuentra muchos errores antes de que corra una sola línea. El intérprete descubre un error recién cuando llega a la línea que lo tiene; las anteriores ya se ejecutaron.

*Diagrama: **Intérprete frente a compilador.** Dos franjas. Arriba, el intérprete: el código fuente entra al intérprete, que toma una línea, la ejecuta y vuelve por la siguiente, en un ciclo; la salida aparece de a poco. Abajo, el compilador: el código fuente entra entero al compilador, que produce un archivo ejecutable; el ejecutable corre después, por separado, y da la salida. Debajo de cada franja, ejemplos de lenguajes: C, Go y Rust se compilan; Python y JavaScript se interpretan. Al pie, el camino de Python: el código fuente se traduce entero a bytecode y una máquina virtual lo ejecuta instrucción por instrucción.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-diagrama-3))

Lenguajes como C, Go y Rust se compilan. Python y JavaScript se suelen llamar interpretados. Pero la línea entre los dos no es tan nítida. El intérprete de Python que se descarga de python.org, que se llama CPython, trabaja en dos tiempos. Primero traduce el archivo entero a **bytecode** (*bytecode*, código de bytes): instrucciones simples, parecidas a las de la computadora de juguete, que no son las del procesador sino las de un procesador imaginario. Después, una **máquina virtual** (*virtual machine*), que es un programa, ejecuta ese bytecode instrucción por instrucción. Los navegadores hacen algo parecido con JavaScript, e incluso lo compilan al idioma de la máquina mientras lo ejecutan, para que corra más rápido.

¿Y eso importa? Sí, porque explica cuándo se entera Python de cada error. En la primera traducción, Python revisa que todo el archivo esté bien escrito. Si encuentra un error de sintaxis, como un paréntesis sin cerrar, se detiene sin ejecutar nada, como un compilador. Pero otros errores, como un nombre mal escrito, solo aparecen al ejecutar la línea que lo tiene, como en un intérprete. Mira este programa, el de las dos ventas en cinco líneas:

```
print("Abriendo la caja")
print("Venta 1: 12,50 USD")
print("Venta 2: 3,75 USD")
print("Total:", 12.50 + 3.75)
print("Caja cerrada")
```

Si a la línea 4 le falta el paréntesis de cierre, Python no muestra nada de la tienda, ni siquiera «Abriendo la caja»:

```
  File "programa.py", line 4
    print("Total:", 12.50 + 3.75
         ^
SyntaxError: '(' was never closed
```

Si en la línea 4 dice `prnt` en lugar de `print`, Python ejecuta las tres primeras líneas y se detiene en la cuarta:

```
Abriendo la caja
Venta 1: 12,50 USD
Venta 2: 3,75 USD
Traceback (most recent call last):
  File "programa.py", line 4, in <module>
    prnt("Total:", 12.50 + 3.75)
    ^^^^
NameError: name 'prnt' is not defined. Did you mean: 'print'?
```

Un **error de nombre** (`NameError`) significa que Python no conoce esa palabra. `prnt` está bien escrito como palabra suelta, así que pasa la traducción; el problema aparece al buscar qué es `prnt` para ejecutarlo. Python, además, sugiere lo que quizás quisiste decir: *Did you mean: 'print'?*, «¿quisiste decir print?». El capítulo 12 trata las familias de errores a fondo.

El laboratorio pone las dos formas de traducir lado a lado, con el mismo programa y el mismo error en la línea 4, y al final te deja comprobar qué hace Python de verdad.

> **Laboratorio interactivo: Intérprete frente a compilador: el mismo programa con un error en la línea 4, y en qué momento se entera cada uno**
>
> Elige el programa: sin errores, con un paréntesis que falta en la línea 4 o con `prnt` en la línea 4. Pulsa «Paso» y mira avanzar a los dos al mismo tiempo: el intérprete ejecuta una línea por paso; el compilador primero revisa todo y solo después ejecuta. La lectura cuenta cuántas líneas alcanzó a ejecutar cada uno antes de enterarse del error. El intérprete y el compilador del laboratorio son simulaciones. El botón «Comprobar con Python» corre el mismo programa en el Python de verdad.
>
> lee una línea y la ejecuta, una por paso
>
> primero revisa todo; si no hay errores, después ejecuta
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-lab-2

### Práctica (en la terminal): Pídele a Python que traduzca sin ejecutar

Vas a usar `py_compile`, una herramienta que trae Python, para hacer solo la primera traducción, sin ejecutar el programa. Necesitas Python 3.11 o más nuevo y el proyecto `caja-tienda` descomprimido; abre una terminal en la carpeta `caja-tienda`, como en la práctica del capítulo 1.

```
# Windows
py cap02_como_se_ejecuta/02_error_de_sintaxis.py
py -m py_compile cap02_como_se_ejecuta/02_error_de_sintaxis.py
py cap02_como_se_ejecuta/03_error_de_nombre.py
py -m py_compile cap02_como_se_ejecuta/03_error_de_nombre.py

# macOS y Linux
python3 cap02_como_se_ejecuta/02_error_de_sintaxis.py
python3 -m py_compile cap02_como_se_ejecuta/02_error_de_sintaxis.py
python3 cap02_como_se_ejecuta/03_error_de_nombre.py
python3 -m py_compile cap02_como_se_ejecuta/03_error_de_nombre.py
```

1. Corre los cuatro comandos, uno por uno, y anota qué muestra cada uno.
2. Abre la carpeta `cap02_como_se_ejecuta` en el explorador de archivos y busca una carpeta nueva, `__pycache__`.

**Qué observar:** el programa con el paréntesis que falta da el mismo `SyntaxError` cuando lo corres y cuando solo lo traduces, sin ejecutar ninguna línea: el error se encuentra en la traducción. El programa con `prnt`, al correrlo, muestra tres líneas y después el `NameError`; al traducirlo, no muestra nada, porque para la traducción `prnt` es un nombre como cualquier otro. Dentro de `__pycache__` quedó un archivo que termina en `.pyc`: es el bytecode de `03_error_de_nombre.py`, la traducción que la máquina virtual ejecutaría. Del programa con el error de sintaxis no hay `.pyc`, porque la traducción falló. Puedes borrar la carpeta `__pycache__` sin problema: Python la vuelve a crear cuando la necesita.

### En otros lenguajes

En JavaScript pasa lo mismo que en Python. Si el programa de cinco líneas, escrito con `console.log`, tiene un paréntesis sin cerrar en la línea 4, Node.js (el programa que ejecuta JavaScript fuera del navegador) responde `SyntaxError: missing ) after argument list` sin mostrar nada. Si la línea 4 dice `consle.log`, muestra las tres primeras líneas y después `ReferenceError: consle is not defined`. Go, en cambio, es un lenguaje compilado: con `prnt` en la línea 4, el compilador se niega a producir el ejecutable y avisa `undefined: prnt` antes de ejecutar nada. En Go, los dos errores se descubren antes de correr el programa.

## Una instrucción a la vez: el programa como una secuencia que avanza

Volvamos a la computadora de juguete. Cada paso del laboratorio tenía dos tiempos: buscar la instrucción en la memoria y ejecutarla. Un procesador real hace eso mismo, una y otra vez, mientras la computadora está encendida. Se llama el **ciclo de instrucción** (*instruction cycle*), y tiene tres tiempos:

1. **Buscar** (*fetch*): el procesador mira el contador de programa, va a esa celda de la memoria, copia la instrucción a su registro de instrucción y le suma uno al contador, para que apunte a la siguiente.
2. **Decodificar** (*decode*): el procesador mira qué instrucción es y qué necesita: sumar, copiar, leer de la entrada.
3. **Ejecutar** (*execute*): la hace. Puede mover un dato de la memoria a un registro, hacer una cuenta, mandar algo a la salida o cambiar el contador de programa.

> **Imagínalo así.** Piensa en alguien que sigue una receta con el dedo sobre el papel. Lee el paso donde está el dedo, entiende qué pide, lo hace y baja el dedo al paso siguiente. Nunca hace dos pasos a la vez y nunca se salta uno, salvo que la receta lo diga: «si la masa está muy seca, vuelve al paso 3». El dedo es el contador de programa.

*Diagrama: **El ciclo de instrucción.** Tres cajas en círculo: buscar, decodificar y ejecutar, unidas por flechas que vuelven a empezar. Al lado, la memoria de la computadora de juguete con sus ocho celdas y, apuntando a la celda 2, una flecha que sale del contador de programa. Debajo, una nota por cada tiempo: buscar copia la instrucción de la celda 2 (CARGAR 6) y pasa el contador a 3; decodificar descubre que hay que copiar la celda 6 al acumulador; ejecutar copia el 12.50. A la derecha de la memoria, una flecha punteada que salta hacia atrás, con la nota «un salto cambia el contador a otra celda: así se decide (capítulo 4) y se repite (capítulo 5)».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-diagrama-4))

De ahí sale la idea más importante del capítulo, y el patrón que te llevas: un programa es una secuencia de instrucciones que se ejecutan una a la vez, en orden, al pie de la letra. La computadora no mira el programa entero para entender qué quisiste hacer. No sabe que es una caja de una tienda. Solo sabe cuál es la próxima instrucción.

Lo mismo pasa con Python, un nivel más arriba. Cada línea de tu programa se convierte en varias instrucciones de bytecode, y cada instrucción de bytecode en muchas del procesador, pero desde tu punto de vista Python ejecuta tus líneas una a la vez, de arriba hacia abajo. Por eso, en el laboratorio del capítulo 1, cambiar el orden de las líneas cambió el orden de la salida.

¿Y si las instrucciones solo avanzan, cómo hace un programa para decidir o para repetir? Con instrucciones especiales que cambian el contador de programa: en lugar de pasar a la siguiente, saltan a otra. Un salto hacia adelante, si se cumple una condición, sirve para saltear un paso; eso es una decisión, y es el tema del capítulo 4. Un salto hacia atrás sirve para repetir pasos; eso es un bucle, y es el tema del capítulo 5. El resto del curso está hecho de esa idea simple.

### Práctica (en el navegador): Mira el programa avanzar en Python Tutor

Python Tutor es un sitio público y gratuito que ejecuta programas de Python paso a paso y dibuja lo que pasa. No pide registrarse. Vas a mirar cómo avanza el programa de cinco líneas.

1. Abre pythontutor.com y elige la opción para visualizar código de Python (*Visualize Python code*).
2. Escribe o pega el programa de cinco líneas de esta sección, el que no tiene errores.
3. Pulsa *Visualize Execution*. Aparecen el código con dos flechas a la izquierda y, a la derecha, la salida.
4. Pulsa *Next* una vez por línea y mira qué aparece en la salida (*Print output*) con cada paso.
5. Pulsa *Edit this code*, cambia `print` por `prnt` en la línea 4 y vuelve a visualizar. Avanza hasta el final.

**Qué observar:** la flecha roja marca la próxima línea que se va a ejecutar, y la verde clara, la que se acaba de ejecutar: es el contador de programa de Python. Cada *Next* agrega una línea a la salida, nunca dos. Con `prnt`, las tres primeras líneas se ejecutan bien y en el cuarto paso aparece el `NameError`; la línea 5 nunca se ejecuta. En el capítulo 6 vas a usar esta forma de mirar un programa, la traza, para encontrar errores.

## El entorno de programación: editor, consola y dónde corre cada cosa

Para programar hacen falta tres cosas: un lugar donde escribir el código, un programa que lo ejecute y un lugar donde ver el resultado. Ese conjunto se llama el **entorno de programación** (*programming environment*).

> **Imagínalo así.** Una cocina tiene una mesada donde se prepara todo, un horno que cocina y una ventanita por donde salen los platos. Puedes tenerlo todo en una cocina profesional de un solo bloque, o una mesa por un lado y un horno por otro. La comida es la misma; cambia la comodidad.

Las piezas del entorno son estas:

- El **editor de código** (*code editor*) es donde escribes el código fuente y lo guardas en un archivo `.py`. Sirve cualquier editor de texto plano, hasta el Bloc de notas, pero un editor de código colorea las palabras del lenguaje, numera las líneas y marca algunos errores mientras escribes. El más usado hoy es Visual Studio Code, gratuito.
- El **intérprete** es el programa `python` (en Windows también `py`, y en macOS y Linux, `python3`), que lee el archivo y lo ejecuta.
- La **consola** (*console*), también llamada terminal, es la ventana de texto donde escribes la orden para ejecutar el programa y donde aparece lo que muestra `print`. Ahí también llegan los mensajes de error.

Hay una forma más de usar Python: el **intérprete interactivo** (*interactive interpreter*, o REPL, de *read-eval-print loop*, el ciclo de leer, evaluar y mostrar). Si escribes `python` en la consola sin el nombre de un archivo, Python muestra el signo `>>>` y espera. Escribes una línea, pulsas Enter y te responde enseguida. Es ideal para probar algo rápido, como una cuenta. Lo que escribes ahí no se guarda en ningún archivo.

Muchos programadores usan un **entorno de desarrollo integrado** (*integrated development environment*, IDE): un solo programa que junta el editor, la consola y otras herramientas, como el depurador, que ejecuta paso a paso. Python trae uno sencillo, IDLE. Thonny es otro, gratuito y pensado para quien empieza. Visual Studio Code, con su extensión de Python, funciona casi como un IDE.

*Diagrama: **El entorno de programación y dónde corre cada cosa.** Dos franjas. Arriba, «en tu computadora»: el editor, donde escribes y guardas `03_dos_ventas.py`; el archivo, en el almacenamiento; el intérprete `python`, que lo lee y lo ejecuta; y la consola, donde aparece `Total: 16.25 USD`. Abajo, «en esta página»: el editor del laboratorio, el navegador, que descargó Pyodide, y la caja de salida. Una nota en la franja de abajo: el código no viaja a ningún servidor; Python corre dentro de tu navegador.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/02-como-se-ejecuta.html#02-diagrama-5))

¿Y en las páginas de este curso, dónde corre Python? En tu navegador. La primera vez que pulsas «Ejecutar», la página descarga Pyodide, un Python completo preparado para funcionar dentro de un navegador. Por eso tarda unos segundos la primera vez y después responde enseguida. Tu código no viaja a ningún servidor: lo traduce y lo ejecuta tu propia computadora, dentro de la pestaña. En el editor de la página, tu programa se llama `programa.py`, y ese es el nombre que verás en los mensajes de error.

En el trabajo, el mismo código puede correr en lugares muy distintos: en la computadora de quien lo escribe, mientras lo prueba; en un servidor de la empresa o en la nube, donde atiende a miles de personas; en el teléfono de una clienta, o en el navegador, como aquí. Las cuatro piezas son las mismas en todos; cambia el tamaño.

### Práctica (en la terminal): Usa Python como calculadora en el intérprete interactivo

Vas a abrir el intérprete interactivo, hacer unas cuentas de la tienda y salir. Necesitas Python instalado. Abre una terminal en cualquier carpeta.

```
# Windows
py

# macOS y Linux
python3
```

1. Aparece un saludo con la versión de Python y el signo `>>>`. Escribe estas líneas, una por vez, y pulsa Enter después de cada una:

```
12.50 + 3.75
print("Total:", 12.50 + 3.75)
0.25 * 4
prnt("hola")
exit()
```

2. Con la última, `exit()`, sales del intérprete y vuelves a la consola.

**Qué observar:** en el intérprete no hace falta `print` para ver una cuenta: escribes `12.50 + 3.75` y responde `16.25`. Con `print`, muestra la línea completa, `Total: 16.25`. `0.25 * 4` da `1.0`, el precio de cuatro panes; el asterisco es el signo de multiplicar. `prnt("hola")` da el mismo `NameError` del laboratorio, pero el intérprete no se cierra: sigue esperando la próxima línea. Nada de lo que escribiste quedó guardado: para eso están los archivos `.py`.

> **En la práctica.** **«En mi computadora funciona».** Es una frase famosa entre programadores, y tiene que ver con este capítulo. Un programa no corre solo: corre en un entorno, con una versión del intérprete, un sistema operativo y unos archivos alrededor. Si el programa funciona en la computadora de quien lo escribió y falla en la de otra persona, casi siempre la diferencia está en el entorno: otra versión de Python, un archivo que no está, una carpeta distinta. Por eso los equipos de software escriben qué versión necesita cada programa, como hace este curso al pedir Python 3.11 o más nuevo, y usan herramientas que arman el mismo entorno en todas las máquinas. El curso de [Programación en Python](https://aaramirez.github.io/programacion-python/temario.html) enseña a armar ese entorno con los entornos virtuales.

## La arquitectura a fondo está en Arquitectura del computador, y la terminal en Línea de comandos y PowerShell

Este capítulo simplificó a propósito. Una computadora real tiene varios niveles de memoria, procesadores con varios núcleos que ejecutan instrucciones al mismo tiempo y un sistema operativo que reparte el procesador entre muchos programas. Para escribir buenos programas en cualquier lenguaje no hace falta más que las cuatro piezas y el ciclo de instrucción. Si quieres ver cómo está hecho un procesador por dentro, cómo se guardan los números en binario, qué es la memoria caché o cómo se escribe en ensamblador, el curso [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html) lo explica a fondo.

Tampoco hace falta dominar la terminal para seguir este curso: todo se puede hacer en los editores de las páginas, y las prácticas de terminal dan cada comando listo para copiar. Si quieres moverte con soltura entre carpetas, ejecutar programas y automatizar tareas desde la consola, en Windows, macOS o Linux, el curso [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/temario.html) empieza desde cero. Y cómo trabaja un compilador por dentro, del texto al ejecutable, es el tema del curso [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

## Lo que te llevas

**Un programa es una secuencia de instrucciones que la computadora sigue al pie de la letra.** La computadora tiene cuatro piezas: el procesador, que ejecuta; la memoria, rápida y volátil, donde están el programa y sus datos mientras corre; el almacenamiento, donde los archivos duran, y la entrada y la salida, que la comunican con el mundo. Casi cualquier programa se piensa como entrada, proceso y salida. El procesador repite sin parar el ciclo de buscar, decodificar y ejecutar, guiado por el contador de programa, y solo los saltos lo hacen cambiar de camino. El código fuente se traduce de dos formas: el compilador traduce todo antes de ejecutar y produce un ejecutable; el intérprete ejecuta línea por línea. Python está en el medio: traduce el archivo entero a bytecode, así que un error de sintaxis frena todo, y después lo ejecuta línea por línea, así que un nombre mal escrito aparece recién al llegar a su línea. El entorno de programación junta el editor, el intérprete y la consola; en esta página, Python corre dentro de tu navegador. En el capítulo siguiente, la caja de Amparo empieza a guardar sus ventas con nombre: las variables.

## Pruébate

### Pruébate

- **Escribes un documento, se corta la luz y pierdes lo último que escribiste. ¿En qué pieza de la computadora estaba y por qué se perdió?**
  Respuesta: Estaba en la memoria, que es volátil: se borra al apagarse la computadora. Lo que ya habías guardado estaba en el almacenamiento, que no se borra.
- **¿Cuáles son la entrada, el proceso y la salida de la caja de Amparo?**
  Respuesta: La entrada son los montos de las ventas; el proceso es la suma; la salida es el total que aparece en la pantalla.
- **¿Para qué sirve el contador de programa?**
  Respuesta: Dice en qué celda de la memoria está la próxima instrucción. Después de buscarla, el procesador le suma uno; una instrucción de salto lo cambia a otra celda.
- **¿Qué diferencia hay entre un compilador y un intérprete?**
  Respuesta: El compilador traduce todo el código fuente antes de ejecutar y produce un archivo ejecutable que corre solo. El intérprete lee el código y lo ejecuta instrucción por instrucción, sin producir un ejecutable.
- **Un programa de Python tiene un error de sintaxis en la línea 4. ¿Cuántas líneas ejecuta antes de mostrar el error? ¿Y si el error es un nombre mal escrito?**
  Respuesta: Con el error de sintaxis, ninguna: Python traduce el archivo entero a bytecode antes de ejecutar y la traducción falla. Con el nombre mal escrito, ejecuta las líneas 1 a 3 y se detiene en la 4, porque los nombres se buscan al ejecutar.
- **¿Dónde corre el Python de los editores de esta página?**
  Respuesta: En tu navegador. La página descarga Pyodide y ejecuta el código en tu computadora, sin mandarlo a un servidor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa que un procesador funcione a 3 GHz, y por qué esa cifra sola no dice qué tan rápido es?
   Pista: busca «frecuencia de reloj» y «instrucciones por ciclo».
2. ¿Qué es la arquitectura de Von Neumann y quién propuso guardar el programa y los datos en la misma memoria?
   Pista: busca «arquitectura de von Neumann» y «programa almacenado».
3. ¿Qué es la memoria caché y por qué los procesadores tienen varios niveles?
   Pista: busca «caché L1 L2 L3».
4. ¿Qué es la compilación justo a tiempo (*just-in-time*, JIT) y qué lenguajes la usan?
   Pista: busca «compilación JIT» y el motor V8 de JavaScript.
5. ¿Por qué el mismo archivo ejecutable no funciona en Windows y en macOS, ni en un procesador Intel y en uno ARM?
   Pista: busca «conjunto de instrucciones» y «formato de ejecutable».

## Para saber más

### Para saber más

- [Usar el intérprete de Python](https://docs.python.org/es/3/tutorial/interpreter.html) · el capítulo 2 del tutorial oficial: cómo se abre el intérprete, el modo interactivo y cómo se ejecuta un archivo, en español
- [Glosario de Python: bytecode](https://docs.python.org/es/3/glossary.html#term-bytecode) · la definición oficial de bytecode y de máquina virtual en CPython, en español
- [Python Tutor](https://pythontutor.com/) · el visualizador de Philip Guo que ejecuta programas paso a paso, gratuito y sin registro, en inglés
- [What is Pyodide?](https://pyodide.org/en/stable/) · la documentación de Pyodide, el Python que corre en el navegador, en inglés
