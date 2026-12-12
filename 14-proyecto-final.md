---
titulo: "Proyecto final: la caja de la tienda completa"
curso: "Fundamentos de programación"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/fundamentos-programacion/14-proyecto-final.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
