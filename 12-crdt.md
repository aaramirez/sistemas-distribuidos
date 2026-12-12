---
titulo: "CRDT: datos que convergen sin coordinarse"
curso: "Sistemas distribuidos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# CRDT: datos que convergen sin coordinarse

*El consenso da una sola historia, pero obliga a esperar a una mayoría. Un teléfono sin señal, o tres regiones a 20, 30 y 45 ms de distancia, no pueden esperar así cada vez que alguien agrega un café al carrito. Este capítulo explica los tipos de datos replicados sin conflicto (CRDT): estructuras diseñadas para que cada réplica acepte cambios por su cuenta y, al mezclarse, todas lleguen al mismo estado sin importar el orden ni las repeticiones. Se ven los contadores, el conjunto con marcas observadas, el texto colaborativo y el costo que se paga a cambio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cuando no se puede esperar al consenso: sin conexión y en varias regiones

Hasta aquí, cada vez que el almacén quería una sola verdad, pagaba con una mayoría: un quórum en el [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html), Raft en el [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html), dos fases entre particiones en el [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html). Eso tiene dos costos. El primero es la **latencia**: con réplicas en tres regiones (Norte, Ciudad Ejemplo y Sur), cuyos tiempos de ida y vuelta son de 20 ms entre Ciudad Ejemplo y Norte, 30 ms entre Ciudad Ejemplo y Sur y 45 ms entre Norte y Sur, cada escritura que espera a una mayoría de tres paga como mínimo 20 ms (desde Norte o Ciudad Ejemplo) o 30 ms (desde el Sur). El segundo es la **disponibilidad**: sin mayoría, no se escribe. Y hay clientes que simplemente no tienen red: la app del cliente 15 en un teléfono dentro del metro quiere agregar un Croissant a `carrito:15` y que se vea ya, no dentro de un minuto.

*Diagrama: **Cuando no se puede esperar.** Tres regiones del almacén con sus tiempos de ida y vuelta: Ciudad Ejemplo–Norte, 20 ms; Ciudad Ejemplo–Sur, 30 ms; Norte–Sur, 45 ms. Con consenso, cada escritura espera a una mayoría (20 ms o más) y se detiene sin ella. Con un CRDT, cada región escribe al instante en su copia, y un teléfono sin red también, y las copias se mezclan cuando se pueden hablar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-1))

La alternativa es la del lado «disponible» del teorema CAP (*consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones; [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html)): cada réplica **acepta la escritura en su copia y la propaga después**. El precio es que dos réplicas pueden cambiar el mismo dato a la vez, y al juntarse hay que decidir qué queda. Ya vimos la salida torpe en el [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html): «el último que escribe gana» con la hora del sistema. Si el reloj de `n2` va 50 ms atrasado, la caja que quita el Capuchino del carrito pierde contra la app que agrega un Croissant, y el cambio de la caja desaparece sin aviso. Los **CRDT** (*conflict-free replicated data types*, tipos de datos replicados sin conflicto) cambian la pregunta: en lugar de resolver los conflictos después con una regla, se **diseña el tipo de dato para que no pueda haber conflicto**: cualquier par de versiones se puede mezclar y el resultado no depende de quién mezcla primero.

> **Imagínalo así.** Piensa en dos personas con una libreta de compras cada una, que salen a comprar por separado y se encuentran al volver. Si cada libreta es una lista que se reescribe entera, hay que escoger una y perder la otra. Pero si cada una **solo agrega líneas con su firma** («leche, de Ana», «pan, de Luis») y para quitar algo **tacha una línea ya existente**, al juntarse basta unir las dos libretas: no importa quién llegue primero ni cuántas veces se copien, el resultado es el mismo. Un CRDT es una libreta diseñada así.

## Consistencia eventual fuerte (Shapiro y otros, 2011)

La **consistencia eventual** (*eventual consistency*) del [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html) promete poco: si dejan de llegar escrituras, las réplicas acabarán iguales. No dice cómo, y muchos sistemas la cumplen con reglas que descartan cambios, o con reversiones que el usuario ve. Marc Shapiro y sus colegas (2011) formularon una versión más fuerte, que es la que los CRDT garantizan.

**Definición 12.1** (consistencia eventual fuerte). Un sistema replicado tiene **consistencia eventual fuerte** (*strong eventual consistency*, SEC) si cumple:

1. **Entrega eventual:** toda actualización aplicada en una réplica correcta llega a todas las réplicas correctas.
2. **Terminación:** toda actualización termina de aplicarse.
3. **Convergencia fuerte:** dos réplicas correctas que han recibido **el mismo conjunto de actualizaciones** tienen **el mismo estado**, sin más coordinación y sin importar el orden en que las recibieron.

La tercera condición es la diferencia: no hay «eventualmente» ni ronda de reconciliación, el estado queda determinado por **qué** se recibió y no por **cuándo**. Observa lo que **no** pide: ni orden total, ni mayoría, ni elección de líder. Solo pide que las actualizaciones lleguen (la difusión confiable del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html)). Por eso SEC es alcanzable con disponibilidad total: es lo más fuerte que se puede ofrecer sin coordinación entre réplicas. No es la fuerza del consenso: dos réplicas pueden estar un rato en estados distintos, y hay propiedades (como «el saldo nunca es negativo») que no se pueden mantener así, como se verá al final.

## CRDT basados en estado: semirretículos y la unión que siempre converge

La primera familia, la de los CRDT **basados en estado** (*state-based*, también llamados convergentes, CvRDT), se apoya en una estructura matemática simple. Un **semirretículo** (*join-semilattice*) es un conjunto de estados con un orden parcial $\sqsubseteq$ (el de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html)) en el que cualquier par de estados $a, b$ tiene una **cota superior mínima** (*least upper bound*), que se escribe $a \sqcup b$: el menor estado que está por encima de los dos.

**Definición 12.2** (CRDT de estado). Un **CRDT basado en estado** es un conjunto de estados $S$ con una relación de orden $\sqsubseteq$ y una mezcla $\sqcup$ tales que:

1. $(S, \sqsubseteq)$ es un semirretículo y $\sqcup$ calcula la cota superior mínima; por tanto, $\sqcup$ es **conmutativa** (*commutative*: $a \sqcup b = b \sqcup a$), **asociativa** (*associative*: $(a \sqcup b) \sqcup c = a \sqcup (b \sqcup c)$) e **idempotente** (*idempotent*: $a \sqcup a = a$).
2. Cada actualización local es **inflacionaria**: lleva el estado $s$ a uno $s'$ con $s \sqsubseteq s'$.
3. Cada réplica envía su estado, y quien lo recibe lo reemplaza por la mezcla de su estado con el recibido.

El ejemplo más pequeño es un conjunto al que solo se agrega: los subconjuntos de $\{a, b, c\}$ ordenados por inclusión, con la unión como mezcla.

*Diagrama: **Un semirretículo: los subconjuntos de {a, b, c}.** El orden es la inclusión: abajo, el conjunto vacío; luego los de un elemento, los de dos y arriba el de tres. La mezcla de dos estados es su unión, su cota superior mínima: $\{a\} \sqcup \{b\} = \{a, b\}$ y $\{a, b\} \sqcup \{b, c\} = \{a, b, c\}$. A la derecha, las tres leyes que la hacen converger: conmutativa, asociativa e idempotente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-2))

**Teorema 12.3** (convergencia de los CRDT de estado). Si todas las réplicas parten del mismo estado, cambian solo con actualizaciones inflacionarias y se mezclan con $\sqcup$, y el estado de cada réplica termina por llegar (directa o indirectamente) a todas las demás, entonces las réplicas convergen: dos réplicas que han incorporado las mismas actualizaciones tienen el mismo estado.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#c12-convergencia).** Como cada actualización y cada mezcla llevan el estado de una réplica a otro mayor o igual, el estado actual de una réplica $r$ es mayor o igual que todos los estados que $r$ ha tenido o que ha recibido de otras. Más aún, es exactamente la cota superior mínima del conjunto $H_r$ de todos los estados producidos por actualizaciones locales que están en su historia causal: una actualización local produce un estado mayor que el anterior, y una mezcla con $q$ lo reemplaza por la cota superior mínima de ambos, que incluye la historia de $q$. Esa cota depende solo del **conjunto** $H_r$, porque $\sqcup$ es conmutativa (no importa el orden), asociativa (no importa cómo se agrupe) e idempotente (no importa cuántas veces llegue lo mismo). Si $r$ y $s$ han incorporado las mismas actualizaciones, $H_r = H_s$ y por tanto sus estados coinciden. $\blacksquare$

∎

Con esta idea se construye el **contador de solo crecimiento** (*G-Counter*): en vez de un número, cada réplica guarda un vector con **una casilla por réplica**, y solo escribe en la suya. El valor es la suma del vector, y la mezcla toma el **máximo casilla por casilla**, que es la cota superior mínima de dos vectores. Para poder restar, el **contador PN** (*PN-Counter*) lleva dos: $P$, lo sumado, y $N$, lo restado; su valor es $\sum P - \sum N$. Así se guardan los puntos de Simón en tres réplicas (`n1`, `n2` y `n3`, con vectores en ese orden): empiezan con $P = [354, 0, 0]$ y $N = [0, 0, 0]$, valor 354. Sin conexión, `n1` suma 50, `n2` resta 300 y `n3` resta 300. Al mezclar, $P = [404, 0, 0]$ y $N = [0, 300, 300]$ en las tres: el valor es **−196**, que es 354 + 50 − 300 − 300. Un aviso: en el almacén del curso `puntos:2` no vive así, sino en el grupo Raft del capítulo 11. Imagina, solo para este ejemplo, que los puntos se guardaran como un CRDT en vez de en ese grupo; allí la partición A habría rechazado el segundo retiro, porque quedaban 54 puntos.

*Diagrama: **Un contador PN en tres réplicas.** Los puntos de Simón empiezan en 354 ($P = [354, 0, 0]$, $N = [0, 0, 0]$). Sin conexión, `n1` suma 50, `n2` resta 300 y `n3` resta 300. `n1` recibe el estado de `n2` (valor 104) y el de `n3` (valor −196); `n2` y `n3` reciben el de `n1`. Las tres terminan con $P = [404, 0, 0]$, $N = [0, 300, 300]$ y valor −196. El saldo negativo es resultado legítimo de operaciones concurrentes: ningún CRDT puede impedirlo. (Ejemplo solo de este capítulo: en el almacén, `puntos:2` vive en un grupo Raft.)* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-3))

Dos cosas conviene notar. La primera: **mezclar es idempotente**, así que no importa que un mensaje se pierda y se reenvíe, ni que llegue dos veces. La segunda: enviar el estado entero es caro si el estado es grande. Hay variantes que solo envían lo que cambió (los CRDT de **diferencias de estado**, *delta-state*), pero la idea es la misma.

## CRDT basados en operaciones: operaciones que conmutan

La segunda familia envía **operaciones** en vez de estados. Los CRDT **basados en operaciones** (*operation-based*, o conmutativos, CmRDT) funcionan así: la réplica aplica la operación localmente (por ejemplo, «incrementar 50») y la difunde a las demás, que la aplican al recibirla. Para que converja, hacen falta dos condiciones: que las operaciones **concurrentes conmuten** (aplicarlas en cualquier orden da el mismo estado) y que la red entregue cada operación **exactamente una vez** y respetando el orden causal entre las que dependen una de otra, es decir, una difusión causal confiable como la del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html).

**Teorema 12.4** (convergencia de los CRDT de operaciones). Si toda operación llega exactamente una vez a cada réplica, las operaciones que dependen causalmente una de otra se entregan en ese orden y las operaciones concurrentes conmutan, entonces las réplicas que han recibido las mismas operaciones tienen el mismo estado.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#c12-operaciones).** Sea $O$ el conjunto de operaciones recibidas. Cada réplica las aplica en un orden que respeta la causalidad, es decir, en una extensión lineal del orden parcial «ocurrió antes» (el del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)). Dos extensiones lineales del mismo orden parcial se pueden transformar una en otra intercambiando de a pares adyacentes que no están ordenados entre sí, es decir, concurrentes. Como las operaciones concurrentes conmutan, cada intercambio deja el estado igual, y por tanto las dos extensiones llevan al mismo estado final. $\blacksquare$

∎

*Diagrama: **CRDT de estado y de operaciones.** A la izquierda, los de estado: viaja el estado, la entrega puede perderse, repetirse o llegar desordenada porque $a \sqcup a = a$, y el costo es el tamaño del estado. A la derecha, los de operaciones: viaja la operación, que debe entregarse exactamente una vez y en orden causal; los mensajes son chicos pero la red es más exigente, y una operación repetida, como un incremento, se cuenta dos veces.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-4))

Ninguna familia es mejor: son equivalentes en poder expresivo (cada una se puede simular con la otra) y se eligen por el costo. Los de estado sirven con una red mala y estados chicos; los de operaciones con una red que ya da difusión causal y estados grandes, como un documento de texto.

## Contadores, registros «el último gana» y el conjunto con marcas observadas (OR-Set)

Con estas piezas se arma el catálogo de CRDT que usa cualquier almacén.

**Contadores.** El G-Counter y el PN-Counter de arriba. Sirven para «me gusta», visitas, pedidos por hora. **No sirven** si hay un límite: el almacén guarda `stock:3:14 = 1`, el último Pastel de zanahoria de Mirador; dos cajas que venden «el último» a la vez, cada una en su réplica, llegan a −1 al mezclar, y el contador no puede evitarlo.

**Registro «el último gana»** (*last-writer-wins register*, LWW). Guarda un valor con una marca $(t, \text{réplica})$ y la mezcla se queda con la mayor. Es un CRDT, porque tomar el máximo es conmutativo, asociativo e idempotente. Pero **pierde escrituras**: la del perdedor desaparece. Y si $t$ viene de relojes físicos, el problema del capítulo 3 reaparece. Con un reloj de Lamport, al menos el orden respeta la causalidad. Una alternativa es el **registro multivalor** (*multi-value register*), que conserva **todos** los valores concurrentes y deja que la aplicación escoja, como las versiones hermanas de Dynamo en el capítulo 5.

**Conjunto con marcas observadas** (*observed-remove set*, OR-Set). El carrito de la app es un conjunto, y un conjunto es difícil: ¿qué significa «quitar» si otra réplica agrega a la vez? Un conjunto ingenuo que guarda solo los elementos no puede mezclarse bien. El OR-Set resuelve así: cada **alta** crea una **etiqueta única** (réplica y número, por ejemplo `n1:1`), de modo que el conjunto guarda pares (elemento, etiqueta). **Quitar** un elemento tacha las etiquetas que esa réplica **había visto**, y solo esas. Un elemento está en el conjunto si tiene alguna etiqueta no tachada. La mezcla une las altas y une las bajas.

*Diagrama: **El OR-Set en `carrito:15`.** Todas parten con el Capuchino y su etiqueta `n1:1`. Sin conexión, `n1` agrega un Croissant (`n1:2`); `n2` quita el Capuchino, tachando `n1:1`, la etiqueta que vio; y `n3` agrega otro Capuchino con la etiqueta nueva `n3:1`. Al mezclar se unen altas y bajas: `n1:1` queda tachada, pero `n3:1` nunca fue vista por quien quitó, así que sobrevive. El carrito final, igual en las tres, es Capuchino y Croissant: ante una alta concurrente con una baja, **gana la alta**.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-5))

Es un resultado de diseño, no un accidente: el OR-Set elige que la alta concurrente gane (*add-wins*), porque quitar algo que no se ha visto no tiene sentido. Otros CRDT eligen lo contrario (*remove-wins*), y la aplicación decide cuál le conviene. Observa también el costo: las etiquetas crecen con cada alta.

> **Laboratorio interactivo: Tres réplicas de un contador y de un conjunto: edita sin conexión, sincroniza en cualquier orden y mira que todas llegan al mismo estado**
>
> Pulsa «Cargar el escenario del capítulo»: sin conexión, n1 agrega un Croissant y suma 50, n2 quita el Capuchino y resta 300, y n3 agrega un Capuchino y resta 300. Sincroniza con los botones «← », uno por uno, en el orden que quieras, o prueba «en orden al azar» y «Otra semilla»: siempre acabas con −196 y {Capuchino, Croissant}. Repite una sincronización: no cambia nada. Mira el aviso del saldo negativo. Luego cambia a «Ingenua», carga el escenario y sincroniza: el número y la lista se quedan con lo que escribió la réplica de marca mayor, y se pierden cambios.
>
> Tres réplicas del almacén guardan puntos:2 (354 puntos de Simón Ríos) y carrito:15 (un Capuchino). El contador PN lleva dos vectores, lo sumado (P) y lo restado (N) por cada réplica; mezclar es tomar el máximo de cada casilla. El OR-Set da a cada «agregar» una etiqueta única (nodo:número) y «quitar» solo tacha las etiquetas que esa réplica había visto; mezclar es unir las altas y unir las bajas. En el modo ingenuo, cada dato lleva una marca (contador de Lamport, réplica) y al mezclar gana la mayor, como con «el último que escribe gana». Sincronizar dos veces lo mismo no cambia nada.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-lab-1

### Práctica (en la terminal): Un contador PN y un OR-Set escritos a mano, probados con todos los órdenes de sincronización

Vas a escribir en Python los dos tipos de este capítulo y a comprobar la convergencia probando **todos** los órdenes posibles de sincronizar tres réplicas, con mensajes repetidos. No instalas nada. Usa la carpeta `distribuidos` con su entorno virtual (créalos como en el capítulo 11 si no los tienes).

```
# Windows
New-Item -ItemType Directory -Force $HOME\distribuidos | Out-Null
Set-Location $HOME\distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/distribuidos
cd ~/distribuidos
python3 -m venv .venv
source .venv/bin/activate
```

Guarda este programa como `crdt_a_mano.py`:

```
import copy
import itertools

class Replica:
    def __init__(self, nodo):
        self.nodo = nodo
        self.p = {}            # PN-Counter: lo sumado por cada replica
        self.n = {}            # PN-Counter: lo restado por cada replica
        self.altas = set()     # OR-Set: pares (elemento, etiqueta)
        self.bajas = set()     # OR-Set: etiquetas que alguien vio y quito
        self.reloj = 0

    def sumar(self, k):
        self.p[self.nodo] = self.p.get(self.nodo, 0) + k

    def restar(self, k):
        self.n[self.nodo] = self.n.get(self.nodo, 0) + k

    def agregar(self, elem):
        self.reloj += 1
        self.altas.add((elem, (self.nodo, self.reloj)))

    def quitar(self, elem):
        self.bajas |= {t for (e, t) in self.altas if e == elem}

    def puntos(self):
        return sum(self.p.values()) - sum(self.n.values())

    def carrito(self):
        return sorted({e for (e, t) in self.altas if t not in self.bajas})

    def estado(self):
        return (sorted(self.p.items()), sorted(self.n.items()), sorted(self.altas), sorted(self.bajas))

    def mezclar(self, otra):
        for propio, ajeno in ((self.p, otra.p), (self.n, otra.n)):
            for k, v in ajeno.items():
                propio[k] = max(propio.get(k, 0), v)
        self.altas |= otra.altas
        self.bajas |= otra.bajas
        self.reloj = max(self.reloj, otra.reloj)

def escenario():
    r = [Replica('n1'), Replica('n2'), Replica('n3')]
    r[0].sumar(354)
    r[0].agregar('Capuchino')
    for x in r[1:]:
        x.mezclar(r[0])
    # sin conexion: cada replica cambia lo suyo
    r[0].agregar('Croissant')
    r[0].sumar(50)
    r[1].quitar('Capuchino')
    r[1].restar(300)
    r[2].agregar('Capuchino')
    r[2].restar(300)
    return r

# 1) Todos los ordenes posibles de sincronizar, y cada orden se repite dos veces (mensajes duplicados)
finales = set()
for orden in itertools.permutations([(a, b) for a in range(3) for b in range(3) if a != b]):
    r = escenario()
    for a, b in orden + orden:
        r[a].mezclar(copy.deepcopy(r[b]))
    finales |= {str(x.estado()) for x in r}
print('ordenes probados: 720; estados finales distintos:', len(finales))

# 2) Un orden concreto, para mirar el resultado
r = escenario()
print('antes de sincronizar:', [(x.nodo, x.puntos(), x.carrito()) for x in r])
for a, b in [(0, 1), (0, 2), (1, 0), (2, 0), (1, 2), (2, 1)]:
    r[a].mezclar(copy.deepcopy(r[b]))
print('despues:             ', [(x.nodo, x.puntos(), x.carrito()) for x in r])
```

```
python crdt_a_mano.py
```

**Qué observar:** la primera línea dice que se probaron 720 órdenes (las permutaciones de las seis mezclas posibles entre tres réplicas, cada una aplicada dos veces) y que hay **un solo** estado final distinto: la convergencia no depende del orden ni de las repeticiones. Las otras dos líneas muestran el escenario de la figura: antes de sincronizar, `n1` ve 404 puntos y un carrito con Capuchino y Croissant, `n2` ve 54 y un carrito vacío, y `n3` ve 54 y un Capuchino; después, las tres ven **−196** y {Capuchino, Croissant}. Si cambias `max` por una suma en `mezclar` del contador, la prueba de los 720 órdenes deja de dar un solo estado: es la manera de comprobar que una mezcla no es idempotente.

## Texto colaborativo: RGA, Automerge y Yjs

El caso que hizo famosos a los CRDT es la edición colaborativa. Dos personas editan «Capuchino sin azúcar» (la nota de un pedido) sin red. Si cada edición viaja como «inserta ` grande` en la posición 9», el problema es que **las posiciones cambian**: si la otra persona insertó algo antes, la posición 9 ya no es el mismo lugar. La solución que durante años usó Google Docs, las **transformaciones operacionales** (*operational transformation*, OT), reescribe cada operación según las que se hicieron antes; funciona, pero es muy delicada y suele necesitar un servidor central que ordene.

La solución de los CRDT es dar **identidad a cada letra**. En el **RGA** (*replicated growable array*, Roh y otros, 2011), cada letra recibe un identificador único formado por un contador de Lamport y el nombre de la réplica, y una inserción no dice «en la posición 9» sino **«justo después de la letra con tal identificador»**. Borrar no quita la letra: la deja marcada como **lápida** (*tombstone*), porque otras ediciones pueden referirse a ella como punto de apoyo. Si dos inserciones compiten por el mismo lugar, se ordenan por identificador, con el mayor primero, y las dos réplicas hacen la misma cuenta.

*Diagrama: **Mezcla de dos inserciones concurrentes en RGA.** Dos líneas de tiempo, el teléfono (`n1`) y la caja (`n2`), que van de izquierda a derecha. ① Parten de «Capuchino sin azúcar». ② Sin red, `n1` inserta « grande» después de la «o» (la letra 9) y `n2` inserta « doble» en el mismo lugar; las letras nuevas llevan identificadores (`21·n1`, `22·n1`… y `21·n2`, `22·n2`…) y cada una se pone después de la anterior de su palabra. ③ Al reconectarse, cada una envía sus letras a la otra (las dos flechas que se cruzan). ④ Ambas ordenan los dos grupos por identificador: `21·n2` es mayor que `21·n1`, así que « doble» va primero. Las dos terminan con «Capuchino doble grande sin azúcar», como muestra la fila de abajo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-diagrama-6))

> **Laboratorio interactivo: Dos personas editan la misma frase sin red: reconéctalas y mira cómo el CRDT de texto mezcla las ediciones**
>
> Pulsa «Ejemplo 1» y lee los dos textos que quedan sin red. Pulsa «Reconectar y mezclar»: las dos réplicas quedan en «Capuchino doble grande sin azúcar». Marca «Mostrar identificadores y lápidas» para ver los identificadores. Cambia a «Ingenua» y repite: las réplicas divergen. Prueba el Ejemplo 2 (insertar «Doble » al principio mientras la otra réplica borra «sin »): con RGA queda «Doble Capuchino azúcar» en las dos; con posiciones numéricas, se borran letras equivocadas. Después edita tú, con y sin red.
>
> La nota del pedido empieza igual en las dos réplicas: «Capuchino sin azúcar», con 20 letras numeradas de 0 a 19. En el modo RGA, cada letra tiene un identificador (contador de Lamport, réplica); insertar significa «ponla después de la letra con tal identificador» y borrar solo la tacha (queda una lápida). Si dos letras compiten por el mismo lugar, va primero la de identificador mayor, igual en las dos réplicas. En el modo ingenuo, la edición viaja como una posición numérica y se aplica tal cual donde llegue. Sin red, las ediciones se acumulan; al reconectar, cada réplica recibe las del otro en el orden en que se hicieron.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html#12-lab-2

En la práctica casi nadie escribe esto a mano: **Yjs** (con el algoritmo YATA, *Yet Another Transformation Approach*, de Nicolaescu y otros, 2016) y **Automerge** (que generaliza la idea a documentos JSON, *JavaScript Object Notation*, enteros, según Kleppmann y Beresford, 2017) son bibliotecas que dan estos tipos de datos para el navegador, y hay versiones para otros lenguajes. Por debajo, Automerge usa una idea cercana al RGA; Yjs usa YATA, otro algoritmo con la misma meta. El movimiento de *local-first software* (software que funciona primero con los datos del dispositivo y sincroniza después) se apoya en ellos.

### Práctica (en la terminal): Dos réplicas de una nota de texto con pycrdt: edítalas sin red y mézclalas

Vas a usar `pycrdt`, la biblioteca de Python de Yjs, para repetir el ejemplo del laboratorio. Cada réplica es un documento; para «reconectar» cada una calcula lo que le falta a la otra y se lo aplica. Con el entorno virtual de `distribuidos` activo (el del capítulo 11):

```
pip install pycrdt
```

Guarda este programa como `texto_crdt.py`. Cada réplica tiene un identificador fijo (1 y 2) para que el orden del desempate sea siempre el mismo:

```
from pycrdt import Doc, Text

# El texto inicial lo crea una replica y las otras lo reciben
base = Doc()
base['nota'] = Text('Capuchino sin azúcar')
inicial = base.get_update()

telefono, caja = Doc(client_id=1), Doc(client_id=2)
telefono['nota'] = Text()
caja['nota'] = Text()
telefono.apply_update(inicial)
caja.apply_update(inicial)
print('al empezar:  ', str(telefono['nota']), '|', str(caja['nota']))

# Sin red: cada uno edita lo suyo, en la misma posicion (despues de "Capuchino")
telefono['nota'].insert(9, ' grande')
caja['nota'].insert(9, ' doble')
print('sin red:     ', str(telefono['nota']), '|', str(caja['nota']))

# Se reconectan: cada uno manda al otro lo que el otro no tiene
de_telefono = telefono.get_update(caja.get_state())
de_caja = caja.get_update(telefono.get_state())
telefono.apply_update(de_caja)
caja.apply_update(de_telefono)
print('reconectados:', str(telefono['nota']), '|', str(caja['nota']))

# Repetir un mensaje no cambia nada (idempotencia)
caja.apply_update(de_telefono)
print('repetido:    ', str(caja['nota']))
print('bytes que viajaron:', len(de_telefono), 'y', len(de_caja))
```

```
# Windows
python texto_crdt.py

# macOS y Linux
python3 texto_crdt.py
```

**Qué observar:** al empezar, las dos réplicas tienen «Capuchino sin azúcar». Sin red, una dice «Capuchino grande sin azúcar» y la otra «Capuchino doble sin azúcar». Tras intercambiar lo que cada una no tenía, las dos dicen **el mismo texto**, con « grande» y « doble» intactos: en este programa, «Capuchino grande doble sin azúcar», porque Yjs desempata por el identificador del cliente y aquí el de la réplica 1 es menor (el RGA del laboratorio pone primero el mayor: el orden concreto es una convención, lo esencial es que sea el mismo en todas partes). Aplicar otra vez el mismo mensaje no cambia nada. Los bytes que viajaron son unas decenas: Yjs envía **actualizaciones**, no el documento entero.

## El costo: metadatos que crecen y la recolección de basura

Los CRDT no son gratis, y el costo hay que conocerlo antes de elegirlos. Dos palabras de esta sección: los **metadatos** son los datos sobre los datos (etiquetas, identificadores), y la **recolección de basura** (*garbage collection*) es limpiar lo que ya no sirve.

**Metadatos que crecen.** El contador lleva una casilla por réplica; el OR-Set, una etiqueta por cada alta; el texto, un identificador por cada letra **y una lápida por cada letra borrada**. Un documento donde se escribe y se borra mucho puede pesar más en metadatos que en texto. El laboratorio cuenta las lápidas.

**Recolección de basura.** Una lápida solo se puede eliminar cuando **todas las réplicas** ya la vieron y nadie va a referirse a ella, y para saberlo hace falta conocer qué ha recibido cada réplica: una forma de coordinación, aunque sea lenta y en segundo plano. Quien no puede saberlo (porque una réplica lleva meses sin conexión) no puede limpiar. Los sistemas reales sobrellevan esto con reglas de caducidad o reiniciando un documento.

**Invariantes.** Un CRDT garantiza convergencia, no reglas del negocio. El PN-Counter converge a −196, y el contador del último pastel llega a −1: nada de lo que se mezcla puede mantener «puntos no negativos» o «solo hay un pastel». Eso exige coordinación (un consenso, una reserva previa de cupos o transacciones como las del capítulo 11). La regla práctica: **CRDT donde la convergencia basta** (carritos, contadores de «me gusta», presencia, texto colaborativo, estado en el borde de la red) y **consenso donde hay una invariante que no se puede romper** (saldos, inventario único, cerrojos).

**Semántica.** El resultado converge, pero puede sorprender: en el OR-Set gana la alta; en el registro LWW pierde la escritura más vieja. Cada decisión se piensa por tipo, y se explica a quien usa la aplicación.

> **En la práctica.** **Dónde viven hoy los CRDT.** Riak los ofreció como tipos de datos (contadores, conjuntos y mapas) en una base Dynamo; Redis Enterprise los usa en su modo de replicación activa entre regiones; Yjs y Automerge son bibliotecas de edición colaborativa en el navegador y en aplicaciones locales. El patrón es el del capítulo: se escoge CRDT donde importa escribir sin esperar, y la aplicación guarda aparte, con consenso, lo que no admite conflicto.

## La idea clave

Cuando no se puede esperar al consenso, se diseña el dato para que **converja solo**: un CRDT garantiza **consistencia eventual fuerte**, porque dos réplicas que recibieron las mismas actualizaciones tienen el mismo estado. Los CRDT **de estado** envían su estado y se mezclan con una unión que es **conmutativa, asociativa e idempotente** (un semirretículo); los **de operaciones** envían operaciones que **conmutan** y exigen entrega exactamente una vez y en orden causal. Con ellos se construyen contadores, registros, el **OR-Set** (gana la alta concurrente) y el **texto colaborativo** (RGA, Yjs, Automerge), donde cada letra tiene identidad. El costo son los **metadatos** (etiquetas y lápidas) y que **no pueden imponer invariantes** como «puntos no negativos». Si la unión de estados es conmutativa, asociativa e idempotente, las réplicas convergen sin importar el orden ni las repeticiones.

## Pruébate

### Pruébate

- **¿Qué agrega la consistencia eventual fuerte a la consistencia eventual?**
  Respuesta: Que dos réplicas que han recibido el mismo conjunto de actualizaciones tienen el mismo estado de inmediato, sin una ronda posterior de reconciliación.
- **¿Por qué un CRDT de estado tolera mensajes perdidos, repetidos y desordenados?**
  Respuesta: Porque la mezcla es la unión, que es conmutativa, asociativa e idempotente: el orden y las repeticiones no cambian el resultado, y un mensaje perdido se compensa con el siguiente estado.
- **Imagina `puntos:2` guardado como CRDT en tres réplicas (en el almacén real vive en un grupo Raft). Hacen +50, −300 y −300 sin conexión. ¿Cuánto vale al mezclar y qué enseña?**
  Respuesta: −196. Enseña que el CRDT converge pero no puede imponer la invariante «puntos ≥ 0»; eso necesita coordinación.
- **En el OR-Set, una réplica quita el Capuchino mientras otra agrega uno. ¿Qué queda?**
  Respuesta: El Capuchino: quien quitó solo tachó la etiqueta que vio, y la etiqueta de la alta nueva sigue viva (gana la alta).
- **¿Por qué el texto colaborativo no se guarda como «inserta en la posición 9»?**
  Respuesta: Porque las posiciones cambian con las ediciones de los demás; el RGA da identificador a cada letra y dice «después de la letra tal».
- **¿Por qué un documento con muchas ediciones puede pesar más en metadatos que en texto?**
  Respuesta: Por los identificadores de cada letra y las lápidas de las borradas, que solo se pueden limpiar cuando todas las réplicas ya las vieron.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema CALM (*consistency as logical monotonicity*, consistencia como monotonía lógica) sobre qué programas se pueden ejecutar sin coordinación?
   Pista: busca «CALM theorem Hellerstein monotonic».
2. ¿Cuánto ahorran en tráfico los CRDT de diferencias de estado (*delta-state*) frente a enviar el estado entero, y qué debe cumplir cada diferencia para que la convergencia se mantenga?
   Pista: busca «delta state CRDT Almeida».
3. ¿Cómo mantiene un contador acotado («bounded counter») un límite como «no vender más de uno» sin consenso en cada venta?
   Pista: busca «bounded counter CRDT escrow Balegas».
4. ¿Qué propiedades de transformación (*transformation properties*, TP1 y TP2) debe cumplir la función de transformación de la OT, y por qué es tan difícil cumplir TP2 sin un servidor central?
   Pista: busca «operational transformation TP1 TP2 transformation properties».
5. ¿Qué es el algoritmo YATA de Yjs y en qué se diferencia del RGA?
   Pista: busca «YATA Nicolaescu Yjs conflict resolution».

## Para saber más

### Para saber más

- [Shapiro y otros, publicaciones sobre CRDT](https://crdt.tech/papers.html) · el artículo de 2011 y las lecturas fundamentales, en inglés
- [Kleppmann y Beresford, «A Conflict-Free Replicated JSON Datatype»](https://arxiv.org/abs/1608.03960) · la base de Automerge, en inglés
- [Documentación de Yjs](https://docs.yjs.dev/) · edición colaborativa en el navegador, en inglés
- [Documentación de pycrdt](https://y-crdt.github.io/pycrdt/) · Yjs desde Python, en inglés
- [Ink & Switch, «Local-first software»](https://www.inkandswitch.com/local-first/) · por qué conviene escribir primero en el dispositivo, en inglés
