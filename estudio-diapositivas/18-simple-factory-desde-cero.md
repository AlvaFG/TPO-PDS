# Simple Factory desde cero (diapositivas 13 a 16)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Cada usuario elige por dónde quiere recibir avisos: email, push o interno. Si cada parte del programa decidiera sola qué objeto crear, esa decisión quedaría repetida por todos lados.

Simple Factory la **concentra en un solo lugar**: una «fábrica» a la que se le pide un tipo y entrega el objeto correcto.

Es como pedir en un mostrador: decís qué querés y no te importa cómo se arma.

No es de los patrones GoF (el catálogo clásico de 23); conviene decirlo si preguntan.

## Diagrama (diapositiva 14)

| Pieza | Papel |
|---|---|
| `NotificacionObserver` | El cliente: quien necesita avisar |
| `ICanalNotificacionFactory` | La obligación de la fábrica: saber `crear` |
| `CanalNotificacionFactory` | La fábrica concreta |
| `ICanalNotificacion` | El producto en general: saber `enviar` |
| `EmailAdapter`, `PushAdapter`, `CanalInterno` | Los productos concretos |

| Flecha | Significa |
|---|---|
| `NotificacionObserver` — **obtiene canales de** — fábrica | Guarda una referencia a la fábrica |
| Punteada **crea** | Esa clase fabrica la otra |
| Punteada **envia por** | El cliente usa el canal, sin guardarlo |
| Punteada con triángulo hueco | Cumple esa obligación |

El cliente solo toca las dos interfaces (las que empiezan con `I`).

## Código: crear el canal (diapositiva 15)

### Punto 1: la fábrica decide

**Qué hace la función `crear`:** Recibe el tipo de canal pedido y devuelve el objeto que sabe enviar por ese canal.

`infrastructure/adapter/CanalNotificacionFactory.java`, líneas 29-35

```java
public ICanalNotificacion crear(CanalNotificacion canal) {
    return switch (canal) {
        case EMAIL -> new EmailAdapter(emailClient, identidad);
        case PUSH -> new PushAdapter(pushClient);
        case INTERNA -> new CanalInterno(notificacionRepository);
    };
}
```

| Parte | Qué hace |
|---|---|
| `ICanalNotificacion crear(...)` | La acción `crear` devuelve «algún canal» |
| `CanalNotificacion canal` | Recibe qué tipo se pide: EMAIL, PUSH o INTERNA |
| `switch (canal)` | «Según cuál sea…» |
| `case EMAIL ->` | «…si es EMAIL, entonces…» |
| `new EmailAdapter(...)` | Crea ese objeto, dándole lo que necesita para funcionar |
| `return` | Entrega el objeto creado |

Para sumar un canal nuevo se agrega un `case` acá y se escribe la clase nueva.

**Cómo explicárselo al profesor:**

> «`CanalNotificacionFactory` es la **fábrica**. Según el tipo de canal pedido, crea el objeto concreto y lo devuelve como `ICanalNotificacion`. La decisión de qué clase instanciar queda en un solo lugar.»

### Punto 2: el cliente lo usa

**Qué hace este fragmento:** Por cada canal que eligió el usuario, arma el aviso y lo envía.

`application/evento/NotificacionObserver.java`, líneas 34-36

```java
for (CanalNotificacion canal : perfil.getCanales()) {
    Notificacion notificacion = new Notificacion(perfil.getUserId(), canal,
            evento.getTipo(), mensaje, evento.getFecha());
    canalFactory.crear(canal).enviar(notificacion);
```

| Parte | Qué hace |
|---|---|
| `for (... canal : perfil.getCanales())` | «Por cada canal que eligió el usuario, repetí» |
| `new Notificacion(...)` | Arma el aviso: para quién, por dónde, qué pasó, texto y fecha |
| `canalFactory.crear(canal)` | **La línea clave:** pide el objeto a la fábrica |
| `.enviar(notificacion)` | Y al que le den, le pide enviar |

El fragmento termina antes de la `}` que cierra la repetición.

El cliente nunca escribe `new EmailAdapter`: no sabe qué clase le tocó.

**Ejemplo:** Sofía eligió avisos internos y push. La repetición da dos vueltas: una crea un `CanalInterno` y la otra un `PushAdapter`.

**Cómo explicárselo al profesor:**

> «Este es el **cliente**. Por cada canal elegido por el usuario pide el objeto a la fábrica y llama a `enviar`. Nunca hace `new` de un canal concreto, así que tiene **bajo acoplamiento**.»

## Código: la otra fábrica (diapositiva 16)

**Qué hace la función `desdeNombre`:** Recibe el nombre de un estado guardado como texto y devuelve el objeto estado que corresponde.

`domain/estado/publicacion/EstadoPublicacionFactory.java`, líneas 11-23

La base de datos guarda el estado como texto (`"PAUSADA"`). Al leerlo hay que volver a tener el objeto.

```java
public static EstadoPublicacion desdeNombre(String nombre) {
    if (nombre == null || nombre.isBlank()) {
        return new EstadoBorrador();
    }
    return switch (nombre) {
        case EstadoBorrador.NOMBRE -> new EstadoBorrador();
        case EstadoPublicada.NOMBRE -> new EstadoPublicada();
        case EstadoPausada.NOMBRE -> new EstadoPausada();
        case EstadoCerrada.NOMBRE -> new EstadoCerrada();
        case EstadoPublicacionCancelada.NOMBRE -> new EstadoPublicacionCancelada();
        default -> throw new IllegalArgumentException(
                "Estado de publicacion desconocido: " + nombre);
    };
}
```

| Parte | Qué hace |
|---|---|
| `static` | Se puede pedir sin crear primero una fábrica |
| `nombre == null \|\| nombre.isBlank()` | «Si no hay nombre o está vacío» |
| `return new EstadoBorrador()` | En ese caso, es un borrador |
| `EstadoPausada.NOMBRE` | El texto fijo `"PAUSADA"` |
| `default ->` | «Si no es ninguno de los anteriores» |
| `throw` | Lanza un error |
| `+` entre textos | Los pega |

Esta fábrica no figura en el diagrama de la diapositiva 14, que muestra la de canales.

**Cómo explicárselo al profesor:**

> «Es la misma idea aplicada a los estados: la base guarda un texto y esta fábrica **reconstruye** el objeto estado correspondiente. Si el nombre no existe, lanza una excepción.»

## En una frase para la defensa

> «La decisión de qué clase crear está en un solo lugar; quien usa el objeto solo conoce la interfaz.»

## Preguntas probables

- **¿Dónde queda el `switch`, no era algo a evitar?** Está **una sola vez**, dentro de la fábrica, y solo para crear.
- **¿Diferencia con Factory Method o Abstract Factory?** En Simple Factory una sola clase decide con una condición. En Factory Method deciden las subclases; Abstract Factory crea familias de objetos relacionados.

## Para practicar

Si se quisiera agregar avisos por SMS, ¿qué se escribe y qué no se toca?
