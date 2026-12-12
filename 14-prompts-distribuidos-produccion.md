---
titulo: "Prompts para generar código distribuido de producción"
curso: "Sistemas distribuidos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
