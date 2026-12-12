---
titulo: "Condiciones: el programa que decide"
curso: "Fundamentos de programación"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
