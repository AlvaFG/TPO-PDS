# Decorator desde cero (diapositivas 24 a 26)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Sumar **ajustes acumulables**, en cualquier combinación, sin crear una clase para cada combinación.

Es como vestirse en capas: cada prenda se pone encima de lo anterior y podés combinar las que quieras.

En SkillSwap, el precio de una publicación se va envolviendo con descuentos.

## Diagrama (diapositiva 25)

| Pieza | Papel |
|---|---|
| `ICalculoPrecio` | El componente: todo lo que sabe dar un precio |
| `Publicacion` | El componente concreto: lo que se envuelve |
| `PromocionDecorator` | El decorador en general |
| `DescuentoPorcentual`, `DescuentoMontoFijo` | Decoradores concretos |
| `Promocion` y sus dos hijas | La promoción guardada, que sabe crear su decorador |

- `PromocionDecorator` **es** un `ICalculoPrecio` (triángulo) y además **envuelve** a un `ICalculoPrecio` (línea). Eso permite encadenar.
- El **rombo negro** en `Publicacion` es una **composición**: las promociones pertenecen a esa publicación.
- Las punteadas **crea** unen cada promoción con su descuento.
- `#envuelto` es **protegido**: lo usan el decorador y sus hijas.

## Código (diapositiva 26)

### Punto 1: lo que tienen en común

**Qué hace las funciones `calcularPrecio` y `getDescripcion` (declaración):** Definen lo que todo precio tiene que poder contestar: cuánto es y cómo se describe.

`domain/precio/ICalculoPrecio.java`, líneas 9-14

```java
public interface ICalculoPrecio {
    SkillCoins calcularPrecio();
    String getDescripcion();
}
```

Publicación y descuentos responden a las mismas dos preguntas: «¿cuánto vale?» y «¿cómo se describe?».

**Cómo explicárselo al profesor:**

> «`ICalculoPrecio` es el **componente**. La publicación y los descuentos implementan la misma interfaz, por eso son intercambiables.»

### Punto 2: envolver

**Qué hace la función `calcularPrecio` del decorador:** Pide el precio de lo que envuelve y le aplica su descuento.

`domain/precio/PromocionDecorator.java`, líneas 22-24

```java
public SkillCoins calcularPrecio() {
    return aplicar(envuelto.calcularPrecio());
}
```

Se lee de adentro hacia afuera:

1. `envuelto.calcularPrecio()`: «¿cuánto vale lo que tengo adentro?»
2. `aplicar(...)`: le aplica su propio ajuste.
3. `return`: contesta el resultado.

**La línea clave del patrón.** Lo de adentro puede ser la publicación u otro descuento: da igual.

**Cómo explicárselo al profesor:**

> «`PromocionDecorator` es el **decorador abstracto**. Contiene otro `ICalculoPrecio`, le pide su precio y le aplica el ajuste propio. Como además es un `ICalculoPrecio`, se puede volver a envolver.»

### Punto 3: un ajuste concreto

**Qué hace la función `aplicar` del descuento porcentual:** Resta el porcentaje al precio recibido, sin bajar de cero.

`domain/precio/DescuentoPorcentual.java`, líneas 21-23

```java
public SkillCoins aplicar(SkillCoins precio) {
    return precio.restarHastaCero(precio.porcentaje(porcentaje));
}
```

| Parte | Qué hace |
|---|---|
| `precio.porcentaje(porcentaje)` | Calcula el descuento (10 % de 180 = 18) |
| `precio.restarHastaCero(...)` | Lo resta, sin bajar de cero (180 − 18 = 162) |

`DescuentoMontoFijo` hace lo mismo restando una cantidad fija.

**Cómo explicárselo al profesor:**

> «Este es un **decorador concreto**: solo define cómo ajusta el precio, descontando un porcentaje sin bajar de cero.»

### Punto 4: armar la cadena

**Qué hace la función `cotizar`:** Parte del precio de la publicación y le agrega una capa por cada promoción vigente.

`domain/model/Publicacion.java`, líneas 246-254

```java
public ICalculoPrecio cotizar(LocalDate fecha) {
    ICalculoPrecio precio = this;
    for (Promocion promocion : promociones) {
        if (promocion.estaVigente(fecha)) {
            precio = promocion.decorar(precio);
        }
    }
    return precio;
}
```

| Parte | Qué hace |
|---|---|
| `ICalculoPrecio precio = this;` | Empieza con la publicación sola |
| `for (... : promociones)` | Por cada promoción |
| `if (promocion.estaVigente(fecha))` | Solo si está vigente en esa fecha |
| `precio = promocion.decorar(precio);` | **Envuelve** lo que había en una capa nueva |
| `return precio;` | Entrega la capa de afuera |

**Cómo explicárselo al profesor:**

> «`cotizar` arma la **cadena**: parte de la publicación y agrega una capa por cada promoción vigente. Se combinan en tiempo de ejecución, sin una subclase por combinación.»

## Ejemplo completo

«Preparación para entrevistas técnicas» cuesta 180 y tiene `LANZAMIENTO10` (10 %).

```
precio = Publicacion                          → 180
precio = DescuentoPorcentual(Publicacion, 10) → 162
```

Con otra promoción vigente se agregaría otra capa por fuera.

## En una frase para la defensa

> «Cada descuento envuelve el precio anterior y cumple la misma interfaz, así se combinan sin una subclase por combinación.»

## Preguntas probables

- **¿Por qué no herencia común?** Habría que crear una clase por cada combinación posible.
- **¿Diferencia con Composite?** Se parecen en que una pieza contiene otra de su mismo tipo. Decorator envuelve **una** para agregarle comportamiento; Composite agrupa **muchas** para tratarlas como una.

## Para practicar

A un precio de 200 se le aplica 10 % y después 50 de monto fijo. ¿Cuánto queda? ¿Y en el orden inverso?
