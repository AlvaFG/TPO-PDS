# Adapter desde cero (diapositivas 21 a 23)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Un proveedor externo se usa de una manera distinta de la que la aplicación necesita, y **no se puede modificar**.

Es el adaptador de enchufe: no cambiás la pared ni tu cargador; ponés una pieza en el medio.

La aplicación quiere decir `enviar(notificacion)`. El proveedor de push solo entiende `push(dispositivo, texto)`.

## Los tres nombres que hay que saber

| Nombre | Quién es | Qué hace |
|---|---|---|
| **Target** | `ICanalNotificacion` | Lo que la aplicación quiere usar |
| **Adaptee** | `PushClientMock` | El proveedor, que no se toca |
| **Adapter** | `PushAdapter` | El traductor del medio |

## Diagrama (diapositiva 22)

- `NotificacionObserver` — **envia por** (punteada) → `ICanalNotificacion`: el cliente usa solo el Target.
- `PushAdapter` — punteada con triángulo hueco → `ICanalNotificacion`: **cumple** el Target.
- `PushAdapter` — **traduce a** → `PushClientMock`: guarda al proveedor y le delega.
- En `PushClientMock`, `OK` aparece subrayado: es un valor fijo de la clase.

No hay ninguna línea entre el cliente y el proveedor. Esa es la idea.

## Código (diapositiva 23)

### Punto 1: el Target

**Qué hace la función `enviar` (declaración):** Define lo que la aplicación le pide a cualquier canal: enviar una notificación.

`application/port/ICanalNotificacion.java`, líneas 8-11

```java
public interface ICanalNotificacion {
    void enviar(Notificacion notificacion);
}
```

«Todo canal tiene que saber enviar una notificación». No dice cómo.

**Cómo explicárselo al profesor:**

> «`ICanalNotificacion` es el **Target**: la interfaz que la aplicación necesita. Está definida por la aplicación, no por el proveedor.»

### Punto 2: el Adaptee

**Qué hace la función `push`:** Es la del proveedor simulado: recibe un dispositivo y un texto, registra el envío y responde que salió bien.

`infrastructure/adapter/PushClientMock.java`, líneas 20-24

```java
public int push(String deviceId, String payload) {
    enviados.add(new Push(deviceId, payload));
    System.out.println("[push] " + deviceId + " | " + payload);
    return OK;
}
```

| Parte | Qué hace |
|---|---|
| `public int` | Devuelve un número |
| `String deviceId, String payload` | Pide un dispositivo y un texto, **no** una notificación |
| `enviados.add(...)` | Anota el envío en una lista |
| `System.out.println(...)` | Escribe en la consola |
| `return OK` | Contesta que salió bien (200) |

Es **simulado** (*Mock*): no usa internet. Representa a un proveedor real.

**Cómo explicárselo al profesor:**

> «`PushClientMock` es el **Adaptee**: simula el SDK del proveedor. Su interfaz es distinta, pide un dispositivo y un texto, y no la podemos modificar.»

### Punto 3: el Adapter

**Qué hace la función `enviar` del adaptador:** Convierte la notificación al formato del proveedor, la envía con `push` y controla la respuesta.

`infrastructure/adapter/PushAdapter.java`, líneas 19-27

```java
public void enviar(Notificacion notificacion) {
    String payload = "{\"evento\":\"" + notificacion.getTipoEvento() + "\",\"mensaje\":\""
            + notificacion.getMensaje().replace("\"", "'") + "\"}";
    int estado = cliente.push("device-" + notificacion.getDestinatarioId(), payload);
    if (estado != PushClientMock.OK) {
        throw new IllegalStateException("El proveedor de push respondio " + estado);
    }
}
```

| Parte | Qué hace |
|---|---|
| `public void enviar(...)` | Cumple el Target: se ofrece como la aplicación lo espera |
| `String payload = ...` | Convierte la notificación en el texto que quiere el proveedor |
| `\"` | Una comilla que va **dentro** del texto |
| `.replace("\"", "'")` | Cambia las comillas del mensaje para no romper ese formato |
| `cliente.push("device-" + ..., payload)` | **La línea clave:** llama al proveedor en su idioma |
| `int estado = ...` | Guarda la respuesta |
| `!=` | «Distinto de» |
| `throw` | Si no salió bien, lanza un error |

El Adapter hace dos cosas: **traduce** los datos y **delega** el envío.

**Ejemplo:** cuando a Sofía le toca un push, en la consola se ve `[push] device-user-sofia`.

**Cómo explicárselo al profesor:**

> «`PushAdapter` es el **Adapter**: implementa el Target y contiene al Adaptee. **Traduce** la notificación al formato del proveedor y **delega** el envío. Si cambia el proveedor, cambia solo esta clase.»

## En una frase para la defensa

> «El Adapter implementa la interfaz que la aplicación necesita y delega en el proveedor, que no se modifica.»

## Preguntas probables

- **¿Qué pasa si cambia el proveedor?** Se escribe otro adapter; el resto no se toca.
- **¿Hay otros adapters?** `EmailAdapter` (aparece en el diagrama de Simple Factory) e `IdentidadAdapter`, que se menciona en la portada y no se muestra en las diapositivas.

## Para practicar

¿Por qué no se modifica `PushClientMock` para que reciba directamente una notificación?
