---
titulo: "HTTP a fondo"
curso: "Backend y APIs"
posicion: "Capítulo 02 de 25"
url: https://aaramirez.github.io/backend/02-http-a-fondo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# HTTP a fondo

*HTTP no es solo el sobre que lleva el JSON de un lado a otro: trae un vocabulario completo, y cada palabra tiene un significado que los navegadores, los proxies y las bibliotecas respetan. Este capítulo recorre ese vocabulario con el servicio de pedidos de Tienda Ejemplo: qué promete cada método, qué cabeceras importan, qué dice cada familia de códigos de estado, cómo se evita mandar dos veces el mismo pedido con ETag y 304, qué protege cada atributo de una cookie, y qué cambió de HTTP/1.1 a HTTP/2 y HTTP/3. La idea que lo une todo: usar la semántica de HTTP en lugar de inventar una propia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/02-http-a-fondo.html.

## Anatomía de un mensaje HTTP

En el capítulo 1, Diego Paz escribió la versión cero del servicio de pedidos de Tienda Ejemplo y vio la petición cruda: una línea de inicio, unas cabeceras, una línea vacía y un cuerpo. Con eso alcanza para que el servidor conteste. Pero un servicio que otros sistemas usan necesita más que contestar: necesita que la web sepa si puede guardar la respuesta, que la app sepa si puede repetir una petición que se cortó, que el servicio de envíos sepa si un error es suyo o del servidor. Todo eso ya está resuelto en HTTP, y la regla de este capítulo es aprovecharlo.

> **Imagínalo así.** Piensa en el correo postal. Una carta no es solo el papel de adentro: el sobre tiene la dirección del destinatario, la del remitente, el franqueo, a veces un sello de «certificado» o «frágil». El cartero nunca abre la carta, pero lee el sobre y actúa según lo que dice: si es certificado, pide firma; si es frágil, no la tira al montón. Las cabeceras de HTTP son el sobre. Los proxies, las cachés y los navegadores que están en el camino no leen el JSON, pero leen las cabeceras y actúan según ellas. Si el servidor escribe mal el sobre, el cartero hace lo incorrecto aunque la carta esté perfecta.

Todo empieza con una **URL** (*Uniform Resource Locator*, localizador uniforme de recursos). En la URL del pedido de Renata en producción, `https://www.tienda.ejemplo.com/api/v1/pedidos/59521?campos=total`, cada parte va a un lugar distinto del mensaje. El **esquema** (*scheme*) `https` dice el protocolo y que la conexión va cifrada. El **host** `www.tienda.ejemplo.com` dice a qué máquina conectarse (después de preguntarle al DNS su dirección) y viaja también dentro del mensaje, en la cabecera `Host`, para que un mismo servidor pueda atender varios sitios. El puerto no se escribe porque `https` usa el 443 por defecto. La **ruta** (*path*) `/api/v1/pedidos/59521` y la **cadena de consulta** (*query string*) `?campos=total` van juntas en la línea de inicio.

*Diagrama: **De la URL al mensaje.** Arriba, la URL de producción del pedido 59521, partida en cuatro tramos de color: esquema, host, ruta y consulta. Flechas bajan desde cada tramo hasta dónde termina. El esquema y el host van a la conexión (una caja gris: DNS, TCP al puerto 443 y TLS), que se arma antes de mandar un solo byte de HTTP. La ruta y la consulta van a la línea de inicio, `GET /api/v1/pedidos/59521?campos=total HTTP/1.1`. El host aparece otra vez, en la cabecera `Host`. Debajo del mensaje, las cuatro partes ya conocidas del capítulo 1, con las cabeceras agrupadas por tipo: las de la petición (`Accept`, `Authorization`), las del cuerpo (`Content-Type`, `Content-Length`) y las de la respuesta (`ETag`, `Cache-Control`, `Location`).* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-1))

Las cabeceras se agrupan en las de la **petición**, las del **contenido** (en los dos sentidos) y las de la **respuesta**, como muestra la figura. Desde junio de 2022, la semántica de HTTP, lo que significan los métodos, las cabeceras y los códigos, está en un documento propio, el [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), separada de la forma en que cada versión pone los bytes en el cable ([RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) para HTTP/1.1, [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) para HTTP/2 y [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) para HTTP/3). Es una separación útil para pensar: todo lo que este capítulo dice sobre métodos, cabeceras y códigos vale igual para las tres versiones.

En la carpeta del capítulo, el servidor de la versión cero crece: `cap02_http_a_fondo/servidor.py` toma los datos y el total en `Decimal` del capítulo 1 y agrega todo lo que este capítulo explica. Lo primero se ve en una sola línea: `protocol_version = "HTTP/1.1"`. La versión cero contestaba `HTTP/1.0` y cerraba la conexión después de cada respuesta; con HTTP/1.1 la conexión queda abierta para la siguiente petición (la **conexión persistente**, *persistent connection* o *keep-alive*), y a cambio el servidor tiene que decir siempre el largo exacto del cuerpo. Si no, el cliente no sabría dónde termina una respuesta y empieza la siguiente.

> **Laboratorio interactivo: Inspector de una petición real: cabeceras, cuerpo y tiempos, campo por campo**
>
> Toca cada línea de la petición y de la respuesta del pedido 59521 para ver qué significa y quién la usa. Abajo, compara los tiempos de la misma consulta en tu propia máquina (medidos con `curl`) y contra una tienda en otro país (simulados): cuánto se va en el DNS, en conectar, en el cifrado, en esperar al servidor y en descargar.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-1

### Práctica (en la terminal): Mira el mensaje completo y sus tiempos con `curl`

Vas a levantar el servidor del capítulo y mirar con `curl` cada línea que va y que vuelve, y después cuánto tarda cada fase. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la descarga y la instalación están en la primera práctica del capítulo 1). En la primera terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap02_http_a_fondo.servidor
```

En la segunda terminal:

```
# Windows (PowerShell)
curl.exe -v http://127.0.0.1:8000/pedidos/59521
curl.exe -s -o NUL -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://127.0.0.1:8000/pedidos/59521
curl.exe -s -o NUL -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://localhost:8000/pedidos/59521

# macOS y Linux
curl -v http://127.0.0.1:8000/pedidos/59521
curl -s -o /dev/null -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://127.0.0.1:8000/pedidos/59521
curl -s -o /dev/null -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://localhost:8000/pedidos/59521
```

1. En la salida de `-v`, las líneas con `>` son las que manda `curl` y las que tienen `<` las que vuelven. Encuentra la línea de inicio, la línea de estado y las cabeceras `ETag` y `Cache-Control`.
2. Compara los tiempos de `127.0.0.1` y de `localhost`.

**Qué observar:** la respuesta dice `HTTP/1.1 200 OK`, `Content-Length: 323`, `ETag: "f84e849dd0c1af30"` y `Cache-Control: private, no-cache`, y al final `curl` avisa que deja la conexión abierta (*left intact*): es la conexión persistente. Con `127.0.0.1`, en la máquina del autor, todo tarda alrededor de 1 milisegundo. Con `localhost` en Windows, conectar puede tardar unos 200 ms: `curl` prueba primero la dirección IPv6 `::1`, donde el servidor no escucha (solo abrió `127.0.0.1`), espera el rechazo y recién entonces prueba IPv4. En macOS y Linux esa espera no suele aparecer. Detén el servidor con Ctrl+C.

## Métodos y sus propiedades: seguros e idempotentes

El método es el verbo de la petición, y HTTP no solo le da un nombre: le da propiedades que todos los que están en el camino conocen y aprovechan. Dos importan más que el resto.

Un método es **seguro** (*safe*) si no le pide al servidor cambiar nada. `GET` y `HEAD` lo son: leer un pedido no lo modifica. Por eso un navegador puede precargar un enlace, un buscador puede recorrer un sitio y una caché puede repetir una consulta sin preguntar a nadie. Un método es **idempotente** (*idempotent*) si hacerlo dos veces deja el servidor igual que hacerlo una. `PUT` (reemplazar un recurso completo) y `DELETE` (borrarlo) lo son: borrar el mismo pedido dos veces deja el pedido igual de borrado. `POST` no lo es: crear un pedido dos veces crea dos pedidos.

> **Imagínalo así.** Es la diferencia entre el botón del ascensor y la máquina de café. Apretar diez veces el botón del piso 5 deja el ascensor yendo al piso 5, igual que apretarlo una vez: es idempotente. Apretar diez veces el botón de la máquina de café te da diez cafés: no lo es. Y mirar por la ventanilla cuántos cafés quedan no cambia nada: eso es seguro.

*Diagrama: **Los métodos y sus propiedades.** Una tabla de ocho filas (`GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`, `DELETE`, `POST` y `PATCH`) y cuatro columnas: seguro, idempotente, cacheable y un ejemplo en el servicio de pedidos. Las celdas con «sí» van en verde y las que dicen «no», en naranja. Una llave agrupa las cuatro primeras filas: los seguros, que también son idempotentes. Otra agrupa `PUT` y `DELETE`: idempotentes sin ser seguros, que se pueden reintentar. Abajo, `POST` y `PATCH`, sin ninguna de las dos propiedades, con una nota: si la respuesta a un `POST /pedidos/{pedidoId}/pagos` se pierde, reintentar a ciegas puede cobrar dos veces; el capítulo 16 lo resuelve con la cabecera `Idempotency-Key`.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-2))

La nota de la figura es la razón práctica de todo esto. Las redes pierden respuestas. Cuando la app de Renata manda una petición y no recibe nada, no sabe si la petición se perdió de ida (el servidor nunca la vio) o de vuelta (el servidor la hizo y la respuesta se perdió). Si la petición era idempotente, la solución es simple: repetirla, porque repetirla no hace daño. Por eso las bibliotecas de clientes HTTP y muchos proxies reintentan solos los `GET`, `PUT` y `DELETE`, y nunca los `POST`. El pago de un pedido es un `POST`, y es exactamente el caso donde un reintento ciego cobra dos veces; el capítulo 16 lo hace idempotente con una clave que manda el cliente.

Que un método sea seguro o idempotente es una **promesa del servidor**, no algo que HTTP verifique. Nada impide escribir un `GET /pedidos/59521/cancelar` que cancele el pedido, y es un error clásico: el día que un navegador precarga ese enlace, o un rastreador recorre el sitio, los pedidos se cancelan solos. El [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo dice así: el servidor puede hacer otras cosas al atender un `GET` (escribir en el registro, contar visitas), pero el cliente no pidió esos efectos y no es responsable de ellos. Quien diseña la API es responsable de que cada ruta respete el significado de su método.

Dos pares de métodos se confunden seguido. `PUT` y `PATCH`: `PUT` reemplaza el recurso completo con lo que se envía (si falta un campo, ese campo queda vacío), mientras que `PATCH`, agregado en 2010 por el [RFC 5789](https://www.rfc-editor.org/rfc/rfc5789), cambia solo una parte. `POST` y `PUT`: los dos pueden crear, pero con `PUT` el cliente elige la dirección del recurso (`PUT /pedidos/59600`) y con `POST` la elige el servidor (`POST /pedidos` devuelve el número nuevo). En el servicio de pedidos el número lo asigna el servidor, así que se crea con `POST`. El proyecto trae la tabla completa en `cap02_http_a_fondo/metodos.py`; `python -m cap02_http_a_fondo.metodos` la imprime.

## Cabeceras que importan: `Content-Type`, `Accept`, `Authorization`, `Location`

HTTP define decenas de cabeceras, y las APIs usan pocas a diario. Estas cuatro aparecen en casi todas las peticiones del curso.

**`Content-Type`** dice qué hay en el cuerpo, con un **tipo de medio** (*media type*, antes llamado tipo MIME): `application/json; charset=utf-8` es JSON en UTF-8, `text/html` es una página, `multipart/form-data` es un formulario con archivos. Va en la respuesta y también en la petición, cuando trae cuerpo. El servidor del capítulo exige que el pedido nuevo llegue como `application/json`; si llega otra cosa, responde `415 Unsupported Media Type` con el código `tipo-no-soportado`. No adivina: si el cliente se equivocó de formato, es mejor que se entere.

**`Accept`** es la otra mitad de esa conversación: el cliente dice qué formatos puede recibir, en orden de preferencia, con un peso `q` entre 0 y 1. `Accept: text/html, application/json;q=0.9` quiere decir «prefiero HTML, pero JSON también me sirve». A ese intercambio se le llama **negociación de contenido** (*content negotiation*). El servicio de pedidos solo sabe responder JSON, así que acepta `application/json`, `application/*` y `*/*`; ante un `Accept: text/html` responde `406 Not Acceptable`, con el código `formato-no-disponible`.

**`Authorization`** lleva las credenciales de quien pide. La forma más común en una API es `Authorization: Bearer <token>`: «el portador de este token tiene permiso». El servidor lo revisa antes de hacer nada, y si falta o no sirve responde `401 Unauthorized` con una cabecera `WWW-Authenticate` que dice cómo autenticarse. Qué es un token, cómo se emite, cómo se verifica y la diferencia entre autenticar y autorizar están en el capítulo 11. Aquí importa una regla: la cabecera `Authorization` nunca se guarda en una caché compartida, y quien la registra completa en un log está guardando una llave.

**`Location`** acompaña a la respuesta que crea un recurso: `201 Created` con `Location: /pedidos/60234` le dice al cliente dónde quedó lo que acaba de crear, sin que tenga que adivinar el número. También acompaña a las redirecciones de la familia 3xx, donde dice adónde ir. El `POST /pedidos` del servidor del capítulo lo hace así:

```
POST /pedidos HTTP/1.1
Content-Type: application/json

{"clienteId": 1042, "lineas": [{"productoId": 40, "cantidad": 1}, {"productoId": 61, "cantidad": 1}]}

HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Content-Length: 325
Location: /pedidos/60234

{"data": {"pedidoId": 60234, "clienteId": 1042, "creadoEn": "2026-12-02T20:20:08-05:00", "estado": "creado", ..., "total": {"monto": "90.80", "moneda": "USD"}}}
```

Es el pedido nuevo de Renata, el 60234: una cafetera modelo A y una olla modelo E, 90,80 dólares, en estado `creado`, con la fecha en ISO 8601 y su zona (`-05:00`). Un pedido que llega con datos malos recibe otra respuesta: `422 Unprocessable Content`, con el código `pedido-invalido` y una lista `detalles` que dice qué campo falló y por qué. Los nombres de las cabeceras van con mayúsculas por costumbre, pero no las distinguen. Y las cabeceras que una aplicación inventa ya no llevan el prefijo `X-` que se usó durante años: el [RFC 6648](https://www.rfc-editor.org/rfc/rfc6648), de 2012, recomendó dejarlo, aunque muchas siguen vivas por historia, como la `X-Trace-Id` del capítulo 1.

## Las familias de códigos de estado: 2xx, 3xx, 4xx y 5xx

El código de estado es lo primero que un programa mira de una respuesta, antes que el cuerpo. Son tres dígitos, y el primero dice la familia. La regla que más sirve es saber **de quién es la culpa**: un 4xx dice «el problema está en tu petición; si la repites igual, va a fallar igual», y un 5xx dice «el problema es mío; quizás más tarde funcione».

*Diagrama: **Las familias de códigos de estado.** Cinco columnas, una por familia, cada una con su color y una frase. 1xx «sigue, que voy» (`100 Continue`, `103 Early Hints`). 2xx «salió bien» (`200 OK`, `201 Created` con `Location`, `204 No Content`). 3xx «busca en otro lado» (`301` y `308` para mudanzas definitivas, `302` y `307` para temporales, `304 Not Modified`). 4xx «el problema está en tu petición» (`400`, `401`, `403`, `404`, `405`, `406`, `409`, `415`, `422`, `429`). 5xx «el problema es mío» (`500`, `502`, `503`, `504`). Debajo de cada familia, qué hace un cliente bien escrito: seguir, usar el cuerpo, seguir el `Location` o usar la copia, corregir la petición antes de repetirla, y reintentar más tarde con espera creciente solo si la operación es idempotente.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-3))

En la familia 4xx hay tres pares que conviene distinguir. **401 y 403**: `401 Unauthorized` (pese al nombre) quiere decir «no sé quién eres», y `403 Forbidden` quiere decir «sé quién eres y no tienes permiso». **404 y 405**: el capítulo 1 ya los separó: la ruta no existe, o existe con otros métodos. **400 y 422**: `400 Bad Request` es para una petición que no se pudo ni leer (un JSON roto), y `422 Unprocessable Content` para una que se leyó bien pero tiene datos que no cumplen las reglas (un `clienteId` que es texto). Y dos códigos que llegan más adelante en el curso: `409 Conflict`, cuando la petición choca con el estado actual (pagar un pedido ya cancelado), y `429 Too Many Requests`, cuando un cliente se pasa del límite de peticiones (capítulo 18).

En la familia 5xx, la diferencia está en quién falló. `500 Internal Server Error` es el error inesperado del propio servicio, el que el borde del capítulo 1 atrapa y registra con su `traceId`. Los otros tres los suele poner algo que está delante del servicio, como un proxy o un *gateway*: `502 Bad Gateway` (el servicio de atrás respondió algo que no se entiende), `503 Service Unavailable` (está sobrecargado o en mantenimiento, a veces con una cabecera `Retry-After`) y `504 Gateway Timeout` (no respondió a tiempo). Los capítulos 22 y 23 vuelven sobre ellos, porque son los que disparan los reintentos y los *circuit breakers*.

El error más común con los códigos es no usarlos: responder `200 OK` a todo y poner `{"success": false}` dentro del cuerpo. Parece inofensivo y no lo es: la caché guarda el error como si fuera un éxito, el monitoreo cuenta cero fallas y cada cliente tiene que leer el cuerpo para saber si salió bien. Los lineamientos de este curso, desde el capítulo 1, dicen lo contrario: el código de estado dice cómo salió, el éxito va en `{"data": ...}` sin campos como `success`, y el error va en el sobre `{"error": {...}, "traceId": "..."}`.

## Caché: `Cache-Control`, `ETag` y peticiones condicionales

La respuesta más rápida es la que no se pide. Una **caché** (*cache*) guarda una copia de una respuesta para reusarla después sin volver al servidor. Hay cachés en el navegador de Renata, en los proxies de la empresa donde trabaja, en la red de distribución de contenido que la tienda pone delante de su web. Todas siguen el [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111), y todas obedecen a una cabecera que pone el servidor: **`Cache-Control`**. Sus valores más usados:

| Valor | Qué le dice a las cachés |
|---|---|
| `max-age=60` | la copia sirve por 60 segundos sin preguntar |
| `no-cache` | puedes guardarla, pero antes de usarla pregúntame si sigue vigente |
| `no-store` | no la guardes en ningún lado (datos sensibles) |
| `private` | solo la caché del navegador; nunca una compartida, porque es de una persona |
| `public` | cualquier caché, también las compartidas |

El pedido de Renata es suyo, y cambia (pasa de `creado` a `pagado`, a `enviado`), así que el servidor del capítulo responde `Cache-Control: private, no-cache`: el navegador puede guardarlo, pero tiene que preguntar antes de usarlo. Preguntar sigue costando una ida y vuelta, pero no tiene por qué costar el cuerpo completo. Para eso existe el **ETag** (*entity tag*, etiqueta de la entidad): una huella de la versión de la respuesta. El servidor del capítulo la calcula con los primeros 16 caracteres del SHA-256 del cuerpo, y la del pedido 59521 es `"f84e849dd0c1af30"`. Mientras el pedido no cambie, la huella es la misma.

*Diagrama: **La petición condicional y el 304.** Tres participantes: el navegador, su caché y el servicio de pedidos, con el tiempo hacia abajo. ① El navegador pide `GET /pedidos/59521`; la caché está vacía. ② El servidor responde `200 OK` con los 323 bytes del cuerpo, `ETag: "f84e849dd0c1af30"` y `Cache-Control: private, no-cache`. ③ La caché guarda la copia con su ETag. ④ Más tarde, el navegador pide lo mismo; la caché no puede usar la copia sin preguntar (`no-cache`), así que manda `GET` con `If-None-Match: "f84e849dd0c1af30"`. ⑤ El servidor calcula la huella actual, ve que coincide y responde `304 Not Modified`, sin cuerpo. ⑥ La caché entrega su copia. Abajo, una variante en naranja: si el pedido hubiera cambiado, la huella no coincidiría y el paso ⑤ sería un `200` con el cuerpo nuevo y otro ETag.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-4))

La pregunta del paso ④ es una **petición condicional** (*conditional request*): «dámelo solo si no es este». La cabecera `If-None-Match` lleva el ETag que el cliente ya tiene, y si coincide con el actual, el servidor responde **`304 Not Modified`** sin cuerpo: «lo que tienes sigue vigente». En el pedido de Renata el ahorro es pequeño (323 bytes), pero en una lista de mil pedidos, consultada cada pocos segundos por el servicio de envíos, es la diferencia entre mandar megabytes y mandar unas cabeceras. HTTP tiene también la versión por fecha, `Last-Modified` con `If-Modified-Since`, menos precisa porque solo distingue segundos.

El mismo ETag sirve para otra cosa, que el curso usa más adelante: evitar que dos personas se pisen. Con `If-Match: "f84e849dd0c1af30"` en un `PUT`, el cliente dice «cambia el pedido solo si sigue siendo la versión que yo vi»; si alguien lo cambió en el medio, el servidor responde `412 Precondition Failed`. Es el **control de concurrencia optimista** (*optimistic concurrency control*) hecho con cabeceras. Un ETag puede ser **fuerte** (`"f84e…"`, idéntico byte a byte) o **débil** (`W/"f84e…"`, equivalente en significado), y para comparar en `If-None-Match` los dos sirven.

> **Laboratorio interactivo: Caché en acción: repite la consulta de un pedido con `ETag` y mira llegar el 304**
>
> Consulta el pedido varias veces y mira qué viaja en cada intento: la primera vez llega el cuerpo completo con su ETag, y después la caché pregunta con `If-None-Match` y recibe un 304 sin cuerpo. Cambia el `Cache-Control` y deja pasar el tiempo para ver cuándo la caché ni siquiera pregunta. Con el pedido nuevo de Renata, aprueba el pago y mira cómo cambia la huella.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-2

### Práctica (en la terminal): El 304 con `curl`: guardar el ETag y preguntar con él

Vas a hacer a mano lo que hace la caché del navegador. Necesitas el servidor del capítulo corriendo en otra terminal (`python -m cap02_http_a_fondo.servidor`). `curl` sabe guardar el ETag en un archivo y mandarlo en `If-None-Match`, así no hay que pelear con las comillas de cada terminal. Desde la carpeta `pedidos-ejemplo`:

```
# Windows (PowerShell)
curl.exe -s -o NUL --etag-save etag.txt http://127.0.0.1:8000/pedidos/59521
Get-Content etag.txt
curl.exe -i --etag-compare etag.txt http://127.0.0.1:8000/pedidos/59521
curl.exe -I http://127.0.0.1:8000/pedidos/59521

# macOS y Linux
curl -s -o /dev/null --etag-save etag.txt http://127.0.0.1:8000/pedidos/59521
cat etag.txt
curl -i --etag-compare etag.txt http://127.0.0.1:8000/pedidos/59521
curl -I http://127.0.0.1:8000/pedidos/59521
```

1. Anota el ETag que quedó guardado en `etag.txt`.
2. Compara la respuesta del tercer comando con la del capítulo 1: qué falta.
3. El cuarto comando es un `HEAD`: compáralo con un `GET`.

**Qué observar:** `etag.txt` tiene `"f84e849dd0c1af30"`, el mismo valor que muestra el laboratorio, porque la huella sale del cuerpo y el cuerpo es el mismo en todas las máquinas. La respuesta condicional es `HTTP/1.1 304 Not Modified`, con el `ETag` y el `Cache-Control` pero sin `Content-Type`, sin `Content-Length` y sin cuerpo: no viajó ni un byte del pedido. El `HEAD` responde `200 OK` con las mismas cabeceras que el `GET`, incluido `Content-Length: 323`, y sin cuerpo: sirve para preguntar cuánto pesa algo o si cambió, sin descargarlo. Borra `etag.txt` al terminar.

## Cookies: atributos `Secure`, `HttpOnly` y `SameSite`

HTTP no tiene memoria: cada petición llega sola, y el servidor no sabe si la anterior vino de la misma persona. Para que una tienda recuerde el carrito, o que Renata ya inició sesión, hace falta que el navegador mande algo en cada petición que la identifique. Eso es una **cookie** (literalmente «galleta»): un par nombre y valor que el servidor pide guardar con la cabecera `Set-Cookie`, y que el navegador devuelve solo, en la cabecera `Cookie`, en cada petición siguiente al mismo sitio. Lou Montulli las inventó en Netscape en 1994; la norma vigente es el [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265), de 2011, y hay una revisión en curso.

*Diagrama: **Una cookie de sesión, ida y vuelta.** Dos participantes, el navegador de Renata y la web de la tienda. ① Renata inicia sesión. ② El servidor responde con `Set-Cookie: sesion=…; HttpOnly; Max-Age=1800; Path=/; SameSite=Lax; Secure`. ③ El navegador la guarda junto con sus atributos. ④ En cada petición siguiente al mismo sitio manda solo `Cookie: sesion=…`, sin atributos. A la derecha, los atributos con un candado cada uno y lo que impiden: `Secure`, que alguien la lea en una red Wi-Fi abierta; `HttpOnly`, que un script inyectado la robe con `document.cookie`; `SameSite=Lax`, que otro sitio dispare peticiones con ella por debajo; `Max-Age=1800`, que una sesión olvidada viva para siempre. Abajo, en naranja, un sitio ajeno que intenta un `POST` a la tienda: con `SameSite=Lax` la cookie no viaja.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-5))

Una cookie de sesión es, en la práctica, una llave: quien la tiene, entra como Renata. Por eso sus atributos importan tanto, y los tres del título son los que nunca deberían faltar en una cookie de sesión:

- **`Secure`**: la cookie solo viaja por HTTPS. Sin él, cualquiera que escuche una red Wi-Fi abierta la ve pasar en texto plano.
- **`HttpOnly`**: el JavaScript de la página no la puede leer con `document.cookie`. Si un atacante logra inyectar un script en la tienda (el ataque llamado XSS), no puede llevarse la sesión.
- **`SameSite`**: decide si la cookie viaja en peticiones que nacen en otro sitio. Con `Strict`, nunca; con `Lax`, solo cuando el usuario navega hacia la tienda haciendo clic en un enlace, no en un `POST`, un `fetch` o un `iframe` disparados desde otra página; con `None`, siempre, y entonces exige `Secure`. Desde Chrome 80, de febrero de 2020, una cookie sin `SameSite` se trata como `Lax`. Es la principal defensa contra el ataque CSRF, en el que una página ajena hace que el navegador mande una petición a la tienda con la sesión de Renata.

Otros atributos completan la cookie: `Max-Age` o `Expires` dicen cuándo vence (sin ellos, muere al cerrar el navegador), `Path` y `Domain` dicen a qué rutas y sitios viaja. El proyecto arma una con todos los recomendados: `python -m cap02_http_a_fondo.cookies` imprime la línea `Set-Cookie` completa, lo que el navegador devuelve y para qué sirve cada atributo. Cómo se atacan las sesiones y cómo funcionan XSS y CSRF desde el lado del atacante está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), capítulos 7 y 8. Cómo nació la sesión con cookies en la historia de la web está en [Aplicaciones web, capítulo 3](https://aaramirez.github.io/aplicaciones-web/03-soluciones-del-servidor.html). Y si conviene una sesión con cookie o un token en la cabecera `Authorization` es una decisión que el capítulo 11 de este curso toma con calma.

## HTTP/1.1, HTTP/2 y HTTP/3: conexiones, multiplexado y QUIC (las redes por debajo están en el curso del telco)

Todo lo anterior es semántica, y vale igual para las tres versiones de HTTP que conviven hoy. Lo que cambia entre ellas es cómo viajan los mensajes, y eso se nota en la velocidad, sobre todo en redes lentas o lejanas.

**HTTP/1.1** ([RFC 2068](https://www.rfc-editor.org/rfc/rfc2068) en 1997, [RFC 2616](https://www.rfc-editor.org/rfc/rfc2616) en 1999) manda texto, una petición a la vez por conexión. La conexión persistente evita abrir una conexión nueva para cada petición, pero en cada una hay que esperar la respuesta completa antes de mandar la siguiente: si la primera es lenta, las demás esperan detrás. A eso se le llama **bloqueo de cabeza de línea** (*head-of-line blocking*). La salida práctica fue abrir varias conexiones a la vez al mismo sitio: los navegadores abren hasta seis.

**HTTP/2** ([RFC 7540](https://www.rfc-editor.org/rfc/rfc7540) en 2015, revisado como [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) en 2022) nació del protocolo experimental SPDY que Google presentó en 2009. Cambia el texto por **tramas binarias** (*binary frames*) y mete muchas conversaciones, llamadas **flujos** (*streams*), en una sola conexión TCP, intercalando sus trozos: es el **multiplexado** (*multiplexing*). Una página con 30 imágenes ya no necesita seis conexiones ni esperar en fila: pide las 30 de una vez por la misma conexión. Además comprime las cabeceras (HPACK), que en una API se repiten casi iguales en cada petición. Pero el bloqueo de cabeza de línea no desaparece del todo: baja a TCP. Si se pierde un paquete, TCP retiene todo lo que llegó después hasta que la pérdida se recupere, y eso detiene a todos los flujos a la vez, aunque el paquete perdido fuera de uno solo.

**HTTP/3** ([RFC 9114](https://www.rfc-editor.org/rfc/rfc9114), de 2022) resuelve eso cambiando lo que hay debajo. En lugar de TCP usa **QUIC**, un protocolo de transporte sobre UDP ([RFC 9000](https://www.rfc-editor.org/rfc/rfc9000), de 2021) que maneja los flujos por separado: un paquete perdido solo detiene a su propio flujo. QUIC trae TLS 1.3 adentro, así que conectar y cifrar cuesta una sola ida y vuelta en lugar de dos (y ninguna, si el cliente ya conocía al servidor). Y como identifica cada conexión con un número propio y no con la dirección IP, la conexión sobrevive cuando el celular de Renata pasa del Wi-Fi a los datos móviles. Un navegador descubre que un sitio habla HTTP/3 por la cabecera `Alt-Svc` de una respuesta anterior o por un registro del DNS, y desde ahí lo usa.

*Diagrama: **Las tres versiones, capa por capa.** Tres columnas, una por versión, con las capas apiladas de abajo hacia arriba en los colores de siempre. HTTP/1.1: IP, TCP, TLS (opcional) y HTTP/1.1 en texto, con seis conexiones dibujadas una al lado de otra. HTTP/2: IP, TCP, TLS y HTTP/2 con tramas binarias, en una sola conexión por la que pasan varios flujos de colores. HTTP/3: IP, UDP y QUIC, que en un mismo bloque incluye TLS 1.3 y los flujos, con HTTP/3 encima. Debajo de cada columna, cuántas idas y vueltas cuesta conectar antes del primer byte de HTTP con TLS 1.3 (dos, dos y una) y dónde ocurre el bloqueo de cabeza de línea: en HTTP, en TCP y en ningún flujo ajeno. Arriba de las tres, una franja común: la semántica del [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), igual para todas.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-6))

Para un servicio como el de pedidos, la consecuencia es más tranquila de lo que parece: casi nunca hay que escribir código distinto. El servidor de aplicaciones o el proxy que va delante (Nginx, Caddy, el balanceador de la nube) habla HTTP/2 o HTTP/3 con los clientes, y muchas veces HTTP/1.1 con el servicio de atrás, dentro del centro de datos, donde la red es rápida y no se pierden paquetes. El servidor de este capítulo, hecho con `http.server`, solo habla HTTP/1.1, y para aprender alcanza. Donde HTTP/2 sí cambia el diseño es en gRPC, que lo exige y aprovecha sus flujos (capítulo 19). Cómo funcionan TCP, UDP y la pérdida de paquetes por dentro está en el [curso del telco, capítulo 7](https://aaramirez.github.io/telco/07-transporte.html), y el viaje completo de una página web, en su [capítulo 9](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).

> **Laboratorio interactivo: Cascada de descargas de una página en HTTP/1.1 y en HTTP/2**
>
> Elige cuántos archivos tiene la página y qué tan lejos está el servidor, y mira la cascada de descargas en HTTP/1.1 (seis conexiones, cada una con un archivo a la vez), en HTTP/2 (una conexión con todo multiplexado) y en HTTP/3. Después pierde un paquete y mira a quién detiene en cada versión. Los tiempos son simulados con un modelo simple.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-3

### Práctica (en el navegador): ¿Qué versión de HTTP habla cada sitio?

Vas a mirar, con las herramientas de desarrollador del navegador (*DevTools*), qué versión de HTTP usa cada petición de una página pública. Sirve Chrome, Edge o Firefox.

1. Abre `https://www.wikipedia.org/` y presiona F12 (en macOS, Cmd+Opción+I). Ve a la pestaña **Red** (*Network*) y recarga la página.
2. Haz clic derecho sobre los títulos de las columnas y activa **Protocolo** (*Protocol*).
3. Recarga otra vez y mira la columna: `http/1.1`, `h2` o `h3`.
4. Haz clic en la primera petición (el documento) y busca en **Encabezados** (*Headers*) de la respuesta `cache-control`, `etag` o `last-modified`, y si hay, `alt-svc`.
5. Repite con otro sitio grande que uses a diario.

**Qué observar:** la mayoría de las peticiones de un sitio grande dicen `h2` o `h3`, y puede que veas las dos en la misma página: el navegador empieza con HTTP/2 y, cuando la cabecera `alt-svc` le avisa que el sitio también habla HTTP/3, cambia en las peticiones siguientes. En la respuesta del documento verás las cabeceras de caché de este capítulo, y al recargar, algunas filas marcadas como `304` o servidas desde la caché del disco o de la memoria. Lo que veas depende del sitio, de tu navegador y de tu red: algunas redes corporativas bloquean UDP y entonces HTTP/3 nunca aparece.

> **Un caso real.** Los navegadores y los sitios grandes adoptaron HTTP/2 y HTTP/3 casi sin que los usuarios lo notaran, porque la semántica no cambió: el mismo `GET`, las mismas cabeceras, los mismos códigos. Los informes públicos de Cloudflare y el capítulo de HTTP del Web Almanac de HTTP Archive muestran, año a año, que la mayor parte de las peticiones de la web ya viajan por HTTP/2 o HTTP/3. La lección para quien escribe un servicio como el de Tienda Ejemplo es la del capítulo: lo que sí depende de ti es usar bien los métodos, los códigos y las cabeceras, porque eso es lo que entienden por igual el navegador de Renata, el proxy de la nube y la biblioteca del servicio de envíos, hablen la versión que hablen.

## Lo que te llevas

**Usar la semántica de HTTP en lugar de inventar una propia.** El mensaje de HTTP tiene un vocabulario compartido, y cada pieza tiene a alguien que la lee: el método promete si la petición es segura o idempotente, y de eso dependen las precargas, las cachés y los reintentos; `Content-Type` y `Accept` negocian el formato (con 415 y 406 cuando no hay acuerdo); `Authorization` lleva la credencial; `Location` dice dónde quedó lo creado con un `201`. Los códigos de estado dicen de quién es la culpa: 4xx, corrige la petición; 5xx, inténtalo más tarde. La caché se controla con `Cache-Control` y se ahorra el cuerpo con `ETag`, `If-None-Match` y `304`. Las cookies de sesión son llaves, y `Secure`, `HttpOnly` y `SameSite` son sus cerraduras. Y las versiones del protocolo cambian cómo viajan los bytes, del texto en fila de HTTP/1.1 a los flujos multiplexados de HTTP/2 y a QUIC en HTTP/3, sin cambiar lo que significan. En el capítulo siguiente, el servicio de pedidos enfrenta su primer pico de tráfico, y la pregunta pasa a ser cómo atender a muchos clientes a la vez.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un método seguro y uno idempotente? Da un ejemplo de cada uno que no sea del otro tipo.**
  Respuesta: Seguro: no pide cambiar nada en el servidor; idempotente: repetirlo deja el servidor igual que hacerlo una vez. `DELETE` es idempotente pero no seguro; no hay seguros que no sean idempotentes, porque no cambiar nada es repetible.
- **¿Por qué un cliente puede reintentar un `PUT` que no recibió respuesta y no debería reintentar a ciegas un `POST /pedidos/{pedidoId}/pagos`?**
  Respuesta: Porque el `PUT` es idempotente: aunque el primero haya llegado, repetirlo deja todo igual. El `POST` no: si el primero llegó y solo se perdió la respuesta, el reintento puede cobrar dos veces.
- **El servidor del capítulo responde 415 a un pedido enviado como `text/plain` y 406 a un `Accept: text/html`. ¿Qué cabecera mira en cada caso?**
  Respuesta: Para el 415 mira `Content-Type` de la petición (lo que el cliente manda); para el 406 mira `Accept` (lo que el cliente puede recibir).
- **¿Qué distingue un 401 de un 403, y un 400 de un 422?**
  Respuesta: 401: no sé quién eres; 403: sé quién eres y no tienes permiso. 400: la petición no se pudo leer (por ejemplo, JSON roto); 422: se leyó, pero sus datos no cumplen las reglas.
- **¿Qué hace `Cache-Control: no-cache`, y en qué se diferencia de `no-store`?**
  Respuesta: `no-cache` deja guardar la copia, pero obliga a preguntar al servidor antes de usarla (con `If-None-Match`, por ejemplo); `no-store` prohíbe guardarla.
- **¿Qué atributo de una cookie impide que un script inyectado en la página se la lleve, y cuál impide que otro sitio la use para mandar un `POST`?**
  Respuesta: `HttpOnly` impide leerla con `document.cookie`; `SameSite` (`Lax` o `Strict`) impide que viaje en peticiones disparadas desde otro sitio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la compresión HPACK de HTTP/2 y por qué hizo falta otra, QPACK, para HTTP/3?
   Pista: busca «[RFC 7541](https://www.rfc-editor.org/rfc/rfc7541) HPACK» y «[RFC 9204](https://www.rfc-editor.org/rfc/rfc9204) QPACK».
2. ¿Qué fue el *server push* de HTTP/2 y por qué los navegadores lo abandonaron?
   Pista: busca «HTTP/2 server push removed Chrome».
3. ¿Qué es la cabecera `Vary` y qué problema causa en una caché compartida si el servidor la omite?
   Pista: busca «Vary header cache Accept-Encoding».
4. ¿Qué es el «0-RTT» de TLS 1.3 y QUIC, y por qué solo es seguro para peticiones idempotentes?
   Pista: busca «0-RTT replay attack».
5. ¿Qué son las cookies de terceros, y por qué los navegadores las están bloqueando?
   Pista: busca «third-party cookies phase out».

## Para saber más

### Para saber más

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) · la norma de la semántica de HTTP: métodos, cabeceras, códigos de estado y peticiones condicionales, en inglés
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) · la norma de la caché: Cache-Control, frescura y revalidación, en inglés
- [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) · la guía de MDN sobre la caché del navegador y las compartidas, con ejemplos de ETag y 304, en inglés
- [Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) · la guía de MDN sobre cookies y sus atributos Secure, HttpOnly y SameSite, en inglés
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) · la norma de HTTP/3 sobre QUIC, en inglés
