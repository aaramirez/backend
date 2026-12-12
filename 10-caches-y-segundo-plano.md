---
titulo: "Cachés y trabajos en segundo plano"
curso: "Backend y APIs"
posicion: "Capítulo 10 de 25"
url: https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cachés y trabajos en segundo plano

*El catálogo de Tienda Ejemplo se consulta miles de veces por hora y cambia unas pocas veces al día; el correo de confirmación de un pedido tarda dos segundos en salir y a Renata no le importa si sale ahora o en un minuto. Este capítulo enseña a no repetir trabajo y a no hacer esperar a nadie: dónde guardar copias (en el navegador, en un CDN, en el proceso o en Redis), cómo escribir cuando hay caché, cómo invalidar sin provocar una estampida contra la base, y cómo pasar lo lento a una cola de tareas o a una tarea programada que no se ejecute dos veces cuando hay dos réplicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html.

## Dónde cachear: en el cliente, en un CDN, en el proceso y en Redis

El servicio de pedidos de Diego Paz ya tiene su base de datos, su capa de persistencia y su framework. Funciona. Pero el lunes de una promoción, el registro muestra algo que se repite: el Parlante modelo D (el producto 88) se pidió 4.000 veces en una hora, y las 4.000 veces el servicio fue a la base, armó la misma consulta, recibió la misma fila y devolvió el mismo JSON. El precio de ese parlante cambió una sola vez en toda la semana.

> **Imagínalo así.** Piensa en la librería de un barrio. Cada vez que alguien pregunta «¿cuánto cuesta el diccionario?», el librero podría ir a la bodega, buscar la caja, leer la etiqueta y volver. Pero después de la tercera vez, anota el precio en un papelito pegado a la caja registradora. Responde al instante. El riesgo es evidente: si el precio cambia en la bodega y nadie cambia el papelito, el librero cobra mal. Toda caché es ese papelito: una copia rápida de un dato que vive en otro lugar, con la obligación de actualizarla o tirarla cuando el original cambia.

Una **caché** (*cache*) es una copia de un dato guardada más cerca de quien lo pide, para no volver a calcularlo o a buscarlo. En un backend se cachea lo que se lee mucho y cambia poco: el catálogo, la configuración, el resultado de una consulta costosa. Cada vez que el dato pedido está en la caché es un **acierto** (*hit*); cada vez que no está, un **fallo** (*miss*). La **tasa de aciertos** (*hit ratio*), los aciertos divididos por el total de lecturas, dice cuánto rinde.

Lo primero que hay que decidir es dónde poner la copia. Hay cuatro lugares habituales, del usuario hacia la base:

- **En el cliente.** El navegador o la app guardan las respuestas que el servidor marca como cacheables, con la cabecera `Cache-Control` que se vio en el [capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html) ([RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)). Es la caché más rápida, porque la petición ni sale del dispositivo, y la más difícil de invalidar: una vez que el navegador tiene una copia con `max-age=3600`, el servidor no puede pedirle que la borre.
- **En un CDN.** Una **red de distribución de contenido** (*Content Delivery Network*, CDN), como Cloudflare, Akamai, Amazon CloudFront o Fastly, es una red de servidores repartidos por el mundo que guardan copias de las respuestas públicas cerca del usuario. Sirve para las fotos de los productos, los archivos de la aplicación y el catálogo público. Nunca para un pedido: lo que es de una persona va con `Cache-Control: private`.
- **En el proceso.** Un diccionario en la memoria del propio servicio, o el decorador `functools.lru_cache` de Python. No hay red de por medio, pero cada réplica tiene su copia: si el servicio corre en cuatro réplicas y el precio cambia, hay que avisarles a las cuatro. Sirve para datos pequeños que casi no cambian, como la configuración o la lista de ciudades.
- **En una caché compartida.** Un servidor aparte, a un salto de red, que todas las réplicas consultan. El más usado es **Redis**, un almacén de datos en memoria que Salvatore Sanfilippo publicó en 2009: guarda claves con valores (texto, listas, conjuntos, contadores) y responde en una fracción de milisegundo dentro de la misma red. Antes que él, en 2003, Brad Fitzpatrick había creado **Memcached** para el sitio LiveJournal, más simple y todavía muy usado. En 2024 Redis cambió su licencia a una no abierta, y la Linux Foundation lanzó **Valkey**, una bifurcación con la licencia anterior; en 2025, Redis 8 volvió a ofrecer una licencia abierta, la AGPLv3. Los comandos que usa este capítulo son los mismos en los tres.

*Diagrama: **Dónde cachear, del usuario a la base de datos.** Cinco cajas en fila, de izquierda a derecha: el navegador o la app (caché HTTP, `Cache-Control: max-age`), el CDN (servidores de borde), la caché en el proceso (`lru_cache`, una por réplica), Redis (caché compartida, `GET` y `SET EX`) y la base de datos, la fuente de la verdad. Debajo de cada una, qué conviene guardar ahí (archivos estáticos, el catálogo público, la configuración, `producto:88` y los candados) y quién puede borrarla. La flecha de abajo resume el compromiso: cuanto más a la izquierda, más rápida y más cerca del usuario, pero más difícil de invalidar.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-1))

Estas capas se suman: la foto del parlante puede estar en el navegador y en el CDN, su JSON en Redis y su fila en la memoria de la propia base, que tiene su caché de páginas (está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)). Cada acierto ahorra el trabajo de las capas de su derecha.

Una regla práctica para elegir: cachea lo más cerca del usuario que permita la **frescura** (*freshness*) que el dato necesita. El logo de la tienda puede quedarse un año en el navegador. El catálogo aguanta un minuto desactualizado sin que nadie se queje. El stock de una oferta relámpago, quizá unos pocos segundos. El saldo de un pago, nunca: se lee de la fuente.

> **Laboratorio interactivo: El tiempo de respuesta del catálogo con caché y sin caché, y la tasa de aciertos**
>
> Mueve el tiempo de vida (TTL) de cada clave, lo que tarda la base y el número de productos del catálogo, y mira cómo cambian la tasa de aciertos, el tiempo medio y el percentil 95, minuto a minuto. Prueba un TTL de 0 (sin caché), luego 60 s con 100 productos, y después 10.000 productos con un TTL de 10 s. Fíjate en el primer minuto de cada caso y en el percentil 95.
>
> Simulación con semilla fija: 3.000 visitas al catálogo de Tienda Ejemplo en 10 minutos (5 por segundo). Unos pocos productos se piden mucho y la mayoría casi nunca (una distribución de Zipf, como en casi todos los catálogos). La caché sigue *cache-aside*: si la clave no está o venció, se consulta la base y se guarda con su TTL.
>
> Se usa en la página: https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-lab-1

El laboratorio enseña dos cosas que conviene llevarse. La primera: una caché rinde cuando las lecturas se repiten. En casi todos los catálogos unos pocos productos se llevan la mayoría de las visitas (es la ley de Zipf), y por eso cachear los cien más vistos ahorra mucho más que cachear los diez mil. La segunda: el tiempo medio engaña. Aunque el 90 % de las visitas salga de la memoria, el **percentil 95** (*p95*), el tiempo por debajo del cual queda el 95 % de las peticiones, sigue siendo una consulta completa mientras más del 5 % vaya a la base. Por eso los equipos miran los percentiles, no el promedio.

## *Cache-aside*, *write-through* y *write-behind*

Elegido el lugar, falta decidir quién escribe en la caché y cuándo. Hay tres estrategias clásicas, y la primera es, de lejos, la más usada.

En **cache-aside** (caché al lado), también llamada *lazy loading* (carga perezosa), la caché no sabe nada de la base. Es el código del servicio el que mira primero la caché y, si no encuentra el dato, va a la base y lo guarda para la próxima vez. En el proyecto, `catalogo.py` lo escribe en seis líneas:

```
def leer_cache_aside(cache, base, producto_id, ttl=60):
    guardado = cache.get(f"producto:{producto_id}")
    if guardado is not None:
        return json.loads(guardado)            # acierto: la base ni se entera
    producto = base.producto(producto_id)      # fallo: se consulta la base...
    if producto is not None:
        cache.set(f"producto:{producto_id}", json.dumps(producto), ex=ttl)   # ...y se guarda
    return producto
```

La `cache` del proyecto es una versión mínima de Redis en Python, `CacheTTL`, que vive dentro del proceso. No reemplaza a Redis, que es un servidor compartido por todas las réplicas, pero respeta la semántica de los comandos que se usan aquí, con los mismos nombres: `get` es `GET producto:88`, `set(…, ex=60)` es `SET producto:88 "…" EX 60` (guárdalo 60 segundos) y `delete` es `DEL`. Si tienes Redis o Valkey instalado, el README del capítulo dice cómo repetir lo mismo en `redis-cli`.

*Diagrama: **Cache-aside, paso a paso.** Cuatro participantes: el cliente, el servicio de pedidos, Redis y la base de datos. Arriba, la primera lectura, un fallo: ① el cliente pide `GET /api/v1/productos/88`; ② el servicio pide `GET producto:88`; ③ Redis responde que no existe (en naranja); ④ el servicio consulta la base, que tarda 200 ms; ⑤ recibe la fila; ⑥ la guarda con `SET producto:88 … EX 60`; ⑦ responde `200` con `X-Cache: MISS`. Debajo de la línea punteada, la segunda lectura, un acierto: ⑧ la misma petición; ⑨ `GET producto:88`; ⑩ Redis devuelve el valor (en verde); ⑪ el servicio responde `200` con `X-Cache: HIT`, sin tocar la base. A la derecha, el costo de cada camino.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-2))

Las otras dos estrategias ponen la caché en el camino de las escrituras. En **write-through** (escritura a través), cada vez que el servicio cambia un dato lo escribe en la base y en la caché en la misma operación. La caché está siempre al día, y el primer lector después del cambio ya encuentra el valor nuevo. A cambio, cada escritura cuesta dos, y se llenan de datos que quizá nadie lea. En **write-behind** (escritura por detrás), también llamada *write-back*, el servicio escribe solo en la caché y un proceso aparte pasa los cambios a la base después, en lote. Es la escritura más rápida, y la más arriesgada: si la caché se cae antes de vaciar el lote, los cambios se pierden.

*Diagrama: **Tres estrategias para escribir cuando hay caché.** Tres columnas: *cache-aside* (en verde), *write-through* (en azul) y *write-behind* (en naranja). En cada una, un pequeño esquema con el servicio, la caché y la base y las flechas de lo que se escribe (`DEL` y `UPDATE`; `SET` y `UPDATE`; solo `SET`, y la base «después, en lote»), con sus ventajas y desventajas. La última fila muestra qué ve el lector justo después de cambiar el precio del producto 88 de 79.90 a 74.90: con *cache-aside*, la caché vacía y la base en 74.90; con *write-through*, las dos en 74.90; con *write-behind*, la caché en 74.90 y la base todavía en 79.90.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-3))

Con *cache-aside*, lo correcto al escribir es **borrar** la clave, no actualizarla: `cambiar_precio_invalidando()` hace el `UPDATE` en la base y luego `DEL producto:88`. Si en lugar de borrarla la actualizaras, dos escrituras simultáneas podrían terminar en distinto orden en la base y en la caché, y la caché quedaría con el precio equivocado hasta que venza. Borrar es más seguro: lo peor que puede pasar es que el siguiente lector pague una consulta.

El *cache-aside* lo escribe uno mismo con cualquier cliente de Redis (redis-py, Lettuce, ioredis). El *write-through* y el *write-behind* vienen hechos en cachés que se integran con la base, como Hazelcast o Apache Ignite.

### Práctica (en la terminal): La primera lectura va a la base; la segunda, no

Vas a levantar el servicio del capítulo, pedir dos veces el Parlante modelo D y leer las cabeceras `X-Cache` y `X-Tiempo-Ms`. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el [capítulo 1](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html), y dos terminales abiertas en la carpeta del proyecto. En la primera, deja corriendo el servidor (puerto 8000, o el de la variable `PUERTO`):

```
python -m cap10_caches_y_segundo_plano.servidor
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/productos/88
curl.exe -i http://127.0.0.1:8000/api/v1/productos/88

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/productos/88
curl -i http://127.0.0.1:8000/api/v1/productos/88
```

1. Compara las cabeceras de las dos respuestas.
2. Mira lo que imprimió el servidor en la primera terminal.
3. Espera un minuto y repite el comando una vez más.

**Qué observar:** la primera respuesta trae `X-Cache: MISS` y `X-Tiempo-Ms: 201`: el servicio no encontró la clave, consultó la base (que el proyecto hace tardar 200 ms a propósito) y guardó el resultado. La segunda trae `X-Cache: HIT` y `X-Tiempo-Ms: 0`, con el mismo cuerpo. Pasado el minuto, la clave venció (su TTL era de 60 s) y vuelve a salir `MISS`. Los milisegundos pueden variar en uno o dos según la máquina. Las URL usan `127.0.0.1` y no `localhost` para que Windows no pruebe primero IPv6 y sume una espera que no es del servidor.

## Invalidar: TTL, eventos y el problema de la estampida

Hay una frase que se repite en todos los equipos de backend: «En informática hay solo dos cosas difíciles: invalidar la caché y ponerles nombre a las cosas». Se le atribuye a Phil Karlton, que trabajó en Netscape, y Martin Fowler la recoge en su sitio. **Invalidar** (*invalidate*) es quitar de la caché una copia que ya no coincide con el original, y es difícil porque el original cambia en un lugar y las copias viven en otros.

Hay dos formas básicas, y casi siempre se usan juntas:

- **Por tiempo.** Cada clave se guarda con un **tiempo de vida** (*time to live*, TTL), y al vencer desaparece sola. Es simple y no depende de que nadie se acuerde de nada. Su costo es la **ventana de inconsistencia**: durante el TTL, alguien puede ver el dato viejo. En el proyecto, si alguien cambia el precio directamente en la base sin tocar la caché, la prueba `test_sin_invalidar_la_cache_sirve_el_precio_viejo_hasta_que_vence` muestra que el viejo se sigue sirviendo hasta el segundo 60.
- **Por evento.** Quien cambia el dato avisa, y la clave se borra en ese momento. Puede ser el mismo servicio, con el `DEL` de *cache-aside*, o un mensaje que publica el servicio y escuchan todos los que tienen copias (la mensajería se ve en el [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html)). Es más fresco y más frágil: si un camino de escritura olvida avisar, la copia vieja queda hasta que algo la borre.

Lo habitual es combinar las dos: invalidar por evento cada vez que se puede y poner un TTL de todos modos, como red de seguridad. Si un aviso se pierde, el error dura un minuto y no para siempre.

El TTL trae su propio problema. Imagina que el Parlante modelo D se pide 200 veces por segundo y su clave vence. La siguiente petición no la encuentra y va a la base, que tarda 300 ms. Durante esos 300 ms siguen llegando peticiones, y ninguna encuentra la clave, porque la primera todavía no terminó de recargarla. Todas van a la base: 200 por segundo por 0,3 segundos son 60 consultas idénticas a la vez. Es la **estampida de la caché** (*cache stampede*), también llamada *dog-piling* o, en su forma general, el problema de la **manada atronadora** (*thundering herd*). Con una clave muy popular y una consulta lenta, puede tumbar la base justo cuando la caché debía protegerla.

*Diagrama: **La estampida de la caché.** Dos paneles con la misma línea de tiempo y la clave `producto:88` que vence en t = 0. Arriba, sin protección: cada punto es una petición; las naranjas, que llegan durante los 300 ms de la primera consulta, encuentran la clave vacía y sus flechas se amontonan sobre la base («60 consultas a la vez»); desde los 300 ms vuelve la clave y las verdes aciertan. Abajo, con candado: la primera petición (naranja) gana el candado con `SET candado:producto:88 1 NX EX 5` y es la única que consulta la base; las azules esperan el valor nuevo, y la base recibe una consulta.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-4))

Hay tres defensas conocidas:

- **Un candado** (*lock*), también llamado coalescencia de peticiones. La primera petición que no encuentra la clave toma un candado y recarga; las demás esperan el valor nuevo, o sirven el viejo si todavía lo tienen. En Redis, el candado es una clave con `NX` (solo si no existe) y un TTL corto, para que se libere solo si quien lo tomó se cae: `SET candado:producto:88 1 NX EX 5`. Go tiene esta idea en el paquete `singleflight`, y el artículo de Facebook sobre su uso de Memcached (Nishtala y otros, NSDI 2013) la describe con el nombre de *leases*.
- **La recarga anticipada.** Alguien recarga la clave un poco antes de que venza, y nadie la encuentra vacía. Puede hacerlo una tarea periódica o la misma petición, con una probabilidad que crece al acercarse el vencimiento: es la **expiración temprana probabilística** que Vattani, Chierichetti y Lowenstein analizaron en un artículo de VLDB en 2015.
- **TTL con algo de azar.** Si mil claves se cargaron a la vez con el mismo TTL, vencerán a la vez. Sumarle a cada una unos segundos al azar reparte los vencimientos. Es la misma idea del *jitter* en los reintentos, que se ve en el [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

> **Laboratorio interactivo: Una estampida: vence la clave más popular y mira la base de datos**
>
> Mueve las peticiones por segundo y lo que tarda la consulta, y elige la protección: ninguna, un candado o la recarga anticipada. Mira cuántas peticiones van a la base, el pico de consultas simultáneas y cuánto espera en promedio cada petición. Empieza con 200 peticiones por segundo y 300 ms, y duplica cada control por separado.
>
> Simulación determinista, con las mismas reglas que `estampida.py`: las peticiones del Parlante modelo D llegan parejas durante un segundo, la clave `producto:88` vence en t = 0 y cada consulta a la base tarda lo que diga el control.
>
> Se usa en la página: https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-lab-2

### Práctica (en la terminal): La estampida, simulada y con hilos de verdad

Vas a correr la demo del capítulo, que repite la estampida del laboratorio con las mismas reglas y luego la provoca con 50 hilos reales contra la caché y la base lenta del proyecto. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap10_caches_y_segundo_plano.demo
python -m pytest cap10_caches_y_segundo_plano
```

1. En la salida de la demo, busca el bloque «Estampida simulada» y compara sus tres filas con lo que muestra el laboratorio con 200 peticiones por segundo y 300 ms.
2. Mira el bloque siguiente, «Estampida con 50 hilos de verdad».
3. Abre `cap10_caches_y_segundo_plano/estampida.py` y busca en `con_hilos` la línea con `nx=True`.

**Qué observar:** la simulación da 60 consultas, 60 simultáneas y una espera media de 90 ms sin protección; 1 consulta y 45,75 ms de espera media con candado; 1 consulta y 0 ms con recarga anticipada: las mismas cifras del laboratorio. Con hilos de verdad, los 50 hilos que arrancan a la vez frente a la caché vacía hacen 50 consultas; con el candado, una. La línea con `nx=True` es la que decide quién gana: `set` con `nx` devuelve `True` solo para el primero, como el `SET … NX` de Redis. Las pruebas deberían terminar con `17 passed`.

## Colas de tareas: Sidekiq, Celery, BullMQ y sus equivalentes

Cachear evita repetir trabajo. La otra mitad del capítulo trata de no hacer esperar a nadie por un trabajo que no tiene que estar listo ya. Cuando Renata paga su pedido, el servicio tiene que hacer varias cosas: guardar el pedido, mandarle un correo de confirmación, avisarle a Natalia Herrera, del equipo de datos, que hubo una venta, generar la factura en PDF. Solo la primera tiene que pasar antes de responderle. Las demás pueden pasar un segundo o un minuto después, y si alguna falla, el pedido igual existe.

> **Imagínalo así.** En una pizzería, quien atiende el teléfono no amasa la pizza mientras el cliente espera en la línea. Anota el pedido en un papel, lo cuelga en el riel de la cocina y le dice al cliente «en 30 minutos está». Los cocineros toman los papeles del riel en orden, uno por uno. Si hay mucho trabajo, se suman cocineros; si un horno se apaga, el papel vuelve al riel. El teléfono queda libre para la siguiente llamada.

Una **cola de tareas** (*task queue* o *job queue*) es ese riel. El servicio **encola** (*enqueue*) una tarea, un mensaje con el nombre de la función y sus argumentos, y sigue con lo suyo. Uno o varios **trabajadores** (*workers*), procesos aparte, toman las tareas de la cola y las ejecutan. La cola vive fuera de los dos, normalmente en Redis, en RabbitMQ o en la propia base de datos, para que las tareas sobrevivan a un reinicio y para que muchos trabajadores en muchas máquinas puedan tomarlas.

Cada ecosistema tiene la suya, y se parecen mucho:

| Lenguaje | Cola de tareas | Dónde guarda las tareas |
|---|---|---|
| Ruby | **Sidekiq** (Mike Perham, 2012), antes Resque | Redis |
| Python | **Celery** (2009), RQ, Dramatiq, Huey | RabbitMQ o Redis (Celery), Redis (RQ) |
| JavaScript y TypeScript | **BullMQ**, sucesora de Bull | Redis |
| Java | JobRunr, Quartz, o Spring con una cola de mensajes | una base de datos o un broker |
| C# | Hangfire | SQL Server, PostgreSQL o Redis |
| PHP | las colas de Laravel | Redis, una base de datos o Amazon SQS |
| Go | Asynq, River | Redis (Asynq), PostgreSQL (River) |
| Elixir | Oban | PostgreSQL |

En Celery, una tarea se declara con un decorador y se encola con `.delay()`:

```
@app.task(autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=3)
def enviar_confirmacion(pedido_id, para, total):
    servidor_de_correo.enviar(para, f"Recibimos tu pedido {pedido_id}", ...)

enviar_confirmacion.delay(60234, "renata.ortiz1042@ejemplo.com", "90.80")   # vuelve enseguida
```

Y en BullMQ, con TypeScript, la misma idea con otro nombre:

```
const cola = new Queue('correos', { connection });
await cola.add('enviar-confirmacion', { pedidoId: 60234, total: '90.80' },
               { attempts: 3, backoff: { type: 'exponential', delay: 1000 } });
```

El proyecto trae una versión mínima, `cola_tareas.py`, que vive en la memoria del proceso y lo dice. No sobrevive a un reinicio ni reparte tareas entre máquinas, pero respeta las cuatro reglas que comparten todas las colas de la tabla:

- `encolar()` devuelve enseguida el número de la tarea: quien encola no espera.
- Un trabajador toma la tarea y ejecuta la función registrada con ese nombre (el decorador `@cola.tarea("enviar-confirmacion")` hace lo que `@app.task` en Celery).
- Si la función lanza una excepción, la tarea se **reintenta con espera exponencial** (*exponential backoff*): 1 s, 2 s, 4 s. Así un servidor de correo que se cayó un momento no recibe una lluvia de reintentos.
- Después del último intento fallido, la tarea va a la **cola de muertos** (*dead letter queue*, DLQ), donde espera a que una persona la mire. Nunca se pierde en silencio.

Hay una quinta regla que ninguna cola puede cumplir por ti: **la tarea tiene que poder ejecutarse dos veces sin daño**. Si el trabajador manda el correo y se cae antes de marcar la tarea como hecha, la cola la entrega de nuevo, y Renata recibe dos correos. Casi todas las colas garantizan «al menos una vez», no «exactamente una vez». Cómo se diseña una operación que se puede repetir sin efectos duplicados, la **idempotencia**, es el tema del [capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html).

## Tareas programadas y el cuidado con varias réplicas

Algunas tareas no las dispara una petición, sino el reloj: el reporte de ventas de cada día a las 02:00, la limpieza de las claves de idempotencia vencidas, el recordatorio a quien dejó un carrito abandonado. Son **tareas programadas** (*scheduled jobs*).

La herramienta clásica es **cron**, el planificador de Unix, que lee una tabla con una línea por tarea: `0 2 * * *` significa «a los 0 minutos de las 2, todos los días, todos los meses, cualquier día de la semana». Cada framework tiene su versión: Celery Beat, la anotación `@Scheduled` de Spring, el `schedule` de Laravel, los `node-cron` de Node, y en Kubernetes el objeto `CronJob`, que arranca un contenedor a la hora indicada (los contenedores y Kubernetes están en [DevOps](https://aaramirez.github.io/devops/temario.html)).

El problema aparece al escalar. Mientras el servicio corría en una sola máquina, su cron mandaba el reporte una vez. Pero en el capítulo de arquitecturas distribuidas el servicio pasó a correr en varias réplicas, y cada réplica es una copia exacta, con su propio cron. A las 02:00 despiertan todas, y Diego recibe el reporte de ventas dos, tres o cuatro veces. Con un reporte es una molestia; con «cobrar las suscripciones del mes», es un desastre.

*Diagrama: **Una tarea programada con dos réplicas.** A la izquierda, sin coordinación: la réplica A y la réplica B, cada una con `cron: 0 2 * * *`, mandan a las 02:00 el mismo reporte, y el correo de Diego recibe dos (flechas naranjas). A la derecha, con un turno en la base: las dos intentan insertar la fila `reporte-ventas-diarias`, `2026-10-15T02:00` en la tabla `turnos`, cuya clave primaria es esa pareja; A llega primero y manda el reporte (en verde); B recibe `IntegrityError` y no hace nada. Abajo, otras tres formas de lograr lo mismo: un candado con `SET … NX EX` en Redis, elegir un líder, o un planificador externo como un `CronJob` con `concurrencyPolicy: Forbid`.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-6))

Hay varias salidas, y todas se reducen a que alguien decida quién corre:

- **Un turno en la base.** Cada réplica intenta insertar una fila con la tarea y su ventana de tiempo, en una tabla donde esa pareja es clave única. Solo la primera lo logra; las demás reciben un error de clave duplicada y no hacen nada. Es lo que hace `programadas.py`, con SQLite. En PostgreSQL, lo mismo se logra con `INSERT … ON CONFLICT DO NOTHING` o con un candado consultivo (`pg_try_advisory_lock`).
- **Un candado en Redis**, como el de la estampida, con un TTL un poco mayor que lo que dura la tarea: `SET tarea:reporte 1 NX EX 600`. Bibliotecas como ShedLock (Java) lo empaquetan.
- **Elegir un líder** (*leader election*): las réplicas acuerdan cuál de ellas es la líder, y solo esa corre el cron. Kubernetes ofrece un objeto `Lease` para eso.
- **Sacar el cron del servicio.** Un planificador externo, uno solo, dispara la tarea: un `CronJob` de Kubernetes con `concurrencyPolicy: Forbid`, que no arranca una ejecución si la anterior sigue corriendo, o el programador de tareas del proveedor de nube.

Y como con las colas, la tarea programada debería ser idempotente de todos modos. Si la réplica que ganó el turno se cae a mitad del reporte, alguien tendrá que volver a correrlo, y es mejor que repetirlo no duplique nada.

> **En la práctica.** Las tareas programadas fallan en silencio: si el cron de las 02:00 no corrió, nadie recibe un error. Por eso se vigila la ausencia de una señal: servicios como Healthchecks.io o Cronitor reciben un aviso cada vez que la tarea termina y alertan si no llega a tiempo, y las herramientas de monitoreo hacen lo mismo con una métrica de «última ejecución exitosa».

## Responder rápido y trabajar después: el correo de confirmación del pedido

Ahora todo junto. Cuando Renata crea un pedido nuevo, el servicio de Diego hace dos cosas: lo guarda y le manda un correo de confirmación. El servidor de correo simulado del proyecto, `correo.py`, tarda 2 segundos por mensaje, que es poco para un proveedor real con un mal día. Si el servicio manda el correo antes de responder, Renata mira un botón girando durante dos segundos por algo que ni siquiera va a leer en ese momento. Y si el servidor de correo está caído, el pedido falla, aunque el pedido en sí estaba perfecto.

La alternativa es **responder rápido y trabajar después**: guardar el pedido, dejar el correo en la cola y responder `201 Created` de inmediato. Un trabajador lo manda cuando puede, y si falla, lo reintenta.

*Diagrama: **Responder rápido y trabajar después.** Cinco participantes: Renata, el servicio de pedidos, la cola de tareas, el trabajador y el servidor de correo. ① Renata envía `POST /api/v1/pedidos`. ② El servicio guarda el pedido 60234. ③ Encola la tarea con `encolar(…)`. ④ Responde `201 Created` (en verde), sin esperar el correo. Debajo de la línea punteada, lo que pasa sin ella: ⑤ el trabajador toma la tarea; ⑥ la manda al servidor de correo, que tarda 2 s; si responde `ConnectionError` (en naranja), ⑦ la tarea vuelve a la cola con reintentos en 1 s, 2 s y 4 s, y tras el último intento va a la cola de muertos. A la derecha, las dos fases: lo que espera Renata (milisegundos) y lo que pasa sin ella (segundos, y puede fallar sin afectar el pedido).* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-5))

El servidor del capítulo hace exactamente eso, y tiene un interruptor para comparar: con la variable `CORREO=sincrono`, manda el correo antes de responder. El cambio en el código es una línea:

```
if correo_sincrono:
    enviar_confirmacion(pedido_id, cliente["email"], total)       # Renata espera 2 s
else:
    cola.encolar("enviar-confirmacion", pedido_id=pedido_id,      # Renata no espera
                 para=cliente["email"], total=total)
```

El proyecto simplifica un detalle. En un servicio de verdad, el pedido va a la base y la tarea a Redis o RabbitMQ, y entre una escritura y la otra el proceso se puede caer: si cae después de guardar el pedido, el correo nunca sale. El patrón que lo resuelve, la **bandeja de salida transaccional** (*transactional outbox*), guarda la tarea en la misma transacción que el pedido y la publica después; se ve en el [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

### Práctica (en la terminal): El mismo pedido con el correo en la cola y con el correo antes de responder

Vas a crear un pedido nuevo de Renata dos veces, una con el servidor en su modo normal y otra con `CORREO=sincrono`, y a medir cuánto tarda cada respuesta. Necesitas el proyecto con su entorno virtual activado y dos terminales en la carpeta `pedidos-ejemplo`. En la primera, levanta el servidor en su modo normal:

```
python -m cap10_caches_y_segundo_plano.servidor
```

En la segunda, crea el pedido 60234 de Renata, una Cafetera modelo A y una Olla modelo E, y mide el tiempo:

```
# Windows (PowerShell)
curl.exe -s -o NUL -w "%{http_code} %{time_total}`n" -X POST http://127.0.0.1:8000/api/v1/pedidos -H "Content-Type: application/json" -d '{\"clienteId\": 1042, \"lineas\": [{\"productoId\": 40, \"cantidad\": 1}, {\"productoId\": 61, \"cantidad\": 1}]}'

# macOS y Linux
curl -s -o /dev/null -w "%{http_code} %{time_total}\n" -X POST http://127.0.0.1:8000/api/v1/pedidos -H "Content-Type: application/json" -d '{"clienteId": 1042, "lineas": [{"productoId": 40, "cantidad": 1}, {"productoId": 61, "cantidad": 1}]}'
```

1. Anota el código y el tiempo, y mira la primera terminal durante unos segundos.
2. Detén el servidor con Ctrl+C y vuelve a levantarlo en modo síncrono: en PowerShell, `$env:CORREO="sincrono"` y luego el mismo comando de antes; en macOS y Linux, `CORREO=sincrono python -m cap10_caches_y_segundo_plano.servidor`.
3. Repite el pedido desde la segunda terminal y compara los tiempos. Al terminar, en PowerShell, borra la variable con `Remove-Item Env:CORREO`.

**Qué observar:** en el modo normal, la respuesta es `201` en unas centésimas de segundo, y el servidor imprime `correo en la cola en 0 ms`; unos 2 segundos después aparece la línea `[correo] enviado a renata.ortiz1042@ejemplo.com: «Recibimos tu pedido 60234»`. En el modo síncrono, la misma respuesta tarda unos 2,2 s (`201 2.218114` en esta máquina) y el registro dice `correo enviado en 2001 ms`. El pedido es el mismo; lo único que cambió es quién espera al servidor de correo: Renata o el trabajador. El primer pedido nuevo es siempre el 60234 (90.80 USD), porque la numeración vuelve a empezar cada vez que reinicias el servidor.

¿Qué conviene mandar a la cola? Lo que el usuario no necesita para seguir. El cobro con la Pasarela Ejemplo, normalmente sí lo necesita; el correo, la factura en PDF, el aviso al equipo de datos o el redimensionado de una foto, no. Cuando el resultado tarda pero el usuario sí lo espera, como un reporte grande, la API puede responder `202 Accepted` con una dirección para consultar cómo va: es el patrón del [capítulo 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

> **Un caso real.** Las tiendas en línea grandes llevan esta idea al extremo en un Black Friday. Dentro de la petición pasa solo lo imprescindible para no vender dos veces el mismo producto: reservar el stock y aceptar el pago. Todo lo demás (correos, factura, aviso a la bodega, puntos de fidelidad, métricas) se encola, y si los trabajadores se atrasan, la cola crece unos minutos y se vacía cuando baja el tráfico, sin que ningún cliente vea un error. El catálogo se sirve casi entero desde el CDN y desde Redis, con los productos de la promoción recargados antes de que empiece, para que la estampida de las 00:00 no llegue a la base. Y los equipos lo ensayan con semanas de anticipación, simulando la carga esperada.

## Lo que te llevas

**Cache-aside y trabajo diferido a una cola.** El problema era repetir trabajo y hacer esperar a la gente. Una caché guarda una copia de lo que se lee mucho y cambia poco, en el lugar más cercano al usuario que permita la frescura que el dato necesita: el navegador, un CDN, la memoria del proceso o una caché compartida como Redis. La estrategia más usada es *cache-aside*: el código mira la caché, si no está va a la base y la guarda con un TTL, y al escribir borra la clave. Invalidar combina el TTL como red de seguridad con los avisos por evento, y una clave muy popular necesita protección contra la estampida: un candado con `SET NX`, la recarga anticipada o algo de azar en el TTL. Lo que el usuario no necesita para seguir se encola: un trabajador lo hace después, con reintentos y cola de muertos, y la tarea tiene que poder repetirse sin daño. Y una tarea programada en varias réplicas necesita que alguien decida quién la corre. En el capítulo siguiente, el servicio aprende a saber quién le está hablando.

## Pruébate

### Pruébate

- **¿Por qué el pedido de Renata nunca debería guardarse en un CDN, y qué cabecera lo impide?**
  Respuesta: Porque un CDN es una caché compartida: lo que guarda se le puede servir a otra persona. Las respuestas de una sola persona van con `Cache-Control: private` (o `no-store` si no deben guardarse en ningún lado).
- **Con *cache-aside*, ¿por qué al cambiar un precio se borra la clave en lugar de actualizarla?**
  Respuesta: Porque dos escrituras simultáneas podrían terminar en distinto orden en la base y en la caché, y la caché quedaría con el valor equivocado hasta que venza. Borrar es más seguro: lo peor que pasa es que el siguiente lector pague una consulta.
- **¿Cuál es el riesgo de *write-behind* que no tienen las otras dos estrategias?**
  Respuesta: Que los cambios viven un tiempo solo en la caché: si la caché se cae antes de pasarlos a la base, se pierden. Además, mientras tanto la base tiene el valor viejo.
- **Con 200 peticiones por segundo y una consulta de 300 ms, ¿cuántas consultas provoca la estampida sin protección, y cuántas con un candado?**
  Respuesta: 60 sin protección (todas las que llegan durante los 300 ms de la primera consulta) y 1 con candado, a cambio de que las demás esperen el valor nuevo.
- **¿Por qué una tarea de la cola tiene que poder ejecutarse dos veces sin daño?**
  Respuesta: Porque casi todas las colas garantizan entregarla al menos una vez, no exactamente una vez: si el trabajador la hace y se cae antes de confirmarla, la cola se la entrega a otro.
- **¿Qué pasa con un cron de las 02:00 cuando el servicio corre en tres réplicas, y cómo se evita?**
  Respuesta: Corre tres veces, una por réplica. Se evita con un turno o un candado compartido (una fila con clave única en la base, `SET … NX` en Redis), eligiendo un líder o sacando el cron a un planificador externo único.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué política usa Redis para decidir qué claves borrar cuando se llena la memoria, y qué diferencia hay entre LRU y LFU?
   Pista: busca «Redis maxmemory-policy allkeys-lru allkeys-lfu».
2. ¿Qué hacen las directivas `stale-while-revalidate` y `stale-if-error` de `Cache-Control`, y en qué se parecen a la recarga anticipada?
   Pista: busca «[RFC 5861](https://www.rfc-editor.org/rfc/rfc5861)».
3. ¿Qué es el hashing consistente y por qué lo usan los clientes de Memcached para repartir las claves entre varios servidores?
   Pista: busca «consistent hashing Karger 1997».
4. ¿Qué garantías de persistencia ofrecen las opciones RDB y AOF de Redis, y qué se pierde si el servidor se apaga de golpe?
   Pista: busca «Redis persistence RDB AOF».
5. ¿Qué significan los cinco campos de una línea de cron y qué pasa con una tarea de las 02:30 el día que se cambia la hora por el horario de verano?
   Pista: busca «crontab format» y «cron daylight saving time».

## Para saber más

### Para saber más

- [Caching patterns](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) · el capítulo del documento técnico de AWS sobre cache-aside, write-through y el TTL con Redis, en inglés
- [SET](https://redis.io/docs/latest/commands/set/) · la documentación oficial del comando de Redis, con sus opciones EX, NX y el patrón de candado, en inglés
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala) · el artículo de NSDI 2013 sobre la caché más grande del mundo en su momento, con los leases contra la estampida y la invalidación por eventos, en inglés
- [Optimal Probabilistic Cache Stampede Prevention](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) · el artículo de Vattani, Chierichetti y Lowenstein (VLDB 2015) sobre la expiración temprana probabilística, en inglés
- [Caché HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Caching) · la guía de MDN sobre Cache-Control, la frescura y la revalidación en navegadores y CDN, en español
- [Celery](https://docs.celeryq.dev/en/stable/) · la documentación de la cola de tareas de Python, con tareas, reintentos y Celery Beat para las tareas programadas, en inglés
