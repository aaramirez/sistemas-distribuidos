---
titulo: "Replicación: líder, varios líderes o ninguno"
curso: "Sistemas distribuidos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Replicación: líder, varios líderes o ninguno

*El almacén del capítulo 1 vive en un solo nodo, y si ese nodo se cae la app de Café Ejemplo se queda sin carritos. La salida obvia es guardar cada dato en tres máquinas, y ahí empieza el problema de verdad: ¿qué ve un cliente que lee de una copia que todavía no se enteró de la última escritura? Este capítulo recorre las tres maneras de organizar las copias (un líder y seguidores, varios líderes, o ninguno y se decide por quórum), lo que cada una cede a cambio de lo que da, y termina con la versión 2 del almacén: tres réplicas, N = 3, R = 2 y W = 2, que se puede ejecutar en tu computador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Para qué replicar: disponibilidad, durabilidad y lectura cerca del usuario

La **replicación** (*replication*) es guardar el mismo dato en varias máquinas, cada copia llamada **réplica** (*replica*). Se hace por tres razones, y conviene separarlas porque cada una pide una solución distinta:

- **Disponibilidad** (*availability*): que el servicio siga respondiendo aunque una máquina se caiga. Con una sola copia, un nodo caído es un servicio caído.
- **Durabilidad** (*durability*): que un dato confirmado no se pierda si se quema un disco o desaparece un servidor. Una copia en el mismo disco no cuenta; las copias deben fallar por separado.
- **Latencia de lectura** (*read latency*): leer de la réplica más cercana al usuario. Desde la casa de un cliente en Ciudad Ejemplo hasta el centro de datos de Nube Ejemplo hay 20 ms de ida y vuelta; si una réplica está en la propia ciudad, la lectura deja de cruzar la distancia.

> **Imagínalo así.** Una libreta con los puntos de fidelidad de los clientes, guardada en un solo cajón del local de Centro, se pierde si el local se inunda. Una copia en el local de Puerto salva los datos, pero ahora surge una pregunta que antes no existía: si un cliente suma puntos en Centro, ¿cuándo se enteran en Puerto? Y si Puerto y Centro apuntan cosas distintas el mismo día, ¿cuál libreta manda? Todo el capítulo es el análisis de esas dos preguntas.

Un cálculo muestra por qué replicar ayuda. Si cada servidor falla en un momento dado con probabilidad $p = 1\%$ y los fallos son independientes, el dato de una sola copia está caído el 1 % del tiempo. Con tres réplicas y exigir al menos dos vivas para escribir, el sistema deja de poder escribir solo si dos o tres están caídas a la vez: $3p^2(1-p) + p^3 \approx 0{,}03\%$. Pasa de 99 % a 99,97 % de disponibilidad. La palabra importante es «independientes»: tres réplicas en el mismo *rack* (bastidor), con la misma versión de un programa y la misma fuente de luz fallan juntas, y la cuenta anterior no vale. Por eso las réplicas se reparten en racks, zonas y regiones.

Replicar no es **particionar** (*partitioning*). Replicar es guardar *lo mismo* en varios sitios; particionar es guardar *partes distintas* en sitios distintos (capítulo 6). Los almacenes reales hacen las dos cosas: reparten los datos en particiones y cada partición tiene sus réplicas. Aquí se estudia solo la primera, con un almacén cuyos datos caben en un nodo.

Todo lo difícil viene de un hecho: las réplicas se comunican por una red que tarda, pierde mensajes y se parte (capítulo 2), de modo que **no pueden estar siempre idénticas**. Cada diseño decide cuánto se permite que difieran, durante cuánto tiempo y quién resuelve las diferencias.

## Un líder y seguidores: replicación síncrona y asíncrona, y el retraso de réplica

El diseño más común es el de **un líder** (*leader*, también *primary* o *master*) **y seguidores** (*followers*, o *replicas*, *secondaries*). Todas las escrituras entran por el líder, que las aplica y las envía a los seguidores como un **registro de replicación** (*replication log*); los seguidores lo aplican en el mismo orden. Las lecturas pueden ir al líder o a cualquier seguidor. Como el orden lo fija un solo nodo, no hay conflictos entre escrituras: es el modelo de PostgreSQL con replicación en flujo (*streaming replication*), de MySQL, de MongoDB (conjuntos de réplicas) y de Redis. Lo que viaja puede ser la sentencia **SQL** (*Structured Query Language*), los bloques del diario de escritura anticipada (el **WAL**, *write-ahead log*, del [capítulo 11 de Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html)) o los cambios por fila; hoy dominan los dos últimos, porque la sentencia repetida puede dar resultados distintos (`NOW()` o `RANDOM()`).

La decisión central es **cuándo contesta OK el líder**:

- **Replicación síncrona** (*synchronous replication*): el líder espera la confirmación del seguidor antes de responder. Si el líder se cae, el dato confirmado ya está en otra máquina. El costo es la latencia (la escritura tarda lo que tarde el seguidor) y la disponibilidad: si el seguidor no contesta, el líder no puede confirmar nada.
- **Replicación asíncrona** (*asynchronous replication*): el líder responde en cuanto aplica la escritura y envía la copia después. Es rápida y no depende de los seguidores, pero un OK no garantiza que el dato esté en otra máquina: si el líder se cae antes de enviarla, la escritura confirmada se pierde.

*Diagrama: **El mismo put de `carrito:15` con replicación asíncrona y síncrona.** Una línea de tiempo por proceso: el cliente `c1`, el líder `n1`, los seguidores `n2` y `n3` y, arriba, un lector `c2`. Arriba, asíncrona: `n1` aplica el put y contesta OK a `c1` casi de inmediato; las copias a `n2` y `n3` salen después y `n3` tarda más. Un `get` de `c2` en `n3` antes de que llegue la copia devuelve el valor viejo, `{3: 1}`. Abajo, síncrona: `n1` envía la copia a `n2` y `n3`, espera los dos `ack` (*acknowledgment*, confirmación de recibo) y solo entonces contesta OK; la escritura tarda lo que el seguidor más lento (0,5 ms con todos en Nube Ejemplo, 45 ms si uno está en la región Sur).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-1))

En la práctica casi nadie usa ninguno de los dos extremos puros. La **replicación semisíncrona** (*semi-synchronous*) exige la confirmación de *un* seguidor y deja a los demás asíncronos: así siempre hay al menos otra copia, y que un seguidor se caiga no frena al líder, porque otro toma su lugar como el síncrono. PostgreSQL lo permite con `synchronous_standby_names`, y MySQL tiene un complemento de replicación semisíncrona. Otras topologías mueven la carga de otra manera: en la **replicación en cadena** (*chain replication*) cada nodo reenvía al siguiente y solo el último contesta.

Con seguidores asíncronos aparece el **retraso de réplica** (*replication lag*): el tiempo que tarda una escritura en llegar a un seguidor. Con la red de Nube Ejemplo son décimas de milisegundo, pero bajo carga, en un seguidor lento o a través de regiones puede llegar a segundos. Y causa anomalías que el usuario nota:

- **Leer lo que escribí** (*read-your-writes*): el cliente agrega un Croissant al carrito, la app recarga, la lectura cae en un seguidor atrasado y el Croissant «desaparece».
- **Lecturas monótonas** (*monotonic reads*): la primera lectura cae en un seguidor al día y ve el Croissant; la segunda cae en uno atrasado y ya no está: el tiempo parece ir hacia atrás.
- **Prefijo consistente** (*consistent prefix*): un seguidor aplica dos escrituras en un orden que nunca ocurrió.

Las soluciones son prácticas: leer del líder lo que el propio usuario acaba de escribir, fijar a cada sesión un seguidor, o acompañar cada lectura con la posición del registro que el cliente ya vio y esperar a que el seguidor la alcance. Estas garantías de sesión se definen con precisión en el [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html).

## Conmutación por error y el cerebro dividido

Si el líder se cae, alguien tiene que ocupar su lugar. La **conmutación por error** (*failover*) tiene tres pasos, y los tres pueden salir mal:

1. **Detectar la falla.** Se usa un detector de latidos como el del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html): latido cada 100 ms y tiempo de espera de 300 ms. Si el tiempo es demasiado corto, una pausa del recolector de basura o un pico de carga provoca una conmutación innecesaria, que a su vez aumenta la carga; si es demasiado largo, el servicio está caído mientras tanto.
2. **Elegir un líder nuevo.** El candidato natural es el seguidor más al día, para perder lo menos posible. Elegirlo de manera segura es un problema de **consenso** (*consensus*), que se resuelve con un algoritmo como Raft (capítulos 8 y 9) o delegándolo en un servicio de coordinación: Patroni, que administra PostgreSQL, guarda en etcd o ZooKeeper quién tiene la llave del líder.
3. **Reconfigurar.** Los clientes y los seguidores deben empezar a hablar con el líder nuevo, y el líder viejo, si vuelve, debe aceptar que ya no manda.

Con replicación asíncrona hay un costo adicional: el líder nuevo puede no tener las últimas escrituras del viejo. Si el viejo regresa con escrituras que nadie más tiene, hay que descartarlas (en PostgreSQL, `pg_rewind` rebobina al líder viejo hasta el punto donde se separó), y las escrituras ya confirmadas a clientes desaparecen. Peor es cuando esas escrituras ya tocaron a otros sistemas: un identificador reutilizado, un correo enviado.

El caso peligroso es el **cerebro dividido** (*split brain*): dos nodos creen ser el líder a la vez. Ocurre cuando el **detector de fallas** (*failure detector*) se equivoca: el líder no estaba caído, estaba aislado por una **partición de red** (*network partition*), y los demás eligieron otro. Los dos aceptan escrituras y los datos divergen.

*Diagrama: **Cerebro dividido con tres réplicas.** Cinco líneas de tiempo: `c1`, `n1` (época 1), `n3`, `n2` (época 2) y `c2`. Una franja rosada marca la partición de red que deja a `n1` aislada. El latido de `n1` a `n2` se pierde (✕). Tras 300 ms sin latidos, `n2` declara caído a `n1` y se hace líder de la época 2 con el voto de `n3`. Mientras tanto `c1` escribe «agregar Croissant» en `n1`, que lo aplica y contesta OK; `c2` escribe «quitar Capuchino» en `n2`, que lo replica a `n3` y contesta OK. Al reparar la red, `n2` informa de la época 2 y `n1` descarta su Croissant, aunque `c1` ya había recibido el OK.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-2))

La defensa es dar a cada líder un **número de época** (*epoch* o *term*) que crece con cada elección y exigir que cualquier mensaje de un líder lleve el suyo: quien ve una época mayor sabe que su líder está obsoleto y lo rechaza. El mismo principio, aplicado al almacenamiento, son los *fencing tokens* de los capítulos 9 y 14. Hay otra defensa más general, que es exigir que un líder confirme cada escritura con una **mayoría** (*majority*) de las réplicas: un líder aislado en minoría no reúne mayoría y no puede confirmar, y así no hay dos líderes que confirmen a la vez, porque dos mayorías se cruzan. Eso es lo que hace Raft. En sistemas más viejos se recurre al **cercado** (*fencing*) por la fuerza: apagar de forma remota al nodo dudoso (STONITH, *shoot the other node in the head*) antes de promover al otro.

> **Laboratorio interactivo: Cerebro dividido: corta la red entre el líder y los seguidores, deja que se elija otro y mira las dos escrituras que chocan**
>
> Avanza paso a paso. Con los valores por omisión, n1 confirma sola: c1 ve su OK y la escritura se pierde al reparar la red. Cambia «¿Con quién confirma n1?» a «con un seguidor» o «con una mayoría» y repite: n1 ya no puede confirmar, c1 recibe un error y no hay nada que perder. Después vuelve a «confirma sola» y cambia la reconciliación a «se unen los carritos»: se conserva el Croissant, pero el Capuchino que la caja quitó reaparece.
>
> Simulador en JavaScript con reloj simulado. n1 empieza de líder en la época 1; el detector de fallas es el del capítulo 2 (latido cada 100 ms, tiempo de espera de 300 ms). La app (c1) escribe un Croissant (producto 13) en n1; la caja (c2) quita el Capuchino (producto 3) en n2, como en el capítulo 3. «Confirmar con una mayoría» es lo que hace Raft (capítulo 9): un líder aislado en minoría no puede confirmar nada. Con «se unen los carritos» se ve lo que un almacén sin época ni marcas de borrado hace con una eliminación.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-lab-2

> **Un caso real.** En octubre de 2018, GitHub perdió durante 43 segundos la conectividad entre su centro de datos principal de la costa este de EE. UU. y el nodo de red que lo une con el resto. Orchestrator, la herramienta que administra la topología de sus bases MySQL, vio a los líderes de esa costa como inalcanzables y promovió líderes en el centro de datos de la costa oeste. Cuando la conectividad volvió, ya había escrituras en los dos lados que no estaban en el otro, y el servicio funcionó degradado 24 horas y 11 minutos mientras se reconciliaban los datos. La lección de su análisis es la de esta sección: una conmutación automática hecha con replicación asíncrona puede crear dos historias, y reunirlas es trabajo humano.

## Varios líderes: conflictos de escritura y cómo resolverlos

Un solo líder es un cuello de botella y un punto lejano: si los clientes están en tres regiones, dos de ellas deben cruzar el océano para cada escritura. La **replicación multilíder** (*multi-leader*) permite que haya un líder por región (o por dispositivo): cada líder acepta escrituras locales, contesta OK enseguida y las replica de forma asíncrona a los demás. Lo usan las bases con varios centros de datos, CouchDB, y cualquier aplicación que funcione sin conexión: el teléfono con una copia local de los datos es, en el fondo, un líder más.

La ganancia es latencia y tolerancia a la caída de una región. El precio es que **dos líderes pueden aceptar escrituras concurrentes sobre el mismo dato**, y ninguno se entera hasta que le llega la del otro. Lo vimos en el [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html): la app agrega un Croissant al `carrito:15` por `n1` y, casi a la vez, la caja quita el Capuchino por `n2`.

*Diagrama: **Tres regiones, un líder por región.** `n1` en Norte, `n2` en Ciudad Ejemplo y `n3` en Sur, unidos por enlaces punteados con su tiempo de ida y vuelta: 20 ms (Norte–Ciudad Ejemplo), 30 ms (Ciudad Ejemplo–Sur) y 45 ms (Norte–Sur). `carrito:15` empezó en `{3: 1}`. La app escribe un Croissant en `n1` y la caja quita el Capuchino en `n2`; cada líder confirma a su cliente sin esperar a los demás. Abajo, tres maneras de reconciliar: ① el último gana, que pierde un cambio; ② unir los dos carritos, que hace reaparecer el Capuchino; ③ conservar las dos versiones para que la aplicación o un **CRDT** (*Conflict-free Replicated Data Type*, tipo de datos replicado sin conflicto) decidan.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-3))

Hay tres estrategias, de la mejor a la menos mala:

1. **Evitar el conflicto.** Si todas las escrituras de un mismo carrito pasan siempre por el mismo líder (el de la región «de casa» del cliente), dos escrituras del mismo dato nunca son concurrentes. Es la solución más simple y la más usada; falla si el cliente viaja o cae la región.
2. **Converger de manera determinista.** Todas las réplicas deben aplicar la misma regla y llegar al mismo estado. La regla más simple es «el último que escribe gana» (*last write wins*, LWW) con una marca de tiempo; ya sabemos que con relojes de pared descarta cambios sin avisar. Otra regla es unir los valores: fácil para un conjunto que solo crece, pero la unión de `{3: 1, 13: 1}` y `{}` devuelve el Capuchino que alguien quitó a propósito, el defecto que Dynamo conoce con su carrito de compras.
3. **Guardar todas las versiones concurrentes y dejar que alguien las resuelva.** El almacén conserva las **versiones hermanas** (*siblings*), detectadas con relojes vectoriales ([capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)), y la lectura las devuelve juntas; la aplicación las mezcla, o se usa un tipo de datos diseñado para que la mezcla siempre salga bien: los CRDT del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html).

Otro problema del multilíder es la **topología** por la que viajan los cambios (en anillo, en estrella o todos con todos): con todos con todos, una actualización puede llegar a una réplica antes que la escritura que la causó, y hace falta ordenarlas con la causalidad, otra vez con vectores.

## Sin líder: quórums con R + W > N y por qué no basta para la linealizabilidad

El tercer diseño elimina al líder. Es el de **Dynamo**, el almacén de Amazon descrito por DeCandia y otros en 2007, y de sus descendientes: Cassandra, Riak y Voldemort. Cualquier réplica acepta lecturas y escrituras. Para escribir, el cliente (o un nodo que hace de **coordinador**, *coordinator*) envía la escritura a las $N$ réplicas del dato y da la operación por buena cuando responden $W$; para leer, consulta a $R$ réplicas y se queda con la respuesta de **versión más reciente**. Si una réplica está caída, no pasa nada mientras queden suficientes: no hay conmutación ni elección.

**Definición 5.1** (quórum de lectura y de escritura). Un almacén con $N$ réplicas por dato usa el **quórum** (*quorum*) **de escritura** $W$ (cuántas réplicas deben confirmar para que una escritura cuente como hecha) y el **quórum de lectura** $R$ (a cuántas se consulta). Una **configuración de quórum** (*quorum configuration*) es una tripleta $(N, R, W)$. La configuración común en las instancias de Dynamo (DeCandia y otros, 2007) es $(3, 2, 2)$.

**Teorema 5.2** (intersección de quórums). Si $R + W > N$, todo conjunto de $W$ réplicas que confirmaron una escritura y todo conjunto de $R$ réplicas que responden una lectura tienen al menos una réplica en común.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#c5-interseccion).** Sean $Q_w$ el conjunto de escritura, con $|Q_w| = W$, y $Q_r$ el de lectura, con $|Q_r| = R$. Los dos son subconjuntos de las $N$ réplicas, así que $|Q_w \cup Q_r| \le N$. Por inclusión y exclusión,

$$
|Q_w \cap Q_r| = |Q_w| + |Q_r| - |Q_w \cup Q_r| \ge W + R - N \ge 1. \qquad \blacksquare
$$

∎

La consecuencia práctica: **la lectura siempre toca una réplica que tiene la última escritura terminada**, y si cada valor lleva un número de versión, quedarse con el mayor devuelve esa escritura (o una más nueva). Con $(3, 2, 2)$ se tolera una réplica caída tanto para leer como para escribir, porque $N - W = N - R = 1$. Las otras configuraciones sacrifican algo: $(3, 1, 3)$ hace lecturas baratas y escrituras que se detienen con una sola caída; $(3, 3, 1)$ es lo contrario; $(5, 3, 3)$ tolera dos. El mismo cálculo explica por qué las mayorías son el quórum natural del consenso (capítulo 8): con $W = R = \lfloor N/2 \rfloor + 1$, dos mayorías siempre se cruzan.

*Diagrama: **Escritura y lectura con quórum, W = 2 y R = 2.** `c1` escribe la versión 2 de `carrito:15` en las tres réplicas; `n1` y `n2` confirman, `c1` cuenta dos `ack` (*acknowledgment*, confirmación de recibo) y recibe OK, mientras la copia a `n3` (línea punteada) tarda. Después `c2` lee de `n2` y `n3`: `n2` devuelve v2 y `n3` todavía v1, así que `c2` devuelve v2, la versión mayor, y repara a `n3` enviándole el put de v2. Una caja resume que el conjunto de escritura `{n1, n2}` y el de lectura `{n2, n3}` se cruzan en `n2`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-4))

Pruébalo: el laboratorio manda una escritura con $W$ confirmaciones, deja las demás copias «en camino» y cuenta, entre todas las combinaciones de $R$ réplicas que una lectura podría consultar, cuántas devuelven el valor viejo.

> **Laboratorio interactivo: Quórums: cambia N, R y W, apaga réplicas y mira qué lecturas devuelven el valor viejo**
>
> Empieza con N = 3, R = 2, W = 2 y pulsa «Escribir»: ninguna de las 3 combinaciones de lectura devuelve el valor viejo. Baja R a 1 (R + W = 3, no mayor que N) y mira cuáles lecturas fallan. Vuelve a R = 2, apaga n2 y escribe: con solo n1 y n3 vivas, W = 2 todavía se cumple. Apaga también n3 y escribe: la escritura se rechaza, pero n1 la guarda. Para ver esa versión que nunca se confirmó, enciende n2 (que sigue en v1) y lee, o baja R a 1 y lee: con solo n1 viva y R = 2 la lectura es imposible. Prueba N = 5 con R = 3 y W = 3.
>
> Cada escritura se manda a todas las réplicas vivas, pero el líder del cliente cuenta como hecha la escritura cuando responden las W primeras (n1, n2… en ese orden); las demás reciben la copia después («en camino»). La lectura consulta R réplicas vivas y se queda con la versión mayor. El laboratorio enumera todas las parejas, ternas… de réplicas que una lectura podría consultar. Las versiones son enteros que lleva un solo escritor: en un almacén real las decide un reloj lógico o vectorial (capítulo 3). Una escritura rechazada no se deshace: las réplicas que la recibieron la conservan.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-lab-1

Entonces, ¿un quórum con $R + W > N$ da un almacén **linealizable** (*linearizable*: que se comporte como si hubiera una sola copia y cada operación ocurriera en un instante entre su inicio y su fin, [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html))? **No**, aunque parezca que sí. Hay varios huecos:

- **Escrituras en curso.** El teorema habla de escrituras *terminadas*. Mientras una escritura avanza, unas réplicas ya la tienen y otras no, y dos lecturas seguidas pueden ver el valor nuevo y luego el viejo (diagrama de abajo).
- **Escrituras fallidas.** Una escritura que no reunió $W$ respuestas no se deshace en las réplicas que la recibieron, y una lectura puede devolverla aunque el cliente haya recibido un error.
- **Quórum relajado** (*sloppy quorum*). Si algunas de las $N$ réplicas «de casa» están caídas, Dynamo y Cassandra aceptan que otros nodos reciban la escritura en su nombre y la **entreguen con aviso** (*hinted handoff*) cuando la réplica vuelva. Mejora la disponibilidad de escritura, pero entonces los $W$ nodos que confirmaron pueden no ser ninguno de los $R$ que se consultan después.
- **Relojes y conflictos.** Si dos escrituras concurrentes se resuelven por marca de tiempo (LWW) y los relojes no coinciden, la «última» puede no serlo.

*Diagrama: **Con R + W > N, una lectura puede ver un valor nuevo y la siguiente uno viejo.** Seis líneas de tiempo. `c1` escribe la versión 2; la copia llega pronto a `n1` y muy tarde a `n2` (línea punteada), y el `put` solo termina cuando `n2` confirma. Mientras dura, `c2` lee de `n1` y `n3`: `n1` responde v2, `n3` responde v1, y `c2` devuelve v2. Cuando `c2` ya terminó, `c3` empieza una lectura de `n2` y `n3`, que responden v1, y devuelve v1. Una lectura que empieza después de que otra terminó devuelve algo más viejo: con una sola copia sería imposible.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-5))

Un quórum da lecturas «casi frescas», no linealizables. Para serlo, hace falta que la lectura **reescriba** lo que leyó en un quórum antes de devolverlo (el protocolo de Attiya, Bar-Noy y Dolev, 1995, conocido por sus iniciales, ABD) o recurrir al consenso. Cassandra ofrece operaciones condicionales («si no existe, inserta») con Paxos para los casos en que importa. En el almacén del curso, que necesita los dos mundos, esa es la razón de que el capítulo 9 lo reemplace por Raft.

## Reparación en lectura, antientropía y árboles de Merkle

Si una réplica estuvo caída o recibió tarde la escritura, queda con datos viejos: está **desincronizada**. Los sistemas sin líder la ponen al día de dos maneras que se complementan:

- **Reparación en lectura** (*read repair*): cuando una lectura consulta varias réplicas y ve que una trae una versión menor, el coordinador le envía la versión mayor. Es lo que `c2` hace con `n3` en el diagrama anterior. Repara lo que se *lee*, pero un dato que nadie lee puede quedar viejo mucho tiempo.
- **Antientropía** (*anti-entropy*): un proceso en segundo plano compara las réplicas completas y copia las diferencias. El problema es comparar millones de claves sin enviarlas todas por la red.

La solución es el **árbol de Merkle** (*Merkle tree*, propuesto por Ralph Merkle a fines de los años setenta). Cada réplica calcula el *hash* (huella o resumen de longitud fija) de cada hoja (la clave con su valor), y cada nodo interior guarda el *hash* de la concatenación de los de sus dos hijos; la raíz resume todo el conjunto. Dos réplicas intercambian solo las raíces: si coinciden, son idénticas y se terminó con un solo *hash*. Si no, comparan los hijos, bajan por el que difiere y llegan a las hojas distintas. Con $n$ claves se comparan del orden de $\log_2 n$ *hashes* por cada diferencia en lugar de $n$ claves. Dynamo lo usa para sincronizar réplicas, y Cassandra lo usa en `nodetool repair`.

*Diagrama: **Un árbol de Merkle de ocho claves.** Ocho hojas, de `puntos:1` a `puntos:8`, con el *hash* de cada una (cuatro cifras hexadecimales de SHA-256, *Secure Hash Algorithm*, algoritmo de resumen seguro de 256 bits); cuatro nodos de nivel 1, dos de nivel 2 y la raíz. Las réplicas A y B difieren en `puntos:2` (354 contra 254). Se marca en naranja el camino: ① las raíces difieren (`e62c` contra `4761`); ② se baja por el hijo izquierdo (`5fb9` contra `44a2`); ③ otra vez por la izquierda (`db55` contra `370f`); ④ de las dos hojas se compara primero `puntos:1` (igual) y después `puntos:2`, la distinta (`e959` contra `3fd9`). Con una sola diferencia son 5 *hashes* comparados (la raíz, un nodo por nivel y las dos hojas) en lugar de 8 claves.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html#05-diagrama-6))

### Práctica (en la terminal): Un árbol de Merkle de ocho claves: encuentra la clave distinta con cinco comparaciones

Vas a construir los árboles de dos réplicas de `puntos:1` a `puntos:8` y a buscar dónde difieren, igual que la figura. Los valores son de ejemplo, salvo `puntos:2`, que vale 354 en la réplica A y 254 en la B (la transferencia a medias del [capítulo 11 de Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html)). Solo necesitas Python 3. Crea la carpeta de práctica del curso y su entorno virtual:

```
# Windows (PowerShell)
mkdir $HOME\distribuidos
cd $HOME\distribuidos
python -m venv .venv

# macOS y Linux
mkdir ~/distribuidos
cd ~/distribuidos
python3 -m venv .venv
```

Guarda el programa como `merkle.py` en la carpeta `distribuidos`:

```
import hashlib

def h(texto):
    return hashlib.sha256(texto.encode()).hexdigest()[:4]       # 4 hexadecimales, para leer

def arbol(datos):
    """Devuelve los niveles del árbol de Merkle: hojas primero, raíz al final."""
    claves = sorted(datos)
    nivel = [h(f"{k}={datos[k]}") for k in claves]
    niveles = [nivel]
    while len(nivel) > 1:
        nivel = [h(nivel[i] + nivel[i + 1]) for i in range(0, len(nivel), 2)]
        niveles.append(nivel)
    return claves, niveles

def comparar(a, b):
    claves, na = arbol(a)
    _, nb = arbol(b)
    comparaciones, i = 1, 0                      # i: posición del nodo dentro de su nivel
    print("raíces:", na[-1][0], nb[-1][0], "-> " + ("iguales" if na[-1] == nb[-1] else "distintas"))
    if na[-1] == nb[-1]:
        return
    for nivel in range(len(na) - 2, -1, -1):     # baja un nivel a la vez
        for hijo in (2 * i, 2 * i + 1):
            comparaciones += 1
            if na[nivel][hijo] != nb[nivel][hijo]:
                i = hijo
                print(f"nivel {nivel}: el nodo {hijo} difiere ({na[nivel][hijo]} contra {nb[nivel][hijo]})")
                break
    print(f"clave distinta: {claves[i]}   hashes comparados: {comparaciones}   (comparar clave por clave: {len(claves)})")

A = {f"puntos:{i}": 100 + 17 * i for i in range(1, 9)}     # valores de ejemplo
A["puntos:2"] = 354
B = dict(A)
B["puntos:2"] = 254                                         # la réplica B quedó con el valor de antes de la transferencia
comparar(A, B)
print("--- sin diferencias")
comparar(A, dict(A))
```

```
# Windows (PowerShell)
.venv\Scripts\python merkle.py

# macOS y Linux
python3 merkle.py
```

1. Cambia `B["puntos:2"] = 254` por `B["puntos:7"] = 1` y mira por qué rama baja ahora.
2. Cambia `range(1, 9)` por `range(1, 17)` (en los dos lugares donde aparece) y cuenta cuántos *hashes* se comparan con 16 claves.

**Qué observar:** que las raíces difieren (`e62c` contra `4761`) y que el programa baja por el hijo izquierdo dos veces y, en la última pareja, la hoja distinta es `puntos:2`, con **5 hashes comparados** frente a 8 claves (la raíz, un nodo por nivel y las dos hojas de la pareja: la cuenta supone una sola diferencia y mirar primero la rama izquierda); que con réplicas idénticas basta una comparación; y que con 16 claves el costo sube solo en uno o dos (el orden de $\log_2 n$), no al doble. Los hashes de ejemplo se acortan a cuatro cifras para leerlos: un sistema real usa 128 o 256 bits.

## El almacén clave-valor, versión 2: tres réplicas con quórum

La versión 1 del [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html) era un nodo, `n1`, con `get` y `put`. La **versión 2** guarda cada clave en tres réplicas, `n1`, `n2` y `n3`, sin líder, con $N = 3$, $R = 2$ y $W = 2$. Cada réplica guarda para cada clave un par `(versión, valor)`; un `put` lleva una versión nueva y la réplica solo la acepta si es mayor que la que tiene; un `get` pide el par a las réplicas y devuelve el de versión mayor. Con las claves del curso, `carrito:15` empieza en `{3: 1}` (un Capuchino).

Qué tolera y qué no, comparado con la **variante con líder** (`n1` líder, replicación semisíncrona con un seguidor):

|  | Sin líder, (3, 2, 2) | Con líder, un seguidor síncrono |
|---|---|---|
| Una réplica caída | Todo sigue igual | Si cae un seguidor, otro pasa a ser el síncrono |
| El líder caído | No existe ese caso | Conmutación: detectar, elegir, reconfigurar |
| Dato confirmado | Está en 2 de 3 réplicas | Está en el líder y un seguidor |
| Escrituras concurrentes | Hay que reconciliar (versiones) | El líder las ordena |
| Lecturas | $R = 2$ réplicas | Al líder (o a seguidores, con retraso) |
| Fallo más peligroso | Escrituras en curso y quórums relajados | Cerebro dividido |

Lo que la versión 2 **no** tiene: elección de líder, orden global de las escrituras y linealizabilidad (el diagrama de la escritura a medias). Para la app de Café Ejemplo esto es aceptable con el carrito, que tolera un dato levemente viejo, pero no con el último pastel de Mirador (`stock:3:14`) ni con los puntos de fidelidad: para esos hará falta consenso (capítulos 8 y 9).

### Práctica (en la terminal): El almacén versión 2: tres réplicas en tu computador, una se cae y la lectura sigue

Vas a ejecutar tres réplicas (tres procesos de Python con puertos 9001, 9002 y 9003 en `localhost`) y un cliente que escribe con $W = 2$ y lee con $R = 2$. El programa hace la prueba solo: escribe, apaga la réplica `n3`, la vuelve a encender atrasada, lee con y sin reparación en lectura, y al final apaga dos réplicas para que se acabe el quórum. Usa la carpeta `distribuidos` de la práctica anterior (créala con los comandos de arriba si no la tienes). Guarda el programa como `almacen_v2.py`:

```
import asyncio
import json
import multiprocessing as mp
import os
import time

PUERTOS = {"n1": 9001, "n2": 9002, "n3": 9003}
N, R, W = 3, 2, 2

async def atender(lector, escritor, almacen, archivo):
    """Una réplica: guarda clave -> [versión, valor] y contesta una línea JSON por petición."""
    while linea := await lector.readline():
        pet = json.loads(linea)
        if pet["op"] == "put":
            actual = almacen.get(pet["clave"], [0, None])
            if pet["version"] > actual[0]:          # solo avanza, nunca retrocede
                almacen[pet["clave"]] = [pet["version"], pet["valor"]]
                with open(archivo, "w") as f:
                    json.dump(almacen, f)
            resp = {"ok": True}
        else:
            resp = {"ok": True, "dato": almacen.get(pet["clave"], [0, None])}
        escritor.write((json.dumps(resp) + "\n").encode())
        await escritor.drain()

def replica(nombre):
    archivo = f"{nombre}.json"
    almacen = json.load(open(archivo)) if os.path.exists(archivo) else {}

    async def principal():
        srv = await asyncio.start_server(
            lambda l, e: atender(l, e, almacen, archivo), "127.0.0.1", PUERTOS[nombre])
        async with srv:
            await srv.serve_forever()

    asyncio.run(principal())

async def preguntar(nombre, pet, espera=0.5):
    """Manda una petición a una réplica; devuelve None si no contesta a tiempo."""
    try:
        l, e = await asyncio.wait_for(asyncio.open_connection("127.0.0.1", PUERTOS[nombre]), espera)
        e.write((json.dumps(pet) + "\n").encode())
        await e.drain()
        resp = json.loads(await asyncio.wait_for(l.readline(), espera))
        e.close()
        return resp
    except (OSError, asyncio.TimeoutError, json.JSONDecodeError):
        return None

version = 0                                         # un solo cliente: él lleva la cuenta

async def put(clave, valor):
    global version
    version += 1
    resp = await asyncio.gather(*(preguntar(n, {"op": "put", "clave": clave, "version": version, "valor": valor})
                                  for n in PUERTOS))
    acks = sum(1 for r in resp if r)
    print(f"put {clave}={valor} v{version}: {acks} respuestas de {N} -> " + ("CONFIRMADO" if acks >= W else "RECHAZADO (sin quórum de escritura)"))

async def get(clave, nodos, reparar=False):
    resp = await asyncio.gather(*(preguntar(n, {"op": "get", "clave": clave}) for n in nodos))
    vistas = {n: r["dato"] for n, r in zip(nodos, resp) if r}
    if len(vistas) < min(R, len(nodos)):
        print(f"get {clave} en {nodos}: sin quórum de lectura ({len(vistas)} respuestas)")
        return
    mejor = max(vistas.values(), key=lambda d: d[0])
    print(f"get {clave} en {nodos}: {vistas} -> devuelve v{mejor[0]} {mejor[1]}")
    if reparar:
        for n, d in vistas.items():
            if d[0] < mejor[0]:
                await preguntar(n, {"op": "put", "clave": clave, "version": mejor[0], "valor": mejor[1]})
                print(f"   reparación en lectura: {n} estaba en v{d[0]} y ahora tiene v{mejor[0]}")

def arrancar(n):
    p = mp.Process(target=replica, args=(n,), daemon=True)
    p.start()
    time.sleep(0.6)
    return p

async def guion(proc):
    C = "carrito:15"
    print("-- 1. las tres réplicas arriba")
    await put(C, {"3": 1})
    print("-- 2. se cae n3 y la app agrega un Croissant")
    proc["n3"].terminate(); proc["n3"].join(); time.sleep(0.3)
    await put(C, {"3": 1, "13": 1})
    await get(C, ["n1", "n2"])
    print("-- 3. n3 vuelve, con lo que tenía al caerse")
    proc["n3"] = arrancar("n3")
    await get(C, ["n1", "n3"])
    await get(C, ["n3"])
    print("-- 4. leer de las tres y reparar en lectura")
    await get(C, ["n1", "n2", "n3"], reparar=True)
    await get(C, ["n3"])
    print("-- 5. se caen n2 y n3: queda una sola réplica")
    for n in ("n2", "n3"):
        proc[n].terminate(); proc[n].join()
    time.sleep(0.3)
    await put(C, {"3": 1, "13": 1, "5": 1})
    await get(C, ["n1", "n2", "n3"])
    await get(C, ["n1"])

if __name__ == "__main__":
    for n in PUERTOS:
        if os.path.exists(f"{n}.json"):
            os.remove(f"{n}.json")
    proc = {n: arrancar(n) for n in PUERTOS}
    try:
        asyncio.run(guion(proc))
    finally:
        for p in proc.values():
            p.terminate()
```

```
# Windows (PowerShell)
.venv\Scripts\python almacen_v2.py

# macOS y Linux
python3 almacen_v2.py
```

1. Lee la salida paso a paso y compárala con los pasos del programa (`guion`).
2. Cambia `W = 2` por `W = 3` y vuelve a correrlo: ¿qué pasa en el paso 2?
3. Cambia `await get(C, ["n3"])` del paso 3 por una lectura de `["n3", "n2"]` y mira qué devuelve.

**Qué observar:** que el `put` del paso 2 se confirma con 2 respuestas de 3 aunque `n3` esté caída (W = 2); que la lectura de `n1` y `n2` devuelve la v2, pero la de `n3` sola (R = 1) devuelve la v1, el carrito viejo, sin ningún error; que la lectura con reparación detecta a `n3` en v1 y le envía la v2; que con una sola réplica viva el `put` se **rechaza** (1 respuesta de 3) pero la última línea muestra que `n1` **sí guardó** la v3: una escritura rechazada deja rastro. Cada réplica guarda su estado en un archivo `n1.json`, `n2.json` y `n3.json` en la carpeta, para sobrevivir a la caída (el programa los borra al empezar). Con $W = 3$ el paso 2 ya se rechaza: una réplica caída detiene las escrituras.

## La idea clave

Replicar es guardar el mismo dato en varias máquinas para tolerar fallas, ganar durabilidad y leer más cerca del usuario, y el precio es que las copias no pueden estar siempre idénticas. Con **un líder**, el orden de las escrituras lo fija un nodo; elegir entre replicación síncrona y asíncrona es elegir entre latencia y durabilidad, y la conmutación por error exige detectar, elegir y cercar al líder viejo para que no haya **cerebro dividido**. Con **varios líderes** se gana latencia y tolerancia a una región caída, pero hay escrituras concurrentes que reconciliar. **Sin líder**, un quórum con $R + W > N$ garantiza que toda lectura toque una réplica con la última escritura terminada, porque dos conjuntos de esos tamaños se cruzan; pero eso no basta para la linealizabilidad, por las escrituras en curso, las fallidas y los quórums relajados. La reparación en lectura y la antientropía con árboles de Merkle mantienen las réplicas al día.

## Pruébate

### Pruébate

- **Con N = 5, R = 3 y W = 3, ¿cuántas réplicas caídas tolera cada operación, y por qué se cruzan siempre los quórums?**
  Respuesta: Dos para leer y dos para escribir, porque $N - R = N - W = 2$. Se cruzan porque $R + W = 6 > 5$: dos conjuntos de 3 elegidos entre 5 réplicas no pueden ser disjuntos, ya que necesitarían 6.
- **¿Por qué un OK de un líder con replicación asíncrona no garantiza que el dato sobreviva a la caída de ese líder?**
  Respuesta: Porque el líder contesta antes de enviar la copia. Si se cae después de contestar y antes de replicar, el dato está solo en su disco, y el líder nuevo, elegido entre los seguidores, no lo tiene.
- **¿Qué hace que un líder aislado por una partición de red siga aceptando escrituras, y qué lo detendría?**
  Respuesta: No sabe que fue reemplazado (su detector solo ve silencio) y confirma sin consultar a nadie. Lo detienen una época que los demás rechazan por vieja, o la regla de confirmar cada escritura con una mayoría, que un líder en minoría no reúne.
- **En el multilíder, ¿qué pasa con el Capuchino si se unen los carritos `{3: 1, 13: 1}` y `{}` de dos réplicas?**
  Respuesta: Reaparece: la unión es `{3: 1, 13: 1}`, que contiene el Capuchino. La unión no distingue un producto que nunca se agregó de uno que alguien quitó, y por eso hacen falta marcas de borrado o un CRDT (capítulo 12).
- **¿Por qué $R + W > N$ no hace linealizable al almacén del diagrama de la escritura a medias?**
  Respuesta: Porque la escritura de `c1` aún no terminó: unas réplicas tienen la v2 y otras no. `c2` consulta réplicas que ya la tienen y devuelve v2; después `c3` consulta réplicas que no la tienen y devuelve v1, que es más viejo aunque su lectura empezó después de que terminó la de `c2`.
- **Dos réplicas con 1.000.000 de claves difieren en una. ¿Cuántos *hashes* compara un árbol de Merkle binario, aproximadamente?**
  Respuesta: Del orden de $\log_2 10^6 \approx 20$ niveles, con una o dos comparaciones por nivel: unas 40 como máximo, contra un millón de claves.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. En la **replicación en cadena** (*chain replication*, van Renesse y Schneider, 2004), ¿por qué las lecturas van a la cola y no a la cabeza, y qué ventaja da eso sobre un líder con seguidores?
   Pista: busca «chain replication van Renesse Schneider».
2. ¿Cómo hace `pg_rewind` para que un líder viejo de PostgreSQL pueda volver como seguidor sin copiar toda la base?
   Pista: busca «pg_rewind PostgreSQL timeline».
3. ¿Qué es el formato mixto (`MIXED`) de la replicación de MySQL y cuándo cambia solo entre sentencias y filas?
   Pista: busca «MySQL binlog_format MIXED switch row-based».
4. ¿Cuánto cuesta el protocolo ABD (Attiya, Bar-Noy y Dolev, 1995) en viajes de ida y vuelta por lectura, y qué cambia cuando hay varios escritores?
   Pista: busca «ABD register multi-writer quorum write-back».
5. ¿Qué diferencia hay entre `nodetool repair` completo e incremental en Cassandra, y por qué se recomienda correrlo antes de que venza el plazo de los marcadores de borrado?
   Pista: busca «Cassandra repair gc_grace_seconds».

## Para saber más

### Para saber más

- [Dynamo: el almacén clave-valor de alta disponibilidad de Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · el artículo de DeCandia y otros (2007) con quórums, hinted handoff y árboles de Merkle, en inglés
- [Cassandra: Dynamo](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) · cómo aplica Cassandra el anillo, los quórums, la reparación y los avisos, en inglés
- [PostgreSQL: alta disponibilidad, balanceo de carga y replicación](https://www.postgresql.org/docs/current/high-availability.html) · las opciones de servidores en espera, con la configuración síncrona, en inglés
- [Patroni](https://patroni.readthedocs.io/en/latest/) · una plantilla de alta disponibilidad para PostgreSQL que usa etcd, Consul o ZooKeeper para elegir líder, en inglés
- [GitHub: análisis posterior al incidente del 21 de octubre de 2018](https://github.blog/news-insights/company-news/oct21-post-incident-analysis/) · una conmutación automática y dos historias de datos, en inglés
- [Martin Kleppmann, Designing Data-Intensive Applications](https://dataintensive.net/) · el capítulo 5 (replicación) y el 9 (consistencia) tratan todo esto con más detalle, en inglés
