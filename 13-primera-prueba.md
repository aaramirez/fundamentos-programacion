---
titulo: "Especificar y probar: tu primera prueba"
curso: "Fundamentos de programación"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
