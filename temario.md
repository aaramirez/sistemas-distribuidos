---
titulo: "Tabla de contenido"
curso: "Sistemas distribuidos"
url: https://aaramirez.github.io/sistemas-distribuidos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
