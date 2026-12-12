---
titulo: "Sistemas reales: almacenamiento, coordinación y procesamiento"
curso: "Sistemas distribuidos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas reales: almacenamiento, coordinación y procesamiento

*Doce capítulos de piezas sueltas: relojes, quórums, consenso, particiones. Este capítulo abre los artículos y los sistemas que de verdad corren detrás de un buscador, una red social o un clúster de contenedores, y los lee con esas piezas. GFS reparte archivos con un maestro; Dynamo y Cassandra replican sin líder sobre un anillo; Bigtable y Spanner parten por rango y ponen consenso en cada partición; ZooKeeper y etcd guardan los cerrojos y las elecciones de líder; MapReduce lleva el cómputo a los datos y repite lo que falla. Al final, la pregunta incómoda: ¿cómo se comprueba que uno de estos sistemas es correcto? Con historiales, fallas inyectadas, un verificador de linealizabilidad y especificaciones que se pueden revisar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Sistemas de archivos distribuidos: GFS y HDFS, el maestro y los fragmentos

Un buen punto de partida es el que usó Google en 2003 con **GFS** (*Google File System*, sistema de archivos de Google; Ghemawat, Gobioff y Leung, 2003). Su problema era concreto: archivos enormes (gigabytes), escritos casi siempre añadiendo al final y leídos de corrido, en miles de máquinas baratas donde **siempre hay alguna rota**. Las decisiones de diseño se leen como una lista de las ideas del curso.

**Particionar.** Cada archivo se corta en **fragmentos** (*chunks*) de 64 MB, mucho más que los bloques de un disco, para que el mapa de «qué fragmento está dónde» sea pequeño. **Replicar.** Cada fragmento se guarda en tres **servidores de fragmentos** (*chunkservers*) por omisión, como el N = 3 del [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html). **Coordinar.** Un único **maestro** (*master*) guarda en memoria los metadatos: los nombres de archivo, qué fragmentos forman cada uno y dónde viven sus réplicas. Los cambios de metadatos se anotan en un registro de operaciones que se replica en otras máquinas, y los servidores de fragmentos le informan al maestro lo que tienen mediante mensajes periódicos de latido (*HeartBeat*, el detector de fallas del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html)).

> **Imagínalo así.** El maestro de GFS es el bibliotecario que lleva el catálogo, no el que lleva los libros. Tú le preguntas «¿dónde está el tomo 7?», te dice «estantería 4 de la sede norte», y vas tú mismo a buscarlo. El bibliotecario no ve pasar ningún libro: por eso una sola persona atiende a miles de lectores sin convertirse en cuello de botella.

La figura sigue una escritura. Lo importante es lo que el maestro **no** hace: no ve los datos, no los copia ni los ordena. Solo responde quién es el **primario**, la réplica a la que concede un **arriendo** (*lease*, permiso por tiempo limitado) de 60 segundos renovable. El primario es el que fija el orden de las escrituras sobre ese fragmento, y por eso no hace falta consenso en cada una: el orden lo decide una sola máquina mientras dura su arriendo. Es la replicación con líder del capítulo 5, con el líder por fragmento y no para todo el sistema.

*Diagrama: **Escritura en GFS.** Cinco líneas, una por proceso, con el tiempo hacia la derecha: el cliente `c1`, el maestro y tres servidores de fragmentos (`n2` es el primario). ① `c1` pregunta al maestro; ② el maestro responde primario y réplicas; ③ `c1` envía los datos a la réplica más cercana (`n4`), que los reenvía en cadena a `n5` y esta a `n2` (punteado: todavía no se aplican); ④ pide la escritura al primario; ⑤ el primario asigna un número de serie y lo pasa a los secundarios; ⑥ ellos responden; ⑦ el primario confirma. El maestro solo aparece en ①②. Debajo de la figura, cada paso con su texto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-1))

Un detalle revela cuánto cede GFS a cambio de simplicidad: el modelo de consistencia es **relajado**. La operación estrella, añadir un registro al final (*record append*), garantiza que el dato queda escrito **al menos una vez** de forma atómica, pero puede haber duplicados y relleno entre registros. Las aplicaciones lo toleran escribiendo registros con identificador y sumas de verificación y filtrando repetidos al leer: es la idempotencia del [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html) puesta en el formato del archivo. El maestro único es, a la vez, la virtud (metadatos fáciles de razonar) y el riesgo.

**HDFS** (*Hadoop Distributed File System*), el sistema de archivos de Hadoop, copió la arquitectura con otros nombres: el **NameNode** hace de maestro, los **DataNodes** guardan **bloques** de 128 MB por omisión, replicados tres veces. Su política de colocación pone una réplica en el nodo que escribe y las otras dos en un mismo *rack* distinto (el armario que agrupa servidores con un mismo punto de red), para que la caída de un rack entero no se lleve las tres. Su punto débil histórico fue el mismo, un NameNode caído dejaba el sistema sin nombres, y se arregló con una pareja activo-pasivo cuyo cambio lo decide un servicio de coordinación con consenso (sección 4).

## Dynamo y Cassandra: sin líder, *hashing* consistente y relojes vectoriales

Si GFS es el sistema con jefe, **Dynamo** (DeCandia y otros, 2007) es su opuesto. Amazon necesitaba un almacén para cosas como el carrito de compras, donde lo inaceptable no es un dato levemente viejo sino **rechazar una escritura**. Cuenta el artículo que el objetivo era responder dentro de 300 ms para el 99,9 % de las peticiones, y que para lograrlo cede la consistencia fuerte. Cada decisión es una pieza del curso.

- **Particionado:** *hashing* consistente con nodos virtuales ([capítulo 6](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html)). Cada clave tiene una **lista de preferencia** (*preference list*): los siguientes nodos distintos del anillo.
- **Replicación sin líder:** cualquier réplica de la lista acepta escrituras. Se configuran N, R y W, y la combinación típica del artículo es (3, 2, 2): el quórum del [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html).
- **Versiones:** cada valor lleva un **reloj vectorial** ([capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)). Si dos escrituras son concurrentes, Dynamo no elige: devuelve **las dos** («hermanas») y la aplicación las reúne. En el carrito, la reunión es la unión de los productos, con el defecto conocido de que un producto quitado puede reaparecer: es un **CRDT** (*Conflict-free Replicated Data Type*, tipo de dato replicado sin conflictos) de conjunto sin marcas, el problema del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html).
- **Disponibilidad ante fallas:** un **cuórum laxo** (*sloppy quorum*) cuenta como réplicas a los primeros nodos *sanos* del anillo, no solo a los de la lista. Si el dueño está caído, otro guarda la escritura con una pista (*hinted handoff*) y se la entrega cuando vuelve.
- **Reparación:** lectura con reparación y **antientropía** con árboles de Merkle, que comparan réplicas sin enviar los datos.
- **Membresía:** un protocolo de rumor (*gossip*, [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html)) para saber quién está vivo, sin servidor central.

*Diagrama: **El anillo de Dynamo y Cassandra con las cifras del curso.** Cinco nodos con 8 fichas cada uno (40 puntos de color sobre el círculo). La clave `stock:3:14` tiene `murmur3` = 2 283 846 615; avanzando en el sentido de las agujas del reloj, las tres primeras fichas de nodos distintos son de `n3`, `n5` y `n1`: su lista de preferencia con N = 3. A la derecha, cinco ideas del artículo de Dynamo y la pieza del curso que corresponde a cada una.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-2))

**Cassandra** (Facebook, 2008; hoy de Apache) heredó la arquitectura de Dynamo y el modelo de datos de Bigtable (lo viste del lado del modelado en [Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html)). Su **particionador** por omisión calcula la posición de cada clave con una variante de MurmurHash3, de la misma familia que la función del almacén de este curso, y cada operación elige su nivel de consistencia: `ONE`, `QUORUM` o `ALL`. Con tres réplicas, `QUORUM` al escribir y al leer cumple R + W > N. Pero Cassandra se aparta de Dynamo en algo importante: en vez de relojes vectoriales y hermanas, resuelve los conflictos **por celda con la marca de tiempo más grande**, el «el último que escribe gana» del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html), con todos sus peligros si los relojes de las máquinas difieren. Para las pocas operaciones que necesitan algo más fuerte (insertar si no existe, por ejemplo) ofrece transacciones ligeras que ejecutan una ronda de Paxos por clave (capítulo 8).

## Bigtable y Spanner: particiones por rango y consenso por partición

**Bigtable** (Chang y otros, 2006) ofrece un modelo distinto: una tabla enorme y dispersa que es, en esencia, un mapa ordenado de (fila, columna, marca de tiempo) a bytes. Las filas se guardan **en orden de clave**, así que una consulta por rango (todas las filas entre `a` y `f`) lee un tramo contiguo. Para repartirlas se cortan por rango en **tablets** de unos 100 a 200 MB; cada tablet la sirve un solo **servidor de tablets**, y la durabilidad no la resuelve Bigtable sino GFS, donde guarda sus archivos ordenados y su registro. Dos decisiones merecen atención:

- Un tablet vive en **un solo servidor a la vez**. No hay réplicas del servicio de lectura que acuerden entre sí; si el servidor cae, otro toma el tablet y reconstruye su estado desde GFS. Eso es sencillo, pero deja una ventana de indisponibilidad.
- La pregunta «¿quién es el único dueño de este tablet?» se resuelve con **Chubby**, un servicio de cerrojos replicado con Paxos (cinco réplicas). Un servidor de tablets vive mientras conserva su cerrojo en Chubby; el maestro de Bigtable, elegido también mediante Chubby, reparte tablets. La coordinación sale del camino de los datos, como en GFS.

**Spanner** (Corbett y otros, 2012) da el paso siguiente: pone un **grupo de consenso por partición**. Cada tablet se replica con una máquina de estado Paxos ([capítulo 8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html)): las lecturas y escrituras de una partición están linealizadas por su grupo, y los datos sobreviven a la caída de una réplica sin perderse, con una pausa breve mientras el grupo elige otro líder (en el artículo, el arriendo del líder dura 10 s), mientras haya mayoría. Cuando una transacción toca dos particiones, los líderes de los grupos hacen una **confirmación en dos fases** (*two-phase commit*, 2PC) y la decisión del coordinador queda replicada en su propio grupo, para que no sea un punto único de falla. Y para ordenar transacciones en todo el planeta usa **TrueTime**, la interfaz de reloj con incertidumbre acotada: según el artículo, el error ε es típicamente de unos 4 ms, en una curva en dientes de sierra entre 1 y 7 ms, y cada transacción de escritura espera ese intervalo antes de confirmar (**espera de confirmación**, *commit wait*). Todo el mecanismo está en el [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html); aquí basta ver que es la misma estructura que construimos con el almacén versión 5: particiones A y B, cada una un grupo Raft de tres nodos que comparten máquinas.

*Diagrama: **Dos maneras de repartir y de replicar.** A la izquierda, Bigtable: tablets por rango (`a…f`, `f…m`, `m…z`) servidos cada uno por un servidor, con sus archivos en GFS y la coordinación en Chubby. A la derecha, el estilo de Spanner y de sus descendientes (CockroachDB, TiKV): dos particiones, A con líder `n2` y grupo `n2`, `n3`, `n5`, y B con líder `n1` y grupo `n1`, `n5`, `n3`. Una transacción entre las dos usa la confirmación en dos fases (*two-phase commit*, 2PC) entre los líderes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-3))

Una clave que crece (una marca de tiempo) manda todas las escrituras recientes al último tablet, que se vuelve caliente; por eso se antepone a la clave un prefijo con su *hash*, y se pierde el orden global: el equilibrio entre rango y *hash* del capítulo 6.

## Servicios de coordinación: ZooKeeper y etcd, cerrojos y elección de líder

Casi todo sistema anterior necesitó, en algún lugar, un pequeño grupo de máquinas que **se pongan de acuerdo en pocas cosas importantes**: quién es el maestro, qué servidores están vivos, cuál es la configuración vigente. Es poco dato pero muy valioso, y por eso se le dedica un **servicio de coordinación** (*coordination service*): un almacén clave-valor diminuto, replicado con consenso, con herramientas para construir cerrojos y elecciones.

**ZooKeeper** (Hunt y otros, 2010) nació en Yahoo! para eso. Guarda un árbol de **znodes** (como un sistema de archivos pequeño) y su protocolo de acuerdo, **ZAB** (*ZooKeeper Atomic Broadcast*), ordena todas las escrituras. Tres ideas lo hicieron famoso:

- Los znodes **efímeros** (*ephemeral*) desaparecen cuando se acaba la sesión de quien los creó: si un servidor se cae, su znode se borra solo, y eso es un detector de fallas gratis.
- Los znodes **secuenciales** reciben un número que crece, y los **vigías** (*watches*) avisan cuando algo cambia, para no preguntar en bucle.
- Las lecturas se atienden en la réplica local y las escrituras pasan por el líder, de modo que las escrituras son linealizables y las lecturas pueden ir algo atrasadas (se puede pedir una sincronización antes de leer): la elección entre frescura y rapidez, hecha en el protocolo.

**etcd** (nacido en CoreOS, hoy proyecto de la **CNCF**, *Cloud Native Computing Foundation*) es el descendiente con Raft. Es el cerebro de Kubernetes (el orquestador que decide en qué servidor corre cada aplicación): todo el estado del clúster vive ahí. Su modelo es un almacén clave-valor con **revisión** global: cada escritura sube un contador entero que nunca baja, y cada clave recuerda la revisión en que fue creada y modificada. Tiene **arriendos** con tiempo de vida, vigías sobre claves o prefijos y transacciones de comparar e intercambiar (`if` sobre revisiones, `then` y `else`). Con eso se construyen las dos recetas clásicas.

**El cerrojo** funciona así. Cada candidato pide un arriendo y crea una clave bajo un prefijo común, ligada al arriendo (`cerrojo/pastel/<arriendo>`). La clave con la **menor revisión de creación** es la dueña. Los demás no sondean: vigilan solo la clave inmediatamente anterior a la suya. Si el dueño termina o se cae (su arriendo vence y etcd borra la clave), el siguiente recibe el aviso y pasa a ser el dueño.

*Diagrama: **Un cerrojo sobre etcd.** Tres líneas: A, B y el servicio. ① A pide un arriendo de 10 s y crea su clave: queda con la revisión **33**; ② es el dueño, con el token 33. ③ B crea su clave: revisión **34**; ④ ve la 33 delante y la vigila. ⑤ A se pausa; ⑥ el arriendo vence y etcd borra la 33; ⑦ B recibe el aviso y pasa a ser el dueño, con el token **34**. Los números 33 y 34 son los tokens de cercado del [capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html) y del 14.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-4))

Hay una trampa que ya conoces del capítulo 9 y que este diagrama deja ver con claridad: **la fila es justa, pero el cerrojo no es seguro por sí solo**. Entre el paso ⑤ y el ⑥, A cree que sigue siendo el dueño; si despierta después del ⑦, tiene un cerrojo que ya no es suyo. La revisión 33 contra la 34 es exactamente el **token de cercado** que arregla el problema: se envía con cada escritura y el almacén rechaza al que lleve un número menor al más alto que ya vio.

La **elección de líder** es el mismo cerrojo con otro nombre: el dueño del cerrojo es el líder, y los demás esperan. Cuando varios servidores de una aplicación necesitan que *uno* haga cierto trabajo (mandar los correos del día, compactar una tabla), alquilan ese cerrojo a etcd o a ZooKeeper en vez de escribir su propia elección. La razón es la del capítulo 8: un consenso correcto es difícil de escribir, y estos servicios ya han soportado años de fallas reales. Un último aviso de diseño: como son servicios de **pocos datos** y de **tres o cinco nodos**, no se usan como base de datos general. Se les pide poco, pero lo que se les pide no puede fallar.

### Práctica (en la terminal): Un clúster etcd de tres miembros en tu computador: mira al líder, toma un cerrojo, apaga miembros y mira qué se puede hacer

Vas a descargar el binario oficial de etcd, levantar tres miembros en `localhost` con puertos distintos (tu propio clúster, sin Docker ni nada que instalar) y probar lo que enseña el capítulo. Trabajas con **seis terminales** abiertas en la misma carpeta; la tabla dice cuál hace qué. Si aparece un aviso del cortafuegos, etcd solo escucha en `127.0.0.1`: puedes cancelarlo. Detener tus propios miembros con Ctrl+C está permitido: es tu clúster.

Las terminales: M1, M2 y M3 son los tres miembros de etcd (puertos 2379, 22379 y 32379), C es de control y L1 y L2 son dos clientes que se disputan el cerrojo.

Primero la descarga (una sola vez). El archivo se llama `etcd-v3.7.4-<sistema>`, de la versión 3.7.4, la última estable que usó este curso. En un Mac con procesador Intel cambia `arm64` por `amd64`; en un Linux con procesador ARM (*Advanced RISC Machines*), `amd64` por `arm64`:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\distribuidos
cd $HOME\distribuidos
Invoke-WebRequest -Uri https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-windows-amd64.zip -OutFile etcd.zip
Expand-Archive etcd.zip -DestinationPath .
cd etcd-v3.7.4-windows-amd64

# macOS
mkdir -p ~/distribuidos
cd ~/distribuidos
curl -L -o etcd.zip https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-darwin-arm64.zip
unzip etcd.zip
cd etcd-v3.7.4-darwin-arm64

# Linux
mkdir -p ~/distribuidos
cd ~/distribuidos
curl -L -o etcd.tar.gz https://github.com/etcd-io/etcd/releases/download/v3.7.4/etcd-v3.7.4-linux-amd64.tar.gz
tar xzf etcd.tar.gz
cd etcd-v3.7.4-linux-amd64
```

Ahora los tres miembros. Abre las terminales M1, M2 y M3 en esa carpeta y lanza uno en cada una (cada comando se queda corriendo y escribe su registro; no lo cierres). El primero:

```
# Windows (PowerShell)
.\etcd --name infra1 --data-dir datos-infra1 --listen-client-urls http://127.0.0.1:2379 --advertise-client-urls http://127.0.0.1:2379 --listen-peer-urls http://127.0.0.1:2380 --initial-advertise-peer-urls http://127.0.0.1:2380 --initial-cluster "infra1=http://127.0.0.1:2380,infra2=http://127.0.0.1:22380,infra3=http://127.0.0.1:32380" --initial-cluster-state new

# macOS y Linux
./etcd --name infra1 --data-dir datos-infra1 --listen-client-urls http://127.0.0.1:2379 --advertise-client-urls http://127.0.0.1:2379 --listen-peer-urls http://127.0.0.1:2380 --initial-advertise-peer-urls http://127.0.0.1:2380 --initial-cluster "infra1=http://127.0.0.1:2380,infra2=http://127.0.0.1:22380,infra3=http://127.0.0.1:32380" --initial-cluster-state new
```

El segundo y el tercero cambian el nombre (`infra2`, `infra3`), el directorio de datos (`datos-infra2`, `datos-infra3`) y los puertos (cliente 22379 y 32379, entre miembros 22380 y 32380). El segundo, como ejemplo:

```
# Windows (PowerShell)
.\etcd --name infra2 --data-dir datos-infra2 --listen-client-urls http://127.0.0.1:22379 --advertise-client-urls http://127.0.0.1:22379 --listen-peer-urls http://127.0.0.1:22380 --initial-advertise-peer-urls http://127.0.0.1:22380 --initial-cluster "infra1=http://127.0.0.1:2380,infra2=http://127.0.0.1:22380,infra3=http://127.0.0.1:32380" --initial-cluster-state new

# macOS y Linux
./etcd --name infra2 --data-dir datos-infra2 --listen-client-urls http://127.0.0.1:22379 --advertise-client-urls http://127.0.0.1:22379 --listen-peer-urls http://127.0.0.1:22380 --initial-advertise-peer-urls http://127.0.0.1:22380 --initial-cluster "infra1=http://127.0.0.1:2380,infra2=http://127.0.0.1:22380,infra3=http://127.0.0.1:32380" --initial-cluster-state new
```

Haz lo mismo para el tercero, con `infra3`, `datos-infra3` y los puertos 32379 y 32380. En las terminales C, L1 y L2 (también dentro de la carpeta de etcd) dile a `etcdctl` dónde están los tres miembros:

```
# Windows (PowerShell)
$env:ETCDCTL_ENDPOINTS = "127.0.0.1:2379,127.0.0.1:22379,127.0.0.1:32379"

# macOS y Linux
export ETCDCTL_ENDPOINTS=127.0.0.1:2379,127.0.0.1:22379,127.0.0.1:32379
```

Ahora, en C, mira quién es el líder y escribe el valor del último pastel (la tabla es ancha: maximiza la ventana):

```
# Windows (PowerShell)
.\etcdctl endpoint status --write-out=table
.\etcdctl put stock:3:14 1
.\etcdctl get stock:3:14 --write-out=fields

# macOS y Linux
./etcdctl endpoint status --write-out=table
./etcdctl put stock:3:14 1
./etcdctl get stock:3:14 --write-out=fields
```

1. Busca la columna `IS LEADER` (hay un `true`) y `RAFT TERM` (el término, igual en los tres). En el resultado de `get` mira `CreateRevision`, `ModRevision` y `Version`; repite el `put` con otro valor y vuelve a mirar.
2. **El cerrojo.** En L1 pide el cerrojo `cerrojo/pastel`: imprime el nombre de una clave y se queda **sosteniéndolo**. En C mira qué hay bajo ese prefijo. Luego en L2 pide el mismo cerrojo: se queda esperando. En C vuelve a mirar. Por último, Ctrl+C en L1.

```
# Windows (PowerShell)
.\etcdctl lock cerrojo/pastel
.\etcdctl get --prefix cerrojo/pastel --write-out=fields

# macOS y Linux
./etcdctl lock cerrojo/pastel
./etcdctl get --prefix cerrojo/pastel --write-out=fields
```

3. **Apaga al líder.** Con Ctrl+C en la terminal del miembro que era líder, vuelve a pedir el estado en C. El punto del extremo caído muestra un error y los otros dos muestran un nuevo líder.
4. **Apaga un segundo miembro** (queda uno solo, sin mayoría). En C, escribe y lee con un plazo corto, y después lee en modo local:

```
# Windows (PowerShell)
.\etcdctl --command-timeout=3s put stock:3:14 0
.\etcdctl --command-timeout=3s get stock:3:14
.\etcdctl --command-timeout=3s get stock:3:14 --consistency=s

# macOS y Linux
./etcdctl --command-timeout=3s put stock:3:14 0
./etcdctl --command-timeout=3s get stock:3:14
./etcdctl --command-timeout=3s get stock:3:14 --consistency=s
```

5. Vuelve a lanzar, con exactamente el mismo comando, uno de los dos miembros apagados (reutiliza su directorio de datos) y repite el `put`. Al terminar, cierra los miembros con Ctrl+C.

**Qué observar:** en el paso 2, que la clave del cerrojo tiene la forma `cerrojo/pastel/<número de arriendo>` y que su `CreateRevision` es el **token de cercado**: la de L2 tiene una revisión mayor que la de L1, y cuando L1 se va, L2 ya no espera y la única clave que queda es la suya (en tu clúster los números serán otros, no 33 y 34). En el paso 3, que el `RAFT TERM` sube en uno y que `IS LEADER` cambió de fila: la elección del capítulo 9, con el tiempo de espera de elección por omisión de etcd, de 1 segundo. En el paso 4, que con un solo miembro vivo (sin mayoría) el `put` **falla** y que el `get` normal también: etcd prefiere no contestar a contestar un dato posiblemente viejo (la lectura linealizable necesita a la mayoría); solo el `get` con `--consistency=s` contesta, desde la copia local, y puede devolver un valor atrasado. Es el teorema **CAP** (*Consistency, Availability, Partition tolerance*), con un clúster que tú puedes romper. En el paso 5, que el miembro que vuelve recupera el estado y que el `put` funciona otra vez en cuanto hay mayoría.

## MapReduce (2004) como caso: mover el cómputo a los datos y reejecutar tareas fallidas

Después del almacenamiento, el cómputo. El problema que atacó **MapReduce** (Dean y Ghemawat, 2004) es contar, ordenar o resumir terabytes de datos repartidos en miles de máquinas, **sin que el programador piense en fallas**. La idea es obligarle a escribir solo dos funciones puras:

- `map(clave, valor)` lee un trozo de la entrada y emite pares intermedios `(clave', valor')`. Para contar palabras, emite `(palabra, 1)` por cada palabra.
- `reduce(clave', lista de valores)` combina todos los valores de una misma clave intermedia. Para contar palabras, los suma.

Entre las dos, el sistema hace el **reparto** (*shuffle*): decide qué trabajador de `reduce` recibe cada clave con `hash(clave') mod R`, el mismo reparto por *hash* del capítulo 6, de modo que todos los pares de «café» llegan al mismo lugar. Dos ideas hacen práctico el esquema. **Mover el cómputo a los datos**: el maestro intenta que cada `map` corra en la máquina (o el rack) que ya tiene su trozo de entrada en GFS, para que la red no sea el cuello de botella. Y **funciones deterministas**: como `map` y `reduce` no tienen efectos fuera de su salida, ejecutarlas dos veces da lo mismo, y repetir una tarea es siempre seguro. Es la idempotencia del capítulo 1, impuesta por el modelo.

*Diagrama: **MapReduce contando palabras.** Ocho fragmentos de entrada (`F0`–`F7`) se reparten entre cuatro trabajadores de map, que guardan la salida en su **disco local**. `hash(palabra) mod 4` envía cada par a uno de cuatro trabajadores de reduce (`R0`–`R3`), que escriben sus archivos en el sistema de archivos común. Si `w3` cae, sus mapas se repiten aunque hubieran terminado, porque su disco se perdió; los reduce ya terminados no.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-5))

El tratamiento de fallas es la parte que más enseña. El maestro **sondea** cada trabajador periódicamente (otro detector de fallas con tiempo de espera). Si uno no contesta, sus tareas **en curso** vuelven a la cola. Y aquí la asimetría: las tareas de `map` que ya terminó **también se repiten**, porque su salida estaba en el disco local de una máquina que ya no responde; las de `reduce` ya terminadas **no**, porque escribieron en el sistema de archivos común. Para que la repetición no deje basura ni duplicados, cada tarea escribe en un archivo temporal y lo renombra de forma atómica al terminar: si dos copias de una tarea terminan, el último renombrado gana con el mismo contenido. Por último, las **tareas de respaldo** (*backup tasks*) atacan al «rezagado» (*straggler*): una máquina lenta, no caída, que retrasa el final. Cuando el trabajo está casi terminado, el maestro lanza copias de las tareas que faltan en otras máquinas y se queda con la primera que acabe.

El laboratorio reproduce el esquema: apaga a `w3` y mira qué se repite.

> **Laboratorio interactivo: MapReduce en la página: cuenta palabras con cuatro trabajadores, apaga uno a la mitad y mira cómo se reasignan sus tareas**
>
> Cada map dura 3 pasos y cada reduce, 2; sin fallas, el trabajo termina en el paso 8. Aprieta «Paso» cuatro veces, elige `w3` y aprieta «Apagar ahora». El maestro tarda 2 pasos en notarlo, luego repite los dos mapas de `w3` (el que estaba en curso y el que ya había terminado) y el trabajo termina en el paso 13. Compara el resultado con el conteo directo: coincide palabra por palabra. Prueba apagar a otro trabajador, o a `w3` durante los reduce (pasos 6 y 7): sigue repitiendo mapas, porque sus salidas intermedias vivían en el disco local del caído. Apágalo después del paso 8 y ya no hay nada que repetir.
>
> Cada map dura 3 pasos y cada reduce, 2. Los reduce empiezan cuando todos los map están hechos. El maestro tarda 2 pasos en notar que un trabajador no responde (así lo hace el artículo de MapReduce: pregunta cada cierto tiempo). Los map terminados guardan su salida en el disco local del trabajador; los reduce escriben en el sistema de archivos común. Es un modelo simplificado de los pasos y de los tiempos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-lab-1

Lo que MapReduce no resuelve es lo que vino después. Su modelo en dos etapas, con cada paso escribiendo a disco, es lento para algoritmos iterativos; los motores que le siguieron (Spark, Flink) mantienen los datos en memoria y encadenan etapas, y se tratan en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/07-procesamiento-distribuido.html). Conservan, sin embargo, la lección de fondo: un cálculo distribuido sobrevive a las fallas si sus tareas son deterministas y se pueden repetir.

### Práctica (en la terminal): Un MapReduce de juguete con procesos de Python: mata una tarea a la mitad y mira cómo se repite

Vas a contar las palabras de ocho fragmentos con un maestro y varios procesos trabajadores. Uno de los trabajadores muere a mitad de su tarea (se simula con una salida brusca) y el maestro la repite. Guarda este programa como `mapreduce.py` en la carpeta `distribuidos` (la misma de la práctica anterior; si no la creaste, créala). Necesitas Python 3; no hace falta instalar nada.

```
import json
import os
import sys
from collections import Counter
from multiprocessing import Process

ENTRADA = [
    "el café sale caliente y el café frío sale con hielo",
    "la app guarda el carrito y el carrito vive en el almacén",
    "un nodo se cae y otro nodo responde por el nodo caído",
    "el cliente pide café y el cliente paga con puntos",
    "la caja de Mirador vende el último pastel de zanahoria",
    "el almacén guarda tres copias y cada copia guarda el carrito",
    "si el nodo no responde el cliente reintenta con la misma clave",
    "el café y el pastel salen de la caja de Mirador",
]
R = 4
CARPETA = "salida_mapreduce"

def reparto(palabra):
    h = 0
    for c in palabra:
        h = (h * 31 + ord(c)) & 0xFFFFFFFF
    return h % R

def tarea_map(i, intento, morir):
    cuentas = [Counter() for _ in range(R)]
    for palabra in ENTRADA[i].split():
        cuentas[reparto(palabra)][palabra] += 1
    for r in range(R):
        temporal = f"{CARPETA}/map-{i}-{r}.tmp{os.getpid()}"
        with open(temporal, "w", encoding="utf-8") as f:
            json.dump(cuentas[r], f, ensure_ascii=False)
            if morir and intento == 1:
                f.flush()
                os._exit(1)               # muere a mitad: queda un temporal a medias
        os.replace(temporal, f"{CARPETA}/map-{i}-{r}.json")   # renombrado atómico

def tarea_reduce(r):
    total = Counter()
    for i in range(len(ENTRADA)):
        with open(f"{CARPETA}/map-{i}-{r}.json", encoding="utf-8") as f:
            total.update(json.load(f))
    temporal = f"{CARPETA}/part-{r}.tmp"
    with open(temporal, "w", encoding="utf-8") as f:
        json.dump(total, f, ensure_ascii=False)
    os.replace(temporal, f"{CARPETA}/part-{r}.json")

if __name__ == "__main__":
    falla = int(sys.argv[1]) if len(sys.argv) > 1 else -1   # qué mapa muere en su primer intento
    os.makedirs(CARPETA, exist_ok=True)
    for archivo in os.listdir(CARPETA):
        os.remove(os.path.join(CARPETA, archivo))
    print("fase map")
    for i in range(len(ENTRADA)):
        intento = 0
        while True:
            intento += 1
            p = Process(target=tarea_map, args=(i, intento, i == falla))
            p.start()
            p.join()
            if p.exitcode == 0:
                print(f"  map {i}: terminó en el intento {intento}")
                break
            print(f"  map {i}: el trabajador murió (código {p.exitcode}); el maestro la repite")
    print("fase reduce")
    for r in range(R):
        p = Process(target=tarea_reduce, args=(r,))
        p.start()
        p.join()
        print(f"  reduce {r}: terminó")
    total = Counter()
    for r in range(R):
        with open(f"{CARPETA}/part-{r}.json", encoding="utf-8") as f:
            total.update(json.load(f))
    directo = Counter(p for t in ENTRADA for p in t.split())
    print("temporales a medias que quedaron:", sum(1 for a in os.listdir(CARPETA) if ".tmp" in a))
    print("palabras distintas:", len(total), "· total de palabras:", sum(total.values()))
    print("¿coincide con el conteo directo?", total == directo)
    print("las tres más frecuentes:", total.most_common(3))
```

```
# Windows (PowerShell)
cd $HOME\distribuidos
python mapreduce.py
python mapreduce.py 2

# macOS y Linux
cd ~/distribuidos
python3 mapreduce.py
python3 mapreduce.py 2
```

1. La primera corrida no falla. En la segunda, el mapa 2 muere en su primer intento.
2. Cambia el número (`4`, `7`) y mira otra vez. Después, tras una corrida con falla, abre la carpeta `salida_mapreduce` y busca el archivo temporal huérfano (`map-2-0.tmp` seguido de un número).

**Qué observar:** que sin fallas hay 8 mapas que terminan en el intento 1, 4 reduces, **44 palabras distintas, 89 en total** y «el» (15 veces), «y» (6) y «nodo» (4) a la cabeza; que con la falla el maestro anuncia que el mapa 2 murió y que termina en el intento 2, y que el resultado final es **idéntico**. Los temporales a medias que quedan son basura, pero nadie los lee, porque el reduce solo abre los archivos terminados con el renombrado atómico: esa es la razón de que repetir una tarea sea seguro. Si un mapa escribiera directo en su archivo final y muriera a mitad de la escritura, el reduce podría leer un archivo truncado: por eso cada intento escribe aparte y renombra al terminar.

## Comprobar: verificación de linealizabilidad, inyección de fallas, Jepsen y especificaciones en TLA+

Con todo lo anterior surge la pregunta práctica: ¿cómo sé que *mi* sistema (o el que voy a comprar) hace lo que dice? Las pruebas unitarias no sirven: las fallas que importan dependen del orden y del momento en que llegan los mensajes. Hay tres familias de respuesta, de menos a más rigor.

**Inyección de fallas.** La idea más simple: provocar las fallas a propósito. Apagar procesos al azar (Chaos Monkey, de Netflix, popularizó esto con instancias completas), cortar la red entre nodos, retrasar paquetes, desfasar relojes. Un sistema que nunca se ha visto fallar no sabe fallar bien.

**Probar con historiales: Jepsen.** Kyle Kingsbury llevó la inyección a una práctica sistemática con **Jepsen**: un banco de pruebas que arma un clúster, lanza clientes concurrentes que leen y escriben, inyecta fallas con un **nemesis** (particiones, caídas, relojes) y registra un **historial**: la lista de operaciones, cada una con su instante de invocación y de respuesta, y si terminó bien, falló o quedó indeterminada. Después, un **verificador** decide si ese historial es compatible con lo que el sistema promete. Para una promesa de linealizabilidad ([capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html)), el verificador busca un orden lineal de las operaciones que respete el tiempo real y haga que cada lectura vea la última escritura anterior. Si no existe, el historial es una **prueba**: un contraejemplo concreto de una violación. Las operaciones **indeterminadas** (la escritura cuya respuesta nunca llegó) se tratan como «quizá ocurrió, en algún momento»: es la incertidumbre del capítulo 1 hecha regla de verificación. Jepsen ha encontrado errores de este tipo en muchas bases de datos conocidas, y sus informes públicos se leen como un catálogo de ideas del curso mal aplicadas.

*Diagrama: **Una prueba tipo Jepsen.** Un generador crea operaciones con valores únicos para los clientes `c1`, `c2` y `c3`; los clientes las envían al sistema (tres nodos); un nemesis corta la red, apaga nodos y desfasa relojes; cada cliente anota en el historial la invocación y la respuesta de cada operación; el verificador lee el historial y decide si existe un orden lineal que lo explique o devuelve un contraejemplo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-diagrama-6))

Buscar ese orden es un problema difícil: verificar la linealizabilidad de un historial es **NP-completo**, sin una forma rápida conocida de resolverlo en general (Gibbons y Korach, 1997). En la práctica se usan búsquedas con memoria (el algoritmo de Wing y Gong y sus mejoras, en bibliotecas como Knossos o Porcupine) que funcionan bien mientras pocas operaciones estén en vuelo a la vez, y para transacciones, el verificador Elle infiere los ciclos de dependencias en vez de buscar un orden. Y se escriben los valores todos distintos para saber de qué escritura viene cada lectura.

El segundo laboratorio es un mini Jepsen contra un registro simulado, con cuatro implementaciones del almacén. Empieza con la primera (Raft con la lectura del líder sin confirmar), con la semilla por omisión: el verificador mostrará una lectura imposible. Después cambia a la segunda y compara.

> **Laboratorio interactivo: Un mini Jepsen: corre clientes contra el almacén del curso, inyecta particiones y deja que el verificador busque una lectura imposible**
>
> Tres clientes leen y escriben el registro `x` mientras una partición aísla a `n1`. Con «Raft: el líder responde las lecturas sin confirmar» y la semilla 7, `c1` completa la escritura `w5` (a los 244 ms) y después `c3` lee 4 de `n3` (de 411 a 413 ms): `n3` es el líder nuevo y todavía no confirmó ninguna entrada de su término, así que responde con un estado atrasado. El verificador marca en rojo esa primera lectura que ningún orden explica y lista lo que ya había terminado, con las escrituras a la vista. Cambia a «el líder confirma con la mayoría»: el historial es linealizable, a costa de operaciones sin respuesta durante la elección. Mueve el inicio y la duración de la partición, prueba «Otra semilla», y mira que la implementación «un líder con seguidores asíncronos» falla con algunas semillas (por ejemplo la 9) incluso sin partición. La implementación sin líder con R = W = 2 solo falla con algunas semillas (por ejemplo la 84): R + W > N no garantiza la linealizabilidad.
>
> Tres clientes (c1 habla con n1, c2 con n2 y c3 con n3) leen y escriben un único registro `x`, que empieza en 0; cada escritura lleva un valor distinto (1, 2, 3…). El «nemesis» corta a n1 del resto durante el intervalo elegido. Una barra con línea discontinua es una operación que no recibió respuesta a tiempo (100 ms): para una escritura, el resultado es incierto; el verificador acepta que se aplicó o que no. Las latencias, las elecciones (150 a 300 ms, latido de 50 ms) y los clientes son un modelo simplificado y determinista; la semilla fija el azar. El verificador busca un orden lineal que respete el tiempo real, con una búsqueda con memoria (Wing y Gong). Si no existe, busca el primer instante en que el historial deja de ser explicable.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html#13-lab-2

Estos verificadores prueban **ejecuciones**: encuentran errores, pero un historial sin violaciones no demuestra que no existan. Para razonar sobre **todas** las ejecuciones se escriben **especificaciones formales**. **TLA+**, de Leslie Lamport, describe un sistema como una máquina de estados y sus propiedades de seguridad y de vivacidad como fórmulas de lógica temporal, que un verificador de modelos explora exhaustivamente para tamaños pequeños (la lógica temporal y la verificación de modelos están en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/11-modal-y-temporal.html) y [su capítulo 12](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html)). Su caso más citado es el de Amazon Web Services (Newcombe y otros, publicado en 2015): ingenieros que escribieron especificaciones de servicios como S3 y DynamoDB y encontraron errores sutiles que ninguna prueba habría hallado, de los que necesitan una secuencia de más de treinta pasos. Raft también tiene una especificación en TLA+ escrita por su autor. La enseñanza es de costo-beneficio: especificar a mano cuesta, y por eso se reserva para los protocolos donde un error sale carísimo (el consenso, la replicación, la confirmación de transacciones), mientras que Jepsen y la inyección de fallas cubren el sistema completo.

> **Un caso real.** Un equipo de plataforma adopta una base distribuida y, antes de poner en ella las sesiones, escribe una prueba al estilo de Jepsen: tres clientes que actualizan un registro y un guion que corta la red un minuto. La prueba halla que, al restablecerse la red, una lectura devolvía un valor ya sustituido una vez de cada mil. El proveedor lo confirma y recomienda otro nivel de lectura. El equipo no se enteró en producción: inyectó la falla a propósito.

> **En la práctica.** Antes de adoptar un sistema distribuido, escribe la lista de lo que **promete** (linealizable, causal, eventual; qué pasa con una partición) y comprueba una por una con una prueba que corta la red, apaga nodos y desfasa relojes. Después, vuelve a correr esa prueba en cada actualización mayor. Y para tu propio código, lo mismo: lo que no se ha visto fallar no se sabe que falla bien. El capítulo 14 convierte esta lista en instrucciones para un asistente de inteligencia artificial.

Para cerrar, la tabla que resume el capítulo. Cada sistema es una combinación de las mismas pocas piezas:

| Sistema | Particiona | Replica | Coordina / consenso | Qué cede |
|---|---|---|---|---|
| GFS / HDFS | fragmentos de 64 MB (128 MB en HDFS) | 3 réplicas; GFS: primario con arriendo, HDFS: tubería de escritura | maestro único (en HDFS, con réplica) | consistencia relajada, duplicados |
| Dynamo / Cassandra | *hashing* consistente | sin líder, quórum | sin consenso (Paxos solo en transacciones ligeras de Cassandra) | linealizabilidad, a favor de disponibilidad |
| Bigtable | por rango (tablets) | la de GFS | Chubby (Paxos) elige y registra | disponibilidad breve al mover un tablet |
| Spanner | por rango, grupos | Paxos por partición | confirmación en dos fases (2PC) entre grupos + TrueTime | latencia: la espera de confirmación |
| ZooKeeper / etcd | no particionan | consenso (ZAB / Raft) | son el consenso | tamaño: pocos datos, pocos nodos |
| MapReduce | por fragmentos de entrada | las de GFS | maestro que repite tareas | latencia, a favor de rendimiento |

## La idea clave

Los sistemas reales son **combinaciones de las mismas piezas**: particionar (por *hash* con anillo, o por rango con tablets), replicar (con líder, sin líder, o con consenso por partición) y aceptar que algo siempre está fallando. GFS pone un maestro que solo da direcciones y un primario por fragmento; Dynamo y Cassandra renuncian a la consistencia fuerte para no rechazar nunca una escritura; Bigtable y Spanner parten por rango y, en Spanner, ponen consenso en cada partición; ZooKeeper y etcd son el consenso hecho servicio, con cerrojos que deben llevar un token de cercado; MapReduce sobrevive a las fallas porque sus tareas son deterministas y se repiten. Y todo sistema se comprueba con fallas inyectadas, historiales verificados y, donde un error sale caro, una especificación formal.

## Pruébate

### Pruébate

- **En GFS, ¿por qué el maestro no se convierte en el cuello de botella aunque haya un solo maestro?**
  Respuesta: Porque los datos nunca pasan por él: solo responde dónde está cada fragmento, y los clientes leen y escriben directo con los servidores de fragmentos. El primario con arriendo fija el orden de las escrituras de un fragmento sin molestar al maestro.
- **Con N = 3, R = 2 y W = 2, ¿por qué Dynamo devuelve a veces dos valores «hermanos»?**
  Respuesta: Porque dos escrituras concurrentes (sin relación de «ocurrió antes» en sus relojes vectoriales) no se pueden ordenar. En vez de descartar una al azar, devuelve las dos y la aplicación las reúne, por ejemplo con la unión de los productos del carrito.
- **En un cerrojo sobre etcd, ¿por qué no basta con que el dueño crea que lo es mientras no ha vencido su arriendo?**
  Respuesta: Porque un proceso pausado puede despertar después de que el arriendo venció y otro tomó el cerrojo, sin darse cuenta. Hay que usar la revisión de la clave como token de cercado y que quien guarda el dato rechace los tokens menores al más alto que ya vio.
- **Si un trabajador de MapReduce cae después de terminar un `map`, ¿por qué hay que repetirlo, pero un `reduce` terminado no?**
  Respuesta: Porque la salida del map está en el disco local de la máquina caída y se perdió, y otros reduce todavía la necesitan; la del reduce está ya en el sistema de archivos común.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa «read-index» y «lease read» en las lecturas de Raft de etcd, y en qué se diferencian en la seguridad ante relojes desfasados?
   Pista: busca «etcd linearizable read ReadIndex lease read».
2. ¿Cómo evitó Colossus las limitaciones de un maestro único de GFS?
   Pista: busca «Colossus Google file system successor metadata Bigtable».
3. ¿Qué anomalías puede detectar el verificador Elle en una base de datos transaccional que un verificador de linealizabilidad no ve?
   Pista: busca «Elle Jepsen transactional anomalies G-single».
4. ¿Qué es la simulación determinista (como la de FoundationDB) y qué ventaja tiene frente a inyectar fallas en máquinas reales?
   Pista: busca «FoundationDB deterministic simulation testing».

## Para saber más

### Para saber más

- [The Google File System](https://research.google.com/archive/gfs-sosp2003.pdf) · Ghemawat, Gobioff y Leung (2003), en inglés
- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · DeCandia y otros (2007), en inglés
- [Bigtable: A Distributed Storage System for Structured Data](https://research.google.com/archive/bigtable-osdi06.pdf) · Chang y otros (2006), en inglés
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf) · Corbett y otros (2012), en inglés
- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google.com/archive/mapreduce-osdi04.pdf) · Dean y Ghemawat (2004), en inglés
- [ZooKeeper: Wait-free coordination for Internet-scale systems](https://www.usenix.org/legacy/event/atc10/tech/full_papers/Hunt.pdf) · Hunt y otros (2010), en inglés
- [Documentación de etcd](https://etcd.io/docs/) · el servicio de coordinación de las prácticas, en inglés
- [Jepsen](https://jepsen.io/) · análisis públicos de bases de datos distribuidas, con sus historiales, en inglés
- [Learn TLA+](https://learntla.com/) · una introducción práctica a la especificación formal, en inglés
