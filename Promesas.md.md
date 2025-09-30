# ¿Qué es una promesa en JavaScript?

Una **promesa (Promise)** en JavaScript es un objeto que representa el eventual resultado de una operación asíncrona. En lugar de devolver inmediatamente un valor, una promesa actúa como un "contenedor" que puede estar en tres estados: *pendiente* (pending), *cumplida* (fulfilled) o *rechazada* (rejected). Esto permite escribir código que trabaje con procesos que tardan tiempo en completarse, como llamadas a APIs, operaciones con archivos o consultas a bases de datos.

Antes de que existieran las promesas, el manejo de asincronía en JavaScript se hacía con callbacks, lo que solía llevar al famoso "callback hell" (código con múltiples funciones anidadas, difícil de leer y mantener). Las promesas mejoran este escenario porque permiten encadenar operaciones con `.then()` y manejar errores con `.catch()`. De esta forma, el flujo de ejecución es más claro y estructurado.

Otra ventaja clave de las promesas es que se integran con muchas APIs modernas de JavaScript. Además, al combinarse con la sintaxis `async/await` (introducida en ES8), se pueden escribir operaciones asíncronas como si fueran código síncrono, lo que hace que sea aún más sencillo de leer. Sin embargo, entender las promesas es fundamental antes de pasar a `async/await`, porque esta última sintaxis está construida sobre ellas.

En resumen, una promesa en JavaScript es una abstracción poderosa para manejar operaciones que no resuelven inmediatamente. Nos ayuda a evitar código desordenado, a manejar errores de forma clara y a encadenar tareas asíncronas de manera ordenada.

## Ejemplos y explicaciones

### Crear y resolver una promesa
```javascript
const miPromesa = new Promise((resolve, reject) => {
  const exito = true;

  if (exito) {
    resolve("Operación completada con éxito");
  } else {
    reject("Hubo un error en la operación");
  }
});

miPromesa
  .then(resultado => console.log(resultado))
  .catch(error => console.log(error));
````

<img width="637" height="356" alt="image" src="https://github.com/user-attachments/assets/cd1905d6-c723-4816-a468-01176dcc41cd" />


**Explicación**: Creamos una promesa con el constructor `new Promise()`. Dentro definimos qué ocurre en caso de éxito (`resolve`) o fracaso (`reject`). Luego usamos `.then()` para manejar el resultado correcto y `.catch()` para manejar errores. En este ejemplo, como `exito` es `true`, se ejecuta `resolve` y la consola muestra `"Operación completada con éxito"`.

### Encadenar promesas con `.then()`

```javascript
const doble = (n) => new Promise(resolve => resolve(n * 2));

doble(2)
  .then(resultado => {
    console.log(resultado); // 4
    return doble(resultado);
  })
  .then(resultado => {
    console.log(resultado); // 8
  });
```

<img width="631" height="322" alt="image" src="https://github.com/user-attachments/assets/f735ec2a-b6fb-41c9-a0cc-ce5b4cad5a3d" />


**Explicación**: La función `doble` devuelve una promesa que multiplica el número por 2. Encadenamos `.then()` para que la salida de una promesa se convierta en la entrada de la siguiente. Esto evita anidar funciones como ocurría con los callbacks, logrando un flujo mucho más limpio y legible.

### Manejo de errores con `.catch()`

```javascript
const dividir = (a, b) => new Promise((resolve, reject) => {
  if (b === 0) {
    reject("No se puede dividir entre 0");
  } else {
    resolve(a / b);
  }
});

dividir(10, 0)
  .then(resultado => console.log(resultado))
  .catch(error => console.error(error));
```

<img width="637" height="328" alt="image" src="https://github.com/user-attachments/assets/560ba253-e874-40cc-836a-ba7840b62387" />


**Explicación**: Si intentamos dividir entre 0, usamos `reject` para rechazar la promesa. Al llamar a `dividir(10, 0)`, el flujo pasa automáticamente al bloque `.catch()`, mostrando el error `"No se puede dividir entre 0"`. Esto demuestra cómo las promesas hacen más fácil el manejo de errores.

### Usar `Promise.all` para múltiples promesas

```javascript
const tarea1 = new Promise(resolve => setTimeout(() => resolve("Tarea 1 lista"), 1000));
const tarea2 = new Promise(resolve => setTimeout(() => resolve("Tarea 2 lista"), 2000));

Promise.all([tarea1, tarea2]).then(resultados => {
  console.log(resultados); // ["Tarea 1 lista", "Tarea 2 lista"]
});
```

<img width="753" height="222" alt="image" src="https://github.com/user-attachments/assets/5a6faf27-c398-46b4-aa5b-bde413d2fd10" />


**Explicación**: `Promise.all` recibe un array de promesas y devuelve una nueva promesa que se cumple cuando **todas** las promesas del array se resuelven. En este ejemplo, esperamos que terminen `tarea1` y `tarea2`, y luego mostramos un array con los resultados. Si alguna promesa se rechaza, el resultado completo se rechaza.