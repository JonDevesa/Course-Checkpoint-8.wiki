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

<img width="640" height="240" alt="image" src="https://github.com/user-attachments/assets/eb1e177b-8fcc-4f3c-85c2-8aaf945da4e9" />


**Explicación**: declaras un índice i, defines la condición i < nombres.length y el incremento i++. Es ideal cuando necesitas el índice (i) para acceder o modificar posiciones concretas.

### `for...of` 
```javascript
const nombres = ["Ana", "Luis", "Marta"];
for (const nombre of nombres) {
  console.log(nombre);
}
```

<img width="640" height="222" alt="image" src="https://github.com/user-attachments/assets/ada09afc-aa8c-40ea-9826-66a15171f400" />


**Explicación**: itera directamente por los valores del array; más limpio cuando no necesitas el índice. Evita errores de off-by-one porque no manipulas el índice manualmente.

### `for...in` 
```javascript
const persona = { nombre: "Ana", edad: 30 };
for (const clave in persona) {
  console.log(clave, "=>", persona[clave]);
}
```

<img width="635" height="211" alt="image" src="https://github.com/user-attachments/assets/6324b845-395c-4319-9cb4-631deabc759a" />


**Explicación**: recorre las claves de un objeto (o índices de un array en forma de string). Úsalo para objetos; con arrays preferimos `for...of` o `for`.

### `forEach` 
```javascript
const numeros = [1, 2, 3];
numeros.forEach(n => console.log(n));
```

<img width="639" height="226" alt="image" src="https://github.com/user-attachments/assets/17f92f7d-911b-4982-9dd5-e2bb616e6fdf" />


**Explicación**: pasa una función que se ejecuta por cada elemento. Es útil por su legibilidad y porque encaja con programación funcional, pero no puedes usar `break` para salir antes.

### `while`
```javascript
let i = 0;
while (i < 3) {
  console.log(i);
  i++;
}
```

<img width="639" height="243" alt="image" src="https://github.com/user-attachments/assets/b66a7b32-68ca-46a4-8555-a79091f31d9a" />


**Explicación**: se evalúa la condición antes de cada iteración; útil cuando la continuación depende de una condición dinámica externa.

### `do...while`
```javascript
let j = 3;
do {
  console.log("Se ejecuta al menos una vez", j);
  j--;
} while (j > 0);
```

<img width="635" height="238" alt="image" src="https://github.com/user-attachments/assets/1696c366-4f4d-4be9-982f-2bce59fea17e" />


**Explicación**: se ejecuta al menos una vez y luego evalúa la condición; útil cuando necesitas que el cuerpo corra al menos una vez (por ejemplo, pedir entrada al usuario y repetir).