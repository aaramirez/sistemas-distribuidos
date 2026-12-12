---
titulo: "Difusión, orden de mensajes y estado global"
curso: "Sistemas distribuidos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Difusión, orden de mensajes y estado global

*La sede de Café Ejemplo cambia el precio del Capuchino y avisa a las sucursales de Mirador, del Centro y de Puerto. Si el aviso llega a Mirador y a Puerto pero no al Centro, o si «pedido pagado» llega a una sucursal antes que «pedido creado», el sistema queda en un estado que nadie quiso. Este capítulo explica qué significa difundir un mensaje a todos con garantías (que todos lo reciban o nadie), cuánto cuesta cada orden de entrega (por emisor o FIFO, causal y total), cómo se difunde un rumor en O(log n) rondas, y cómo se saca una foto consistente de todo el sistema sin detenerlo, con la instantánea (*snapshot*) de Chandy y Lamport.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html.

El material de Computación está en proceso de curado: puede tener errores.

## Difusión confiable: que todos reciban o nadie reciba

El capítulo anterior ordenó **eventos**. Este ordena **mensajes dirigidos a un grupo**: la sede avisa a todas las sucursales, un líder replica una escritura a todos sus seguidores, un nodo anuncia que se unió al clúster. Hacer eso con `n` envíos sueltos parece trivial y no lo es, porque el emisor puede caerse a la mitad del reparto.

> **Imagínalo así.** Piensa en el aviso de un cambio de precios. Con un **altavoz** (la sede grita y quien esté al alcance lo oye) algunas sucursales se enteran y otras no, y nadie sabe cuáles. Con un **aviso de mano en mano** (cada sucursal que recibe el aviso se lo pasa a todas las demás antes de aplicarlo) basta con que una sola lo reciba para que, tarde o temprano, lo sepan todas, aunque la sede se desconecte justo después de avisar a la primera. Lo segundo cuesta más llamadas, y a cambio asegura «todas o ninguna».

Un **envío de mejor esfuerzo** (*best-effort broadcast*) es el altavoz: el emisor envía el mensaje a cada nodo, uno por uno. Si el emisor es correcto, todos los correctos lo reciben; si se cae a la mitad, unos lo reciben y otros no. Una **difusión confiable** (*reliable broadcast*) agrega la garantía que importa cuando el emisor falla:

**Definición 4.1** (difusión confiable). Una difusión confiable cumple tres propiedades para todo mensaje $m$. **Validez** (*validity*): si un nodo correcto difunde $m$, ese nodo termina por entregar $m$. **Sin duplicación ni invención**: cada nodo entrega $m$ a lo sumo una vez, y solo si alguien lo difundió. **Acuerdo** (*agreement*): si un nodo correcto entrega $m$, todos los nodos correctos terminan por entregar $m$.

El acuerdo es lo que rompe el altavoz: en el primer diagrama, `n2` entrega y `n3` nunca, y los dos son correctos. Un algoritmo sencillo lo arregla, la **difusión ansiosa** (*eager reliable broadcast*): el emisor envía $m$ a todos; cada nodo, **la primera vez que recibe** $m$, lo **reenvía a todos** y después lo entrega. Si el emisor se cae después de enviárselo a un solo nodo correcto, ese nodo lo reenvía y el acuerdo se cumple. La demostración cabe en una línea: si un correcto entrega $m$, antes lo reenvió a todos, y como los canales entre correctos no pierden mensajes, todos los correctos lo reciben y lo entregan.

*Diagrama: **Mejor esfuerzo frente a difusión confiable.** Arriba: `n1` difunde `m` y se cae después de enviárselo solo a `n2`; `n2` entrega y `n3` nunca se entera, así que dos nodos correctos no están de acuerdo. Abajo: `n2` recibe `m` por primera vez, lo reenvía a `n3` y lo entrega; `n3` lo entrega también. Costo: cada nodo reenvía a todos, hasta $n^2$ mensajes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-1))

El precio es **hasta $n^2$ mensajes** por difusión (cada uno de los $n$ nodos reenvía a $n-1$ más). Los sistemas reales rebajan esa cuenta (la sección de rumor, más abajo): cada nodo reenvía solo a unos pocos al azar. Y esta difusión **no** dice nada del **orden**: dos mensajes distintos pueden llegar en distinto orden a distintos nodos, y de eso trata la siguiente sección. Esto basta con nodos que fallan solo por detención (el modelo del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html)); con nodos que mienten hace falta mucho más, y es el tema del [capítulo 10](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html), sobre tolerancia a fallas bizantinas.

## Órdenes de entrega: por emisor (FIFO), causal y total

Cuando varios mensajes circulan a la vez, cada nodo los recibe en un orden que depende de la red. Se llama **entrega** (*delivery*) al momento en que el protocolo se lo pasa a la aplicación; puede ser distinto del momento de **llegada**, porque el protocolo puede retener el mensaje en un búfer hasta que sea seguro entregarlo. Las garantías de orden son tres:

**Definición 4.2** (órdenes de entrega). **Orden FIFO** (*first in, first out*, el orden de cada emisor): si un mismo nodo difunde $m_1$ y después $m_2$, todo nodo entrega $m_1$ antes que $m_2$. **Orden causal** (*causal order*): si la difusión de $m_1$ ocurrió antes que la de $m_2$ en el sentido de Lamport ($m_1 \to m_2$, [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)), todo nodo entrega $m_1$ antes que $m_2$. **Orden total** (*total order*): si un nodo entrega $m_1$ antes que $m_2$, todo nodo que entregue los dos los entrega en ese mismo orden.

Hay tres hechos que conviene tener claros. **El orden causal implica el FIFO**: dos mensajes del mismo emisor están ordenados por $\to$ (son pasos locales sucesivos). **El orden FIFO no implica el causal**: en el diagrama, `n1` crea un pedido y `n2`, al verlo, lo marca como pagado; son mensajes de emisores distintos, el FIFO no dice nada, y `n3` puede ver «pagado» sin haber visto «creado». **El orden total no implica ninguno de los dos**: dice que todos están de acuerdo, no que el acuerdo respete lo que pasó. Un orden total puede poner el segundo mensaje de un emisor antes que el primero, siempre que lo haga igual en todas partes. Por eso en la práctica se usan combinaciones («FIFO y total», «causal y total»).

*Diagrama: **Los tres órdenes y lo que pasa si falta cada uno.** FIFO: `n1` envía `m1` y luego `m2`, y `n3` entrega `m2` primero. Causal: `n1` crea el pedido, `n2` lo entrega y envía «pagado», y `n3` recibe «pagado» antes que «creado»; la flecha punteada es el mensaje lento. Total: dos clientes, `c1` y `c2`, escriben `x = 1` y `x = 2`; la réplica `n1` los entrega en el orden 1, 2 y queda con `x = 2`, y `n2` en el orden 2, 1 y queda con `x = 1`: las réplicas divergen.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-2))

El caso del orden total es el que más importa para replicar datos. Dos clientes, `c1` y `c2`, mandan `put(x, 1)` y `put(x, 2)` a las réplicas. Si cada réplica aplica las escrituras en el orden en que le llegan, terminan con valores distintos para `x`, y ya no se puede decir cuál es el correcto. Para que las réplicas, que aplican las mismas operaciones de forma determinista, terminen en el mismo estado, **basta con que apliquen las mismas operaciones en el mismo orden**. Esa es la idea de la **máquina de estados replicada** (*replicated state machine*), y su ingrediente es una difusión de orden total. La veremos en el [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html) y en el [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html).

## Difusión causal con relojes vectoriales

La difusión causal es la garantía justa para muchas aplicaciones: la respuesta nunca se ve antes que la pregunta, el pago nunca antes que el pedido, el comentario nunca antes que la publicación. No exige que todos vean el mismo orden entre mensajes que no tienen relación (los concurrentes), y por eso es barata: no necesita coordinación entre nodos, solo información que viaja con cada mensaje.

La idea es la de los relojes vectoriales del capítulo anterior, con una diferencia: aquí cada nodo `i` lleva un vector $V$ en el que $V[j]$ cuenta **cuántos mensajes de `j` ha entregado** (los propios se cuentan al difundirlos). El algoritmo tiene dos reglas:

1. **Al difundir.** El nodo `i` hace $V[i] \mathrel{+}= 1$ y envía el mensaje con una copia de su vector, que llamamos $W$. Ese vector describe qué había entregado `i` justo antes de difundir.
2. **Al recibir** un mensaje de `j` con vector $W$, el nodo lo guarda en un búfer y lo **entrega** solo cuando se cumplen dos condiciones: $W[j] = V[j] + 1$ (es el siguiente mensaje de `j` que le toca, así que no falta ninguno anterior de `j`) y $W[k] \le V[k]$ para todo $k \ne j$ (ya entregó todo lo que `j` había entregado antes de difundir). Al entregarlo hace $V[j] \mathrel{+}= 1$ y revisa el búfer, por si un mensaje retenido ahora puede salir.

*Diagrama: **Difusión causal con un búfer.** `n1` difunde `m1` con $W = [1, 0, 0]$. `n2` lo entrega ($V = [1, 0, 0]$) y difunde `m2` con $W = [1, 1, 0]$. En `n3` llega primero `m2`, porque el camino de `m1` es lento; `m2` exige haber entregado un mensaje de `n1` y `n3` no ha entregado ninguno, así que espera. Cuando llega `m1`, `n3` entrega `m1` y enseguida `m2`. El mensaje llegó antes y se entregó después, y el orden causal se respeta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-3))

**Teorema 4.3** (la difusión causal con vectores respeta el orden causal). Si la difusión de $m$ ocurrió antes que la de $m'$ ($m \to m'$), todo nodo que entrega los dos entrega $m$ antes que $m'$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#c4-causal).** Sea $p$ el emisor de $m$ y $s = W_m[p]$ el número de $m$ entre los mensajes de $p$ (el $s$-ésimo que `p` difundió). Sea $q$ el emisor de $m'$ y $W'$ su vector. Como $m \to m'$, el nodo $q$ tenía a $m$ en su pasado cuando difundió $m'$: o $q = p$ y $m'$ es un mensaje posterior de `p`, o $q$ entregó $m$ antes de difundir $m'$. En el primer caso, $W'[p] > s$ y la regla de entrega exige $W'[p] = V[p] + 1$, luego un nodo que entrega $m'$ ya tiene $V[p] \ge s$. En el segundo, $q$ había entregado $m$ y por eso $V_q[p] \ge s$ al difundir, es decir, $W'[p] \ge s$; la regla $W'[p] \le V[p]$ del nodo que entrega $m'$ le da $V[p] \ge s$. En ambos casos el nodo que entrega $m'$ ya entregó $s$ mensajes de $p$. Como $V[p]$ solo sube de uno en uno y en el orden de emisión de $p$ (la primera condición de la regla impide saltarse mensajes), esos $s$ mensajes incluyen a $m$, que es el $s$-ésimo. Por tanto, $m$ se entregó antes que $m'$. Si hay una cadena más larga $m \to m_1 \to \dots \to m'$, se aplica el argumento a cada eslabón. $\square$

∎

El protocolo tampoco se atasca: un mensaje espera solo mientras falte otro del que depende, y ese llegará (los canales entre nodos correctos no pierden mensajes), así que ninguno se retiene para siempre. El costo es un vector de $n$ enteros en cada mensaje y un búfer de espera, sin mensajes extra ni esperas a otros nodos.

### Práctica (en la terminal): Mira un mensaje esperar en un búfer hasta que llega lo que lo precede

Vas a ejecutar tres nodos que corren en un solo programa con retardos de red fijos. `n1` difunde «pedido 7 creado»; `n2` lo entrega y responde «pedido 7 pagado»; el mensaje de `n1` a `n3` es el lento (400 ms). Lo corres con la regla de entrega causal y sin ningún orden. Usa la carpeta `distribuidos` y su entorno virtual de la práctica del capítulo anterior (si no la tienes, créala como se explica allí). Guarda este programa como `causal.py`.

```
import asyncio
import sys
import time

MODO = sys.argv[1] if len(sys.argv) > 1 else "causal"   # "causal" o "sin-orden"
NODOS = ["n1", "n2", "n3"]
# Retardo fijo de cada trayecto, en segundos: el mensaje de n1 a n3 es el lento.
RETARDO = {("n1", "n2"): 0.05, ("n1", "n3"): 0.40, ("n2", "n1"): 0.05,
           ("n2", "n3"): 0.05, ("n3", "n1"): 0.05, ("n3", "n2"): 0.05}
T0 = time.perf_counter()

def ahora():
    return f"{(time.perf_counter() - T0) * 1000:6.0f} ms"

class Nodo:
    def __init__(self, nombre, red):
        self.nombre = nombre
        self.red = red
        self.V = {n: 0 for n in NODOS}      # V[j] = mensajes de j ya entregados
        self.buffer = []                    # mensajes llegados que esperan
        self.entregados = []

    async def difundir(self, texto):
        self.V[self.nombre] += 1
        w = dict(self.V)                    # vector que viaja con el mensaje
        print(f"{ahora()}  {self.nombre} difunde {texto!r} con W={list(w.values())}")
        for destino in NODOS:
            if destino != self.nombre:
                asyncio.create_task(self.red.enviar(self.nombre, destino, (self.nombre, w, texto)))
        self.entregados.append(texto)

    def puede_entregar(self, emisor, w):
        if MODO == "sin-orden":
            return True
        if w[emisor] != self.V[emisor] + 1:
            return False
        return all(w[k] <= self.V[k] for k in NODOS if k != emisor)

    async def recibir(self, mensaje):
        print(f"{ahora()}  {self.nombre} recibe {mensaje[2]!r} de {mensaje[0]}")
        self.buffer.append(mensaje)
        avanzo = True
        while avanzo:
            avanzo = False
            for m in list(self.buffer):
                emisor, w, texto = m
                if self.puede_entregar(emisor, w):
                    self.buffer.remove(m)
                    if MODO == "causal":
                        self.V[emisor] += 1
                    self.entregados.append(texto)
                    print(f"{ahora()}  {self.nombre} ENTREGA {texto!r}")
                    avanzo = True
                    await self.reaccionar(texto)
                elif MODO == "causal":
                    print(f"{ahora()}  {self.nombre} retiene {texto!r} (falta algo anterior)")

    async def reaccionar(self, texto):
        if self.nombre == "n2" and texto == "pedido 7 creado":
            await self.difundir("pedido 7 pagado")

class Red:
    def __init__(self):
        self.nodos = {}

    async def enviar(self, de, a, mensaje):
        await asyncio.sleep(RETARDO[(de, a)])
        await self.nodos[a].recibir(mensaje)

async def main():
    red = Red()
    for n in NODOS:
        red.nodos[n] = Nodo(n, red)
    print(f"modo: {MODO}")
    await red.nodos["n1"].difundir("pedido 7 creado")
    await asyncio.sleep(1.0)
    for n in NODOS:
        print(f"{n} entrego: {red.nodos[n].entregados}")

asyncio.run(main())
```

```
# Windows (PowerShell)
python causal.py causal
python causal.py sin-orden

# macOS y Linux
python3 causal.py causal
python3 causal.py sin-orden
```

**Qué observar:** en el modo `causal`, `n3` recibe «pagado» a los 130 ms y **lo retiene** («falta algo anterior»); recién a unos 400 ms llega «creado» y entonces entrega los dos, en el orden correcto. En el modo `sin-orden`, `n3` entrega «pagado» primero y «creado» después: es el error del segundo panel del diagrama de los tres órdenes. El vector del mensaje (`W=[1, 1, 0]`) es lo que le permite a `n3` saber que le falta un mensaje de `n1`. Cambia el retardo de `n1` a `n3` a `0.01` y verás que sin el retraso los dos modos coinciden: el protocolo solo actúa cuando hace falta. Los milisegundos exactos varían un poco.

## Difusión de orden total y su equivalencia con el consenso

El orden total pide más que el causal: que **todos** entreguen en la **misma** secuencia, incluso mensajes concurrentes que no tienen ninguna relación causal. Ninguna información que viaje con el mensaje alcanza, porque los concurrentes por definición no se conocen entre sí. Alguien tiene que decidir quién va primero.

La solución más simple es un **secuenciador** (*sequencer*): un nodo designado numera los mensajes. Los emisores le mandan sus mensajes; el secuenciador les asigna un número consecutivo, $1, 2, 3, \dots$, en el orden en que le llegan, y difunde la numeración. Cada nodo entrega los mensajes **en orden de número**, reteniendo los que lleguen con un hueco. Todos entregan igual, porque el orden lo fijó uno solo. Otras formas (un reloj de Lamport con confirmaciones de todos, un testigo que circula, un orden fijo entre emisores) cambian quién decide, no que alguien decide.

*Diagrama: **Orden total con un secuenciador, y su equivalencia con el consenso.** Izquierda: `n2` y `n3` envían `m4` y `m5` a `n1`, el secuenciador, que los numera (`m4` es el 1.º y `m5` el 2.º) y difunde la numeración (flechas naranjas); `n2` y `n3` entregan en ese orden. Si el secuenciador se cae hay que elegir otro, y esa elección es un consenso. Derecha: cada posición del orden se decide con una instancia de consenso, y a la inversa, el consenso se resuelve con una difusión de orden total.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-4))

El secuenciador es un punto único de falla: si se cae, el orden se detiene. Elegir a otro nodo y decidir **hasta dónde había numerado** el anterior, de modo que nadie reordene lo ya entregado, es un problema de acuerdo entre nodos que pueden fallar. No es casualidad: la difusión de orden total y el consenso son el mismo problema.

**Teorema 4.4** (difusión de orden total y consenso son equivalentes (Chandra y Toueg, 1996)). En un sistema donde los nodos pueden caerse y los canales entre correctos no pierden mensajes, se puede resolver el consenso si y solo si se puede resolver la difusión de orden total.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#c4-equivalencia).** **Consenso a partir de la difusión de orden total.** Cada nodo difunde su valor propuesto con la difusión de orden total y decide el **primer** valor que entrega. Como todos entregan en el mismo orden, el primer mensaje es el mismo para todos: eso es **acuerdo**. El valor decidido fue difundido por alguien, es decir, propuesto (**validez**), y todo nodo correcto termina por entregar al menos un mensaje, el de un nodo correcto (**terminación**). **Difusión de orden total a partir del consenso.** Se ejecuta una secuencia de instancias de consenso numeradas $1, 2, 3, \dots$. Cada nodo difunde sus mensajes con la difusión confiable y mantiene los que ha visto y aún no entregó. En la instancia $k$, cada nodo propone el conjunto de mensajes pendientes que conoce, y la instancia decide un conjunto; todos los nodos entregan los mensajes del conjunto decidido en un orden fijo (por ejemplo, el de sus identificadores) y los quitan de los pendientes. Como cada instancia decide lo mismo para todos, todos entregan la misma secuencia; por la validez, solo se entrega lo que alguien difundió, y por el acuerdo de la difusión confiable, todo mensaje pendiente termina por entrar en alguna instancia. $\square$

∎

La consecuencia es la de siempre: por el resultado de Fischer, Lynch y Paterson (*Impossibility of Distributed Consensus with One Faulty Process*, FLP) del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html), el consenso no tiene solución determinista en un sistema asíncrono donde un nodo puede caerse; por la equivalencia, **la difusión de orden total tampoco**. Lo que existe en la práctica agrega **supuestos extra** (detectores de fallas, sincronía parcial, aleatoriedad) y por eso tiene tiempos de espera y elecciones de líder. La construcción de la demostración es, además, el esqueleto de un **registro replicado** (*replicated log*): una secuencia numerada de entradas que todos los nodos aplican igual. Paxos y Raft ([capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html) y [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)) son maneras de construirlo, y los sistemas reales lo muestran todos los días: el protocolo de difusión atómica de ZooKeeper (Zab, *ZooKeeper Atomic Broadcast*) es una difusión de orden total, y cada partición de Kafka es un registro con un único orden y un líder que actúa de secuenciador. El orden total entre particiones no existe: ese es el precio de repartir.

> **Laboratorio interactivo: Tres órdenes de entrega lado a lado**
>
> Cuatro mensajes con retardos al azar: `m1` y `m2` de `n1`, `m4` de `n3`, y `m3`, que `n2` difunde como respuesta a `m1`. Con los valores del texto, sin ningún protocolo se violan 1 par FIFO, 2 pares causales y 3 pares en orden total (la tarjeta de cada orden cuenta los suyos). Cambia el protocolo a «FIFO» y mira que desaparece el FIFO pero el causal no; pasa a «causal» y mira que desaparecen los dos pero el total no; con «total» desaparecen los tres. Aumenta el retardo máximo para empeorar el desorden, pulsa «Otra semilla» varias veces, y cambia el secuenciador de `n1` a `n3` con la semilla 3: el orden total entrega todos igual, pero rompe el FIFO.
>
> Los mensajes: `m1` y `m2` los difunde `n1` en t = 0 y t = 6 ms; `m3` es la respuesta de `n2` en cuanto entrega `m1`; `m4` lo difunde `n3` en t = 10 ms. Los retardos de cada mensaje a cada destino salen al azar (con la semilla) entre 1 ms y el máximo, y son los mismos para los cuatro protocolos: solo cambia cuándo entrega cada uno. Los retardos son exagerados a propósito (en un centro de datos serían de décimas de milisegundo) para que se vea el efecto. En el diagrama, el círculo hueco es la llegada del mensaje, el relleno es la entrega, y la barra gruesa es el tiempo que el protocolo lo retuvo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-lab-1

## Protocolos de rumor (*gossip*): difundir en O(log n) rondas

La difusión confiable con reenvíos a todos cuesta $n^2$ mensajes y exige que el emisor conozca a todos. En un clúster de miles de nodos, donde la lista de miembros cambia y los nodos se caen, eso no escala. Los **protocolos de rumor** (*gossip protocols*, también llamados **epidémicos**) hacen lo que hace un chisme en una oficina: cada vez que dos personas se encuentran, se cuentan lo que saben.

> **Imagínalo así.** Una persona se entera de una noticia a las 9:00 y se la cuenta a un compañero al azar. A las 9:10, esos dos se la cuentan a uno cada uno: son cuatro. A las 9:20, ocho. Cada ronda **duplica** a los que saben, mientras queden muchos por enterarse: son $2^r$ después de $r$ rondas, y con mil personas bastan unas 10 para llegar a una buena parte. Hacia el final la cosa se enlentece, porque cada vez es más probable que el que sabe le cuente a alguien que ya lo sabía.

El protocolo básico, de Demers y otros (1987, para mantener réplicas de una base de datos), funciona en **rondas**. Hay tres variantes según quién inicia el intercambio, que se ven en el laboratorio:

- **Empujar** (*push*): cada nodo que conoce el rumor elige al azar a $f$ nodos (el *fanout*) y se lo cuenta.
- **Jalar** (*pull*): cada nodo que **no** lo conoce elige a $f$ nodos y les pregunta si saben algo nuevo.
- **Los dos** (*push-pull*): quien inicia el intercambio manda lo que sabe y recibe lo que le falta.

Empujar es rápido al principio y se enlentece al final (los pocos que no saben casi nunca son elegidos); jalar es lento al principio (casi nadie sabe, y se pregunta en vano) y rapidísimo al final (casi todos saben, y quien pregunta acierta). Los dos juntos aprovechan lo mejor de cada fase.

*Diagrama: **Rumor: cada ronda duplica a los que saben, al principio.** Izquierda: ocho nodos en la ronda 0 (uno sabe) hasta la ronda 3 (los ocho saben), en el caso ideal en que cada elección cae en un nodo nuevo. Derecha: nodos que lo saben, de 100, en cada ronda, con $f = 1$ (unas 12 rondas), $f = 2$ (unas 7) y $f = 3$ (unas 6); son promedios de la simulación y tienen forma de S: lenta, rápida y lenta otra vez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-5))

¿Cuántas rondas hacen falta? Con empujar y $f = 1$, la fase de duplicación toma unas $\log_2 n$ rondas hasta que lo sabe una fracción grande de los nodos, y hay una cola de unas $\ln n$ rondas hasta que se entera el último. Pittel (1987) demostró que, con $n$ grande, el número de rondas hasta que todos saben es $\log_2 n + \ln n + O(1)$. Para $n = 100$ eso es $6{,}6 + 4{,}6 \approx 11$ más una constante, y la simulación da 12,3 en promedio. Cada vez que se multiplica $n$ por 10 se agregan unas 5,7 rondas, no 10 veces más:

| nodos $n$ | 10 | 100 | 1.000 | 10.000 |
|---|---|---|---|---|
| rondas (empujar, $f = 1$) | 6,0 | 12,3 | 18,0 | 23,7 |

Esa es la propiedad que justifica el método: el tiempo crece como $\log n$, y el trabajo de cada nodo por ronda es constante (habla con $f$ nodos), sin importar cuántos haya. Para $n = 100$ y empujar, con $f = 1$ son 12,3 rondas en promedio; con $f = 2$, 7,4; con $f = 3$, 5,6; con $f = 5$, 4,15. Aumentar $f$ rinde cada vez menos (pasar de 3 a 5 ahorra una ronda y media, pero sube el tráfico en dos tercios). Jalar con $f = 1$ toma 9,8 rondas, y los dos juntos, 6,5. Las cifras son promedios de 2.000 simulaciones; el laboratorio muestra una corrida y el promedio de 300.

No hay certeza, hay probabilidad: tras muchas rondas todavía puede faltar alguien, con una probabilidad cada vez más baja. Los protocolos de rumor no prometen «todos lo sabrán en $r$ rondas» sino «**la probabilidad de que alguien no lo sepa baja exponencialmente con las rondas**», y se usan donde eso basta. A cambio, no hay coordinador, toleran caídas de nodos y de mensajes (hay muchos otros caminos) y la carga se reparte pareja. La [probabilidad discreta](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html) explica de dónde salen esas curvas.

> **Laboratorio interactivo: Rumor en una red de cien nodos**
>
> Con los valores del texto (empujar, un vecino por ronda, semilla 1), el rumor llega a los cien nodos en 11 rondas, y la curva tiene forma de S. Pulsa «Siguiente ronda» para ver quién se entera en cada una. Sube los vecinos por ronda a 3 y mira cómo la curva se empina y las rondas bajan a 6. Cambia a «Jalar» y observa que arranca lento y termina rápido, y a «Los dos». Pulsa «Otra semilla» varias veces: el número de rondas cambia un poco de una corrida a otra, pero la curva mantiene su forma.
>
> Cada ronda, todos los nodos eligen al azar *f* otros nodos distintos de sí mismos. En «empujar», un nodo que ya sabe el rumor se lo cuenta a los elegidos; en «jalar», un nodo que no sabe le pregunta a los elegidos y se entera si alguno sabe; en «los dos», pasa lo uno y lo otro. Todos actúan con lo que sabían al empezar la ronda. Con la semilla del texto (1) y los valores por omisión, el rumor llega a los 100 nodos en la ronda 11.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-lab-2

Los protocolos de rumor se usan, sobre todo, para tres tareas: **difundir** datos que cambian poco (configuración, versiones), **calcular agregados** (promedios, máximos) y **mantener la lista de miembros** del clúster. En Cassandra, cada nodo ejecuta cada segundo una ronda de rumor: actualiza su propio latido y lo intercambia con otros nodos (elegidos al azar, y también con algunos que sirven de punto de encuentro y de recuperación de los caídos), y así el estado de todo el clúster, quién está vivo y qué rango de claves tiene cada uno, se difunde sin ningún servidor central. SWIM (*Scalable Weakly-consistent Infection-style process group Membership*; Das, Gupta y Motivala, 2002) es otro caso: combina la detección de fallas, con sondas a nodos al azar, con la difusión de los cambios de membresía **pegados a esos mismos mensajes** de sonda, y está detrás de *Serf* y *Consul*, de HashiCorp. Que un nodo se declare «caído» en estos sistemas es una conclusión de grupo con un detector imperfecto: se vuelve a ver en el [capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html).

### Práctica (en la terminal): Difunde un rumor entre 20 nodos reales por la red local

Vas a ejecutar 20 nodos en un solo programa, cada uno con su propio puerto UDP (*User Datagram Protocol*, protocolo de datagramas de usuario: envía mensajes sueltos sin garantía de entrega) en `localhost` (del 47000 al 47019). El nodo 0 conoce el rumor; en cada ronda, cada nodo que lo sabe se lo envía por UDP a $f$ nodos al azar. Usa la carpeta `distribuidos` con su entorno virtual. Guarda este programa como `gossip.py`.

```
import asyncio
import random
import sys

N = 20            # nodos
F = int(sys.argv[1]) if len(sys.argv) > 1 else 1      # vecinos que elige cada nodo por ronda
RONDA = 0.1       # segundos por ronda (una ronda de verdad serían unos segundos)
PUERTO0 = 47000
random.seed(1)

class Nodo(asyncio.DatagramProtocol):
    def __init__(self, i, estado):
        self.i = i
        self.estado = estado
        self.sabe = False
        self.transporte = None

    def connection_made(self, transporte):
        self.transporte = transporte

    def datagram_received(self, datos, direccion):
        if datos == b"rumor" and not self.sabe:
            self.sabe = True
            self.estado["sabe_en"][self.i] = self.estado["ronda"]

async def main():
    bucle = asyncio.get_running_loop()
    estado = {"ronda": 0, "sabe_en": {}}
    nodos = []
    for i in range(N):
        _, nodo = await bucle.create_datagram_endpoint(
            lambda i=i: Nodo(i, estado), local_addr=("127.0.0.1", PUERTO0 + i))
        nodos.append(nodo)
    nodos[0].sabe = True                    # el nodo 0 conoce el rumor
    estado["sabe_en"][0] = 0
    print(f"{N} nodos en UDP, {F} vecino(s) por ronda. El nodo 0 conoce el rumor.")
    ronda = 0
    while sum(n.sabe for n in nodos) < N and ronda < 60:
        ronda += 1
        estado["ronda"] = ronda
        for n in nodos:
            if n.sabe:
                for j in random.sample([k for k in range(N) if k != n.i], F):
                    n.transporte.sendto(b"rumor", ("127.0.0.1", PUERTO0 + j))
        await asyncio.sleep(RONDA)
        print(f"ronda {ronda:2d}: {sum(n.sabe for n in nodos):2d} de {N} conocen el rumor")
    for n in nodos:
        n.transporte.close()
    print(f"todos lo supieron en {ronda} rondas (log2({N}) = 4,3)")

asyncio.run(main())
```

```
# Windows (PowerShell)
python gossip.py 1
python gossip.py 3

# macOS y Linux
python3 gossip.py 1
python3 gossip.py 3
```

**Qué observar:** con $f = 1$, la cuenta casi se duplica cada ronda (2, 4, 8, 12, 17, 18, 20) y todos lo saben en unas 7 rondas; con $f = 3$, bastan unas 4. Con 20 nodos, $\log_2 20 \approx 4{,}3$: el número de rondas se parece a ese logaritmo más una cola, no a 20. El número exacto de rondas cambia un poco de una corrida a otra. Cambia `N` a 200 y verás que las rondas crecen muy poco.

## La instantánea de Chandy y Lamport (1985): un estado global consistente sin detener el sistema

A veces hace falta saber **cómo está todo el sistema en un momento**: para guardar un punto de recuperación, para detectar un interbloqueo repartido en varios nodos, para saber si un cálculo terminó. No se puede pedir a todos los nodos «dime tu estado ahora»: sus relojes no coinciden, y los mensajes en camino no están en ningún nodo.

El ejemplo de los puntos de fidelidad lo muestra. Cecilia Salazar tiene en `n1` 259 puntos (la clave `puntos:15`) y Simón Ríos tiene en `n2` 354 (`puntos:2`). Simón traspasa 100 puntos a Cecilia: `n2` resta 100 (queda en 254) y envía un mensaje «+100» a `n1`, que lo recibe y suma (queda en 359). El total del sistema debe ser **613**, antes, durante y después. Pero si una foto toma el saldo de `n1` después de recibir (359) y el de `n2` antes de enviar (354), suma 713: cien puntos de la nada. Si toma el de `n1` antes de recibir (259) y el de `n2` después de enviar (254), suma 513: cien puntos perdidos, porque iban por el cable.

*Diagrama: **Tres cortes de la misma ejecución.** `n2` resta 100 y envía el mensaje `T`; `n1` lo recibe y suma. El corte 1 pasa por `n2` antes del envío y por `n1` después de la recepción: incluye una recepción sin su envío, y suma 713. El corte 2 pasa por los dos antes del traspaso: 259 + 354 = 613. El corte 3 pasa por `n2` después del envío y por `n1` antes de la recepción: 259 + 254, y el mensaje de 100 que viaja por el canal, que se cuenta aparte: 613.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-6))

**Definición 4.5** (corte consistente). Un **corte** (*cut*) elige, en cada nodo, un punto de su historia. Es **consistente** (*consistent cut*) si, para cada mensaje cuya recepción queda dentro del corte, su envío también queda dentro. El **estado global** de un corte es el estado de cada nodo en su punto, más los mensajes **en tránsito**: los enviados dentro del corte y recibidos fuera.

Chandy y Lamport (1985) dieron un algoritmo para obtener un corte consistente **mientras el sistema sigue trabajando**, sin relojes y sin pausar a nadie. Necesita **canales FIFO** y sin pérdidas entre cada par de nodos, y usa un mensaje especial, el **marcador** (*marker*):

1. **El iniciador** (cualquier nodo) registra su estado local, envía un marcador por cada uno de sus canales de salida y empieza a **registrar** los mensajes que lleguen por cada canal de entrada.
2. **Un nodo que recibe un marcador por un canal** por primera vez: registra su estado local, anota que el estado de **ese canal** es vacío, envía un marcador por cada uno de sus canales de salida y empieza a registrar los mensajes que lleguen por los demás canales de entrada.
3. **Un nodo que recibe un marcador por un canal** cuando ya había registrado su estado: el estado de ese canal es la secuencia de mensajes que llegaron por él desde que el nodo registró su estado hasta este marcador.
4. El nodo termina cuando recibió un marcador por todos sus canales de entrada. La instantánea es el conjunto de los estados registrados de los nodos y de los canales.

*Diagrama: **La instantánea de los puntos, paso a paso.** (1) `n2` resta 100 y envía `T`. (2) `n1` decide empezar: registra 259, envía un marcador y empieza a anotar lo que llegue de `n2`. (3) El marcador llega a `n2`, que registra 254, dice que el canal de `n1` a `n2` está vacío y envía su marcador. (4) `T` llega a `n1`, que lo anota como parte del canal. (5) Llega el marcador de `n2` y `n1` termina. Instantánea: `n1` = 259, `n2` = 254 y el canal de `n2` a `n1` lleva `T` (+100): 613. Abajo a la derecha, la suma ingenua de lo que cada nodo mira cuando quiere: 513.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#04-diagrama-7))

La clave está en el FIFO: un marcador **separa** en cada canal lo que fue enviado antes del registro del emisor de lo que fue después. Lo que llega por un canal antes del marcador fue enviado antes de que el emisor registrara su estado; si el receptor ya había registrado el suyo, ese mensaje quedó fuera de su estado y por eso se anota en el canal. Lo que llega después del marcador fue enviado después del registro del emisor y no pertenece a la instantánea.

**Teorema 4.6** (la instantánea de Chandy y Lamport es un corte consistente). El estado registrado por el algoritmo corresponde a un corte consistente de la ejecución: para todo mensaje, si su recepción está dentro de la instantánea, su envío también.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html#c4-instantanea).** Sea $m$ un mensaje de $a$ a $b$ cuya recepción ocurre antes de que $b$ registre su estado. Hay que ver que $a$ lo envió antes de registrar el suyo. Si no fuera así, $a$ habría enviado $m$ **después** de registrar, y por tanto después de enviar el marcador por el canal de $a$ a $b$ (el marcador sale justo al registrar). Por el FIFO, el marcador llega a $b$ antes que $m$. Pero entonces $b$ registraría su estado al recibir el marcador (o antes), y $m$ llegaría después de que $b$ registró: contradicción con que la recepción de $m$ ocurre antes del registro de $b$. Por tanto, el envío de $m$ está dentro del corte. Los mensajes que $a$ envió antes de registrar y que $b$ recibe después de registrar son exactamente los que llegan por el canal antes del marcador, y son los que el algoritmo anota como estado del canal, de modo que no se pierden. $\square$

∎

Un detalle sutil: la instantánea **no tiene por qué haber ocurrido** como tal: los nodos registraron su estado en momentos distintos, y quizás en ningún instante el sistema estuvo exactamente así. Pero es un estado **al que la ejecución pudo haber llegado**, y eso basta para recuperarse de una falla o para decidir una propiedad estable (una que, una vez cierta, sigue siéndolo: «hay un interbloqueo», «el cálculo terminó»). Los puntos de control de Apache Flink, que guardan el estado de un cálculo de flujo para reiniciarlo tras una falla, usan un algoritmo de la misma familia, con **barreras** que cumplen el papel de los marcadores (Carbone y otros, 2015).

### Práctica (en la terminal): Toma una instantánea con marcadores mientras circulan traspasos

Vas a ejecutar tres nodos con 259, 354 y 0 puntos (total 613) que se traspasan puntos al azar por canales FIFO con retardo. Primero el programa mira cada saldo uno tras otro, sin coordinar. Después, el nodo `n1` inicia una instantánea de Chandy y Lamport con marcadores y se comprueba que el total se conserva. Usa la carpeta `distribuidos`. Guarda este programa como `snapshot.py`.

```
import asyncio
import random
import sys

SEMILLA = int(sys.argv[1]) if len(sys.argv) > 1 else 1
SALDOS = {"n1": 259, "n2": 354, "n3": 0}     # puntos de fidelidad; el total es 613
NODOS = list(SALDOS)
TOTAL = sum(SALDOS.values())
rnd = random.Random(SEMILLA)

class Canal:
    """Canal FIFO de a hacia b: un mensaje no adelanta a otro."""
    def __init__(self, destino):
        self.destino = destino
        self.cola = asyncio.Queue()
        asyncio.create_task(self.entregar())

    def enviar(self, mensaje):
        self.cola.put_nowait((rnd.uniform(0.005, 0.040), mensaje))

    async def entregar(self):
        while True:
            retardo, mensaje = await self.cola.get()
            await asyncio.sleep(retardo)        # en serie: se conserva el orden
            await self.destino.buzon.put((self.origen, mensaje))

class Nodo:
    def __init__(self, nombre):
        self.nombre = nombre
        self.saldo = SALDOS[nombre]
        self.buzon = asyncio.Queue()
        self.salida = {}
        self.estado_guardado = None             # estado registrado en la instantanea
        self.registrando = {}                   # canal de entrada -> mensajes anotados
        self.cerrados = set()

    def conectar(self, otros):
        for o in otros:
            if o is not self:
                c = Canal(o)
                c.origen = self.nombre
                self.salida[o.nombre] = c

    async def trabajar(self):
        while True:
            await asyncio.sleep(rnd.uniform(0.01, 0.03))
            if self.saldo > 0:
                monto = rnd.randint(1, min(50, self.saldo))
                destino = rnd.choice([n for n in NODOS if n != self.nombre])
                self.saldo -= monto
                self.salida[destino].enviar(("traspaso", monto))

    def iniciar_instantanea(self):
        self.estado_guardado = self.saldo
        self.registrando = {n: [] for n in NODOS if n != self.nombre}
        for c in self.salida.values():
            c.enviar(("marcador", None))

    async def recibir(self):
        while True:
            origen, (tipo, valor) = await self.buzon.get()
            if tipo == "traspaso":
                self.saldo += valor
                if self.estado_guardado is not None and origen not in self.cerrados:
                    self.registrando[origen].append(valor)   # estaba en el canal
            elif tipo == "marcador":
                if self.estado_guardado is None:
                    self.estado_guardado = self.saldo        # primer marcador: registra
                    self.registrando = {n: [] for n in NODOS if n != self.nombre}
                    for c in self.salida.values():
                        c.enviar(("marcador", None))
                self.cerrados.add(origen)                    # ese canal quedo cerrado

async def main():
    nodos = {n: Nodo(n) for n in NODOS}
    for n in nodos.values():
        n.conectar(nodos.values())
    for n in nodos.values():
        asyncio.create_task(n.trabajar())
        asyncio.create_task(n.recibir())
    await asyncio.sleep(0.4)
    # Foto ingenua: mira el saldo de cada nodo, uno tras otro, sin coordinar.
    ingenua = 0
    for n in NODOS:
        ingenua += nodos[n].saldo
        await asyncio.sleep(0.03)
    print(f"foto ingenua (saldos leidos uno tras otro): suma {ingenua}  (el total real es {TOTAL})")
    nodos["n1"].iniciar_instantanea()
    while len(nodos["n1"].cerrados) < 2 or any(len(n.cerrados) < 2 for n in nodos.values()):
        await asyncio.sleep(0.01)
    en_canales = 0
    for n in nodos.values():
        print(f"  {n.nombre} registro {n.estado_guardado:3d}   en los canales de entrada: {n.registrando}")
        en_canales += sum(sum(v) for v in n.registrando.values())
    en_nodos = sum(n.estado_guardado for n in nodos.values())
    print(f"instantanea de Chandy y Lamport: {en_nodos} en los nodos + {en_canales} en los canales = {en_nodos + en_canales}")
    print("conservacion del total:", "CORRECTA" if en_nodos + en_canales == TOTAL else "FALLA")

asyncio.run(main())
```

```
# Windows (PowerShell)
python snapshot.py 1
python snapshot.py 2

# macOS y Linux
python3 snapshot.py 1
python3 snapshot.py 2
```

**Qué observar:** la «foto ingenua» da una suma lejos de 613 (suele dar menos, porque los puntos que van por los canales no están en ningún saldo, pero puede dar más) y no hay forma de saber si el resultado es correcto. La instantánea de Chandy y Lamport da, en cada corrida y con cada semilla, exactamente 613: lo que le falta a la suma de los nodos está en los canales de entrada que cada nodo registró. Cambia el argumento (la semilla) y los saldos registrados cambian, pero el total no. El programa garantiza el FIFO con una cola por canal, que entrega en serie: es la condición que el algoritmo necesita.

> **En la práctica.** **Cassandra** difunde por rumor, cada segundo, el estado de cada nodo; **Consul** y **Serf** usan SWIM para la membresía. **ZooKeeper** ofrece difusión atómica (Zab), y **Kafka** da un orden total dentro de cada partición y ninguno entre particiones. **Flink** toma instantáneas consistentes de un cálculo de flujo con barreras, de la familia de los marcadores. En todos, la elección es la misma: pagar por el orden solo donde hace falta. El rumor es barato y probabilístico, el orden causal cuesta un vector por mensaje, y el orden total cuesta un consenso.

## La idea clave

**El orden de entrega es una garantía que se paga**: FIFO es barato, el orden causal cuesta un vector en cada mensaje y un búfer de espera, y el orden total cuesta un consenso (es equivalente a él, y por tanto hereda la imposibilidad de FLP). La **difusión confiable** asegura «todos o nadie» con hasta $n^2$ mensajes; los **protocolos de rumor** cambian esa certeza por una probabilidad y llegan a todos en $\log_2 n + \ln n + O(1)$ rondas con trabajo constante por nodo. La **instantánea de Chandy y Lamport** obtiene un estado global consistente con marcadores sobre canales FIFO, sin relojes ni detener el sistema: en el ejemplo, 259 + 254 + 100 en el canal = 613, y nunca 513 ni 713.

## Pruébate

### Pruébate

- **En el altavoz de mejor esfuerzo, `n1` se cae después de avisarle solo a `n2`. ¿Qué propiedad de la difusión confiable se rompe?**
  Respuesta: El **acuerdo**: `n2` entrega el mensaje y `n3`, que es correcto, no. La difusión ansiosa lo arregla porque `n2` lo reenvía a `n3` antes de entregarlo.
- **¿El orden FIFO implica el orden causal? ¿Y el causal el FIFO?**
  Respuesta: El FIFO no implica el causal (con emisores distintos, «pagado» puede verse sin «creado»). El causal sí implica el FIFO, porque dos mensajes del mismo emisor están ordenados por «ocurrió antes».
- **`n3` tiene $V = [0, 0, 0]$ y recibe de `n2` un mensaje con $W = [1, 1, 0]$. ¿Lo entrega?**
  Respuesta: No: $W[n2] = 1 = V[n2] + 1$ se cumple, pero $W[n1] = 1 > V[n1] = 0$, es decir, depende de un mensaje de `n1` que `n3` no ha entregado. Espera en el búfer.
- **¿Por qué un secuenciador resuelve el orden total pero no es suficiente en la práctica?**
  Respuesta: Porque es un punto único de falla: si se cae, hay que elegir otro y decidir hasta dónde llegó, y eso es un consenso.
- **Con 1.000 nodos y empujar con $f = 1$, ¿unas cuántas rondas se esperan?**
  Respuesta: Unas 18 (en la simulación, 18,0). Cada vez que se multiplican los nodos por 10 se agregan unas 5,7 rondas, no 10 veces más.
- **En la instantánea de los puntos, ¿por qué `n1` anota el mensaje `T` en el estado del canal y no en su saldo?**
  Respuesta: Porque `T` llega a `n1` después de que `n1` registró su saldo (259) y antes de que llegue el marcador de `n2`: `n2` lo envió antes de registrar, y por eso pertenece a la instantánea como estado del canal.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el **acuerdo uniforme** y el acuerdo normal de la difusión confiable, y por qué el segundo permite que un nodo que luego se cae entregue algo que los demás nunca entregan?
   Pista: busca «uniform reliable broadcast» y «regular reliable broadcast».
2. ¿Cómo se mantiene el orden total cuando el secuenciador se cae? ¿Qué es una «época» o «vista» y cómo la usan Zab y Raft?
   Pista: busca «Zab epoch leader election atomic broadcast».
3. ¿Qué problema tienen los protocolos de rumor con los datos que se borran (las «lápidas»), y cómo lo resuelven?
   Pista: busca «gossip tombstones anti-entropy».
4. ¿Cómo hace SWIM para detectar fallas con una carga constante por nodo, y qué agrega la sospecha («suspect») para evitar falsos positivos?
   Pista: busca «SWIM protocol suspicion mechanism Lifeguard».
5. ¿Cómo toma Flink un punto de control cuando un operador recibe barreras por varios canales, y qué es el alineamiento de barreras?
   Pista: busca «Flink barrier alignment unaligned checkpoints».
6. ¿Cómo detecta un grupo de nodos que un cálculo distribuido terminó, cuando no hay un nodo que lo sepa de antemano?
   Pista: busca «Dijkstra-Scholten termination detection».

## Para saber más

### Para saber más

- [Chandy y Lamport, «Distributed Snapshots: Determining Global States of Distributed Systems» (1985)](https://lamport.azurewebsites.net/pubs/chandy.pdf) · el artículo original, en inglés
- [Demers y otros, «Epidemic Algorithms for Replicated Database Maintenance» (1987)](https://bitsavers.org/pdf/xerox/parc/techReports/CSL-89-1_Epidemic_Algorithms_for_Replicated_Database_Maintenance.pdf) · los protocolos de rumor para replicar bases de datos (versión del informe técnico de Xerox PARC, Palo Alto Research Center), en inglés
- [Das, Gupta y Motivala, «SWIM» (2002)](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) · detección de fallas y membresía por rumor, en inglés
- [Carbone y otros, «Lightweight Asynchronous Snapshots for Distributed Dataflows» (2015)](https://arxiv.org/abs/1506.08603) · las instantáneas con barreras de Flink, en inglés
- [Documentación de Cassandra: Dynamo, el rumor y la membresía](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) · cómo usa el rumor un sistema real, en inglés
- [Kleppmann, apuntes «Distributed Systems» (Cambridge)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) · difusión, orden causal y total, y estado global, con ejercicios, en inglés
