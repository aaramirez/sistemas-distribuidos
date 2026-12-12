---
titulo: "Raft: consenso que se puede entender"
curso: "Sistemas distribuidos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/09-raft.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Raft: consenso que se puede entender

*El capítulo anterior mostró que el consenso se puede resolver, y también que Paxos es difícil de entender y todavía más de implementar. Raft nació para lo contrario: repartir el problema en tres piezas pequeñas (elegir un líder, copiar su log y no contradecirse nunca) y diseñarlas para que una persona pueda tener todo el algoritmo en la cabeza. Aquí se recorre cada pieza con un clúster de cinco nodos que tú puedes apagar y partir, se demuestra por qué es seguro y se usa para construir la versión 4 del almacén de la app de Café Ejemplo, la que sigue funcionando cuando se caen dos servidores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/09-raft.html.

El material de Computación está en proceso de curado: puede tener errores.

## Diseñado para entenderse (Ongaro y Ousterhout, 2014)

En el [capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html) vimos que un grupo de máquinas puede ponerse de acuerdo sobre cada entrada de un log aunque algunas se caigan, y que Paxos lo logra con dos fases y un argumento de seguridad elegante. También vimos el precio: lo que un sistema real necesita (muchas decisiones seguidas, cambios de integrantes, recuperación) quedaba fuera de la descripción original, y cada equipo rellenó esos huecos a su manera.

**Raft** es un algoritmo de consenso para un log replicado que Diego Ongaro y John Ousterhout, de la Universidad de Stanford, presentaron en 2014 en la conferencia USENIX con un título que dice su meta: «En busca de un algoritmo de consenso comprensible» (*In Search of an Understandable Consensus Algorithm*). No prometía más rendimiento ni más tolerancia a fallas que Multi-Paxos: prometía lo mismo, pero que cualquiera pudiera entenderlo y construirlo. En un estudio con 43 estudiantes, 33 respondieron mejor las preguntas de Raft que las de Paxos.

> **Imagínalo así.** Piensa en una junta de cinco vecinos con un libro de actas. La junta tiene **un presidente** por turno: solo él anota acuerdos nuevos, al final del libro, y los demás copian sus páginas. Un acuerdo vale cuando la mayoría ya lo copió. Si el presidente desaparece, eligen otro, y cada elección tiene un número de turno para no confundir al presidente viejo con el nuevo. Eso es Raft.

Los autores lograron la claridad **descomponiendo** el problema en elegir un líder (*leader election*), replicar el log desde el líder (*log replication*) y garantizar la seguridad (*safety*), y **reduciendo los estados posibles**: un líder fuerte (*strong leader*) hace que las entradas viajen solo del líder a los seguidores.

El modelo de sistema es el del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html): los nodos pueden caerse y volver con su disco intacto, la red puede perder, retrasar, duplicar y reordenar mensajes, y **no hay nodos que mientan**. Si un nodo miente, Raft deja de ser correcto, y de eso trata el [capítulo 10](https://aaramirez.github.io/sistemas-distribuidos/10-tolerancia-bizantina.html). Raft cumple siempre la seguridad (nunca se contradice) y la vivacidad (progresa) solo mientras la red se porte bien, la misma salida que Paxos encontró frente a la imposibilidad FLP (de Fischer, Lynch y Paterson, [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html): en una red asincrónica ningún algoritmo asegura a la vez acuerdo y avance). El artículo lo resume como un requisito de tiempos:

$$
\text{tiempo de difusión} \;\ll\; \text{tiempo de espera de elección} \;\ll\; \text{tiempo medio entre fallas}
$$

En el centro de datos del curso (0,5 ms entre nodos) se cumple con holgura.

Cada servidor Raft guarda en disco, antes de contestar cualquier mensaje, tres cosas: su **término actual** (*current term*), **por quién votó** en ese término y su **log**. Es la disciplina del diario de escritura anticipada de [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html): lo prometido debe sobrevivir a una caída. Cada **entrada** (*entry*) del log tiene un índice que empieza en 1, el término en que el líder la creó y una orden para la **máquina de estados** (*state machine*), que en nuestro caso es el almacén: `put stock:3:14 ← 0`. Solo hay tres mensajes: `RequestVote` (pedir un voto), `AppendEntries` (copiar entradas o, vacío, un latido) e `InstallSnapshot` (mandar una instantánea, que se verá más adelante).

## Términos y elección de líder con tiempos de espera al azar

Un **término** (*term*) es un número entero que crece y que Raft usa como reloj lógico, en el espíritu de los relojes de Lamport del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html). Cada término empieza con una elección y, si tiene éxito, tiene exactamente un líder hasta que acaba. Todos los mensajes llevan el término de quien los envía, y de ahí salen dos reglas: si un servidor ve un término mayor que el suyo, lo adopta y vuelve a ser seguidor; si ve uno menor, rechaza el mensaje. Así un líder viejo, que tal vez no sabe que lo reemplazaron, se entera apenas habla con cualquiera.

*Diagrama: **Los tres estados de un servidor Raft.** Todos arrancan como seguidores. Un seguidor al que le vence el tiempo de espera sin haber oído al líder se convierte en candidato; si junta los votos de la mayoría pasa a líder; si le vence otra vez el tiempo, empieza otra elección con un término mayor; si ve un líder legítimo o un término mayor, vuelve a seguidor. Abajo, lo que hace cada rol y la regla del término.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-1))

Un **seguidor** (*follower*) es pasivo: solo responde a líderes y candidatos. El **líder** (*leader*) recibe las escrituras de los clientes y manda un **latido** (*heartbeat*), un `AppendEntries` sin entradas, a todos cada 50 ms. A cada seguidor le corre un **tiempo de espera de elección** (*election timeout*): si vence sin haber oído nada, supone que no hay líder y se postula. Se vuelve **candidato** (*candidate*): suma 1 a su término, se vota a sí mismo, reinicia su reloj y manda `RequestVote` a todos los demás.

Un candidato termina de tres maneras. Gana si reúne votos de la mayoría (tres de cinco): se declara líder y manda un latido a todos. Pierde si recibe un `AppendEntries` de otro líder con un término igual o mayor al suyo: vuelve a seguidor. O no pasa ninguna de las dos y le vence otra vez el tiempo de espera: empieza un término nuevo. Cada servidor vota **a lo sumo una vez por término**, y esa decisión se guarda en disco. Como dos mayorías de cinco siempre comparten un nodo, y ese nodo votó una sola vez, **en un término nunca hay dos líderes**.

*Diagrama: **Una elección de líder, de la caída al nuevo líder.** El líder n1 del término 1 se cae. Los cuatro seguidores tienen su propio tiempo de espera de elección, al azar entre 150 y 300 ms, y el de n3 vence primero. n3 sube al término 2, se vota a sí mismo y pide votos; el mensaje a n1 se pierde. n2, n4 y n5 votan por n3: con cuatro votos de cinco es el líder, y su primer latido reinicia los relojes de los demás.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-2))

La clave es el **azar**. Si todos los tiempos de espera fueran de 150 ms, los cuatro seguidores se postularían al mismo instante, cada uno se votaría a sí mismo y nadie juntaría la mayoría; y al volver a vencer los mismos 150 ms se repetiría para siempre. Un reparto al azar en un rango separa a los candidatos en el tiempo: casi siempre uno llega primero, pide votos antes de que los demás se despierten y gana. A veces dos o tres se despiertan casi juntos y los votos se reparten: es un **voto dividido** (*split vote*), y se resuelve igual, con otro sorteo.

*Diagrama: **Un voto dividido.** En el término 2, tres nodos (n1, n3 y n5) vencen casi a la vez y se vuelven candidatos. n2 vota por n1 y n4 por n3: n1 tiene 2 votos, n3 tiene 2 y n5 tiene 1, y como se necesitan 3, no hay líder. En el término 3, el de n3 vence a los 164 ms, antes que los de n1 (208) y n5 (251): n3 pide votos, recibe al menos tres y gana.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-3))

Los valores de 150 a 300 ms y 50 ms para el latido son los del artículo. Los sistemas reales los ajustan a su red: etcd usa por omisión un latido de 100 ms y un tiempo de espera de elección de 1.000 ms. Mientras no hay líder no se puede escribir, así que el tiempo de espera es el hueco de una caída.

> **Laboratorio interactivo: Un clúster Raft de cinco nodos: apaga el líder, corta enlaces y mira la elección, los términos y el log de cada nodo**
>
> Los cinco nodos arrancan como seguidores en el término 0. Pulsa «Paso» para avanzar hasta el siguiente suceso: con la semilla por defecto, n1 es el primero en vencer y gana el término 1 a los 152,3 ms. Envía una escritura al líder y mira cómo su entrada aparece en los cinco logs y los cuadros se rellenan de azul cuando se confirma. Después apaga al líder: a los pocos cientos de milisegundos otro nodo gana un término más alto. Enciende al viejo líder y mira que vuelve como seguidor. Prueba «Aislar al líder actual» y compara qué término ve cada lado de la partición.
>
> Simulador en JavaScript con reloj simulado: tiempo de espera de elección al azar entre 150 y 300 ms, latido cada 50 ms y mensajes de 0,25 ms (un RTT de 0,5 ms, el del centro de datos del curso). Los nodos arrancan como seguidores en el término 0. Un nodo apagado conserva su término, su voto y su log, y vuelve sin saber hasta dónde se confirmó. Para repetir exactamente lo mismo, «Reiniciar» usa la misma semilla; «Otra semilla» cambia los tiempos al azar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-lab-1

> **Laboratorio interactivo: Cambia el rango de los tiempos de espera de elección y mira cuántas elecciones fallidas hay antes de tener líder**
>
> Cada experimento arranca 500 clústeres de cinco nodos y mide cuánto tarda el primero en tener líder. Con 150–300 ms y mensajes de 0,25 ms, ninguno de los 500 tiene una ronda fallida y el líder tarda 175,8 ms de media. Estrecha el rango a 150–155 con 7,5 ms por mensaje: ahora los 500 tienen rondas fallidas y el promedio sube a 9,6 por arranque. Con 150–150 nadie llega a tener líder. Con 50 ms de retardo aparecen votos divididos aunque el azar sea amplio.
>
> Cada arranque es un clúster nuevo de cinco nodos, todos seguidores en el término 0, con latido de 50 ms; se mide cuánto tarda en aparecer el primer líder. Una ronda fallida es un término en el que hubo candidatos pero ninguno juntó la mayoría. Cada arranque usa una semilla distinta y fija, así que los números salen iguales cada vez. Se cuenta hasta 10 s.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-lab-3

La tabla resume lo que se ve con la semilla por defecto del laboratorio, en 500 arranques de cinco nodos:

| Rango (ms) | Retardo por mensaje | Líder en (media) | Arranques con alguna ronda fallida |
|---|---|---|---|
| 150–300 | 0,25 ms | 175,8 ms | 0 de 500 |
| 150–300 | 50 ms | 321,8 ms | 99 de 500 (19,8 %) |
| 150–200 | 7,5 ms | 177,4 ms | 12 de 500 (2,4 %) |
| 150–155 | 7,5 ms | 1.629,3 ms | 500 de 500 (9,6 rondas fallidas de media) |
| 150–150 | cualquiera | nunca en 10 s | todos |

Sin azar la elección no termina (en el artículo, más de 10 segundos). Allí, 5 ms de azar bastan para una mediana de 287 ms; en nuestro simulador, con 7,5 ms por mensaje, hace falta más rango, y cuanto más lenta la red, más ancho debe ser.

### Práctica (en la terminal): Arranca un clúster etcd de tres miembros, mira el término y el líder, y detén al líder

etcd es el almacén de coordinación basado en Raft que usa, entre otros, Kubernetes. Vas a descargar su binario oficial (versión 3.7.4, sin instalar nada más) y a arrancar tres miembros en tu máquina, con puertos distintos, sin Docker, en una carpeta tuya, `distribuidos`. En macOS con procesador Intel cambia `arm64` por `amd64`, y en Linux con procesador ARM (el de los Raspberry Pi y los servidores Graviton) cambia `amd64` por `arm64`.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force distribuidos | Out-Null
Set-Location distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install requests
curl.exe -L -o etcd.zip https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-windows-amd64.zip
Expand-Archive etcd.zip -DestinationPath .
Rename-Item etcd-v3.7.4-windows-amd64 etcd

# macOS
mkdir -p distribuidos
cd distribuidos
python3 -m venv .venv
source .venv/bin/activate
pip install requests
curl -L -o etcd.zip https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-darwin-arm64.zip
unzip -q etcd.zip
mv etcd-v3.7.4-darwin-arm64 etcd

# Linux
mkdir -p distribuidos
cd distribuidos
python3 -m venv .venv
source .venv/bin/activate
pip install requests
curl -L -o etcd.tar.gz https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-linux-amd64.tar.gz
mkdir etcd
tar xzf etcd.tar.gz -C etcd --strip-components=1
```

Guarda este programa como `cluster.py`. Arranca, detiene y reinicia los tres miembros (`n1`, `n2` y `n3`, con puertos de cliente y de pares 2379/2380, 22379/22380 y 32379/32380) y recuerda el número de cada proceso. Los puertos 2379 y 2380 son los que etcd usa por omisión: si ya tienes un etcd en marcha, chocará; ciérralo antes.

```
import json
import os
import signal
import subprocess
import sys
import time
from pathlib import Path

AQUI = Path(__file__).resolve().parent
EXE = '.exe' if os.name == 'nt' else ''
ETCD = AQUI / 'etcd' / ('etcd' + EXE)
MIEMBROS = {'n1': (2379, 2380), 'n2': (22379, 22380), 'n3': (32379, 32380)}
CLUSTER = ','.join(f'{n}=http://127.0.0.1:{p[1]}' for n, p in MIEMBROS.items())
REGISTRO = AQUI / 'datos' / 'procesos.json'

def leer_registro():
    return json.loads(REGISTRO.read_text()) if REGISTRO.exists() else {}

def es_etcd(proceso):
    """Comprueba que el número guardado sigue siendo un etcd y no otro programa."""
    if os.name == 'nt':
        r = subprocess.run(['tasklist', '/FI', f'PID eq {proceso}', '/FO', 'CSV', '/NH'],
                           capture_output=True, text=True)
    else:
        r = subprocess.run(['ps', '-p', str(proceso), '-o', 'comm='], capture_output=True, text=True)
    return 'etcd' in r.stdout.lower()

def lanzar(nombre, estado):
    cliente, par = MIEMBROS[nombre]
    datos = AQUI / 'datos'
    datos.mkdir(exist_ok=True)
    cmd = [str(ETCD), '--name', nombre, '--data-dir', str(datos / nombre),
           '--listen-client-urls', f'http://127.0.0.1:{cliente}',
           '--advertise-client-urls', f'http://127.0.0.1:{cliente}',
           '--listen-peer-urls', f'http://127.0.0.1:{par}',
           '--initial-advertise-peer-urls', f'http://127.0.0.1:{par}',
           '--initial-cluster', CLUSTER, '--initial-cluster-token', 'cafe-ejemplo',
           '--initial-cluster-state', estado]
    opciones = {'stdout': open(datos / f'{nombre}.log', 'ab'), 'stderr': subprocess.STDOUT,
                'stdin': subprocess.DEVNULL}
    if os.name == 'nt':
        opciones['creationflags'] = 0x00000008 | 0x00000200  # DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP
    else:
        opciones['start_new_session'] = True
    registro = leer_registro()
    registro[nombre] = subprocess.Popen(cmd, **opciones).pid
    REGISTRO.write_text(json.dumps(registro))
    print(f'{nombre} arrancó (proceso {registro[nombre]}, cliente en 127.0.0.1:{cliente})')

def parar(nombre):
    registro = leer_registro()
    proceso = registro.pop(nombre, None)
    if proceso is None:
        print(f'{nombre} no está registrado como en marcha')
        return
    if not es_etcd(proceso):
        print(f'{nombre} ya no estaba en marcha (el proceso {proceso} no es un etcd)')
    else:
        try:
            os.kill(proceso, signal.SIGTERM)
            print(f'{nombre} detenido (proceso {proceso})')
        except OSError:
            print(f'{nombre} ya no estaba en marcha')
    REGISTRO.write_text(json.dumps(registro))

accion = sys.argv[1] if len(sys.argv) > 1 else ''
if accion == 'arrancar':
    REGISTRO.unlink(missing_ok=True)   # un registro viejo podría apuntar a procesos ajenos
    for n in MIEMBROS:
        lanzar(n, 'new')
elif accion == 'parar' and len(sys.argv) > 2 and sys.argv[2] in MIEMBROS:
    parar(sys.argv[2])
elif accion == 'revivir' and len(sys.argv) > 2 and sys.argv[2] in MIEMBROS:
    lanzar(sys.argv[2], 'existing')
elif accion == 'apagar':
    for n in list(leer_registro()):
        parar(n)
else:
    print('uso: cluster.py arrancar | parar n1|n2|n3 | revivir n1|n2|n3 | apagar')
```

Este otro es `estado.py`: le pregunta a cada miembro, con `etcdctl`, si es el líder, en qué término está y hasta qué índice llega su log de Raft.

```
import json
import os
import subprocess
from pathlib import Path

AQUI = Path(__file__).resolve().parent
ETCDCTL = str(AQUI / 'etcd' / ('etcdctl' + ('.exe' if os.name == 'nt' else '')))
PUERTOS = {'n1': 2379, 'n2': 22379, 'n3': 32379}

for nombre, puerto in PUERTOS.items():
    r = subprocess.run([ETCDCTL, f'--endpoints=127.0.0.1:{puerto}', '--command-timeout=2s',
                        'endpoint', 'status', '--write-out=json'],
                       capture_output=True, text=True)
    if r.returncode != 0:
        print(f'{nombre}: no responde')
        continue
    est = json.loads(r.stdout)[0]['Status']
    lider = est['leader'] == est['header']['member_id']
    print(f"{nombre}: {'LÍDER   ' if lider else 'seguidor'} término {est['raftTerm']}, "
          f"índice del log {est['raftIndex']}, aplicado {est['raftAppliedIndex']}")
```

Y este es `cliente.py`, un cliente de verdad: habla con etcd por su puerta web y prueba los tres miembros en orden hasta que uno responde.

```
import base64
import sys

import requests

ENDPOINTS = ['http://127.0.0.1:2379', 'http://127.0.0.1:22379', 'http://127.0.0.1:32379']

def b64(texto):
    return base64.b64encode(texto.encode()).decode()

def llamar(ruta, cuerpo):
    for ep in ENDPOINTS:
        try:
            r = requests.post(f'{ep}/v3/kv/{ruta}', json=cuerpo, timeout=2)
            r.raise_for_status()
            return ep, r.json()
        except requests.RequestException as e:
            print(f'  {ep} no sirvió ({type(e).__name__})')
    raise SystemExit('ningún miembro contestó')

if '--solo' in sys.argv:          # --solo PUERTO: habla únicamente con ese miembro
    i = sys.argv.index('--solo')
    ENDPOINTS = [f'http://127.0.0.1:{sys.argv[i + 1]}']
    del sys.argv[i:i + 2]
orden = sys.argv[1]
clave = sys.argv[2]
if orden == 'put':
    ep, resp = llamar('put', {'key': b64(clave), 'value': b64(sys.argv[3])})
    print(f'put {clave} confirmado por {ep}; revisión {resp["header"]["revision"]}, término {resp["header"]["raft_term"]}')
else:
    # serializable=False (el valor por omisión): lectura linealizable, pasa por el líder
    ep, resp = llamar('range', {'key': b64(clave)})
    kv = resp['kvs'][0]
    print(f'get {clave} = {base64.b64decode(kv["value"]).decode()} (mod_revision {kv["mod_revision"]}) vía {ep}')
```

Con los tres archivos en la carpeta `distribuidos`, arranca el clúster, mira su estado, escribe, lee y detén al líder (cambia `n1` por el miembro que `estado.py` haya mostrado como líder):

```
python cluster.py arrancar
python estado.py
python cliente.py put stock:3:14 1
python cliente.py get stock:3:14
python cluster.py parar n1
python estado.py
python cliente.py put stock:3:14 0
python estado.py
```

Entre `arrancar` y el primer `estado.py` deja pasar unos cuatro segundos para que los miembros se encuentren. Tras detener al líder, repite `estado.py` hasta que aparezca uno nuevo (tarda uno o dos segundos). Para limpiar al terminar:

```
python cluster.py apagar
```

**Qué observar:** que `estado.py` muestra tres miembros con el mismo término (2 al arrancar: el Raft de etcd empieza en el término 1 y la primera elección lo sube) y un solo líder, y que los tres tienen el mismo índice de log. Al detener al líder aparece un `no responde`, otro miembro pasa a líder y el término sube en 1. El índice del log sube además una unidad por elección: es la entrada vacía que el nuevo líder anota al empezar su término, la misma que ves en los logs del laboratorio. La escritura con un miembro caído sigue funcionando, porque quedan dos de tres. El hueco hasta el nuevo líder es mayor que en el laboratorio porque etcd usa por omisión 1.000 ms de tiempo de espera.

## Replicación del log y la regla de confirmación

Con un líder elegido, el resto es mecánico. El cliente envía su orden al líder; si le llega a un seguidor, este contesta quién cree que es el líder y el cliente reintenta. El líder **anota la entrada en su propio log** con su término actual y la manda por `AppendEntries` a todos los seguidores en paralelo. Cuando una **mayoría** de los servidores (él incluido) la ha guardado, el líder la da por **confirmada** (*committed*), la aplica a su máquina de estados, responde al cliente y, en sus siguientes mensajes, avisa a los seguidores hasta qué índice está confirmado para que apliquen lo suyo.

*Diagrama: **Una escritura de principio a fin.** c1 manda `put stock:3:14 ← 0` al líder n1. (1) La petición llega al líder, que (2) anota la entrada en el índice 5, término 2. (3) La copia con `AppendEntries` a los cuatro seguidores; n5 está caído y su mensaje se pierde. (4) Las respuestas de n2 y n3 llegan al líder: con él son tres copias de cinco. (5) El líder confirma, aplica al almacén y responde OK al cliente; la respuesta de n4 llega tarde y no hace falta. (6) En el siguiente latido, los seguidores aprenden que el índice 5 está confirmado y lo aplican.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-4))

Cada `AppendEntries` lleva, además de las entradas nuevas, el índice y el término de la entrada **inmediatamente anterior** en el log del líder. El seguidor solo acepta si su log tiene esa misma entrada en ese índice; si no, contesta que no y el líder retrocede un lugar y reintenta, hasta dar con el punto donde coinciden. Esa comprobación da a Raft su primera garantía: si dos logs tienen una entrada con el mismo índice y el mismo término, tienen la misma orden en él y **todas las entradas anteriores son iguales** (se demuestra por inducción, como en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html): la comprobación del `prev` cuida el paso inductivo).

Hace falta porque los logs pueden quedar distintos. Cuando un líder cae a medias, algunos seguidores tienen entradas que otros no. El nuevo líder no intenta conciliarlas: **su log gana**. Para cada seguidor mantiene un `nextIndex`, el índice de la próxima entrada que le mandará, que arranca justo después de la última del líder y baja de uno en uno mientras el seguidor rechace. Cuando la comprobación pasa, el seguidor **borra** todo lo que tenga después de ese punto y copia el resto. Solo se descartan entradas que no estaban confirmadas, como se verá enseguida.

*Diagrama: **Logs que difieren tras un cambio de líder.** Arriba el log del líder del término 8, con diez entradas; cada cuadro es una entrada y el número es su término. El seguidor a está atrasado y recibe la entrada 10; b y c tienen entradas de más (del término 7 y del 6) que nunca se confirmaron y que se borran; d y e divergieron antes, en el índice 6 y en el 4, y se corrigen retrocediendo hasta el último índice que coincide y copiando desde ahí.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-5))

La **regla de confirmación** tiene dos condiciones: la entrada está copiada en una mayoría, **y es del término actual del líder**. La segunda parece un capricho y es esencial; se explica en la próxima sección. Para que un líder nuevo pueda confirmar lo que heredó de términos anteriores, apenas gana anota una **entrada vacía** (*no-op*) de su propio término: cuando esa se confirma, arrastra consigo todas las anteriores. Por eso en etcd el índice del log sube 1 en cada elección.

Un `put` cuesta una ida y vuelta a la mayoría (0,5 ms en Nube Ejemplo) más el `fsync` (la orden que obliga al sistema a grabar de verdad en el disco) del diario. Con cinco nodos al líder le basta que contesten dos seguidores.

Hay un detalle que Raft deja al diseño del cliente: si el líder confirma la entrada y se cae justo antes de responder, el cliente no sabe si su `put` se aplicó, y reintentarlo puede aplicarlo dos veces. La solución es la del [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html): órdenes idempotentes, o cada cliente numera las suyas para que la máquina de estados descarte las repetidas. Es la [idempotencia](https://aaramirez.github.io/backend/16-idempotencia.html) de Backend.

## Seguridad: la propiedad de coincidencia del log y la de completitud del líder

Con el algoritmo en la mano se puede decir qué promete. El artículo lo resume en cinco propiedades que valen siempre, sin suposiciones de tiempo.

**Definición 9.1** (las cinco garantías de seguridad de Raft)

- **Seguridad de elección** (*election safety*): en un término dado, a lo sumo un líder.
- **El líder solo agrega** (*leader append-only*): un líder nunca borra ni sobrescribe entradas de su propio log; solo agrega al final.
- **Coincidencia de logs** (*log matching*): si dos logs tienen una entrada con el mismo índice y el mismo término, los dos logs son idénticos desde el principio hasta ese índice.
- **Completitud del líder** (*leader completeness*): si una entrada está confirmada en un término, aparece en el log de todos los líderes de términos posteriores.
- **Seguridad de la máquina de estados** (*state machine safety*): si un servidor aplicó una entrada en un índice, ningún otro servidor aplicará una entrada distinta en ese mismo índice.

La seguridad de elección ya la argumentamos: un voto por término y dos mayorías siempre se cruzan. Que el líder solo agrega es evidente en el algoritmo, y la coincidencia de logs sale de la comprobación del `prev`, por inducción. Quedan las dos que importan: la completitud, donde está la idea, y la última, que es lo que le interesa a la aplicación. Para que la completitud valga hacen falta dos reglas más.

**Restricción de la elección.** Un servidor solo vota por un candidato cuyo log sea *al menos tan actual* como el suyo. Se compara la **última entrada** de cada log: gana el término más alto y, si empatan, el log más largo. Así, un candidato al que le falte una entrada confirmada no puede juntar la mayoría, porque entre sus votantes habrá alguien que sí la tiene.

**Confirmar por conteo solo entradas del término propio.** Si un líder nuevo ve que una entrada de un término anterior ya está en una mayoría, no puede darla por confirmada solo por contar copias. La figura, que viene del artículo, muestra por qué.

*Diagrama: **Por qué solo se confirma por conteo una entrada del término actual.** Cinco servidores S1 a S5, el log de cada uno en una fila y el término de cada entrada en cada cuadro. (a) S1 es líder del término 2 y copia su entrada 2 solo a S2. (b) S1 se cae y S5 gana el término 3 y anota la suya. (c) S5 se cae, S1 vuelve, gana el término 4 y copia la entrada 2 a S3: ya está en tres de cinco, pero no se confirma. (d) Si S1 se cae otra vez, S5 puede ganar con los votos de S2, S3 y S4, porque su última entrada tiene un término más alto, y sobrescribe la entrada 2: se perdió algo que estaba en la mayoría. (e) Por eso Raft exige que S1 replique una entrada de su propio término 4: entonces S5 ya no puede ganar y las entradas 2 y 3 se confirman juntas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-6))

Con las dos reglas, la completitud se puede demostrar.

**Teorema 9.2** (completitud del líder). Si una entrada $e$ está confirmada en el término $T$, entonces $e$ está en el log de todo líder de un término $U > T$.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#c9-completitud).** Por contradicción: supongamos que hay un líder de un término posterior a $T$ cuyo log no contiene a $e$, y sea $U$ el menor término con esa propiedad. Sea $L_T$ el líder que confirmó $e$ en el término $T$ y $L_U$ el líder del término $U$.

1. Los líderes solo agregan, así que $e$ ya faltaba en el log de $L_U$ cuando fue elegido.
2. $L_T$ copió $e$ en una mayoría de servidores, y $L_U$ ganó con los votos de otra mayoría. Dos mayorías se cruzan: existe un servidor $V$ que aceptó $e$ de $L_T$ y votó por $L_U$.
3. $V$ aceptó $e$ antes de votar por $L_U$: si hubiera votado antes, su término sería mayor que $T$ y habría rechazado el `AppendEntries` de $L_T$.
4. $V$ aún tenía $e$ al votar: los líderes de los términos entre $T$ y $U$ la contienen (por la minimalidad de $U$), ellos nunca borran, y un seguidor solo borra entradas que contradicen a su líder.
5. $V$ votó por $L_U$, así que el log de $L_U$ es al menos tan actual como el de $V$. Si las últimas entradas de ambos tienen el mismo término, el log de $L_U$ es al menos tan largo y, por la coincidencia de logs, contiene todo lo que tiene $V$, incluida $e$: contradicción. Si no, la última entrada de $L_U$ tiene un término mayor, y es mayor que $T$ porque el último término de $V$ es al menos $T$. La creó un líder anterior a $U$, cuyo log contenía $e$ por la minimalidad de $U$; por la coincidencia de logs, el log de $L_U$ también contiene $e$: contradicción.

No puede existir tal $U$. $\blacksquare$

∎

La última propiedad sale casi sola. Si un servidor aplicó la entrada $e$ en el índice $i$, es porque estaba confirmada; por la completitud, $e$ está en el log de todos los líderes futuros, y como la coincidencia de logs obliga a que el prefijo sea el mismo, ningún líder pondrá otra cosa en el índice $i$; los seguidores copian de los líderes, así que tampoco ellos. Estas propiedades se comprueban con la verificación de modelos de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html).

> **Laboratorio interactivo: Provoca una partición que deje al líder viejo en minoría y comprueba que sus escrituras nunca se confirman**
>
> Pulsa 1: el líder y un seguidor quedan aislados de los otros tres. Avanza 500 ms y pulsa 2: la caja de Mirador, que habla con el líder viejo, vende el último pastel y su escritura queda «pendiente», porque el líder solo tiene dos copias de cinco. Pulsa 3: la mayoría ya eligió un líder nuevo y la app de un teléfono vende el mismo pastel; su escritura se confirma. Pulsa 4 y avanza: el líder viejo ve el término nuevo, se hace seguidor y su entrada se borra; la caja nunca recibió una confirmación. Ahora cambia la regla a «2 de 5» y repite: las dos escrituras reciben confirmación y, al reparar la red, una desaparece.
>
> El clúster arranca, elige líder y confirma una primera escritura (`carrito:15`). Después, en el paso 1 el líder queda aislado junto con el seguidor que le sigue (2 contra 3). Los pasos 2 y 3 venden «el último pastel» desde dos clientes distintos. Mismo simulador que el laboratorio anterior, con 0,25 ms por mensaje, latido de 50 ms y esperas de elección de 150 a 300 ms.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-lab-2

## Instantáneas y compactación del log

Un log que solo crece termina llenando el disco, y un servidor nuevo, o uno que estuvo apagado una semana, tendría que reproducir millones de entradas para ponerse al día. La solución se parece al punto de control de una base de datos: **guardar el estado, no la historia**. Cada servidor toma por su cuenta una **instantánea** (*snapshot*) de su máquina de estados cuando el log creció lo suficiente. En el almacén, es el valor actual de cada clave, no los `put` que lo produjeron.

La instantánea guarda, además del estado, el **último índice incluido** y su término (*last included index* y *term*), que sirven para comprobar el `prev` del primer `AppendEntries` que venga después, y la última configuración del grupo. Con ella en el disco, el servidor descarta las entradas hasta ese índice: es la **compactación** (*log compaction*). Solo se compactan entradas confirmadas y aplicadas, sobre las que todos están de acuerdo, así que no hace falta coordinar: cada servidor decide cuándo.

Si un seguidor va tan atrasado que el líder ya compactó las entradas que le tocaría mandar, el líder usa el tercer mensaje de Raft, **`InstallSnapshot`**, que le envía su instantánea (en trozos) para que reemplace con ella su estado y su log.

El costo es el equilibrio habitual: tomar instantáneas muy seguido gasta disco y procesador; hacerlo poco deja logs largos y recuperaciones lentas. etcd la dispara por cantidad de entradas, con el parámetro `--snapshot-count`.

## Cambios de membresía sin perder la mayoría

Los clústeres no son para siempre: se cambia una máquina, se pasa de tres a cinco nodos, se retira una. Parece bastar con cambiar la lista de servidores en todos, y no basta, porque no cambian a la vez. Imagina un grupo de tres, `{n1, n2, n3}`, al que se agregan `n4` y `n5`. Si `n3`, `n4` y `n5` ya usan la lista nueva de cinco y `n1` y `n2` todavía la vieja de tres, hay **dos mayorías disjuntas** al mismo tiempo: `{n1, n2}` es mayoría de tres y `{n3, n4, n5}` es mayoría de cinco, y pueden elegir dos líderes **en el mismo término**. La seguridad de elección se rompe.

Hay dos soluciones. La del artículo es el **consenso conjunto** (*joint consensus*): el grupo pasa por una configuración intermedia, la vieja y la nueva juntas, en la que cada decisión necesita mayoría de **las dos** listas. Nunca hay dos mayorías disjuntas decidiendo por separado. La de la tesis de Ongaro es más simple: cambiar **un solo servidor a la vez**. Si la lista pasa de $n$ a $n+1$ miembros, cualquier mayoría de la vieja y cualquier mayoría de la nueva se cruzan, porque $\lfloor n/2 \rfloor + 1$ y $\lfloor (n+1)/2 \rfloor + 1$ suman $n + 2$, más que los $n + 1$ servidores que hay en total.

En ambos casos la configuración es una **entrada más del log**: se replica y se confirma como cualquiera, y el servidor la usa apenas la anota. etcd y Consul cambian de uno en uno. etcd agrega los miembros nuevos como **aprendices** (*learners*), que reciben el log pero no votan, y los promueve cuando están al día ([documentación](https://etcd.io/docs/v3.7/learning/design-learner/)).

## Lecturas linealizables: confirmar el liderazgo o usar arriendos

Escribir pasa por el log, pero la mayoría de las operaciones de un almacén son lecturas. Una lectura no necesita agregarse al log, pero tampoco puede tomarse sin cuidado. Si el cliente pregunta `get stock:3:14` a un líder que cree serlo y en realidad está aislado, como el del laboratorio anterior, puede responder 1 cuando el valor ya es 0, y la lectura no sería **linealizable** (el [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html) la definió: como si hubiera una sola copia). Hay cuatro formas de leer.

1. **Como una entrada del log.** Correcta, pero cada lectura cuesta una escritura entera.
2. **Confirmar el liderazgo** (*ReadIndex*, el nombre que usan etcd y otras implementaciones; la describe la tesis de Ongaro). Al recibir la lectura, el líder anota su índice de confirmación actual, manda un latido a los demás y, si una mayoría responde con su mismo término, sabe que sigue siendo el líder. Espera a aplicar hasta ese índice y responde desde su máquina de estados. No toca el log y no depende de ningún reloj. Antes necesita haber confirmado una entrada de su propio término: la entrada vacía del inicio.
3. **Arriendo del liderazgo** (*leader lease*). Cada latido que la mayoría confirma extiende un arriendo durante el cual el líder sabe que nadie puede ganar una elección, porque los seguidores no se postulan antes de su tiempo de espera mínimo. Dentro del arriendo contesta sin mandar mensajes. Es más rápido, pero **supone que los relojes se desvían poco**: si el reloj del líder anda lento, cree tener el arriendo cuando ya venció. Vuelve el problema del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html).
4. **Leer de un seguidor.** Rápido y barato, pero puede devolver un dato viejo, porque ese seguidor puede ir atrasado o estar aislado. En etcd se llama lectura *serializable* y se pide a conciencia.

*Diagrama: **Una lectura linealizable con confirmación del liderazgo.** c1 pide `get stock:3:14` al líder n1 (1). (2) El líder anota su índice de confirmación, 5. (3) Manda un latido a los demás para comprobar que sigue siendo el líder. (4) n2 y n3 contestan con el mismo término que él: una mayoría lo reconoce. (5) Espera a haber aplicado hasta el índice 5 y lee su almacén. (6) Responde `valor: 0` a c1. A la derecha, las tres alternativas: confirmar el liderazgo, el arriendo con reloj y la lectura en un seguidor.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html#09-diagrama-7))

Las lecturas de etcd son linealizables por omisión, por eso el cliente de la práctica no pasa por un seguidor desactualizado. Los *leases* de etcd, base de los cerrojos distribuidos, tienen una trampa clásica: los **tokens de cercado** (*fencing tokens*): un cliente toma el cerrojo con el token 33 y se pausa un buen rato; su arriendo vence; otro cliente toma el cerrojo con el token 34 y escribe; cuando el primero despierta, cree que sigue siendo dueño y escribe con el 33. El almacén debe rechazar esa escritura porque ya vio el 34. El [capítulo 14](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html) vuelve a ello.

## El almacén clave-valor, versión 4: replicado con Raft (etcd y Consul como casos)

En la versión 2 del almacén ([capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html)) las réplicas aceptaban escrituras con quórums y las lecturas podían devolver datos viejos. En la versión 4, los datos de la app de Café Ejemplo vuelven a un solo log, ahora bien hecho: **un grupo Raft de cinco nodos**, `n1` a `n5`, donde todos guardan todo (el carrito `carrito:15`, los puntos `puntos:2` y las existencias `stock:3:14`), un líder recibe todas las escrituras y las lecturas pasan por la confirmación del liderazgo. La máquina de estados es un mapa de claves a valores y cada `put` es una entrada del log.

Lo que se gana se ve en el laboratorio. Con cinco nodos el almacén sigue escribiendo y leyendo aunque se caigan **dos** cualesquiera, porque quedan tres, la mayoría. Si se caen tres, no hay mayoría y el almacén **deja de responder**: no es pérdida de datos sino disponibilidad sacrificada a propósito (la elección del [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html)), y los datos siguen en los nodos caídos, que vuelven con su disco.

| Nodos | Mayoría | Fallas toleradas |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Pasar de 3 a 4 nodos no tolera más fallas, y por eso los grupos Raft suelen ser de 3 o de 5. **Crecer en capacidad se logra particionando**, con un grupo Raft por partición: es la versión 5 del [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html).

La geografía también pesa: con dos nodos en Norte, dos en Ciudad Ejemplo y uno en Sur y el líder en Norte, la mayoría se junta con un nodo de Ciudad Ejemplo (20 ms de ida y vuelta) y cada escritura tarda unos 20 ms más el disco; con el líder en Sur, 30 ms.

**etcd** es el caso más cercano a este almacén: un almacén clave-valor replicado con Raft, pequeño y pensado para guardar la configuración y el estado de otros sistemas; Kubernetes guarda ahí el estado de un clúster. En sus registros se ve el pre-voto (*pre-vote*), una extensión de la tesis de Ongaro. **Consul**, de HashiCorp, usa Raft entre sus servidores para guardar el catálogo de servicios y la configuración, y recomienda tres o cinco servidores en producción.

> **En la práctica.** Cuando un Kubernetes se queda sin mayoría de etcd, el clúster **se congela**: lo que ya corre sigue corriendo, pero nadie puede crear, cambiar ni borrar objetos. Una causa frecuente es un disco lento en un miembro: etcd hace `fsync` en cada escritura, y con un `fsync` de decenas de milisegundos el líder pierde latidos y se disparan elecciones. Por eso se vigilan la latencia del `fsync` y los cambios de líder.

### Práctica (en la terminal): Pierde la mayoría de tu clúster etcd y mira qué le pasa a una escritura que dio error

Sigue en la carpeta `distribuidos` (si apagaste el clúster, arráncalo otra vez con `python cluster.py arrancar` y espera unos segundos). Guarda este programa como `incertidumbre.py`: detecta al líder, detiene a los otros dos miembros, intenta escribir sin mayoría, y revive a uno.

```
import json
import subprocess
import sys
import time
from pathlib import Path

AQUI = Path(__file__).resolve().parent
ETCDCTL = str(AQUI / 'etcd' / ('etcdctl' + ('.exe' if sys.platform == 'win32' else '')))
PUERTOS = {'n1': 2379, 'n2': 22379, 'n3': 32379}

def lider():
    for nombre, puerto in PUERTOS.items():
        r = subprocess.run([ETCDCTL, f'--endpoints=127.0.0.1:{puerto}', '--command-timeout=2s',
                            'endpoint', 'status', '--write-out=json'], capture_output=True, text=True)
        if r.returncode == 0:
            est = json.loads(r.stdout)[0]['Status']
            if est['leader'] == est['header']['member_id']:
                return nombre

def correr(script, *args):
    r = subprocess.run([sys.executable, str(AQUI / script), *args], capture_output=True, text=True, encoding='utf-8')
    print(r.stdout.strip() + (('\n' + r.stderr.strip()) if r.stderr.strip() else ''), flush=True)

jefe = lider()
otros = [n for n in PUERTOS if n != jefe]
print(f'El líder es {jefe}; voy a detener a {otros[0]} y {otros[1]}.')
correr('cliente.py', 'put', 'stock:3:14', '1')
for n in otros:
    correr('cluster.py', 'parar', n)
print('--- Escribo 0 sin mayoría (el cliente se rinde a los 2 s):')
correr('cliente.py', 'put', 'stock:3:14', '0', '--solo', str(PUERTOS[jefe]))
print('--- Leo sin mayoría:')
correr('cliente.py', 'get', 'stock:3:14', '--solo', str(PUERTOS[jefe]))
print(f'--- Reanimo {otros[0]}: ya hay mayoría y espero a que haya líder otra vez')
correr('cluster.py', 'revivir', otros[0])
time.sleep(5)
correr('cliente.py', 'get', 'stock:3:14')
correr('cluster.py', 'revivir', otros[1])
```

```
python incertidumbre.py
python estado.py
python cluster.py apagar
```

**Qué observar:** que con el líder solo, ni la escritura ni la lectura reciben respuesta (el cliente se rinde a los 2 s): el clúster prefiere no contestar a contestar algo que no puede garantizar, porque una lectura linealizable necesita confirmar el liderazgo con una mayoría. Y que, al volver la mayoría, el `get` devuelve **0**: la escritura que le dio error a tu cliente **sí se aplicó**. El líder la anotó en su log aunque no pudo replicarla; sin mayoría no pudo confirmarla, pero tampoco la borró, y al reaparecer la mayoría la confirmó (la revisión del valor es mayor que la del `put` anterior). Un error por tiempo de espera no significa «no se hizo»: es la incertidumbre del [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html). El `estado.py` final muestra además que el término subió, porque hubo elecciones.

## La idea clave

Raft resuelve el consenso sobre un log con **un líder por término**: los seguidores esperan latidos y, si no los oyen durante un tiempo **al azar** (150 a 300 ms, con latidos de 50 ms), alguno se postula con un término mayor y gana con los votos de una mayoría. El líder anota las órdenes en su log, las copia con `AppendEntries` y las **confirma** cuando están en una mayoría y son de su término; los logs de los seguidores se corrigen retrocediendo hasta donde coinciden. La seguridad descansa en que **dos mayorías siempre se cruzan**: la restricción de la elección (solo se vota por un log al menos tan actual) y la regla de confirmar por conteo solo entradas del propio término hacen que toda entrada confirmada esté en el log de todo líder futuro. Las instantáneas acotan el log, los cambios de membresía de uno en uno conservan el cruce de mayorías y las lecturas deben pasar por una confirmación de liderazgo o un arriendo para ser linealizables. Con cinco nodos, el almacén de la app sigue en pie aunque se caigan dos.

## Pruébate

### Pruébate

- **¿Por qué un clúster de cinco nodos con todos los tiempos de espera de elección iguales no llega a tener líder?**
  Respuesta: Porque todos vencen a la vez, se vuelven candidatos en el mismo término y cada uno se vota a sí mismo; nadie junta tres votos, y al volver a vencer el mismo tiempo se repite. El azar separa a los candidatos en el tiempo.
- **Un líder del término 4 ve una entrada del término 2 copiada en tres de cinco servidores. ¿La confirma contando copias?**
  Respuesta: No. Solo cuenta copias de entradas de su propio término; la del término 2 queda confirmada de rebote cuando confirme una entrada del término 4. Si no, un candidato con un log más actual podría sobrescribirla.
- **¿Por qué no se puede pasar de tres a cinco servidores en un solo paso?**
  Respuesta: Porque no todos adoptan la lista nueva a la vez: puede haber una mayoría de la lista vieja y otra de la nueva, disjuntas, eligiendo dos líderes en el mismo término. Se resuelve con consenso conjunto o cambiando un servidor a la vez.
- **Un líder aislado en una partición minoritaria recibe un `put`. ¿Qué le pasa a esa entrada?**
  Respuesta: Se queda en su log sin confirmarse, porque nunca junta una mayoría. Al reparar la red, el líder ve un término mayor, se hace seguidor y su log se corrige: la entrada se borra. Su cliente nunca recibió una confirmación.
- **Un clúster de cinco nodos pierde tres. ¿Se pierden los datos? ¿Responde?**
  Respuesta: Los datos no se pierden: están en los nodos caídos, que volverán con su disco, y en los dos vivos. Pero no responde, ni escrituras ni lecturas linealizables, hasta que haya otra vez una mayoría.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Un servidor que estuvo aislado sube su término con cada tiempo de espera, y al volver su término alto obliga al líder sano a renunciar. ¿Qué es el pre-voto (*pre-vote*) y cómo lo evita?
   Pista: busca «Raft pre-vote Ongaro dissertation»; los registros de etcd dicen «pre-candidate».
2. ¿Qué diferencia hay entre Raft, Viewstamped Replication y Zab, el protocolo de ZooKeeper?
   Pista: busca «Viewstamped Replication Revisited» y «Zab atomic broadcast».
3. ¿Qué hacen CockroachDB o TiKV al usar un grupo Raft por rango de datos, y cómo evitan que miles de grupos manden miles de latidos?
   Pista: busca «multi-raft» y «coalesced heartbeats».
4. ¿Cómo implementa etcd las lecturas serializables y qué relación tienen con ReadIndex?
   Pista: busca «etcd serializable linearizable read ReadIndex».

## Para saber más

### Para saber más

- [In Search of an Understandable Consensus Algorithm (Ongaro y Ousterhout, 2014)](https://raft.github.io/raft.pdf) · el artículo extendido de Raft, en inglés
- [Raft: página oficial y visualización](https://raft.github.io/) · el artículo, implementaciones y una animación interactiva, en inglés
- [Consensus: Bridging Theory and Practice (tesis de Ongaro, 2014)](https://github.com/ongardie/dissertation) · la tesis, con instantáneas, membresía, lecturas y pre-voto, en inglés
- [Documentación de etcd v3.7](https://etcd.io/docs/v3.7/) · el diseño, la afinación y las garantías de la interfaz, en inglés
- [Consul: protocolo de consenso](https://developer.hashicorp.com/consul/docs/concept/consensus) · cómo usa Raft el servicio de HashiCorp, en inglés
