# Sistemas distribuidos

> Muchas máquinas que se comportan como una sola: fallas, relojes de Lamport y vectoriales, replicación, consistencia, CAP, consenso con Paxos y Raft, transacciones distribuidas y CRDT, con un almacén clave-valor replicado que se ve funcionar.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/sistemas-distribuidos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Por qué es difícil

Sin memoria compartida ni reloj común, y con fallas parciales: el modelo del mundo en que trabaja todo el curso.

### 01. Qué es un sistema distribuido y por qué cuesta tanto

Fallas parciales, la red que miente y el almacén clave-valor que recorre el curso, en su versión de un solo nodo.

- Por qué distribuir: tolerar fallas, crecer y acercarse al usuario
- Las falacias de la computación distribuida (Deutsch, 1994)
- La falla parcial: una parte funciona y otra no, y no sabes cuál
- Llamadas remotas: semántica de a lo sumo una vez, al menos una vez y exactamente una vez (gRPC y el diseño de APIs están en Backend y APIs)
- Idempotencia: la herramienta para reintentar sin miedo
- El almacén clave-valor, versión 1: un nodo, `get` y `put`, y lo que pasa si se cae

**Laboratorios**

- Un cliente y un servidor con una red que pierde y retrasa mensajes: reintenta un `put` y mira cuándo se aplica dos veces
- Un tiempo de espera ajustable: súbelo y bájalo y mira cuántas veces el cliente declara caído un servidor que solo estaba lento

**La idea clave:** Desde afuera, un nodo caído y uno lento se ven igual; todo diseño distribuido parte de esa incertidumbre.

### 02. Modelos de sistema: tiempo, fallas e imposibilidades

Síncrono, asíncrono y parcialmente síncrono; caídas, omisiones y fallas bizantinas; los dos generales y el teorema FLP.

- Modelos de tiempo: síncrono, asíncrono y parcialmente síncrono (Dwork, Lynch y Stockmeyer)
- Modelos de falla: caída, caída con recuperación, omisión y bizantina
- Seguridad y vivacidad: lo que nunca debe pasar y lo que alguna vez debe pasar
- El problema de los dos generales y su demostración de imposibilidad
- Detectores de fallas: completitud y precisión (Chandra y Toueg)
- El teorema FLP (1985): no hay consenso determinista en un sistema asíncrono con una sola caída, con la demostración

**Laboratorios**

- Los dos generales: envía mensajeros por un valle donde algunos se pierden y comprueba que ningún número de acuses da certeza
- Un detector de fallas por latidos: cambia el periodo y el tiempo de espera y mira el compromiso entre detectar rápido y acusar en falso

**La idea clave:** Antes de diseñar un algoritmo, se fija el modelo: qué puede fallar y qué se sabe del tiempo; FLP dice qué es imposible sin supuestos.

### 03. Tiempo y relojes: físicos, de Lamport y vectoriales

Por qué no basta la hora del sistema, la relación «ocurrió antes» y los relojes que la capturan.

- Relojes físicos: deriva, sincronización con el algoritmo de Cristian y NTP (NTP explicado para todos está en Cómo funciona un telco)
- Por qué «el último que escribe gana» con la hora del sistema pierde datos
- La relación «ocurrió antes» de Lamport (1978)
- Relojes de Lamport: un orden total consistente con la causalidad
- Relojes vectoriales: detectar la concurrencia, con la demostración de que caracterizan la causalidad
- Relojes híbridos (HLC) y la incertidumbre acotada de TrueTime

**Laboratorios**

- Un diagrama espacio-tiempo con tres procesos: agrega eventos y mensajes y mira los relojes de Lamport y vectoriales de cada uno
- Escoge dos eventos y deja que el laboratorio diga, con los vectores, si uno ocurrió antes que el otro o si son concurrentes

**La idea clave:** En un sistema distribuido no importa qué hora era, sino qué pudo haber causado qué.

### 04. Difusión, orden de mensajes y estado global

Difusión confiable, FIFO, causal y total; los protocolos de rumor y la instantánea de Chandy y Lamport.

- Difusión confiable: que todos reciban o nadie reciba
- Órdenes de entrega: FIFO, causal y total
- Difusión causal con relojes vectoriales
- Difusión de orden total y su equivalencia con el consenso
- Protocolos de rumor (*gossip*): difundir en O(log n) rondas
- La instantánea de Chandy y Lamport (1985): un estado global consistente sin detener el sistema

**Laboratorios**

- Tres órdenes de entrega lado a lado: envía mensajes con retardos al azar y mira dónde se viola cada orden
- Rumor en una red de cien nodos: cambia el número de vecinos por ronda y mira la curva de cuántos ya saben

**La idea clave:** El orden de entrega es una garantía que se paga: FIFO es barato, causal cuesta vectores y total cuesta un consenso.

## Parte 2 · Copiar y repartir

Tener los datos en varias máquinas para que aguanten fallas y crezcan, y decidir qué ve cada cliente.

### 05. Replicación: líder, varios líderes o ninguno

Replicación con líder, multilíder y sin líder al estilo Dynamo, con quórums y reparación.

- Para qué replicar: disponibilidad, durabilidad y lectura cerca del usuario
- Un líder y seguidores: replicación síncrona y asíncrona, y el retraso de réplica
- Conmutación por error y el cerebro dividido
- Varios líderes: conflictos de escritura y cómo resolverlos
- Sin líder: quórums con R + W > N y por qué no basta para la linealizabilidad
- Reparación en lectura, antientropía y árboles de Merkle
- El almacén clave-valor, versión 2: tres réplicas con quórum

**Laboratorios**

- Quórums: cambia N, R y W, apaga réplicas y mira qué lecturas devuelven el valor viejo
- Cerebro dividido: corta la red entre el líder y los seguidores, deja que se elija otro y mira las dos escrituras que chocan

**La idea clave:** Un quórum de lectura y uno de escritura que se solapan garantizan que la lectura toque al menos una réplica con el último valor.

### 06. Particionado: repartir los datos entre muchas máquinas

Particionar por rango o por *hash*, el *hashing* consistente, el rebalanceo y las particiones calientes.

- Por qué particionar: más datos y más carga de los que caben en un nodo
- Por rango de claves y por *hash*: consultas por rango frente a carga pareja
- *Hashing* consistente (Karger y otros, 1997) y los nodos virtuales
- Rebalancear sin detener el sistema
- Claves calientes y cómo repartirlas
- Encaminar una petición: quién sabe dónde está cada clave
- El almacén clave-valor, versión 3: particiones replicadas

**Laboratorios**

- Un anillo de *hashing* consistente: agrega y quita nodos y mira qué fracción de las claves se mueve, comparada con `hash mod N`
- Cambia el número de nodos virtuales y mira cómo se empareja la carga entre los servidores

**La idea clave:** Con *hashing* consistente, agregar un nodo mueve solo la fracción de claves que le toca, no todas.

### 07. Modelos de consistencia, CAP y PACELC

Linealizabilidad, consistencia secuencial, causal y eventual, y el teorema CAP con su demostración.

- Qué promete una base de datos cuando dice «consistente»: la confusión de nombres
- Linealizabilidad (Herlihy y Wing): como si hubiera una sola copia
- Consistencia secuencial, causal y eventual
- Garantías de sesión: leer lo que escribí, lecturas monótonas
- El teorema CAP: la conjetura de Brewer y la demostración de Gilbert y Lynch (2002)
- PACELC: sin partición también se elige entre latencia y consistencia
- Aislamiento de transacciones frente a consistencia de réplicas (el aislamiento a fondo está en Bases de datos)

**Laboratorios**

- Un historial de lecturas y escrituras de varios clientes: decide si es linealizable y deja que el verificador muestre el orden que lo justifica o el que lo contradice
- CAP en vivo: parte el clúster en dos y elige entre rechazar escrituras o aceptarlas en ambos lados, y mira lo que ve cada cliente

**La idea clave:** Durante una partición se elige entre responder y responder lo correcto; fuera de ella, entre rapidez y consistencia.

## Parte 3 · Ponerse de acuerdo

Consenso, el problema central: elegir un valor entre máquinas que fallan, y lo que se construye encima.

### 08. El consenso y Paxos

Qué es el consenso, por qué es equivalente a un log replicado y cómo lo resuelve Paxos.

- El problema: acuerdo, validez y terminación
- Máquinas de estado replicadas: consenso sobre cada entrada de un log
- Quórums de mayoría y por qué hacen falta 2f + 1 nodos para tolerar f caídas
- Paxos de un solo valor (Lamport): preparar, prometer, aceptar
- La demostración de seguridad de Paxos
- Multi-Paxos: un líder estable para muchas decisiones
- Cómo esquiva Paxos a FLP: seguridad siempre, vivacidad cuando la red se porta bien

**Laboratorios**

- Paxos paso a paso con tres aceptadores: elige qué mensajes llegan y en qué orden, y comprueba que nunca se eligen dos valores
- Dos proponentes que se interrumpen: provoca el bloqueo vivo y resuélvelo con un líder

**La idea clave:** Dos mayorías siempre se cruzan; Paxos usa ese nodo común para que una decisión nunca se contradiga.

### 09. Raft: consenso que se puede entender

Elección de líder, replicación del log, las reglas de seguridad y los cambios de membresía, en el almacén clave-valor.

- Diseñado para entenderse (Ongaro y Ousterhout, 2014)
- Términos y elección de líder con tiempos de espera al azar
- Replicación del log y la regla de confirmación
- Seguridad: la propiedad de coincidencia del log y la de completitud del líder
- Instantáneas y compactación del log
- Cambios de membresía sin perder la mayoría
- Lecturas linealizables: confirmar el liderazgo o usar arriendos
- El almacén clave-valor, versión 4: replicado con Raft (etcd y Consul como casos)

**Laboratorios**

- Un clúster Raft de cinco nodos: apaga el líder, corta enlaces y mira la elección, los términos y el log de cada nodo
- Provoca una partición que deje al líder viejo en minoría y comprueba que sus escrituras nunca se confirman
- Cambia el rango de los tiempos de espera de elección y mira cuántas elecciones fallidas hay antes de tener líder

**La idea clave:** Un solo líder por término y un log que solo fluye del líder a los seguidores: la sencillez es la que da la seguridad.

### 10. Tolerancia a fallas bizantinas: cuando un nodo miente

El problema de los generales bizantinos, la cota 3f + 1, PBFT y el consenso de Nakamoto como caso.

- Los generales bizantinos (Lamport, Shostak y Pease, 1982)
- Por qué hacen falta 3f + 1 nodos, con la demostración para tres generales
- Firmas que ayudan: el problema con mensajes firmados (las firmas digitales están en Criptografía)
- PBFT (Castro y Liskov, 1999): pre-preparar, preparar, confirmar
- El consenso de Nakamoto: prueba de trabajo y finalidad probabilística
- Cuándo hace falta tolerancia bizantina y cuándo basta con Raft

**Laboratorios**

- Tres generales y un traidor: elige qué mensajes manda el traidor y comprueba que los leales no pueden ponerse de acuerdo
- PBFT con cuatro réplicas: haz que una mienta en cada fase y mira cómo las otras tres llegan igual a la misma decisión

**La idea clave:** Para tolerar f nodos que mienten hacen falta más de 3f, porque los honestos deben superar a los mentirosos incluso entre los que responden.

### 11. Transacciones distribuidas: confirmar en varias particiones

La confirmación en dos fases, su bloqueo, la de tres fases y cómo lo resuelven Spanner, Percolator y Calvin.

- El problema: una transacción que toca dos particiones
- Confirmación en dos fases (2PC) y el coordinador que se cae
- Confirmación en tres fases y por qué casi no se usa
- 2PC sobre grupos Raft: el coordinador que no puede caerse
- Spanner: TrueTime y la espera de confirmación para tener linealizabilidad externa
- Percolator y las transacciones con marcas de tiempo; Calvin y el orden determinista
- Sagas entre servicios en una línea: están en Backend y APIs

**Laboratorios**

- 2PC animado: apaga el coordinador después de preparar y mira cómo los participantes quedan bloqueados con los cerrojos tomados
- La espera de confirmación de Spanner: cambia la incertidumbre del reloj y mira cuánto tarda cada transacción
- El almacén clave-valor, versión 5: una transferencia entre dos particiones que siempre queda completa o no ocurre

**La idea clave:** Confirmar en varias partes exige votar primero y decidir después; si quien decide puede caerse, la decisión misma debe estar replicada.

### 12. CRDT: datos que convergen sin coordinarse

Tipos de datos replicados sin conflicto: contadores, registros, conjuntos y edición colaborativa de texto.

- Cuando no se puede esperar al consenso: sin conexión y en varias regiones
- Consistencia eventual fuerte (Shapiro y otros, 2011)
- CRDT basados en estado: semirretículos y la unión que siempre converge
- CRDT basados en operaciones: operaciones que conmutan
- Contadores, registros «el último gana» y el conjunto con marcas observadas (OR-Set)
- Texto colaborativo: RGA, Automerge y Yjs
- El costo: metadatos que crecen y la recolección de basura

**Laboratorios**

- Tres réplicas de un contador y de un conjunto: edita sin conexión, sincroniza en cualquier orden y mira que todas llegan al mismo estado
- Dos personas editan la misma frase sin red: reconéctalas y mira cómo el CRDT de texto mezcla las ediciones

**La idea clave:** Si la unión de estados es conmutativa, asociativa e idempotente, las réplicas convergen sin importar el orden ni las repeticiones.

## Parte 4 · Sistemas reales y producción

Cómo se combinan las piezas en los sistemas que se usan, cómo se comprueban y cómo se pide código que aguante.

### 13. Sistemas reales: almacenamiento, coordinación y procesamiento

GFS, Dynamo, Bigtable, ZooKeeper y MapReduce leídos con las ideas del curso, y cómo se comprueba que un sistema distribuido es correcto.

- Sistemas de archivos distribuidos: GFS y HDFS, el maestro y los fragmentos
- Dynamo y Cassandra: sin líder, *hashing* consistente y relojes vectoriales
- Bigtable y Spanner: particiones por rango y consenso por partición
- Servicios de coordinación: ZooKeeper y etcd, cerrojos y elección de líder
- MapReduce (2004) como caso: mover el cómputo a los datos y reejecutar tareas fallidas (Spark y los *pipelines* de datos están en Ingeniería de datos)
- Comprobar: verificación de linealizabilidad, inyección de fallas, Jepsen y especificaciones en TLA+ (la lógica temporal está en Lógica simbólica)

**Laboratorios**

- MapReduce en la página: cuenta palabras con cuatro trabajadores, apaga uno a la mitad y mira cómo se reasignan sus tareas
- Un mini Jepsen: corre clientes contra el almacén del curso, inyecta particiones y deja que el verificador busque una lectura imposible

**La idea clave:** Los sistemas reales son combinaciones de las mismas piezas: particionar, replicar con consenso y tolerar que algo siempre está fallando.

### 14. Prompts para generar código distribuido de producción

Qué pedirle a un asistente de IA para que el código entre servicios tenga plazos, reintentos idempotentes, cerrojos seguros y pruebas con fallas, y no sea una demo.

- La distancia entre una demo y un sistema en producción: lo que el asistente omite si no se pide (tiempos de espera, idempotencia, relojes, particiones)
- El archivo de instrucciones del servicio: modelo de fallas, garantías de consistencia, bibliotecas aprobadas y reglas que no se negocian (el método general está en Ingeniería de software)
- Prompt para el cliente remoto: plazos que se propagan, reintentos con espera exponencial y *jitter*, y claves de idempotencia
- Prompt para replicación y elección de líder: usar un consenso probado (etcd, una biblioteca de Raft) y no escribir uno propio
- Prompt para cerrojos y arriendos: tokens de cercado (*fencing tokens*) y nunca confiar en el reloj local
- Prompt para consumidores y estado replicado: entrega al menos una vez con efecto exactamente una vez
- Revisar lo generado: la lista de criterios distribuidos y las pruebas con particiones, relojes desfasados y nodos lentos que deben pasar

**Laboratorios**

- Demo o producción: un cerrojo distribuido generado con un prompt corto y con uno completo, puestos en el clúster simulado con una pausa larga del proceso; mira cuál deja escribir a dos dueños a la vez
- Arma el prompt por piezas: activa cada criterio (plazos, idempotencia, tokens de cercado, pruebas con fallas) y mira el código y las pruebas que se agregan

**Prácticas**

- Pide a un asistente un contador replicado sobre etcd (que corre en tu computador) con el prompt del capítulo y córrelo con dos clientes mientras detienes y reinicias etcd. Qué observar: si algún incremento se perdió o se aplicó dos veces, y qué criterios tuviste que volver a pedir

**La idea clave:** Las garantías distribuidas se piden por escrito y se comprueban con fallas inyectadas; el asistente supone una red perfecta si nadie le dice lo contrario.

---

# Qué es un sistema distribuido y por qué cuesta tanto

*La app de Café Ejemplo guarda el carrito de cada cliente en un servidor. Si ese servidor se cae, nadie puede pedir. Poner más servidores parece la solución y es, en realidad, el comienzo de los problemas: los mensajes se pierden, un servidor lento se ve igual que uno caído y repetir una orden puede ejecutarla dos veces. Este capítulo explica por qué se distribuye, qué suposiciones falsas hacen fracasar a casi todos los primeros intentos y qué herramienta básica, la idempotencia, permite reintentar sin miedo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué distribuir: tolerar fallas, crecer y acercarse al usuario

Al final del curso de [Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html), Café Ejemplo lanza una aplicación móvil. Cada cliente tiene un carrito que cambia cada pocos segundos, miles de clientes piden a la vez en horas pico y la app debe responder en milisegundos **aunque se caiga un servidor**. Una base de datos en una sola máquina, por buena que sea, no cumple esas tres condiciones. Este curso construye, paso a paso, lo que sí las cumple: un **almacén** de datos repartido entre varias máquinas que, para la app, se comporta como una sola.

A eso se le llama **sistema distribuido** (*distributed system*).

**Definición 1.1** (sistema distribuido). Un **sistema distribuido** es un conjunto de computadores independientes que, para quien los usa, se presenta como un único sistema coherente (la definición de Tanenbaum y van Steen en *Distributed Systems*), y que se coordina **solo enviándose mensajes** por una red.

Dos palabras de esa definición pesan más que las demás. «Independientes»: cada máquina tiene su propia memoria, su propio reloj y su propio momento de fallar; no existe una memoria compartida donde mirar el estado del conjunto. «Solo mensajes»: lo único que una máquina sabe de otra es lo que esa otra le contó, y lo que le contó ya es historia vieja cuando llega. Leslie Lamport lo resumió con una broma en un correo de 1987: un sistema distribuido es aquel en el que *la falla de un computador que ni siquiera sabías que existía puede dejar inservible el tuyo*.

> **Imagínalo así.** Piensa en Café Ejemplo antes de la app: seis sucursales, cada una con su caja y su libreta de inventario. Para saber cuántos pasteles de zanahoria quedan en total, el gerente tendría que llamar por teléfono a cada sucursal. Las llamadas a veces se cortan, alguien tarda en contestar y, cuando por fin tiene los seis números, el primero ya cambió porque Mirador vendió otro. Ninguna libreta está equivocada, y aun así nadie ve «el inventario» entero y vigente. Un sistema distribuido es eso, con millones de libretas y llamadas que se cortan con más frecuencia.

¿Por qué aceptar semejante complicación? Por tres razones, y cada una es una necesidad del negocio, no un capricho técnico.

*Diagrama: **Las tres razones para distribuir.** Primera tarjeta, tolerar fallas: con servidores que fallan de forma independiente y una disponibilidad de 99 % cada uno, uno solo está caído 87,6 horas al año, dos 52,6 minutos y tres 31,5 segundos (fórmula $1 - (1-a)^n$). Segunda, crecer: un nodo llega a un techo, cinco nodos reparten las claves y, si el trabajo se reparte parejo, dan unas cinco veces la capacidad. Tercera, acercarse al usuario: entre las regiones Norte, Ciudad Ejemplo y Sur hay 20, 30 y 45 ms de ida y vuelta, y una copia en Ciudad Ejemplo evita los 20 ms de ida y vuelta a Norte.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-1))

**Tolerar fallas.** Todo componente falla: discos, fuentes de poder, cables, actualizaciones mal hechas, personas. Un servidor único es un **punto único de falla** (*single point of failure*, SPOF): cuando cae, cae todo. La **disponibilidad** (*availability*) mide qué parte del tiempo el sistema responde bien.

**Definición 1.2** (disponibilidad). La **disponibilidad** de un servicio es la fracción del tiempo en que atiende correctamente las peticiones. Si un servidor tiene disponibilidad $a$ y las fallas de $n$ copias son **independientes**, el servicio está disponible mientras al menos una copia funcione, así que su disponibilidad es

$$
A_n = 1 - (1 - a)^n .
$$

Con $a = 0{,}99$ (un servidor caído 87,6 horas al año, más de tres días), dos copias dan $1 - 0{,}01^2 = 99{,}99\ \%$, unos 52,6 minutos al año, y tres dan $99{,}9999\ \%$, unos 31,5 segundos. Los equipos de operación hablan de «nueves»: 99 % son dos nueves, 99,99 % son cuatro.

| Disponibilidad | Tiempo caído al año |
|---|---|
| 99 % | 3,65 días |
| 99,9 % | 8,76 horas |
| 99,99 % | 52,6 minutos |
| 99,999 % | 5,26 minutos |

La cuenta es optimista porque las fallas casi nunca son del todo independientes: dos copias en el mismo bastidor comparten la fuente de poder, y dos con el mismo programa comparten sus errores. Y **tener copias no basta**: hace falta que el sistema sepa usarlas cuando una falla, y eso llena los capítulos 5, 8 y 9.

**Crecer.** Una sola máquina tiene un techo de procesador, memoria, disco y tarjeta de red. Hay dos caminos: **escalar hacia arriba** (*scale up*, comprar una máquina más grande), que es sencillo pero tiene un tope y una factura que crece más rápido que la capacidad, o **escalar hacia afuera** (*scale out*, sumar máquinas), que no tiene un tope firme pero obliga a repartir el trabajo y los datos. Ese reparto, el **particionado** (*partitioning*), es el capítulo 6.

**Acercarse al usuario.** La luz en una fibra viaja a unos 200.000 km/s, es decir, 5 ms por cada 1.000 km en un sentido (en el vacío, la cota física de la luz, 3,3 ms por 1.000 km, no se supera). Un cliente de Ciudad Ejemplo que consulta un servidor de la región Norte espera, de ida y vuelta (**RTT**, *round-trip time*, tiempo de ida y vuelta), unos 20 ms en el diseño del curso; hasta la región Sur serían 30, y entre Norte y Sur, 45. Una copia de los datos en la ciudad del cliente le ahorra esos viajes. Por eso las grandes plataformas replican sus datos en varios continentes: no por redundancia, sino por física.

Cada razón tiene su precio, y es el mismo: para que varias máquinas actúen como una, tienen que **ponerse de acuerdo**, y ponerse de acuerdo por mensajes es mucho más difícil de lo que parece. El resto del capítulo explica por qué. La arquitectura de microservicios, que reparte una aplicación en servicios que se llaman por la red, hereda todos estos problemas y se estudia como diseño de aplicaciones en [Backend y APIs](https://aaramirez.github.io/backend/06-distribuidas.html); aquí interesa lo que hay debajo.

## Las falacias de la computación distribuida (Deutsch, 1994)

En 1994, L. Peter Deutsch, de Sun Microsystems, escribió una lista de siete suposiciones que los programadores que llegan a los sistemas distribuidos hacen sin darse cuenta, y que resultan falsas. Hacia 1997 James Gosling agregó la octava. Se las conoce como las **falacias de la computación distribuida** (*fallacies of distributed computing*). En el mismo año 1994, Jim Waldo y sus colegas, también de Sun, publicaron «A Note on Distributed Computing», que sostiene la tesis de fondo: no se puede esconder la red detrás de una llamada que *parece* local, porque la **latencia** (*latency*, el tiempo de un viaje), el acceso a memoria remota, la concurrencia y las fallas parciales no desaparecen al esconderlos.

*Diagrama: **Las ocho falacias.** Ocho tarjetas numeradas, cada una con la suposición falsa y, debajo, lo que ocurre en realidad: la red pierde, duplica y desordena paquetes; una llamada remota tarda miles de veces más que una local (0,5 ms frente a unos 100 ns); el ancho de banda tiene un tope; la red puede ser espiada o alterada; la topología cambia; hay muchos administradores; transportar datos cuesta; la red mezcla equipos y sistemas distintos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-2))

| # | Falacia | En la realidad | Qué cambia en el diseño |
|---|---|---|---|
| 1 | La red es confiable | Los paquetes se pierden, se duplican y llegan desordenados | Tiempos de espera, reintentos e idempotencia (este capítulo) |
| 2 | La latencia es cero | Cada viaje cuesta tiempo, y la física pone un mínimo | Menos viajes por operación; datos cerca de quien los usa |
| 3 | El ancho de banda es infinito | Hay un tope y se comparte | Mandar solo lo necesario; compresión y paginación |
| 4 | La red es segura | Cualquier salto puede espiar o alterar | Cifrado y autenticación entre nodos |
| 5 | La topología no cambia | Entran y salen nodos y cambian las rutas | No fijar direcciones a mano; descubrir miembros |
| 6 | Hay un solo administrador | Cada red y servicio tiene su dueño y sus reglas | Versiones que convivan; fallas que no dependen de un humano |
| 7 | Transportar no cuesta | Serializar y cruzar la red gasta procesador, tiempo y dinero | Contar el costo de cada llamada |
| 8 | La red es homogénea | Hay equipos, sistemas y versiones distintos | Formatos acordados y compatibles hacia atrás |

Las dos primeras son las que más dañan y las que más se olvidan. Una consulta a memoria local tarda del orden de 100 nanosegundos; un viaje de ida y vuelta entre dos nodos del mismo centro de datos de Nube Ejemplo, 0,5 milisegundos, unas **5.000 veces más**. Y desde la casa de un cliente, 20 ms. Un programa que pide cien datos uno por uno, cada uno en su propio viaje, gasta $100 \times 0{,}5 = 50$ ms entre servidores y $100 \times 20 = 2.000$ ms, dos segundos, desde el teléfono. Ese mismo programa, con un diseño local, tardaría microsegundos: el código es idéntico, lo que cambió es que cada llamada cruza una red. Las latencias reales de una conexión y cómo medirlas están en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html).

La falacia 1 es el hilo del resto del capítulo. Cada mensaje que viaja puede llegar una vez, perderse, llegar tarde (a veces después de otro enviado más tarde) o llegar **duplicado**; si llega corrompido, una suma de verificación lo descarta y se ve como una pérdida. Quien lo envía no siempre se entera de cuál ocurrió.

Los protocolos de transporte como **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) esconden parte de esto con retransmisiones y números de secuencia ([Redes de computadoras: transporte confiable](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html) y [TCP](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html)), pero no todo: TCP puede entregar un mensaje y la aplicación, al otro lado, caerse antes de procesarlo, y una conexión que se rompe deja a quien envía sin saber qué llegó.

## La falla parcial: una parte funciona y otra no, y no sabes cuál

En un solo computador, cuando algo sale mal casi siempre sale mal **todo**: el programa se cierra, el sistema operativo se detiene, la máquina se apaga. El resultado es feo pero claro. En un sistema distribuido pueden fallar unas máquinas y otras no, un enlace sí y otro no, y el resultado es una **falla parcial** (*partial failure*): parte del sistema funciona, parte no, y lo peor, **a menudo no puedes saber cuál es cuál**.

> **Imagínalo así.** Le mandas un mensaje de chat a un amigo: «¿vienes a la cafetería?». Pasan veinte minutos y no responde. ¿No lo vio? ¿Se le acabó la batería? ¿Va en camino y no puede escribir? ¿Respondió y a ti no te llegó? Desde tu lado todas las historias son idénticas: silencio. Lo único que puedes hacer es decidir cuánto esperar antes de darlo por perdido, y cualquier número que elijas se equivocará algunas veces.

Eso mismo le pasa a la app cuando manda un `put` al nodo `n1` y no recibe respuesta antes de su **tiempo de espera** (*timeout*), el plazo máximo que decide esperar. Hay al menos cuatro mundos posibles, que desde el teléfono son indistinguibles:

*Diagrama: **Cuatro mundos que `c1` no puede distinguir.** Cuatro paneles en diagrama espacio-tiempo (un proceso por línea, el tiempo hacia la derecha; la ✕ marca lo que se pierde). A: la petición se perdió en la red y `n1` nunca la vio. B: `n1` estaba caído y la petición llegó a una máquina muerta. C: `n1` recibió el `put`, lo aplicó y respondió, pero la respuesta se perdió. D: `n1` estaba lento: aplicó el `put` tarde y su respuesta llegó cuando `c1` ya había dado por vencido su tiempo de espera (flecha punteada). En los cuatro, `c1` solo ve que vence su espera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-3))

Las consecuencias son profundas. En A y B el `put` **no** se aplicó; en C y D **sí**. Si la app decide «no se guardó» y el usuario vuelve a pulsar el botón, en C y D se guarda dos veces. Si decide «se guardó» y estaba en A o B, perdió la orden. No hay forma de elegir bien con solo la información que tiene: toda la teoría del curso parte de esta **incertidumbre**, y los capítulos siguientes enseñan a diseñar con ella en lugar de ignorarla.

El tiempo de espera es la única herramienta de un sistema asíncrono para sospechar una falla, y funciona así: si pasa el plazo sin respuesta, se *declara* caído al otro. Es una **sospecha**, no una prueba. A veces el sistema operativo da más pistas: si el nodo remoto está encendido pero el programa murió, el sistema operativo contesta «conexión rechazada» (un paquete `RST`, *reset*, «reinicio», de TCP) y el cliente lo sabe al instante, o poco después; si la máquina entera se apagó o la red se cortó, no contesta nadie y solo queda el silencio. La práctica de la última sección te deja ver las dos cosas.

La elección del plazo es un compromiso con dos errores posibles. Si es **corto**, el cliente se impacienta: declara caído a un nodo sano que solo tardó un poco más (una **falsa alarma**, *false positive*), y en un sistema de verdad eso dispara reintentos, conmutaciones y elecciones innecesarias. Si es **largo**, el cliente aguanta: casi no hay falsas alarmas, pero cuando el nodo sí cayó, tarda en enterarse, y durante ese tiempo el usuario espera.

> **Laboratorio interactivo: Un tiempo de espera ajustable: súbelo y bájalo y mira cuántas veces el cliente declara caído a un servidor que solo estaba lento**
>
> Parte de 40 ms de espera y 4 % de peticiones con tropiezos: 9 de las 150 respuestas de un n1 sano (6,0 %) pasan del plazo y son falsas alarmas. Baja la espera a 25 ms y verás 71 (47,3 %): casi la mitad. Súbela a 100 ms y quedan 5 (3,3 %), y a 300 ms, 2 (1,3 %), pero el tiempo para notar la caída real (la recta azul) crece con ella. Prueba también a poner los tropiezos en 0 %: con una red tranquila, ¿qué espera mínima basta? Cambia la semilla para ver que el patrón se repite aunque los números cambien.
>
> Cada petición tarda 20 ms de ida y vuelta más una cola corta al azar (media de 6 ms); las que «tropiezan» agregan entre 60 y 400 ms. Las primeras 150 las atiende un n1 sano; desde la 151 n1 está caído de verdad y no responde nunca. El cliente solo tiene su reloj: si pasa el tiempo de espera sin respuesta, declara caído a n1. La semilla fija el azar: con la misma semilla, los mismos resultados.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-lab-2

Hay una salida mejor que un número fijo: **medir** y ajustar el plazo a lo que se observa de la red y de cada nodo. Eso son los **detectores de fallas** del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html). Por ahora, la idea central del capítulo:

> Desde afuera, un nodo caído y uno lento se ven igual; todo diseño distribuido parte de esa incertidumbre.

## Llamadas remotas: semántica de a lo sumo una vez, al menos una vez y exactamente una vez

La forma más cómoda de usar otra máquina es llamarla como si fuera una función: `almacen.put('puntos:2', 364)`. Eso es una **llamada a procedimiento remoto** (*remote procedure call*, RPC), la idea que formalizaron Andrew Birrell y Bruce Nelson en 1984: el programa llama a una función, una capa intermedia (el *stub*, o «resguardo»: la función local que representa a la remota) empaqueta los argumentos en un mensaje, lo envía, el servidor ejecuta y devuelve el resultado. Hoy viven en gRPC (un sistema de RPC de código abierto, creado en Google), en las **API** (*application programming interface*, interfaz de programación de aplicaciones) sobre **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) y en casi cualquier cliente de una base de datos. Cómo se diseñan esas interfaces, de REST (*representational state transfer*) a gRPC, es tema de [Backend y APIs](https://aaramirez.github.io/backend/12-antes-de-rest.html) y su capítulo sobre [otras formas de API](https://aaramirez.github.io/backend/19-otras-formas-de-api.html); aquí interesa qué promete una llamada remota cuando la red falla.

Una llamada local o termina o la máquina entera cae con ella. Una remota tiene un tercer desenlace: **no sabes**. Para decidir qué hacer con esa duda hay tres políticas, que se llaman la **semántica de invocación** (*invocation semantics*):

- **A lo sumo una vez** (*at-most-once*): el cliente envía la petición y, si no hay respuesta, **no reintenta**. La operación se aplica cero o una vez; nunca más. Si se perdió, se perdió, y el cliente solo puede informar un error. (Ojo: la literatura clásica de RPC, como Birrell y Nelson o Coulouris, llama *at-most-once* a «reintentar y filtrar duplicados» y *maybe* a «no reintentar»; aquí se sigue la convención de Kleppmann.)
- **Al menos una vez** (*at-least-once*): el cliente **reintenta** hasta recibir respuesta. La operación se aplica una o más veces; nunca cero, pero puede ocurrir **repetida**, porque el reintento pudo originarse en una respuesta perdida o tardía.
- **Exactamente una vez** (*exactly-once*): la operación se aplica una y solo una vez.

La tercera es la que todos querrían y la que, en el sentido literal, **no se puede lograr** solo con mensajes que se pueden perder: el problema de los dos generales del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html) lo demuestra. Lo que sí se puede es **simularla**: se combina un cliente que reintenta (al menos una vez) con un servidor que reconoce los duplicados y no los vuelve a ejecutar. El resultado es que el *efecto* ocurre una sola vez aunque el mensaje haya llegado dos. Por eso conviene decir «exactamente una vez *en efecto*» (*effectively once*), y desconfiar de quien promete entrega exacta sin explicar cómo.

*Diagrama: **Tres semánticas con la misma falla: la respuesta se pierde.** Tres columnas, cada una con `c1` y `n1` en diagrama espacio-tiempo. En todas, `c1` envía, `n1` aplica la operación y su respuesta se pierde (✕). A lo sumo una vez: `c1` se rinde y la operación se aplicó 0 o 1 veces (aquí, una, sin que `c1` lo sepa). Al menos una vez: `c1` reintenta y `n1` aplica otra vez; se aplicó una o más veces (aquí, dos). Exactamente una vez en efecto: `c1` reintenta con el mismo identificador, `n1` lo reconoce («ya la vi») y no aplica; el efecto ocurre una sola vez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-4))

| Semántica | El cliente… | La operación se aplica… | Riesgo | Se usa cuando |
|---|---|---|---|---|
| A lo sumo una vez | no reintenta | 0 o 1 veces | perder la operación | perder una vez no importa (una lectura, una métrica) |
| Al menos una vez | reintenta hasta tener respuesta | 1 o más veces | duplicarla | la operación es idempotente |
| Exactamente una vez, en efecto | reintenta con un identificador | 1 vez en efecto | guardar identificadores | los pagos, los pedidos, los puntos |

En la práctica, casi todos los sistemas eligen al menos una vez y le agregan idempotencia. Las colas de mensajes funcionan igual, y es una de las confusiones más comunes con ellas: el [capítulo de mensajería de Backend](https://aaramirez.github.io/backend/20-mensajeria.html) explica que una cola que entrega «al menos una vez» exige consumidores que toleren duplicados, y las [sagas](https://aaramirez.github.io/backend/21-patrones-de-integracion.html) se apoyan en operaciones que se pueden repetir o compensar.

## Idempotencia: la herramienta para reintentar sin miedo

Reintentar es lo único sensato cuando no se sabe qué pasó, y solo es seguro si repetir la operación no cambia el resultado. Esa propiedad tiene nombre.

**Definición 1.3** (operación idempotente). Una operación es **idempotente** (*idempotent*) si aplicarla una vez o $n \geq 1$ veces deja el sistema en el mismo estado. Si $f$ transforma el estado, la operación es idempotente cuando $f(f(s)) = f(s)$ para todo estado $s$.

El mismo `put` del almacén, que *fija* un valor, es idempotente: `put('puntos:2', 364)` repetido diez veces deja `puntos:2` en 364. En cambio «sumar 10 puntos» no lo es: repetida, suma 10 cada vez. La diferencia es qué dice la operación: un **valor final** («que quede en 364») o un **cambio relativo** («agrega 10»).

| Idempotentes | No idempotentes |
|---|---|
| `put(clave, valor)`: fijar un valor | `sumar(clave, 10)`: cambio relativo |
| borrar una clave | agregar un producto al final de una lista |
| marcar un pedido como «pagado» | crear un pedido nuevo (cada intento crea otro) |
| leer (`get`) | cobrar una tarjeta |

Cuando la operación de verdad es relativa, hay dos caminos. El primero es **reformularla** como valor final: en vez de «suma 10», «déjalo en 364» (que exige haber leído el valor, y por eso necesita cuidado con la concurrencia, tema del [capítulo 7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html)). El segundo es la **clave de idempotencia** (*idempotency key*): el cliente genera un identificador único para cada operación *lógica* (el mismo en todos sus reintentos) y el servidor guarda, para cada identificador que ya procesó, la respuesta que dio. Si llega un duplicado, devuelve la respuesta guardada sin volver a ejecutar.

*Diagrama: **Reintento con clave de idempotencia.** La caja de Mirador (`c2`) manda «sumar 10 a `puntos:2`» con el identificador `a7f3`. `n1` (que lleva una tabla de identificadores vistos) no lo conoce: suma (354 → 364), anota «a7f3 → ok, 364» y responde, pero la respuesta se pierde (✕). `c2` agota su espera y reintenta con el **mismo** identificador. `n1` consulta la tabla, encuentra a7f3, **no suma** y devuelve la respuesta guardada. Resultado: dos peticiones llegaron y `puntos:2` quedó en 364, no en 374.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-5))

Para que funcione bien hay que cuidar varios detalles, que son la diferencia entre la idea y un sistema en producción:

- **Un identificador por operación lógica, no por intento.** Lo genera el cliente una vez (un **UUID**, *universally unique identifier*, identificador único universal) y lo repite en cada reintento. Si cada intento llevara el suyo, el servidor no podría reconocer el duplicado.
- **Guardar el resultado, no solo el identificador.** El reintento debe recibir la misma respuesta que habría recibido el original.
- **El registro y el efecto, de forma atómica.** Si el servidor aplica la suma y se cae antes de anotar el identificador, el reintento la aplicaría otra vez. Por eso la tabla de identificadores vive en el mismo almacén y se actualiza en la **misma transacción** (el tema de las transacciones distribuidas llega en el capítulo 11).
- **Peticiones simultáneas con el mismo identificador.** Si el original y el reintento llegan casi juntos, solo uno debe ganar el derecho de ejecutar; el otro espera o recibe «en curso».
- **Un plazo de retención.** No se puede guardar todo para siempre. La documentación pública de la API de pagos de Stripe, por ejemplo, guarda el código y el cuerpo de la primera petición con cada clave de hasta 255 caracteres, y permite eliminar las claves de más de 24 horas. Un reintento posterior al plazo se trata como nueva: el cliente debe reintentar en una ventana más corta que la retención.

El reintento mismo también se diseña. Si mil clientes pierden la conexión a la vez y todos reintentan al mismo instante cada segundo, el servidor que se recupera recibe un golpe sincronizado y vuelve a caer. La receta habitual es la **espera exponencial con variación aleatoria** (*exponential backoff with jitter*): antes del intento $k$, esperar un tiempo al azar entre 0 y $\min(\text{tope},\ \text{base} \cdot 2^{k})$. Los **disyuntores** (*circuit breakers*) y el resto de esas técnicas están en [Backend y APIs: resiliencia](https://aaramirez.github.io/backend/22-resiliencia.html), y la [idempotencia en las APIs](https://aaramirez.github.io/backend/16-idempotencia.html) tiene su capítulo propio; aquí importa que sin idempotencia ningún reintento es seguro.

Ahora experimenta con el cliente y el servidor, una red que pierde o retrasa mensajes y las tres operaciones:

> **Laboratorio interactivo: Un cliente y un servidor con una red que pierde y retrasa mensajes: reintenta un `put` y mira cuándo se aplica dos veces**
>
> Con la configuración de partida (se pierde la primera respuesta, «sumar 10» y reintento), avanza con «Paso»: n1 suma 354 → 364, la respuesta se pierde, c2 reintenta a los 40 ms y n1 suma otra vez, 374. Cambia la operación a «put(puntos:2, 364)»: el reintento se aplica dos veces y no pasa nada, porque fijar el valor es idempotente. Cambia a «sumar con identificador a7f3»: llegan dos peticiones y se suma una vez. Luego pasa la política a «A lo sumo una vez» y mira un error de c2 con la operación ya aplicada. Prueba «La primera respuesta llega tarde» y el modo «Al azar» con «Otra semilla».
>
> Valores de partida del almacén: `puntos:2` = 354 (Simón Ríos). La caja de Mirador quiere dejarlo en 364. La suma representa al servicio de puntos que va delante del almacén, que lee y escribe; el almacén del curso solo tiene `get` y `put`. El primer mensaje que se pierde o se retrasa depende de la opción elegida; con «Al azar» cada mensaje se pierde con 30 % y la semilla fija el resultado.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-lab-1

### Práctica (en la terminal): Reproduce la respuesta perdida y comprueba que el identificador evita la doble suma

Vas a correr, en tu propio computador, un servidor y un cliente reales sobre `localhost`, con un programa de Python que usa solo la biblioteca estándar (`asyncio`). El servidor de juguete «pierde» a propósito la respuesta de la primera petición: la procesa, pero no contesta. Prepara una carpeta de práctica con un entorno virtual (en Windows, si PowerShell no deja activar el script, abre el terminal con `powershell -ExecutionPolicy Bypass`):

```
# Windows (PowerShell)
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

Guarda este programa como `reintento.py`:

```
import asyncio
import sys

modo = sys.argv[1] if len(sys.argv) > 1 else 'sin-id'
puntos = {'puntos:2': 354}
vistos = {}
recibidas = 0

async def servidor(reader, writer):
    global recibidas
    id_, clave, n = (await reader.readline()).decode().split()
    recibidas += 1
    if modo == 'con-id' and id_ in vistos:
        respuesta = vistos[id_]
        print(f'  n1: petición {recibidas}, ya vi {id_}: NO sumo, devuelvo "{respuesta}"')
    else:
        puntos[clave] += int(n)
        respuesta = f'ok {puntos[clave]}'
        vistos[id_] = respuesta
        print(f'  n1: petición {recibidas}, sumo {n}: {clave} = {puntos[clave]}')
    if recibidas == 1:
        print('  n1: (la respuesta de la primera petición se pierde)')
        await asyncio.sleep(2)  # no contesta: el cliente solo ve silencio
    else:
        writer.write((respuesta + '\n').encode())
        await writer.drain()
    writer.close()

async def cliente():
    for intento in range(1, 4):
        print(f'c2: intento {intento}')
        lector, escritor = await asyncio.open_connection('127.0.0.1', 9101)
        escritor.write(b'a7f3 puntos:2 10\n')
        await escritor.drain()
        try:
            resp = await asyncio.wait_for(lector.readline(), timeout=0.5)
        except asyncio.TimeoutError:
            print('c2: espera agotada (0,5 s), reintenta')
            escritor.close()
            continue
        print('c2: respuesta', resp.decode().strip())
        return
    print('c2: se rinde')

async def main():
    srv = await asyncio.start_server(servidor, '127.0.0.1', 9101)
    await cliente()
    srv.close()
    print('puntos:2 al final =', puntos['puntos:2'], '(esperado: 364)')

asyncio.run(main())
```

Con el entorno activo, `python` funciona igual en todos los sistemas:

```
python reintento.py sin-id
python reintento.py con-id
```

**Qué observar:** en `sin-id`, la primera petición suma 10 (354 pasa a 364), su respuesta no llega, el cliente espera 0,5 s, reintenta y el servidor suma otra vez (374): el reintento arregló la pérdida y creó un duplicado, y el programa termina con 374 en lugar de 364. En `con-id`, la segunda petición lleva el mismo identificador `a7f3`: el servidor lo reconoce, **no suma** y devuelve la respuesta que tenía guardada, `ok 364`, y el programa termina con el valor correcto. Después cambia en `reintento.py` el `range(1, 4)` por `range(1, 2)`, para que el cliente no reintente (a lo sumo una vez), y corre otra vez `sin-id`: el cliente avisa que se rinde, pero el servidor sí había sumado, así que el programa termina con 364. Con reintento se duplica; sin reintento, el cliente no sabe qué pasó.

## El almacén clave-valor, versión 1: un nodo, `get` y `put`, y lo que pasa si se cae

Con estas piezas ya se puede describir el objeto que recorre el curso: **el almacén** (*key-value store*), el almacén clave-valor donde la app de Café Ejemplo guarda sus datos. Su interfaz es la más simple posible:

- `get(clave)` devuelve el valor guardado en esa clave;
- `put(clave, valor)` guarda un valor en esa clave, reemplazando el anterior.

Las claves son siempre las mismas en todo el curso, tomadas de la base de la cafetería:

| Clave | Valor inicial | Qué es |
|---|---|---|
| `carrito:15` | `{3: 1}` | el carrito de la app de la cliente 15: un Capuchino (producto 3) |
| `puntos:2` | `354` | los puntos de fidelidad de Simón Ríos (cliente 2) |
| `puntos:15` | `259` | los puntos de Cecilia Salazar (cliente 15) |
| `stock:3:14` | `1` | las existencias del Pastel de zanahoria en Mirador: el último pastel |

La **versión 1** es un solo nodo, `n1`, en el centro de datos de Nube Ejemplo, y tres clientes: `c1` (la app de un teléfono), `c2` (la caja de Mirador) y `c3` (el panel del gerente).

*Diagrama: **El almacén, versión 1.** A la izquierda, tres clientes (la app `c1`, la caja de Mirador `c2` y el panel del gerente `c3`) que hablan, con 20 ms de ida y vuelta, con un único nodo `n1` dentro de Nube Ejemplo. `n1` guarda las cuatro claves del curso: `carrito:15` con `{3: 1}`, `puntos:2` con 354, `puntos:15` con 259 y `stock:3:14` con 1. A la derecha, qué pasa si `n1` se cae: los tres clientes se quedan sin datos, y si el disco de `n1` se pierde, se pierden también los datos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html#01-diagrama-6))

Esta versión tiene una virtud y un defecto. La virtud: como hay **una sola copia** de cada dato, no hay discrepancias posibles. Si `c1` escribe `puntos:2` y `c3` lo lee un instante después, `c3` ve lo escrito. No existe «la réplica atrasada». El defecto es el que abre el capítulo: `n1` es un **punto único de falla**. Si el proceso se cae, o la máquina, o el enlace, los tres clientes se quedan sin almacén. Si el disco muere, los datos mueren con él. Para reiniciarse en buen estado el servidor puede apoyarse en el **diario de escritura anticipada** (*write-ahead log*, WAL) y la recuperación que explica [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html): lo confirmado vuelve a estar tras un reinicio. Pero ese reinicio toma tiempo, y durante él nadie lee ni escribe.

¿Y los reintentos? Aquí vuelven todas las incertidumbres del capítulo: un cliente que no recibe respuesta de `n1` no sabe si fue la petición, el nodo o la respuesta. La práctica siguiente lo muestra en vivo, con un almacén de juguete (en memoria, un nodo, `get` y `put`) y un cliente con tiempo de espera.

### Práctica (en la terminal): Levanta el almacén de juguete, mátalo y míralo lento: «caído» y «lento» se ven distinto, pero ninguno es una prueba

Necesitas la carpeta `distribuidos` con su entorno activo (el primer bloque de la práctica anterior). Guarda el servidor como `almacen_v1.py`:

```
import asyncio
import sys

# El almacén, versión 1: un solo nodo, en memoria, con get y put.
datos = {'carrito:15': '{3: 1}', 'puntos:2': '354', 'puntos:15': '259', 'stock:3:14': '1'}
lento = float(sys.argv[sys.argv.index('--lento') + 1]) if '--lento' in sys.argv else 0.0

async def atender(lector, escritor):
    partes = (await lector.readline()).decode().split()
    if partes[0] == 'put':
        datos[partes[1]] = ' '.join(partes[2:])
        respuesta = 'ok'
    else:
        respuesta = datos.get(partes[1], '(no existe)')
    print('n1:', ' '.join(partes), '->', respuesta, flush=True)
    if lento:
        await asyncio.sleep(lento)  # la operación ya se aplicó; solo la respuesta tarda
    escritor.write((respuesta + '\n').encode())
    await escritor.drain()
    escritor.close()

async def main():
    servidor = await asyncio.start_server(atender, '127.0.0.1', 9100)
    print('n1 escuchando en 127.0.0.1:9100', '(respuestas lentas: %s s)' % lento if lento else '', flush=True)
    async with servidor:
        await servidor.serve_forever()

try:
    asyncio.run(main())
except KeyboardInterrupt:
    print('n1 se detiene')
```

Y el cliente como `cliente.py`:

```
import asyncio
import sys

args = sys.argv[1:]
espera = float(args[args.index('--espera') + 1]) if '--espera' in args else 5.0
if '--espera' in args:
    i = args.index('--espera')
    del args[i:i + 2]

async def pedir():
    lector, escritor = await asyncio.open_connection('127.0.0.1', 9100)
    escritor.write((' '.join(args) + '\n').encode())
    await escritor.drain()
    return (await lector.readline()).decode().strip()

try:
    print('respuesta:', asyncio.run(asyncio.wait_for(pedir(), timeout=espera)))
except ConnectionRefusedError:
    print('conexión rechazada: nadie escucha en el puerto (el proceso murió, pero la máquina contesta)')
except (asyncio.TimeoutError, TimeoutError):
    print(f'espera agotada ({espera} s): no sé si n1 está caído, lento o si la petición se perdió')
```

Abre **dos terminales** en la carpeta `distribuidos`, con el entorno activo en cada una (el segundo bloque de la práctica anterior). En la **terminal 1**, deja corriendo el almacén:

```
python almacen_v1.py
```

En la **terminal 2**, lee, escribe y lee de nuevo:

```
python cliente.py get puntos:2
python cliente.py put puntos:2 364
python cliente.py get puntos:2
```

Ahora, en la terminal 1, mata el almacén con Ctrl+C (es tu propio proceso) y, en la terminal 2, pregunta otra vez:

```
python cliente.py get puntos:2
```

Vuelve a levantar el almacén, esta vez con respuestas que tardan 3 s (la operación se aplica enseguida y solo la respuesta se retrasa). En la **terminal 1** (este comando se queda corriendo):

```
python almacen_v1.py --lento 3
```

Y en la **terminal 2** lee primero (tarda 3 s), escribe con un plazo de 1 s y vuelve a leer:

```
python cliente.py get puntos:2
python cliente.py put puntos:2 400 --espera 1
python cliente.py get puntos:2 --espera 6
```

**Qué observar:** los tres primeros comandos del cliente responden `354`, `ok` y `364`. Tras matar el almacén, el cuarto muestra «conexión rechazada»: el sistema operativo avisa que nadie escucha, al instante en Linux y macOS y tras unos 3 s en Windows. Con el almacén lento, el `put` con plazo de 1 s da «espera agotada»: el cliente no sabe si `n1` está caído, lento o si perdió la petición. Pero en la terminal 1 aparece la línea `put puntos:2 400 -> ok`: **el `put` sí se aplicó**, y el último `get` (con plazo de 6 s) devuelve 400. Observa también que, como el almacén vive en memoria, el `get` que hiciste justo después de reiniciarlo, antes del `put`, devolvió `354` (tras 3 s): lo que se escribió antes de matarlo se perdió. Ahí está la versión 1 completa: un nodo que si cae pierde el servicio y, sin disco, los datos.

Este es el punto de partida. Cada versión que sigue arregla un defecto de la anterior y estrena uno nuevo: tres réplicas con **quórum** (la mayoría que debe aprobar cada operación) en el capítulo 5, cinco nodos en un anillo en el 6, un grupo **Raft** (consenso con un líder elegido) en el 9 y dos particiones con transacciones en el 11. Antes hay que fijar con precisión qué puede fallar y qué se sabe del tiempo: es el siguiente capítulo.

> **En la práctica.** Las API de pagos son el ejemplo más conocido de idempotencia a escala: quien cobra una tarjeta no puede ni perder el cobro ni duplicarlo. Piden que el cliente mande una cabecera `Idempotency-Key` con un identificador generado por él y guardan la respuesta del primer intento; un reintento recibe la misma respuesta sin cobrar de nuevo. Los clientes bien hechos generan la clave **antes** del primer intento y la guardan junto con la operación pendiente.

## La idea clave

Un **sistema distribuido** es un conjunto de máquinas independientes que solo se hablan por mensajes y que, para quien las usa, parecen una. Se construye para **tolerar fallas**, **crecer** y **acercarse al usuario**, y se paga con un hecho incómodo: la red pierde, retrasa, duplica y desordena mensajes (las **falacias** de Deutsch: ni la red es confiable ni la latencia es cero). Por eso aparece la **falla parcial**: una parte funciona y otra no, y desde afuera **un nodo caído y uno lento se ven igual**; lo único que se tiene es un tiempo de espera, y cualquier valor se equivoca de vez en cuando. Una llamada remota no puede prometer **exactamente una vez**: se elige entre **a lo sumo una** (se puede perder) y **al menos una** (se puede duplicar), y se logra el efecto de «exactamente una» con reintentos más **idempotencia**: operaciones que dan el mismo resultado si se repiten, o una **clave de idempotencia** que deja al servidor reconocer los duplicados. El almacén del curso empieza en su versión 1, un solo nodo con `get` y `put`: sin copias no hay desacuerdos, y sin copias, si el nodo cae, no hay servicio.

## Pruébate

### Pruébate

- **Dos servidores con disponibilidad de 99,9 % cada uno y fallas independientes, ¿qué disponibilidad da el par y cuánto tiempo caído al año?**
  Respuesta: $1 - 0{,}001^2 = 99{,}9999\ \%$, que son unos 31,5 segundos al año. Con una sola copia serían 8,76 horas.
- **¿Por qué la cuenta $1-(1-a)^n$ suele ser demasiado optimista?**
  Respuesta: Porque supone fallas independientes, y en la práctica las copias comparten bastidor, fuente de poder, red, programa y configuración, así que a veces fallan a la vez.
- **Un programa pide 100 datos uno por uno, cada uno en su propio viaje. ¿Cuánto tarda con 0,5 ms de ida y vuelta y cuánto con 20 ms?**
  Respuesta: $100 \times 0{,}5 = 50$ ms y $100 \times 20 = 2.000$ ms, dos segundos: por eso se agrupan las peticiones y se acercan los datos.
- **La app manda un `put` a `n1` y vence el tiempo de espera. Nombra tres cosas que pudieron pasar y di cuáles dejaron el `put` aplicado.**
  Respuesta: Se perdió la petición (no se aplicó); `n1` estaba caído (no se aplicó); `n1` aplicó el `put` y se perdió la respuesta, o respondió lento (sí se aplicó). Desde el cliente son indistinguibles.
- **¿Qué ocurre con las falsas alarmas y con el tiempo para notar una caída real si subes el tiempo de espera?**
  Respuesta: Las falsas alarmas bajan (menos respuestas lentas pasan del plazo), pero la caída real tarda más en descubrirse, porque hay que esperar el plazo completo.
- **¿Es idempotente «sumar 10 puntos»? ¿Y `put(puntos:2, 364)`? ¿Cómo harías segura la primera con reintentos?**
  Respuesta: La suma no lo es (cada repetición suma otra vez); el `put` que fija el valor, sí. La suma se asegura con una clave de idempotencia: el servidor recuerda el identificador y no repite el efecto.
- **¿Por qué se dice que «exactamente una vez» es en realidad «al menos una vez más idempotencia»?**
  Respuesta: Porque con mensajes que se pueden perder no se puede garantizar que una operación se ejecute una sola vez, pero sí se puede reintentar hasta tener respuesta (al menos una) y hacer que los duplicados no cambien el estado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una «falla gris» (*gray failure*) y por qué un detector de fallas simple, que solo pregunta «¿respondes?», no la detecta?
   Pista: busca «gray failure cloud systems differential observability».
2. ¿Cómo genera un cliente un identificador único sin coordinarse con nadie, y qué diferencias hay entre un UUID versión 4 y uno versión 7?
   Pista: busca «UUID version 4 version 7 differences».
3. ¿Cómo se calcula un presupuesto de reintentos (*retry budget*), por ejemplo «los reintentos no pasan del 10 % de las peticiones», y por qué acota la carga cuando todo falla a la vez?
   Pista: busca «retry budget gRPC Envoy retry storm».
4. ¿Qué significa que la luz viaje en la fibra a unos 200.000 km/s y no a 300.000 km/s?
   Pista: busca «índice de refracción fibra óptica velocidad de propagación».
5. ¿Cómo se calcula la suma de verificación (*checksum*) de TCP con aritmética de complemento a uno?
   Pista: busca «TCP checksum one's complement».

## Para saber más

### Para saber más

- [Lamport: el correo de 1987 sobre qué es un sistema distribuido](https://lamport.azurewebsites.net/pubs/distributed-system.txt) · la definición famosa, en inglés
- [Las falacias de la computación distribuida](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) · la lista, su historia y sus consecuencias, en inglés
- [Kleppmann: notas del curso «Distributed Systems» de Cambridge](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) · fallas, relojes y consenso con rigor y claridad, en inglés
- [Tanenbaum y van Steen: Distributed Systems](https://www.distributed-systems.net/index.php/books/ds4/) · el libro de texto de referencia, de descarga libre, en inglés
- [Amazon Builders' Library: tiempos de espera, reintentos y espera con variación](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · cómo se reintenta bien en producción, en inglés
- [Stripe: solicitudes idempotentes](https://docs.stripe.com/api/idempotent_requests) · una clave de idempotencia en una API real, en inglés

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

---

# Particionado: repartir los datos entre muchas máquinas

*Tres réplicas del carrito protegen los datos de una caída, pero cada réplica guarda todo. Cuando la app de Café Ejemplo tenga más carritos que los que caben en un servidor, o más peticiones que las que un servidor atiende, copiar no alcanza: hay que repartir. Este capítulo explica las dos maneras de partir las claves (por rango o por hash), la idea que permite agregar un nodo moviendo solo una parte de los datos (el hashing consistente, con su anillo calculado de verdad en el laboratorio), cómo rebalancear sin apagar nada, qué hacer con la clave que todos piden a la vez y cómo sabe una petición adónde ir. Termina con la versión 3 del almacén: cinco nodos y cada clave en tres de ellos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué particionar: más datos y más carga de los que caben en un nodo

En el capítulo 5 cada réplica guardaba *todos* los datos. Eso resuelve la disponibilidad, pero no el tamaño ni la carga: tres réplicas de un conjunto que no cabe en un disco siguen sin caber, y tres réplicas que atienden lecturas siguen recibiendo todas las escrituras. La app de Café Ejemplo, con millones de clientes, tiene dos límites que replicar no mueve:

- **Capacidad:** el total de carritos, puntos y existencias supera lo que un servidor guarda en disco o en memoria.
- **Rendimiento:** las escrituras entran todas por cada réplica. Si un servidor aguanta 10.000 operaciones por segundo (una cifra de ejemplo) y la hora pico trae 200.000, hacen falta al menos veinte servidores que se *repartan* las operaciones, no veinte copias de lo mismo.

La solución es el **particionado** (*partitioning*, o *sharding*): partir el conjunto de claves en trozos llamados **particiones** (*partitions*, o *shards*) y poner cada trozo en un nodo distinto. Cada clave pertenece a una sola partición, y cada nodo guarda y atiende solo la suya. La capacidad y el rendimiento crecen con el número de nodos, siempre que el reparto sea parejo.

> **Imagínalo así.** Un archivo con millones de fichas no cabe en un mueble. Se compran veinte muebles y se pone una regla en la puerta: «de la A a la C, mueble 1; de la D a la F, mueble 2…». Quien busca una ficha mira la regla y va directo al mueble correcto, sin abrir los otros diecinueve. La regla es todo el problema: tiene que repartir las fichas parejo (no todos los apellidos empiezan con A), seguir funcionando cuando se compra un mueble más y ser tan simple que cualquiera sepa aplicarla.

Un aviso de vocabulario: **partición** se usa para dos cosas sin relación. La **partición de red** (*network partition*) de los capítulos 2 y 5 es que dos grupos de nodos no se puedan hablar; la **partición de datos** de este capítulo es un trozo del conjunto de claves. En este capítulo, «partición» sin más es la de datos.

Particionar y replicar se combinan: cada partición tiene sus propias réplicas, y así funcionan Cassandra, MongoDB, Kafka y Spanner. El capítulo 5 trató de cómo se copia una partición; este, de cómo se reparte el conjunto. Tiene un precio. Una operación que toca claves de dos particiones (la transferencia de puntos de Simón Ríos a Cecilia Salazar) ya no es local: exige coordinar a dos nodos, y es el tema del capítulo 11. Y las consultas por algo que no es la clave (todos los carritos que contienen un Capuchino) tienen dos caminos costosos: o se hace un **índice secundario local** en cada partición y la consulta se manda a todas y se juntan las respuestas (*scatter-gather*), o se mantiene un **índice secundario global**, partido a su vez, cuya actualización cruza particiones.

## Por rango de claves y por hash: consultas por rango frente a carga pareja

Hay dos maneras básicas de decidir a qué partición va una clave.

**Por rango** (*key-range partitioning*): se ordenan las claves y se reparte el orden en tramos contiguos, como las letras del archivo. Es lo que hacen Bigtable y su imitador de código abierto HBase, y las bases **SQL** (*Structured Query Language*) distribuidas CockroachDB, TiKV y Spanner, y es una opción de MongoDB. Su gran ventaja es que las claves vecinas viven juntas: una **consulta por rango** (*range query*), como «los carritos del 1 al 20», toca una sola partición, y los datos dentro de ella están ordenados. Su peligro son los **puntos calientes** (*hot spots*): si la clave sigue el tiempo (`pedido:2026-03-31T10:15…`), todas las escrituras de hoy caen en el último rango y un solo nodo trabaja mientras los demás esperan. Se arregla anteponiendo algo que reparta, como el identificador del cliente o de la sucursal, a costa de perder el orden global por fecha.

**Por hash** (*hash partitioning*): se aplica una función de *hash* (huella o resumen de longitud fija) a la clave y se reparte el espacio de valores del *hash*. Una buena función dispersa las claves vecinas por todas partes, así que reparte la carga pareja aunque las claves sean secuenciales. Es la elección de Dynamo, Cassandra, Redis Cluster, la opción *hashed* de MongoDB y Kafka (que usa el *hash* de la clave del mensaje). El precio: se pierde el orden. «Los carritos del 1 al 20» ya no están juntos y la consulta debe preguntar a todos los nodos.

*Diagrama: **Por rango y por hash con tres nodos.** Arriba, por rango del texto: `n1` guarda de la «a» a la «m» (los `carrito:…`), `n2` de la «m» a la «s» (los `puntos:…`) y `n3` de la «s» en adelante (`stock:…`); las claves `puntos:10` a `puntos:19` están juntas en `n2` y la consulta por rango toca un solo nodo, pero las claves secuenciales cargan siempre la última partición. Abajo, por hash: el espacio de 0 a 2³² se parte en tres tramos iguales y las claves `puntos:1` a `puntos:8` caen en sus posiciones reales de MurmurHash3, una función de *hash* no criptográfica rápida (tres en `n1`, cuatro en `n2`, una en `n3`); la carga es pareja, pero `puntos:10` a `puntos:19` caen en los tres nodos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-1))

|  | Por rango | Por hash |
|---|---|---|
| Claves vecinas | Juntas | Dispersas |
| Consulta por rango | Barata (una o pocas particiones) | Costosa (a todas) |
| Carga con claves secuenciales | Un punto caliente | Pareja |
| Dónde se ve | Bigtable, HBase, CockroachDB, Spanner | Dynamo, Cassandra, Redis Cluster |

Hay un término medio muy usado. Cassandra y DynamoDB usan una **clave compuesta**: la primera parte, la **clave de partición** (*partition key*), se pasa por *hash* para elegir el nodo, y la segunda, las **columnas de agrupamiento** (*clustering columns*), ordena las filas *dentro* de la partición. Así los pedidos de un cliente (misma clave de partición) están juntos y ordenados por fecha, pero los clientes se dispersan (ya lo vimos en el [capítulo 13 de Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html)).

Queda por decidir cómo se parte el espacio de *hash*. La idea más simple, **`hash mod N`** (el nodo número `hash % N` de una lista de `N` nodos), reparte parejo pero tiene un defecto grave que explica la sección siguiente.

## *Hashing* consistente (Karger y otros, 1997) y los nodos virtuales

Con `hash mod N`, al pasar de 5 a 6 nodos cambia el divisor, y el nodo de casi toda clave cambia con él. Con 120 claves de ejemplo (`puntos:1` a `puntos:60` y `carrito:1` a `carrito:60`) y la función MurmurHash3 de 32 bits con semilla 0, **99 de 120 (el 82,5 %) cambian de nodo**. En teoría se mueven $n/(n+1) = 5/6 \approx 83{,}3\,\%$. Un clúster que al crecer debe copiar cuatro quintos de sus datos no puede crecer en caliente. Lo ideal sería mover solo lo que el nodo nuevo necesita guardar: $1/6 \approx 16{,}7\,\%$.

El **hashing consistente** (*consistent hashing*, de David Karger y colegas, 1997, concebido para repartir páginas web entre cachés) lo logra con una idea geométrica. El espacio de *hash* de 32 bits, de $0$ a $2^{32}-1$, se dibuja como un **anillo** (*ring*): después del mayor valor se vuelve al 0. Cada nodo recibe una o más posiciones, sus **fichas** (*tokens*), calculadas con el mismo *hash*: el nodo `nK` pone una ficha en `murmur3("nK#0")`, otra en `murmur3("nK#1")` y así. Una clave pertenece a la **primera ficha igual o mayor que su *hash***, dando la vuelta al final.

**Definición 6.1** (anillo de hashing consistente). Dado un conjunto de nodos y un número $V$ de **nodos virtuales** (*virtual nodes*, o *vnodes*) por nodo, el anillo es la lista ordenada de las fichas $(\operatorname{murmur3}(\texttt{nK\#}i),\ \texttt{nK})$ para cada nodo $\texttt{nK}$ y cada $i = 0,\dots,V-1$. El **dueño** de una clave es el nodo de la primera ficha con posición mayor o igual que el *hash* de la clave (volviendo al principio si no hay). La **lista de preferencia** (*preference list*) de tamaño $N$ son los primeros $N$ nodos *distintos* que se encuentran al recorrer el anillo desde ese punto en el sentido de las agujas del reloj: el dueño y las réplicas de la clave.

*Diagrama: **El anillo del almacén: cinco nodos, ocho fichas cada uno.** Un círculo con el 0 arriba y las 40 fichas repartidas; cada tramo se pinta del color del nodo cuya ficha lo cierra. Se marcan cuatro claves: `puntos:2` (hash 4.176.007.016, casi al final del círculo), `puntos:15`, `carrito:15` y `stock:3:14`. Una tabla da, para cada una, su lista de preferencia con $N = 3$: `puntos:2` en `n2`, `n3`, `n5`; `puntos:15` en `n1`, `n5`, `n3`; `carrito:15` en `n1`, `n4`, `n5`; `stock:3:14` en `n3`, `n5`, `n1`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-2))

Sigamos una clave. `puntos:2` tiene *hash* 4.176.007.016 (`0xF8E8CF68`), a las 97,2 % del círculo. La ficha anterior en el anillo es de `n4` (4.158.493.837) y la siguiente de `n2` (4.264.839.985), así que su dueño es `n2`. Seguimos en el sentido de las agujas: los siguientes nodos distintos son `n3` y `n5`. Esa es su lista de preferencia, y es la que usará el almacén.

**Teorema 6.2** (movimiento mínimo del anillo). Se agrega un nodo a un anillo de $n$ nodos. Entonces: (a) una clave solo puede cambiar de dueño a favor del nodo nuevo, nunca entre nodos viejos (**monotonía**, *monotonicity*); (b) si las posiciones de las fichas y de las claves son uniformes e independientes, la fracción esperada de claves que cambian de dueño es $1/(n+1)$.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#c6-movimiento).** (a) El dueño de una clave es la primera ficha que se encuentra a partir de su *hash*. Agregar un nodo solo inserta fichas nuevas: las viejas siguen en su lugar. Si ninguna ficha nueva cae entre el *hash* de la clave y su dueño anterior, la primera ficha encontrada sigue siendo la misma. Si alguna cae, la primera que se encuentra es una nueva, y por tanto el dueño nuevo es el nodo agregado. (b) Las fichas de todos los nodos se sortean igual, así que los $n+1$ nodos son intercambiables: cada uno tiene la misma parte esperada del círculo, $1/(n+1)$. Las claves que se mueven son exactamente las que caen en los tramos del nodo nuevo, y con claves uniformes la fracción esperada de claves es la fracción esperada del círculo. $\blacksquare$

∎

Con una sola ficha por nodo, el teorema se cumple solo *en promedio*: el sorteo de cinco posiciones deja tramos muy desiguales. Con $V = 1$ y las 120 claves, la carga en los cinco nodos es `n1` 27, `n2` 43, `n3` 8, `n4` 28 y `n5` 14, cuando lo perfecto es 24 para cada uno. La solución es dar a cada nodo **muchas fichas**: los **nodos virtuales** de Dynamo y Cassandra. Cada nodo físico aparece en muchos puntos del anillo, los tramos se vuelven pequeños y numerosos, y las desigualdades se promedian. Un nodo más potente puede recibir más fichas que uno chico.

Los números del almacén, con $V = 8$ (el valor del curso), son los del diagrama: 40 fichas y, al agregar `n6`, **23 de las 120 claves (19,2 %) cambian de dueño** frente a las 99 de `hash mod N`. Con $V = 1$ son 14 (11,7 %) y con $V = 64$, 16 (13,3 %): las cifras fluctúan alrededor de lo ideal, 20 claves (16,7 %).

*Diagrama: **Claves que cambian de nodo al pasar de 5 a 6 nodos, de 120.** Cuatro barras: `hash mod N`, 99 (82,5 %); anillo con $V = 1$, 14 (11,7 %); con $V = 8$, 23 (19,2 %); con $V = 64$, 16 (13,3 %). Una línea punteada marca lo ideal: 1/6, es decir, 20 claves (16,7 %).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-3))

> **Laboratorio interactivo: Un anillo de hashing consistente: agrega y quita nodos y mira qué fracción de las claves se mueve, comparada con `hash mod N`**
>
> Pulsa «n6 · fuera» con los valores por omisión (cinco nodos, V = 8): 23 de las 120 claves (19,2 %) se mueven con el anillo y 99 (82,5 %) con `hash mod N`. Cambia V a 1 y a 64 y repite: debes ver 14 y 16. Quita después un nodo cualquiera y mira que, en el anillo, solo se mueven las claves de ese nodo. En la caja «Consulta una clave» escribe `puntos:2`, `puntos:15`, `carrito:15` o `stock:3:14` y comprueba sus listas de preferencia.
>
> Las 120 claves son `puntos:1` a `puntos:60` y `carrito:1` a `carrito:60`. La función es MurmurHash3 de 32 bits con semilla 0 sobre la clave en UTF-8; las fichas del nodo `nK` son `murmur3('nK#0')` a `murmur3('nK#V-1')`. Con `hash mod N` el nodo de la clave es el que ocupa la posición `hash mod N` de la lista de nodos ordenada por nombre. El anillo gira desde el 0 (arriba) en el sentido de las agujas del reloj; las claves están en el círculo interior, coloreadas con su dueño, y las que cambiaron de nodo llevan un borde negro.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-lab-1

Falta contestar qué tan parejo reparte el anillo según $V$. El segundo laboratorio lo mide de dos maneras: contando las claves que recibe cada nodo y midiendo qué parte del círculo le toca. Con **pocas claves** la comparación engaña: con 120, ni $V = 64$ las reparte parejo (`n2` recibe 36 de 120 cuando lo perfecto es 24), en parte por el azar del muestreo. Con **más claves** se ve la tendencia:

| Claves | $V = 1$ (más cargado / promedio) | $V = 8$ | $V = 64$ | $V = 256$ |
|---|---|---|---|---|
| 120 | 1,79 | 1,75 | 1,50 | 1,42 |
| 1.200 | 2,08 | 1,52 | 1,15 | 1,14 |
| 12.000 | 2,19 | 1,53 | 1,19 | 1,15 |

Un nodo con $V = 1$ puede recibir más del doble del promedio; con $V = 64$, un 15 a 20 % más. Aun así el reparto no llega a ser perfecto: los tramos del círculo son aleatorios, y la desigualdad baja despacio al crecer $V$. Más fichas también hacen más lentas las reparaciones y el rebalanceo; es un compromiso, no un «cuanto más, mejor».

> **Laboratorio interactivo: Cambia el número de nodos virtuales y mira cómo se empareja la carga entre los servidores**
>
> Mueve el deslizador de V (de 1 a 256) con 120 claves: con V = 8 los cinco nodos reciben 21, 42, 25, 20 y 12. Sube a 1.200 y a 12.000 claves y mira cómo la barra de las claves se acerca a la del anillo. Observa también que la gráfica de la derecha, la parte del anillo que le toca a cada nodo, no depende del número de claves, y que baja despacio al subir V.
>
> Cinco nodos, `n1` a `n5`, en el anillo de MurmurHash3 de 32 bits (semilla 0). A la izquierda se cuentan las claves que caen en cada nodo; a la derecha, la fracción del círculo que le toca, que no depende de las claves. Con pocas claves hay además azar de muestreo: por eso conviene subir el número de claves. La línea punteada es el reparto perfecto (1/5).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-lab-2

### Práctica (en la terminal): El anillo del almacén en Python: las listas de preferencia y las claves que se mueven

Vas a calcular con la biblioteca `mmh3` (MurmurHash3) el mismo anillo del diagrama y repetir la cuenta de claves movidas. Usa la carpeta de práctica `distribuidos` del capítulo 5 (si no la tienes, créala con `mkdir` y crea ahí un entorno virtual con `python -m venv .venv`). Instala la biblioteca en el entorno:

```
# Windows (PowerShell)
cd $HOME\distribuidos
.venv\Scripts\python -m pip install mmh3

# macOS y Linux
cd ~/distribuidos
source .venv/bin/activate
pip install mmh3
```

Guarda el programa como `anillo_mmh3.py`:

```
import bisect

import mmh3

def murmur3(clave):
    return mmh3.hash(clave, 0, signed=False)         # MurmurHash3 de 32 bits, semilla 0

def anillo(nodos, v):
    return sorted((murmur3(f"{n}#{i}"), n) for n in nodos for i in range(v))

def preferencia(toks, clave, n=3):
    posiciones = [t for t, _ in toks]
    i = bisect.bisect_left(posiciones, murmur3(clave)) % len(toks)
    lista = []
    while len(lista) < n:
        nodo = toks[i % len(toks)][1]
        if nodo not in lista:
            lista.append(nodo)
        i += 1
    return lista

cinco = ["n1", "n2", "n3", "n4", "n5"]
anillo5 = anillo(cinco, 8)
print("40 fichas en el anillo; las tres primeras:", anillo5[:3])
for clave in ["puntos:2", "puntos:15", "carrito:15", "stock:3:14"]:
    print(f"{clave:<11} hash {murmur3(clave):>10}  réplicas: {preferencia(anillo5, clave)}")

claves = [f"puntos:{i}" for i in range(1, 61)] + [f"carrito:{i}" for i in range(1, 61)]
for v in (1, 8, 64):
    antes, despues = anillo(cinco, v), anillo(cinco + ["n6"], v)
    movidas = sum(preferencia(antes, c, 1) != preferencia(despues, c, 1) for c in claves)
    print(f"V={v:<2}: al agregar n6 se mueven {movidas} de {len(claves)} claves ({movidas / len(claves):.1%})")
movidas = sum(murmur3(c) % 5 != murmur3(c) % 6 for c in claves)
print(f"hash mod N, de 5 a 6 nodos: se mueven {movidas} de {len(claves)} claves ({movidas / len(claves):.1%})")
```

```
# Windows (PowerShell)
.venv\Scripts\python anillo_mmh3.py

# macOS y Linux
python anillo_mmh3.py
```

1. Cambia el 8 de `anillo(cinco, 8)` por 1 y mira cómo cambian las listas de preferencia.
2. Agrega `"n6"` a la lista `cinco` y vuelve a imprimir las listas: ¿qué clave cambió de réplicas?
3. Cambia 60 por 600 en los dos `range` de `claves` y mira cuántas claves se mueven ahora.

**Qué observar:** que `puntos:2` da `['n2', 'n3', 'n5']`, `puntos:15` da `['n1', 'n5', 'n3']`, `carrito:15` da `['n1', 'n4', 'n5']` y `stock:3:14` da `['n3', 'n5', 'n1']`; que al agregar `n6` se mueven 14, 23 y 16 claves con V = 1, 8 y 64 (Python escribe 11.7 %, con punto) frente a 99 de 120 (82.5 %) con `hash mod N`; y que `hash mod N` mueve casi todo aunque la función de *hash* sea buena: lo que importa es cómo se usa su resultado.

## Rebalancear sin detener el sistema

Los clústeres crecen, se encogen y pierden nodos. El **rebalanceo** (*rebalancing*) es mover particiones entre nodos para que la carga y los datos queden parejos. Tiene tres requisitos: después, la carga debe repartirse bien; durante, el sistema debe seguir leyendo y escribiendo; y debe mover **solo lo necesario**, para no saturar la red ni los discos. `hash mod N` incumple el tercero (mueve 82,5 %); el anillo cumple los tres.

Hay tres estrategias de particiones, y los sistemas reales combinan ideas:

- **Número fijo de particiones, muchas más que nodos.** Se crean, por ejemplo, 16.384 particiones desde el principio y lo que se mueve entre nodos son particiones enteras. Es el caso de Redis Cluster (16.384 ranuras), de Elasticsearch (el número de fragmentos primarios se fija al crear el índice), de Kafka (particiones por tema) y de Couchbase. Es simple, pero el número tiene que elegirse bien desde el principio.
- **Particiones dinámicas.** Una partición que crece demasiado se **parte** en dos, y dos pequeñas se **unen**. Es lo que hacen Bigtable y HBase (con los *tablets* y *regions*), CockroachDB y MongoDB (con los *chunks*). Se adapta a los datos, no al número de nodos.
- **Proporcional a los nodos.** Cada nodo tiene un número fijo de fichas, y al llegar uno nuevo toma fichas de los demás. Es el anillo de Cassandra.

El proceso para agregar un nodo es parecido en todas, y lo muestra el diagrama: el nodo nuevo anuncia sus fichas; los dueños actuales de los tramos que pasan a él le **transmiten** esos datos en segundo plano, con un límite de velocidad para no ahogar la producción; mientras tanto, el dueño oficial sigue siendo el viejo, que atiende las lecturas y sigue recibiendo las escrituras, y las copia también al nodo nuevo para que no se pierda ninguna; cuando el nodo nuevo está al día, el mapa de dueños cambia **de una sola vez**, las peticiones empiezan a ir al nodo nuevo y los viejos borran lo que ya no les toca. Si hubiera un momento en que dos nodos se creyeran dueños de la misma clave, aparecería un problema parecido al cerebro dividido del capítulo 5; por eso hay dos caminos para el mapa. Uno es **atómico y acordado**: el cambio de dueño lo decide un servicio de coordinación (capítulos 9 y 13) y todos ven el mismo mapa. El otro es **eventual y tolerado con redirecciones**: el mapa se propaga por rumor (capítulo 4) y quien tiene un mapa viejo recibe una redirección (más abajo).

*Diagrama: **Agregar `n6` sin detener el almacén.** Cuatro líneas de tiempo: el cliente `c1` y los nodos `n1`, `n2` y `n6` (nuevo). ① `n6` se une y anuncia sus fichas a `n1` y `n2`. ② Los dueños anteriores le transmiten, en segundo plano (líneas punteadas), las claves de los tramos que pasan a `n6`. ③ Un `put` de `c1` en una clave que se está moviendo va a `n1`, que sigue siendo el dueño, y también se copia a `n6`; un `get` lo contesta `n1`. ④ `n6` avisa que está listo. ⑤ El mapa cambia y `c1` empieza a leer de `n6`. ⑥ `n1` y `n2` borran lo que ya no les toca.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-4))

¿Rebalancear solo o con un humano? Algunos sistemas lo hacen **automático** (rápido y sin intervención), pero junto con un detector de fallas es peligroso: un nodo lento por exceso de carga parece muerto, el sistema reparte su carga entre los demás, los sobrecarga y desata una cascada. Muchos sistemas proponen el cambio de mapa y esperan que un operador lo apruebe, o limitan cuánto se mueve a la vez. Y con réplicas hay más movimiento: al agregar `n6` al almacén con $N = 3$, **60 de las 120 claves** (la mitad, $N/6$) tienen ahora una réplica en `n6`, y la lista de `puntos:15` pasó de `n1`, `n5`, `n3` a `n1`, `n5`, `n6`.

## Claves calientes y cómo repartirlas

El *hash* reparte parejo **las claves**, no **la carga**. Si una sola clave recibe la mitad de las peticiones, cae en un solo nodo (más sus réplicas) sin importar cuántos nodos haya. Es el caso de la cuenta con millones de seguidores, del producto en oferta que todos ponen en el carrito o de un contador global que cada petición incrementa. Agregar nodos no ayuda.

Hay cuatro maneras de atacarlo, de más simple a más costosa:

1. **Una caché delante.** Si la clave se lee mucho más de lo que se escribe, una caché la sirve sin tocar al nodo ([Backend y APIs](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html)).
2. **Repartir las lecturas entre las réplicas** de la clave, a cambio de leer datos algo viejos (capítulo 5).
3. **Partir la clave en varias.** Se le agrega un sufijo al azar: en lugar de `promo:hoy`, se escribe en `promo:hoy#0`, `promo:hoy#1`, `promo:hoy#2` o `promo:hoy#3`, elegido al azar en cada escritura. Con el anillo de $V = 8$, esas cuatro claves caen en `n2`, `n2`, `n5` y `n4`: la carga, que era toda de `n2`, queda mitad en `n2`, un cuarto en `n5` y un cuarto en `n4`. El costo es que **leer** exige consultar las cuatro y juntar los resultados, así que solo sirve para datos que se pueden combinar: un contador (se suman), un conjunto (se unen). Los **CRDT** (*Conflict-free Replicated Data Types*, tipos de datos replicados sin conflicto) del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html) son los tipos de datos hechos para eso.
4. **Aceptar que es una sola.** El último Pastel de zanahoria de Mirador (`stock:3:14`) no se puede dividir en cuatro: es un dato con una regla («nunca menos de cero») que exige un orden único de las compras. Para esos casos hace falta consenso (capítulo 9) o transacciones (capítulo 11), no más trozos.

Los puntos calientes por rango se resuelven de otro modo: prefijar la clave con un número de cubeta (`17#pedido:2026-03-31…`) que reparta las escrituras de un mismo instante, o partir antes de tiempo el rango que se está calentando. Algunos sistemas detectan los rangos calientes y los parten solos.

## Encaminar una petición: quién sabe dónde está cada clave

Con las claves repartidas, una petición `get(carrito:15)` debe llegar al nodo correcto. Es el problema del **encaminamiento** (*request routing*), y tiene tres respuestas:

1. **Cualquier nodo recibe y reenvía.** El cliente habla con un nodo al azar; si no es el dueño, la petición salta al que sí lo es. Todos los nodos conocen el mapa. Es el modo de Dynamo y Cassandra, donde el nodo que recibe actúa de **coordinador**.
2. **Una capa de enrutamiento.** Un servidor intermedio guarda el mapa y manda cada petición. Es `mongos` en MongoDB, `vtgate` en Vitess, o un proxy.
3. **El cliente conoce el mapa.** El cliente guarda la asignación y va directo, sin saltos intermedios. Es Redis Cluster con sus clientes «conscientes del clúster» y Kafka, cuyo cliente pide a un nodo los metadatos de qué nodo lidera cada partición.

*Diagrama: **Tres maneras de saber adónde ir.** Tres columnas, cada una con el trayecto de un `get` de `carrito:15` cuyo dueño es `n1`. Izquierda: `c1` le pregunta a `n3`, que no es el dueño y lo reenvía a `n1`; la respuesta vuelve a `c1`. Centro: `c1` habla con un enrutador que tiene el mapa y que lo manda a `n1`. Derecha: `c1` tiene el mapa y va directo a `n1`; si el mapa está viejo, el nodo contesta una redirección (`MOVED`) y el cliente lo actualiza.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-5))

Queda la pregunta incómoda: ¿cómo se mantiene al día el mapa? Cuando se mueve una partición, los clientes, enrutadores y nodos tienen mapas viejos por un rato. Se resuelve de dos maneras: o los nodos se enteran por **rumor** (*gossip*, capítulo 4), como en Dynamo y Cassandra; o el mapa vive en un **servicio de coordinación** (ZooKeeper o etcd, capítulos 9 y 13) que los demás consultan y observan. Y se tolera el mapa viejo con redirecciones: en Redis Cluster, el nodo que recibe una clave que no es suya contesta `-MOVED 3999 127.0.0.1:6381` (el número es la ranura y la dirección es el dueño nuevo) y el cliente actualiza su mapa; `-ASK` redirige solo esa petición al nodo de destino (el cliente le envía `ASKING`) sin cambiar el mapa, mientras la ranura aún se está moviendo; solo `-MOVED` actualiza el mapa.

Redis Cluster usa la estrategia de número fijo de particiones: la clave se pasa por **CRC16** (una función de suma de verificación) y se toma el resto de dividir entre **16.384**, lo que da una de 16.384 **ranuras** (*hash slots*); cada nodo tiene un conjunto de ranuras. Las claves con una **etiqueta** entre llaves, como `{cliente:15}.carrito` y `{cliente:15}.puntos`, calculan su ranura solo con lo que va dentro, de modo que caen en el mismo nodo y se pueden usar juntas en una operación de varias claves.

### Práctica (en la terminal): Las 16.384 ranuras de Redis Cluster calculadas a mano

Vas a calcular la ranura de las claves del almacén con la misma fórmula de Redis Cluster (`CRC16(clave) mod 16384`) y ver qué hacen las etiquetas. No necesitas Redis: Python trae la función en `binascii.crc_hqx`. Repartiremos las ranuras en tres nodos A, B y C. Guarda el programa como `ranuras_redis.py` en la carpeta `distribuidos`:

```
import binascii

RANURAS = 16384
NODOS = {"A": range(0, 5461), "B": range(5461, 10923), "C": range(10923, 16384)}

def ranura(clave):
    """CRC16 (variante XMODEM) de la clave módulo 16384; si hay {etiqueta}, solo cuenta lo de adentro."""
    i, j = clave.find("{"), clave.find("}")
    if i != -1 and j > i + 1:
        clave = clave[i + 1:j]
    return binascii.crc_hqx(clave.encode(), 0) % RANURAS

def dueno(clave):
    r = ranura(clave)
    return next(n for n, rango in NODOS.items() if r in rango)

print("CRC16 de '123456789':", hex(binascii.crc_hqx(b"123456789", 0)), "(el valor de referencia es 0x31c3)")
print("somekey               ranura", ranura("somekey"), "(la documentación de Redis da 11058)")
for clave in ["puntos:2", "puntos:15", "carrito:15", "stock:3:14"]:
    print(f"{clave:<22} ranura {ranura(clave):>5}  nodo {dueno(clave)}")
print("--- con etiquetas {...}, las claves de un mismo cliente caen en la misma ranura")
for clave in ["{cliente:15}.carrito", "{cliente:15}.puntos", "cliente:15.carrito", "foo{hash_tag}"]:
    print(f"{clave:<22} ranura {ranura(clave):>5}  nodo {dueno(clave)}")
```

```
# Windows (PowerShell)
.venv\Scripts\python ranuras_redis.py

# macOS y Linux
python3 ranuras_redis.py
```

1. Agrega tus propias claves a la lista y mira en qué nodo caen.
2. Cambia el reparto `NODOS` para que `C` tenga solo la mitad de las ranuras que tiene ahora.

**Qué observar:** que el valor de comprobación de CRC16 es `0x31c3` y que `somekey` da 11058 (los dos coinciden con la especificación y la documentación de Redis); que `puntos:2` cae en la ranura 14042 (nodo C), `puntos:15` en la 9852 (B), `carrito:15` en la 11910 (C) y `stock:3:14` en la 1344 (A); que `{cliente:15}.carrito` y `{cliente:15}.puntos` caen en la misma ranura, la 5499, mientras que `cliente:15.carrito`, sin llaves, cae en otra (la 13051); y que `foo{hash_tag}` da 2515, otro valor de la documentación.

## El almacén clave-valor, versión 3: particiones replicadas

La **versión 3** del almacén une los capítulos 5 y 6: **cinco nodos**, `n1` a `n5`, en un anillo de *hashing* consistente con $V = 8$, y cada clave guardada en $N = 3$ de ellos (su lista de preferencia), con $R = 2$ y $W = 2$. La partición no es un nodo, sino un tramo del anillo con sus tres réplicas.

| Clave | Hash | Réplicas (N = 3) |
|---|---|---|
| `puntos:2` | 4.176.007.016 | `n2`, `n3`, `n5` |
| `puntos:15` | 381.299.749 | `n1`, `n5`, `n3` |
| `carrito:15` | 2.961.564.575 | `n1`, `n4`, `n5` |
| `stock:3:14` | 2.283.846.615 | `n3`, `n5`, `n1` |

Un `put` va a un nodo cualquiera, el **coordinador** (*coordinator*), que calcula la lista de preferencia de la clave y la manda a sus tres réplicas; confirma cuando responden dos. Un `get` pide a las réplicas y se queda con la versión mayor, igual que en el capítulo 5. Lo nuevo es el **quórum relajado** (*sloppy quorum*) **con aviso** (*hinted handoff*): si una de las tres réplicas está caída (en la figura, `n4`), el coordinador deja la copia en el siguiente nodo del anillo que no es réplica (`n2`) con una nota «esto es para `n4`», y cuando `n4` vuelve, `n2` se la entrega. La nota no cuenta como confirmación: aquí hicieron falta `n1` y `n5`.

*Diagrama: **`put(carrito:15)` con `n4` caído.** Cinco líneas de tiempo: `c1`, el coordinador `n1`, `n4` (caído), `n5` y `n2`. `c1` manda el `put` a `n1`, que lo aplica y lo copia a `n4` (el mensaje se pierde, ✕) y a `n5`. `n5` confirma; con `n1` son dos de tres, y `n1` contesta OK a `c1`. Después `n1` guarda en `n2` el dato con un aviso para `n4`. Cuando `n4` vuelve, `n2` se lo entrega y `n4` lo aplica.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html#06-diagrama-6))

Qué ganamos y qué no, respecto de la versión 2:

- **Capacidad.** Cada nodo guarda las claves de tres de cada cinco: con las 120 claves, entre 59 y 79 copias por nodo de las 360 que hay (lo ideal es 72). Los cinco nodos guardan $5/3 \approx 1{,}67$ veces lo que cabe en uno. Con más nodos la proporción mejora: es $n/N$.
- **Carga.** Las escrituras de claves distintas van a grupos distintos de nodos.
- **Crecer.** Agregar `n6` mueve las claves que le tocan (60 de 120 reciben una réplica en `n6`) sin tocar al resto.
- **Fallas.** Si cae un nodo, cada clave conserva al menos dos réplicas y el quórum $R = W = 2$ sigue sirviendo. Si caen dos a la vez, algunas claves se quedan sin quórum: con `n2` y `n3` caídos, 36 de las 120 (30 %), entre ellas `puntos:2`, tienen una sola réplica viva; con `n4` y `n5`, 22 (18,3 %). `carrito:15`, con `n1`, `n4` y `n5`, pierde dos réplicas en el segundo caso.
- **Lo que sigue faltando.** Seguimos sin líder ni orden global; las lecturas con quórum no son linealizables (capítulo 5); y `puntos:2` y `puntos:15` ahora viven en grupos distintos de nodos, así que la transferencia de Simón Ríos a Cecilia Salazar es una operación entre dos particiones, que el capítulo 11 resuelve con confirmación en dos fases sobre grupos de Raft. Para `stock:3:14` hace falta el consenso del capítulo 9.

## La idea clave

Particionar es partir el conjunto de claves en trozos y poner cada uno en un nodo distinto para crecer en capacidad y rendimiento; se combina con la replicación, que copia cada trozo. **Por rango** conserva el orden (consultas por rango baratas) pero arriesga puntos calientes; **por hash** reparte parejo y pierde el orden. Con `hash mod N`, agregar un nodo mueve casi todo (99 de 120 claves, 82,5 %); con **hashing consistente** solo se mueve la parte que le toca al nodo nuevo (alrededor de 1/6), porque las claves solo cambian de dueño a favor del nodo agregado, y los **nodos virtuales** parejan la carga. Rebalancear es transmitir los datos en segundo plano y cambiar el mapa de una sola vez. Una clave caliente no se arregla con más nodos: se parte en varias, si sus datos se pueden combinar, o se coordina. Y el mapa de dueños debe estar al alcance de quien manda una petición, con redirecciones para tolerar mapas viejos.

## Pruébate

### Pruébate

- **¿Por qué `hash mod N` mueve el 82,5 % de las claves al pasar de 5 a 6 nodos, y cuánto sería lo ideal?**
  Respuesta: Porque cambia el divisor, y casi todo resto cambia con él (en teoría se mueve $n/(n+1) = 5/6$). Lo ideal es mover solo lo que le toca al nodo nuevo, $1/6 \approx 16{,}7\,\%$, unas 20 de las 120 claves.
- **En el anillo de $V = 8$, ¿cuál es el dueño de `puntos:2` y cuáles son sus dos réplicas?**
  Respuesta: Su dueño es `n2` (la primera ficha igual o mayor que 4.176.007.016, la de 4.264.839.985); sus réplicas son los siguientes nodos distintos del anillo: `n3` y `n5`.
- **¿Por qué al agregar un nodo al anillo una clave nunca pasa de un nodo viejo a otro nodo viejo?**
  Respuesta: Porque agregar un nodo solo inserta fichas nuevas. La primera ficha que una clave encuentra a partir de su *hash* o es la que ya encontraba o es una nueva, que es del nodo agregado (monotonía).
- **¿Para qué sirven los nodos virtuales si el anillo ya reparte por *hash*?**
  Respuesta: Con una sola ficha por nodo los tramos del círculo salen muy desiguales: con $V = 1$ y 120 claves, un nodo recibió 43 y otro 8. Con muchas fichas por nodo los tramos pequeños se promedian y la carga se empareja, y un nodo más potente puede recibir más fichas.
- **Un contador de visitas recibe 30.000 incrementos por segundo y cada nodo aguanta 10.000. ¿Sirve agregar nodos? ¿Qué sí sirve?**
  Respuesta: No: el *hash* lleva todos los incrementos de una clave al mismo nodo. Sirve partirla en $K$ claves con sufijo al azar, con $K$ de 8 a 16: cada una recibe de 1.875 a 3.750 por segundo y, en promedio, ningún nodo pasa de 10.000 aunque alguno reciba dos sufijos. Con $K = 4$ no alcanza: dos sufijos en un mismo nodo ya suman 15.000. Se suman al leer, porque un contador se puede combinar.
- **¿Qué hace un cliente de Redis Cluster que recibe `-MOVED 3999 127.0.0.1:6381`?**
  Respuesta: Actualiza su mapa (la ranura 3999 ahora es del nodo en esa dirección) y repite la petición contra ese nodo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *hashing* de encuentro (*rendezvous hashing* o HRW) y el *jump consistent hash* (Lamping y Veach, 2014), y cuándo se prefieren al anillo?
   Pista: busca «rendezvous hashing highest random weight» y «jump consistent hash».
2. ¿Por qué Cassandra bajó el número de fichas por nodo por omisión (`num_tokens`) en la versión 4.0, y qué cambia con un algoritmo de asignación de fichas?
   Pista: busca «Cassandra num_tokens 16 allocate_tokens_for_keyspace».
3. En un sistema por rangos como CockroachDB, ¿qué criterios (tamaño, carga) disparan la partición de un rango y cómo se elige el nodo al que va la mitad nueva?
   Pista: busca «CockroachDB range split load-based rebalancing».
4. ¿Por qué Cassandra desaconseja los índices secundarios clásicos en columnas con muchos valores distintos y qué los reemplaza (vistas materializadas, índices SAI, *Storage-Attached Indexes*)?
   Pista: busca «Cassandra secondary index SAI materialized views».
5. ¿Qué pasa si la ventana de actividad del balanceador de MongoDB es corta frente al ritmo de ingreso de una clave de *shard* monótona?
   Pista: busca «MongoDB shard key monotonically increasing balancer window».

## Para saber más

### Para saber más

- [Karger y otros, «Consistent Hashing and Random Trees» (1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) · el artículo original del hashing consistente, en inglés
- [Dynamo: el almacén clave-valor de alta disponibilidad de Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) · el particionado, los nodos virtuales y la lista de preferencia, en inglés
- [Cassandra: Dynamo](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) · el anillo, los nodos virtuales y la elección de réplicas, en inglés
- [Bigtable: un sistema de almacenamiento distribuido para datos estructurados](https://research.google.com/archive/bigtable-osdi06.pdf) · el particionado por rango con tablets, en inglés
- [Especificación de Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · las 16.384 ranuras, las etiquetas y las redirecciones MOVED y ASK, en inglés
- [MongoDB: sharding](https://www.mongodb.com/docs/manual/sharding/) · claves de shard por rango y por hash, chunks y balanceador, en inglés
- [Martin Kleppmann, Designing Data-Intensive Applications](https://dataintensive.net/) · el capítulo 6 trata el particionado con más detalle, en inglés

---

# Modelos de consistencia, CAP y PACELC

*La app de Café Ejemplo agrega un Croissant al carrito del cliente 15 y, un instante después, la caja de Mirador abre ese mismo carrito y no lo ve. ¿Es un error? Depende de lo que el almacén prometió, y «consistente» es la palabra que más promesas distintas esconde. Este capítulo las separa y las ordena de la más fuerte (como si hubiera una sola copia) a la más débil (las copias acaban iguales), define cada una con precisión, muestra cómo se comprueba con un verificador y demuestra el teorema CAP (de *consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones): durante una partición de red hay que elegir entre responder y responder lo correcto. Termina con PACELC, que recuerda que la elección también existe cuando todo funciona, y con la diferencia entre el aislamiento de una transacción y la consistencia de las réplicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué promete una base de datos cuando dice «consistente»: la confusión de nombres

En el almacén del curso, versión 2 (tres réplicas `n1`, `n2` y `n3` del carrito del cliente 15, `carrito:15`), el cliente agrega un Croissant desde la app de su teléfono. Lo configuramos con W = 1 y R = 1: confirmar tras una sola réplica y replicar después, la variante con replicación asíncrona. La escritura entra por `n1`, que confirma enseguida y avisa a las otras dos. Medio segundo después, la caja de Mirador consulta el carrito y le contesta `n3`, que todavía no recibió el aviso: sin Croissant. Nadie perdió nada, pero dos personas miran el mismo carrito y ven cosas distintas.

> **Imagínalo así.** Una oficina tiene un calendario de pared y cada persona lleva una copia en su teléfono. Cuando alguien anota una reunión en la pared, caben tres expectativas muy diferentes sobre los teléfonos. Una: que **todos** la muestren al instante, como si el calendario fuera uno solo. Otra: que **tarde o temprano** todos la muestren. Otra: que **quien la anotó** al menos la vea en su propio teléfono. Las tres se llaman «estar al día», pero exigen mecanismos distintos y cuestan cosas distintas. En los sistemas distribuidos, cada expectativa es un **modelo de consistencia**.

Un **modelo de consistencia** (*consistency model*) es un contrato entre el almacén y sus clientes: dice qué **historiales** (*histories*) de lecturas y escrituras son posibles. Un historial es la lista de operaciones que los clientes invocaron y las respuestas que recibieron, con el momento de cada invocación y de cada respuesta. Cada operación ocupa un **intervalo** de tiempo, desde que el cliente la envía hasta que recibe la respuesta, y dos operaciones cuyos intervalos se traslapan son **concurrentes**. Un modelo fuerte prohíbe casi todos los historiales raros, pero exige que las réplicas se coordinen en cada operación. Uno débil permite más sorpresas y deja que cada réplica conteste sola.

El problema es que la palabra **consistencia** (*consistency*) se usa en al menos cuatro sentidos, y es habitual que un artículo hable de uno y el lector entienda otro.

*Diagrama: **Una palabra, cuatro promesas distintas.** Cuatro tarjetas. La «C» de ACID (atomicidad, consistencia, aislamiento y durabilidad): las reglas del negocio (por ejemplo, que los puntos nunca sean negativos) se cumplen al terminar cada transacción, en una sola base de datos. La «C» de CAP (consistencia, disponibilidad y tolerancia a particiones): la linealizabilidad, que cada operación parezca ocurrir en un instante, como si hubiera una sola copia. La consistencia eventual: si dejan de llegar escrituras, las copias acaban con el mismo valor. Y otros usos del adjetivo, como el *hashing* consistente ([capítulo 6](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html)) y el corte consistente ([capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html)), que no tienen relación con los anteriores. Debajo, la pregunta que aclara todo: ¿consistente respecto de qué?* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-1))

La «C» de **ACID** (*Atomicity, Consistency, Isolation, Durability*: atomicidad, consistencia, aislamiento y durabilidad) es una propiedad de las **transacciones**: cada una lleva la base de un estado válido a otro válido, y «válido» lo define la aplicación con restricciones como `CHECK (puntos >= 0)`. Se explica en [Bases de datos](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html) y no habla de copias. La «C» del teorema **CAP** (acrónimo de *consistency, availability, partition tolerance*: consistencia, disponibilidad y tolerancia a particiones), en cambio, habla solo de copias, y es la linealizabilidad de la sección siguiente. La **consistencia eventual** es una promesa mucho más débil, también sobre copias.

Para no perderse, hay que preguntar siempre **consistente respecto de qué**: de las reglas del negocio (ACID), del orden real (linealizabilidad), del orden de cada cliente (secuencial y causal) o de las otras copias (eventual). El capítulo recorre esos modelos, del más fuerte al más débil, y después el teorema que explica por qué no se pueden tener todos a la vez.

## Linealizabilidad (Herlihy y Wing): como si hubiera una sola copia

La **linealizabilidad** (*linearizability*), que Maurice Herlihy y Jeannette Wing formalizaron en 1990, es la garantía más fuerte que se ofrece para una sola pieza de datos: aunque haya muchas copias, el sistema se comporta como si hubiera una y cada operación ocurriera de golpe, en un instante entre su invocación y su respuesta. Se le dice también **consistencia fuerte** (*strong consistency*) o **consistencia atómica** (*atomic consistency*).

**Definición 7.1** (linealizabilidad). Un historial de lecturas y escrituras sobre un registro (con valor inicial dado) es **linealizable** si existe un orden total $S$ de todas sus operaciones tal que: 1. **$S$ es legal**: cada lectura devuelve el valor de la última escritura que la precede en $S$ (o el valor inicial, si no hay ninguna). 2. **$S$ respeta el tiempo real**: si la operación $a$ recibió su respuesta antes de que la operación $b$ fuera invocada, entonces $a$ va antes que $b$ en $S$.

Dicho de otro modo: a cada operación se le puede poner un **punto de linealización** (*linearization point*) dentro de su intervalo, de modo que, leídos de izquierda a derecha, esos puntos forman un historial de un solo registro donde cada lectura ve la última escritura. Las operaciones concurrentes pueden ordenarse de cualquier manera; las que no se traslapan, no.

*Diagrama: **Linealizable o no: cada operación es una barra, de la invocación a la respuesta.** Los tres clientes operan sobre `x`, que vale 0 al empezar. Arriba (A), c1 escribe 1 y su escritura se traslapa con la lectura de c2, que devuelve 0, y con ninguna otra; c3 lee 1 después. Los puntos numerados son los puntos de linealización: caen dentro de cada barra y forman el orden ① r→0, ② w(x,1), ③ r→1. Abajo (B), la escritura de c1 termina en el tiempo 3 y, aun así, c2 lee 0 en un intervalo que empieza en el 5, después de esa respuesta. Como ninguna lectura puede ir antes de una escritura que ya había terminado, no existe un orden que cumpla las dos condiciones y el historial no es linealizable.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-2))

En B, la condición 2 obliga a que la lectura de c2 vaya después de la escritura; la condición 1 exige entonces que devuelva 1. Obtener 0 es lo que en la práctica se llama una **lectura vieja** (*stale read*). Y hay un caso más sutil, la **inversión de nuevo a viejo** (*new-old inversion*): c2 lee 1 y, después de que esa lectura terminó, c3 lee 0, aunque la escritura todavía no haya terminado. Cada lectura, sola, tendría sentido; juntas no, porque una vez que alguien vio el valor nuevo nadie puede volver a ver el viejo.

Para qué sirve esa garantía tan cara lo muestra **el último pastel**. En Mirador queda un Pastel de zanahoria, `stock:3:14` vale 1, y dos cajas intentan venderlo a la vez con una operación **comparar y cambiar** (*compare-and-set*, CAS, la misma idea de las instrucciones atómicas de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)): «si el valor es 1, ponlo en 0 y dime si lo lograste». Con un registro linealizable, a lo sumo una de las dos recibe «sí», porque las dos operaciones se ordenan y la segunda ve ya el 0. Sin linealizabilidad, las dos pueden recibir «sí» y el pastel se vende dos veces. Por eso la piden los **cerrojos** (*locks*), la elección de líder y cualquier registro del que dependan decisiones: un cerrojo que dos clientes creen tener no sirve. La versión de una sola máquina del último pastel está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html); aquí el problema es que hay varias copias.

Dos propiedades completan la idea. La linealizabilidad es **local** (Herlihy y Wing, 1990): un sistema con muchos registros es linealizable si lo es cada registro por separado, lo que permite construir sistemas grandes con piezas verificables. Y tiene un precio que ningún algoritmo evita: cada operación necesita que las copias se pongan de acuerdo antes de contestar, así que, según Lipton y Sandberg y según Attiya y Welch, la suma de las latencias de lectura y de escritura no baja del viaje de ida y vuelta entre ellas, lo que se verá en la sección de PACELC. Hoy la ofrecen etcd (sus lecturas son linealizables por defecto), ZooKeeper (en sus escrituras), Spanner (con el nombre de consistencia externa, [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html)), las transacciones ligeras de Cassandra (basadas en Paxos), DynamoDB (con lectura fuertemente consistente, opcional) y MongoDB (con *read concern* `linearizable`).

Verificar que un historial real es linealizable es un problema de búsqueda: hay que encontrar un orden que cumpla las dos condiciones, y en el peor caso es **NP-completo** (de los problemas de búsqueda para los que no se conoce un método rápido en general; Gibbons y Korach, 1997). Los verificadores prácticos (Knossos y Porcupine, usados en las pruebas de Jepsen) prueban órdenes con retroceso y descartan los repetidos, igual que la práctica siguiente. El primer laboratorio hace lo mismo en la página, con barras que puedes editar.

> **Laboratorio interactivo: Un historial de lecturas y escrituras: decide si es linealizable y mira el orden que lo justifica o el que lo contradice**
>
> Elige uno de los seis historiales de la lista (los mismos de la práctica siguiente), cambia lo que devuelve alguna lectura con su selector y pulsa «Verificar». Si el historial es linealizable, el verificador numera los puntos de linealización sobre las barras y escribe el orden. Si no lo es, marca la operación en que todos los órdenes se atascan y explica por qué. Cambia el modelo de «linealizable» a «secuencial» y mira qué historiales se salvan al ignorar el tiempo real. Empieza con el B (una lectura vieja) y el C (la inversión de nuevo a viejo).
>
> El verificador prueba órdenes con retroceso y recuerda los estados ya descartados (la misma búsqueda de la práctica en Python). Una operación puede ir primero si ninguna otra pendiente terminó antes de que ella empezara (modelo linealizable), o si es la primera pendiente de su cliente (modelo secuencial), y si su resultado cuadra con el valor del registro. Los historiales E y F usan `stock:3:14`, que empieza en 1; los demás usan `x`, que empieza en 0.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-lab-1

### Práctica (en la terminal): Un verificador de linealizabilidad en Python

Vas a escribir un verificador que prueba órdenes con retroceso, como los de Jepsen pero en 60 líneas, y a pasarle seis historiales sobre el registro `x` y sobre `stock:3:14`. Los programas de todo el curso van en la carpeta `distribuidos` de tu carpeta personal, con un entorno virtual; si ya la tienes, los dos primeros pasos no cambian nada. Necesitas Python 3.10 o más reciente. Si PowerShell bloquea el script de activación, usa `.venv\Scripts\python` en lugar de `python`.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\distribuidos
cd $HOME\distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/distribuidos
cd ~/distribuidos
python3 -m venv .venv
source .venv/bin/activate
```

Guarda este programa como `verificador_lineal.py`:

```
from collections import namedtuple

# cliente, tipo ('w' escribe, 'r' lee, 'cas' compara y cambia), arg, res, inicio, fin
Op = namedtuple("Op", "cliente tipo arg res inicio fin")
MAL = object()  # marca: la operación no es posible en este estado

def aplica(op, estado):
    """Estado del registro después de la operación, o MAL si su resultado no cuadra con el estado."""
    if op.tipo == "w":
        return op.arg
    if op.tipo == "r":
        return estado if op.res == estado else MAL
    esperado, nuevo = op.arg
    if estado == esperado:
        return nuevo if op.res else MAL
    return estado if not op.res else MAL

def verifica(historial, inicial=0, modo="lineal"):
    """Devuelve un orden de índices que justifica el historial, o None si no existe."""
    n = len(historial)
    fallidos = set()

    def busca(hechas, estado, orden):
        if len(orden) == n:
            return orden
        if (hechas, estado) in fallidos:
            return None
        pendientes = [i for i in range(n) if not hechas >> i & 1]
        for i in pendientes:
            op = historial[i]
            if modo == "lineal":
                # tiempo real: no puede ir primero si otra pendiente terminó antes de que esta empezara
                if any(historial[j].fin < op.inicio for j in pendientes if j != i):
                    continue
            else:
                # secuencial: solo la primera pendiente de cada cliente (orden del programa)
                if any(historial[j].cliente == op.cliente and historial[j].inicio < op.inicio
                       for j in pendientes if j != i):
                    continue
            nuevo = aplica(op, estado)
            if nuevo is MAL:
                continue
            r = busca(hechas | 1 << i, nuevo, orden + [i])
            if r is not None:
                return r
        fallidos.add((hechas, estado))
        return None

    return busca(0, inicial, [])

def descr(op):
    if op.tipo == "w":
        return f"{op.cliente}: escribe x={op.arg}"
    if op.tipo == "r":
        return f"{op.cliente}: lee x -> {op.res}"
    return f"{op.cliente}: cas({op.arg[0]} -> {op.arg[1]}) -> {op.res}"

HISTORIALES = {
    "A. escritura y dos lecturas concurrentes": (0, [
        Op("c1", "w", 1, None, 1, 5), Op("c2", "r", None, 0, 2, 4), Op("c3", "r", None, 1, 6, 8)]),
    "B. lectura vieja después de terminar la escritura": (0, [
        Op("c1", "w", 1, None, 1, 3), Op("c3", "r", None, 1, 4, 6), Op("c2", "r", None, 0, 5, 7)]),
    "C. c2 ve el valor nuevo y después c3 ve el viejo": (0, [
        Op("c1", "w", 1, None, 1, 9), Op("c2", "r", None, 1, 2, 4), Op("c3", "r", None, 0, 5, 7)]),
    "D. un cliente lee 1 y luego 0": (0, [
        Op("c1", "w", 1, None, 1, 7), Op("c2", "r", None, 1, 3, 4), Op("c2", "r", None, 0, 5, 6)]),
    "E. el último pastel, una caja gana y la otra pierde": (1, [
        Op("c1", "cas", (1, 0), True, 1, 4), Op("c2", "cas", (1, 0), False, 2, 5)]),
    "F. el último pastel, las dos cajas creen que ganaron": (1, [
        Op("c1", "cas", (1, 0), True, 1, 4), Op("c2", "cas", (1, 0), True, 2, 5)]),
}

if __name__ == "__main__":
    for nombre, (inicial, h) in HISTORIALES.items():
        print(nombre)
        for modo, rotulo in (("lineal", "linealizable"), ("secuencial", "secuencial ")):
            orden = verifica(h, inicial, modo)
            if orden is None:
                print(f"  {rotulo}: NO")
            else:
                print(f"  {rotulo}: SI  orden: " + " | ".join(descr(h[i]) for i in orden))
        print()
```

```
python verificador_lineal.py
```

1. Lee la salida de cada historial y compárala con el laboratorio anterior.
2. En el historial C, cambia el 0 que lee c3 por un 1 y vuelve a correr.
3. En el F, cambia el resultado de c2 a `False` y vuelve a correr.

**Qué observar:** que el A es linealizable y secuencial; que el B y el C **no** son linealizables pero sí secuenciales (basta poner la lectura vieja antes de la escritura, porque el modo secuencial ignora el tiempo real); que el D, donde un mismo cliente lee 1 y luego 0, no es ni siquiera secuencial; y que el F, donde dos cajas creen haber vendido el último pastel, no es posible en ningún registro linealizable. Al cambiar el 0 por un 1 en el C, el historial pasa a ser linealizable.

## Consistencia secuencial, causal y eventual

Si se renuncia al tiempo real, se obtiene un modelo más débil, la **consistencia secuencial** (*sequential consistency*), que Leslie Lamport definió en 1979 para los multiprocesadores.

**Definición 7.2** (consistencia secuencial). Un historial es **secuencialmente consistente** si existe un orden total legal de todas sus operaciones que respeta el **orden del programa** de cada cliente: si un cliente hizo $a$ antes que $b$, $a$ va antes que $b$ en el orden. No se exige nada sobre el tiempo real entre clientes distintos.

Todos los clientes ven la misma historia, pero esa historia puede ir atrasada respecto del reloj de pared. En el verificador, los historiales B y C lo muestran: la lectura de 0 se coloca antes de la escritura, un orden que contradice el tiempo real pero respeta el de cada cliente. A diferencia de la linealizabilidad, la consistencia secuencial **no es local**: dos registros secuencialmente consistentes por separado pueden no serlo juntos. Es el modelo que ofrece ZooKeeper en sus lecturas.

Un paso más abajo está la **consistencia causal** (*causal consistency*), que solo exige respetar la causalidad: la relación «ocurrió antes» de Lamport, del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html). Una operación $a$ **precede causalmente** a $b$ si las hizo el mismo cliente en ese orden, si $b$ leyó lo que $a$ escribió, o si hay una cadena de esas relaciones. Las operaciones sin relación son concurrentes y pueden verse en cualquier orden. El ejemplo clásico: la app agrega un Croissant al carrito (escribe `x = 1`); la caja de Mirador lo lee y, al verlo, aplica un descuento (escribe `y = 1`); el panel del gerente lee `y = 1` y después lee `x`. La escritura de `y` depende causalmente de la de `x`, así que con consistencia causal el panel **debe** ver `x = 1`. Con consistencia eventual, podría ver `y = 1` y `x = 0`: un descuento por un Croissant que «todavía no existe». La causalidad se implementa con los relojes vectoriales del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html) y la difusión causal del [capítulo 4](https://aaramirez.github.io/sistemas-distribuidos/04-difusion-y-estado-global.html); MongoDB la ofrece en sus sesiones causales.

La más débil de la lista es la **consistencia eventual** (*eventual consistency*), que Werner Vogels popularizó en 2008 al describir los servicios de Amazon: si dejan de llegar escrituras, tarde o temprano todas las réplicas devuelven el mismo valor. No dice cuánto es «tarde» ni qué se ve mientras tanto: la lectura puede devolver cualquier valor intermedio, incluso uno que retrocede. Y obliga a resolver el caso de dos escrituras concurrentes sobre la misma clave: «el último que escribe gana» (con los problemas del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)), guardar ambas versiones y dejar que la aplicación elija (como el carrito de Dynamo, que aparece en [Bases de datos](https://aaramirez.github.io/bases-de-datos/13-bases-nosql.html)) o usar tipos de datos que se mezclan solos (los **CRDT**, *conflict-free replicated data types*: tipos de datos replicados sin conflictos, del [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html)). La consistencia eventual que además garantiza que dos réplicas que recibieron las mismas escrituras están en el mismo estado se llama **fuerte** (*strong eventual consistency*), y se verá en el [capítulo 12](https://aaramirez.github.io/sistemas-distribuidos/12-crdt.html).

Cada modelo es más fuerte que el siguiente: todo historial linealizable es secuencial, todo secuencial es causal y todo causal, con una regla de resolución de conflictos (causal+), converge, como pide la eventual. La figura los ordena, con sistemas que los ofrecen hoy y con una pregunta que se contestará en la sección de CAP: cuáles de ellos siguen funcionando cuando la red se parte.

*Diagrama: **De la garantía más fuerte a la más débil.** Cuatro columnas con flechas hacia la derecha. Linealizable: como una sola copia y respetando el tiempo real; ejemplos: etcd, Spanner y las escrituras de ZooKeeper; no disponible durante una partición. Secuencial: un orden total que respeta el orden de cada cliente; ejemplos: las lecturas de ZooKeeper y la memoria de las CPU; tampoco disponible. Causal: causa antes que efecto y lo concurrente en cualquier orden; ejemplo: las sesiones causales de MongoDB; sí disponible. Eventual: las copias convergen si cesan las escrituras; ejemplos: Dynamo y Cassandra con `ONE`; sí disponible. Debajo, una doble flecha: de más fácil de programar y más coordinación (izquierda) a más rápido y disponible y más sorpresas (derecha).* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-3))

## Garantías de sesión: leer lo que escribí, lecturas monótonas

Entre la consistencia eventual pura y la causal hay un conjunto de promesas pequeñas y muy útiles: las **garantías de sesión** (*session guarantees*), que Douglas Terry y sus colegas definieron en 1994 para Bayou, un almacén replicado pensado para trabajar sin conexión. En vez de prometer algo sobre todos los clientes, prometen algo a **un cliente** (una sesión) sobre lo que él mismo ve:

- **Leer lo que escribí** (*read your writes*): si la sesión escribió un valor, sus lecturas posteriores lo ven o ven algo más nuevo. Sin ella, el cliente agrega un Croissant y su propio carrito no lo muestra.
- **Lecturas monótonas** (*monotonic reads*): una lectura nunca ve un estado más viejo que el de la lectura anterior de la misma sesión. Sin ella, el carrito «retrocede» al cambiar de réplica.
- **Escrituras monótonas** (*monotonic writes*): las escrituras de la sesión se aplican en el orden en que las hizo.
- **Las escrituras siguen a las lecturas** (*writes follow reads*): una escritura se aplica después de las escrituras cuyos efectos la sesión había leído.

Las cuatro juntas equivalen a la consistencia causal. Para implementarlas, la sesión **lleva consigo un token**: un número de versión (o un vector de versiones, como los del [capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)) del último estado que vio o escribió. Cuando pide una lectura, presenta ese token, y la réplica que la recibe puede esperar hasta haberlo aplicado, o pedirle el dato a otra que ya lo tenga. La alternativa, más tosca, son las **sesiones pegajosas** (*sticky sessions*): el cliente siempre habla con la misma réplica, que ve sus escrituras en orden, a costa de perderlo todo si esa réplica se cae.

*Diagrama: **Leer lo que escribí, sin garantía y con un token de versión.** Tres líneas de vida: la app (c1), `n1` y `n2`. Arriba (A): la app escribe un Croissant en `carrito:15` por `n1`, que confirma; la replicación hacia `n2` es lenta (línea punteada); la app lee y le toca `n2`, que responde `{3: 1}` sin el Croissant, una ✕ que marca la violación. Abajo (B): `n1` confirma con la versión 7; la app la presenta en su lectura; `n2` espera a haber recibido la versión 7 y recién entonces responde `{3: 1, 13: 1}`. El costo de la garantía es la espera.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-4))

Varios servicios las ofrecen con otro nombre. Azure Cosmos DB tiene cinco niveles de consistencia y uno de ellos se llama justamente **sesión**; las lecturas de DynamoDB pueden pedirse fuertemente consistentes; MongoDB las llama sesiones causales. La práctica siguiente las reproduce con tres réplicas en un solo programa.

### Práctica (en la terminal): Tres réplicas, un retraso de replicación y un token de versión

Vas a correr, en una sola terminal, tres réplicas del carrito 15 que se avisan con retraso (la configuración W = 1 y R = 1: confirma la primera réplica y las demás se enteran después), y a medir cuántas veces la app no ve lo que acaba de escribir, con y sin token de versión. Usa `asyncio` y solo la biblioteca estándar. Necesitas la carpeta `distribuidos` y el entorno virtual de la práctica anterior (si abriste otra terminal, activa el entorno otra vez). Guarda el programa como `replicas_sesion.py`:

```
import asyncio
import random

class Replica:
    def __init__(self, nombre):
        self.nombre = nombre
        self.version = 0
        self.carrito = {3: 1}  # carrito:15 al empezar: un Capuchino

    async def aplica(self, version, carrito, retraso):
        await asyncio.sleep(retraso)  # lo que tarda el mensaje de replicación
        if version > self.version:
            self.version, self.carrito = version, dict(carrito)

    async def lee(self, minimo=0):
        # con garantía de sesión, espera a tener al menos la versión que el cliente ya vio
        while self.version < minimo:
            await asyncio.sleep(0.005)
        return self.version, dict(self.carrito)

async def escribe(n1, otras, retrasos):
    """La app agrega un Croissant (producto 13) por n1, que confirma de inmediato y replica después."""
    n1.version += 1
    n1.carrito = {3: 1, 13: 1}
    for r, d in zip(otras, retrasos):
        asyncio.create_task(r.aplica(n1.version, n1.carrito, d))
    return n1.version

async def leer_lo_que_escribi(rng, con_token):
    reps = [Replica("n1"), Replica("n2"), Replica("n3")]
    version = await escribe(reps[0], reps[1:], [0.05, 0.10])
    await asyncio.sleep(0.02)  # la app lee enseguida, desde la réplica que le toque
    r = rng.choice(reps)
    v, carrito = await r.lee(version if con_token else 0)
    await asyncio.sleep(0.12)  # deja terminar la replicación antes de la siguiente prueba
    return r.nombre, carrito

async def lecturas_monotonas(con_token):
    reps = [Replica("n1"), Replica("n2"), Replica("n3")]
    await escribe(reps[0], reps[1:], [0.05, 0.10])
    await asyncio.sleep(0.005)
    v1, c1 = await reps[0].lee()  # primera lectura: n1, que ya lo tiene
    await asyncio.sleep(0.005)
    v2, c2 = await reps[2].lee(v1 if con_token else 0)  # segunda lectura: n3, que va atrasada
    await asyncio.sleep(0.12)
    return c1, c2

async def main():
    rng = random.Random(7)
    for con_token in (False, True):
        viejas = 0
        print("\n--- leer lo que escribí, " + ("CON token de versión" if con_token else "SIN token"))
        for i in range(1, 9):
            nombre, carrito = await leer_lo_que_escribi(rng, con_token)
            viejo = 13 not in carrito
            viejas += viejo
            print(f"prueba {i}: lee de {nombre}: {carrito}" + ("   <- NO ve su Croissant" if viejo else ""))
        print(f"lecturas viejas: {viejas} de 8")
    print("\n--- lecturas monótonas: primero n1 y después n3")
    for con_token in (False, True):
        c1, c2 = await lecturas_monotonas(con_token)
        print(("con token: " if con_token else "sin token: ") + f"primera {c1}, segunda {c2}"
              + ("   <- el carrito retrocede" if 13 in c1 and 13 not in c2 else ""))

asyncio.run(main())
```

```
python replicas_sesion.py
```

1. Mira cuántas de las 8 lecturas sin token devolvieron un carrito sin Croissant y de qué réplica venían.
2. Cambia los retrasos `[0.05, 0.10]` por `[0.5, 1.0]` y vuelve a correr: ¿qué cambia en las lecturas con token?
3. Pon `[0.0, 0.0]` y mira si todavía aparecen lecturas viejas.

**Qué observar:** que sin token las lecturas que caen en `n2` o `n3` no ven el Croissant (con la semilla 7 son 4 de 8, y son las mismas en cada corrida), y que `n1`, la que recibió la escritura, siempre acierta; que con el token de versión no hay lecturas viejas, pero esas lecturas tardan lo que tarde la replicación (con el paso 2, de medio segundo a un segundo); y que las lecturas monótonas se violan en el último experimento, porque la segunda lectura va a `n3`, atrasada, después de que la primera lectura ya vio el Croissant en `n1`. Con retraso cero, el problema desaparece: es un problema de tiempo, no de lógica.

## El teorema CAP: la conjetura de Brewer y la demostración de Gilbert y Lynch (2002)

En una conferencia de 2000, Eric Brewer planteó que un servicio web con datos replicados no puede ofrecer a la vez tres cosas: **consistencia** (*consistency*), **disponibilidad** (*availability*) y **tolerancia a particiones** (*partition tolerance*). Dos años después, Seth Gilbert y Nancy Lynch lo demostraron como teorema. Para demostrarlo hay que decir qué significa cada palabra, y el significado exacto es más estrecho que el cotidiano.

**Definición 7.3** (las tres propiedades de CAP). Sea un servicio que replica un registro en varios nodos conectados por una red que puede perder mensajes. - **Consistencia (C)**: el servicio es linealizable. - **Disponibilidad (A)**: toda petición que llega a un nodo que no ha fallado recibe una respuesta (no un error), sin importar cuánto tarde en llegar. - **Tolerancia a particiones (P)**: el servicio cumple lo anterior aunque la red pierda un número cualquiera de mensajes entre los nodos, de modo que los nodos queden divididos en grupos que no se hablan.

**Teorema 7.4** (CAP (Gilbert y Lynch, 2002)). No existe un servicio de lectura y escritura sobre un registro replicado que sea a la vez consistente (C) y disponible (A) en todas las ejecuciones en que la red puede perder mensajes (P).

**Demostración · [Teorema 7.4](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#c7-cap).** Por contradicción. Supongamos que existe un servicio con las tres propiedades, con al menos dos nodos y un registro $x$ cuyo valor inicial es $v_0$. Dividamos los nodos en dos grupos no vacíos, $G_1$ y $G_2$, y consideremos una ejecución en la que **todos** los mensajes entre los dos grupos se pierden (la propiedad P obliga al servicio a comportarse bien también en ella).

Un cliente envía a un nodo de $G_1$ la escritura $x \leftarrow v_1$, con $v_1 \ne v_0$. Por disponibilidad, ese nodo debe responder; como ningún mensaje sale de $G_1$ hacia $G_2$, la respuesta llega sin que $G_2$ sepa nada. Después de que esa escritura terminó, otro cliente envía a un nodo de $G_2$ la lectura de $x$. Por disponibilidad, ese nodo debe responder; como no recibió ningún mensaje de $G_1$, la ejecución, vista desde $G_2$, es idéntica a una en que la escritura nunca ocurrió, así que solo puede responder $v_0$ (o un valor que no sea $v_1$).

Pero la lectura empezó después de que la escritura terminó. Por la condición 2 de la linealizabilidad, la lectura debe ir después de la escritura en el orden, y por la condición 1 debe devolver $v_1$. Contradicción: el servicio no es consistente. $\blacksquare$

∎

La figura es la misma demostración con los nodos del almacén.

*Diagrama: **La demostración de CAP: una partición, una escritura y una lectura.** Cuatro líneas de vida: la app (c1), `n1` en el grupo $G_1$, `n2` en el grupo $G_2$ y la caja (c2), con una línea punteada vertical entre los dos grupos: la partición, que pierde todos los mensajes. ① c1 escribe `x = 1` en `n1`; ② `n1` responde ok, porque la disponibilidad lo obliga; ③ `n1` intenta replicar a `n2`, pero el mensaje termina en una ✕ en la partición; ④ c2, después de que ② terminó, lee `x` en `n2`; ⑤ `n2` debe responder y solo puede decir 0. Abajo: no hay respuesta que sirva, porque 0 contradice la linealizabilidad.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-5))

El teorema es corto y las malas lecturas son largas. Cuatro precisiones, que Brewer mismo (2012) y Martin Kleppmann (2015) han repetido:

- **No es «elige dos de tres».** La partición (P) no se elige: las redes fallan, y un sistema que «no tolera particiones» simplemente se comporta mal cuando ocurre una. La elección real es entre C y A **mientras hay una partición**. Cuando la red funciona, se puede tener ambas.
- **La «A» de CAP es estricta**: cada nodo vivo, también el que quedó aislado en un rincón, debe contestar. Un sistema con mayoría como etcd tiene una «A» débil en ese sentido (el lado minoritario no contesta) y, aun así, sigue prestando servicio en el lado mayoritario. Por eso los sistemas reales rara vez son «puramente CP» o «puramente AP».
- **La «C» es solo la linealizabilidad.** Si se acepta una garantía más débil, como la causal, sí se puede estar disponible durante una partición. Un resultado de Mahajan, Alvisi y Dahlin (2011) sostiene que la consistencia causal (en una variante que respeta el tiempo real) es la más fuerte que se logra sin renunciar a la disponibilidad.
- **El teorema no habla de latencia**, ni de lo que ocurre sin partición: para eso está la sección siguiente.

La consistencia secuencial también cae por el mismo camino, lo que no es obvio, porque en el argumento de arriba la lectura vieja se puede reordenar antes de la escritura. Con dos registros alcanza. Durante una partición, c1 en $G_1$ escribe $x \leftarrow 1$ y después lee $y$, que devuelve 0; c2 en $G_2$ escribe $y \leftarrow 1$ y después lee $x$, que devuelve 0. Con disponibilidad, ambos tienen que contestar. Pero en cualquier orden total que respete el orden de cada cliente, una de las dos escrituras va antes de la otra lectura, y esa lectura tendría que devolver 1. Es el «experimento de las dos tiendas» (*store buffering*) que los procesadores modernos permiten a propósito para ir más rápido.

En la práctica, ante una partición hay dos políticas. La **CP** (*consistency* y *partition tolerance*: consistencia sobre disponibilidad): el lado que no tiene mayoría rechaza (o se queda esperando) las operaciones y el lado con mayoría sigue; al sanar la red no hay nada que reconciliar. Es lo que hacen etcd, ZooKeeper y Spanner. La **AP** (*availability* y *partition tolerance*: disponibilidad sobre consistencia): los dos lados aceptan operaciones y, al sanar la red, hay que reconciliar las versiones que se separaron (con «el último gana», uniendo las dos versiones o con CRDT). Es lo que hacen Dynamo y Cassandra con quórums pequeños. El segundo laboratorio las enfrenta con el carrito del cliente 15, la caja de Mirador y la app.

> **Laboratorio interactivo: CAP en vivo: parte el clúster en dos y elige entre rechazar escrituras o aceptarlas en ambos lados**
>
> Tres réplicas del carrito 15 y tres clientes: la app, la caja de Mirador y el panel del gerente. Elige cómo se parte la red, la política de cada lado (rechazar sin mayoría o aceptar en ambos lados) y cómo se reconcilia al sanar. Avanza con «Paso»: la red se parte, la app agrega un Croissant, la caja quita el Capuchino, cada cliente lee y, al final, la red sana. Mira qué cliente recibe «rechazado» (se pierde la disponibilidad), qué cliente lee un carrito distinto del de los demás (se pierde la consistencia) y qué carrito queda al sanar según la reconciliación: «el último gana» pierde un cambio, y la unión resucita el Capuchino.
>
> El carrito guarda producto → cantidad: 3 es el Capuchino y 13, el Croissant. Con la política de consistencia, una operación solo se acepta si el nodo ve al menos 2 de las 3 réplicas (mayoría, como R = W = 2) y la lectura toma la versión más nueva de ese grupo. Con la de disponibilidad, cada nodo lee y escribe solo en su lado (W = 1, R = 1) y los dos lados divergen. Las horas son tiempo simulado en milisegundos: la app escribe en t = 10 y la caja, en t = 12. Es un ejemplo aparte del capítulo 3: allí la caja usa n2 y escribe 10 ms después de la app, con un reloj 50 ms atrasado; aquí la app usa n1, la caja n3 y las escrituras están separadas por solo 2 ms.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-lab-2

## PACELC: sin partición también se elige entre latencia y consistencia

CAP solo habla de lo que pasa durante una partición, que es raro. Daniel Abadi (2012) señaló que la elección más frecuente ocurre cuando todo funciona. Replicar un dato cuesta un viaje de ida y vuelta, y el sistema decide si **espera** a que las otras copias contesten (consistencia, pero lento) o **contesta ya** y las actualiza después (rápido, pero con riesgo de lecturas viejas). De ahí su nombre: **PACELC** se lee «si hay partición (*Partition*), elige entre disponibilidad (*Availability*) y consistencia (*Consistency*); si no (*Else*), elige entre latencia (*Latency*) y consistencia (*Consistency*)».

*Diagrama: **PACELC: con partición (P), A o C; sin ella (E), L o C.** Una cuadrícula de dos por dos. Las filas son la elección durante una partición: PA (disponibilidad) o PC (consistencia). Las columnas, la elección sin partición: EL (latencia baja) o EC (consistencia). Las cuatro celdas, con los ejemplos de la clasificación de Abadi: PA/EL, Dynamo, Cassandra y Riak; PA/EC, MongoDB; PC/EL, PNUTS (el sistema de Yahoo!); PC/EC, VoltDB, H-Store y Megastore. Spanner, que apareció después, suele ponerse en PC/EC.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html#07-diagrama-6))

La latencia no es abstracta: la fijan las distancias. Con las tres regiones del curso (Norte, Ciudad Ejemplo y Sur, con **RTT** (*round-trip time*, tiempo de ida y vuelta) de 20 ms entre Ciudad Ejemplo y Norte, 30 ms entre Ciudad Ejemplo y Sur y 45 ms entre Norte y Sur) y una réplica en cada una, la tabla da, **como mínimo** y sin contar disco ni procesamiento, lo que tarda en confirmarse una escritura según desde dónde se haga:

| Cliente en | Mayoría con líder en Norte (EC) | Quórum W = 2 sin líder (EC) | Réplica local, replicar después (EL) |
|---|---|---|---|
| Norte | 20 ms (el líder espera a Ciudad Ejemplo) | 20 ms (a Ciudad Ejemplo) | ≈ 0,5 ms |
| Ciudad Ejemplo | 40 ms (20 hasta el líder y 20 hasta confirmar) | 20 ms (a Norte) | ≈ 0,5 ms |
| Sur | 65 ms (45 hasta el líder y 20 hasta confirmar) | 30 ms (a Ciudad Ejemplo) | ≈ 0,5 ms |

Los 0,5 ms son el RTT entre nodos de un mismo centro de datos. En la última columna la escritura vive en una sola réplica hasta que el aviso llega: de 40 a 130 veces más rápida, y con la ventana en que otra región puede leer el dato viejo. Un sistema PC/EC se queda con la primera columna; uno PA/EL, con la tercera; la segunda es el término medio de Dynamo y Cassandra con `QUORUM`. Ninguna es mejor en abstracto: depende de qué cuesta más, esperar o equivocarse. Un carrito tolera una lectura vieja de unos milisegundos; el saldo de una cuenta, o el último pastel, no. Los sistemas flexibles dejan elegir **por operación**, como `ONE`, `QUORUM` y `ALL` en Cassandra.

## Aislamiento de transacciones frente a consistencia de réplicas (el aislamiento a fondo está en Bases de datos)

Dos vocabularios se mezclan a menudo. El **aislamiento** (*isolation*) de las bases de datos habla de **transacciones**, que tocan varios objetos, y de qué intercalaciones de ellas se permiten: la garantía más fuerte es la **serializabilidad** (*serializability*, que se explica en [Bases de datos](https://aaramirez.github.io/bases-de-datos/12-concurrencia-y-aislamiento.html)), que el resultado equivalga a ejecutarlas una tras otra en algún orden. No dice nada sobre tiempo real ni sobre copias. La **consistencia de réplicas** habla de **operaciones sobre un solo objeto** y de qué ve cada cliente en cada copia; la garantía más fuerte es la linealizabilidad, que sí respeta el tiempo real.

|  | Serializabilidad | Linealizabilidad |
|---|---|---|
| Sobre | transacciones de varios objetos | operaciones sobre un objeto |
| Pide un orden equivalente a uno serial | sí, cualquiera | sí, y el orden debe respetar el tiempo real |
| Habla de réplicas | no | sí |
| Nace en | bases de datos | sistemas distribuidos y memoria compartida |

Un sistema que ofrece **las dos a la vez** tiene **serializabilidad estricta** (*strict serializability*), que Spanner llama consistencia externa y que se verá en el [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html). Es la mejor garantía y la más cara. Una base puede ser serializable y estar mal en réplicas: una base con aislamiento serializable en su nodo principal que atiende lecturas desde una réplica asíncrona devuelve datos viejos, aunque cada transacción, mirada en el nodo principal, esté perfectamente aislada. Y puede ocurrir lo contrario: un almacén linealizable por objeto, sin transacciones, deja que dos clientes hagan lectura y escritura de dos claves distintas con resultados que ninguna ejecución en serie produciría.

En el almacén del curso se ve con el último pastel. En una sola base, el aislamiento serializable (o una guarda `UPDATE … WHERE existencias > 0`) evita la doble venta. Con tres réplicas, evitarla exige además que la operación sea linealizable: un CAS atendido por una mayoría, o un único líder que decide el orden, como en Raft ([capítulo 9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html)). Las transacciones que tocan **varias particiones** necesitan ambas cosas a la vez y son el tema del [capítulo 11](https://aaramirez.github.io/sistemas-distribuidos/11-transacciones-distribuidas.html).

## La idea clave

«Consistente» es una familia de promesas, y hay que preguntar **respecto de qué**. La **linealizabilidad** hace que el almacén se comporte como una sola copia respetando el tiempo real, y es la que necesitan los cerrojos y el último pastel; cada operación paga el viaje entre réplicas. La **consistencia secuencial** conserva un orden total pero olvida el tiempo real, la **causal** solo conserva causa y efecto, y la **eventual** solo promete que las copias acaban iguales. Las **garantías de sesión** (leer lo que escribí, lecturas monótonas) dan a cada cliente lo mínimo para no sentirse engañado. El **teorema CAP** demuestra que, mientras la red está partida, un servicio linealizable debe rechazar o esperar, y uno que contesta siempre debe aceptar versiones que luego habrá que reconciliar: no es «elige dos de tres», sino «durante una partición, elige entre responder y responder lo correcto». Fuera de la partición, **PACELC** dice que se elige entre latencia y consistencia.

## Pruébate

### Pruébate

- **¿Por qué el historial «c1 termina de escribir `x = 1`; después c2 lee `x` y obtiene 0» no es linealizable pero sí secuencialmente consistente?**
  Respuesta: Porque la linealizabilidad exige que la lectura vaya después de una escritura que ya había terminado, y por lo tanto devuelva 1. La consistencia secuencial ignora el tiempo real: basta un orden total en que la lectura vaya antes de la escritura y en que cada cliente conserve su propio orden.
- **Dos cajas hacen CAS de `stock:3:14` de 1 a 0 y las dos reciben «sí». ¿Qué garantía se violó y qué historial lo prueba?**
  Respuesta: La linealizabilidad. Con un registro linealizable, las dos operaciones se ordenan y la segunda encuentra el 0, así que recibe «no»; el historial en que las dos reciben «sí» no tiene ningún orden legal.
- **¿Qué garantía de sesión se viola en cada caso: (a) la app escribe por `n1` y su lectura siguiente cae en `n2`, atrasada; (b) lee el carrito en `n1`, ya al día, y después en `n3`, atrasada?**
  Respuesta: (a) Leer lo que escribí, porque la lectura no ve la propia escritura. (b) Lecturas monótonas, porque el carrito retrocede a un estado más viejo que el que la sesión ya había visto.
- **¿Por qué no basta con que `n2` espere a que la partición sane para contestar la lectura, y así devuelva el valor nuevo?**
  Respuesta: Porque la disponibilidad exige que la respuesta llegue en toda ejecución, y hay ejecuciones en que la partición nunca sana. Si `n2` espera, en esas ejecuciones no contesta jamás: el servicio sería consistente, pero no disponible.
- **Con las tres regiones del curso, ¿cuánto tarda como mínimo en confirmarse una escritura por mayoría, con el líder en Norte, hecha por un cliente de Sur?**
  Respuesta: 65 ms: 45 ms hasta el líder en Norte y otros 20 ms para que el líder reciba la confirmación de la réplica más cercana, la de Ciudad Ejemplo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué comprobar que un historial es linealizable es un problema NP-completo, y cómo escala la memoización de Porcupine a miles de operaciones?
   Pista: busca «Gibbons Korach linearizability checking NP-complete» y «Porcupine linearizability checker».
2. ¿Qué niveles de consistencia ofrece Azure Cosmos DB, qué dice cada uno y en qué se diferencia «prefijo consistente» (*consistent prefix*) de «sesión»?
   Pista: busca «Cosmos DB consistency levels bounded staleness consistent prefix».
3. ¿Qué es una lectura con obsolescencia acotada (*bounded staleness*) y cómo la ofrece Spanner para lecturas que no necesitan lo último?
   Pista: busca «Spanner stale reads bounded staleness».
4. ¿Qué propone Brewer en «CAP Twelve Years Later» para el «modo de partición» y la recuperación después de sanar la red?
   Pista: busca «Brewer CAP twelve years later partition mode recovery».
5. ¿Qué es el modelo de memoria TSO (*total store order*) de los procesadores x86 y qué reordenamientos permite?
   Pista: busca «x86-TSO store buffer litmus test sequential consistency».

## Para saber más

### Para saber más

- [Jepsen: mapa de modelos de consistencia](https://jepsen.io/consistency) · todos los modelos del capítulo y muchos más, con sus relaciones, en inglés
- [Herlihy y Wing, «Linearizability: A Correctness Condition for Concurrent Objects» (1990)](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf) · el artículo que define la linealizabilidad, en inglés
- [Gilbert y Lynch, «Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services» (2002)](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf) · la demostración del teorema CAP, en inglés
- [Brewer, «CAP Twelve Years Later: How the Rules Have Changed» (2012)](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/) · las precisiones del propio autor de la conjetura, en inglés
- [Abadi, «Consistency Tradeoffs in Modern Distributed Database System Design» (2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) · PACELC y su clasificación de sistemas, en inglés
- [Kleppmann, «A Critique of the CAP Theorem» (2015)](https://arxiv.org/abs/1509.05393) · por qué las definiciones de CAP son más estrechas de lo que se cree, en inglés
- [Vogels, «Eventually Consistent»](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html) · la consistencia eventual contada desde Amazon, en inglés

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

---

# Prompts para generar código distribuido de producción

*Pídele a un asistente de inteligencia artificial «un cliente que regale puntos llamando al servicio» y en diez segundos tendrás código que funciona en tu computador: llama, recibe el ok y listo. No tendrá plazo, así que una llamada que no responde lo congelará para siempre; si le pides que reintente, regalará los puntos dos veces; si le pides un cerrojo, lo dejará expirar por la hora local y dos procesos serán dueños a la vez. Nada de eso falla en la demo, porque en la demo la red es perfecta. Este capítulo convierte lo que enseñó el curso (fallas parciales, idempotencia, relojes, consenso, cerrojos con arriendos y tokens de cercado) en instrucciones por escrito: un archivo de reglas del servicio, un prompt por pieza y una lista de criterios que se comprueba con fallas inyectadas, porque el asistente supone una red que no existe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html.

El material de Computación está en proceso de curado: puede tener errores.

## La distancia entre una demo y un sistema en producción: lo que el asistente omite si no se pide

El operador de guardia de Café Ejemplo le pide a un asistente de inteligencia artificial (IA, *artificial intelligence*, en inglés) algo natural, una instrucción escrita (en inglés, *prompt*):

```
Escribe en Python la función que le regala puntos de fidelidad a otro cliente,
llamando al servicio de puntos por HTTP.
```

**HTTP** (*HyperText Transfer Protocol*) es el protocolo con el que un programa le habla a otro por la red, y una petición **POST** es la que le pide al servicio que haga algo, aquí registrar el regalo.

En segundos recibe una función limpia. La escribió a mano el autor del curso imitando lo que suele devolver un asistente con un pedido así (los asistentes cambian y no siempre responden igual: lo importante es el patrón):

```
import requests

def regalar(de, a, puntos):
    r = requests.post("http://puntos/regalos", json={"de": de, "a": a, "puntos": puntos})
    r.raise_for_status()
    return r.json()
```

En el computador del autor funciona. Leída con lo que enseñó el curso, tiene tres problemas que no se ven. **No tiene plazo**: `requests` espera la respuesta indefinidamente si no se le dice otra cosa, de modo que un servicio que no contesta congela este proceso para siempre (desde afuera, un servidor caído y uno lento son indistinguibles: [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html)). **No reintenta**: una pérdida de paquetes pasajera produce un error al usuario. Y si el lector, con razón, le pide al asistente «reintenta si falla», el siguiente código hará lo que la mayoría de los asistentes hace por defecto:

```
for _ in range(5):
    try:
        return requests.post(URL, json=datos).json()
    except requests.RequestException:
        continue
```

Ahora el servicio puede haber **aplicado** el regalo y haber perdido solo la respuesta. El cliente no lo sabe, reintenta, y Simón Ríos regala 100 puntos dos veces: de 354 se queda en 154, y Cecilia Salazar pasa de 259 a 459. Ningún error, ningún mensaje: solo dos clientes con la cuenta equivocada. Es la semántica de «al menos una vez» del capítulo 1, sin la idempotencia que la vuelve inofensiva.

> **Imagínalo así.** Es como pedirle a un mensajero que lleve un cheque al banco. Va, entrega y vuelve con el recibo: la demo. Nadie le dijo qué hacer si el banco no abre (¿espera hasta mañana?), si el recibo se pierde en el camino (¿lleva otro cheque igual?) ni si el cheque ya se cobró. El mensajero no es descuidado: sin instrucciones, supone que todo sale bien.

Estas omisiones son **dinámicas**: dependen del orden y del momento en que fallan las cosas, así que ninguna lectura del código ni ninguna prueba con un solo proceso y una red perfecta las encuentra. Se encuentran pidiéndolas por escrito y comprobándolas con fallas provocadas a propósito.

*Diagrama: **Lo que se ve y lo que falta.** Un iceberg. Sobre la línea del agua, lo que el prompt corto produce y funciona en la demo. Bajo el agua, seis cosas que no se pidieron: plazos, reintentos con espera y *jitter*, idempotencia, no confiar en el reloj local, cercado en los cerrojos y pruebas con fallas inyectadas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-1))

El primer laboratorio lo muestra con un cerrojo.

## El archivo de instrucciones del servicio: modelo de fallas, garantías, bibliotecas aprobadas y reglas que no se negocian

Repetir en cada prompt que toda llamada lleva plazo es tedioso y frágil: el día que se olvida, el asistente vuelve a la demo. Lo que vale para todo el servicio se escribe una sola vez en el **archivo de instrucciones** (*instructions file*) del repositorio, que los asistentes leen al empezar cada sesión (`AGENTS.md`, `CLAUDE.md` o el que use tu herramienta). El método general de trabajo con asistentes (contexto, objetivo, restricciones, criterio de terminado, pedir un plan antes del código, revisar con más desconfianza y no con menos) está en [Ingeniería de software, cap. 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html). Aquí interesa lo que el archivo dice cuando el problema es la distribución:

```
# Servicio de puntos y carritos de la app de Café Ejemplo: reglas distribuidas que no se negocian

## Modelo de fallas (lo que el código debe suponer)
- La red pierde, duplica, retrasa y reordena mensajes. Un proceso puede pausarse segundos
  (recolector de basura, máquina virtual detenida). Los relojes de dos máquinas difieren.
- Un nodo caído y uno lento se ven igual: un solo plazo vencido no prueba que algo esté caído.

## Garantías que se esperan de cada pieza
- El almacén (etcd) ofrece lecturas y escrituras linealizables. Prohibidas las lecturas locales
  (serializables) salvo que el prompt las pida con su motivo.
- La cola entrega al menos una vez: el efecto de cada mensaje debe ocurrir exactamente una vez.
- Un cerrojo es un arriendo con vencimiento y un token de cercado; el dato protegido rechaza
  tokens menores al más alto que ya vio.

## Bibliotecas aprobadas
- Elección de líder, cerrojos y configuración compartida: etcd (cliente oficial en Go, o su pasarela HTTP/JSON en Python).
  Prohibido escribir un Raft, un Paxos o una elección propios.
- HTTP: requests con timeout=(conexión, lectura) obligatorio.

## Reglas del código
- Toda llamada de red lleva plazo explícito y recibe el plazo que le queda a quien la llamó.
- Reintentos: como máximo 4, con espera exponencial y jitter completo, y solo si la operación
  es idempotente o lleva una clave de idempotencia.
- Duraciones y vencimientos con reloj monotónico. La hora de pared solo se muestra: no decide
  quién es dueño de algo ni en qué orden ocurrieron las escrituras.
- Prohibido: sleep como sincronización, bucles sin plazo, except sin registrar y sin relanzar.

## Terminado significa
- El código, sus pruebas con fallas inyectadas (partición, nodo lento, reinicio a mitad,
  reloj desfasado) y la lista de supuestos que hizo.
```

Dos advertencias del método general valen doble en sistemas distribuidos. El archivo es **contexto, no un candado**: el modelo casi siempre lo sigue, y por eso las reglas que no pueden fallar (el token de cercado, el plazo) tienen además una prueba que las vigila. Y es **corto y concreto**: «toda llamada lleva plazo explícito» rinde más que «escribe código robusto». Cada línea sale de un capítulo: el modelo de fallas, del [2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html); los relojes, del [3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html); las lecturas linealizables, del [7](https://aaramirez.github.io/sistemas-distribuidos/07-modelos-de-consistencia.html); y el consenso que no se reescribe, de los [8](https://aaramirez.github.io/sistemas-distribuidos/08-consenso-y-paxos.html) y [9](https://aaramirez.github.io/sistemas-distribuidos/09-raft.html).

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones del servicio, con el modelo de fallas, las garantías, las bibliotecas aprobadas y las reglas que no se negocian. Después, un prompt por pieza: cliente remoto, replicación y líder, cerrojos y arriendos, consumidores. Luego, lo que entrega el asistente: código, pruebas y supuestos por escrito. Abajo, la comprobación, que no es del asistente sino tuya: la lista de criterios y las pruebas con fallas inyectadas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-2))

## Prompt para el cliente remoto: plazos que se propagan, reintentos con espera exponencial y jitter, y claves de idempotencia

El primer prompt por pieza es el del cliente. Pide tres cosas que el asistente no pone solo, y cada una arregla uno de los fallos de la primera sección.

**Plazos que se propagan.** Un **plazo** (*timeout*) corta una llamada individual; un **plazo límite** (*deadline*) es la hora hasta la cual toda la operación sigue valiendo la pena, y se **propaga**: si la app tiene 2 segundos para responder al usuario y llama a un servicio que llama a otro, cada salto recibe lo que *queda*, no 2 segundos nuevos. Sin esto, tres servicios encadenados con 2 s cada uno pueden hacer esperar al usuario 6 s por algo que él ya abandonó. **gRPC** (el protocolo de llamadas remotas de Google, muy usado entre servicios) propaga el plazo límite de forma nativa; con HTTP se pasa en una cabecera.

**Reintentos con espera exponencial y *jitter*.** Reintentar de inmediato y sin tope convierte un servicio que se está recuperando en uno aplastado: miles de clientes golpean a la vez, justo cuando menos puede. La receta es esperar más cada vez (**retroceso exponencial**, *exponential backoff*: 0,1 s, 0,2 s, 0,4 s…) y agregarle azar (***jitter***, la variación aleatoria) para que los clientes no se sincronicen y reintenten todos en la misma ventana. La variante de *jitter* completo elige la espera al azar entre 0 y el tope de ese intento. [Backend y APIs](https://aaramirez.github.io/backend/22-resiliencia.html) desarrolla los reintentos y los disyuntores; aquí interesa pedirlos.

**Claves de idempotencia.** Una operación es **idempotente** (*idempotent*) si aplicarla varias veces deja el mismo resultado que aplicarla una. Restar 100 puntos no lo es; «restar 100 puntos con la clave `k-7f3`» sí: el servicio guarda las claves ya vistas y, si llega una repetida, devuelve la respuesta guardada sin volver a restar. El cliente genera la clave **una vez por operación** (no por intento) y la manda en cada reintento. [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html) trata el diseño de la **API** (*Application Programming Interface*, la interfaz que un servicio ofrece a quienes lo llaman); el cliente solo tiene que usarla.

*Diagrama: **Reintentar sin miedo.** Dos líneas, la app y el servicio de puntos, con el tiempo hacia la derecha. ① La app envía «regalar 100 puntos» con la clave `k-7f3` y un plazo total de 2 s. ② El servicio lo aplica (354 → 254), pero la respuesta se pierde (✕). ③ El plazo del intento (400 ms) vence. ④ Espera con retroceso exponencial y *jitter*. ⑤ Reintenta con la misma clave. ⑥ El servicio reconoce la clave, no vuelve a restar y devuelve la respuesta guardada. ⑦ La app recibe el ok y el efecto ocurrió una sola vez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-3))

### Prompt para la IA: Prompt para el cliente remoto del servicio de puntos

```
Contexto: servicio de puntos y carritos de Café Ejemplo; sigue AGENTS.md. Python con requests.
El servicio acepta la cabecera Idempotency-Key y guarda la respuesta de cada clave durante 24 horas.

Objetivo: la función regalar(de, a, puntos) que llama POST /regalos.
- Genera una clave de idempotencia por regalo (uuid4), antes del primer intento, y mándala en cada
  reintento. No generes una clave nueva por intento.
- Plazo límite total de 2 segundos para la operación, medido con time.monotonic(). Cada intento recibe
  como timeout lo que queda del plazo total, con un máximo de 0,4 s.
- Reintenta solo errores transitorios: timeouts, errores de conexión y respuestas 502, 503 y 504,
  como máximo 4 reintentos. Nunca reintentes un 400 ni un 422.
- Espera exponencial con jitter completo entre intentos: tope de 0,1 s · 2^n, y la espera es un
  número al azar entre 0 y ese tope. Si lo que queda del plazo es menor que la espera, no esperes
  ni reintentes: falla.
- Si se agota el plazo, lanza una excepción propia ResultadoIncierto que diga que el regalo pudo
  aplicarse, para que quien llame decida; no lo presentes como un error ordinario.
Restricciones: sin bibliotecas nuevas; sin time.sleep dentro de bucles sin plazo; el reloj de pared
(time.time) no se usa para medir duraciones.
Antes del código, dime los supuestos que hiciste y espera mi respuesta.
Terminado: la función y pruebas con un servidor simulado que (1) pierde la primera respuesta
después de aplicar, (2) tarda más que el plazo, (3) devuelve 503 tres veces y luego ok. En (1) el
regalo debe aplicarse una sola vez.
```

Cada línea viene de un fallo concreto. «Una clave por regalo, no por intento» es el error más común y más silencioso: con una clave nueva en cada intento la idempotencia no existe, aunque el código la tenga escrita. El `ResultadoIncierto` es una decisión de diseño que el asistente no toma solo: cuando el plazo se agota *no se sabe* si el regalo ocurrió, y esa incertidumbre debe llegar a quien puede resolverla. Y la prueba (1) es la que distingue el código seguro del que solo lo parece.

## Prompt para replicación y elección de líder: usar un consenso probado (etcd, una biblioteca de Raft) y no escribir uno propio

Aquí el fallo más tentador del asistente es el contrario: **hace demasiado**. Pídele «que solo un nodo envíe los correos del día» y escribirá su propia elección de líder: cada nodo hace *ping* a los demás y gana el de menor identificador que responde. Con una partición de red cada lado cree ser el único vivo y ambos eligen líder: el **cerebro dividido** (*split brain*) del [capítulo 5](https://aaramirez.github.io/sistemas-distribuidos/05-replicacion.html). El asistente no lo advierte, porque su prueba tiene un solo nodo.

La respuesta es la del capítulo 8: el consenso es difícil de escribir bien. No se le pide al asistente que lo escriba; se le pide que **use uno probado**: etcd o ZooKeeper con las recetas de Apache Curator (sección 4 del [capítulo 13](https://aaramirez.github.io/sistemas-distribuidos/13-sistemas-reales.html)). De etcd, `concurrency.Election` es la API del cliente oficial en **Go** (paquete `clientv3/concurrency`); en Python, el lenguaje de este capítulo, se usa la pasarela HTTP/JSON de etcd (la campaña con un arriendo y una transacción) o `etcdctl elect` lanzado como subproceso, no las bibliotecas etcd3 de PyPI. Para replicar datos, la replicación de la base elegida, con el nivel de consistencia que el negocio necesita.

Esto cambia lo que hay que pedir. El prompt no describe un algoritmo: describe **qué debe garantizarse** y **qué biblioteca** ya lo garantiza.

### Prompt para la IA: Prompt para elegir líder de la tarea de correos del día

```
Contexto: tres réplicas del servicio de correos de Café Ejemplo; solo una debe ejecutar la tarea
diaria a la vez. Ya hay un clúster de etcd de tres miembros. Sigue AGENTS.md.

Objetivo: que la réplica que gane la elección ejecute la tarea y que, si cae, otra la tome.
- Usa la elección de líder de etcd sobre un arriendo de 10 segundos: en Python, la pasarela
  HTTP/JSON (concede el arriendo con /v3/lease/grant y crea la clave del candidato con /v3/kv/txn
  solo si no existe) o `etcdctl elect` como subproceso; en Go, concurrency.Election. No escribas una elección propia, ni con ping, ni con identificadores, ni con
  la hora de las máquinas.
- La réplica debe saber que perdió el liderazgo: si el arriendo se pierde o la sesión cae, deja de
  trabajar y vuelve a postularse. No se asume que sigue siendo líder por haberlo sido.
- La tarea escribe en el almacén de correos enviados: cada escritura lleva el token de cercado
  (la revisión de la clave del líder) y el almacén rechaza el menor al más alto visto.
- Las lecturas de configuración compartida en etcd son linealizables (el valor por omisión).
Restricciones: sin bibliotecas nuevas (requests y la biblioteca estándar); ningún sleep como sincronización.
Antes del código, dime qué pasa en tu diseño con (a) una partición que aísla al líder, (b) una pausa
de 15 segundos del proceso líder, (c) etcd sin mayoría. Espera mi respuesta.
Terminado: el código y una prueba que pause al líder 15 s y compruebe que no hay dos réplicas
escribiendo con efecto a la vez.
```

La pregunta sobre (a), (b) y (c) obliga al asistente a razonar sobre el modelo de fallas antes de escribir: un diseño que responde «con (c) la tarea se detiene hasta que haya mayoría, porque prefiere no hacer nada a hacerlo por duplicado» es el correcto; uno que no sabe responder (c) supone que etcd siempre contesta. Y se pide el token en la tarea, no solo la elección: ser líder es una creencia que puede quedar vieja.

## Prompt para cerrojos y arriendos: tokens de cercado (*fencing tokens*) y nunca confiar en el reloj local

Un **cerrojo distribuido** (*distributed lock*) es como el de un solo computador, con una diferencia que lo cambia todo: el que lo tiene puede **no enterarse de que dejó de tenerlo**. Como el dueño puede caerse con el cerrojo puesto, el servicio de cerrojos lo concede como un **arriendo** (*lease*): un permiso con vencimiento. Si el dueño no lo renueva, el arriendo expira y otro puede tomarlo.

El peligro lo explicó Martin Kleppmann con un ejemplo que se volvió clásico, y usa los números del curso. El proceso A toma el cerrojo y recibe el **token 33**. Se pausa (un recolector de basura, una máquina virtual detenida) por más de lo que dura el arriendo. El arriendo vence y el servicio se lo concede al proceso B, con el **token 34**. B escribe en el almacén. Después A despierta: su código dice «tengo el cerrojo», y su reloj local no le contradice, porque lo último que miró antes de la pausa decía que le quedaban 3 segundos. Escribe. Ahora **dos procesos fueron dueños a la vez**, y el segundo borró lo del primero (en Café Ejemplo: los dos cajeros venden el último pastel de `stock:3:14`).

Nada del código de A puede detectarlo. El arreglo está en el otro lado: el **token de cercado** (*fencing token*) es el número que el servicio de cerrojos asigna a cada concesión, creciente. El dueño lo envía con **cada escritura**, y el **almacén** lo compara con el más alto que ha visto: si el token es menor, rechaza. A, con 33, choca contra el 34 de B. La decisión no la toma quien cree ser dueño, sino quien guarda el dato.

*Diagrama: **Tokens de cercado.** Cuatro líneas: A, el servicio de cerrojos, B y el almacén. A toma el cerrojo con el token 33 y se pausa 15 s. El arriendo (10 s) vence; B toma el cerrojo con el token 34 y escribe `stock:3:14 = 0`; el almacén acepta y recuerda el 34. A despierta, cree que sigue siendo el dueño y escribe con el 33: el almacén rechaza porque 33 < 34.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-4))

Con «dame un cerrojo distribuido en Python con Redis o etcd», lo habitual es una función que toma una clave con vencimiento, trabaja y la borra, y que antes de escribir *comprueba* si «todavía tiene el cerrojo» con la hora local. Esa comprobación se ve responsable y es inútil: el reloj se mira **antes** de la pausa, y los relojes de dos máquinas ni coinciden ([capítulo 3](https://aaramirez.github.io/sistemas-distribuidos/03-tiempo-y-relojes.html)). Renovar el arriendo desde otro hilo (*keepalive*) protege del trabajo lento, pero una pausa que detiene todo el proceso detiene también a ese hilo.

### Prompt para la IA: Prompt para un cerrojo con arriendo y token de cercado

```
Contexto: dos procesos de la caja pueden vender el último pastel (clave stock:3:14 en el almacén).
Sigue AGENTS.md. El servicio de cerrojos es etcd.

Objetivo: que solo un proceso modifique stock:3:14 a la vez, aun si uno se pausa.
- Toma el cerrojo con un arriendo de 10 segundos y guarda su token de cercado: la revisión de
  creación de la clave del cerrojo.
- Cada escritura en el almacén lleva ese token. El almacén guarda el token más alto que ha visto
  y rechaza con un error explícito cualquier escritura con un token menor.
- Renueva el arriendo mientras trabajas, pero NO supongas que la renovación te protege de una
  pausa del proceso: el cercado es lo que protege.
- No decidas «sigo siendo dueño» comparando relojes. Ni time.time() ni la hora del servidor.
- Si el almacén rechaza tu escritura, no la reintentes con el mismo token: pierdes el cerrojo,
  abandona la operación y avisa.
Restricciones: nada de sleep como sincronización; las duraciones con time.monotonic().
Antes del código, descríbeme la secuencia de eventos con una pausa de 15 s del proceso dueño.
Terminado: el código y una prueba que pause al primer dueño 15 s y compruebe que su escritura es
rechazada y que stock:3:14 termina en 0, no en -1.
```

La última línea importa: la prueba no mira el código, mira el resultado **con la falla puesta**. Es la idea del capítulo 13 sobre comprobar, aplicada a un prompt. Un matiz: cuando el dato protegido vive en el **mismo** etcd, no hace falta un almacén aparte que compare tokens: la transacción de escritura puede incluir la condición «la clave de mi cerrojo sigue existiendo con esta revisión», y etcd rechaza la escritura si no. El token hay que construirlo a mano cuando el dato vive en otro sistema.

El laboratorio lo pone a prueba en un clúster simulado: elige el prompt y la causa de la demora de A, y mira si el último pastel se vendió una o dos veces.

> **Laboratorio interactivo: Demo o producción: un cerrojo distribuido generado con un prompt corto y con uno completo, puestos en el clúster simulado con una pausa larga del proceso; mira cuál deja escribir a dos dueños a la vez**
>
> Elige qué le pides al asistente. El asistente simulado pone en el código lo que le pides y nada más. Con «Prompt corto» no hay ningún criterio marcado; con «Prompt completo», todos. Elige la causa de la demora de A (una pausa que detiene todo el proceso o un trabajo lento) y cuánto dura. Pulsa «Paso» para avanzar evento por evento, o «Ejecutar todo». Con el prompt corto, el último pastel se vende dos veces. Mira qué criterio lo arregla en cada causa: el *keepalive* basta si el trabajo es lento; solo el token de cercado protege de la pausa.
>
> Escenario: dos cajas quieren vender el último pastel de zanahoria de Mirador, `stock:3:14` = 1. A toma el cerrojo con el token 33 y lee el stock en el segundo 1; entonces se demora. B pide el cerrojo en el segundo 2 y, cuando lo obtiene, tarda un segundo en vender. Los tokens 33 y 34 son los del capítulo. El asistente simulado aplica una regla simple: pone en el código lo que le pides y nada más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-lab-1

## Prompt para consumidores y estado replicado: entrega al menos una vez con efecto exactamente una vez

Una cola de mensajes ([Backend y APIs, cap. 20](https://aaramirez.github.io/backend/20-mensajeria.html)) entrega cada mensaje **al menos una vez**: si el consumidor se cae antes de confirmar (*ack*), la reentrega. Una entrega «exactamente una vez» de punta a punta no es alcanzable en general (los dos generales del [capítulo 2](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html)); lo que sí se logra es un **efecto exactamente una vez**.

El truco es el de la idempotencia, en el lado del consumidor: cada mensaje trae un identificador, y el consumidor registra los identificadores que ya procesó. Lo importante es **cuándo** se registra. Si lo hace antes del efecto y se cae, el mensaje se pierde; si lo hace después y se cae entre medio, el efecto se repite. La única forma segura es que **el efecto y el registro ocurran en la misma transacción atómica** de la base de datos ([Bases de datos, cap. 11](https://aaramirez.github.io/bases-de-datos/11-transacciones-y-recuperacion.html)): o pasan los dos o no pasa ninguno. El *ack* a la cola va después de confirmar la transacción.

*Diagrama: **Al menos una vez más deduplicación, efecto una vez.** Tres líneas: la cola, el consumidor y la base. ① La cola entrega el mensaje `m-81`. ② El consumidor abre una transacción que aplica el efecto y guarda `m-81` como procesado. ③ El consumidor se cae antes de confirmar a la cola. ④ Sin *ack*, la cola reentrega `m-81`. ⑤ La inserción de `m-81` falla porque ya existe: la transacción no cambia nada. ⑥ El consumidor confirma a la cola.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-5))

Es lo que un asistente casi nunca hace solo: lo habitual es procesar y hacer *ack*, o al revés, con la ventana de pérdida o de repetición abierta entre los dos pasos. Con el estado replicado vale lo mismo: la actualización debe ser **condicional** (comparar y escribir, como la transacción de etcd de la práctica) y no una lectura seguida de una escritura.

Para la práctica del capítulo hace falta otro prompt, esta vez para un **contador replicado**. Se habla con la pasarela HTTP de etcd, que intercambia **JSON** (*JavaScript Object Notation*, texto estructurado en pares clave-valor) y escribe los bytes en **base64** (una codificación que los reduce a letras y números). El estado vive en etcd (un clúster de verdad, en tu computador) y varios clientes lo incrementan al mismo tiempo, con reintentos.

### Prompt para la IA: Prompt para un contador replicado sobre etcd

```
Contexto: etcd v3.7 corre en http://127.0.0.1:2379. Habla con su pasarela HTTP/JSON (/v3/kv/range,
/v3/kv/put, /v3/kv/txn) usando requests; las claves y valores van en base64. Sigue AGENTS.md.

Objetivo: un programa que incremente la clave «contador» N veces, y que pueda correr en dos
procesos a la vez sin perder ni duplicar incrementos, aunque etcd se detenga unos segundos.
- Cada incremento tiene un id único (cliente + número). El incremento es una transacción de etcd:
  «si no existe aplicado/<id> y la clave contador no cambió desde que la leí (mod_revision),
  entonces escribe contador+1 y aplicado/<id>».
- Si la transacción falla, pide a etcd la clave aplicado/<id> en el mismo paso: si existe, el
  incremento ya estaba aplicado (cuenta como hecho); si no, otro cliente ganó: lee de nuevo.
- Cada llamada con timeout de 1 s. Los errores de red se reintentan con espera exponencial y
  jitter completo, con un plazo total de 60 s por incremento, y el mismo id.
- No reintentes sin id, no uses la hora para nada.
Restricciones: solo requests y la biblioteca estándar. Nada de las bibliotecas etcd3 de PyPI.
Terminado: el programa, un modo «total» que muestre el contador y cuántos ids aplicados hay,
y la explicación de qué pasa si la respuesta de la transacción se pierde después de aplicarse.
```

### Práctica (en la terminal): Un contador replicado sobre etcd: dos clientes, un etcd que se detiene y se reinicia, y el prompt del capítulo

Vas a levantar **un** miembro de etcd en tu computador, correr dos clientes que incrementan el mismo contador y comprobar si algún incremento se perdió o se aplicó dos veces, primero con un cliente ingenuo (el de un prompt corto) y después con el que sale del prompt de arriba. Hay dos caminos: el programa de referencia de abajo (sin asistente ni cuenta) o pedírselo con el prompt anterior a un asistente de IA (algunos chats piden registrarse: es opcional). Necesitas Python 3 y el binario de etcd v3.7.4 de la práctica del capítulo 13 (si no la hiciste, descárgalo como allá). Detener tu propio etcd con Ctrl+C es seguro.

Crea la carpeta de trabajo con su entorno virtual e instala `requests`:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\distribuidos
cd $HOME\distribuidos
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install requests

# macOS y Linux
mkdir -p ~/distribuidos
cd ~/distribuidos
python3 -m venv .venv
source .venv/bin/activate
pip install requests
```

Guarda este programa como `contador.py` en `distribuidos`:

```
import base64
import random
import sys
import time

import requests

BASE = "http://127.0.0.1:2379/v3/kv/"
PLAZO_TOTAL = 60      # segundos que se está dispuesto a esperar por un incremento

def b64(s):
    return base64.b64encode(s.encode()).decode()

def llamar(ruta, cuerpo, pierde=0.0):
    """Una llamada HTTP con plazo de 1 s. Con probabilidad `pierde` se simula que la respuesta
    se perdió DESPUÉS de que etcd ya procesó la petición (el caso incierto del capítulo 1)."""
    r = requests.post(BASE + ruta, json=cuerpo, timeout=1)
    r.raise_for_status()
    if random.random() < pierde:
        raise requests.Timeout("respuesta perdida (simulada)")
    return r.json()

def leer(clave):
    r = llamar("range", {"key": b64(clave)})
    if "kvs" not in r:
        return 0, 0
    kv = r["kvs"][0]
    return int(base64.b64decode(kv["value"])), int(kv["mod_revision"])

def incremento_ingenuo(pierde):
    valor, _ = leer("contador")
    llamar("put", {"key": b64("contador"), "value": b64(str(valor + 1))}, pierde)

def incremento_seguro(id_op, pierde):
    """Una transacción: solo si este id_op no se aplicó antes y el contador no cambió desde que lo leí."""
    valor, rev = leer("contador")
    cuerpo = {
        "compare": [
            {"key": b64("aplicado/" + id_op), "target": "VERSION", "result": "EQUAL", "version": "0"},
            {"key": b64("contador"), "target": "MOD", "result": "EQUAL", "mod_revision": str(rev)},
        ],
        "success": [
            {"request_put": {"key": b64("contador"), "value": b64(str(valor + 1))}},
            {"request_put": {"key": b64("aplicado/" + id_op), "value": b64("1")}},
        ],
        "failure": [{"request_range": {"key": b64("aplicado/" + id_op)}}],
    }
    r = llamar("txn", cuerpo, pierde)
    if r.get("succeeded"):
        return "aplicado"
    ya = r["responses"][0]["response_range"].get("kvs")
    return "ya estaba aplicado" if ya else "conflicto"

def ejecutar(cliente, n, modo, pierde):
    contadores = {"aplicado": 0, "ya estaba aplicado": 0, "conflicto": 0, "reintentos": 0}
    for k in range(n):
        id_op = f"{cliente}-{k}"
        inicio = time.monotonic()
        espera = 0.1
        while True:
            try:
                if modo == "ingenuo":
                    incremento_ingenuo(pierde)
                    resultado = "aplicado"
                else:
                    resultado = incremento_seguro(id_op, pierde)
            except (requests.RequestException, KeyError):
                contadores["reintentos"] += 1
                if time.monotonic() - inicio > PLAZO_TOTAL:
                    raise SystemExit(f"{id_op}: se agotó el plazo total")
                espera = min(espera * 2, 2.0)
                time.sleep(random.uniform(0, espera))      # espera exponencial con jitter completo
                continue
            if resultado == "conflicto":
                contadores["conflicto"] += 1
                continue                                   # otro cliente ganó: se lee de nuevo
            contadores[resultado] += 1
            break
        time.sleep(0.1)
    print(f"{cliente}: {n} incrementos pedidos, {contadores}")

if __name__ == "__main__":
    modo = sys.argv[1]
    if modo == "iniciar":
        llamar("deleterange", {"key": b64("aplicado/"), "range_end": b64("aplicado0")})
        llamar("put", {"key": b64("contador"), "value": b64("0")})
        print("contador = 0")
    elif modo == "total":
        valor, _ = leer("contador")
        marcas = llamar("range", {"key": b64("aplicado/"), "range_end": b64("aplicado0"), "count_only": True})
        print(f"contador = {valor}; ids aplicados distintos = {marcas.get('count', 0)}")
    else:
        random.seed(int(sys.argv[5]) if len(sys.argv) > 5 else None)
        ejecutar(sys.argv[2], int(sys.argv[3]), modo, float(sys.argv[4]) if len(sys.argv) > 4 else 0.0)
```

En la terminal E, dentro de la carpeta de etcd (la que descomprimiste), arranca **un** miembro; se queda corriendo. Escribe sus datos en `default.etcd`, que se conserva entre reinicios:

```
# Windows (PowerShell)
.\etcd

# macOS y Linux
./etcd
```

En otras dos terminales (A y B), dentro de `distribuidos` y con el entorno activado, haz primero la prueba del cliente **ingenuo**, con **pérdida de respuestas simulada** (con probabilidad 0,2, la respuesta se pierde después de que etcd ya procesó la petición). En A, prepara el contador y lanza el primer cliente; en B, lanza el segundo casi a la vez; cuando los dos terminen, pide el total en cualquiera:

```
# Windows (PowerShell)
python contador.py iniciar
python contador.py ingenuo A 50 0.2
python contador.py ingenuo B 50 0.2
python contador.py total

# macOS y Linux
python3 contador.py iniciar
python3 contador.py ingenuo A 50 0.2
python3 contador.py ingenuo B 50 0.2
python3 contador.py total
```

(El segundo `ingenuo`, `B`, va en la terminal B, y el `total`, al final, en la que quieras.) Después repite con el cliente **seguro**: `iniciar`, luego `seguro A 50 0.2` en A y `seguro B 50 0.2` en B a la vez, y `total`. La tercera prueba es con una falla real: `iniciar` otra vez y lanza a la vez `seguro A 100 0` en A y `seguro B 100 0` en B (sin pérdidas simuladas; duran unos once segundos). Apenas los lances, detén etcd con Ctrl+C en la terminal E, espera tres o cuatro segundos y vuélvelo a arrancar con el mismo comando; cuando los dos clientes terminen, pide el `total`.

1. Cuenta lo que esperabas: dos clientes por 50 incrementos son 100 (200 en la tercera prueba). Compara con lo que dice `total` en cada prueba.
2. Mira la línea que imprime cada cliente: cuántos reintentos hubo y, en el seguro, cuántos «ya estaba aplicado» (respuestas perdidas que el reintento descubrió).
3. Con un asistente, repite con el prompt corto («un contador en etcd con dos clientes») y compara; después revisa con la lista de criterios de la última sección cuál criterio falta.

**Qué observar:** con el cliente ingenuo el contador casi nunca llega a 100: pierde incrementos cuando los dos clientes leen el mismo valor a la vez, y a veces cuenta **de más** porque reintentó un incremento que ya se había aplicado (el resultado varía de una corrida a otra); además, no hay ids con los que reconstruir qué pasó. Con el cliente seguro el contador es **exactamente 100** (200 en la tercera prueba) y coincide con el número de ids aplicados distintos, incluso con respuestas perdidas (los reintentos que descubren que el id ya estaba aplicado) y con etcd detenido unos segundos: los clientes reciben errores de conexión, esperan con *jitter* y retoman donde estaban al volver etcd. Si un asistente generó el programa, anota qué criterio tuviste que volver a pedir (el plazo, el mismo id en cada reintento, la comparación por `mod_revision`): esos son los que su primera versión omitió.

## Revisar lo generado: la lista de criterios distribuidos y las pruebas con particiones, relojes desfasados y nodos lentos

Lo que el asistente genera es el borrador de un colega rápido que **no ha visto fallar un sistema**. Se revisa con una lista de criterios y, sobre todo, con pruebas que provocan la falla. Cada criterio tiene su capítulo y su forma de comprobarlo:

| # | Criterio | Cómo se comprueba | Capítulo |
|---|---|---|---|
| 1 | Toda llamada de red tiene plazo explícito | Buscar en el código llamadas sin `timeout`; probar con un servidor que no responde | 1 |
| 2 | El plazo se propaga: cada salto recibe lo que queda | Leer el código y probar con dos servicios en cadena y uno lento | 1 |
| 3 | Reintentos acotados, con espera exponencial y *jitter* | Probar con un servidor que devuelve 503: contar intentos y esperas | 1 |
| 4 | Los reintentos solo son de operaciones idempotentes o con clave | Probar con una respuesta perdida: el efecto ocurre una vez | 1 |
| 5 | La clave de idempotencia es una por operación, no por intento | Leer: ¿dónde se genera? | 1 |
| 6 | Ninguna decisión depende de la hora local | Buscar `time.time`; desfasar el reloj en una prueba | 3 |
| 7 | El líder o el dueño del cerrojo lo es por un consenso probado | Verificar que usa etcd o ZooKeeper y no una elección propia | 8 y 9 |
| 8 | Todo cerrojo lleva token de cercado y el dato lo comprueba | Pausar al dueño más que el arriendo | 9 y 13 |
| 9 | Entrega al menos una vez con efecto una vez (id + misma transacción) | Matar al consumidor entre la transacción y el ack | 5 |
| 10 | Lecturas del almacén linealizables donde el negocio lo pide | Leer el nivel de consistencia pedido | 7 |
| 11 | El archivo de instrucciones se siguió | Compararlo con el código | 14 |
| 12 | Las pruebas con fallas inyectadas pasan | La parte siguiente | 14 |

Casi todos los criterios se comprueban con una prueba que **provoca** la falla, y las fallas que hay que poder provocar son cuatro: una **partición de red** (cortar a un nodo del resto), un **nodo lento** (un servicio que responde después del plazo), un **reloj desfasado** (adelantar o atrasar la hora de una máquina) y un **reinicio a mitad** (matar al proceso entre dos pasos de una operación). En el entorno de pruebas se logran con servidores simulados que se portan mal a propósito, con un proxy que retrasa o descarta paquetes, o con las herramientas de inyección de fallas del capítulo 13. El criterio de terminado de cada prompt de arriba ya pide estas pruebas; la lista sirve para revisar que se hayan escrito de verdad y no solo mencionado.

*Diagrama: **El circuito de la revisión.** Cinco cajas en ciclo: el prompt con el archivo de instrucciones, el plan y los supuestos del asistente (con tu visto bueno), el código, las pruebas con fallas junto con la lista de criterios, y la decisión de aprobar o volver a pedir. Una flecha de «falló un criterio» vuelve de las pruebas al prompt con la frase de corrección. Solo lo que pasa por todas las cajas llega a producción.* ([ver el diagrama](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-diagrama-6))

Una precaución: **el asistente también escribe pruebas**, y las suyas tienden a reflejar el código, no la falla (un servicio simulado que responde siempre bien pasa siempre). Pide que la prueba **falle primero contra la versión ingenua** y pase con la corregida, como hace la práctica.

El segundo laboratorio arma el prompt por piezas: cada casilla es un criterio, y una simulación (200 clientes que llaman a un servicio por una red que pierde respuestas) muestra el efecto de cada pieza.

> **Laboratorio interactivo: Arma el prompt por piezas: activa cada criterio (plazos, idempotencia, tokens de cercado, pruebas con fallas) y mira el código y las pruebas que se agregan**
>
> Cada casilla agrega una línea al prompt, líneas al código que el asistente simulado genera y una prueba. Debajo, la simulación: 200 regalos de 100 puntos por una red que pierde el 20 % de las respuestas, con el servicio reiniciándose durante los primeros 60 ms. Sin ningún criterio, todos los clientes quedan colgados; al activar plazo y reintentos aparecen los regalos duplicados (hasta añadir la clave de idempotencia). Activa uno por uno y mira cuál cifra cambia. Con el *jitter*, mira cómo baja el máximo de clientes que reintentan en el mismo instante.
>
> El asistente simulado pone en el código lo que le pides y nada más. El prompt y el código usan las cifras del capítulo (plazo de 0,4 s, espera de 0,1 s · 2^n); la simulación es un modelo simplificado y determinista (la semilla fija el azar) que las reduce de escala para que los 200 clientes quepan en pocos milisegundos: un plazo de 30 ms por intento, una base de espera de 20 ms y 2 ms de ida y 2 de vuelta. Sin plazo, un cliente cuya petición o respuesta se pierde queda colgado para siempre. Sin clave de idempotencia, un reintento después de una respuesta perdida regala los puntos dos veces. El «pico de reintentos» cuenta los reintentos que caen en cualquier ventana de 10 ms.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html#14-lab-2

> **En la práctica.** Tres hábitos al usar un asistente en código distribuido. **Uno**: el archivo de instrucciones vive en el repositorio y crece con cada «se me olvidó pedirlo»; cada falla vista en una revisión es una línea nueva. **Dos**: ningún criterio se da por cumplido porque el código «se ve bien»: se comprueba con la falla puesta. **Tres**: lo que el asistente no puede saber (qué consistencia necesita el negocio, cuánto tiempo vale una operación, qué hacer con un resultado incierto) lo decides tú y lo escribes en el prompt.

## La idea clave

Las garantías distribuidas **se piden por escrito y se comprueban con fallas inyectadas**: el asistente supone una red perfecta. Lo que no se pide se queda en la demo: una llamada sin plazo que congela el proceso, un reintento que regala los puntos dos veces, un cerrojo que expira por la hora local y deja a dos dueños, un consumidor que repite el efecto al reiniciarse. El archivo de instrucciones fija una vez el modelo de fallas, las garantías, las bibliotecas aprobadas y las reglas; un prompt por pieza pide el cliente (plazo propagado, reintentos con *jitter*, una clave de idempotencia por operación), el líder (un consenso probado, no uno propio), el cerrojo (arriendo y token de cercado, nunca el reloj local) y el consumidor (al menos una vez, con efecto una vez en la misma transacción); y una lista de criterios, más las pruebas con partición, reloj desfasado, nodo lento y reinicio a mitad, decide qué llega a producción.

## Pruébate

### Pruébate

- **¿Por qué un cliente que reintenta sin clave de idempotencia puede regalar los puntos dos veces?**
  Respuesta: Porque si el servicio aplicó la operación y solo se perdió la respuesta, el cliente no puede saberlo y repite la petición: el servicio la ve como nueva y la aplica otra vez. Con una clave única por operación, el servicio reconoce la repetida y devuelve la respuesta guardada.
- **¿Para qué sirve el *jitter* en el retroceso exponencial?**
  Respuesta: Para que los clientes que fallaron al mismo tiempo no reintenten todos en los mismos instantes y vuelvan a aplastar al servicio: el azar reparte los reintentos en el tiempo.
- **¿Por qué comprobar «todavía tengo el cerrojo» con la hora local antes de escribir no evita que haya dos dueños?**
  Respuesta: Porque la hora se mira antes de una pausa del proceso y no cambia durante ella; al despertar, el código cree que el arriendo sigue vigente. Además, los relojes de dos máquinas no coinciden. Solo el almacén, comparando tokens de cercado, puede rechazar al dueño atrasado.
- **¿Por qué no se le pide a un asistente que escriba una elección de líder propia?**
  Respuesta: Porque el consenso es difícil de escribir bien y una elección ingenua (por *ping* o por identificador) produce cerebro dividido ante una partición. Es mejor usar etcd o ZooKeeper, que ya tienen consenso y años de fallas reales encima.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula un servicio el plazo que le queda cuando el reloj de cada máquina marca una hora distinta, y por qué gRPC envía un tiempo restante y no una hora límite?
   Pista: busca «grpc-timeout header relative deadline clock skew».
2. ¿Cómo se crea en etcd, con una transacción (Txn) y un arriendo, una clave que solo existe si nadie la tenía y que desaparece si su dueño se cae?
   Pista: busca «etcd Txn compare create revision lease».
3. ¿Qué es un presupuesto de reintentos (*retry budget*) y cómo evita que los reintentos de varios servicios encadenados aplasten a uno que ya está lento?
   Pista: busca «retry budget microservices retry storm».

## Para saber más

### Para saber más

- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) · el análisis de Martin Kleppmann sobre arriendos y tokens de cercado, en inglés
- [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · la guía de la Builders' Library de Amazon, en inglés
- [Documentación de etcd: API de gRPC y pasarela](https://etcd.io/docs/v3.7/learning/api/) · las llamadas Range, Put y Txn que usa la práctica, en inglés
- [Jepsen](https://jepsen.io/) · cómo se prueban de verdad los sistemas distribuidos con fallas, en inglés
