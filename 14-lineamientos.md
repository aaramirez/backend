---
titulo: "Algunos lineamientos de referencia"
curso: "Backend y APIs"
posicion: "Capítulo 14 de 25"
url: https://aaramirez.github.io/backend/14-lineamientos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algunos lineamientos de referencia

*REST dice qué restricciones cumplir, pero no cómo nombrar una ruta, qué código devolver cuando un pedido ya está pagado ni cómo escribir un error. Si cada servicio decide por su cuenta, quien integra cinco servicios aprende cinco idiomas. Este capítulo fija unos lineamientos de referencia, los que sigue la API de pedidos en todo el curso y los que ya usan otros cursos de la biblioteca: nombres en plural y en kebab-case con JSON en camelCase, la versión en la ruta, códigos de estado con significado, un sobre con data para el éxito y errores con código, mensaje, detalles y traceId, paginación, filtros y orden, y cómo viajan en JSON las fechas, el dinero y los identificadores. También presenta el estándar alternativo para los errores, Problem Details (RFC 9457), y cuándo conviene cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/14-lineamientos.html.

## Recursos en plural y `kebab-case`; JSON en `camelCase`

Diego Paz terminó el capítulo anterior con una API de pedidos en el nivel 3 de Richardson. Funciona, pero cuando la bodega pide integrar el servicio de envíos y el área de pagos pide el suyo, aparece el problema de verdad: cada equipo escribe sus APIs a su manera. Uno usa `/api/Pedido/59521`, otro `/v2/pedido_detalle?id=59521`; uno responde `{"success": true, "result": …}`, otro `{"status": "OK", "pedido": …}`; uno manda el total como `173.7`, otro como `"173,70 USD"`. Cada integración empieza leyendo un manual distinto.

> **Imagínalo así.** Piensa en las señales de tránsito. Una señal de «PARE» es roja, octogonal y dice lo mismo en todo el continente, y un conductor que nunca pasó por esa calle sabe qué hacer sin leer un manual del barrio. Nadie diría que el octágono es la única forma posible de pedir que un auto se detenga: es una convención, y su valor está en que todos la usan. Unos lineamientos de API son eso: convenciones que no son las únicas razonables, pero que valen porque se repiten en todos los servicios.

Unos **lineamientos de API** (*API guidelines*, también *API style guide*) son las reglas que un equipo o una empresa fija para que todas sus APIs se parezcan: cómo se nombran las rutas, qué códigos se usan, cómo se escriben los errores. Hay guías públicas muy conocidas, como las *RESTful API Guidelines* de Zalando, las de Microsoft para sus APIs REST y las *API Improvement Proposals* (AIP) de Google, y casi toda empresa con muchos servicios tiene la suya. Este capítulo presenta **algunos lineamientos de referencia**: los que sigue la API de pedidos de aquí al capítulo 25, y los mismos que ya usan la lista de tareas de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/06-ajax.html), el servidor de [TypeScript, cap. 11](https://aaramirez.github.io/typescript/11-backend.html) y los errores de [Ingeniería de software, cap. 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html). Este curso es su dueño: aquí se explica por qué cada regla es como es.

La primera regla es sobre nombres. En la ruta, los recursos son **sustantivos en plural**, en minúsculas y con guiones entre palabras, el estilo llamado **kebab-case** (*kebab case*, por las palabras ensartadas como en un pincho):

```
/api/v1/pedidos
/api/v1/pedidos/59521
/api/v1/pedidos/59521/pagos
/api/v1/metodos-de-pago
```

En el JSON, las claves van en **camelCase** (*camel case*): la primera palabra en minúscula y las siguientes con mayúscula inicial, sin separadores: `pedidoId`, `creadoEn`, `precioUnitario`. Los parámetros de la consulta siguen al JSON: `?clienteId=1042`.

*Diagrama: **Anatomía de una petición según los lineamientos.** Arriba, una URL partida en piezas de colores (`https://www.tienda.ejemplo.com`, luego `/api/v1/pedidos/59521/pagos` y la consulta `?estado=aprobado&limite=20`): el servidor, el prefijo `/api`, la versión `/v1`, la colección `pedidos`, el identificador, la subcolección `pagos` y la consulta. Abajo a la izquierda, las reglas de la ruta: versión arriba de todo, colecciones en plural, kebab-case, sustantivos. A la derecha, el JSON de un pago con sus claves en camelCase. Al pie, la regla corta con un ejemplo de dos palabras: `/api/v1/metodos-de-pago` en la ruta y `"metodoDePago"` en el JSON.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-1))

Cada decisión tiene su porqué:

- **Plural**, porque la ruta nombra una colección y un elemento dentro de ella: `/pedidos` son todos, `/pedidos/59521` es uno de ellos. Con singular y plural mezclados (`/pedido/59521` pero `/pedidos`), quien integra tiene que adivinar cuál toca en cada caso.
- **Minúsculas con guiones** en la ruta, porque el [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) dice que la ruta de una URI distingue mayúsculas, pero algunos servidores no lo hacen, y porque los guiones bajos se pierden cuando un enlace aparece subrayado. Las minúsculas evitan las dos sorpresas.
- **camelCase** en el JSON, porque JavaScript, el lenguaje de casi todos los clientes web, lo usa para sus propiedades: `pedido.creadoEn` se lee sin traducir. Python, Ruby y las bases de datos prefieren `snake_case` (`creado_en`), y por eso los frameworks traen conversores (los alias de Pydantic, la estrategia de nombres de Jackson en Java). Lo importante no es cuál, sino que sea uno solo en toda la API.
- **Sustantivos**, porque el verbo ya lo dice el método HTTP, como vio el capítulo 13.

## La versión en la ruta: `/api/v1`

Una API pública no se puede cambiar como se cambia el código de una aplicación. Hay apps instaladas en miles de teléfonos que no se actualizan el mismo día, sistemas de otras áreas que se publicaron hace meses y socios que integraron una vez y no van a volver a tocar su código. Si Diego renombra `total` a `importe`, todos ellos se rompen a la vez. La **versión** (*version*) de una API es la forma de cambiar sin romper: la v1 sigue funcionando mientras los clientes pasan a la v2.

Los lineamientos ponen la versión **en la ruta**, justo después del prefijo: `/api/v1/pedidos`. Es lo más visible (se ve en el registro, en el navegador, en la documentación), lo más fácil de enrutar en un gateway y lo que menos sorprende a quien integra. No es la única opción:

| Dónde va la versión | Ejemplo | A favor | En contra |
|---|---|---|---|
| En la ruta (la de los lineamientos) | `/api/v1/pedidos` | visible, fácil de probar y de enrutar | la misma cosa tiene dos URI |
| En una cabecera propia | `Api-Version: 2` | URI estables | invisible en un enlace o en el navegador |
| En el tipo de medio | `Accept: application/vnd.tienda.v2+json` | la más fiel a REST | difícil de probar y de documentar |
| Por fecha | una cabecera con `2026-10-14` | cambios pequeños y frecuentes | exige guardar cada variante por fecha |

Dos reglas acompañan a la versión en la ruta. La primera: **solo el número mayor va en la ruta**, y solo cambia cuando hay un cambio que rompe a los clientes. Agregar un campo nuevo a la respuesta no rompe a nadie y no merece una v2. Quitar uno, renombrarlo o volverlo obligatorio en la petición, sí. Cómo distinguir un cambio de otro, y cómo detectarlo automáticamente, es del capítulo 15. La segunda: una versión vieja no se apaga de un día para otro. Se anuncia, se marca como obsoleta y se fija una fecha; la cabecera `Sunset` ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)) dice en cada respuesta cuándo dejará de funcionar. El ciclo completo de versiones, junto con el gateway, es del capítulo 23.

## Códigos de estado semánticos: cuál usar en cada caso

El capítulo 2 presentó las familias de códigos de estado: 2xx salió bien, 3xx mira en otro lado, 4xx el cliente hizo algo que no sirve, 5xx el servidor falló. Los lineamientos piden **códigos semánticos** (*semantic status codes*): el código más específico que describa lo que pasó, nunca un `200` para todo con el resultado escondido en el cuerpo, como en el nivel 0 de Richardson. El código es lo primero que mira cualquier programa: el cliente de la app decide si mostrar los datos o un error, el monitor cuenta los 5xx para despertar a alguien, el balanceador saca de servicio una copia que da muchos 503 y la caché solo guarda ciertos códigos.

*Diagrama: **Cómo elegir el código de estado.** Un árbol de preguntas que empieza en «¿Salió bien?». Por el sí, en verde: ¿se creó algo? 201 con `Location`; ¿termina después? 202 con `Location`; ¿nada que devolver? 204; si no, 200. Por el no, la pregunta «¿de quién es la culpa?». Del cliente, en naranja, en orden: ¿no se pudo leer? 400; ¿no sé quién eres? 401; ¿sé quién eres y no puedes? 403; ¿no existe, o no debes saber que existe? 404; ¿choca con el estado del recurso? 409; ¿se entiende pero no cumple las reglas? 422; ¿demasiadas peticiones? 429; además, 405 y 415. Del servidor: 500 por un error propio, 502 si falló un servicio del que depende, 503 por sobrecarga o mantenimiento y 504 si ese servicio no respondió a tiempo.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-2))

La API de pedidos usa estos, cada uno con su código de error en kebab-case:

| Estado | Cuándo, en el servicio de pedidos | `codigo` del error |
|---|---|---|
| `200 OK` | se leyó el pedido o la lista |  |
| `201 Created` | se creó un pedido, un pago o una cancelación; va con `Location` |  |
| `202 Accepted` | la Pasarela Ejemplo confirmará después (capítulo 17) |  |
| `204 No Content` | se borró algo y no hay nada que devolver |  |
| `400 Bad Request` | el JSON no se pudo leer, o un parámetro de la consulta no sirve | `json-invalido`, `parametro-invalido` |
| `401 Unauthorized` | falta el token o venció (capítulo 11) | `no-autenticado` |
| `403 Forbidden` | se sabe quién es, y no tiene permiso | `sin-permiso` |
| `404 Not Found` | el pedido no existe, o es de otra persona | `pedido-no-encontrado` |
| `405 Method Not Allowed` | el recurso existe, pero no con ese método; va con `Allow` | `metodo-no-permitido` |
| `409 Conflict` | pagar un pedido que no está «creado» | `pedido-no-pagable` |
| `415 Unsupported Media Type` | el cuerpo no es `application/json` | `tipo-no-soportado` |
| `422 Unprocessable Content` | el JSON se entiende, pero una línea tiene cantidad 0 | `pedido-invalido` |
| `500 Internal Server Error` | algo falló adentro; el detalle va al registro | `error-interno` |

Tres pares se confunden siempre, y conviene fijarlos:

- **400 o 422.** Los lineamientos usan `400` cuando el servidor no pudo leer la petición (JSON cortado, un `limite=mil` donde va un número) y `422` cuando la leyó bien y no cumple las reglas del negocio (una cantidad 0, un producto que no existe). El `422` nació en WebDAV y la semántica actual de HTTP ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)) lo adoptó con el nombre *Unprocessable Content*. Muchas APIs usan `400` para los dos casos; lo importante es elegir y no mezclar.
- **401 o 403.** El nombre del `401`, *Unauthorized*, es un error histórico: significa «no autenticado», no sé quién eres, y va con la cabecera `WWW-Authenticate`. El `403` es «sé quién eres, y no puedes».
- **403 o 404 para lo ajeno.** Si Renata pide un pedido de otra clienta, un `403` le confirma que ese pedido existe, y eso ya es información para un curioso que prueba números. Los lineamientos responden `404`, igual que la lista de tareas de Aplicaciones web cuando la tarea es de otro usuario. Los ataques que aprovechan estos descuidos están en el capítulo 18.

> **Laboratorio interactivo: Elige el código de estado: diez situaciones del servicio de pedidos**
>
> Diez tarjetas, cada una con una situación del servicio de pedidos: consultar el 59521, crear el pedido nuevo, un pago que confirma la Pasarela Ejemplo minutos después, una tarjeta guardada que se borra, un JSON cortado, una petición sin token, el pedido de otra clienta, pagar un pedido entregado, una cantidad 0 y la base de datos caída. Elige un código para cada una y lee por qué es ese, y qué dice el código que elegiste si te equivocaste.
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-2

## El sobre de respuesta: `data` para el éxito, sin campos redundantes como `success`

Una respuesta exitosa de la API de pedidos lleva su contenido dentro de un objeto con una sola clave, `data`. A esa envoltura se le llama **sobre** (*envelope*):

```
{"data": {"pedidoId": 59521, "estado": "entregado", "total": {"monto": "173.70", "moneda": "USD"}}}
```

Una lista también va en `data`, como un arreglo, y lo que no es un pedido sino información sobre la respuesta (cuántos se pidieron, dónde sigue la página) va en un segundo campo, `meta`. Nada más va en la raíz.

*Diagrama: **El sobre de respuesta, en tres tarjetas.** A la izquierda, un éxito `200` con `{"data": {…}}` y, tachado en naranja, lo que no va: `"success": true`, `"status": "ok"` y `"code": 200`, que repiten la primera línea de la respuesta. En el centro, una lista con `data` como arreglo y `meta` con `limite` y `siguienteCursor`. A la derecha, un error `404` con `error` (`codigo`, `mensaje`, `detalles`) y `traceId` afuera, cada campo con para quién es: el código para el programa, el mensaje para la persona, los detalles por campo y el `traceId` para encontrar el caso. Al pie: el código de estado dice si salió bien; el cuerpo dice qué.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-3))

¿Por qué un sobre, si el pedido solo ya es un objeto JSON? Por tres razones:

1. **Lugar para crecer.** Si el pedido va suelto en la raíz y mañana hace falta agregar información de paginación o un aviso de obsolescencia, no hay dónde ponerla sin mezclarla con los campos del pedido. Con el sobre, `meta` está ahí desde el principio.
2. **La misma forma en todas partes.** El cliente sabe que el éxito siempre está en `data` y el error siempre en `error`, en cualquier servicio. Un solo envoltorio en el código del cliente lee todas las respuestas.
3. **Nunca un arreglo en la raíz.** Hace años, en algunos navegadores, una respuesta que era un arreglo JSON suelto podía leerse desde otro sitio con un ataque llamado *JSON hijacking*. Los navegadores actuales ya no lo permiten, pero la costumbre de envolver quedó, y además deja lugar para `meta`.

El sobre de los lineamientos no lleva campos como `success`, `ok`, `status` o `code`. El motivo es que **repiten lo que ya dice el código de estado**, y lo repetido termina contradiciéndose. Todo equipo que mantuvo una API con `success` encontró alguna vez un `200 OK` con `{"success": false}` (¿salió bien o mal?) o un `500` con `{"success": true}`. Con el código de estado como única fuente, esa pregunta no existe. La regla corta del pie de la figura lo resume: el código dice si salió bien; el cuerpo dice qué. Y un `204` no lleva cuerpo.

## Errores con código, mensaje, detalles y `traceId`

Un error de la API de pedidos tiene siempre esta forma:

```
{
  "error": {
    "codigo": "pedido-invalido",
    "mensaje": "El pedido no cumple las reglas.",
    "detalles": [
      {"campo": "lineas[0].cantidad", "problema": "debe ser 1 o más"}
    ]
  },
  "traceId": "9daa37e51b591d75"
}
```

Cada parte es para alguien distinto, como vio Ingeniería de software en su capítulo de errores:

- **`codigo`** es para el programa. Es estable, en kebab-case, y no cambia aunque cambie la redacción o el idioma del mensaje: la app decide qué mostrar según `pedido-no-pagable`, nunca buscando palabras dentro del mensaje.
- **`mensaje`** es para la persona: en su idioma, sin jerga y, si se puede, con lo que puede hacer. Nunca la traza, el nombre de una tabla ni el texto de la excepción de la base de datos, que no le sirven a nadie afuera y le enseñan a un atacante cómo está hecho el sistema.
- **`detalles`** es opcional: una lista con un elemento por cada problema, para que un formulario marque cada campo. El revisor del proyecto exige que, si está, sea una lista.
- **`traceId`** está fuera de `error`, al lado. Es el identificador único de la petición: el mismo valor viaja en la cabecera `X-Trace-Id` de toda respuesta y en cada línea del registro del servidor que tenga que ver con ella. Cuando Renata llama porque «le salió un error», el código que dicta lleva a Diego a la línea exacta del registro.

Un error `500` sigue la misma forma, con un `codigo` genérico (`error-interno`), un mensaje genérico y el `traceId`. El detalle de lo que falló va al registro, nunca a la respuesta.

### El estándar alternativo: *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457))

El sobre de los lineamientos no es la única forma pública de escribir errores. Existe un estándar de la IETF para eso: ***Problem Details for HTTP APIs***, publicado en marzo de 2016 como [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807) y reemplazado en julio de 2023 por el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). Define un tipo de medio propio, `application/problem+json`, y cinco campos con nombre fijo: `type` (una URI que identifica el tipo de problema, `about:blank` si no hay uno), `title` (un resumen corto que no cambia de un caso a otro del mismo tipo), `status` (el código HTTP), `detail` (la explicación de este caso) e `instance` (una URI de este caso concreto). Admite **miembros de extensión** (*extension members*): campos propios como `traceId`.

*Diagrama: **El mismo error con el sobre de los lineamientos y con *Problem Details*.** Arriba, lado a lado: el sobre propio (`application/json`, con `error.codigo`, `error.mensaje` y `traceId`) y el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (`application/problem+json`, con `type`, `title`, `status`, `detail`, `instance` y `traceId` como extensión). Flechas unen los campos equivalentes: `codigo` con `type`, `mensaje` con `detail`, `traceId` con `traceId`. Abajo, cuándo conviene cada uno: el sobre propio si la casa ya lo usa en todos sus servicios y los clientes son propios; *Problem Details* si la API es pública, si conviven equipos y frameworks distintos o si el framework y el gateway ya lo producen.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-4))

La traducción es casi uno a uno, y el proyecto la tiene en `sobre.py` (`a_problem_details`). La diferencia de fondo no es técnica, es de quién lee. *Problem Details* tiene a su favor ser un estándar: Spring Framework 6 lo trae con la clase `ProblemDetail`, ASP.NET Core con su servicio de *Problem Details*, y muchas bibliotecas de clientes y gateways lo reconocen por su `Content-Type`, sin documentación extra. El sobre propio tiene a su favor la simetría (éxito en `data`, error en `error`, siempre un objeto con una clave conocida) y un código corto y legible en lugar de una URI. Una regla práctica:

- Si la casa ya tiene un sobre y lo usan todos sus servicios y sus clientes, se sigue con él. Cambiar la forma de los errores es un cambio que rompe a todos.
- Si la API es pública o la integran terceros, o si cada equipo usa un framework distinto que ya produce *Problem Details*, conviene el estándar.
- Mezclar los dos en una misma API es lo único claramente malo: el cliente tendría que preguntar en cada respuesta qué forma trae.

Este curso sigue el sobre propio porque es el que ya usan los demás cursos de la biblioteca, y el capítulo 25, al hablar de los prompts del backend, lo nombra igual.

> **Laboratorio interactivo: Revisor de APIs: pega una respuesta JSON y el lab marca lo que no cumple**
>
> Pega una respuesta JSON, elige su código de estado y, si quieres, escribe su ruta. El revisor aplica las mismas reglas que `revisor.py` del proyecto: el sobre (`data`, `meta`, `error`, `traceId`), los campos redundantes, camelCase en las claves, el código en kebab-case, el dinero como texto con su moneda, las fechas con zona, los identificadores demasiado grandes y las rutas (versión, plural, sin verbos). Empieza por los ejemplos «Mala» y «Pago raro», y prueba a cambiar el estado de una respuesta buena a 404.
>
> Pega una respuesta JSON (o elige un ejemplo), indica su código de estado y, si quieres, la ruta. El revisor aplica las mismas reglas que `cap14_lineamientos/revisor.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-1

### Práctica (en la terminal): Pasa respuestas por el revisor, también una de la API en vivo

Vas a revisar los tres ejemplos del capítulo y después una respuesta real de la API de pedidos v1. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del revisor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/respuesta-mala.json
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/error-malo.json --estado 404 --ruta /api/obtenerPedido/99999

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/respuesta-mala.json
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/error-malo.json --estado 404 --ruta /api/obtenerPedido/99999
```

Ahora levanta la API en esa terminal con `python -m cap14_lineamientos.servidor`, abre otra, entra a `pedidos-ejemplo`, activa el entorno y escribe:

```
# Windows (PowerShell)
curl.exe -s -o respuesta.json http://localhost:8000/api/v1/pedidos/99999
python -m cap14_lineamientos.revisor respuesta.json --estado 404
Get-Content respuesta.json

# macOS y Linux
curl -s -o respuesta.json http://localhost:8000/api/v1/pedidos/99999
python -m cap14_lineamientos.revisor respuesta.json --estado 404
cat respuesta.json
```

1. Compara los hallazgos de `respuesta-mala.json` con el archivo: busca cada clave que señala.
2. En el error malo, cuenta cuántos hallazgos son del cuerpo y cuántos de la ruta.
3. Revisa la respuesta real y mírala con tus ojos. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** la respuesta mala tiene cinco hallazgos: `campo-redundante` (`success`), dos `clave-no-camel` (`data.pedido_id` y `data.Estado`), `fecha-sin-zona` (`data.creadoEn` sin la `T` ni la zona) y `dinero-como-numero` (`data.total`). El error malo tiene tres del cuerpo (`success`, el código `PEDIDO_NO_ENCONTRADO` que no es kebab-case y el `traceId` que falta) y tres de la ruta (sin versión, `obtenerPedido` no es kebab-case y tiene un verbo). Cada vez que encuentra algo, el revisor sale con código 1, para poder usarlo en una revisión automática. La respuesta real dice `Cumple los lineamientos.`: un `404` con `pedido-no-encontrado`, su mensaje y un `traceId` de 16 caracteres que cambia en cada petición. Si usas Git Bash en Windows, escribe `MSYS_NO_PATHCONV=1` antes del segundo comando del revisor, o la ruta `/api/...` se convierte en una ruta de disco.

## Paginación, filtros y orden

La lista de pedidos de Tienda Ejemplo no cabe en una respuesta: en octubre de 2026 la tienda vendió por más de 780 mil dólares, y cada venta es un pedido. Una API que devuelve todo en un `GET /api/v1/pedidos` tarda, gasta memoria en los dos lados y se cae el día que la tabla crece. La **paginación** (*pagination*) parte la lista en páginas, y hay dos formas de pedir la siguiente.

La primera es por **desplazamiento** (*offset pagination*): «sáltate 40 y dame 20», `?desplazamiento=40&limite=20`. Es la más intuitiva, se traduce directo a `OFFSET 40 LIMIT 20` en SQL y permite saltar a la página 7. Tiene dos problemas. Uno de rendimiento: para saltarse 100 000 filas, la base de datos igual las recorre. Y uno de corrección, que es el que importa aquí: **las posiciones se mueven**. Si mientras Renata mira la página 1 llegan dos pedidos nuevos al principio, todo se corre dos lugares, y la página 2 le repite los dos últimos que ya vio. Si en cambio un pedido sale de la lista, otro queda sin ver.

La segunda es por **cursor** (*cursor pagination* o *keyset pagination*): «dame 20 más viejos que el último que viste». La respuesta trae un **cursor**, un marcador opaco que el cliente devuelve tal cual en la petición siguiente; el servidor lo traduce a una condición como `WHERE pedido_id < 59518`, que con un índice es rápida en cualquier página. Como el cursor recuerda un elemento y no una posición, los pedidos que llegan o salen no lo mueven. A cambio, no se puede saltar a la página 7: solo avanzar.

*Diagrama: **Paginación por desplazamiento y por cursor sobre una lista que cambia.** Arriba, la página 1 de 4 en 4: 59521, 59520, 59519 y 59518, en verde. En la segunda fila, mientras se lee, llegan 59523 y 59522 al principio y todo se corre dos lugares. Abajo a la izquierda, en naranja, la página 2 por desplazamiento (`?desplazamiento=4&limite=4`) trae 59519, 59518, 59517 y 59516: dos repetidos. Abajo a la derecha, en verde, la página 2 por cursor (más viejos que el 59518) trae 59517, 59516, 59515 y 59514, sin repetir. Al pie: el desplazamiento cuenta posiciones, y las posiciones se mueven; el cursor recuerda el último que viste.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-5))

Los lineamientos piden cursor para las listas que cambian, como los pedidos, y la API v1 lo implementa así:

```
GET /api/v1/pedidos?limite=2

200 OK
Link: </api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ>; rel="next"

{"data": [{"pedidoId": 60236, …}, {"pedidoId": 60235, …}],
 "meta": {"limite": 2, "siguienteCursor": "YW50ZXNEZTo2MDIzNQ"}}
```

El cursor viaja en dos lugares: en `meta.siguienteCursor` para quien lee el cuerpo, y en la cabecera `Link` con la relación `next`, el estándar de enlaces del [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) que usa, por ejemplo, la API REST de GitHub. Cuando no hay más páginas, `siguienteCursor` es `null` y la cabecera no aparece. El cursor parece un texto al azar, pero es solo `antesDe:60235` codificado en Base64: opaco no quiere decir secreto, quiere decir que el cliente no lo arma ni lo interpreta, y así el servidor puede cambiar su formato sin romper a nadie.

Los **filtros** y el **orden** son parámetros de la consulta, con nombres en camelCase y valores simples:

- `?estado=entregado&clienteId=1042`: cada filtro es un campo del recurso con el valor buscado.
- `?orden=-creadoEn`: el campo por el que se ordena, con un signo menos para el orden descendente. Es el valor por defecto: lo más nuevo primero.
- `?limite=20`: cuántos por página, con un máximo (100 en la API). Sin máximo, cualquiera pide un millón.

Un parámetro que no sirve responde `400` con el código `parametro-invalido` y un detalle por cada problema. Lo que los lineamientos no piden es el **total** de elementos en cada página: contar todos los pedidos que cumplen un filtro obliga a la base de datos a recorrerlos todos, y en una tabla grande es lo más caro de la consulta. Si una pantalla lo necesita, se ofrece aparte. Cómo se escriben esos índices y por qué el `OFFSET` grande es lento está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

> **Laboratorio interactivo: Paginación por desplazamiento y por cursor sobre una lista que cambia mientras la recorres**
>
> Doce pedidos simulados, del 59521 al 59510, y dos lectores que recorren la misma lista: uno por desplazamiento y otro por cursor. Pide la página siguiente, haz llegar pedidos nuevos o saca de la lista uno que ya se vio, cambia el límite, y mira en cada columna las páginas que recibe cada lector, con los repetidos en naranja y la cuenta de saltados. Las cifras son las mismas de `paginacion.py`.
>
> La lista en el servidor, del más nuevo al más viejo (simulada):
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-3

### Práctica (en la terminal): Recorre la lista de pedidos con el cursor

Vas a crear tres pedidos en la API v1 y recorrer la lista de dos en dos siguiendo el cursor. Necesitas el proyecto con el entorno virtual activado. En una terminal, desde `pedidos-ejemplo`, levanta la API con `python -m cap14_lineamientos.servidor`. En otra, también desde `pedidos-ejemplo`:

```
# Windows (PowerShell)
python -m cap14_lineamientos.paginacion
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=2"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=mil&estado=perdido"

# macOS y Linux
python -m cap14_lineamientos.paginacion
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -i "http://localhost:8000/api/v1/pedidos?limite=2"
curl -i "http://localhost:8000/api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ"
curl -i "http://localhost:8000/api/v1/pedidos?limite=mil&estado=perdido"
```

1. En la salida de `paginacion.py`, busca los repetidos y los saltados de cada forma.
2. En la primera página de la API, busca la cabecera `Link` y el campo `meta`.
3. Compara el cursor de la primera página con el que usa el comando siguiente.
4. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** `paginacion.py` muestra la página 2 por desplazamiento con `repetidos: [59519, 59518]` cuando llegan dos pedidos, y con `saltados: [59517]` cuando el 59520 sale de la lista; por cursor, ninguno. En la API, los tres pedidos nuevos son el 60234, el 60235 y el 60236. La primera página trae el 60236 y el 60235, `"siguienteCursor": "YW50ZXNEZTo2MDIzNQ"` y una cabecera `Link` con la dirección de la página siguiente, el mismo cursor y `rel="next"`. La segunda trae el 60234 y el 59521 con `"siguienteCursor": null`, y sin cabecera `Link`. La última responde `400` con `parametro-invalido` y dos detalles, uno para `limite` y otro para `estado`. Toda respuesta trae `X-Trace-Id`. Si reinicias el servidor, los pedidos nuevos desaparecen y el cursor apunta a otra lista.

## Fechas, dinero e identificadores en JSON

JSON tiene pocos tipos: texto, número, verdadero o falso, nulo, arreglo y objeto. No tiene fechas ni dinero, y sus números esconden una trampa. Los lineamientos fijan cómo viaja cada cosa.

**Las fechas van en ISO 8601 con zona horaria**: `"creadoEn": "2026-10-14T19:32:05-05:00"`. La **ISO 8601** es la norma internacional para escribir fechas y horas, y el **[RFC 3339](https://www.rfc-editor.org/rfc/rfc3339)** es el perfil que usan los protocolos de Internet: año, mes y día con guiones, la letra `T`, la hora y la diferencia con UTC. El `-05:00` dice que es la hora de la tienda, cinco horas menos que UTC: la de Quito, donde vive Renata. Sin zona, «19:32» es ambiguo para una tienda que vende en diez ciudades, y una fecha como `14/10/2026` además se lee distinto según el país. Una fecha sin hora (un día de entrega, una fecha de nacimiento) va solo con la fecha: `"2026-10-20"`. Y nunca como número de segundos desde 1970: es exacto, pero nadie lo puede leer en un registro.

**El dinero va como texto decimal, con su moneda**: `"total": {"monto": "173.70", "moneda": "USD"}`. La moneda va con su código de tres letras de la norma **ISO 4217** (`USD`, `PEN`, `MXN`), porque un monto sin moneda no es dinero. El monto va como texto y no como número por una razón que el proyecto muestra en vivo: los números de JSON se leen, en casi todos los lenguajes, como **coma flotante binaria** (*binary floating point*, el formato IEEE 754 de 64 bits), y en ese formato 0,1 no tiene representación exacta, como 1/3 no la tiene en decimal. En Python, `13.90 + 79.90 * 2`, el total del pedido 59521, da `173.70000000000002`. Con `Decimal`, da `173.70`. El error es diminuto, pero no desaparece: se acumula al sumar miles de pedidos, hace fallar una comparación tan simple como «¿el pago cubre el total?» y, al redondear, puede mover un céntimo que después alguien tiene que explicar en el cierre del mes. El servidor calcula en decimal (`Decimal` en Python, `BigDecimal` en Java, `decimal` en C#) y manda texto, para que el cliente no lo convierta a coma flotante sin darse cuenta. Hay otra convención pública válida: enteros en la unidad más chica de la moneda, como hace la API de Stripe (`"amount": 17370` son 173,70). Los lineamientos eligen el texto decimal porque se lee igual que en la factura.

*Diagrama: **Fechas, dinero e identificadores en JSON.** Arriba a la izquierda, el dinero: `13.90 + 2 × 79.90` da `173.70000000000002` en coma flotante (naranja) y `173.70` en decimal (verde), y debajo el JSON con el monto como texto y la moneda `USD`. Arriba a la derecha, la fecha `2026-10-14T19:32:05-05:00` subrayada por partes: fecha, hora y zona, con la nota de que `-05:00` es la hora de la tienda (Quito). Abajo, los identificadores: JavaScript lee todo número de JSON como coma flotante de 64 bits, exacto solo hasta 9 007 199 254 740 991 (2⁵³ − 1); el `pedidoId` 59521 cabe de sobra, y un identificador de 64 bits generado al azar va como texto.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-6))

**Los identificadores** van como números mientras quepan, y como texto cuando no. JavaScript lee cualquier número de JSON como coma flotante de 64 bits, que representa sin error los enteros solo hasta 2⁵³ − 1, es decir 9 007 199 254 740 991. El pedido 59521 cabe de sobra. Pero un identificador de 64 bits generado por un sistema distribuido puede pasarse, y entonces el navegador lo redondea sin avisar: dos pedidos distintos quedan con el mismo número en la pantalla. Le pasó a Twitter en 2010, cuando sus identificadores crecieron, y por eso su API empezó a mandar cada uno dos veces, como número (`id`) y como texto (`id_str`). Los identificadores que no son números (un UUID, un código como `SKU-00017`) siempre van como texto.

### Práctica (en la terminal): El mismo error en dos formatos, y el céntimo que se pierde

Vas a ver el error 404 de la API con el sobre de los lineamientos y con *Problem Details*, y a comprobar en tu Python el total del pedido 59521 en coma flotante y en decimal. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap14_lineamientos.demo
python -m cap14_lineamientos.codigos
python -m pytest cap14_lineamientos
```

1. En la primera parte de la demo, une cada campo del sobre con su equivalente en *Problem Details*.
2. Busca los dos `Content-Type` que imprime.
3. Lee la última parte: el total del pedido 59521 en `float` y en `Decimal`.

**Qué observar:** los dos errores llevan el mismo `traceId` (`9daa37e51b591d75`, de una semilla fija). El `codigo` `pedido-no-encontrado` reaparece al final de la URI de `type`, el `mensaje` pasa a `detail`, y `title` dice «Pedido no encontrado», igual para cualquier pedido que falte. El primero es `application/json` y el segundo `application/problem+json`. Al final, `0.1 + 0.2` da `0.30000000000000004` en `float` y `0.3` en `Decimal`, y el pedido 59521 da `173.70000000000002` contra `173.70`. `codigos.py` imprime las diez situaciones del laboratorio con su código y su porqué, y las pruebas terminan con `11 passed`: una de ellas pasa cada respuesta de la API por el revisor.

> **En la práctica.** Las guías públicas de APIs no se quedan en un documento: los equipos que las toman en serio las revisan con programas. Zalando, que publica sus *RESTful API Guidelines*, mantiene además **Zally**, un revisor de código abierto que lee la descripción OpenAPI de una API y marca las reglas que no cumple, como hace en pequeño `revisor.py` con una respuesta. Lo mismo hace **Spectral**, de Stoplight, con reglas que cada equipo escribe a su medida. El efecto en un equipo como el de Diego es que los lineamientos dejan de depender de la memoria del revisor de turno: la revisión automática marca el `success` o la ruta en singular antes de que llegue a una persona, y la discusión humana se queda con lo que un programa no puede juzgar, como si un recurso está bien elegido. El capítulo siguiente escribe esa descripción OpenAPI para la API de pedidos.

## Lo que te llevas

**Una API predecible: el mismo sobre, los mismos códigos y los mismos nombres en todos los servicios.** El problema era que REST dice qué restricciones cumplir, pero no cómo nombrar, versionar ni responder, y cada equipo resolvía a su manera. Estos lineamientos de referencia fijan esas decisiones para la API de pedidos y para los demás cursos de la biblioteca: recursos en plural y en kebab-case con JSON en camelCase, la versión mayor en la ruta, el código de estado más específico para cada caso (con 400 y 422, 401 y 403, y el 404 que esconde lo ajeno bien separados), el éxito dentro de `data` sin campos que repitan el código, los errores con `codigo`, `mensaje`, `detalles` y un `traceId` que lleva al registro, la paginación por cursor con `meta` y `Link`, y las fechas con zona, el dinero en decimal con su moneda y los identificadores grandes como texto. *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) es la alternativa estándar para los errores, y la elección depende de quién lee la API. Lo que no se negocia es usar una sola forma en todos lados. El capítulo siguiente escribe todo esto en un contrato que una máquina puede leer.

## Pruébate

### Pruébate

- **¿Por qué la ruta usa kebab-case y el JSON camelCase, en lugar de un solo estilo?**
  Respuesta: En la ruta, las minúsculas con guiones evitan sorpresas con servidores que no distinguen mayúsculas y con guiones bajos que se esconden en un enlace subrayado. En el JSON, camelCase es la forma en que JavaScript, el lenguaje de casi todos los clientes, nombra sus propiedades.
- **¿Cuándo merece una API pasar de `/api/v1` a `/api/v2`?**
  Respuesta: Solo ante un cambio que rompe a los clientes: quitar o renombrar un campo de la respuesta, volver obligatorio uno de la petición, cambiar un tipo. Agregar un campo opcional no la merece.
- **¿Qué problema trae un campo `"success": true` en el cuerpo?**
  Respuesta: Repite lo que ya dice el código de estado, y lo repetido termina contradiciéndose: aparecen respuestas `200` con `"success": false`, y nadie sabe si salió bien.
- **Un pedido llega con una línea de cantidad 0. ¿400 o 422, y por qué?**
  Respuesta: 422, en estos lineamientos: el JSON se pudo leer, pero no cumple una regla del negocio. El 400 queda para lo que no se pudo leer (JSON roto, un parámetro con un valor imposible).
- **¿Para quién es cada parte de un error: `codigo`, `mensaje`, `detalles` y `traceId`?**
  Respuesta: El código es para el programa (estable, en kebab-case), el mensaje para la persona, los detalles para marcar cada campo y el `traceId` para encontrar la petición en el registro.
- **¿Por qué la paginación por desplazamiento repite pedidos cuando llegan pedidos nuevos, y el cursor no?**
  Respuesta: Porque el desplazamiento cuenta posiciones, y los pedidos nuevos al principio corren todo hacia atrás. El cursor recuerda el último elemento visto y pide los que vienen después de él.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el ***JSON hijacking*** y qué cambio en los navegadores lo volvió imposible?
   Pista: busca «JSON hijacking array constructor».
2. ¿Qué diferencia hay entre el **redondeo bancario** (*banker's rounding*, al par) y el redondeo hacia arriba en la mitad, y cuál usa `Decimal.quantize` de Python por defecto?
   Pista: busca «ROUND_HALF_EVEN Python decimal».
3. ¿Cómo se pagina por cursor cuando la lista se ordena por un campo que se repite, como una fecha con dos pedidos en el mismo segundo?
   Pista: busca «keyset pagination tie breaker».
4. ¿Qué son los **identificadores ordenables por tiempo** como Snowflake, ULID o UUID versión 7, y por qué se usan en sistemas distribuidos?
   Pista: busca «UUIDv7 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)».
5. ¿Qué es la cabecera `Deprecation` y en qué se diferencia de `Sunset`?
   Pista: busca «[RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) Deprecation header».

## Para saber más

### Para saber más

- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) · el estándar alternativo para los errores, que reemplazó al RFC 7807, en inglés
- [RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) · las guías públicas de Zalando, una de las más completas, con reglas numeradas y su porqué, en inglés
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) · las guías de Microsoft para sus APIs REST, en inglés
- [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) · cómo pagina la API de GitHub con la cabecera Link, en inglés
- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) · el perfil de ISO 8601 que usan los protocolos de Internet, en inglés
