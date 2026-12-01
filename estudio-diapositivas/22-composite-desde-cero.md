# Composite desde cero (diapositivas 27 a 29)

Las palabras básicas y los símbolos de los diagramas están en [16-patrones-desde-cero.md](16-patrones-desde-cero.md).

## El problema que resuelve

Tratar **de la misma forma** un elemento suelto y un grupo que contiene otros elementos.

Es como las carpetas de la computadora: una carpeta tiene archivos y otras carpetas, y a todo se le puede pedir lo mismo.

En SkillSwap, una categoría («Tecnología») contiene subcategorías y habilidades.

## Los nombres que hay que saber

| Nombre | Quién es | Qué hace |
|---|---|---|
| **Componente** | `ElementoCatalogo` | Lo común a todos |
| **Compuesto** | `Categoria` | La carpeta: tiene hijos |
| **Hoja** | `Habilidad` | El archivo: no tiene hijos |
| **Cliente** | `BusquedaService` | Quien pregunta |

## Diagrama (diapositiva 28)

- `Categoria` y `Habilidad` **son un tipo de** `ElementoCatalogo` (triángulo).
- `Categoria` **agrupa** elementos (rombo hueco, agregación): `0..*` hijos, y cada elemento está en `0..1` categoría.
- Los hijos son `ElementoCatalogo`: una categoría puede contener otra categoría. Así se forma un **árbol**.
- En cursiva, `contiene` y `listarHabilidades`: cada hija los resuelve a su manera.
- `#recolectarCategoriaIds` es protegido: de uso interno de la familia.

## Código (diapositiva 29)

### Punto 1: el comportamiento por defecto

**Qué hace la función `recolectarCategoriaIds` del componente:** Por defecto no hace nada: un elemento suelto no aporta números de categoría.

`domain/catalogo/ElementoCatalogo.java`, líneas 46-47

```java
protected void recolectarCategoriaIds(List<Long> ids) {
}
```

| Parte | Qué hace |
|---|---|
| `List<Long> ids` | Recibe una lista de números identificadores |
| `{ }` vacío | No hace nada |

Un elemento, por defecto, **no anota nada** en la lista. `Habilidad` no lo cambia.

**Cómo explicárselo al profesor:**

> «`ElementoCatalogo` es el **componente**. Define el comportamiento por defecto: un elemento no aporta identificadores de categoría.»

### Punto 2: la categoría

**Qué hace la función `recolectarCategoriaIds` de la categoría:** Anota su número y les pide lo mismo a todos sus hijos.

`domain/catalogo/Categoria.java`, líneas 65-68

```java
protected void recolectarCategoriaIds(List<Long> ids) {
    ids.add(getId());
    hijos.forEach(hijo -> hijo.recolectarCategoriaIds(ids));
}
```

| Parte | Qué hace |
|---|---|
| `ids.add(getId());` | «Anoto mi número en la lista» |
| `hijos.forEach(hijo -> ...)` | «Y a cada hijo le pido lo mismo» |

Un hijo que es categoría repite el proceso; uno que es habilidad no hace nada. Que una acción se pida a sí misma hacia abajo se llama **recursión**.

**La línea clave:** no pregunta qué es cada hijo.

**Cómo explicárselo al profesor:**

> «`Categoria` es el **compuesto**. Se agrega a sí misma y delega en sus hijos de forma **recursiva**, sin preguntar si cada uno es categoría o habilidad.»

### Punto 3: la hoja

**Qué hace la función `listarHabilidades` de la habilidad:** Devuelve una lista que contiene solo a esa habilidad.

`domain/catalogo/Habilidad.java`, líneas 28-30

```java
public List<Habilidad> listarHabilidades() {
    return List.of(this);
}
```

Cuando se le pide la lista de habilidades, contesta «una lista conmigo adentro». No tiene hijos a quienes preguntar.

Este fragmento muestra cómo responde una hoja, pero **no interviene en la búsqueda por categoría** del ejemplo: esa usa los identificadores de los puntos 1 y 2.

**Cómo explicárselo al profesor:**

> «`Habilidad` es la **hoja**: no tiene hijos y responde por sí misma, con una lista que la contiene solo a ella. Cumple la misma interfaz que una categoría.»

### Punto 4: el cliente

**Qué hace la función `categoriaIds`:** Busca la categoría elegida y devuelve su número junto con los de todas sus subcategorías.

`application/service/BusquedaService.java`, líneas 35-42

```java
private List<Long> categoriaIds(Long categoriaId) {
    if (categoriaId == null) {
        return List.of();
    }
    return catalogoRepository.buscarCategoria(categoriaId)
            .orElseThrow(() -> new RecursoNoEncontradoException(
                    "No existe la categoria " + categoriaId))
            .listarSubcategoriaIds();
}
```

| Parte | Qué hace |
|---|---|
| `Long categoriaId` | El número de la categoría buscada |
| `if (categoriaId == null)` | Si no se eligió ninguna |
| `return List.of();` | Devuelve una lista vacía |
| `buscarCategoria(categoriaId)` | La busca en la base |
| `.orElseThrow(...)` | «Si no está, lanzá un error» |
| `.listarSubcategoriaIds()` | Pide todos los números de ese árbol |

El cliente hace **un solo pedido** y no recorre el árbol.

**Cómo explicárselo al profesor:**

> «El **cliente** busca la categoría y hace un solo pedido. No recorre el árbol ni sabe cuántos niveles tiene.»

## Ejemplo completo

Se busca por «Tecnología»:

```
Tecnología (se anota)
 ├─ Desarrollo backend (se anota)
 │    └─ habilidades (no anotan nada)
 └─ Arquitectura de software (se anota)
      └─ habilidades (no anotan nada)
```

Con esos números, la búsqueda trae también lo publicado en las subcategorías.

## En una frase para la defensa

> «Categorías y habilidades se tratan como el mismo tipo; la categoría resuelve el pedido delegándolo en sus hijos.»

## Preguntas probables

- **¿Qué gana el cliente?** No necesita saber cuántos niveles tiene el árbol.
- **¿Se puede crear un ciclo, una categoría dentro de sí misma?** No: `agregar` lo verifica y lanza un error.

## Para practicar

Si dentro de «Desarrollo backend» se agrega otra subcategoría, ¿hay que cambiar el código de la búsqueda?
