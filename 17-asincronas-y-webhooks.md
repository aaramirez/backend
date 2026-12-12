---
titulo: "Operaciones asíncronas, SSE y webhooks"
curso: "Backend y APIs"
posicion: "Capítulo 17 de 25"
url: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operaciones asíncronas, SSE y webhooks

*La conciliación de pagos de Tienda Ejemplo revisa uno por uno los cobros de la Pasarela Ejemplo contra los pagos registrados, y tarda minutos: ninguna petición HTTP debería esperar tanto. Este capítulo convierte ese trabajo largo en un recurso con estado: la API responde 202 Accepted con un Location, el cliente consulta el avance o lo recibe en vivo con Server-Sent Events, y al terminar un webhook avisa al sistema que lo necesita. Ese aviso va firmado con HMAC-SHA256, con una marca de tiempo que impide repetirlo, se reintenta con esperas que crecen cuando el receptor no contesta, y llega a un receptor que responde rápido y no procesa dos veces el mismo mensaje.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html.

## Cuando la respuesta tarda: `202 Accepted` con `Location`

En el capítulo anterior, la versión ingenua del servicio de pagos le cobró tres veces a Renata Ortiz el pedido 60234. Diego Paz lo corrigió con la clave de idempotencia, pero el daño de ese día ya estaba hecho, y alguien tenía que encontrarlo. Para eso existe la **conciliación de pagos** (*payment reconciliation*): comparar, al final del día, los cobros que la Pasarela Ejemplo dice haber hecho con los pagos que el servicio registró. Cada diferencia es un problema: un cobro sin pago es dinero que hay que devolver; un pago sin cobro, dinero que no entró. La conciliación del 2 de diciembre de 2026 encuentra los dos cobros de más del pedido 60234: 181,60 USD para reembolsar.

En el proyecto del curso, la conciliación tiene cinco pasos (descargar la liquidación de la pasarela, revisar cada uno de los tres cobros y armar el informe) y tarda un segundo por paso. En una tienda de verdad, con miles de cobros, tarda minutos. Y una petición HTTP no puede quedarse abierta minutos: los navegadores, los *proxies* y los balanceadores de carga cortan las conexiones inactivas mucho antes (es habitual un límite de 30 a 60 segundos), el usuario cierra la pestaña, y mientras tanto el servidor tiene un hilo o una conexión ocupada sin hacer nada útil.

> **Imagínalo así.** Llevas un traje a la tintorería. Nadie espera parado en el mostrador las 48 horas que tarda el lavado en seco: te dan un comprobante con un número y te dicen «vuelva el jueves». Con ese número puedes llamar para preguntar si ya está, o dejar tu teléfono para que te avisen. El comprobante no es el traje limpio: es la prueba de que lo recibieron y la forma de encontrarlo después.

HTTP tiene un código para ese comprobante: **`202 Accepted`**. La [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo define como «la petición fue aceptada para procesarse, pero el procesamiento no terminó», y aclara que es intencionalmente evasivo: no promete que el trabajo vaya a salir bien. Lo que sí pide es que la respuesta describa el estado actual del trabajo y apunte a un lugar donde seguirlo. Ese lugar es un recurso nuevo, el **recurso de estado** (*status resource*), y la forma habitual de apuntarlo es la cabecera `Location` (las APIs de Azure usan una propia, `Operation-Location`, con la misma idea):

```
POST /api/v1/conciliaciones HTTP/1.1
Content-Type: application/json

{"fecha": "2026-12-02"}

HTTP/1.0 202 Accepted
Location: /api/v1/conciliaciones/conc-0001
Retry-After: 1
Content-Type: application/json; charset=utf-8

{"data": {"conciliacionId": "conc-0001", "fecha": "2026-12-02", "estado": "en-cola", "avance": 0,
          "paso": "", "enlaces": {"estado": "/api/v1/conciliaciones/conc-0001",
                                  "eventos": "/api/v1/conciliaciones/conc-0001/eventos"}}}
```

`Retry-After: 1` le sugiere al cliente cuántos segundos esperar antes de preguntar. El cuerpo sigue el sobre del [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html) y trae los enlaces para seguir el trabajo, un pequeño ejemplo de HATEOAS, del [capítulo 13](https://aaramirez.github.io/backend/13-rest-de-verdad.html). Fíjate en la diferencia con un `201 Created`: el `201` dice «el recurso ya existe y está en `Location`»; el `202` dice «empecé; el resultado todavía no existe». En el servidor, `POST` crea el trabajo, lo lanza en un hilo aparte y responde de inmediato. El trabajo en segundo plano y las colas de tareas como Celery se vieron en el [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html); aquí importa cómo se le presenta al cliente.

*Diagrama: **Un trabajo largo como recurso: `202`, `Location` y el resultado.** Tres participantes: el cliente (el panel de finanzas), la API de conciliaciones y el trabajador en segundo plano. ① El cliente manda `POST /api/v1/conciliaciones` con la fecha. ② La API crea `conc-0001` en estado «en-cola», se lo pasa al trabajador y responde enseguida `202 Accepted` con `Location: /api/v1/conciliaciones/conc-0001` y `Retry-After: 1`; la conexión se cierra. ③ El trabajador avanza paso a paso (20 %, 40 %… 100 %) y actualiza el estado. ④ El cliente pregunta `GET …/conc-0001` y recibe «en-proceso, 60 %». ⑤ Al final recibe «terminada» con el resultado: dos cobros sin pago, 181.60 USD para reembolsar. A la derecha, una barra que compara: la conexión del `POST` dura milisegundos; el trabajo, cinco segundos (o minutos, en producción).* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-1))

## El recurso de estado y la consulta periódica

El recurso de estado es un recurso como cualquier otro: tiene su URL, se lee con `GET` y su representación cambia con el tiempo. La del servicio de Diego tiene un `estado` que recorre una pequeña máquina de estados (`en-cola`, `en-proceso`, `terminada`; en un sistema real, también `fallida` y `cancelada`), un `avance` de 0 a 100, el `paso` en curso y, al final, el `resultado`. Mientras no termina, la respuesta lleva `Retry-After: 1`; cuando termina, ya no.

La forma más simple de seguirlo es la **consulta periódica** (*polling*): el cliente pregunta cada tanto, hasta que el estado es `terminada`. Es fácil de programar, funciona con cualquier cliente HTTP y atraviesa cualquier proxy. Su costo es el desperdicio: si el trabajo tarda cinco minutos y el cliente pregunta cada segundo, hace trescientas peticiones para enterarse de una sola noticia. Y si para ahorrar pregunta cada minuto, se entera del final con hasta un minuto de atraso. Entre esos dos extremos, `Retry-After` le permite al servidor marcar el ritmo: puede pedir que le pregunten más despacio cuando el trabajo va para largo.

Cuando el trabajo termina, hay dos estilos para entregar el resultado. El del servicio de Diego lo incluye en la representación del estado, porque es pequeño. Otras APIs crean un recurso aparte para el resultado (`/api/v1/informes/inf-0001`) y, al consultar el estado terminado, responden `303 See Other` con un `Location` hacia él; es lo natural cuando el resultado es grande, o cuando es un recurso que sigue viviendo después (un informe, un archivo exportado). Y si el trabajo falla, el estado `fallida` lleva el error con el mismo sobre de siempre, `{"codigo", "mensaje", "detalles"}`: la petición `GET` salió bien (es un `200`), lo que falló fue el trabajo.

### Práctica (en la terminal): Seguir una conciliación: 202, estado y eventos en vivo

Vas a lanzar la conciliación del 2 de diciembre y a seguirla de las dos formas del capítulo: preguntando por su estado y escuchando sus eventos. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea que levanta el servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DEMORA = "3"
python -m cap17_asincronas_y_webhooks.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
DEMORA=3 python -m cap17_asincronas_y_webhooks.servidor
```

Con `DEMORA=3`, cada uno de los cinco pasos tarda tres segundos, y la conciliación completa, quince. Abre una segunda terminal en `pedidos-ejemplo` y escribe, una tras otra y sin esperar entre ellas:

```
# Windows (PowerShell)
curl.exe -i -X POST http://localhost:8000/api/v1/conciliaciones -H "Content-Type: application/json" -d "@cap17_asincronas_y_webhooks/conciliacion.json"
curl.exe http://localhost:8000/api/v1/conciliaciones/conc-0001
curl.exe -N http://localhost:8000/api/v1/conciliaciones/conc-0001/eventos

# macOS y Linux
curl -i -X POST http://localhost:8000/api/v1/conciliaciones -H "Content-Type: application/json" -d "@cap17_asincronas_y_webhooks/conciliacion.json"
curl http://localhost:8000/api/v1/conciliaciones/conc-0001
curl -N http://localhost:8000/api/v1/conciliaciones/conc-0001/eventos
```

1. En la respuesta del `POST`, busca el código, `Location` y `Retry-After`.
2. En la segunda, lee `estado` y `avance`.
3. La tercera se queda abierta: mira cómo aparecen los eventos sin que tú hagas nada, y cómo se cierra sola al final.
4. Deja el servidor levantado si vas a seguir con la práctica de los webhooks.

**Qué observar:** el `POST` responde `202 Accepted` en milisegundos, con `Location: /api/v1/conciliaciones/conc-0001` y `Retry-After: 1`, aunque el trabajo va a tardar quince segundos. La consulta muestra `"estado": "en-cola"` o `"en-proceso"` con un avance parcial (depende de cuánto tardaste en escribirla). La tercera empieza con `retry: 2000` y va imprimiendo bloques `id`, `event: avance` y `data` cada tres segundos, hasta `event: terminada` con el resultado: dos diferencias del tipo `cobro-sin-pago` y `"aReembolsar": {"monto": "181.60", "moneda": "USD"}`. La opción `-N` le pide a curl que no guarde la salida en un búfer: sin ella, verías todos los eventos juntos al final.

## SSE para avisar el final al cliente

La consulta periódica es el cliente preguntando «¿ya?» una y otra vez. Lo natural sería que el servidor avisara cuando hay novedades. Para eso los navegadores traen, desde hace más de una década, **Server-Sent Events** (SSE, eventos enviados por el servidor): una respuesta HTTP que **no termina**. El cliente hace un `GET` común y el servidor contesta con `Content-Type: text/event-stream`, deja la conexión abierta y va escribiendo eventos a medida que ocurren. La norma está en el estándar HTML del WHATWG, y del lado del navegador la usa la interfaz `EventSource`.

El formato es texto plano, una línea por campo y una línea en blanco al final de cada evento:

```
retry: 2000

id: 3
event: avance
data: {"avance": 60, "paso": "revisar el cobro PE-7F3A22"}

id: 6
event: terminada
data: {"estado": "terminada", "resultado": {"aReembolsar": {"monto": "181.60", "moneda": "USD"}, ...}}
```

Hay cuatro campos. `data` es el contenido (si ocupa varias líneas, se repite el campo). `event` es el tipo, para que el cliente escuche cada uno por separado; sin él, el evento se llama `message`. `id` numera el evento. Y `retry` le dice al navegador cuántos milisegundos esperar para reconectarse si la conexión se corta. Una línea que empieza con dos puntos es un comentario: el servidor de Diego escribe `: sigo aqui` cuando pasa un rato sin eventos, para que ningún proxy cierre la conexión por inactiva.

El campo `id` tiene una función que lo hace valioso: si la conexión se corta, el navegador se reconecta solo y manda la cabecera **`Last-Event-ID`** con el último identificador que recibió. El servidor responde desde el siguiente, y el cliente no pierde nada. En el navegador, todo eso cabe en unas líneas:

```
const fuente = new EventSource('/api/v1/conciliaciones/conc-0001/eventos');
fuente.addEventListener('avance', (e) => mostrarAvance(JSON.parse(e.data).avance));
fuente.addEventListener('terminada', (e) => {
  mostrarResultado(JSON.parse(e.data).resultado);
  fuente.close();                     // si no se cierra, el navegador se reconecta
});
```

*Diagrama: **Una conexión SSE que se corta y se retoma.** Dos participantes: el navegador con `EventSource` y el servidor. ① El navegador hace `GET …/conc-0001/eventos`. ② El servidor responde `200` con `Content-Type: text/event-stream` y no cierra: llegan `retry: 2000`, el evento 1 (20 %), el 2 (40 %) y el 3 (60 %), cada uno con su `id`. ③ La conexión se corta (cruz naranja). ④ Dos segundos después, el navegador se reconecta solo con la cabecera `Last-Event-ID: 3`. ⑤ El servidor sigue desde el evento 4 (80 %), el 5 (100 %) y el 6 (`event: terminada`), y cierra. A la derecha, la anatomía de un evento en un recuadro: las líneas `id: 3`, `event: avance`, `data: {…}` y la línea en blanco que lo termina.* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-2))

SSE tiene límites que conviene conocer. Va en un solo sentido: del servidor al cliente; si el cliente necesita hablar, usa peticiones normales. Solo transporta texto. Y en HTTP/1.1 cada flujo ocupa una conexión, y los navegadores permiten pocas conexiones simultáneas por dominio (seis, en los principales), así que diez pestañas abiertas con SSE se estorban; con HTTP/2, que multiplexa muchos flujos en una conexión ([capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html)), el problema desaparece. Cuando hace falta hablar en los dos sentidos, como en un chat o un juego, la herramienta es WebSocket, que se compara con SSE en el [capítulo 19](https://aaramirez.github.io/backend/19-otras-formas-de-api.html). Para avisar el avance y el final de un trabajo, SSE alcanza y sobra: es HTTP común, pasa por los mismos proxies, usa la misma autenticación y se prueba con `curl`. Las APIs de los grandes modelos de lenguaje usan este mismo mecanismo para mandar la respuesta a medida que se genera.

*Diagrama: **Tres formas de enterarse de que el trabajo terminó.** Tres columnas, cada una con una línea de tiempo de 0 a 15 segundos y el trabajo terminando en el segundo 15. «Consulta periódica»: muchas flechas cortas del cliente al servidor, una por segundo, 15 peticiones, y la noticia llega con hasta un segundo de atraso. «SSE»: una sola petición con una conexión que queda abierta y seis flechas del servidor al cliente, una por evento, y la noticia llega al instante; quien escucha es un navegador o una app. «Webhook»: ninguna petición del cliente; al final, una sola flecha del servidor de la tienda hacia el servidor de otro sistema, firmada. Debajo de cada columna: «simple, pero desperdicia», «en vivo, para personas», «para sistemas, sin nadie mirando».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-3))

> **Laboratorio interactivo: Una conciliación de pagos larga seguida en vivo: `202`, consulta de estado y aviso por SSE**
>
> Lanza la conciliación del 2 de diciembre y elige cómo seguirla: con consulta periódica (y cada cuántos segundos preguntar) o con SSE. Mira la línea de tiempo de las peticiones, la barra de avance, cuántas peticiones hizo el cliente, cuántas fueron inútiles y con cuánto atraso se enteró del final. Corta la conexión SSE a la mitad y mira la reconexión con `Last-Event-ID`. Simulado: los cinco pasos y sus tiempos son los del proyecto con `DEMORA=3`.
>
> La conciliación `conc-0001` del 2 de diciembre: cinco pasos de 3 segundos (como el proyecto con `DEMORA=3`). Simulado, con un reloj que avanzas tú: nada corre solo.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-1

## Webhooks: el servidor llama al sistema del cliente

SSE sirve cuando del otro lado hay una persona mirando una pantalla. Pero muchas veces quien necesita enterarse es **otro sistema**: el de contabilidad, que tiene que registrar el reembolso de 181,60 USD, o el de un comercio que cobra a través de una pasarela y quiere saber cuándo se aprobó un pago. Ese sistema no tiene una pestaña abierta; es un servidor que corre solo. Para él existe el **webhook** (*webhook*): una petición HTTP que el servidor que tiene la noticia le hace al servidor que la necesita, a una URL que este registró de antemano. El término lo popularizó Jeff Lindsay en 2007, y hoy lo usan casi todas las plataformas: las pasarelas de pagos avisan los cobros, GitHub avisa los *push* y los *pull requests*, los servicios de mensajería avisan los mensajes entregados.

> **Imagínalo así.** Es la diferencia entre llamar a la tintorería todos los días para preguntar si el traje está listo, y dejarles tu número para que te llamen ellos. El webhook es la segunda opción. Pero tiene un riesgo nuevo: cuando suena el teléfono y alguien dice «soy la tintorería, su traje está listo, pase a pagar», ¿cómo sabes que es la tintorería y no un estafador? La tintorería y tú tienen que haber acordado algo de antemano: una contraseña que solo ustedes conocen.

Un webhook tiene tres momentos. La **suscripción**: el sistema receptor registra una URL (por ejemplo, la ruta `/webhooks/tienda` de su propio dominio) y los tipos de evento que le interesan, y recibe un **secreto** compartido. El **evento**: cuando ocurre algo (la conciliación termina), el emisor arma un mensaje con un identificador único y lo manda por `POST` a la URL registrada. Y la **respuesta**: el receptor contesta `2xx` si lo recibió; cualquier otra cosa, o ninguna respuesta, es un fallo, y el emisor reintentará. El cuerpo del aviso de la conciliación es pequeño, en JSON compacto:

```
{"tipo":"conciliacion.terminada","creadoEn":"2026-12-02T23:05:00-05:00","data":{"conciliacionId":"conc-0001","fecha":"2026-12-02","estado":"terminada","aReembolsar":{"monto":"181.60","moneda":"USD"}}}
```

Hay un debate de diseño sobre cuánto debe llevar el aviso. Un aviso «gordo» trae todos los datos y el receptor no necesita hacer nada más. Un aviso «flaco» (*thin event*) trae solo el tipo y el identificador, y el receptor consulta la API para obtener el estado actual; es más seguro, porque los datos sensibles no viajan a una URL de terceros, y nunca queda desactualizado si los avisos llegan en otro orden. Stripe, por ejemplo, ofrece las dos variantes. Sea cual sea el tamaño, la URL registrada es un dato que viene de afuera: un emisor que acepta cualquier URL puede terminar haciendo peticiones a su propia red interna por encargo de un atacante. Es la falsificación de peticiones del lado del servidor (SSRF), uno de los riesgos del [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html).

## Firmar con HMAC-SHA256 y verificar: secreto, marca de tiempo y repetición

El receptor expone una URL pública que cualquiera en internet puede llamar con un `POST`. Si acepta todo lo que llega, un atacante le manda un aviso falso de «reembolso aprobado» y listo. El receptor necesita comprobar dos cosas: que el mensaje lo mandó quien dice (**autenticidad**) y que nadie lo cambió en el camino (**integridad**). HTTPS protege el viaje, pero no dice quién llamó. La herramienta es un **código de autenticación de mensajes basado en hash** (*HMAC*, *Hash-based Message Authentication Code*), definido en la [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (1997): una función que toma el mensaje y el secreto compartido y produce un valor de 32 bytes (con SHA-256) que solo puede calcular quien conoce el secreto. Si cambia un solo byte del mensaje, o se usa otro secreto, el valor cambia por completo. Qué es un hash criptográfico y por qué es imposible de invertir en la práctica se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

El servicio de Diego firma siguiendo la forma de **Standard Webhooks**, una especificación abierta presentada a fines de 2023 por personas de varias empresas que emiten webhooks (Svix, Zapier, Twilio, Kong y otras) para que todos firmen igual. Usa tres cabeceras: `webhook-id` (un identificador único del mensaje), `webhook-timestamp` (la marca de tiempo, en segundos desde 1970) y `webhook-signature`. Lo que se firma no es solo el cuerpo, sino los tres datos unidos por puntos:

```
def firmar(secreto: bytes, msg_id: str, marca: int, cuerpo: bytes) -> str:
    contenido = f"{msg_id}.{marca}.".encode() + cuerpo         # id.marca.cuerpo
    mac = hmac.new(secreto, contenido, hashlib.sha256).digest()
    return "v1," + base64.b64encode(mac).decode()
```

Con el secreto de ejemplo (obviamente falso: `secreto-de-ejemplo-no-usar-en-produccion`), el identificador `msg_conc-0001-terminada`, la marca `1796270700` (el 2 de diciembre de 2026 a las 23:05 de Quito) y el cuerpo de arriba, la firma es:

```
webhook-signature: v1,Q0Hzmzc+R9x3iGAPtdJTixLPdHzUUqViB23UsNLb6+g=
```

El prefijo `v1` dice qué esquema de firma se usó: si un día hay que cambiar de algoritmo, el receptor sabe cuál verificar. El receptor hace el mismo cálculo con su copia del secreto y compara. La verificación de `webhooks.py` tiene cuatro pasos, y cada uno cierra una puerta:

1. **Que estén las tres cabeceras.** Si falta alguna, `400 faltan-cabeceras`.
2. **Que la marca sea reciente.** Si difiere del reloj del receptor en más de cinco minutos, hacia atrás o hacia adelante, `400 marca-fuera-de-tolerancia`. Esto frena el **ataque de repetición** (*replay attack*): alguien que capturó un mensaje válido de ayer no puede volver a mandarlo hoy, porque la marca es parte de lo firmado y no la puede cambiar sin romper la firma. Stripe usa la misma tolerancia de cinco minutos por defecto.
3. **Que la firma coincida, comparando en tiempo constante.** Con `hmac.compare_digest`, nunca con `==`. Una comparación común se detiene en el primer carácter distinto, y un atacante paciente puede medir esos microsegundos para adivinar la firma carácter por carácter: es un **ataque de tiempo** (*timing attack*). GitHub, en su guía para validar sus webhooks, pide lo mismo.
4. **Que el identificador no se haya visto.** Dentro de los cinco minutos, la marca no alcanza: un mensaje repetido al instante pasa. Por eso el receptor anota cada `webhook-id` y no procesa dos veces el mismo, como se ve en la última sección.

La verificación se hace sobre los **bytes crudos** del cuerpo, tal como llegaron. Si el framework del receptor lee el JSON, lo convierte en un diccionario y lo vuelve a serializar para verificar, un espacio o el orden de las claves cambian y la firma ya no coincide. Es el error más común al integrar webhooks, y la documentación de Stripe lo advierte en mayúsculas.

*Diagrama: **La firma del webhook, de un lado y del otro.** A la izquierda, el emisor; a la derecha, el receptor; arriba, entre los dos, una llave con el rótulo «secreto compartido (se entregó al suscribirse)». Del lado del emisor, tres cajas que se unen con puntos: `msg_conc-0001-terminada`, `1796270700` y el cuerpo JSON; entran, junto con la llave, a una caja «HMAC-SHA256» y sale `v1,Q0Hzmzc…6+g=`. La petición viaja con las tres cabeceras (`webhook-id`, `webhook-timestamp`, `webhook-signature`) y el cuerpo. Del lado del receptor, cuatro controles en fila, cada uno con su rechazo en naranja: «¿están las tres cabeceras?» → `faltan-cabeceras`; «¿la marca tiene menos de 5 minutos?» → `marca-fuera-de-tolerancia`; «¿la firma recalculada coincide? (`compare_digest`)» → `firma-invalida`; «¿el id es nuevo?» → «200, duplicado: no se procesa». Al final, en verde, «procesar».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-4))

Dos detalles operativos completan el cuadro. El secreto se **rota**: durante el cambio, el emisor firma con el secreto viejo y con el nuevo, y manda las dos firmas separadas por un espacio; el receptor acepta si cualquiera coincide. Así se cambia el secreto sin perder avisos. Y cada plataforma tiene su variante del mismo esquema: Stripe manda `Stripe-Signature: t=…,v1=…` y firma `marca.cuerpo`; GitHub manda `X-Hub-Signature-256: sha256=…` en hexadecimal y firma solo el cuerpo, sin marca de tiempo. Standard Webhooks existe para que esas diferencias dejen de importar.

> **Laboratorio interactivo: Firmar y verificar un webhook: altera un byte del cuerpo o la marca de tiempo y mira el rechazo**
>
> El laboratorio calcula la firma HMAC-SHA256 de verdad, en tu navegador, con los mismos valores de la demo del proyecto: con los valores iniciales obtienes la misma firma de la demo, la que empieza con `v1,Q0Hzmzc`. Cambia un carácter del cuerpo, el secreto o la marca de tiempo, adelanta el reloj del receptor o manda el mismo mensaje dos veces, y mira cuál de los cuatro controles lo rechaza y por qué.
>
> La firma se calcula de verdad en tu navegador (HMAC-SHA256 escrito en JavaScript, igual que `webhooks.py`): se firma `id.marca.cuerpo` y la firma va en base64 con el prefijo `v1,`. El secreto es de ejemplo y obviamente falso.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-2

### Práctica (en la terminal): Un webhook firmado, uno alterado, uno viejo y uno repetido

Vas a levantar el receptor de webhooks y a mandarle cuatro avisos de la conciliación con el emisor del proyecto: uno bien firmado, uno con un byte cambiado después de firmar, uno con una marca de hace diez minutos y otra vez el primero. Necesitas el proyecto con el entorno virtual activado. El receptor usa el puerto 8001 para poder convivir con el servidor de conciliaciones. En una terminal:

```
python -m cap17_asincronas_y_webhooks.receptor
```

En otra terminal, desde `pedidos-ejemplo` y con el entorno activado:

```
python -m cap17_asincronas_y_webhooks.emisor
python -m cap17_asincronas_y_webhooks.emisor --alterar
python -m cap17_asincronas_y_webhooks.emisor --marca-vieja
python -m cap17_asincronas_y_webhooks.emisor
```

1. Cada comando imprime las tres cabeceras que mandó y la respuesta del receptor.
2. Compara las marcas y las firmas de los cuatro envíos.
3. Mira en la terminal del receptor qué peticiones procesó de verdad.

**Qué observar:** el primero responde `200` con `"duplicado": false`, y el receptor imprime una línea `procesado` con el identificador `msg_conc-0001-terminada`. El segundo, `400 firma-invalida`: el emisor firmó `"181.60"` y después cambió un solo byte, a `"181.61"`, y la firma recalculada ya no coincide. El tercero, `400 marca-fuera-de-tolerancia`, con el mensaje «La marca de tiempo difiere 600 s del reloj» (o uno o dos segundos más): la firma es válida, pero vieja. El cuarto es el mismo aviso con una marca nueva: la firma vale y la marca también, pero el receptor responde `200` con `"duplicado": true` y no lo procesa otra vez. Las marcas y las firmas cambian en cada corrida porque usan la hora de tu reloj; por eso no coinciden con la del laboratorio, que usa una marca fija.

## Reintentos exponenciales y entrega al menos una vez

¿Qué hace el emisor si el receptor no contesta, o contesta `503`? No puede dejar que el aviso se pierda, porque nadie más va a decirle a contabilidad que hay 181,60 USD para reembolsar. Así que reintenta. Pero no de inmediato ni sin fin: si el receptor está caído, insistir cada segundo no lo levanta, y si está sobrecargado, lo hunde más. La solución es la misma del capítulo anterior, a otra escala de tiempo: **esperas que crecen de forma exponencial**. El `Entregador` de `emisor.py` espera, después del intento *n*, la base multiplicada por 2 elevado a *n*, más una variación al azar de hasta un 10 % para que los reintentos de muchos avisos no coincidan:

```
def espera(intento: int, base: float, rng, variacion: float = 0.1) -> float:
    return base * 2 ** intento * (1 + rng.uniform(0, variacion))
```

Con una base de 60 segundos, las esperas son de 1, 2, 4, 8… minutos, y con diez intentos el último ocurre unas 8,7 horas después del primero. Si los diez fallan, el aviso no se borra: pasa a una **cola de entregas fallidas** (*dead letter queue*), donde una persona puede revisarlo y reenviarlo, y muchas plataformas además desactivan la suscripción y le escriben al dueño. Las plataformas públicas eligen calendarios parecidos: Stripe reintenta durante hasta tres días con espera exponencial; la especificación Standard Webhooks sugiere uno que va de 5 segundos a 24 horas y termina unas 75 horas después del primer intento; GitHub, en cambio, no reintenta solo y deja el reenvío en manos del usuario. Cada intento lleva **una marca nueva y una firma nueva** (si no, a partir del quinto minuto el receptor rechazaría los reintentos por viejos), pero **el mismo `webhook-id`**, que es lo que permite reconocerlos como el mismo mensaje.

*Diagrama: **Los reintentos de un aviso, con la espera que crece.** Una línea de tiempo horizontal de 0 a 8 minutos. Cuatro intentos marcados como flechas del emisor al receptor: en 0 s, `503`; en 1,1 min, `503`; en 3,2 min, `503`; en 7,6 min, `200` en verde. Entre cada par, una llave con la espera: 1,1 min, 2,2 min y 4,4 min, cada una el doble de la anterior. Debajo de cada flecha, las cabeceras de ese intento: el mismo `webhook-id: msg_conc-0001-terminada` en las cuatro, y una `webhook-timestamp` y una firma distintas en cada una. A la derecha, una caja gris: «si fallan los 10 intentos (unas 8,7 h con base de 60 s): cola de entregas fallidas».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-5))

Ese diseño tiene una consecuencia que el receptor no puede ignorar. Supón que el receptor procesó el aviso y respondió `200`, pero el `200` se perdió, o tardó más que la paciencia del emisor (GitHub, por ejemplo, da por fallida una entrega que tarda más de 10 segundos en responder). Para el emisor, el intento falló, y reintenta. El receptor recibe el **mismo aviso dos veces**. No es un error del emisor: es la garantía de **entrega al menos una vez** (*at-least-once delivery*), la única que se puede dar sobre una red que pierde respuestas, como se vio en el capítulo 16. La entrega exactamente una vez se construye del otro lado.

> **Laboratorio interactivo: Un receptor que falla: mira la cola de reintentos y la espera que crece**
>
> Elige cuántas veces falla el receptor antes de recuperarse (o si no se recupera nunca), la espera base, el máximo de intentos y si las esperas llevan variación al azar. Mira la línea de tiempo de los intentos, la tabla con la marca, el código y la espera de cada uno, y si el aviso termina entregado o en la cola de entregas fallidas. Con los valores iniciales da las cifras de la demo del proyecto: tres `503` y un `200` a los 7,6 minutos. Simulado, con semilla fija.
>
> El emisor de `emisor.py`: después del intento *n* espera base·2^n, más hasta un 10 % al azar. Cada intento lleva el mismo `webhook-id` y una marca y una firma nuevas. Simulado, con semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-3

## El lado del receptor: responder rápido y procesar sin duplicar

Del otro lado, el receptor tiene tres obligaciones, y el `Receptor` de `receptor.py` las cumple en ese orden.

**Verificar antes de todo.** La firma, sobre los bytes crudos, antes de leer un solo campo del JSON. Un aviso que no verifica se rechaza con `400` y no toca nada más.

**Responder rápido.** El emisor espera la respuesta con un plazo corto, y si el receptor se pone a hacer el trabajo pesado (registrar el asiento contable, mandar un correo, llamar a otro sistema) antes de responder, cualquier demora se convierte en un timeout y en un reintento. La regla de todas las plataformas es la misma: anotar el aviso, ponerlo en una **cola** y responder `200` en milisegundos; el trabajo se hace después, en otro hilo o en otro proceso. El receptor del proyecto usa una `queue.Queue` y un hilo trabajador; en producción, la cola sería un broker de mensajería como los del [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html).

**No procesar dos veces.** El receptor anota cada `webhook-id` en una tabla de SQLite cuya clave primaria es justamente ese identificador. Es el mismo truco de la tabla de claves del capítulo anterior: el `INSERT` atómico decide quién llegó primero, y si el identificador ya estaba, el receptor responde `200` (para que el emisor deje de reintentar) con `"duplicado": true`, sin volver a encolarlo:

```
try:   # la clave primaria hace el trabajo: un id que ya está no entra dos veces
    self._con.execute("INSERT INTO webhooks_recibidos VALUES (?, ?)", (msg_id, self.reloj()))
except sqlite3.IntegrityError:
    return exito(200, {"webhookId": msg_id, "duplicado": True})
self._cola.put({"webhookId": msg_id, "evento": json.loads(cuerpo)})
return exito(200, {"webhookId": msg_id, "duplicado": False})
```

A este patrón se lo llama **receptor idempotente** (*idempotent receiver*), y vuelve a aparecer, con mensajes de una cola en lugar de webhooks, entre los patrones de integración del [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html). La especificación Standard Webhooks lo recomienda con estas palabras: usar el `webhook-id` como clave de idempotencia. Stripe sugiere lo mismo con los identificadores de sus eventos, y agrega otra advertencia que el receptor tiene que respetar: los avisos no llegan necesariamente en orden. Un `pago.reembolsado` puede llegar antes que el `pago.aprobado` del mismo pago, y el receptor no debe suponer lo contrario; si el orden importa, consulta el estado actual en la API.

*Diagrama: **El receptor: verificar, anotar, responder y procesar después.** De izquierda a derecha, un aviso entra por `POST /webhooks/tienda`. Primera caja: «verificar la firma sobre los bytes crudos»; si falla, salida naranja `400`. Segunda caja: «`INSERT` del `webhook-id` en `webhooks_recibidos` (clave primaria)»; si ya existía, salida gris «`200` duplicado: no se encola». Tercera caja: «poner en la cola» y, en paralelo, la respuesta `200` en verde con el rótulo «en milisegundos». Debajo, separado por una línea punteada, el hilo trabajador que toma de la cola y hace el trabajo lento: «registrar el reembolso de 181.60». Al pie, un reloj: «el emisor espera unos segundos; el trabajo puede tardar lo que haga falta».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-6))

### Práctica (en la terminal): Un receptor que se cae tres veces, y la prueba roja del receptor ingenuo

Vas a ver los reintentos de verdad, con esperas cortas para no aburrirte: un receptor que responde `503` a las tres primeras peticiones y un emisor que reintenta con una base de un segundo. Después correrás la demo, las pruebas y la prueba roja del capítulo. Necesitas el proyecto con el entorno virtual activado; si el receptor de la práctica anterior sigue levantado, detenlo con Ctrl+C. En la primera terminal:

```
# Windows (PowerShell)
$env:FALLAR_PRIMERAS = "3"
python -m cap17_asincronas_y_webhooks.receptor

# macOS y Linux
FALLAR_PRIMERAS=3 python -m cap17_asincronas_y_webhooks.receptor
```

En la segunda:

```
python -m cap17_asincronas_y_webhooks.emisor --reintentos
python -m cap17_asincronas_y_webhooks.demo
python -m pytest cap17_asincronas_y_webhooks
python -m pytest cap17_asincronas_y_webhooks/rojo_receptor_ingenuo.py
```

1. Mientras corre el primer comando, mira las dos terminales a la vez.
2. En la demo, compara el caso 4 con lo que acabas de ver: es lo mismo con una base de 60 segundos.
3. Las pruebas deberían terminar con `19 passed`; lee el mensaje de error de la prueba roja.

**Qué observar:** el emisor imprime tres líneas `503` con esperas de unos 1, 2 y 4 segundos (un poco más, por la variación al azar), y `intento 4: 200` con `entregado`; en la terminal del receptor aparecen tres `503`, un `200` y una sola línea `procesado`. En la demo, el mismo caso con base de 60 segundos entrega a los 7,6 minutos, y el receptor que nunca se recupera agota sus 10 intentos en 8,7 horas y deja el aviso en la cola de entregas fallidas. La prueba roja falla con `AssertionError: procesado 2 veces`: un receptor que verifica bien la firma pero no anota los identificadores procesa dos veces el mismo aviso reenviado.

> **Un caso real.** Las pasarelas de pagos dependen tanto de los webhooks que los tratan como parte del contrato de su API, y su documentación pública es una buena lista de lo que sale mal en la práctica. Stripe pide verificar la firma con el cuerpo sin modificar, responder `2xx` rápido y antes de cualquier lógica compleja, procesar los eventos con una cola asíncrona para aguantar los picos (como el comienzo de mes, cuando se renuevan todas las suscripciones), anotar los identificadores de los eventos para descartar duplicados y no depender del orden de llegada. También documenta qué pasa si no se cumple: reintentos durante hasta tres días y, si siguen fallando, avisos al dueño de la cuenta. Es el mismo contrato que Diego implementó en pequeño para el aviso de la conciliación: firma, respuesta rápida, cola y receptor idempotente.

## Lo que te llevas

**Trabajo largo como recurso con estado, y avisos firmados que se reintentan.** Una operación que tarda más de lo que una conexión HTTP puede esperar se acepta con `202 Accepted`, que no promete el resultado, y un `Location` que apunta a un recurso de estado. El cliente puede consultarlo periódicamente, al ritmo que sugiere `Retry-After`, o escucharlo en vivo con Server-Sent Events: una respuesta `text/event-stream` que no termina, con eventos numerados que el navegador retoma solo gracias a `Last-Event-ID`. Cuando quien necesita la noticia es otro sistema, el servidor lo llama con un webhook, firmado con HMAC-SHA256 sobre el identificador, la marca de tiempo y el cuerpo; el receptor verifica sobre los bytes crudos, compara en tiempo constante, rechaza las marcas de más de cinco minutos y anota los identificadores. El emisor reintenta con esperas que se duplican, con el mismo identificador y una firma nueva, hasta entregar o mandar el aviso a la cola de entregas fallidas: entrega al menos una vez, que el receptor idempotente convierte en un solo efecto. En el capítulo siguiente, esa misma API se mira con ojos de atacante.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre responder `201 Created` y `202 Accepted` a un `POST`?**
  Respuesta: El `201` dice que el recurso ya existe, en la URL de `Location`. El `202` dice que el trabajo fue aceptado pero no terminó, y no promete que vaya a salir bien; su `Location` apunta a un recurso de estado para seguirlo.
- **¿Para qué sirve el campo `id` de un evento SSE?**
  Respuesta: Para retomar después de un corte: el navegador se reconecta solo y manda `Last-Event-ID` con el último identificador recibido, y el servidor sigue desde el siguiente sin que el cliente pierda eventos.
- **¿Por qué en la firma del webhook entra la marca de tiempo y no solo el cuerpo?**
  Respuesta: Para frenar los ataques de repetición: como la marca es parte de lo firmado, nadie puede cambiarla sin romper la firma, y el receptor rechaza las marcas de más de cinco minutos.
- **¿Por qué se compara la firma con `hmac.compare_digest` y no con `==`?**
  Respuesta: Porque `==` se detiene en el primer carácter distinto, y midiendo esos tiempos un atacante puede adivinar la firma de a un carácter. `compare_digest` tarda lo mismo sea cual sea la diferencia.
- **Si el receptor procesó el aviso y respondió `200`, ¿por qué puede recibirlo otra vez?**
  Respuesta: Porque el `200` pudo perderse o llegar tarde, y para el emisor eso es un intento fallido que reintenta. La entrega es al menos una vez; por eso el receptor anota el `webhook-id` y no procesa los duplicados.
- **¿Por qué el receptor responde antes de hacer el trabajo pesado?**
  Respuesta: Porque el emisor espera la respuesta con un plazo corto: si el trabajo tarda, se agota el plazo y llega un reintento. Anotar, encolar y responder en milisegundos evita esos reintentos, y el trabajo se hace después.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «long polling» y en qué se diferencia de la consulta periódica y de SSE?
   Pista: busca «long polling vs server-sent events».
2. ¿Por qué en HTTP/1.1 los navegadores limitan las conexiones simultáneas a un mismo dominio, y cuál es el límite en los principales navegadores?
   Pista: busca «max connections per host browser HTTP/1.1».
3. ¿Qué es una firma asimétrica con Ed25519 y qué ventaja tendría sobre HMAC para firmar webhooks?
   Pista: busca «Standard Webhooks asymmetric signatures v2a».
4. ¿Qué es NTP y por qué la verificación por marca de tiempo exige que los relojes del emisor y del receptor estén sincronizados?
   Pista: busca «Network Time Protocol clock skew».
5. ¿Cómo funciona la especificación CloudEvents de la CNCF y qué cabeceras define para describir un evento en HTTP?
   Pista: busca «CloudEvents HTTP binding».

## Para saber más

### Para saber más

- [RFC 9110, sección 15.3.3: 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted) · la definición del código y de lo que debe traer su respuesta, en inglés
- [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) · la sección del estándar HTML que define text/event-stream, EventSource y Last-Event-ID, en inglés
- [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) · la especificación: cabeceras, contenido firmado, rotación de secretos y calendario de reintentos, en inglés
- [Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks) · la guía de Stripe: firma, tolerancia de la marca, reintentos, duplicados y orden de llegada, en inglés
- [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) · cómo verifica GitHub la cabecera X-Hub-Signature-256 y por qué comparar en tiempo constante, en inglés
