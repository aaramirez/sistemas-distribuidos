---
titulo: "Transacciones distribuidas: confirmar en varias particiones"
curso: "Sistemas distribuidos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transacciones distribuidas: confirmar en varias particiones

*En un solo servidor, regalar 100 puntos de Simón Ríos a Cecilia Salazar es una transacción con un diario. Pero en el almacén del curso las dos claves viven en particiones distintas, atendidas por nodos distintos, y el diario de uno no sabe nada del otro. Este capítulo explica cómo se logra que los dos cambios se confirmen o no se confirme ninguno: la confirmación en dos fases y su bloqueo, la de tres fases y por qué casi no se usa, las dos fases montadas sobre grupos Raft, la espera de confirmación de Spanner y las alternativas de Percolator y Calvin.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: una transacción que toca dos particiones

En el [capítulo 11 de Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) Simón Ríos le regalaba 100 puntos de fidelidad a Cecilia Salazar con dos `UPDATE` dentro de un `BEGIN … COMMIT`, y el registro de escritura anticipada (*write-ahead log*, WAL) del servidor garantizaba que quedaran los dos cambios o ninguno. Aquel diario era uno solo, en una sola máquina. El almacén del curso ya no es así: en el [capítulo 6](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html) lo partimos con *hashing* consistente y en el [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html) el almacén pasó a un solo grupo Raft de cinco nodos. En su **versión 5**, el almacén tiene dos particiones, y cada una tiene su propio grupo Raft de tres nodos:

- la **partición A**, con `puntos:2` (Simón, 354 puntos), cuyo grupo es `n2` (líder), `n3` y `n5`;
- la **partición B**, con `puntos:15` (Cecilia, 259 puntos), cuyo grupo es `n1` (líder), `n5` y `n3`.

Un nodo puede guardar réplicas de varias particiones, como en CockroachDB o TiKV; aquí `n3` y `n5` están en las dos. La transferencia debe restar 100 en A y sumar 100 en B. Cada grupo Raft sabe confirmar bien **sus** entradas, pero ningún grupo sabe qué decidió el otro.

*Diagrama: **La transferencia entre dos particiones.** La app de Simón pide restar 100 a `puntos:2`, que vive en la partición A (líder `n2`; réplicas `n2`, `n3`, `n5`), y sumar 100 a `puntos:15`, en la partición B (líder `n1`; réplicas `n1`, `n5`, `n3`). Abajo, a la izquierda, lo que pasa si cada partición confirma sola y B falla: quedan 254 y 259, 513 puntos, y faltan 100. A la derecha, lo que promete la confirmación atómica: 254 y 359, o 354 y 259, siempre 613.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-1))

> **Imagínalo así.** Una boda es una transacción distribuida. El oficiante pregunta a cada novio «¿aceptas?»; cada uno responde «sí» y, desde ese momento, ya no puede cambiar de idea ni irse: ha prometido. Solo cuando los dos dijeron que sí, el oficiante declara casados a los dos. Si uno dice «no», declara que no hay boda. Y ahora el problema: el oficiante se desmaya justo después del segundo «sí», antes de pronunciar la frase. Los novios han prometido, pero nadie les ha dicho si están casados. No pueden marcharse, porque quizá el oficiante ya lo declaró. No pueden darse por casados, porque quizá un invitado oyó que uno de los dos había dicho que no. Quedan **en suspenso**, y todo lo que dependa de ellos espera. Es el mejor resumen de este capítulo.

El problema se llama **confirmación atómica** (*atomic commit*): varios participantes, cada uno con su parte de una transacción, deben tomar **la misma decisión** (confirmar o abortar).

**Definición 11.1** (confirmación atómica). Un protocolo de **confirmación atómica** (*atomic commitment protocol*) hace que cada participante, tras votar «sí» o «no» según pueda o no hacer su parte, decida **confirmar** (*commit*) o **abortar** (*abort*) de modo que:

1. **Acuerdo:** dos participantes nunca deciden cosas distintas.
2. **Validez:** se decide confirmar solo si todos votaron «sí».
3. **Estabilidad:** una decisión no se cambia.
4. **Terminación:** si no hay fallas y todos votaron «sí», se confirma; y si las fallas se reparan, todo participante termina por decidir.

Se parece al consenso del [capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html), pero no es lo mismo: en el consenso los nodos eligen un valor entre varios propuestos, y cualquiera de ellos sirve; aquí **un solo «no» tiene poder de veto**, porque una transferencia que A no puede hacer (Simón solo tiene 354 puntos y quiere regalar 400) no puede confirmarse en B. Esa asimetría hace que la terminación sea la parte difícil: la forma débil de arriba (decidir cuando las fallas se reparan) es lo que logra 2PC; la forma fuerte, decidir **sin esperar** a que nadie se repare (un protocolo «sin bloqueo»), es la que busca 3PC y la que se acerca con Raft más adelante. La versión «cada partición confirma por su cuenta» del diagrama es lo que sale si no se usa un protocolo: no es un error de programación, es una falta de protocolo. Las propiedades de aislamiento (que nadie vea la mitad de la transferencia) se logran con cerrojos (*locks*), como en el [capítulo 12 de Bases de datos](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html); aquí nos ocupa la atomicidad.

## Confirmación en dos fases (2PC) y el coordinador que se cae

La solución clásica, que Jim Gray describió en 1978 y que todavía se usa en bases de datos, colas y servidores de aplicaciones, es la **confirmación en dos fases** (*two-phase commit*, 2PC). Hay un **coordinador** (*coordinator*), que dirige, y varios **participantes** (*participants*), uno por partición. En el almacén, los participantes son A y B, y el coordinador es el servicio que recibe la transferencia.

**Fase 1, votación.** El coordinador anota en su registro que empieza la transacción y envía `PREPARE` a todos. Cada participante comprueba si puede hacer su parte (¿le alcanzan los puntos a Simón?). Si no, vota **no** y puede abortar por su cuenta. Si puede, toma el cerrojo de su clave, **anota `PREPARADO` en su registro y lo fuerza al disco** y solo entonces vota **sí**. Ese orden es la clave: un participante que vota «sí» ha prometido que podrá confirmar aunque se apague y vuelva a arrancar, así que debe tener ya en disco todo lo necesario.

**Fase 2, decisión.** Si todos votaron «sí», el coordinador **anota `COMMIT` en su registro y lo fuerza al disco**: esa anotación es el **punto sin retorno** (*commit point*). Si alguien votó «no» o no contestó, anota `ABORT`. Después envía la decisión a todos; cada participante la aplica, suelta su cerrojo y responde con un `ack` (*acknowledgement*, acuse de recibo), y el coordinador anota `END`. El protocolo cuesta cuatro mensajes por participante (preparar, voto, decisión, ack) y dos o tres escrituras forzadas al disco en cada lado.

*Diagrama: **La confirmación en dos fases, sin fallas.** Tres líneas de tiempo: el coordinador, la partición A y la partición B. ① El coordinador anota `BEGIN` y envía `PREPARE`. ② Cada partición toma su cerrojo, anota `PREPARADO` y vota sí. ③ El coordinador recibe los dos sí, anota `COMMIT` (el punto sin retorno) y lo envía. ④ Cada partición aplica, suelta el cerrojo y responde `ack`; el coordinador anota `END`. Entre `PREPARADO` y `COMMIT` cada partición está en su **zona de duda** (*in-doubt window*), marcada en rojo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-2))

La zona de duda es el precio del protocolo: entre que un participante vota «sí» y que recibe la decisión, **no puede decidir nada por sí mismo** y conserva el cerrojo. Con la red sana dura unos pocos RTT (*round-trip time*, tiempo de ida y vuelta; en Nube Ejemplo, 0,5 ms cada uno) más el tiempo de las escrituras al disco, y nadie lo nota. El problema aparece cuando algo falla justo ahí.

Primero, la seguridad (*safety*: nunca pasa algo malo, aquí que dos participantes decidan distinto). El protocolo cumple acuerdo y validez, y la demostración cabe en pocas líneas.

**Teorema 11.2** (2PC es seguro). En 2PC, aunque se caigan el coordinador y los participantes y se reinicien leyendo sus registros, dos participantes nunca deciden distinto, y nadie confirma si algún participante votó «no».

**Demostración · [Teorema 11.2](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#c11-2pc-seguro).** El coordinador anota una sola decisión en su registro, antes de enviarla, y esa anotación no cambia. Cada participante decide únicamente lo que el coordinador anotó, ya sea porque se lo envió o porque lo consulta al reiniciarse. Como todos obedecen la misma anotación, no pueden decidir distinto: acuerdo. Para la validez, el coordinador solo anota `COMMIT` después de recibir un «sí» de cada participante; un participante que votó «no» ya abortó por su cuenta, y el coordinador, que no recibió su «sí», no puede anotar `COMMIT`. $\blacksquare$

∎

Y ahora, la vivacidad (*liveness*: algo bueno termina por pasar, aquí que todos decidan), que es donde 2PC falla. Supón que el coordinador recibe los dos «sí» y se cae **antes de anotar su decisión**. A y B están preparados, con sus cerrojos tomados, y nadie les dice nada. ¿Pueden decidir solos?

**Teorema 11.3** (2PC puede bloquearse). Si el coordinador se cae tras los votos y un participante preparado no puede comunicarse con ningún participante que conozca la decisión, ese participante **no puede decidir** sin arriesgar el acuerdo.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#c11-2pc-bloqueo).** Sea A un participante preparado, con la historia local «voté sí; no he recibido nada». Considera dos ejecuciones. En la primera, B también votó «sí», el coordinador anotó `COMMIT`, avisó a B, B confirmó y luego todos menos A se cayeron. En la segunda, B votó «no» y abortó, y el coordinador se cayó antes de avisar a A. Desde A, las dos ejecuciones son indistinguibles: su historia local es idéntica. Pero la decisión correcta es confirmar en la primera y abortar en la segunda. Si A confirma, rompe el acuerdo en la segunda; si aborta, lo rompe en la primera. Solo le queda esperar. $\blacksquare$

∎

El laboratorio lo muestra con el reloj en marcha: elige la falla y mira cómo, mientras el coordinador no vuelve, los cerrojos de `puntos:2` y `puntos:15` siguen tomados y las demás peticiones se acumulan.

*Diagrama: **El bloqueo de 2PC.** El coordinador recibe los dos votos sí y se cae antes de decidir. A y B quedan preparadas, con los cerrojos de `puntos:2` y `puntos:15` tomados, esperando. Abajo, el protocolo de terminación cooperativa: la partición preparada le pregunta a la otra. Si la otra no votó o ya abortó, aborta; si ya confirmó, confirma; si también está preparada, las dos siguen bloqueadas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-3))

> **Laboratorio interactivo: 2PC animado: apaga el coordinador después de preparar y mira cómo los participantes quedan bloqueados con los cerrojos tomados**
>
> Con la falla «Ninguna» avanza con «Paso» hasta el final: 254 y 359, suman 613. Reinicia y elige que el coordinador se caiga tras recibir los votos; cuando A y B estén preparadas, pulsa «Esperar 10 s» varias veces y mira crecer las peticiones que esperan. Prueba «Que A y B se consulten»: las dos preparadas no logran decidir. Pulsa «Reiniciar el nodo caído»: el coordinador no tenía decisión anotada y aborta, y quedan 354 y 259. Después prueba el caso en que el coordinador decide COMMIT y avisa solo a A: ahora la consulta sí resuelve, porque A ya confirmó. Y con 400 puntos, A vota que no y todo se aborta.
>
> Simulador de eventos discretos en JavaScript, sin red. Cada «Paso» ejecuta una acción. El participante que vota sí escribe PREPARADO en su registro y conserva el cerrojo de su clave hasta saber la decisión. El coordinador anota su decisión en su registro antes de enviarla. «Esperar 10 s» supone que llega una petición por segundo a esas claves y que cada una espera mientras haya un cerrojo tomado.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-lab-1

Los participantes se pueden ayudar entre sí con la **terminación cooperativa** (*cooperative termination protocol*) del diagrama, y funciona a veces: si B ya confirmó, A aprende la decisión de B. Pero con los dos preparados, o con el otro caído, el teorema sigue valiendo. La salida honesta es esperar al coordinador, que al reiniciarse lee su registro: si encuentra `COMMIT`, lo reenvía; si no encuentra decisión, puede abortar (es la idea del «aborto presumido», *presumed abort*, una optimización de 2PC de la familia de R\*). El coordinador, entonces, **debe poder volver**, con su registro intacto.

Mientras tanto hay un costo concreto: los cerrojos. Una transferencia bloqueada deja inutilizable la cuenta de Simón y la de Cecilia para quien las toque, y quienes esperan retienen a su vez otros recursos: el interbloqueo (*deadlock*) en cadena de los [sistemas operativos](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html), pero provocado por una caída. Por eso las bases de datos que ofrecen 2PC advierten contra dejar transacciones preparadas: PostgreSQL tiene `PREPARE TRANSACTION` y `COMMIT PREPARED`, y su documentación recuerda que una transacción preparada olvidada retiene cerrojos y estorba a la limpieza interna hasta que alguien la resuelva. El estándar XA (*X/Open XA*, del consorcio X/Open que lo definió), con el que los servidores de aplicaciones coordinan varias bases, es 2PC.

### Práctica (en la terminal): 2PC con procesos: un coordinador que se cae y dos participantes que se quedan preparados

Vas a correr, en tu propio computador, un coordinador y dos participantes (A para `puntos:2` y B para `puntos:15`) como procesos de Python que se hablan por colas. El coordinador escribe su registro en el archivo `coordinador.log`, y un parámetro le dice cuándo caerse. Los participantes solo **imprimen** que anotan `PREPARADO`: su registro está simulado y no se guarda en ningún archivo. Necesitas Python 3.9 o más reciente. Primero crea la carpeta de las prácticas del curso, con su entorno virtual:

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

Guarda este programa como `dospc.py` en esa carpeta:

```
import json
import multiprocessing as mp
import os
import queue
import sys
import time

REGISTRO = 'coordinador.log'

def participante(nombre, clave, saldo, entrada, salida):
    estado, nuevo, desde = 'inicial', saldo, 0.0
    while estado in ('inicial', 'preparado'):
        try:
            msg = entrada.get(timeout=1)
        except queue.Empty:
            if estado == 'preparado':
                espera = time.time() - desde
                print(f'  {nombre}: PREPARADO, con el cerrojo de {clave}, esperando hace {espera:.0f} s', flush=True)
            continue
        if msg[0] == 'PREPARE':
            if saldo + msg[1] < 0:
                estado = 'abortado'
                print(f'{nombre}: voto NO (saldo {saldo}, cambio {msg[1]:+d})', flush=True)
                salida.put((nombre, 'no'))
            else:
                estado, nuevo, desde = 'preparado', saldo + msg[1], time.time()
                print(f'{nombre}: tomo el cerrojo de {clave}, anoto PREPARADO y voto SI', flush=True)
                salida.put((nombre, 'si'))
        elif msg[0] == 'COMMIT':
            saldo, estado = nuevo, 'confirmado'
        elif msg[0] == 'ABORT':
            estado = 'abortado'
    print(f'{nombre}: {estado.upper()}, suelto el cerrojo; {clave} = {saldo}', flush=True)

def anotar(evento):
    with open(REGISTRO, 'a') as f:
        f.write(json.dumps(evento) + '\n')
        f.flush()
        os.fsync(f.fileno())

def coordinador(modo, monto, a, b, votos):
    if modo != 'reinicio':
        anotar({'evento': 'inicio'})
        print('coordinador: envio PREPARE a A y a B', flush=True)
        a.put(('PREPARE', -monto))
        b.put(('PREPARE', +monto))
        v = dict(votos.get() for _ in range(2))
        print('coordinador: votos', v, flush=True)
        if modo in ('antes', 'perdido'):
            print('coordinador: ME CAIGO antes de decidir', flush=True)
            os._exit(1)
        decision = 'COMMIT' if all(x == 'si' for x in v.values()) else 'ABORT'
        anotar({'evento': 'decision', 'valor': decision})
        print('coordinador: decido', decision, 'y lo anoto en mi registro', flush=True)
        a.put((decision,))
        if modo == 'despues':
            print('coordinador: ME CAIGO despues de avisar solo a A', flush=True)
            os._exit(1)
        b.put((decision,))
    else:  # el coordinador vuelve a leer su registro
        eventos = [json.loads(x) for x in open(REGISTRO)]
        dec = [e['valor'] for e in eventos if e['evento'] == 'decision']
        decision = dec[0] if dec else 'ABORT'
        print('coordinador (reiniciado): en mi registro la decision es', decision if dec else 'ninguna, asi que ABORT', flush=True)
        anotar({'evento': 'decision', 'valor': decision})
        a.put((decision,))
        b.put((decision,))

if __name__ == '__main__':
    modo = sys.argv[1] if len(sys.argv) > 1 else 'normal'
    monto = 400 if modo == 'rechazo' else 100
    if os.path.exists(REGISTRO):
        os.remove(REGISTRO)
    a, b, votos = mp.Queue(), mp.Queue(), mp.Queue()
    pa = mp.Process(target=participante, args=('A', 'puntos:2', 354, a, votos))
    pb = mp.Process(target=participante, args=('B', 'puntos:15', 259, b, votos))
    pa.start()
    pb.start()
    c = mp.Process(target=coordinador, args=(modo, monto, a, b, votos))
    c.start()
    c.join()
    if c.exitcode != 0:
        if modo == 'perdido':
            time.sleep(5)
            print('operador: el coordinador no vuelve nunca; A y B siguen con sus cerrojos', flush=True)
            pa.terminate()
            pb.terminate()
        else:
            time.sleep(4)
            print('operador: reinicio el coordinador', flush=True)
            c2 = mp.Process(target=coordinador, args=('reinicio', monto, a, b, votos))
            c2.start()
            c2.join()
    pa.join(10)
    pb.join(10)
```

Corre los cinco casos, uno por uno:

```
python dospc.py normal
python dospc.py rechazo
python dospc.py antes
python dospc.py despues
python dospc.py perdido
```

**Qué observar:** en `normal`, los dos votan sí, el coordinador anota `COMMIT` y terminan con `puntos:2 = 254` y `puntos:15 = 359`. En `rechazo` (400 puntos) A vota no y todo se aborta con 354 y 259. En `antes` el coordinador se cae después de los votos: cada segundo A y B repiten que siguen PREPARADOS con su cerrojo; a los cuatro segundos el «operador» reinicia al coordinador, que no encuentra decisión en `coordinador.log` y aborta. En `despues` el coordinador ya había anotado `COMMIT` y avisó solo a A: B espera, y al volver el coordinador lee `COMMIT` en su registro y se lo reenvía; B termina en 359. En `perdido` el coordinador no vuelve y los participantes seguirían esperando para siempre: eso es el bloqueo. Para que la práctica termine, a los cinco segundos el «operador» corta la espera y apaga a A y B. El orden exacto de las líneas de A y B puede cambiar de una corrida a otra.

## Confirmación en tres fases y por qué casi no se usa

Si el problema es que «preparado» está al lado de «confirmado» y de «abortado», se puede insertar un estado intermedio. Dale Skeen propuso en 1981 la **confirmación en tres fases** (*three-phase commit*, 3PC): después de que todos votan «sí», el coordinador no manda `COMMIT` sino `PRECOMMIT`, y solo cuando todos lo confirman manda `COMMIT`. El estado `precommit` solo se alcanza si **todos** votaron «sí»: ya nadie puede vetar. Con eso, si el coordinador se cae, los participantes pueden elegir un coordinador nuevo y decidir con una regla simple: si alguien está en `precommit` (o más adelante), todos confirman; si nadie lo está, todos abortan. Ningún estado toca a la vez a «confirmado» y a «abortado»: el bloqueo desaparece y se alcanza la terminación fuerte, porque todo participante que no se caiga decide sin esperar a nadie.

*Diagrama: **Los mensajes de 3PC, sin fallas.** Tres líneas de tiempo: la partición A arriba, el coordinador en medio y la partición B abajo. ① `PREPARE`. ② Cada partición responde su voto, aquí sí. ③ Con todos los sí, el coordinador envía `PRECOMMIT`: «todos votaron sí, prepárate para confirmar». ④ Cada partición responde `ack`. ⑤ Con todos los `ack`, el coordinador envía `COMMIT`. ⑥ Cada partición confirma y responde `ack`. Las franjas de color de las particiones marcan el estado: `preparado` (si el coordinador cae aquí, el resto aborta) y `precommit` (si cae aquí, el resto confirma). Es la ronda extra, de dos mensajes por participante, que 2PC no tiene.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-4))

*Diagrama: **Los estados de un participante en 2PC y en 3PC.** Arriba, 2PC: inicial, preparado, confirmado y abortado; preparado es vecino de los dos finales, así que quien está en él no puede deducir la decisión. En medio, 3PC: se agrega `precommit`, que solo existe si todos votaron sí, y ningún estado toca a la vez a confirmado y a abortado. Abajo, el fallo de 3PC con una partición de red: la mitad que contiene a un participante en `precommit` confirma, y la otra, donde todos están solo preparados, aborta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-5))

Pero 3PC supone cosas que la red real no da: que las caídas se detectan sin error (un modelo síncrono, como en el [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html)) y que la red no se parte. Si una partición separa a quien está en `precommit` de los demás, cada mitad aplica «su» regla y decide lo contrario de la otra: se pierde el acuerdo, que es lo que no se puede perder. Y en un sistema asíncrono no hay solución segura que además siempre termine, por una razón emparentada con el teorema FLP (por Fischer, Lynch y Paterson) del capítulo 2. Además cuesta una ronda más de mensajes y una escritura más. Por eso casi nadie usa 3PC: en la práctica se prefiere 2PC con un coordinador que no se pueda caer, que es lo siguiente.

## 2PC sobre grupos Raft: el coordinador que no puede caerse

El bloqueo de 2PC viene de que el coordinador y cada participante son **una sola máquina**: si el coordinador se apaga, su registro (la decisión) queda inaccesible. La respuesta de los sistemas modernos es hacer que cada uno de ellos sea una **máquina de estados replicada** ([capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html)): el «registro» de cada participante y del coordinador es el log de un grupo Raft, y cada anotación del protocolo (`PREPARE`, la decisión, `COMMIT`) vale solo cuando una mayoría del grupo la tiene. Así, el estado «preparado» y la decisión **sobreviven a la caída de cualquier nodo**: otro nodo del grupo gana la elección y encuentra el registro. La espera ya no depende de que vuelva una máquina concreta, sino de que haya mayoría: es lo más cerca que se llega de la terminación fuerte. Con un solo nodo por grupo, es el 2PC clásico; con grupos, el coordinador deja de ser un punto único de falla. Es el diseño de Spanner y de los sistemas que lo siguen, y no es lo mismo que el *Paxos Commit* de Gray y Lamport («Consensus on Transaction Commit», 2006): este replica con Paxos solo el **voto de cada participante**, entre $2F+1$ aceptantes para tolerar $F$ fallas, y con $F = 0$ se reduce exactamente a 2PC. Las dos ideas quitan al coordinador como punto único de falla, por caminos distintos.

Así funciona en el almacén versión 5. El coordinador es el líder de la partición B (`n1`), como en Spanner, donde el líder de uno de los grupos participantes hace de coordinador. La app le envía la transferencia. `n1` pide `PREPARE` al líder de A, `n2`. Cada líder toma el cerrojo, replica su `PREPARE` en una mayoría de su grupo (2 de 3) y vota. Cuando A dijo «sí» y B tiene su propio `PREPARE`, `n1` replica la **decisión** en el grupo de B: desde que dos de `n1`, `n5` y `n3` la tienen, es durable. Entonces avisa a `n2`, que replica `COMMIT`, aplica y suelta su cerrojo; B hace lo mismo.

*Diagrama: **2PC sobre grupos Raft en el almacén versión 5.** Tres líneas: la app, `n1` (líder de B y coordinador) y `n2` (líder de A). `n2` replica su `PREPARE` en `n3` y `n5`; `n1` replica el suyo y después la decisión `COMMIT` en `n5` y `n3`. Con la decisión durable, `n1` responde a la app y envía `COMMIT` a `n2`, que lo replica. Si `n1` cae tras la decisión, el grupo B elige otro líder (por ejemplo `n5`, entre 150 y 300 ms), que lee la decisión del log y termina el protocolo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-6))

El laboratorio es el almacén versión 5. Apaga `n1` después del paso 4 (la decisión) y mira cómo B elige a `n5`, que lee la decisión y termina. Luego haz lo mismo con «Una sola (sin réplicas)»: el bloqueo vuelve. Y apaga a la vez `n3` y `n5`: como los dos grupos los comparten, A y B quedan sin mayoría y la transferencia **espera** sin romper nada: es la elección de seguridad sobre disponibilidad del teorema CAP (*consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones; capítulo 7).

> **Laboratorio interactivo: El almacén clave-valor, versión 5: una transferencia entre dos particiones que siempre queda completa o no ocurre**
>
> Con «Tres» réplicas, avanza con «Paso» hasta el final: 254 y 359, suman 613. Reinicia, avanza hasta el paso 4 (la decisión) y apaga a `n1`; en el paso 6 el grupo B elige a `n5`, que lee la decisión del log, y la transferencia termina igual. Prueba también apagar a `n1` tras el paso 2: el nuevo líder decide en el paso 4 con lo que encuentra. Apaga después a `n3` y a `n5` y mira cómo A y B quedan sin mayoría. Pasa a «Una sola (sin réplicas)» y repite: ahora la caída del coordinador sí detiene la transferencia. Con 400 puntos, A vota que no y todo se aborta con 354 y 259.
>
> Simulador del almacén, versión 5. La partición A guarda puntos:2 y tiene a n2, n3 y n5; la partición B guarda puntos:15 y tiene a n1, n5 y n3. El coordinador es el líder de B, como en Spanner. Cada anotación en un registro (PREPARE, DECISIÓN, COMMIT) solo vale cuando una mayoría del grupo la tiene. Si el líder de un grupo cae y queda mayoría, el siguiente nodo vivo gana la elección y sigue con el registro que encuentra; si no queda mayoría, el grupo espera. El tiempo de elección real (150 a 300 ms) no se simula.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-lab-3

Esto cuesta. Cada anotación replicada es una ronda de Raft (aquí, un RTT de 0,5 ms más el disco) y la transacción suma varias en secuencia, así que una transferencia entre dos particiones tarda varias veces más que una dentro de una sola. Por eso se diseñan los datos para que lo que se modifica junto viva junto, y las transacciones entre particiones se reservan para lo que no tiene remedio. Si las dos claves estuvieran en la misma partición, no habría 2PC: bastaría **una** entrada en **un** log. Es lo que hace la operación `txn` de etcd, y la siguiente práctica lo muestra.

### Práctica (en la terminal): Una transacción de varias claves en un solo grupo Raft, con etcd

Vas a bajar el binario oficial de etcd v3.7.4 (no se instala nada más), arrancar un miembro en `localhost` y hacer la transferencia como una transacción de etcd: «si `puntos:2` y `puntos:15` valen lo que leí, cámbialos». Es solo tu equipo. Primero baja y arranca etcd (queda corriendo en esa terminal: déjala abierta). En macOS con procesador Intel cambia `darwin-arm64` por `darwin-amd64`; en Linux con procesador ARM (*Advanced RISC Machines*, la arquitectura de la mayoría de teléfonos y de los Mac recientes), `linux-amd64` por `linux-arm64`.

```
# Windows
Set-Location $HOME\distribuidos
curl.exe -L -o etcd.zip https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-windows-amd64.zip
Expand-Archive etcd.zip -DestinationPath .
.\etcd-v3.7.4-windows-amd64\etcd.exe

# macOS
cd ~/distribuidos
curl -L -o etcd.zip https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-darwin-arm64.zip
unzip etcd.zip
./etcd-v3.7.4-darwin-arm64/etcd

# Linux
cd ~/distribuidos
curl -L -o etcd.tar.gz https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-linux-amd64.tar.gz
tar xzf etcd.tar.gz
./etcd-v3.7.4-linux-amd64/etcd
```

En una **segunda terminal**, entra a la carpeta `distribuidos`, activa el entorno virtual (como en la práctica anterior) e instala `requests`. Guarda este programa como `etcd_txn.py`; usa la pasarela HTTP (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto) y JSON (*JavaScript Object Notation*, notación de objetos de JavaScript) de etcd, así que no necesita ninguna biblioteca de etcd:

```
# Windows
Set-Location $HOME\distribuidos
.venv\Scripts\Activate.ps1
pip install requests

# macOS y Linux
cd ~/distribuidos
source .venv/bin/activate
pip install requests
```

```
import base64

import requests

URL = 'http://127.0.0.1:2379/v3/kv/'

def b(s):
    return base64.b64encode(s.encode()).decode()

def llamar(ruta, cuerpo):
    r = requests.post(URL + ruta, json=cuerpo, timeout=5)
    r.raise_for_status()
    return r.json()

def poner(clave, valor):
    llamar('put', {'key': b(clave), 'value': b(str(valor))})

def leer(clave):
    r = llamar('range', {'key': b(clave)})
    return int(base64.b64decode(r['kvs'][0]['value']))

def transferir(n, visto_2, visto_15):
    """Resta n a puntos:2 y suma n a puntos:15, solo si nadie los cambio desde que se leyeron."""
    cuerpo = {
        'compare': [
            {'key': b('puntos:2'), 'target': 'VALUE', 'result': 'EQUAL', 'value': b(str(visto_2))},
            {'key': b('puntos:15'), 'target': 'VALUE', 'result': 'EQUAL', 'value': b(str(visto_15))},
        ],
        'success': [
            {'request_put': {'key': b('puntos:2'), 'value': b(str(visto_2 - n))}},
            {'request_put': {'key': b('puntos:15'), 'value': b(str(visto_15 + n))}},
        ],
    }
    return llamar('txn', cuerpo).get('succeeded', False)

poner('puntos:2', 354)
poner('puntos:15', 259)
v2, v15 = leer('puntos:2'), leer('puntos:15')
print('leido:', v2, v15)
print('transferencia de 100 con lo leido:', transferir(100, v2, v15))
print('ahora:', leer('puntos:2'), leer('puntos:15'))
print('otra con los valores viejos (alguien cambio las claves):', transferir(100, v2, v15))
print('ahora:', leer('puntos:2'), leer('puntos:15'))
```

```
# Windows
python etcd_txn.py
.\etcd-v3.7.4-windows-amd64\etcdctl.exe get --prefix puntos:

# macOS
python etcd_txn.py
./etcd-v3.7.4-darwin-arm64/etcdctl get --prefix puntos:

# Linux
python etcd_txn.py
./etcd-v3.7.4-linux-amd64/etcdctl get --prefix puntos:
```

**Qué observar:** el programa lee 354 y 259, y la primera transferencia da `True`: los dos valores pasan a 254 y 359 en una sola operación, que etcd anota como **una** entrada de su log de Raft; nadie puede ver una mitad. La segunda transferencia usa los valores viejos y da `False`: la comparación falla, porque las claves ya cambiaron, y no se escribe nada. `etcdctl` confirma 254 en `puntos:2` y 359 en `puntos:15` (los lista en orden de texto, así que `puntos:15` sale primero). Esto es atomicidad **dentro de un grupo**; para dos grupos distintos hace falta el protocolo de esta sección. Cuando termines, detén etcd en la primera terminal con Ctrl+C: es tu clúster. Puedes borrar la carpeta `default.etcd` que dejó junto al ejecutable.

## Spanner: TrueTime y la espera de confirmación

2PC sobre Raft da atomicidad. No da, por sí solo, que las transacciones **parezcan ocurrir en el orden del mundo real**. Supón que la transferencia (T1) termina y, enseguida, la caja de Mirador lee los puntos de Simón (T2) en otra partición. Si cada nodo pone marcas de tiempo (*timestamps*) con su reloj, y los relojes difieren unos milisegundos ([capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)), T2 podría recibir una marca **menor** que la de T1 y leer los puntos de antes de la transferencia, aunque empezó después de que T1 contestó.

**Definición 11.4** (consistencia externa). Un sistema ofrece **consistencia externa** (*external consistency*, también *strict serializability*, serializabilidad estricta) si, cuando una transacción $T_1$ confirma antes de que empiece otra $T_2$ en tiempo real, la marca de tiempo de confirmación de $T_1$ es menor que la de $T_2$, y por tanto cualquier lector ve los efectos de $T_1$ antes que los de $T_2$.

Es la linealizabilidad del [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html), extendida a transacciones. **Spanner**, la base de datos de Google (Corbett y otros, 2012), la logra con **TrueTime**: una interfaz de reloj que **admite su incertidumbre**. En vez de devolver un instante, `TT.now()` devuelve un intervalo `[earliest, latest]` que contiene, con garantía, la hora absoluta del momento de la llamada; `TT.after(t)` es cierto solo si $t$ ya pasó seguro. La incertidumbre $\varepsilon$ es la mitad del ancho del intervalo. Spanner la mantiene baja con relojes de GPS (*Global Positioning System*, posicionamiento por satélites) y relojes atómicos en cada centro de datos; en el artículo de 2012, $\varepsilon$ varía entre 1 y 7 ms (en forma de sierra, entre una sincronización y la siguiente) y vale 4 ms la mayor parte del tiempo.

Con eso, Spanner aplica dos reglas al coordinador de cada transacción:

1. **Inicio:** la marca de confirmación $s$ es al menos `TT.now().latest`, calculado cuando llegó la petición de confirmar.
2. **Espera de confirmación** (*commit wait*): nadie puede ver los datos de la transacción hasta que `TT.after(s)` sea cierto.

**Teorema 11.5** (las dos reglas dan consistencia externa). Si una transacción $T_1$ confirma, en tiempo absoluto, antes de que empiece $T_2$, entonces $s_1 < s_2$.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#c11-externa-spanner).** Sea $t_{abs}(e)$ el tiempo absoluto de un evento. Por la espera de confirmación, $T_1$ no se hace visible antes de que $s_1$ esté en el pasado: $s_1 < t_{abs}(e_1^{confirma})$. Por hipótesis, $T_1$ confirma antes de que empiece $T_2$: $t_{abs}(e_1^{confirma}) < t_{abs}(e_2^{inicio})$. La petición de confirmar de $T_2$ llega al coordinador después de su inicio: $t_{abs}(e_2^{inicio}) \le t_{abs}(e_2^{coordinador})$. Y por la regla de inicio, $s_2$ es al menos el límite superior de un intervalo que contiene $t_{abs}(e_2^{coordinador})$, luego $t_{abs}(e_2^{coordinador}) \le s_2$. Encadenando las cuatro desigualdades, $s_1 < s_2$. $\blacksquare$

∎

La demostración **depende de que el intervalo diga la verdad**: si el reloj se sale de su $\varepsilon$, se rompe. El costo es la espera. El coordinador eligió $s$ en `latest`, es decir, $\varepsilon$ por delante de lo que cree que es la hora, y debe esperar a que `earliest` lo alcance, otros $\varepsilon$: unos **2ε** (el artículo dice que la espera esperada es de al menos $2\bar\varepsilon$ y que suele solaparse con la comunicación de Paxos). Con $\varepsilon$ = 4 ms son 8 ms, y esos milisegundos son tiempo con cerrojos tomados. Cuanto mejores los relojes, menor la espera: es la razón de ser de los relojes atómicos. Sistemas sin ellos, como CockroachDB o YugabyteDB, usan relojes híbridos (capítulo 3) y ceden algo de esa garantía; sus documentaciones dicen cuánto.

*Diagrama: **La espera de confirmación con los valores por defecto del laboratorio.** Incertidumbre de 4 ms, un solo centro de datos (replicación de 1 ms), reloj del nodo de T1 adelantado 4 ms y el de T2 atrasado 4 ms. Arriba, con TrueTime: T1 elige $s_1 = 8$ ms, replica en 1 ms y espera 8 ms antes de contestar; T2 empieza a los 9 ms y recibe $s_2 = 9$ ms, mayor que $s_1$. Abajo, con la hora del sistema y sin espera: $s_1 = 4$ ms, T1 contesta a 1 ms, T2 empieza a 2 ms y recibe $s_2 = -2$ ms, menor que $s_1$: el orden queda al revés.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-7))

> **Laboratorio interactivo: La espera de confirmación de Spanner: cambia la incertidumbre del reloj y mira cuánto tarda cada transacción**
>
> Con los valores iniciales (ε = 4 ms, relojes con error de +4 y −4 ms, un centro de datos) T1 contesta a los 8 ms y el orden se respeta. Cambia a «Hora del sistema, sin espera»: T1 contesta a 1 ms y T2 recibe una marca menor. Vuelve a TrueTime y sube ε a 12 ms: la espera crece a 24 ms. Cambia la replicación a «Norte con Ciudad Ejemplo» (20 ms) y mira cómo la espera de 2ε = 8 ms queda escondida dentro de la replicación. Por último, baja ε a 2 ms sin tocar los errores de reloj de ±4 ms: la garantía se rompe, porque el reloj ya no cabe en su intervalo.
>
> T1 pide confirmar en el instante 0 de tiempo real. Con TrueTime elige s1 = TT.now().latest = reloj + ε y no contesta hasta que TT.after(s1) es cierto, es decir, hasta pasar 2ε; esa espera corre al mismo tiempo que la replicación, así que el costo extra es max(replicación, 2ε) menos la replicación. T2 empieza cuando T1 ya respondió y toma s2 en su propio reloj (con TrueTime, reloj + ε). La garantía exige que el error real de cada reloj no pase de ε: súbelo por encima de ε y mira qué ocurre. Es una simplificación de Spanner, con los nodos de T1 y T2 como únicos relojes.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-lab-2

El simulador usa una simplificación: la latencia es el máximo entre la replicación y $2\varepsilon$. En las mediciones del propio artículo, con una sola réplica, la espera costaba unos 5 ms y Paxos unos 9 ms, y ambos se sumaban en la latencia medida; el solapamiento es la intención del diseño, no siempre un hecho. Brewer discute en «Spanner, TrueTime and the CAP Theorem» (2017) por qué, siendo un sistema que elige consistencia en una partición, en la práctica casi nunca queda indisponible.

## Percolator y las marcas de tiempo; Calvin y el orden determinista

Spanner no es la única salida al coordinador frágil. **Percolator** (Peng y Dabek, Google, 2010) añadió transacciones entre filas a Bigtable, que solo ofrecía atomicidad dentro de **una** fila, con un truco: el estado de la decisión vive **en una fila**. Un servicio centralizado entrega marcas de tiempo crecientes (el *timestamp oracle*). Cada fila tiene columnas `data`, `lock` y `write`. Una transacción escribe primero el dato nuevo y un cerrojo en todas sus filas (*prewrite*); uno de esos cerrojos es el **primario**, y los demás apuntan a él. Luego confirma el primario: en un solo cambio de esa fila borra su cerrojo y escribe el registro `write` con la marca de confirmación. Ese cambio de una fila es el **punto sin retorno**. Los secundarios se limpian después. Si el cliente se cae a medias, quien se tope con un cerrojo mira la fila primaria: si ya tiene registro `write`, confirma el secundario; si no, y el cliente parece muerto, lo revierte. Ya no hay coordinador que pueda bloquear a los demás. Percolator ofrece aislamiento de instantánea (*snapshot isolation*), no serializabilidad, y es el modelo de TiDB sobre TiKV.

**Calvin** (Thomson y otros, 2012) evita el protocolo de confirmación. Una **capa de secuenciación** reúne las transacciones en lotes (épocas de 10 ms), les da un orden global y lo replica; cada partición ejecuta ese orden con cerrojos **deterministas**. Como todas las réplicas ejecutan lo mismo en el mismo orden, llegan al mismo estado sin votar. La condición es conocer de antemano qué claves toca cada transacción; si depende de lo que lea, Calvin lanza antes una consulta de reconocimiento. La capa de secuenciación es, en el fondo, la difusión de orden total del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html).

*Diagrama: **Percolator y Calvin.** A la izquierda, Percolator en tres pasos sobre dos filas: primero el dato nuevo y el cerrojo (`puntos:2` es la primaria, el cerrojo de `puntos:15` apunta a ella); después el commit de la primaria, que borra su cerrojo y escribe el registro de escritura con la marca 9 (el punto sin retorno); por último se limpia el secundario. A la derecha, Calvin: los clientes envían transacciones con sus claves declaradas, una capa de secuenciación las ordena en lotes y replica el orden, y cada partición lo ejecuta de forma determinista, sin votación.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html#11-diagrama-8))

|  | 2PC clásico | 2PC sobre Raft | Spanner | Percolator | Calvin |
|---|---|---|---|---|---|
| Dónde vive la decisión | registro del coordinador | log replicado del coordinador | log replicado (Paxos) | fila primaria | no hay: el orden la implica |
| Si cae el coordinador | bloquea | otro nodo del grupo sigue | otro nodo sigue | otro cliente limpia | el secuenciador está replicado |
| Orden entre transacciones | cerrojos | cerrojos | marcas TrueTime con espera | marcas de un servicio central | orden dado por el secuenciador |
| Garantía | serializable | serializable | consistencia externa | aislamiento de instantánea | serializable |

Las **sagas** (*sagas*), que dividen una operación entre varios servicios en pasos con acciones de compensación, resuelven en otro nivel el mismo problema: están en [Backend y APIs](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

> **En la práctica.** **Dónde viven hoy estas ideas.** Cloud Spanner es el sistema de Google con TrueTime. CockroachDB y TiDB (con TiKV) dividen las tablas en pequeños rangos replicados con Raft y coordinan las transacciones entre rangos con una forma de 2PC cuyo estado vive en registros replicados; TiKV sigue el modelo de Percolator. PostgreSQL ofrece `PREPARE TRANSACTION` para que un coordinador externo (por ejemplo, un servidor de aplicaciones con XA) haga 2PC sobre varias bases. En todos, la práctica es la misma: diseñar los datos para que lo que se cambia junto viva junto, y dejar las transacciones entre particiones para lo indispensable.

## La idea clave

Confirmar un cambio en varias particiones exige **votar primero y decidir después**: en la **confirmación en dos fases**, los participantes prometen (`PREPARADO`, con su cerrojo y su registro en disco) y el coordinador anota la decisión antes de enviarla. Es segura (acuerdo y validez), pero **puede bloquearse**: si el coordinador se cae tras los votos, los preparados no pueden decidir solos. La **confirmación en tres fases** lo evita solo si la red no se parte, por eso casi no se usa. La salida moderna es **replicar la decisión**: si coordinador y participantes son grupos Raft, el estado «preparado» y la decisión sobreviven a las caídas. **Spanner** añade orden en el tiempo real con TrueTime y la **espera de confirmación** (unos $2\varepsilon$); **Percolator** guarda la decisión en una fila; **Calvin** ordena antes de ejecutar y no necesita votar. Si quien decide puede caerse, la decisión misma debe estar replicada.

## Pruébate

### Pruébate

- **¿Por qué un participante que votó «sí» en 2PC no puede abortar por su cuenta si el coordinador deja de contestar?**
  Respuesta: Porque quizá el coordinador ya decidió `COMMIT` y se lo envió a otro participante, que confirmó; si aborta, rompería el acuerdo. Desde su punto de vista, no distingue esa ejecución de una en que otro votó «no».
- **En el almacén, el coordinador recibe los dos «sí» y se cae antes de anotar su decisión. ¿Qué hay en los registros y qué pasa al reiniciar?**
  Respuesta: A y B tienen `PREPARADO`; el coordinador solo tiene `BEGIN`. Al reiniciar no encuentra decisión y aborta: quedan 354 y 259.
- **¿Por qué «preparado» es una zona de duda?**
  Respuesta: Porque el participante ya prometió confirmar si se lo piden, conserva su cerrojo y no puede decidir; solo sabe lo que decida el coordinador, y hasta recibirlo no puede ni confirmar ni abortar.
- **¿En qué falla 3PC aunque evite el bloqueo?**
  Respuesta: Si una partición de red separa a quien está en `precommit` del resto, esa mitad confirma y la otra, que no ve a nadie en `precommit`, aborta: se rompe el acuerdo.
- **Con 2PC sobre grupos Raft, ¿qué pasa si se caen `n3` y `n5` a la vez?**
  Respuesta: A y B pierden su mayoría (cada grupo queda con un solo nodo vivo), así que ninguno puede replicar nada y la transferencia espera; no se pierde ni se inventa ningún punto.
- **Con ε = 4 ms, ¿cuánto espera Spanner para confirmar y por qué?**
  Respuesta: Unos 8 ms (2ε): elige la marca en `latest`, ε por delante de la hora, y debe esperar a que `earliest` la alcance, otros ε.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se sincronizan los relojes de un centro de datos con GPS y con relojes atómicos, y por qué se necesitan los dos?
   Pista: busca «Spanner TrueTime GPS atomic clocks time masters».
2. ¿Qué es la «serializabilidad estricta» y en qué se diferencia de la serializabilidad y de la linealizabilidad?
   Pista: busca «strict serializability vs linearizability vs serializability».
3. ¿Qué hacen las funciones `xa_prepare` y `xa_recover` de XA, y cómo se resuelve una transacción que quedó preparada y huérfana?
   Pista: busca «XA xa_recover heuristic completion in-doubt transaction».
4. ¿Cómo predice Calvin con OLLP (*optimistic lock location prediction*) las claves de una transacción que depende de lo que lee, y qué pasa si la predicción resulta equivocada?
   Pista: busca «Calvin optimistic lock location prediction dependent transactions».
5. ¿Cómo evita CockroachDB la espera de confirmación sin relojes atómicos?
   Pista: busca «CockroachDB hybrid logical clock uncertainty interval».

## Para saber más

### Para saber más

- [Corbett y otros, «Spanner: Google's Globally-Distributed Database» (2012)](https://research.google/pubs/spanner-googles-globally-distributed-database-2/) · el artículo original, con TrueTime y la espera de confirmación, en inglés
- [Gray y Lamport, «Consensus on Transaction Commit» (2006)](https://lamport.azurewebsites.net/video/consensus-on-transaction-commit.pdf) · Paxos Commit: 2PC sin coordinador único, en inglés
- [Peng y Dabek, «Large-scale Incremental Processing Using Distributed Transactions and Notifications» (2010)](https://research.google/pubs/large-scale-incremental-processing-using-distributed-transactions-and-notifications/) · Percolator, en inglés
- [Thomson y otros, «Calvin: Fast Distributed Transactions for Partitioned Database Systems» (2012)](https://cs.brown.edu/courses/csci2270/archives/2012/papers/dtxn/p1-thomson.pdf) · transacciones con orden determinista, en inglés
- [PostgreSQL: PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html) · cómo una base ofrece la fase de preparación, en inglés
