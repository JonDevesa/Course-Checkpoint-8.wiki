# ¿Qué es la programación orientada a objetos en JavaScript?

La **programación orientada a objetos (POO)** es un paradigma que organiza el código en torno a **objetos**, en lugar de funciones sueltas. Un objeto combina datos (propiedades) y comportamientos (métodos) en una sola entidad. En JavaScript, aunque al principio era un lenguaje basado en prototipos, desde ES6 se introdujo la sintaxis de **clases**, lo que hace que la POO sea más familiar para quienes vienen de otros lenguajes como Java o C++.

La idea central es que los objetos representan entidades del mundo real o conceptos abstractos. Por ejemplo, un objeto "Coche" puede tener propiedades como `marca`, `modelo`, `año`, y métodos como `arrancar()` o `frenar()`. La POO promueve principios como **encapsulación** (proteger datos y lógica dentro del objeto), **herencia** (crear nuevas clases basadas en otras), y **polimorfismo** (diferentes objetos pueden responder de manera distinta al mismo método).

La POO facilita la organización de programas grandes porque divide la lógica en piezas más pequeñas, fáciles de mantener y reutilizar. También fomenta la reutilización de código: en lugar de repetir la misma lógica, puedes extender clases existentes. En el ecosistema moderno de JavaScript, la POO se usa ampliamente en librerías y frameworks, y aunque convive con el enfoque funcional, sigue siendo fundamental para entender cómo estructurar proyectos medianos o grandes.

En resumen, la POO en JavaScript ayuda a escribir código más estructurado, reutilizable y fácil de entender. A continuación veremos ejemplos prácticos que ilustran sus características principales.

## Ejemplos y explicaciones

### Definir una clase básica
```javascript
class Coche {
  constructor(marca, modelo, año) {
    this.marca = marca;
    this.modelo = modelo;
    this.año = año;
  }

  arrancar() {
    return `${this.marca} ${this.modelo} está arrancando.`;
  }
}

const miCoche = new Coche("Tesla", "Model 3", 2023);
console.log(miCoche.arrancar());
````

<img width="644" height="376" alt="image" src="https://github.com/user-attachments/assets/9987aeb3-959e-4a09-95cf-0876171bb926" />


**Explicación**: Definimos la clase `Coche` con un `constructor` que inicializa las propiedades. El método `arrancar()` pertenece a todas las instancias de la clase. Al instanciar con `new Coche(...)`, creamos un objeto con sus propios valores de marca, modelo y año.


### Herencia con `extends`

```javascript
class Vehiculo {
  constructor(tipo) {
    this.tipo = tipo;
  }

  describir() {
    return `Este es un vehículo de tipo ${this.tipo}.`;
  }
}

class Moto extends Vehiculo {
  constructor(marca, modelo) {
    super("motocicleta");
    this.marca = marca;
    this.modelo = modelo;
  }

  describir() {
    return `Esta moto es una ${this.marca} ${this.modelo}.`;
  }
}

const moto = new Moto("Yamaha", "MT-07");
console.log(moto.describir());
```

<img width="631" height="578" alt="image" src="https://github.com/user-attachments/assets/d9d9121b-f71c-43e3-a4b7-324fea74e678" />

**Explicación**: La clase `Moto` hereda de `Vehiculo` con `extends`. En el constructor usamos `super()` para llamar al constructor de la clase padre. Además, `Moto` redefine el método `describir()`, mostrando polimorfismo: aunque se llama igual, se comporta de forma diferente.


### Encapsulación con campos privados

```javascript
class CuentaBancaria {
  #saldo = 0;

  depositar(cantidad) {
    this.#saldo += cantidad;
    return `Depositaste ${cantidad}. Saldo actual: ${this.#saldo}`;
  }

  consultarSaldo() {
    return `Tu saldo es ${this.#saldo}`;
  }
}

const cuenta = new CuentaBancaria();
console.log(cuenta.depositar(100)); 
console.log(cuenta.consultarSaldo());
```

<img width="635" height="447" alt="image" src="https://github.com/user-attachments/assets/d14d6cbf-963f-481c-ab05-698e9c6963bd" />


**Explicación**: Usamos `#saldo` como campo privado, accesible solo dentro de la clase. Esto es **encapsulación**: protegemos los datos internos para que no puedan modificarse directamente desde fuera. Las operaciones sobre el saldo deben pasar por los métodos públicos `depositar` y `consultarSaldo`.


### Polimorfismo en métodos

```javascript
class Animal {
  hacerSonido() {
    return "Sonido genérico";
  }
}

class Perro extends Animal {
  hacerSonido() {
    return "Guau!";
  }
}

class Gato extends Animal {
  hacerSonido() {
    return "Miau!";
  }
}

const animales = [new Animal(), new Perro(), new Gato()];
animales.forEach(a => console.log(a.hacerSonido()));
```

<img width="636" height="541" alt="image" src="https://github.com/user-attachments/assets/cfe3a8c6-20ae-4051-99ec-840f527f547a" />


**Explicación**: El método `hacerSonido()` se define en la clase base `Animal`, pero las clases `Perro` y `Gato` lo redefinen. Cuando recorremos un array de distintos animales, cada uno responde de forma diferente al mismo método, lo cual es polimorfismo.