---
titulo: "Qué es un sistema distribuido y por qué cuesta tanto"
curso: "Sistemas distribuidos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
