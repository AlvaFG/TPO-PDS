# Strategy desde cero (diapositivas 7 a 12)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Hay **varias formas de calcular lo mismo** y se quiere poder cambiarlas o agregar otras sin tocar a quien las usa.

En SkillSwap, cuando se cancela una contratación ya pagada, cuánto se devuelve depende de la política que eligió quien publicó. En lugar de preguntar «si es flexible… si es estricta…», **cada política es una clase** que sabe hacer su cuenta.

Pensá en las formas de ir a un lugar: en auto, en bici o caminando. El destino es el mismo; cambia la manera.

SkillSwap lo usa dos veces: para el **reintegro** y para la **recomendación**.

## Diagrama de la cancelación (diapositiva 8)

| Pieza | Papel |
|---|---|
| `Publicacion` | Tiene una política (`politicaCancelacion`) |
| `PoliticaCancelacion` | La estrategia en general. Está en *cursiva*: es abstracta |
| `PoliticaFlexible`, `PoliticaEstricta` | Las estrategias concretas |

- La línea **aplica** dice: cada publicación tiene exactamente `1` política, y una política puede usarse en muchas (`0..*`).
- El triángulo apunta a `PoliticaCancelacion`: las dos de abajo **son un tipo de** política.
- `calcularReintegro` en cursiva en la de arriba: **no está resuelto ahí**, cada hija lo escribe.
- `#` en `horasDeAnticipacion` significa **protegido**: lo usan la clase y sus hijas.

## Código del reintegro (diapositivas 9 y 10)

### Punto 1: la obligación

**Qué hace la función `calcularReintegro` (declaración):** Obliga a toda política a saber calcular cuánto se devuelve. No hace la cuenta.

`domain/politica/PoliticaCancelacion.java`, línea 40

```java
public abstract SkillCoins calcularReintegro(SkillCoins pagado,
        LocalDateTime inicio, LocalDateTime cancelacion);
```

| Parte | Qué hace |
|---|---|
| `public` | Cualquiera puede pedirlo |
| `abstract` | «Acá no digo cómo; cada hija lo tiene que escribir» |
| `SkillCoins` (primero) | Lo que devuelve: una cantidad de monedas |
| `calcularReintegro` | Nombre de la acción |
| `SkillCoins pagado` | Recibe cuánto se pagó |
| `LocalDateTime inicio` | Cuándo empieza la sesión |
| `LocalDateTime cancelacion` | Cuándo se cancela |
| `;` en lugar de `{ }` | No tiene cuerpo: no hay pasos escritos |

**Cómo explicárselo al profesor:**

> «`PoliticaCancelacion` es la **estrategia**. Declara un método **abstracto**: toda política tiene que calcular un reintegro, pero cada una lo resuelve a su manera.»

### Punto 2: la política flexible

**Qué hace la función `calcularReintegro` de la política flexible:** Calcula cuánto devolver según las horas que faltan: todo, la mitad o nada.

`domain/politica/PoliticaFlexible.java`, líneas 34-43

```java
public SkillCoins calcularReintegro(SkillCoins pagado, LocalDateTime inicio,
        LocalDateTime cancelacion) {
    long horas = horasDeAnticipacion(inicio, cancelacion);
    if (horas >= horasReintegroTotal) {
        return pagado;
    }
    if (horas >= horasReintegroParcial) {
        return pagado.porcentaje(50);
    }
    return SkillCoins.CERO;
}
```

| Parte | Qué hace |
|---|---|
| `long horas = ...` | Crea un casillero de número entero llamado `horas` y guarda el resultado |
| `horasDeAnticipacion(...)` | Cuántas horas faltan entre la cancelación y el inicio |
| `if (condición) { }` | «Si pasa esto, hacé lo de adentro» |
| `>=` | Mayor o igual |
| `return` | «Contestá esto y terminá» |
| `pagado.porcentaje(50)` | El 50 % de lo pagado |
| `SkillCoins.CERO` | Cero monedas |

Por defecto `horasReintegroTotal` es 24 y `horasReintegroParcial` es 2:

| Anticipación | Se devuelve |
|---|---|
| 24 horas o más | Todo |
| Entre 2 y 24 horas | La mitad |
| Menos de 2 horas | Nada |

`PoliticaEstricta` hace la misma pregunta con otra regla: la mitad si faltan 72 horas o más, y si no, nada. No aparece en el código de la presentación, solo en el diagrama.

**Cómo explicárselo al profesor:**

> «`PoliticaFlexible` es una **estrategia concreta**. Calcula las horas de anticipación y devuelve el total, la mitad o nada. Los umbrales son atributos, así que se pueden configurar.»

### Punto 3: quién la usa

**Qué hace la función `calcularReintegro` de la contratación confirmada:** Decide quién define el reintegro: si cancela quien ofrece el servicio o no hay política, devuelve todo; si no, le pide la cuenta a la política.

`domain/estado/contratacion/EstadoConfirmada.java`, líneas 56-62

```java
private SkillCoins calcularReintegro(Contratacion c, String actorId,
        LocalDateTime ahora) {
    PoliticaCancelacion politica = c.getPublicacion().getPoliticaCancelacion();
    if (c.esProveedor(actorId) || politica == null) {
        return c.getPrecioAcordado();
    }
    return politica.calcularReintegro(c.getPrecioAcordado(), c.getFranja().getInicio(), ahora);
}
```

| Parte | Qué hace |
|---|---|
| `private` | Solo lo usa esta clase |
| `c` | La contratación que se cancela |
| `c.getPublicacion().getPoliticaCancelacion()` | «Dame tu publicación, y de ella su política» |
| `PoliticaCancelacion politica` | El casillero admite **cualquier** política |
| `c.esProveedor(actorId)` | ¿Quien cancela es quien ofrece el servicio? |
| `\|\|` | «O» |
| `== null` | «No hay ninguna» (`==` compara, `=` guarda) |
| `politica.calcularReintegro(...)` | **La línea clave:** pide la cuenta sin saber cuál política es |

Si cancela quien ofrece el servicio, o no hay política, se devuelve todo. Si no, decide la política.

Este código está en un estado de la contratación (`EstadoConfirmada`): solo en ese momento hay algo pagado para devolver.

**Cómo explicárselo al profesor:**

> «Acá se **usa** la estrategia. Si cancela quien ofrece el servicio, se devuelve todo. Si no, se llama a `calcularReintegro` sobre la interfaz común, sin saber qué política concreta es: eso es **polimorfismo**.»

## Diagrama de la recomendación (diapositiva 11)

| Pieza | Papel |
|---|---|
| `RecomendacionService` | Quien usa la estrategia |
| `IEstrategiaRecomendacion` | La obligación: saber `recomendar` |
| `AfinidadPorHabilidades` | Ordena según las habilidades que coinciden |
| `PopularidadReciente` | Ordena según las contrataciones de los últimos días |

La línea punteada con triángulo significa «cumple esta obligación». La `I` inicial indica que es una interfaz.

## Código de la recomendación (diapositiva 12)

### Punto 1: la obligación

**Qué hace la función `recomendar` (declaración):** Obliga a toda estrategia a devolver una lista de publicaciones recomendadas para un perfil.

`application/recomendacion/IEstrategiaRecomendacion.java`

```java
public interface IEstrategiaRecomendacion {
    List<Publicacion> recomendar(Perfil perfil, List<Publicacion> candidatas);
}
```

- `interface`: lista de obligaciones.
- `List<Publicacion>`: una lista de publicaciones.
- Se lee: «te doy un perfil y unas candidatas; devolveme una lista de recomendadas».

**Cómo explicárselo al profesor:**

> «El segundo uso de Strategy: la **interfaz** `IEstrategiaRecomendacion` define que cualquier estrategia recibe un perfil y publicaciones candidatas y devuelve las recomendadas.»

### Punto 2: el servicio solo conoce la obligación

**Qué hace esta línea:** Pide las recomendadas a la estrategia, las divide en páginas y las prepara para mostrarlas.

`application/service/RecomendacionService.java`, línea 39

```java
return Pagina.de(estrategia.recomendar(perfil, candidatas), pagina, tamanio)
        .map(PublicacionDto::desde);
```

- `estrategia.recomendar(...)`: **la línea clave**, no sabe cuál de las dos es.
- `Pagina.de(..., pagina, tamanio)`: corta el resultado en páginas.
- `.map(PublicacionDto::desde)`: convierte cada publicación al formato que se muestra en pantalla.

**Cómo explicárselo al profesor:**

> «`RecomendacionService` depende solo de la interfaz. No sabe si ordena por popularidad o por afinidad, y por eso no cambia cuando cambia el criterio.»

### Punto 3: dónde se elige

**Qué hace la función `crear`:** Arma la aplicación eligiendo la recomendación por popularidad reciente.

`ConfiguracionApp.java`, líneas 58-60

```java
public static UiControllers crear(Puertos p) {
    return crear(p, new PopularidadReciente(p.contrataciones(), p.reloj()));
}
```

- `new PopularidadReciente(...)`: acá se elige la estrategia, al armar la aplicación.
- Para cambiar a la otra se modifica **esta línea**; `RecomendacionService` no se toca.

**Cómo explicárselo al profesor:**

> «La estrategia concreta se **inyecta** al armar la aplicación. Cambiar el criterio es cambiar esta línea: el principio **abierto/cerrado**.»

## En una frase para la defensa

> «Quien usa el cálculo solo conoce la estrategia en general; cada variante está en su propia clase y se puede agregar otra sin modificar a quien la usa.»

## Preguntas probables

- **¿En qué se diferencia de State?** Se parecen en el dibujo. En State el objeto **cambia solo** de estado según lo que pasa; en Strategy la variante **se elige desde afuera**.
- **¿Qué principio favorece?** OCP: abierto a agregar, cerrado a modificar.

## Para practicar

Si se cancela con 10 horas de anticipación y la política es flexible, ¿cuánto se devuelve? ¿Y si es estricta?
