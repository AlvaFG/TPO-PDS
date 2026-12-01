# Cómo explicárselo al profesor: todos los guiones

Están en el orden de la presentación. Cada uno corresponde a un punto de código; la explicación completa está en la guía de cada patrón.

---

## State ([guía completa](16-patrones-desde-cero.md))

*State (diapositivas 3 a 6)*

### Punto 1: la publicación pasa el pedido

> «Este es el método `publicar` de `Publicacion`, que en el patrón State es el **contexto**. Recibe quién pide publicar y en qué momento. La publicación no decide si se puede: **delega** en su estado actual, pasándose a sí misma con `this`. Solo si eso sale bien, guarda la fecha de publicación. Así no hay un `if` por cada estado.»

### Punto 2: el borrador sí puede

> «Esta es la implementación de `publicar` en el **estado concreto** borrador. Primero valida que la publicación esté completa y después le pide al contexto que cambie al estado publicada. El estado decide la transición; el contexto la ejecuta.»

### Punto 3: los demás estados no pueden

> «Esta es la **clase base abstracta** de los estados. Por defecto, publicar lanza una **excepción**. Los estados que no redefinen el método heredan este comportamiento, así que cada uno escribe solo lo que permite y no se repite código.»

### Punto 4: el cambio de estado

> «`cambiarEstado` es el **único punto** que modifica el estado. Primero registra en el historial el estado anterior, el nuevo, quién lo hizo y por qué; después reemplaza el objeto estado. También guarda el nombre como texto para **persistirlo** en la base.»

---

## Strategy ([guía completa](17-strategy-desde-cero.md))

*Código del reintegro (diapositivas 9 y 10)*

### Punto 1: la obligación

> «`PoliticaCancelacion` es la **estrategia**. Declara un método **abstracto**: toda política tiene que calcular un reintegro, pero cada una lo resuelve a su manera.»

### Punto 2: la política flexible

> «`PoliticaFlexible` es una **estrategia concreta**. Calcula las horas de anticipación y devuelve el total, la mitad o nada. Los umbrales son atributos, así que se pueden configurar.»

### Punto 3: quién la usa

> «Acá se **usa** la estrategia. Si cancela quien ofrece el servicio, se devuelve todo. Si no, se llama a `calcularReintegro` sobre la interfaz común, sin saber qué política concreta es: eso es **polimorfismo**.»

*Código de la recomendación (diapositiva 12)*

### Punto 1: la obligación

> «El segundo uso de Strategy: la **interfaz** `IEstrategiaRecomendacion` define que cualquier estrategia recibe un perfil y publicaciones candidatas y devuelve las recomendadas.»

### Punto 2: el servicio solo conoce la obligación

> «`RecomendacionService` depende solo de la interfaz. No sabe si ordena por popularidad o por afinidad, y por eso no cambia cuando cambia el criterio.»

### Punto 3: dónde se elige

> «La estrategia concreta se **inyecta** al armar la aplicación. Cambiar el criterio es cambiar esta línea: el principio **abierto/cerrado**.»

---

## Simple Factory ([guía completa](18-simple-factory-desde-cero.md))

*Código: crear el canal (diapositiva 15)*

### Punto 1: la fábrica decide

> «`CanalNotificacionFactory` es la **fábrica**. Según el tipo de canal pedido, crea el objeto concreto y lo devuelve como `ICanalNotificacion`. La decisión de qué clase instanciar queda en un solo lugar.»

### Punto 2: el cliente lo usa

> «Este es el **cliente**. Por cada canal elegido por el usuario pide el objeto a la fábrica y llama a `enviar`. Nunca hace `new` de un canal concreto, así que tiene **bajo acoplamiento**.»

### Código: la otra fábrica (diapositiva 16)

> «Es la misma idea aplicada a los estados: la base guarda un texto y esta fábrica **reconstruye** el objeto estado correspondiente. Si el nombre no existe, lanza una excepción.»

---

## Observer ([guía completa](19-observer-desde-cero.md))

*Código: suscribir y avisar (diapositiva 19)*

### Punto 1: la inscripción

> «Acá se **suscriben** los observadores al arrancar la aplicación. El sujeto los recibe como `IEventoObserver`, así que puede haber cualquier cantidad.»

### Punto 2: avisar a todos

> «`publicar` es la **notificación** del patrón: recorre la lista y llama a `actualizar` en cada observador. El sujeto no sabe qué hace cada uno.»

### Punto 3: un observador reacciona

> «Este es un **observador concreto**. Al enterarse del evento, busca a cada destinatario y le envía la notificación. La lógica de avisos queda separada de la de contrataciones.»

### Código: quién publica (diapositiva 20)

> «El servicio acepta la solicitud dentro de una **transacción** y publica el evento **después** de confirmarla. Si hay un *rollback*, no se avisa algo que no ocurrió.»

---

## Adapter ([guía completa](20-adapter-desde-cero.md))

*Código (diapositiva 23)*

### Punto 1: el Target

> «`ICanalNotificacion` es el **Target**: la interfaz que la aplicación necesita. Está definida por la aplicación, no por el proveedor.»

### Punto 2: el Adaptee

> «`PushClientMock` es el **Adaptee**: simula el SDK del proveedor. Su interfaz es distinta, pide un dispositivo y un texto, y no la podemos modificar.»

### Punto 3: el Adapter

> «`PushAdapter` es el **Adapter**: implementa el Target y contiene al Adaptee. **Traduce** la notificación al formato del proveedor y **delega** el envío. Si cambia el proveedor, cambia solo esta clase.»

---

## Decorator ([guía completa](21-decorator-desde-cero.md))

*Código (diapositiva 26)*

### Punto 1: lo que tienen en común

> «`ICalculoPrecio` es el **componente**. La publicación y los descuentos implementan la misma interfaz, por eso son intercambiables.»

### Punto 2: envolver

> «`PromocionDecorator` es el **decorador abstracto**. Contiene otro `ICalculoPrecio`, le pide su precio y le aplica el ajuste propio. Como además es un `ICalculoPrecio`, se puede volver a envolver.»

### Punto 3: un ajuste concreto

> «Este es un **decorador concreto**: solo define cómo ajusta el precio, descontando un porcentaje sin bajar de cero.»

### Punto 4: armar la cadena

> «`cotizar` arma la **cadena**: parte de la publicación y agrega una capa por cada promoción vigente. Se combinan en tiempo de ejecución, sin una subclase por combinación.»

---

## Composite ([guía completa](22-composite-desde-cero.md))

*Código (diapositiva 29)*

### Punto 1: el comportamiento por defecto

> «`ElementoCatalogo` es el **componente**. Define el comportamiento por defecto: un elemento no aporta identificadores de categoría.»

### Punto 2: la categoría

> «`Categoria` es el **compuesto**. Se agrega a sí misma y delega en sus hijos de forma **recursiva**, sin preguntar si cada uno es categoría o habilidad.»

### Punto 3: la hoja

> «`Habilidad` es la **hoja**: no tiene hijos y responde por sí misma, con una lista que la contiene solo a ella. Cumple la misma interfaz que una categoría.»

### Punto 4: el cliente

> «El **cliente** busca la categoría y hace un solo pedido. No recorre el árbol ni sabe cuántos niveles tiene.»
