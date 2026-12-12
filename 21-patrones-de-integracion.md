---
titulo: "Patrones de integración empresarial"
curso: "Backend y APIs"
posicion: "Capítulo 21 de 25"
url: https://aaramirez.github.io/backend/21-patrones-de-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de integración empresarial

*Con mensajes entre servicios aparecen problemas que se repiten en todas las empresas: a qué cola mandar cada mensaje, cómo traducir el formato de otro sistema, cómo juntar respuestas sueltas, cómo completar un pedido que toca tres bases de datos sin un COMMIT común y cómo guardar y publicar sin perder ni duplicar. Este capítulo usa el catálogo de Hohpe y Woolf para nombrarlos y construye con el pedido 60234 de Renata una saga orquestada y otra coreografiada con sus compensaciones, un outbox transaccional en SQLite y un receptor idempotente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/21-patrones-de-integracion.html.

## El catálogo EIP: un lenguaje para dibujar integraciones

En el capítulo anterior, los servicios de Tienda Ejemplo empezaron a dejarse mensajes. Al poco tiempo, las reuniones de Diego Paz con el equipo se llenaron de frases como «el mensaje del pago se va a una cola u otra según el método», «hay que convertir lo que manda Pasarela Ejemplo a nuestro formato» o «inventario responde línea por línea y alguien tiene que juntar las respuestas». Cada uno dibujaba esas ideas en la pizarra a su manera, con cajas y flechas distintas, y la mitad de la reunión se iba en entender el dibujo del otro.

> **Imagínalo así.** Los electricistas no dibujan una instalación con palabras: usan un plano con símbolos que todos conocen (un círculo con una cruz es un foco, dos rayitas paralelas son un enchufe). Cualquier electricista lee el plano de otro sin preguntar. Los patrones de integración son ese plano para los sistemas que se pasan mensajes: un nombre y un símbolo para cada pieza que aparece una y otra vez.

Ese plano existe desde 2003. Gregor Hohpe y Bobby Woolf publicaron *Enterprise Integration Patterns*, un catálogo de 65 **patrones de integración empresarial** (*enterprise integration patterns*, EIP) con su nombre, el problema que resuelven, cómo funcionan y un ícono para dibujarlos. Muchos ya aparecieron en el curso sin su nombre de catálogo: el **canal punto a punto** (*point-to-point channel*) y el **canal de publicar/suscribir** (*publish-subscribe channel*) son las dos formas de repartir del capítulo 20; el **canal de mensajes muertos** (*dead letter channel*) es la cola de muertos; la **entrega garantizada** (*guaranteed delivery*) es el mensaje que el broker guarda hasta que alguien lo confirma.

El catálogo se escribió antes de que existieran Kafka o los microservicios, y sigue vigente porque describe problemas, no productos. Hay herramientas que lo implementan casi al pie de la letra: **Apache Camel**, cuyo lenguaje de rutas usa los nombres del libro (`choice()` para el enrutador, `aggregate()` para el agregador), y **Spring Integration** en Java; en la nube, servicios como Amazon EventBridge o Azure Logic Apps arman enrutadores y traductores sin código. Todos son ejemplos públicos; el vocabulario es el mismo.

*Diagrama: **El flujo de un pago de la tienda dibujado con patrones EIP.** De izquierda a derecha: `pedidos` deja un mensaje de pago en un canal (un tubo); un enrutador basado en contenido (un rombo con tres salidas) lo envía a `pagos.tarjeta`, `pagos.transferencia` o `pagos.billetera` según el campo `metodo`, y lo que no reconoce, a `pagos.invalidos` (el canal de mensajes inválidos, en naranja). Desde `pagos.tarjeta`, el servicio `pagos` llama a Pasarela Ejemplo, y su respuesta pasa por un traductor (un rectángulo con dos formatos: `{"status": "APPROVED", "amount_cents": 9080}` entra, `{"estado": "aprobado", "monto": {"monto": "90.80"}}` sale). Abajo, en otra fila, inventario responde línea por línea al agregador (un embudo), que espera las dos líneas del pedido 60234 y publica una sola respuesta. Cada símbolo lleva debajo su nombre en el catálogo.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-1))

## Canal, enrutador basado en contenido, traductor y agregador

Cuatro patrones alcanzan para la mayoría de las integraciones de la tienda. El proyecto los tiene en `eip.py`, sobre el broker en memoria del capítulo 20.

Un **canal** (*message channel*) es el tubo por el que viaja un mensaje: una cola o un tópico con nombre. La decisión importante no es técnica sino de diseño: **un canal por tipo de mensaje**, con un nombre que diga qué lleva (`pagos.tarjeta`, `notificaciones.eventos`). Mezclar tipos en un canal obliga a cada consumidor a mirar todo para encontrar lo suyo.

Un **enrutador basado en contenido** (*content-based router*) mira un campo del mensaje y decide a qué canal mandarlo. En la tienda, los pagos con tarjeta, transferencia y billetera los procesan consumidores distintos, porque cada medio habla con un sistema distinto:

```
CANALES_DE_PAGO = {"tarjeta": "pagos.tarjeta", "transferencia": "pagos.transferencia",
                   "billetera": "pagos.billetera"}

def enrutar_pago(broker, mensaje):
    canal = CANALES_DE_PAGO.get(mensaje.get("metodo"), "pagos.invalidos")
    broker.publicar("", canal, mensaje)
    return canal
```

La última opción importa tanto como las otras: lo que el enrutador no reconoce (un pago con `cheque`, un campo vacío) no se descarta en silencio ni se manda a cualquier lado, sino al **canal de mensajes inválidos** (*invalid message channel*), donde alguien lo revisa. En RabbitMQ, un intercambio `direct` con un enlace por método hace este trabajo sin código; el patrón existe igual.

Un **traductor** (*message translator*) convierte un mensaje del formato de un sistema al de otro. Pasarela Ejemplo, la pasarela de pagos ficticia de la tienda, responde a su manera: nombres en `snake_case`, montos en centavos y estados en inglés. La tienda no deja que ese formato se filtre hacia adentro:

```
def traducir_respuesta_pasarela(r):
    centavos = Decimal(r["amount_cents"])
    return {"referenciaPasarela": r["txn_id"], "pedidoId": int(r["merchant_reference"]),
            "estado": {"APPROVED": "aprobado", "DECLINED": "rechazado"}[r["status"]],
            "monto": {"monto": str((centavos / 100).quantize(Decimal("0.01"))), "moneda": r["currency"]}}
```

Con 9080 centavos sale `{"monto": "90.80", "moneda": "USD"}`, el dinero de los lineamientos, en texto decimal. Si mañana la tienda agrega otra pasarela, se escribe otro traductor y el resto de los servicios no se entera. Cuando muchos sistemas se traducen a un mismo formato interno, ese formato tiene nombre en el catálogo: **modelo de datos canónico** (*canonical data model*). Y la idea, vista desde el diseño del dominio, es la **capa anticorrupción** (*anti-corruption layer*) del DDD estratégico del capítulo 5.

Un **agregador** (*aggregator*) junta varios mensajes relacionados y publica uno solo cuando el conjunto está completo. Para reservar el pedido 60234, inventario revisa cada línea por separado (puede que cada producto esté en una bodega distinta) y responde una por línea. Alguien tiene que juntar esas respuestas y decir «el pedido está reservado» o «falta stock». El agregador necesita tres decisiones: con qué **identificador de correlación** (*correlation identifier*) sabe que dos mensajes son del mismo conjunto (aquí, el `pedidoId`), cuándo el conjunto está **completo** (cuando llegaron las dos líneas, o cuando pasó cierto tiempo) y qué hace con los **duplicados** y los **tardíos**. En el proyecto, una respuesta repetida de la línea 1 pisa a la anterior en lugar de contar dos veces, y una que llega después de cerrar el conjunto se ignora. Son las mismas preguntas del capítulo anterior: en un sistema al menos una vez, todo lo que recibe mensajes tiene que tolerar repetidos.

### Práctica (en la terminal): Un enrutador, un traductor y un agregador con el pedido 60234

Vas a correr los tres patrones sobre el pedido nuevo de Renata, el 60234 (una cafetera y una olla, 90,80 USD). Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado; este capítulo no necesita bibliotecas extra. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.eip
```

1. En el enrutador, mira a qué canal va el pago con `cheque`.
2. En el traductor, compara campo por campo la respuesta de Pasarela Ejemplo con la versión de la tienda.
3. En el agregador, cuenta cuántas respuestas llegan y cuándo aparece el resultado.

**Qué observar:** el pago con `cheque` termina en `pagos.invalidos`, no se pierde. El traductor convierte `amount_cents: 9080` en `{"monto": "90.80", "moneda": "USD"}` y `APPROVED` en `aprobado`. El agregador recibe tres mensajes, dos de ellos repetidos de la línea 1, y solo publica al llegar la línea 2: `{'pedidoId': 60234, 'reservado': True, 'lineas': {1: True, 2: True}}`. El repetido no cuenta como una línea más.

## Transacciones que cruzan servicios: por qué no hay un `COMMIT` global

Cuando todo vivía en el monolito, crear un pedido era una transacción: reservar el stock, registrar el cobro y programar el envío, todo entre un `BEGIN` y un `COMMIT`. Si algo fallaba, un `ROLLBACK` deshacía todo, y nadie veía nunca un pedido a medias. Esa es la promesa de las transacciones **ACID** (*atomicity, consistency, isolation, durability*: atomicidad, consistencia, aislamiento y durabilidad), cuya teoría está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

Al partir la tienda en servicios, esa promesa se rompe por una regla del capítulo 6: **cada servicio es dueño de sus datos**. `inventario` tiene su base, `pagos` la suya y `envios` la suya, y nadie escribe en la base de otro. Reservar, cobrar y programar el envío son ahora tres transacciones en tres bases, y no hay un `COMMIT` que abarque las tres. Si el cobro sale bien y la creación del envío falla, el cobro ya está confirmado en la base de `pagos`. Además, el cobro de verdad lo hace Pasarela Ejemplo, un sistema de otra empresa, que no participa de ninguna transacción de la tienda.

Existe un protocolo para coordinar varias bases en una sola transacción: el **compromiso en dos fases** (*two-phase commit*, 2PC), que el estándar **XA** define para bases de datos y brokers. Un coordinador pregunta a todos «¿pueden confirmar?» (fase de preparación), y solo si todos dicen que sí les ordena confirmar (fase de compromiso). Funciona, y se usa dentro de algunas bases distribuidas, pero entre servicios casi nadie lo usa, por tres razones: mientras el coordinador decide, cada participante tiene sus filas **bloqueadas**, y si el coordinador se cae en el medio, quedan bloqueadas hasta que vuelva; todos tienen que estar vivos a la vez, que es justo el acoplamiento temporal que la mensajería quería quitar; y la mayoría de los participantes reales (una API HTTP, Pasarela Ejemplo, un broker como Kafka hacia afuera) no hablan XA.

*Diagrama: **Tres bases y ningún COMMIT común.** A la izquierda, el monolito: una sola base con tres tablas (stock, cobros, envíos) dentro de un recuadro `BEGIN … COMMIT`; si la tercera escritura falla, `ROLLBACK` deshace las tres. A la derecha, los servicios: tres bases separadas (`inventario`, `pagos`, `envios`), cada una con su propio `COMMIT` ya hecho, y la tercera con una cruz naranja. Entre ellas, un coordinador 2PC tachado, con tres notas: «bloquea filas mientras decide», «si se cae, todos esperan», «Pasarela Ejemplo no habla XA». Abajo, la salida que propone el capítulo: una saga, una secuencia de transacciones locales con una compensación para cada una.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-2))

La salida que usan los sistemas distribuidos acepta lo que 2PC intentaba evitar: durante un rato, el sistema está **a medias**. El stock ya se reservó y el cobro todavía no; o el cobro ya salió y el envío falló. Lo que se garantiza no es que nadie vea el estado intermedio, sino que el sistema **siempre termina** en un estado coherente: o todo hecho, o todo deshecho. A eso se le llama **consistencia eventual** (*eventual consistency*), y el patrón que la organiza es la saga.

## Saga orquestada y saga coreografiada

La palabra viene de un artículo de 1987. Hector García-Molina y Kenneth Salem, en Princeton, buscaban cómo manejar **transacciones de larga duración** (*long-lived transactions*) en una base de datos sin bloquearla horas: propusieron partir la transacción en una secuencia de transacciones cortas, T1, T2… Tn, cada una con una **transacción compensatoria** C1, C2… que deshace su efecto. La garantía de una **saga** (*saga*) es que se ejecuta T1… Tn completa o, si falla en el paso j, se ejecutan las compensaciones de los pasos ya hechos en orden inverso. Treinta años después, la misma idea resolvió el problema de las transacciones entre microservicios.

La saga del pedido 60234 tiene tres pasos, cada uno en su servicio y con su compensación:

| Paso | Servicio | Acción | Compensación |
|---|---|---|---|
| 1 | `inventario` | reservar la cafetera y la olla | liberar la reserva |
| 2 | `pagos` | cobrar 90,80 USD con Pasarela Ejemplo | reembolsar |
| 3 | `envios` | crear el envío a Quito | cancelar el envío |

Hay dos maneras de coordinarla. En la **saga orquestada** (*orchestrated saga*), un **orquestador** (*orchestrator*) sabe la receta completa: llama al paso 1, espera, llama al paso 2, espera, y así. Si un paso falla, el orquestador ejecuta las compensaciones de los pasos que ya se hicieron, en orden inverso. En el catálogo EIP, ese papel se llama **gestor de procesos** (*process manager*). En la tienda, el orquestador vive dentro de `pedidos`:

```
pasos = [("inventario.reservar", t.inventario.reservar, "inventario.liberar", t.inventario.liberar),
         ("pagos.cobrar", t.pagos.cobrar, "pagos.reembolsar", t.pagos.reembolsar),
         ("envios.crear", t.envios.crear, "envios.cancelar", t.envios.cancelar)]
hechos = []
for nombre, accion, nombre_comp, compensar in pasos:
    try:
        accion(pedido)
    except PasoFallido:
        for _, comp in reversed(hechos):
            comp(pedido)
        pedido.estado = "cancelado"
        return
    hechos.append((nombre_comp, compensar))
```

*Diagrama: **La saga orquestada del pedido 60234, cuando falla el envío.** Cinco participantes arriba: el orquestador (dentro de `pedidos`), `inventario`, `pagos`, Pasarela Ejemplo y `envios`. El tiempo corre hacia abajo. ① El orquestador pide `reservar` a inventario: ok, stock de la olla de 3 a 2. ② Pide `cobrar` a pagos, que cobra en Pasarela Ejemplo: aprobado; el pedido pasa a `pagado`. ③ Pide `crear` a envios: falla, «envios no responde» (cruz naranja). Desde aquí las flechas son naranjas y van hacia la izquierda: ④ `reembolsar` a pagos, que reembolsa en Pasarela Ejemplo (el pago queda `reembolsado`); ⑤ `liberar` a inventario (el stock vuelve a 3). ⑥ El pedido queda `cancelado`. A la derecha, la barra con la regla: las compensaciones van en orden inverso y solo para los pasos que se hicieron.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-3))

En la **saga coreografiada** (*choreographed saga*) no hay director: cada servicio escucha eventos y publica los suyos, y la saga avanza sola, como una coreografía en la que cada bailarín sabe qué hacer cuando ve el paso del otro. `pedidos` publica `pedido.creado`; `inventario` lo escucha, reserva y publica `inventario.reservado`; `pagos` lo escucha, cobra y publica `pago.aprobado`; `envios` lo escucha, crea el envío y publica `envio.creado`; `pedidos` lo escucha y marca el pedido. Si `envios` falla, publica `envio.fallido`, y cada servicio que hizo algo lo escucha y compensa lo suyo: `pagos` reembolsa e `inventario` libera.

*Diagrama: **La saga coreografiada: nadie manda, todos escuchan.** En el centro, el intercambio `tienda` del broker. Alrededor, los cuatro servicios con sus colores. Las flechas verdes muestran el camino feliz, numerado: ① `pedidos` publica `pedido.creado`; ② `inventario` publica `inventario.reservado`; ③ `pagos` publica `pago.aprobado`; ④ `envios` publica `envio.creado`; ⑤ `pedidos` marca el pedido. Las flechas naranjas, punteadas, muestran las compensaciones: `inventario.sin-stock` lleva a `pedidos` a cancelar; `pago.rechazado` lleva a `inventario` a liberar; `envio.fallido` lleva a `pagos` a reembolsar y a `inventario` a liberar. A un costado, la lista de suscripciones de cada servicio, la misma de `saga.py`.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-4))

Los dos estilos llegan al mismo estado final. Las pruebas del proyecto lo comprueban para las cuatro situaciones posibles: sin falla, sin stock, tarjeta rechazada y envíos caído. Lo que cambia es dónde vive la receta y qué se gana o se pierde:

|  | Orquestada | Coreografiada |
|---|---|---|
| Dónde está la receta | en un solo lugar, el orquestador | repartida entre los servicios |
| Ver en qué paso va un pedido | se pregunta al orquestador | hay que reconstruirlo desde los eventos |
| Agregar un paso | se cambia el orquestador | se suscribe un servicio nuevo, sin tocar a los demás |
| Riesgo | el orquestador concentra lógica y puede volverse un monolito | ciclos de eventos difíciles de seguir, y nadie ve el todo |
| Conviene | sagas largas, con muchas reglas y que alguien tiene que poder auditar | sagas cortas, de dos o tres pasos, entre servicios muy independientes |

Para sagas largas, muchos equipos no escriben el orquestador a mano, porque tiene que sobrevivir a sus propias caídas: guardar en una base en qué paso va cada saga y retomarla al reiniciar. Para eso existen motores de **flujos de trabajo durables** (*durable workflows*), como Temporal, Camunda o AWS Step Functions, que guardan el estado de cada paso y reintentan solos. Son ejemplos públicos; la saga que dibujan es la misma de la tabla.

## Compensaciones: deshacer con otra acción

Una compensación no es un `ROLLBACK`. El `ROLLBACK` de una base hace como si la transacción nunca hubiera existido; una compensación es **otra acción**, de negocio, que deja el sistema en un estado equivalente al de antes, pero con la historia a la vista.

> **Imagínalo así.** Si en una tienda física te cobran de más, la cajera no puede «des-cobrarte»: el cobro ya está en el sistema del banco y en tu estado de cuenta. Lo que hace es una devolución, que aparece como otra línea. Al final quedas con la misma plata, pero las dos líneas existen. Así son las compensaciones: no se borra el pasado, se agrega un hecho que lo contrarresta.

Por eso, en la tienda, la compensación de cobrar no borra el pago: lo **reembolsa**, y el pago queda en estado `reembolsado`, uno de los estados que la tienda ya tenía. Renata ve en su tarjeta el cobro y la devolución, y la tienda conserva el registro de los dos para la contabilidad. Las compensaciones tienen cuatro reglas que salen de esa idea:

- **Van en orden inverso** y solo para los pasos que se hicieron. Si falló el cobro, se libera el inventario y no se reembolsa nada, porque no hubo cobro: el pago queda `rechazado`.
- **No pueden fallar para siempre.** Una compensación que falla se reintenta hasta que funcione; si no hay forma, termina en manos de una persona. Una saga que no puede compensar deja el sistema a medias, que es justo lo que quería evitar.
- **Tienen que ser idempotentes**, porque se reintentan. En el proyecto, `liberar` dos veces no suma stock de más: la segunda vez ya no hay reserva que liberar. Y `reembolsar` solo reembolsa un pago `aprobado`, así que repetirlo no devuelve el dinero dos veces.
- **Algunas acciones no se pueden compensar.** Un correo enviado no se «des-envía»; un paquete que ya salió del depósito no vuelve con una llamada. Por eso esos pasos van **al final** de la saga, cuando ya no puede fallar nada que obligue a deshacerlos. Chris Richardson, que popularizó las sagas para microservicios, llama **paso pivote** (*pivot transaction*) al punto de no retorno: antes de él, todo se compensa; después, todo se reintenta hasta que funcione.

Hay un costo que la saga no resuelve sola: la falta de **aislamiento**. Mientras la saga del pedido 60234 está a medias, otro proceso puede ver el stock ya reservado de un pedido que va a terminar cancelado, o leer un pago aprobado que en un segundo será reembolsado. La defensa habitual es un **bloqueo semántico** (*semantic lock*): el pedido queda en un estado que dice «en proceso» (en la tienda, `creado` hasta que la saga termina) y las demás operaciones lo respetan; por ejemplo, no se permite cancelarlo a mano mientras su saga corre.

### Práctica (en la terminal): La saga del pedido 60234 con cada paso que puede fallar

Vas a correr la saga en sus dos estilos, sin falla y con cada uno de los tres pasos fallando, y comparar la bitácora y el estado final. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.saga
python -m pytest cap21_patrones_de_integracion -v -k "saga or orquestada or compensaciones or liberar"
```

1. En el caso «Falla: envios», lee la bitácora orquestada de izquierda a derecha: qué pasos se hicieron y en qué orden se compensaron.
2. Compara el «estado final» de la orquestada y la coreografiada en cada uno de los cuatro casos.
3. En la coreografiada, mira en qué orden aparecen las dos compensaciones del caso «envios».

**Qué observar:** con el envío caído, la orquestada reembolsa y luego libera, en orden inverso, y el pedido termina `cancelado`, con el pago `reembolsado` y el stock de vuelta en 12 y 3. Los dos estilos llegan al mismo estado final en los cuatro casos; las pruebas seleccionadas lo comprueban (`6 passed`). En la coreografiada, el orden entre las dos compensaciones lo decide el orden en que cada servicio atiende su cola, no un director: por eso cada compensación tiene que funcionar sola, sin suponer que la otra ya ocurrió.

> **Laboratorio interactivo: Una saga de pedido (reservar inventario, cobrar, enviar) con compensaciones cuando un paso falla**
>
> Elige el estilo (orquestada o coreografiada) y qué paso falla (ninguno, inventario sin stock, tarjeta rechazada o envíos caído). Avanza paso a paso y mira las flechas entre los servicios, el estado del pedido, del pago, del envío y del stock en cada momento. Después marca «la compensación falla una vez» y mira cómo se reintenta, y «sin compensaciones» para ver en qué estado a medias queda la tienda. Las cifras son las de `saga.py`.
>
> La saga del pedido 60234 de Renata: una «Cafetera modelo A» (`SKU-00040`) y una «Olla modelo E» (`SKU-00061`), 90,80 USD. El stock inicial (12 y 3) es inventado para la simulación. Mismos pasos y mismo estado final que `saga.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-lab-1

## Outbox transaccional: guardar y publicar sin perder mensajes

Hay un problema escondido en todo lo anterior. Cuando `pedidos` crea el pedido 60234, tiene que hacer dos cosas: guardarlo en su base y publicar `pedido.creado` en el broker. Son dos sistemas, y otra vez no hay un `COMMIT` que abarque los dos. Es el problema de la **doble escritura** (*dual write*), y falla de dos maneras según el orden:

- **Guardar y después publicar.** Si el proceso se cae después del `COMMIT` y antes de publicar, el pedido existe pero nadie se entera: inventario no reserva, pagos no cobra, Renata espera un correo que no llega.
- **Publicar y después guardar.** Si se cae después de publicar y antes del `COMMIT`, el evento salió pero el pedido no existe: inventario reserva stock y pagos intenta cobrar un pedido fantasma.

Ningún orden es seguro, y un `try`/`except` no ayuda, porque una caída del proceso no pasa por ningún `except`. La salida es el **outbox transaccional** (*transactional outbox*): el evento no se publica directamente, sino que se **escribe en una tabla** `outbox` de la misma base, dentro de la misma transacción que el pedido. Como es una sola base, ahora sí hay un `COMMIT` que abarca las dos cosas: o quedan el pedido y su evento, o ninguno.

```
conn.execute("BEGIN")
conn.execute("INSERT INTO pedidos VALUES (?, ?, 'creado', ?)", (60234, 1042, "90.80"))
conn.execute("INSERT INTO outbox (mensaje_id, tipo, cuerpo, creado_en) VALUES (?, ?, ?, ?)",
             ("pedido-60234-creado", "pedido.creado", json.dumps(evento), ahora))
conn.execute("COMMIT")
```

Después, un proceso aparte, el **relevo** (*message relay*), lee las filas del outbox que no se publicaron, las publica en el broker en orden y las marca como publicadas. Si el relevo se cae después de publicar y antes de marcar, al reiniciar vuelve a publicar esa fila: un **duplicado**. El outbox cambia «a veces se pierde» por «a veces se repite», que es exactamente la entrega al menos una vez del capítulo 20, y por eso viene siempre acompañado del receptor idempotente de la sección siguiente.

*Diagrama: **El outbox transaccional, de punta a punta.** Arriba, en gris, los dos caminos que fallan sin outbox, cada uno con un rayo naranja entre sus dos escrituras: «guardar y publicar» deja un pedido sin evento; «publicar y guardar» deja un evento sin pedido. Abajo, el camino con outbox, con cuatro participantes: `pedidos`, su base SQLite (con las tablas `pedidos` y `outbox` dentro de un mismo recuadro `BEGIN … COMMIT`), el relevo y el broker. ① `pedidos` inserta el pedido 60234 y su evento en la misma transacción. ② `COMMIT`: los dos o ninguno. ③ El relevo lee `SELECT … WHERE publicado_en IS NULL ORDER BY id`. ④ Publica `pedido.creado` en el broker. ⑤ Marca la fila con `publicado_en`. Un rayo entre ④ y ⑤ lleva a una nota: al reiniciar, publica otra vez; duplicado, nunca perdido. Abajo, una alternativa al relevo que consulta la tabla: un conector de CDC que lee el registro de la base.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-5))

El relevo tiene dos formas. La más simple es el **publicador por consulta periódica** (*polling publisher*): cada segundo, un `SELECT` de lo pendiente, como en el proyecto. La otra es leer el **registro de cambios** de la base con **CDC** (*Change Data Capture*, captura de cambios de datos): cada `INSERT` en `outbox` aparece en el registro de transacciones, y un conector lo publica sin consultar la tabla. Debezium, el conector que Natalia usa en [Ingeniería de datos, cap. 2 «Fuentes e ingesta»](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html) para llevar las tablas al lago, trae un enrutador de eventos de outbox pensado para esto. En los dos casos, la tabla se limpia de tanto en tanto, borrando lo ya publicado.

> **Laboratorio interactivo: Guardar y publicar sin outbox y con outbox: corta el proceso entre los dos pasos**
>
> Elige la estrategia (guardar y luego publicar, publicar y luego guardar, o con outbox) y en qué punto se cae el proceso. Mira qué queda en la base de pedidos, en la tabla outbox y en el broker, y qué recibe `notificaciones`. Con outbox, corta también el relevo entre publicar y marcar, reinícialo, y activa o desactiva el receptor idempotente para ver si Renata recibe uno o dos correos. Las cifras son las de `outbox.py` y `receptor.py`.
>
> `pedidos` crea el pedido 60234 (90,80 USD) y tiene que publicar `pedido.creado` para que `notificaciones` le mande a Renata el correo «Recibimos tu pedido». Simulación de `outbox.py` y `receptor.py`: la base de pedidos es SQLite y el broker, el del capítulo 20.
>
> Se usa en la página: https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-lab-2

## Receptor idempotente

El último patrón cierra el círculo. En un sistema que entrega al menos una vez (el broker que reentrega, el relevo del outbox que repite, el grupo de Kafka que se rebalancea), todo consumidor recibe tarde o temprano un mensaje dos veces. Un **receptor idempotente** (*idempotent receiver*) es el que, al procesar dos veces el mismo mensaje, deja el mismo resultado que al procesarlo una.

Hay dos maneras de lograrlo. La primera es que la operación ya sea **idempotente por naturaleza**: «marcar el pedido 60234 como pagado» da lo mismo una vez que cinco; un `INSERT … ON CONFLICT DO NOTHING` por clave primaria también. Cuando se puede, es lo mejor, porque no necesita nada extra. La segunda, para operaciones que no lo son (enviar un correo, sumar puntos, descontar stock), es **recordar** qué mensajes se procesaron. En el proyecto, `notificaciones` tiene una tabla con el identificador de cada mensaje procesado, y la escribe en la **misma transacción** que su efecto:

```
conn.execute("BEGIN")
nuevo = conn.execute("INSERT OR IGNORE INTO mensajes_procesados VALUES (?, ?)",
                     (mensaje["id"], ahora)).rowcount == 1
if nuevo:
    conn.execute("INSERT INTO correos (pedido_id, asunto) VALUES (?, ?)",
                 (60234, "Recibimos tu pedido 60234"))
conn.execute("COMMIT")
```

Si el mensaje es nuevo, se inserta su identificador y se registra el correo, juntos. Si ya estaba, el `INSERT OR IGNORE` no inserta nada, el correo no se registra y el mensaje se confirma igual. La clave está en la palabra «misma»: si el identificador se guardara en una transacción y el correo en otra, una caída entre las dos volvería a abrir la ventana que se quería cerrar.

*Diagrama: **El receptor idempotente recibe dos veces el mismo evento.** Tres participantes: el broker, `notificaciones` y su base (con las tablas `mensajes_procesados` y `correos`). Primera entrega: ① llega `pedido-60234-creado`; ② `BEGIN`, `INSERT OR IGNORE` del identificador: 1 fila; ③ `INSERT` del correo; ④ `COMMIT` y confirmación al broker. Segunda entrega, la del relevo que se repitió: ⑤ llega el mismo `pedido-60234-creado`; ⑥ `INSERT OR IGNORE`: 0 filas, en naranja, «ya procesado»; ⑦ no se registra correo; ⑧ `COMMIT` y confirmación. A la derecha, el contador de correos: 1 después de la primera entrega, 1 después de la segunda. Abajo, el receptor ingenuo para comparar: 2 correos.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-6))

Tres detalles de producción. El identificador tiene que venir del **productor** y viajar con el mensaje (el `id` del sobre), nunca generarse al recibir. La tabla de procesados crece, y se limpia con un criterio de tiempo: si ningún mensaje puede reentregarse después de siete días, los identificadores más viejos sobran. Y si el efecto está en otro sistema que no comparte la transacción (por ejemplo, el correo lo envía un proveedor externo), el receptor le pasa el mismo identificador como clave de idempotencia: es la cabecera `Idempotency-Key` del capítulo 16, y el problema vuelve a resolverse del otro lado.

### Práctica (en la terminal): El outbox que repite, el receptor que no duplica y la prueba roja

Vas a correr el outbox con sus caídas, el receptor en sus dos versiones y una prueba que falla a propósito. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.outbox
python -m cap21_patrones_de_integracion.receptor
python -m pytest cap21_patrones_de_integracion/rojo_receptor.py
```

1. En la salida del outbox, mira qué queda (pedidos y mensajes) después de cada caída.
2. Compara las dos líneas del receptor.
3. Abre `cap21_patrones_de_integracion/rojo_receptor.py`, cambia `receptor.procesar_ingenuo` por `receptor.procesar`, guarda y corre otra vez la tercera línea. Al terminar, deshaz el cambio.

**Qué observar:** sin outbox, una caída deja un pedido sin evento (`{'pedidos': 1, 'mensajes': 0}`) o un evento sin pedido (`{'pedidos': 0, 'mensajes': 1}`); con outbox, una caída antes del `COMMIT` no deja nada, y el relevo que se cae entre publicar y marcar termina publicando dos veces (`'mensajes': 2`). El receptor ingenuo manda dos correos por esas dos entregas; el idempotente, uno. La prueba roja falla con `assert 2 == 1` y, con el cambio, pasa: el outbox y el receptor idempotente son dos mitades del mismo patrón.

> **Un caso real.** Las sagas orquestadas de larga duración se volvieron un producto. Uber publicó como código abierto Cadence, el motor de flujos de trabajo que usaba para coordinar procesos de muchos pasos entre servicios, y sus autores fundaron después Temporal, que hoy es uno de los motores de flujos durables más conocidos. La idea que venden es la del orquestador de este capítulo, con lo difícil resuelto: cada paso queda guardado, si el proceso se cae la saga sigue donde iba, los reintentos y los plazos se declaran en lugar de programarse, y las compensaciones se escriben como código normal. Del lado del outbox, Debezium documenta su enrutador de eventos de outbox como la forma recomendada de publicar eventos desde un servicio sin el problema de la doble escritura. En los dos casos, los productos no cambiaron el patrón: lo empaquetaron.

## Lo que te llevas

**Saga, outbox transaccional y receptor idempotente.** El catálogo de Hohpe y Woolf le da nombre y dibujo a las piezas que se repiten: canales con un tipo de mensaje cada uno, un enrutador basado en contenido que no pierde lo que no reconoce, un traductor que impide que el formato de Pasarela Ejemplo se filtre hacia adentro y un agregador que correlaciona, completa y tolera duplicados. Entre servicios no hay un `COMMIT` global, y el compromiso en dos fases bloquea y acopla demasiado; la saga reemplaza la transacción por una secuencia de transacciones locales con sus compensaciones, orquestadas por un director que sabe la receta o coreografiadas por eventos, y llega al mismo estado final. Las compensaciones son acciones de negocio, en orden inverso, que se reintentan y son idempotentes, y lo que no se puede compensar va después del paso pivote. El outbox transaccional guarda el pedido y su evento en un solo `COMMIT` y deja a un relevo publicar, a cambio de algún duplicado, que el receptor idempotente absorbe con una tabla de mensajes procesados en la misma transacción que su efecto. En el capítulo siguiente, el foco pasa a los servicios que no fallan del todo, sino que se ponen lentos.

## Pruébate

### Pruébate

- **¿Qué hace un enrutador basado en contenido con un mensaje que no sabe a dónde mandar?**
  Respuesta: Lo manda al canal de mensajes inválidos, donde alguien lo revisa. No lo descarta en silencio ni lo manda a un canal cualquiera.
- **¿Qué tres decisiones necesita un agregador?**
  Respuesta: Con qué identificador de correlación sabe que varios mensajes son del mismo conjunto, cuándo el conjunto está completo y qué hace con los duplicados y los que llegan tarde.
- **¿Por qué no se usa el compromiso en dos fases entre los servicios de la tienda?**
  Respuesta: Porque bloquea filas mientras el coordinador decide (y para siempre si se cae), exige que todos estén vivos a la vez, y participantes como Pasarela Ejemplo o una API HTTP no hablan XA.
- **Si en la saga del pedido 60234 falla el cobro, ¿qué compensaciones se ejecutan?**
  Respuesta: Solo la de inventario: se libera la reserva. El cobro no se hizo, así que no hay nada que reembolsar; el pago queda `rechazado` y el pedido, `cancelado`.
- **¿Por qué el envío del correo de confirmación debería ir después del paso pivote?**
  Respuesta: Porque un correo enviado no se puede compensar. Los pasos que no se pueden deshacer van al final, cuando ya no puede fallar nada que obligue a deshacerlos.
- **¿Por qué el outbox necesita un receptor idempotente?**
  Respuesta: Porque el relevo puede caerse después de publicar y antes de marcar la fila, y al reiniciar la publica otra vez. El outbox cambia «a veces se pierde» por «a veces se repite», y el receptor idempotente absorbe la repetición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón *Saga Execution Coordinator* y cómo guarda un orquestador el estado de cada saga para retomarla después de una caída?
   Pista: busca «saga log» y «saga execution coordinator».
2. ¿Qué son los niveles de aislamiento que faltan en una saga, y qué contramedidas propone el libro *Microservices Patterns* además del bloqueo semántico?
   Pista: busca «saga countermeasures commutative updates pessimistic view».
3. ¿Cómo lee Debezium el registro de transacciones de PostgreSQL o MySQL, y qué es el *write-ahead log*?
   Pista: busca «PostgreSQL logical decoding» y «MySQL binlog».
4. ¿Qué es el patrón *Inbox* y en qué se diferencia de la tabla de mensajes procesados?
   Pista: busca «transactional inbox pattern».
5. ¿Qué es el patrón «escucharse a sí mismo» (*listen to yourself*) como alternativa al outbox, y qué riesgo trae?
   Pista: busca «listen to yourself pattern event-driven».

## Para saber más

### Para saber más

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) · el sitio del catálogo de Hohpe y Woolf, con cada patrón, su problema y su ícono, en inglés
- [Sagas](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) · el artículo original de García-Molina y Salem (1987), en inglés
- [Pattern: Saga](https://microservices.io/patterns/data/saga.html) · la descripción de Chris Richardson de las sagas orquestadas y coreografiadas entre microservicios, en inglés
- [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) · el outbox, el relevo por consulta y el relevo por registro de cambios, en inglés
- [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) · la documentación de Debezium para publicar el outbox con CDC, en inglés
