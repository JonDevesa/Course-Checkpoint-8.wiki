# ¿Qué hacen `async` y `await` por nosotros en JavaScript?

Las palabras clave **`async`** y **`await`** son una forma moderna y más legible de trabajar con promesas en JavaScript. Fueron introducidas en ES8 (2017) y están construidas sobre el sistema de promesas. La idea principal es que con `async/await` podemos escribir código asíncrono con una apariencia muy parecida al código síncrono, lo que facilita su lectura y mantenimiento. Esto es especialmente útil cuando tenemos varias operaciones asíncronas que dependen unas de otras.

Cuando definimos una función con la palabra clave `async`, esa función automáticamente devuelve una promesa. Dentro de ella podemos usar `await` antes de cualquier operación que devuelva una promesa. El `await` hace que la ejecución de esa función se "pause" hasta que la promesa se resuelva (o se rechace). Esto nos evita tener que encadenar múltiples `.then()` y nos permite trabajar con valores resueltos como si fueran resultados inmediatos.

Otra ventaja de `async/await` es que el manejo de errores se simplifica al usar bloques `try...catch`. En lugar de tener `.catch()` separados, podemos capturar las excepciones directamente como lo haríamos en código síncrono. Esto hace que el flujo del programa sea más claro y predecible, incluso cuando estamos lidiando con procesos complejos como llamadas a APIs, esperas temporales o consultas a bases de datos.

En definitiva, `async/await` no sustituye a las promesas, sino que las hace mucho más fáciles de usar. Detrás de escena sigue habiendo promesas, pero el código que escribimos es más limpio, legible y sencillo de razonar. Gracias a esto, se ha convertido en una de las formas más populares de trabajar con asincronía en JavaScript.

## Ejemplos y explicaciones

### Función `async` que devuelve una promesa
```javascript
async function saludo() {
  return "Hola mundo";
}

saludo().then(msg => console.log(msg)); // "Hola mundo"
````

**Explicación**: Aunque `saludo` devuelve directamente un string, al estar marcada como `async` la función en realidad devuelve una promesa que se resuelve con `"Hola mundo"`. Por eso podemos usar `.then()` sobre ella.

### Usar `await` para esperar una promesa

```javascript
function retraso(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function ejecutar() {
  console.log("Inicio");
  await retraso(2000); // espera 2 segundos
  console.log("Fin después de 2 segundos");
}

ejecutar();
```

**Explicación**: Aquí `await retraso(2000)` hace que la ejecución dentro de `ejecutar()` se pause hasta que la promesa devuelta por `retraso` se cumpla. Esto se comporta como una pausa sin bloquear el hilo principal, lo que sería imposible con código síncrono tradicional.

### Encadenar varias operaciones con `await`

```javascript
function obtenerNumero() {
  return new Promise(resolve => setTimeout(() => resolve(5), 1000));
}

async function calcular() {
  const numero = await obtenerNumero();
  const resultado = numero * 2;
  console.log(`El resultado es ${resultado}`);
}

calcular(); // después de 1 segundo: "El resultado es 10"
```

**Explicación**: Usamos `await` para capturar el valor devuelto por la promesa `obtenerNumero()`. Una vez resuelta, podemos operar con el resultado directamente como si fuese un valor inmediato, lo que simplifica mucho la lógica.

### Manejo de errores con `try...catch`

```javascript
function errorPromesa() {
  return new Promise((_, reject) => reject("Algo salió mal"));
}

async function ejecutarConError() {
  try {
    await errorPromesa();
  } catch (err) {
    console.error("Error capturado:", err);
  }
}

ejecutarConError(); // "Error capturado: Algo salió mal"
```

**Explicación**: Si la promesa se rechaza, el `await` lanza una excepción que podemos atrapar con `try...catch`. Esto hace que el manejo de errores sea mucho más parecido al de código síncrono, evitando tener múltiples `.catch()` encadenados.