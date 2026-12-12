---
titulo: "Tolerancia a fallas bizantinas: cuando un nodo miente"
curso: "Sistemas distribuidos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tolerancia a fallas bizantinas: cuando un nodo miente

*Hasta aquí los nodos podían caerse, tardar o perder mensajes, pero nunca mentían: si una réplica decía «el valor es 0», era 0. Este capítulo quita esa confianza. Un nodo con un error de programa, un disco corrupto o un intruso al mando puede decirle a cada vecino algo distinto, y aun así los honestos tienen que ponerse de acuerdo. Veremos por qué para tolerar f nodos que mienten hacen falta más de 3f, cómo las firmas digitales cambian el problema, cómo PBFT (*Practical Byzantine Fault Tolerance*, tolerancia práctica a fallas bizantinas) lo resuelve en tres fases y cómo la cadena de bloques de Nakamoto lo evita con una apuesta probabilística, y cuándo vale la pena pagar ese costo en vez de usar Raft.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html.

El material de Computación está en proceso de curado: puede tener errores.

## Los generales bizantinos (Lamport, Shostak y Pease, 1982)

En el [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html) clasificamos las fallas: un nodo puede **caerse** (deja de responder), **omitir** mensajes o, la peor, tener una **falla bizantina** (*Byzantine fault*): hace cualquier cosa, incluida mentir de manera distinta a cada interlocutor. Los capítulos [8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html) y [9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html) resolvieron el consenso sin esa última. Paxos y Raft suponen que cada mensaje que llega fue enviado de buena fe: un líder de Raft que dijera a un seguidor «confirmé la entrada 5» sin haberla confirmado rompería todo, y nada en el algoritmo lo detectaría.

Leslie Lamport, Robert Shostak y Marshall Pease plantearon en 1982 el problema con una parábola: «El problema de los generales bizantinos» (*The Byzantine Generals Problem*). Los motivaba el control de aviones con varias computadoras, en que un componente averiado puede dar información contradictoria a distintas partes del sistema.

> **Imagínalo así.** Varios generales sitian una ciudad, cada uno con su ejército, y solo se comunican con mensajeros. Si todos atacan a la vez, ganan; si solo algunos atacan, pierden. Hay un comandante que da la orden y varios tenientes que la repiten. Pero algunos generales pueden ser traidores: dirán «atacar» a uno y «retirarse» a otro, o mentirán sobre lo que otro les dijo. Los leales deben terminar con una decisión común sin saber quiénes son los traidores.

**Definición 10.1** (el problema de los generales bizantinos). Un **comandante** manda una orden, atacar o retirarse, a $n - 1$ **tenientes**. Algunos de los generales, el comandante incluido, pueden ser **traidores**. Se pide un algoritmo que cumpla dos condiciones: - **IC1** (acuerdo): todos los tenientes leales obedecen la misma orden. - **IC2** (validez): si el comandante es leal, todos los tenientes leales obedecen la orden que dio.

Es el consenso de siempre con un adversario peor: acuerdo y validez, pero los nodos defectuosos ya no se limitan a callar. Un enfoque ingenuo falla enseguida. Si cada teniente simplemente obedeciera lo que oyó del comandante y este fuera traidor, mandaría «atacar» a unos y «retirarse» a otros y violaría IC1. Los tenientes pueden repetirse entre ellos lo que oyeron, pero entonces el traidor puede ser un teniente que miente al repetirlo. Los dos algoritmos del artículo suponen un sistema síncrono, donde se sabe cuánto esperar y por tanto se detecta que un mensaje no llegó. Hay dos modelos de mensajes: **orales** (*oral messages*), que cualquiera puede inventar, y **firmados** (*signed messages*), que no se pueden falsificar. Empezamos por los orales.

## Por qué hacen falta 3f + 1 nodos, con la demostración para tres generales

El resultado central del artículo es una cota exacta: con mensajes orales, el problema tiene solución si y solo si hay **más de $3f$ generales** para $f$ traidores, es decir, $n \ge 3f + 1$. Con un traidor hacen falta cuatro. Veamos por qué con tres es imposible.

*Diagrama: **Tres generales y un traidor: el teniente 1 no puede distinguir los dos casos.** En el escenario A, el comandante es leal y manda atacar a los dos tenientes, pero el teniente 2 es traidor y dice que el comandante le ordenó retirarse. En el escenario B, el traidor es el comandante: manda atacar al teniente 1 y retirarse al teniente 2, y el teniente 2, leal, repite lo que oyó. En los dos escenarios el teniente 1 recibe exactamente lo mismo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-1))

**Teorema 10.2** (tres generales no bastan). No existe un algoritmo con mensajes orales que resuelva el problema de los generales bizantinos con tres generales si uno de ellos puede ser traidor.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#c10-tres).** Por contradicción: supongamos que existe un algoritmo que cumple IC1 e IC2 con un comandante $C$ y dos tenientes $T_1$ y $T_2$.

1. **Escenario A:** $C$ es leal y manda «atacar» a los dos. $T_2$ es traidor y le dice a $T_1$ que $C$ le ordenó «retirarse». Por IC2, $T_1$ debe atacar.
2. **Escenario B:** $C$ es traidor y manda «atacar» a $T_1$ y «retirarse» a $T_2$. $T_2$ es leal y repite honestamente a $T_1$ que $C$ le ordenó «retirarse».
3. En los dos escenarios, $T_1$ recibe lo mismo: «atacar» de $C$ y «$C$ me dijo retirarse» de $T_2$. No tiene forma de distinguirlos, así que decide lo mismo en ambos: atacar.
4. **Escenario A′** (A con las órdenes cambiadas): $C$ es leal y manda «retirarse» a los dos; $T_1$ es traidor y le dice a $T_2$ que $C$ le ordenó «atacar». Por IC2, $T_2$ debe retirarse. En B, $T_2$ recibe «retirarse» de $C$ y «$C$ me dijo atacar» de $T_1$: lo mismo que en A′, así que también se retira.
5. Entonces en B los dos tenientes leales deciden cosas distintas, y viola IC1. Contradicción. $\blacksquare$

∎

La idea es de **indistinguibilidad**, la misma del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html) para la imposibilidad FLP (de Fischer, Lynch y Paterson: en una red asincrónica ningún algoritmo determinista asegura el acuerdo si un nodo puede fallar): si dos mundos producen lo mismo a quien decide, decide igual en los dos, y a veces eso es incorrecto. El caso general sale de este: con $n \le 3f$ generales, se agrupan en tres bloques de a lo sumo $f$, y cada bloque simula a un general del caso de tres; un algoritmo para $n \le 3f$ daría uno para tres generales con un traidor, que no existe.

*Diagrama: **Por qué $n \ge 3f + 1$, con quórums.** Como $f$ réplicas pueden no contestar, solo se puede esperar a $n - f$. Dos quórums de ese tamaño se cruzan en $n - 2f$ réplicas, y para que entre ellas haya al menos una honesta se necesita $n - 2f \ge f + 1$. Con $n = 4$ y $f = 1$ el cruce tiene dos réplicas, y una es honesta; con $n = 3$ el cruce es una sola, que puede ser justo la defectuosa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-2))

Es el mismo argumento de las mayorías del [capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html), con una réplica más por cada $f$. Con fallas de caída bastaba que dos mayorías se cruzaran en **una** réplica, porque esa réplica no mentía y recordaba lo decidido. Ahora esa réplica podría ser la defectuosa, así que el cruce necesita $f + 1$. De ahí la tabla: tolerar $f = 1$ cuesta 4 réplicas ($3 \cdot 1 + 1$) en vez de 3 ($2 \cdot 1 + 1$) con Raft; tolerar $f = 2$ cuesta 7 en vez de 5.

El artículo da también un algoritmo para $n \ge 3f + 1$, **OM($f$)** (*oral messages*), que usa $f + 1$ rondas. Para un traidor, OM(1) funciona así: en la ronda 1, el comandante manda su orden a cada teniente; en la ronda 2, cada teniente repite a los otros lo que oyó; al final, cada teniente decide por **mayoría** entre lo que le mandó el comandante y lo que le repitieron los demás (si hay empate, se retira). Con cuatro generales son 9 mensajes: 3 del comandante y 6 de repetición. Con $f$ traidores crece más o menos como $n^{f+1}$.

> **Laboratorio interactivo: Tres generales y un traidor: elige qué mensajes manda el traidor y mira en qué casos los leales no logran cumplir las dos condiciones**
>
> Empieza con 3 generales, el teniente 1 como traidor y un comandante leal que manda atacar: el traidor le dice al teniente 2 que oyó «retirarse», el teniente 2 queda con un empate, se retira y desobedece a un comandante leal. Cambia lo que el traidor repite, o cambia quién es el traidor, y mira qué decide cada teniente. Pulsa «Probar todas las combinaciones»: con 3 generales fallan 2 de 12 casos, y siempre por lo mismo: el traidor logra que un teniente leal desobedezca a un comandante leal. «Cargar un caso que falla» lo pone en pantalla. Pasa a 4 generales y repite: no hay caso que falle, por mucho que el traidor se esfuerce.
>
> La regla: cada teniente toma por mayoría entre lo que oyó del comandante y lo que le repiten los otros tenientes; si hay empate, se retira. Los leales siempre mandan lo que realmente oyeron. Solo el traidor elige.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-lab-1

Con tres generales el algoritmo falla en 2 de 12 casos, pero no es culpa de OM(1): la demostración dice que **ninguno** puede. Con cuatro aguanta los 32 casos, que es lo que garantiza el artículo.

### Práctica (en la terminal): Prueba por fuerza bruta que con cuatro generales un traidor no puede engañar a los leales

Vas a programar el algoritmo OM(1) y probarlo contra todos los traidores y todos los mensajes posibles. Guarda este programa como `generales.py`, en una carpeta cualquiera. Solo usa la biblioteca estándar de Python 3.

```
from itertools import product

def mayoria(valores):
    return 'A' if valores.count('A') > valores.count('R') else 'R'   # el empate se resuelve retirándose

def jugar(n, traidor, orden, mentiras):
    """Algoritmo de los mensajes orales con una ronda de repetición (OM(1)).
    General 0 = comandante; 1..n-1 = tenientes. `mentiras` dice lo que manda el traidor, mensaje por mensaje."""
    oyo = {}
    for j in range(1, n):
        oyo[j] = mentiras[(0, j)] if traidor == 0 else orden
    decide = {}
    for k in range(1, n):
        valores = [oyo[k]]
        for j in range(1, n):
            if j != k:
                valores.append(mentiras[(j, k)] if traidor == j else oyo[j])
        decide[k] = mayoria(valores)
    leales = [k for k in range(1, n) if k != traidor]
    acuerdo = len({decide[k] for k in leales}) == 1
    obedecen = traidor == 0 or all(decide[k] == orden for k in leales)
    return acuerdo, obedecen

def probar(n):
    total = fallos = 0
    ejemplo = None
    for traidor in range(n):
        if traidor == 0:
            mensajes = [(0, j) for j in range(1, n)]
            ordenes = ['A']
        else:
            mensajes = [(traidor, j) for j in range(1, n) if j != traidor]
            ordenes = ['A', 'R']
        for orden in ordenes:
            for valores in product('AR', repeat=len(mensajes)):
                total += 1
                acuerdo, obedecen = jugar(n, traidor, orden, dict(zip(mensajes, valores)))
                if not (acuerdo and obedecen):
                    fallos += 1
                    ejemplo = ejemplo or (traidor, orden, dict(zip(mensajes, valores)))
    return total, fallos, ejemplo

for n in (3, 4, 5, 7):
    total, fallos, ejemplo = probar(n)
    print(f'{n} generales, 1 traidor: {total} casos, {fallos} fallan', ejemplo or '')
```

```
# Windows
python generales.py

# macOS
python3 generales.py

# Linux
python3 generales.py
```

**Qué observar:** que con 3 generales fallan 2 de 12 casos (el traidor es un teniente que dice lo contrario de lo que oyó, y el comandante manda «atacar»: el teniente leal queda con un empate, se retira y desobedece), y que con 4, 5 y 7 generales no falla ninguno. Es una **prueba exhaustiva**: no una demostración general, sino probar todos los casos posibles de un tamaño. Ojo con dos límites. El programa solo contempla un traidor, así que con 7 generales no prueba que se toleren dos (para eso hace falta OM(2), con una ronda más). Además, con 3 generales el comandante traidor no logra dividir a los dos tenientes, pero solo gracias a la regla de desempate (ambos se retiran); la demostración del teorema vale para cualquier regla.

## Firmas que ayudan: el problema con mensajes firmados (las firmas digitales están en Criptografía)

El traidor de la demostración tiene un arma: puede inventar lo que dijo otro. «El comandante me dijo retirarse» no se puede comprobar. Si los mensajes llevan una **firma digital** que solo el firmante puede producir, esa arma desaparece. La firma digital (la base está en [Criptografía](https://aaramirez.github.io/criptografia/temario.html)) es un valor calculado sobre el mensaje con la clave privada del emisor, que cualquiera puede verificar con la clave pública pero nadie sin la privada puede fabricar.

El artículo muestra que con **mensajes firmados** (algoritmo SM, *signed messages*) el problema se resuelve con cualquier número de traidores, mientras haya al menos $f + 2$ generales y la red sea síncrona. Cada teniente que recibe una orden firmada la reenvía agregando su propia firma; al terminar las $f + 1$ rondas, cada uno toma el conjunto de órdenes distintas que recibió firmadas por el comandante y aplica una regla fija (si hay una sola, la obedece; si hay dos o más, el comandante es un traidor y se aplica una orden por omisión, por ejemplo retirarse).

*Diagrama: **Con firmas, el traidor ya no puede mentir sobre lo que dijo otro.** El comandante traidor firma «atacar» para el teniente 1 y «retirarse» para el teniente 2. En la segunda ronda, cada teniente reenvía al otro la orden firmada que recibió. Los dos ven entonces dos órdenes distintas, las dos firmadas por el comandante, y concluyen que es traidor. Aplican la misma regla y se ponen de acuerdo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-3))

Dos advertencias evitan una conclusión equivocada. Primera: las firmas no hacen honesto al nodo; solo le impiden falsificar a otros. El comandante sigue pudiendo mandar órdenes contradictorias, y lo que cambia es que ahora queda **demostrable**. Segunda: la mejora vale en un modelo síncrono, donde se sabe cuánto esperar cada ronda. En un sistema asincrónico puro, FLP impide el acuerdo determinista aunque haya firmas; en uno parcialmente síncrono, como el real, la cota de $3f + 1$ vuelve. Además cada firma cuesta: firmar y verificar con criptografía de clave pública es órdenes de magnitud más lento que calcular un **MAC** (*message authentication code*), un código de autenticación con una clave compartida.

## PBFT (Castro y Liskov, 1999): pre-preparar, preparar, confirmar

Hasta 1999 la tolerancia bizantina se consideraba una curiosidad teórica, demasiado lenta para usarse. Miguel Castro y Barbara Liskov presentaron ese año **PBFT** (*Practical Byzantine Fault Tolerance*) en la conferencia OSDI (*Operating Systems Design and Implementation*, diseño e implementación de sistemas operativos), una replicación bizantina de máquina de estados lo bastante rápida para un servicio real: en su evaluación, un servidor de archivos en red (NFS, *Network File System*) replicado con PBFT resultó solo un 3 % más lento que el no replicado. Funciona con $n = 3f + 1$ réplicas, es seguro aunque la red sea asíncrona y progresa cuando se vuelve síncrona, la misma salida que usa Raft.

Es el mismo esquema de líder y log que luego Raft simplificó, con una desconfianza extra. Hay una **vista** (*view*), una época con un **primario** fijo, y los demás son respaldos; cada petición recibe un número de secuencia. El primario ordena, pero como puede ser el defectuoso, los respaldos no le creen: se vigilan entre ellos con dos rondas de difusión adicionales.

*Diagrama: **PBFT con cuatro réplicas, una defectuosa.** El cliente manda su petición al primario r0 (1). Fase PRE-PREPARE (2): r0 asigna un número de secuencia y manda la petición a todos. Fase PREPARE (3): cada respaldo difunde que aceptó ese orden. Fase COMMIT (4): las que quedan preparadas difunden que lo están. Cada réplica ejecuta y contesta al cliente (5), que acepta con $f + 1$ respuestas iguales. Abajo, el umbral de cada fase.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-4))

Los números salen de la regla del cruce. En **PRE-PREPARE** el primario manda $\langle \text{PRE-PREPARE}, v, n, d \rangle$ con la vista $v$, el número de secuencia $n$ y el resumen (*digest*) $d$ de la petición. En **PREPARE**, cada respaldo que lo aceptó difunde $\langle \text{PREPARE}, v, n, d \rangle$. Una réplica está **preparada** cuando tiene el PRE-PREPARE y $2f$ PREPARE de respaldos distintos que coinciden: el PRE-PREPARE más $2f$ hacen $2f + 1$ réplicas que aceptaron el mismo orden. Como dos conjuntos de $2f + 1$ se cruzan en $f + 1$, hay una honesta común, y una honesta no acepta dos órdenes distintas para el mismo $(v, n)$: así **no hay dos peticiones distintas preparadas con el mismo número**. Eso asegura el orden dentro de la vista.

Pero no alcanza para sobrevivir a un cambio de vista: una réplica preparada podría perderse si no sabe cuántas más lo están. Por eso la fase **COMMIT**: las réplicas preparadas difunden $\langle \text{COMMIT}, v, n, d \rangle$ y una réplica **confirma** y ejecuta cuando tiene $2f + 1$ COMMIT que coinciden, de los cuales al menos $f + 1$ vienen de honestas que ya estaban preparadas, y esas recordarán la decisión en la vista siguiente. Cada réplica contesta al cliente, que acepta con $f + 1$ respuestas iguales: entre $f + 1$ hay al menos una honesta.

Si el primario es defectuoso, por ejemplo manda órdenes contradictorias o se calla, los respaldos lo detectan porque la petición no se confirma a tiempo: vence un temporizador y piden un **cambio de vista** (*view change*), de modo que el primario de la vista $v + 1$ es el siguiente en la lista. El nuevo primario reúne de $2f + 1$ réplicas lo que cada una tenía preparado, para no perder nada confirmado. PBFT guarda además **puntos de control** (*checkpoints*) para recortar el log, y usa MAC, con claves compartidas, en vez de firmas en el caso normal: es una de las razones por las que es rápido. El costo es de $O(n^2)$ mensajes por petición, porque PREPARE y COMMIT son difusiones de todos a todos, por lo que PBFT sirve para grupos de unas decenas de réplicas, no de miles.

> **Laboratorio interactivo: PBFT con cuatro réplicas: haz que una mienta en cada fase y mira cómo las otras tres llegan igual a la misma decisión**
>
> Empieza con r3 mintiendo en la fase PREPARE: manda un resumen falso, marcado X, y aun así las tres honestas quedan preparadas y confirman. Cambia a r0, el primario, y a la fase PRE-PREPARE: manda D a dos réplicas y X a la tercera, y esa tercera no logra confirmar. Pulsa «Probar todas las fases de esta réplica» para recorrer las seis combinaciones. Elige «Se calla» y mira que el primario callado fuerza un cambio de vista. Por último, elige «Dos coordinadas»: con dos defectuosas de cuatro el protocolo ya no es seguro, y dos réplicas honestas ejecutan cosas distintas.
>
> El cliente es Café Ejemplo pidiendo **D**: «guardar stock:3:14 ← 0». Una réplica está preparada cuando tiene el PRE-PREPARE y 2 PREPARE que coinciden (2f); confirma con 3 COMMIT que coinciden (2f + 1); el cliente acepta con 2 respuestas iguales (f + 1). Una réplica defectuosa puede mentir o callar, pero no puede falsificar los mensajes de las demás.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-lab-2

## El consenso de Nakamoto: prueba de trabajo y finalidad probabilística

PBFT necesita saber quiénes son las réplicas: $n$ es fijo y todas se conocen. ¿Qué pasa si cualquiera puede unirse, sin permiso, y hay quien crea mil identidades falsas para votar mil veces (un **ataque Sybil**)? En 2008, Satoshi Nakamoto publicó «Bitcoin: un sistema de efectivo electrónico entre pares» (*Bitcoin: A Peer-to-Peer Electronic Cash System*), con otra respuesta: no contar identidades sino **trabajo**.

Una **cadena de bloques** (*blockchain*) es un log replicado de transacciones agrupadas en bloques, en que cada bloque incluye el *hash* (resumen criptográfico, otra pieza de [Criptografía](https://aaramirez.github.io/criptografia/temario.html)) del anterior, de modo que cambiar un bloque antiguo cambia todos los hashes posteriores. Proponer un bloque nuevo exige una **prueba de trabajo** (*proof of work*): encontrar un número, el *nonce*, tal que el hash del bloque con ese número, calculado con SHA-256 (una de las funciones hash más usadas), sea menor que un umbral. No hay atajo: hay que probar números al azar, y cada bit de dificultad duplica el trabajo medio. Quien lo encuentra, el **minero** (*miner*), difunde su bloque y los demás lo adoptan si es válido. La regla de decisión es una sola: **la cadena válida más larga es la que cuenta**.

*Diagrama: **La cadena más larga gana.** Cada bloque apunta al anterior. Si dos mineros hallan un bloque casi a la vez, hay una bifurcación temporal, y cada nodo sigue la rama que recibió primero. Apenas alguien extiende una, esa es la más larga y todos migran a ella; la otra queda huérfana. Una transacción en el bloque 3 tiene una confirmación; cada bloque posterior suma otra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-5))

Observa qué cambió respecto de PBFT. No hay votación ni quórum de identidades conocidas: el poder de decidir es proporcional al **poder de cómputo**, que no se puede falsificar. A cambio, el acuerdo es **probabilístico**: nunca se sabe con certeza que un bloque quedó para siempre. Una transacción con una confirmación se puede revertir si una rama más larga aparece; con seis confirmaciones, el atacante necesitaría rehacer seis bloques, mientras la red honesta sigue sumando. Eso es la **finalidad probabilística** (*probabilistic finality*): la probabilidad de reversión baja exponencialmente con cada confirmación, pero nunca llega a cero.

Nakamoto la calcula con una caminata aleatoria: si un atacante controla la fracción $q$ de la potencia y los honestos $p = 1 - q$, y la transacción tiene $z$ bloques posteriores al suyo, la probabilidad de que el atacante alcance a la cadena honesta es

$$
P(z) = 1 - \sum_{k=0}^{z} \frac{\lambda^k e^{-\lambda}}{k!}\left(1 - \left(\frac{q}{p}\right)^{z-k}\right), \qquad \lambda = z\,\frac{q}{p}
$$

El sumando de Poisson es cuántos bloques habría logrado el atacante mientras los honestos agregaban $z$; si $q < p$, cuando le falta $z - k$ la probabilidad de alcanzarlos es $(q/p)^{z-k}$. Aquí $z$ cuenta solo los bloques posteriores al de la transacción, de modo que $z = 0$ da $P = 1$; en la figura 5 el bloque de la transacción ya vale una confirmación.

*Diagrama: **Cada confirmación reduce el riesgo, nunca a cero.** Probabilidad de que un atacante rehaga la cadena según los bloques $z$ posteriores al de la transacción, en escala logarítmica. Con el 10 % de la potencia, pasa de 0,2046 con una confirmación a 0,0009137 con cinco y 0,0000012 con diez. Con el 30 %, baja mucho más despacio: 0,6277, 0,1774 y 0,0417. Si el atacante llega a la mayoría, ya no hay límite: la cadena es suya.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html#10-diagrama-6))

Por eso se habla de «esperar seis confirmaciones», que según se cuente el bloque de la transacción corresponde a $z = 5$ o $z = 6$: con un atacante del 10 %, la probabilidad de reversión baja de 0,0009137 con $z = 5$ a 0,0002428 con $z = 6$. Cuántas hagan falta depende del valor en juego y de qué tan fuerte puede ser el atacante.

### Práctica (en la terminal): Mina un bloque de juguete y calcula la probabilidad de que un atacante rehaga la cadena

Guarda este programa como `pow.py`. Primero «mina»: busca un *nonce* hasta que el hash SHA-256 empiece con una cantidad dada de bits en cero, y mide cuánto tarda, promediando 100 cabeceras distintas por dificultad. Después calcula la fórmula de Nakamoto para atacantes del 10 % y del 30 %. Solo usa la biblioteca estándar.

```
import hashlib
import math
import time

def minar(datos, bits):
    """Busca un nonce tal que SHA-256(datos + nonce) empiece con `bits` bits en cero."""
    tope = 1 << (256 - bits)
    nonce = 0
    while True:
        h = hashlib.sha256(f'{datos}{nonce}'.encode()).digest()
        if int.from_bytes(h, 'big') < tope:
            return nonce, h.hex()
        nonce += 1

def alcanza(q, z):
    """Probabilidad de que un atacante con la fracción q de la potencia alcance la cadena honesta
    desde z bloques de ventaja (cálculo de la sección 11 del artículo de Nakamoto, 2008)."""
    p = 1 - q
    lam = z * q / p
    suma = 1.0
    for k in range(z + 1):
        poisson = math.exp(-lam) * lam ** k / math.factorial(k)
        suma -= poisson * (1 - (q / p) ** (z - k))
    return suma

CABECERAS = 100   # cada dificultad se prueba con 100 cabeceras distintas y se promedia

print(f'--- Prueba de trabajo: promedio de {CABECERAS} cabeceras por dificultad')
anterior = None
for bits in (8, 12, 16):
    t = time.time()
    intentos = 0
    for i in range(CABECERAS):
        nonce, h = minar(f'bloque {i}: stock:3:14 <- 0 | ', bits)
        intentos += nonce + 1
    medio = intentos / CABECERAS
    razon = f'  (x{medio / anterior:.0f} que antes)' if anterior else ''
    print(f'{bits:2d} bits: {medio:>9,.0f} intentos de media (esperado {2 ** bits:>7,}){razon}  {time.time() - t:5.2f} s  último hash {h[:12]}...')
    anterior = medio

print()
print('--- Probabilidad de que un atacante rehaga la cadena, según los bloques z posteriores al de la transacción')
print(' z   q = 0,1      q = 0,3')
for z in (0, 1, 2, 3, 4, 5, 6, 8, 10):
    print(f'{z:2d}   {alcanza(0.1, z):.7f}   {alcanza(0.3, z):.7f}')
```

```
# Windows
python pow.py

# macOS
python3 pow.py

# Linux
python3 pow.py
```

El programa tarda unos diez segundos: el último caso, de 16 bits, prueba del orden de cinco millones de nonces (100 cabeceras de unos 55.000 intentos).

**Qué observar:** que cada 4 bits de dificultad hacen unas 16 veces más intentos y más tiempo: aquí salen 246, 3.545 y 55.156 intentos de media (el valor esperado es $2^{\text{bits}}$: 256, 4.096 y 65.536), es decir, ×14 y ×16, y 0,05, 0,6 y 9 s en un equipo de escritorio. Con una sola cabecera los intentos varían mucho, por eso se promedia; como las cabeceras son fijas, el resultado es el mismo en cada corrida. El hash que sale tiene justo esos ceros al principio (16 bits son cuatro ceros hexadecimales). Verificarlo, en cambio, cuesta un solo hash: es lo que hace práctica la prueba. En la segunda tabla, con $q = 0{,}1$ y $z = 5$ sale 0,0009137, el valor que publicó Nakamoto, y con $q = 0{,}3$ el riesgo baja tan despacio que con 10 confirmaciones sigue en 0,0417.

## Cuándo hace falta tolerancia bizantina y cuándo basta con Raft

La tolerancia bizantina no es una versión mejor del consenso: es una versión **más cara** para otro modelo de amenaza.

|  | Raft (fallas de caída) | PBFT (bizantino, miembros conocidos) | Nakamoto (bizantino, abierto) |
|---|---|---|---|
| Réplicas para tolerar $f$ | $2f + 1$ | $3f + 1$ | cualquiera; hace falta mayoría del poder de cómputo honesta |
| Mensajes por decisión | $O(n)$ | $O(n^2)$ | difusión de un bloque |
| Latencia hasta decidir | una ida y vuelta | tres fases | minutos y varias confirmaciones |
| Finalidad | inmediata | inmediata | probabilística |
| Quién participa | grupo cerrado y de confianza | grupo cerrado, no hace falta confiar | cualquiera |

Raft basta cuando **todas las réplicas son tuyas**: tus máquinas en tu centro de datos, con tu código y tus controles de acceso. Las fallas de ese mundo son caídas, discos que se mueren y redes que se parten, y para eso se diseñó. Los errores sutiles, como un bit volteado o un disco que devuelve datos corruptos, se atacan por otro lado, con sumas de verificación en el disco y en los mensajes. El almacén de la app de Café Ejemplo, con su grupo Raft de cinco nodos, vive en ese mundo.

La tolerancia bizantina empieza a justificarse cuando **no hay confianza común**: varias organizaciones que se desconfían entre sí comparten un registro, por ejemplo los puntos de fidelidad (`puntos:2`, `puntos:15`) de una alianza de comercios que no quiere depender del servidor de uno solo. También en sistemas críticos donde un fallo no detectado es inaceptable (aviones y naves espaciales, que motivaron el artículo de 1982) y en redes abiertas, donde cualquiera puede unirse. Hay un caso intermedio, el de un solo operador que teme intrusos: si un atacante toma control de una réplica, con Raft puede escribir lo que quiera; con PBFT necesitaría tomar más de un tercio.

> **En la práctica.** Los sistemas bizantinos de producción son sobre todo de dos familias. Las redes públicas de cadena de bloques usan variantes de Nakamoto o, algunas, de PBFT con votos ponderados. Entre las de miembros conocidos, motores como Tendermint, hoy CometBFT, están inspirados en PBFT. Pero los almacenes de coordinación y las bases de datos de los grandes servicios, como etcd, Consul o ZooKeeper, usan protocolos de fallas de caída, y es una decisión de diseño: asumen que los servidores son de la organización y para el resto usan permisos y cifrado. Si dudas, la pregunta es **quién puede mentir**: si solo un error puede hacer mentir a un nodo, Raft; si un adversario puede, y no puedes confiar en el dueño del nodo, tolerancia bizantina. El [capítulo 13](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html) los pone junto a otros sistemas reales.

## La idea clave

Un nodo con una falla bizantina miente, y miente distinto a cada vecino; para que los honestos se pongan de acuerdo hacen falta **más de $3f$ nodos** para tolerar $f$ traidores, porque dos quórums de $n - f$ deben cruzarse en al menos $f + 1$ réplicas y así tener una honesta en común. Las firmas digitales impiden falsificar lo que dijo otro y simplifican el problema en un sistema síncrono. PBFT lo resuelve en un sistema real con $3f + 1$ réplicas y tres fases (pre-preparar, preparar y confirmar), a costa de $O(n^2)$ mensajes. Nakamoto lo evita en redes abiertas cambiando identidades por trabajo y votos por la cadena más larga, con un acuerdo solo probabilístico que mejora con cada confirmación. Si todas las réplicas son tuyas, Raft cuesta menos y alcanza.

## Pruébate

### Pruébate

- **¿Qué dos condiciones debe cumplir una solución al problema de los generales bizantinos?**
  Respuesta: IC1: todos los tenientes leales obedecen la misma orden. IC2: si el comandante es leal, los tenientes leales obedecen su orden.
- **¿Por qué no hay solución con tres generales y un traidor, con mensajes orales?**
  Respuesta: Porque un teniente leal no puede distinguir «el comandante es leal y el otro teniente miente» de «el comandante es traidor y el otro teniente es leal»; recibe lo mismo en ambos casos, pero debería decidir distinto, y los dos tenientes terminarían en desacuerdo.
- **Con $f = 2$ nodos que pueden mentir, ¿cuántas réplicas hacen falta en PBFT? ¿Y con Raft si solo pueden caerse?**
  Respuesta: Con PBFT, $3f + 1 = 7$. Con Raft y fallas de caída, $2f + 1 = 5$.
- **¿Qué aportan las firmas digitales al problema de los generales?**
  Respuesta: Impiden que un traidor invente lo que dijo otro: los tenientes pueden reenviar la orden firmada y quien firmó dos órdenes distintas queda desenmascarado. No hacen leal al traidor, y la mejora vale en un modelo síncrono.
- **¿Para qué sirve la fase COMMIT de PBFT si ya hay una fase PREPARE?**
  Respuesta: PREPARE asegura el orden de las peticiones dentro de una vista; COMMIT asegura que una mayoría de honestas sabe que la petición está preparada, para que la decisión sobreviva a un cambio de vista.
- **¿Por qué se espera «seis confirmaciones» en Bitcoin?**
  Respuesta: Porque la finalidad es probabilística: cada bloque encima de la transacción reduce exponencialmente la probabilidad de que un atacante, que debe rehacerlos todos, la revierta; con seis, el riesgo ya es muy pequeño para un atacante minoritario, aunque nunca es cero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo logran protocolos bizantinos asincrónicos, como HoneyBadgerBFT, ponerse de acuerdo a pesar de FLP, y qué ceden a cambio?
   Pista: busca «HoneyBadgerBFT randomized asynchronous Byzantine agreement».
2. PBFT usa $O(n^2)$ mensajes; ¿cómo reducen ese costo HotStuff y sus derivados?
   Pista: busca «HotStuff linear view change leader».
3. ¿Qué es un ataque del 51 % y cuánto costaría contra una red real?
   Pista: busca «51% attack cost estimate proof of work».
4. ¿Qué es la prueba de participación (*proof of stake*) y qué problema de la prueba de trabajo intenta resolver?
   Pista: busca «proof of stake finality Casper».
5. ¿Cómo se usa un árbol de Merkle para auditar réplicas y hallar qué datos difieren sin compararlo todo?
   Pista: busca «Merkle tree anti-entropy replica comparison».

## Para saber más

### Para saber más

- [The Byzantine Generals Problem (Lamport, Shostak y Pease, 1982)](https://lamport.azurewebsites.net/pubs/byz.pdf) · el artículo original, en inglés
- [Practical Byzantine Fault Tolerance (Castro y Liskov, 1999)](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance) · PBFT, con el protocolo completo, en inglés
- [Bitcoin: A Peer-to-Peer Electronic Cash System (Nakamoto, 2008)](https://bitcoin.org/bitcoin.pdf) · el artículo original, con el cálculo de la sección 11, en inglés
- [Criptografía: temario del curso](https://aaramirez.github.io/criptografia/temario.html) · firmas digitales y funciones hash
