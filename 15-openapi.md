---
titulo: "Contrato primero con OpenAPI"
curso: "Backend y APIs"
posicion: "Capítulo 15 de 25"
url: https://aaramirez.github.io/backend/15-openapi.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contrato primero con OpenAPI

*Una API es una promesa entre equipos: la app promete pedir de cierta forma y el servicio de pedidos promete responder de cierta forma. Mientras esa promesa vive en la cabeza de Diego o en un documento que nadie actualiza, se rompe sin que nadie lo note. Este capítulo la escribe en un formato que leen las personas y las máquinas, OpenAPI 3.1: compara escribir el contrato antes del código con generarlo desde el código, recorre el documento por dentro, reutiliza el sobre y los errores de los lineamientos con referencias, y saca del mismo archivo la documentación navegable, un cliente generado, la validación en el borde, las pruebas de contrato y un detector de cambios que rompen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/15-openapi.html.

## Contrato primero frente a código primero

Con los lineamientos del capítulo anterior, la API de pedidos ya tiene reglas claras. Pero cuando el equipo de la app le pregunta a Diego Paz «¿qué campos trae un pago?», él abre su código y busca. Cuando la bodega quiere saber qué códigos de error puede recibir, Diego escribe un correo. Y el día que alguien del equipo de pagos cambia el nombre de un campo «porque se leía mejor», la app instalada en miles de teléfonos empieza a mostrar «NaN USD» en el total, y nadie entiende por qué hasta que alguien compara las respuestas a mano.

> **Imagínalo así.** Piensa en los planos de una casa. Un arquitecto los dibuja antes de que llegue el primer albañil, y todos trabajan con ellos: el electricista sabe dónde van los enchufes sin esperar a que se levanten las paredes, el carpintero corta las puertas a la medida y el inspector compara lo construido con lo dibujado. También se puede hacer al revés: construir primero y dibujar los planos de lo que quedó. Sirve para registrar, pero ya no para coordinar, y lo que el albañil hizo «porque se veía mejor» quedó en el plano como si se hubiera decidido.

Un **contrato de API** (*API contract*) es la descripción precisa de lo que la API acepta y devuelve: sus rutas, sus métodos, sus parámetros, los cuerpos de cada petición y de cada respuesta, y los errores posibles. Hay dos formas de llegar a él:

- **Contrato primero** (*contract-first*, también *design-first* o *API-first*): el equipo escribe el contrato antes que el código, lo discute con quienes lo van a usar, y después el servidor se programa para cumplirlo. El contrato es la fuente; el código lo cumple.
- **Código primero** (*code-first*): se programa el servidor y el contrato se genera desde el código, con anotaciones o con los tipos del framework. El código es la fuente; el contrato lo describe.

*Diagrama: **Contrato primero frente a código primero.** Arriba, contrato primero: la app, pagos, la bodega y Diego acuerdan, escriben `openapi.json` (resaltado como «la fuente») y de ahí salen, en paralelo desde el día 1, el servidor que se valida contra el contrato, la app que trabaja contra un servidor simulado y la documentación. Abajo, código primero: el código es la fuente, FastAPI genera el documento OpenAPI, los demás equipos lo ven después, y lo que el código hizo sin querer (un 422 con otra forma) ya es parte de la API. Al pie, cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-1))

Las dos funcionan, y la diferencia está en quién se entera y cuándo. Con el contrato primero, el equipo de la app puede empezar el mismo día, contra un servidor simulado que responde con los ejemplos del contrato, sin esperar a que Diego termine. La discusión sobre si un campo se llama `total` o `importe` ocurre una vez, en una revisión del contrato, y no en producción. Con el código primero, el contrato nunca está desactualizado, porque sale del código; pero refleja todo lo que el código hace, también lo que nadie decidió.

El proyecto del curso tiene la prueba. `cap15_openapi/codigo_primero.py` escribe dos operaciones de la API de pedidos con **FastAPI**, el framework de Python que genera OpenAPI desde los tipos de Pydantic, y compara lo que genera con el contrato escrito a mano. FastAPI documenta, por su cuenta, un `422` en cada operación con un esquema propio, `HTTPValidationError`, cuyo único campo es `detail`: no es el sobre de errores de los lineamientos. Y no documenta el `404` del pedido que no existe, porque ese error se lanza adentro de la función y el framework no lo ve. Nada de eso está mal en FastAPI: el contrato generado describe con exactitud lo que el código hace. Para que diga lo que el equipo decidió, hay que decírselo al código (`responses=` en cada ruta y un manejador propio para los errores de validación).

Una regla práctica: contrato primero cuando varios equipos dependen de la API, cuando es pública o cuando el contrato se discute con alguien que no programa el servidor; código primero para un servicio interno de un solo equipo que cambia rápido. La API de pedidos, que usan la app, la web y la bodega, va con contrato primero. En el curso [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html), la API de la lista de tareas sigue el camino contrario, generando OpenAPI desde los esquemas de Zod, y es una buena comparación.

## OpenAPI por dentro: rutas, operaciones, esquemas y componentes

**OpenAPI** (*OpenAPI Specification*, OAS) es el formato estándar para escribir ese contrato, en JSON o en YAML. Nació en 2011 como **Swagger**, creado por Tony Tam en la empresa Wordnik. En noviembre de 2015 la especificación pasó a la **OpenAPI Initiative**, dentro de la Linux Foundation, y tomó su nombre actual; «Swagger» quedó como la marca de un grupo de herramientas. La versión 3.0 es de 2017. La 3.1.0, de febrero de 2021, adoptó por completo **JSON Schema** (*JSON Schema*, el estándar para describir la forma de un documento JSON), y la 3.1.1, de octubre de 2024, corrigió y aclaró su texto. La 3.2.0 salió en septiembre de 2025. El contrato de la API de pedidos usa la 3.1.1, igual que el de TypeScript.

*Diagrama: **Un documento OpenAPI por dentro.** A la izquierda, un árbol: la raíz `openapi: 3.1.1`, de la que cuelgan `info` (título y versión 1.0.0), `servers` (la dirección base con `/api/v1`), `paths` y `components`. Dentro de `paths`, la ruta `/pedidos/{pedidoId}`, con sus `parameters` comunes y la operación `get` (`operationId: obtenerPedido`, `summary` y `responses` con la 200 y la 404). A la derecha, la caja de `components` con sus cuatro cajones: `schemas` (Pedido, Dinero, Pago, Error, Meta…), `responses` (NoEncontrado, Conflicto, NoProcesable…), `parameters` (PedidoId, PagoId) y `headers` (XTraceId, Location). Flechas punteadas van de la operación a los componentes: son las referencias.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-2))

El contrato de la API de pedidos está en `cap15_openapi/openapi.json`, con 5 rutas, 7 operaciones y 22 esquemas. Sus partes, de arriba abajo:

- **`openapi`** dice qué versión de la especificación se usa.
- **`info`** tiene el título y la **versión del contrato** (`1.0.0`), que no es la de la ruta: la ruta lleva solo el número mayor (`v1`); el contrato puede ir por la 1.3.0 mientras siga siendo compatible.
- **`servers`** da la dirección base: `http://localhost:8000/api/v1`. Las rutas se escriben a partir de ahí.
- **`paths`** tiene una entrada por **ruta** (`/pedidos/{pedidoId}`), y dentro, una **operación** (*operation*) por método: `get`, `post`. Cada operación tiene un `operationId` único (`obtenerPedido`), que los generadores usan como nombre de función, un `summary`, sus `parameters` (en la ruta, en la consulta o en una cabecera), su `requestBody` si recibe un cuerpo, y sus `responses`, una por código de estado.
- **`components`** guarda lo que se reutiliza: esquemas, respuestas, parámetros y cabeceras.

Así se ve la operación que devuelve un pedido. El proyecto guarda el contrato en JSON, porque Python lo lee sin instalar nada; los fragmentos se muestran en YAML, que es lo mismo con menos llaves y comillas, y lo que la mayoría de los equipos escribe a mano:

```
paths:
  /pedidos/{pedidoId}:
    parameters:
      - $ref: "#/components/parameters/PedidoId"
    get:
      operationId: obtenerPedido
      tags: [pedidos]
      summary: Devuelve un pedido
      responses:
        "200":
          description: El pedido
          headers:
            X-Trace-Id:
              $ref: "#/components/headers/XTraceId"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/RespuestaPedido"
        "404":
          $ref: "#/components/responses/NoEncontrado"
```

Y así el esquema del dinero, en JSON Schema. Fíjate que el contrato no dice solo «texto»: el patrón exige dos decimales, como piden los lineamientos.

```
components:
  schemas:
    Dinero:
      type: object
      description: Un monto con su moneda. El monto es texto decimal, nunca un número de coma flotante.
      required: [monto, moneda]
      properties:
        monto:   {type: string, pattern: "^-?[0-9]+\\.[0-9]{2}$", examples: ["173.70"]}
        moneda:  {type: string, pattern: "^[A-Z]{3}$", examples: ["USD"]}
      additionalProperties: false
```

`required` lista los campos obligatorios, `additionalProperties: false` prohíbe campos que el contrato no nombra, y `examples` da valores de muestra que la documentación y los servidores simulados usan. Un detalle de la versión 3.1: un campo que puede ser nulo se escribe como en JSON Schema, con una lista de tipos (`type: [string, "null"]`, como `siguienteCursor` en el esquema `Meta`), y ya no con el `nullable: true` de la 3.0.

> **Laboratorio interactivo: Editor de OpenAPI con vista previa: escribe el contrato de pedidos y mira la documentación**
>
> A la izquierda, una versión corta del contrato de pedidos en YAML, que puedes editar; a la derecha, la documentación que sale de él, con cada operación, sus parámetros, su cuerpo y sus respuestas, y los esquemas con sus campos obligatorios marcados con asterisco. Debajo, los problemas que detendrían a un generador. Prueba las variantes: agregar la operación de pago, romper una referencia, olvidar declarar el parámetro de la ruta o dejar una operación sin respuestas.
>
> Escribe el contrato en YAML (a la izquierda) y mira la documentación que sale de él (a la derecha). El editor entiende un subconjunto de YAML: claves, listas con guion, listas entre corchetes y texto entre comillas.
>
> Se usa en la página: https://aaramirez.github.io/backend/15-openapi.html#15-lab-1

## Reutilizar el sobre y los errores con `$ref`

Las siete operaciones de la API de pedidos responden errores, y todos tienen la misma forma: `{"error": {"codigo", "mensaje", "detalles"}, "traceId"}`. Escribir ese esquema siete veces sería invitar a que una de las copias quede distinta. OpenAPI resuelve la repetición con **referencias**: un objeto con una sola clave, `$ref`, cuyo valor es la dirección de otra parte del documento. La dirección es un **puntero JSON** (*JSON Pointer*, [RFC 6901](https://www.rfc-editor.org/rfc/rfc6901)): `#` es la raíz del documento y cada `/` baja un nivel, así que `#/components/schemas/Error` es el esquema `Error` dentro de `components`.

El contrato usa referencias en tres niveles:

1. **Un esquema para el error.** `Error` se define una sola vez, con su patrón de kebab-case para `codigo` y su `traceId` de 16 caracteres hexadecimales.
2. **Una respuesta por tipo de error.** `components/responses` tiene `NoEncontrado`, `Conflicto`, `NoProcesable`, `PeticionInvalida` y `TipoNoSoportado`: cada una con su descripción, la cabecera `X-Trace-Id` y el esquema `Error`. Una operación que puede responder 404 escribe una línea que apunta a `NoEncontrado`.
3. **Un esquema por respuesta de éxito.** El sobre `data` envuelve cosas distintas en cada operación, así que no puede ser un solo esquema. El contrato define uno por forma: `RespuestaPedido` es `data` con un `Pedido` adentro, `RespuestaPago` es `data` con un `Pago`, `ListaPedidos` es `data` con un arreglo de pedidos más `meta`. Cada uno, a su vez, apunta a los esquemas de adentro.

```
components:
  schemas:
    RespuestaPedido:
      type: object
      required: [data]
      properties:
        data:
          $ref: "#/components/schemas/Pedido"
      additionalProperties: false
  responses:
    NoEncontrado:
      description: El recurso no existe
      headers:
        X-Trace-Id:
          $ref: "#/components/headers/XTraceId"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
```

*Diagrama: **Reutilizar el sobre y los errores con referencias.** A la izquierda, cuatro operaciones: `obtenerPedido`, `crearPedido`, `pagarPedido` y `cancelarPedido`. Sus errores (flechas naranjas) apuntan a tres respuestas reutilizables, `NoEncontrado`, `Conflicto` y `NoProcesable`, que apuntan las tres a un solo esquema, `Error`. Sus éxitos apuntan a `RespuestaPedido` y `RespuestaPago`, que apuntan a `Pedido` y `Pago`, y estos dos, a su vez, a `Dinero` (por `total`, `precioUnitario` y `monto`). Al pie: si mañana el error gana un campo, se cambia en un lugar y llega a las siete operaciones.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-3))

¿Por qué no un sobre «genérico», `Respuesta` de cualquier cosa? Porque OpenAPI no tiene genéricos como TypeScript o Java. La versión 3.1 heredó de JSON Schema una herramienta que se le parece (las referencias dinámicas), pero casi ningún generador la entiende todavía, y el resultado sería un contrato que solo algunas herramientas leen. Un esquema por forma de respuesta es más largo y lo entiende todo el mundo. La otra opción habitual es componer con `allOf` («esto es un sobre y además tiene un `data` de tipo `Pedido`»), que también funciona, a costa de documentación más difícil de leer.

Un aviso práctico sobre el editor de Swagger o cualquier visor: las referencias se resuelven dentro del mismo archivo, como aquí, o hacia otros archivos (`comun.yaml#/components/schemas/Error`). Un contrato partido en varios archivos sirve cuando varias APIs comparten el sobre y los errores: el error de los lineamientos se escribe una vez para todos los servicios de la casa.

## Documentación navegable

El primer producto de un contrato es la documentación, y sale sola. **Swagger UI**, la herramienta más conocida, lee el documento OpenAPI y dibuja una página con cada operación agrupada por etiqueta (`tags`), sus parámetros, sus esquemas desplegables y un botón **Try it out** que llama a la API desde la misma página. **Redoc** produce una página de tres columnas, más parecida a un manual. Las dos son de código abierto, y muchos frameworks las incluyen: FastAPI sirve Swagger UI en `/docs` y Redoc en `/redoc` sin configurar nada.

La ventaja de fondo no es estética: la documentación **no se puede desactualizar** mientras el contrato sea la fuente, porque es el contrato mismo, dibujado. El correo de Diego explicando los códigos de error deja de hacer falta. Y como la página permite probar, el equipo de la app puede explorar la API antes de escribir una línea de código.

### Práctica (en la terminal): Abre la documentación de la API de pedidos y pruébala desde el navegador

Vas a levantar la API validada contra el contrato y a navegar su documentación con Swagger UI. La página descarga Swagger UI de un CDN público, así que necesitas Internet. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap15_openapi.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap15_openapi.servidor
```

1. Abre `http://localhost:8000/docs` en el navegador.
2. Despliega `GET /pedidos/{pedidoId}`, presiona **Try it out**, escribe `59521` y presiona **Execute**. Repite con `99999`.
3. Despliega `POST /pedidos`, presiona **Try it out** y agrega al cuerpo de ejemplo un campo `"cupon": "GRATIS"`. Ejecuta.
4. Abre `http://localhost:8000/openapi.json` en otra pestaña. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** la página muestra las siete operaciones agrupadas en `pedidos` y `pagos`, con los esquemas al final; en `Dinero`, el patrón del monto. El 59521 responde `200` con el total `"173.70"`, y entre las cabeceras de la respuesta que muestra la página está `X-Trace-Id`. El 99999 responde `404` con `pedido-no-encontrado`. El cuerpo con el cupón responde `422` con el código `cuerpo-invalido` y el detalle `{"campo": "cuerpo.cupon", "problema": "no está en el contrato"}`: el borde lo rechazó antes de que llegara a la API, porque el esquema `NuevoPedido` tiene `additionalProperties: false`. En la terminal del servidor aparece una línea por petición. El documento de `/openapi.json` es el mismo archivo del proyecto, con `servers` cambiado para que la página llame a este servidor.

## Generar clientes y servidores (los tipos generados en TypeScript están en ese curso)

Si el contrato dice exactamente qué acepta y devuelve cada operación, el código que llama a la API se puede escribir solo. Un **generador de código** (*code generator*) lee el documento OpenAPI y produce un **cliente** (*client SDK*): una clase con un método por operación, que arma la URL, pone las cabeceras, convierte el JSON y lanza un error con forma cuando la respuesta no es un éxito. Del mismo documento puede salir un **esqueleto del servidor** (*server stub*): las rutas, los modelos y las firmas de cada manejador, para que el equipo solo escriba la lógica.

Las herramientas públicas más usadas:

- **OpenAPI Generator**, un proyecto comunitario que nació en 2018 como continuación de swagger-codegen, genera clientes y servidores para decenas de lenguajes y frameworks (Java con Spring, Kotlin, C#, Go, Python, TypeScript, PHP, Ruby, Rust…). Corre sobre Java.
- **openapi-python-client** genera clientes de Python con tipos, y **datamodel-code-generator** genera los modelos de Pydantic desde los esquemas.
- **openapi-typescript** genera los tipos de TypeScript, sin código que se ejecute, y **Orval** o **Hey API** generan además las funciones. Cómo se usan esos tipos de punta a punta está en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html).

*Diagrama: **Lo que sale de un contrato.** En el centro, `openapi.json`. Alrededor, seis cosas que salen de él, cada una con herramientas públicas de ejemplo y, cuando existe, su versión pequeña en el proyecto: la documentación navegable (Swagger UI, Redoc; en el proyecto, `/docs`), los clientes generados (OpenAPI Generator, openapi-python-client, openapi-typescript; `cliente_generado.py`), el esqueleto del servidor (OpenAPI Generator, datamodel-code-generator), el servidor simulado (Prism, que responde con los ejemplos del contrato antes de que exista el servidor de verdad), la validación en el borde (openapi-core, jsonschema; `validador.py` y `borde.py`) y las pruebas y los cambios (Schemathesis, oasdiff; `test_contrato.py` y `cambios.py`).* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-4))

El proyecto trae un generador de juguete, en lugar de instalar uno de verdad: `generar_cliente.py` lee el contrato y escribe `cliente_generado.py`, con una clase `ClientePedidos` que tiene un método por `operationId` (`obtener_pedido`, `crear_pedido`, `pagar_pedido`…) y un `ErrorApi` con el `codigo` y el `traceId` del sobre. Un fragmento de lo que escribe:

```
class ClientePedidos:
    def __init__(self, base: str = "http://localhost:8000/api/v1") -> None:
        self.base = base.rstrip("/")

    def obtener_pedido(self, pedido_id: int) -> dict:
        """GET /pedidos/{pedidoId}: Devuelve un pedido."""
        return self._llamar("GET", f"/pedidos/{pedido_id}", {}, None, {})

    def pagar_pedido(self, pedido_id: int, cuerpo: dict, *, idempotency_key=None) -> dict:
        """POST /pedidos/{pedidoId}/pagos: Paga un pedido que está «creado»."""
        return self._llamar("POST", f"/pedidos/{pedido_id}/pagos", {}, cuerpo,
                            {"Idempotency-Key": idempotency_key})
```

Fíjate en `idempotency_key`: el contrato declara la cabecera `Idempotency-Key` en la operación de pago, y el generador la convirtió en un argumento. Para qué sirve es el tema del capítulo 16. La regla más importante con el código generado es que **no se edita a mano**: si algo tiene que cambiar, se cambia el contrato y se vuelve a generar. Por eso el proyecto tiene una prueba que regenera el cliente y lo compara con el archivo guardado; si alguien cambió el contrato y se olvidó de regenerar, la prueba falla.

### Práctica (en la terminal): Genera el cliente y compáralo con el contrato que genera FastAPI

Vas a regenerar el cliente desde el contrato, usarlo contra el servidor, y después instalar FastAPI para ver el contrato que sale del código. Necesitas el proyecto con el entorno virtual activado. En una terminal, desde `pedidos-ejemplo`, levanta el servidor con `python -m cap15_openapi.servidor`. En otra, también desde `pedidos-ejemplo`:

```
python -m cap15_openapi.generar_cliente
python -c "from cap15_openapi.cliente_generado import ClientePedidos as C; print(C().obtener_pedido(59521)['data']['total'])"
python -c "from cap15_openapi.cliente_generado import ClientePedidos as C; C().obtener_pedido(99999)"
pip install -r cap15_openapi/requisitos.txt
python -m cap15_openapi.codigo_primero
```

1. Abre `cap15_openapi/cliente_generado.py` y busca el método de cada una de las siete operaciones.
2. Lee la última línea del error del tercer comando.
3. En la salida de `codigo_primero`, compara las respuestas que documenta FastAPI con las del contrato escrito.
4. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** el generador imprime `escrito cliente_generado.py`, y el archivo no cambia si el contrato no cambió. El segundo comando imprime `{'monto': '173.70', 'moneda': 'USD'}`. El tercero termina con `cap15_openapi.cliente_generado.ErrorApi: 404 pedido-no-encontrado: No existe el pedido 99999. (traceId …)`: el cliente convirtió el sobre de error en una excepción con el código y el `traceId`. `codigo_primero` imprime `FastAPI genera OpenAPI 3.1.0`, que cada operación responde `200, 422` o `201, 422`, que su 422 usa `HTTPValidationError` con el campo `['detail']`, y que el contrato escrito documenta además el `['404']`. FastAPI 0.163.2 es la única dependencia del capítulo y solo la usa este archivo; sin ella, todo lo demás funciona.

## Validar peticiones y respuestas contra el contrato

Un contrato que solo se lee es una promesa de palabra. Un contrato que se ejecuta en cada petición es una garantía. **Validar contra el contrato** (*contract validation*) es comprobar, en el borde del servicio, que cada petición que entra y cada respuesta que sale cumplen los esquemas del documento OpenAPI.

*Diagrama: **Validar en el borde.** Cuatro participantes: la app, el borde con el contrato (resaltado), la API de pedidos y el registro. Camino bueno: ① la app envía `POST /api/v1/pedidos`; ② el borde comprueba que el cuerpo cumple `NuevoPedido` y lo deja pasar; ③ la API crea el 60234; ④ el borde comprueba que la respuesta cumple `RespuestaPedido`; ⑤ la app recibe `201` con `Location`. Camino malo, en naranja: ⑥ la app envía un cuerpo con `"cupon": "GRATIS"`; ⑦ el borde responde `422 cuerpo-invalido` con el detalle «`cuerpo.cupon`: no está en el contrato», y la API ni se entera. Una línea punteada al registro: si es la respuesta la que se sale del contrato, pasa, y queda un aviso con su `traceId`.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-5))

Las dos direcciones protegen cosas distintas:

- **Validar la petición** protege a la API. Un campo con el tipo equivocado, un parámetro fuera de rango o un campo que nadie pidió se rechazan antes de llegar a la lógica, con un error que sigue los lineamientos: `400 parametro-invalido` si es la consulta, `422 cuerpo-invalido` si es el cuerpo, con un detalle por problema. La lógica del negocio no tiene que repetir esas comprobaciones.
- **Validar la respuesta** protege a los clientes. Si una refactorización hace que el total salga como número, el contrato lo detecta antes de que lo note la app. En desarrollo y en las pruebas conviene que eso falle; en producción, que avise en el registro sin cortar la respuesta, porque un cliente que tolera el cambio es mejor que uno que recibe un 500.

El proyecto lo hace con dos archivos. `validador.py` implementa, con la biblioteca estándar, el pedazo de JSON Schema que usa el contrato (tipos, campos obligatorios, campos extra, enumeraciones, patrones, mínimos y máximos, listas y fechas), resuelve las referencias y encuentra la operación que corresponde a cada ruta. `borde.py` lo pone delante de la API del capítulo 14. En un proyecto real no se escribe el validador: en Python se usan **jsonschema** u **openapi-core**; en Java, el validador de Atlassian o los filtros de Spring; en Node, middleware como express-openapi-validator. FastAPI, NestJS o ASP.NET validan la entrada con sus propios modelos, que es la misma idea con el código como fuente.

Un efecto que se ve en la práctica anterior: como el esquema `NuevoPedido` tiene `additionalProperties: false`, un campo de más se rechaza. Es una decisión de diseño, no una obligación. Rechazar lo desconocido evita errores silenciosos (un cliente que escribe `cantdad` y cree que mandó la cantidad), pero vuelve más difícil que un cliente nuevo mande campos que el servidor todavía no conoce. Para las respuestas, en cambio, el contrato es estricto con lo que promete, y los clientes harían bien en ser tolerantes con lo que no conocen.

## Pruebas de contrato y cambios que rompen

Validar en el borde detecta los problemas cuando ya están corriendo. Las **pruebas de contrato** (*contract tests*) los detectan antes, en cada cambio, como cualquier otra prueba automática. Hay dos familias:

- **Del lado del proveedor** (*provider-side*): el equipo del servicio comprueba que su API cumple el contrato. En el proyecto, `test_contrato.py` hace trece peticiones reales a la API (una o más por cada operación y por cada respuesta de éxito documentada, más los errores principales) y valida cada respuesta contra `openapi.json`. Una prueba más comprueba que **ninguna operación del contrato quedó sin probar**: si alguien agrega una ruta al contrato y no le escribe un caso, falla. Herramientas como **Schemathesis** van más lejos: generan miles de peticiones a partir del contrato, incluidas las raras (textos vacíos, números enormes, caracteres extraños), y avisan de cada respuesta que se sale de lo documentado.
- **Dirigidas por el consumidor** (*consumer-driven contracts*): cada cliente escribe lo que espera de la API (la app espera que el pedido traiga `total` con `monto` y `moneda`), y el proveedor corre esas expectativas en su propio proceso de integración. Así el servicio sabe, antes de publicar, qué cliente rompería un cambio. Ian Robinson describió el patrón en 2006, y **Pact** es la herramienta de código abierto más usada para aplicarlo.

El archivo `rojo_contrato.py` muestra por qué valen la pena. Simula una «mejora» que nadie revisó: el dinero pasa a salir como `float`. La API sigue respondiendo `200`, una prueba manual con el navegador no nota nada (el total se ve como `173.7`), y la prueba de contrato falla con tres problemas: los dos `precioUnitario` y el `total`, «se esperaba object y llegó float».

La otra mitad del problema es el contrato que cambia. No todo cambio en `openapi.json` es igual: algunos son **compatibles** (*backward compatible*), y los clientes que ya existen siguen funcionando sin tocar nada; otros son **cambios que rompen** (*breaking changes*). La regla de fondo es una sola: el cliente que ya existe debe seguir funcionando. En lo que el servidor devuelve, quitar o cambiar de tipo rompe, y agregar no rompe. En lo que el servidor recibe, exigir algo nuevo rompe, y aceptar algo más no rompe. Es una versión acotada de la vieja recomendación de Jon Postel en la especificación de TCP ([RFC 761](https://www.rfc-editor.org/rfc/rfc761), de 1980): ser conservador en lo que se hace y liberal en lo que se acepta.

*Diagrama: **Cambios que rompen y cambios compatibles.** Una tabla con ocho tipos de cambio y su efecto en lo que el servidor recibe y en lo que devuelve. Agregar un campo opcional: compatible en los dos lados. Exigir un campo nuevo o volver obligatorio uno: rompe en lo que recibe. Quitar o renombrar un campo (`total` → `importe`): rompe en lo que devuelve. Cambiar el tipo (el monto de texto a número): rompe en los dos. Que un campo deje de venir siempre: rompe en lo que devuelve. Quitar un valor de un enum: rompe en lo que recibe. Agregar un valor a un enum (un pago «pendiente»): compatible en lo que recibe y «cuidado» en lo que devuelve. Quitar una operación rompe; agregar una es compatible. Al pie, la regla del cliente que ya existe.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-6))

El caso de la enumeración merece su palabra aparte. Agregar `pendiente` a los estados de un pago no cambia nada para un cliente que muestra el estado como texto. Pero una app que hizo un `switch` sobre los tres estados conocidos, sin caso por defecto, se encuentra con un valor que nunca vio. El contrato es compatible y el cliente igual se cae. Por eso el detector del proyecto lo marca «cuidado», y por eso los lineamientos de muchas empresas piden documentar desde el principio que una enumeración de respuesta puede crecer.

`cambios.py` compara dos versiones del contrato y clasifica cada diferencia. Con `--demo`, aplica uno por uno los ocho cambios del laboratorio siguiente. En producción se usan herramientas como **oasdiff**, que hacen lo mismo con cientos de reglas y se corren en el proceso de integración: si un cambio rompe, la revisión se detiene hasta que alguien decida si se publica una versión mayor. Un cambio que rompe no está prohibido; está prohibido publicarlo como si no rompiera. Sube el número mayor del contrato (`info.version: 2.0.0`), va en `/api/v2`, y la v1 sigue viva con su fecha de retiro, como vio el capítulo 14 y detalla el capítulo 23.

> **Laboratorio interactivo: Detector de cambios que rompen: modifica el contrato y mira qué clientes se caen**
>
> Ocho cambios posibles al contrato de pedidos (agregar un campo, renombrar el total, volver obligatorio el motivo de la cancelación, un estado de pago nuevo, quitar una operación, cambiar el tipo del monto, agregar una operación y volver obligatorio un parámetro) y tres clientes en producción: la app móvil instalada, la web de la tienda y el servicio de envíos de la bodega. Marca uno o varios cambios y mira la clasificación de cada uno, qué cliente se cae y por qué, y qué versión debería llevar el contrato. Las clasificaciones son las mismas que imprime `cambios.py --demo`.
>
> Marca uno o varios cambios al contrato de la API de pedidos y mira qué clientes, que ya están en producción, se caen.
>
> Se usa en la página: https://aaramirez.github.io/backend/15-openapi.html#15-lab-2

### Práctica (en la terminal): Corre las pruebas de contrato, rómpelas y clasifica los cambios

Vas a correr las pruebas de contrato del capítulo, la que falla a propósito y el detector de cambios. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m pytest cap15_openapi
python -m pytest cap15_openapi/rojo_contrato.py
python -m cap15_openapi.cambios --demo
```

1. Cuenta cuántas pruebas pasan en el primer comando y cuál se salta, si no instalaste FastAPI en la práctica anterior.
2. En el segundo, lee los problemas que encontró el contrato.
3. En el tercero, busca los dos cambios que no rompen nada y el que pide cuidado.
4. Abre `cap15_openapi/test_contrato.py` y busca la lista `CASOS`: cada línea es una petición con el código que debe responder.

**Qué observar:** con FastAPI instalado, el primer comando termina con `10 passed`; sin él, con `9 passed, 1 skipped`. El segundo falla a propósito con `1 failed`: la API respondió `200`, y el contrato encontró tres problemas, empezando por `data.lineas[0].precioUnitario: se esperaba object y llegó float`. El detector imprime `COMPATIBLE` para la propiedad opcional `notas` y para la operación nueva `GET /clientes/{clienteId}/pedidos`, `CUIDADO` para el estado de pago `pendiente` (en las tres operaciones que devuelven un pago) y `ROMPE` para los otros cinco: renombrar `total` aparece una vez por cada operación que devuelve un pedido, porque todas comparten el esquema.

> **Un caso real.** Varias de las APIs públicas más usadas publican su contrato OpenAPI como un producto más. Stripe mantiene en GitHub el repositorio de su especificación OpenAPI, actualizado con cada versión de su API, y recomienda usar esos archivos para generar bibliotecas cliente. GitHub publica también la descripción OpenAPI de su API REST en un repositorio propio, para que cualquiera genere clientes, pruebe o construya herramientas. La consecuencia para un equipo como el de Diego es la misma a menor escala: cuando el contrato es un archivo versionado, revisado y probado, el cliente de la app, la documentación y las pruebas salen del mismo lugar, y la pregunta «¿qué campos trae un pago?» se responde abriendo un archivo en lugar de buscar en el código.

## Lo que te llevas

**El contrato como única fuente de verdad entre equipos.** El problema era que la promesa entre la API de pedidos y quienes la usan vivía en el código de Diego y en sus correos, y se rompía sin que nadie lo notara. OpenAPI la escribe en un archivo que leen las personas y las máquinas: rutas y operaciones, esquemas en JSON Schema y componentes reutilizables con referencias, de modo que el sobre y los errores de los lineamientos se escriben una vez para las siete operaciones. Escrito primero, el contrato coordina a los equipos desde el primer día; generado desde el código, describe con exactitud lo que el código hace, también lo que nadie decidió. Del mismo archivo salen la documentación navegable, los clientes generados que no se editan a mano, la validación en el borde de lo que entra y de lo que sale, las pruebas de contrato y la revisión automática de los cambios que rompen, que no están prohibidos pero obligan a una versión mayor. El capítulo siguiente usa una línea de ese contrato, la cabecera `Idempotency-Key`, para que un pago reenviado no se cobre dos veces.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre contrato primero y código primero, y cuándo conviene cada uno?**
  Respuesta: En contrato primero se escribe el documento OpenAPI antes del código y el servidor lo cumple; en código primero el documento se genera desde el código. Contrato primero conviene cuando varios equipos dependen de la API o es pública; código primero, para un servicio interno de un solo equipo.
- **¿Por qué FastAPI documenta un 422 con `HTTPValidationError` y no el 404 de un pedido inexistente?**
  Respuesta: Porque documenta lo que ve en el código: sus propios errores de validación, con su propia forma, y no los errores que la función lanza por dentro. Para que el contrato generado siga los lineamientos hay que declararlo en el código.
- **¿A dónde apunta una referencia como `#/components/schemas/Error`?**
  Respuesta: Es un puntero JSON: `#` es la raíz del documento, y cada `/` baja un nivel. Apunta al esquema `Error` dentro de `schemas`, dentro de `components`.
- **¿Por qué el contrato tiene `RespuestaPedido` y `RespuestaPago` en lugar de un solo sobre genérico?**
  Respuesta: Porque OpenAPI no tiene genéricos que entiendan todas las herramientas. Un esquema por forma de respuesta, con `data` apuntando a `Pedido` o a `Pago`, es más largo pero lo lee cualquier generador.
- **¿Qué protege validar la petición y qué protege validar la respuesta?**
  Respuesta: Validar la petición protege a la API: rechaza en el borde lo que no cumple el contrato. Validar la respuesta protege a los clientes: detecta cuando el servidor devuelve algo distinto de lo prometido.
- **Agregar el estado «pendiente» a los pagos, ¿rompe o no rompe?**
  Respuesta: En el contrato es compatible, porque en la respuesta se agrega un valor. Pero rompe al cliente que hizo un `switch` sobre los estados conocidos sin caso por defecto; por eso se marca «cuidado».

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **AsyncAPI** y qué describe que OpenAPI no puede, como los mensajes de una cola o de un webhook?
   Pista: busca «AsyncAPI vs OpenAPI».
2. ¿Qué proponen las especificaciones **Arazzo** y **Overlay** de la OpenAPI Initiative?
   Pista: busca «OpenAPI Arazzo workflows» y «OpenAPI Overlay specification».
3. ¿Qué son las **pruebas basadas en propiedades** (*property-based testing*) y cómo las usa Schemathesis junto con la biblioteca Hypothesis?
   Pista: busca «Schemathesis Hypothesis property-based».
4. ¿Cómo se escribe un esquema «genérico» con `$dynamicRef` en JSON Schema 2020-12, y qué generadores lo soportan?
   Pista: busca «JSON Schema dynamicRef generics OpenAPI 3.1».
5. ¿Qué es el **versionado semántico** (*semantic versioning*) y cómo se aplica a la versión de un contrato y no solo a una biblioteca?
   Pista: busca «semver.org API versioning».

## Para saber más

### Para saber más

- [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · el texto oficial de la versión que usa el contrato de pedidos, en inglés
- [Learn OpenAPI](https://learn.openapis.org/) · la guía introductoria de la OpenAPI Initiative, con ejemplos de cada parte del documento, en inglés
- [Swagger Editor](https://editor.swagger.io/) · editor en el navegador, gratuito y sin registro, con vista previa de la documentación
- [Consumer-Driven Contracts: A Service Evolution Pattern](https://martinfowler.com/articles/consumerDrivenContracts.html) · el artículo de Ian Robinson (2006) sobre los contratos dirigidos por el consumidor, en inglés
- [oasdiff](https://github.com/oasdiff/oasdiff) · la herramienta de código abierto que compara dos versiones de un contrato y lista los cambios que rompen, en inglés
