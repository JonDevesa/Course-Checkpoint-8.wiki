# ¿Qué hace el operador de extensión (spread/rest) en JavaScript?

El operador de extensión, escrito como `...`, tiene dos usos estrechamente relacionados: **spread** (extensión) y **rest** (resto). En contexto de expresión (por ejemplo dentro de corchetes `[...]` o llaves `{...}`) actúa como *spread*, descomponiendo una colección en sus elementos individuales. En contexto de declaración (por ejemplo en la lista de parámetros `function(...args)` o en la izquierda de una asignación por desestructuración) actúa como *rest*, agrupando múltiples valores en un array u objeto. Es la misma notación pero su función depende del lugar donde se use.

El **spread** se usa con frecuencia para clonar arrays u objetos, combinar colecciones y pasar valores de un array como argumentos de una función (`Math.max(...arr)`). El **rest** es útil cuando no sabes cuántos argumentos va a recibir una función o cuando quieres separar algunos elementos y agrupar el resto (`const [a, ...resto] = arr`). Ambas funcionalidades facilitan escribir código inmutable (evitar modificar las estructuras originales) y hacen que las operaciones con colecciones sean más expresivas.

Es importante entender que tanto el spread como el rest hacen *copias superficiales* (shallow copies). Eso significa que si clonas un array u objeto que contiene otros objetos o arrays anidados, las referencias internas **no** se clonan: ambas estructuras seguirán compartiendo los mismos sub-objetos. Para copias profundas (deep copy) hay que usar otras técnicas o librerías. Además, con objetos, el orden de las propiedades y el último spread aplicado determinan qué valor queda si hay claves duplicadas (la última definición sobrescribe).

En resumen: `...` es una herramienta muy potente y común en código moderno (React, Node, utilidades funcionales). Mejora la legibilidad, permite escribir código más declarativo y ayuda a evitar mutaciones accidentales. Aun así, hay que usarla con conocimiento de sus límites (shallow copy, sobrescritura de claves) y entender cuándo es preferible otra solución.

## Ejemplos y explicaciones

### Copiar y combinar arrays
```javascript
const a = [1, 2];
const b = [3, 4];

// Combinar sin mutar los originales
const combinado = [...a, ...b]; // [1, 2, 3, 4]

// Copia superficial de un array
const copiaA = [...a]; // [1, 2]
````

**Explicación**: `[...]` expande los elementos de `a` y `b` dentro de un nuevo array sin modificar `a` ni `b`. `copiaA` crea una nueva referencia diferente a `a` (por eso es una copia superficial). Si `a` contuviera objetos, esos objetos seguirían siendo la misma referencia en `copiaA`.


### Pasar array como argumentos con Math.max

```javascript
const nums = [5, 10, 2];

// Math.max espera valores individuales, no un array
const maximo = Math.max(...nums); // 10
```

**Explicación**: `Math.max(...nums)` equivale a `Math.max(5, 10, 2)`. El spread "rompe" el array en elementos individuales que la función puede recibir como argumentos separados.


### Spread en objetos (clonar/mezclar y sobrescritura)

```javascript
const base = { nombre: "Ana", edad: 28 };
const extra = { ciudad: "Madrid", edad: 30 };

// Mezclar objetos: si hay claves iguales, gana el último spread
const usuario = { ...base, ...extra }; // { nombre: "Ana", edad: 30, ciudad: "Madrid" }

// Clonar objeto (copia superficial)
const copiaBase = { ...base };
```

**Explicación**: `{ ...base, ...extra }` crea un nuevo objeto con propiedades combinadas; como ambas tienen `edad`, la del objeto `extra` (último spread) sobrescribe a la anterior. La clonación con spread crea un nuevo objeto, pero las propiedades que sean objetos seguirán referenciando los mismos sub-objetos (shallow copy).


### Rest en parámetros de función (agrupar argumentos)

```javascript
function sumar(...args) {
  return args.reduce((suma, n) => suma + n, 0);
}

console.log(sumar(1, 2, 3)); // 6
```

**Explicación**: `...args` en la firma convierte todos los argumentos recibidos en un array llamado `args`. Así la función puede manejar un número variable de parámetros. `reduce` suma todos esos valores.


### Rest en desestructuración de arrays

```javascript
const [primero, ...resto] = [10, 20, 30, 40];
// primero = 10, resto = [20, 30, 40]
```

**Explicación**: Al desestructurar, `primero` toma el primer elemento y `...resto` agrupa los elementos restantes en un array. Es útil para separar un elemento principal y trabajar con el resto como colección.


### Rest en desestructuración de objetos (excluir propiedades)

```javascript
const usuario = { nombre: "Ana", edad: 28, password: "secreto" };

// Extraer password y dejar el resto en userSafe
const { password, ...userSafe } = usuario;
// password = "secreto", userSafe = { nombre: "Ana", edad: 28 }
```

**Explicación**: En objetos, la sintaxis `{ password, ...userSafe }` separa la propiedad `password` y agrupa todas las demás en `userSafe`. Es una forma común de eliminar o separar datos sensibles antes de enviar un objeto (por ejemplo, devolver un usuario sin la contraseña).


### Nota sobre copias superficiales (shallow copy) y objetos anidados

```javascript
const original = [{ id: 1, nombre: "A" }];
const copia = [...original];

copia[0].nombre = "B";
console.log(original[0].nombre); // "B"  <-- cambia también en el original
```

**Explicación**: Aunque `copia` es un nuevo array, sus elementos (objetos) siguen siendo las mismas referencias que los del array `original`. Cambiar una propiedad del objeto muta la referencia compartida. Si necesitas clonar profundamente (deep copy), debes usar técnicas adicionales (por ejemplo `structuredClone`, librerías o serialización), según el caso.


### Buenas prácticas resumidas

* Usa spread para crear copias no mutables y combinar datos sin modificar los originales.
* Prefiere `{ ...obj }` o `[ ...arr ]` antes que mutar colecciones con métodos destructivos si buscas inmutabilidad.
* Ten presente la shallow copy: para estructuras anidadas valora una copia profunda.
* Con objetos fusionados, recuerda que la última propiedad con el mismo nombre sobrescribe las anteriores.