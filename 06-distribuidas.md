---
titulo: "Arquitecturas distribuidas"
curso: "Backend y APIs"
posicion: "Capítulo 06 de 25"
url: https://aaramirez.github.io/backend/06-distribuidas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitecturas distribuidas

*Tienda Ejemplo crece: más equipos, más pedidos y la necesidad de desplegar pagos sin esperar a que envíos termine lo suyo. Repartir el sistema en servicios resuelve esos problemas y trae otros: la red se cae, las respuestas tardan y los datos dejan de estar de acuerdo al instante. Este capítulo recorre las formas de repartir un backend (SOA y el bus de servicios, microservicios, eventos, CQRS, event sourcing y serverless) con el sistema de pedidos partido en cinco servicios: apaga uno y mira qué se cae, reconstruye el saldo de un pedido desde sus eventos y conoce las ocho falacias que convierten un buen diseño en un monolito distribuido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/06-distribuidas.html.

## Por qué distribuir: equipos, escala y despliegues independientes

El monolito modular del capítulo 4 y el dominio bien protegido del capítulo 5 llevan a Tienda Ejemplo lejos. Pero un día la tienda tiene cuatro equipos tocando el mismo código: uno para pedidos, otro para pagos, otro para envíos y otro para los avisos a las clientas. Cada despliegue es una negociación («no despliegues hoy, que pagos está a medias»), una prueba que falla en envíos frena a todos, y la semana de descuentos el catálogo necesita veinte copias mientras pagos necesita dos. Diego Paz empieza a escuchar la palabra «microservicios» en cada reunión.

> **Imagínalo así.** Un restaurante que se volvió patio de comidas. Antes había una sola cocina; ahora hay cinco locales, cada uno con su cocina, su gente y su horario. La pizzería puede cambiar el menú sin pedirle permiso a la heladería, y si la heladería cierra por mantenimiento, las pizzas siguen saliendo. A cambio, cuando una familia quiere pizza y helado en una sola cuenta, alguien tiene que coordinar dos locales que no comparten caja, y si el mesero que lleva los pedidos se pierde en el pasillo, nadie se entera.

Una **arquitectura distribuida** (*distributed architecture*) reparte el sistema en varios procesos que corren por separado, a menudo en máquinas distintas, y se comunican por la red. Hay tres razones legítimas para pagar ese precio:

- **Equipos independientes.** Melvin Conway observó en 1968 que los sistemas terminan copiando la estructura de comunicación de las organizaciones que los construyen (la **ley de Conway**, *Conway's law*). Si cada equipo es dueño de un servicio, puede decidir, probar y desplegar sin coordinarse con los demás en cada cambio.
- **Escala distinta por parte.** El catálogo puede tener veinte copias y pagos dos, cada uno con la máquina que le conviene.
- **Despliegues y fallas aisladas.** Desplegar notificaciones no toca pagos, y una falla en notificaciones no tiene por qué impedir que Renata pague.

Las tres son razones de **organización y operación**, no de calidad del código. Un sistema distribuido no es más ordenado que un monolito modular: es el mismo orden, pagado con red. La red tarda, se cae y pierde mensajes; una operación que antes era una transacción ahora cruza tres bases de datos; y un error ya no deja una traza de la pila, sino pedazos en cinco registros. El resto del capítulo recorre las formas de repartir y lo que cobra cada una.

## SOA y el bus de servicios empresarial (ESB)

La primera gran ola de sistemas repartidos en las empresas se llamó **arquitectura orientada a servicios** (*service-oriented architecture*, SOA) y tomó fuerza a fines de los noventa y en la década de 2000. La idea era buena y sigue vigente: cada sistema de la empresa (el de clientes, el de facturación, el de inventario) expone sus capacidades como **servicios** con un contrato formal, y las aplicaciones nuevas se arman combinando servicios en lugar de reescribirlo todo. El contrato solía ser un documento WSDL y los mensajes, XML sobre SOAP, que el [capítulo 12](https://aaramirez.github.io/backend/12-antes-de-rest.html) cuenta con sus razones y sus problemas.

Para que tantos sistemas viejos se hablaran, la pieza central de muchas implementaciones fue el **bus de servicios empresarial** (*enterprise service bus*, ESB): un intermediario por el que pasaban todos los mensajes y que hacía mucho trabajo por su cuenta. Enrutaba (este pedido va a este sistema), transformaba (el XML de ventas al formato de facturación), orquestaba (primero esto, después aquello) y aplicaba seguridad. Productos como MuleSoft, IBM Integration Bus u Oracle Service Bus son ejemplos del mercado.

*Diagrama: **El bus inteligente contra los extremos inteligentes.** Dos paneles. A la izquierda, SOA con ESB: cinco sistemas (ventas, pagos, inventario, envíos, avisos) alrededor de un bus grueso en el centro, rotulado «ESB: enruta, transforma, orquesta, aplica reglas», con un equipo de integración dibujado al lado; las reglas de negocio aparecen en dos lugares: en los sistemas y en el bus. A la derecha, microservicios: los cinco servicios del curso, cada uno con su base de datos, conectados por flechas finas directas (HTTP) y por un tubo delgado (un broker de mensajes) rotulado «solo transporta»; las reglas viven solo dentro de cada servicio. Abajo, la frase de Lewis y Fowler: «extremos inteligentes y tubos tontos».* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-1))

El ESB resolvió problemas reales de integración, y su versión moderna sobrevive en las plataformas de integración. Pero en muchas empresas se volvió el cuello de botella: un solo componente central del que dependía todo, administrado por un equipo de integración que tenía que intervenir en cada cambio, y con reglas de negocio repartidas entre los sistemas y el bus. Los patrones de integración que sí siguen siendo valiosos (enrutador, traductor, canal) están en el [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

## Microservicios: un servicio por capacidad de negocio y una base de datos por servicio

En marzo de 2014, James Lewis y Martin Fowler publicaron «Microservices», el artículo que fijó el nombre y sus características. Una **arquitectura de microservicios** (*microservices architecture*) construye una aplicación como un conjunto de servicios pequeños, cada uno en su propio proceso, que se comunican por mecanismos livianos (HTTP o mensajes) y se despliegan de forma independiente. De sus características, tres separan a los microservicios de la SOA con ESB:

- **Organizados por capacidad de negocio** (*organized around business capabilities*), no por capa técnica: un servicio de pagos con su equipo completo, no un «equipo de base de datos» que atiende a todos. Son los contextos delimitados del capítulo 5.
- **Extremos inteligentes y tubos tontos** (*smart endpoints and dumb pipes*): las reglas viven en los servicios; lo que los conecta solo transporta.
- **Gestión descentralizada de los datos**: cada servicio es dueño de sus datos y nadie más entra a su base. El patrón se conoce como **una base de datos por servicio** (*database per service*). Si envíos necesita saber el estado de un pedido, se lo pregunta a pedidos por su API o escucha sus eventos; no lee la tabla `pedidos`.

En Tienda Ejemplo, el sistema queda en cinco servicios: `pedidos`, `pagos`, `inventario`, `envios` y `notificaciones`, más la Pasarela Ejemplo, que es externa. Crear y pagar un pedido pasa por varios: pedidos recibe la orden, le pide a inventario que reserve los productos, le pide a pagos que cobre (y pagos le pide a la pasarela) y, cuando el pago está aprobado, envíos tiene que preparar el paquete y notificaciones tiene que avisarle a Renata.

*Diagrama: **El mapa del sistema de pedidos en microservicios.** Arriba, la web y la app de Tienda Ejemplo entran por un gateway (capítulo 23) al servicio `pedidos`. De `pedidos` salen dos flechas sólidas (llamadas HTTP que esperan respuesta) hacia `inventario` («reservar») y `pagos` («cobrar»), y de `pagos` otra hacia la Pasarela Ejemplo, externa, en gris. De `pedidos` sale también una flecha punteada hacia un broker de mensajes, con el evento `PedidoPagado`, y del broker salen flechas punteadas hacia `envios` y `notificaciones`. Cada servicio tiene su propio cilindro de base de datos; ninguna flecha cruza hacia la base de otro. A la derecha, la leyenda: sólida, «espera la respuesta»; punteada, «avisa y sigue».* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-2))

Cada flecha sólida del mapa es una dependencia en tiempo real: si el servicio de la punta no responde, el que llama tampoco puede terminar. Y las disponibilidades en serie se multiplican, como enseña [Ingeniería de software, cap. 9](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html): si cada pieza está arriba el 99,5 % del tiempo y «crear y pagar» necesita las seis piezas en cadena (pedidos, inventario, pagos, la pasarela, envíos y notificaciones), el total es 99,5 % elevado a la sexta, 97,04 %. Si envíos y notificaciones se enteran por eventos en lugar de responder en el momento, la cadena queda en cuatro piezas y el total sube a 98,01 %. La mitad de la próxima sección sale de ese número.

> **Laboratorio interactivo: El mapa del sistema de pedidos en microservicios: apaga uno y mira qué se cae**
>
> Apaga servicios con un clic (`pedidos`, `pagos`, `inventario`, `envios`, `notificaciones` o la Pasarela Ejemplo) y elige cómo se avisa a envíos y a notificaciones: con llamadas que esperan respuesta o con eventos. El laboratorio marca qué operaciones funcionan, cuáles fallan y cuáles responden dejando eventos pendientes, y calcula la disponibilidad de «crear y pagar un pedido» con cada pieza al 99,5 %. Es simulado y da las mismas cifras que `python -m cap06_distribuidas.mapa`.
>
> Simulado: no hay red, solo el grafo de quién llama a quién. Cada pieza está arriba el 99,5 % del tiempo, un valor de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/backend/06-distribuidas.html#06-lab-1

### Práctica (en la terminal): Apaga servicios y mira qué se cae

Vas a simular el mapa de servicios en los dos modos de comunicación. Necesitas `pedidos-ejemplo` con su entorno virtual, como en el capítulo 1. Desde la raíz del proyecto:

```
# Windows
.venv\Scripts\activate
python -m cap06_distribuidas.mapa --modo sincrono --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar pasarela

# macOS y Linux
source .venv/bin/activate
python -m cap06_distribuidas.mapa --modo sincrono --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar pasarela
```

1. Compara la línea de «crear y pagar un pedido» en las dos primeras salidas.
2. Compara la última línea, la de la disponibilidad, en las dos primeras.
3. En la tercera, mira qué operaciones fallan aunque el modo sea con eventos.

**Qué observar:** con notificaciones apagado, el modo síncrono responde `falla no responde notificaciones` y el de eventos, `pendiente responde; quedan eventos para notificaciones`: la compra se completa y el aviso sale cuando el servicio vuelva. La disponibilidad pasa de `97,04 % (6 piezas en serie)` a `98,01 % (4 piezas en serie)`. Con la pasarela apagada, «crear y pagar» y «reembolsar» fallan igual: cobrar necesita una respuesta en el momento, y ningún evento la reemplaza. Para eso están los reintentos y el *circuit breaker* del [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

## Arquitectura orientada a eventos

En la **arquitectura orientada a eventos** (*event-driven architecture*), los servicios se comunican publicando **eventos**: hechos que ya ocurrieron, con nombre en pasado, como `PedidoPagado` o el `PedidoCancelado` del capítulo 5. Quien publica no sabe quién escucha ni espera respuesta; un **broker de mensajes** (*message broker*) guarda el evento y se lo entrega a cada interesado cuando puede recibirlo.

> **Imagínalo así.** La diferencia entre llamar por teléfono y dejar una nota en el tablero de la cocina. La llamada exige que el otro conteste ahora; si no contesta, no pasó nada. La nota queda ahí: el que llegue más tarde la lee y hace lo suyo. Quien la escribió no tiene que saber cuántos la leerán.

El cambio es menos técnico de lo que parece: pedidos deja de decir «envíos, prepará el paquete; notificaciones, mandá el correo» (órdenes a destinatarios que conoce) y pasa a decir «el pedido 59521 se pagó» (un hecho para quien le interese). Mañana, el equipo de datos de Natalia Herrera puede suscribirse al mismo evento para su tablero, sin que nadie toque pedidos. Ese desacople en el tiempo y en el conocimiento es lo que subió la disponibilidad del mapa.

*Diagrama: **El pago del pedido 59521 con eventos.** Cinco participantes arriba: `pedidos`, `pagos`, el broker, `envios` y `notificaciones`, con sus líneas de vida. ① `pedidos` llama a `pagos` y espera: «cobrar 173,70 USD». ② `pagos` responde «aprobado, pago 61561». ③ `pedidos` publica `PedidoPagado {pedidoId: 59521}` en el broker y responde a Renata sin esperar más. ④ El broker entrega el evento a `envios`, que prepara el paquete. ⑤ `notificaciones` está caído: el evento queda guardado. ⑥ Cuando vuelve, el broker se lo entrega y sale el correo. A la derecha, dos fases: «síncrono: Renata espera» (pasos 1 a 3) y «asíncrono: nadie espera» (pasos 4 a 6).* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-3))

Martin Fowler distinguió en 2017, en «What do you mean by Event-Driven?», varias cosas que se esconden bajo el mismo nombre. En la **notificación de evento** (*event notification*), el evento es apenas un aviso («el pedido 59521 se pagó») y quien lo necesita consulta el resto. En la **transferencia de estado por eventos** (*event-carried state transfer*), el evento lleva los datos que los demás necesitan (la dirección, las líneas) para que no tengan que preguntar, a cambio de copias de datos en varios servicios. Las otras dos ideas de su lista, CQRS y event sourcing, tienen secciones propias a continuación.

El precio de los eventos es la **consistencia eventual** (*eventual consistency*): durante un rato, los servicios no están de acuerdo. Pagos ya sabe que el pedido está pagado y envíos todavía no. Si nada más falla, terminan de acuerdo; mientras tanto, el sistema tiene que tolerar ese desfase. La teoría de por qué no se puede tener todo a la vez (el teorema CAP y sus parientes) está en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). El broker con confirmaciones, reintentos y cola de mensajes muertos se construye en el [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html), y Kafka como plataforma de flujos de datos está en [Ingeniería de datos, cap. 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html). Y cuando una operación de negocio cruza varios servicios (cobrar, reservar, y deshacer lo hecho si algo falla), hacen falta las sagas del [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

## CQRS: separar lecturas y escrituras

Bertrand Meyer propuso en 1988, en *Object-Oriented Software Construction*, separar los métodos que cambian el estado (**comandos**) de los que lo consultan (**consultas**): una pregunta no debería cambiar la respuesta. Greg Young llevó esa idea a la arquitectura a fines de la década de 2000 con el nombre **CQRS** (*Command Query Responsibility Segregation*, separación de responsabilidades de comando y consulta): usar **modelos distintos para escribir y para leer**.

La razón es que escribir y leer piden cosas opuestas. Para escribir, el modelo tiene que proteger reglas: el agregado `Pedido` del capítulo 5, que se niega a cancelar un pedido entregado. Para leer, lo que importa es responder rápido preguntas que cruzan muchos datos: «¿cuántos pedidos activos tiene Renata y cuánto pagó en neto?». Forzar al mismo modelo a hacer las dos cosas da agregados llenos de métodos de consulta o consultas que cargan agregados enteros para mostrar dos números.

Con CQRS, el **lado de escritura** recibe comandos, aplica las reglas y registra lo que cambió; el **lado de lectura** mantiene tablas hechas a la medida de cada pantalla, llamadas **proyecciones** (*projections*) o modelos de lectura, que se actualizan a partir de los cambios. En el proyecto, `cap06_distribuidas/cqrs.py` guarda eventos del lado de escritura y un **proyector** arma la tabla `resumen_clientes` del lado de lectura.

*Diagrama: **CQRS con el resumen de Renata.** Dos carriles horizontales. Arriba, el lado de escritura: el comando «cancelar 60234» entra al agregado Pedido, que aplica la regla y produce los eventos `PedidoCancelado` y `ReembolsoEmitido`, guardados en el almacén de eventos. Una flecha punteada baja al proyector, con el rótulo «después, no en la misma operación». Abajo, el lado de lectura: el proyector actualiza la tabla `resumen_clientes` (1042: 2 pedidos, 0 activos, pagado neto 173,70 USD), y la consulta «¿cómo está Renata?» la lee directo, sin reglas. Entre los dos carriles, un reloj con la palabra «desfase»: mientras el proyector no corre, la lectura dice 1 activo y 264,50 USD.* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-4))

El dibujo muestra el costo de inmediato: entre la escritura y la proyección hay un desfase, la misma consistencia eventual de los eventos. La práctica de la sección siguiente lo deja ver con números: después de cancelar el 60234, la lectura sigue diciendo «1 activo, pagado neto 264.50 USD» hasta que corre el proyector, y entonces pasa a «0 activos, 173.70 USD». CQRS también se usa **dentro** de un solo servicio, con comandos, consultas y manejadores separados y una sola base: esa versión, más liviana, está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html). Fowler advierte en su artículo de 2011 que, para la mayoría de los sistemas, CQRS agrega complejidad sin beneficio: conviene en las partes donde lectura y escritura son de verdad muy distintas.

## Event sourcing: guardar los hechos y no solo el estado

La tabla `pedidos` del capítulo 4 guarda el estado actual: el 60234 está `cancelado`. ¿Cuándo se pagó? ¿Hubo un pago rechazado antes? ¿Se reembolsó? Esa historia se perdió en cada `UPDATE`. Martin Fowler describió en diciembre de 2005 la alternativa: **event sourcing** (*event sourcing*, a veces traducido como «abastecimiento de eventos»), guardar como fuente de verdad **la secuencia de eventos** que le pasaron a cada entidad, y obtener el estado **reproduciéndolos** en orden.

> **Imagínalo así.** Una libreta de banco no guarda «saldo: 0»; guarda cada depósito y cada retiro con su fecha. El saldo se calcula sumando las líneas, y si alguien reclama, la libreta muestra exactamente qué pasó y cuándo. Nadie borra una línea equivocada: se agrega otra que la corrige.

El **almacén de eventos** (*event store*) solo agrega: nunca actualiza ni borra. En el proyecto, `cap06_distribuidas/eventos.py` guarda cada evento con el pedido, su versión, el tipo, los datos y la hora, y la historia del 60234 es la del capítulo 5 completa:

```
Pedido 60234: 5 eventos guardados
  v  ocurrido en                 evento               saldo  estado
  1  2026-11-03T18:20:00-05:00   PedidoCreado         90.80  creado
  2  2026-11-03T18:21:10-05:00   PagoRechazado        90.80  creado
  3  2026-11-03T18:22:40-05:00   PagoAprobado          0.00  pagado
  4  2026-11-03T18:30:00-05:00   PedidoCancelado     -90.80  cancelado
  5  2026-11-03T18:31:15-05:00   ReembolsoEmitido      0.00  cancelado
```

El saldo es lo que Renata le debe a la tienda. Después de cancelar es negativo: la tienda le debe 90,80 hasta que sale el reembolso. El estado de cada fila no se guardó en ningún lado: lo calcula `aplicar`, una función pura que recibe el estado anterior y un evento y devuelve el estado siguiente. Reproducir hasta la versión 3 da el pedido tal como estaba a las 18:22:40: **viajar en el tiempo** es gratis.

*Diagrama: **El saldo del pedido 60234 reconstruido evento por evento.** Arriba, cinco tarjetas en fila, una por evento, con su versión y su hora: PedidoCreado (90,80), PagoRechazado (tarjeta), PagoAprobado (billetera), PedidoCancelado y ReembolsoEmitido. Debajo, una línea escalonada del saldo con un punto por evento: 90,80; 90,80; 0,00; −90,80; 0,00, con la línea del cero marcada y la zona negativa sombreada como «la tienda le debe a Renata». Debajo de cada punto, el estado: creado, creado, pagado, cancelado, cancelado. A la derecha, la fórmula: estado = aplicar(aplicar(aplicar(vacío, e1), e2), e3)…* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-5))

Lo que se gana: una **auditoría completa** por construcción (cada cambio con su hora), la posibilidad de construir proyecciones nuevas desde el pasado (si mañana alguien pregunta cuántos pagos se rechazan antes de aprobarse, la respuesta está en los eventos de los últimos meses) y un encaje natural con CQRS y con los eventos que se publican a otros servicios. El almacén del proyecto, además, usa **control de concurrencia optimista** (*optimistic concurrency control*): agregar un evento exige decir en qué versión estaba el pedido, y si otro proceso escribió antes, falla con `ConflictoDeVersion` en lugar de pisarlo.

Lo que se paga: los eventos son para siempre, así que cambiar su forma obliga a convivir con versiones viejas; reproducir miles de eventos se vuelve lento y aparecen las **instantáneas** (*snapshots*); consultar «todos los pedidos cancelados» necesita una proyección; y borrar datos personales cuando la ley lo exige choca con un registro que nunca borra. Hay bases especializadas en guardar eventos y frameworks que los traen incorporados, como EventStoreDB o Axon en Java, pero muchos equipos empiezan con una tabla que solo crece, como la del proyecto.

> **Laboratorio interactivo: Reconstruye el saldo de un pedido reproduciendo sus eventos**
>
> Elige el pedido 59521 o el 60234 y mueve el deslizador para reproducir sus eventos hasta una versión. El laboratorio aplica cada evento sobre el estado anterior, dibuja el saldo en una línea escalonada y muestra el estado reconstruido: saldo, total debido, pagado y versión. Con el deslizador en una versión anterior, toca «Agregar un evento con la versión vieja» para ver el conflicto de concurrencia. Las cifras son las de `python -m cap06_distribuidas.eventos`.
>
> El saldo es lo que Renata le debe a la tienda: debido menos pagado. Las historias son las de `cap06_distribuidas/eventos.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/06-distribuidas.html#06-lab-2

### Práctica (en la terminal): Reproduce los eventos y mira la lectura vieja

Vas a reconstruir el estado de los dos pedidos desde sus eventos y a ver la consistencia eventual de CQRS. Desde la raíz de `pedidos-ejemplo`, con el entorno virtual activado:

```
python -m cap06_distribuidas.eventos 60234
python -m cap06_distribuidas.eventos 60234 --hasta 3
python -m cap06_distribuidas.eventos 59521
python -m cap06_distribuidas.cqrs
```

1. En la primera salida, sigue la columna del saldo y explica por qué pasa por un número negativo.
2. Con `--hasta 3`, lee la última línea: es el pedido como estaba antes de cancelarse.
3. En la salida de `cqrs`, busca la línea marcada `<- vieja`.

**Qué observar:** el saldo del 60234 va `90.80`, `90.80`, `0.00`, `-90.80`, `0.00`: el pago rechazado no cambia nada y, entre la cancelación y el reembolso, la tienda le debe 90,80 a Renata. Con `--hasta 3` la última línea dice `Estado reconstruido (hasta v3): pagado, saldo 0.00 USD`. El 59521 termina `entregado, saldo 0.00 USD` después de cuatro eventos. En `cqrs`, después de guardar la cancelación y el reembolso, la lectura sigue en `2 pedidos, 1 activo, pagado neto 264.50 USD <- vieja` hasta que el proyector procesa los 2 eventos nuevos y pasa a `2 pedidos, 0 activos, pagado neto 173.70 USD`.

## Serverless (FaaS) como arquitectura

En el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html), serverless apareció como modelo de ejecución: una función que nace con cada evento y el arranque en frío que eso cuesta. Aquí interesa como forma de organizar un sistema. Amazon presentó AWS Lambda el 13 de noviembre de 2014, y le siguieron Azure Functions y Google Cloud Functions. En la **función como servicio** (*Function as a Service*, FaaS), el equipo escribe funciones pequeñas que se disparan por eventos (una petición HTTP, un mensaje en una cola, un archivo nuevo, una hora del día) y el proveedor se ocupa de los servidores, de escalar de cero a miles de copias y de cobrar solo por el tiempo de ejecución.

Como arquitectura, serverless es una arquitectura orientada a eventos llevada al extremo: el sistema de pedidos podría ser una función «crear pedido» detrás de un gateway, otra que se dispara con cada `PedidoPagado` para preparar el envío y otra que manda los avisos. Encaja bien con cargas que suben y bajan mucho (la semana de descuentos) o que pasan horas sin tráfico, y con tareas que reaccionan a eventos. Cobra en tres monedas: el **arranque en frío** (*cold start*) en la primera invocación después de un rato sin uso, los **límites** del proveedor (tiempo máximo por invocación, memoria, conexiones a la base) y la **dependencia del proveedor** (*vendor lock-in*): los disparadores, los permisos y los servicios que rodean a las funciones son de cada nube. Y un sistema hecho de cien funciones tiene todos los problemas de los microservicios multiplicados: cada función es una pieza más que desplegar, observar y entender.

## Las falacias de la computación distribuida y el monolito distribuido

En 1994, L. Peter Deutsch y otros ingenieros de Sun Microsystems reunieron siete suposiciones que todo el que empieza a programar sistemas distribuidos hace sin darse cuenta, y que tarde o temprano le cuestan caro; alrededor de 1997, James Gosling agregó la octava. Son las **falacias de la computación distribuida** (*fallacies of distributed computing*):

1. La red es confiable.
2. La latencia es cero.
3. El ancho de banda es infinito.
4. La red es segura.
5. La topología no cambia.
6. Hay un solo administrador.
7. El costo de transporte es cero.
8. La red es homogénea.

Cada una tiene su versión en Tienda Ejemplo. La red no es confiable: la respuesta de la Pasarela Ejemplo puede perderse después de cobrar, y reenviar el pago sin una clave de idempotencia cobra dos veces ([capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html)). La latencia no es cero: una página que antes hacía cinco llamadas de función ahora hace cinco viajes por la red, y en cadena se suman. La topología cambia: los servicios se mueven de máquina en cada despliegue. Las redes por debajo de HTTP están en el curso [Cómo funciona un telco](https://aaramirez.github.io/telco/).

Ignorar las falacias produce el peor resultado posible, el **monolito distribuido** (*distributed monolith*): un sistema con todos los costos de la distribución y ninguno de sus beneficios. Se reconoce por sus síntomas: servicios que hay que desplegar juntos porque cambiar uno rompe a otro, varios servicios leyendo y escribiendo la misma base de datos, cadenas largas de llamadas síncronas en las que cualquier eslabón caído tumba la operación (el modo síncrono del laboratorio), y equipos que no pueden hacer nada sin coordinarse con otros tres. Es, a la letra, un monolito al que se le agregó la red.

> **Un caso real.** Los casos públicos de empresas que pasaron a microservicios y los de empresas que volvieron atrás cuentan la misma historia desde lados opuestos. Shopify, como se vio en el capítulo 4, eligió un monolito modular en lugar de partir su aplicación. Y varios equipos han contado en conferencias y blogs que unieron servicios que se desplegaban siempre juntos: cuando dos servicios cambian en cada *pull request* y se hablan en cada operación, están pagando la red para comportarse como un módulo. La pregunta que estos casos dejan para Tienda Ejemplo no es «¿monolito o microservicios?», sino «¿qué parte del sistema tiene un equipo, una carga o un ritmo de despliegue tan distinto que vale la pena separarla?». Para la mayoría de las tiendas de su tamaño, la respuesta empieza con pagos y con nada más.

## Lo que te llevas

**Distribuir solo cuando el costo de la red y la consistencia eventual valen la pena.** Repartir un sistema se justifica por equipos que necesitan independencia, partes con escalas distintas y fallas que no deben contagiarse; no hace el código más ordenado. SOA mostró el valor de los servicios con contrato, y el ESB, el riesgo de poner la inteligencia en el tubo. Los microservicios la devolvieron a los extremos: un servicio por capacidad de negocio, con su equipo y su base de datos. Los eventos desacoplan en el tiempo, como mostró la disponibilidad de «crear y pagar», que subió de 97,04 % a 98,01 % al pasar dos avisos a eventos, a cambio de consistencia eventual. CQRS separa el modelo que protege las reglas del que responde preguntas, y event sourcing guarda los hechos, de los que el saldo del 60234 se reconstruye en cualquier momento. Serverless lleva los eventos al extremo. Y las ocho falacias recuerdan que la red no es una llamada de función: quien las ignora construye un monolito distribuido. En el capítulo siguiente, los patrones que se usan dentro de cada servicio: repositorio, Unit of Work, CQRS en pequeño y middleware.

## Pruébate

### Pruébate

- **¿Cuáles son las tres razones legítimas para distribuir un sistema?**
  Respuesta: Equipos que necesitan decidir y desplegar sin coordinarse, partes con necesidades de escala distintas, y fallas o despliegues que no deben afectar al resto. Son razones de organización y operación, no de orden del código.
- **¿Qué diferencia de fondo hay entre un ESB y los «tubos tontos» de los microservicios?**
  Respuesta: El ESB enruta, transforma y orquesta, y suele terminar con reglas de negocio en el bus; en microservicios las reglas viven en los servicios y lo que los conecta solo transporta.
- **¿Por qué la disponibilidad de «crear y pagar» sube al pasar envíos y notificaciones a eventos?**
  Respuesta: Porque dejan de estar en la cadena de piezas que tienen que responder en el momento: de seis piezas en serie al 99,5 % (97,04 %) se pasa a cuatro (98,01 %). Si están caídas, el evento espera.
- **¿Qué es la consistencia eventual y dónde aparece en el capítulo?**
  Respuesta: Que durante un tiempo las partes del sistema no están de acuerdo, y terminan de acuerdo si nada más falla. Aparece entre servicios que se enteran por eventos y entre el lado de escritura y la proyección de CQRS (la lectura «vieja» de 264,50 USD).
- **¿Por qué el saldo del pedido 60234 llega a −90,80?**
  Respuesta: Porque después de cancelar un pedido pagado, el total debido pasa a cero pero lo pagado sigue en 90,80: la tienda le debe el dinero a Renata hasta que el evento ReembolsoEmitido lo devuelve.
- **¿Qué síntomas delatan un monolito distribuido?**
  Respuesta: Servicios que se despliegan siempre juntos, varios servicios sobre la misma base de datos, cadenas largas de llamadas síncronas y equipos que no pueden cambiar nada sin coordinarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema CAP y qué agrega PACELC sobre la latencia cuando la red funciona bien?
   Pista: busca «CAP theorem Brewer» y «PACELC Abadi».
2. ¿Qué es la maniobra inversa de Conway (*inverse Conway maneuver*) y cómo se usa al diseñar equipos?
   Pista: busca «inverse Conway maneuver Team Topologies».
3. ¿Cómo se versionan los eventos en un sistema con event sourcing cuando cambia su forma?
   Pista: busca «event versioning upcasting Greg Young».
4. ¿Qué es una malla de servicios (*service mesh*) y qué problemas de la comunicación entre microservicios resuelve fuera del código?
   Pista: busca «service mesh sidecar Istio Linkerd».
5. ¿Cómo se borran datos personales en un almacén de eventos que nunca borra, sin romper su historia?
   Pista: busca «crypto shredding event sourcing GDPR».

## Para saber más

### Para saber más

- [Microservices](https://martinfowler.com/articles/microservices.html) · James Lewis y Martin Fowler (2014), el artículo que fijó el término, en inglés
- [What do you mean by «Event-Driven»?](https://martinfowler.com/articles/201701-event-driven.html) · Martin Fowler (2017) sobre las cuatro ideas detrás de los eventos, en inglés
- [CQRS](https://martinfowler.com/bliki/CQRS.html) · Martin Fowler (2011), con la advertencia de cuándo no usarlo, en inglés
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) · Martin Fowler (2005), en inglés
- [Database per service](https://microservices.io/patterns/data/database-per-service.html) · el patrón explicado por Chris Richardson, en inglés
- [Serverless Architectures](https://martinfowler.com/articles/serverless.html) · Mike Roberts en el sitio de Martin Fowler, ventajas y costos de FaaS, en inglés
- [Fallacies of distributed computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) · las ocho falacias y su historia, en Wikipedia en inglés
