---
titulo: "El consenso y Paxos"
curso: "Sistemas distribuidos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El consenso y Paxos

*Cinco servidores deben acordar cuál escritura va primera, uno se cae a la mitad y la red pierde mensajes. Ese es el problema del consenso, y casi todo lo demás en un sistema distribuido (elegir un líder, ordenar un log, confirmar una transacción) es consenso con otro nombre. Este capítulo lo define con precisión, explica por qué equivale a mantener un log replicado y por qué hacen falta $2f + 1$ nodos para tolerar $f$ caídas, desarrolla Paxos de un solo valor con su demostración de seguridad, lo extiende a Multi-Paxos y muestra cómo esquiva el teorema de imposibilidad de Fischer, Lynch y Paterson (FLP): nunca se equivoca, y decide cuando la red se porta bien.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: acuerdo, validez y terminación

La app y la caja de Mirador intentan a la vez cambiar el carrito 15: la app agrega un Croissant y la caja quita el Capuchino. Las réplicas del almacén recibieron las dos peticiones en órdenes distintos y tienen que decidir **una sola** historia, que todas compartan y que no cambie después. Poner a todas de acuerdo en un valor, aun si algunas se caen y la red pierde mensajes, es el problema del **consenso** (*consensus*).

> **Imagínalo así.** Un comité de cinco personas debe fijar la fecha de una reunión, pero solo se comunica por mensajes de texto que a veces no llegan, y cualquiera puede quedarse sin batería. Nadie puede esperar a todos. El comité necesita una regla tal que, una vez que alguien anuncie «quedó el martes», ese martes nunca se pueda cambiar, aunque quien lo anunció desaparezca, y que además el comité termine decidiendo algo y no se quede discutiendo para siempre.

**Definición 8.1** (consenso). Cada proceso propone un valor. Un algoritmo resuelve el consenso si, en toda ejecución, cumple: - **Acuerdo** (*agreement*): dos procesos no deciden valores distintos (incluso si uno de ellos se cae después). - **Validez** (*validity*): el valor decidido fue propuesto por algún proceso. - **Terminación** (*termination*): todo proceso que no falla acaba por decidir. - **Integridad** (*integrity*): ningún proceso decide más de una vez.

*Diagrama: **Cinco propuestas, una sola decisión.** Cinco nodos, `n1` a `n5`, proponen A, B, B, A y B. Todos entran a un protocolo de consenso que corre sobre una red que pierde mensajes. `n4` se cae y no decide; los otros cuatro deciden B. Debajo, las cuatro propiedades: acuerdo y validez (de seguridad), terminación (de vivacidad) e integridad.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-1))

Las cuatro propiedades son de dos clases, que el [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html) distingue. **Acuerdo**, **validez** e **integridad** son de **seguridad** (*safety*, ver [lógica temporal](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html)): dicen que nada malo ocurre, y si se violan lo hacen en un instante concreto, que se puede señalar. **Terminación** es de **vivacidad** (*liveness*): dice que algo bueno ocurre alguna vez, y ningún tramo finito de la ejecución la viola. Basta recordar una frase: un algoritmo de consenso nunca debe equivocarse, y debería acabar. El resultado de Fischer, Lynch y Paterson (FLP, 1985, [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html)) dice que en una red asíncrona con una caída no se pueden garantizar las dos cosas con un algoritmo determinista; la última sección muestra cuál de las dos sacrifica Paxos.

El consenso es la pieza de abajo de casi todo: elegir al líder de un grupo, decidir qué transacción se confirma, asignar un cerrojo, fijar quién es el dueño de una partición. Los productos lo usan con nombres distintos: etcd y Consul (Raft, [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)), ZooKeeper (un protocolo parecido a Paxos), Spanner y Chubby (Paxos), y las cadenas de bloques (otra familia, [capítulo 10](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html)).

## Máquinas de estado replicadas: consenso sobre cada entrada de un log

Una **máquina de estado** (*state machine*) es un programa determinista: dado su estado y un comando, produce siempre el mismo estado nuevo. El almacén del curso lo es: sus comandos son `put(clave, valor)` y su estado es la tabla de claves. Si tres réplicas parten del mismo estado y aplican **los mismos comandos en el mismo orden**, terminan con el mismo estado. Esa es la idea de la **replicación de máquina de estado** (*state machine replication*), que Leslie Lamport bosquejó en 1978 y Fred Schneider desarrolló en 1990.

Lo único que hace falta, entonces, es que las réplicas se pongan de acuerdo en **el orden**. Para eso se arma un **log** (*registro*): una lista de ranuras numeradas, y para cada ranura se corre **una instancia de consenso** que decide qué comando ocupa esa ranura. Una vez decidida, la ranura no cambia nunca.

*Diagrama: **Un log replicado.** Tres réplicas guardan cada una la misma lista de comandos del almacén en ranuras: 1, `put(carrito:15, {3:1, 13:1})`; 2, `put(stock:3:14, 0)`; 3, `put(carrito:15, {13:1})`; 4, `put(carrito:15, {})`. Cada ranura es una decisión de consenso. `n1` y `n2` tienen las cuatro y su estado es `carrito:15 = {}` y `stock:3:14 = 0`; `n3` solo recibió las tres primeras y su estado es `carrito:15 = {13:1}`: va atrasada, pero no se contradice con las demás.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-2))

Tener un consenso sobre una ranura es equivalente a tener un log replicado, y lo mismo a una **difusión de orden total** (*total order broadcast*), la de la sección 4 del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html): Chandra y Toueg mostraron en 1996 que cada una se construye con la otra. Por eso este capítulo habla de un valor y el siguiente, de un log: son el mismo problema.

## Quórums de mayoría y por qué hacen falta 2f + 1 nodos para tolerar f caídas

Un **quórum** (*quorum*) es un subconjunto de nodos cuya respuesta basta para avanzar. El más usado en consenso es la **mayoría** (*majority*): más de la mitad de los nodos. Su propiedad esencial es que **dos mayorías cualesquiera se cruzan**: si hay $n$ nodos y cada quórum tiene al menos $\lfloor n/2 \rfloor + 1$, la intersección de dos quórums tiene al menos $2(\lfloor n/2 \rfloor + 1) - n \ge 1$ nodos. Ese nodo común es el testigo que impide que dos decisiones se contradigan: lo vio todo lo que cualquiera de las dos mayorías hizo.

*Diagrama: **Dos mayorías siempre comparten un nodo.** A la izquierda, cinco nodos en pentágono, con `n1` arriba. La mayoría Q1 es `{n1, n2, n3}` y la Q2 es `{n3, n4, n5}`; `n3`, en las dos, es el testigo. A la derecha, una tabla: con 3 nodos la mayoría es 2 y se tolera 1 caída; con 4, la mayoría es 3 y se tolera 1 (no mejora); con 5, la mayoría es 3 y se toleran 2; con 7, la mayoría es 4 y se toleran 3.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-3))

**Teorema 8.2** (cuántos nodos hacen falta). Para tolerar $f$ caídas con mensajes que pueden tardar lo que quieran, un algoritmo de consenso necesita $n \ge 2f + 1$ nodos. Con $n = 2f + 1$ basta una mayoría, de $f + 1$ nodos.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#c8-mayorias).** Suficiencia: con $n = 2f + 1$ y a lo sumo $f$ caídas, siempre responden $n - f = f + 1$ nodos, que es una mayoría, así que un algoritmo puede esperar a una mayoría sin bloquearse; y dos mayorías se cruzan, porque $2(f+1) > 2f + 1$.

Necesidad: sea $n \le 2f$. Dividamos los nodos en dos grupos $A$ y $B$, cada uno con a lo sumo $f$ nodos. Todos los de $A$ proponen 0 y todos los de $B$ proponen 1. En una primera ejecución, los de $B$ se caen al empezar: como se toleran $f$ caídas, los de $A$ deben decidir, y deciden 0, porque no pueden distinguir esta ejecución de una en que todos proponen 0, y allí la validez exige decidir 0. En una segunda, se caen los de $A$ y los de $B$ deciden 1, por lo mismo: no la distinguen de una en que todos proponen 1. En una tercera nadie se cae, pero todos los mensajes entre $A$ y $B$ se retrasan hasta que los dos grupos hayan decidido. Para $A$, esta ejecución es indistinguible de la primera, así que decide 0; para $B$, de la segunda, así que decide 1. Se viola el acuerdo. Por lo tanto, con $n \le 2f$ no existe tal algoritmo. $\blacksquare$

∎

La consecuencia práctica es que se despliegan grupos de 3 o de 5 nodos (tolerar 1 o 2 caídas) y casi nunca de números pares: un cuarto nodo cuesta lo mismo que cualquier otro y no tolera más caídas que tres. Y que, mientras haya mayoría, el sistema sigue; si se pierde la mayoría, se detiene, pero no se equivoca.

## Paxos de un solo valor (Lamport): preparar, prometer, aceptar

**Paxos** es el algoritmo de consenso más conocido. Lamport lo describió en 1990 en un artículo, «The Part-Time Parliament», que se publicó en 1998 contado como la historia de un parlamento en una isla griega, y lo explicó en 2001 sin metáforas en «Paxos Made Simple».

> **Imagínalo así.** En la isla de Paxos, los legisladores entran y salen del recinto a su antojo y solo se pueden dejar notas. Para aprobar un decreto, un legislador escoge un número de propuesta que nadie haya usado y pregunta a los demás: «¿prometen no aceptar nada con un número menor, y me dicen qué aceptaron ya?». Si una mayoría promete, el legislador propone un decreto, pero está **obligado** a proponer el de mayor número que alguien le haya contado, si existe. Así, un decreto que una mayoría ya aceptó sobrevive a cualquier cambio de legislador.

El algoritmo tiene tres papeles que una misma máquina puede cumplir a la vez: los **proponentes** (*proposers*) quieren que se elija un valor; los **aceptadores** (*acceptors*) votan, y son los que guardan la memoria del algoritmo; los **aprendices** (*learners*) se enteran del resultado. Cada proponente usa **números de ronda** únicos y crecientes (por ejemplo, `p1` usa 1, 3, 5… y `p2` usa 2, 4, 6…). Cada aceptador recuerda dos cosas, en disco: la mayor promesa que hizo y el último par (número, valor) que aceptó.

**Fase 1: preparar y prometer.** 1. El proponente elige un número $n$ y envía `prepare(n)` a todos los aceptadores. 2. Un aceptador que recibe `prepare(n)` con $n$ mayor que cualquier número que haya prometido **promete** no aceptar propuestas con número menor que $n$, y responde `promise(n, (m, w))` con el par (número, valor) que aceptó por última vez, o con «nada». Si $n$ no es mayor que su promesa, la ignora (o responde que no).

**Fase 2: proponer y aceptar.** 3. Si el proponente recibió promesas de una **mayoría**, elige el valor: el $w$ del par con mayor $m$ entre las respuestas, y su propio valor solo si nadie reportó nada. Envía `accept(n, v)` a los aceptadores. 4. Un aceptador que recibe `accept(n, v)` lo **acepta** si $n$ es al menos su promesa, y responde `accepted(n)`. 5. Cuando una mayoría de aceptadores aceptó el mismo par $(n, v)$, el valor $v$ está **elegido** (*chosen*). El proponente que reúne los `accepted` lo sabe y lo anuncia.

*Diagrama: **Paxos con un solo valor: dos fases, dos viajes de ida y vuelta.** El tiempo corre hacia la derecha. El proponente `p1` envía ① `prepare(1)` a `n1`, `n2` y `n3`; ② cada uno responde `promise(1, —)`. Luego ③ envía `accept(1, A)` y ④ cada uno responde `accepted(1, A)`. ⑤ Una mayoría aceptó: A queda elegido. Abajo, los corchetes de la fase 1 y la fase 2, cada una de un viaje de ida y vuelta (RTT, *round-trip time*).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-4))

Fíjate en que no hay nada sobre tiempos de espera, relojes ni quién está vivo: los mensajes pueden perderse, repetirse o llegar en cualquier orden, y los nodos pueden caerse y volver. Solo se exige que los aceptadores no olviden: **deben escribir en disco su promesa y lo que aceptaron antes de responder**, igual que el diario de una [base de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html). El primer laboratorio lo muestra: un aceptador que se reinicia sin su disco permite elegir dos valores.

> **Laboratorio interactivo: Paxos paso a paso con tres aceptadores: elige qué mensajes llegan y en qué orden, y comprueba que nunca se eligen dos valores**
>
> Empieza con el guion B (el segundo proponente hereda el valor): pulsa «Siguiente del guion» y mira cómo `n2`, que está en las dos mayorías, le cuenta a `p2` lo que aceptó, de modo que `p2` propone A y no su propio B. Después prueba el guion A (el camino feliz) y el C, donde un aceptador se reinicia sin disco y el laboratorio muestra dos valores elegidos. Por último, elige «Libre»: inicia rondas de `p1` y `p2`, entrega o pierde mensajes de la lista, apaga aceptadores o usa «Paso al azar» con la pérdida activada, e intenta que se elijan dos valores.
>
> p1 quiere elegir A (la app agrega un Croissant al carrito) y p2 quiere elegir B (la caja quita el Capuchino). Los números de ronda son 1, 3, 5… para p1 y 2, 4, 6… para p2. Una mayoría son 2 de los 3 aceptadores. Cada aceptador guarda su promesa y lo que aceptó «en disco»: apagarlo y encenderlo no los cambia, pero «Reiniciar sin disco» los borra, que es justo lo que no debe pasar. «Elegido» lo calcula el laboratorio mirando qué aceptaron los aceptadores, no lo que cree cada proponente.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-lab-1

### Práctica (en la terminal): Paxos de un solo valor en 100 líneas de Python

Vas a correr una simulación de Paxos con dos proponentes (`p1` quiere A y `p2` quiere B) y tres aceptadores, donde cada mensaje puede perderse, y vas a comprobar que nunca se eligen dos valores. Es un simulador sin red: cada paso de un proponente es una fase completa hacia los tres aceptadores. Usa solo la biblioteca estándar. Necesitas la carpeta `distribuidos` y el entorno virtual de las prácticas anteriores; si no los tienes, créalos como en el [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html) (carpeta `distribuidos`, `python -m venv .venv` y activarlo). Guarda este programa como `paxos.py`:

```
import random
import sys

MAYORIA = 2  # de 3 aceptadores

class Aceptador:
    def __init__(self, nombre, registro):
        self.nombre, self.registro = nombre, registro
        self.promesa = 0          # el mayor número prometido
        self.aceptado = None      # (número, valor) del último accept aceptado

    def prepara(self, n):
        if n > self.promesa:
            self.promesa = n
            return ("promesa", self.aceptado)
        return ("no", self.promesa)

    def acepta(self, n, v):
        if n >= self.promesa:
            self.promesa, self.aceptado = n, (n, v)
            self.registro.setdefault((n, v), set()).add(self.nombre)
            return ("aceptado", None)
        return ("no", self.promesa)

class Proponente:
    def __init__(self, nombre, ident, valor):
        self.nombre, self.ident, self.valor = nombre, ident, valor
        self.ronda, self.n, self.fase, self.v, self.decidido = 0, 0, "preparar", None, None

    def paso(self, aceptadores, rng, perdida):
        """Una fase completa. Cada mensaje (ida o vuelta) se pierde con probabilidad `perdida`."""
        resp = []
        if self.fase == "preparar":
            self.ronda += 1
            self.n = 2 * (self.ronda - 1) + self.ident   # p1: 1, 3, 5…  p2: 2, 4, 6…
            msg = f"{self.nombre} prepare({self.n}):"
            for a in aceptadores:
                if rng.random() < perdida:
                    msg += f" {a.nombre} no lo recibe;"
                    continue
                r = a.prepara(self.n)
                if rng.random() < perdida:
                    msg += f" {a.nombre} responde pero se pierde;"
                    continue
                resp.append(r)
                msg += f" {a.nombre} {'promete' if r[0] == 'promesa' else 'ignora (ya prometió ' + str(r[1]) + ')'};"
            promesas = [r[1] for r in resp if r[0] == "promesa"]
            if len(promesas) >= MAYORIA:
                previos = [p for p in promesas if p is not None]
                self.v = max(previos)[1] if previos else self.valor   # hereda el valor del mayor número
                self.fase = "aceptar"
                msg += f"  -> mayoría; propone {self.v}" + (" (heredado)" if previos else "")
            return msg
        msg = f"{self.nombre} accept({self.n}, {self.v}):"
        for a in aceptadores:
            if rng.random() < perdida:
                msg += f" {a.nombre} no lo recibe;"
                continue
            r = a.acepta(self.n, self.v)
            if rng.random() < perdida:
                msg += f" {a.nombre} responde pero se pierde;"
                continue
            resp.append(r)
            msg += f" {a.nombre} {'acepta' if r[0] == 'aceptado' else 'ignora (ya prometió ' + str(r[1]) + ')'};"
        if sum(r[0] == "aceptado" for r in resp) >= MAYORIA:
            self.decidido = self.v
            msg += f"  -> {self.nombre} sabe que {self.v} quedó elegido"
        else:
            self.fase = "preparar"
        return msg

def elegidos(registro):
    return {v for (n, v), quienes in registro.items() if len(quienes) >= MAYORIA}

def correr(politica, semilla=1, perdida=0.0, max_pasos=24, traza=True):
    rng = random.Random(semilla)
    registro = {}
    acept = [Aceptador(f"n{i}", registro) for i in (1, 2, 3)]
    p = {"p1": Proponente("p1", 1, "A"), "p2": Proponente("p2", 2, "B")}
    guion = ["p1", "p2"] + ["p1", "p1", "p2", "p2"] * 50
    for k in range(max_pasos):
        if politica == "duelo":
            quien = guion[k]
        elif politica == "lider":
            quien = "p1"          # p2 espera: p1 es el líder
        else:
            quien = rng.choice(["p1", "p2"])
        if p[quien].decidido is not None:
            if all(x.decidido is not None for x in p.values()) or politica == "lider":
                break
            continue
        msg = p[quien].paso(acept, rng, perdida)
        if traza:
            print(f"paso {k + 1:2d}  {msg}")
        if len(elegidos(registro)) > 1:
            print("¡SEGURIDAD VIOLADA!", elegidos(registro))
    if traza:
        for a in acept:
            print(f"  {a.nombre}: promesa={a.promesa} aceptado={a.aceptado}")
        print("valores elegidos:", sorted(elegidos(registro)) or "ninguno")
    return elegidos(registro), k + 1

if __name__ == "__main__":
    modo = sys.argv[1] if len(sys.argv) > 1 else "azar"
    if modo == "muchas":
        n = int(sys.argv[2]) if len(sys.argv) > 2 else 2000
        perdida = float(sys.argv[3]) if len(sys.argv) > 3 else 0.3
        decidieron = violaciones = 0
        for s in range(n):
            ev, _ = correr("azar", semilla=s, perdida=perdida, max_pasos=60, traza=False)
            decidieron += len(ev) >= 1
            violaciones += len(ev) > 1
        print(f"{n} ejecuciones con {perdida:.0%} de mensajes perdidos: decidieron {decidieron}, "
              f"sin decisión {n - decidieron}, con dos valores elegidos {violaciones}")
    else:
        semilla = int(sys.argv[2]) if len(sys.argv) > 2 else 1
        perdida = float(sys.argv[3]) if len(sys.argv) > 3 else 0.0
        correr(modo, semilla, perdida)
```

```
python paxos.py lider
python paxos.py azar 3 0.2
```

1. Con `lider`, cuenta los pasos hasta que se elige un valor.
2. Con `azar 3 0.2`, lee la traza: busca una fase 2 en que el proponente propone un valor «(heredado)» en lugar del suyo.
3. Cambia la semilla (el 3) y la pérdida (el 0.2) y vuelve a correr.

**Qué observar:** que con un solo proponente y sin pérdida se elige A en dos pasos (una fase 1 y una fase 2); que en la traza con pérdida hay rondas que fracasan y se reintentan con un número mayor (los números suben de dos en dos), y que cuando un aceptador ya había aceptado un valor, el proponente siguiente lo adopta en lugar del suyo, de modo que `valores elegidos` nunca tiene más de un elemento. Con la semilla 3 y 20 % de pérdida, `p2` termina eligiendo B y `p1` lo hereda.

## La demostración de seguridad de Paxos

La seguridad de Paxos (nunca se eligen dos valores) se demuestra con un argumento corto. Una **propuesta** es un par $(n, v)$ que algún proponente envía en un `accept`. Se supone que cada proponente usa números distintos de los de los demás y que, con un número, propone a lo sumo un valor (así dos propuestas con el mismo número tienen el mismo valor). Los aceptadores cumplen las reglas de la sección anterior: su promesa $p$ nunca baja; si prometen $n$ nunca aceptan después un número menor; y reportan el par de mayor número que aceptaron hasta ese momento.

**Teorema 8.3** (seguridad de Paxos). Si la propuesta $(n, v)$ fue elegida (aceptada por una mayoría), toda propuesta $(n', v')$ con $n' > n$ que se envíe tiene $v' = v$. En consecuencia, a lo sumo un valor puede ser elegido.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#c8-seguridad).** Por inducción fuerte sobre $n'$. Supongamos que toda propuesta enviada con número $m$, $n \le m < n'$, tiene valor $v$ (para $m = n$ es la hipótesis). Sea $(n', v')$ una propuesta enviada. Su proponente recibió promesas para $n'$ de una mayoría $R$. Sea $Q$ la mayoría que aceptó $(n, v)$. Como dos mayorías se cruzan, hay un aceptador $a \in Q \cap R$.

El aceptador $a$ aceptó $(n, v)$ **antes** de prometer $n'$: si hubiera prometido $n'$ antes, no habría aceptado después el número $n < n'$. Cuando $a$ prometió $n'$, reportó el par de mayor número que había aceptado hasta entonces, digamos $(m, w)$. Como el número aceptado por $a$ no decrece, $m \ge n$; y como cualquier número aceptado antes de prometer $n'$ es menor que $n'$, $m < n'$. Así $n \le m < n'$, y por la hipótesis de inducción, $w = v$.

El proponente toma el valor del par de mayor número entre las promesas de $R$. Ese número es al menos $m \ge n$ y, por la misma razón, menor que $n'$, de modo que por la hipótesis de inducción su valor es $v$. Entonces $v' = v$.

Para la consecuencia: si dos propuestas $(n_1, v_1)$ y $(n_2, v_2)$ fueran elegidas con $n_1 \le n_2$, la propuesta $(n_2, v_2)$ se envió, así que $v_2 = v_1$: si $n_2 > n_1$ por lo anterior, y si $n_2 = n_1$ porque un número tiene un solo valor. $\blacksquare$

∎

El argumento muestra dónde vive la seguridad: en el aceptador común a las dos mayorías, que obliga al proponente nuevo a **heredar** el valor. Es lo que dibuja la figura. También explica la regla de disco: si `a` olvidara lo que aceptó, ya no pondría a salvo el valor.

*Diagrama: **La clave de la seguridad: la mayoría de la ronda 2 incluye a alguien que aceptó A.** Cinco líneas de vida: `p1`, `p2`, `n1`, `n2` y `n3`. Ronda 1: `p1` envía ① `prepare(1)` a `n1` y `n2`, que ② prometen; ③ `accept(1, A)` y ④ ambos aceptan: A queda elegido por una mayoría; `p1` se cae sin saberlo. Ronda 2: ⑤ `p2` envía `prepare(2)` a `n2` y `n3` (a `n1` el mensaje se pierde); ⑥ `n2` promete y responde que aceptó (1, A), y `n3` promete sin nada; ⑦ `p2` debe proponer `accept(2, A)`, no su propio valor.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-5))

## Multi-Paxos: un líder estable para muchas decisiones

Paxos de un solo valor decide una ranura y cuesta dos viajes de ida y vuelta. Para un log hay que correrlo una vez por ranura, y repetir la fase 1 cada vez sería un desperdicio. **Multi-Paxos** lo evita con un **líder estable** (*stable leader*): un proponente que hace la fase 1 **una sola vez** con un número $n$ que vale para todas las ranuras desde la siguiente libre, y desde entonces cada comando cuesta solo la fase 2: el líder le asigna la siguiente ranura, envía `accept` a una mayoría y, cuando esta responde, el comando está decidido. El costo de un comando baja a un viaje de ida y vuelta entre el líder y su mayoría.

*Diagrama: **Multi-Paxos: la fase 1 una sola vez, y después solo la fase 2.** Cuatro líneas de vida: el cliente `c1`, el líder `n1`, `n2` y `n3`. El líder envía `prepare(5)` para todas las ranuras desde la 7 y recibe promesas. Después, tres comandos del cliente (ranuras 7, 8 y 9): cada uno llega al líder, que envía `accept(5, ranura)` a `n2` y `n3`, recibe `accepted` y responde `ok` al cliente. Cada comando cuesta una sola fase 2.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-6))

En una red del centro de datos de Nube Ejemplo, donde el RTT (*round-trip time*, tiempo de ida y vuelta) entre nodos es de 0,5 ms, el viaje del líder a su mayoría casi no pesa frente a los 20 ms que separan al cliente del centro de datos; lo que más suele costar es esperar a que cada aceptador escriba en disco (el `fsync`, la llamada que obliga al sistema operativo a dejar los datos en el disco y no en memoria), por lo que las implementaciones agrupan varios comandos en un solo `accept`. Hay detalles que el algoritmo del papel no cubre y las implementaciones resuelven: **elegir al líder** (con tiempos de espera y latidos, y arriendos del líder para poder leer sin consultar a la mayoría), **llenar huecos** del log con comandos vacíos cuando un líder nuevo encuentra ranuras a medias, **compactar** el log con instantáneas y **cambiar la membresía** del grupo. El artículo «Paxos Made Live» (Chandra, Griesemer y Redstone, 2007) cuenta lo que costó llevarlo a Chubby, el servicio de cerrojos de Google, y Spanner corre una máquina Multi-Paxos por cada partición. Raft ([capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)) es, en esencia, Multi-Paxos reorganizado para que cada una de esas piezas esté especificada de antemano. Variantes posteriores como EPaxos (sin líder) y Flexible Paxos (que relaja qué quórums deben cruzarse) no se tratan aquí.

## Cómo esquiva Paxos a FLP: seguridad siempre, vivacidad cuando la red se porta bien

FLP dice que ningún algoritmo determinista garantiza acuerdo, validez y terminación en una red asíncrona con una caída posible. Paxos no lo contradice: **mantiene siempre la seguridad** (el teorema de la sección anterior no supone nada sobre el tiempo) y **sacrifica la vivacidad en el peor caso**. Hay ejecuciones en que nadie decide jamás. La más conocida es el **duelo de proponentes**: `p1` prepara con el 1 y recibe promesas; `p2` prepara con el 2, lo que invalida las promesas de `p1`; el `accept(1, A)` de `p1` es ignorado; `p1` prepara con el 3, lo que invalida a `p2`, cuyo `accept(2, B)` es ignorado; y así sin fin. Se llama **bloqueo vivo** (*livelock*) porque los dos proponentes avanzan sin cesar y no llegan a ningún lado.

*Diagrama: **Bloqueo vivo: dos proponentes que se interrumpen para siempre.** `p1` y `p2`, arriba, envían alternadamente mensajes a los tres aceptadores, en la banda inferior. `prepare(1)` y `prepare(2)` obtienen promesas; el `accept(1, A)` de `p1` es ignorado (✕) porque ya se prometió el 2; `p1` prepara con el 3 y el `accept(2, B)` de `p2` es ignorado; `p2` prepara con el 4 y el `accept(3, A)` de `p1` es ignorado, y así siempre. Ningún valor se elige y ninguno se contradice.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-diagrama-7))

La salida práctica es hacer que ese caso casi nunca ocurra, no que sea imposible. En el modelo **parcialmente síncrono** de Dwork, Lynch y Stockmeyer (1988), la red tarda lo que quiera hasta un momento desconocido y, desde entonces, se porta bien. Basta con un **detector de fallas** que, con el tiempo, haga que todos confíen en el mismo proponente vivo: ese es el **líder**, y un solo proponente no se interrumpe a sí mismo. Chandra, Hadzilacos y Toueg mostraron en 1996 que este detector, llamado $\Omega$, es el más débil que hace falta para resolver el consenso con mayoría de nodos correctos. En la práctica, además, se añade una **espera al azar** antes de reintentar, como en Ethernet, para romper la simetría cuando dos proponentes coinciden. El segundo laboratorio compara esas políticas.

> **Laboratorio interactivo: Dos proponentes que se interrumpen: provoca el bloqueo vivo y resuélvelo con un líder**
>
> Empieza con «Turnos adversos» y pulsa «10 pasos» varias veces: los números de ronda suben, las promesas crecen y ningún aceptador acepta nada. Cambia a «A mano» e intenta provocarlo tú con «Paso de p1» y «Paso de p2». Luego prueba «Con espera al azar» y «Con líder» y pulsa «Probar 200 semillas» para ver en cuántas ejecuciones se decide y en cuánto tiempo. Activa la pérdida de mensajes y observa que la seguridad se mantiene.
>
> p1 quiere elegir A y p2 quiere elegir B; los números de ronda son 1, 3, 5… para p1 y 2, 4, 6… para p2. Mayoría: 2 de 3. Un aceptador responde «no» (con la promesa que ya hizo) a un número menor, como en la optimización habitual del protocolo. «Turnos adversos» es el peor orden posible: p1 prepara, p2 prepara, p1 propone (y falla), p1 prepara de nuevo, p2 propone (y falla), p2 prepara de nuevo… Con una semilla fija, el sorteo da siempre lo mismo; «Otra semilla» cambia el sorteo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html#08-lab-2

### Práctica (en la terminal): El duelo de proponentes y miles de ejecuciones con mensajes perdidos

Con el programa `paxos.py` de la práctica anterior, vas a provocar el bloqueo vivo con un orden de turnos adverso, a resolverlo con un líder y a comprobar la seguridad en 2.000 ejecuciones al azar con mensajes perdidos. Necesitas la carpeta `distribuidos` y el entorno virtual activo.

```
python paxos.py duelo
python paxos.py lider
python paxos.py muchas 2000 0.6
```

1. Cuenta cuántas veces se repite el patrón «prepare, accept ignorado» con `duelo`, y mira las promesas de los aceptadores al final.
2. Corre `python paxos.py muchas 2000 0.3` y compara con el de 0.6.

**Qué observar:** que con `duelo` hay 24 pasos y `valores elegidos: ninguno`, con las promesas subiendo hasta el 13 y ningún aceptador con nada aceptado; que con `lider` se elige A en dos pasos; y que con 2.000 ejecuciones al azar y 60 % de mensajes perdidos, 1.041 deciden y 959 no han decidido en 60 pasos, pero **ninguna** tiene dos valores elegidos. Con 30 % de pérdida decidieron las 2.000. La vivacidad depende de la red, la seguridad no.

## La idea clave

El **consenso** exige acuerdo, validez, integridad (seguridad) y terminación (vivacidad), y es lo mismo que ordenar un log: se corre una instancia por ranura de una máquina de estado replicada. Hacen falta $2f + 1$ nodos para tolerar $f$ caídas, porque **dos mayorías siempre se cruzan** y ese nodo común es el testigo que impide decisiones contradictorias. **Paxos** lo logra en dos fases: preparar y prometer, proponer y aceptar, con la regla de que el proponente debe heredar el valor de mayor número que le reporten, y con la de que los aceptadores guardan su estado en disco antes de responder. Su seguridad no depende del tiempo; su vivacidad sí, así que esquiva a FLP sacrificando la terminación en el peor caso (el duelo de proponentes) y recuperándola con un líder estable, que es lo que hace **Multi-Paxos** para decidir cada comando con un solo viaje de ida y vuelta.

## Pruébate

### Pruébate

- **¿Cuántos nodos hacen falta para tolerar 2 caídas, y por qué cuatro nodos no mejoran a tres?**
  Respuesta: Cinco, porque $2f + 1 = 5$. Con cuatro la mayoría es 3 y solo se toleran 1 caída, lo mismo que con tres: el cuarto nodo solo agrega costo.
- **Un proponente recibe promesas de `n2`, que aceptó (1, A), y de `n3`, que no aceptó nada. ¿Qué valor debe proponer en su `accept`?**
  Respuesta: A, el valor del par de mayor número reportado, aunque quiera otro valor. Es la regla que impide contradecir una decisión que una mayoría pudo haber tomado.
- **¿Por qué un aceptador debe escribir su promesa en disco antes de responder?**
  Respuesta: Si se reiniciara sin recordarla, podría aceptar un número menor que uno que ya prometió, o decir «no he aceptado nada» cuando sí lo hizo, y entonces dos valores distintos podrían ser elegidos (el guion C del laboratorio).
- **¿Qué propiedad de consenso sacrifica Paxos para esquivar el teorema FLP y cuándo se recupera?**
  Respuesta: La terminación (vivacidad), en el peor caso, por ejemplo con el duelo de proponentes. Se recupera cuando la red se porta bien el tiempo suficiente para que haya un líder estable.
- **¿Qué cambia entre Paxos de un solo valor y Multi-Paxos?**
  Respuesta: Con un líder estable se hace la fase 1 una sola vez para todas las ranuras futuras, y cada comando cuesta solo la fase 2: un viaje de ida y vuelta del líder a una mayoría.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Flexible Paxos y por qué los quórums de la fase 1 y los de la fase 2 solo necesitan cruzarse entre sí, no consigo mismos?
   Pista: busca «Flexible Paxos quorum intersection revisited».
2. ¿Cómo evita EPaxos tener un líder y qué ocurre con los comandos que entran en conflicto?
   Pista: busca «Egalitarian Paxos Moraru Andersen Kaminsky».
3. ¿Qué es un arriendo del líder (*leader lease*) y por qué su seguridad depende de que los relojes tengan una deriva acotada?
   Pista: busca «leader lease clock drift Paxos Raft».
4. ¿Cómo cambia la membresía de un grupo Paxos sin perder la seguridad, y qué papel cumple el parámetro $\alpha$ de Lamport?
   Pista: busca «Paxos reconfiguration alpha Lamport».
5. ¿Qué pasa si el líder de Multi-Paxos cae a mitad de una ranura, y cómo la completa el líder nuevo?
   Pista: busca «Multi-Paxos leader failure gap filling no-op».

## Para saber más

### Para saber más

- [Lamport, «Paxos Made Simple» (2001)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf) · el algoritmo contado sin la isla, en inglés
- [Lamport, «The Part-Time Parliament» (1998)](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) · el artículo original, con la metáfora griega, en inglés
- [Schneider, «Implementing Fault-Tolerant Services Using the State Machine Approach» (1990)](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf) · la replicación de máquina de estado, en inglés
- [Burrows, «The Chubby Lock Service» (2006)](https://research.google.com/archive/chubby-osdi06.pdf) · el servicio de cerrojos de Google construido sobre Paxos, en inglés
- [van Renesse y Altinbuken, «Paxos Made Moderately Complex» (2015)](https://www.cs.cornell.edu/home/rvr/Paxos/paxos.pdf) · Multi-Paxos con todos los detalles, en inglés
- [Fischer, Lynch y Paterson, «Impossibility of Distributed Consensus with One Faulty Process» (1985)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf) · el teorema FLP, en inglés
