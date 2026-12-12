---
titulo: "API Gateway, BFF, service mesh y la evolución de las APIs"
curso: "Backend y APIs"
posicion: "Capítulo 23 de 25"
url: https://aaramirez.github.io/backend/23-gateway-y-evolucion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# API Gateway, BFF, service mesh y la evolución de las APIs

*Con cinco servicios, cada cliente tendría que saber dónde vive cada uno, cómo autenticarse en cada uno y qué hacer cuando uno cambia de forma. Este capítulo pone una sola puerta de entrada delante de todos (el API Gateway), una API hecha a la medida de cada pantalla (el BFF) y una malla que se ocupa del tráfico entre servicios (el service mesh). Después mira el tiempo: qué cambios rompen a los clientes, cuándo crear /api/v2, cómo avisar con las cabeceras Deprecation y Sunset que una versión se va a apagar, y cómo reemplazar el sistema viejo de la tienda por partes, ruta por ruta, sin que nadie lo note: el strangler fig.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/23-gateway-y-evolucion.html.

## API Gateway: enrutar, autenticar, limitar y observar en un solo lugar

El servicio de pedidos de Tienda Ejemplo ya no está solo. Desde el capítulo 20 conversa con `pagos`, `inventario`, `envios` y `notificaciones`, y desde el anterior se defiende cuando alguno falla. Pero visto desde afuera, el sistema tiene un problema de modales: la app de la tienda tendría que saber la dirección de cada servicio, autenticarse en cada uno, conocer el límite de peticiones de cada uno y, cuando Diego Paz mueva `envios` a otra máquina, recibir una actualización. Cinco puertas para una sola casa.

> **Imagínalo así.** Piensa en la recepción de un edificio de oficinas. Quien llega no recorre los pisos buscando a quién preguntarle: se anuncia en la recepción, muestra su identificación, le dan una credencial y le dicen a qué piso ir. Si una empresa se muda del piso 3 al 7, el visitante ni se entera: la recepción ya lo sabe. Y la recepción lleva un registro de quién entró, a qué hora y a dónde fue. Una sola entrada hace el control una vez, en lugar de que cada oficina lo repita.

Esa recepción es el **API Gateway** (*API gateway*, puerta de entrada de la API): un servicio que se pone delante de todos los demás y por el que pasan todas las peticiones de afuera. Hace, en un solo lugar, lo que de otro modo cada servicio repetiría:

- **Enrutar** (*routing*): mira la ruta de la petición y decide a qué servicio va. `/api/v1/pedidos` al servicio de pedidos, `/api/v1/productos` al catálogo.
- **Autenticar** (*authentication*): verifica el token del capítulo 11 y le pasa al servicio la identidad ya comprobada, en una cabecera como `X-Cliente-Id`. El servicio deja de ver el token.
- **Limitar** (*rate limiting*): aplica la cubeta de fichas del capítulo 18 por cliente, y responde `429` con `Retry-After` a quien se pasa.
- **Observar** (*observability*): le pone a cada petición un traceId y escribe una línea de registro con quién pidió qué, a dónde fue, qué código volvió y cuánto tardó. Las métricas y trazas que se arman con eso son tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

Puede hacer más (terminar TLS, comprimir, guardar en caché, transformar peticiones), pero esas cuatro son el núcleo. El proyecto trae un gateway de unas cien líneas en `cap23_gateway_y_evolucion/gateway.py`, escrito con la biblioteca estándar para que se vea cada paso:

```
def _atender(self, trace_id, linea):
    ruta = buscar_por_prefijo_mas_largo(self.path)
    if ruta is None:
        return self._error(404, "ruta-desconocida", ...)
    if not ruta.publica:
        token = token_de(self.headers.get("Authorization", ""))
        if token not in tokens:
            return self._error(401, "no-autenticado", ...)   # con WWW-Authenticate: Bearer
    espera = cubeta.tomar(cliente)
    if espera:
        return self._error(429, "demasiadas-peticiones", ...)  # con Retry-After
    return self._reenviar(ruta, cliente, trace_id)   # timeout 2 s, X-Trace-Id, X-Cliente-Id
```

*Diagrama: **El recorrido de una petición por el API Gateway.** A la izquierda, la web y la app de Tienda Ejemplo. En el centro, el gateway como una banda con cinco estaciones en fila: «traceId» (le pone uno o respeta el que trae), «ruta» (busca el prefijo más largo), «token» (valida el Bearer y anota el cliente 1042), «límite» (una cubeta de fichas por cliente) y «reenvío» (timeout de 2 s, con X-Trace-Id y X-Cliente-Id). De cada estación sale hacia abajo, en naranja, su respuesta de error con el sobre del capítulo 14: 404 ruta-desconocida, 401 no-autenticado, 429 demasiadas-peticiones con Retry-After, 502 o 504. A la derecha, los servicios detrás: el sistema viejo, `pedidos` y el BFF. Abajo, una línea de registro en JSON con el traceId, la ruta, el cliente, el destino, el código y los milisegundos.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-1))

Los errores del gateway usan el mismo sobre que los servicios, `{"error": {"codigo", "mensaje"}, "traceId"}`, con códigos en `kebab-case`: para el cliente, el gateway y los servicios son una sola API. Y hay un límite que conviene tener claro: el gateway **autentica**, pero no **autoriza** cada recurso. Sabe que quien llama es Renata, pero no sabe si el pedido que pide es de ella. Esa autorización por objeto, la que evita el BOLA del capítulo 18, la sigue haciendo el servicio de pedidos.

En producción el gateway es un producto. Kong y Tyk son gateways de código abierto; Envoy, NGINX y Traefik son proxies que se configuran como gateway; y cada nube tiene el suyo (Amazon API Gateway, Azure API Management, Google Apigee). Todos hacen las cuatro tareas del núcleo, configuradas en un archivo o una consola, en lugar de escritas a mano. El riesgo que comparten también es uno: el gateway es un punto por donde pasa todo, así que se despliega con varias réplicas y se mantiene delgado. Si empieza a contener reglas de negocio, deja de ser una recepción y se convierte en un monolito escondido.

> **Laboratorio interactivo: Configura un API Gateway: rutas, autenticación y límites, y mira el recorrido de cada petición**
>
> Elige una petición (sin token, con el token de Renata, a una ruta que no existe, a la versión 2, o una ráfaga de ocho seguidas), cambia la tabla de rutas, haz pública o privada cada ruta, ajusta la capacidad de la cubeta y apaga el servicio de pedidos. Mira por qué estaciones del gateway pasa cada petición, dónde se detiene, qué responde y la línea de registro que deja. Simulado, con las mismas reglas que `gateway.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-lab-1

### Práctica (en la terminal): Un gateway delante de tres servicios

Vas a levantar el sistema del capítulo (el sistema viejo, el servicio de pedidos nuevo, el BFF y el gateway delante) y a pedirle el pedido 59521 de Renata de cuatro formas. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado y dos terminales en la carpeta del proyecto. En la primera:

```
python -m cap23_gateway_y_evolucion.principal
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v2/pedidos/59521
curl.exe -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/bff/movil/pedidos/59521

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v2/pedidos/59521
curl -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/bff/movil/pedidos/59521
```

1. Compara el código de estado, la cabecera `X-Servicio` y el `X-Trace-Id` de cada respuesta.
2. Mira la primera terminal: una línea de registro en JSON por cada petición.
3. Detén todo con Ctrl+C en la primera terminal.

**Qué observar:** sin token, `401 Unauthorized` con `WWW-Authenticate: Bearer` y el sobre `{"error": {"codigo": "no-autenticado", …}, "traceId": "…"}`, con el mismo traceId que la cabecera. Con token, `X-Servicio: viejo` y el pedido con `"total": {"monto": "173.70", "moneda": "USD"}`. La versión 2 llega de `X-Servicio: pedidos` y cambia `clienteId` por un objeto `cliente`. El BFF devuelve solo cinco campos, pensados para la pantalla de la app. En el registro, la petición sin token tiene `"cliente": null` y `"destino": null`: el gateway la cortó antes de molestar a ningún servicio.

## Backend for Frontend (BFF): una API para la web y otra para el móvil

La pantalla «Mis pedidos» de la app de la tienda muestra, por cada pedido, el número, el estado, el total y una frase como «Reloj de pared modelo C y 1 producto más». La página de la web muestra mucho más: cada línea con su precio, la dirección, la ciudad de la clienta. Si las dos usan la misma API general, la app descarga en una red móvil campos que nunca muestra, y la web hace tres llamadas (pedido, cliente, productos) para armar una página.

El patrón **Backend for Frontend** (BFF, *backend for frontend*) propone un backend delgado por cada tipo de cliente, que arma exactamente la vista que esa pantalla necesita a partir de los servicios generales. Sam Newman lo describió en 2015, después de verlo funcionar en SoundCloud, donde Phil Calçado le había dado el nombre, y el criterio que propone es organizativo: un BFF por experiencia de usuario, mantenido por el mismo equipo que hace esa interfaz.

```
def movil(m, ctx):                          # GET /bff/movil/pedidos/59521
    p = obtener(f"{url_pedidos}/api/v2/pedidos/{m.group(1)}")
    otros = len(p["lineas"]) - 1
    return 200, {"data": {"pedidoId": p["pedidoId"], "estado": p["estado"], "total": p["total"],
                          "articulos": sum(li["cantidad"] for li in p["lineas"]),
                          "resumen": p["lineas"][0]["nombre"] + f" y {otros} producto más"}}, {}
```

*Diagrama: **Un BFF por tipo de cliente.** Arriba, dos clientes: la app de la tienda (un teléfono) y la web (una pantalla ancha). Cada uno habla con su propio backend: «BFF móvil» y «BFF web», cada uno con la respuesta que arma al lado. El BFF móvil devuelve cinco campos: pedidoId, estado, total, artículos y resumen («Reloj de pared modelo C y 1 producto más»). El BFF web devuelve el pedido completo, con las dos líneas y la ciudad de la clienta, Quito. Abajo, los servicios generales que los dos usan: `pedidos` (API v2) y el sistema viejo (clientes). Una nota al costado: «cada BFF lo mantiene el equipo de su pantalla; la lógica de negocio sigue en los servicios».* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-2))

El BFF es parecido al gateway, y se pueden confundir. La diferencia es de propósito: el gateway resuelve lo que todas las peticiones tienen en común (rutas, identidad, límites) y no sabe nada de pantallas; el BFF sabe exactamente qué muestra la app y solo eso. En el proyecto, el BFF vive detrás del gateway, en la ruta `/bff`, y aprovecha todo lo que el gateway ya hizo. GraphQL, del capítulo 19, es una alternativa con la misma motivación: en lugar de un backend por pantalla, un esquema donde cada pantalla pide la forma que necesita.

El riesgo del BFF es la duplicación: si el BFF móvil y el BFF web calculan cada uno, a su manera, si un pedido se puede cancelar, tarde o temprano darán respuestas distintas. La regla es que el BFF **arma y traduce**, pero no **decide**: las reglas de negocio siguen en los servicios.

## Service mesh: el tráfico entre servicios con *sidecars*

El gateway cuida la frontera, el tráfico que entra desde afuera, al que se le llama **norte-sur** (*north-south*). Pero en un sistema distribuido la mayor parte del tráfico es interno: `pedidos` llama a `inventario`, `pagos` llama a la pasarela, `envios` avisa a `notificaciones`. Ese tráfico, el **este-oeste** (*east-west*), también necesita timeouts, reintentos, circuit breakers, cifrado y trazas. El capítulo anterior los escribió dentro del código de cada servicio. Con cinco servicios en dos lenguajes, eso son diez implementaciones de lo mismo.

> **Imagínalo así.** Piensa en una flota de camiones donde cada camión lleva su propio copiloto profesional. El conductor solo conduce: decide a dónde ir y qué entregar. El copiloto se encarga del resto: el mapa, los peajes, avisar a la central dónde está, desviarse si una ruta está cortada. Todos los copilotos reciben las instrucciones de la misma central, que puede cambiar la regla para toda la flota con una sola llamada.

Un **service mesh** (*service mesh*, malla de servicios) es esa flota de copilotos. Junto a cada instancia de cada servicio corre un pequeño proxy, el **sidecar** (*sidecar*, el sidecar de una moto), y todo el tráfico del servicio entra y sale a través de él. El servicio cree que llama directamente a `inventario`; en realidad, su sidecar recibe la llamada, la cifra, le aplica el timeout y los reintentos configurados, la registra y la envía al sidecar de `inventario`, que la descifra y la entrega. El conjunto de sidecars es el **plano de datos** (*data plane*), y un componente central, el **plano de control** (*control plane*), les reparte la configuración: qué timeouts, qué reintentos, quién puede hablar con quién.

*Diagrama: **Un service mesh: sidecars y plano de control.** Tres recuadros de servicio, `pedidos`, `inventario` y `pagos`, cada uno con un proxy sidecar pegado a su costado. Las flechas entre servicios no van de servicio a servicio, sino de sidecar a sidecar, con un candado (mTLS) y una etiqueta con lo que agrega el sidecar: timeout, reintentos, circuit breaker, métricas y trazas. Arriba, separado por una línea punteada, el plano de control, con flechas finas hacia cada sidecar: «configuración: timeouts, reintentos, quién puede llamar a quién, certificados». Al costado, en gris, el gateway en el borde con la etiqueta «norte-sur», frente a las flechas entre sidecars con la etiqueta «este-oeste».* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-3))

Lo que gana el sistema es que la resiliencia, la seguridad y la observación del tráfico interno dejan de estar en el código y pasan a ser configuración común. La más valiosa suele ser el **TLS mutuo** (*mutual TLS*, mTLS): cada sidecar tiene un certificado que identifica a su servicio, y cada conexión interna se cifra y se autentica en los dos sentidos, sin que nadie escriba una línea de criptografía. El cifrado por dentro está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

Los nombres que hay que conocer son pocos. Linkerd, de la empresa Buoyant, fue el primero en llamarse a sí mismo malla de servicios, en 2016. Istio, que presentaron Google, IBM y Lyft en 2017, usa como sidecar a Envoy, el proxy que Lyft había liberado en 2016. El costo también es claro: un proxy más por cada instancia (memoria, CPU y unos milisegundos por salto) y un sistema más que operar. Por eso las mallas recientes ofrecen modos sin sidecar por instancia, como el modo «ambient» de Istio, estable desde finales de 2024, con un proxy compartido por máquina. Para tres servicios, una biblioteca de resiliencia en el código suele alcanzar; para cincuenta servicios en varios lenguajes, la malla empieza a pagar su costo. Cómo se instala sobre Kubernetes es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

## Cambios compatibles y cambios que rompen

Hasta aquí, el capítulo miró el espacio: quién está delante de quién. Ahora mira el tiempo. La API de pedidos va a cambiar, porque la tienda cambia, y del otro lado hay clientes que no controla Diego: la app que los usuarios no actualizan, el sistema de un socio logístico, el script de Natalia Herrera que lee los pedidos para el equipo de datos. La pregunta de cada cambio es una sola: ¿algún cliente que hoy funciona deja de funcionar?

Un **cambio compatible** (*backward-compatible change*) es el que los clientes actuales pueden ignorar sin romperse. Un **cambio que rompe** (*breaking change*) es el que obliga a algún cliente a cambiar su código. La lista práctica es corta:

| Cambio en la respuesta o la petición | ¿Rompe? | Por qué |
|---|---|---|
| Agregar un campo a la respuesta (`fechaEstimada`) | No, si el cliente ignora lo que no conoce | Nadie lo estaba leyendo |
| Agregar un campo opcional a la petición | No | Quien no lo manda recibe el comportamiento de antes |
| Agregar un endpoint o un método | No | Nadie lo usaba |
| Quitar un campo de la respuesta (`clienteId`) | Sí | El cliente que lo leía recibe vacío |
| Cambiar el nombre de un campo (`sku` → `codigo`) | Sí | Es quitar uno y agregar otro |
| Cambiar el tipo de un campo (`"173.70"` → `173.7`) | Sí | El cliente que esperaba texto recibe un número |
| Hacer obligatorio un campo de la petición | Sí | Las peticiones de antes ahora reciben 422 |
| Agregar un valor a una lista cerrada (un estado nuevo, `en-revision`) | Depende | Rompe a quien hacía un `switch` sin caso por defecto |

La primera fila tiene una condición importante. Agregar un campo es compatible solo si los clientes son **lectores tolerantes** (*tolerant readers*), el nombre que Martin Fowler le dio en 2011 a la costumbre de leer de una respuesta solo lo que se necesita e ignorar el resto. Un cliente que valida la respuesta contra un esquema que prohíbe campos extra se rompe con cualquier campo nuevo. Por eso conviene pedirle lo mismo a quien consume: ignora lo que no conoces.

`compatibilidad.py` compara dos respuestas de ejemplo, campo por campo, y clasifica cada diferencia. Es una versión mínima de lo que herramientas como oasdiff hacen sobre dos contratos OpenAPI completos (el contrato es el tema del capítulo 15), y que muchos equipos corren en la integración continua para que un cambio que rompe no llegue a producción por descuido.

## Versionar: cuándo crear `/api/v2`

La mejor versión nueva es la que no hace falta. Muchos cambios que parecen romper se pueden hacer compatibles con un poco de paciencia, con el patrón **expandir y contraer** (*expand and contract*, también llamado cambio en paralelo): primero se **agrega** lo nuevo junto a lo viejo (el campo `cliente` además de `clienteId`), se espera a que los clientes migren mirando quién sigue leyendo lo viejo, y solo entonces se **quita** lo viejo. Es lento, pero ningún cliente se rompe en el camino.

Cuando el cambio de fondo es grande (otra forma de representar los recursos, otras reglas de validación, un modelo nuevo), hace falta una **versión nueva** de la API: un contrato distinto que convive con el anterior durante un tiempo. Los lineamientos del capítulo 14 ponen la versión en la ruta, `/api/v1`, y la regla para pasar a `/api/v2` es simple: **solo por cambios que rompen**. Agregar un campo nunca justifica una versión.

En el proyecto, la versión 2 del pedido tiene un único cambio que rompe: el campo `clienteId` desaparece y en su lugar llega un objeto `cliente`, con el número y el nombre, para que la app no tenga que pedir el cliente aparte.

```
// GET /api/v1/pedidos/59521            // GET /api/v2/pedidos/59521
{"data": {"pedidoId": 59521,            {"data": {"pedidoId": 59521,
          "clienteId": 1042,                      "cliente": {"clienteId": 1042,
          "total": {...}, ...}}                               "nombre": "Renata Ortiz"},
                                                  "total": {...}, ...}}
```

La versión en la ruta no es la única opción. Hay APIs que la ponen en una cabecera (`Accept: application/vnd.tienda.v2+json`), en un parámetro (`?version=2`) o la fechan: Stripe, por ejemplo, identifica cada versión con una fecha y cada cuenta queda fijada en la versión del día en que empezó a usar la API. Lo que todas comparten es más importante que dónde va el número: las versiones conviven, cada una se prueba contra su propio contrato, y la vieja tiene fecha de retiro.

*Diagrama: **La vida de una versión: de nueva a apagada.** Una línea de tiempo horizontal con dos franjas, una por versión. La de `/api/v1` empieza en verde («activa»), pasa a ámbar el 1 de diciembre de 2026 («obsoleta: sigue respondiendo igual») y termina en gris el 30 de junio de 2027 («apagada: 410 Gone»). La de `/api/v2` empieza en verde poco antes del 1 de diciembre y sigue. Sobre la franja ámbar, las cabeceras que lleva cada respuesta de la v1: `Deprecation: @1796083200`, `Sunset: Wed, 30 Jun 2027 23:59:59 GMT` y `Link` con `rel="deprecation"`. Debajo, una curva que baja: el tráfico de la v1 según el registro del gateway, y los avisos a los clientes que siguen usándola.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-4))

## Retirar una API: avisos, cabeceras de obsolescencia y fecha de apagado

Publicar `/api/v2` es la parte fácil. Apagar `/api/v1` es la difícil, porque siempre hay alguien que sigue usándola. Retirar una versión con cuidado tiene tres pasos: declararla **obsoleta** (*deprecated*: sigue funcionando igual, pero ya no se recomienda y tiene fecha de fin), avisar por todos los medios, y **apagarla** (*sunset*) en la fecha anunciada.

Los avisos humanos son los de siempre: la documentación, un correo a los desarrolladores registrados, una nota en el registro de cambios. Pero hay un aviso que llega a todos los clientes, incluso a los que nadie conoce: la propia respuesta. Dos cabeceras estándar lo dicen en cada respuesta de la versión vieja:

- **`Deprecation`**, del [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) (marzo de 2025): la fecha desde la que el recurso es obsoleto. Su valor es una fecha de los campos estructurados de HTTP: una arroba seguida de los segundos desde el 1 de enero de 1970, en UTC. `Deprecation: @1796083200` es el 1 de diciembre de 2026 a las 00:00 UTC. La fecha puede estar en el pasado (ya es obsoleto) o en el futuro (lo será).
- **`Sunset`**, del [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) (mayo de 2019): cuándo es probable que el recurso deje de responder. Por razones históricas usa otro formato, la fecha HTTP de siempre: `Sunset: Wed, 30 Jun 2027 23:59:59 GMT`.

Las dos se acompañan de una cabecera `Link` que dice dónde leer la guía de migración, con la relación `rel="deprecation"` (definida en el [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)) o `rel="sunset"` (en el [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)). El [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) agrega dos reglas que conviene respetar: la fecha de `Sunset` no puede ser anterior a la de `Deprecation`, y declarar un recurso obsoleto **no cambia lo que hace**: sigue respondiendo exactamente igual hasta el apagado. `retiro.py` las arma así:

```
def cabeceras_de_retiro(obsoleto=OBSOLETO_V1, apagado=APAGADO_V1, guia=GUIA) -> dict[str, str]:
    if apagado < obsoleto:
        raise ValueError("Sunset no puede ser anterior a Deprecation (RFC 9745, sección 4)")
    return {"Deprecation": f"@{int(obsoleto.timestamp())}",
            "Sunset": format_datetime(apagado.astimezone(UTC), usegmt=True),
            "Link": f'<{guia}>; rel="deprecation"; type="text/html", <{guia}>; rel="sunset"; type="text/html"'}
```

Después de la fecha de apagado, la versión vieja no desaparece en silencio: responde `410 Gone` ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)), que dice «esto existió y ya no existe», con un código de error propio, `version-retirada`, y un mensaje que dice a dónde ir. Es mejor que un `404`, que deja a quien llama dudando si escribió mal la ruta.

Antes de apagar, se mira quién sigue llamando. El registro del gateway, con su campo `cliente`, dice exactamente quién usó `/api/v1` la última semana; con esa lista se escribe uno por uno, y si un cliente importante no llega a tiempo, se decide si se mueve la fecha. El capítulo 18 nombraba el riesgo contrario: las versiones viejas que nadie apagó, sin parches y sin dueño, son una puerta abierta.

### Práctica (en la terminal): Migrar una ruta al servicio nuevo y leer las cabeceras de retiro

Vas a levantar el sistema con la ruta `/api/v1/pedidos` ya migrada al servicio nuevo y a comparar las cabeceras con las del sistema viejo. Necesitas el proyecto con su entorno virtual activado y dos terminales. En la primera:

```
python -m cap23_gateway_y_evolucion.principal --migradas pedidos
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/clientes/1042
python -c "import datetime as d; print(d.datetime.fromtimestamp(1796083200, d.UTC))"

# macOS y Linux
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/clientes/1042
python -c "import datetime as d; print(d.datetime.fromtimestamp(1796083200, d.UTC))"
```

1. Compara la tabla de rutas que imprime la primera terminal con la de la práctica anterior.
2. En la primera respuesta, busca `X-Servicio`, `Deprecation`, `Sunset` y `Link`, y compara el cuerpo con el que daba el sistema viejo.
3. Detén todo con Ctrl+C.

**Qué observar:** la tabla dice `/api/v1/pedidos -> pedidos (nuevo)` y la respuesta llega de `X-Servicio: pedidos` con `Deprecation: @1796083200`, `Sunset: Wed, 30 Jun 2027 23:59:59 GMT` y dos enlaces en `Link`, pero el cuerpo es idéntico al del sistema viejo: Renata no notó la mudanza. El comando de Python convierte la arroba en `2026-12-01 00:00:00+00:00`. El cliente 1042 sigue llegando de `X-Servicio: viejo`, porque esa ruta todavía no se migró.

## Strangler fig: reemplazar un sistema viejo por partes

El sistema viejo de Tienda Ejemplo, el monolito con el que todo empezó, tiene diez años de reglas acumuladas. Reescribirlo de una vez es tentador y casi siempre sale mal: durante meses hay dos sistemas, el nuevo no hace todo lo que hacía el viejo, y el día del cambio aparecen las reglas que nadie había documentado. Hay un camino más seguro.

> **Imagínalo así.** En las selvas tropicales crece una higuera estranguladora. Su semilla germina en lo alto de un árbol, echa raíces que bajan hasta el suelo y, año tras año, envuelve el tronco del árbol huésped. El árbol viejo sigue en pie y vivo mientras la higuera crece a su alrededor. Cuando por fin muere, la higuera ya se sostiene sola, con la misma forma que tenía el árbol.

Martin Fowler tomó esa imagen en 2004 para nombrar el patrón **strangler fig** (*strangler fig application*, la aplicación higuera estranguladora): reemplazar un sistema viejo construyendo el nuevo a su alrededor, una funcionalidad a la vez, mientras el viejo sigue atendiendo todo lo demás. La pieza que lo hace posible es una **fachada** (*facade*) delante de los dos que decide, ruta por ruta, quién atiende. En el proyecto, esa fachada es el gateway, y migrar una ruta es cambiar una línea de la tabla:

```
def tabla_de_rutas(viejo, nuevo, bff, migradas):
    return [Ruta("/api/v1/pedidos", nuevo if "pedidos" in migradas else viejo),
            Ruta("/api/v1/clientes", nuevo if "clientes" in migradas else viejo),
            Ruta("/api/v1/productos", viejo, publica=True),
            Ruta("/api/v2/pedidos", nuevo),
            Ruta("/bff", bff)]
```

*Diagrama: **El strangler fig en cuatro etapas.** Cuatro columnas de izquierda a derecha, cada una con la fachada (el gateway) arriba y los dos sistemas abajo. Etapa 1: todas las rutas (pedidos, clientes, productos, pagos) van al sistema viejo, grande y gris; el servicio nuevo es un brote pequeño. Etapa 2: la ruta de pedidos va al nuevo, con un 10 % de tráfico de prueba primero; el resto sigue al viejo. Etapa 3: pedidos y pagos van al nuevo; el viejo atiende clientes y productos y se ve más chico. Etapa 4: todo va al nuevo y el viejo aparece tachado, «se apaga». Debajo de cada etapa, una barra con el porcentaje de tráfico de cada sistema.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-5))

Cada migración sigue el mismo ciclo. Se escribe la funcionalidad en el servicio nuevo, respetando **el mismo contrato** que el viejo (el cuerpo que comparó la práctica es idéntico). Se prueba con las pruebas de contrato del capítulo 24. Se manda primero una parte pequeña del tráfico, como en un despliegue canario de [DevOps](https://aaramirez.github.io/devops/temario.html), y se comparan errores y latencias. Si algo anda mal, se vuelve a apuntar la ruta al viejo con un cambio de configuración: esa reversión instantánea es la gran ventaja del patrón. Y cuando la última ruta se migra, el sistema viejo se apaga.

Dos cosas complican el camino en la vida real. Los datos: si el sistema viejo y el nuevo escriben en bases distintas, durante la migración hay que sincronizarlas, con el outbox o con los eventos de los capítulos 20 y 21. Y la tentación de mejorar el contrato al migrar: si el servicio nuevo cambia la forma de la respuesta, la migración deja de ser invisible y se convierte en un cambio que rompe, con su versión, sus avisos y su fecha de retiro.

> **Laboratorio interactivo: Strangler fig: mueve rutas del sistema viejo al nuevo una a una y mira el tráfico**
>
> Cinco rutas de la tienda, cada una con su tráfico por minuto. Para cada una, elige si la atiende el sistema viejo, un 10 % el nuevo (canario) o el nuevo completo, y mira cómo se reparte el tráfico, qué errores aparecen y cuándo el sistema viejo queda sin tráfico y se puede apagar. Una de las rutas esconde un error en el servicio nuevo: el canario lo descubre con poco daño. Simulado, con tráfico y tasas de error fijas.
>
> Tráfico simulado por minuto. El sistema viejo falla en el 0,5 % de las peticiones; el servicio nuevo, en el 0,1 %, salvo en una ruta.
>
> Se usa en la página: https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-lab-2

> **Un caso real.** Fowler cuenta en su artículo de dónde salió la imagen: en unas vacaciones en las selvas de Queensland, en 2001, vio higueras estranguladoras, y el reemplazo gradual del árbol huésped le recordó la forma en que veía a sus colegas modernizar sistemas viejos. Un par de años después publicó la metáfora con el título «Strangler Application». Más tarde le cambió el nombre a «Strangler Fig Application», porque, a medida que el término se hacía popular, le incomodaba la violencia de «estrangular» sola. El patrón quedó como la forma recomendada de modernizar sistemas grandes, y los proveedores de nube lo incluyen hoy en sus guías públicas de arquitectura.

> **En la práctica.** Un buen orden para Tienda Ejemplo: primero el gateway delante del sistema viejo, sin cambiar nada (ya se gana el registro de quién usa qué). Después, la versión 2 solo donde haga falta un cambio que rompe, con `Deprecation` y `Sunset` en la versión 1 desde el primer día, y el registro del gateway para saber quién falta migrar. Y en paralelo, el strangler fig para mover el monolito al servicio de pedidos, una ruta a la vez, siempre con el mismo contrato. El BFF aparece cuando la app y la web empiezan a pedir cosas distintas, y la malla de servicios, cuando son tantos servicios que la resiliencia en el código ya no se puede mantener igual en todos.

## Lo que te llevas

**API Gateway, BFF y strangler fig.** Una sola puerta de entrada resuelve una vez lo que todas las peticiones tienen en común: enrutar, autenticar, limitar y observar, con el mismo sobre de error que los servicios, aunque la autorización de cada recurso siga siendo de cada servicio. El BFF le da a cada pantalla la vista que necesita, sin llevarse las reglas de negocio. La malla de servicios saca del código el tráfico interno (timeouts, reintentos, mTLS y trazas) y lo pone en sidecars configurados desde un plano de control. Con el tiempo, la API cambia: agregar es compatible si los clientes leen con tolerancia; quitar, renombrar o cambiar un tipo rompe, y solo eso justifica `/api/v2`. La versión vieja se retira con aviso, con `Deprecation` y `Sunset` en cada respuesta, y se apaga con un `410 Gone`. Y un sistema viejo se reemplaza ruta por ruta, detrás de una fachada que permite volver atrás. En el capítulo siguiente, todo esto se prueba: el caso de uso, la base de datos, la API, el contrato y los mensajes.

## Pruébate

### Pruébate

- **¿Qué cuatro tareas resuelve un API Gateway en un solo lugar?**
  Respuesta: Enrutar cada petición al servicio que corresponde, autenticar al cliente con su token, limitar la tasa de peticiones por cliente y observar: ponerle un traceId a cada petición y registrar qué pasó con ella.
- **Si el gateway ya verificó el token de Renata, ¿por qué el servicio de pedidos todavía tiene que revisar algo?**
  Respuesta: Porque el gateway autentica (sabe quién es), pero no autoriza cada recurso: no sabe si el pedido que pide es de ella. Esa autorización por objeto, la que evita el BOLA, la hace el servicio.
- **¿En qué se diferencia un BFF de un API Gateway?**
  Respuesta: El gateway resuelve lo común a todas las peticiones y no sabe nada de pantallas. El BFF es un backend por tipo de cliente que arma exactamente la vista que esa pantalla necesita, a partir de los servicios generales.
- **¿Por qué agregar un campo a la respuesta es compatible, pero cambiar `"173.70"` por `173.7` rompe?**
  Respuesta: Un campo nuevo no lo lee nadie, y un lector tolerante lo ignora. Cambiar el tipo de un campo que los clientes ya leen hace que reciban un número donde esperaban un texto, y su código falla.
- **¿Qué dicen `Deprecation: @1796083200` y `Sunset: Wed, 30 Jun 2027 23:59:59 GMT`?**
  Respuesta: Que el recurso es obsoleto desde el 1 de diciembre de 2026 a las 00:00 UTC (los segundos desde 1970, [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)), y que probablemente dejará de responder el 30 de junio de 2027 ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)). Mientras tanto, sigue funcionando igual.
- **¿Qué hace posible el strangler fig y qué ventaja da?**
  Respuesta: Una fachada delante del sistema viejo y del nuevo que decide, ruta por ruta, quién atiende. Permite migrar una funcionalidad a la vez y volver atrás con solo cambiar la configuración de una ruta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los campos estructurados de HTTP ([RFC 9651](https://www.rfc-editor.org/rfc/rfc9651)) y qué otros tipos de valores define, además de las fechas con arroba?
   Pista: busca «[RFC 9651](https://www.rfc-editor.org/rfc/rfc9651) Structured Field Values for HTTP».
2. ¿Qué es el «tiempo Unix» y qué pasará en 2038 con los programas que lo guardan en 32 bits?
   Pista: busca «problema del año 2038».
3. ¿Qué es la Ley de Hyrum y qué dice sobre los cambios que «no deberían» romper a nadie?
   Pista: busca «Hyrum's Law».
4. ¿Cómo funciona el versionado por fechas de Stripe y qué hace su capa de compatibilidad con las versiones viejas?
   Pista: busca «Stripe APIs as infrastructure: future-proofing Stripe with versioning».
5. ¿Qué es el patrón de «captura de cambios de datos» (*change data capture*) y por qué se usa para sincronizar un sistema viejo con uno nuevo durante un strangler fig?
   Pista: busca «change data capture Debezium strangler».

## Para saber más

### Para saber más

- [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html) · el artículo de Martin Fowler que nombró el patrón, con la historia de la higuera, en inglés
- [Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/) · Sam Newman describe el BFF, cuándo conviene y sus riesgos, en inglés
- [RFC 9745: The Deprecation HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc9745.html) · la norma de la cabecera Deprecation y la relación de enlace deprecation, en inglés
- [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594.html) · la norma de la cabecera Sunset, en inglés
- [Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html) · Martin Fowler explica por qué un cliente debe leer solo lo que necesita, en inglés
- [What is Istio?](https://istio.io/latest/docs/overview/what-is-istio/) · la documentación de Istio sobre la malla de servicios, sus sidecars y el modo ambient, en inglés
