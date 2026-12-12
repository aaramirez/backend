---
titulo: "Idempotencia y reintentos"
curso: "Backend y APIs"
posicion: "Capítulo 16 de 25"
url: https://aaramirez.github.io/backend/16-idempotencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Idempotencia y reintentos

*Renata toca «Pagar» en la app de Tienda Ejemplo, la pantalla se queda girando y al final dice «Error de conexión». ¿Se cobró o no? Si la app reintenta, puede cobrar dos veces; si no reintenta, puede dejar un pedido sin pagar. Este capítulo resuelve ese dilema con una pieza pequeña: una clave que el cliente genera una vez y manda en la cabecera Idempotency-Key. Verás qué guarda el servidor por cada clave, qué responde cuando la misma clave llega dos veces a la vez o con otro cuerpo, cuánto tiempo conviene recordarla y cómo reintenta un cliente sin miedo, con el pago de Renata contra la Pasarela Ejemplo, una pasarela simulada que pierde respuestas a voluntad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/16-idempotencia.html.

## El problema: la respuesta se perdió, ¿se cobró o no?

Diego Paz ya tiene la API de pedidos con los lineamientos del [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html) y su contrato en OpenAPI del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html). Ahora le toca la ruta que más le quita el sueño: `POST /api/v1/pedidos/{pedidoId}/pagos`, la que cobra. El caso de prueba es un pedido nuevo de Renata Ortiz, el **60234**: una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD, todavía en estado `creado`. El cobro lo hace la **Pasarela Ejemplo**, una pasarela de pagos ficticia que en el proyecto del curso está simulada y que, a pedido, pierde respuestas.

> **Imagínalo así.** Mandas una carta certificada con un cheque y esperas el acuse de recibo. Pasan dos semanas y el acuse no llega. ¿La carta se perdió en el camino, o llegó, cobraron el cheque y el que se perdió fue el acuse? Desde tu casa no hay forma de saberlo. Si mandas otro cheque «por si acaso», puedes pagar dos veces. Si no lo mandas, puedes quedar como moroso. La única salida limpia es que el cheque lleve un número que el banco reconozca: «este cheque ya lo cobré; no lo cobro otra vez».

En una red, la carta es la petición y el acuse es la respuesta. Entre la app de Renata, el servicio de pagos de Diego y la Pasarela Ejemplo hay dos tramos de red, y en cada uno la petición puede perderse a la ida o la respuesta a la vuelta. Si se pierde la petición, nadie hizo nada y reintentar es seguro. Si se pierde la respuesta, el trabajo **ya se hizo**, y quien preguntó no lo sabe. Lo único que ve el que espera es un **tiempo de espera agotado** (*timeout*): pasó el plazo y no llegó nada. Con un timeout no se puede distinguir un caso del otro. Por qué las redes pierden paquetes y cómo se recuperan está en [Cómo funciona un telco, cap. 7 «Transporte»](https://aaramirez.github.io/telco/07-transporte.html); aquí basta con aceptar que pasa, y que pasa todos los días.

*Diagrama: **La respuesta que se pierde.** Tres participantes de izquierda a derecha: la app de Renata, el servicio de pagos y la Pasarela Ejemplo, con sus líneas de vida. ① La app manda `POST /api/v1/pedidos/60234/pagos`. ② El servicio le pide a la pasarela que cobre 90.80. ③ La pasarela cobra (aparece el cobro `PE-7F3A21`) y responde, pero la flecha de vuelta se corta con una cruz naranja: la respuesta se perdió. ④ Al servicio se le agota la espera y responde `504 pasarela-sin-respuesta`. ⑤ La app reintenta y el servicio vuelve a pedir el cobro: aparece `PE-7F3A22`. A la derecha, una nota en naranja: «el timeout no dice si el cobro se hizo». Abajo, las dos preguntas que nadie puede contestar desde la app: «¿se perdió la petición o la respuesta?».* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-1))

Un sistema distribuido puede dar, como mucho, una de tres garantías sobre un mensaje. **Como mucho una vez** (*at most once*): se manda una sola vez y, si se pierde, se pierde. **Al menos una vez** (*at least once*): se reintenta hasta tener respuesta, aunque eso signifique que llegue repetido. **Exactamente una vez** (*exactly once*): lo que todos quieren y la red, sola, no puede dar. Los sistemas serios hacen la tercera con las otras dos: el cliente reintenta (al menos una vez) y el servidor reconoce los repetidos y no repite el efecto. A esa segunda mitad se le llama **idempotencia** (*idempotency*), y es el tema del capítulo.

### Práctica (en la terminal): El pago de Renata contra una pasarela que pierde respuestas

Vas a levantar la versión ingenua del servicio de pagos, sin clave de idempotencia, con la Pasarela Ejemplo configurada para perder sus dos primeras respuestas, y vas a mandar el mismo pago tres veces, como haría una app que reintenta. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea que levanta el servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:IDEMPOTENCIA = "no"
$env:PERDER_RESPUESTAS_PASARELA = "2"
python -m cap16_idempotencia.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
IDEMPOTENCIA=no PERDER_RESPUESTAS_PASARELA=2 python -m cap16_idempotencia.servidor
```

Abre una segunda terminal en la carpeta `pedidos-ejemplo` y manda el pago tres veces (el cuerpo está en `cap16_idempotencia/pago.json`). Al final, pregúntale a la pasarela simulada cuánto cobró:

```
# Windows (PowerShell)
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s http://localhost:8000/simulador/pasarela/cobros

# macOS y Linux
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s http://localhost:8000/simulador/pasarela/cobros
```

1. Lee las tres respuestas: las dos primeras son errores; la tercera, un éxito.
2. Lee la última: es lo que la pasarela dice que cobró (la ruta `/simulador/…` no es parte de la API; existe para mirar dentro de la simulación).
3. Deja el servidor levantado si vas a seguir con la práctica de la sección «Qué guarda el servidor»; si no, detenlo con Ctrl+C.

**Qué observar:** las dos primeras respuestas son `504` con el código `pasarela-sin-respuesta` y el mensaje «No sabemos si cobró: reintenta». La tercera es `201` con el pago 61562. La pasarela, en cambio, tiene **tres** cobros (`PE-7F3A21`, `PE-7F3A22` y `PE-7F3A23`) y un `totalCobrado` de `272.40` USD por un pedido de 90,80. La app hizo lo correcto (reintentar cuando no sabe), el servicio también (avisar que no sabe) y aun así Renata pagó tres veces: falta una pieza que una los tres intentos como un solo pago.

## Métodos idempotentes por naturaleza y `POST`, que no lo es

La palabra viene de las matemáticas: una operación es idempotente si aplicarla dos veces da lo mismo que aplicarla una. Poner el interruptor en «apagado» es idempotente (la segunda vez no cambia nada); apretar el botón que alterna encendido y apagado, no. En HTTP, la definición está en la [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (2022), la norma que define la semántica del protocolo: un método es **idempotente** si el efecto que se busca en el servidor con varias peticiones idénticas es el mismo que con una sola. Ojo con lo que dice y lo que no: habla del **efecto** en el servidor, no de la respuesta. Un segundo `DELETE` del mismo recurso puede responder `404` en lugar de `204`, y sigue siendo idempotente, porque el recurso sigue borrado y no se borró nada más.

La norma clasifica los métodos así (las propiedades de cada uno se vieron en el [capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html)):

| Método | ¿Seguro? | ¿Idempotente? | En la API de pedidos |
|---|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | sí | sí | leer el pedido 60234 cien veces no cambia nada |
| `PUT` | no | sí | reemplazar las indicaciones de entrega por «Dejar en portería»: la segunda vez quedan iguales |
| `DELETE` | no | sí | borrar un borrador de pedido: borrado queda |
| `POST` | no | **no** | crear un pago: cada petición puede crear uno nuevo |
| `PATCH` | no | no, en general | depende del cambio: «poner estado X» lo es; «sumar 1 a la cantidad», no |

Un método **seguro** (*safe*) es el que solo lee; todo método seguro es idempotente, pero no al revés. La consecuencia práctica de la tabla es que un cliente HTTP, un proxy o un navegador pueden reintentar por su cuenta un `GET` o un `PUT` que se quedó sin respuesta, y la [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo dice así: las peticiones idempotentes se pueden repetir automáticamente si la conexión falla antes de recibir la respuesta. Con un `POST` no pueden hacerlo, porque no saben qué efecto tendría la repetición. Por eso los navegadores preguntan «¿Confirmar reenvío del formulario?» cuando recargas una página que llegó por `POST`.

*Diagrama: **Qué métodos se pueden repetir sin miedo.** Una tabla de cinco filas (`GET`, `PUT`, `DELETE`, `PATCH` y `POST`) y tres columnas: «seguro», «idempotente» y «qué pasa si se repite» con un ejemplo de la API de pedidos. `GET`: sí, sí, «lees otra vez el pedido 60234». `PUT`: no, sí, «las indicaciones quedan iguales». `DELETE`: no, sí, «el borrador sigue borrado (la segunda vez, 404)». `PATCH`: no, depende, «"estado: pagado" sí; "cantidad + 1", no». `POST`: no, no, en naranja, «un pago nuevo: Renata paga dos veces». Debajo, una franja verde que abarca las tres primeras filas, «el cliente puede reintentar solo», y una naranja bajo `POST`, «necesita una clave de idempotencia».* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-2))

Se podría intentar esquivar el problema con un diseño más astuto. Por ejemplo, que el cliente elija el identificador del pago y haga `PUT /api/v1/pedidos/60234/pagos/{pagoId}`: como `PUT` es idempotente, repetirlo no crea otro pago. Funciona, y algunas APIs lo hacen. Pero obliga al cliente a fabricar identificadores del servidor, no sirve para operaciones que no crean un recurso (un reembolso, una transferencia, un «reenviar factura») y choca con el modelo de recursos del [capítulo 13](https://aaramirez.github.io/backend/13-rest-de-verdad.html), donde quien crea los pagos es la colección. También se podría pensar que basta con mirar el estado del pedido: «si ya está `pagado`, no cobres». Ayuda, y el servicio de Diego lo hace, pero la práctica anterior muestra por qué no alcanza: el servicio nunca se enteró de los dos primeros cobros, así que el pedido seguía `creado` cuando llegó cada reintento. La sección «Peticiones simultáneas» muestra el otro caso en que esa comprobación falla.

La salida que usa la industria es más general: hacer idempotente al `POST` agregándole un dato que identifique **la intención**, no la petición.

## La clave de idempotencia: la genera el cliente y viaja en una cabecera

Una **clave de idempotencia** (*idempotency key*) es un valor único que el cliente genera **una vez por intención**, cuando Renata toca «Pagar», y manda en cada intento de esa misma operación. Si la app reintenta tres veces, las tres peticiones llevan la misma clave; si mañana Renata hace otro pago, lleva otra. El servidor usa la clave para reconocer los repetidos: la primera petición con una clave se ejecuta; las siguientes reciben la respuesta guardada de la primera, sin volver a cobrar.

La clave viaja en una cabecera, `Idempotency-Key`, la que fijan los lineamientos del curso:

```
POST /api/v1/pedidos/60234/pagos HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324

{"metodo": "tarjeta", "importe": {"monto": "90.80", "moneda": "USD"}}
```

La cabecera no es un invento de este curso. La popularizó Stripe, que la usa en su API de pagos desde hace años, y hoy está en camino de ser norma: el grupo de trabajo HTTPAPI del IETF la describe en el borrador *The Idempotency-Key HTTP Header Field*. Su versión 09 es del 21 de noviembre de 2026 y todavía es un borrador, no una RFC, pero sus reglas ya son las que siguen muchas APIs. El borrador define el valor como una cadena de *Structured Fields* (por eso, en rigor, va entre comillas: `Idempotency-Key: "8e03…"`), recomienda que sea un **UUID** (*Universally Unique Identifier*, identificador único universal, [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) u otro identificador al azar, y fija tres respuestas que verás en este capítulo: `400` si la operación exige la clave y no vino, `422` si la clave se reutiliza con otro cuerpo y `409` si llega mientras la primera petición con esa clave todavía se procesa. El servicio de Diego acepta la clave con comillas y sin ellas.

¿Por qué la genera el cliente y no el servidor? Porque el que necesita reconocer el repetido es el servidor, pero el único que sabe que dos peticiones son «la misma intención» es el cliente. Si el servidor generara la clave, tendría que entregársela al cliente en una respuesta... que es justamente lo que se puede perder. Un **UUID versión 4** tiene 122 bits al azar: dos clientes que generan claves por su cuenta, sin coordinarse, prácticamente nunca chocan. En Python es `str(uuid.uuid4())`; en el navegador, `crypto.randomUUID()`; en Java, `UUID.randomUUID()`. Lo que no conviene es armar la clave con datos de la persona (el correo de Renata, su número de tarjeta): Stripe lo desaconseja de forma explícita, porque la clave viaja y se guarda en lugares que no se protegen como un dato personal.

Falta el otro tramo. Cuando el servicio cobra, se convierte a su vez en cliente de la Pasarela Ejemplo, y la respuesta de la pasarela también se puede perder. Por eso el servicio **reenvía** una clave a la pasarela, derivada de la que recibió (`cliente-1042:` seguido de la clave de Renata). Si el servicio tiene que repetir el cobro, la pasarela reconoce la clave y devuelve el cobro anterior. Las pasarelas reales funcionan así: aceptan una clave de idempotencia en cada operación que mueve dinero. La idempotencia, para servir, tiene que ir de punta a punta: un solo tramo sin clave basta para cobrar dos veces.

*Diagrama: **La clave de idempotencia, de punta a punta.** Cuatro participantes: la app de Renata, el servicio de pagos, la tabla de claves y la Pasarela Ejemplo. ① La app genera la clave `8e03…9324` al tocar «Pagar» y manda el `POST` con `Idempotency-Key`. ② El servicio inserta la clave en la tabla en estado «en-proceso». ③ El servicio pide el cobro a la pasarela con la clave derivada `cliente-1042:8e03…`; la pasarela cobra `PE-7F3A21`. ④ El servicio guarda la respuesta `201` en la tabla («terminada») y responde, pero la respuesta a la app se pierde (cruz naranja). ⑤ La app reintenta con **la misma** clave. ⑥ El servicio encuentra la clave terminada, con la misma huella, y devuelve el `201` guardado con la cabecera `Idempotent-Replayed: true`, sin llamar a la pasarela (la línea hacia la pasarela aparece tachada). A la derecha, el saldo: un solo cobro de 90.80.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-3))

> **Laboratorio interactivo: Simulador: un pago reenviado con clave y sin clave, con la red que pierde respuestas a voluntad**
>
> Elige en qué tramo se pierden las respuestas (entre la app y el servicio, o entre el servicio y la pasarela), cuántas se pierden o con qué probabilidad, y si la app manda la clave de idempotencia. Presiona «Pagar» y mira el recorrido de cada intento, la tabla de claves del servidor y lo que terminó cobrando la Pasarela Ejemplo. Con los valores iniciales (la pasarela pierde dos respuestas) da las mismas cifras que la demo del proyecto: tres cobros sin clave, uno con clave. Simulado, con semilla fija.
>
> Renata paga el pedido 60234 (90,80 USD) desde la app. Hasta 5 intentos, con la lógica de `cap16_idempotencia`: el servicio guarda la clave, la reenvía derivada a la Pasarela Ejemplo y la libera si responde 504. Simulado, con semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/backend/16-idempotencia.html#16-lab-1

## Qué guarda el servidor: la clave, una huella de la petición y la respuesta

Que el servidor «recuerde la clave» parece poco, pero hay que decidir con cuidado qué recuerda, porque de eso depende qué puede contestar. El servicio de Diego guarda una fila por clave en la tabla `claves_idempotencia` de SQLite (en producción, la misma base de datos del servicio o un almacén como Redis):

```
CREATE TABLE claves_idempotencia (
    ambito     TEXT    NOT NULL,   -- de quién es la clave: "cliente-1042"
    clave      TEXT    NOT NULL,   -- la Idempotency-Key tal como llegó
    huella     TEXT    NOT NULL,   -- SHA-256 de método, ruta y cuerpo canónico
    estado     TEXT    NOT NULL,   -- "en-proceso" o "terminada"
    codigo     INTEGER,            -- la respuesta: código de estado...
    cabeceras  TEXT,               -- ...cabeceras (Location, por ejemplo)...
    cuerpo     TEXT,               -- ...y cuerpo, para repetirla idéntica
    creada_en  REAL    NOT NULL,   -- para saber cuándo vence
    PRIMARY KEY (ambito, clave)
)
```

Cada columna responde una pregunta. **El ámbito** evita que la clave de un cliente choque con la de otro: dos clientes que, por mala suerte o por mala programación, usan la misma clave no deben recibir uno la respuesta del otro. Stripe, por ejemplo, separa las claves por cuenta. En el capítulo, el ámbito es el cliente dueño del pedido; en el [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html) sale de quién está autenticado. **La respuesta completa** (código, cabeceras y cuerpo) permite que el reintento reciba exactamente lo mismo que habría recibido la primera vez, incluido el `Location` del pago creado; así, para la app, un reintento con éxito es indistinguible del primer intento con éxito. Y **la huella** (*fingerprint*) permite detectar un error del cliente: usar la misma clave para una petición distinta.

La huella es un **hash** (*hash*, resumen criptográfico) SHA-256 de la petición en forma **canónica**: el método, la ruta y el cuerpo JSON con las claves ordenadas y sin espacios. Así, `{"metodo": "tarjeta", "importe": {…}}` y `{"importe": {…}, "metodo": "tarjeta"}` dan la misma huella, porque significan lo mismo; `"billetera"` en lugar de `"tarjeta"` da otra. El corazón del capítulo es la función `ejecutar_una_vez` de `almacen.py`:

```
def ejecutar_una_vez(almacen, ambito, clave, huella_peticion, operacion) -> Respuesta:
    previo = almacen.reservar(ambito, clave, huella_peticion)   # INSERT ... 'en-proceso'
    if previo is not None:                                      # la clave ya existía
        if previo.huella != huella_peticion:
            return error(422, "clave-reutilizada", "Esta clave ... ya se usó con otra petición.")
        if previo.estado == "en-proceso":
            return error(409, "peticion-en-curso", "...", cabeceras={"Retry-After": "1"})
        guardada = previo.respuesta
        return Respuesta(guardada.estado, guardada.cuerpo,
                         {**guardada.cabeceras, "Idempotent-Replayed": "true"})
    respuesta = operacion()                                     # aquí se cobra, una vez
    if respuesta.estado >= 500:
        almacen.liberar(ambito, clave)    # no terminó: que el reintento la repita
    else:
        almacen.terminar(ambito, clave, respuesta)   # 2xx y 4xx se guardan
    return respuesta
```

*Diagrama: **Qué hace el servidor con cada clave.** Un árbol de decisión que empieza arriba con «llega un `POST` con `Idempotency-Key`». Primera pregunta: «¿la clave existe en la tabla?». Si no, a la izquierda en verde: «reservar (fila en-proceso) → ejecutar → guardar la respuesta (2xx o 4xx) o liberar la clave (5xx)». Si sí, segunda pregunta: «¿la huella coincide?». Si no, en naranja: `422 clave-reutilizada`. Si sí, tercera pregunta: «¿estado?». «en-proceso», en naranja: `409 peticion-en-curso` con `Retry-After: 1`. «terminada», en verde: «devolver la respuesta guardada + `Idempotent-Replayed: true`». A la derecha, la fila de la tabla para la clave de Renata, columna por columna: ámbito `cliente-1042`, clave `8e03…9324`, huella `3f1c…`, estado `terminada`, código `201`, cuerpo `{"data": {"pagoId": 61562, …}}`.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-4))

La decisión más delicada es qué hacer cuando la operación falla. Un `4xx` dice que la petición está mal (un monto que no coincide con el total, un método de pago que no existe), y repetirla no la arregla: se guarda y se repite igual. Un `5xx` dice que el servidor no pudo terminar, y ahí hay dos escuelas. Stripe, en su API v1, guarda también los `500` y los repite; el servicio de Diego, en cambio, **libera** la clave, para que el reintento vuelva a ejecutar la operación. Es seguro porque el tramo siguiente también tiene clave: si el `504` fue porque la pasarela no respondió, el reintento llega a la pasarela con la misma clave derivada y ella devuelve el cobro que ya había hecho, en lugar de cobrar otra vez. Sin la clave de la pasarela, liberar sería peligroso. La regla general: **se puede volver a ejecutar solo lo que es idempotente hacia abajo**.

> **Laboratorio interactivo: La misma clave con un cuerpo distinto: qué responde el servidor**
>
> Primero se manda el pago de Renata con una clave. Después eliges la segunda petición: idéntica, con los campos en otro orden, con otros espacios, con otro método de pago, con otro monto o para otro pedido, y si la primera ya terminó o todavía se procesa. El laboratorio calcula las dos huellas (SHA-256 de verdad, en tu navegador), las compara carácter por carácter y muestra la respuesta del servidor: el `201` repetido, `422 clave-reutilizada` o `409 peticion-en-curso`.
>
> Primero llega el pago de Renata con `Idempotency-Key: 8e03978e-…-9324`. Después, otra petición con la **misma clave**. La huella es el SHA-256 de `POST ruta`, un salto de línea y el JSON canónico (claves ordenadas, sin espacios), como `huella()` de `almacen.py`; se calcula de verdad en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/backend/16-idempotencia.html#16-lab-2

### Práctica (en la terminal): La misma clave tres veces, una cuarta y otra con otro cuerpo

Vas a levantar ahora la versión con clave, con la misma pasarela que pierde dos respuestas, y a repetir el experimento de la primera práctica, esta vez con una clave. Necesitas el proyecto con el entorno virtual activado. Si el servidor de la práctica anterior sigue levantado, detenlo con Ctrl+C. En la primera terminal:

```
# Windows (PowerShell)
Remove-Item Env:IDEMPOTENCIA
$env:PERDER_RESPUESTAS_PASARELA = "2"
python -m cap16_idempotencia.servidor

# macOS y Linux
PERDER_RESPUESTAS_PASARELA=2 python -m cap16_idempotencia.servidor
```

En la segunda terminal, manda el pago tres veces con la misma clave, una cuarta mirando las cabeceras, y una quinta con la misma clave y otro cuerpo (`pago_otro.json` paga con billetera):

```
# Windows (PowerShell)
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago_otro.json"
curl.exe -s http://localhost:8000/simulador/pasarela/cobros

# macOS y Linux
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago_otro.json"
curl -s http://localhost:8000/simulador/pasarela/cobros
```

1. Compara las tres primeras respuestas con las de la primera práctica.
2. En la cuarta, busca las cabeceras `Location` e `Idempotent-Replayed`.
3. Lee el código de error de la quinta y el total de la última.
4. Mira la primera terminal: el servidor anota cada petición con su código.

**Qué observar:** las tres primeras dicen lo mismo que antes (`504`, `504`, `201` con el pago 61562), pero la pasarela tiene ahora **un solo** cobro, `PE-7F3A21`, y `totalCobrado` es `90.80`: los dos reintentos del servicio llegaron a la pasarela con la misma clave derivada y ella devolvió el cobro que ya había hecho. La cuarta es el mismo `201`, con `Location: /api/v1/pedidos/60234/pagos/61562` e `Idempotent-Replayed: true`: el servidor no volvió a cobrar, repitió la respuesta guardada. La quinta es `422` con `clave-reutilizada`: la huella de un pago con billetera no coincide con la del pago con tarjeta. En un caso real, ese `422` casi siempre delata un error de programación del cliente (reutilizar la clave de un pago viejo para uno nuevo), y el servidor hace bien en no adivinar.

## Peticiones simultáneas con la misma clave

Hasta aquí, los reintentos llegaban de a uno: la app esperaba, se rendía y volvía a mandar. Pero hay un caso en que dos peticiones con la misma clave llegan **a la vez**: Renata toca dos veces el botón «Pagar» (el famoso doble clic), o la app reintenta porque se cansó de esperar mientras el primer intento todavía se está procesando en el servidor. Un servidor web atiende cada petición en su propio hilo, o en su propia tarea del event loop (los modelos se compararon en el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html)), así que las dos corren en paralelo.

> **Imagínalo así.** Dos cajeros de un banco reciben, al mismo tiempo, dos copias del mismo cheque. Si cada uno mira el registro («¿este cheque ya se cobró?»), los dos leen «no», y los dos pagan. Revisar y después anotar no sirve si entre las dos cosas cabe el otro cajero. Lo que sirve es que haya **un solo** casillero por número de cheque, y que el primero que mete el cheque en el casillero se queda con él: el segundo encuentra el casillero ocupado.

Ese error tiene nombre: es una **condición de carrera** (*race condition*), en la variante «revisar y luego actuar» (*check-then-act*). La comprobación del estado del pedido la tiene: las dos peticiones leen `creado`, las dos cobran y las dos marcan `pagado`. La demo del proyecto lo muestra: sin clave, dos peticiones simultáneas responden `201, 201` y dejan dos cobros. El remedio es el casillero único, y una base de datos lo da gratis con una **restricción de unicidad** (*unique constraint*): la clave primaria `(ambito, clave)` de la tabla. Por eso `reservar` no pregunta «¿existe la clave?» antes de insertar; inserta directamente, y deja que la base de datos decida:

```
def reservar(self, ambito, clave, huella_peticion):
    try:
        self._con.execute("INSERT INTO claves_idempotencia (...) VALUES (?, ?, ?, 'en-proceso', ?)",
                          (ambito, clave, huella_peticion, self.reloj()))
        return None                         # la ganó esta petición
    except sqlite3.IntegrityError:
        return self._leer(ambito, clave)    # otra llegó antes: devuelve su fila
```

El `INSERT` es **atómico**: la base garantiza que, de dos inserciones con la misma clave primaria, una entra y la otra falla, por más que lleguen en el mismo microsegundo. La que falla lee la fila, encuentra el estado `en-proceso` y responde `409 Conflict` con el código `peticion-en-curso` y `Retry-After: 1`, como pide el borrador del IETF. El cliente espera y reintenta; para entonces, la primera ya terminó y recibe la respuesta guardada. En PostgreSQL se escribe igual, con `INSERT … ON CONFLICT DO NOTHING`; en Redis, con `SET clave valor NX`, que solo escribe si la clave no existe. Cómo garantiza la base esa atomicidad, y qué son las transacciones y sus niveles de aislamiento, está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

*Diagrama: **Dos peticiones con la misma clave, al mismo tiempo.** Dos columnas paralelas, «hilo A» y «hilo B», sobre una línea de tiempo vertical, y a la derecha la tabla de claves. A y B llegan juntos con la clave `8e03…`. A hace `INSERT … 'en-proceso'`: entra (marca verde). B hace el mismo `INSERT` un instante después: choca con la clave primaria (`IntegrityError`, marca naranja), lee la fila, ve «en-proceso» y responde `409 peticion-en-curso` con `Retry-After: 1`. A cobra en la pasarela (200 ms) y guarda `201`. Un segundo después, B reintenta y recibe el `201` repetido. Abajo, en gris, el mismo par sin clave: los dos leen el pedido «creado», los dos cobran, dos cobros.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-5))

Hay un detalle más. ¿Qué pasa si el proceso que reservó la clave muere a la mitad (se cae la máquina, se reinicia el contenedor) y la fila queda `en-proceso` para siempre? Todos los reintentos recibirían `409` hasta el fin de los tiempos. Por eso la reserva tiene un vencimiento corto: el servicio de Diego da por abandonada una fila `en-proceso` de más de un minuto y la borra en la purga. El plazo tiene que ser más largo que la operación más lenta que se espera (si no, una petición lenta pero viva perdería su reserva) y lo bastante corto para que el cliente no quede bloqueado mucho tiempo.

### Práctica (en la terminal): Los seis casos de la demo y la prueba que falla a propósito

Vas a correr la demo del capítulo, que repite sin servidor todos los casos (incluidas las peticiones simultáneas), sus pruebas y la prueba roja de la versión ingenua. Necesitas el proyecto con el entorno virtual activado; detén el servidor si sigue levantado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap16_idempotencia.demo
python -m pytest cap16_idempotencia
python -m pytest cap16_idempotencia/rojo_sin_clave.py
```

1. En la demo, compara los pares 1 y 2, 3a y 3b, y 4a y 4b: es el mismo caso sin clave y con clave.
2. Las pruebas deberían terminar con `18 passed`.
3. Lee el mensaje de error de la prueba roja.

**Qué observar:** con la pasarela perdiendo dos respuestas, sin clave se cobran `272.40` USD y con clave `90.80`. En el caso 3a (se pierde la respuesta del servicio a la app, sin clave) hay un solo cobro, pero la app recibe `409 pedido-ya-pagado` y le muestra un error a Renata, que sí pagó; en el 3b recibe `201 (repetida)`. En las peticiones simultáneas, sin clave salen `201, 201` y dos cobros; con la misma clave, `201, 409 peticion-en-curso` y uno. La prueba roja falla con `AssertionError: se cobró 272.40 USD`: pide un solo cobro a la versión ingenua y la versión ingenua no puede dárselo.

## Cuánto tiempo guardar las claves

Una tabla que recuerda cada clave para siempre crece sin fin, y no hace falta: la clave sirve para reconocer **reintentos**, y los reintentos ocurren en minutos, a lo sumo en horas. Pasado ese tiempo, la misma clave ya no es un reintento sino un error (o un ataque). Así que las claves **vencen**, y la política de vencimiento es parte del contrato de la API: el borrador del IETF pide que cada API la publique en su documentación.

Las APIs públicas de pagos eligen plazos distintos, y los publican. Stripe dice que puede borrar una clave cuando tiene al menos 24 horas; si llega después la misma clave, la trata como una petición nueva. Adyen guarda las claves entre 7 y 14 días desde el primer envío y limita su largo a 64 caracteres (Stripe permite hasta 255). El servicio de Diego guarda 24 horas las claves terminadas y un minuto las que quedaron `en-proceso`; la función `purgar` las borra, y en producción la correría una tarea periódica como las del [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html), o lo haría el propio almacén: en Redis, la clave se guarda con un tiempo de vida y desaparece sola.

*Diagrama: **La vida de una clave de idempotencia.** Una máquina de estados. A la izquierda, «no existe». Una flecha «llega el primer `POST`» lleva a «en-proceso» (amarillo). De «en-proceso» salen tres flechas: «la operación responde 2xx o 4xx» lleva a «terminada» (verde); «responde 5xx o lanza una excepción» vuelve a «no existe» con el rótulo «liberada: el reintento la repite»; «pasa 1 minuto sin terminar» vuelve a «no existe» con el rótulo «abandonada: la purga la borra». De «terminada» sale una flecha «pasan 24 horas» que vuelve a «no existe» con el rótulo «vencida». Debajo de cada estado, qué recibe un reintento: «no existe» → se ejecuta; «en-proceso» → `409`; «terminada» → la respuesta guardada. Al pie, los plazos de dos APIs públicas: Stripe, al menos 24 horas; Adyen, de 7 a 14 días.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-6))

El plazo tiene que cubrir la ventana completa de reintentos del cliente, con margen. Si la app de Renata reintenta durante diez minutos y la clave vence a los cinco, el reintento del minuto ocho cobra otra vez. Por eso los plazos de las APIs de pagos son generosos comparados con lo que dura un reintento normal: cubren también a un cliente que se cayó, se reinició y retoma la cola de pagos pendientes horas después. Y una regla de seguridad del lado del cliente: una clave nunca se reutiliza para otra intención, aunque haya vencido.

## Reintentos seguros desde el cliente

Con el servidor idempotente, el cliente puede reintentar sin miedo. Pero reintentar bien tiene sus reglas, y la función `pagar_con_reintentos` de `cliente.py` las sigue todas:

1. **La clave se genera una vez, antes del primer intento**, y se guarda junto al pago pendiente. Si la app se cierra y se vuelve a abrir, retoma el pago con la misma clave, no con una nueva. Generar la clave dentro del bucle de reintentos es el error más común, y anula todo el mecanismo.
2. **Se reintenta solo lo que puede cambiar.** Un `504`, un `503`, una conexión que no respondió o un `409 peticion-en-curso` pueden salir bien la próxima vez. Un `422 pago-invalido` o un `409 pedido-ya-pagado` van a dar lo mismo siempre: repetirlos solo suma carga. Un `429 Too Many Requests` se reintenta, pero respetando lo que pida el servidor.
3. **Se espera cada vez más.** La espera crece de forma exponencial (0,5 s, 1 s, 2 s, 4 s…, con un tope) y se elige al azar dentro de ese rango, para que mil apps que fallaron al mismo tiempo no vuelvan todas en el mismo instante. Si la respuesta trae `Retry-After`, se espera al menos eso.
4. **Hay un límite.** Después de cinco intentos, la app deja de insistir y le dice a Renata la verdad: «No pudimos confirmar tu pago; te avisaremos». El pago queda pendiente con su clave, y el servicio lo puede resolver después, por ejemplo con la conciliación del [capítulo 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

```
def pagar_con_reintentos(enviar, cuerpo, clave, max_intentos=5, base=0.5, tope=8.0, rng=None,
                         dormir=time.sleep) -> Resultado:
    cabeceras = {"Content-Type": "application/json", "Idempotency-Key": clave}  # la MISMA siempre
    for n in range(max_intentos):
        try:
            resp = enviar(cabeceras, json.dumps(cuerpo).encode())
        except RespuestaPerdida:
            resp = None                                  # no sabemos qué pasó: se puede repetir
        else:
            if not conviene_reintentar(resp):            # 2xx, 422, 409 pedido-ya-pagado...
                return Resultado(resp, ...)
        espera = rng.uniform(0, min(tope, base * 2 ** n))   # exponencial con variación al azar
        if resp is not None and "Retry-After" in resp.cabeceras:
            espera = max(espera, float(resp.cabeceras["Retry-After"]))
        dormir(espera)
```

La espera exponencial con variación aleatoria (*exponential backoff with jitter*), por qué la variación al azar evita las olas de reintentos sincronizados y cómo se combina con los timeouts y el *circuit breaker* se explica a fondo en el [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html). En este capítulo importa la otra mitad: **sin idempotencia en el servidor, ninguna estrategia de reintentos es segura para un `POST`**; con ella, cualquier estrategia razonable lo es. Los SDK oficiales de las pasarelas de pagos hacen las dos cosas por el programador: generan una clave por operación, la reutilizan en sus reintentos automáticos y esperan con *backoff*.

> **En la práctica.** Stripe contó cómo piensa este problema en un artículo de su blog de ingeniería de 2017, «Designing robust and predictable APIs with idempotency», de Brandur Leach, y sus decisiones se reconocen en todo el capítulo: el cliente genera la clave, el servidor guarda el resultado de la primera ejecución y lo repite, los reintentos esperan cada vez más y con variación al azar, y la idempotencia tiene que existir en cada llamada que el servidor hace hacia afuera. Su documentación pública agrega los detalles operativos que este capítulo copió en pequeño: claves de hasta 255 caracteres, comparación de los parámetros de la petición repetida, y claves que se pueden borrar a partir de las 24 horas. En la tienda de Diego, el resultado se ve en el soporte: los reclamos por «me cobraron dos veces» dejan de depender de la suerte de la red.

## Lo que te llevas

**Idempotencia con clave del cliente: reintentar siempre es seguro.** El problema de fondo es que un timeout no distingue entre la petición perdida y la respuesta perdida, y por eso el cliente que no sabe tiene que reintentar. HTTP ya hace idempotentes a `GET`, `PUT` y `DELETE`; `POST` no lo es, y para él existe la clave de idempotencia: un UUID que el cliente genera una vez por intención y manda en la cabecera `Idempotency-Key` en cada intento, como describe el borrador del IETF y como usan las APIs de pagos. El servidor guarda por cada clave un ámbito, una huella de la petición y la respuesta completa; con eso repite la respuesta a los reintentos, responde `422` cuando la misma clave llega con otro cuerpo y `409` cuando llega mientras la primera todavía corre, gracias a una restricción de unicidad que resuelve la carrera. Las claves vencen (24 horas en el servicio de Diego), la idempotencia tiene que llegar hasta la pasarela, y el cliente reintenta con la misma clave, solo lo que puede cambiar, esperando cada vez más. En el capítulo siguiente, las operaciones que tardan demasiado para una sola petición se convierten en recursos con estado.

## Pruébate

### Pruébate

- **¿Por qué un timeout no le dice a la app si el cobro se hizo?**
  Respuesta: Porque se ve igual si se perdió la petición (nadie cobró) que si se perdió la respuesta (el cobro ya se hizo). Desde el lado del que espera, en los dos casos simplemente no llega nada.
- **Un segundo `DELETE` del mismo pedido responde `404`. ¿Deja de ser idempotente?**
  Respuesta: No. La idempotencia habla del efecto en el servidor, no de la respuesta: después de uno o de diez `DELETE`, el recurso está borrado y no se borró nada más.
- **¿Por qué la clave la genera el cliente y no el servidor?**
  Respuesta: Porque solo el cliente sabe que dos peticiones son la misma intención. Si la generara el servidor, tendría que entregarla en una respuesta, que es justamente lo que se puede perder.
- **¿Para qué guarda el servidor una huella de la petición, además de la clave?**
  Respuesta: Para detectar que la misma clave se usa con otra petición (otro monto, otro método de pago) y responder `422 clave-reutilizada` en lugar de devolver la respuesta de una operación distinta.
- **¿Por qué `reservar` hace el `INSERT` directamente en lugar de preguntar antes si la clave existe?**
  Respuesta: Porque «revisar y después insertar» deja una ventana en la que dos peticiones simultáneas leen «no existe» y las dos siguen. La restricción de unicidad hace que la base de datos deje entrar a una sola, de forma atómica.
- **¿Por qué el servicio de Diego puede liberar la clave cuando la pasarela no responde, y volver a ejecutar el cobro?**
  Respuesta: Porque el cobro a la pasarela también lleva una clave derivada: al repetirlo, la pasarela reconoce la clave y devuelve el cobro anterior. Sin esa clave hacia abajo, liberar sería cobrar otra vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *Structured Fields* de HTTP ([RFC 9651](https://www.rfc-editor.org/rfc/rfc9651)) y por qué el borrador de `Idempotency-Key` define la clave como una cadena entre comillas?
   Pista: busca «[RFC 9651](https://www.rfc-editor.org/rfc/rfc9651) Structured Field Values for HTTP».
2. ¿En qué se diferencian las versiones de UUID 4 y 7, y por qué la versión 7 se recomienda para claves primarias de bases de datos?
   Pista: busca «[RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) UUIDv7».
3. ¿Cómo logra Kafka la entrega «exactamente una vez» entre productores y consumidores, y qué tiene que ver con la idempotencia del productor?
   Pista: busca «Kafka idempotent producer exactly once semantics».
4. ¿Qué es la deduplicación por identificador de mensaje en colas como Amazon SQS FIFO, y durante cuánto tiempo recuerda los identificadores?
   Pista: busca «SQS FIFO deduplication interval».
5. ¿Por qué el método `PATCH` con *JSON Merge Patch* ([RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)) puede ser idempotente y con *JSON Patch* ([RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)) a veces no?
   Pista: compara una operación «replace» con una «add» sobre un arreglo.

## Para saber más

### Para saber más

- [The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · el borrador del grupo HTTPAPI del IETF, con sus versiones y su estado, en inglés
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests) · la documentación de Stripe: qué guarda, cuánto tiempo y qué pasa si los parámetros cambian, en inglés
- [API idempotency](https://docs.adyen.com/development-resources/api-idempotency) · cómo lo hace Adyen: la cabecera, el largo máximo y la validez de 7 a 14 días, en inglés
- [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) · el artículo de 2017 del blog de ingeniería de Stripe sobre claves, reintentos y espera exponencial, en inglés
- [RFC 9110, sección 9.2.2: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods) · la definición normativa de método idempotente en HTTP, en inglés
