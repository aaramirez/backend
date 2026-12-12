---
titulo: "REST de verdad"
curso: "Backend y APIs"
posicion: "Capítulo 13 de 25"
url: https://aaramirez.github.io/backend/13-rest-de-verdad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# REST de verdad

*Casi todas las APIs de hoy se llaman REST, y muchas no lo son. Este capítulo vuelve a la fuente: la tesis de Roy Fielding de 2000, que definió REST como un conjunto de restricciones y no como una moda de URLs bonitas. Recorre los recursos y sus representaciones, los verbos de HTTP en lugar de acciones en la ruta, la falta de estado, la caché y los enlaces que guían al cliente, sube la API de pedidos de Tienda Ejemplo por los cuatro niveles del modelo de Richardson y termina con lo que más discusiones provoca: cómo modelar «pagar» o «cancelar», acciones que no encajan en crear, leer, actualizar y borrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/13-rest-de-verdad.html.

## La tesis de Roy Fielding (2000) y las restricciones de REST

En el capítulo anterior, Diego Paz conoció las formas en que los sistemas se hablaban antes: archivos que se dejan en una carpeta, una base de datos compartida, llamadas remotas y SOAP, con su sobre XML y su único punto de entrada. Ahora tiene que exponer el servicio de pedidos de Tienda Ejemplo para la app, la web y la bodega, y todos le dicen lo mismo: «hazlo REST». Cuando pregunta qué significa exactamente, recibe cinco respuestas distintas. Una dice que REST es usar JSON. Otra, que es tener URLs sin verbos. Otra, que es usar GET, POST, PUT y DELETE. Ninguna está del todo equivocada, y ninguna es la definición.

> **Imagínalo así.** Piensa en el reglamento de un deporte. El fútbol no se define por la pelota ni por el pasto: se define por reglas como «nadie, salvo el arquero, toca la pelota con la mano». Esa regla quita una libertad, y a cambio da un juego distinto del rugby. Si un equipo decide que sus jugadores pueden usar las manos «solo un poco», sigue jugando a algo, pero ya no es fútbol. REST funciona igual: no es una tecnología, es un conjunto de reglas que quitan libertades a cambio de propiedades. Una API que se salta las reglas puede funcionar muy bien, pero juega a otra cosa.

La definición tiene autor y fecha. **REST** (*Representational State Transfer*, transferencia de estado representacional) es el nombre que Roy Fielding le dio, en el capítulo 5 de su tesis doctoral en la Universidad de California en Irvine, *Architectural Styles and the Design of Network-based Software Architectures* (2000), al **estilo arquitectónico** (*architectural style*) de la Web: un conjunto de restricciones que, aplicadas juntas, producen un sistema con ciertas propiedades. Fielding no lo inventó en el vacío. Había trabajado en las especificaciones de HTTP/1.0 y HTTP/1.1 y en el servidor Apache, y usó el estilo como guía para decidir qué cambios a HTTP y a las URI encajaban con la arquitectura de la Web y cuáles no. La tesis explica, después de los hechos, por qué la Web había podido crecer a millones de servidores sin que nadie la coordinara.

El método de la tesis es lo que la vuelve útil. Fielding parte de un estilo «nulo», sin restricciones, y agrega una por una, diciendo en cada paso qué propiedad se gana y qué se paga:

1. **Cliente-servidor** (*client-server*): la interfaz y los datos viven en lados distintos. La app de la tienda y el servicio de pedidos evolucionan cada uno por su cuenta.
2. **Sin estado** (*stateless*): cada petición trae todo lo necesario para entenderla. El servidor no guarda una conversación con cada cliente.
3. **Caché** (*cache*): cada respuesta dice si se puede guardar y reutilizar, y por cuánto tiempo.
4. **Interfaz uniforme** (*uniform interface*): todos los recursos se usan de la misma manera. Es la restricción central y tiene cuatro partes: identificar los recursos (con URI), manipularlos por medio de representaciones, mensajes autodescriptivos y **hipermedia como motor del estado de la aplicación** (*hypermedia as the engine of application state*, HATEOAS).
5. **Sistema en capas** (*layered system*): entre el cliente y el servidor puede haber intermediarios (proxies, cachés, gateways) y cada componente solo ve la capa de al lado.
6. **Código bajo demanda** (*code on demand*): el servidor puede enviar código para que el cliente lo ejecute, como el JavaScript de una página. Es la única opcional.

*Diagrama: **Las restricciones de REST, una sobre otra.** Se lee de izquierda a derecha y de arriba abajo, como en el capítulo 5 de la tesis: desde un estilo nulo, sin restricciones, se agregan cliente-servidor, sin estado y caché; después la interfaz uniforme, resaltada, con sus cuatro partes (identificar recursos, manipular por representaciones, mensajes autodescriptivos e hipermedia como motor del estado); después el sistema en capas y, con borde punteado porque es opcional, el código bajo demanda. Abajo, la idea que recorre la figura: cada restricción quita una libertad y da una propiedad a cambio.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-1))

La palabra clave es **restricción** (*constraint*). Fielding no dice «usa JSON» ni «pon sustantivos en la URL»: la tesis no menciona JSON, que todavía no existía como formato con nombre, y casi no habla de cómo se escriben las URI. Dice qué no se puede hacer (guardar la sesión en el servidor, inventar operaciones propias por cada recurso, ocultar si una respuesta se puede guardar) y qué se obtiene a cambio: escala, sencillez, intermediarios que ayudan sin entender la aplicación, y componentes que cambian sin romper a los demás. Por eso, cuando alguien dice que su API «es REST», la pregunta útil no es si usa JSON, sino cuáles de esas restricciones cumple. El resto del capítulo las recorre con la API de pedidos.

## Recursos y representaciones

La pieza básica de REST es el **recurso** (*resource*): cualquier cosa a la que valga la pena ponerle nombre. El pedido 59521 de Renata Ortiz es un recurso. También lo son «los pedidos de Renata», «el pago 61561» o «la cancelación del pedido 60234». Fielding lo define con amplitud a propósito: un recurso es un concepto, no un archivo ni una fila de la base de datos. El pedido 59521 son, por dentro, una fila en la tabla de pedidos, dos filas de líneas, una de pago y las reglas que dicen qué se puede hacer con él. Nada de eso viaja por la red.

Cada recurso tiene un **identificador** (*identifier*), su URI: `/api/v1/pedidos/59521`. Es un nombre estable, como el número de un pedido en el papel. Lo que viaja no es el recurso, sino una **representación** (*representation*): una foto de su estado en un formato concreto, con metadatos que dicen qué formato es. El mismo pedido puede representarse en JSON para la app, en HTML para una página de seguimiento o en CSV para que el área de ventas lo abra en una planilla. El cliente pide el formato que prefiere con la cabecera `Accept`, y el servidor responde con `Content-Type`. A eso se le llama **negociación de contenido** (*content negotiation*), y está definida en la semántica de HTTP ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)).

*Diagrama: **Un recurso y sus representaciones.** A la izquierda, en la franja del servidor, el recurso: el pedido 59521, con la nota «nunca viaja», y su identificador `/api/v1/pedidos/59521`. A la derecha, tres representaciones del mismo pedido, cada una con la cabecera `Accept` que la pide: el JSON con `pedidoId`, `estado` y `total`; una página HTML con «Pedido 59521 · Entregado · 173,70 USD»; y dos líneas de CSV. Abajo, el camino de vuelta: para cambiar un recurso, el cliente también manda una representación, por ejemplo con `PATCH`, y el servidor decide cómo aplicarla.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-2))

La separación tiene consecuencias prácticas. Como el cliente nunca ve el recurso, el servidor puede cambiar cómo lo guarda (otra tabla, otra base, otro servicio) sin que nadie se entere, mientras la representación siga igual. Y como la representación es una copia, puede quedar vieja: si Renata mira su pedido en la app y en ese momento la bodega lo despacha, la app sigue mostrando «pagado» hasta que pida una representación nueva. Las cachés y las peticiones condicionales del capítulo 2 (`ETag`, `If-None-Match`) existen justamente para manejar esas copias.

En la API de pedidos, la representación JSON del pedido 59521 es esta (las líneas, abreviadas):

```
{
  "data": {
    "pedidoId": 59521,
    "clienteId": 1042,
    "estado": "entregado",
    "canal": "web",
    "creadoEn": "2026-10-14T19:32:05-05:00",
    "lineas": [ "… «Reloj de pared modelo C» y 2 «Parlante modelo D» …" ],
    "total": {"monto": "173.70", "moneda": "USD"}
  }
}
```

Por qué el pedido va dentro de `data`, por qué el total es un texto con su moneda y por qué la fecha lleva `-05:00` son decisiones de los lineamientos del capítulo 14. Aquí importa otra cosa: esa representación no es el pedido. Es lo que el servidor decidió mostrar de él, en el formato que el cliente pidió.

## Verbos sobre recursos en lugar de acciones en la URL

Si cada cosa tiene su nombre, ¿cómo se dice qué hacer con ella? En las llamadas remotas del capítulo anterior, la acción es el nombre: `obtenerPedido`, `crearPedido`, `pagarPedido`, `cancelarPedido`, cada una con su propia dirección y sus propios parámetros. Cada servicio inventa su vocabulario, y para usarlo hay que leer su documentación. REST hace lo contrario: pocos verbos, los mismos para todos los recursos, y el significado de cada uno lo fija HTTP, no la aplicación. Es la interfaz uniforme en acción.

> **Imagínalo así.** Es la diferencia entre una oficina donde cada trámite tiene su ventanilla con su propio formulario («ventanilla 7: solicitud de cambio de domicilio del pedido») y una biblioteca. En la biblioteca, cualquier libro se pide, se devuelve o se renueva de la misma manera; lo único que cambia es el código del libro. Nadie necesita un manual por cada libro.

Los verbos de HTTP son los **métodos** (*methods*) que el capítulo 2 estudió a fondo, con sus dos propiedades clave: un método es **seguro** (*safe*) si no cambia nada en el servidor, e **idempotente** (*idempotent*) si repetirlo deja el mismo resultado que hacerlo una vez. Sobre un recurso, quedan así:

| Método | Sobre `/api/v1/pedidos` (la colección) | Sobre `/api/v1/pedidos/59521` (uno) | Seguro | Idempotente |
|---|---|---|---|---|
| `GET` | lista los pedidos | devuelve el pedido | sí | sí |
| `POST` | crea un pedido nuevo | (poco común) | no | no |
| `PUT` | (poco común) | reemplaza el pedido entero | no | sí |
| `PATCH` | (poco común) | cambia algunos campos | no | no, en general |
| `DELETE` | (poco común) | lo borra | no | sí |

*Diagrama: **Acciones en la URL frente a verbos sobre recursos.** Cinco filas: consultar un pedido, listar los de Renata, crear un pedido, pagar el 60234 y cancelarlo. En la columna del medio, el estilo de acciones: `POST /obtenerPedido`, `GET /listarPedidosCliente?id=1042`, `POST /crearPedido`, `POST /pagarPedido` y, en naranja, `GET /cancelarPedido?id=60234`, con la advertencia de que un rastreador o una precarga que siga ese enlace cancela el pedido. En la columna de la derecha, los mismos casos como verbos sobre recursos, todos bajo `/api/v1/pedidos`. Abajo, lo que se gana: el método dice qué pasa, y cachés, proxies y navegadores saben que `GET` es seguro y `POST` no.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-3))

La fila naranja de la figura no es un ejemplo inventado para asustar. En 2005, Google lanzó **Google Web Accelerator**, un programa que aceleraba la navegación precargando los enlaces de cada página. En aplicaciones que borraban cosas con enlaces comunes (un `GET` a algo como `/borrar?id=…`), el acelerador «visitaba» esos enlaces y borraba datos sin que nadie hiciera clic. El acelerador cumplía HTTP: un `GET` debe ser seguro. Las aplicaciones no. Lo mismo hacen hoy los rastreadores de los buscadores, las vistas previas de enlaces en los chats y los antivirus que revisan las URL de un correo.

Que el método diga la intención le sirve a todo lo que hay en el camino. Una caché puede guardar un `GET` y nunca un `POST`. Un cliente HTTP puede reintentar solo un `PUT` o un `DELETE` que no recibió respuesta, porque repetirlos no cambia el resultado, y nunca un `POST`. Un registro de auditoría puede separar las lecturas de los cambios mirando solo la primera línea de cada petición. Nada de eso es posible si todo es `POST /servicio`, porque el significado está escondido en el cuerpo.

## Sin estado y cacheable

La restricción de no tener estado suele malentenderse. No significa que el servicio de pedidos no guarde nada: guarda pedidos, pagos y clientes, que son el **estado de los recursos** (*resource state*). Significa que el servidor no guarda el **estado de la conversación** (*session state* o *application state*) con cada cliente: en qué paso del proceso va, qué página de resultados está viendo, qué eligió antes. Ese estado lo lleva el cliente, y cada petición lo trae completo.

> **Imagínalo así.** Es el empleado de una ventanilla de información en una estación grande. No recuerda a nadie: atiende a cientos de personas. Si vuelves y le preguntas «¿y el siguiente?», no sabe de qué tren hablas. Tienes que decirlo todo: «¿cuál sale después del de las 10:15 a Valencia?». A cambio, te puede atender cualquier empleado, en cualquier orden, y si uno cambia de turno no se pierde nada.

En la API de pedidos, la diferencia se ve en la paginación. Una versión con estado haría que la app pidiera «la página siguiente», y el servidor tendría que recordar qué página le mostró a esa app. Una versión sin estado hace que la respuesta traiga un marcador (`"siguienteCursor": "YW50ZXNEZTo2MDIzNQ"` en el capítulo 14), y que la app lo devuelva en la petición siguiente. Lo mismo con la identidad: en lugar de una sesión guardada en la memoria de un servidor, cada petición trae su credencial (un token en la cabecera `Authorization`, como en el capítulo 11). Lo que se paga es repetir información en cada petición. Lo que se gana es enorme:

- **Escala horizontal**: cualquier copia del servicio puede atender cualquier petición, así que agregar servidores detrás de un balanceador no requiere coordinarlos.
- **Fiabilidad**: si un servidor se cae a mitad de la sesión de Renata, la petición siguiente la atiende otro y ella no lo nota.
- **Visibilidad**: un intermediario puede entender cada petición sola, sin conocer las anteriores.

La caché es la restricción que convierte esa visibilidad en velocidad. Como cada respuesta se entiende sola y el método dice si es una lectura, cualquier componente en el camino (el navegador, un proxy, una red de distribución de contenido) puede guardarla y responder la próxima vez sin molestar al servidor, siempre que la respuesta lo permita. Las cabeceras que lo controlan (`Cache-Control`, `ETag`, las peticiones condicionales y el 304) son del capítulo 2, y las cachés del lado del servidor, del capítulo 10. Lo que agrega REST es la regla de fondo: **toda respuesta debe decir, implícita o explícitamente, si se puede guardar**. Una lista de productos puede guardarse un minuto. El pedido de Renata, que cambia de estado, mejor con `ETag` y una revalidación. La respuesta a un pago, nunca.

## HATEOAS: los enlaces como motor del estado

La cuarta parte de la interfaz uniforme tiene el nombre más feo de la informática y la idea más ignorada de REST. **HATEOAS** (*Hypermedia As The Engine Of Application State*, la hipermedia como motor del estado de la aplicación) dice que el cliente no necesita saber de antemano qué puede hacer: cada respuesta trae los enlaces a lo que se puede hacer después, y el cliente avanza siguiéndolos.

> **Imagínalo así.** Es la diferencia entre un mapa impreso del metro y los carteles dentro de la estación. Con el mapa, tienes que saber de memoria qué líneas existen, y si mañana cierran una estación, tu mapa miente. Con los carteles, en cada pasillo ves a dónde puedes ir desde ahí: si una salida está cerrada, el cartel simplemente no aparece. La Web funciona con carteles: nadie memoriza las URL de un sitio, se llega a todas desde la portada.

Así funciona la Web para las personas. La página de un pedido en la tienda muestra el botón «Pagar» solo si el pedido no está pagado, y el navegador no sabe nada de pedidos: dibuja los enlaces y los formularios que vengan. HATEOAS pide lo mismo para los programas. En el nivel 3 de la API de pedidos, cada pedido trae un objeto `enlaces` que depende de su estado:

```
{
  "data": {
    "pedidoId": 60234,
    "estado": "creado",
    "total": {"monto": "90.80", "moneda": "USD"},
    "enlaces": {
      "self":     {"href": "/api/v1/pedidos/60234"},
      "pagos":    {"href": "/api/v1/pedidos/60234/pagos"},
      "pagar":    {"href": "/api/v1/pedidos/60234/pagos", "metodo": "POST"},
      "cancelar": {"href": "/api/v1/pedidos/60234/cancelaciones", "metodo": "POST"}
    }
  }
}
```

El pedido 60234 es el nuevo de Renata: una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD en total, recién creado. Como está «creado», trae `pagar` y `cancelar`. Después de pagarlo, la misma consulta trae `cancelar` pero ya no `pagar`. El pedido 59521, entregado, solo trae `self` y `pagos`. La app no necesita repetir la regla «solo se paga un pedido creado»: muestra el botón «Pagar» si existe el enlace, y llama al `href` que viene en él.

*Diagrama: **Los enlaces cambian con el estado del pedido.** Arriba, la máquina de estados de un pedido: `creado` pasa a `pagado` con un `POST` a pagos; `pagado` pasa a `enviado` y luego a `entregado` (transiciones de la bodega y del transportista, con línea punteada, que el cliente no dispara); `creado` y `pagado` pueden pasar a `cancelado`; `entregado` a `devuelto`, atenuado porque este capítulo no lo implementa. Debajo, los enlaces que trae el pedido en cada estado: `creado` tiene `self`, `pagos`, `pagar` y `cancelar`; `pagado`, `self`, `pagos` y `cancelar` (con reembolso); los demás, solo `self` y `pagos`.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-4))

El nombre `self` no es español a medias: es una de las **relaciones de enlace** (*link relations*) registradas por la IANA, que el [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) (*Web Linking*) define como vocabulario común; `next`, `prev` y `edit` son otras. Las demás (`pagar`, `cancelar`) son propias de esta API. Hay formatos públicos para escribir enlaces en JSON: **HAL** (*Hypertext Application Language*), propuesto por Mike Kelly, los pone bajo `_links`; **JSON:API** usa `links`; **Siren** agrega acciones con sus campos. La API del curso usa `enlaces`, en `camelCase` como el resto de su JSON.

Fielding fue tajante sobre esto. En 2008 escribió en su blog un artículo titulado «REST APIs must be hypertext-driven» (las APIs REST deben guiarse por hipertexto), molesto porque se llamaba REST a cualquier API HTTP con URLs ordenadas. Para él, una API donde el cliente arma las URL a partir de la documentación no es REST, por bonitas que sean esas URL. En la práctica, la mayoría de las APIs públicas no llegan hasta ahí: los clientes se escriben contra la documentación (o, mejor, contra un contrato, como en el capítulo 15), y los enlaces se usan sobre todo para la paginación y para los recursos relacionados. Pero donde se usan, ahorran exactamente el problema de la figura: un cliente que duplica las reglas del servidor y se rompe cuando cambian.

### Práctica (en la terminal): Sigue los enlaces de un pedido con `curl`

Vas a levantar la API de pedidos en el nivel 3, crear el pedido nuevo de Renata, pagarlo siguiendo su enlace y ver cómo cambian los enlaces. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap13_rest_de_verdad.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap13_rest_de_verdad.servidor
```

Deja esa terminal abierta. Abre otra, entra a `pedidos-ejemplo` y escribe:

```
# Windows (PowerShell)
curl.exe -i http://localhost:8000/api/v1/pedidos/59521
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/pagar.json"
curl.exe -i http://localhost:8000/api/v1/pedidos/60234
curl.exe -i -X DELETE http://localhost:8000/api/v1/pedidos/59521

# macOS y Linux
curl -i http://localhost:8000/api/v1/pedidos/59521
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/pagar.json"
curl -i http://localhost:8000/api/v1/pedidos/60234
curl -i -X DELETE http://localhost:8000/api/v1/pedidos/59521
```

1. En la primera respuesta, busca el objeto `enlaces` del pedido 59521.
2. En la segunda, copia la cabecera `Location` y compara el `href` de `pagar` con la ruta del tercer comando.
3. Compara los `enlaces` del pedido 60234 antes y después de pagarlo.
4. Detén el servidor con Ctrl+C en la primera terminal.

**Qué observar:** el pedido 59521, entregado, trae solo `self` y `pagos`. La creación responde `201 Created` con `Location: /api/v1/pedidos/60234`, y el pedido nuevo trae cuatro enlaces, entre ellos `"pagar": {"href": "/api/v1/pedidos/60234/pagos", "metodo": "POST"}`: el tercer comando no inventó esa ruta, la sacó del enlace. El pago responde `201` con `Location: /api/v1/pedidos/60234/pagos/61562`, y después el pedido está `pagado` y el enlace `pagar` desapareció. El `DELETE` responde `405 Method Not Allowed` con `Allow: GET`: la API dice qué métodos acepta ese recurso. Al reiniciar el servidor, el 60234 desaparece, porque los datos viven en memoria. Si usas Git Bash en Windows, escribe los comandos de macOS y Linux.

> **Un caso real.** PayPal es uno de los pocos proveedores grandes que pone HATEOAS en el centro de su API pública. Su documentación de respuestas explica que cada llamada devuelve, junto con los datos, un arreglo `links` de **enlaces HATEOAS**, cada uno con `href`, `rel` y `method`, para que el integrador construya el flujo a partir de lo que la respuesta ofrece: una orden recién creada trae, por ejemplo, el enlace para que el comprador la apruebe y el enlace para capturar el pago. Es la misma idea de la API de pedidos, con otros nombres. El beneficio es concreto para quien integra pagos: el paso siguiente no se arma a mano a partir de la documentación, se toma de la respuesta, y si el proveedor cambia una ruta, el cliente que sigue enlaces no se entera.

## El modelo de madurez de Richardson, nivel por nivel

Si casi ninguna API cumple todas las restricciones, ¿cómo se habla de cuán cerca está una de REST? En 2008, Leonard Richardson presentó en la conferencia QCon una escala de cuatro peldaños, y en marzo de 2010 Martin Fowler la explicó en un artículo, «Richardson Maturity Model», que la volvió famosa. El **modelo de madurez de Richardson** (*Richardson Maturity Model*) no mide si una API es buena. Mide cuánto aprovecha de la Web: sus recursos, sus métodos y sus enlaces.

*Diagrama: **La escalera de Richardson con la misma consulta del pedido 59521.** Cuatro peldaños que suben de izquierda a derecha. Nivel 0, «HTTP como túnel»: `POST /api/servicio` con `{"accion": "obtenerPedido"}`. Nivel 1, «recursos»: `POST /api/pedidos/59521` con `{"accion": "obtener"}`; cada cosa tiene su dirección y el problema se divide. Nivel 2, «verbos y códigos»: `GET /api/v1/pedidos/59521`, que responde 200, o 404 si no existe; lo mismo se resuelve igual en todas partes. Nivel 3, resaltado, «controles hipermedia»: la respuesta trae `"enlaces"` con `pagar` y `cancelar`; la API se descubre. Arriba, «REST según Fielding», que pide el nivel 3.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-5))

El proyecto del curso tiene la misma API escrita cuatro veces, en `cap13_rest_de_verdad/niveles.py`, para recorrer la escalera con la misma historia: consultar el pedido 59521, crear el pedido nuevo de Renata, pagarlo y pedir uno que no existe, el 99999.

**Nivel 0: HTTP como túnel.** Hay un solo punto de entrada, `POST /api/servicio`, y la operación va escrita en el cuerpo: `{"accion": "obtenerPedido", "pedidoId": 59521}`. HTTP solo transporta mensajes, como en XML-RPC o en SOAP. Fowler lo describe como mandar «XML a secas» de un lado a otro (*plain old XML*, POX); hoy sería JSON, pero la idea es la misma. Todo responde `200 OK`, también el error: el pedido 99999 vuelve como `200` con `{"resultado": "error", "mensaje": "No existe el pedido 99999."}`. Para saber si algo salió bien hay que abrir el cuerpo.

**Nivel 1: recursos.** Cada cosa tiene su propia dirección: `POST /api/pedidos/59521` con `{"accion": "obtener"}`. Ya se puede hablar de «el pedido 59521» como algo con nombre, y la lógica se reparte por recursos en lugar de pasar toda por un único punto. Pero el verbo sigue siendo siempre `POST`, el cuerpo sigue diciendo qué hacer, y el 99999 sigue respondiendo `200`. Fowler lo resume como «divide y vencerás»: el problema grande se parte en recursos.

**Nivel 2: verbos y códigos de HTTP.** Aquí la API empieza a hablar el idioma de la Web: `GET /api/v1/pedidos/59521` lee, `POST /api/v1/pedidos` crea y responde `201 Created` con la cabecera `Location`, `POST /api/v1/pedidos/60234/pagos` paga y responde `201`, y el pedido 99999 responde `404 Not Found` con un error que trae su `traceId`. Pagar dos veces el mismo pedido responde `409 Conflict`; un `DELETE` sobre un pedido responde `405` con `Allow: GET`. Es lo que Fowler llama manejar las situaciones parecidas de la misma manera: un `404` significa lo mismo en esta API que en cualquier otra, y cualquier herramienta lo entiende. La mayoría de las APIs que se llaman REST están en este nivel, y para muchos usos es suficiente.

**Nivel 3: controles hipermedia.** La respuesta del nivel 2 más los enlaces de la sección anterior. Es el único nivel que Fielding acepta como REST, y el que menos APIs alcanzan. Lo que agrega es la **descubribilidad** (*discoverability*): un cliente que solo conoce el punto de entrada (`GET /api/v1`, que responde con el enlace a `pedidos`) puede llegar a todo lo demás.

> **Laboratorio interactivo: Subir la API de pedidos del nivel 0 al nivel 3, paso a paso**
>
> Elige un nivel de la escalera y una operación (consultar el pedido 59521, crear un pedido, pagar el 60234 o pedir el 99999) y mira lado a lado lo que envía la app y lo que responde el servidor, con las mismas cifras que el proyecto. Debajo, el laboratorio marca qué gana cada nivel: una URI por cosa, un método que dice la intención, un código que dice el resultado y una respuesta que dice qué hacer después. Prueba el pedido 99999 en los niveles 0 y 1.
>
> Se usa en la página: https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-lab-1

### Práctica (en la terminal): La misma historia en los cuatro niveles

Vas a correr la historia completa en los cuatro niveles, sin servidor: el programa llama a cada versión de la API directamente e imprime lo que se envía (`>`) y lo que vuelve (`<`). Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap13_rest_de_verdad.recorrido
python -m cap13_rest_de_verdad.recorrido 3
python -m pytest cap13_rest_de_verdad
```

1. En la salida del primer comando, compara la cuarta petición (el pedido 99999) en los cuatro niveles: el código de estado y el cuerpo.
2. Compara la segunda petición del nivel 1 con la del nivel 2: qué se movió del cuerpo a la primera línea.
3. En el segundo comando, busca qué enlaces trae el pedido 60234 recién creado y cuáles trae el pago.

**Qué observar:** el 99999 responde `200` con `"resultado": "error"` en los niveles 0 y 1, y `404` con `{"error": {"codigo": "pedido-no-encontrado", …}, "traceId": "4a6f188a424e617b"}` en los niveles 2 y 3. Del nivel 1 al 2, la acción `"crear"` desaparece del cuerpo y queda en el método (`POST /api/v1/pedidos`), y la respuesta pasa de `200` a `201` con `[Location: /api/v1/pedidos/60234]`. En el nivel 3, el pedido nuevo trae `self`, `pagos`, `pagar` y `cancelar`, y el pago 61562 trae `self` y `pedido`. Las cifras son las mismas en los cuatro niveles (173.70 y 90.80 USD): cambia la forma de pedir, no los datos. Las pruebas terminan con `10 passed`.

Una advertencia que Fowler mismo hace al final de su artículo: los niveles son una forma de pensar, no una calificación. Una API interna de nivel 2, bien documentada y estable, puede servir mejor a su equipo que una de nivel 3 que nadie aprovecha. Lo que sí conviene es saber en qué nivel está cada API y por qué: llamar REST a un nivel 0 confunde a quien la va a usar.

## Cuando una acción no encaja en CRUD: subrecursos y recursos de operación

Leer, crear, actualizar y borrar (**CRUD**, *Create, Read, Update, Delete*) cubren la mayoría de lo que se hace con los recursos. Pero el negocio está lleno de verbos que no son ninguno de los cuatro: pagar un pedido, cancelarlo, reembolsar un pago, reenviar una factura, aprobar una devolución. Es el punto donde más APIs vuelven a las acciones en la URL, y el que más discusiones provoca en las revisiones de diseño.

Hay cuatro formas habituales de modelar «cancelar el pedido 60234»:

1. **Cambiar un campo**: `PATCH /api/v1/pedidos/60234` con `{"estado": "cancelado"}`. Sirve cuando la acción es de verdad solo un dato (marcar una tarea como hecha, por ejemplo). Aquí esconde demasiado: cancelar un pedido pagado dispara un reembolso, guarda un motivo y una fecha, y no se puede deshacer. Nada de eso cabe en un campo.
2. **Un subrecurso sustantivo** (*sub-resource*): `POST /api/v1/pedidos/60234/cancelaciones` con `{"motivo": "me equivoqué de modelo"}`. La acción se vuelve una cosa: «la cancelación del pedido 60234», con su fecha, su motivo y si hubo reembolso. Se crea con `POST`, responde `201` con `Location`, y se puede consultar después. Es la que usa el curso, igual que el pago: `POST /api/v1/pedidos/60234/pagos` crea un pago, que tiene su identificador (61562) y su propia dirección.
3. **Un método personalizado** (*custom method*): `POST /api/v1/pedidos/60234:cancelar`. Las guías de diseño de APIs de Google (AIP-136) lo definen así: un verbo después de dos puntos, siempre con `POST` (o `GET` si es una lectura), para las acciones que no encajan en los métodos estándar. Es claro y honesto (dice que es una acción), pero deja un verbo en la URL.
4. **RPC**: `POST /cancelarPedido` con el identificador en el cuerpo. Funciona, pero es volver al nivel 0 para esa operación.

*Diagrama: **Cuatro formas de modelar «cancelar el pedido 60234».** Una tabla con la forma, la petición y cuándo conviene. Cambiar un campo (`PATCH` con `{"estado": "cancelado"}`): sirve si es solo un dato; aquí esconde el reembolso y el motivo. Subrecurso sustantivo (`POST …/60234/cancelaciones` con el motivo), en verde: deja un registro con fecha, motivo y reembolso; es la que usa el curso. Método personalizado (`POST …/60234:cancelar`): claro y documentado en la AIP-136 de Google, pero con un verbo en la URL. RPC (`POST /cancelarPedido`), en naranja: vuelve al nivel 0. Abajo, la pregunta que decide: ¿la acción deja algo que valga la pena consultar después?* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-6))

La pregunta del pie de la figura resuelve casi todos los casos. Si la acción deja algo que alguien va a querer consultar (un pago, una cancelación, un reembolso, una devolución), es un sustantivo y merece su propio recurso. Si la acción solo cambia un dato sin efectos secundarios, un `PATCH` alcanza. Y si de verdad es un cálculo sin rastro (convertir una moneda, validar una dirección), un método personalizado o un `GET` con parámetros son honestos.

Queda un caso: la acción que tarda. Si pagar depende de que la Pasarela Ejemplo confirme minutos después, el `POST` no puede esperar con la conexión abierta. El patrón es crear un **recurso de operación** (*operation resource*): el servidor responde `202 Accepted` con `Location` apuntando a la operación, y el cliente consulta su estado hasta que termina. Es del capítulo 17, junto con los webhooks.

> **Laboratorio interactivo: Diseña las rutas de «pagar un pedido» y compáralas con las opciones habituales**
>
> Escribe el método y la ruta con que pagarías el pedido 60234, o elige una de las ocho opciones que se ven en APIs reales (desde `POST /pagarPedido` hasta `PUT` con un identificador elegido por la app). El laboratorio revisa cinco criterios (si el método encaja, si hay un verbo en la ruta, si queda un pago que se pueda consultar, si se ve a qué pedido pertenece y si lleva la versión) y explica cada uno. Prueba también con `GET`.
>
> Escribe cómo pagarías el pedido 60234 (método y ruta) o elige una de las opciones que se ven en APIs reales.
>
> Se usa en la página: https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-lab-2

Una nota sobre el `PUT` que aparece entre las opciones del laboratorio: si la app inventa el identificador del pago (`PUT /api/v1/pedidos/60234/pagos/a1b2c3`), repetir la petición deja el mismo resultado, porque `PUT` es idempotente. Es una forma de evitar el cobro doble cuando la red pierde la respuesta. La forma que usa el curso es otra, más común en las APIs de pagos: un `POST` con la cabecera `Idempotency-Key`, y es el tema completo del capítulo 16.

## Lo que te llevas

**Modelar recursos, no procedimientos.** El problema era que «REST» se había vuelto una palabra para cualquier API con JSON, y cada equipo la entendía distinto. La fuente es más precisa: la tesis de Roy Fielding define REST como un conjunto de restricciones (cliente-servidor, sin estado, caché, interfaz uniforme, capas y, opcional, código bajo demanda), cada una con su costo y su ganancia. De ahí salen las prácticas que el capítulo recorrió con la API de pedidos: cosas con nombre (los recursos) que viajan como representaciones, pocos verbos con significado fijo en lugar de una acción por URL, cada petición completa en sí misma y cada respuesta diciendo si se puede guardar, y enlaces que le dicen al cliente qué puede hacer después. El modelo de Richardson da un lenguaje para hablar de cuánto de eso aprovecha una API, del túnel del nivel 0 a los enlaces del nivel 3. Y las acciones que no encajan en CRUD se resuelven casi siempre con la misma pregunta: si dejan algo que se consulta después, son un sustantivo. El capítulo siguiente fija las reglas concretas que la API de pedidos sigue en todo el curso.

## Pruébate

### Pruébate

- **¿Por qué decir que una API «es REST porque usa JSON» no alcanza?**
  Respuesta: Porque REST es un conjunto de restricciones arquitectónicas (cliente-servidor, sin estado, caché, interfaz uniforme, capas y código bajo demanda), no un formato. La tesis de Fielding ni siquiera menciona JSON; una API puede usar JSON y estar en el nivel 0 de Richardson.
- **¿Qué diferencia hay entre un recurso y una representación?**
  Respuesta: El recurso es el concepto con nombre (el pedido 59521), que vive en el servidor y nunca viaja. La representación es una foto de su estado en un formato concreto (JSON, HTML, CSV), que es lo que va y viene por la red.
- **¿Por qué cancelar un pedido con un `GET` es peligroso?**
  Respuesta: Porque `GET` debe ser seguro: rastreadores, precargas, vistas previas de enlaces y antivirus siguen los enlaces sin preguntar. Si un `GET` cambia el estado, cualquiera de ellos cancela pedidos sin que nadie haga clic.
- **Si el servicio de pedidos guarda pedidos en una base de datos, ¿cómo puede ser «sin estado»?**
  Respuesta: Porque la restricción habla del estado de la conversación con cada cliente (en qué paso va, qué página está viendo), no del estado de los recursos. Cada petición trae todo lo necesario para entenderla, y cualquier copia del servidor la puede atender.
- **En el nivel 3, ¿cómo sabe la app si puede mostrar el botón «Pagar»?**
  Respuesta: Por el enlace `pagar` en la representación del pedido: solo aparece si el pedido está «creado». La app no repite la regla del servidor.
- **¿Qué cambia entre el nivel 1 y el nivel 2 de Richardson?**
  Respuesta: En el nivel 1 cada cosa tiene su URI, pero todo es `POST` y siempre responde 200. En el nivel 2 el método dice la intención (`GET`, `POST`) y el código de estado dice el resultado (201 con `Location`, 404, 409).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **tipo de medio** (*media type*) registrado en la IANA, como `application/hal+json`, y por qué Fielding dice que una API REST debería dedicar casi todo su esfuerzo de descripción a definirlos?
   Pista: busca «IANA media types» y el artículo de Fielding de 2008.
2. ¿Qué es la **plantilla de URI** (*URI Template*, [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570)) y cómo se usa en un enlace como `/pedidos/{pedidoId}`?
   Pista: busca «[RFC 6570](https://www.rfc-editor.org/rfc/rfc6570) URI Template levels».
3. ¿Por qué el método `PATCH` no está en la especificación original de HTTP/1.1 y qué problema vino a resolver el [RFC 5789](https://www.rfc-editor.org/rfc/rfc5789)?
   Pista: busca «[RFC 5789](https://www.rfc-editor.org/rfc/rfc5789) PATCH method history».
4. ¿Qué son **JSON Patch** y **JSON Merge Patch**, y en qué se diferencian al cambiar un campo a `null`?
   Pista: busca «[RFC 6902](https://www.rfc-editor.org/rfc/rfc6902) vs [RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)».
5. ¿Qué propone **HTMX** sobre volver a usar hipermedia (HTML) entre el servidor y el navegador, y qué tiene que ver con HATEOAS?
   Pista: busca «hypermedia systems htmx».

## Para saber más

### Para saber más

- [Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm) · la tesis de Roy Fielding (2000); el capítulo 5 define REST, en inglés
- [REST APIs must be hypertext-driven](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) · el artículo de 2008 en el que Fielding explica por qué una API sin hipermedia no es REST, en inglés
- [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html) · el artículo de Martin Fowler (2010) que explica los cuatro niveles con un ejemplo de turnos médicos, en inglés
- [AIP-136: Custom methods](https://google.aip.dev/136) · cómo modelan las guías de APIs de Google las acciones que no encajan en los métodos estándar, en inglés
- [JSON Hypertext Application Language](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) · el borrador de HAL, uno de los formatos públicos para escribir enlaces en JSON, en inglés
