# Fundamentos de programación

> Lo que vale en cualquier lenguaje: qué es un algoritmo, valores y variables, condiciones, bucles, funciones, colecciones, recursión, errores y una primera prueba, con ejemplos en Python que corren en la misma página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/fundamentos-programacion/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/temario.html.

## Parte 1 · Qué es programar

Qué es un algoritmo, cómo ejecuta la computadora un programa y con qué materiales trabaja: valores, tipos y variables.

### 01. Qué es programar: algoritmos, programas y lenguajes

Un algoritmo es una receta precisa; un programa es esa receta escrita para una computadora. La primera línea y el primer error.

- Un algoritmo como receta: pasos precisos, en orden y que terminan
- Programar frente a codificar: primero se piensa, después se escribe
- Lenguajes de programación: de las instrucciones de la máquina a lenguajes que se leen casi como texto
- Pseudocódigo y diagramas de flujo: escribir el algoritmo antes del código
- Por qué los ejemplos de este curso están en Python, y por qué las ideas sirven en cualquier lenguaje
- `print` y el primer programa, en esta misma página
- La caja de la tienda: el ejemplo que crece en todo el curso

**Laboratorios**

- De receta a diagrama: ordena los pasos para cobrar una venta y mira cómo se arma el diagrama de flujo
- El primer editor: cambia el mensaje de `print`, ejecútalo y rómpelo a propósito para ver qué responde

**Lo que te llevas:** Escribir el algoritmo en palabras antes de escribirlo en código.

### 02. Cómo se ejecuta un programa

Procesador, memoria y archivos: qué pasa desde que escribes el código hasta que aparece el resultado.

- La computadora en cuatro piezas: procesador, memoria, almacenamiento y entrada y salida
- El modelo entrada, proceso y salida
- Código fuente, intérprete y compilador: dos formas de llegar a la máquina
- Una instrucción a la vez: el programa como una secuencia que avanza
- El entorno de programación: editor, consola y dónde corre cada cosa
- La arquitectura a fondo está en Arquitectura del computador, y la terminal en Línea de comandos y PowerShell

**Laboratorios**

- La computadora de juguete: ejecuta un programa de cinco instrucciones y mira cómo se mueven los datos entre memoria y procesador
- Intérprete frente a compilador: el mismo programa con un error en la línea 4, y en qué momento se entera cada uno

**Lo que te llevas:** Un programa es una secuencia de instrucciones que la computadora sigue al pie de la letra.

### 03. Valores, tipos y variables

Enteros, reales, booleanos y texto; las variables como cajas con nombre y la asignación como el gesto básico de todo programa.

- Valores simples: enteros, reales, booleanos, caracteres y texto
- Qué es un tipo: qué valores admite y qué operaciones permite
- Variables: un nombre para un valor que puede cambiar
- La asignación no es una igualdad: `x = x + 1`
- El estado del programa: el valor de todas las variables en un instante
- Entrada y salida: pedir un dato, convertirlo y mostrar un resultado
- Nombrar bien: el nombre como primera documentación

**Laboratorios**

- Cajas con nombre: ejecuta línea por línea y mira cómo cambia el contenido de cada variable
- La calculadora de la caja: suma tres ventas, calcula el impuesto y muestra el total

**Lo que te llevas:** Darle un nombre a cada valor que importa.

## Parte 2 · Decidir y repetir

Un programa deja de ser una lista de pasos cuando decide y repite. Aquí entran las condiciones, los bucles y la traza para seguirlos a mano.

### 04. Condiciones: el programa que decide

Comparaciones, valores lógicos y decisiones con `if`, `elif` y `else`.

- Verdadero y falso: el tipo booleano
- Comparar valores: igual, distinto, mayor y menor
- Combinar condiciones con *y*, *o* y *no*
- Decidir entre dos caminos y entre varios
- Condiciones anidadas y cómo aplanarlas
- Bloques y sangría: cómo sabe el lenguaje qué está dentro de la decisión
- La lógica proposicional a fondo está en Lógica simbólica

**Laboratorios**

- Diagrama de flujo en vivo: cambia el monto de una venta y mira qué rama se ilumina (descuento, sin descuento, venta rechazada)
- Tabla de verdad interactiva para *y*, *o* y *no*

**Lo que te llevas:** Escribir cada decisión como una pregunta con respuesta sí o no.

### 05. Bucles: repetir sin copiar

Repetir mientras se cumpla una condición o un número conocido de veces, y los patrones del acumulador y el contador.

- Por qué repetir con un bucle y no copiando líneas
- Repetir mientras algo sea cierto: `while`
- Repetir un número de veces o por cada elemento: `for`
- El bucle infinito y la condición que garantiza que termina
- Salir antes o saltar una vuelta: `break` y `continue`
- Acumuladores y contadores: sumatoria, productoria, conteo, máximo y mínimo
- Bucles anidados: una tabla de filas y columnas

**Laboratorios**

- Bucle en cámara lenta: avanza una vuelta a la vez y mira cómo cambian el contador y el acumulador
- El cierre de caja: un bucle que pide ventas hasta que escribes «fin» y muestra el total, la mayor y el promedio

**Lo que te llevas:** El acumulador: un valor inicial, un bucle que lo actualiza y un resultado al final.

### 06. Seguir un programa a mano: trazas y aserciones

Ejecutar el código con lápiz y papel, línea por línea, para entender qué hace y encontrar dónde se equivoca.

- Por qué leer código como lo lee la computadora
- La tabla de traza: una fila por paso y una columna por variable
- Predecir antes de ejecutar: qué esperabas y qué pasó
- Aserciones: escribir en el código lo que debería ser cierto en ese punto
- Lo que no cambia en cada vuelta de un bucle: la idea de invariante
- Los errores de uno de más o uno de menos

**Laboratorios**

- Traza guiada: completa la tabla de un bucle y compárala con la ejecución real
- Caza el error: un bucle que cuenta una venta de menos y la traza que lo delata

**Lo que te llevas:** Antes de culpar a la computadora, ejecutar el programa a mano.

## Parte 3 · Dividir el problema

Los problemas grandes se resuelven partiéndolos: funciones con nombre, refinamiento paso a paso, colecciones de datos, algoritmos sencillos y recursión.

### 07. Funciones: darle nombre a un paso

Un bloque de código con nombre, que recibe datos y devuelve un resultado, y que se reutiliza en lugar de copiarse.

- Definir y llamar una función
- Parámetros y argumentos: cómo se comunican las partes de un programa
- Devolver un resultado frente a mostrarlo
- Variables locales y globales: qué ve cada parte
- Paso por valor y paso por referencia, y qué hace cada lenguaje
- Funciones que ya trae el lenguaje y funciones propias
- Reutilizar: escribir una vez, llamar muchas

**Laboratorios**

- La pila de llamadas: sigue una función que llama a otra y mira cómo entran y salen los marcos con sus variables
- Refactoriza la caja: convierte el código repetido en tres funciones y comprueba que el resultado es el mismo

**Lo que te llevas:** Una función, una tarea, con un nombre que diga cuál.

### 08. Análisis descendente: de un problema grande a pasos pequeños

Partir el problema en subproblemas, refinar cada uno hasta que sea obvio y convertir cada paso en una función.

- El problema: el reporte de fin de día de la tienda
- Análisis descendente: del enunciado a una lista de subproblemas
- Refinamiento paso a paso: detallar hasta que cada paso sea una instrucción
- Del árbol de subproblemas a las funciones
- Datos que pasan de un paso al siguiente
- Cuándo un paso es demasiado grande y cuándo demasiado pequeño
- Controlar la complejidad: que cada parte quepa en la cabeza

**Laboratorios**

- Árbol de refinamiento: despliega cada paso del reporte en subpasos y mira cómo el árbol se convierte en código

**Lo que te llevas:** Si un paso no se entiende de un vistazo, todavía se puede partir.

### 09. Colecciones: arreglos, tablas y registros

Guardar muchos valores juntos: secuencias por posición, tablas de filas y columnas, y registros con campos con nombre.

- Por qué una colección: cien ventas no caben en cien variables
- Secuencias: cada elemento en una posición, contando desde cero
- Recorrer una secuencia con un bucle
- Funciones de agregación sobre colecciones: suma, conteo, máximo y mínimo
- Tablas: arreglos de dos dimensiones
- Registros: varios datos de una misma cosa, cada uno con su nombre
- Las listas, tuplas y diccionarios de Python a fondo están en Programación en Python

**Laboratorios**

- Una secuencia como fila de cajas: lee, cambia y recorre posiciones y mira qué pasa al salirte del rango
- La tabla de ventas por día y por producto: suma una fila, una columna y el total

**Lo que te llevas:** Una colección y una operación que se aplica a cada elemento.

### 10. Algoritmos sencillos: buscar, contar y ordenar

Los primeros algoritmos clásicos sobre colecciones y una primera intuición de cuánto trabajo cuesta cada uno.

- Buscar un elemento: la búsqueda lineal
- Buscar el mayor, el menor y su posición
- Contar los que cumplen una condición y filtrar
- Intercambiar dos valores sin perder ninguno
- Ordenar por selección: el primer algoritmo de ordenamiento
- Contar pasos: por qué con el doble de datos tarda el doble, o más
- Ordenamientos rápidos y análisis de complejidad están en Algoritmos y estructuras de datos

**Laboratorios**

- Ordenamiento en cámara lenta: mira cada comparación y cada intercambio de la selección sobre las ventas del día
- Contador de pasos: busca un producto en listas de 10, 100 y 1 000 elementos y grafica cuántos pasos dio

**Lo que te llevas:** Resolver primero con el algoritmo más simple que funcione, y medir antes de optimizar.

### 11. Recursión: una función que se llama a sí misma

Resolver un problema usando la solución de un problema más pequeño del mismo tipo.

- La idea: muñecas rusas y escaleras
- El caso base y el caso recursivo
- Factorial, potencia y suma de una lista
- La pila de llamadas en una función recursiva
- La recursión sin caso base y el desbordamiento de la pila
- Recursión frente a bucle: el mismo problema de las dos formas
- Divide y vencerás y recursión avanzada están en Algoritmos y estructuras de datos

**Laboratorios**

- Pila de llamadas recursiva: sigue el factorial de 5 y mira cómo se apilan y desapilan las llamadas
- Quita el caso base: mira crecer la pila hasta que el programa falla

**Lo que te llevas:** Confiar en que la llamada más pequeña funciona y ocuparse solo del paso actual.

## Parte 4 · Cuando algo sale mal

Todo programa falla alguna vez. Aquí se aprende a leer un error, a buscar su causa y a escribir pruebas que avisan antes. Cierra con la caja de la tienda completa.

### 12. Qué es un error y cómo leerlo

Errores de sintaxis, de ejecución y de lógica, cómo leer un mensaje de error y cómo depurar con método.

- Tres familias: errores de sintaxis, de ejecución y de lógica
- Leer un mensaje de error sin miedo: qué pasó, dónde y por qué
- La pila de llamadas en el mensaje: leerla de abajo hacia arriba
- Depurar con método: reproducir, aislar, formular una hipótesis y comprobarla
- Herramientas: `print`, el depurador paso a paso y explicarle el problema a otro
- Validar la entrada: no confiar en lo que escribe el usuario
- Cómo atrapa y lanza errores cada lenguaje: las excepciones de Python están en Programación en Python

**Laboratorios**

- Mensaje de error interactivo: haz clic en cada línea y mira a qué parte del código corresponde
- Depurador en la página: pon un punto de parada, avanza línea por línea y encuentra por qué el total de la caja no cuadra

**Lo que te llevas:** Leer el error completo antes de cambiar una sola línea.

### 13. Especificar y probar: tu primera prueba

Decir qué debe hacer una función antes de escribirla, y un programa que comprueba a otro.

- Especificar: qué recibe una función, qué devuelve y qué supone (precondición y postcondición)
- Por qué probar con código y no solo a mano
- `assert`: afirmar lo que debería ser cierto
- Una prueba automática con pytest: archivos y funciones `test_`
- Elegir los casos: el normal, los bordes y los inválidos
- De rojo a verde: escribir la prueba, verla fallar y hacerla pasar
- La pirámide de pruebas, TDD y los procesos ágiles están en Ingeniería de software

**Laboratorios**

- Rojo y verde: rompe una función de la caja y mira qué prueba falla y por qué
- Escribe la prueba que falta para el caso borde de un día sin ventas

**Lo que te llevas:** Cada función importante con una prueba que la vigila.

### 14. Proyecto final: la caja de la tienda completa

Todo junto: del enunciado al programa, con análisis descendente, funciones, colecciones, errores manejados y pruebas.

- El enunciado: registrar ventas, controlar el inventario y dar el reporte del día
- El análisis descendente y el árbol de funciones
- Los datos: qué colecciones y registros hacen falta
- Los errores que hay que prever
- Las pruebas que lo cuidan
- Pedirle a un asistente que mejore el programa y revisar con trazas y pruebas lo que propone
- Lo que sigue: elegir un lenguaje y su curso (Python, JavaScript, Go o Rust)

**Laboratorios**

- La caja en la página: registra ventas, mira el inventario bajar y genera el reporte, con sus pruebas corriendo al lado
- Un cambio de requisito: agrega descuentos por cantidad y mira qué pruebas avisan

**Lo que te llevas:** Pensar, dividir, escribir, probar: el ciclo de cualquier programa, en cualquier lenguaje.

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

---

# Condiciones: el programa que decide

*Hasta ahora, la caja de Tienda Amparo hacía siempre lo mismo, línea tras línea. Pero la tienda tiene reglas: una venta de 20 USD o más lleva 5 % de descuento, y una venta de 0 o menos se rechaza. Para cumplirlas, el programa tiene que preguntar y elegir un camino según la respuesta. En este capítulo conoces el tipo booleano, las seis comparaciones, las palabras and, or y not para combinar preguntas, y las instrucciones if, elif y else para decidir entre dos caminos o entre varios. También ves cómo aplanar decisiones anidadas y cómo sabe cada lenguaje qué líneas quedan dentro de una decisión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html.

## Verdadero y falso: el tipo booleano

Cuando una clienta llega a la caja con una compra, Amparo se hace dos preguntas antes de cobrar. ¿El monto tiene sentido, es mayor que cero? ¿Llega a 20 USD, para el descuento? Cada pregunta tiene solo dos respuestas posibles: sí o no. Con esas respuestas decide qué hacer.

> **Imagínalo así.** Un interruptor de luz tiene dos posiciones: encendido o apagado. No hay «un poco encendido». Una pregunta de sí o no funciona igual: su respuesta es una de dos, y cada una lleva a un lugar distinto. Un programa que decide es una fila de interruptores, cada uno puesto por una pregunta.

En el capítulo 3 conociste el tipo que guarda esas respuestas: el **booleano** (*boolean*), con solo dos valores, `True` (verdadero) y `False` (falso). Se llama así por George Boole, un matemático inglés que en 1854 publicó *An Investigation of the Laws of Thought* (Una investigación de las leyes del pensamiento), donde trató la lógica como un álgebra con dos valores. A fines de la década de 1930, Claude Shannon mostró que esa misma álgebra describe los circuitos de interruptores, y desde entonces es la base de los circuitos de las computadoras.

Un booleano casi nunca se escribe a mano: aparece como respuesta a una pregunta. Una pregunta que el programa puede responder con verdadero o falso se llama **condición** (*condition*). Por ejemplo, `venta >= 20` pregunta si la venta llega a 20:

```
venta = 25.00
con_descuento = venta >= 20
print(con_descuento)
print(type(con_descuento))
```

```
True
<class 'bool'>
```

La segunda línea calcula la respuesta y la guarda en una variable, como cualquier otro valor. Un buen nombre para una variable booleana se lee como una pregunta respondida: `con_descuento`, `pagado`, `hay_existencias`. Así, una línea como `if con_descuento:` casi se lee en voz alta.

### En otros lenguajes

Todos tienen booleanos, con pequeñas diferencias de escritura. JavaScript y Go los escriben en minúsculas, `true` y `false`. En C, el lenguaje de los años setenta del que descienden muchos otros, durante décadas no hubo un tipo booleano: se usaba el número 0 para falso y cualquier otro número para verdadero.

## Comparar valores: igual, distinto, mayor y menor

La mayoría de las condiciones comparan dos valores. Python tiene seis **operadores de comparación** (*comparison operators*), y los demás lenguajes usan casi los mismos signos:

| Operador | Pregunta | Con `venta = 25.00` | Respuesta |
|---|---|---|---|
| `==` | ¿son iguales? | `venta == 25` | `True` |
| `!=` | ¿son distintos? | `venta != 25` | `False` |
| `>` | ¿es mayor? | `venta > 20` | `True` |
| `<` | ¿es menor? | `venta < 20` | `False` |
| `>=` | ¿es mayor o igual? | `venta >= 20` | `True` |
| `<=` | ¿es menor o igual? | `venta <= 0` | `False` |

Los signos `>=` y `<=` se escriben con dos caracteres, en ese orden: primero el mayor o el menor, después el igual. `=>` no existe en Python.

> **Imagínalo así.** La balanza de la tienda tiene una aguja y una marca. Amparo no necesita leer el número exacto para saber si un paquete pasa del kilo: le basta con ver de qué lado de la marca quedó la aguja. Una comparación es eso: no calcula un número nuevo, solo dice de qué lado de la marca cayó el valor.

Las reglas de la tienda parten los montos en tres zonas. Lo delicado son los bordes. «20 USD o más» incluye el 20, así que la condición es `venta >= 20`, no `venta > 20`. «0 o menos se rechaza» incluye el 0: `venta <= 0`. Elegir mal entre `>` y `>=` es uno de los errores más comunes de quien programa, en cualquier lenguaje, y solo aparece cuando alguien prueba justo el valor del borde.

*Diagrama: **La recta de los montos: tres zonas y dos bordes.** Una recta numérica de −5 a 30 USD, partida en tres zonas de colores. A la izquierda, en naranja, «rechazada», hasta el 0 incluido: `venta <= 0`. En el medio, «sin descuento», de más de 0 a menos de 20. A la derecha, en verde, «con descuento», desde el 20 incluido: `venta >= 20`. En cada borde, un punto lleno muestra a qué zona pertenece el valor exacto: el 0 es de la zona rechazada y el 20, de la zona con descuento. Sobre la recta, tres ventas de ejemplo con su zona: −3, 12,50 y 25,00, y el 20 marcado como «el borde que hay que probar».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-diagrama-1))

Tres trampas acompañan a las comparaciones desde el primer día.

**Un signo igual frente a dos.** `=` guarda; `==` pregunta. Si escribes `if venta = 20:`, Python ni siquiera empieza a ejecutar: responde `SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?`. Esa sugerencia es justo la que necesitas.

**Los textos distinguen mayúsculas.** `"Pan" == "pan"` es `False`: para la computadora, la P mayúscula y la minúscula son caracteres distintos. Los textos también se pueden comparar con `<` y `>`: se ordenan letra por letra, como en un diccionario, aunque con una sorpresa que queda para las preguntas del final.

**Los reales no se comparan con `==`.** Ya viste en el capítulo 3 que `0.1 + 0.2` da `0.30000000000000004`. Por eso `0.1 + 0.2 == 0.3` responde `False`. Con montos, lo seguro es comparar contra un borde (`>=`, `<=`) o redondear antes: `round(0.1 + 0.2, 2) == 0.3` da `True`.

Estas líneas resumen el primer programa de la carpeta del capítulo, `01_comparaciones.py`, que hace lo mismo con un `print` por comparación:

```
venta = 25.00
print(venta == 25, venta != 25, venta > 20)
print(venta < 20, venta >= 20, venta <= 0)
print("Pan" == "pan")
print(0.1 + 0.2 == 0.3)
```

```
True False True
False True False
False
False
```

### En otros lenguajes

En JavaScript, `==` convierte los tipos antes de comparar, y `25 == "25"` da `true`. Para comparar sin conversiones, JavaScript tiene `===`, y `25 === "25"` da `false`; las guías recomiendan usar siempre el de tres signos. En Python, `25 == "25"` da `False` sin más, y `25 < "25"` se detiene con un `TypeError`, porque no hay forma sensata de ordenar un número frente a un texto. Go ni siquiera compila esa comparación.

## Combinar condiciones con *y*, *o* y *no*

A veces una pregunta no alcanza. «¿La venta es válida y no llega al descuento?» son dos preguntas unidas. Python tiene tres palabras para combinar condiciones, los **operadores lógicos** (*logical operators*):

- `and` (y): verdadero solo si las dos condiciones son verdaderas.
- `or` (o): verdadero si al menos una es verdadera.
- `not` (no): da vuelta una condición; lo verdadero pasa a falso y lo falso a verdadero.

> **Imagínalo así.** Imagina una lámpara con dos interruptores. Si están puestos uno detrás del otro, en el mismo cable (en serie), la lámpara solo prende cuando los dos están encendidos: eso es `and`. Si están en dos caminos paralelos, basta con uno encendido para que la corriente llegue: eso es `or`. Y un interruptor puesto al revés, que apaga cuando lo subes, es `not`.

*Diagrama: **And, or y not como interruptores.** Tres circuitos, cada uno con una pila, una lámpara y sus interruptores. A la izquierda, `a and b`: dos interruptores en serie sobre el mismo cable; la lámpara prende solo si los dos están cerrados. En el centro, `a or b`: dos interruptores en caminos paralelos; basta con uno cerrado. A la derecha, `not a`: un interruptor invertido, que deja pasar la corriente cuando está abierto. Debajo de cada circuito, su regla en una línea y un ejemplo de la tienda: `venta > 0 and venta < 20` (válida y sin descuento), `venta <= 0 or venta >= 20` (rechazada o con descuento) y `not pagado`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-diagrama-2))

Todas las combinaciones posibles caben en una **tabla de verdad** (*truth table*): una fila por cada combinación de valores de entrada y una columna por cada resultado. Con dos condiciones, `a` y `b`, hay cuatro filas:

| `a` | `b` | `a and b` | `a or b` | `not a` |
|---|---|---|---|---|
| `True` | `True` | `True` | `True` | `False` |
| `True` | `False` | `False` | `True` | `False` |
| `False` | `True` | `False` | `True` | `True` |
| `False` | `False` | `False` | `False` | `True` |

Fíjate en que `or` es verdadero también cuando las dos son verdaderas. En el habla diaria, «¿café o té?» suele querer decir uno de los dos, no ambos; en programación, `or` siempre incluye el caso de los dos.

Así se ven con la caja de Amparo. `valida` y `con_descuento` son dos preguntas sobre la misma venta, y las combinaciones responden preguntas nuevas:

```
venta = 12.50
valida = venta > 0
con_descuento = venta >= 20
print("¿Válida y sin descuento?", valida and not con_descuento)
print("¿Rechazada o con descuento?", not valida or con_descuento)
```

```
¿Válida y sin descuento? True
¿Rechazada o con descuento? False
```

Cuando se mezclan, Python sigue un orden fijo, como en la aritmética se multiplica antes de sumar: primero `not`, después `and` y al final `or`. `not valida or con_descuento` se lee `(not valida) or con_descuento`. Si dudas, usa paréntesis: no cambian nada cuando sobran y aclaran mucho a quien lee.

Python permite además una escritura que se parece a la matemática: `0 < venta < 20` es lo mismo que `0 < venta and venta < 20`. Pocos lenguajes la admiten; en JavaScript, por ejemplo, se escribe con `&&` (y): `0 < venta && venta < 20`. Go usa los mismos signos que JavaScript: `&&` para y, `||` para o y `!` para no.

En el laboratorio puedes poner cada condición en verdadero o falso y ver qué fila de la tabla se enciende. Prueba las dos últimas expresiones: dan siempre lo mismo, aunque se escriban distinto.

> **Laboratorio interactivo: Tabla de verdad interactiva para *y*, *o* y *no***
>
> Usa los dos botones para poner `a` (la venta es mayor que 0) y `b` (la venta es de 20 USD o más) en verdadero o falso, y elige una expresión de la lista. La tabla muestra las cuatro combinaciones, con la fila actual resaltada, y la lámpara dice si la expresión es verdadera. La lectura traduce el resultado a la tienda. Compara `not (a and b)` con `not a or not b`.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-lab-2

Que `not (a and b)` y `not a or not b` den lo mismo en las cuatro filas no es casualidad: es una de las **leyes de De Morgan** (*De Morgan's laws*), que llevan el nombre de Augustus De Morgan, un matemático contemporáneo de Boole. Sirven para reescribir una condición negada de una forma más fácil de leer.

## Decidir entre dos caminos y entre varios

Con las condiciones listas, falta lo principal: que el programa haga una cosa u otra según la respuesta.

> **Imagínalo así.** Un camino de tierra llega a una bifurcación con un cartel: «¿Vas al pueblo? Izquierda. Si no, derecha». Quien camina lee el cartel, responde y sigue por uno de los dos lados; nunca por los dos. Unos metros más allá, los dos caminos vuelven a juntarse en la carretera. Una decisión en un programa tiene esa forma: una pregunta, dos o más caminos y un punto donde todo se vuelve a unir.

La instrucción más simple es `if` (si): «si la condición es verdadera, ejecuta estas líneas; si no, sáltalas»:

```
if venta >= 20:
    print("Lleva descuento")
print("Gracias por su compra")
```

La línea del `if` termina con dos puntos, y las líneas que dependen de la decisión van corridas hacia la derecha. Con una venta de 25,00, el programa muestra las dos frases; con 12,50, solo «Gracias por su compra», porque esa línea ya no está corrida y se ejecuta siempre.

Para elegir entre dos caminos se agrega `else` (si no): las líneas del `else` se ejecutan solo cuando la condición es falsa. Y para elegir entre varios, `elif`, abreviatura de *else if* (si no, si): otra condición que se revisa solo si la anterior fue falsa. Con las tres, la caja de Amparo cumple sus dos reglas:

```
DESCUENTO = 0.05
venta = float(input("Monto de la venta: "))

if venta <= 0:
    print("Venta rechazada: el monto debe ser mayor que 0.")
elif venta >= 20:
    descuento = venta * DESCUENTO
    print(f"Descuento (5 %): {descuento:.2f} USD")
    print(f"A cobrar: {venta - descuento:.2f} USD")
else:
    print(f"Sin descuento. A cobrar: {venta:.2f} USD")
```

Con 25,00, el programa muestra `Descuento (5 %): 1.25 USD` y `A cobrar: 23.75 USD`. Con 20, el borde, `Descuento (5 %): 1.00 USD` y `A cobrar: 19.00 USD`. Con 12,50, `Sin descuento. A cobrar: 12.50 USD`. Con 0 o con −3, `Venta rechazada: el monto debe ser mayor que 0.`

La regla de la cadena `if`, `elif`, `else` es una sola: **Python revisa las condiciones de arriba abajo y ejecuta solo la primera rama verdadera**. En cuanto encuentra una, ejecuta su bloque y salta al final de la cadena, sin mirar las demás. El `else`, si lo hay, atrapa todo lo que no cumplió ninguna condición. Puede haber tantos `elif` como hagan falta, y el `else` es opcional.

*Diagrama: **El diagrama de flujo de cobrar una venta.** Arriba, el óvalo de inicio y un paralelogramo de entrada, «leer el monto». Debajo, el primer rombo: «¿venta <= 0?». Por el «sí», a la derecha, una caja naranja: «rechazar la venta». Por el «no», hacia abajo, el segundo rombo: «¿venta >= 20?». Por su «sí», a la derecha, una caja verde: «descuento = venta × 0,05» y «cobrar venta − descuento». Por su «no», hacia abajo, una caja: «cobrar la venta completa». Las tres ramas bajan y se juntan antes del óvalo de fin. A la izquierda, unida por una línea punteada, la línea de Python que corresponde a cada paso: `if`, `elif` y `else`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-diagrama-3))

El laboratorio dibuja ese diagrama y lo enciende según el monto. Debajo trae el mismo programa en Python, listo para ejecutar, con el monto ya puesto en la caja «Entradas»: como en el capítulo 3, cada `input()` toma un renglón de esa caja.

> **Laboratorio interactivo: Diagrama de flujo en vivo: cambia el monto de una venta y mira qué rama se ilumina (descuento, sin descuento, venta rechazada)**
>
> Mueve el deslizador o escribe un monto. El diagrama ilumina el camino que sigue la venta, rombo por rombo, y la lectura dice qué preguntas se hicieron y cuánto se cobra. Prueba los bordes: 0, 19,99 y 20. Debajo está el programa en Python con el monto en la caja «Entradas»: pulsa «Ejecutar» y comprueba que Python toma la misma rama que el diagrama.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-lab-1

El orden de las ramas importa, y mucho. Mira esta versión, que parece razonable:

```
venta = 25.00
if venta > 0:
    print("Sin descuento")
elif venta >= 20:
    print("Con descuento")
else:
    print("Rechazada")
```

```
Sin descuento
```

Una venta de 25,00 sale «sin descuento». La primera condición, `venta > 0`, es verdadera para cualquier venta positiva, así que atrapa también las de 20 o más, y la rama del descuento no se alcanza nunca. Python no se queja: el programa es válido, solo que hace otra cosa. Es un **error de lógica** (*logic error*), de los que el capítulo 12 enseña a cazar. La regla práctica: las condiciones más específicas van primero, o cada una se escribe de modo que no se superponga con las anteriores.

### Práctica (en el navegador): Rompe y arregla el orden de las ramas

Vas a reproducir el error del orden en el editor del laboratorio «Diagrama de flujo en vivo» y corregirlo.

1. En el laboratorio, pon el monto en 25 con el deslizador. Pulsa «Ejecutar» y anota lo que muestra el programa.
2. En el editor, cambia la condición `venta <= 0` por `venta > 0`, y el mensaje de esa rama por `"Sin descuento"`. Ejecuta otra vez con 25.
3. Ahora prueba con 12.50 y con −3 (escríbelos en la caja «Entradas» o con el campo del monto).
4. Arregla el programa sin volver al original: reordena las ramas para que la del descuento vaya primero. Pruébalo con 25, 20, 12.50 y −3.
5. Pulsa «Restaurar» para volver al programa original.

**Qué observar:** con el cambio, 25 sale «Sin descuento» aunque el diagrama, que sigue las reglas correctas, ilumine la rama del descuento: Python se detuvo en la primera condición verdadera. 12.50 también sale «Sin descuento», que esta vez es correcto. Y −3 es lo peor: ninguna condición lo atrapa, cae en el `else` y el programa cobra `-3.00 USD`, una venta que debía rechazarse. Con `venta >= 20` primero, luego `venta > 0` y un `else` para el resto, los cuatro montos vuelven a dar lo correcto: 25 y 20 con descuento, 12.50 sin descuento y −3 rechazada.

### Práctica (en la terminal): Prueba los bordes en tu computadora

Vas a correr la decisión del descuento con los montos que más fallan: los bordes. Necesitas el proyecto del curso, [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip), descomprimido, y una terminal abierta en la carpeta `caja-tienda`, como en el capítulo 3.

```
# Windows
py cap04_condiciones/03_descuento.py

# macOS y Linux
python3 cap04_condiciones/03_descuento.py
```

1. Corre el comando de tu sistema, escribe `20` y pulsa Enter.
2. Córrelo otra vez con `19.99`, después con `0` y por último con `0.01`.
3. Abre el archivo `03_descuento.py` en un editor de texto, cambia `venta >= 20` por `venta > 20`, guarda y vuelve a probar con `20`.
4. Deshaz el cambio y guarda.

**Qué observar:** 20 lleva descuento (1,00 USD; a cobrar 19,00), y 19,99 no (`Sin descuento. A cobrar: 19.99 USD`). 0 se rechaza y 0,01 se cobra completo. Con `>` en lugar de `>=`, la venta de 20 pierde el descuento, aunque la regla diga «20 USD o más»: un solo carácter cambió la regla de la tienda, y solo el valor del borde lo delata.

## Condiciones anidadas y cómo aplanarlas

Dentro de un bloque puede ir cualquier instrucción, también otro `if`. Una decisión dentro de otra se llama **condición anidada** (*nested conditional*).

> **Imagínalo así.** Una muñeca rusa guarda otra muñeca, que guarda otra. Para llegar a la del centro hay que abrirlas todas, una por una. Las decisiones anidadas son así: para saber qué pasa en el centro, hay que recordar qué respuesta se dio en cada capa de afuera. Con dos capas se puede; con cuatro, uno se pierde.

Así queda la regla de la tienda escrita con un `if` dentro de otro:

```
if venta > 0:
    if venta >= 20:
        print("Con descuento")
    else:
        print("Sin descuento")
else:
    print("Rechazada")
```

Funciona: da lo mismo que la cadena de la sección anterior para cualquier monto, como comprueba el programa `04_anidado_y_plano.py` de la carpeta del capítulo, que corre las dos versiones con el mismo monto. Pero para entender la línea «Sin descuento» hay que retener dos condiciones a la vez: la venta es mayor que 0 (por el `if` de afuera) y no llega a 20 (por el `else` de adentro). Cada nivel más de sangría agrega una condición que hay que recordar.

Casi siempre, una decisión anidada se puede **aplanar** (*flatten*): reescribir como una sola cadena, sin `if` dentro de `if`. Dos reglas cubren la mayoría de los casos:

- **Un `else` que solo contiene un `if` se vuelve `elif`.** Es exactamente lo que `elif` significa: «si no, si».
- **Un `if` dentro de otro, sin `else`, se vuelve un `and`.** Un `if venta > 0:` con un `if pagado:` adentro, y ningún `else`, hace lo mismo que `if venta > 0 and pagado:`.

A veces, además, invertir la primera pregunta ayuda: en lugar de «¿es válida?», preguntar primero «¿es inválida?». El caso raro, el de rechazo, se despacha arriba y el resto del código ya no necesita recordarlo. La versión aplanada de la regla de la tienda es justamente la cadena de la sección anterior:

```
if venta <= 0:
    print("Rechazada")
elif venta >= 20:
    print("Con descuento")
else:
    print("Sin descuento")
```

*Diagrama: **Anidado frente a aplanado.** Dos columnas con la misma regla. A la izquierda, la versión anidada, con cada bloque encerrado en un recuadro: el recuadro del `if venta > 0` contiene otro recuadro con su propio `if` y `else`, y la línea «Sin descuento» queda dos niveles adentro, con una nota: «para llegar aquí: venta > 0 y no venta >= 20». A la derecha, la versión aplanada: tres ramas al mismo nivel, una debajo de otra, cada una con su condición completa a la vista. Abajo, un recuadro con las dos reglas para aplanar: «un else que solo tiene un if adentro → elif» y «un if dentro de otro, sin else → and».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-diagrama-4))

No hay que aplanar todo siempre. Si las dos preguntas son de temas distintos, por ejemplo, primero si la venta es válida y después, dentro, si hay que imprimir un recibo, la anidación puede contar mejor la historia. La pregunta útil es si alguien que lee una línea del centro puede decir, sin esfuerzo, qué condiciones la llevaron hasta ahí. En el capítulo 7, las funciones darán otra herramienta para lo mismo: despachar los casos raros al principio y salir.

## Bloques y sangría: cómo sabe el lenguaje qué está dentro de la decisión

En los ejemplos, algunas líneas van corridas hacia la derecha y otras no. No es adorno: en Python, eso dice qué líneas pertenecen a cada decisión.

> **Imagínalo así.** En el cuaderno de Amparo, las compras de una clienta van con una sangría bajo su nombre: «Clienta del martes», y debajo, corridos, «pan», «leche», «café». Cuando una línea vuelve al margen, empieza otra cosa. Nadie necesita una raya que cierre la lista: el margen la cierra. Python lee el código así.

Un **bloque** (*block*) es un grupo de líneas que se ejecutan juntas, como el cuerpo de un `if` o de un `else`. Cada lenguaje necesita una forma de marcar dónde empieza y dónde termina. Python usa la **sangría** (*indentation*), los espacios al principio de la línea: el bloque empieza después de los dos puntos, con las líneas corridas, y termina en la primera línea que vuelve al margen anterior. La guía de estilo de Python, el PEP 8, pide cuatro espacios por nivel. En los editores de esta página, la tecla Tab escribe esos cuatro espacios.

```
venta = 12.50
if venta >= 20:
    print("Descuento")
print("Gracias")
```

```
Gracias
```

El `print("Gracias")` está en el margen, así que no pertenece al `if` y se ejecuta siempre. Si lo corres cuatro espacios a la derecha, pasa a ser parte del bloque, y con 12,50 el programa no muestra nada. Una sangría distinta es otro programa.

Cuando la sangría no tiene sentido, Python no ejecuta nada y avisa con un **error de sangría** (*IndentationError*). Los dos más comunes son olvidar correr la línea después de los dos puntos y desalinear una línea dentro de un bloque:

```
IndentationError: expected an indented block after 'if' statement on line 2
IndentationError: unindent does not match any outer indentation level
```

El primero dice que después del `if` de la línea 2 esperaba un bloque corrido y no lo encontró. El segundo, que una línea volvió hacia la izquierda pero no quedó alineada con ningún nivel anterior. Un tercero, `TabError`, aparece al mezclar tabuladores y espacios en el mismo bloque: se ven iguales en pantalla, pero para Python no lo son.

### En otros lenguajes

La mayoría marca los bloques con llaves, `{` para abrir y `}` para cerrar, y la condición del `if` va entre paréntesis. Esta es la misma regla de la tienda en JavaScript y en Go:

```
if (venta <= 0) {
  console.log("Rechazada");
} else if (venta >= 20) {
  console.log("Con descuento");
} else {
  console.log("Sin descuento");
}
```

```
if venta <= 0 {
	fmt.Println("Rechazada")
} else if venta >= 20 {
	fmt.Println("Con descuento")
} else {
	fmt.Println("Sin descuento")
}
```

En JavaScript la sangría es solo para las personas: el lenguaje mira las llaves. Go no pide paréntesis alrededor de la condición, pero exige las llaves siempre, aunque el bloque tenga una sola línea, y su formateador oficial, `gofmt`, deja la sangría igual en todos los programas. En los tres lenguajes, la idea es la misma: una condición y un bloque que se ejecuta o no.

*Diagrama: **El mismo bloque en tres lenguajes.** Tres columnas con la decisión del descuento. Una franja verde cubre las líneas de cada bloque, y los signos que lo abren y lo cierran van en otro color. En Python, los dos puntos abren el bloque y la sangría lo marca. En JavaScript, la condición va entre paréntesis y el bloque entre las llaves resaltadas, `{` y `}`, con la nota «la sangría es para las personas». En Go, sin paréntesis y con llaves obligatorias, con la nota «gofmt pone la sangría». Debajo, una fila común: «condición → bloque que se ejecuta o no».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html#04-diagrama-5))

### Práctica (en el navegador): Mueve una línea y cambia el programa

Vas a ver en el editor del laboratorio «Diagrama de flujo en vivo» cómo la sangría decide qué se ejecuta, y a provocar los dos errores de sangría más comunes.

1. En el laboratorio, pon el monto en 12.50. Al final del programa, en una línea nueva y pegada al margen, escribe `print("Gracias por su compra")`. Ejecuta.
2. Pon el cursor al principio de esa línea y pulsa Tab, para correrla cuatro espacios. Ejecuta otra vez con 12.50.
3. Sin tocar el código, pon el monto en 25 y ejecuta.
4. Pulsa «Restaurar». Borra los cuatro espacios del principio de la línea `descuento = venta * DESCUENTO`, para que quede pegada al margen, y ejecuta.
5. Pulsa «Restaurar» otra vez. Ahora borra solo dos de los cuatro espacios de la línea `print(f"A cobrar: …")` y ejecuta.

**Qué observar:** en el paso 1, «Gracias por su compra» aparece con cualquier monto, porque la línea está en el margen. En el paso 2 también aparece, pero por otra razón: corrida, la línea pasó a ser la última del bloque del `else`, y con 12.50 el `else` se ejecuta. En el paso 3, con 25, desaparece: se ejecutó el `elif` y el `else` no. Mover cuatro espacios cambió qué hace el programa. En el paso 4, Python no ejecuta nada y responde `IndentationError: expected an indented block after 'elif' statement on line 6`, con la línea 7 marcada en naranja. En el paso 5, `IndentationError: unindent does not match any outer indentation level`: dos espacios no coinciden con ningún nivel de sangría anterior.

> **En la práctica.** **Una línea que no estaba donde parecía.** En febrero de 2014, Apple publicó una actualización urgente de iOS y de macOS por un error en el código que comprobaba las conexiones seguras. El código estaba escrito en C, donde un `if` sin llaves controla solo la línea siguiente. Alguien había dejado repetida una línea, `goto fail;`, justo debajo de otra igual que dependía de un `if`. Las dos tenían la misma sangría y parecían parte de la misma decisión, pero el compilador mira las llaves, no los espacios: la segunda línea se ejecutaba siempre y saltaba la verificación de la firma del servidor, de modo que alguien en la misma red podía hacerse pasar por un sitio seguro. El fallo se conoce como «goto fail» (CVE-2014-1266). Por casos como este, muchas guías de estilo de C, C++ y JavaScript exigen llaves en todo `if`, aunque tenga una sola línea; Go las hizo obligatorias, y en Python el problema no puede ocurrir, porque la sangría es la que manda.

## La lógica proposicional a fondo está en Lógica simbólica

Las condiciones de este capítulo son una parte pequeña de una disciplina más antigua que la computación: la **lógica proposicional** (*propositional logic*), que estudia cómo se combinan las afirmaciones verdaderas o falsas, a las que llama proposiciones, y qué se puede concluir de ellas. Allí `and`, `or` y `not` se llaman conectivos, las tablas de verdad se construyen para cualquier número de proposiciones, y las leyes de De Morgan son solo dos de muchas equivalencias que permiten simplificar una expresión complicada o demostrar que dos son iguales.

Para programar, alcanza con lo que viste: comparar, combinar con `and`, `or` y `not`, y probar los bordes. Si quieres ir más lejos, por ejemplo para simplificar condiciones largas con método o para entender cómo se construyen los circuitos de una computadora a partir de estas tres operaciones, el curso [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/temario.html) lo trata a fondo.

## Lo que te llevas

**Escribir cada decisión como una pregunta con respuesta sí o no.** El tipo booleano tiene dos valores, `True` y `False`, y casi siempre nace de una comparación: `==`, `!=`, `>`, `<`, `>=` y `<=`. Los bordes deciden las reglas: «20 USD o más» es `venta >= 20`, y el valor exacto del borde es el primero que hay que probar. `=` guarda y `==` pregunta; los textos distinguen mayúsculas, y los reales no se comparan con `==`. Las condiciones se combinan con `and` (las dos), `or` (al menos una, también las dos) y `not` (al revés), en ese orden de prioridad, y una tabla de verdad muestra todas las combinaciones. `if` ejecuta un bloque solo si su condición es verdadera; `else` atrapa el resto, y `elif` agrega caminos. Python revisa la cadena de arriba abajo y ejecuta solo la primera rama verdadera, así que el orden importa. Una decisión anidada casi siempre se aplana: un `else` con un `if` adentro es un `elif`, y un `if` dentro de otro sin `else` es un `and`. En Python, la sangría marca los bloques; en JavaScript y Go, las llaves. Con decisiones, la caja de Amparo ya cobra bien una venta. En el capítulo siguiente aprende a cobrar muchas, una detrás de otra, sin copiar el código.

## Pruébate

### Pruébate

- **¿Qué valor guarda `listo = 7 > 3` y de qué tipo es?**
  Respuesta: Guarda `True`, de tipo `bool`. La comparación se calcula como cualquier expresión y su respuesta se guarda en la variable.
- **La regla dice «5 % de descuento a las ventas de 20 USD o más». ¿Por qué `venta > 20` está mal?**
  Respuesta: Porque deja afuera la venta de exactamente 20, que según la regla sí lleva descuento. La condición correcta es `venta >= 20`.
- **¿Cuánto vale `True or False and False`?**
  Respuesta: `True`. `and` se calcula antes que `or`: `False and False` da `False`, y `True or False` da `True`.
- **En una cadena `if`, `elif`, `elif`, `else`, las dos primeras condiciones son verdaderas. ¿Qué ramas se ejecutan?**
  Respuesta: Solo la primera. Python ejecuta la primera rama verdadera y salta al final de la cadena sin revisar las demás.
- **¿Cómo se aplana un `else` cuyo único contenido es otro `if` con su propio `else`?**
  Respuesta: Se reemplaza por un `elif` con la condición del `if` interno, y el `else` interno pasa a ser el `else` de la cadena.
- **Un programa tiene `if venta >= 20:` y debajo, sin sangría, `print("Gracias")`. ¿Cuándo se muestra «Gracias»?**
  Respuesta: Siempre. Como no está corrida, no pertenece al bloque del `if`, y se ejecuta con cualquier venta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la evaluación en cortocircuito (*short-circuit evaluation*) de `and` y `or`, y por qué evita algunos errores?
   Pista: busca «short-circuit evaluation Python and or».
2. ¿Por qué `"Zapato" < "arroz"` da `True` en Python, si la a va antes que la zeta?
   Pista: busca «Unicode code point ord Python» y prueba `ord("Z")` y `ord("a")`.
3. ¿Qué valores considera Python «falsos» cuando se usan directamente en un `if`, como `if 0:` o `if "":`?
   Pista: busca «truthy falsy Python» o «valor de verdad» en la documentación de Python.
4. ¿Qué es la instrucción `match` de Python y en qué se parece al `switch` de otros lenguajes?
   Pista: busca «PEP 636 structural pattern matching».
5. ¿Qué es la expresión condicional de Python (`a if condición else b`) y qué operador equivale en JavaScript?
   Pista: busca «conditional expression Python» y «operador ternario JavaScript».

## Para saber más

### Para saber más

- [Más herramientas para control de flujo](https://docs.python.org/es/3/tutorial/controlflow.html) · el tutorial oficial de Python, en español, empieza con if, elif y else
- [Expresiones de Python: comparaciones y operaciones booleanas](https://docs.python.org/es/3/reference/expressions.html) · la referencia oficial de los comparadores, and, or y not, en español
- [if...else en JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/if...else) · la misma decisión con llaves, en MDN, en español
- [If and else, en el tour de Go](https://go.dev/tour/flowcontrol/6) · las decisiones en Go, con un editor para probar, en inglés
- [George Boole](https://mathshistory.st-andrews.ac.uk/Biographies/Boole/) · la biografía de Boole en el archivo MacTutor de la Universidad de St Andrews, en inglés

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

---

# Análisis descendente: de un problema grande a pasos pequeños

*Al cerrar la tienda, Amparo quiere un reporte: cuántas ventas hubo, cuánto suman, cuál fue la mayor, cuál la menor y cuánto se vendió en promedio. Es el problema más grande que ha enfrentado la caja hasta ahora, y escribirlo de corrido, línea tras línea, es la forma más segura de perderse. En este capítulo aprendes a hacerlo como lo hacen los programadores: partes el enunciado en subproblemas, refinas cada uno hasta que sea obvio y conviertes cada paso en una función. Al final tienes el reporte completo, un árbol que explica cómo está hecho y un criterio para saber cuándo un paso ya es del tamaño justo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html.

## El problema: el reporte de fin de día de la tienda

Son las ocho de la noche y Tienda Amparo cierra. Amparo abre el cuaderno en la página del día y hace sus cuentas: cuenta los renglones, los suma, busca la venta más grande y la más chica, y saca el promedio. Si encuentra un renglón con un monto absurdo, como un cero escrito por error, lo tacha y no lo cuenta. Tarda un buen rato y, cuando está cansada, se equivoca.

Quiere que la caja lo haga por ella. Dicho como un encargo, el problema es este:

> Al final del día, el programa pide las ventas una por una hasta que se escribe «fin». Rechaza las de 0 o menos. Después muestra un reporte con cuántas ventas se registraron, cuántas se rechazaron, el total, la mayor, la menor y el promedio, cada monto con dos decimales.

Con las ventas del día de ejemplo, 12,50, 3,75, 8,20, 1,10, 25,00 y 4,60 USD, el reporte debe decir: 6 ventas registradas, 0 rechazadas, total 55,15 USD, mayor 25,00 USD, menor 1,10 USD y promedio 9,19 USD (el valor exacto es 9,191666…, redondeado a dos decimales).

> **Imagínalo así.** Cuando alguien te dice «organiza el cumpleaños de la abuela», no empiezas comprando globos. Primero lo partes: invitados, lugar, comida, torta. Después cada parte se parte otra vez: la comida es decidir el menú, comprar y cocinar. Sigues partiendo hasta que cada tarea es algo que sabes hacer sin pensarlo, como «llamar a la tía Rosa». El reporte de Amparo se resuelve igual.

El capítulo 2 presentó el modelo de entrada, proceso y salida. Aquí la entrada y la salida están claras desde el principio: entran ventas y sale un reporte. Lo que no está claro es el centro. ¿Qué pasos hay entre una cosa y la otra? Este capítulo responde esa pregunta con un método.

*Diagrama: **El problema del reporte en el modelo de entrada, proceso y salida.** A la izquierda, en naranja, la hoja del cuaderno con las seis ventas del día y la palabra `fin`. A la derecha, en verde, el reporte que se espera, con sus seis líneas y las cifras exactas. En el centro, un recuadro punteado vacío con una pregunta: ¿qué pasos hay aquí dentro? Las flechas dicen el orden: primero entran las ventas, al final sale el reporte.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-1))

Una aclaración antes de empezar. Todavía no tienes listas (llegan en el capítulo 9), así que el programa no puede guardar todas las ventas para mirarlas después. Las procesa como el cierre de caja del capítulo 5: pide una, la usa y pide la siguiente. Esa restricción va a importar en la quinta sección.

## Análisis descendente: del enunciado a una lista de subproblemas

Frente a un problema grande, la tentación es abrir el editor y empezar a escribir por la primera línea. Funciona con programas de cinco líneas. Con uno de cincuenta, a la mitad ya no recuerdas qué venía después.

El **análisis descendente** (*top-down design*, diseño de arriba hacia abajo) es el método contrario. Se empieza por el problema entero, escrito en una frase, y se pregunta: ¿en qué partes más chicas se divide? Cada parte es un **subproblema** (*subproblem*): un problema más pequeño que, resuelto junto con los demás, resuelve el de arriba. Después se hace lo mismo con cada subproblema, nivel por nivel, de lo general a lo particular.

El nombre «descendente» viene de la forma de trabajar: se baja desde el problema completo hacia los detalles. La idea se volvió una práctica estándar en los años setenta. En 1971, el suizo Niklaus Wirth, que después creó el lenguaje Pascal, publicó un artículo que se sigue citando, «Program Development by Stepwise Refinement» (desarrollo de programas por refinamiento paso a paso), en la revista Communications of the ACM.

Para el reporte, la primera pregunta es: ¿qué hay que hacer para cerrar el día? Volviendo a leer el enunciado, salen cuatro cosas:

```
Cerrar el día y dar el reporte:
    pedir cada venta, hasta «fin»
    revisar que la venta sea válida
    llevar las cuentas: sumar, contar, mayor, menor y rechazadas
    imprimir el reporte
```

Es **pseudocódigo** (*pseudocode*), como en el capítulo 1: el algoritmo en palabras, sin preocuparse por la forma exacta de Python. Fíjate en lo que **no** hace este primer nivel. No dice cómo se pide una venta, ni cómo se decide si es válida, ni cómo se calcula el promedio. Solo nombra las partes y dice en qué orden van. Cada una es una promesa: «esto se resuelve después».

Esa forma de pensar tiene una ventaja enorme: en cada momento te ocupas de una sola cosa. Mientras decides las cuatro partes, no piensas en decimales. Cuando bajes a imprimir el reporte, ya no pensarás en cómo se pidieron las ventas.

Existe también el camino inverso, el **diseño ascendente** (*bottom-up design*): se empieza por piezas chicas que seguro harán falta, como una función que da formato a un monto, y se arma el programa juntándolas. En la práctica, los programadores combinan los dos. Pero cuando el problema es nuevo y no sabes por dónde empezar, de arriba hacia abajo es el camino más seguro, porque nunca pierdes de vista para qué sirve cada pieza.

## Refinamiento paso a paso: detallar hasta que cada paso sea una instrucción

Tienes cuatro partes con nombre. Ahora toca bajar un nivel en cada una. El **refinamiento paso a paso** (*stepwise refinement*) consiste en tomar un paso y reescribirlo con más detalle, sin cambiar lo que hace, y repetir hasta que cada línea sea algo que la computadora entiende.

> **Imagínalo así.** Piensa en las indicaciones para llegar a la tienda. Para alguien del barrio basta con «la tienda de Amparo». Para alguien de otra ciudad: «baja en la parada del mercado, camina dos cuadras hacia la iglesia, es la de la puerta verde». Para un repartidor nuevo, con el mapa en la mano: calle, número, entre qué esquinas. Las tres indicaciones llevan al mismo lugar; cada una tiene más detalle que la anterior. Refinar es pasar de la primera a la última.

El cierre del día, refinado en tres niveles, queda así. En el primero, en palabras, son dos pasos: registrar las ventas del día e imprimir el reporte. En el segundo, cada paso se abre:

```
Empezar con el total, la cantidad, la mayor, la menor y las rechazadas en cero.
Pedir una venta.
Mientras no sea «fin»:
    si es válida:
        sumarla al total, contarla y ver si es la mayor o la menor
    si no:
        contarla como rechazada
    pedir la siguiente
Imprimir el reporte con lo que se juntó.
```

Algunas de estas líneas ya son instrucciones de Python con otra ropa: «sumarla al total» es `total = total + monto`, el acumulador del capítulo 5. Otras todavía no: «pedir una venta», «es válida» e «imprimir el reporte» esconden varios pasos. Esas son las que se siguen refinando. El tercer nivel ya es código, y las líneas que esconden pasos se escriben como llamadas a funciones que todavía no existen:

```
def cerrar_dia():
    total = 0
    cantidad = 0
    rechazadas = 0
    mayor = 0
    menor = 0
    texto = pedir_venta()
    while texto != "fin":
        monto = float(texto)
        if es_valida(monto):
            total = total + monto
            cantidad = cantidad + 1
            if cantidad == 1:
                mayor = monto
                menor = monto
            mayor = max(mayor, monto)
            menor = min(menor, monto)
        else:
            rechazadas = rechazadas + 1
        texto = pedir_venta()
    imprimir_reporte(cantidad, rechazadas, total, mayor, menor)
```

`max` y `min` son las funciones integradas del capítulo 7. El `if cantidad == 1` resuelve un detalle: con la primera venta todavía no hay con qué comparar, así que la primera es a la vez la mayor y la menor.

*Diagrama: **Refinamiento paso a paso del cierre del día.** Tres columnas, de izquierda a derecha, unidas por flechas que dicen «refinar». Nivel 1, en palabras: dos pasos. Nivel 2, más detalle: el mismo algoritmo con el bucle, la decisión y los acumuladores, todavía en español. Nivel 3, en azul: el código de Python, abreviado (faltan las líneas de la menor y el caso de la primera venta). Compara una línea de la columna del medio con su vecina de la derecha: dicen lo mismo con distinta precisión.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-3))

¿Cuándo se para de refinar? Cuando cada paso es una instrucción del lenguaje o la llamada a una función que ya existe. `es_valida(monto)` todavía no existe, así que hay que refinarla. Pero su refinamiento es inmediato: una venta es válida si es mayor que cero, `return monto > 0`. Ahí se para. Con «imprimir el reporte», en cambio, hay que bajar un nivel más: escribir un encabezado, dar formato a cada monto y calcular el promedio.

Si dibujas todos los niveles juntos, con cada paso conectado a los pasos en que se dividió, aparece un árbol. La raíz es el problema entero; las hojas, los pasos que ya no hace falta partir.

*Diagrama: **El árbol de refinamiento del reporte.** Arriba, la raíz, `cerrar_dia()`. En el segundo nivel, sus cuatro partes: tres son funciones y una, la de sumar, contar, mayor y menor, va punteada porque ya son instrucciones sueltas. En el tercer nivel, las tres partes de `imprimir_reporte`. El azul marca los pasos que se parten; el verde, las hojas. Léelo hacia abajo preguntando «¿cómo?» y hacia arriba preguntando «¿para qué?».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-2))

## Del árbol de subproblemas a las funciones

El árbol no es solo un dibujo para entender el problema: es el plano del programa. La regla es directa. Cada caja del árbol es una función, y cada línea que baja de una caja a otra es una llamada: la función de arriba llama a las de abajo.

*Diagrama: **Del árbol a las funciones.** A la izquierda, el árbol en pequeño: `cerrar_dia` y sus tres funciones hijas. A la derecha, el código, con una definición por caja y el mismo color. En el cuerpo de `cerrar_dia` aparecen en negrita las llamadas a `pedir_venta`, `es_valida` e `imprimir_reporte`: son las ramas del árbol. Abajo, la única línea que no está dentro de una función, `cerrar_dia()`, arranca todo.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-4))

Esto sugiere una forma de trabajar muy práctica: escribir el programa con la misma forma del árbol, nivel por nivel, y hacerlo correr desde el primer día. Para eso se usan **esqueletos** (*stubs*, también llamados funciones de relleno): funciones que ya tienen su nombre y sus parámetros, pero cuyo cuerpo es provisional. En lugar de hacer su trabajo, avisan que falta y devuelven un valor que permite seguir. Este es el primer nivel del reporte, con `cerrar_dia` escrita y sus tres funciones hijas como esqueletos:

```
def pedir_venta():
    print("(por refinar: pedir una venta)")
    return "fin"

def es_valida(monto):
    return True  # por refinar

def imprimir_reporte(cantidad, rechazadas, total, mayor, menor):
    print("(por refinar: imprimir el reporte)")

# … aquí va cerrar_dia, completa, como en la sección anterior …

cerrar_dia()
```

```
(por refinar: pedir una venta)
(por refinar: imprimir el reporte)
```

No calcula nada todavía, pero corre de principio a fin. El esqueleto de `pedir_venta` devuelve `"fin"`, así que el bucle termina en la primera vuelta; el de `imprimir_reporte` avisa en lugar de imprimir. Lo importante es que la estructura ya está probada: las funciones se llaman en el orden correcto y con los argumentos que esperan. A partir de aquí, refinas una función a la vez y vuelves a correr. Si algo falla, sabes que está en lo último que tocaste.

El laboratorio arma el programa a partir del árbol. Cada paso que tocas pasa de esqueleto a función refinada, y el código de abajo cambia en el momento.

> **Laboratorio interactivo: Árbol de refinamiento: despliega cada paso del reporte en subpasos y mira cómo el árbol se convierte en código**
>
> Empiezas solo con la raíz. Toca «Cerrar el día» para refinarla: aparecen sus subpasos y el programa gana la función `cerrar_dia` completa, con las demás como esqueletos. Sigue refinando en el orden que quieras y ejecuta el programa en cada etapa: siempre corre, aunque esté a medias. La lectura cuenta cuántas funciones están refinadas, cuántos niveles del árbol se ven y qué falta. Con el árbol completo, el resultado debe ser el mismo reporte del enunciado.
>
> Toca un paso para refinarlo o plegarlo. «Por refinar» es un esqueleto que devuelve un valor provisional; «refinado» es el código de verdad.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-lab-1

### Práctica (en el navegador): Refina el reporte en otro orden y rómpelo a propósito

Vas a usar el laboratorio de esta sección para ver qué aporta cada función y qué pasa con un dato inválido. No necesitas instalar nada.

1. En el laboratorio, pulsa **Plegar todo**. Toca solo «Cerrar el día» y después «Imprimir el reporte». Ejecuta el programa.
2. Ahora toca «Pedir cada venta» y vuelve a ejecutar. Compara las dos salidas.
3. Pulsa **Refinar todo**. En la caja «Entradas», cambia la segunda venta, `3.75`, por `0`, y la cuarta, `1.10`, por `-3`. Ejecuta.
4. Por último, cambia una venta por la palabra `cinco` y ejecuta.

**Qué observar:** en el paso 1, el reporte se imprime con todo en cero: el esqueleto de `pedir_venta` devuelve «fin» y el bucle nunca da una vuelta. En el paso 2 aparecen las seis ventas, porque ahora `pedir_venta` lee las entradas; y como `formatear` y `promedio` siguen siendo esqueletos, los montos salen sin formato y el promedio da 0. En el paso 3, el reporte dice 4 registradas y 2 rechazadas, con un total de 50.30 USD y una menor de 4.60 USD: `es_valida` hizo su trabajo. En el paso 4, el programa se detiene con un `ValueError` en la línea de `float(texto)`: `es_valida` decide sobre números, pero nadie revisó que el texto fuera un número. Ese error se maneja en el capítulo 12.

## Datos que pasan de un paso al siguiente

Partir un problema en funciones crea una pregunta nueva: si cada función solo ve sus variables locales, como viste en el capítulo 7, ¿cómo llega a `imprimir_reporte` el total que se calculó en `cerrar_dia`?

> **Imagínalo así.** Piensa en una cadena de trabajo en una panadería: uno amasa, otro forma los panes, otro hornea. Nadie entra a la mesa del otro a buscar lo que necesita. Cada uno recibe lo que le pasa el de antes y le entrega su parte al siguiente, en una bandeja. Si sabes qué entra y qué sale de cada mesa, sabes cómo funciona la panadería entera.

La respuesta está en las dos puertas de una función: los parámetros, por donde entran los datos, y `return`, por donde sale el resultado. El camino de los datos entre las funciones se llama **flujo de datos** (*data flow*), y en el reporte es así:

1. `pedir_venta()` no recibe nada y devuelve un texto, por ejemplo `"12.50"`.
2. `float(texto)` lo convierte en el número `12.5`, que se guarda en `monto`.
3. `es_valida(monto)` recibe el número y devuelve `True` o `False`.
4. `cerrar_dia` guarda las cuentas en sus propias variables locales: `total`, `cantidad`, `mayor`, `menor` y `rechazadas`. Son los acumuladores del capítulo 5.
5. Cuando el bucle termina, `cerrar_dia` le pasa los cinco valores a `imprimir_reporte` como argumentos.
6. `imprimir_reporte` le pasa cada monto a `formatear`, que devuelve un texto como `"55.15 USD"`, y le pasa el total y la cantidad a `promedio`, que devuelve el número.

Esta es la parte de abajo del árbol, ya refinada:

```
def promedio(total, cantidad):
    if cantidad == 0:
        return 0
    return total / cantidad

def formatear(monto):
    return f"{monto:.2f} USD"

def imprimir_reporte(cantidad, rechazadas, total, mayor, menor):
    encabezado()
    print("Ventas registradas:", cantidad)
    print("Ventas rechazadas:", rechazadas)
    print("Total:", formatear(total))
    print("Mayor:", formatear(mayor))
    print("Menor:", formatear(menor))
    print("Promedio:", formatear(promedio(total, cantidad)))
```

Con las ventas del día de ejemplo, el programa completo imprime:

```
Tienda Amparo · Reporte de fin de día
-------------------------------------
Ventas registradas: 6
Ventas rechazadas: 0
Total: 55.15 USD
Mayor: 25.00 USD
Menor: 1.10 USD
Promedio: 9.19 USD
```

Fíjate en el `if cantidad == 0` de `promedio`. Un día sin ventas, el promedio sería una división entre cero, y Python se detendría con un error. Poner ese cuidado dentro de la función tiene una ventaja: quien la usa no tiene que acordarse. Así, con solo «fin» en la entrada, el reporte dice 0 en todo, sin fallar.

*Diagrama: **Los datos que pasan de un paso al siguiente.** Arriba, una vuelta del bucle: `pedir_venta` entrega el texto `"12.50"`, `float` lo convierte en 12.5, `es_valida` responde `True` (verde, hacia los acumuladores) o `False` (naranja, hacia `rechazadas`), y una flecha punteada vuelve a empezar. Abajo, al terminar: los cinco valores bajan a `imprimir_reporte`, que pide ayuda a `formatear` y a `promedio` y escribe en la pantalla. Las flechas azules son argumentos que entran; las verdes, valores que salen con `return`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-5))

Lo que entra y lo que sale de una función, junto con su nombre, es su **interfaz** (*interface*): el contrato con quien la usa. La de `promedio` dice: «dame un total y una cantidad, y te devuelvo el promedio; si la cantidad es cero, te devuelvo cero». Quien llama a `promedio` no necesita saber nada más. El capítulo 13 convierte esas frases en especificaciones y pruebas.

¿Por qué no usar variables globales y ahorrarse los parámetros? Porque entonces, para entender `imprimir_reporte`, tendrías que buscar en todo el programa quién toca `total` y cuándo. Con parámetros, todo lo que la función usa está escrito en su primera línea.

Y la restricción del principio: sin listas, la lectura y las cuentas tienen que ir juntas, dentro del mismo bucle, porque cada venta se usa y se olvida. Con las listas del capítulo 9, el árbol se puede partir de otra forma: una función lee todas las ventas y las devuelve juntas, y otras calculan el total, la mayor o el promedio sobre esa colección.

### Práctica (en la terminal): El reporte en tu computadora

Vas a correr el esqueleto y el reporte completo, primero escribiendo las ventas a mano y después pasándoselas de una vez. Necesitas Python 3.11 o más nuevo y la carpeta `caja-tienda` del [proyecto del curso](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip). Abre la terminal en la carpeta donde quedó `caja-tienda`.

```
# Windows
cd caja-tienda
py cap08_descomposicion/01_esqueleto.py
py cap08_descomposicion/02_reporte_fin_de_dia.py
"12.50", "0", "-3", "25.00", "fin" | py cap08_descomposicion/02_reporte_fin_de_dia.py

# macOS y Linux
cd caja-tienda
python3 cap08_descomposicion/01_esqueleto.py
python3 cap08_descomposicion/02_reporte_fin_de_dia.py
printf '12.50\n0\n-3\n25.00\nfin\n' | python3 cap08_descomposicion/02_reporte_fin_de_dia.py
```

1. Corre el esqueleto y lee sus dos líneas.
2. Corre el reporte. Cuando pida «Venta (o fin):», escribe las seis ventas del día de ejemplo, una por línea, y al final `fin`.
3. Corre la última línea: le pasa cinco entradas de una vez, por una **tubería** (*pipe*), sin que tengas que escribirlas.

**Qué observar:** el esqueleto corre aunque no calcula nada. El reporte con las ventas de ejemplo da 6 registradas, total 55.15 USD, mayor 25.00, menor 1.10 y promedio 9.19 USD, lo mismo que el laboratorio. Con la tubería, el programa no se detiene a esperar: lee cada línea como si la hubieras escrito, y el reporte dice 2 registradas, 2 rechazadas, total 37.50 USD, mayor 25.00, menor 12.50 y promedio 18.75 USD. Los «Venta (o fin):» salen todos seguidos en una línea, porque las respuestas no las escribiste tú y no hubo un Enter tuyo entre una y otra.

## Cuándo un paso es demasiado grande y cuándo demasiado pequeño

El análisis descendente dice que hay que partir, pero no dice cuánto. Si partes poco, quedan funciones enormes; si partes de más, el programa se llena de funciones que no aportan nada. No hay una regla exacta, pero sí señales que ayudan.

> **Imagínalo así.** Una receta que dice «haz la cena» no sirve: es demasiado grande. Una que dice «toma la cuchara con la mano derecha, levántala diez centímetros, gírala» tampoco: es tan detallada que se pierde de vista qué estás cocinando. Una buena receta tiene pasos como «sofríe la cebolla hasta que esté transparente»: cada uno se entiende de un vistazo y dice para qué es.

Un paso es **demasiado grande** cuando:

- No lo puedes describir en una frase sin usar «y»: «pide las ventas **y** las valida **y** las suma **y** imprime».
- No cabe entero en la pantalla, y para leerlo tienes que subir y bajar.
- Necesitas comentarios para separar sus partes: `# ahora calculo el promedio`. Ese comentario está pidiendo ser el nombre de una función.
- Para probarlo, tienes que probarlo todo junto, porque sus partes no se pueden usar por separado.

Un paso es **demasiado pequeño** cuando su nombre no dice más que su código. Una función `sumar_uno(n)` que hace `return n + 1` obliga a quien lee `cantidad = sumar_uno(cantidad)` a ir a buscarla para descubrir algo que `cantidad = cantidad + 1` decía solo. Por eso, en el árbol del reporte, sumar, contar y actualizar la mayor y la menor no tienen función propia: son instrucciones sueltas dentro del bucle, ya obvias.

El tamaño justo se parece a `es_valida` y a `promedio`: una sola tarea, un nombre que la dice, y un cuerpo que se entiende de un vistazo. Esta función tiene una sola línea y se gana su lugar igual, porque el día que la regla cambie (por ejemplo, si Amparo decide rechazar también las ventas de más de 500 USD), el cambio se hace en un solo sitio, con un nombre que dice qué se está cambiando.

*Diagrama: **El tamaño de un paso.** Tres columnas. A la izquierda, en naranja, `hacer_todo()`: una sola función que pide, valida, suma, formatea e imprime, con sus comentarios separando las partes. En el centro, en verde, `es_valida` y `promedio`: una tarea cada una. A la derecha, punteada, `sumar_uno(n)`: un nombre que no agrega nada a `n + 1`. Abajo, las dos preguntas que deciden: ¿se entiende de un vistazo? ¿El nombre dice más que el código?* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/08-descomposicion.html#08-diagrama-6))

Una prueba práctica: lee en voz alta el cuerpo de la función de arriba, `cerrar_dia`, usando solo los nombres de las funciones que llama. Si suena como el pseudocódigo del primer nivel, el tamaño está bien.

## Controlar la complejidad: que cada parte quepa en la cabeza

¿Por qué tanto trabajo, si el programa completo del reporte tiene poco más de cuarenta líneas de código y se podría escribir de un tirón? Porque los programas crecen, y la cabeza de quien los escribe no.

> **Imagínalo así.** Cuando manejas un auto, pisas el freno y el auto frena. No piensas en el líquido de frenos, las pastillas ni los discos. Alguien los diseñó para que no tuvieras que pensar en ellos. El pedal es una cara simple que esconde una máquina complicada. Una buena función es un pedal.

Esa idea tiene nombre: **abstracción** (*abstraction*). Cuando `imprimir_reporte` llama a `formatear(total)`, no sabe ni le importa cómo se consiguen los dos decimales. Le basta con el nombre y la interfaz: entra un número, sale un texto. Gracias a eso, al leer `imprimir_reporte` piensas en seis líneas, no en seis líneas más los detalles de cada función que llaman.

La **complejidad** (*complexity*) de un programa, en este sentido, es cuánto hay que tener en la cabeza a la vez para entender una parte. El análisis descendente la controla de tres formas:

- **Cada parte se entiende sola.** Para entender `promedio` no hace falta leer `cerrar_dia`. Para entender `cerrar_dia` no hace falta leer `promedio`: basta con su nombre.
- **Los cambios quedan localizados.** Si Amparo quiere que el reporte diga también cuántas ventas llevaron descuento (las de 20 USD o más), el cambio toca dos lugares conocidos: un contador más en `cerrar_dia` y una línea más en `imprimir_reporte`. Lo demás no se entera.
- **Los errores tienen dónde esconderse, y dónde encontrarlos.** Si el promedio sale mal, el sospechoso principal es `promedio`, y se puede probar sola, con números inventados, sin escribir ventas. Probar una función a la vez es lo que hace el capítulo 13.

Hay un límite que esta forma de trabajar respeta: las personas solo pueden pensar en unas pocas cosas a la vez. Un programa de cuarenta líneas cabe en la cabeza; uno de cinco mil, no. Pero cinco mil líneas partidas en funciones de diez, con nombres claros y bien agrupadas, sí se pueden recorrer: en cada momento solo miras una función y los nombres de las que llama.

> **En la práctica.** **Partir el trabajo en un equipo.** En una empresa de software, el análisis descendente no se queda en el código: es la forma de repartir el trabajo. Un pedido grande, como «queremos un reporte de ventas en la app», se parte en historias de usuario y en tareas, cada una del tamaño de lo que una persona hace en uno o dos días, y se reparte en el equipo. Es el mismo árbol, con nombres de personas en las hojas. El curso de Ingeniería de software lo trata en su capítulo de [metodologías](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html). Lo mismo pasa al trabajar con un asistente de inteligencia artificial: pedirle «hazme el sistema de la tienda» de una vez suele dar un programa largo que nadie revisa bien; pedirle una función a la vez, con su interfaz clara, da piezas que se pueden leer y probar. Cómo trabajar así está en [Programar con IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html).

## Lo que te llevas

**Si un paso no se entiende de un vistazo, todavía se puede partir.** El análisis descendente empieza por el problema entero, escrito en una frase, y lo parte en subproblemas; el refinamiento paso a paso detalla cada uno, sin cambiar lo que hace, hasta que cada línea es una instrucción o la llamada a una función que ya existe. Dibujados juntos, los niveles forman un árbol: cada caja es una función y cada línea que baja es una llamada. Con esqueletos, el programa corre desde el primer nivel y se refina una función a la vez. Los datos viajan entre funciones solo por sus dos puertas, los parámetros y `return`, y esa interfaz es lo único que necesita saber quien usa una función. Un paso es demasiado grande si no cabe en una frase sin «y», y demasiado pequeño si su nombre no dice más que su código. Todo esto sirve para lo mismo: que cada parte quepa en la cabeza. En el capítulo siguiente, las ventas dejan de pasar de una en una y se guardan juntas en una colección.

## Pruébate

### Pruébate

- **¿Qué es un subproblema en el análisis descendente?**
  Respuesta: Un problema más pequeño que, resuelto junto con los demás, resuelve el problema de arriba. Por ejemplo, «imprimir el reporte» es un subproblema de «cerrar el día y dar el reporte».
- **¿Cuándo se deja de refinar un paso?**
  Respuesta: Cuando ya es una instrucción del lenguaje o la llamada a una función que existe. `es_valida` se refina una vez, con `return monto > 0`, y ahí se para.
- **¿Para qué sirve un esqueleto (*stub*)?**
  Respuesta: Para que el programa corra antes de estar terminado. Tiene el nombre y los parámetros de la función, y un cuerpo provisional que avisa que falta y devuelve un valor que deja seguir.
- **¿Cómo llega el total calculado en `cerrar_dia` hasta `imprimir_reporte`?**
  Respuesta: Como argumento: `cerrar_dia` llama a `imprimir_reporte(cantidad, rechazadas, total, mayor, menor)`, y el total entra por el parámetro `total`. Ninguna de las dos mira las variables de la otra.
- **¿Por qué `promedio` revisa si la cantidad es cero?**
  Respuesta: Porque un día sin ventas la división sería entre cero, y el programa se detendría con un error. Al ponerlo dentro de la función, nadie que la use tiene que acordarse.
- **¿Por qué no hay una función `sumar_uno`?**
  Respuesta: Porque su nombre no diría más que `cantidad = cantidad + 1`, y obligaría a ir a buscarla para entender algo obvio. Es un paso demasiado pequeño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el artículo de George A. Miller de 1956 sobre «el número mágico siete» y por qué se cita al hablar de programas?
   Pista: busca «The Magical Number Seven, Plus or Minus Two» y estudios más recientes sobre la memoria de trabajo.
2. ¿Qué es la programación estructurada y qué tuvo que ver la carta de Edsger Dijkstra sobre la instrucción `goto`?
   Pista: busca «Go To Statement Considered Harmful» (1968).
3. ¿En qué se diferencian la cohesión y el acoplamiento de un módulo, y por qué se busca alta cohesión y bajo acoplamiento?
   Pista: busca «cohesion and coupling» en diseño de software.
4. ¿Qué son los diagramas de estructura (*structure charts*) y cómo se dibujan los datos que pasan entre módulos?
   Pista: busca «structure chart» y «diseño estructurado».
5. ¿Qué es un objeto simulado (*mock*) en las pruebas, y en qué se parece a un esqueleto?
   Pista: busca «stub frente a mock».

## Para saber más

### Para saber más

- [Program Development by Stepwise Refinement](https://people.inf.ethz.ch/wirth/Articles/StepwiseRefinement.pdf) · el artículo de Niklaus Wirth de 1971, en el sitio de la ETH de Zúrich, en inglés
- [Top-down and bottom-up design](https://en.wikipedia.org/wiki/Top-down_and_bottom-up_design) · los dos caminos del diseño, su historia y dónde se usa cada uno, en Wikipedia, en inglés
- [Definiendo funciones](https://docs.python.org/es/3/tutorial/controlflow.html) · el tutorial oficial de Python, para repasar parámetros y valores de retorno, en español
- [Python Tutor](https://pythontutor.com/) · pega el reporte de este capítulo y mira cómo viajan los datos entre los marcos, gratis y sin registro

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

---

# Especificar y probar: tu primera prueba

*Hasta ahora, para saber si un programa funcionaba, lo corrías y mirabas el resultado. Eso sirve una vez, pero no cada vez que cambias algo. En este capítulo escribes primero qué debe hacer una función, con lo que recibe, lo que devuelve y lo que supone, y después un programa que lo comprueba por ti: tu primera prueba automática, con assert y con pytest. Aprendes a elegir los casos que vale la pena probar, a leer el informe cuando una prueba falla y a trabajar en el ciclo rojo y verde, siempre con las funciones de la caja de Amparo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html.

## Especificar: qué recibe una función, qué devuelve y qué supone (precondición y postcondición)

En el capítulo 12 viste cómo encontrar un error después de que aparece. Este capítulo da la vuelta: decir con precisión qué debe hacer cada función, y dejar un programa que avise apenas deje de hacerlo.

> **Imagínalo así.** Cuando Amparo le encarga pan al panadero, no le dice «tráeme pan». Le dice: «cincuenta panes, el sábado a las seis, a 0,20 cada uno, y te pago al recibirlos». El encargo dice qué entrega el panadero, cuándo y a qué precio, y también lo que supone: que Amparo paga. Si ella no paga, el panadero ya no está obligado a nada. Con ese papel en la mano, cualquiera de los dos puede comprobar el sábado si se cumplió lo acordado.

Una función también puede tener su encargo por escrito. Se llama **especificación** (*specification*): la descripción de qué hace una función, sin decir cómo lo hace. Tiene tres partes:

- **Qué recibe**: sus parámetros y de qué tipo son.
- **Qué supone**: la **precondición** (*precondition*), lo que debe ser cierto antes de llamarla. Si quien la llama no la cumple, la función no promete nada.
- **Qué devuelve**: la **postcondición** (*postcondition*), lo que será cierto cuando termine, siempre que se haya cumplido la precondición.

Las dos juntas forman un **contrato** (*contract*) entre la función y quien la usa. Este es el de la función que calcula lo que paga un cliente en la caja de Amparo. En Python, la especificación se escribe en la **cadena de documentación** (*docstring*): el texto entre comillas triples justo debajo del `def`.

```
def precio_con_descuento(monto):
    """Lo que paga el cliente por una venta.

    Recibe: monto, el valor de la venta en USD.
    Supone: monto es mayor que 0. Si no, lanza ValueError.
    Devuelve: el monto con 5 % de descuento si es de 20 USD o más,
    y el monto tal cual si es menor, redondeado a dos decimales.
    """
```

Fíjate en lo que la especificación **no** dice: no dice si se usa un `if` o dos, ni en qué orden se hacen las cuentas. Quien llama a la función solo necesita el contrato. Quien la escribe puede cambiar el cómo, siempre que cumpla lo prometido.

*Diagrama: **El contrato de una función.** En el centro, una caja con el nombre `precio_con_descuento`. A la izquierda entra `monto`, con la precondición en un recuadro: «monto > 0». A la derecha sale el resultado, con la postcondición: «con 5 % menos si monto ≥ 20; igual si es menor; dos decimales». Debajo, tres ejemplos que cumplen el contrato (12,50 → 12,50; 25,00 → 23,75; 20,00 → 19,00) y uno que rompe la precondición (0), que la función rechaza con `ValueError`. Arriba, una nota: la especificación dice qué; el código de adentro es el cómo, y puede cambiar.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-1))

Esta función no se queda callada cuando le pasan un monto de 0: lo rechaza con un error, como viste en el capítulo 12. Las primeras líneas de su cuerpo son estas:

```
    if monto <= 0:
        raise ValueError("una venta debe ser mayor que 0")
```

`raise` **lanza** (*raise*) un error a propósito: detiene la función y le avisa a quien la llamó, con un mensaje. Así, una venta de 0 no pasa en silencio. Cómo se atrapa y se maneja ese error en Python está en [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html).

Escribir la especificación antes que el código tiene un efecto que sorprende: obliga a decidir cosas que de otro modo nadie decide. ¿Una venta de 20 USD justos lleva descuento? ¿Qué promedio tiene un día sin ventas? Amparo responde: los 20 USD justos sí llevan descuento («de 20 o más», dice su cuaderno), y un día sin ventas tiene promedio 0. Esas respuestas van a la especificación, y de ahí, como vas a ver, a las pruebas.

## Por qué probar con código y no solo a mano

En el capítulo 6 seguiste programas a mano, con una tabla de traza. Es la mejor forma de entender un programa. Pero para comprobar que sigue funcionando después de cada cambio, hay una mejor.

> **Imagínalo así.** Antes de despegar, los pilotos recorren una lista de verificación impresa: combustible, frenos, aletas, puertas. No es que no sepan pilotear. Es que la memoria falla cuando una tarea se repite cientos de veces, y la lista no. Una prueba automática es la lista del piloto, escrita para que la recorra la computadora.

Así se prueba a mano: un programa muestra resultados y tú los comparas con lo que esperabas.

```
from ventas import precio_con_descuento

print("12.50 ->", precio_con_descuento(12.50), "(esperaba 12.5)")
print("25.00 ->", precio_con_descuento(25.00), "(esperaba 23.75)")
print("20.00 ->", precio_con_descuento(20.00), "(esperaba 19.0)")
print("19.99 ->", precio_con_descuento(19.99), "(esperaba 19.99)")
```

```
12.50 -> 12.5 (esperaba 12.5)
25.00 -> 23.75 (esperaba 23.75)
20.00 -> 19.0 (esperaba 19.0)
19.99 -> 19.99 (esperaba 19.99)
```

Funciona, pero la comparación la haces tú, con los ojos. Con cuatro líneas es fácil. Con cuarenta, después del décimo cambio del día, un 19.9 donde decía 19.0 pasa sin que lo notes. Y el problema más serio no es el de hoy: es que mañana alguien cambia una línea para arreglar otra cosa, y lo que funcionaba deja de funcionar. Eso tiene nombre: una **regresión** (*regression*), algo que andaba bien y se rompió por un cambio en otra parte.

Una **prueba automática** (*automated test*) es un programa que llama a otro con datos elegidos, compara el resultado con el esperado y dice si coinciden. La comparación la hace la computadora, que no se cansa ni se distrae, y que puede repetir cien comprobaciones en una fracción de segundo cada vez que cambias algo.

*Diagrama: **Probar a mano y probar con código.** Dos columnas. A la izquierda, «a mano»: el programa imprime resultados, una persona los lee y los compara con lo que esperaba, y después de cada cambio hay que volver a hacerlo todo; el ojo se cansa y un 19.9 pasa por 19.0. A la derecha, «con código»: la prueba guarda el valor esperado junto a cada caso, la computadora compara y responde con una sola línea, «11 passed», o señala exactamente cuál falló. Abajo, la pregunta que responde cada una: a mano, «¿funciona ahora?»; con código, «¿sigue funcionando después de cada cambio?».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-2))

## `assert`: afirmar lo que debería ser cierto

El primer paso para que la computadora compare es una instrucción que ya conoces del capítulo 6: `assert`.

> **Imagínalo así.** Cuando Amparo cierra la caja, cuenta los billetes y dice en voz alta: «aquí tiene que haber 55,15». Si hay eso, sigue con lo suyo sin decir nada más. Si no, se detiene y no se va a su casa hasta saber por qué. `assert` hace lo mismo: afirma algo, y si no se cumple, detiene el programa.

Una **afirmación** (*assertion*) es la instrucción `assert` seguida de una condición. Si la condición es verdadera, no pasa nada y el programa sigue. Si es falsa, el programa se detiene con un `AssertionError`. En el capítulo 6 usaste `assert` *dentro* de un programa, para escribir lo que debía ser cierto en un punto. Aquí lo usas *desde afuera*: para comprobar que una función cumple su contrato.

```
from ventas import precio_con_descuento

assert precio_con_descuento(12.50) == 12.50
assert precio_con_descuento(25.00) == 23.75
assert precio_con_descuento(20.00) == 19.00
assert precio_con_descuento(19.99) == 19.99
print("Las 4 afirmaciones se cumplen.")
```

```
Las 4 afirmaciones se cumplen.
```

Ahora el programa compara por ti, y solo habla si algo está mal. Para ver cómo habla, este otro tiene un error a propósito: la función compara con `>` en lugar de `>=`, así que una venta de 20 USD justos se queda sin descuento.

```
def precio_con_descuento(monto):
    if monto > 20:
        return round(monto * 0.95, 2)
    return round(monto, 2)

assert precio_con_descuento(25.00) == 23.75
assert precio_con_descuento(20.00) == 19.00, "una venta de 20 USD debe llevar descuento"
print("Esta línea no se llega a ejecutar.")
```

```
Traceback (most recent call last):
  File "...\03_afirmacion_que_falla.py", line 9, in <module>
    assert precio_con_descuento(20.00) == 19.00, "una venta de 20 USD debe llevar descuento"
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: una venta de 20 USD debe llevar descuento
```

La primera afirmación pasa: 25,00 sigue llevando descuento. La segunda falla, y el mensaje que escribiste después de la coma aparece en la última línea. Es la línea que conviene leer primero, como aprendiste en el capítulo 12.

Fíjate en que las afirmaciones comparan con números redondeados. Como viste en el capítulo 3, los números reales se guardan en binario y algunos no caben exactos: `0.1 + 0.2` da `0.30000000000000004`. Por eso la especificación de la caja dice «redondeado a dos decimales», y las pruebas comparan contra esos dos decimales.

Una advertencia que vale para siempre. Python puede correr un programa en **modo optimizado** (*optimized mode*), con la opción `-O`, y en ese modo **se salta todas las instrucciones `assert`**, como si no estuvieran. Lo dice la referencia del lenguaje. Por eso `assert` sirve para comprobar el programa mientras lo escribes y lo pruebas, pero no para validar lo que escribe el usuario: esa validación va con un `if` y un `raise`, como en `precio_con_descuento`, que funciona igual con `-O` o sin él.

### Práctica (en la terminal): Las afirmaciones en tu computadora, con y sin `-O`

Necesitas Python 3.11 o más nuevo y el proyecto `caja-tienda` descomprimido (descárgalo de [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)). Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py cap13_primera_prueba/02_afirmaciones.py
py cap13_primera_prueba/03_afirmacion_que_falla.py
py -O cap13_primera_prueba/03_afirmacion_que_falla.py

# macOS y Linux
python3 cap13_primera_prueba/02_afirmaciones.py
python3 cap13_primera_prueba/03_afirmacion_que_falla.py
python3 -O cap13_primera_prueba/03_afirmacion_que_falla.py
```

1. Corre el primero y lee su única línea de salida.
2. Corre el segundo y busca en el mensaje el número de línea y el texto después de `AssertionError`.
3. Corre el segundo otra vez, ahora con `-O`.

**Qué observar:** el primero dice «Las 4 afirmaciones se cumplen.». El segundo se detiene en la línea 9 con `AssertionError: una venta de 20 USD debe llevar descuento`. Con `-O`, el mismo programa no se detiene: imprime «Esta línea no se llega a ejecutar.», que esta vez sí se ejecutó, porque Python se saltó las dos afirmaciones. El error de la función sigue ahí; solo dejó de haber quien lo vigile.

## Una prueba automática con pytest: archivos y funciones `test_`

Un archivo lleno de `assert` tiene un problema: se detiene en la primera que falla, y no sabes nada de las demás. Hace falta alguien que corra cada comprobación por separado y al final entregue un informe.

> **Imagínalo así.** Un inspector recorre un edificio con una planilla: revisa la puerta de emergencia, los extintores, las luces y la escalera, uno por uno. Si un extintor está vencido, lo anota y sigue con lo demás; no se va del edificio en el primero que falla. Al final entrega el informe: cuántas cosas revisó, cuántas pasaron y cuáles fallaron, con el detalle de cada una.

Ese inspector se llama **marco de pruebas** (*test framework*): un programa que encuentra las pruebas, las corre una por una y da el informe. El más usado en Python es **pytest**, libre y gratuito. La biblioteca estándar trae otro, `unittest`, y cada lenguaje tiene los suyos; la idea es la misma en todos.

pytest se basa en dos convenciones de nombres, que dice su documentación:

- Busca los archivos que se llaman `test_*.py` (o `*_test.py`).
- Dentro de ellos, corre cada función cuyo nombre empieza con `test`.

Cada una de esas funciones es **una prueba** (*a test*): llama a la función que se prueba y afirma con `assert` lo que debe dar. Si la función de prueba termina sin error, la prueba **pasa**. Si un `assert` falla o salta cualquier otro error, la prueba **falla**, y pytest sigue con la siguiente. Así empieza `test_ventas.py`, el archivo de pruebas de `ventas.py`:

```
from ventas import precio_con_descuento

def test_venta_chica_sin_descuento():
    assert precio_con_descuento(12.50) == 12.50

def test_venta_grande_con_descuento():
    assert precio_con_descuento(25.00) == 23.75

def test_justo_20_lleva_descuento():
    assert precio_con_descuento(20.00) == 19.00
```

Los nombres son largos a propósito: cuando una prueba falla, su nombre es lo primero que lees, y tiene que decir qué caso se rompió. Nadie llama a estas funciones desde el programa. Las encuentra y las llama pytest.

*Diagrama: **Cómo pytest encuentra y corre las pruebas.** De izquierda a derecha, en cuatro pasos. Primero, la carpeta del proyecto, con `ventas.py`, `test_ventas.py` y `02_afirmaciones.py`; pytest elige solo el archivo que empieza con `test_`. Segundo, dentro de `test_ventas.py`, las funciones que empiezan con `test`, cada una como una ficha. Tercero, pytest llama a cada ficha por separado: las que terminan sin error se marcan con un punto verde y la que falla con una F naranja, sin detener a las demás. Cuarto, el informe: una fila de puntos, el detalle de lo que falló y la línea final, por ejemplo «1 failed, 10 passed».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-3))

Para el caso inválido hace falta afirmar lo contrario: que la función **se niegue**. pytest trae para eso `pytest.raises`:

```
import pytest

def test_venta_cero_se_rechaza():
    with pytest.raises(ValueError):
        precio_con_descuento(0)
```

Se lee así: «dentro de este bloque, espero un `ValueError`». La palabra `with` abre un bloque con sangría, como un `if`. Si la función lanza el error, la prueba pasa. Si devuelve un precio como si nada, la prueba falla con el mensaje `DID NOT RAISE` («no lanzó el error»).

El archivo completo tiene 11 pruebas. Al correrlas, pytest muestra un punto por cada prueba que pasa y termina con el resumen:

```
...........                                                              [100%]
11 passed in 0.02s
```

Cuando una falla, el punto se vuelve una `F` y aparece el detalle. Esta es la salida de `rojo_contar_con_descuento.py`, un archivo con un error a propósito en otra función de la caja, `contar_con_descuento`, que cuenta cuántas ventas del día llevaron descuento:

```
.F                                                                       [100%]
================================== FAILURES ===================================
____________________ test_contar_con_descuento_en_el_borde ____________________

    def test_contar_con_descuento_en_el_borde():
>       assert contar_con_descuento([20.00, 19.99]) == 1
E       assert 0 == 1
E        +  where 0 = contar_con_descuento([20.0, 19.99])

cap13_primera_prueba\rojo_contar_con_descuento.py:21: AssertionError
=========================== short test summary info ===========================
FAILED cap13_primera_prueba/rojo_contar_con_descuento.py::test_contar_con_descuento_en_el_borde
1 failed, 1 passed in 0.06s
```

*Diagrama: **Cómo leer el informe de una prueba que falla.** La salida de `rojo_contar_con_descuento.py` con cinco llamadas numeradas. ① La fila de resultados, `.F`: una prueba pasó y una falló. ② El nombre de la prueba que falló, entre rayas: dice qué caso se rompió. ③ La línea marcada con `>`: la afirmación que no se cumplió. ④ Las líneas con `E`: lo que la función devolvió (0) frente a lo que la prueba esperaba (1), y con qué datos se llamó. ⑤ La línea final: archivo y número de línea, y el resumen «1 failed, 1 passed».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-4))

pytest hace algo que `assert` solo no hace: no se limita a decir «falso». Muestra los dos lados de la comparación, `0 == 1`, y de dónde salió el 0: de llamar a `contar_con_descuento([20.0, 19.99])`. Con eso ya sabes qué buscar: la función no contó la venta de 20,00. Si abres el archivo, la causa es la misma de antes, un `>` donde la especificación pedía `>=`.

> **Laboratorio interactivo: Rojo y verde: rompe una función de la caja y mira qué prueba falla y por qué**
>
> El archivo `ventas.py` de la caja, con sus cuatro funciones, y las 11 pruebas de `test_ventas.py`, que corren con pytest de verdad, dentro de la página. Elige un error de la lista (comparar con `>`, un descuento de 50 %, olvidar el rechazo, un total que empieza en 1, un promedio sin redondear o sin prever un día sin ventas), o cambia el código a mano, y pulsa «Correr las pruebas». Cada prueba se pinta en verde o en rojo, y las rojas muestran la línea `E` con lo que esperaban y lo que obtuvieron. La lectura cuenta cuántas cayeron y explica por qué esas y no otras.
>
> Las pruebas corren con pytest de verdad, dentro de la página. La primera vez tarda unos segundos, porque se descargan Python y pytest.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-lab-1

### Práctica (en la terminal): Instala pytest y corre tus primeras pruebas

Vas a instalar pytest con el archivo `requirements.txt` del proyecto, que fija la versión 9.2.0, y a correr las pruebas del capítulo. Abre una terminal en la carpeta `caja-tienda`. Si prefieres no instalar nada en tu Python principal, usa un entorno virtual; cómo se crea está en [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html).

```
# Windows
py -m pip install -r requirements.txt
py -m pytest cap13_primera_prueba
py -m pytest cap13_primera_prueba/rojo_contar_con_descuento.py

# macOS y Linux
python3 -m pip install -r requirements.txt
python3 -m pytest cap13_primera_prueba
python3 -m pytest cap13_primera_prueba/rojo_contar_con_descuento.py
```

1. Instala pytest con el primer comando.
2. Corre las pruebas de la carpeta del capítulo y cuenta los puntos.
3. Corre el archivo `rojo_` y busca las líneas que empiezan con `E`.
4. Abre `cap13_primera_prueba/ventas.py` en tu editor, cambia el `>=` de `precio_con_descuento` por `>`, guarda y repite el paso 2. Al terminar, devuelve el `>=` a su lugar.

**Qué observar:** el paso 2 muestra 11 puntos y `11 passed`. El paso 3, `1 failed, 1 passed`, con `assert 0 == 1`. pytest no junta solos los archivos `rojo_`, porque no empiezan con `test_`: solo los corre si los nombras. En el paso 4 cae una sola prueba, `test_justo_20_lleva_descuento`, con `assert 20.0 == 19.0`: la venta de 20 USD dejó de llevar descuento y la prueba lo notó en una fracción de segundo. El tiempo del resumen cambia de una computadora a otra.

### En otros lenguajes

La misma prueba en JavaScript, con el corredor de pruebas que trae Node.js (`node --test`), y en Go, con el paquete `testing` (`go test`). Cambian los nombres y la forma de afirmar; la idea es idéntica: una función de prueba por caso, que llama a la función y compara con lo esperado.

```
const test = require("node:test");
const assert = require("node:assert");

test("justo 20 lleva descuento", () => {
  assert.strictEqual(precioConDescuento(20.0), 19.0);
});
```

```
func TestJusto20LlevaDescuento(t *testing.T) {
	if got := PrecioConDescuento(20.0); got != 19.0 {
		t.Errorf("PrecioConDescuento(20) = %v, quería 19", got)
	}
}
```

En Go, la convención es parecida a la de pytest: el archivo termina en `_test.go` y cada prueba es una función que empieza con `Test`.

## Elegir los casos: el normal, los bordes y los inválidos

No se puede probar una función con todos los montos posibles. Hay que elegir pocos casos, pero los que más dicen.

> **Imagínalo así.** El ascensor de un edificio dice «máximo 8 personas». Para comprobar que funciona, nadie lo prueba con 1, con 2, con 3 y así hasta 8. Se prueba con un grupo normal, de 4; con 8 justas, el límite; y con 9, para ver que suena la alarma. Si funciona con 4, con 8 y con 9, es casi seguro que funciona con 5, 6 y 7.

Los casos de prueba se eligen en tres familias:

- **El caso normal** (*happy path*, el camino feliz): el uso de todos los días. Una venta de 12,50 y otra de 25,00.
- **Los casos borde** (*edge cases*): los valores justo en el límite de una regla y justo al lado. Donde la especificación cambia de comportamiento, en 20 USD, se prueba 20,00 y 19,99. Para las listas, la vacía (un día sin ventas) y la de un solo elemento.
- **Los casos inválidos** (*invalid input*): lo que no cumple la precondición. Un monto de 0 y uno negativo, para comprobar que la función los rechaza.

La razón de los bordes es la de siempre: ahí se esconden los errores. Un `>` donde iba `>=`, un `range` que se queda corto, el error de uno de más o uno de menos del capítulo 6. La venta de 25,00 da lo mismo con `>` que con `>=`; solo la de 20,00 los distingue. Por eso a esta técnica se le llama **análisis de valores límite** (*boundary value analysis*).

*Diagrama: **Elegir los casos en una recta.** Una recta de montos en USD, de −5 a 30, partida en tres zonas por dos marcas. A la izquierda de 0, en naranja, «rechazada: ValueError». Entre 0 y 20, en gris, «sin descuento». Desde 20, en verde, «5 % de descuento». Sobre la recta, los casos que prueba `test_ventas.py`: −3,50 y 0 (inválidos), 12,50 (normal), 19,99 y 20,00 (los bordes, uno a cada lado de la marca) y 25,00 (normal). Una flecha señala el 20,00 con la nota: «aquí `>` y `>=` dan distinto». Abajo, aparte, los bordes de una lista: `[]` (día sin ventas) y las seis ventas del día.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-5))

Con esa idea, las 11 pruebas de `test_ventas.py` cubren esto:

| Familia | Caso | Se espera |
|---|---|---|
| Normal | `precio_con_descuento(12.50)` | 12.50, sin descuento |
| Normal | `precio_con_descuento(25.00)` | 23.75 |
| Borde | `precio_con_descuento(20.00)` | 19.00: los 20 USD justos sí llevan descuento |
| Borde | `precio_con_descuento(19.99)` | 19.99 |
| Inválido | `precio_con_descuento(0)` y `(-3.50)` | `ValueError` |
| Normal | total y promedio de las ventas del día | 55.15 y 9.19 |
| Borde | total y promedio de `[]` | 0 y 0 |
| Normal | `contar_con_descuento` de las ventas del día | 1 (la de 25,00) |
| Borde | `contar_con_descuento([20.00, 19.99])` | 1 |

¿De dónde salen los valores esperados? **De la especificación, nunca del programa.** Si corres la función, ves que da 23.75 y copias ese número en la prueba, la prueba solo comprueba que la función hace lo que ya hacía, aunque esté mal. El valor esperado se calcula aparte, a mano o con la calculadora: 25 menos el 5 % es 23,75. Si la función y tu cuenta no coinciden, uno de los dos está mal, y vale la pena saber cuál.

### Práctica (en el navegador): Qué pasa si faltan las pruebas de borde

Vas a usar el laboratorio «Rojo y verde» de la sección anterior para ver qué pruebas atrapan cada error.

1. En la lista, elige «Compara con > en lugar de >=» y corre las pruebas. Anota qué pruebas quedan en rojo.
2. Elige «El promedio no prevé un día sin ventas» y corre las pruebas otra vez. Anota cuáles caen.
3. Para cada error, pregúntate: si el archivo de pruebas tuviera solo los casos normales (12,50, 25,00 y las ventas del día), ¿alguna prueba lo habría notado?
4. Vuelve a «Sin romper» y, a mano, cambia en `ventas.py` el `>=` de `contar_con_descuento` por `>`. Corre las pruebas.

**Qué observar:** en el paso 1 cae solo `test_justo_20_lleva_descuento`, y en el paso 2 solo `test_dia_sin_ventas`, con `ZeroDivisionError`. Las dos son pruebas de borde: con solo los casos normales, los dos errores habrían pasado sin que nadie los viera. En el paso 4 cae solo `test_contar_con_descuento_en_el_borde`. En los tres casos, el caso normal da lo mismo con el error que sin él; solo el borde los distingue.

## De rojo a verde: escribir la prueba, verla fallar y hacerla pasar

Hasta aquí, las pruebas llegaron después de la función. Se pueden escribir antes, y conviene más de lo que parece.

> **Imagínalo así.** Los detectores de humo tienen un botón de prueba. Cuando instalas uno, lo aprietas y suena. Si nunca lo apretaste, no sabes si funciona: puede que no tenga batería y que nunca vaya a sonar. Una prueba que nunca viste fallar es ese detector: tal vez vigila, tal vez no.

El ciclo tiene dos colores, los que usa casi toda herramienta de pruebas:

1. **Rojo** (*red*): escribes la prueba de lo que todavía no existe o no funciona, la corres y la ves fallar. Así compruebas que la prueba es capaz de fallar, y que falla por la razón que esperabas.
2. **Verde** (*green*): escribes el código mínimo para que la prueba pase, y la corres otra vez.

Después del verde, con la prueba vigilando, puedes ordenar el código con tranquilidad: si lo rompes, la prueba se pone roja. Así se escribió `contar_con_descuento`. Primero, las dos pruebas, antes que la función:

```
def test_contar_con_descuento():
    assert contar_con_descuento([12.50, 3.75, 8.20, 1.10, 25.00, 4.60]) == 1

def test_contar_con_descuento_en_el_borde():
    assert contar_con_descuento([20.00, 19.99]) == 1
```

**Rojo, primera vez.** Como la función todavía no existe, pytest ni siquiera puede cargar el archivo de pruebas:

```
E   ImportError: cannot import name 'contar_con_descuento' from 'ventas' (…)
…
1 error in 0.19s
```

Es rojo, y es el esperado: la prueba busca algo que no hay. Ahora se escribe la función. La primera versión tenía un descuido, el de siempre:

```
def contar_con_descuento(ventas):
    cuantas = 0
    for venta in ventas:
        if venta > 20:
            cuantas = cuantas + 1
    return cuantas
```

**Rojo, segunda vez.** La prueba de las ventas del día pasa, pero la del borde falla con `assert 0 == 1`: es la salida que leíste en la sección de pytest. La prueba de borde hizo su trabajo antes de que la función llegara a la caja de Amparo.

**Verde.** Se cambia `>` por `>=`, se corre otra vez y aparece `2 passed`. Desde ahora, si alguien vuelve a poner `>`, esas dos pruebas avisan.

*Diagrama: **El ciclo rojo y verde.** Un círculo con tres estaciones unidas por flechas. «Escribir la prueba» lleva a «Rojo: la prueba falla», con dos ejemplos al costado: `ImportError` porque la función no existe y `assert 0 == 1` porque compara con `>`. De ahí, «Escribir el código mínimo» lleva a «Verde: la prueba pasa», con «2 passed». Desde el verde, una flecha punteada sale hacia «ordenar el código», con la nota «la prueba vigila mientras cambias», y vuelve a empezar con la próxima prueba. Al centro, la regla: «una prueba que nunca viste en rojo puede estar probando otra cosa».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-diagrama-6))

Ver el rojo primero no es un ritual. Atrapa un error muy común: la prueba que pasa siempre. Por ejemplo, una función de prueba sin ningún `assert`, o una que llama a otra función por error, o una cuyo nombre no empieza con `test` y que pytest nunca corre. Todas esas dan verde sin vigilar nada. Si la viste en rojo por la razón correcta, sabes que vigila.

> **Laboratorio interactivo: Escribe la prueba que falta para el caso borde de un día sin ventas**
>
> Un `ventas.py` con `total_del_dia` y `promedio`, y un archivo de pruebas que solo prueba las ventas del día de ejemplo: las dos pruebas pasan. Escribe en el recuadro la prueba del día sin ventas, según la especificación (total 0 y promedio 0), y córrela con pytest dentro de la página. Mírala fallar con `ZeroDivisionError`, arregla `promedio` en `ventas.py` y córrela otra vez hasta verla en verde. La lectura te avisa si tu prueba no afirma nada, si no usa la lista vacía o si nunca la viste en rojo. Si te trabas, hay botones con una prueba posible y con el arreglo.
>
> Escribe tu prueba en el recuadro de borde azul. La primera vez tarda unos segundos, porque se descargan Python y pytest.
>

>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html#13-lab-2

### Práctica (en la terminal): Del rojo al verde con el día sin ventas

Vas a correr un archivo rojo a propósito, arreglar la función y verlo pasar. Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py -m pytest cap13_primera_prueba/rojo_dia_sin_ventas.py

# macOS y Linux
python3 -m pytest cap13_primera_prueba/rojo_dia_sin_ventas.py
```

1. Corre el comando y busca la línea `E` del error.
2. Abre `cap13_primera_prueba/rojo_dia_sin_ventas.py` en tu editor. Dentro de `promedio`, antes de la línea `total = 0`, agrega dos líneas con sangría: `if len(ventas) == 0:` y, debajo, con más sangría, `return 0`. Guarda.
3. Corre el mismo comando otra vez.

**Qué observar:** la primera vez, el resumen es `1 failed, 1 passed` y la línea `E` dice `ZeroDivisionError: division by zero`: la prueba del día sin ventas encontró la división entre 0. Después del arreglo, el resumen es `2 passed`. Es el mismo ciclo del laboratorio, en tu computadora. Si te equivocas con la sangría, pytest no llega a correr nada y muestra un `IndentationError`: corrígela y vuelve a intentar.

## La pirámide de pruebas, TDD y los procesos ágiles están en Ingeniería de software

Las pruebas de este capítulo prueban una función a la vez, sola, sin red, sin base de datos y sin pantalla. Se llaman **pruebas unitarias** (*unit tests*), y son la base de todo lo demás: rápidas, cientos por segundo, y precisas, porque cuando una falla dice qué función se rompió.

Un sistema grande también necesita otras: **pruebas de integración** (*integration tests*), que comprueban que varias partes funcionan juntas, como la caja y su inventario, y **pruebas de extremo a extremo** (*end-to-end tests*), que usan el sistema completo como lo usaría una persona. Cuántas de cada tipo conviene tener se dibuja como una pirámide, con muchas unitarias abajo y pocas de extremo a extremo arriba. Escribir siempre la prueba antes que el código, como hiciste con `contar_con_descuento`, convertido en método de trabajo, se llama **desarrollo guiado por pruebas** (*test-driven development*, TDD). La pirámide y TDD están en [«Pruebas»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html), y cómo encajan en el trabajo de un equipo, en [«Metodologías»](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html), los dos de «Ingeniería de software».

> **En la práctica.** **Dónde viven las pruebas hoy.** En casi cualquier proyecto de software profesional, al lado del código hay una carpeta de pruebas, y nadie mezcla un cambio sin que pasen todas. Lo hace un servicio de **integración continua** (*continuous integration*): cada vez que alguien sube un cambio, un servidor descarga el proyecto, corre las pruebas (en Python, casi siempre con pytest) y marca el cambio en rojo o en verde para que todo el equipo lo vea. Cada lenguaje tiene sus herramientas: `unittest` y pytest en Python, Jest, Vitest o el corredor de Node.js en JavaScript, `go test` en Go, `cargo test` en Rust. Y hay una costumbre que vale para todos: cuando aparece un error en producción, antes de arreglarlo se escribe la prueba que lo reproduce. Así se ve en rojo, se arregla hasta verla en verde, y ese error no vuelve a colarse.

## Lo que te llevas

**Cada función importante con una prueba que la vigila.** Antes de escribir una función, se escribe su especificación: qué recibe, qué supone (la precondición) y qué devuelve (la postcondición). Escribirla obliga a decidir los casos dudosos, como los 20 USD justos o el día sin ventas. Probar a mano dice si algo funciona ahora; una prueba automática dice si sigue funcionando después de cada cambio, y atrapa las regresiones. `assert` afirma algo y detiene el programa si es falso, pero Python lo salta con `-O`: sirve para probar, no para validar lo que escribe el usuario. pytest corre cada función `test_` de cada archivo `test_*.py` por separado y entrega un informe con los dos lados de cada comparación que falla. Los casos se eligen en tres familias: el normal, los bordes (donde la regla cambia, y justo al lado) y los inválidos, y el valor esperado sale de la especificación, nunca del programa. Y una prueba se ve primero en rojo y después en verde: si nunca falló, puede estar probando otra cosa. En el capítulo siguiente juntas todo en la caja completa de Amparo, con sus pruebas al lado.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la precondición y la postcondición de una función?**
  Respuesta: La precondición es lo que debe ser cierto antes de llamarla (que el monto sea mayor que 0); la postcondición, lo que será cierto cuando termine si se cumplió la precondición (el monto con el descuento que corresponde, redondeado).
- **¿Por qué no conviene usar `assert` para rechazar una venta de 0 que escribió el usuario?**
  Respuesta: Porque Python se salta todas las instrucciones `assert` cuando corre con `-O`. La validación de la entrada va con un `if` y un `raise`, que funcionan siempre.
- **¿Qué archivos y qué funciones corre pytest sin que se lo pidas?**
  Respuesta: Los archivos que se llaman `test_*.py` (o `*_test.py`) y, dentro de ellos, las funciones cuyo nombre empieza con `test`.
- **La regla dice «20 USD o más llevan descuento». ¿Qué dos montos probarías como borde y por qué?**
  Respuesta: 20,00 y 19,99, uno a cada lado del límite. Son los que distinguen `>=` de `>`: una venta de 25,00 da lo mismo con los dos.
- **Corres la función, da 23.75 y copias ese número en la prueba. ¿Qué tiene de malo?**
  Respuesta: Que la prueba solo comprueba que la función hace lo que ya hacía, aunque esté mal. El valor esperado se calcula aparte, desde la especificación.
- **¿Por qué hay que ver una prueba en rojo antes de verla en verde?**
  Respuesta: Para saber que es capaz de fallar y que falla por la razón esperada. Una prueba sin `assert`, o que pytest no encuentra, da verde sin vigilar nada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la cobertura de código (*code coverage*) y por qué un 100 % de cobertura no garantiza que el programa esté bien?
   Pista: busca «pytest-cov» y «cobertura de código limitaciones».
2. ¿Qué son las pruebas basadas en propiedades y qué hace la biblioteca Hypothesis?
   Pista: busca «property-based testing Hypothesis Python».
3. ¿Qué es un *fixture* de pytest y qué problema resuelve cuando muchas pruebas necesitan los mismos datos?
   Pista: busca «pytest fixtures» en docs.pytest.org.
4. ¿Qué es el diseño por contrato (*Design by Contract*) y qué lenguaje lo hizo parte de su sintaxis?
   Pista: busca «Bertrand Meyer diseño por contrato Eiffel».
5. ¿Qué son los *doctests* y cómo pueden las pruebas vivir dentro de la cadena de documentación?
   Pista: busca «doctest» en docs.python.org.

## Para saber más

### Para saber más

- [Primeros pasos con pytest](https://docs.pytest.org/en/stable/getting-started.html) · instalar pytest, escribir la primera prueba y probar que se lanza un error, en la documentación oficial, en inglés
- [Convenciones para encontrar las pruebas](https://docs.pytest.org/en/stable/explanation/goodpractices.html) · qué archivos y funciones busca pytest y cómo organizar las pruebas de un proyecto, en inglés
- [La instrucción assert](https://docs.python.org/es/3/reference/simple_stmts.html#the-assert-statement) · la referencia del lenguaje, con lo que pasa con -O, en español
- [Pruebas en «Ingeniería de software»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html) · la pirámide de pruebas, TDD y cómo se prueba una aplicación de verdad

---

# Proyecto final: la caja de la tienda completa

*La caja de Amparo empezó sumando dos ventas en el capítulo 1. En este capítulo la terminas: un programa que registra ventas, baja el inventario, rechaza lo que no se puede vender, avisa qué hay que reponer y da el reporte del día. No hay ideas nuevas: está todo lo del curso junto, en el orden en que se usa para construir cualquier programa. Partes del enunciado, lo divides en un árbol de funciones, eliges los datos, prevés los errores y escribes las pruebas que lo cuidan. Después Amparo cambia una regla, y ves qué pruebas avisan. Al final, le pides a un asistente que mejore el programa y revisas lo que propone con trazas y pruebas, y eliges qué lenguaje aprender después.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html.

## El enunciado: registrar ventas, controlar el inventario y dar el reporte del día

Trece capítulos después, Amparo puede pedir lo que quería desde el principio: que la computadora lleve el cuaderno completo.

> **Imagínalo así.** Antes de remodelar una cocina, nadie compra los muebles primero. Se anota lo que se quiere: dónde va la nevera, cuántos cajones, qué pasa si la puerta choca con la mesa. Después se dibuja el plano, se eligen los materiales y recién entonces se construye. Y cuando la cocina está lista, se prueba: se abre cada cajón y se abre la llave del agua. Un programa se hace igual.

El **enunciado** (*problem statement*) es la descripción, en palabras, de lo que el programa debe hacer. Es el punto de partida del capítulo 1: escribir el algoritmo en palabras antes del código. Este es el de Amparo, tal como lo dictó:

1. **Registrar cada venta**: el código del producto y la cantidad. La caja calcula lo que paga el cliente: si la venta llega a 20 USD o más, lleva 5 % de descuento.
2. **Controlar el inventario**: cada venta baja las existencias del producto.
3. **Rechazar lo que no se puede vender**, sin cambiar nada: una cantidad de 0 o menos, un producto que no existe o una cantidad mayor que las existencias.
4. **Avisar qué hay que reponer**: cuando a un producto le quedan menos de 5 unidades.
5. **Dar el reporte del día**, al cerrar: cuántas ventas hubo, el total, la mayor, la menor, el promedio y qué hay que reponer.

Los datos son los de siempre: los 8 productos de la tienda, de P01, el pan a 0,25 USD con 120 unidades, a P08, la gaseosa de 2 litros a 1,75 USD con 18.

El enunciado se puede leer con el modelo del capítulo 2: **entrada, proceso y salida**. Entran las ventas, una por una. Adentro, el programa guarda el inventario y la lista de ventas del día, y los cambia con cada venta. Salen la respuesta a cada venta (cuánto paga el cliente o por qué se rechazó) y, al final, el reporte.

*Diagrama: **La caja como entrada, proceso y salida.** A la izquierda, lo que entra: una venta, con un código y una cantidad («P05 3»), y la orden de cerrar el día («fin»). En el centro, la caja, que guarda dos cosas que cambian con cada venta: el inventario, con los 8 productos y sus existencias, y la lista de ventas del día. A la derecha, lo que sale: por cada venta, lo que paga el cliente («10.26 USD») o el motivo del rechazo («no alcanza: quedan 3»); y al cerrar, el reporte del día con el aviso de reponer. Debajo, las cinco partes del enunciado, numeradas y con el color de la parte de la figura que les toca: azul lo que entra, violeta lo que la caja guarda, naranja los rechazos y avisos, verde el reporte.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-1))

Este capítulo no trae ideas nuevas. Trae el orden en que se usan las de siempre, el mismo para cualquier programa en cualquier lenguaje: **pensar** (el enunciado), **dividir** (el árbol de funciones), **escribir** (los datos, las funciones, los errores) y **probar**. Antes de ver cómo se construye, mira el resultado funcionando.

> **Laboratorio interactivo: La caja en la página: registra ventas, mira el inventario bajar y genera el reporte, con sus pruebas corriendo al lado**
>
> La caja terminada, con el código Python del proyecto corriendo dentro de la página. Elige un producto y una cantidad y pulsa «Registrar venta»: la venta aparece en la lista con su monto, la barra del producto baja en el inventario y el reporte se actualiza. Prueba lo que no se puede vender: una cantidad de 0, el producto P09 o más café del que hay. «Las ventas del texto» carga las ocho ventas de este capítulo. La casilla de la regla nueva activa el descuento por cantidad de la sección de pruebas. Abajo, «Correr las pruebas» corre con pytest las 20 pruebas de la versión que estás usando.
>
> Todo lo que pasa aquí lo calcula el código de verdad de la caja, en Python, dentro de la página. La primera vez tarda unos segundos, porque se descarga Python.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-lab-1

## El análisis descendente y el árbol de funciones

En el capítulo 8 partiste el reporte de fin de día en subproblemas, hasta que cada uno fue una función. La caja completa se divide igual.

> **Imagínalo así.** Una receta larga, como un sancocho, se lee mejor por partes: «prepara el caldo», «corta las verduras», «sirve». Cada parte es corta y tiene su propia lista de pasos. Quien cocina puede seguir la receta general sin perderse, y entrar al detalle de una parte solo cuando le toca.

El **análisis descendente** (*top-down design*) empieza por arriba, con todo el problema, y lo parte en pedazos hasta que cada uno sea obvio. Con el enunciado de Amparo, el primer corte da dos tareas grandes: registrar una venta y dar el reporte. Cada una se parte otra vez:

- **Registrar una venta** es comprobar la cantidad, buscar el producto, calcular el monto, descontar las existencias y anotar la venta.
- **Dar el reporte** es resumir los montos (cuántos, total, mayor, menor, promedio), buscar lo que hay que reponer y armar el texto.

Cada hoja del árbol se vuelve una función con un nombre que dice su tarea. Y las funciones se reparten en dos archivos según de qué se ocupan. Un archivo de Python con funciones que otros usan se llama **módulo** (*module*), y otro archivo lo usa con `import`:

- `inventario.py`, todo lo de los productos: `inventario_inicial`, `buscar_producto`, `descontar` y `por_reponer`.
- `caja.py`, todo lo de las ventas: `calcular_monto`, `registrar_venta`, `resumen`, `reporte_del_dia` y `texto_del_reporte`.

*Diagrama: **El árbol de funciones de la caja.** Arriba, la raíz: «la caja del día». Dos ramas. La de la izquierda, `registrar_venta`, con cuatro hojas en orden: comprobar la cantidad (adentro de la misma función), `buscar_producto`, `calcular_monto` y `descontar`. La de la derecha, `reporte_del_dia`, con dos hojas, `resumen` y `por_reponer`, y aparte `texto_del_reporte`, que arma lo que se muestra. Cada caja lleva el color de su módulo: violeta para `caja.py` y azul para `inventario.py`. `descontar` usa a su vez `buscar_producto`, con una flecha punteada. Abajo, la leyenda de los dos módulos.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-2))

Así queda `registrar_venta`. Fíjate en que se lee casi como el enunciado, porque cada paso es una función con nombre:

```
def registrar_venta(inventario, ventas, codigo, cantidad):
    if cantidad <= 0:
        raise ValueError("la cantidad debe ser mayor que 0")
    producto = buscar_producto(inventario, codigo)
    monto = calcular_monto(producto["precio"], cantidad)
    descontar(inventario, codigo, cantidad)
    ventas.append({"codigo": codigo, "cantidad": cantidad, "monto": monto})
    return monto
```

Hay una decisión más, del capítulo 7: **calcular no es mostrar**. Ninguna de estas funciones usa `print`. `reporte_del_dia` devuelve los números, y `texto_del_reporte` los convierte en texto y lo devuelve, sin imprimirlo. Solo los programas de arriba de todo, `01_caja_del_dia.py` y `02_caja_interactiva.py`, imprimen. Así cada función se puede probar comparando lo que devuelve, y la misma caja podría mostrar su reporte en una página web o en un ticket impreso sin cambiar una línea de los cálculos.

## Los datos: qué colecciones y registros hacen falta

Con las funciones decididas, falta decidir en qué forma se guarda lo que la caja recuerda. Hay dos cosas que cambian durante el día: el inventario y las ventas.

> **Imagínalo así.** El cuaderno de Amparo tiene dos partes. Al principio, una tabla con una fila por producto: código, nombre, precio y cuántos quedan. Más adelante, la hoja del día, donde anota una línea por venta. Son dos formas distintas porque sirven para cosas distintas: la tabla se consulta y se corrige; la hoja del día solo crece.

Las dos se guardan con lo que viste en el capítulo 9: una **lista** (*list*) de **registros** (*records*), varios datos de una misma cosa, cada uno con su nombre.

- **El inventario** es una lista de 8 registros, uno por producto, con cuatro campos: `codigo`, `nombre`, `precio` y `existencias`.
- **Las ventas del día** son una lista de registros, uno por venta, con tres campos: `codigo`, `cantidad` y `monto`. Empieza vacía y cada venta registrada le agrega uno al final.

```
def inventario_inicial():
    return [
        {"codigo": "P01", "nombre": "Pan", "precio": 0.25, "existencias": 120},
        {"codigo": "P02", "nombre": "Leche", "precio": 1.10, "existencias": 30},
        # … y los otros seis, hasta P08
    ]
```

El inventario lo arma una función, y no una variable escrita una vez arriba del archivo, por una razón que vas a ver en las pruebas: cada llamada devuelve un inventario **nuevo**, con las existencias del principio. Así, cada prueba empieza su propio día, y lo que vende una no le quita existencias a la siguiente.

Para encontrar un producto por su código, la caja recorre la lista hasta dar con él: es la **búsqueda lineal** (*linear search*) del capítulo 10. Si llega al final sin encontrarlo, el código no existe.

```
def buscar_producto(inventario, codigo):
    for producto in inventario:
        if producto["codigo"] == codigo:
            return producto
    raise ValueError("no existe el producto " + codigo)
```

Con 8 productos, recorrer la lista es instantáneo. Una tienda con miles de productos guardaría el inventario de otra forma, para ir directo al producto sin recorrerlo: en Python, con un diccionario cuyas claves son los códigos, que se ve en [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html). Las funciones de arriba no cambiarían, porque nadie más sabe cómo busca `buscar_producto`.

*Diagrama: **Los datos de la caja.** A la izquierda, el inventario: una lista de 8 filas numeradas de 0 a 7, cada una un registro con sus cuatro campos; la fila 4, el café, está abierta y muestra `codigo: "P05"`, `nombre: "Café (250 g)"`, `precio: 3.80` y `existencias: 12 → 9`. A la derecha, las ventas del día: una lista que empieza vacía y crece hacia abajo, con un registro por venta (`codigo`, `cantidad`, `monto`), por ejemplo `P05, 3, 10.26`. Una flecha une la venta con la fila del café: la misma venta agrega un registro a la derecha y cambia un campo a la izquierda. Al costado del inventario, la búsqueda lineal: una flecha que recorre las filas de arriba abajo hasta encontrar P05.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-3))

### En otros lenguajes

El registro de un producto en JavaScript, como un objeto, y en Go, como una estructura (`struct`), con la venta de 3 cafés. En Go hay que declarar antes qué campos tiene el registro y de qué tipo es cada uno; en JavaScript y en Python, no.

```
const cafe = { codigo: "P05", nombre: "Café (250 g)", precio: 3.80, existencias: 12 };
cafe.existencias = cafe.existencias - 3;
console.log(cafe.nombre, cafe.existencias);   // Café (250 g) 9
```

```
type Producto struct {
	Codigo      string
	Nombre      string
	Precio      float64
	Existencias int
}

cafe := Producto{Codigo: "P05", Nombre: "Café (250 g)", Precio: 3.80, Existencias: 12}
cafe.Existencias = cafe.Existencias - 3
fmt.Println(cafe.Nombre, cafe.Existencias)   // Café (250 g) 9
```

### Práctica (en la terminal): Un día de la caja en tu computadora

Vas a correr un día completo con las ventas ya escritas en el programa. Necesitas Python 3.11 o más nuevo y el proyecto `caja-tienda` descomprimido (descárgalo de [caja-tienda.zip](https://aaramirez.github.io/fundamentos-programacion/caja-tienda.zip)). Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py cap14_proyecto_final/01_caja_del_dia.py

# macOS y Linux
python3 cap14_proyecto_final/01_caja_del_dia.py
```

1. Corre el programa y cuenta cuántas ventas pasaron y cuántas se rechazaron.
2. Abre `cap14_proyecto_final/01_caja_del_dia.py` en tu editor y busca la lista `pedidos`. Compara cada pedido con su línea de salida.
3. Agrega al final de la lista, antes del corchete, un pedido más: `, ("P08", 15)`. Guarda y vuelve a correr.

**Qué observar:** pasan cinco ventas y se rechazan tres. El café se vende dos veces (3 y 6 unidades), así que cuando llega el pedido de 5 solo quedan 3, y se rechaza con «no alcanza: quedan 3 de Café (250 g)». El reporte dice 5 ventas, un total de 53,64 USD y el aviso de reponer el café. Con tu pedido de 15 gaseosas aparece una sexta venta y la gaseosa queda en 3: el reporte avisa que hay que reponer dos productos. En Windows, si las tildes salen como símbolos raros, es la terminal y no el programa.

## Los errores que hay que prever

Un programa que solo funciona cuando todo sale bien es un programa a medias. La caja de verdad recibe errores todo el día: dedos que se equivocan, productos que se acaban, códigos que no existen.

> **Imagínalo así.** Una buena cajera mira el billete antes de dar el vuelto, no después. Si el billete es falso, lo devuelve y la caja queda exactamente como estaba: no anotó la venta, no entregó el producto, no sacó el vuelto. Recién cuando todo está en orden, hace todo junto.

Estos son los errores que el enunciado obliga a prever, y dónde se atrapa cada uno:

| Qué puede pasar | Ejemplo | Quién lo detecta |
|---|---|---|
| Una cantidad de 0 o menos | `P07 0` | `registrar_venta`, en su primera línea |
| Un producto que no existe | `P09 1` | `buscar_producto`, al llegar al final de la lista |
| Más unidades de las que hay | `P05 5` cuando quedan 3 | `descontar`, antes de restar |
| Algo que no es una cantidad | `P05 dos` | el programa que lee el teclado, antes de llamar a nada |
| Un día sin ventas | el reporte al abrir y cerrar | `resumen`, que devuelve ceros en lugar de dividir entre 0 |

La regla más importante está en la analogía: **rechazar sin cambiar nada**. Fíjate en el orden de `registrar_venta`. Primero comprueba la cantidad y busca el producto, que pueden fallar sin tocar nada. Después calcula el monto. Después `descontar`, que mira si alcanza **antes** de restar. Y solo al final anota la venta. Si cualquier paso lanza un error, los que siguen no se ejecutan: el inventario y la lista de ventas quedan exactamente como estaban. Si la venta se anotara primero y el descuento de existencias fallara después, el reporte contaría una venta que nunca ocurrió.

*Diagrama: **Registrar una venta, con sus salidas de error.** Un diagrama de flujo de arriba abajo. Empieza con «venta: código y cantidad». Primer rombo: «¿cantidad > 0?»; si no, una flecha naranja a la derecha termina en «rechazada: la cantidad debe ser mayor que 0». Segundo paso: «buscar el producto»; rombo «¿existe?»; si no, «rechazada: no existe el producto». Tercero: «calcular el monto». Cuarto rombo: «¿alcanzan las existencias?»; si no, «rechazada: no alcanza». Solo después, dos cajas verdes: «descontar las existencias» y «anotar la venta», y el final, «devolver el monto». A la derecha, una franja que agrupa las tres salidas naranjas con la nota «nada cambió». Una línea punteada marca el punto desde el que el programa sí cambia los datos.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-4))

¿Quién se entera de esos errores? `registrar_venta` lanza un `ValueError` con un mensaje claro y no lo atrapa: no es asunto suyo decidir qué hacer. Lo decide el programa de arriba de todo, el que habla con Amparo. Este es el bucle de `02_caja_interactiva.py`, que lee «código cantidad» hasta que escribes `fin`:

```
    partes = linea.split()
    if len(partes) != 2 or not partes[1].isdigit():
        print("Aviso: escribe el código y una cantidad entera, por ejemplo: P05 3")
        continue
    try:
        monto = registrar_venta(inventario, ventas, partes[0].upper(), int(partes[1]))
        print("Venta registrada:", f"{monto:.2f}", "USD")
    except ValueError as error:
        print("Aviso:", error)
```

Son las dos herramientas del capítulo 12. La primera valida la entrada antes de usarla: `split` parte la línea en palabras, y `isdigit` pregunta si la cantidad está hecha solo de dígitos, para que `int` no falle con «dos». La segunda, `try` y `except`, intenta registrar la venta y, si sale un `ValueError`, muestra su mensaje como aviso y sigue con la próxima venta en lugar de detener la caja. `upper` pasa el código a mayúsculas, para que «p05» también sirva. Cómo funcionan las excepciones de Python a fondo está en [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html), y cómo se manejan los errores en una aplicación grande, en [«Manejo de errores»](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html), de «Ingeniería de software».

### Práctica (en la terminal): La caja interactiva, con errores a propósito

Vas a pasarle a la caja cinco líneas por una tubería, como si las escribieras en el teclado, incluidas dos con errores. Abre una terminal en la carpeta `caja-tienda`.

```
# Windows (PowerShell)
"P02 2`nP09 1`nP05 dos`nP05 3`nfin" | py cap14_proyecto_final/02_caja_interactiva.py

# macOS y Linux
printf 'P02 2\nP09 1\nP05 dos\nP05 3\nfin\n' | python3 cap14_proyecto_final/02_caja_interactiva.py
```

1. Corre el comando y relaciona cada línea que empieza con `>` con una de las cinco entradas.
2. Corre el programa sin la tubería (`py cap14_proyecto_final/02_caja_interactiva.py` en Windows, `python3 cap14_proyecto_final/02_caja_interactiva.py` en macOS y Linux) y escribe tus propias ventas, una por línea. Prueba `p05 3` en minúsculas y `P05 99`. Termina con `fin`.

**Qué observar:** con la tubería salen dos ventas registradas (2,20 y 10,26 USD) y dos avisos: «no existe el producto P09» y el de escribir una cantidad entera. Ninguno detiene la caja. El reporte dice 2 ventas y 12,46 USD: los errores no dejaron rastro. Lo que entra por la tubería no se ve en la pantalla, por eso cada `>` aparece seguido directamente de la respuesta. Con `P05 99`, el aviso dice «no alcanza: quedan 12 de Café (250 g)» (o menos, si ya vendiste café).

## Las pruebas que lo cuidan

La caja tiene 20 pruebas, en dos archivos. `test_inventario.py` cuida las 4 funciones del inventario y `test_caja.py`, las de la caja. Están elegidas con las tres familias del capítulo 13:

| Función | Normal | Bordes | Inválidos |
|---|---|---|---|
| `calcular_monto` | 2 leches: 2.20 | 20,00 justos y 19,98 | (no aplica: recibe un precio ya validado) |
| `descontar` | 3 cafés: quedan 9 | vender los 12 que hay: quedan 0 | 13 cafés: error, y siguen 12 |
| `por_reponer` |  | 5 cafés: todavía no; 4: reponer |  |
| `registrar_venta` | 3 cafés: monto, existencias y registro |  | cantidad 0, P09, 13 cafés: error y nada cambia |
| `resumen` | las ventas del día: 6, 55.15, 25.00, 1.10 y 9.19 | un día sin ventas: todo en 0 |  |

Fíjate en las pruebas de los inválidos de `registrar_venta`: no se conforman con que salte el error. Después del `pytest.raises`, afirman que la lista de ventas sigue vacía y que el café sigue en 12. Así vigilan la regla de rechazar sin cambiar nada:

```
def test_si_no_alcanza_no_se_registra():
    inventario, ventas = inventario_inicial(), []
    with pytest.raises(ValueError):
        registrar_venta(inventario, ventas, "P05", 13)
    assert buscar_producto(inventario, "P05")["existencias"] == 12
    assert ventas == []
```

Y cada prueba empieza con su propio `inventario_inicial()`. Si todas compartieran un mismo inventario, el resultado de una dependería de cuáles corrieron antes, y una prueba podría pasar o fallar según el orden. Las pruebas **independientes** (*independent tests*) se pueden correr solas, en cualquier orden, y dan siempre lo mismo.

### Un cambio de requisito

Una semana después, Amparo vuelve: «quiero premiar a los que compran por cantidad: 3 unidades o más del mismo producto, 10 % de descuento». Es un **cambio de requisito** (*requirement change*), lo más normal del mundo en un programa que se usa.

Lo primero, como siempre, es la especificación, y escribirla obliga a decidir algo que Amparo no dijo: ¿qué pasa si una venta tiene los dos descuentos? Ella decide: primero el 10 % por cantidad y después, si lo que queda llega a 20 USD, el 5 %. Con esa respuesta, `calcular_monto` gana dos líneas:

```
def calcular_monto(precio, cantidad):
    monto = precio * cantidad
    if cantidad >= CANTIDAD_PARA_DESCUENTO:
        monto = monto * (1 - DESCUENTO_POR_CANTIDAD)
    if monto >= MINIMO_PARA_DESCUENTO:
        monto = monto * (1 - DESCUENTO)
    return round(monto, 2)
```

Y ahora, la pregunta de este capítulo: al correr las pruebas de antes, ¿cuáles avisan? Avisan dos: la de 3 cafés, que esperaba 11,40 y ahora da 10,26, y la de 6 cafés, que esperaba 21,66 y ahora da 19,49. Las otras siguen en verde.

Las dos pruebas rojas no encontraron un error del código. Encontraron que **el requisito cambió**: vigilaban la regla vieja, y hay que cambiarlas para que digan la nueva. Eso es distinto de una prueba que falla porque el código está mal. Cuando una prueba se pone roja, la primera pregunta es esa: ¿esta prueba dice lo que todavía se quiere? Si sí, se arregla el código. Si no, se actualiza la prueba, y se agregan las del borde nuevo: 2 unidades sin descuento por cantidad, 3 con descuento.

*Diagrama: **Qué pruebas cuidan qué función, y cuáles avisan con el cambio.** A la izquierda, las funciones de la caja en columna; a la derecha, las pruebas, agrupadas por la función que cuidan, unidas con líneas. Todas en verde, salvo dos pruebas de `calcular_monto`, `test_tres_cafes` y `test_seis_cafes`, en naranja, con la nota «vigilaban la regla vieja: se actualizan». Debajo, las pruebas que las reemplazan: `test_tres_unidades_llevan_10_por_ciento` (10,26), `test_dos_unidades_sin_descuento_por_cantidad` (7,60, el borde) y `test_los_dos_descuentos` (19,49). Al pie, la pregunta ante cada prueba roja: «¿dice lo que todavía se quiere? Sí: se arregla el código. No: se actualiza la prueba».* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-5))

> **Laboratorio interactivo: Un cambio de requisito: agrega descuentos por cantidad y mira qué pruebas avisan**
>
> `calcular_monto` y sus 6 pruebas, las dos en editores, con pytest corriendo dentro de la página. Empieza en verde, con la regla vieja. Pulsa «1. Cambiar calcular_monto» y corre las pruebas: mira cuáles se ponen rojas y lee por qué. Pulsa «2. Actualizar las pruebas» y córrelas otra vez. Después prueba «Un cambio mal hecho», que compara la cantidad con `>`, y fíjate en qué prueba lo atrapa. Si haces los pasos al revés (primero las pruebas), ves el rojo del capítulo 13. Puedes editar el código y las pruebas a mano.
>
> Las pruebas corren con pytest de verdad, dentro de la página. La primera vez tarda unos segundos, porque se descargan Python y pytest.
>
> Se usa en la página: https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-lab-2

### Práctica (en la terminal): Todas las pruebas, y las de la regla vieja

Vas a correr las 20 pruebas de la caja, después todas las del proyecto, y por último las pruebas de antes del cambio. Necesitas pytest (`py -m pip install -r requirements.txt` en Windows, `python3 -m pip install -r requirements.txt` en macOS y Linux). Abre una terminal en la carpeta `caja-tienda`.

```
# Windows
py -m pytest cap14_proyecto_final
py -m pytest
py -m pytest cap14_proyecto_final/rojo_requisito_viejo.py

# macOS y Linux
python3 -m pytest cap14_proyecto_final
python3 -m pytest
python3 -m pytest cap14_proyecto_final/rojo_requisito_viejo.py
```

1. Corre las pruebas de la caja y cuenta los puntos.
2. Corre `pytest` solo, sin nombrar carpeta, y mira cuántas pruebas encuentra.
3. Corre el archivo de la regla vieja y lee las dos líneas `E`.

**Qué observar:** el primer comando da `20 passed`. El segundo junta las pruebas de todo el proyecto, las de este capítulo y las del 13, y da un número mayor. El tercero da `2 failed, 2 passed`: `test_tres_cafes` con `assert 10.26 == 11.4` y `test_seis_cafes` con `assert 19.49 == 21.66`. Son las pruebas que vigilaban la regla de antes, enfrentadas a la caja de ahora: no hay un error que arreglar en `caja.py`, hay dos pruebas que actualizar.

## Pedirle a un asistente que mejore el programa y revisar con trazas y pruebas lo que propone

Hoy mucha gente programa con un asistente al lado. Sirve, y mucho, siempre que quien programa sepa revisar lo que el asistente le da.

> **Imagínalo así.** Imagina que Amparo contrata a un ayudante nuevo, rapidísimo y muy seguro de sí mismo. Le pide que pase en limpio el cuaderno, y en una hora lo tiene listo, prolijo y con buena letra. Amparo no lo guarda sin mirarlo: suma un par de columnas a mano y revisa las ventas del día más grande. Si encuentra un error, se lo muestra, y el ayudante lo corrige. El ayudante no tiene mala intención: escribe con la misma seguridad cuando acierta que cuando se equivoca.

Un **asistente de programación con inteligencia artificial** (*AI coding assistant*) es un programa que escribe, explica o cambia código a partir de lo que le pides en lenguaje común. Son ejemplos públicos GitHub Copilot, ChatGPT, Claude y Gemini, y muchos editores, como VS Code, ya traen uno integrado. Escribe código que parece correcto, y muchas veces lo es. Pero no siempre, y lo que escribe mal se ve igual de seguro que lo que escribe bien.

Supón que le pides: «haz más corta esta función `calcular_monto`», y te propone esto (es un ejemplo escrito para este curso, del tipo de error que estas herramientas cometen, no la respuesta de un producto en particular):

```
def calcular_monto(precio, cantidad):
    descuento = 0.10 if cantidad > 3 else 0
    monto = precio * cantidad * (1 - descuento)
    return round(monto * 0.95 if monto > 20 else monto, 2)
```

Son tres líneas en lugar de seis, y se leen bien. La forma `a if condición else b` es nueva: es un `if` corto que Python permite dentro de una expresión, y vale `a` si la condición es verdadera y `b` si no. ¿La aceptas? El método tiene cuatro pasos:

1. **Leerla entera.** Si hay una línea que no entiendes, no la aceptes todavía: pídele al asistente que te la explique. Código que no entiendes es código que no vas a poder arreglar.
2. **Correr las pruebas.** Con las 6 pruebas de `calcular_monto`, esta versión da `2 failed, 4 passed`. Fallan `test_desde_20_lleva_5_por_ciento`, con `assert 20.0 == 19.0`, y `test_tres_unidades_llevan_10_por_ciento`, con `assert 11.4 == 10.26`. Las pruebas de borde atraparon lo que la lectura dejó pasar.
3. **Seguir con una traza el caso que falla**, como en el capítulo 6. Para 3 cafés:

| Línea | `precio` | `cantidad` | `descuento` | `monto` |
|---|---|---|---|---|
| `descuento = 0.10 if cantidad > 3 else 0` | 3.8 | 3 | 0 |  |
| `monto = precio * cantidad * (1 - descuento)` | 3.8 | 3 | 0 | 11.4 (más exactamente, 11.399999999999999) |
| `return round(monto * 0.95 if monto > 20 else monto, 2)` | 3.8 | 3 | 0 | devuelve 11.4 |

La traza muestra dónde está el error: con 3 unidades, `cantidad > 3` es falso y el descuento queda en 0. El asistente cambió `>=` por `>`, dos veces: también en `monto > 20`, y por eso falla la prueba de los 20 USD justos.

4. **Decidir.** Con pruebas en rojo, la propuesta no entra. Puedes corregir los dos `>` tú mismo, o pegarle al asistente el informe de pytest y pedirle que lo arregle; después, otra vez el paso 2. Se acepta solo lo que pasa todas las pruebas y entiendes línea por línea.

*Diagrama: **Revisar lo que propone un asistente.** Un flujo de arriba abajo. «Pedido al asistente» lleva a «propuesta». Primer rombo: «¿entiendo cada línea?»; si no, una flecha vuelve al asistente con «pídele que la explique». Segundo paso: «correr las pruebas»; rombo «¿todo verde?»; si no, «traza del caso que falla» y, desde ahí, «corregir o devolverle el informe de pytest», que vuelve a la propuesta. Si todo está en verde y se entiende, «aceptar». Al costado, el ejemplo de la caja: la propuesta de tres líneas da `2 failed, 4 passed`, y la traza de 3 cafés muestra `descuento = 0`.* ([ver el diagrama](https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html#14-diagrama-6))

Fíjate en lo que hizo posible la revisión: las pruebas ya estaban. Sin ellas, la versión corta habría parecido mejor, y la diferencia habría aparecido semanas después, en una venta de 20 USD justos que no llevó su descuento. Un asistente vuelve más rápido a quien ya sabe especificar, probar y leer una traza; a quien no sabe, lo vuelve más rápido para equivocarse. Hay una precaución más: lo que le pegas a un asistente en línea sale de tu computadora, así que nunca le pegues contraseñas, datos de clientes ni código que tu empresa no permita compartir. Cómo se trabaja con un asistente en un proyecto de verdad está en [«Programar con IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), de «Ingeniería de software».

### Práctica (en el navegador): Pon a prueba la propuesta del asistente

Vas a pegar la propuesta del asistente en el laboratorio «Un cambio de requisito» y a correr las pruebas.

1. En el laboratorio de la sección anterior, pulsa «2. Actualizar las pruebas al requisito nuevo»: las pruebas quedan con la regla del 10 % por cantidad.
2. Borra todo el código del recuadro `caja.py` y pega la propuesta del asistente, las cuatro líneas que empiezan con `def calcular_monto`.
3. Pulsa «Correr las pruebas» y lee las dos pruebas rojas.
4. En el código pegado, cambia los dos `>` por `>=` y vuelve a correr.

**Qué observar:** con la propuesta tal cual, 4 pasan y 2 fallan: `test_desde_20_lleva_5_por_ciento` (`assert 20.0 == 19.0`) y `test_tres_unidades_llevan_10_por_ciento` (`assert 11.4 == 10.26`). Con los dos `>=`, las 6 pasan: la versión corta ahora cumple la especificación, y puedes decidir si te gusta más que la larga. Las pruebas no dicen cuál es más clara de leer; eso lo decides tú.

## Lo que sigue: elegir un lenguaje y su curso (Python, JavaScript, Go o Rust)

Terminaste el curso. Lo que aprendiste no es Python: es lo que todos los lenguajes tienen en común. Python fue el vehículo.

> **Imagínalo así.** Quien aprende a manejar en un carro puede manejar otro: el tablero cambia, las palancas están en otro lugar, pero frenar antes de la curva, mirar los espejos y respetar el semáforo son lo mismo en todos. Aprender un segundo lenguaje se parece más a cambiar de carro que a aprender a manejar otra vez.

Esta tabla pone lado a lado algunas ideas del curso en los cuatro lenguajes que siguen. Cambia la forma de escribirlas; la idea es la misma.

| Idea | Python | JavaScript | Go | Rust |
|---|---|---|---|---|
| Variable | `total = 0` | `let total = 0;` | `total := 0` | `let mut total = 0;` |
| Decisión | `if monto >= 20:` | `if (monto >= 20) {` | `if monto >= 20 {` | `if monto >= 20.0 {` |
| Bucle por cada elemento | `for v in ventas:` | `for (const v of ventas) {` | `for _, v := range ventas {` | `for v in &ventas {` |
| Función | `def total(ventas):` | `function total(ventas) {` | `func total(ventas []float64) float64 {` | `fn total(ventas: &[f64]) -> f64 {` |
| Prueba | `def test_…():` con pytest | `test("…", () => {…})` | `func TestX(t *testing.T)` | `#[test] fn …()` |

¿Cuál sigue? Depende de lo que quieras construir:

- **Python**, si quieres seguir con el mismo lenguaje: automatizar tareas, analizar datos, inteligencia artificial y servidores. Su curso entra en lo propio de Python, como las listas y los diccionarios a fondo, las excepciones, los entornos virtuales y pip: [«Programación en Python»](https://aaramirez.github.io/programacion-python/temario.html).
- **JavaScript**, si te interesa la web: es el lenguaje que corre en todos los navegadores, y con Node.js también en servidores: [«JavaScript»](https://aaramirez.github.io/javascript/temario.html).
- **Go**, si te interesan los servicios y las herramientas de infraestructura: un lenguaje compilado y simple, muy usado en la nube: [«Go»](https://aaramirez.github.io/go/temario.html).
- **Rust**, si quieres velocidad y control de la memoria sin sus errores típicos: [«Rust»](https://aaramirez.github.io/rust/temario.html).

Si lo que te picó fue la eficiencia de los algoritmos, sigue con [«Algoritmos y estructuras de datos»](https://aaramirez.github.io/algoritmos/temario.html); si fue cómo trabaja un equipo que construye software, con [«Ingeniería de software»](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html), que empieza donde termina este capítulo.

> **En la práctica.** **Así se construye el software de verdad.** El ciclo de este capítulo no es un ejercicio escolar: es el de cualquier equipo. Alguien del negocio escribe lo que necesita, como Amparo. El equipo lo parte en tareas pequeñas, cada una con su función o su módulo. Cada cambio llega con sus pruebas, y otra persona lo revisa antes de mezclarlo: lee el código, corre las pruebas y pregunta lo que no entiende, igual que con la propuesta del asistente. Un servidor de integración continua corre todas las pruebas con cada cambio. Y los requisitos cambian todo el tiempo: el descuento por cantidad de Amparo es la versión pequeña de lo que en una empresa llega cada semana. Las pruebas son las que permiten cambiar rápido sin romper lo que ya funcionaba.

## Lo que te llevas

**Pensar, dividir, escribir, probar: el ciclo de cualquier programa, en cualquier lenguaje.** Todo programa empieza por un enunciado en palabras, que se lee como entrada, proceso y salida. El análisis descendente lo parte en un árbol de funciones, cada una con una tarea y un nombre que la dice, repartidas en módulos según de qué se ocupan; calcular y mostrar quedan separados. Los datos se eligen según su uso: el inventario como una lista de registros que se consulta y se corrige, y las ventas como una lista que solo crece. Los errores se prevén uno por uno, y la regla es rechazar sin cambiar nada: primero se comprueba todo, y solo al final se modifican los datos. Las funciones lanzan errores con mensajes claros, y el programa de arriba de todo decide qué hacer con ellos. Las pruebas, independientes y elegidas en las tres familias, cuidan cada función; cuando un requisito cambia, la pregunta ante cada prueba roja es si todavía dice lo que se quiere. Lo que propone un asistente se acepta solo si lo entiendes y pasa las pruebas, y una traza muestra por qué falla cuando falla. Y nada de esto es de Python: es lo que vas a usar en el próximo lenguaje.

## Pruébate

### Pruébate

- **¿Por qué `registrar_venta` anota la venta en la lista al final, y no al principio?**
  Respuesta: Para rechazar sin cambiar nada: si un paso anterior falla (el producto no existe o no alcanza), la venta nunca se anota y el inventario no se toca. Anotada primero, el reporte contaría una venta que no ocurrió.
- **¿Por qué el inventario lo arma una función, `inventario_inicial`, y no una variable fija?**
  Respuesta: Porque cada llamada devuelve un inventario nuevo, con las existencias del principio. Así cada prueba empieza su propio día y no depende de lo que vendieron las otras.
- **¿Por qué `texto_del_reporte` devuelve el texto en lugar de imprimirlo?**
  Respuesta: Para separar calcular de mostrar: lo que devuelve se puede comparar en una prueba, y el mismo texto puede ir a la pantalla, a una página o a un ticket sin cambiar los cálculos.
- **Con la regla nueva, `test_tres_cafes` esperaba 11,40 y falla. ¿Hay que arreglar `calcular_monto`?**
  Respuesta: No. La prueba vigilaba la regla vieja; el requisito cambió y la prueba debe cambiar con él, para esperar 10,26. Se arregla el código solo cuando la prueba dice algo que todavía se quiere.
- **¿Cuánto paga quien compra 6 cafés con las dos reglas, y en qué orden se aplican?**
  Respuesta: 19,49 USD. Primero el 10 % por cantidad (22,80 pasa a 20,52) y después, como lo que queda llega a 20 USD, el 5 % (20,52 pasa a 19,49).
- **La propuesta del asistente se lee bien y es más corta. ¿Qué dos cosas tiene que cumplir para aceptarla?**
  Respuesta: Que la entiendas línea por línea y que pase todas las pruebas. La del ejemplo falla dos, porque cambió `>=` por `>`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la revisión de código (*code review*) y qué miran los equipos cuando revisan un cambio ajeno?
   Pista: busca «code review buenas prácticas» o la guía de revisión de código de Google.
2. ¿Qué son las historias de usuario y en qué se parecen al enunciado de Amparo?
   Pista: busca «historia de usuario criterios de aceptación».
3. ¿Qué es una transacción en una base de datos y qué tiene que ver con «rechazar sin cambiar nada»?
   Pista: busca «transacción ACID atomicidad».
4. ¿Cómo genera código un asistente de programación y por qué puede equivocarse con tanta seguridad?
   Pista: busca «modelos de lenguaje alucinaciones código».
5. ¿Por qué los sistemas que manejan dinero no guardan los montos como números reales y qué usan en su lugar?
   Pista: busca «decimal Python dinero» o «centavos enteros».

## Para saber más

### Para saber más

- [El tutorial de Python](https://docs.python.org/es/3/tutorial/) · el tutorial oficial, para seguir con Python después de este curso, en español
- [Primeros pasos con JavaScript](https://developer.mozilla.org/es/docs/Learn_web_development/Core/Scripting) · el módulo de MDN para empezar con JavaScript en el navegador, en español
- [Un recorrido por Go](https://go.dev/tour/) · el tour interactivo oficial de Go, que corre en el navegador, en inglés
- [El libro de Rust](https://doc.rust-lang.org/book/) · el libro oficial del lenguaje, con un capítulo sobre cómo escribir pruebas, en inglés
