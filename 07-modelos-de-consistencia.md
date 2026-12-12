---
titulo: "Modelos de consistencia, CAP y PACELC"
curso: "Sistemas distribuidos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos de consistencia, CAP y PACELC

*La app de Café Ejemplo agrega un Croissant al carrito del cliente 15 y, un instante después, la caja de Mirador abre ese mismo carrito y no lo ve. ¿Es un error? Depende de lo que el almacén prometió, y «consistente» es la palabra que más promesas distintas esconde. Este capítulo las separa y las ordena de la más fuerte (como si hubiera una sola copia) a la más débil (las copias acaban iguales), define cada una con precisión, muestra cómo se comprueba con un verificador y demuestra el teorema CAP (de *consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones): durante una partición de red hay que elegir entre responder y responder lo correcto. Termina con PACELC, que recuerda que la elección también existe cuando todo funciona, y con la diferencia entre el aislamiento de una transacción y la consistencia de las réplicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué promete una base de datos cuando dice «consistente»: la confusión de nombres

En el almacén del curso, versión 2 (tres réplicas `n1`, `n2` y `n3` del carrito del cliente 15, `carrito:15`), el cliente agrega un Croissant desde la app de su teléfono. Lo configuramos con W = 1 y R = 1: confirmar tras una sola réplica y replicar después, la variante con replicación asíncrona. La escritura entra por `n1`, que confirma enseguida y avisa a las otras dos. Medio segundo después, la caja de Mirador consulta el carrito y le contesta `n3`, que todavía no recibió el aviso: sin Croissant. Nadie perdió nada, pero dos personas miran el mismo carrito y ven cosas distintas.

> **Imagínalo así.** Una oficina tiene un calendario de pared y cada persona lleva una copia en su teléfono. Cuando alguien anota una reunión en la pared, caben tres expectativas muy diferentes sobre los teléfonos. Una: que **todos** la muestren al instante, como si el calendario fuera uno solo. Otra: que **tarde o temprano** todos la muestren. Otra: que **quien la anotó** al menos la vea en su propio teléfono. Las tres se llaman «estar al día», pero exigen mecanismos distintos y cuestan cosas distintas. En los sistemas distribuidos, cada expectativa es un **modelo de consistencia**.

Un **modelo de consistencia** (*consistency model*) es un contrato entre el almacén y sus clientes: dice qué **historiales** (*histories*) de lecturas y escrituras son posibles. Un historial es la lista de operaciones que los clientes invocaron y las respuestas que recibieron, con el momento de cada invocación y de cada respuesta. Cada operación ocupa un **intervalo** de tiempo, desde que el cliente la envía hasta que recibe la respuesta, y dos operaciones cuyos intervalos se traslapan son **concurrentes**. Un modelo fuerte prohíbe casi todos los historiales raros, pero exige que las réplicas se coordinen en cada operación. Uno débil permite más sorpresas y deja que cada réplica conteste sola.

El problema es que la palabra **consistencia** (*consistency*) se usa en al menos cuatro sentidos, y es habitual que un artículo hable de uno y el lector entienda otro.

*Diagrama: **Una palabra, cuatro promesas distintas.** Cuatro tarjetas. La «C» de ACID (atomicidad, consistencia, aislamiento y durabilidad): las reglas del negocio (por ejemplo, que los puntos nunca sean negativos) se cumplen al terminar cada transacción, en una sola base de datos. La «C» de CAP (consistencia, disponibilidad y tolerancia a particiones): la linealizabilidad, que cada operación parezca ocurrir en un instante, como si hubiera una sola copia. La consistencia eventual: si dejan de llegar escrituras, las copias acaban con el mismo valor. Y otros usos del adjetivo, como el *hashing* consistente ([capítulo 6](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html)) y el corte consistente ([capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html)), que no tienen relación con los anteriores. Debajo, la pregunta que aclara todo: ¿consistente respecto de qué?* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-1))

La «C» de **ACID** (*Atomicity, Consistency, Isolation, Durability*: atomicidad, consistencia, aislamiento y durabilidad) es una propiedad de las **transacciones**: cada una lleva la base de un estado válido a otro válido, y «válido» lo define la aplicación con restricciones como `CHECK (puntos >= 0)`. Se explica en [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) y no habla de copias. La «C» del teorema **CAP** (acrónimo de *consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones), en cambio, habla solo de copias, y es la linealizabilidad de la sección siguiente. La **consistencia eventual** es una promesa mucho más débil, también sobre copias.

Para no perderse, hay que preguntar siempre **consistente respecto de qué**: de las reglas del negocio (ACID), del orden real (linealizabilidad), del orden de cada cliente (secuencial y causal) o de las otras copias (eventual). El capítulo recorre esos modelos, del más fuerte al más débil, y después el teorema que explica por qué no se pueden tener todos a la vez.

## Linealizabilidad (Herlihy y Wing): como si hubiera una sola copia

La **linealizabilidad** (*linearizability*), que Maurice Herlihy y Jeannette Wing formalizaron en 1990, es la garantía más fuerte que se ofrece para una sola pieza de datos: aunque haya muchas copias, el sistema se comporta como si hubiera una y cada operación ocurriera de golpe, en un instante entre su invocación y su respuesta. Se le dice también **consistencia fuerte** (*strong consistency*) o **consistencia atómica** (*atomic consistency*).

**Definición 7.1** (linealizabilidad). Un historial de lecturas y escrituras sobre un registro (con valor inicial dado) es **linealizable** si existe un orden total $S$ de todas sus operaciones tal que: 1. **$S$ es legal**: cada lectura devuelve el valor de la última escritura que la precede en $S$ (o el valor inicial, si no hay ninguna). 2. **$S$ respeta el tiempo real**: si la operación $a$ recibió su respuesta antes de que la operación $b$ fuera invocada, entonces $a$ va antes que $b$ en $S$.

Dicho de otro modo: a cada operación se le puede poner un **punto de linealización** (*linearization point*) dentro de su intervalo, de modo que, leídos de izquierda a derecha, esos puntos forman un historial de un solo registro donde cada lectura ve la última escritura. Las operaciones concurrentes pueden ordenarse de cualquier manera; las que no se traslapan, no.

*Diagrama: **Linealizable o no: cada operación es una barra, de la invocación a la respuesta.** Los tres clientes operan sobre `x`, que vale 0 al empezar. Arriba (A), c1 escribe 1 y su escritura se traslapa con la lectura de c2, que devuelve 0, y con ninguna otra; c3 lee 1 después. Los puntos numerados son los puntos de linealización: caen dentro de cada barra y forman el orden ① r→0, ② w(x,1), ③ r→1. Abajo (B), la escritura de c1 termina en el tiempo 3 y, aun así, c2 lee 0 en un intervalo que empieza en el 5, después de esa respuesta. Como ninguna lectura puede ir antes de una escritura que ya había terminado, no existe un orden que cumpla las dos condiciones y el historial no es linealizable.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-2))

En B, la condición 2 obliga a que la lectura de c2 vaya después de la escritura; la condición 1 exige entonces que devuelva 1. Obtener 0 es lo que en la práctica se llama una **lectura vieja** (*stale read*). Y hay un caso más sutil, la **inversión de nuevo a viejo** (*new-old inversion*): c2 lee 1 y, después de que esa lectura terminó, c3 lee 0, aunque la escritura todavía no haya terminado. Cada lectura, sola, tendría sentido; juntas no, porque una vez que alguien vio el valor nuevo nadie puede volver a ver el viejo.

Para qué sirve esa garantía tan cara lo muestra **el último pastel**. En Mirador queda un Pastel de zanahoria, `stock:3:14` vale 1, y dos cajas intentan venderlo a la vez con una operación **comparar y cambiar** (*compare-and-set*, CAS, la misma idea de las instrucciones atómicas de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)): «si el valor es 1, ponlo en 0 y dime si lo lograste». Con un registro linealizable, a lo sumo una de las dos recibe «sí», porque las dos operaciones se ordenan y la segunda ve ya el 0. Sin linealizabilidad, las dos pueden recibir «sí» y el pastel se vende dos veces. Por eso la piden los **cerrojos** (*locks*), la elección de líder y cualquier registro del que dependan decisiones: un cerrojo que dos clientes creen tener no sirve. La versión de una sola máquina del último pastel está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html); aquí el problema es que hay varias copias.

Dos propiedades completan la idea. La linealizabilidad es **local** (Herlihy y Wing, 1990): un sistema con muchos registros es linealizable si lo es cada registro por separado, lo que permite construir sistemas grandes con piezas verificables. Y tiene un precio que ningún algoritmo evita: cada operación necesita que las copias se pongan de acuerdo antes de contestar, así que, según Lipton y Sandberg y según Attiya y Welch, la suma de las latencias de lectura y de escritura no baja del viaje de ida y vuelta entre ellas, lo que se verá en la sección de PACELC. Hoy la ofrecen etcd (sus lecturas son linealizables por defecto), ZooKeeper (en sus escrituras), Spanner (con el nombre de consistencia externa, [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html)), las transacciones ligeras de Cassandra (basadas en Paxos), DynamoDB (con lectura fuertemente consistente, opcional) y MongoDB (con *read concern* `linearizable`).

Verificar que un historial real es linealizable es un problema de búsqueda: hay que encontrar un orden que cumpla las dos condiciones, y en el peor caso es **NP-completo** (de los problemas de búsqueda para los que no se conoce un método rápido en general; Gibbons y Korach, 1997). Los verificadores prácticos (Knossos y Porcupine, usados en las pruebas de Jepsen) prueban órdenes con retroceso y descartan los repetidos, igual que la práctica siguiente. El primer laboratorio hace lo mismo en la página, con barras que puedes editar.

> **Laboratorio interactivo: Un historial de lecturas y escrituras: decide si es linealizable y mira el orden que lo justifica o el que lo contradice**
>
> Elige uno de los seis historiales de la lista (los mismos de la práctica siguiente), cambia lo que devuelve alguna lectura con su selector y pulsa «Verificar». Si el historial es linealizable, el verificador numera los puntos de linealización sobre las barras y escribe el orden. Si no lo es, marca la operación en que todos los órdenes se atascan y explica por qué. Cambia el modelo de «linealizable» a «secuencial» y mira qué historiales se salvan al ignorar el tiempo real. Empieza con el B (una lectura vieja) y el C (la inversión de nuevo a viejo).
>
> El verificador prueba órdenes con retroceso y recuerda los estados ya descartados (la misma búsqueda de la práctica en Python). Una operación puede ir primero si ninguna otra pendiente terminó antes de que ella empezara (modelo linealizable), o si es la primera pendiente de su cliente (modelo secuencial), y si su resultado cuadra con el valor del registro. Los historiales E y F usan `stock:3:14`, que empieza en 1; los demás usan `x`, que empieza en 0.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-lab-1

### Práctica (en la terminal): Un verificador de linealizabilidad en Python

Vas a escribir un verificador que prueba órdenes con retroceso, como los de Jepsen pero en 60 líneas, y a pasarle seis historiales sobre el registro `x` y sobre `stock:3:14`. Los programas de todo el curso van en la carpeta `distribuidos` de tu carpeta personal, con un entorno virtual; si ya la tienes, los dos primeros pasos no cambian nada. Necesitas Python 3.10 o más reciente. Si PowerShell bloquea el script de activación, usa `.venv\Scripts\python` en lugar de `python`.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\distribuidos
cd $HOME\distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/distribuidos
cd ~/distribuidos
python3 -m venv .venv
source .venv/bin/activate
```

Guarda este programa como `verificador_lineal.py`:

```
from collections import namedtuple

# cliente, tipo ('w' escribe, 'r' lee, 'cas' compara y cambia), arg, res, inicio, fin
Op = namedtuple("Op", "cliente tipo arg res inicio fin")
MAL = object()  # marca: la operación no es posible en este estado

def aplica(op, estado):
    """Estado del registro después de la operación, o MAL si su resultado no cuadra con el estado."""
    if op.tipo == "w":
        return op.arg
    if op.tipo == "r":
        return estado if op.res == estado else MAL
    esperado, nuevo = op.arg
    if estado == esperado:
        return nuevo if op.res else MAL
    return estado if not op.res else MAL

def verifica(historial, inicial=0, modo="lineal"):
    """Devuelve un orden de índices que justifica el historial, o None si no existe."""
    n = len(historial)
    fallidos = set()

    def busca(hechas, estado, orden):
        if len(orden) == n:
            return orden
        if (hechas, estado) in fallidos:
            return None
        pendientes = [i for i in range(n) if not hechas >> i & 1]
        for i in pendientes:
            op = historial[i]
            if modo == "lineal":
                # tiempo real: no puede ir primero si otra pendiente terminó antes de que esta empezara
                if any(historial[j].fin < op.inicio for j in pendientes if j != i):
                    continue
            else:
                # secuencial: solo la primera pendiente de cada cliente (orden del programa)
                if any(historial[j].cliente == op.cliente and historial[j].inicio < op.inicio
                       for j in pendientes if j != i):
                    continue
            nuevo = aplica(op, estado)
            if nuevo is MAL:
                continue
            r = busca(hechas | 1 << i, nuevo, orden + [i])
            if r is not None:
                return r
        fallidos.add((hechas, estado))
        return None

    return busca(0, inicial, [])

def descr(op):
    if op.tipo == "w":
        return f"{op.cliente}: escribe x={op.arg}"
    if op.tipo == "r":
        return f"{op.cliente}: lee x -> {op.res}"
    return f"{op.cliente}: cas({op.arg[0]} -> {op.arg[1]}) -> {op.res}"

HISTORIALES = {
    "A. escritura y dos lecturas concurrentes": (0, [
        Op("c1", "w", 1, None, 1, 5), Op("c2", "r", None, 0, 2, 4), Op("c3", "r", None, 1, 6, 8)]),
    "B. lectura vieja después de terminar la escritura": (0, [
        Op("c1", "w", 1, None, 1, 3), Op("c3", "r", None, 1, 4, 6), Op("c2", "r", None, 0, 5, 7)]),
    "C. c2 ve el valor nuevo y después c3 ve el viejo": (0, [
        Op("c1", "w", 1, None, 1, 9), Op("c2", "r", None, 1, 2, 4), Op("c3", "r", None, 0, 5, 7)]),
    "D. un cliente lee 1 y luego 0": (0, [
        Op("c1", "w", 1, None, 1, 7), Op("c2", "r", None, 1, 3, 4), Op("c2", "r", None, 0, 5, 6)]),
    "E. el último pastel, una caja gana y la otra pierde": (1, [
        Op("c1", "cas", (1, 0), True, 1, 4), Op("c2", "cas", (1, 0), False, 2, 5)]),
    "F. el último pastel, las dos cajas creen que ganaron": (1, [
        Op("c1", "cas", (1, 0), True, 1, 4), Op("c2", "cas", (1, 0), True, 2, 5)]),
}

if __name__ == "__main__":
    for nombre, (inicial, h) in HISTORIALES.items():
        print(nombre)
        for modo, rotulo in (("lineal", "linealizable"), ("secuencial", "secuencial ")):
            orden = verifica(h, inicial, modo)
            if orden is None:
                print(f"  {rotulo}: NO")
            else:
                print(f"  {rotulo}: SI  orden: " + " | ".join(descr(h[i]) for i in orden))
        print()
```

```
python verificador_lineal.py
```

1. Lee la salida de cada historial y compárala con el laboratorio anterior.
2. En el historial C, cambia el 0 que lee c3 por un 1 y vuelve a correr.
3. En el F, cambia el resultado de c2 a `False` y vuelve a correr.

**Qué observar:** que el A es linealizable y secuencial; que el B y el C **no** son linealizables pero sí secuenciales (basta poner la lectura vieja antes de la escritura, porque el modo secuencial ignora el tiempo real); que el D, donde un mismo cliente lee 1 y luego 0, no es ni siquiera secuencial; y que el F, donde dos cajas creen haber vendido el último pastel, no es posible en ningún registro linealizable. Al cambiar el 0 por un 1 en el C, el historial pasa a ser linealizable.

## Consistencia secuencial, causal y eventual

Si se renuncia al tiempo real, se obtiene un modelo más débil, la **consistencia secuencial** (*sequential consistency*), que Leslie Lamport definió en 1979 para los multiprocesadores.

**Definición 7.2** (consistencia secuencial). Un historial es **secuencialmente consistente** si existe un orden total legal de todas sus operaciones que respeta el **orden del programa** de cada cliente: si un cliente hizo $a$ antes que $b$, $a$ va antes que $b$ en el orden. No se exige nada sobre el tiempo real entre clientes distintos.

Todos los clientes ven la misma historia, pero esa historia puede ir atrasada respecto del reloj de pared. En el verificador, los historiales B y C lo muestran: la lectura de 0 se coloca antes de la escritura, un orden que contradice el tiempo real pero respeta el de cada cliente. A diferencia de la linealizabilidad, la consistencia secuencial **no es local**: dos registros secuencialmente consistentes por separado pueden no serlo juntos. Es el modelo que ofrece ZooKeeper en sus lecturas.

Un paso más abajo está la **consistencia causal** (*causal consistency*), que solo exige respetar la causalidad: la relación «ocurrió antes» de Lamport, del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html). Una operación $a$ **precede causalmente** a $b$ si las hizo el mismo cliente en ese orden, si $b$ leyó lo que $a$ escribió, o si hay una cadena de esas relaciones. Las operaciones sin relación son concurrentes y pueden verse en cualquier orden. El ejemplo clásico: la app agrega un Croissant al carrito (escribe `x = 1`); la caja de Mirador lo lee y, al verlo, aplica un descuento (escribe `y = 1`); el panel del gerente lee `y = 1` y después lee `x`. La escritura de `y` depende causalmente de la de `x`, así que con consistencia causal el panel **debe** ver `x = 1`. Con consistencia eventual, podría ver `y = 1` y `x = 0`: un descuento por un Croissant que «todavía no existe». La causalidad se implementa con los relojes vectoriales del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html) y la difusión causal del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html); MongoDB la ofrece en sus sesiones causales.

La más débil de la lista es la **consistencia eventual** (*eventual consistency*), que Werner Vogels popularizó en 2008 al describir los servicios de Amazon: si dejan de llegar escrituras, tarde o temprano todas las réplicas devuelven el mismo valor. No dice cuánto es «tarde» ni qué se ve mientras tanto: la lectura puede devolver cualquier valor intermedio, incluso uno que retrocede. Y obliga a resolver el caso de dos escrituras concurrentes sobre la misma clave: «el último que escribe gana» (con los problemas del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)), guardar ambas versiones y dejar que la aplicación elija (como el carrito de Dynamo, que aparece en [Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html)) o usar tipos de datos que se mezclan solos (los **CRDT**, *conflict-free replicated data types*: tipos de datos replicados sin conflictos, del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html)). La consistencia eventual que además garantiza que dos réplicas que recibieron las mismas escrituras están en el mismo estado se llama **fuerte** (*strong eventual consistency*), y se verá en el [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html).

Cada modelo es más fuerte que el siguiente: todo historial linealizable es secuencial, todo secuencial es causal y todo causal, con una regla de resolución de conflictos (causal+), converge, como pide la eventual. La figura los ordena, con sistemas que los ofrecen hoy y con una pregunta que se contestará en la sección de CAP: cuáles de ellos siguen funcionando cuando la red se parte.

*Diagrama: **De la garantía más fuerte a la más débil.** Cuatro columnas con flechas hacia la derecha. Linealizable: como una sola copia y respetando el tiempo real; ejemplos: etcd, Spanner y las escrituras de ZooKeeper; no disponible durante una partición. Secuencial: un orden total que respeta el orden de cada cliente; ejemplos: las lecturas de ZooKeeper y la memoria de las CPU; tampoco disponible. Causal: causa antes que efecto y lo concurrente en cualquier orden; ejemplo: las sesiones causales de MongoDB; sí disponible. Eventual: las copias convergen si cesan las escrituras; ejemplos: Dynamo y Cassandra con `ONE`; sí disponible. Debajo, una doble flecha: de más fácil de programar y más coordinación (izquierda) a más rápido y disponible y más sorpresas (derecha).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-3))

## Garantías de sesión: leer lo que escribí, lecturas monótonas

Entre la consistencia eventual pura y la causal hay un conjunto de promesas pequeñas y muy útiles: las **garantías de sesión** (*session guarantees*), que Douglas Terry y sus colegas definieron en 1994 para Bayou, un almacén replicado pensado para trabajar sin conexión. En vez de prometer algo sobre todos los clientes, prometen algo a **un cliente** (una sesión) sobre lo que él mismo ve:

- **Leer lo que escribí** (*read your writes*): si la sesión escribió un valor, sus lecturas posteriores lo ven o ven algo más nuevo. Sin ella, el cliente agrega un Croissant y su propio carrito no lo muestra.
- **Lecturas monótonas** (*monotonic reads*): una lectura nunca ve un estado más viejo que el de la lectura anterior de la misma sesión. Sin ella, el carrito «retrocede» al cambiar de réplica.
- **Escrituras monótonas** (*monotonic writes*): las escrituras de la sesión se aplican en el orden en que las hizo.
- **Las escrituras siguen a las lecturas** (*writes follow reads*): una escritura se aplica después de las escrituras cuyos efectos la sesión había leído.

Las cuatro juntas equivalen a la consistencia causal. Para implementarlas, la sesión **lleva consigo un token**: un número de versión (o un vector de versiones, como los del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)) del último estado que vio o escribió. Cuando pide una lectura, presenta ese token, y la réplica que la recibe puede esperar hasta haberlo aplicado, o pedirle el dato a otra que ya lo tenga. La alternativa, más tosca, son las **sesiones pegajosas** (*sticky sessions*): el cliente siempre habla con la misma réplica, que ve sus escrituras en orden, a costa de perderlo todo si esa réplica se cae.

*Diagrama: **Leer lo que escribí, sin garantía y con un token de versión.** Tres líneas de vida: la app (c1), `n1` y `n2`. Arriba (A): la app escribe un Croissant en `carrito:15` por `n1`, que confirma; la replicación hacia `n2` es lenta (línea punteada); la app lee y le toca `n2`, que responde `{3: 1}` sin el Croissant, una ✕ que marca la violación. Abajo (B): `n1` confirma con la versión 7; la app la presenta en su lectura; `n2` espera a haber recibido la versión 7 y recién entonces responde `{3: 1, 13: 1}`. El costo de la garantía es la espera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-4))

Varios servicios las ofrecen con otro nombre. Azure Cosmos DB tiene cinco niveles de consistencia y uno de ellos se llama justamente **sesión**; las lecturas de DynamoDB pueden pedirse fuertemente consistentes; MongoDB las llama sesiones causales. La práctica siguiente las reproduce con tres réplicas en un solo programa.

### Práctica (en la terminal): Tres réplicas, un retraso de replicación y un token de versión

Vas a correr, en una sola terminal, tres réplicas del carrito 15 que se avisan con retraso (la configuración W = 1 y R = 1: confirma la primera réplica y las demás se enteran después), y a medir cuántas veces la app no ve lo que acaba de escribir, con y sin token de versión. Usa `asyncio` y solo la biblioteca estándar. Necesitas la carpeta `distribuidos` y el entorno virtual de la práctica anterior (si abriste otra terminal, activa el entorno otra vez). Guarda el programa como `replicas_sesion.py`:

```
import asyncio
import random

class Replica:
    def __init__(self, nombre):
        self.nombre = nombre
        self.version = 0
        self.carrito = {3: 1}  # carrito:15 al empezar: un Capuchino

    async def aplica(self, version, carrito, retraso):
        await asyncio.sleep(retraso)  # lo que tarda el mensaje de replicación
        if version > self.version:
            self.version, self.carrito = version, dict(carrito)

    async def lee(self, minimo=0):
        # con garantía de sesión, espera a tener al menos la versión que el cliente ya vio
        while self.version < minimo:
            await asyncio.sleep(0.005)
        return self.version, dict(self.carrito)

async def escribe(n1, otras, retrasos):
    """La app agrega un Croissant (producto 13) por n1, que confirma de inmediato y replica después."""
    n1.version += 1
    n1.carrito = {3: 1, 13: 1}
    for r, d in zip(otras, retrasos):
        asyncio.create_task(r.aplica(n1.version, n1.carrito, d))
    return n1.version

async def leer_lo_que_escribi(rng, con_token):
    reps = [Replica("n1"), Replica("n2"), Replica("n3")]
    version = await escribe(reps[0], reps[1:], [0.05, 0.10])
    await asyncio.sleep(0.02)  # la app lee enseguida, desde la réplica que le toque
    r = rng.choice(reps)
    v, carrito = await r.lee(version if con_token else 0)
    await asyncio.sleep(0.12)  # deja terminar la replicación antes de la siguiente prueba
    return r.nombre, carrito

async def lecturas_monotonas(con_token):
    reps = [Replica("n1"), Replica("n2"), Replica("n3")]
    await escribe(reps[0], reps[1:], [0.05, 0.10])
    await asyncio.sleep(0.005)
    v1, c1 = await reps[0].lee()  # primera lectura: n1, que ya lo tiene
    await asyncio.sleep(0.005)
    v2, c2 = await reps[2].lee(v1 if con_token else 0)  # segunda lectura: n3, que va atrasada
    await asyncio.sleep(0.12)
    return c1, c2

async def main():
    rng = random.Random(7)
    for con_token in (False, True):
        viejas = 0
        print("\n--- leer lo que escribí, " + ("CON token de versión" if con_token else "SIN token"))
        for i in range(1, 9):
            nombre, carrito = await leer_lo_que_escribi(rng, con_token)
            viejo = 13 not in carrito
            viejas += viejo
            print(f"prueba {i}: lee de {nombre}: {carrito}" + ("   <- NO ve su Croissant" if viejo else ""))
        print(f"lecturas viejas: {viejas} de 8")
    print("\n--- lecturas monótonas: primero n1 y después n3")
    for con_token in (False, True):
        c1, c2 = await lecturas_monotonas(con_token)
        print(("con token: " if con_token else "sin token: ") + f"primera {c1}, segunda {c2}"
              + ("   <- el carrito retrocede" if 13 in c1 and 13 not in c2 else ""))

asyncio.run(main())
```

```
python replicas_sesion.py
```

1. Mira cuántas de las 8 lecturas sin token devolvieron un carrito sin Croissant y de qué réplica venían.
2. Cambia los retrasos `[0.05, 0.10]` por `[0.5, 1.0]` y vuelve a correr: ¿qué cambia en las lecturas con token?
3. Pon `[0.0, 0.0]` y mira si todavía aparecen lecturas viejas.

**Qué observar:** que sin token las lecturas que caen en `n2` o `n3` no ven el Croissant (con la semilla 7 son 4 de 8, y son las mismas en cada corrida), y que `n1`, la que recibió la escritura, siempre acierta; que con el token de versión no hay lecturas viejas, pero esas lecturas tardan lo que tarde la replicación (con el paso 2, de medio segundo a un segundo); y que las lecturas monótonas se violan en el último experimento, porque la segunda lectura va a `n3`, atrasada, después de que la primera lectura ya vio el Croissant en `n1`. Con retraso cero, el problema desaparece: es un problema de tiempo, no de lógica.

## El teorema CAP: la conjetura de Brewer y la demostración de Gilbert y Lynch (2002)

En una conferencia de 2000, Eric Brewer planteó que un servicio web con datos replicados no puede ofrecer a la vez tres cosas: **consistencia** (*consistency*), **disponibilidad** (*availability*) y **tolerancia a particiones** (*partition tolerance*). Dos años después, Seth Gilbert y Nancy Lynch lo demostraron como teorema. Para demostrarlo hay que decir qué significa cada palabra, y el significado exacto es más estrecho que el cotidiano.

**Definición 7.3** (las tres propiedades de CAP). Sea un servicio que replica un registro en varios nodos conectados por una red que puede perder mensajes. - **Consistencia (C)**: el servicio es linealizable. - **Disponibilidad (A)**: toda petición que llega a un nodo que no ha fallado recibe una respuesta (no un error), sin importar cuánto tarde en llegar. - **Tolerancia a particiones (P)**: el servicio cumple lo anterior aunque la red pierda un número cualquiera de mensajes entre los nodos, de modo que los nodos queden divididos en grupos que no se hablan.

**Teorema 7.4** (CAP (Gilbert y Lynch, 2002)). No existe un servicio de lectura y escritura sobre un registro replicado que sea a la vez consistente (C) y disponible (A) en todas las ejecuciones en que la red puede perder mensajes (P).

**Demostración · [Teorema 7.4](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#c7-cap).** Por contradicción. Supongamos que existe un servicio con las tres propiedades, con al menos dos nodos y un registro $x$ cuyo valor inicial es $v_0$. Dividamos los nodos en dos grupos no vacíos, $G_1$ y $G_2$, y consideremos una ejecución en la que **todos** los mensajes entre los dos grupos se pierden (la propiedad P obliga al servicio a comportarse bien también en ella).

Un cliente envía a un nodo de $G_1$ la escritura $x \leftarrow v_1$, con $v_1 \ne v_0$. Por disponibilidad, ese nodo debe responder; como ningún mensaje sale de $G_1$ hacia $G_2$, la respuesta llega sin que $G_2$ sepa nada. Después de que esa escritura terminó, otro cliente envía a un nodo de $G_2$ la lectura de $x$. Por disponibilidad, ese nodo debe responder; como no recibió ningún mensaje de $G_1$, la ejecución, vista desde $G_2$, es idéntica a una en que la escritura nunca ocurrió, así que solo puede responder $v_0$ (o un valor que no sea $v_1$).

Pero la lectura empezó después de que la escritura terminó. Por la condición 2 de la linealizabilidad, la lectura debe ir después de la escritura en el orden, y por la condición 1 debe devolver $v_1$. Contradicción: el servicio no es consistente. $\blacksquare$

∎

La figura es la misma demostración con los nodos del almacén.

*Diagrama: **La demostración de CAP: una partición, una escritura y una lectura.** Cuatro líneas de vida: la app (c1), `n1` en el grupo $G_1$, `n2` en el grupo $G_2$ y la caja (c2), con una línea punteada vertical entre los dos grupos: la partición, que pierde todos los mensajes. ① c1 escribe `x = 1` en `n1`; ② `n1` responde ok, porque la disponibilidad lo obliga; ③ `n1` intenta replicar a `n2`, pero el mensaje termina en una ✕ en la partición; ④ c2, después de que ② terminó, lee `x` en `n2`; ⑤ `n2` debe responder y solo puede decir 0. Abajo: no hay respuesta que sirva, porque 0 contradice la linealizabilidad.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-5))

El teorema es corto y las malas lecturas son largas. Cuatro precisiones, que Brewer mismo (2012) y Martin Kleppmann (2015) han repetido:

- **No es «elige dos de tres».** La partición (P) no se elige: las redes fallan, y un sistema que «no tolera particiones» simplemente se comporta mal cuando ocurre una. La elección real es entre C y A **mientras hay una partición**. Cuando la red funciona, se puede tener ambas.
- **La «A» de CAP es estricta**: cada nodo vivo, también el que quedó aislado en un rincón, debe contestar. Un sistema con mayoría como etcd tiene una «A» débil en ese sentido (el lado minoritario no contesta) y, aun así, sigue prestando servicio en el lado mayoritario. Por eso los sistemas reales rara vez son «puramente CP» o «puramente AP».
- **La «C» es solo la linealizabilidad.** Si se acepta una garantía más débil, como la causal, sí se puede estar disponible durante una partición. Un resultado de Mahajan, Alvisi y Dahlin (2011) sostiene que la consistencia causal (en una variante que respeta el tiempo real) es la más fuerte que se logra sin renunciar a la disponibilidad.
- **El teorema no habla de latencia**, ni de lo que ocurre sin partición: para eso está la sección siguiente.

La consistencia secuencial también cae por el mismo camino, lo que no es obvio, porque en el argumento de arriba la lectura vieja se puede reordenar antes de la escritura. Con dos registros alcanza. Durante una partición, c1 en $G_1$ escribe $x \leftarrow 1$ y después lee $y$, que devuelve 0; c2 en $G_2$ escribe $y \leftarrow 1$ y después lee $x$, que devuelve 0. Con disponibilidad, ambos tienen que contestar. Pero en cualquier orden total que respete el orden de cada cliente, una de las dos escrituras va antes de la otra lectura, y esa lectura tendría que devolver 1. Es el «experimento de las dos tiendas» (*store buffering*) que los procesadores modernos permiten a propósito para ir más rápido.

En la práctica, ante una partición hay dos políticas. La **CP** (*consistency* y *partition tolerance*: consistencia sobre disponibilidad): el lado que no tiene mayoría rechaza (o se queda esperando) las operaciones y el lado con mayoría sigue; al sanar la red no hay nada que reconciliar. Es lo que hacen etcd, ZooKeeper y Spanner. La **AP** (*availability* y *partition tolerance*: disponibilidad sobre consistencia): los dos lados aceptan operaciones y, al sanar la red, hay que reconciliar las versiones que se separaron (con «el último gana», uniendo las dos versiones o con CRDT). Es lo que hacen Dynamo y Cassandra con quórums pequeños. El segundo laboratorio las enfrenta con el carrito del cliente 15, la caja de Mirador y la app.

> **Laboratorio interactivo: CAP en vivo: parte el clúster en dos y elige entre rechazar escrituras o aceptarlas en ambos lados**
>
> Tres réplicas del carrito 15 y tres clientes: la app, la caja de Mirador y el panel del gerente. Elige cómo se parte la red, la política de cada lado (rechazar sin mayoría o aceptar en ambos lados) y cómo se reconcilia al sanar. Avanza con «Paso»: la red se parte, la app agrega un Croissant, la caja quita el Capuchino, cada cliente lee y, al final, la red sana. Mira qué cliente recibe «rechazado» (se pierde la disponibilidad), qué cliente lee un carrito distinto del de los demás (se pierde la consistencia) y qué carrito queda al sanar según la reconciliación: «el último gana» pierde un cambio, y la unión resucita el Capuchino.
>
> El carrito guarda producto → cantidad: 3 es el Capuchino y 13, el Croissant. Con la política de consistencia, una operación solo se acepta si el nodo ve al menos 2 de las 3 réplicas (mayoría, como R = W = 2) y la lectura toma la versión más nueva de ese grupo. Con la de disponibilidad, cada nodo lee y escribe solo en su lado (W = 1, R = 1) y los dos lados divergen. Las horas son tiempo simulado en milisegundos: la app escribe en t = 10 y la caja, en t = 12. Es un ejemplo aparte del capítulo 3: allí la caja usa n2 y escribe 10 ms después de la app, con un reloj 50 ms atrasado; aquí la app usa n1, la caja n3 y las escrituras están separadas por solo 2 ms.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-lab-2

## PACELC: sin partición también se elige entre latencia y consistencia

CAP solo habla de lo que pasa durante una partición, que es raro. Daniel Abadi (2012) señaló que la elección más frecuente ocurre cuando todo funciona. Replicar un dato cuesta un viaje de ida y vuelta, y el sistema decide si **espera** a que las otras copias contesten (consistencia, pero lento) o **contesta ya** y las actualiza después (rápido, pero con riesgo de lecturas viejas). De ahí su nombre: **PACELC** se lee «si hay partición (*Partition*), elige entre disponibilidad (*Availability*) y consistencia (*Consistency*); si no (*Else*), elige entre latencia (*Latency*) y consistencia (*Consistency*)».

*Diagrama: **PACELC: con partición (P), A o C; sin ella (E), L o C.** Una cuadrícula de dos por dos. Las filas son la elección durante una partición: PA (disponibilidad) o PC (consistencia). Las columnas, la elección sin partición: EL (latencia baja) o EC (consistencia). Las cuatro celdas, con los ejemplos de la clasificación de Abadi: PA/EL, Dynamo, Cassandra y Riak; PA/EC, MongoDB; PC/EL, PNUTS (el sistema de Yahoo!); PC/EC, VoltDB, H-Store y Megastore. Spanner, que apareció después, suele ponerse en PC/EC.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-6))

La latencia no es abstracta: la fijan las distancias. Con las tres regiones del curso (Norte, Ciudad Ejemplo y Sur, con **RTT** (*round-trip time*, tiempo de ida y vuelta) de 20 ms entre Ciudad Ejemplo y Norte, 30 ms entre Ciudad Ejemplo y Sur y 45 ms entre Norte y Sur) y una réplica en cada una, la tabla da, **como mínimo** y sin contar disco ni procesamiento, lo que tarda en confirmarse una escritura según desde dónde se haga:

| Cliente en | Mayoría con líder en Norte (EC) | Quórum W = 2 sin líder (EC) | Réplica local, replicar después (EL) |
|---|---|---|---|
| Norte | 20 ms (el líder espera a Ciudad Ejemplo) | 20 ms (a Ciudad Ejemplo) | ≈ 0,5 ms |
| Ciudad Ejemplo | 40 ms (20 hasta el líder y 20 hasta confirmar) | 20 ms (a Norte) | ≈ 0,5 ms |
| Sur | 65 ms (45 hasta el líder y 20 hasta confirmar) | 30 ms (a Ciudad Ejemplo) | ≈ 0,5 ms |

Los 0,5 ms son el RTT entre nodos de un mismo centro de datos. En la última columna la escritura vive en una sola réplica hasta que el aviso llega: de 40 a 130 veces más rápida, y con la ventana en que otra región puede leer el dato viejo. Un sistema PC/EC se queda con la primera columna; uno PA/EL, con la tercera; la segunda es el término medio de Dynamo y Cassandra con `QUORUM`. Ninguna es mejor en abstracto: depende de qué cuesta más, esperar o equivocarse. Un carrito tolera una lectura vieja de unos milisegundos; el saldo de una cuenta, o el último pastel, no. Los sistemas flexibles dejan elegir **por operación**, como `ONE`, `QUORUM` y `ALL` en Cassandra.

## Aislamiento de transacciones frente a consistencia de réplicas (el aislamiento a fondo está en Bases de datos)

Dos vocabularios se mezclan a menudo. El **aislamiento** (*isolation*) de las bases de datos habla de **transacciones**, que tocan varios objetos, y de qué intercalaciones de ellas se permiten: la garantía más fuerte es la **serializabilidad** (*serializability*, que se explica en [Bases de datos](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html)), que el resultado equivalga a ejecutarlas una tras otra en algún orden. No dice nada sobre tiempo real ni sobre copias. La **consistencia de réplicas** habla de **operaciones sobre un solo objeto** y de qué ve cada cliente en cada copia; la garantía más fuerte es la linealizabilidad, que sí respeta el tiempo real.

|  | Serializabilidad | Linealizabilidad |
|---|---|---|
| Sobre | transacciones de varios objetos | operaciones sobre un objeto |
| Pide un orden equivalente a uno serial | sí, cualquiera | sí, y el orden debe respetar el tiempo real |
| Habla de réplicas | no | sí |
| Nace en | bases de datos | sistemas distribuidos y memoria compartida |

Un sistema que ofrece **las dos a la vez** tiene **serializabilidad estricta** (*strict serializability*), que Spanner llama consistencia externa y que se verá en el [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html). Es la mejor garantía y la más cara. Una base puede ser serializable y estar mal en réplicas: una base con aislamiento serializable en su nodo principal que atiende lecturas desde una réplica asíncrona devuelve datos viejos, aunque cada transacción, mirada en el nodo principal, esté perfectamente aislada. Y puede ocurrir lo contrario: un almacén linealizable por objeto, sin transacciones, deja que dos clientes hagan lectura y escritura de dos claves distintas con resultados que ninguna ejecución en serie produciría.

En el almacén del curso se ve con el último pastel. En una sola base, el aislamiento serializable (o una guarda `UPDATE … WHERE existencias > 0`) evita la doble venta. Con tres réplicas, evitarla exige además que la operación sea linealizable: un CAS atendido por una mayoría, o un único líder que decide el orden, como en Raft ([capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)). Las transacciones que tocan **varias particiones** necesitan ambas cosas a la vez y son el tema del [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html).

## La idea clave

«Consistente» es una familia de promesas, y hay que preguntar **respecto de qué**. La **linealizabilidad** hace que el almacén se comporte como una sola copia respetando el tiempo real, y es la que necesitan los cerrojos y el último pastel; cada operación paga el viaje entre réplicas. La **consistencia secuencial** conserva un orden total pero olvida el tiempo real, la **causal** solo conserva causa y efecto, y la **eventual** solo promete que las copias acaban iguales. Las **garantías de sesión** (leer lo que escribí, lecturas monótonas) dan a cada cliente lo mínimo para no sentirse engañado. El **teorema CAP** demuestra que, mientras la red está partida, un servicio linealizable debe rechazar o esperar, y uno que contesta siempre debe aceptar versiones que luego habrá que reconciliar: no es «elige dos de tres», sino «durante una partición, elige entre responder y responder lo correcto». Fuera de la partición, **PACELC** dice que se elige entre latencia y consistencia.

## Pruébate

### Pruébate

- **¿Por qué el historial «c1 termina de escribir `x = 1`; después c2 lee `x` y obtiene 0» no es linealizable pero sí secuencialmente consistente?**
  Respuesta: Porque la linealizabilidad exige que la lectura vaya después de una escritura que ya había terminado, y por lo tanto devuelva 1. La consistencia secuencial ignora el tiempo real: basta un orden total en que la lectura vaya antes de la escritura y en que cada cliente conserve su propio orden.
- **Dos cajas hacen CAS de `stock:3:14` de 1 a 0 y las dos reciben «sí». ¿Qué garantía se violó y qué historial lo prueba?**
  Respuesta: La linealizabilidad. Con un registro linealizable, las dos operaciones se ordenan y la segunda encuentra el 0, así que recibe «no»; el historial en que las dos reciben «sí» no tiene ningún orden legal.
- **¿Qué garantía de sesión se viola en cada caso: (a) la app escribe por `n1` y su lectura siguiente cae en `n2`, atrasada; (b) lee el carrito en `n1`, ya al día, y después en `n3`, atrasada?**
  Respuesta: (a) Leer lo que escribí, porque la lectura no ve la propia escritura. (b) Lecturas monótonas, porque el carrito retrocede a un estado más viejo que el que la sesión ya había visto.
- **¿Por qué no basta con que `n2` espere a que la partición sane para contestar la lectura, y así devuelva el valor nuevo?**
  Respuesta: Porque la disponibilidad exige que la respuesta llegue en toda ejecución, y hay ejecuciones en que la partición nunca sana. Si `n2` espera, en esas ejecuciones no contesta jamás: el servicio sería consistente, pero no disponible.
- **Con las tres regiones del curso, ¿cuánto tarda como mínimo en confirmarse una escritura por mayoría, con el líder en Norte, hecha por un cliente de Sur?**
  Respuesta: 65 ms: 45 ms hasta el líder en Norte y otros 20 ms para que el líder reciba la confirmación de la réplica más cercana, la de Ciudad Ejemplo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué comprobar que un historial es linealizable es un problema NP-completo, y cómo escala la memoización de Porcupine a miles de operaciones?
   Pista: busca «Gibbons Korach linearizability checking NP-complete» y «Porcupine linearizability checker».
2. ¿Qué niveles de consistencia ofrece Azure Cosmos DB, qué dice cada uno y en qué se diferencia «prefijo consistente» (*consistent prefix*) de «sesión»?
   Pista: busca «Cosmos DB consistency levels bounded staleness consistent prefix».
3. ¿Qué es una lectura con obsolescencia acotada (*bounded staleness*) y cómo la ofrece Spanner para lecturas que no necesitan lo último?
   Pista: busca «Spanner stale reads bounded staleness».
4. ¿Qué propone Brewer en «CAP Twelve Years Later» para el «modo de partición» y la recuperación después de sanar la red?
   Pista: busca «Brewer CAP twelve years later partition mode recovery».
5. ¿Qué es el modelo de memoria TSO (*total store order*) de los procesadores x86 y qué reordenamientos permite?
   Pista: busca «x86-TSO store buffer litmus test sequential consistency».

## Para saber más

### Para saber más

- [Jepsen: mapa de modelos de consistencia](https://jepsen.io/consistency) · todos los modelos del capítulo y muchos más, con sus relaciones, en inglés
- [Herlihy y Wing, «Linearizability: A Correctness Condition for Concurrent Objects» (1990)](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf) · el artículo que define la linealizabilidad, en inglés
- [Gilbert y Lynch, «Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services» (2002)](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf) · la demostración del teorema CAP, en inglés
- [Brewer, «CAP Twelve Years Later: How the Rules Have Changed» (2012)](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/) · las precisiones del propio autor de la conjetura, en inglés
- [Abadi, «Consistency Tradeoffs in Modern Distributed Database System Design» (2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) · PACELC y su clasificación de sistemas, en inglés
- [Kleppmann, «A Critique of the CAP Theorem» (2015)](https://arxiv.org/abs/1509.05393) · por qué las definiciones de CAP son más estrechas de lo que se cree, en inglés
- [Vogels, «Eventually Consistent»](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html) · la consistencia eventual contada desde Amazon, en inglés
