# Depuración de errores en JavaScript

## 1. ¿Qué es depurar?

Depurar (*debugging*) es el proceso de investigar un programa para encontrar, comprender y corregir errores. No consiste en cambiar instrucciones al azar: primero se observa el comportamiento y después se comprueba qué está causando la diferencia entre el resultado esperado y el resultado real.

## 2. Breakpoints

Un *breakpoint* (punto de interrupción) pausa la ejecución en una línea para poder inspeccionar el estado del programa.

En Visual Studio Code:

- **F5 — Continue:** continúa la ejecución hasta el siguiente breakpoint o hasta que el programa termine.
- **F10 — Step Over:** ejecuta la línea actual y avanza a la siguiente sin entrar en funciones llamadas.
- **Variables:** permite consultar los valores actuales de las variables durante la pausa.

Una variable puede no aparecer todavía si la línea que la declara aún no se ha ejecutado.

## 3. Inspeccionar variables

Cuando el resultado es inesperado, conviene revisar los valores que intervienen en el cálculo y seguir el programa paso a paso.

Ejemplo:

```js
let precio = 180;
let cantidad = 5;
let total = precio * cantidad;

console.log("Precio:", precio);
console.log("Cantidad:", cantidad);
console.log("Total:", total);
```

Resultado:

```text
Precio: 180
Cantidad: 5
Total: 900
```

## 4. Errores en operaciones matemáticas

Código con error:

```js
let precio = 120;
let cantidad = 5;
let total = precio + cantidad;
```

Si se quiere calcular el costo de varias unidades, debe multiplicarse el precio por la cantidad:

```js
let total = precio * cantidad;
```

Con esos valores, el resultado correcto es `600`.

## 5. Errores en condiciones

Los operadores `>` y `>=` no significan lo mismo:

- `total > 600`: verdadero solamente cuando total es mayor que 600.
- `total >= 600`: verdadero cuando total es mayor o igual que 600.

Ejemplo:

```js
let total = 600;

if (total >= 600) {
    console.log("Pedido aprobado");
} else {
    console.log("Pedido rechazado");
}
```

Como `600 >= 600` es verdadero, aparece `Pedido aprobado`.

## 6. Ejemplo integrado: cálculo, descuento y condición

```js
let precio = 180;
let cantidad = 5;
let descuento = 100;

let subtotal = precio * cantidad;
let total = subtotal - descuento;

if (total >= 800) {
    console.log("Pedido aprobado");
} else {
    console.log("Pedido rechazado");
}

console.log("Total:", total);
```

Cálculo:

1. `180 * 5` = `900`
2. `900 - 100` = `800`
3. `800 >= 800` es `true`

Salida:

```text
Pedido aprobado
Total: 800
```

## 7. Método de diagnóstico

Cuando un programa no produce el resultado esperado:

1. Lee el código y entiende qué debería hacer.
2. Comprueba los valores de entrada.
3. Revisa las variables intermedias y los cálculos.
4. Evalúa las condiciones con los valores reales.
5. Avanza con el depurador para localizar dónde cambia el comportamiento.
6. Compara el código con el requisito real.
7. Corrige la causa y vuelve a comprobar el resultado.

**Importante:** a veces el código funciona exactamente como fue escrito, pero el requisito no está claro. En ese caso, hay que confirmar la regla con la persona responsable antes de cambiar la condición.

## 8. Buenas prácticas

- Usa nombres de variables claros y consistentes.
- Comprueba los valores antes de modificar el código.
- No confundas un error de cálculo con un requisito mal definido.
- Cambia una cosa a la vez y vuelve a probar.
- Explica por qué una corrección resuelve el problema.

## 9. Lo que practiqué

- Inspeccionar variables con el depurador.
- Usar breakpoints y avanzar con F10.
- Continuar la ejecución con F5.
- Detectar el uso incorrecto de `+` en lugar de `*`.
- Diferenciar `>` de `>=`.
- Corregir más de un error en un mismo programa.
- Verificar el resultado esperado antes de dar por terminada una corrección.
