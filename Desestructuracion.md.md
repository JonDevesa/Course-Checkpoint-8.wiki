# ¿Qué es la desestructuración (destructuring) de variables en JavaScript?

La **desestructuración** permite extraer valores de arrays u objetos y asignarlos a variables en una sola línea. Es una forma moderna y clara de "desempaquetar" datos. Para arrays se usan corchetes `[a, b] = arr`, y para objetos llaves `{ x, y } = obj`. Esto reduce código repetitivo y mejora la legibilidad, sobre todo cuando trabajas con retornos de funciones, respuestas de APIs o listas largas de parámetros.

Con arrays, la desestructuración asigna por posición (el primer elemento al primer identificador, el segundo al segundo, etc.). Con objetos, la asignación se hace por **clave**, y puedes renombrar variables o asignar valores por defecto si la clave no existe. También puedes usar desestructuración para **intercambiar valores** sin una variable temporal, o para extraer solo algunas propiedades dejando el resto en un objeto con el operador rest.

Otro uso muy común es recibir argumentos de función como un objeto y desestructurarlo en la firma, lo que hace la función más explícita y evita depender del orden de los argumentos. La desestructuración se integra perfectamente con ES6+, y es especialmente habitual en frameworks modernos (React, Vue) para obtener props o fragmentos de estado.

A continuación tienes ejemplos separados y su explicación.

## Ejemplos y explicaciones

### Desestructuración de arrays
```javascript
const colores = ["rojo", "verde", "azul"];
const [primero, segundo] = colores;
console.log(primero, segundo); // "rojo" "verde"
````

**Explicación**: `[primero, segundo] = colores` toma por posición los elementos del array y los asigna a variables. Si faltan elementos, las variables quedan en `undefined`, salvo que se den valores por defecto.

### Desestructuración de objetos

```javascript
const usuario = { nombre: "Ana", edad: 28, ciudad: "Madrid" };
const { nombre, ciudad } = usuario;
console.log(nombre, ciudad); // Ana Madrid
```

**Explicación**: `{ nombre, ciudad } = usuario` crea variables con el valor de esas claves dentro del objeto. Solo accede a las propiedades que especifiques.


### Renombrar variables y valores por defecto

```javascript
const { nombre: n, telefono = "no-dato" } = usuario;
console.log(n, telefono); // "Ana" "no-dato"
```

**Explicación**: Con `nombre: n` renombramos la variable para que se llame `n`. Además, como `telefono` no existe en el objeto, se aplica el valor por defecto `"no-dato"`.


### Intercambiar variables sin variable temporal

```javascript
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b); // 2 1
```

**Explicación**: `[a, b] = [b, a]` es una forma compacta de intercambiar valores de dos variables sin usar una variable auxiliar.


### Desestructuración en parámetros de función

```javascript
function mostrar({ nombre, edad }) {
  console.log(`${nombre} tiene ${edad} años`);
}
mostrar(usuario);
```

**Explicación**: Al desestructurar directamente en la firma de la función, haces más clara la intención y evitas escribir `obj.nombre` o `obj.edad` dentro del cuerpo de la función.
