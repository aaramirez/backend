---
titulo: "Mensajería: colas y publicar/suscribir"
curso: "Backend y APIs"
posicion: "Capítulo 20 de 25"
url: https://aaramirez.github.io/backend/20-mensajeria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mensajería: colas y publicar/suscribir

*Cuando se crea un pedido, tres servicios tienen algo que hacer: pagos cobra, inventario reserva y notificaciones avisa a la clienta. Si pedidos los llama uno por uno y el servidor de correo está caído, el pedido falla por un correo. Este capítulo cambia las llamadas por mensajes: colas punto a punto y publicar/suscribir, RabbitMQ con sus intercambios y enlaces, Kafka con sus particiones y grupos de consumidores, las confirmaciones, los reintentos y la cola de mensajes muertos, las tres garantías de entrega, el orden por clave de partición y los esquemas que cambian sin romper a nadie. Todo con un broker en memoria del proyecto que respeta esa semántica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/20-mensajeria.html.

## Por qué un mensaje y no una llamada: desacoplar en el tiempo

En el capítulo 6, Diego Paz partió el servicio de pedidos en cinco: `pedidos`, `pagos`, `inventario`, `envios` y `notificaciones`. La primera versión hablaba como hablaba el monolito, con llamadas: al crear un pedido, `pedidos` llamaba por HTTP a `inventario` para reservar, a `pagos` para cobrar y a `notificaciones` para enviar el correo de «Recibimos tu pedido». Una noche, el servidor de correo dejó de responder. `notificaciones` tardaba 30 segundos en rendirse, `pedidos` esperaba esos 30 segundos y la app de la tienda mostraba un error. Nadie pudo comprar durante una hora, y la causa era un correo que podía haber salido diez minutos después.

> **Imagínalo así.** Llamar por teléfono obliga a que el otro conteste en ese momento: si no está, no hay conversación, y tú te quedas esperando con el teléfono en la mano. Dejar un mensaje en un buzón no: lo dejas y sigues con tu día, y el otro lo escucha cuando puede, aunque esté ocupado o de viaje. El buzón no hace que el otro trabaje más rápido; hace que su ausencia no te detenga. La mensajería entre servicios es ese buzón.

El problema tiene nombre: **acoplamiento temporal** (*temporal coupling*). Con una llamada síncrona, los dos servicios tienen que estar vivos y rápidos **al mismo tiempo**. Si el llamado se cae, el que llama falla; si se pone lento, el que llama se pone lento. Con cinco servicios en cadena, la disponibilidad de la operación es el producto de las disponibilidades de todos: cinco servicios que funcionan el 99 % del tiempo dan una operación que funciona alrededor del 95 %.

La alternativa es la **mensajería** (*messaging*): `pedidos` no llama a nadie; escribe un **mensaje** (*message*) que dice «se creó el pedido 59521» y lo entrega a un **broker de mensajes** (*message broker*), un servidor intermediario que lo guarda. Los servicios interesados lo leen cuando pueden. Quien escribe es el **productor** (*producer*) y quien lee, el **consumidor** (*consumer*). El productor no sabe quiénes consumen ni si están vivos, y por eso un servidor de correo caído ya no detiene una compra: el mensaje espera en el broker hasta que `notificaciones` vuelve.

*Diagrama: **Una llamada que espera frente a un mensaje que se deja.** Dos diagramas de secuencia lado a lado. A la izquierda, con llamadas: la app llama a `pedidos`, `pedidos` llama a `inventario` (ok), a `pagos` (ok) y a `notificaciones`, que espera 30 segundos al servidor de correo caído; la barra de espera, en naranja, se propaga hacia arriba hasta la app, que recibe un error. A la derecha, con mensajes: la app llama a `pedidos`, `pedidos` guarda el pedido y publica `pedido.creado` en el broker, y responde `201` a la app de inmediato; los tres consumidores leen del broker a su ritmo, y `notificaciones`, caído, deja su mensaje esperando en la cola hasta que vuelve. Abajo, la regla: la llamada acopla en el tiempo; el mensaje, no.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-1))

No todo se puede volver mensaje. Si la app necesita saber **ahora** si el pago se aprobó para mostrar «Gracias por tu compra», esa respuesta es síncrona por naturaleza. La mensajería sirve para lo que puede pasar después: avisar, reservar, preparar el envío, alimentar la analítica. Y cambia la manera de pensar los errores: ya no hay una excepción que sube hasta el usuario, sino un mensaje que se reintenta, se queda esperando o termina apartado. El resto del capítulo trata de eso.

## Colas punto a punto y publicar/suscribir

Hay dos formas básicas de repartir mensajes, y la diferencia está en **cuántos** consumidores reciben cada uno.

En una **cola punto a punto** (*point-to-point queue*), cada mensaje lo procesa **un solo** consumidor. Si hay varios consumidores leyendo la misma cola, se reparten los mensajes: es el patrón de los **consumidores que compiten** (*competing consumers*). Sirve para repartir trabajo. Si a `notificaciones` le llegan 2.000 avisos por minuto en una oferta, se levantan tres copias del consumidor sobre la misma cola y cada una toma un tercio. Si una se cae, las otras siguen, y lo que la caída no alcanzó a terminar vuelve a la cola para otra.

En **publicar/suscribir** (*publish/subscribe*, o *pub/sub*), cada mensaje llega a **todos** los suscriptores: cada uno recibe su propia copia. Sirve para avisar un hecho a quien le interese. `pedido.creado` le importa a `pagos`, a `inventario` y a `notificaciones`, y cada uno hace algo distinto con él. El productor no sabe cuántos suscriptores hay: el día que alguien agrega un servicio de fidelización que da puntos por cada compra, se suscribe y empieza a recibir, sin que nadie toque `pedidos`.

*Diagrama: **Punto a punto y publicar/suscribir.** Dos franjas. Arriba, punto a punto: un productor deja los mensajes 1 a 6 en una cola, y tres copias del consumidor de `notificaciones` los toman, cada mensaje una sola vez (1 y 4 a la primera, 2 y 5 a la segunda, 3 y 6 a la tercera); la etiqueta dice «repartir trabajo». Abajo, publicar/suscribir: `pedidos` publica `pedido.creado` una vez y el mensaje se copia en tres colas, una por servicio suscrito (`pagos`, `inventario`, `notificaciones`), cada una con su consumidor; la etiqueta dice «avisar un hecho a todos los interesados». A la derecha, la combinación que se usa en la práctica: publicar/suscribir entre servicios, y dentro de cada servicio, varios consumidores que compiten por su cola.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-2))

En la práctica se usan las dos a la vez: publicar/suscribir **entre** servicios, para que cada uno reciba su copia, y punto a punto **dentro** de cada servicio, para repartir su copia entre sus consumidores. Ese diseño tiene una consecuencia que conviene ver con los ojos: si una cola recibe más rápido de lo que sus consumidores procesan, crece. La **profundidad de la cola** (*queue depth*), cuántos mensajes esperan, es la primera métrica que se vigila en un sistema con mensajes.

> **Laboratorio interactivo: Mensajes que fluyen entre productores y consumidores: agrega consumidores, apaga uno y mira la cola**
>
> Ajusta cuántos pedidos por segundo publica `pedidos` y cuántos consumidores de `notificaciones` leen la cola, y cambia entre punto a punto y publicar/suscribir. Mira crecer o vaciarse la cola. Después apaga un consumidor mientras procesa: el mensaje que tenía sin confirmar vuelve a la cola y lo toma otro. La simulación usa una semilla fija y dice cuántos mensajes se procesaron, cuántos esperan y cuántos se entregaron dos veces.
>
> Simulación con semilla fija: cada paso son 0,5 segundos. `pedidos` publica `pedido.creado` y cada consumidor tarda entre 1 y 2 segundos por mensaje (unos 0,67 mensajes por segundo). Los números de cada cuadro son los identificadores de los mensajes; en naranja, los reentregados.
>
> Se usa en la página: https://aaramirez.github.io/backend/20-mensajeria.html#20-lab-1

## RabbitMQ: intercambios, colas y enlaces

**RabbitMQ** es uno de los brokers de colas más usados. Apareció en 2007, está escrito en Erlang y su modelo viene del protocolo **AMQP** (*Advanced Message Queuing Protocol*, protocolo avanzado de colas de mensajes) en su versión 0-9-1; desde la versión 4.0, de 2024, habla también AMQP 1.0 de forma nativa. Su vocabulario tiene tres piezas, y entenderlas es entender casi todo lo demás.

Un productor nunca escribe directamente en una cola: publica en un **intercambio** (*exchange*), con una **clave de enrutamiento** (*routing key*), por ejemplo `pedido.creado`. El intercambio no guarda nada; solo decide a qué colas copiar el mensaje. Una **cola** (*queue*) sí guarda los mensajes, en orden, hasta que un consumidor los procesa. Y un **enlace** (*binding*) es la regla que une un intercambio con una cola, con su propia **clave de enlace** (*binding key*). Hay cuatro tipos de intercambio:

- **direct**: copia en las colas cuya clave de enlace es igual a la clave de enrutamiento. Sirve para mandar a una cola precisa: los pagos con `tarjeta` a una, los de `transferencia` a otra.
- **fanout**: copia en todas las colas enlazadas, sin mirar la clave. Es publicar/suscribir puro.
- **topic**: la clave tiene palabras separadas por puntos y el enlace usa comodines: `*` es exactamente una palabra y `#` es cero o más. `pedido.*` recibe `pedido.creado` y `pedido.cancelado`, pero no `pago.aprobado`; `#` recibe todo.
- **headers**: decide por las cabeceras del mensaje en lugar de la clave. Se usa poco.

Además existe el **intercambio por defecto**, sin nombre, que entrega a la cola cuyo nombre coincide con la clave: es lo que usa quien «escribe en una cola» sin saberlo.

La tienda de Diego queda así en el broker en memoria del proyecto, que habla con este vocabulario sin instalar nada:

```
b.declarar_intercambio("tienda", "topic")
b.declarar_cola("pagos.pedidos")
b.declarar_cola("inventario.pedidos")
b.declarar_cola("notificaciones.eventos", max_intentos=3, cola_muertos="notificaciones.muertos")
b.enlazar("tienda", "pagos.pedidos", "pedido.creado")
b.enlazar("tienda", "inventario.pedidos", "pedido.*")
b.enlazar("tienda", "notificaciones.eventos", "#")   # notificaciones quiere todo
```

*Diagrama: **La topología de la tienda en RabbitMQ.** A la izquierda, dos productores: `pedidos`, que publica `pedido.creado`, y `pagos`, que publica `pago.aprobado`. En el centro, el intercambio `tienda`, de tipo `topic`, como un rombo gris. De él salen tres enlaces, cada uno con su clave escrita sobre la línea: `pedido.creado` hacia la cola `pagos.pedidos`, `pedido.*` hacia `inventario.pedidos` y `#` hacia `notificaciones.eventos`. Cada cola es un tubo con mensajes y tiene a su derecha su consumidor, del color de su servicio. Debajo de `notificaciones.eventos`, una línea punteada naranja lleva a `notificaciones.muertos`, rotulada «después de 3 entregas fallidas». Abajo, la lectura: `pedido.creado` llega a las tres colas; `pago.aprobado`, solo a la de notificaciones.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-3))

Con RabbitMQ de verdad, lo mismo se escribe con una biblioteca cliente (`pika` en Python, `amqplib` en Node, la de Spring AMQP en Java), y las colas se declaran con opciones que el broker del proyecto simplifica: si sobreviven a un reinicio (*durable*), si sus mensajes se guardan en disco, si son **colas quorum** (*quorum queues*), replicadas en varios nodos con un algoritmo de consenso, o **streams**, un tipo de cola que se puede releer y que se parece al registro de Kafka.

### Práctica (en la terminal): El broker del proyecto: tres colas, una cola de muertos y un tópico con particiones

Vas a correr la demo del capítulo, que publica `pedido.creado` y `pago.aprobado` en el intercambio `tienda`, procesa cada cola y después escribe los eventos de dos pedidos en un tópico de tres particiones. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la instalación está en el capítulo 19, o en el README del proyecto); este capítulo no necesita bibliotecas extra. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap20_mensajeria.demo
```

1. En el bloque de colas, mira a qué colas llegó cada mensaje y el estado de cada cola antes de procesar.
2. Sigue las seis líneas de `notificaciones: falla`: qué mensaje, qué intento y a dónde fue.
3. En el bloque del tópico, anota la partición de cada clave.

**Qué observar:** `pedido.creado` llega a las tres colas y `pago.aprobado` solo a `notificaciones.eventos`, por las claves de enlace. `pagos` e `inventario` confirman su mensaje, y la cola de notificaciones, con el correo caído, reintenta cada mensaje tres veces y lo deja en `notificaciones.muertos` con su motivo: «el servidor de correo no responde». En el tópico, los cuatro eventos del pedido 59521 caen todos en la partición 1, con desplazamientos 0 a 3, y los dos del pedido 60234 en la partición 0. Es el mismo cálculo que hace el cliente Java de Kafka, y las pruebas del capítulo lo comprueban con los casos de sus pruebas oficiales.

## Kafka entre servicios: tópicos, particiones y grupos de consumidores

**Apache Kafka** nació en LinkedIn y se abrió en 2011. Se parece a un broker de colas, pero por dentro es otra cosa: un **registro de solo agregar** (*append-only log*). Un mensaje no se borra cuando alguien lo lee; queda en el registro durante el tiempo de **retención** (*retention*) que se configure, días o semanas, y cada consumidor lleva la cuenta de hasta dónde leyó. Cómo se usa Kafka como plataforma de datos (ventanas, tiempo del evento, Flink, el lago) está en [Ingeniería de datos, cap. 8 «Streaming»](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html); aquí interesa entre servicios, y con el mismo vocabulario:

- **Tópico** o tema (*topic*): un registro con nombre, como `pedidos`.
- **Partición** (*partition*): cada tópico se divide en varios registros independientes, que pueden vivir en servidores distintos. Dentro de una partición, el orden está garantizado; entre particiones, no.
- **Desplazamiento** (*offset*): la posición de un mensaje dentro de su partición: 0, 1, 2…
- **Clave** (*key*): el productor elige la partición con un *hash* de la clave. Si la clave es el `pedidoId`, todos los eventos del pedido 59521 caen en la misma partición y se leen en orden.
- **Grupo de consumidores** (*consumer group*): dentro de un grupo, cada partición la lee **un solo** consumidor, y así el grupo se reparte el trabajo; grupos distintos leen el mismo tópico por separado, cada uno con sus desplazamientos.

*Diagrama: **El tópico pedidos, con tres particiones y dos grupos.** A la izquierda, `pedidos` publica con clave `pedidoId`; una caja pequeña muestra el cálculo: `murmur2("59521") % 3 = 1` y `murmur2("60234") % 3 = 0`. En el centro, las tres particiones como filas de celdas numeradas por desplazamiento: la partición 0 con `60234 creado` y `60234 pagado`; la 1 con `59521 creado`, `pagado`, `enviado` y `entregado`; la 2 vacía. A la derecha, dos grupos: `envios`, con dos consumidores (`envios-1` lee las particiones 0 y 1, `envios-2` la 2), y `analitica`, de Natalia, con un solo consumidor que lee las tres. Debajo de cada partición, una marca por grupo indica hasta dónde confirmó cada uno: leer no borra.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-4))

Los grupos de consumidores son la versión de Kafka de las dos formas de repartir. Dentro del grupo `envios`, los consumidores compiten, como en una cola punto a punto. Entre grupos, cada uno recibe todo, como en publicar/suscribir: Natalia Herrera, la ingeniera de datos de la tienda, lee el mismo tópico `pedidos` con su grupo `analitica` para el tablero de ventas, sin que Diego cambie nada y sin quitarle mensajes a `envios`. Y como el registro se guarda, un servicio nuevo puede leer los eventos desde el principio de la retención: algo imposible en una cola que borra al confirmar.

La regla «una partición, un consumidor por grupo» tiene una consecuencia práctica: las particiones son el **techo de paralelismo** del grupo. Con tres particiones, un cuarto consumidor en `envios` se queda sin trabajo. Y cuando un consumidor entra o sale, el grupo se **rebalancea** (*rebalance*): reparte otra vez las particiones, y el nuevo dueño de cada una sigue desde el último desplazamiento **confirmado** (*committed*), no desde el último leído. En la demo, `envios-1` lee los seis eventos sin confirmar, entra `envios-2`, y `envios-1` vuelve a leer los mismos seis. Nadie perdió nada, pero hubo duplicados: es la entrega al menos una vez, que vuelve más abajo.

|  | Colas (RabbitMQ) | Registro (Kafka) |
|---|---|---|
| Al confirmar un mensaje | se borra | queda; avanza el desplazamiento del grupo |
| Releer lo de ayer | no | sí, dentro de la retención |
| Repartir trabajo | consumidores que compiten por la cola | un consumidor por partición dentro del grupo |
| Orden | por cola, si hay un solo consumidor | por partición, siempre |
| Enrutar por contenido | intercambios y enlaces | se elige el tópico; el filtro lo hace el consumidor |
| Mensaje que falla | reintento y cola de muertos en el broker | lo resuelve el consumidor (tópicos de reintento) |

Ninguno es mejor en todo. RabbitMQ brilla en enrutar tareas y en reintentar mensaje por mensaje; Kafka, en guardar un historial de eventos que muchos leen a su ritmo. En la nube hay servicios administrados de los dos estilos, como Amazon SQS y SNS, Google Cloud Pub/Sub o Azure Service Bus, y alternativas abiertas como NATS o Apache Pulsar: todos son ejemplos públicos con las mismas ideas.

## Confirmaciones, reintentos y la cola de mensajes muertos

Un broker no sabe si un consumidor terminó su trabajo hasta que el consumidor se lo dice. Ese aviso es la **confirmación** (*acknowledgement*, o *ack*): «procesé este mensaje, puedes borrarlo». Mientras no llega, el mensaje queda **sin confirmar** (*unacked*): entregado, pero no olvidado. Si el consumidor se cae o se desconecta, el broker devuelve sus mensajes sin confirmar a la cola y se los da a otro, marcados como **reentregados** (*redelivered*). Si el consumidor puede decir que no, envía un **rechazo** (*negative acknowledgement*, o *nack*), con o sin pedido de volver a encolar.

> **Imagínalo así.** Una encomienda con firma de recibido. El repartidor no la da por entregada cuando la deja en la puerta, sino cuando alguien firma. Si nadie firma, vuelve al depósito y sale otra vez al día siguiente. Y si después de tres intentos nadie la recibe, no sigue dando vueltas para siempre: va a un estante aparte, el de «no entregadas», donde alguien la revisa a mano.

Reintentar es la respuesta correcta para un fallo pasajero: el servidor de correo tardó, la base estaba ocupada. Pero hay mensajes que fallan **siempre**: un JSON mal formado, un pedido que no existe, un campo con un valor imposible. Se les dice **mensajes venenosos** (*poison messages*), y si se reencolan sin límite, el consumidor se pasa la vida reintentándolos y la cola se atasca detrás. La salida es una **cola de mensajes muertos** (*dead letter queue*, *DLQ*): después de cierto número de entregas fallidas, el mensaje se aparta a otra cola, con cabeceras que dicen de dónde vino y por qué falló, para que una persona o un proceso lo revise.

En el broker del proyecto, el ciclo completo cabe en dos métodos:

```
def rechazar(self, entrega, motivo=""):
    m, c = entrega.mensaje, self.colas[entrega.cola]
    if m.entregas >= c.max_intentos and c.cola_muertos:
        m.cabeceras["x-motivo"] = motivo
        self.colas[c.cola_muertos].listos.append(m)      # a la cola de muertos
        return c.cola_muertos
    c.listos.appendleft(m)                                # vuelve a la cola
    return c.nombre
```

*Diagrama: **La vida de un mensaje en una cola.** Un diagrama de estados de izquierda a derecha. «En cola» pasa a «Entregado, sin confirmar» con la flecha `recibir` (entregas + 1). Desde ahí salen tres flechas: `ack` en verde lleva a «Borrado»; `nack` o «el consumidor se cae» en naranja vuelve a «En cola», rotulada «reentregado = sí»; y «nack con entregas ≥ 3» lleva a «Cola de muertos», con las cabeceras `x-motivo` y `x-cola-original`. Debajo, una línea de tiempo del mensaje `e59521-creado` en la demo: intento 1 falla, intento 2 falla, intento 3 falla, a `notificaciones.muertos`. Abajo, una nota: en Kafka no hay un estado «sin confirmar» por mensaje; el consumidor confirma un desplazamiento, y los reintentos y la cola de muertos los arma el propio consumidor con tópicos aparte.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-5))

En RabbitMQ, la cola de muertos se arma con un **intercambio de mensajes muertos** (*dead letter exchange*, *DLX*), declarado como argumento de la cola, y las colas quorum cuentan las entregas de cada mensaje y aplican un **límite de entregas** (*delivery limit*). En Kafka, que no tiene estado por mensaje, el patrón es del consumidor: si un mensaje falla, lo publica en un tópico de reintento (`pedidos.reintento`), confirma y sigue; otro consumidor lee el tópico de reintento más tarde, y si vuelve a fallar, lo publica en `pedidos.muertos`. Frameworks como Spring Kafka traen ese patrón armado.

Una cola de muertos que nadie mira es un basurero. Lo mínimo es una alarma cuando recibe algo, una forma de inspeccionar cada mensaje con su motivo y una herramienta para devolverlo a la cola original una vez corregida la causa. Y conviene espaciar los reintentos: reintentar tres veces en el mismo segundo no le da tiempo al servidor de correo de volver. Los reintentos con espera exponencial están en el capítulo 22.

> **Laboratorio interactivo: Un consumidor que falla: el mensaje vuelve, se reintenta y termina en la cola de muertos**
>
> Elige qué tipo de fallo tiene el consumidor de `notificaciones` (ninguno, pasajero en el primer intento, o permanente: un mensaje venenoso) y el máximo de intentos con el deslizador. Avanza paso a paso y mira por qué estado pasa cada mensaje: en cola, sin confirmar, confirmado, reentregado o en la cola de muertos, con las cabeceras que lleva. Después marca «sin cola de muertos» y mira qué le pasa a la cola detrás del mensaje venenoso.
>
> Cuatro mensajes en la cola `notificaciones.eventos` del broker en memoria del proyecto (simulado). Cada «Paso» es una entrega: el consumidor recibe el primer mensaje, lo procesa y lo confirma (ack) o lo rechaza (nack). Mismo comportamiento que `BrokerColas.procesar`.
>
> Se usa en la página: https://aaramirez.github.io/backend/20-mensajeria.html#20-lab-2

## Al menos una vez, a lo sumo una vez y exactamente una vez

Con confirmaciones de por medio, siempre hay un momento incómodo: el consumidor hizo su trabajo, pero todavía no confirmó. Si se cae justo ahí, el broker no tiene cómo saber si el trabajo se hizo. De esa ventana salen las tres **garantías de entrega** (*delivery guarantees*), que en el fondo son tres respuestas a la pregunta «¿cuándo confirmo?».

**A lo sumo una vez** (*at-most-once*): el consumidor confirma **antes** de procesar. Si se cae después de confirmar y antes de terminar, el mensaje se pierde: nadie lo vuelve a entregar. Sirve cuando perder alguno no importa: una métrica, una posición de GPS que se reemplaza a los dos segundos.

**Al menos una vez** (*at-least-once*): el consumidor confirma **después** de procesar. Si se cae después de terminar y antes de confirmar, el mensaje vuelve y se procesa otra vez: un duplicado. Nunca se pierde nada. Es lo que usan casi todos los sistemas, y es lo que hace el broker del proyecto por defecto.

**Exactamente una vez** (*exactly-once*): cada mensaje tiene efecto una sola vez, aunque haya caídas. Entre dos sistemas que no comparten una transacción, no se puede lograr solo con el broker: es un primo del **problema de los dos generales** (*two generals' problem*), que muestra que dos partes que se comunican por un canal que puede perder mensajes nunca pueden estar seguras de haberse puesto de acuerdo. Lo que sí se logra es el **efecto** de exactamente una vez: entrega al menos una vez y un **consumidor idempotente** (*idempotent consumer*), que reconoce un mensaje que ya procesó y no repite su efecto. Kafka ofrece exactamente una vez desde 2017 **dentro de su propio mundo**, con productores idempotentes y transacciones que escriben el resultado y confirman el desplazamiento juntos; hacia afuera (una base, un correo, Pasarela Ejemplo), vuelve a ser al menos una vez más idempotencia.

*Diagrama: **Cuándo se confirma, y qué pasa si el consumidor se cae.** Tres filas, una por garantía, con la misma línea de tiempo: recibir el mensaje del pago 04, procesar (enviar el correo), confirmar, y un rayo naranja que marca la caída. Fila 1, a lo sumo una vez: confirmar va antes de procesar y el rayo cae entre los dos; resultado: el correo del pago 04 nunca sale (perdido). Fila 2, al menos una vez: confirmar va después y el rayo cae entre procesar y confirmar; el mensaje vuelve y el correo sale dos veces (duplicado). Fila 3, al menos una vez con consumidor idempotente: igual que la fila 2, pero al volver el mensaje el consumidor encuentra su identificador en la tabla de procesados y solo confirma; resultado: un correo. A la derecha de cada fila, la cuenta de `garantias.py`: perdidos, duplicados.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-6))

La conclusión práctica del capítulo es una regla de diseño: **todo consumidor de un sistema al menos una vez tiene que ser idempotente**. Para eso cada mensaje necesita un identificador único que viaje con él (el `id` del sobre, más abajo), y el consumidor necesita recordar cuáles procesó, en el mismo lugar y en la misma transacción que su efecto. Es la misma idea de la cabecera `Idempotency-Key` del capítulo 16, aplicada a mensajes, y el capítulo 21 la construye completa con SQLite: el receptor idempotente.

### Práctica (en la terminal): Tres garantías de entrega y un esquema que cambia sin romper

Vas a correr la simulación de las tres garantías con un consumidor que se cae en el cuarto de diez pagos, y después las pruebas de los esquemas. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap20_mensajeria.garantias
python -m pytest cap20_mensajeria -v -k "garantias or campo or sobre"
```

1. Compara las tres líneas de la primera salida: qué pago se perdió y cuál se duplicó.
2. Abre `cap20_mensajeria/garantias.py` y busca dónde se llama a `broker.confirmar(e)` en cada modo.
3. En `cap20_mensajeria/esquemas.py`, mira `PEDIDO_CREADO_V2` y `PEDIDO_CREADO_ROTO`.

**Qué observar:** confirmar antes pierde el pago 04; confirmar después lo duplica; y confirmar después con un consumidor que recuerda los identificadores no pierde ni duplica nada. Las pruebas seleccionadas pasan (`4 passed`): agregar el campo opcional `canal` con un valor por defecto es compatible en los dos sentidos, y renombrar `total` a `monto` rompe en los dos, porque un lector viejo ya no encuentra un campo requerido.

## El orden de los mensajes y la clave de partición

El orden importa más de lo que parece. Si `envios` recibe `pedido.cancelado` antes que `pedido.creado` del mismo pedido, puede crear un envío para un pedido que ya no existe. Si `notificaciones` recibe `pago.reembolsado` antes que `pago.aprobado`, Renata lee los correos al revés.

La garantía que dan los brokers es más chica de lo que uno quisiera: **orden dentro de una partición o de una cola, nunca entre ellas**. Y aun dentro de una cola, el orden se pierde en cuanto hay varios consumidores que compiten: si el consumidor A toma el mensaje 1 y el B el 2, el 2 puede terminar primero. Y se pierde con los reintentos: un mensaje que falla y vuelve a la cola queda detrás de otros que ya pasaron.

La salida es no pedir orden global, que es caro y casi nunca hace falta, sino **orden por entidad**: que todos los eventos de un mismo pedido vayan en orden, aunque los de pedidos distintos se mezclen. En Kafka eso se consigue con la **clave de partición** (*partition key*): con `pedidoId` como clave, el particionador por defecto del cliente Java de Kafka calcula `murmur2(clave) % particiones` (otros clientes usan otro *hash*, pero la idea es la misma), y todos los eventos del pedido 59521 caen en la partición 1, donde un solo consumidor del grupo los lee en el orden en que se escribieron. La misma clave que usa [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html) para su tablero, por la misma razón. En RabbitMQ, la opción equivalente es una cola con un **consumidor activo único** (*single active consumer*), o repartir los pedidos en varias colas según su número.

Elegir la clave es una decisión de diseño con dos riesgos. Si es demasiado gruesa (por ejemplo, la ciudad), una partición recibe casi todo y se vuelve una **partición caliente** (*hot partition*): si una ciudad concentra buena parte de los pedidos, el consumidor de su partición no da abasto mientras los otros esperan. Si es demasiado fina, puede romper el orden que se necesitaba: con el `pagoId` como clave, un pago rechazado y el segundo intento, ya aprobado, del mismo pedido son pagos distintos: pueden caer en particiones distintas y leerse en otro orden. Y cambiar el número de particiones cambia el resultado del módulo: las claves se reparten de otra manera y, durante el cambio, el orden por clave se rompe.

## Esquemas de mensajes y su evolución

Un mensaje es un contrato entre servicios que no se conocen y que se despliegan en días distintos. Si `pedidos` cambia la forma de `pedido.creado` y `notificaciones` sigue leyendo la vieja, el fallo no aparece al desplegar: aparece en la cola de muertos, horas después.

El primer acuerdo es el **sobre** (*envelope*): unos pocos campos fijos que todo mensaje lleva, y adentro los datos. El del proyecto sigue la idea de **CloudEvents**, la especificación de la CNCF que estandariza esos campos:

```
{"id": "e59521-creado", "tipo": "pedido.creado", "version": 2, "fuente": "pedidos",
 "ocurridoEn": "2026-10-14T19:32:05-05:00",
 "datos": {"pedidoId": 59521, "clienteId": 1042, "total": {"monto": "173.70", "moneda": "USD"}, "canal": "web"}}
```

El `id` es lo que usa el consumidor idempotente, el `tipo` es lo que enruta, la `version` dice qué forma tienen los datos, y la hora va en ISO 8601 con zona, como en la API. El JSON va en `camelCase` y el dinero en texto decimal, igual que en los lineamientos del capítulo 14: los mensajes también son una API.

El segundo acuerdo es cómo cambian los datos sin romper. Hay dos direcciones, y los **registros de esquemas** (*schema registry*), como el de Confluent para Kafka o el de AWS Glue, las nombran así:

- **Compatible hacia atrás** (*backward compatible*): un consumidor con el esquema **nuevo** puede leer mensajes escritos con el **viejo**. Permite actualizar primero a los consumidores.
- **Compatible hacia adelante** (*forward compatible*): un consumidor con el esquema **viejo** puede leer mensajes escritos con el **nuevo**. Permite actualizar primero al productor.
- **Compatibilidad completa** (*full*): las dos a la vez.

Las reglas que salen de ahí son pocas. Agregar un campo **opcional y con valor por defecto** es compatible en los dos sentidos: es lo que hace la versión 2 de `pedido.creado` con `canal`, que vale `"web"` si no viene. Quitar un campo requerido o renombrarlo rompe: para un lector viejo, `total` simplemente desapareció. Cambiar el tipo de un campo rompe. Y del lado del consumidor, conviene ser un **lector tolerante** (*tolerant reader*, el nombre que le dio Martin Fowler): tomar los campos que conoce, ignorar los que no conoce y no fallar por un campo nuevo.

Los formatos con esquema hacen cumplir estas reglas con herramientas. **Avro**, muy usado con Kafka, guarda el esquema en el registro y el mensaje solo lleva su número. **Protocol Buffers**, el del capítulo 19, tiene sus etiquetas numeradas que no se reutilizan. **JSON Schema** describe JSON. Y para documentar qué mensajes publica cada servicio existe **AsyncAPI**, que hace con los mensajes lo que OpenAPI hace con las rutas HTTP.

> **En la práctica.** **Lo que se vigila en un sistema con mensajes.** Cuando la tienda empezó a usar mensajes, el tablero de operación de Diego cambió. Ya no basta con mirar si los servicios responden: hay que mirar la **profundidad** de cada cola (cuántos mensajes esperan) y, en Kafka, el **atraso** (*consumer lag*) de cada grupo, cuántos mensajes le faltan por confirmar en cada partición. Una cola que crece sin parar es un consumidor caído o lento, aunque nadie vea un error. La cola de muertos tiene una alarma propia: cualquier mensaje que llega ahí es un caso que alguien tiene que mirar. La retención de Kafka se fija pensando en el peor fin de semana: si un consumidor puede estar caído tres días, la retención tiene que ser mayor. Y cada mensaje lleva su `id` y, en las cabeceras, el `traceId` de la petición que lo originó, para que una búsqueda en el registro muestre el recorrido completo de un pedido entre servicios. Cómo se arma esa observabilidad en producción está en [DevOps](https://aaramirez.github.io/devops/temario.html).

## Lo que te llevas

**Comunicación asíncrona con entrega al menos una vez y consumidores idempotentes.** Una llamada acopla en el tiempo: si el servidor de correo se cae, el pedido falla. Un mensaje dejado en un broker desacopla: el productor sigue y el consumidor lee cuando puede. Las colas punto a punto reparten trabajo entre consumidores que compiten, y publicar/suscribir le da a cada servicio su copia; RabbitMQ las arma con intercambios, colas y enlaces, y Kafka con un registro particionado que no borra al leer y grupos de consumidores que se reparten las particiones. Las confirmaciones deciden la garantía: confirmar antes pierde, confirmar después duplica, y el efecto de exactamente una vez sale de entregar al menos una vez a un consumidor idempotente. Los mensajes venenosos van a la cola de muertos después de unos pocos intentos. El orden solo existe dentro de una partición, y la clave `pedidoId` lo da por pedido. Y los mensajes son un contrato: un sobre con `id`, tipo y versión, y cambios compatibles hacia atrás y hacia adelante. En el capítulo siguiente, esos mensajes coordinan un pedido completo entre servicios.

## Pruébate

### Pruébate

- **¿Qué es el acoplamiento temporal y por qué la mensajería lo elimina?**
  Respuesta: Es que dos servicios tengan que estar vivos y rápidos al mismo tiempo para que una operación funcione. Con un mensaje, el productor lo deja en el broker y sigue; el consumidor lo procesa cuando puede, aunque en ese momento esté caído.
- **¿En qué se diferencian una cola punto a punto y publicar/suscribir?**
  Respuesta: En la cola punto a punto, cada mensaje lo procesa un solo consumidor, y varios consumidores se reparten el trabajo. En publicar/suscribir, cada suscriptor recibe su propia copia de cada mensaje.
- **En la tienda, ¿por qué `pago.aprobado` llega a `notificaciones.eventos` y no a `inventario.pedidos`?**
  Respuesta: Porque el intercambio `tienda` es de tipo topic: la cola de inventario está enlazada con `pedido.*`, que solo acepta claves que empiezan con `pedido.`, y la de notificaciones con `#`, que acepta todas.
- **¿Por qué un cuarto consumidor en un grupo que lee un tópico de tres particiones se queda sin trabajo?**
  Respuesta: Porque dentro de un grupo cada partición la lee un solo consumidor. Con tres particiones, tres consumidores ya las tienen todas; las particiones son el techo de paralelismo del grupo.
- **¿Qué garantía da confirmar después de procesar, y qué tiene que hacer el consumidor para que eso no duplique efectos?**
  Respuesta: Al menos una vez: si se cae entre procesar y confirmar, el mensaje vuelve y se procesa otra vez. El consumidor tiene que ser idempotente: guardar el identificador de cada mensaje procesado, en la misma transacción que su efecto, y no repetirlo.
- **¿Por qué agregar el campo `canal` con valor por defecto no rompe a nadie, y renombrar `total` sí?**
  Respuesta: Un lector nuevo rellena `canal` con el defecto si un mensaje viejo no lo trae, y un lector viejo ignora el campo que no conoce. Al renombrar `total`, los lectores viejos buscan un campo requerido que ya no viene y fallan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el *prefetch* (`basic.qos`) de RabbitMQ y por qué un valor muy alto reparte mal el trabajo entre consumidores?
   Pista: busca «RabbitMQ consumer prefetch».
2. ¿Cómo replica Kafka cada partición entre brokers, y qué significan el líder, las réplicas sincronizadas (ISR) y `acks=all`?
   Pista: busca «Kafka replication ISR acks».
3. ¿Qué es la compactación de registro (*log compaction*) de Kafka y para qué sirve un tópico compactado?
   Pista: busca «Kafka log compaction».
4. ¿Qué es KRaft y por qué Kafka dejó de necesitar ZooKeeper?
   Pista: busca «Kafka KRaft ZooKeeper removal».
5. ¿En qué se diferencian las colas FIFO de Amazon SQS de las estándar, y qué es su identificador de grupo de mensajes?
   Pista: busca «SQS FIFO message group ID».

## Para saber más

### Para saber más

- [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts) · la explicación oficial de RabbitMQ sobre intercambios, colas, enlaces y confirmaciones, en inglés
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) · la documentación de RabbitMQ sobre las colas de mensajes muertos y sus cabeceras, en inglés
- [Apache Kafka documentation](https://kafka.apache.org/documentation/) · la documentación oficial: tópicos, particiones, grupos de consumidores y semántica de entrega, en inglés
- [Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) · los modos de compatibilidad hacia atrás, hacia adelante y completa de un registro de esquemas, en inglés
- [CloudEvents](https://cloudevents.io/) · la especificación de la CNCF para el sobre de los eventos, en inglés
