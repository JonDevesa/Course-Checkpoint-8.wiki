# ¿Cuáles son las diferencias entre `const`, `let` y `var`?

En JavaScript moderno existen tres formas principales de declarar variables: `var` (histórico), `let` y `const`. La diferencia clave es **ámbito (scope)** y **mutabilidad/reasignación**. `var` tiene ámbito de función (o global), `let` y `const` tienen **ámbito de bloque** (p. ej. dentro de `{ ... }`). `const` define una referencia que **no puede reasignarse**, mientras que `let` sí permite reasignar. `var` permite redeclaraciones y puede provocar fugas al scope global en ciertos casos, por eso su uso se desaconseja en código moderno.

Otro concepto importante es el **hoisting**: las declaraciones con `var` se elevan (hoisted) y existen como `undefined` antes de la línea de declaración; `let` y `const` también se hoistean, pero están en una “zona temporal muerta” (temporal dead zone) hasta que la declaración se evalúa, por eso acceder a ellas antes de su declaración lanza un error. En la práctica, esto significa que `let` y `const` fomentan un código más predecible y seguro frente a sobrescrituras accidentales.

Respecto a objetos y arrays puestos en una `const`: **la referencia es constante, no el contenido**. Es decir, `const persona = { nombre: "Ana" }` impide `persona = {}` (reasignación), pero sí permite `persona.nombre = "Luis"` (mutación del contenido). Para valores primitivos (números, strings, booleanos), `const` protege del cambio directo. Una buena práctica moderna es usar `const` por defecto y `let` solo cuando necesites reasignar; evita `var` salvo en casos específicos.

A continuación tienes **sintaxis** y ejemplos prácticos, y después una explicación de cada ejemplo.

## Sintaxis y ejemplos

### `var`
```javascript
var x = 1;
x = 2;          // permite reasignar
var x = 3;      // permite redeclarar
```

**Explicación**: Con `var` puedes reasignar y redeclarar en el mismo scope; esto provoca errores difíciles de depurar (sobrescritura accidental). Por ejemplo, si un script y una librería usan la misma variable global declarada con `var`, puede haber conflicto.

### `let`
```javascript
let y = 10;
y = 20;         // ok
// let y = 30;  // error si se redeclara en el mismo bloque
```
**Explicación**: `let` tiene scope de bloque: si declaras `let i = 0` dentro de un `for`, `i` no existe fuera del `for`. Eso reduce fugas de variables al scope superior.

### `const`
```javascript
const z = 100;
// z = 200;     // TypeError: Assignment to constant variable
```

### `const` con objetos
```javascript
const persona = { nombre: "Ana" };
persona.nombre = "Luis"; // ok
// persona = {};         // error: reasignación no permitida
```

**Explicación**: `const` evita reasignaciones accidentales, lo que mejora la seguridad del código. Sin embargo recuerda que objetos/arrays en `const` pueden mutar: la referencia es constante, no el contenido.