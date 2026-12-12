---
titulo: "Particionado: repartir los datos entre muchas máquinas"
curso: "Sistemas distribuidos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Particionado: repartir los datos entre muchas máquinas

*Tres réplicas del carrito protegen los datos de una caída, pero cada réplica guarda todo. Cuando la app de Café Ejemplo tenga más carritos que los que caben en un servidor, o más peticiones que las que un servidor atiende, copiar no alcanza: hay que repartir. Este capítulo explica las dos maneras de partir las claves (por rango o por hash), la idea que permite agregar un nodo moviendo solo una parte de los datos (el hashing consistente, con su anillo calculado de verdad en el laboratorio), cómo rebalancear sin apagar nada, qué hacer con la clave que todos piden a la vez y cómo sabe una petición adónde ir. Termina con la versión 3 del almacén: cinco nodos y cada clave en tres de ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué particionar: más datos y más carga de los que caben en un nodo

En el capítulo 5 cada réplica guardaba *todos* los datos. Eso resuelve la disponibilidad, pero no el tamaño ni la carga: tres réplicas de un conjunto que no cabe en un disco siguen sin caber, y tres réplicas que atienden lecturas siguen recibiendo todas las escrituras. La app de Café Ejemplo, con millones de clientes, tiene dos límites que replicar no mueve:

- **Capacidad:** el total de carritos, puntos y existencias supera lo que un servidor guarda en disco o en memoria.
- **Rendimiento:** las escrituras entran todas por cada réplica. Si un servidor aguanta 10.000 operaciones por segundo (una cifra de ejemplo) y la hora pico trae 200.000, hacen falta al menos veinte servidores que se *repartan* las operaciones, no veinte copias de lo mismo.

La solución es el **particionado** (*partitioning*, o *sharding*): partir el conjunto de claves en trozos llamados **particiones** (*partitions*, o *shards*) y poner cada trozo en un nodo distinto. Cada clave pertenece a una sola partición, y cada nodo guarda y atiende solo la suya. La capacidad y el rendimiento crecen con el número de nodos, siempre que el reparto sea parejo.

> **Imagínalo así.** Un archivo con millones de fichas no cabe en un mueble. Se compran veinte muebles y se pone una regla en la puerta: «de la A a la C, mueble 1; de la D a la F, mueble 2…». Quien busca una ficha mira la regla y va directo al mueble correcto, sin abrir los otros diecinueve. La regla es todo el problema: tiene que repartir las fichas parejo (no todos los apellidos empiezan con A), seguir funcionando cuando se compra un mueble más y ser tan simple que cualquiera sepa aplicarla.

Un aviso de vocabulario: **partición** se usa para dos cosas sin relación. La **partición de red** (*network partition*) de los capítulos 2 y 5 es que dos grupos de nodos no se puedan hablar; la **partición de datos** de este capítulo es un trozo del conjunto de claves. En este capítulo, «partición» sin más es la de datos.

Particionar y replicar se combinan: cada partición tiene sus propias réplicas, y así funcionan Cassandra, MongoDB, Kafka y Spanner. El capítulo 5 trató de cómo se copia una partición; este, de cómo se reparte el conjunto. Tiene un precio. Una operación que toca claves de dos particiones (la transferencia de puntos de Simón Ríos a Cecilia Salazar) ya no es local: exige coordinar a dos nodos, y es el tema del capítulo 11. Y las consultas por algo que no es la clave (todos los carritos que contienen un Capuchino) tienen dos caminos costosos: o se hace un **índice secundario local** en cada partición y la consulta se manda a todas y se juntan las respuestas (*scatter-gather*), o se mantiene un **índice secundario global**, partido a su vez, cuya actualización cruza particiones.

## Por rango de claves y por hash: consultas por rango frente a carga pareja

Hay dos maneras básicas de decidir a qué partición va una clave.

**Por rango** (*key-range partitioning*): se ordenan las claves y se reparte el orden en tramos contiguos, como las letras del archivo. Es lo que hacen Bigtable y su imitador de código abierto HBase, y las bases **SQL** (*Structured Query Language*) distribuidas CockroachDB, TiKV y Spanner, y es una opción de MongoDB. Su gran ventaja es que las claves vecinas viven juntas: una **consulta por rango** (*range query*), como «los carritos del 1 al 20», toca una sola partición, y los datos dentro de ella están ordenados. Su peligro son los **puntos calientes** (*hot spots*): si la clave sigue el tiempo (`pedido:2026-03-31T10:15…`), todas las escrituras de hoy caen en el último rango y un solo nodo trabaja mientras los demás esperan. Se arregla anteponiendo algo que reparta, como el identificador del cliente o de la sucursal, a costa de perder el orden global por fecha.

**Por hash** (*hash partitioning*): se aplica una función de *hash* (huella o resumen de longitud fija) a la clave y se reparte el espacio de valores del *hash*. Una buena función dispersa las claves vecinas por todas partes, así que reparte la carga pareja aunque las claves sean secuenciales. Es la elección de Dynamo, Cassandra, Redis Cluster, la opción *hashed* de MongoDB y Kafka (que usa el *hash* de la clave del mensaje). El precio: se pierde el orden. «Los carritos del 1 al 20» ya no están juntos y la consulta debe preguntar a todos los nodos.

*Diagrama: **Por rango y por hash con tres nodos.** Arriba, por rango del texto: `n1` guarda de la «a» a la «m» (los `carrito:…`), `n2` de la «m» a la «s» (los `puntos:…`) y `n3` de la «s» en adelante (`stock:…`); las claves `puntos:10` a `puntos:19` están juntas en `n2` y la consulta por rango toca un solo nodo, pero las claves secuenciales cargan siempre la última partición. Abajo, por hash: el espacio de 0 a 2³² se parte en tres tramos iguales y las claves `puntos:1` a `puntos:8` caen en sus posiciones reales de MurmurHash3, una función de *hash* no criptográfica rápida (tres en `n1`, cuatro en `n2`, una en `n3`); la carga es pareja, pero `puntos:10` a `puntos:19` caen en los tres nodos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-1))

|  | Por rango | Por hash |
|---|---|---|
| Claves vecinas | Juntas | Dispersas |
| Consulta por rango | Barata (una o pocas particiones) | Costosa (a todas) |
| Carga con claves secuenciales | Un punto caliente | Pareja |
| Dónde se ve | Bigtable, HBase, CockroachDB, Spanner | Dynamo, Cassandra, Redis Cluster |

Hay un término medio muy usado. Cassandra y DynamoDB usan una **clave compuesta**: la primera parte, la **clave de partición** (*partition key*), se pasa por *hash* para elegir el nodo, y la segunda, las **columnas de agrupamiento** (*clustering columns*), ordena las filas *dentro* de la partición. Así los pedidos de un cliente (misma clave de partición) están juntos y ordenados por fecha, pero los clientes se dispersan (ya lo vimos en el [capítulo 13 de Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html)).

Queda por decidir cómo se parte el espacio de *hash*. La idea más simple, **`hash mod N`** (el nodo número `hash % N` de una lista de `N` nodos), reparte parejo pero tiene un defecto grave que explica la sección siguiente.

## *Hashing* consistente (Karger y otros, 1997) y los nodos virtuales

Con `hash mod N`, al pasar de 5 a 6 nodos cambia el divisor, y el nodo de casi toda clave cambia con él. Con 120 claves de ejemplo (`puntos:1` a `puntos:60` y `carrito:1` a `carrito:60`) y la función MurmurHash3 de 32 bits con semilla 0, **99 de 120 (el 82,5 %) cambian de nodo**. En teoría se mueven $n/(n+1) = 5/6 \approx 83{,}3\,\%$. Un clúster que al crecer debe copiar cuatro quintos de sus datos no puede crecer en caliente. Lo ideal sería mover solo lo que el nodo nuevo necesita guardar: $1/6 \approx 16{,}7\,\%$.

El **hashing consistente** (*consistent hashing*, de David Karger y colegas, 1997, concebido para repartir páginas web entre cachés) lo logra con una idea geométrica. El espacio de *hash* de 32 bits, de $0$ a $2^{32}-1$, se dibuja como un **anillo** (*ring*): después del mayor valor se vuelve al 0. Cada nodo recibe una o más posiciones, sus **fichas** (*tokens*), calculadas con el mismo *hash*: el nodo `nK` pone una ficha en `murmur3("nK#0")`, otra en `murmur3("nK#1")` y así. Una clave pertenece a la **primera ficha igual o mayor que su *hash***, dando la vuelta al final.

**Definición 6.1** (anillo de hashing consistente). Dado un conjunto de nodos y un número $V$ de **nodos virtuales** (*virtual nodes*, o *vnodes*) por nodo, el anillo es la lista ordenada de las fichas $(\operatorname{murmur3}(\texttt{nK\#}i),\ \texttt{nK})$ para cada nodo $\texttt{nK}$ y cada $i = 0,\dots,V-1$. El **dueño** de una clave es el nodo de la primera ficha con posición mayor o igual que el *hash* de la clave (volviendo al principio si no hay). La **lista de preferencia** (*preference list*) de tamaño $N$ son los primeros $N$ nodos *distintos* que se encuentran al recorrer el anillo desde ese punto en el sentido de las agujas del reloj: el dueño y las réplicas de la clave.

*Diagrama: **El anillo del almacén: cinco nodos, ocho fichas cada uno.** Un círculo con el 0 arriba y las 40 fichas repartidas; cada tramo se pinta del color del nodo cuya ficha lo cierra. Se marcan cuatro claves: `puntos:2` (hash 4.176.007.016, casi al final del círculo), `puntos:15`, `carrito:15` y `stock:3:14`. Una tabla da, para cada una, su lista de preferencia con $N = 3$: `puntos:2` en `n2`, `n3`, `n5`; `puntos:15` en `n1`, `n5`, `n3`; `carrito:15` en `n1`, `n4`, `n5`; `stock:3:14` en `n3`, `n5`, `n1`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-2))

Sigamos una clave. `puntos:2` tiene *hash* 4.176.007.016 (`0xF8E8CF68`), a las 97,2 % del círculo. La ficha anterior en el anillo es de `n4` (4.158.493.837) y la siguiente de `n2` (4.264.839.985), así que su dueño es `n2`. Seguimos en el sentido de las agujas: los siguientes nodos distintos son `n3` y `n5`. Esa es su lista de preferencia, y es la que usará el almacén.

**Teorema 6.2** (movimiento mínimo del anillo). Se agrega un nodo a un anillo de $n$ nodos. Entonces: (a) una clave solo puede cambiar de dueño a favor del nodo nuevo, nunca entre nodos viejos (**monotonía**, *monotonicity*); (b) si las posiciones de las fichas y de las claves son uniformes e independientes, la fracción esperada de claves que cambian de dueño es $1/(n+1)$.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#c6-movimiento).** (a) El dueño de una clave es la primera ficha que se encuentra a partir de su *hash*. Agregar un nodo solo inserta fichas nuevas: las viejas siguen en su lugar. Si ninguna ficha nueva cae entre el *hash* de la clave y su dueño anterior, la primera ficha encontrada sigue siendo la misma. Si alguna cae, la primera que se encuentra es una nueva, y por tanto el dueño nuevo es el nodo agregado. (b) Las fichas de todos los nodos se sortean igual, así que los $n+1$ nodos son intercambiables: cada uno tiene la misma parte esperada del círculo, $1/(n+1)$. Las claves que se mueven son exactamente las que caen en los tramos del nodo nuevo, y con claves uniformes la fracción esperada de claves es la fracción esperada del círculo. $\blacksquare$

∎

Con una sola ficha por nodo, el teorema se cumple solo *en promedio*: el sorteo de cinco posiciones deja tramos muy desiguales. Con $V = 1$ y las 120 claves, la carga en los cinco nodos es `n1` 27, `n2` 43, `n3` 8, `n4` 28 y `n5` 14, cuando lo perfecto es 24 para cada uno. La solución es dar a cada nodo **muchas fichas**: los **nodos virtuales** de Dynamo y Cassandra. Cada nodo físico aparece en muchos puntos del anillo, los tramos se vuelven pequeños y numerosos, y las desigualdades se promedian. Un nodo más potente puede recibir más fichas que uno chico.

Los números del almacén, con $V = 8$ (el valor del curso), son los del diagrama: 40 fichas y, al agregar `n6`, **23 de las 120 claves (19,2 %) cambian de dueño** frente a las 99 de `hash mod N`. Con $V = 1$ son 14 (11,7 %) y con $V = 64$, 16 (13,3 %): las cifras fluctúan alrededor de lo ideal, 20 claves (16,7 %).

*Diagrama: **Claves que cambian de nodo al pasar de 5 a 6 nodos, de 120.** Cuatro barras: `hash mod N`, 99 (82,5 %); anillo con $V = 1$, 14 (11,7 %); con $V = 8$, 23 (19,2 %); con $V = 64$, 16 (13,3 %). Una línea punteada marca lo ideal: 1/6, es decir, 20 claves (16,7 %).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-3))

> **Laboratorio interactivo: Un anillo de hashing consistente: agrega y quita nodos y mira qué fracción de las claves se mueve, comparada con `hash mod N`**
>
> Pulsa «n6 · fuera» con los valores por omisión (cinco nodos, V = 8): 23 de las 120 claves (19,2 %) se mueven con el anillo y 99 (82,5 %) con `hash mod N`. Cambia V a 1 y a 64 y repite: debes ver 14 y 16. Quita después un nodo cualquiera y mira que, en el anillo, solo se mueven las claves de ese nodo. En la caja «Consulta una clave» escribe `puntos:2`, `puntos:15`, `carrito:15` o `stock:3:14` y comprueba sus listas de preferencia.
>
> Las 120 claves son `puntos:1` a `puntos:60` y `carrito:1` a `carrito:60`. La función es MurmurHash3 de 32 bits con semilla 0 sobre la clave en UTF-8; las fichas del nodo `nK` son `murmur3('nK#0')` a `murmur3('nK#V-1')`. Con `hash mod N` el nodo de la clave es el que ocupa la posición `hash mod N` de la lista de nodos ordenada por nombre. El anillo gira desde el 0 (arriba) en el sentido de las agujas del reloj; las claves están en el círculo interior, coloreadas con su dueño, y las que cambiaron de nodo llevan un borde negro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-lab-1

Falta contestar qué tan parejo reparte el anillo según $V$. El segundo laboratorio lo mide de dos maneras: contando las claves que recibe cada nodo y midiendo qué parte del círculo le toca. Con **pocas claves** la comparación engaña: con 120, ni $V = 64$ las reparte parejo (`n2` recibe 36 de 120 cuando lo perfecto es 24), en parte por el azar del muestreo. Con **más claves** se ve la tendencia:

| Claves | $V = 1$ (más cargado / promedio) | $V = 8$ | $V = 64$ | $V = 256$ |
|---|---|---|---|---|
| 120 | 1,79 | 1,75 | 1,50 | 1,42 |
| 1.200 | 2,08 | 1,52 | 1,15 | 1,14 |
| 12.000 | 2,19 | 1,53 | 1,19 | 1,15 |

Un nodo con $V = 1$ puede recibir más del doble del promedio; con $V = 64$, un 15 a 20 % más. Aun así el reparto no llega a ser perfecto: los tramos del círculo son aleatorios, y la desigualdad baja despacio al crecer $V$. Más fichas también hacen más lentas las reparaciones y el rebalanceo; es un compromiso, no un «cuanto más, mejor».

> **Laboratorio interactivo: Cambia el número de nodos virtuales y mira cómo se empareja la carga entre los servidores**
>
> Mueve el deslizador de V (de 1 a 256) con 120 claves: con V = 8 los cinco nodos reciben 21, 42, 25, 20 y 12. Sube a 1.200 y a 12.000 claves y mira cómo la barra de las claves se acerca a la del anillo. Observa también que la gráfica de la derecha, la parte del anillo que le toca a cada nodo, no depende del número de claves, y que baja despacio al subir V.
>
> Cinco nodos, `n1` a `n5`, en el anillo de MurmurHash3 de 32 bits (semilla 0). A la izquierda se cuentan las claves que caen en cada nodo; a la derecha, la fracción del círculo que le toca, que no depende de las claves. Con pocas claves hay además azar de muestreo: por eso conviene subir el número de claves. La línea punteada es el reparto perfecto (1/5).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-lab-2

### Práctica (en la terminal): El anillo del almacén en Python: las listas de preferencia y las claves que se mueven

Vas a calcular con la biblioteca `mmh3` (MurmurHash3) el mismo anillo del diagrama y repetir la cuenta de claves movidas. Usa la carpeta de práctica `distribuidos` del capítulo 5 (si no la tienes, créala con `mkdir` y crea ahí un entorno virtual con `python -m venv .venv`). Instala la biblioteca en el entorno:

```
# Windows (PowerShell)
cd $HOME\distribuidos
.venv\Scripts\python -m pip install mmh3

# macOS y Linux
cd ~/distribuidos
source .venv/bin/activate
pip install mmh3
```

Guarda el programa como `anillo_mmh3.py`:

```
import bisect

import mmh3

def murmur3(clave):
    return mmh3.hash(clave, 0, signed=False)         # MurmurHash3 de 32 bits, semilla 0

def anillo(nodos, v):
    return sorted((murmur3(f"{n}#{i}"), n) for n in nodos for i in range(v))

def preferencia(toks, clave, n=3):
    posiciones = [t for t, _ in toks]
    i = bisect.bisect_left(posiciones, murmur3(clave)) % len(toks)
    lista = []
    while len(lista) < n:
        nodo = toks[i % len(toks)][1]
        if nodo not in lista:
            lista.append(nodo)
        i += 1
    return lista

cinco = ["n1", "n2", "n3", "n4", "n5"]
anillo5 = anillo(cinco, 8)
print("40 fichas en el anillo; las tres primeras:", anillo5[:3])
for clave in ["puntos:2", "puntos:15", "carrito:15", "stock:3:14"]:
    print(f"{clave:<11} hash {murmur3(clave):>10}  réplicas: {preferencia(anillo5, clave)}")

claves = [f"puntos:{i}" for i in range(1, 61)] + [f"carrito:{i}" for i in range(1, 61)]
for v in (1, 8, 64):
    antes, despues = anillo(cinco, v), anillo(cinco + ["n6"], v)
    movidas = sum(preferencia(antes, c, 1) != preferencia(despues, c, 1) for c in claves)
    print(f"V={v:<2}: al agregar n6 se mueven {movidas} de {len(claves)} claves ({movidas / len(claves):.1%})")
movidas = sum(murmur3(c) % 5 != murmur3(c) % 6 for c in claves)
print(f"hash mod N, de 5 a 6 nodos: se mueven {movidas} de {len(claves)} claves ({movidas / len(claves):.1%})")
```

```
# Windows (PowerShell)
.venv\Scripts\python anillo_mmh3.py

# macOS y Linux
python anillo_mmh3.py
```

1. Cambia el 8 de `anillo(cinco, 8)` por 1 y mira cómo cambian las listas de preferencia.
2. Agrega `"n6"` a la lista `cinco` y vuelve a imprimir las listas: ¿qué clave cambió de réplicas?
3. Cambia 60 por 600 en los dos `range` de `claves` y mira cuántas claves se mueven ahora.

**Qué observar:** que `puntos:2` da `['n2', 'n3', 'n5']`, `puntos:15` da `['n1', 'n5', 'n3']`, `carrito:15` da `['n1', 'n4', 'n5']` y `stock:3:14` da `['n3', 'n5', 'n1']`; que al agregar `n6` se mueven 14, 23 y 16 claves con V = 1, 8 y 64 (Python escribe 11.7 %, con punto) frente a 99 de 120 (82.5 %) con `hash mod N`; y que `hash mod N` mueve casi todo aunque la función de *hash* sea buena: lo que importa es cómo se usa su resultado.

## Rebalancear sin detener el sistema

Los clústeres crecen, se encogen y pierden nodos. El **rebalanceo** (*rebalancing*) es mover particiones entre nodos para que la carga y los datos queden parejos. Tiene tres requisitos: después, la carga debe repartirse bien; durante, el sistema debe seguir leyendo y escribiendo; y debe mover **solo lo necesario**, para no saturar la red ni los discos. `hash mod N` incumple el tercero (mueve 82,5 %); el anillo cumple los tres.

Hay tres estrategias de particiones, y los sistemas reales combinan ideas:

- **Número fijo de particiones, muchas más que nodos.** Se crean, por ejemplo, 16.384 particiones desde el principio y lo que se mueve entre nodos son particiones enteras. Es el caso de Redis Cluster (16.384 ranuras), de Elasticsearch (el número de fragmentos primarios se fija al crear el índice), de Kafka (particiones por tema) y de Couchbase. Es simple, pero el número tiene que elegirse bien desde el principio.
- **Particiones dinámicas.** Una partición que crece demasiado se **parte** en dos, y dos pequeñas se **unen**. Es lo que hacen Bigtable y HBase (con los *tablets* y *regions*), CockroachDB y MongoDB (con los *chunks*). Se adapta a los datos, no al número de nodos.
- **Proporcional a los nodos.** Cada nodo tiene un número fijo de fichas, y al llegar uno nuevo toma fichas de los demás. Es el anillo de Cassandra.

El proceso para agregar un nodo es parecido en todas, y lo muestra el diagrama: el nodo nuevo anuncia sus fichas; los dueños actuales de los tramos que pasan a él le **transmiten** esos datos en segundo plano, con un límite de velocidad para no ahogar la producción; mientras tanto, el dueño oficial sigue siendo el viejo, que atiende las lecturas y sigue recibiendo las escrituras, y las copia también al nodo nuevo para que no se pierda ninguna; cuando el nodo nuevo está al día, el mapa de dueños cambia **de una sola vez**, las peticiones empiezan a ir al nodo nuevo y los viejos borran lo que ya no les toca. Si hubiera un momento en que dos nodos se creyeran dueños de la misma clave, aparecería un problema parecido al cerebro dividido del capítulo 5; por eso hay dos caminos para el mapa. Uno es **atómico y acordado**: el cambio de dueño lo decide un servicio de coordinación (capítulos 9 y 13) y todos ven el mismo mapa. El otro es **eventual y tolerado con redirecciones**: el mapa se propaga por rumor (capítulo 4) y quien tiene un mapa viejo recibe una redirección (más abajo).

*Diagrama: **Agregar `n6` sin detener el almacén.** Cuatro líneas de tiempo: el cliente `c1` y los nodos `n1`, `n2` y `n6` (nuevo). ① `n6` se une y anuncia sus fichas a `n1` y `n2`. ② Los dueños anteriores le transmiten, en segundo plano (líneas punteadas), las claves de los tramos que pasan a `n6`. ③ Un `put` de `c1` en una clave que se está moviendo va a `n1`, que sigue siendo el dueño, y también se copia a `n6`; un `get` lo contesta `n1`. ④ `n6` avisa que está listo. ⑤ El mapa cambia y `c1` empieza a leer de `n6`. ⑥ `n1` y `n2` borran lo que ya no les toca.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-4))

¿Rebalancear solo o con un humano? Algunos sistemas lo hacen **automático** (rápido y sin intervención), pero junto con un detector de fallas es peligroso: un nodo lento por exceso de carga parece muerto, el sistema reparte su carga entre los demás, los sobrecarga y desata una cascada. Muchos sistemas proponen el cambio de mapa y esperan que un operador lo apruebe, o limitan cuánto se mueve a la vez. Y con réplicas hay más movimiento: al agregar `n6` al almacén con $N = 3$, **60 de las 120 claves** (la mitad, $N/6$) tienen ahora una réplica en `n6`, y la lista de `puntos:15` pasó de `n1`, `n5`, `n3` a `n1`, `n5`, `n6`.

## Claves calientes y cómo repartirlas

El *hash* reparte parejo **las claves**, no **la carga**. Si una sola clave recibe la mitad de las peticiones, cae en un solo nodo (más sus réplicas) sin importar cuántos nodos haya. Es el caso de la cuenta con millones de seguidores, del producto en oferta que todos ponen en el carrito o de un contador global que cada petición incrementa. Agregar nodos no ayuda.

Hay cuatro maneras de atacarlo, de más simple a más costosa:

1. **Una caché delante.** Si la clave se lee mucho más de lo que se escribe, una caché la sirve sin tocar al nodo ([Backend y APIs](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html)).
2. **Repartir las lecturas entre las réplicas** de la clave, a cambio de leer datos algo viejos (capítulo 5).
3. **Partir la clave en varias.** Se le agrega un sufijo al azar: en lugar de `promo:hoy`, se escribe en `promo:hoy#0`, `promo:hoy#1`, `promo:hoy#2` o `promo:hoy#3`, elegido al azar en cada escritura. Con el anillo de $V = 8$, esas cuatro claves caen en `n2`, `n2`, `n5` y `n4`: la carga, que era toda de `n2`, queda mitad en `n2`, un cuarto en `n5` y un cuarto en `n4`. El costo es que **leer** exige consultar las cuatro y juntar los resultados, así que solo sirve para datos que se pueden combinar: un contador (se suman), un conjunto (se unen). Los **CRDT** (*Conflict-free Replicated Data Types*, tipos de datos replicados sin conflicto) del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html) son los tipos de datos hechos para eso.
4. **Aceptar que es una sola.** El último Pastel de zanahoria de Mirador (`stock:3:14`) no se puede dividir en cuatro: es un dato con una regla («nunca menos de cero») que exige un orden único de las compras. Para esos casos hace falta consenso (capítulo 9) o transacciones (capítulo 11), no más trozos.

Los puntos calientes por rango se resuelven de otro modo: prefijar la clave con un número de cubeta (`17#pedido:2026-03-31…`) que reparta las escrituras de un mismo instante, o partir antes de tiempo el rango que se está calentando. Algunos sistemas detectan los rangos calientes y los parten solos.

## Encaminar una petición: quién sabe dónde está cada clave

Con las claves repartidas, una petición `get(carrito:15)` debe llegar al nodo correcto. Es el problema del **encaminamiento** (*request routing*), y tiene tres respuestas:

1. **Cualquier nodo recibe y reenvía.** El cliente habla con un nodo al azar; si no es el dueño, la petición salta al que sí lo es. Todos los nodos conocen el mapa. Es el modo de Dynamo y Cassandra, donde el nodo que recibe actúa de **coordinador**.
2. **Una capa de enrutamiento.** Un servidor intermedio guarda el mapa y manda cada petición. Es `mongos` en MongoDB, `vtgate` en Vitess, o un proxy.
3. **El cliente conoce el mapa.** El cliente guarda la asignación y va directo, sin saltos intermedios. Es Redis Cluster con sus clientes «conscientes del clúster» y Kafka, cuyo cliente pide a un nodo los metadatos de qué nodo lidera cada partición.

*Diagrama: **Tres maneras de saber adónde ir.** Tres columnas, cada una con el trayecto de un `get` de `carrito:15` cuyo dueño es `n1`. Izquierda: `c1` le pregunta a `n3`, que no es el dueño y lo reenvía a `n1`; la respuesta vuelve a `c1`. Centro: `c1` habla con un enrutador que tiene el mapa y que lo manda a `n1`. Derecha: `c1` tiene el mapa y va directo a `n1`; si el mapa está viejo, el nodo contesta una redirección (`MOVED`) y el cliente lo actualiza.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-5))

Queda la pregunta incómoda: ¿cómo se mantiene al día el mapa? Cuando se mueve una partición, los clientes, enrutadores y nodos tienen mapas viejos por un rato. Se resuelve de dos maneras: o los nodos se enteran por **rumor** (*gossip*, capítulo 4), como en Dynamo y Cassandra; o el mapa vive en un **servicio de coordinación** (ZooKeeper o etcd, capítulos 9 y 13) que los demás consultan y observan. Y se tolera el mapa viejo con redirecciones: en Redis Cluster, el nodo que recibe una clave que no es suya contesta `-MOVED 3999 127.0.0.1:6381` (el número es la ranura y la dirección es el dueño nuevo) y el cliente actualiza su mapa; `-ASK` redirige solo esa petición al nodo de destino (el cliente le envía `ASKING`) sin cambiar el mapa, mientras la ranura aún se está moviendo; solo `-MOVED` actualiza el mapa.

Redis Cluster usa la estrategia de número fijo de particiones: la clave se pasa por **CRC16** (una función de suma de verificación) y se toma el resto de dividir entre **16.384**, lo que da una de 16.384 **ranuras** (*hash slots*); cada nodo tiene un conjunto de ranuras. Las claves con una **etiqueta** entre llaves, como `{cliente:15}.carrito` y `{cliente:15}.puntos`, calculan su ranura solo con lo que va dentro, de modo que caen en el mismo nodo y se pueden usar juntas en una operación de varias claves.

### Práctica (en la terminal): Las 16.384 ranuras de Redis Cluster calculadas a mano

Vas a calcular la ranura de las claves del almacén con la misma fórmula de Redis Cluster (`CRC16(clave) mod 16384`) y ver qué hacen las etiquetas. No necesitas Redis: Python trae la función en `binascii.crc_hqx`. Repartiremos las ranuras en tres nodos A, B y C. Guarda el programa como `ranuras_redis.py` en la carpeta `distribuidos`:

```
import binascii

RANURAS = 16384
NODOS = {"A": range(0, 5461), "B": range(5461, 10923), "C": range(10923, 16384)}

def ranura(clave):
    """CRC16 (variante XMODEM) de la clave módulo 16384; si hay {etiqueta}, solo cuenta lo de adentro."""
    i, j = clave.find("{"), clave.find("}")
    if i != -1 and j > i + 1:
        clave = clave[i + 1:j]
    return binascii.crc_hqx(clave.encode(), 0) % RANURAS

def dueno(clave):
    r = ranura(clave)
    return next(n for n, rango in NODOS.items() if r in rango)

print("CRC16 de '123456789':", hex(binascii.crc_hqx(b"123456789", 0)), "(el valor de referencia es 0x31c3)")
print("somekey               ranura", ranura("somekey"), "(la documentación de Redis da 11058)")
for clave in ["puntos:2", "puntos:15", "carrito:15", "stock:3:14"]:
    print(f"{clave:<22} ranura {ranura(clave):>5}  nodo {dueno(clave)}")
print("--- con etiquetas {...}, las claves de un mismo cliente caen en la misma ranura")
for clave in ["{cliente:15}.carrito", "{cliente:15}.puntos", "cliente:15.carrito", "foo{hash_tag}"]:
    print(f"{clave:<22} ranura {ranura(clave):>5}  nodo {dueno(clave)}")
```

```
# Windows (PowerShell)
.venv\Scripts\python ranuras_redis.py

# macOS y Linux
python3 ranuras_redis.py
```

1. Agrega tus propias claves a la lista y mira en qué nodo caen.
2. Cambia el reparto `NODOS` para que `C` tenga solo la mitad de las ranuras que tiene ahora.

**Qué observar:** que el valor de comprobación de CRC16 es `0x31c3` y que `somekey` da 11058 (los dos coinciden con la especificación y la documentación de Redis); que `puntos:2` cae en la ranura 14042 (nodo C), `puntos:15` en la 9852 (B), `carrito:15` en la 11910 (C) y `stock:3:14` en la 1344 (A); que `{cliente:15}.carrito` y `{cliente:15}.puntos` caen en la misma ranura, la 5499, mientras que `cliente:15.carrito`, sin llaves, cae en otra (la 13051); y que `foo{hash_tag}` da 2515, otro valor de la documentación.

## El almacén clave-valor, versión 3: particiones replicadas

La **versión 3** del almacén une los capítulos 5 y 6: **cinco nodos**, `n1` a `n5`, en un anillo de *hashing* consistente con $V = 8$, y cada clave guardada en $N = 3$ de ellos (su lista de preferencia), con $R = 2$ y $W = 2$. La partición no es un nodo, sino un tramo del anillo con sus tres réplicas.

| Clave | Hash | Réplicas (N = 3) |
|---|---|---|
| `puntos:2` | 4.176.007.016 | `n2`, `n3`, `n5` |
| `puntos:15` | 381.299.749 | `n1`, `n5`, `n3` |
| `carrito:15` | 2.961.564.575 | `n1`, `n4`, `n5` |
| `stock:3:14` | 2.283.846.615 | `n3`, `n5`, `n1` |

Un `put` va a un nodo cualquiera, el **coordinador** (*coordinator*), que calcula la lista de preferencia de la clave y la manda a sus tres réplicas; confirma cuando responden dos. Un `get` pide a las réplicas y se queda con la versión mayor, igual que en el capítulo 5. Lo nuevo es el **quórum relajado** (*sloppy quorum*) **con aviso** (*hinted handoff*): si una de las tres réplicas está caída (en la figura, `n4`), el coordinador deja la copia en el siguiente nodo del anillo que no es réplica (`n2`) con una nota «esto es para `n4`», y cuando `n4` vuelve, `n2` se la entrega. La nota no cuenta como confirmación: aquí hicieron falta `n1` y `n5`.

*Diagrama: **`put(carrito:15)` con `n4` caído.** Cinco líneas de tiempo: `c1`, el coordinador `n1`, `n4` (caído), `n5` y `n2`. `c1` manda el `put` a `n1`, que lo aplica y lo copia a `n4` (el mensaje se pierde, ✕) y a `n5`. `n5` confirma; con `n1` son dos de tres, y `n1` contesta OK a `c1`. Después `n1` guarda en `n2` el dato con un aviso para `n4`. Cuando `n4` vuelve, `n2` se lo entrega y `n4` lo aplica.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-6))

Qué ganamos y qué no, respecto de la versión 2:

- **Capacidad.** Cada nodo guarda las claves de tres de cada cinco: con las 120 claves, entre 59 y 79 copias por nodo de las 360 que hay (lo ideal es 72). Los cinco nodos guardan $5/3 \approx 1{,}67$ veces lo que cabe en uno. Con más nodos la proporción mejora: es $n/N$.
- **Carga.** Las escrituras de claves distintas van a grupos distintos de nodos.
- **Crecer.** Agregar `n6` mueve las claves que le tocan (60 de 120 reciben una réplica en `n6`) sin tocar al resto.
- **Fallas.** Si cae un nodo, cada clave conserva al menos dos réplicas y el quórum $R = W = 2$ sigue sirviendo. Si caen dos a la vez, algunas claves se quedan sin quórum: con `n2` y `n3` caídos, 36 de las 120 (30 %), entre ellas `puntos:2`, tienen una sola réplica viva; con `n4` y `n5`, 22 (18,3 %). `carrito:15`, con `n1`, `n4` y `n5`, pierde dos réplicas en el segundo caso.
- **Lo que sigue faltando.** Seguimos sin líder ni orden global; las lecturas con quórum no son linealizables (capítulo 5); y `puntos:2` y `puntos:15` ahora viven en grupos distintos de nodos, así que la transferencia de Simón Ríos a Cecilia Salazar es una operación entre dos particiones, que el capítulo 11 resuelve con confirmación en dos fases sobre grupos de Raft. Para `stock:3:14` hace falta el consenso del capítulo 9.

## La idea clave

Particionar es partir el conjunto de claves en trozos y poner cada uno en un nodo distinto para crecer en capacidad y rendimiento; se combina con la replicación, que copia cada trozo. **Por rango** conserva el orden (consultas por rango baratas) pero arriesga puntos calientes; **por hash** reparte parejo y pierde el orden. Con `hash mod N`, agregar un nodo mueve casi todo (99 de 120 claves, 82,5 %); con **hashing consistente** solo se mueve la parte que le toca al nodo nuevo (alrededor de 1/6), porque las claves solo cambian de dueño a favor del nodo agregado, y los **nodos virtuales** parejan la carga. Rebalancear es transmitir los datos en segundo plano y cambiar el mapa de una sola vez. Una clave caliente no se arregla con más nodos: se parte en varias, si sus datos se pueden combinar, o se coordina. Y el mapa de dueños debe estar al alcance de quien manda una petición, con redirecciones para tolerar mapas viejos.

## Pruébate

### Pruébate

- **¿Por qué `hash mod N` mueve el 82,5 % de las claves al pasar de 5 a 6 nodos, y cuánto sería lo ideal?**
  Respuesta: Porque cambia el divisor, y casi todo resto cambia con él (en teoría se mueve $n/(n+1) = 5/6$). Lo ideal es mover solo lo que le toca al nodo nuevo, $1/6 \approx 16{,}7\,\%$, unas 20 de las 120 claves.
- **En el anillo de $V = 8$, ¿cuál es el dueño de `puntos:2` y cuáles son sus dos réplicas?**
  Respuesta: Su dueño es `n2` (la primera ficha igual o mayor que 4.176.007.016, la de 4.264.839.985); sus réplicas son los siguientes nodos distintos del anillo: `n3` y `n5`.
- **¿Por qué al agregar un nodo al anillo una clave nunca pasa de un nodo viejo a otro nodo viejo?**
  Respuesta: Porque agregar un nodo solo inserta fichas nuevas. La primera ficha que una clave encuentra a partir de su *hash* o es la que ya encontraba o es una nueva, que es del nodo agregado (monotonía).
- **¿Para qué sirven los nodos virtuales si el anillo ya reparte por *hash*?**
  Respuesta: Con una sola ficha por nodo los tramos del círculo salen muy desiguales: con $V = 1$ y 120 claves, un nodo recibió 43 y otro 8. Con muchas fichas por nodo los tramos pequeños se promedian y la carga se empareja, y un nodo más potente puede recibir más fichas.
- **Un contador de visitas recibe 30.000 incrementos por segundo y cada nodo aguanta 10.000. ¿Sirve agregar nodos? ¿Qué sí sirve?**
  Respuesta: No: el *hash* lleva todos los incrementos de una clave al mismo nodo. Sirve partirla en $K$ claves con sufijo al azar, con $K$ de 8 a 16: cada una recibe de 1.875 a 3.750 por segundo y, en promedio, ningún nodo pasa de 10.000 aunque alguno reciba dos sufijos. Con $K = 4$ no alcanza: dos sufijos en un mismo nodo ya suman 15.000. Se suman al leer, porque un contador se puede combinar.
- **¿Qué hace un cliente de Redis Cluster que recibe `-MOVED 3999 127.0.0.1:6381`?**
  Respuesta: Actualiza su mapa (la ranura 3999 ahora es del nodo en esa dirección) y repite la petición contra ese nodo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *hashing* de encuentro (*rendezvous hashing* o HRW) y el *jump consistent hash* (Lamping y Veach, 2014), y cuándo se prefieren al anillo?
   Pista: busca «rendezvous hashing highest random weight» y «jump consistent hash».
2. ¿Por qué Cassandra bajó el número de fichas por nodo por omisión (`num_tokens`) en la versión 4.0, y qué cambia con un algoritmo de asignación de fichas?
   Pista: busca «Cassandra num_tokens 16 allocate_tokens_for_keyspace».
3. En un sistema por rangos como CockroachDB, ¿qué criterios (tamaño, carga) disparan la partición de un rango y cómo se elige el nodo al que va la mitad nueva?
   Pista: busca «CockroachDB range split load-based rebalancing».
4. ¿Por qué Cassandra desaconseja los índices secundarios clásicos en columnas con muchos valores distintos y qué los reemplaza (vistas materializadas, índices SAI, *Storage-Attached Indexes*)?
   Pista: busca «Cassandra secondary index SAI materialized views».
5. ¿Qué pasa si la ventana de actividad del balanceador de MongoDB es corta frente al ritmo de ingreso de una clave de *shard* monótona?
   Pista: busca «MongoDB shard key monotonically increasing balancer window».

## Para saber más

### Para saber más

- [Karger y otros, «Consistent Hashing and Random Trees» (1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) · el artículo original del hashing consistente, en inglés
- [Dynamo: el almacén clave-valor de alta disponibilidad de Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · el particionado, los nodos virtuales y la lista de preferencia, en inglés
- [Cassandra: Dynamo](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) · el anillo, los nodos virtuales y la elección de réplicas, en inglés
- [Bigtable: un sistema de almacenamiento distribuido para datos estructurados](https://research.google.com/archive/bigtable-osdi06.pdf) · el particionado por rango con tablets, en inglés
- [Especificación de Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · las 16.384 ranuras, las etiquetas y las redirecciones MOVED y ASK, en inglés
- [MongoDB: sharding](https://www.mongodb.com/docs/manual/sharding/) · claves de shard por rango y por hash, chunks y balanceador, en inglés
- [Martin Kleppmann, Designing Data-Intensive Applications](https://dataintensive.net/) · el capítulo 6 trata el particionado con más detalle, en inglés
