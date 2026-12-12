---
titulo: "Tabla de contenido"
curso: "Fundamentos de programación"
url: https://aaramirez.github.io/fundamentos-programacion/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
