# ¿Qué tipo de bucles hay en JavaScript?

Un **bucle** (loop) es una estructura que repite un bloque de código mientras se cumpla una condición. Los bucles permiten procesar colecciones (arrays, NodeLists, etc.), ejecutar una operación muchas veces sin copiar y pegar, y controlar flujos (por ejemplo, repetir hasta que llegue un evento). Aprender los tipos principales de bucles en JavaScript te da herramientas para recorrer datos y automatizar tareas repetitivas.

JavaScript ofrece varios tipos de bucles, cada uno pensado para situaciones distintas: el `for` tradicional (control explícito del índice), `for...in` (para recorrer las claves/propiedades de objetos), `for...of` (para recorrer valores iterables como arrays), el método funcional `forEach` (muy usado en arrays), y los bucles `while` y `do...while` (basados en condiciones). Cada uno tiene ventajas y particularidades: `for` es muy flexible, `for...of` es cómodo para valores, `for...in` sirve para objetos, `forEach` favorece estilo funcional, y `while`/`do...while` se usan cuando no sabes cuántas iteraciones harán falta.

Saber cuál usar depende de lo que tengas delante: si necesitas índice y control fino, usa `for`; si necesitas solo valores del array, `for...of` o `forEach` son más legibles; si vas a iterar propiedades de un objeto, `for...in` es el más directo; si la condición debe comprobarse antes de cada iteración usa `while`, y si necesitas que el cuerpo se ejecute al menos una vez usa `do...while`. Ten cuidado con bucles infinitos (condición nunca falsa) y con errores de índice (off-by-one).

A continuación tienes la **sintaxis** y varios **ejemplos** para principiantes, con explicación detallada de cada uno.

## Sintaxis básica y ejemplos

### `for` tradicional
```javascript
const nombres = ["Ana", "Luis", "Marta"];
for (let i = 0; i < nombres.length; i++) {
  console.log(nombres[i]);
}
```

declaras un índice i, defines la condición i < nombres.length y el incremento i++. Es ideal cuando necesitas el índice (i) para acceder o modificar posiciones concretas.

### `for...of` 
```javascript
const nombres = ["Ana", "Luis", "Marta"];
for (const nombre of nombres) {
  console.log(nombre);
}
```

### `for...in` 
```javascript
const persona = { nombre: "Ana", edad: 30 };
for (const clave in persona) {
  console.log(clave, "=>", persona[clave]);
}

### `forEach` 
```javascript
const numeros = [1, 2, 3];
numeros.forEach(n => console.log(n));
```

### `while` y  `do...while`
```javascript
let i = 0;
while (i < 3) {
  console.log(i);
  i++;
}

let j = 3;
do {
  console.log("Se ejecuta al menos una vez", j);
  j--;
} while (j > 0);
```