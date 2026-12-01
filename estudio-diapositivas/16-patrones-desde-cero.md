# Patrones desde cero

Explicación para leer los diagramas y el código sin saber Java. Se acompaña con `patrones-defensa.pptx`.

Este archivo tiene las bases y **State** (diapositivas 3 a 6). El resto: [Strategy](17-strategy-desde-cero.md), [Simple Factory](18-simple-factory-desde-cero.md), [Observer](19-observer-desde-cero.md), [Adapter](20-adapter-desde-cero.md), [Decorator](21-decorator-desde-cero.md) y [Composite](22-composite-desde-cero.md).

## 0. Cinco palabras antes de empezar

| Palabra | Qué es | Ejemplo |
|---|---|---|
| **Clase** | Un molde | `Publicacion`: qué datos tiene una publicación y qué puede hacer |
| **Objeto** | Una cosa concreta hecha con el molde | La publicación «Revisión de código Java» |
| **Atributo** | Un dato del objeto | su `estado` |
| **Método** (u operación) | Una acción del objeto | `publicar` |
| **Patrón** | Una solución conocida para un problema que se repite | State |

## Cómo se lee un diagrama de clases

**Cada caja es una clase** y tiene tres pisos:

1. El nombre. Arriba, entre « », el papel que cumple.
2. Los atributos (datos).
3. Los métodos (acciones).

| Lo que se ve | Significa |
|---|---|
| `-` | Privado: solo lo usa la propia clase |
| `+` | Público: lo pueden usar otras |
| `publicar(actorId: String): void` | Acción `publicar`, recibe un texto y no devuelve nada |
| Nombre en *cursiva* | Clase o método **abstracto**: incompleto, lo completa una clase hija |
| «interface» | Una **lista de obligaciones**: dice qué acciones hay, no cómo se hacen |
| Línea llena con números en las puntas | Asociación: «se conocen» |
| `1` y `0..*` | Cantidades: exactamente uno / de cero a muchos |
| Línea llena con triángulo hueco | **Herencia**: «es un tipo de» |
| Línea punteada con triángulo hueco | **Realización**: «cumple esta lista de obligaciones» |

El triángulo siempre apunta **hacia lo más general**.

## Signos de Java que se repiten

| Signo | Significa |
|---|---|
| `{ }` | Abren y cierran un bloque |
| `;` | Termina una orden |
| `a.hacer()` | «Pedile a `a` que haga» |
| `this` | «Yo mismo» (el objeto en el que estamos) |
| `=` | «Guardar», no «es igual a» |
| `new Algo()` | Crear un objeto nuevo |
| `public` | Cualquiera puede pedirlo |
| `void` | No devuelve nada |
| `throw` | Lanzar un error y frenar todo |

---

## 1. State (diapositivas 3 a 6)

### El problema que resuelve

Una publicación puede estar en borrador, publicada, pausada, cerrada o cancelada. **Lo que se puede hacer depende de en cuál esté**: un borrador se puede publicar, pero algo ya publicado no se puede volver a publicar.

La solución torpe es preguntar en cada acción: «si está en borrador hacé esto, si está publicada hacé aquello…». Con 5 estados y varias acciones, eso se vuelve un enredo.

State hace otra cosa: **cada estado es una clase aparte que sabe qué permite**. La publicación le pasa el pedido a su estado actual.

### El diagrama (diapositiva 4)

Todos los estados tienen `getNombre()`, que devuelve su nombre como texto. Borrador permite publicar y cancelar; Publicada, pausar, cerrar y cancelar; Pausada, reanudar, cerrar y cancelar. Cerrada y Cancelada son finales: solo tienen `getNombre()`. En las cajas de abajo, `(…)` significa que los datos que recibe la acción son los mismos que figuran arriba. Cada estado tiene además preguntas de sí o no (`esEditable`, `esVisiblePara`, etc.) que no se muestran.

De arriba abajo:

1. `Publicacion` **se encuentra en** un `EstadoPublicacion`. Cada publicación tiene exactamente `1` estado, y un estado puede corresponder a muchas (`0..*`).
2. `EstadoPublicacion` es la lista: «todo estado debe saber publicar, pausar, etc.».
3. `EstadoPublicacionBase` cumple esa lista respondiendo **«no se puede»** a todas las acciones.
4. `EstadoBorrador`, `EstadoPublicada`, `EstadoPausada`, `EstadoCerrada` y `EstadoPublicacionCancelada` **heredan** de la base y cambian solo lo que sí permiten.

### El cuadro de los estados (diapositiva 5)

Resume en palabras lo que muestra el diagrama:

| Estado | Qué permite |
|---|---|
| BORRADOR | Editar, publicar, cancelar |
| PUBLICADA | Pausar, cerrar, cancelar |
| PAUSADA | Reanudar, cerrar, cancelar |
| CERRADA | Nada (final) |
| CANCELADA | Nada (final) |

### Dudas frecuentes sobre este diagrama

**¿`getNombre(): String` es el estado al que se pasa?** No. Devuelve el nombre del estado **actual** como texto: en `EstadoBorrador` contesta `"BORRADOR"`. No cambia nada.

**¿`publicar` o `cancelar` son estados?** No, son **acciones**. Cada una lleva a un estado.

**¿Qué significa `void`?** Que la acción no devuelve ninguna respuesta. Hace algo y listo.

| Estado actual | Acción | Pasa a |
|---|---|---|
| Borrador | `publicar` | Publicada |
| Borrador | `cancelar` | Cancelada |
| Publicada | `pausar` | Pausada |
| Publicada | `cerrar` | Cerrada |
| Publicada | `cancelar` | Cancelada |
| Pausada | `reanudar` | Publicada |
| Pausada | `cerrar` | Cerrada |
| Pausada | `cancelar` | Cancelada |

El diagrama no muestra el destino de cada acción: eso está en el código, en la parte `new EstadoPublicada()` (o el estado que corresponda).

**¿Se puede editar una publicación publicada o pausada?** No. Solo en **borrador**.

- `EstadoPublicacionBase` responde `esEditable()` con `false` (no) y solo `EstadoBorrador` lo cambia a `true` (sí).
- Antes de editar o de agregar una franja horaria, `Publicacion` hace esa pregunta; si la respuesta es no, lanza un error.
- Las **promociones** sí se pueden agregar en cualquier estado: `agregarPromocion` no hace la pregunta. El precio final puede cambiar con un descuento.
- No hay ninguna acción que devuelva una publicación a borrador.
- Cancelar exige escribir un motivo.

> «Cada caja es un estado y lo de abajo son las acciones que permite. `getNombre` solo devuelve el nombre del estado actual; el cambio de estado lo hacen las acciones.»

### Nombres del código que no están en la diapositiva 4

La diapositiva 4 es un recorte. El código de la 6 usa estos nombres de `Publicacion`, que sí figuran en `skillswap.mdj`:

| Nombre | Qué es |
|---|---|
| `validarPublicable` | Acción que revisa que estén título, categoría, precio y al menos una franja |
| `historial` | Dato: la lista de cambios de estado |
| `nombreEstado` | Dato: el nombre del estado como texto, para guardarlo en la base |
| `fechaPublicacion` | Dato: cuándo se publicó |

### El código (diapositiva 6)

La diapositiva tiene cuatro puntos. Los puntos 2 y 3 son **alternativas** (ocurre uno u otro) y al 4 solo se llega desde el 2.

> **Acción no es lo mismo que estado.** Las acciones son verbos (`publicar`, `pausar`, `cerrar`); los estados dicen cómo está la publicación (borrador, publicada, pausada).

#### Punto 1: la publicación pasa el pedido

**Qué hace la función `publicar` de `Publicacion`:** Recibe el pedido de publicar, se lo pasa al estado actual y, si salió bien, guarda la fecha de publicación.

`domain/model/Publicacion.java`, líneas 166-169

```java
public void publicar(String actorId, LocalDateTime ahora) {
    estado.publicar(this, actorId);
    this.fechaPublicacion = ahora;
}
```

**Línea 166: la presentación de la acción.** Los datos van de a pares: primero qué clase de dato es y después cómo se llama.

| Palabra | Qué función cumple | Qué hace |
|---|---|---|
| `public` | Quién puede usarla | «Cualquier parte del programa puede pedirlo» |
| `void` | Qué devuelve | «Nada: hago el trabajo y no contesto» |
| `publicar` | Nombre de la acción | Lo elegimos nosotros, no es una palabra de Java |
| `( )` | Lo que la acción necesita para trabajar | Como los campos de un formulario |
| `String` | Tipo de dato: texto | «Lo que viene es un texto» |
| `actorId` | Nombre de ese dato | **Quién** pide publicar (no es un estado) |
| `,` | Separa un dato del siguiente | |
| `LocalDateTime` | Tipo de dato: fecha y hora | «Lo que viene es un momento» |
| `ahora` | Nombre de ese dato | El momento en que se pide |
| `{` | Empieza lo que hace la acción | Termina en el `}` de la línea 169 |

**Línea 167: pasar el pedido.**

| Parte | Qué hace |
|---|---|
| `estado` | El estado en el que está esta publicación ahora |
| `.` | «Pedile a…» |
| `publicar` | «…que publique» |
| `this` | «A mí»: esta misma publicación |
| `actorId` | A pedido de esta persona |
| `;` | Fin de la orden |

Se lee: «Estado actual, publicame a mí, a pedido de este usuario». **Es el corazón del patrón State:** la publicación no pregunta si está en borrador o publicada; decide el estado.

**Línea 168: anotar la fecha.**

| Parte | Qué hace |
|---|---|
| `this.fechaPublicacion` | **Mi** casillero «fecha de publicación» |
| `=` | «Guardá ahí» (no es «es igual a») |
| `ahora` | El momento que llegó en la línea 166 |

Solo se llega a esta línea si la 167 salió bien.

**Línea 169:** `}` cierra la acción.

**Cómo explicárselo al profesor:**

> «Este es el método `publicar` de `Publicacion`, que en el patrón State es el **contexto**. Recibe quién pide publicar y en qué momento. La publicación no decide si se puede: **delega** en su estado actual, pasándose a sí misma con `this`. Solo si eso sale bien, guarda la fecha de publicación. Así no hay un `if` por cada estado.»

#### Punto 2: el borrador sí puede

**Qué hace la función `publicar` del estado borrador:** Verifica que la publicación esté completa y la pasa a Publicada.

`domain/estado/publicacion/EstadoBorrador.java`, líneas 15-18

```java
public void publicar(Publicacion p, String actorId) {
    p.validarPublicable();
    p.cambiarEstado(new EstadoPublicada(), actorId, "Publicada");
}
```

Esta es la versión de `publicar` que tiene el estado **borrador**. Se ejecuta cuando la línea 167 llega a una publicación en borrador.

| Línea | Parte | Qué hace |
|---|---|---|
| 15 | `public void publicar` | Acción pública llamada `publicar` que no devuelve nada |
| 15 | `Publicacion p` | Recibe la publicación (el `this` de la línea 167) y la llama `p` |
| 15 | `String actorId` | Recibe quién lo pide |
| 16 | `p.validarPublicable();` | «Publicación, revisá que estés completa»: título, categoría, precio y al menos una franja horaria. Si falta algo, lanza un error y se corta acá |
| 17 | `p.cambiarEstado(...)` | «Publicación, cambiá de estado», con tres datos |
| 17 | `new EstadoPublicada()` | Primer dato: el estado nuevo. `new` significa «creá uno» |
| 17 | `actorId` | Segundo dato: quién lo hizo |
| 17 | `"Publicada"` | Tercer dato: el motivo. Las comillas indican un texto escrito tal cual |
| 18 | `}` | Cierra la acción |

**Cómo explicárselo al profesor:**

> «Esta es la implementación de `publicar` en el **estado concreto** borrador. Primero valida que la publicación esté completa y después le pide al contexto que cambie al estado publicada. El estado decide la transición; el contexto la ejecuta.»

#### Punto 3: los demás estados no pueden

**Qué hace la función `publicar` de la base:** Impide publicar: lanza un error. La usan los estados que no permiten esa acción.

`domain/estado/publicacion/EstadoPublicacionBase.java`, líneas 13-15

```java
public void publicar(Publicacion p, String actorId) {
    throw transicionInvalida("publicar");
}
```

Esta es la versión de la **base**. La usan todos los estados que no escriben la suya: publicada, pausada, cerrada y cancelada.

| Línea | Parte | Qué hace |
|---|---|---|
| 13 | Igual que la línea 15 del punto 2 | La misma acción, con los mismos datos |
| 14 | `throw` | «Lanzá un error y frená todo» |
| 14 | `transicionInvalida("publicar")` | Arma el mensaje de error: no se puede publicar en ese estado |
| 15 | `}` | Cierra la acción |

«Transición» es el paso de un estado a otro. Como el error ocurre acá, la línea 168 del punto 1 no llega a ejecutarse: no se guarda ninguna fecha.

**Cómo explicárselo al profesor:**

> «Esta es la **clase base abstracta** de los estados. Por defecto, publicar lanza una **excepción**. Los estados que no redefinen el método heredan este comportamiento, así que cada uno escribe solo lo que permite y no se repite código.»

#### Punto 4: el cambio de estado

**Qué hace la función `cambiarEstado`:** Anota el cambio en el historial y reemplaza el estado actual por el nuevo.

`domain/model/Publicacion.java`, líneas 191-195

```java
public void cambiarEstado(EstadoPublicacion nuevo, String actorId, String motivo) {
    historial.add(new CambioEstado(LocalDateTime.now(), actorId,
            estado.getNombre(), nuevo.getNombre(), motivo));
    this.estado = nuevo;
    this.nombreEstado = nuevo.getNombre();
}
```

Es lo que se pide en la línea 17 del punto 2.

| Línea | Parte | Qué hace |
|---|---|---|
| 191 | `EstadoPublicacion nuevo` | Recibe el estado al que hay que pasar |
| 191 | `String actorId, String motivo` | Recibe quién lo hace y por qué |
| 192 | `historial.add(...)` | «Agregá un renglón al historial» |
| 192 | `new CambioEstado(...)` | Crea ese renglón |
| 192 | `LocalDateTime.now()` | La fecha y hora de este momento |
| 192 | `estado.getNombre()` | El nombre del estado **anterior** |
| 192 | `nuevo.getNombre()` | El nombre del estado **nuevo** |
| 193 | `this.estado = nuevo;` | Guarda el estado nuevo en el lugar del viejo. **Desde acá la publicación se comporta distinto** |
| 194 | `this.nombreEstado = ...` | Guarda también el nombre como texto, que es lo que va a la base de datos |
| 195 | `}` | Cierra la acción |

El orden importa: primero se anota en el historial (cuando `estado` todavía es el anterior) y recién después se reemplaza.

**Cómo explicárselo al profesor:**

> «`cambiarEstado` es el **único punto** que modifica el estado. Primero registra en el historial el estado anterior, el nuevo, quién lo hizo y por qué; después reemplaza el objeto estado. También guarda el nombre como texto para **persistirlo** en la base.»

#### El recorrido completo

| Caso | Camino |
|---|---|
| Publicar un borrador completo | 1 → 2 → 4 → vuelve al 1 y guarda la fecha |
| Borrador al que le falta un dato | 1 → 2, se corta en la revisión |
| Publicar algo ya publicado | 1 → 3, se corta con error |

### Cómo hablarlo

| En vez de decir | Decí |
|---|---|
| función | método |
| le pasa el pedido | delega |
| la publicación | el contexto |
| da error | lanza una excepción |

### Preguntas probables

- **¿Qué es `this`?** La propia publicación. Se pasa para que el estado pueda cambiarla.
- **¿Qué es `estado`?** Un atributo de tipo `EstadoPublicacion`, la interfaz. El contexto no conoce la clase concreta.
- **¿Qué pasa si ya está publicada?** Responde la clase base, que lanza una excepción, y la fecha no se modifica.
- **¿Qué principio favorece?** Abierto/cerrado: un estado nuevo es una clase nueva. Se apoya en el polimorfismo.

### En una frase para la defensa

> «La publicación no pregunta en qué estado está: le delega la acción al objeto estado, y cada estado decide si la permite.»

### Para practicar

Si alguien intenta publicar una publicación que ya está publicada, ¿qué camino recorre el código y qué pasa?
