---
titulo: "Prompts para generar un backend de producción"
curso: "Backend y APIs"
posicion: "Capítulo 25 de 25"
url: https://aaramirez.github.io/backend/25-prompts-backend-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prompts para generar un backend de producción

*Pídele a un asistente de IA «un endpoint para crear pedidos» y en un minuto tendrás uno que funciona en la demo: recibe un JSON y devuelve otro. También tendrá el precio en manos del cliente, el dinero en coma flotante, un secreto en el código y ninguna prueba. Este capítulo convierte todo lo que el curso enseñó en instrucciones por escrito: el archivo de instrucciones del servicio, un prompt para cada pieza (el esqueleto, el endpoint con su contrato, la persistencia, la seguridad y la resiliencia) y una lista de criterios de producción que se comprueba con pruebas, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/25-prompts-backend-produccion.html.

## La distancia entre una demo y un servicio en producción: lo que el asistente omite si no se pide

Diego Paz quiere probar un asistente de código con el servicio de pedidos de Tienda Ejemplo. Escribe lo más natural:

```
Haz un endpoint en Python para crear pedidos.
```

En un minuto tiene una función de doce líneas que recibe un JSON, suma el total, avisa al inventario y devuelve `{"success": true, "pedido": {...}}`. La prueba a mano y funciona. El código está en `cap25_prompts_backend_produccion/generado/demo.py` (lo escribió a mano el autor del curso, imitando lo que suele devolver un asistente con un pedido así, y el archivo lo dice). Leído con lo que enseñó este curso, tiene un problema en casi cada línea:

```
PASARELA_TOKEN = "tok_demo_9f8e7d"            # el secreto, en el código

def crear_pedido(cuerpo: str) -> dict:
    datos = json.loads(cuerpo)
    total = 0.0
    for linea in datos["lineas"]:
        total += linea["precio"] * linea["cantidad"]          # el precio lo manda el cliente
    urllib.request.urlopen("http://inventario.interno/reservar",  # sin timeout
                           data=json.dumps(datos).encode())
    print("pedido creado para", datos["email"], "por", total)  # un dato personal en el registro
    return {"success": True, "pedido": {"cliente": datos["clienteId"], "total": total}}
```

> **Imagínalo así.** Es como pedirle a un constructor «hazme una casa» sin planos. Te entrega, rápido, cuatro paredes y un techo: desde la calle parece una casa. Pero no tiene cimientos calculados para el suelo, la instalación eléctrica no tiene disyuntor, la puerta no tiene cerradura y nadie inspeccionó nada. No es que el constructor sea malo: hizo exactamente lo que le pediste, y lo que no pediste lo resolvió de la forma más rápida. Los planos, las normas y la inspección son los que convierten cuatro paredes en una casa habitable.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es el código de un tutorial. El código de un tutorial resuelve el camino feliz y nada más. Todo lo que separa una demo de un servicio en producción son, justamente, las cosas que nadie ve cuando todo sale bien: qué pasa con una entrada mala, con un cliente que no es el dueño, con un reintento, con una dependencia caída, con un secreto, con un registro que alguien lee. Este curso dedicó un capítulo a cada una, y ninguna aparece si no se pide.

El método general para trabajar con asistentes y agentes de código (pedir con contexto, objetivo, restricciones y criterio de terminado, pedir un plan antes del código, escribir instrucciones permanentes para el proyecto y revisar lo generado con más desconfianza, no con menos) está en [Ingeniería de software, cap. 11 «Programar con asistentes y agentes de IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), y este capítulo lo da por sabido. Lo que agrega son los prompts especializados de un backend: qué escribir para que el servicio que sale tenga contrato, validación, seguridad, persistencia correcta, resiliencia y pruebas. Los prompts propios de TypeScript (modo estricto, validación con Zod, tipos compartidos) están en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html), y se combinan con estos cuando el backend se escribe en ese lenguaje.

*Diagrama: **Lo que se ve y lo que falta: la demo frente al servicio de producción.** Un iceberg. Sobre la línea del agua, la parte pequeña que la demo sí tiene: recibe un JSON, suma un total, devuelve un JSON. Bajo el agua, la parte grande que falta, en franjas, cada una con el capítulo del curso que la explica: contrato y sobre de respuesta (14 y 15), validación en el borde (14), dinero en Decimal (14), idempotencia (16), autenticación y autorización por recurso (11 y 18), secretos fuera del código (18), migraciones y transacciones (9), timeouts, reintentos y circuit breaker (22), registros y trazas (23), pruebas por capa (24). A la derecha, el contador de criterios: la demo cumple 0 de 12; la versión de producción, 12 de 12.* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-1))

### Práctica (en la terminal): Revisa la demo y la versión de producción con la lista de criterios

Vas a pasar las dos versiones de «crear pedido» por la revisión automática de criterios del capítulo y a correr las pruebas de la versión de producción. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el capítulo 1. Desde la carpeta del proyecto:

```
python -m cap25_prompts_backend_produccion.criterios
python -m pytest cap25_prompts_backend_produccion/generado/test_produccion.py -v
```

1. Lee la tabla de cada archivo: qué criterios marca `sí` y cuáles `NO`.
2. Abre `cap25_prompts_backend_produccion/generado/demo.py` y encuentra, para tres criterios en `NO`, la línea que los incumple.
3. En la salida del segundo comando, empareja cada prueba con un criterio de la tabla.

**Qué observar:** `demo.py: cumple 0 de 12` y `produccion.py: cumple 12 de 12`. Las nueve pruebas de la versión de producción pasan, y casi todas prueban un error, no el camino feliz: `test_sin_identidad_es_401`, `test_el_cuerpo_no_puede_traer_precio_ni_estado`, `test_con_inventario_caido_el_pedido_se_crea_y_el_circuito_se_abre`. La tabla es una heurística que busca texto en el código; lo que de verdad vigila cada criterio es su prueba.

## El archivo de instrucciones del servicio: arquitectura por funcionalidad, convenciones, comandos y reglas que no se negocian (el método general está en Ingeniería de software)

Repetir en cada prompt que el dinero va en `Decimal` y que el error lleva `traceId` es tedioso y frágil: el día que se olvida, el asistente vuelve al tutorial. Lo que vale para todo el servicio va una sola vez en el **archivo de instrucciones** (*instructions file*) del repositorio, que el agente lee al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta, como explica el capítulo 11 de «Ingeniería de software». Lo que ese capítulo enseña en general, aquí se llena con lo que un backend no puede negociar.

El proyecto trae uno de ejemplo, `cap25_prompts_backend_produccion/AGENTS.ejemplo.md`, en siete partes. La parte que más pesa es el contrato de la API, porque es la que el asistente inventa distinto cada vez si no se le dice:

```
## Contrato de la API (no se negocia)
- Rutas bajo /api/v1, recursos en plural y kebab-case; JSON en camelCase.
- Éxito: {"data": ...}. Nunca "success" ni otros campos al lado de data.
- Error: {"error": {"codigo": "kebab-case", "mensaje": "...", "detalles": [...]}, "traceId": "..."}.
- Dinero: {"monto": "173.70", "moneda": "USD"}, con Decimal; nunca float. Fechas: ISO 8601 con zona.
- POST que crea o cobra: acepta Idempotency-Key y la respeta.
- Primero el contrato: si cambias una respuesta, cambia antes contrato/ y las pruebas de contrato.
```

Las otras seis partes dicen qué es el servicio; la **arquitectura** (por funcionalidad, como las rebanadas verticales del capítulo 5, con el caso de uso sin HTTP ni SQL y la configuración por variables de entorno); la **seguridad** (la identidad llega del gateway en `X-Cliente-Id`, el pedido de otro cliente responde `404`, ningún secreto ni dato personal en los registros); la **operación** (registros JSON con traceId, timeout en toda llamada de red, circuit breaker delante de la pasarela); los **comandos** con que el agente se comprueba solo (`python -m pytest` y `python -m ruff check .`); las **reglas para el agente** (sin paquetes nuevos sin preguntar, sin `noqa` para callar al linter, un plan antes de cada cambio no trivial); y qué significa **terminado**.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones del servicio (`AGENTS.md`): lo que vale siempre, con sus siete partes como etiquetas (qué es, arquitectura, contrato, seguridad, operación, comandos, reglas y terminado). En el medio, los prompts por pieza, uno al lado del otro: esqueleto, endpoint, persistencia, seguridad, resiliencia; cada uno agrega lo propio de su tarea. Debajo, el pedido del día: «cancelar pedido», con su objetivo y su criterio de terminado. Abajo, separada por una línea gruesa, la comprobación: la lista de 12 criterios y las pruebas que vigilan cada uno, con la nota «el asistente lee las tres de arriba y casi siempre las sigue; la de abajo es la que no se salta».* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-2))

Dos advertencias del capítulo 11 valen doble en un backend. El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso las reglas que no pueden fallar (el sobre, la autorización por recurso, la idempotencia) tienen además una prueba que las vigila. Y el archivo es **corto y concreto**: «el error es `{"error": {"codigo", …}, "traceId"}`» rinde mucho más que «maneja bien los errores». Si una regla no cabe en una línea, probablemente es un prompt, no una instrucción permanente.

## Prompt para el esqueleto: estructura por funcionalidad, configuración por entorno, salud del servicio y registros estructurados

Con el archivo de instrucciones en su lugar, el primer prompt pide el esqueleto: lo que todo servicio necesita antes de su primera funcionalidad, y lo que más cuesta agregar después. Los prompts del capítulo están en `cap25_prompts_backend_produccion/prompts/`, cada uno en su archivo:

### Prompt para la IA: Prompt para el esqueleto del servicio de pedidos

```
Contexto: servicio de pedidos de Tienda Ejemplo, Python 3.11, solo biblioteca estándar y SQLite.
Lee AGENTS.md antes de empezar y síguelo.

Objetivo: el esqueleto del servicio, todavía sin funcionalidades de negocio.
- Estructura por funcionalidad: pedidos/crear/ y pedidos/consultar/, cada una con su caso de uso,
  su repositorio, su ruta y sus pruebas.
- Configuración por variables de entorno (PUERTO, RUTA_BASE, NIVEL_REGISTRO), leída en un solo lugar,
  con valores por defecto para desarrollo y un error claro si falta una obligatoria en producción.
- GET /salud (el proceso vive) y GET /salud/lista (puede atender: la base responde), sin autenticación.
- Registros en JSON, una línea por petición, con traceId (el de X-Trace-Id o uno nuevo), método, ruta,
  código y milisegundos.
- Apagado ordenado: al recibir la señal de terminar, deja de aceptar y termina las peticiones en curso.

Restricciones: sin paquetes nuevos; nada de print; ningún secreto ni valor de producción en el código.
Terminado: pruebas de /salud, de una variable obligatoria que falta y de una línea de registro con su
traceId; python -m pytest y python -m ruff check . en verde.
Antes de escribir código, dame un plan corto y espera mi visto bueno.
```

Cada línea del objetivo viene de un capítulo del curso. Las dos rutas de salud son las que usan el balanceador y el orquestador del capítulo 22 para decidir si mandarle tráfico a una réplica: una dice «estoy vivo», la otra «puedo atender». Los registros con traceId son los que el gateway del capítulo 23 ya escribe, y el mismo traceId une una línea del gateway con la del servicio. El apagado ordenado es el que el capítulo 1 dejó pendiente para producción. Al revisar la respuesta, mira tres cosas: que no haya un `print` escondido, que la configuración se lea en un solo lugar (y no con `os.environ` repartido por todo el código) y que `/salud/lista` de verdad consulte la base.

## Prompt para un endpoint completo: contrato OpenAPI primero, validación, errores con *Problem Details*, idempotencia y pruebas

El segundo prompt es el más largo, porque un endpoint es donde se juntan casi todos los criterios. Y empieza por donde el capítulo 15 enseñó a empezar: **el contrato primero**. Pedir el contrato antes del código obliga al asistente (y a ti) a decidir la forma de la petición, de la respuesta y de cada error antes de escribir una línea, y deja un documento que los consumidores pueden revisar.

### Prompt para la IA: Prompt para el endpoint «crear pedido»

```
Contexto: el esqueleto ya existe; sigue AGENTS.md.
Objetivo: POST /api/v1/pedidos, la funcionalidad «crear pedido», con el contrato primero.

1. Contrato: agrega la operación a contrato/openapi.yaml: la petición, el 201 con Location y
   {"data": Pedido}, y los errores 400, 401 y 422 con el sobre de error del proyecto, reutilizado
   desde components. Muéstrame el contrato y espera mi visto bueno antes del código.
2. Validación en el borde: el cliente sale de X-Cliente-Id, nunca del cuerpo; lineas no vacía; cada
   sku existe en el catálogo; cantidad es un entero de 1 a 99. Error 422 pedido-invalido con un detalle
   por campo: {"campo": "lineas[1].cantidad", "codigo": "cantidad-invalida"}.
3. Errores con el sobre del proyecto: {"error": {"codigo", "mensaje", "detalles"}, "traceId"}, con
   códigos en kebab-case. No uses application/problem+json (Problem Details, RFC 9457): el proyecto
   eligió su propio sobre.
4. Idempotency-Key: la misma clave con el mismo cuerpo devuelve la respuesta guardada; la misma clave
   con otro cuerpo responde 422 clave-reutilizada.
5. Dinero en Decimal y en JSON como {"monto": "173.70", "moneda": "USD"}.

Terminado: pruebas unitarias del caso de uso; de API (201 con Location y cada error con su código y su
traceId); de idempotencia (reintento con la misma clave y con otro cuerpo); y la prueba de contrato
en verde.
```

El punto 3 merece una explicación, porque es donde el asistente más duda. El formato de error tiene un estándar público: **Problem Details** (*problem details for HTTP APIs*), definido en el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (julio de 2023, que reemplazó al [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807)), con el tipo de contenido `application/problem+json` y los campos `type`, `title`, `status`, `detail` e `instance`. Muchos asistentes lo proponen por su cuenta, y es una buena elección para una API nueva sin lineamientos propios. Pero Tienda Ejemplo ya eligió su sobre en el capítulo 14, el mismo que usan sus otros servicios, sus clientes y los cursos vecinos; mezclar los dos en un mismo sistema obliga a cada cliente a entender dos formatos de error. Por eso el prompt **nombra la alternativa y la descarta por escrito**: si no lo hiciera, cada endpoint podría salir con un formato distinto según el día. Si tu proyecto eligió Problem Details, el prompt dice lo contrario con la misma claridad, y el capítulo 14 explica cuándo conviene cada uno.

Al revisar la respuesta, busca tres trampas habituales. La primera: el `clienteId` leído del cuerpo, que permite crear pedidos a nombre de otro. La segunda: la validación que solo comprueba el tipo (`cantidad` es un número) y deja pasar el cero, el negativo o el `true`, que en Python es un entero. La tercera: la idempotencia que guarda la clave, pero no la huella del cuerpo, y devuelve el pedido viejo cuando llega la misma clave con otro pedido.

## Prompt para la persistencia: migraciones, transacciones e índices

La persistencia es donde el código generado parece más correcto y falla más tarde. Un repositorio que funciona contra la base vacía de la demo puede no tener transacciones, guardar el dinero como `REAL`, armar el SQL concatenando texto o depender de un índice que nadie creó. Ninguna de esas cosas se nota con diez pedidos. Este prompt las pide todas, con lo que enseñó el capítulo 9:

### Prompt para la IA: Prompt para la persistencia de pedidos

```
Objetivo: el repositorio SQLite de pedidos; sigue AGENTS.md.
- Migraciones numeradas (PRAGMA user_version) que se aplican solas al arrancar. Una migración publicada
  no se edita: los cambios van en una nueva.
- El pedido y sus líneas se guardan en una sola transacción: si algo falla, no queda nada.
- Restricciones en la base, no solo en el código: CHECK del estado y de cantidad > 0, claves primarias y
  foráneas (PRAGMA foreign_keys = ON).
- Dinero como TEXT decimal, nunca REAL. Fechas ISO 8601 con zona.
- Índices para las consultas que existen (pedidos por cliente_id ordenados por creado_en). Muéstrame el
  EXPLAIN QUERY PLAN de cada consulta antes y después del índice.
- Solo consultas parametrizadas; nunca SQL armado con texto.

Terminado: pruebas de integración contra un archivo SQLite nuevo en cada prueba: ida y vuelta, una
restricción violada, una transacción que se deshace y una base que empieza limpia.
```

Dos líneas de este prompt son las que más rinden. La que pide **el plan de la consulta** antes y después del índice convierte «agregué un índice» en algo que se puede comprobar: si el plan sigue diciendo que recorre la tabla entera, el índice no sirve. Y el criterio de terminado pide exactamente las cuatro pruebas de integración del capítulo 24: sin la de la transacción que se deshace, un repositorio sin transacción pasa todas las demás. El SQL a fondo y la teoría de las transacciones están en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

## Prompt para la seguridad: autenticación, autorización por recurso, límites de uso y secretos fuera del código

La seguridad es el criterio que un asistente menos supone, porque el camino feliz nunca la necesita. El prompt lleva al código lo que el capítulo 18 enseñó con el OWASP API Security Top 10, y le pide una prueba a cada punto:

### Prompt para la IA: Prompt para la seguridad del servicio de pedidos

```
Objetivo: la seguridad del servicio de pedidos; sigue AGENTS.md.
- Autenticación: la identidad llega en X-Cliente-Id, que pone el gateway; sin ella, 401 no-autenticado.
  Nunca tomes la identidad del cuerpo ni de la ruta.
- Autorización por recurso: en cada lectura y cada cambio de un pedido, compara su cliente con el
  autenticado. Si no es suyo, 404 pedido-no-encontrado (no 403: no reveles que existe).
- Asignación masiva: el cuerpo solo puede traer los campos del contrato; estado, total y pedidoId nunca
  vienen del cliente. Un campo de más es 422 con su detalle.
- Límites de uso: cuerpo de hasta 64 KB (413 si se pasa) y hasta 50 líneas por pedido (422).
- Secretos desde el entorno; ninguno en el código, en las pruebas ni en los registros. Nada de correos ni
  teléfonos en los registros.

Terminado: pruebas de 401, de un pedido ajeno (404), de un campo prohibido en el cuerpo y de un cuerpo
demasiado grande.
```

La autorización por recurso es la que más se escapa, porque el código que la olvida funciona perfectamente para su dueño: Renata ve su pedido, y también el de cualquiera si cambia el número en la ruta. Es el BOLA del capítulo 18, el primero de la lista de OWASP. El prompt no se conforma con pedirla: exige la prueba de un pedido ajeno, la única que lo detecta. Y fija la respuesta (`404`, no `403`) para que el servicio no confirme que el pedido existe. Los ataques en sí, desde el lado de quien los hace, están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

## Prompt para resiliencia y operación: tiempos de espera, reintentos, *circuit breaker*, métricas y trazas

El último prompt de construcción pide lo que el capítulo 22 armó a mano. Un asistente casi nunca pone un timeout por su cuenta, porque el código del tutorial llama a una dependencia que siempre contesta:

### Prompt para la IA: Prompt para la resiliencia y la operación

```
Objetivo: la resiliencia y la operación de las llamadas a inventario y a la Pasarela Ejemplo; sigue AGENTS.md.
- Timeout en cada llamada: 2 s a inventario y 5 s a la pasarela, dentro del presupuesto de la petición.
- Reintentos solo de lo idempotente (el cobro, con su Idempotency-Key): 3 intentos, espera exponencial con
  jitter, en esta capa y en ninguna otra.
- Un circuit breaker por dependencia: se abre con 5 fallos seguidos y prueba a los 10 s. Con el circuito
  abierto, el pedido queda creado con el pago «por confirmar»; nunca un 500.
- Métricas: peticiones por ruta y código, latencia en histograma (p50, p95 y p99) y estado de cada circuito.
- Trazas: propaga la cabecera traceparent (W3C Trace Context) a inventario y a la pasarela.

Terminado: pruebas con una pasarela simulada lenta, caída y que se recupera, con un reloj falso: ninguna
prueba espera de verdad.
```

Fíjate en que el prompt no dice «haz el servicio resiliente»: da números (2 s, 3 intentos, 5 fallos, 10 s) y la respuesta degradada exacta. Con «resiliente», el asistente elige por ti, y suele elegir reintentar todo, en todas las capas, sin jitter, que es la manada atronadora del capítulo 22. Las métricas en histograma son las que permiten leer percentiles en producción, como pedía el capítulo 24, y la cabecera `traceparent`, del estándar W3C Trace Context, es la que usan OpenTelemetry y la mayoría de las herramientas de trazas. Cómo se recogen y se miran en producción es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **Un prompt por pieza, en orden, y lo que cada uno agrega.** Una fila de seis estaciones conectadas por flechas: esqueleto, endpoint, persistencia, seguridad, resiliencia y revisar. Debajo de cada estación, lo que agrega al servicio: el esqueleto, estructura, configuración, salud y registros; el endpoint, contrato, validación, sobre e idempotencia; la persistencia, migraciones, transacciones e índices; la seguridad, 401, autorización por recurso, límites y secretos; la resiliencia, timeouts, reintentos, breaker, métricas y trazas; la revisión, la lista de criterios y sus pruebas. Una barra por debajo de toda la fila que crece de izquierda a derecha: los criterios cumplidos, de 0 a 12. Encima de todo, una franja fija: el archivo AGENTS.md, que cada estación lee.* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-3))

> **Laboratorio interactivo: Arma el prompt por piezas: activa cada criterio (validación, idempotencia, trazas, límites) y mira el código y las pruebas que se agregan**
>
> Empieza con el prompt corto «crea un endpoint para crear pedidos» y agrega, una a una, las piezas del capítulo: el archivo de instrucciones, el contrato primero, la validación, la idempotencia, la autorización, los límites, los timeouts y el breaker, y las trazas. Mira cómo crece el prompt, qué líneas aparecen en el código simulado que devuelve el asistente, qué pruebas se suman y cuántos de los 12 criterios se cumplen. Fíjate en qué criterios no llegan nunca si no los pides.
>
> Se usa en la página: https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-lab-2

## Revisar lo generado: la lista de criterios de producción y las pruebas que deben pasar

Con los cinco prompts, el asistente devuelve algo parecido a `generado/produccion.py`. Parecido, no igual: el mismo prompt da respuestas distintas cada vez, y alguna puede olvidar un criterio aunque el prompt lo pida. Por eso el trabajo no termina cuando el asistente dice «listo»: termina cuando cada criterio de la lista tiene una prueba que lo vigila y esa prueba pasa.

La lista de criterios de producción del capítulo está en `criterios.py`. Son doce, y cada uno trae la prueba que de verdad lo vigila:

| Criterio | Qué se pide | La prueba que lo vigila |
|---|---|---|
| sobre | el éxito en `{"data": ...}`, sin `success` | una de API que mira las claves del cuerpo |
| errores | código en `kebab-case`, mensaje y `traceId` | una de API por cada error |
| validacion | la entrada se valida en el borde: 422 con detalles por campo | una con una línea inválida |
| dinero | `Decimal`, nunca `float` | una unitaria que suma 90,80 exactos |
| idempotencia | los `POST` respetan `Idempotency-Key` | una que reintenta con la misma clave |
| autorizacion | sin identidad, 401; el recurso de otro, 404 | una de 401 y una de recurso ajeno |
| asignacion-masiva | el cuerpo no trae precios, estados ni identificadores | una con un campo prohibido |
| secretos | ningún secreto en el código | un escáner de secretos en la integración continua |
| timeouts | toda llamada de red lleva timeout | una con la dependencia lenta |
| registros | JSON con `traceId`, sin `print` ni datos personales | una que lee la línea de registro |
| resiliencia | circuit breaker y degradación, sin 500 | una con la dependencia caída |
| pruebas | cubren los errores, no solo el camino feliz | las pruebas mismas, rotas a propósito |

`criterios.py` también busca en el código una señal de cada criterio: que aparezca `Idempotency-Key`, que no haya `print(`, que toda llamada a `urlopen(` lleve `timeout=`. Es una revisión gruesa, a propósito: sirve para que ningún criterio se olvide en la revisión, no para aprobar un cambio. Un código puede mencionar `Idempotency-Key` y no respetarla. La aprobación la da la columna de la derecha.

*Diagrama: **El ciclo de revisión de lo generado.** Un círculo de cinco pasos en el sentido del reloj. ① Pedir: el prompt de la pieza, con el archivo de instrucciones detrás. ② Generar: el asistente devuelve el código y dice «listo». ③ Revisar con la lista: la revisión gruesa de criterios.py marca los que faltan. ④ Correr las pruebas: las de contrato, integración, API y las de cada criterio; en naranja, «una prueba que pasa sin el código nuevo no prueba nada». ⑤ Volver a pedir lo que falta, citando el criterio y la prueba que falla. Del paso ④ sale una flecha hacia afuera, en verde: «todas pasan y se leyó el código: terminado». En el centro: «el asistente no supone los criterios: se piden por escrito y se comprueban con pruebas».* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-4))

Para revisar lo que generó, el asistente mismo puede ayudar, con un prompt que le pida contrastar su código con la lista **sin cambiar nada** (`prompts/06-revisar.md`): por cada criterio, dónde se cumple (archivo y línea) o qué falta, y qué prueba fallaría si se rompiera. La respuesta no se cree a ciegas, pero ordena la revisión: es más fácil comprobar «la línea 74 respeta la clave» que buscar la idempotencia en todo el archivo. Y la última comprobación es la del capítulo 11 de «Ingeniería de software»: rompe el código a propósito y mira si alguna prueba se pone roja. Si quitas la comparación del cliente con el dueño del pedido y todas las pruebas siguen en verde, el criterio de autorización no tiene quien lo vigile.

> **Laboratorio interactivo: Demo o producción: el endpoint «crear pedido» generado con un prompt corto y con uno completo, y la lista de criterios que cumple cada uno**
>
> Compara lado a lado las dos versiones de «crear pedido» del proyecto. Elige un criterio de la lista y mira, en cada versión, la línea que lo cumple o lo incumple; o elige una petición (sin identidad, con el precio en el cuerpo, un reintento con la misma clave, el inventario caído) y mira qué responde cada versión. El código es el de `generado/demo.py` y `generado/produccion.py`, y las respuestas son las que dan sus pruebas.
>
> Se usa en la página: https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-lab-1

### Práctica (en la terminal): Pide «cancelar pedido» a un asistente y corre sus pruebas de contrato y de integración

Vas a pedirle a un asistente de IA (el que uses: un chat o un agente de código) el endpoint «cancelar pedido» con el prompt del capítulo, y a comprobarlo con las pruebas que ya están escritas. Necesitas el proyecto con su entorno virtual activado. Primero, mira las pruebas fallar:

```
python -m pytest cap25_prompts_backend_produccion/rojo_cancelar.py
```

1. Copia en el asistente el contenido de `cap25_prompts_backend_produccion/prompts/07-cancelar.md`. Si es un chat que no ve tus archivos, pega también `AGENTS.ejemplo.md` y `generado/produccion.py`.
2. Pon lo que te devuelva en `cap25_prompts_backend_produccion/cancelar.py` y corre:

```
python -m pytest cap25_prompts_backend_produccion/rojo_cancelar.py
python -m cap25_prompts_backend_produccion.criterios cap25_prompts_backend_produccion/cancelar.py
python -m ruff check .
```

3. Por cada prueba que falle, vuelve a pedirle al asistente lo que falta, citando el nombre de la prueba y su mensaje, hasta llegar a `7 passed`.
4. Compara tu `cancelar.py` con `cancelar_resuelto.py`.

**Qué observar:** al principio, `7 failed` con `NotImplementedError`. Anota qué pruebas pasaron con la primera respuesta del asistente y cuáles tuviste que volver a pedir: las que más se escapan suelen ser el pedido de otro cliente (que tiene que dar el mismo `404` que uno inexistente), cancelar dos veces (que tiene que dar la misma respuesta) y la línea de registro con el traceId. El resultado depende del asistente y del día: el mismo prompt puede dar respuestas distintas, y por eso lo que decide son las pruebas, no la confianza en la respuesta.

> **En la práctica.** En un equipo que ya trabaja así, el archivo de instrucciones vive en el repositorio y se revisa en las *pull requests* como cualquier otro código; los prompts por pieza se guardan en una carpeta compartida y se mejoran cada vez que un asistente olvida algo; y la lista de criterios es la misma que usa la revisión humana del capítulo 10 de «Ingeniería de software». La integración continua corre las pruebas de cada criterio, el escáner de secretos y el linter en cada cambio, lo haya escrito una persona o un asistente. Y una regla simple evita la mayoría de los problemas: ningún código generado se integra sin que alguien lo haya leído y haya visto fallar la prueba que lo vigila.

## Lo que te llevas

**Los criterios de producción se piden por escrito y se comprueban con pruebas; el asistente no los supone.** Un prompt corto da una demo: el camino feliz de un tutorial, sin contrato, sin validación, sin seguridad y sin pruebas. Lo que separa una demo de un servicio en producción es lo que nadie ve cuando todo sale bien, y cada pieza se pide por separado: el archivo de instrucciones dice lo que vale siempre (la arquitectura, el sobre, la seguridad, la operación y qué significa terminado); el prompt del esqueleto pide estructura, configuración, salud y registros; el del endpoint, el contrato primero, la validación, el sobre del proyecto (nombrando Problem Details como la alternativa que no se eligió) y la idempotencia; el de la persistencia, migraciones, transacciones e índices comprobados; el de la seguridad, la autorización por recurso con su prueba; y el de la resiliencia, números concretos de timeouts, reintentos y breaker. Al final, una lista de doce criterios, cada uno con la prueba que lo vigila, y la práctica de romper el código para ver que la prueba se pone roja. Ese es el cierre del curso: el servicio de pedidos que empezó como veinte líneas que contestaban `GET /pedidos` termina como un sistema que se puede describir, pedir, construir y comprobar por escrito.

## Pruébate

### Pruébate

- **¿Por qué el asistente devolvió `{"success": true}` y el dinero en `float` si nadie se lo pidió?**
  Respuesta: Porque rellena lo que no se especifica con lo más probable, y lo más probable es el código de un tutorial. Nadie le dijo que el proyecto usa otro sobre ni que el dinero va en Decimal.
- **¿Qué va en el archivo de instrucciones del servicio y qué va en un prompt?**
  Respuesta: En el archivo, lo que vale para todo el servicio y siempre: arquitectura, contrato de la API, seguridad, operación, comandos, reglas y qué es terminado. En el prompt, lo propio de la tarea: el objetivo, sus restricciones y su criterio de terminado.
- **¿Por qué el prompt del endpoint nombra Problem Details si no lo va a usar?**
  Respuesta: Para descartarlo por escrito. Es el estándar ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) y muchos asistentes lo proponen solos; si el prompt no dice qué formato usar, cada endpoint podría salir con uno distinto.
- **¿Qué prueba detecta que el código olvidó la autorización por recurso?**
  Respuesta: Una que pide el pedido de otro cliente y espera 404. El código sin autorización funciona perfectamente para el dueño, así que ninguna prueba del camino feliz lo nota.
- **¿Por qué el prompt de resiliencia da números en lugar de pedir un servicio «resiliente»?**
  Respuesta: Porque con una palabra vaga el asistente elige por ti, y suele elegir mal: reintentar todo, en todas las capas, sin jitter. Los números y la respuesta degradada exacta se pueden comprobar con una prueba.
- **Si `criterios.py` marca todos los criterios en `sí`, ¿el código está listo?**
  Respuesta: No. Sus señales buscan texto en el código: un archivo puede mencionar Idempotency-Key y no respetarla. Lo que aprueba cada criterio es su prueba, y haber visto esa prueba fallar cuando el código se rompe.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es W3C Trace Context y qué información viaja en cada parte de la cabecera `traceparent`?
   Pista: busca «W3C Trace Context traceparent format».
2. ¿Qué es OpenTelemetry y qué diferencia hay entre sus trazas, sus métricas y sus registros?
   Pista: busca «OpenTelemetry signals traces metrics logs».
3. ¿Qué es un escáner de secretos y cómo detecta un token en el código o en el historial de git?
   Pista: busca «gitleaks», «secret scanning».
4. ¿Qué es el *Model Context Protocol* y cómo le da a un agente acceso a herramientas como la base de datos o el contrato OpenAPI?
   Pista: busca «Model Context Protocol servers».
5. ¿Qué son las evaluaciones (*evals*) de un modelo y cómo se aplicaría la idea a un conjunto de prompts de un equipo?
   Pista: busca «LLM evals prompt regression testing».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el sitio del formato abierto de archivos de instrucciones para agentes de código, con ejemplos, en inglés
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) · la norma de Problem Details, la alternativa estándar al sobre de error propio, en inglés
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · la lista de riesgos de seguridad de APIs en la que se basa el prompt de seguridad, en inglés
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) · la recomendación del W3C que define la cabecera traceparent, en inglés
- [OpenTelemetry](https://opentelemetry.io/docs/) · la documentación del estándar abierto de trazas, métricas y registros, en inglés
