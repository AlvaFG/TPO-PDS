# Observer desde cero (diapositivas 17 a 20)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Cuando pasa algo, **varios interesados tienen que reaccionar**, sin que quien lo genera tenga que conocerlos.

Es como suscribirse a un canal: quien publica avisa a la lista; no necesita saber quién es cada persona.

En SkillSwap: se acepta una solicitud, se publica el aviso y reaccionan los observadores.

## Diagrama (diapositiva 18)

| Pieza | Papel |
|---|---|
| `ContratacionService` | Quien publica los hechos |
| `IPublicadorEventos` | La obligación del sujeto: `suscribir`, `desuscribir`, `publicar` |
| `PublicadorEventos` | El sujeto: guarda la lista y avisa |
| `IEventoObserver` | La obligación del observador: `actualizar` |
| `NotificacionObserver` | Manda los avisos |
| `ReputacionObserver` | Recalcula la reputación |

- El **rombo hueco** junto a `PublicadorEventos` es una **agregación**: «tiene una lista de», y los observadores existen por su cuenta.
- `1` y `0..*`: un publicador tiene de cero a muchos observadores.
- El sujeto apunta a `IEventoObserver`, nunca a los dos concretos. Por eso se pueden sumar otros sin tocarlo.

## Código: suscribir y avisar (diapositiva 19)

### Punto 1: la inscripción

**Qué hace este fragmento:** Crea el publicador de eventos y anota en su lista a los dos observadores.

`ConfiguracionApp.java`, líneas 63-65

```java
PublicadorEventos eventos = new PublicadorEventos();
eventos.suscribir(new NotificacionObserver(p.perfiles(), p.canales()));
eventos.suscribir(new ReputacionObserver(p.perfiles(), p.calificaciones()));
```

| Parte | Qué hace |
|---|---|
| `new PublicadorEventos()` | Crea el publicador, con la lista vacía |
| `eventos.suscribir(...)` | «Anotá a este en tu lista» |
| `new NotificacionObserver(...)` | Crea el observador y le da lo que necesita |

Ocurre una vez, cuando arranca la aplicación.

**Cómo explicárselo al profesor:**

> «Acá se **suscriben** los observadores al arrancar la aplicación. El sujeto los recibe como `IEventoObserver`, así que puede haber cualquier cantidad.»

### Punto 2: avisar a todos

**Qué hace la función `publicar`:** Avisa lo que pasó a todos los observadores anotados, uno por uno.

`application/evento/PublicadorEventos.java`, línea 25

```java
observers.forEach(observer -> observer.actualizar(evento));
```

| Parte | Qué hace |
|---|---|
| `observers` | La lista de suscriptos |
| `forEach` | «Por cada uno…» |
| `observer ->` | «…llamalo `observer` y hacé esto:» |
| `observer.actualizar(evento)` | «Enterate de lo que pasó» |

**La línea clave:** el publicador no sabe quiénes son ni qué hacen.

**Cómo explicárselo al profesor:**

> «`publicar` es la **notificación** del patrón: recorre la lista y llama a `actualizar` en cada observador. El sujeto no sabe qué hace cada uno.»

### Punto 3: un observador reacciona

**Qué hace la función `actualizar` del observador de avisos:** Busca a cada persona que debe enterarse y le manda la notificación.

`application/evento/NotificacionObserver.java`, líneas 25-29

```java
public void actualizar(EventoContratacion evento) {
    for (String destinatario : evento.destinatarios()) {
        perfilRepository.buscarPorUserId(destinatario)
                .ifPresent(perfil -> notificar(perfil, evento));
    }
}
```

| Parte | Qué hace |
|---|---|
| `EventoContratacion evento` | Qué pasó, con sus datos |
| `for (... : evento.destinatarios())` | «Por cada persona a la que hay que avisar» |
| `perfilRepository.buscarPorUserId(...)` | Busca su perfil en la base |
| `.ifPresent(...)` | «Solo si existe» |
| `notificar(perfil, evento)` | Arma y envía el aviso (ahí se usa la fábrica del patrón anterior) |

El otro observador, `ReputacionObserver`, recibe el mismo evento pero solo actúa cuando el hecho es una calificación registrada.

**Cómo explicárselo al profesor:**

> «Este es un **observador concreto**. Al enterarse del evento, busca a cada destinatario y le envía la notificación. La lógica de avisos queda separada de la de contrataciones.»

## Código: quién publica (diapositiva 20)

**Qué hace este fragmento:** Acepta la solicitud, guarda los cambios y recién después avisa que fue aceptada.

`application/service/ContratacionService.java`, líneas 76-82

```java
Contratacion contratacion = transacciones.ejecutar(() -> {
    Contratacion c = delProveedor(userId, contratacionId);
    c.aceptar(userId);
    publicacionRepository.guardar(c.getPublicacion());
    return contratacionRepository.guardar(c);
});
eventos.publicar(EventoContratacion.de(contratacion, TipoEvento.SOLICITUD_ACEPTADA));
```

| Parte | Qué hace |
|---|---|
| `transacciones.ejecutar(() -> { ... })` | «Hacé todo lo de adentro junto: o sale todo, o no se guarda nada» |
| `delProveedor(...)` | Busca la contratación y verifica que sea de quien acepta |
| `c.aceptar(userId)` | Acepta la solicitud |
| `...guardar(...)` | Guarda los cambios |
| `eventos.publicar(...)` | **La línea clave:** avisa que se aceptó |

El aviso está **después** de guardar. Si algo falla antes (*rollback*, deshacer), no se avisa de algo que no pasó.

**Cómo explicárselo al profesor:**

> «El servicio acepta la solicitud dentro de una **transacción** y publica el evento **después** de confirmarla. Si hay un *rollback*, no se avisa algo que no ocurrió.»

## El recorrido completo

```
Se acepta la solicitud → se guarda → eventos.publicar
        → NotificacionObserver: avisa a Sofía
        → ReputacionObserver: no es una calificación, no hace nada
```

## En una frase para la defensa

> «Quien genera el hecho solo lo publica; los observadores suscriptos reaccionan, y se pueden agregar otros sin modificar al sujeto.»

## Preguntas probables

- **¿Qué ventaja tiene?** `ContratacionService` no sabe nada de emails ni de reputación: bajo acoplamiento.
- **¿Qué principio favorece?** OCP: un interesado nuevo es una clase nueva.

## Para practicar

Si se quisiera registrar cada hecho en un archivo, ¿qué clase se escribe y qué línea se agrega?
