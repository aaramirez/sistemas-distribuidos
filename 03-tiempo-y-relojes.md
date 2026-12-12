---
titulo: "Tiempo y relojes: físicos, de Lamport y vectoriales"
curso: "Sistemas distribuidos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tiempo y relojes: físicos, de Lamport y vectoriales

*La app de Café Ejemplo agrega un Croissant al carrito 15 en un servidor, y diez milisegundos después la caja de Mirador quita el Capuchino en otro. Cada escritura llega a las réplicas con su hora y gana la de hora mayor, que no siempre es la más reciente: el carrito pierde un cambio y nadie recibe un error. Este capítulo explica por qué la hora del sistema no sirve para ordenar lo que pasó, qué sí sirve (la relación «ocurrió antes» de Lamport y los relojes que la capturan, de los lógicos a los vectoriales) y cómo se combinan relojes físicos y lógicos, con los relojes lógicos híbridos (*hybrid logical clocks*, HLC) y el TrueTime de Spanner.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html.

El material de Computación está en proceso de curado: puede tener errores.

## Relojes físicos: deriva, sincronización con el algoritmo de Cristian y NTP (NTP explicado para todos está en Cómo funciona un telco)

En un solo computador, preguntar «¿qué pasó primero?» tiene respuesta: hay un reloj, y los eventos se numeran en el orden en que ese reloj los vio. En un clúster de varias máquinas cada una tiene el suyo, y los relojes de dos máquinas nunca marcan exactamente lo mismo.

> **Imagínalo así.** Imagina cinco cajeros de Café Ejemplo, cada uno con su reloj de pared, que anotan en un papel la hora de cada venta. Por la noche se juntan los papeles para ordenarlos por hora. Si un reloj va tres minutos atrasado, sus ventas aparecerán tres minutos antes de lo que ocurrieron, mezcladas con las de otro cajero de una manera que no corresponde a lo que pasó. Mientras los relojes se pongan en hora cada tanto, el error es pequeño, pero no es cero, y en cuanto una decisión depende de ese orden (¿cuál escritura vale?, ¿venció este permiso?), el error se vuelve un defecto.

Un reloj de computador es un contador que se incrementa con las oscilaciones de un cristal de cuarzo. Dos cristales nunca vibran exactamente a la misma frecuencia, y la frecuencia cambia con la temperatura. A esa diferencia de ritmo se le llama **deriva** (*drift*), y se mide en partes por millón (*parts per million*, ppm): 1 ppm es un microsegundo de error por cada segundo. A la diferencia entre lo que marcan dos relojes en un instante se le llama **desfase** (*skew* u *offset*). El artículo de Spanner (Corbett y otros, 2012) toma como cota conservadora una deriva de 200 microsegundos por segundo, es decir, 200 ppm: $200 \times 10^{-6} \times 86.400\,\text{s} \approx 17{,}3$ segundos por día.

*Diagrama: **La deriva y la sierra de las correcciones.** Eje horizontal: dos minutos; eje vertical: el error de un reloj que deriva 200 µs por segundo. La línea punteada es el reloj que nadie corrige: llega a 24 ms en dos minutos y sigue subiendo en línea recta. La sierra azul es el mismo reloj puesto en hora cada 30 segundos: el error sube hasta 6 ms y vuelve a cero en cada corrección. A la derecha, la cuenta de 200 ppm.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-1))

La solución es **sincronizar** (*clock synchronization*): consultar de vez en cuando a una máquina que tiene una hora mejor y corregir el reloj propio. La dificultad es que la consulta viaja por una red con retrasos que no se conocen. Si le preguntas la hora a un servidor y te contesta «las 10:00:00,000», cuando esa respuesta te llega ya pasó un rato, y no sabes cuánto.

**El algoritmo de Cristian** (*Cristian's algorithm*, Flaviu Cristian, 1989) estima ese rato con lo único que el cliente sí puede medir: su propio tiempo de ida y vuelta (*round-trip time*, RTT). El cliente anota la hora de su reloj al enviar la petición ($T_1$) y al recibir la respuesta ($T_4$), y el servidor responde con su hora $T_s$. Como no sabe cuánto tardó cada tramo, supone que fueron iguales y fija su reloj en

$$
T_s + \frac{T_4 - T_1}{2}.
$$

El error de esa estimación tiene una cota que se puede demostrar sin suposiciones sobre la red, salvo que cada trayecto tarda al menos un mínimo $m$. Sea $\text{RTT} = T_4 - T_1$. La respuesta salió del servidor $v$ segundos antes de llegar, con $m \le v \le \text{RTT} - m$ (la ida tardó al menos $m$ también). La hora real del servidor al llegar la respuesta es $T_s + v$, y la estimada, $T_s + \text{RTT}/2$: el error es $\text{RTT}/2 - v$, y está entre $-(\text{RTT}/2 - m)$ y $+(\text{RTT}/2 - m)$. Con un RTT de 21 ms y un mínimo de 10 ms, el error no pasa de $\pm 0{,}5$ ms. Por eso conviene repetir la consulta varias veces y quedarse con la de menor RTT: es la que tiene la cota más estrecha.

**NTP** (*Network Time Protocol*, protocolo de tiempo de red; versión 4 en el [RFC 5905](https://www.rfc-editor.org/rfc/rfc5905), de 2010) es la forma de hacer eso a escala de Internet. Se apoya en cuatro marcas de tiempo por intercambio (la petición sale y llega, la respuesta sale y llega) en lugar de dos, lo que le permite restar el tiempo que el servidor tardó en procesar:

$$
\theta = \frac{(T_2 - T_1) + (T_3 - T_4)}{2}, \qquad \delta = (T_4 - T_1) - (T_3 - T_2),
$$

donde $\theta$ es el desfase estimado y $\delta$ el retardo de ida y vuelta, con un error posible de $\pm\delta/2$ (el cálculo del diagrama siguiente). Los servidores se organizan en **estratos** (*strata*): el estrato 0 son los relojes de referencia (receptores del sistema de posicionamiento global, *Global Positioning System*, GPS, y relojes atómicos), el 1 son servidores conectados directamente a ellos, el 2 se sincroniza con el 1, y así. NTP combina varias fuentes, descarta las que se contradicen, y corrige el reloj con suavidad: acelera o frena un poco el ritmo si el error es chico, y solo lo salta de golpe si pasa de unos 125 ms. Qué es cada pieza de NTP, y cómo la usa una empresa de telecomunicaciones para sincronizar su red, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html); aquí solo importa cuánta precisión se puede esperar. En la práctica, NTP mantiene la hora en decenas de milisegundos por Internet y cerca de un milisegundo en una red local en buenas condiciones. Con hardware especial hay protocolos más precisos, como el protocolo de tiempo de precisión (*Precision Time Protocol*, PTP, IEEE 1588), que logra microsegundos si los equipos de la red ponen las marcas de tiempo.

*Diagrama: **Cuatro marcas de tiempo, un desfase y un retardo.** El cliente envía la petición cuando su reloj marca $T_1 = 100{,}000$; el servidor la recibe cuando el suyo marca $T_2 = 102{,}010$ y responde un milisegundo después ($T_3 = 102{,}011$); el cliente recibe la respuesta cuando marca $T_4 = 100{,}021$. El servidor va 2 s adelantado, cosa que el cliente no sabe: NTP calcula $\theta = +2{,}000$ s y $\delta = 20$ ms. Abajo a la derecha, Cristian usa solo la hora del servidor y suma la mitad del viaje.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-2))

Dos precauciones que importan para lo que sigue. La primera: la hora de pared (*wall-clock time*, la que dice la fecha y la hora) puede **saltar hacia atrás** cuando NTP la corrige o cuando se agrega un **segundo intercalar** (*leap second*, el segundo que a veces se añade a UTC para que UTC, el tiempo universal coordinado o *Coordinated Universal Time*, siga a la rotación de la Tierra). Por eso medir cuánto tardó algo con la hora de pared es un error clásico: puede salir negativo. Para medir duraciones existe el **reloj monotónico** (*monotonic clock*), que solo avanza (`time.monotonic()` en Python, `CLOCK_MONOTONIC` en Linux), pero no tiene sentido entre máquinas: cada una cuenta desde un origen distinto. La segunda: sincronizar no elimina el desfase, lo acota, y ninguna cota vale si el servicio de sincronización falla.

### Práctica (en la terminal): Mira cómo va tu reloj y estima un desfase con el algoritmo de Cristian

Vas a hacer dos cosas. Primero, preguntarle a tu sistema operativo si su reloj está sincronizado, con qué fuente y con qué error. Segundo, ejecutar un servidor que tiene su reloj 2 s adelantado y un cliente que lo estima con el algoritmo de Cristian, sobre `localhost`: el servidor retrasa cada respuesta de forma aleatoria para imitar una red. Todo corre en tu máquina. Los programas de este curso viven en una carpeta `distribuidos`, con un entorno virtual. **Solo si todavía no la tienes**, créala (si ya existe, entra con `cd distribuidos` y activa el entorno):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force distribuidos | Out-Null
Set-Location distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p distribuidos
cd distribuidos
python3 -m venv .venv
source .venv/bin/activate
```

Estos comandos solo leen el estado de la sincronización (los que consultan un servidor público de hora lo hacen como cualquier computador, y ninguno cambia tu reloj):

```
# Windows (PowerShell)
w32tm /query /status
w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly

# macOS
sntp time.apple.com

# Linux
chronyc tracking
timedatectl
```

Guarda este programa como `cristian.py`. El «reloj del servidor» es el contador de alta resolución de Python más 2 s; el cliente no lo sabe y lo estima.

```
import multiprocessing as mp
import random
import socket
import time

DESFASE = 2.0      # el reloj del servidor va 2 s adelantado (el cliente no lo sabe)
PUERTO = 50123

def reloj_servidor():
    return time.perf_counter() + DESFASE

def servidor(listo):
    azar = random.Random(7)
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    s.bind(('127.0.0.1', PUERTO))
    listo.set()
    while True:
        _, origen = s.recvfrom(64)
        time.sleep(azar.uniform(0.005, 0.015))   # lo que tardó en llegar la petición
        marca = reloj_servidor()                 # el servidor lee su reloj
        time.sleep(azar.uniform(0.005, 0.015))   # lo que tardará en volver la respuesta
        s.sendto(repr(marca).encode(), origen)

if __name__ == '__main__':
    listo = mp.Event()
    p = mp.Process(target=servidor, args=(listo,), daemon=True)
    p.start()
    listo.wait()
    c = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    rondas = []
    for i in range(1, 9):
        t1 = time.perf_counter()                 # reloj del cliente al enviar
        c.sendto(b'hora?', ('127.0.0.1', PUERTO))
        datos, _ = c.recvfrom(64)
        t4 = time.perf_counter()                 # reloj del cliente al recibir
        rtt = t4 - t1
        desfase = float(datos.decode()) + rtt / 2 - t4    # Cristian: hora del servidor ahora, menos la mía
        error = desfase - DESFASE
        rondas.append((rtt, desfase))
        print(f'ronda {i}: RTT {rtt*1000:5.1f} ms   desfase estimado {desfase:+.4f} s   error real {error*1000:+5.1f} ms   cota +/-{rtt*500:.1f} ms')
    rtt, desfase = min(rondas)
    print(f'mejor ronda (RTT mínimo, {rtt*1000:.1f} ms): desfase {desfase:+.4f} s')
    p.terminate()
```

```
# Windows (PowerShell)
python cristian.py

# macOS y Linux
python3 cristian.py
```

**Qué observar:** en el primer bloque, la fuente de hora de tu sistema (en Windows, el «Origen» (*Source*) y la «Capa» (*Stratum*), que es el estrato de NTP; en Linux, `System time` y `Reference ID` de `chronyc`, o `System clock synchronized: yes` de `timedatectl`) y el desfase que mide contra un servidor público, que en una conexión normal es de unos pocos a unas decenas de milisegundos. En `cristian.py`, que cada ronda estima un desfase cercano a +2,0000 s y que el «error real» (que el cliente no conoce) queda siempre dentro de la cota de más o menos la mitad del RTT: los errores vienen de que la ida y la vuelta no duraron lo mismo, y la ronda de RTT más bajo tiene la cota más estrecha.

## Por qué «el último que escribe gana» con la hora del sistema pierde datos

La consecuencia práctica más frecuente de los relojes desfasados está en un patrón muy común: **el último que escribe gana** (*last write wins*, LWW). Cuando dos réplicas reciben escrituras distintas para la misma clave, cada escritura lleva la hora en que se hizo y gana la de hora mayor. Es sencillo y converge: todas las réplicas eligen lo mismo. Cassandra lo hace así (su documentación dice que cada modificación lleva una marca de tiempo del reloj del cliente o, si no la trae, del coordinador, y que su corrección depende de esos relojes), y por eso aconseja tener NTP funcionando.

El problema se ve con el carrito del cliente 15, `carrito:15`, cuyo valor inicial es `{3: 1}`: un Capuchino (producto 3). El reloj de `n2` va **50 ms atrasado** respecto del de `n1`. En el tiempo real 0, la app agrega un Croissant (producto 13) en `n1`: el carrito pasa a `{3: 1, 13: 1}`, con la marca 1000 que le da el reloj de `n1`. Diez milisegundos después, la caja de Mirador quita el Capuchino en `n2`: el carrito pasa a `{}`, pero como el reloj de `n2` va atrasado, su marca es $1010 - 50 = 960$. Al replicarse, cada réplica compara las marcas, y la mayor es 1000: gana la escritura de `n1`, que ocurrió **antes**. Las dos réplicas quedan con el Capuchino y el Croissant, y el cambio de la caja se perdió sin ningún error.

*Diagrama: **«El último que escribe gana» con relojes desfasados.** En el tiempo real 0, la app escribe en `n1` el carrito con el Croissant (marca 1000); 10 ms después, la caja lo deja sin Capuchino en `n2` (marca 960, porque su reloj va 50 ms atrasado). Al replicarse en los dos sentidos, `n1` descarta la versión de `n2` (960 < 1000) y `n2` acepta la de `n1` (1000 > 960): el cambio de la caja se pierde. A la derecha, lo que verían relojes vectoriales: `[1,0,0]` y `[0,1,0]` son concurrentes y se conservan las dos versiones.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-3))

Lo grave es que no hay manera de notarlo. Ninguna escritura falló ni dio un aviso, las réplicas coinciden entre sí y el cliente solo ve, más tarde, un carrito que no es el suyo. Y no hace falta un desfase de 50 ms: basta que los dos escritores estén más cerca en el tiempo de lo que el reloj puede resolver. Se suman dos problemas más: dos escrituras con la misma marca (el desempate suele ser arbitrario) y un reloj que salta hacia atrás (la escritura nueva queda con una marca menor y pierde). Los arriendos (*leases*, permisos con vencimiento) que vencen según el reloj local ([capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html) y [capítulo 14](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html)) son otra trampa del mismo origen.

Hay tres salidas. Se puede **no usar la hora**, y detectar que las dos escrituras son concurrentes (lo que hacen los relojes vectoriales de este capítulo) para conservar las dos versiones y unirlas con una regla que entienda el dato (el [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html) y el [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html) lo desarrollan). Se puede **ordenar con un único líder** que numera las escrituras, que es lo que hace el consenso (capítulos [8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html) y [9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)). O se puede **seguir usando la hora, pero acotando su error**, como hacen los relojes lógicos híbridos (*hybrid logical clocks*, HLC) y TrueTime al final de este capítulo.

### Práctica (en la terminal): Provoca el «el último gana» con dos réplicas y un reloj atrasado

Vas a reproducir el carrito de arriba con dos procesos que son las réplicas `n1` y `n2`, y a ver cómo se pierde el cambio de la caja. Usa el mismo entorno de la práctica anterior (carpeta `distribuidos`). Para que corra igual en los tres sistemas, el «reloj» de cada réplica es el contador de alta resolución de Python más un sesgo; el de `n2` va 50 ms atrasado. Guarda este programa como `ultimo_gana.py`.

```
import multiprocessing as mp
import time

SESGO_MS = {'n1': 0.0, 'n2': -50.0}      # el reloj de n2 va 50 ms atrasado

def replica(nombre, canal):
    """Una réplica de carrito:15: guarda (marca, valor) y se queda con la marca mayor."""
    marca, valor = 0.0, {3: 1}            # estado inicial: un Capuchino
    t0 = 0
    canal.send('listo')
    while True:
        msg = canal.recv()
        if msg[0] == 'inicio':            # el cero del tiempo, para que las marcas sean legibles
            t0 = msg[1]
        elif msg[0] == 'put':             # escritura de un cliente: la marca es la hora de ESTA máquina
            ahora = (time.perf_counter_ns() - t0) / 1e6 + 1000.0 + SESGO_MS[nombre]
            marca, valor = ahora, msg[1]
            canal.send((marca, valor))
        elif msg[0] == 'mezclar':         # replicación: gana la marca mayor
            if msg[1][0] > marca:
                marca, valor = msg[1]
            canal.send((marca, valor))
        elif msg[0] == 'fin':
            return

if __name__ == '__main__':
    pipes = {}
    for n in ('n1', 'n2'):
        yo, otro = mp.Pipe()
        pipes[n] = yo
        mp.Process(target=replica, args=(n, otro), daemon=True).start()
    for n in pipes:
        pipes[n].recv()                              # esperar a que las dos réplicas estén listas
    t0 = time.perf_counter_ns()
    for n in pipes:
        pipes[n].send(('inicio', t0))
    pipes['n1'].send(('put', {3: 1, 13: 1}))        # la app agrega un Croissant en n1
    m1 = pipes['n1'].recv()
    time.sleep(0.010)                                # 10 ms después...
    pipes['n2'].send(('put', {}))                    # ...la caja quita el Capuchino en n2
    m2 = pipes['n2'].recv()
    print(f'n1 escribió {m1[1]} con marca {m1[0]:.1f} ms')
    print(f'n2 escribió {m2[1]} con marca {m2[0]:.1f} ms  (10 ms después, pero con el reloj atrasado)')
    pipes['n1'].send(('mezclar', m2))                # replicación en los dos sentidos
    pipes['n2'].send(('mezclar', m1))
    print('tras replicar, n1 tiene', pipes['n1'].recv()[1])
    print('tras replicar, n2 tiene', pipes['n2'].recv()[1])
    print('el cambio de la caja se perdió sin ningún error')
    v1, v2 = [1, 0, 0], [0, 1, 0]                    # relojes vectoriales [n1, n2, n3]
    ordenados = all(a <= b for a, b in zip(v1, v2)) or all(b <= a for a, b in zip(v1, v2))
    print('vectores', v1, 'y', v2, '->', 'ordenados' if ordenados else 'concurrentes: se conservan las dos versiones')
    for n in pipes:
        pipes[n].send(('fin',))
```

```
# Windows (PowerShell)
python ultimo_gana.py

# macOS y Linux
python3 ultimo_gana.py
```

**Qué observar:** que la marca de `n1` es cercana a 1000 y la de `n2` a 961, aunque la escritura de `n2` ocurrió 10 ms después; que tras replicar las dos réplicas dicen `{3: 1, 13: 1}` (el Capuchino sigue en el carrito) sin ningún error, y que los vectores `[1, 0, 0]` y `[0, 1, 0]` sí delatan que las escrituras eran concurrentes. Cambia `-50.0` por `0.0` y vuelve a correr: sin desfase gana la caja, y el resultado correcto aparece por casualidad.

## La relación «ocurrió antes» de Lamport (1978)

Si la hora no ordena los eventos, ¿qué los ordena? Leslie Lamport lo contestó en 1978 con un artículo, «Time, Clocks, and the Ordering of Events in a Distributed System», que es uno de los más citados de la computación. Su idea es que, sin reloj común, la única forma en que un evento puede **influir** en otro es que viaje información de uno a otro, y eso solo ocurre de dos maneras: porque son del mismo proceso, o porque entre ellos hay un mensaje.

> **Imagínalo así.** Piensa en dos personas que se escriben cartas entre ciudades. Si Ana escribe una carta y Benito la lee y después contesta, es seguro que la lectura de Benito ocurrió después de la escritura de Ana, aunque ningún reloj lo diga. Pero si Ana escribe en Norte y Carla escribe en Sur sin que ninguna carta las conecte, no tiene sentido preguntar cuál escribió primero: ninguna pudo saber de la otra. Lamport lo toma de la relatividad: en la física, dos sucesos que ninguna señal puede unir no tienen un orden absoluto, y él se queda con el orden que las señales (aquí, los mensajes) permiten afirmar.

Un sistema se modela así: un conjunto de procesos, cada uno con una secuencia de eventos (un paso local, el envío de un mensaje o la recepción de uno), y mensajes que se envían en un evento y se reciben en otro.

**Definición 3.1** (ocurrió antes). La relación **ocurrió antes** (*happened-before*), escrita $a \to b$, es la menor relación entre eventos que cumple: 1. si $a$ y $b$ son eventos del mismo proceso y $a$ ocurre antes que $b$ en ese proceso, entonces $a \to b$; 2. si $a$ es el envío de un mensaje y $b$ es la recepción de ese mismo mensaje, entonces $a \to b$; 3. si $a \to b$ y $b \to c$, entonces $a \to c$.

Dos eventos $a$ y $b$ son **concurrentes** (*concurrent*), escrito $a \parallel b$, si ni $a \to b$ ni $b \to a$.

La relación es un **orden parcial estricto** (*strict partial order*): es transitiva y no tiene ciclos. «Parcial» quiere decir que hay pares sin orden, los concurrentes; los órdenes parciales se estudian en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html). Que $a \to b$ no significa que $a$ **causó** a $b$, sino que pudo haberlo hecho: hay un camino por el que la información de $a$ pudo llegar a $b$. Que $a \parallel b$ significa que ninguno pudo afectar al otro, no que «pasaron al mismo tiempo». Solo cuentan los mensajes del sistema: si dos usuarios se avisan por teléfono, la relación no lo ve.

El diagrama siguiente, que acompaña el resto del capítulo, es una escena de tres procesos con diez eventos y tres mensajes: `n1` hace $a$, envía $m_1$ en $b$ y más tarde hace $i$ y recibe $m_3$ en $j$; `n2` hace $c$, recibe $m_1$ en $d$ y envía $m_2$ en $e$; `n3` hace $f$, recibe $m_2$ en $g$ y envía $m_3$ en $h$. Algunas relaciones: $a \to b$ (mismo proceso), $b \to d$ (mensaje $m_1$), $b \to g$ (por transitividad) y $b \to j$. En cambio $a \parallel c$ e $i \parallel e$, aunque en el dibujo $i$ queda a la derecha de $e$.

## Relojes de Lamport: un orden total consistente con la causalidad

Lamport no se detuvo en la teoría: dio una forma barata de numerar los eventos para que los números respeten la relación $\to$. Cada proceso lleva un contador entero, su **reloj lógico** (*logical clock*, hoy **reloj de Lamport**, *Lamport clock*), y lo actualiza con dos reglas:

- **Evento local o envío:** antes de cada evento, el proceso hace $L \leftarrow L + 1$. Si el evento es un envío, el mensaje lleva el valor de $L$.
- **Recepción:** el proceso hace $L \leftarrow \max(L, L_m) + 1$, donde $L_m$ es el valor que traía el mensaje.

*Diagrama: **Relojes de Lamport en la escena de tres procesos.** Debajo de cada evento, su reloj. `n1`: $a = 1$, $b = 2$ (envía $m_1$), $i = 3$, $j = 7$ (recibe $m_3$, que traía 6: $\max(3, 6) + 1$). `n2`: $c = 1$, $d = 3$ (recibe $m_1$ con 2: $\max(1, 2) + 1$), $e = 4$. `n3`: $f = 1$, $g = 5$, $h = 6$. En rojo, $i$ (3) y $e$ (4): son concurrentes, pero el reloj de Lamport los pone en orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-4))

La propiedad que importa es que los números nunca contradicen la causalidad.

**Teorema 3.2** (condición del reloj de Lamport). Si $a \to b$, entonces $L(a) < L(b)$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#c3-condicion).** La relación $\to$ está generada por las reglas 1 y 2 de la definición y por la transitividad, así que basta con comprobar los dos casos básicos. Si $a$ y $b$ son del mismo proceso y $a$ precede a $b$, entre ambos hubo al menos un incremento y el reloj nunca baja: $L(a) < L(b)$. Si $a$ es el envío de un mensaje con valor $L_m = L(a)$ y $b$ su recepción, $L(b) = \max(L, L_m) + 1 > L(a)$. Si $a \to b$ por transitividad, la cadena $a = e_0 \to \dots \to e_k = b$ de pasos básicos da $L(e_0) < \dots < L(e_k)$. $\blacksquare$

∎

El recíproco **es falso**: $L(a) < L(b)$ no implica $a \to b$. En el diagrama, $L(i) = 3 < L(e) = 4$, pero $i$ y $e$ son concurrentes. El motivo es que un reloj de Lamport solo recuerda un número, y de un número no se puede recuperar qué eventos lo precedieron.

Aun así, es suficiente para algo valioso: **un orden total** (*total order*). Si se ordenan los eventos por $(L, \text{identificador del proceso})$, comparando primero el reloj y desempatando con el número del proceso, se obtiene una forma de poner a todos los eventos en una sola fila que es consistente con $\to$ (si $a \to b$, $a$ queda antes). No es «lo que pasó», porque los concurrentes se ordenan arbitrariamente, pero todos los procesos que usen la misma regla están de acuerdo. Lamport usó esto en el mismo artículo para la exclusión mutua distribuida (*distributed mutual exclusion*: que un solo proceso a la vez use un recurso), y es el origen de las difusiones de orden total del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html). Costo: un entero por proceso y un entero por mensaje.

> **Laboratorio interactivo: Un diagrama espacio-tiempo con tres procesos: agrega eventos y mensajes y mira los relojes de Lamport y vectoriales de cada uno**
>
> Empieza con el ejemplo del diagrama: tres procesos y tres mensajes. Elige «Solo Lamport» y comprueba los números de la figura. Después pulsa «Empezar de cero» y arma tu escena: agrega un evento local en `n1`, envía un mensaje de `n1` a `n2` y entrégalo; fíjate en que la recepción toma el máximo y suma uno. Envía dos mensajes seguidos y entrégalos en el orden contrario al de envío. Cambia a «Solo vectorial» y mira cómo el mismo conjunto de eventos tiene números que dicen más.
>
> Cada punto es un evento; el tiempo avanza hacia la derecha en el orden en que los agregas. Un mensaje se envía en un evento y se recibe en otro, cuando tú lo entregas: entrega los mensajes en otro orden y mira cómo cambian los relojes del receptor. Los números de arriba son el reloj de Lamport (`L`) y el vector, con el orden `[n1, n2, n3]`.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-lab-1

## Relojes vectoriales: detectar la concurrencia, con la demostración de que caracterizan la causalidad

Si lo que queremos es saber si $a \to b$ o $a \parallel b$, un solo número no alcanza. La solución, propuesta de forma independiente por Colin Fidge y por Friedemann Mattern en 1988, es que cada proceso lleve **un contador por proceso**: un **reloj vectorial** (*vector clock*), un vector $V$ de $n$ enteros, uno por cada proceso del sistema, con el orden $[n_1, n_2, n_3]$. El componente $V[j]$ de un proceso $i$ es lo que $i$ sabe de cuántos eventos ha hecho $j$. Las reglas:

- **Cada evento del proceso $i$** (local, envío o recepción): primero, si es una recepción, $V \leftarrow$ el máximo, componente por componente, de $V$ y del vector $V_m$ del mensaje; después, $V[i] \leftarrow V[i] + 1$. Los envíos llevan una copia de $V$.

Los vectores se comparan componente por componente: $V \le W$ si $V[k] \le W[k]$ para todo $k$, y $V < W$ si $V \le W$ y $V \ne W$. Un vector es menor que otro cuando el segundo ya sabe todo lo que sabía el primero y algo más.

*Diagrama: **Relojes vectoriales en la misma escena.** Cada evento lleva su vector con el orden `[n1, n2, n3]`: $a = [1,0,0]$, $b = [2,0,0]$, $c = [0,1,0]$, $d = [2,2,0]$ (recibe $m_1$: máximo de $[0,1,0]$ y $[2,0,0]$, y luego suma uno al componente de `n2`), $e = [2,3,0]$, $f = [0,0,1]$, $g = [2,3,2]$, $h = [2,3,3]$, $i = [3,0,0]$ y $j = [4,3,3]$. En rojo, $a$ y $c$: ninguno de sus vectores es menor que el otro, son concurrentes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-5))

Lo que da valor al reloj vectorial es el teorema siguiente: los vectores no solo respetan la causalidad, **la caracterizan** de forma exacta. Para demostrarlo hace falta un lema que dice qué cuenta cada componente. Para un evento $e$, llamemos **pasado** de $e$, $P(e)$, al conjunto formado por $e$ y por todos los eventos $x$ con $x \to e$.

**Lema 3.3** (qué cuenta un vector). Para todo evento $e$ y todo proceso $j$, $V(e)[j]$ es el número de eventos del proceso $j$ que pertenecen a $P(e)$. Además, esos eventos son los primeros $V(e)[j]$ eventos de $j$.

**Demostración · [Lema 3.3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#c3-lema-vector).** Primero, la segunda afirmación: si un evento $x$ de $j$ está en $P(e)$ y $x'$ es un evento anterior de $j$, entonces $x' \to x \to e$, así que $x'$ también está en $P(e)$; luego los eventos de $j$ en $P(e)$ forman un prefijo de su secuencia, y hay que probar que su tamaño es $V(e)[j]$. Se demuestra por inducción sobre los eventos, en un orden compatible con $\to$. Sea $e$ un evento del proceso $i$ y $e'$ el evento anterior de $i$ (o ninguno, y entonces los vectores previos son ceros). *Evento local o envío:* $P(e) = P(e') \cup \{e\}$ y el vector de $e$ es el de $e'$ con el componente $i$ aumentado en uno, que cuenta ahora a $e$. *Recepción de un mensaje enviado en $s$:* $P(e) = P(e') \cup P(s) \cup \{e\}$. Para $j \ne i$, los eventos de $j$ en $P(e')$ y en $P(s)$ son dos prefijos de la misma secuencia, así que su unión tiene el tamaño del mayor, $\max(V(e')[j], V(s)[j])$, justo lo que calcula la regla. Para $j = i$, todo evento de $i$ en $P(s)$ precede a $e$ y ya está en $P(e')$; el tamaño es $V(e')[i]$, y la regla suma uno por $e$. $\blacksquare$

∎

**Teorema 3.4** (los relojes vectoriales caracterizan la causalidad). Para dos eventos distintos $a$ y $b$: $a \to b$ si y solo si $V(a) < V(b)$. En consecuencia, $a \parallel b$ si y solo si no se cumple ni $V(a) < V(b)$ ni $V(b) < V(a)$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#c3-vectoriales).** ($\Rightarrow$) Si $a \to b$, todo lo que precede a $a$ precede a $b$: $P(a) \subseteq P(b)$. Por el lema, cada componente de $V(a)$ es menor o igual que el de $V(b)$, así que $V(a) \le V(b)$. Además $b \in P(b)$ pero $b \notin P(a)$ (si $b \to a$ y $a \to b$ habría un ciclo), y $b$ es un evento de su proceso $j$, así que $V(b)[j] > V(a)[j]$ y los vectores son distintos: $V(a) < V(b)$. ($\Leftarrow$) Sea $i$ el proceso de $a$ y $k = V(a)[i]$; por el lema, $a$ es el evento número $k$ de $i$ (el último de su pasado en $i$). Si $V(a) < V(b)$, entonces $V(b)[i] \ge k$, y por el lema los primeros $k$ eventos de $i$ están en $P(b)$; entre ellos está $a$. Como $a \ne b$, $a \in P(b)$ significa $a \to b$. La segunda afirmación es la negación de las dos implicaciones. $\blacksquare$

∎

Un resultado así permite **comparar con una mirada**: $[2,0,0] < [2,2,0]$ dice que $b \to d$, y $[1,0,0]$ frente a $[0,1,0]$ dice que $a \parallel c$. En el carrito, `n1` y `n2` marcarían las escrituras con `[1, 0, 0]` y `[0, 1, 0]`, y el sistema sabría que son concurrentes y no descartaría ninguna: las guarda como **versiones hermanas** (*siblings*) y deja que la aplicación decida (resolverlas es el tema del [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html), y garantizar que se junten bien sin coordinación, el del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html)). Así lo hizo Dynamo (DeCandia y otros, 2007), el almacén de Amazon que inspiró a Cassandra y a Riak: cada versión lleva un vector de pares (nodo, contador); si un vector es menor o igual que otro, el primero es antecesor y se puede olvidar, y si no, hay conflicto y se devuelven las dos versiones al cliente.

El costo es el tamaño: un vector tiene un entero por proceso y viaja en cada mensaje. Con tres o cinco nodos no pesa; con un contador por cada cliente de una app con millones de usuarios, sí. Dynamo lo acota guardando solo los nodos que coordinan escrituras y, si el vector pasa de un umbral (el artículo habla de diez pares), descartando el par más viejo, a costa de precisión. Los sistemas modernos usan **vectores de versión** (*version vectors*), con un contador por **réplica** y no por cliente. Y hay quien renuncia a la causalidad exacta y usa relojes más compactos, como los de la siguiente sección.

> **Laboratorio interactivo: Escoge dos eventos y deja que el laboratorio diga, con los vectores, si uno ocurrió antes que el otro o si son concurrentes**
>
> Empieza con $a$ y $c$: son concurrentes, y la tabla muestra por qué (cada uno gana en un componente). Elige después $b$ y $d$ y mira cómo cambia el veredicto y cómo se colorea el pasado de los dos. Con «Otro par concurrente» recorres los 13 pares concurrentes de la escena; fíjate en cuántos tienen relojes de Lamport distintos, es decir, pares que Lamport ordena aunque no tengan relación.
>
> La escena es la misma de siempre: tres procesos y tres mensajes. El pasado de un evento son todos los eventos que lo preceden por una cadena de mensajes y pasos locales; el laboratorio lo calcula solo con los vectores (los eventos cuyo vector es menor que el suyo).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-lab-2

### Práctica (en la terminal): Calcula relojes de Lamport y vectoriales con tres procesos de verdad

Vas a correr la escena del capítulo con tres procesos del sistema operativo (uno por nodo), que se mandan mensajes por tuberías (*pipes*) y mantienen su reloj de Lamport y su reloj vectorial con las reglas de arriba. El resultado debe coincidir con el diagrama y con el laboratorio. Cada proceso espera, con una recepción bloqueante, el mensaje de un proceso concreto, así que los números salen iguales en cada corrida aunque los procesos corran en paralelo. Usa el mismo entorno de las prácticas anteriores y guarda el programa como `relojes.py`.

```
import itertools
import multiprocessing as mp

NOMBRES = ['n1', 'n2', 'n3']
# Cada paso: (tipo, [otro proceso], nombre del evento). Es la escena del capítulo.
PROGRAMA = {
    'n1': [('local', 'a'), ('enviar', 'n2', 'b'), ('local', 'i'), ('recibir', 'n3', 'j')],
    'n2': [('local', 'c'), ('recibir', 'n1', 'd'), ('enviar', 'n3', 'e')],
    'n3': [('local', 'f'), ('recibir', 'n2', 'g'), ('enviar', 'n1', 'h')],
}

def proceso(nombre, entrantes, salientes, resultados):
    yo = NOMBRES.index(nombre)
    lamport, vector = 0, [0, 0, 0]
    for paso in PROGRAMA[nombre]:
        tipo, evento = paso[0], paso[-1]
        if tipo == 'recibir':                       # espera el mensaje de ESE proceso
            l_msg, v_msg = entrantes[paso[1]].recv()
            lamport = max(lamport, l_msg)
            vector = [max(a, b) for a, b in zip(vector, v_msg)]
        lamport += 1                                # Lamport: +1 en cada evento
        vector[yo] += 1                             # vectorial: mi componente +1
        if tipo == 'enviar':
            salientes[paso[1]].send((lamport, list(vector)))
        resultados.put((evento, nombre, lamport, list(vector)))

def antes(a, b):
    return all(x <= y for x, y in zip(a, b)) and a != b

if __name__ == '__main__':
    rx = {(a, b): mp.Pipe(duplex=False) for a in NOMBRES for b in NOMBRES if a != b}
    resultados = mp.Queue()
    procs = []
    for n in NOMBRES:
        entrantes = {a: rx[(a, n)][0] for a in NOMBRES if a != n}
        salientes = {b: rx[(n, b)][1] for b in NOMBRES if b != n}
        procs.append(mp.Process(target=proceso, args=(n, entrantes, salientes, resultados)))
    for p in procs:
        p.start()
    eventos = sorted(resultados.get() for _ in range(10))
    for p in procs:
        p.join()
    for ev, n, lam, vec in eventos:
        print(f'{ev}  {n}  Lamport {lam}  vector {vec}')
    conc = [(x[0], y[0]) for x, y in itertools.combinations(eventos, 2)
            if not antes(x[3], y[3]) and not antes(y[3], x[3])]
    print(len(conc), 'de', 45, 'pares de eventos son concurrentes:', ' '.join(a + b for a, b in conc))
```

```
# Windows (PowerShell)
python relojes.py

# macOS y Linux
python3 relojes.py
```

**Qué observar:** que el evento $j$ de `n1` sale con Lamport 7 y vector `[4, 3, 3]`, y $i$ con Lamport 3 y vector `[3, 0, 0]`, como en las figuras; que el programa cuenta 13 pares concurrentes de 45 (entre ellos `ac`, `ci` y `ei`); y que $i$ y $e$ tienen Lamport 3 y 4 aunque son concurrentes, mientras sus vectores `[3, 0, 0]` y `[2, 3, 0]` lo dejan ver.

## Relojes híbridos (HLC) y la incertidumbre acotada de TrueTime

Los relojes lógicos resuelven el orden pero no dicen qué hora es: no sirven para preguntar «dame el estado de hace una hora» ni para expirar algo a las 18:00. Los relojes físicos dicen la hora pero se equivocan. Dos soluciones recientes combinan los dos mundos.

**HLC** (Kulkarni, Demirbas y otros, 2014). La marca de un evento es un par $(l, c)$: $l$ es la mayor hora física que el nodo ha visto (la suya o la que traía algún mensaje), y $c$ un contador lógico que cuenta los eventos que comparten el mismo $l$. Se comparan como un diccionario: primero $l$, luego $c$. Las reglas, con $pt$ la hora del reloj físico del nodo:

- **Evento local o envío:** $l \leftarrow \max(l, pt)$. Si $l$ no cambió, $c \leftarrow c + 1$; si cambió, $c \leftarrow 0$.
- **Recepción** de un mensaje con $(l_m, c_m)$: $l \leftarrow \max(l, l_m, pt)$. Si el máximo es el mismo $l$ de antes y el del mensaje, $c \leftarrow \max(c, c_m) + 1$; si es solo el de antes, $c \leftarrow c + 1$; si es solo el del mensaje, $c \leftarrow c_m + 1$; si es la hora física, $c \leftarrow 0$.

*Diagrama: **HLC y TrueTime.** Izquierda: `n1` envía con hora física 100 y marca $(100, 0)$; `n2`, cuyo reloj va 10 ms atrasado, tenía $(90, 0)$; al recibir con hora física 95 toma $l = 100$ y $c = 1$; un evento local con hora 96 da $(100, 2)$, y cuando su reloj pasa de 100 (hora 102), $l$ vuelve a seguir al reloj físico: $(102, 0)$. Derecha: TrueTime devuelve un intervalo $[\text{anterior}, \text{posterior}]$ de ancho $2\varepsilon$; Spanner escoge $s$ = el extremo posterior y espera hasta que $s$ ya sea cosa pasada, unos $2\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html#03-diagrama-6))

El HLC cumple la propiedad de Lamport (si $e \to f$, la marca de $e$ es menor que la de $f$) y, a diferencia de un reloj de Lamport, $l$ nunca se aleja de la hora física más que la incertidumbre de la sincronización, de modo que sirve como hora aproximada. Cabe en 64 bits, no depende del número de procesos y no modifica el reloj del sistema. Lo usa CockroachDB, que además trata la deriva como asunto de seguridad: su parámetro `--max-offset` (500 ms por omisión) fija el desfase máximo permitido entre nodos, y un nodo se detiene si su reloj se aleja de la mayoría de los otros en más del 80 % de ese máximo (400 ms con el valor por omisión), para no leer datos inconsistentes. Un HLC no detecta concurrencia (para eso están los vectores), pero ordena en una línea y cuesta poco.

**TrueTime**, el servicio de hora de Spanner (Corbett y otros, 2012), toma el camino contrario: en lugar de esconder la incertidumbre, la **expone**. `TT.now()` no devuelve un instante, devuelve un intervalo $[\text{anterior}, \text{posterior}]$ del que se garantiza que contiene la hora real, de ancho $2\varepsilon$. Para lograrlo, cada centro de datos tiene máquinas de tiempo con receptores GPS y otras con relojes atómicos (fallan de maneras distintas); cada máquina las consulta cada 30 segundos y, entre consultas, supone una deriva de 200 microsegundos por segundo: de ahí sale la sierra del primer diagrama. En producción, según el artículo, $\varepsilon$ va de 1 a 7 milisegundos y es de 4 ms casi todo el tiempo. Antes de confirmar una transacción con marca $s$ (el extremo posterior del intervalo de ese momento), el coordinador **espera** hasta que `TT.after(s)` sea cierto, es decir, hasta que $s$ ya pasó de verdad. Esa **espera de confirmación** (*commit wait*) dura unos $2\varepsilon$ y garantiza que dos transacciones en orden real reciban marcas en ese mismo orden. El resto, incluida la **linealizabilidad externa** (*external consistency*), se ve en el [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html), que tiene un laboratorio para variar $\varepsilon$.

> **En la práctica.** Los tres enfoques existen en productos de hoy. **Cassandra** resuelve conflictos con «el último gana» y la hora del cliente o del coordinador, y su documentación pide NTP. **Dynamo** y Riak guardan vectores y devuelven versiones hermanas. **CockroachDB** usa HLC y se apaga ante un desfase excesivo. **Spanner** usa TrueTime y paga unos milisegundos de espera por transacción.

## La idea clave

En un sistema distribuido **no importa qué hora era, sino qué pudo haber causado qué**. Los relojes físicos derivan (hasta 200 ppm, 17 s por día) y la sincronización con Cristian o NTP solo acota el error, así que ordenar escrituras por hora, como hace «el último que escribe gana», pierde datos sin avisar: con `n2` 50 ms atrasado, la escritura de la caja se descarta aunque fue la más reciente. La relación **ocurrió antes** ($a \to b$) de Lamport (1978) solo sigue los pasos locales y los mensajes. El **reloj de Lamport** la respeta ($a \to b$ implica $L(a) < L(b)$) pero no la detecta, mientras que el **reloj vectorial** la caracteriza de forma exacta ($a \to b$ si y solo si $V(a) < V(b)$) y por eso distingue los eventos concurrentes, al precio de un entero por proceso. Los **relojes híbridos (HLC)** y **TrueTime** vuelven a usar la hora física, el primero con un contador lógico para no retroceder y el segundo con un intervalo de incertidumbre ($\varepsilon$ de 1 a 7 ms) y una espera de confirmación.

## Pruébate

### Pruébate

- **Un reloj deriva 200 ppm. ¿Cuánto se desvía en un día?**
  Respuesta: $200 \times 10^{-6} \times 86.400 \approx 17{,}3$ segundos. Es la cota que supone el artículo de Spanner; los relojes buenos derivan menos, pero ninguno es perfecto.
- **Con el algoritmo de Cristian, un RTT de 21 ms y un tiempo mínimo de 10 ms por trayecto, ¿cuál es el error máximo?**
  Respuesta: $\pm(\text{RTT}/2 - m) = \pm(10{,}5 - 10) = \pm 0{,}5$ ms. Por eso se repite la consulta y se queda con el RTT más bajo.
- **En el ejemplo del carrito, ¿por qué se pierde el cambio de la caja?**
  Respuesta: Porque cada réplica se queda con la marca mayor y la de `n2` fue 960 (su reloj va 50 ms atrasado) frente a 1000 de `n1`: la escritura más reciente en tiempo real tiene la marca menor y se descarta, sin ningún error.
- **En un reloj de Lamport, $L(a) < L(b)$: ¿implica $a \to b$?**
  Respuesta: No. Solo vale al revés: $a \to b$ implica $L(a) < L(b)$. En la escena, $L(i) = 3 < L(e) = 4$ y los dos eventos son concurrentes.
- **Si $V(x) = [2, 1, 0]$ y $V(y) = [1, 2, 0]$, ¿qué relación hay entre $x$ e $y$?**
  Respuesta: Son concurrentes: $x$ gana en el primer componente ($2 > 1$) e $y$ en el segundo ($2 > 1$), y ninguno de los vectores es menor o igual que el otro.
- **Un nodo con hora física 95 recibe un mensaje con HLC $(100, 0)$ y su propio $l$ era 90. ¿Qué marca toma?**
  Respuesta: $(100, 1)$: $l = \max(90, 100, 95) = 100$, que es el del mensaje, así que $c = c_m + 1 = 1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *leap smear*, la técnica de repartir el segundo intercalar en muchas horas, y por qué algunos proveedores de hora lo prefieren a insertarlo de golpe?
   Pista: busca «leap second smear NTP».
2. ¿Qué es PTP (IEEE 1588) y qué hace falta en la red para que llegue a la precisión de microsegundos?
   Pista: busca «Precision Time Protocol hardware timestamping».
3. ¿Por qué `CLOCK_MONOTONIC` y `CLOCK_BOOTTIME` no son lo mismo, y cuál conviene para un tiempo de espera?
   Pista: busca «clock_gettime CLOCK_BOOTTIME suspend».
4. Si dos escrituras de Cassandra tienen exactamente la misma marca de tiempo, ¿cómo desempata el sistema?
   Pista: busca «Cassandra timestamp tie last write wins value comparison».
5. ¿Qué problema de los relojes vectoriales resuelven los *dotted version vectors*?
   Pista: busca «dotted version vectors riak siblings explosion».
6. ¿Cómo combina el demonio de TrueTime varias fuentes de hora y descarta las que mienten?
   Pista: busca «Marzullo's algorithm» y «intersection algorithm NTP».

## Para saber más

### Para saber más

- [Lamport, «Time, Clocks, and the Ordering of Events in a Distributed System» (1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf) · el artículo original, en inglés
- [Mattern, «Virtual Time and Global States of Distributed Systems» (1988)](https://www.vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf) · los relojes vectoriales y los estados globales, en inglés
- [Kulkarni y otros, «Logical Physical Clocks» (2014)](https://cse.buffalo.edu/tech-reports/2014-04.pdf) · el artículo de los HLC, en inglés
- [Corbett y otros, «Spanner: Google's Globally Distributed Database» (2012)](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf) · TrueTime y la espera de confirmación, en inglés
- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) · la especificación de NTP, en inglés
- [Kleppmann, apuntes «Distributed Systems» (Cambridge)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) · relojes físicos y lógicos con ejercicios, en inglés
