---
titulo: "Modelos de sistema: tiempo, fallas e imposibilidades"
curso: "Sistemas distribuidos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos de sistema: tiempo, fallas e imposibilidades

*Un algoritmo distribuido no es correcto «en general»: lo es en un modelo, es decir, bajo unas suposiciones sobre qué puede fallar y qué se sabe del tiempo. Este capítulo fija los modelos de tiempo y de falla con los que trabaja todo el curso, define con precisión qué significa que un sistema sea seguro y que sea vivo, y demuestra los dos resultados que marcan el límite de lo posible: no hay certeza con mensajes que se pierden (los dos generales) y no hay consenso determinista en un sistema asíncrono que puede perder un nodo (FLP). Entre medio, los detectores de fallas, la herramienta con que los sistemas reales rodean el problema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Modelos de tiempo: síncrono, asíncrono y parcialmente síncrono (Dwork, Lynch y Stockmeyer)

El [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html) terminó con una frase: desde afuera, un nodo caído y uno lento se ven igual. Para razonar con rigor sobre esa frase hay que decir **cuánto** puede tardar un mensaje y **cuánto** un nodo en dar un paso. A esas suposiciones se las llama el **modelo de sistema** (*system model*), y un algoritmo solo es correcto respecto de un modelo: cambia el modelo y lo que es posible cambia con él.

> **Imagínalo así.** Piensa en esperar a un amigo que llega en tren. Si los trenes fueran siempre puntuales, con diez minutos de diferencia como máximo, bastaría esperar diez minutos más: si no llegó, no viene. Si no tuvieran horario ni cota alguna, nunca podrías concluir que no viene: podría llegar en cinco minutos o en cinco días. La realidad está en medio: casi siempre puntuales, con un retraso gordo de vez en cuando, y sin saber cuánto puede durar el peor.

Los tres modelos de tiempo de la literatura son esos tres trenes. Los define el artículo de Cynthia Dwork, Nancy Lynch y Larry Stockmeyer de 1988, *Consensus in the Presence of Partial Synchrony*, que introdujo el tercero.

**Definición 2.1** (sistema síncrono). En un **sistema síncrono** (*synchronous system*) existen tres cotas **conocidas**: un retardo máximo $\Delta$ para entregar un mensaje, un tiempo máximo $\Phi$ en que un nodo da cada paso de su programa y un límite a la deriva de sus relojes. Un mensaje que no llegó tras $\Delta$ se perdió, y un nodo que no contesta tras $2\Delta + \Phi$ está caído.

**Definición 2.2** (sistema asíncrono). En un **sistema asíncrono** (*asynchronous system*) no hay cota alguna: un mensaje llega después de un tiempo finito pero arbitrario, y un nodo puede tardar lo que sea en dar un paso. Los nodos no tienen reloj útil. Un nodo muy lento es indistinguible de uno caído.

**Definición 2.3** (sistema parcialmente síncrono). En un **sistema parcialmente síncrono** (*partially synchronous system*) las cotas existen pero no se pueden usar de la manera ingenua. Hay dos variantes equivalentes para los fines del curso: las cotas existen pero los nodos **no las conocen**, o las cotas son conocidas pero solo valen **a partir de un instante desconocido**, el **tiempo de estabilización global** (*global stabilization time*, GST). Antes de él, la red puede portarse como un sistema asíncrono; después, como uno síncrono.

*Diagrama: **Tres modelos de tiempo.** Cada panel dibuja el retardo de doce mensajes sucesivos como puntos. Síncrono: todos quedan por debajo de una línea Δ que los nodos conocen. Asíncrono: algunos se salen del cuadro (flechas hacia arriba) y no hay línea que valga. Parcialmente síncrono: antes de la línea GST los retardos son erráticos; después, quedan bajo una cota Δ que nadie conoce de antemano.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-1))

| Modelo | Qué se sabe del retardo | Qué permite | Dónde se ve |
|---|---|---|---|
| Síncrono | una cota $\Delta$ conocida | detectar una caída con certeza esperando $\Delta$ | sistemas de tiempo real, buses dentro de un equipo |
| Asíncrono | nada | nada que dependa del tiempo; es el modelo más cauto | el peor caso de cualquier red |
| Parcialmente síncrono | una cota que existe, pero tras un GST o sin conocerse | funcionar bien cuando la red se porta y seguir siendo correcto cuando no | Internet y un centro de datos; Paxos y Raft (consenso, capítulos 8 y 9) |

El modelo parcialmente síncrono describe bien lo que ocurre de verdad. En una red de un centro de datos, un mensaje y su respuesta tardan 0,5 ms casi siempre, y de vez en cuando uno tarda cientos de milisegundos porque un proceso se pausó (la recolección de basura de la memoria, *garbage collection*), el sistema operativo lo sacó de turno, un conmutador se saturó o **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) retransmitió ([Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html) explica sus tiempos de espera). Esas pausas no se pueden acotar para siempre, pero tampoco duran para siempre. De ahí sale la regla de diseño que sigue el curso, y que Paxos y Raft cumplen al pie de la letra: **seguridad siempre, vivacidad cuando la red se porta bien**. Lo que *nunca* debe ocurrir se cumple aunque el sistema sea asíncrono; lo que *alguna vez* debe ocurrir puede exigir un periodo estable. Aquí «tiempo» son retardos y duración de pasos, no horas de reloj ([capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)).

## Modelos de falla: caída, caída con recuperación, omisión y bizantina

Un modelo de falla dice **cómo** puede fallar un nodo (o un enlace). Van de menos a más difíciles de tolerar, y cada uno contiene al anterior.

| Modelo | Qué hace el nodo defectuoso | Ejemplo real |
|---|---|---|
| **Caída** (*crash-stop*) | se detiene para siempre; hasta ese momento hizo todo bien | un proceso muere y no se reinicia |
| **Caída con recuperación** (*crash-recovery*) | se detiene y puede volver; recuerda lo que guardó en disco y olvida lo que tenía en memoria | un servicio se reinicia tras un corte de luz |
| **Omisión** (*omission*) | funciona, pero no envía o no recibe algunos mensajes | una cola de red llena que descarta paquetes |
| **Bizantina** (*Byzantine*) | hace cualquier cosa, incluso contradecirse con distintos nodos | un error de programación, memoria dañada o un nodo comprometido por un atacante |

*Diagrama: **Modelos de falla, uno dentro de otro.** Cuatro recuadros anidados, del más pequeño al más grande: caída (se detiene para siempre), caída con recuperación (puede volver, recordando lo que guardó), omisión (pierde algunos mensajes) y bizantina (cualquier comportamiento). A la derecha, cuántos nodos hacen falta para tolerar f fallas: n ≥ 2f + 1 con caídas y n ≥ 3f + 1 con fallas bizantinas, y los tres tipos de canal que se describen más abajo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-2))

La caída simple es la más cómoda para razonar, pero casi ningún nodo real se comporta así: los procesos se reinician. Por eso el modelo habitual de los sistemas del curso es la **caída con recuperación**, que exige guardar en disco, antes de contestar, lo que no se puede olvidar: el diario de escritura anticipada de [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html), ahora como requisito de corrección. Un nodo *fail-stop* (Schlichting y Schneider, 1983) es una caída que los demás pueden **detectar con certeza**, suposición que el modelo asíncrono no permite.

El modelo **bizantino** lo bautizaron Leslie Lamport, Robert Shostak y Marshall Pease en 1982 con la historia de unos generales bizantinos, algunos de los cuales son traidores y mienten diferente a cada compañero. Es el más caro: con $f$ nodos bizantinos hacen falta al menos $3f+1$ nodos, frente a $2f+1$ si solo caen. Se usa si los nodos desconfían entre sí (cadenas de bloques) o un error cuesta muchísimo (aviónica); es el [capítulo 10](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html).

Los **enlaces** también se modelan. Cachin, Guerraoui y Rodrigues, en su libro de programación distribuida confiable, escalonan tres canales:

- el **canal de pérdida justa** (*fair-loss link*): puede perder mensajes, pero si se reenvía el mismo mensaje infinitas veces, llega infinitas veces; es lo que ofrece una red real, como **IP** (*Internet Protocol*, protocolo de internet) o **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario);
- el **canal obstinado** (*stubborn link*): se construye sobre el anterior reenviando cada mensaje sin parar; llega, pero repetido;
- el **canal perfecto** (*perfect link*): mientras los dos extremos no fallen, entrega cada mensaje exactamente una vez, y se construye sobre el obstinado **filtrando duplicados**. Es lo que ofrece TCP y la receta del capítulo 1 (reintentar más reconocer duplicados), pero entrega el mensaje *al proceso*, no garantiza su efecto en la aplicación, que puede caerse antes de procesarlo.

Una **partición de red** (*network partition*) es una omisión de enlaces: cada lado ve al otro como caído aunque siga vivo, y de ahí vienen el **cerebro dividido** (*split-brain*) del capítulo 5 y el teorema **CAP** (*consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones) del capítulo 7.

## Seguridad y vivacidad: lo que nunca debe pasar y lo que alguna vez debe pasar

Para decir que un algoritmo distribuido es correcto hay que decir qué debe cumplir. Casi toda propiedad de interés es de una de dos clases, que Leslie Lamport distinguió en 1977 y que Bowen Alpern y Fred Schneider formalizaron en 1985: la **seguridad** y la **vivacidad**.

**Definición 2.4** (propiedad de seguridad). Una propiedad de **seguridad** (*safety*) dice que **algo malo nunca ocurre**. Si se viola, la violación ocurre en un instante concreto de la ejecución y ya no se puede arreglar: basta mirar un tramo finito del pasado para ver que se rompió.

**Definición 2.5** (propiedad de vivacidad). Una propiedad de **vivacidad** (*liveness*) dice que **algo bueno ocurre alguna vez**. Ningún tramo finito de la ejecución la viola, porque siempre cabe esperar que lo bueno ocurra después: solo se viola en una ejecución infinita en la que lo bueno nunca llega.

| Propiedad del almacén o del consenso | Clase |
|---|---|
| una lectura nunca devuelve un valor que nadie escribió | seguridad |
| dos nodos nunca deciden valores distintos (acuerdo) | seguridad |
| nunca hay dos líderes en un mismo término (en Raft, un **término** es un periodo con a lo sumo un líder) | seguridad |
| toda petición recibe respuesta alguna vez | vivacidad |
| todo mensaje enviado llega alguna vez | vivacidad |
| alguna vez se elige un líder (terminación) | vivacidad |

Las dos son necesarias: un sistema que **nunca responde** cumple toda la seguridad (nunca devuelve un valor equivocado), y uno que **siempre responde cualquier cosa** cumple toda la vivacidad. Lo valioso es cumplir ambas. Alpern y Schneider demostraron además que **toda propiedad es la intersección de una de seguridad y una de vivacidad**.

La distinción manda sobre el diseño porque se rompen de maneras distintas. Una falla de seguridad es un daño permanente (se cobró dos veces, dos nodos creyeron ser líder); una de vivacidad es una espera sin fin, sin corrupción. Por eso los algoritmos de consenso del curso garantizan la seguridad **incondicionalmente**, aunque la red sea asíncrona y se caigan nodos, y la vivacidad **solo cuando el sistema se estabiliza**. La lógica temporal y **TLA+** (*Temporal Logic of Actions*, lógica temporal de acciones) escriben estas propiedades con precisión ([Lógica simbólica](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html)) y se verifican en un modelo finito ([verificación de modelos](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html)).

## El problema de los dos generales y su demostración de imposibilidad

Dos divisiones del mismo ejército acampan en colinas opuestas de un valle donde espera el enemigo. Solo vencerán si atacan **juntas**: si ataca una sola, es derrotada. Se comunican por mensajeros que deben cruzar el valle, donde pueden ser capturados. El general A propone atacar al amanecer. ¿Puede haber un protocolo con el que ambos estén seguros de atacar a la vez?

Lo planteó Akkoyunlu, Ekanadham y Huber en 1975 y Jim Gray lo llamó «paradoja de los dos generales» en 1978. Es la pregunta práctica de una transacción que confirma en dos sitios: ¿cómo saben ambos que el otro también confirmó?

El intento natural es pedir acuses. A envía «atacamos al amanecer»; B contesta «de acuerdo»; pero B no sabe si su respuesta llegó, así que A responde «recibí tu acuse»; y entonces A no sabe si ese llegó. Siempre **el último mensaje queda sin confirmar**: añadir otro solo mueve la duda al mensaje nuevo.

**Definición 2.6** (problema de los dos generales). Dos procesos A y B se comunican por un canal en el que **cualquier mensaje puede perderse**. A empieza proponiendo «atacar» o no. Cada proceso debe decidir «atacar» o «no atacar» tras un número finito de mensajes. Un protocolo es correcto si cumple:

- **Acuerdo**: A y B nunca deciden distinto.
- **Validez**: si A no propone atacar, nadie ataca; si A propone atacar y **todos los mensajes llegan**, ambos atacan.

**Teorema 2.7** (imposibilidad de los dos generales). Ningún protocolo determinista resuelve el problema de los dos generales.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#c2-dg-t).** La idea es quitar mensajes de uno en uno sin que el acuerdo se rompa, hasta quedarse sin ninguno. Supón que existe un protocolo correcto. Dado que es determinista, lo que decide un proceso depende solo de lo que ha visto: su propuesta inicial y los mensajes que recibió.

Sea $E_k$ la ejecución en la que A propone atacar y llegan exactamente los mensajes necesarios para que el protocolo termine, $k$ en total y ninguno perdido. Por validez, en $E_k$ ambos atacan. Se prueba por inducción descendente que, para todo $j$ de $k$ a $0$, existe una ejecución $E_j$ con $j$ mensajes entregados (los demás se pierden), en la que A propone atacar y **ambos atacan**.

Para $j = k$, es la validez. Paso de $j$ a $j-1$: sea $m$ el último mensaje entregado de $E_j$, enviado por $X$ a $Y$. Sea $E_{j-1}$ la ejecución igual a $E_j$ salvo que $m$ se pierde (y también lo que $Y$ envíe después, que de todos modos no llega). Todo lo que $X$ observa es lo mismo en $E_{j-1}$ y en $E_j$, porque $X$ nunca se entera de si $m$ llegó. Como el protocolo es determinista, $X$ decide en $E_{j-1}$ lo mismo que en $E_j$: atacar. Por acuerdo, $Y$ también ataca en $E_{j-1}$.

En $E_0$ no se entrega ningún mensaje y A propuso atacar, y ambos atacan. Sea $F$ la ejecución sin mensajes en la que A **no** propone atacar. B no ve diferencia entre $E_0$ y $F$: arranca igual y no recibe nada. Así que B ataca en $F$, y eso viola la validez, que exige que nadie ataque cuando A no lo propone. Contradicción. ∎

∎

La imposibilidad no prohíbe acuerdos *probables*: el desacuerdo se puede bajar tanto como se quiera, pero no a cero. Es lo que muestra el laboratorio.

*Diagrama: **Los dos generales: el último mensaje.** Dos ejecuciones en diagrama espacio-tiempo, con los generales A y B. Arriba, la ejecución E: A envía m1 («atacamos»), B responde m2 («de acuerdo»), A responde m3 («recibí tu acuse») y los tres llegan. Abajo, E′: igual, pero m3 se pierde (✕). A ve lo mismo en las dos y por eso debe decidir lo mismo. En la franja inferior, el resumen de la inducción: quitar el último mensaje no cambia la decisión de su emisor, y por acuerdo tampoco la del otro, hasta llegar a cero mensajes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-3))

> **Laboratorio interactivo: Los dos generales: envía mensajeros por un valle donde algunos se pierden y comprueba que ningún número de acuses da certeza**
>
> Con L = 3 mensajes y 30 % de pérdida, la probabilidad de que solo uno ataque es 14,7 %, la de que ambos ataquen, 34,3 %, y la de que nadie ataque, 51,0 %. Sube L: el desacuerdo baja (L = 8 da 2,5 %), pero la probabilidad de que haya batalla también baja a 5,8 %, y nunca llega a cero. Avanza una ejecución con «Paso» y busca una en que se pierda el último mensaje: el general que lo envió ataca solo. Pulsa «Simular 1.000 veces» y compara con la columna exacta. Pon la pérdida en 0 %: sin pérdidas todo funciona, y eso es justo lo que una red real no garantiza.
>
> Regla de los generales: A propone atacar y envía m₁; B, al recibirlo, envía m₂ como acuse; A responde con m₃, y así hasta L mensajes, cada uno solo si llegó el anterior. Cada general ataca si recibió todos los mensajes que le tocaban (A, los pares; B, los impares; A ataca de entrada si L = 1). Se pierde cada mensaje con la probabilidad elegida. La probabilidad exacta de «solo uno ataca» es p(1−p)^L−1: con más mensajes baja, pero nunca llega a cero mientras p > 0.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-lab-1

### Práctica (en la terminal): Simula cien mil batallas y compara con la fórmula

Vas a repetir en tu equipo la simulación del laboratorio, con una probabilidad de pérdida de 0,3, para cadenas de uno a ocho mensajes. Usa la carpeta `distribuidos` del capítulo 1 con su entorno virtual activo (si no la tienes, crea la carpeta y el entorno como en el primer bloque de la práctica de idempotencia). Guarda este programa como `generales.py`:

```
import random

def batalla(L, p, azar):
    """Cadena de L mensajes: cada uno se envía solo si llegó el anterior."""
    entregados = 0
    for _ in range(L):
        if azar.random() < p:
            break
        entregados += 1
    ataca_a = entregados >= (L if L % 2 == 0 else L - 1)  # A recibe los mensajes pares
    ataca_b = entregados >= (L if L % 2 == 1 else L - 1)  # B recibe los impares
    return ataca_a, ataca_b

azar = random.Random(42)
p = 0.3
print('  L   ambos atacan   nadie ataca   solo uno ataca   (exacto)')
for L in range(1, 9):
    cuenta = {'ambos': 0, 'nadie': 0, 'uno': 0}
    for _ in range(100_000):
        a, b = batalla(L, p, azar)
        cuenta['ambos' if a and b else 'nadie' if not a and not b else 'uno'] += 1
    exacto = p * (1 - p) ** (L - 1)
    print(f'  {L}   {cuenta["ambos"] / 1000:9.1f} %   {cuenta["nadie"] / 1000:8.1f} %   {cuenta["uno"] / 1000:11.1f} %   ({exacto * 100:.1f} %)')
```

```
python generales.py
```

**Qué observar:** la columna «solo uno ataca» baja con L (30,0 % con un mensaje, 14,7 % con tres y 2,5 % exacto con ocho: la simulación da 2,4 o 2,5) pero **nunca es cero**, y coincide con la fórmula $p(1-p)^{L-1}$ de la última columna (con ligeras diferencias por el azar). La columna «ambos atacan» baja a la vez: con ocho mensajes solo hay batalla el 5,8 % exacto de las veces, y casi siempre «nadie ataca», que es el desenlace seguro pero inútil. Cambia `p = 0.3` por `p = 0.01`: el desacuerdo se vuelve pequeño, pero sigue ahí. Es la lección del teorema: más acuses compran confianza, no certeza.

Los protocolos reales administran esa limitación: el saludo de tres pasos de TCP no logra que cada extremo *sepa* que el otro sabe, solo que, si algo sale mal, uno abandone la conexión tras un tiempo de espera. Las transacciones distribuidas del [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html) conviven con lo mismo: si el coordinador cae entre los dos mensajes de confirmación, un participante queda **bloqueado**, sin saber qué decidieron los demás.

## Detectores de fallas: completitud y precisión (Chandra y Toueg)

Si en un sistema asíncrono no se puede saber con certeza que un nodo cayó, queda una sospecha que a veces se equivoca. Tushar Chandra y Sam Toueg (1996, con una versión previa de 1991) hicieron de esa sospecha un objeto matemático: el **detector de fallas** (*failure detector*), un módulo que cada nodo consulta y que le devuelve la lista de nodos que **sospecha** caídos, sin garantía de acertar. Lo que se exige de él se mide con dos propiedades.

**Definición 2.8** (completitud). Un detector es **completo** si todo nodo que cae acaba siendo sospechado, de forma permanente, por los demás. Es de **completitud fuerte** si lo sospecha **todo** nodo correcto, y de **completitud débil** si lo sospecha **algún** nodo correcto. La **completitud** (*completeness*) dice que las caídas **se detectan**.

**Definición 2.9** (exactitud). La **exactitud** (*accuracy*) limita las falsas sospechas: es **fuerte** si ningún nodo correcto es sospechado jamás, y **débil** si algún nodo correcto nunca es sospechado. Sus versiones **eventuales** valen solo desde algún instante en adelante: eventualmente fuerte, desde algún momento ningún correcto es sospechado; eventualmente débil, desde algún momento algún correcto nunca lo es.

Tiran en direcciones opuestas: un detector que sospecha de todos desde el principio es completo y nada exacto; uno que nunca sospecha es exacto y nada completo. Dos grados de completitud por cuatro de exactitud dan ocho clases (la $\Diamond$ indica «eventualmente»):

*Diagrama: **Las ocho clases de detectores.** Una tabla de dos filas (completitud fuerte y débil) por cuatro columnas (exactitud fuerte, débil, eventualmente fuerte y eventualmente débil). Con completitud fuerte: P (perfecto), S, ◇P (eventualmente perfecto) y ◇S. Con completitud débil: Q, W, ◇Q y ◇W. P solo se logra en un sistema síncrono; ◇P se logra con latidos y espera creciente en uno parcialmente síncrono; ◇S y ◇W (azul) son los más débiles que resuelven el consenso cuando falla menos de la mitad de los nodos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-4))

Dos hechos hacen útil la clasificación. Primero, una transformación sencilla convierte la completitud débil en fuerte sin cambiar la exactitud, de modo que $W$ es equivalente a $S$ y $\Diamond W$ a $\Diamond S$. Segundo, Chandra y Toueg probaron que, si falla menos de la mitad de los nodos, el consenso se resuelve con $\Diamond S$, y Chandra, Hadzilacos y Toueg (1992 en congreso y 1996 en revista) demostraron que $\Diamond W$ es el detector **más débil** que lo permite. Una variante equivalente, $\Omega$, da a todos los nodos el mismo líder correcto, y es lo que en la práctica implementa la elección de líder de Paxos y de Raft. El consenso con detectores es el [capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html).

¿Cómo se construye uno? Con **latidos** (*heartbeats*): cada nodo envía a los demás, cada $\tau$ milisegundos, un mensaje corto «estoy vivo»; quien no recibe un latido de $q$ en un plazo $T$ sospecha de $q$. Con una regla más: si llega un latido de alguien sospechado, se **retira la sospecha** y se **duplica $T$**.

*Diagrama: **Un detector de latidos, instante por instante.** `n2` envía un latido cada 100 ms; `n1` espera hasta 300 ms. Llegan latidos a los 0, 100 y 200 ms; `n2` se pausa de 200 a 560 ms sin estar caído. A los 500 ms `n1` sospecha: es una falsa alarma. A los 560 ms llega un latido tardío y se retira la sospecha. `n2` envía latidos a los 660 y 760 ms y se cae a los 800. A los 1.060 ms, 300 ms después del último latido, `n1` vuelve a sospechar, y esta vez acierta. Con la regla adaptativa, la falsa alarma subiría T de 300 a 600 ms (la figura lo anota); aquí T se deja fijo para ver la caída.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-5))

**Teorema 2.10** (el detector de latidos con plazo creciente es ◇P). En un sistema parcialmente síncrono, el detector de latidos que duplica su plazo tras cada falsa alarma tiene completitud fuerte y exactitud eventualmente fuerte: es un detector $\Diamond P$.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#c2-latidos).** **Completitud.** Si $q$ cae, deja de enviar latidos. El plazo $T$ solo se duplica cuando llega un latido de un nodo sospechado, así que tras la caída deja de crecer y tiene un valor finito. Pasado ese plazo desde el último latido de $q$, todo nodo correcto sospecha de $q$, y como ya no llegan más latidos, la sospecha nunca se retira.

**Exactitud eventual.** Sea $\Delta$ la cota de retardo que rige tras el GST. Después del GST, entre dos latidos consecutivos de un nodo correcto $q$ pasan, a lo sumo, $\tau + \Delta$ unidades de tiempo (el periodo más el retardo). Cada falsa alarma duplica el plazo, así que tras a lo sumo $\lceil \log_2((\tau+\Delta)/T_0) \rceil$ duplicaciones el plazo supera $\tau + \Delta$, y desde ese instante ningún nodo correcto es sospechado. El detector **no necesita conocer $\Delta$**: lo aprende. ∎

∎

El precio es el de siempre: un plazo grande detecta las caídas reales con lentitud. Los sistemas reales afinan el detector: el **detector de acumulación $\varphi$** (*phi accrual*, Hayashibara y otros, 2004) devuelve un grado de sospecha según la regularidad de los latidos, y lo usan Cassandra y Akka; el protocolo **SWIM** reparte la vigilancia entre muchos nodos con rumor y está en las bibliotecas de HashiCorp (Serf, Consul).

> **Laboratorio interactivo: Un detector de fallas por latidos: cambia el periodo y el tiempo de espera y mira el compromiso entre detectar rápido y acusar en falso**
>
> Con el periodo de 100 ms y el plazo de 300 ms de partida, n2 tiene 6 pausas y n1 da 3 falsas alarmas, y nota la caída real unos 270 ms después de que ocurre. Con 150 ms hay 6 falsas alarmas; con 500 ms, 1; con 600 ms, ninguna, y la caída real tarda unos 570 ms. Activa el plazo adaptativo con 300 ms: la primera falsa alarma lo duplica a 600 ms, no hay más (queda 1 en total) y la caída real tarda unos 570 ms. Pon las pausas en «Ninguna» y baja el plazo hasta 100 ms: aun sin pausas aparecen falsas alarmas, por la variación en la entrega. Con «Paso (1 s)» recorre la línea de tiempo segundo a segundo.
>
> n2 envía un latido cada periodo (cada mensaje tarda de 0,3 a 2 ms en llegar, como entre dos nodos del mismo centro de datos). n1 sospecha de n2 si pasa el tiempo de espera sin recibir un latido, y retira la sospecha cuando llega uno tarde: eso es una falsa alarma. Las pausas son momentos en que n2 está vivo pero no envía nada. A los 10 s n2 se cae de verdad: n1 lo nota cuando se vence el plazo tras el último latido. Con «Paso» avanza un segundo a la vez.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-lab-2

### Práctica (en la terminal): Un detector de latidos con procesos reales y UDP en localhost

Vas a lanzar, en tu equipo, dos procesos que se hablan por UDP en `127.0.0.1`: `n2`, que envía un latido cada 100 ms, se pausa 0,15 s a los 3 s y 0,5 s a los 6 s, y se «cae» a los 9 s; y `n1`, que vigila con el plazo que le pases. Usa la carpeta `distribuidos` con su entorno virtual activo. Guarda este programa como `latidos.py`:

```
import multiprocessing as mp
import socket
import sys
import time

PERIODO = 0.1
PUERTO = 9300

def emisor():
    """n2: envía un latido cada 100 ms, se pausa dos veces y se cae a los 9 s."""
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    inicio = time.monotonic()
    pausas = {3.0: 0.15, 6.0: 0.5}  # a los 3 s una pausa de 0,15 s; a los 6 s, una de 0,5 s
    while time.monotonic() - inicio < 9.0:
        s.sendto(b'latido', ('127.0.0.1', PUERTO))
        time.sleep(PERIODO)
        for cuando in list(pausas):
            if time.monotonic() - inicio >= cuando:
                cuanto = pausas.pop(cuando)
                print(f'      (n2 se pausa {cuanto} s, pero sigue vivo)', flush=True)
                time.sleep(cuanto)
    print('      (n2 se cae)', flush=True)

if __name__ == '__main__':
    espera = float(sys.argv[1]) if len(sys.argv) > 1 else 0.3
    r = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    r.bind(('127.0.0.1', PUERTO))
    r.settimeout(0.01)
    n2 = mp.Process(target=emisor)
    n2.start()
    inicio = ultimo = time.monotonic()
    sospecha = False
    falsas = 0
    while time.monotonic() - inicio < 12.0:
        try:
            r.recvfrom(64)
            ahora = time.monotonic()
            if sospecha:
                falsas += 1
                print(f'{ahora - inicio:5.2f} s  n1: llegó un latido, retiro la sospecha: fue una falsa alarma')
                sospecha = False
            ultimo = ahora
        except socket.timeout:
            pass
        if not sospecha and time.monotonic() - ultimo > espera:
            sospecha = True
            vivo = 'sigue vivo' if n2.is_alive() else 'ya se cayó'
            print(f'{time.monotonic() - inicio:5.2f} s  n1: {espera} s sin latidos, sospecho de n2 (en realidad {vivo})')
    n2.join()
    print(f'espera de {espera} s: {falsas} falsas alarmas; la sospecha final fue correcta')
```

```
python latidos.py 0.3
python latidos.py 0.2
python latidos.py 1.0
```

**Qué observar:** con 0,3 s, la pausa de 0,15 s pasa inadvertida (entre dos latidos transcurren unos 0,25 s) pero la de 0,5 s provoca **una falsa alarma**: `n1` sospecha en el segundo 6, el programa dice «en realidad sigue vivo» y retira la sospecha cuando llega el latido tardío; a los 9 s, la sospecha final es correcta y llega unos 0,3 s después de la caída. Con 0,2 s hay **dos** falsas alarmas, una por cada pausa, y la caída se nota más rápido. Con 1,0 s no hay ninguna, pero la caída real se detecta un segundo después. Los instantes exactos varían unos milisegundos entre corridas. Observa que `n1` nunca *sabe* que `n2` cayó: solo ve que dejaron de llegar latidos.

## El teorema FLP (1985): no hay consenso determinista en un sistema asíncrono con una sola caída

El **consenso** (*consensus*) es el problema central del curso: varios nodos, cada uno con una propuesta, deben **acordar un único valor**. Sirve para elegir líder, confirmar transacciones y ordenar las operaciones de un almacén replicado ([capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html)). En 1985, Michael Fischer, Nancy Lynch y Michael Paterson demostraron que, en el modelo asíncrono, **es imposible resolverlo de forma determinista aunque pueda caer un solo nodo**. El resultado se conoce por sus iniciales, **FLP**, y recibió el premio Dijkstra en 2001.

**Definición 2.11** (el modelo y el problema de FLP). Hay $n \geq 2$ procesos deterministas. Cada uno empieza con un **bit de entrada** y tiene un registro de salida donde puede escribir una **decisión** 0 o 1, y que una vez escrito ya no cambia. Los procesos se comunican con mensajes que se entregan **sin perderse**, pero con un retardo arbitrario y en cualquier orden. Un **paso** $e = (p, m)$ consiste en entregar a $p$ el mensaje $m$ (o «nada»), tras lo cual $p$ cambia de estado y envía un número finito de mensajes. Una **configuración** es el estado de todos los procesos más los mensajes pendientes. Una ejecución es **admisible** si, a lo sumo, un proceso deja de dar pasos (el que cae) y todo mensaje dirigido a un proceso que no cae acaba entregándose. El consenso exige:

- **Acuerdo**: dos procesos nunca deciden valores distintos.
- **Validez**: existen ejecuciones que deciden 0 y otras que deciden 1 (así se excluye al protocolo que siempre decide 0).
- **Terminación**: en toda ejecución admisible, algún proceso decide.

**Teorema 2.12** (FLP (Fischer, Lynch y Paterson, 1985)). Ningún protocolo determinista resuelve el consenso en el modelo asíncrono si puede caer un proceso.

La demostración es la más técnica del curso. Su estrategia es la de un **adversario** que controla solo el orden de entrega: sin que nadie se caiga ni se pierda un mensaje, logra que el sistema **nunca llegue a decidir**. Una configuración es **0-valente** (*0-valent*) si desde ella toda decisión alcanzable es 0, **1-valente** si es 1 (ambas son **univalentes**, *univalent*), y **bivalente** (*bivalent*) si desde ella se pueden alcanzar decisiones de ambos valores. Una configuración bivalente es aquella en que el resultado sigue abierto.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#c2-flp).** **Lema 1 (conmutatividad).** Si dos secuencias de pasos aplicables a una configuración $C$ involucran conjuntos de procesos **disjuntos**, se pueden aplicar en cualquier orden y se llega a la misma configuración. Es inmediato: los pasos de procesos distintos no se leen ni se escriben entre sí.

**Lema 2 (hay una configuración inicial bivalente).** Supón que todas las configuraciones iniciales son univalentes. Por validez hay una 0-valente y una 1-valente. Cambiando las entradas de a una se pasa de la primera a la segunda; en algún punto hay dos configuraciones iniciales $C_0$ (0-valente) y $C_1$ (1-valente) que difieren solo en la entrada de un proceso $p$. Como el protocolo tolera una caída, existe una ejecución de $C_0$ en la que $p$ no da ningún paso y los demás deciden algún valor $v$. Esa misma secuencia, aplicada a $C_1$, produce lo mismo, porque los demás no pueden notar la diferencia: $v$ es alcanzable desde ambas. Como $C_0$ es 0-valente, $v = 0$; como $C_1$ es 1-valente, $v = 1$. Contradicción.

**Lema 3 (se puede seguir siendo bivalente).** Sea $C$ bivalente y $e = (p, m)$ un paso aplicable a $C$. Sea $\mathcal{C}$ el conjunto de configuraciones alcanzables desde $C$ **sin** aplicar $e$, y $\mathcal{D} = \{e(E) : E \in \mathcal{C}\}$. Entonces $\mathcal{D}$ contiene una configuración bivalente.

Supón que no: todas las de $\mathcal{D}$ son univalentes. Primero, $\mathcal{D}$ contiene una 0-valente y una 1-valente. En efecto, como $C$ es bivalente se alcanza desde $C$ una configuración $E_i$ que es $i$-valente, para $i = 0, 1$. Si $E_i \in \mathcal{C}$, entonces $e(E_i) \in \mathcal{D}$ es $i$-valente. Si no, el camino de $C$ a $E_i$ aplica $e$ en algún momento: hay $F \in \mathcal{C}$ tal que $e(F) \in \mathcal{D}$ y de $e(F)$ se alcanza $E_i$, así que $e(F)$, que es univalente, es $i$-valente.

Sea $i$ la valencia de $e(C)$. Siguiendo un camino dentro de $\mathcal{C}$ desde $C$ hasta una configuración $F$ con $e(F)$ de valencia $1-i$, hay dos configuraciones vecinas $X$ y $Y = e'(X)$ de $\mathcal{C}$, con $e' = (p', m')$, tales que $e(X)$ es $i$-valente y $e(Y)$ es $(1-i)$-valente.

*Caso $p' \neq p$.* Los pasos $e$ y $e'$ involucran procesos distintos y conmutan (Lema 1): $e'(e(X)) = e(e'(X)) = e(Y)$. Pero $e'(e(X))$ se alcanza desde la $i$-valente $e(X)$, así que es $i$-valente, mientras que $e(Y)$ es $(1-i)$-valente. Contradicción.

*Caso $p' = p$.* Como el protocolo tolera la caída de $p$, hay una secuencia $\sigma$ desde $X$ en la que $p$ no da pasos y alguien decide, digamos $v$; sea $A = \sigma(X)$. Como $\sigma$ no involucra a $p$, conmuta con $e$ y con $e'$: $e(A) = \sigma(e(X))$ y $e(e'(A)) = \sigma(e(Y))$. Ambas se alcanzan desde $A$, donde ya hay una decisión $v$ que no cambia. Pero $e(A)$ es alcanzable desde la $i$-valente $e(X)$ y $e(e'(A))$ desde la $(1-i)$-valente $e(Y)$, así que $v = i$ y $v = 1-i$. Contradicción.

**El teorema.** Se parte de una configuración inicial bivalente (Lema 2). Se lleva una cola con los procesos por turnos y los mensajes pendientes por antigüedad. En cada etapa, el proceso al frente de la cola recibe el mensaje más antiguo que le corresponde (o «nada»); ese paso es $e$, y por el Lema 3 hay una secuencia de pasos que **termina aplicando $e$** y deja al sistema en otra configuración bivalente. Repetida sin fin, la ejecución resultante es admisible (todos los procesos dan pasos infinitos y todo mensaje acaba entregándose; nadie cayó) y **todas sus configuraciones son bivalentes**: nadie llega a decidir. Eso viola la terminación. ∎

∎

*Diagrama: **La idea de la demostración de FLP.** Una cadena de configuraciones bivalentes C0, C1, C2, C3… cada una con ramas punteadas hacia decisiones todavía alcanzables (0 y 1) y una flecha que sigue a la próxima bivalente tras entregar el mensaje pendiente. Debajo, tres recuadros: el Lema 2 (existe una configuración inicial bivalente), el Lema 3 (desde una bivalente se puede seguir en una bivalente entregando cualquier mensaje) y el teorema (la ejecución infinita sin caídas en la que nadie decide).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html#02-diagrama-6))

FLP dice que ningún algoritmo determinista puede **garantizar la terminación** en el peor caso del modelo asíncrono. No dice que el consenso sea imposible *en la práctica*: el adversario exige una cadena infinita de retrasos desafortunados, algo que una red real casi nunca sostiene. Los sistemas reales lo **rodean** cambiando una suposición:

- **Aleatoriedad**: en 1983, Michael Ben-Or mostró que con decisiones al azar el consenso termina con probabilidad 1.
- **Sincronía parcial** (Dwork, Lynch y Stockmeyer, 1988): se acepta que, pasado un GST, la red se porta. Es el camino de Paxos y de Raft: la seguridad nunca depende del tiempo, y la vivacidad llega cuando el sistema se estabiliza.
- **Detectores de fallas** (Chandra y Toueg): se añade un oráculo de sospechas, que ya sabemos construir con latidos.

Por eso Paxos y Raft pueden **dejar de avanzar** (no hay líder estable mientras la red se porta mal) pero **nunca se contradicen**.

> **En la práctica.** etcd, el almacén con Raft que usa Kubernetes, trae por omisión un latido de 100 ms y un tiempo de elección de 1.000 ms (el artículo de Raft usa 50 ms y 150 a 300 ms); su guía de ajuste recomienda el latido cerca del tiempo de ida y vuelta entre miembros y el tiempo de elección en al menos diez veces ese tiempo. Es el compromiso del laboratorio en un archivo de configuración.

## La idea clave

Antes de diseñar un algoritmo se fija el **modelo**: qué se sabe del tiempo (**síncrono**, con cotas conocidas; **asíncrono**, sin cotas; **parcialmente síncrono**, con cotas que existen pero tras un GST desconocido, que es el de las redes reales) y qué puede fallar (**caída**, **caída con recuperación**, **omisión**, **bizantina**). Lo que se exige se parte en **seguridad** (algo malo nunca pasa) y **vivacidad** (algo bueno pasa alguna vez). Dos resultados dicen dónde termina lo posible: con mensajes que se pueden perder, **ningún protocolo determinista logra certeza** (los dos generales: el último mensaje nunca se confirma), y en un sistema asíncrono **ningún algoritmo determinista garantiza el consenso aunque falle un solo nodo** (FLP). Los sistemas reales rodean ambos con **detectores de fallas** (latidos y plazos que se ajustan), con aleatoriedad y con sincronía parcial: garantizan la seguridad siempre y la vivacidad cuando la red se porta bien.

## Pruébate

### Pruébate

- **¿Por qué en un sistema síncrono un tiempo de espera detecta una caída con certeza y en uno asíncrono no?**
  Respuesta: En el síncrono hay una cota conocida: pasado $2\Delta + \Phi$ sin respuesta, el nodo no responderá. En el asíncrono no hay cota, y un nodo muy lento no se distingue de uno caído.
- **¿Qué modelo de tiempo describe mejor un centro de datos y qué regla de diseño produce?**
  Respuesta: El parcialmente síncrono: la red se porta casi siempre y de vez en cuando tropieza. Produce la regla «seguridad siempre, vivacidad cuando la red se porta bien».
- **Clasifica como seguridad o vivacidad: «nunca hay dos líderes en el mismo término», «toda petición recibe respuesta alguna vez», «nunca se cobra dos veces».**
  Respuesta: La primera y la tercera son de seguridad (algo malo nunca pasa); la segunda es de vivacidad (algo bueno pasa alguna vez).
- **¿Cuántos nodos hacen falta para tolerar 2 fallas si son caídas y cuántos si son bizantinas?**
  Respuesta: Con caídas, $2f+1 = 5$; con fallas bizantinas, $3f+1 = 7$.
- **En el protocolo de los acuses con L = 3 y 30 % de pérdida, ¿por qué el desacuerdo vale $0{,}3 \times 0{,}7^2$?**
  Respuesta: Hay desacuerdo cuando llegan los dos primeros mensajes (probabilidad $0{,}7^2$) y se pierde el tercero (0,3): A ataca y B no, $0{,}147 = 14{,}7\ \%$.
- **Un detector de latidos con plazo de 300 ms da una falsa alarma. ¿Qué hace la versión adaptativa y por qué acaba sin errores tras el GST?**
  Respuesta: Duplica el plazo (600 ms). Tras el GST el tiempo entre latidos de un nodo correcto está acotado por $\tau + \Delta$, y tras un número finito de duplicaciones el plazo lo supera.
- **¿Qué construye el adversario de la demostración de FLP y por qué no viola ninguna suposición del modelo?**
  Respuesta: Una ejecución infinita de configuraciones bivalentes en la que nadie cae y todo mensaje se entrega, solo que en el orden que mantiene abierto el resultado. Respeta las suposiciones y contradice la terminación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué se necesitan $3f+1$ nodos y no $2f+1$ para tolerar $f$ traidores, y qué falla en el caso de tres generales con un traidor?
   Pista: busca «Byzantine generals problem 3f+1 oral messages».
2. ¿Qué dos datos guarda Raft en disco (`currentTerm` y `votedFor`) y qué se rompe si un nodo que se reinicia no los guardó?
   Pista: busca «Raft persistent state currentTerm votedFor».
3. ¿Cómo logra el algoritmo de Ben-Or sortear FLP con una moneda al azar, y cuántas rondas espera hasta terminar?
   Pista: busca «Ben-Or randomized consensus expected rounds».
4. ¿Qué es la deriva del reloj de un computador y de dónde sale (cristales de cuarzo, temperatura) para que el modelo síncrono la deba acotar?
   Pista: busca «clock drift ppm quartz crystal».
5. ¿Qué garantías da UDP y por qué sirve para los latidos de la práctica, mientras que TCP resultaría un mal transporte para ellos?
   Pista: busca «UDP vs TCP heartbeat failure detection head-of-line blocking».

## Para saber más

### Para saber más

- [Fischer, Lynch y Paterson: «Impossibility of Distributed Consensus with One Faulty Process» (1985)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf) · el artículo original, en inglés
- [Dwork, Lynch y Stockmeyer: «Consensus in the Presence of Partial Synchrony» (1988)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf) · el artículo que introduce la sincronía parcial, en inglés
- [Chandra y Toueg: «Unreliable Failure Detectors for Reliable Distributed Systems» (1996)](https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p225-chandra.pdf) · las clases de detectores y el consenso con \Diamond S, en inglés
- [A Brief Tour of FLP Impossibility](https://www.the-paper-trail.org/post/2008-08-13-a-brief-tour-of-flp-impossibility/) · una explicación intuitiva de la demostración, en inglés
- [Kleppmann: notas del curso «Distributed Systems» de Cambridge](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) · los modelos de sistema, los dos generales y los detectores, en inglés
- [etcd: guía de ajuste de tiempos](https://etcd.io/docs/latest/tuning/) · latido, tiempo de elección y por qué dependen del tiempo de ida y vuelta, en inglés
