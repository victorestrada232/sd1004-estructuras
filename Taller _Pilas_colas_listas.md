# Taller - Pilas, colas y listas alzadas

SD1004 - Estructuras de Datos - Institución Universitaria Pascual Bravo - Docente: Juan Duque - Semestre 2026 - II

Estudiante: Víctor Manuel Estrada Varela

## Parte 1 - Reconocer la estructura adecuada.

| # | situación | Estructura | Por qué |
| --- | --- | --- | --- |
| 1 | Deshacer la última acción en un editor | **pila** | Porque lo último que se guardo es lo primero que sale. La última acción queda encima y es la primera que se deshace. |
| 2 | Fila de atención por orden de llegada | **Cola** | Porque quien llega primero se atiende primero. Se entra por el final y se sale por el frente. |
| 3 | Canciones que vuelven a la primera al terminar | **Lista circular** | Porque la última canción está conectada con la primera, así que al llegar al final se sigue sola al comienzo. |
| 4 | Recorrer en un solo sentido y agregar mucho al comienzo | **Lista simple** | Porque agrega al comienzo es rápido, solo se crea el nodo y se pone como nuevo inicio. y dado que el recorrido es en un solo sentido, no hace falta el enlace hacía atrás. |
| 5 | Ir a la canción siguiente y a la anterior | **Lista doble** | Porque cada canción sabe cuál es la siguiente, y cuál la anterior, así que se puede avanzzar o retroceder desde cualquiera. |

## Parte 2 — Pilas (LIFO)

### 2.1 Sigue las operaciones

Dibujo la pila de abajo hacia arriba; el elemento marcado con ← tope es el de arriba.

| Operación | Pila (fondo → tope) | Resultado |
| --- | --- | --- |
| push(4) | \[ 4 \] | — |
| push(9) | \[ 4, 9 \] | — |
| push(2) | \[ 4, 9, 2 \] | — |
| pop() | \[ 4, 9 \] | devuelve **2** |
| push(7) | \[ 4, 9, 7 \] | — |
| peek() | \[ 4, 9, 7 \] | devuelve **7** (no lo saca) |
| pop() | \[ 4, 9 \] | devuelve **7** |
| pop() | \[ 4 \] | devuelve **9** |

Estado final:

```text
|  4  |  ← tope
+-----+
 fondo
```

Queda un solo elemento, el **4**, y por eso él mismo es el tope.

### 2.2 Casos límite

1. **pop() con la pila vacía:** no hay nada que sacar. Lo más ordenado es revisar primero si está vacía y, si lo está, avisar con un mensaje como "la pila está vacía" en lugar de intentar sacar algo que no existe.
2. **peek() con la pila vacía:** tampoco hay tope que mirar. Puede devolver un valor especial (por ejemplo `nulo`) o un aviso de que está vacía, siempre que quien la use sepa qué significa.
3. **Pseudocódigo de deshacer:**

```text
función deshacer(pila):
    si pila está vacía:
        mostrar "No hay acciones para deshacer"
        devolver nulo
    accion ← pop(pila)
    devolver accion
```

### 2.3 Aplicación: deshacer acciones

Las acciones se guardan en el orden en que se hacen, así que la última queda arriba.

```text
Antes            Tras 1er deshacer   Tras 2do deshacer
| pegar  | ←tope
| borrar |       | borrar | ←tope
|escribir|       |escribir|          |escribir| ←tope
```

- El primer deshacer quita **pegar**.
- El segundo deshacer quita **borrar**.
- Queda solo **escribir**.

Se deshace primero `pegar` porque fue lo último que hizo el usuario. Una pila funciona igual: lo último que entra es lo primero que sale, que es justo como uno espera que funcione el botón de deshacer.

## Parte 3 — Colas (FIFO)

### 3.1 Simula la fila de atención

La persona de la izquierda es el **frente** (la siguiente en ser atendida) y la de la derecha es el **final** (la última que llegó).

| Operación | Cola (frente → final) | Atendido |
| --- | --- | --- |
| encolar("Ana") | \[ Ana \] | — |
| encolar("Luis") | \[ Ana, Luis \] | — |
| encolar("Sol") | \[ Ana, Luis, Sol \] | — |
| desencolar() | \[ Luis, Sol \] | **Ana** |
| encolar("Mia") | \[ Luis, Sol, Mia \] | — |
| desencolar() | \[ Sol, Mia \] | **Luis** |
| encolar("Teo") | \[ Sol, Mia, Teo \] | — |

Estado final:

```text
frente → [ Sol ] → [ Mia ] → [ Teo ] ← final
```

Quedan esperando **Sol, Mia y Teo**, en ese orden. Sol será la siguiente en ser atendida.

### 3.2 Operaciones y casos límite

1. **Pseudocódigo de atender:**

```text
función atender(cola):
    si cola está vacía:
        mostrar "No hay nadie en la fila"
        devolver nulo
    persona ← desencolar(cola)
    devolver persona
```

2. **Desencolar una cola vacía:** no hay nadie a quien atender. Antes de sacar a alguien reviso si la cola está vacía; si lo está, muestro un aviso y no hago nada más, como en el pseudocódigo anterior.
3. **Agregar al frente no sirve para una fila FIFO:** si la persona que llega se pone en el frente y se sigue atendiendo desde el frente, el último en llegar sería el primero en ser atendido. Eso es como una pila, no como una fila. Sería como si alguien llegara al banco y se pusiera de primero delante de todos. Si además se cambiara la salida al final, el orden volvería a ser justo, pero los nombres "frente" y "final" quedarían al revés y la cola ya no se entendería.

## Parte 4 — Listas enlazadas simples

### 4.1 Construye y modifica una lista

Cada caja es un nodo y la flecha es su enlace `siguiente`. `cabeza` señala el primer nodo.

```text
1. Insertar 18 al final:
   cabeza → [18] → nulo

2. Insertar 7 al comienzo:
   cabeza → [7] → [18] → nulo

3. Insertar 24 al final:
   cabeza → [7] → [18] → [24] → nulo

4. Insertar 13 después del 7:
   cabeza → [7] → [13] → [18] → [24] → nulo

5. Eliminar el 18:
   cabeza → [7] → [13] → [24] → nulo
```

En el paso 4, el 13 pasa a apuntar al 18 y después el 7 pasa a apuntar al 13. En el paso 5, el 13 deja de apuntar al 18 y apunta directamente al 24, así el 18 queda fuera de la lista. Al final, el último nodo (24) apunta a `nulo`.

### 4.2 Diseña operaciones

**Recorrer e imprimir:**

```text
función imprimir(lista):
    actual ← lista.cabeza
    mientras actual ≠ nulo:
        mostrar actual.dato
        actual ← actual.siguiente
```

**Buscar un valor:**

```text
función buscar(lista, valor):
    actual ← lista.cabeza
    mientras actual ≠ nulo:
        si actual.dato = valor:
            devolver verdadero
        actual ← actual.siguiente
    devolver falso
```

**Insertar al comienzo:**

```text
función insertarAlComienzo(lista, valor):
    nuevo ← crear nodo con dato = valor
    nuevo.siguiente ← lista.cabeza
    lista.cabeza ← nuevo
```

El orden importa: primero el nodo nuevo apunta a la cabeza vieja y después se cambia la cabeza. Si se hiciera al revés, se perdería el resto de la lista.

### 4.3 Comprueba los bordes

- **Lista vacía:** la cabeza es `nulo`. El nodo nuevo queda apuntando a `nulo` y se vuelve la cabeza. Resultado: `cabeza → [nuevo] → nulo`. Funciona sin necesidad de un caso especial.
- **Lista con uno o más nodos:** el nodo nuevo apunta al que antes era el primero y luego se vuelve la cabeza. Los demás nodos no se tocan.

**Eliminar el primer nodo:** solo hay que cambiar una referencia, la `cabeza`, para que apunte al segundo nodo.

```text
Antes:    cabeza → [7] → [13] → [24] → nulo

Después:  cabeza → [13] → [24] → nulo
          ([7] queda suelto y ya no hace parte de la lista)
```

En pseudocódigo: `si cabeza ≠ nulo entonces cabeza ← cabeza.siguiente`. Si la lista tenía un solo nodo, la cabeza queda en `nulo` y la lista queda vacía.

## Parte 5 — Listas circulares

### 5.1 Reproduce un recorrido circular

**1. Lista circular inicial.** El último nodo (P3) vuelve a apuntar al primero (P1); no hay `nulo`.

```text
inicio → [P1] → [P2] → [P3]
          ↑                 |
          +-----------------+
```

**2. Primeros siete turnos.** Cada proceso usa un turno y se pasa al siguiente. P2 termina en su segundo turno (el turno 5), así que se retira y desde ahí solo quedan P1 y P3.

| Turno | Recibe el turno | Siguiente | Nota |
| --- | --- | --- | --- |
| 1 | P1 | P2 |  |
| 2 | P2 | P3 | Primer turno de P2 |
| 3 | P3 | P1 | Se cierra la primera vuelta |
| 4 | P1 | P2 |  |
| 5 | P2 | P3 | Segundo turno de P2: termina y se retira |
| 6 | P3 | P1 |  |
| 7 | P1 | P3 | Ya no pasa por P2 |

**3. Lista después de retirar P2.** P1 ahora apunta directamente a P3, y P3 sigue apuntando a P1, así que el círculo se mantiene.

```text
inicio → [P1] → [P3]
          ↑        |
          +--------+
```

Verificación: el último nodo (P3) sigue apuntando al primero (P1). ✔

**4. Condición para detener el recorrido.** Como nunca se llega a `nulo`, me detengo cuando vuelvo al nodo donde empecé:

```text
función recorrer(lista):
    si lista.inicio = nulo: terminar
    actual ← lista.inicio
    repetir:
        mostrar actual.dato
        actual ← actual.siguiente
    hasta que actual = lista.inicio
```

Uso "repetir … hasta" para que el primer nodo se procese antes de revisar la condición; si revisara al comienzo, el recorrido terminaría sin hacer nada porque ya estoy en el inicio.

### 5.2 Casos especiales al eliminar

Supongo que la lista guarda una referencia `inicio` al primer nodo.

1. **Lista vacía:** no hay nada que eliminar ni enlaces que cambiar. Solo se avisa que está vacía.
2. **Un solo nodo:** ese nodo se apunta a sí mismo. Al eliminarlo, `inicio` pasa a ser `nulo` y la lista queda vacía.
3. **Eliminar el primero (con dos o más nodos):** el último nodo debe apuntar ahora al segundo, e `inicio` también pasa al segundo. Si no se arregla el enlace del último, el círculo quedaría apuntando a un nodo que ya no existe en la lista.
4. **Eliminar el último:** el penúltimo nodo debe apuntar ahora al primero. Para encontrar el penúltimo hay que recorrer la lista desde `inicio`.

```text
Un nodo:
  Antes:   inicio → [A] ─┐      Después:  inicio → nulo
                   ↑   │
                   └───┘

Dos o más nodos (eliminar el primero, A):
  Antes:   inicio → [A] → [B] → [C] → (vuelve a A)
  Después: inicio → [B] → [C] → (vuelve a B)
           Cambian: inicio y el enlace de C
```

## Parte 6 — Listas doblemente enlazadas

### 6.1 Recorrido en ambos sentidos

**1. Nodos con sus dos enlaces.** Cada nodo se dibuja como `[anterior | dato | siguiente]`.

```text
cabeza                                                         cola
  ↓                                                              ↓
[nulo | Lunes | →] ⇄ [← | Martes | →] ⇄ [← | Miércoles | →] ⇄ [← | Jueves | nulo]
```

- Lunes: anterior = nulo, siguiente = Martes
- Martes: anterior = Lunes, siguiente = Miércoles
- Miércoles: anterior = Martes, siguiente = Jueves
- Jueves: anterior = Miércoles, siguiente = nulo

**2. Del comienzo al final** (siguiendo `siguiente` desde la cabeza): Lunes → Martes → Miércoles → Jueves.

**3. Del final al comienzo** (siguiendo `anterior` desde la cola): Jueves → Miércoles → Martes → Lunes.

### 6.2 Inserta y elimina

**1. Insertar Domingo antes de Lunes.**

```text
cabeza → nulo ← [Domingo] ⇄ [Lunes] ⇄ [Martes] ⇄ [Miércoles] ⇄ [Jueves] → nulo
```

Cambios: Domingo.anterior = nulo, Domingo.siguiente = Lunes, Lunes.anterior = Domingo y la cabeza pasa a ser Domingo.

**2. Insertar Viernes después de Jueves.**

```text
nulo ← [Domingo] ⇄ [Lunes] ⇄ [Martes] ⇄ [Miércoles] ⇄ [Jueves] ⇄ [Viernes] → nulo ← cola
```

Cambios: Jueves.siguiente = Viernes, Viernes.anterior = Jueves, Viernes.siguiente = nulo y la cola pasa a ser Viernes.

**3. Eliminar Miércoles.**

```text
Antes:   ... [Martes] ⇄ [Miércoles] ⇄ [Jueves] ...
Después: ... [Martes] ⇄ [Jueves] ...

Resultado:
nulo ← [Domingo] ⇄ [Lunes] ⇄ [Martes] ⇄ [Jueves] ⇄ [Viernes] → nulo
```

Referencias que cambian en los vecinos:

- **Martes.siguiente** apuntaba a Miércoles; ahora apunta a **Jueves**.
- **Jueves.anterior** apuntaba a Miércoles; ahora apunta a **Martes**.

Con esos dos cambios nadie apunta a Miércoles y queda fuera de la lista.

### 6.3 Compara los enlaces

La ventaja de la lista doble es que se puede ir hacia atrás: en el ejercicio 6.1 recorrí de Jueves a Lunes solo siguiendo el enlace `anterior`, algo que en una lista simple obligaría a empezar otra vez desde la cabeza cada vez. El costo es que cada nodo guarda un enlace más, así que ocupa más memoria, y al insertar o eliminar hay que actualizar el doble de enlaces (como se vio al quitar Miércoles, donde cambiaron Martes y Jueves).

## Parte 7 — Análisis y elección

**O(1)** significa que la operación tarda lo mismo sin importar cuántos elementos haya. **O(n)** significa que puede tener que pasar por todos los elementos, así que tarda más entre más grande sea la estructura.

| Estructura y representación | Operación | Complejidad | Justificación breve |
| --- | --- | --- | --- |
| Pila enlazada con referencia al tope | Insertar en el tope | **O(1)** | Se crea el nodo, apunta al tope actual y pasa a ser el tope. No se recorre nada. |
| Pila enlazada con referencia al tope | Retirar del tope | **O(1)** | El tope pasa a ser el nodo de abajo. Un solo cambio. |
| Cola enlazada con referencias al frente y al final | Encolar al final | **O(1)** | Como se sabe dónde está el final, se le pega el nodo nuevo directamente. |
| Cola enlazada con referencias al frente y al final | Desencolar del frente | **O(1)** | El frente pasa al segundo nodo. Un solo cambio. |
| Lista simple sin referencia al último nodo | Insertar al comienzo | **O(1)** | El nodo nuevo apunta a la cabeza y se vuelve la cabeza. |
| Lista simple sin referencia al último nodo | Insertar al final | **O(n)** | Como no se sabe dónde está el último, hay que recorrer toda la lista desde la cabeza para encontrarlo. |
| Lista doble con referencia a un nodo conocido | Desconectar ese nodo | **O(1)** | El nodo ya sabe quién es su anterior y su siguiente, así que solo se unen esos dos vecinos entre sí. |

**1. Cola que solo guarda el frente.** Para encolar hay que poner a la persona al final, pero si la cola no sabe dónde está el final tiene que recorrerla entera desde el frente cada vez, y eso es O(n). Si también guarda la referencia al último nodo, va directo ahí y es O(1). Es como una fila larga: es mucho más rápido ubicarse si alguien te dice quién es el último que si tienes que contar desde el primero.

**2. Ventaja de la lista circular.** Al llegar al último elemento, el siguiente ya es el primero, así que se puede dar vueltas sin interrumpir el recorrido ni volver a buscar el inicio. Sirve para listas de reproducción en bucle o para turnos que se repiten, como los procesos P1, P2 y P3 de la Parte 5.

**3. Información extra de la lista doble.** Cada nodo guarda además el enlace `anterior`, que apunta al nodo de atrás. Eso permite recorrer la lista al revés, retroceder desde cualquier nodo y eliminar un nodo conocido sin tener que buscar quién estaba antes de él.

## Parte 8 — Reflexión

La forma en que se conectan los nodos decide por dónde pueden entrar y salir los datos, y eso define el orden en que se usan. En una **pila** todo entra y sale por el mismo extremo, el tope, por eso lo último que se guarda es lo primero que sale, como en el botón de deshacer. En una **cola** se entra por el final y se sale por el frente, así que el orden de llegada se respeta, como en una fila de atención. En una **lista simple** cada nodo solo conoce al siguiente, lo que hace fácil agregar al comienzo pero obliga a recorrer toda la lista para llegar al final. La **lista circular** une el último con el primero, así que el recorrido nunca se acaba y sirve para turnos que se repiten. La **lista doble** guarda también el enlace hacia atrás, lo que permite moverse en ambos sentidos a cambio de usar más memoria y actualizar más enlaces. En resumen, elegir una estructura es elegir cómo se conectan los datos según el orden en que se necesita usarlos.
