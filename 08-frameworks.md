---
titulo: "Lenguajes y frameworks del servidor"
curso: "Backend y APIs"
posicion: "Capítulo 08 de 25"
url: https://aaramirez.github.io/backend/08-frameworks.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lenguajes y frameworks del servidor

*El servicio de pedidos de Diego Paz se podría haber escrito en Java, en C#, en Go o en PHP, y por fuera nadie notaría la diferencia. Este capítulo recorre los ecosistemas del servidor con un mismo endpoint, GET /api/v1/pedidos/{pedidoId}, escrito en una veintena de frameworks: Spring Boot y Quarkus en la JVM, Ktor en Kotlin, ASP.NET Core en el CLR, Express, Fastify, NestJS y Hono en JavaScript, Django, Flask y FastAPI en Python, Laravel, Symfony y Rails, y Go, Rust y Elixir. En cada parada, lo justo del lenguaje para leer el código. Al final, cómo se elige, con cifras de rendimiento medidas en esta máquina y la advertencia de por qué casi nunca deciden solas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/08-frameworks.html.

## Java en la JVM: Spring Boot y Quarkus

Hasta aquí, Diego Paz escribió el servicio de pedidos de Tienda Ejemplo en Python con la biblioteca estándar, para que se viera cada pieza. En un equipo real casi nadie escribe un servidor así: usa un **framework** (*marco de trabajo*), un conjunto de bibliotecas que ya resuelve las partes repetidas y le deja al programador solo lo propio del negocio. Este capítulo es un recorrido por los más usados, con la misma ruta en todos: `GET /api/v1/pedidos/{pedidoId}`, que devuelve el pedido 59521 de Renata Ortiz dentro de `{"data": …}` o un 404 con el sobre de error del curso.

> **Imagínalo así.** Piensa en las cocinas de distintos restaurantes. Una tiene fogones a gas, otra de inducción, otra un horno de leña; los cocineros se llaman chef, jefe de partida o cocinero de línea. Pero en todas hay un lugar donde entra la comanda, alguien que la reparte, una estación que cocina y un pase por donde sale el plato. Quien sabe trabajar en una cocina reconoce las otras en una mañana. Los frameworks son eso: cocinas distintas con el mismo recorrido.

El recorrido que se repite es el que armó el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html): un servidor HTTP que acepta conexiones, un **enrutador** (*router*) que elige el código según el método y la ruta, una cadena de middlewares, el **controlador** (*controller*) o manejador que atiende la petición, y los servicios que recibe por inyección. Cambian los nombres y la sintaxis; el esqueleto no.

*Diagrama: **El esqueleto que se repite en todos los frameworks.** Seis estaciones de izquierda a derecha, unidas por flechas: ① el servidor HTTP acepta la conexión y lee la petición; ② el enrutador elige el manejador por método y ruta; ③ la cadena de middlewares (traza, registro, errores, autenticación); ④ el controlador o manejador convierte los parámetros y llama al caso de uso; ⑤ los servicios, que llegan por inyección; ⑥ la respuesta vuelve por la cadena. Debajo de cada estación, en letra chica, cómo se llama en varios ecosistemas: el servidor es Tomcat o Netty en Java, Kestrel en .NET, el módulo http en Node, Uvicorn o Gunicorn en Python, PHP-FPM, Puma en Ruby; el middleware es filtro en Spring, plug en Phoenix y capa en Axum.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-1))

**Java** compila a **bytecode** (*código de bytes*), un código intermedio que no entiende el procesador sino la **JVM** (*Java Virtual Machine*, máquina virtual de Java). La JVM lo interpreta al principio y, cuando detecta qué partes se ejecutan mucho, las compila a código de máquina mientras el programa corre: es la compilación **JIT** (*just-in-time*, justo a tiempo). Por eso un servicio Java arranca en segundos y llega a su mejor velocidad después de unos minutos de tráfico, el «calentamiento». La JVM también administra la memoria con un **recolector de basura** (*garbage collector*), y desde Java 21 (2023) tiene hilos virtuales, que el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html) explica.

**Spring** nació en 2004 como un contenedor de inyección de dependencias para no depender de los servidores de aplicaciones pesados de la época. **Spring Boot**, de 2014, le agregó configuración automática: con una dependencia y una clase `main`, el programa arranca con un Tomcat incluido. Su forma de trabajar son las **anotaciones** (*annotations*), etiquetas con `@` que el framework lee para decidir qué hacer con cada clase y cada método:

```
@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidosController {
    private final RepositorioPedidos repositorio;

    public PedidosController(RepositorioPedidos repositorio) {   // inyección
        this.repositorio = repositorio;
    }

    @GetMapping("/{pedidoId}")
    public ResponseEntity<?> obtener(@PathVariable long pedidoId) {
        return repositorio.buscar(pedidoId)
            .<ResponseEntity<?>>map(p -> ResponseEntity.ok(Map.of("data", p)))
            .orElseGet(() -> ResponseEntity.status(404).body(
                Sobre.error("pedido-no-encontrado", "No existe el pedido " + pedidoId)));
    }
}
```

`@RestController` marca la clase como controlador, `@GetMapping` es la ruta y `@PathVariable` saca el número de la URL. El repositorio llega por el constructor: Spring lo encuentra entre sus *beans* y lo inyecta. Spring es probablemente el framework de servidor más usado en empresas grandes, con un ecosistema que cubre datos, seguridad, mensajería y lotes.

**Quarkus**, que Red Hat publicó en 2019, apunta a otro problema: los contenedores y las funciones en la nube, donde un servicio que tarda segundos en arrancar y ocupa cientos de megas cuesta dinero. Usa los estándares Jakarta REST y CDI, con anotaciones muy parecidas (`@Path`, `@GET`, `@Inject`), hace en la compilación mucho de lo que Spring hace al arrancar, y puede compilar el servicio a un **binario nativo** con GraalVM, que arranca en milisegundos. El laboratorio de la parada de Go, Rust y Elixir trae los dos fragmentos completos para compararlos.

## Kotlin: Ktor

**Kotlin**, el lenguaje que JetBrains presentó en 2011, también compila para la JVM y puede usar cualquier biblioteca de Java. Es más conciso (sin punto y coma, con tipos que se deducen, sin `null` sorpresa: un `Pedido?` avisa que puede faltar) y es el lenguaje preferido para Android, como cuenta [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html). En el servidor se puede usar con Spring Boot, que lo soporta de primera, o con **Ktor**, el framework de JetBrains cuya versión 1.0 salió en 2018.

Ktor no usa anotaciones: las rutas son llamadas a funciones dentro de un bloque `routing { }`, y el manejador es una **lambda** (una función sin nombre escrita en el lugar):

```
routing {
    get("/api/v1/pedidos/{pedidoId}") {
        val id = call.parameters["pedidoId"]?.toLongOrNull()
        val pedido = id?.let { repositorio.buscar(it) }
        if (pedido == null) {
            call.respond(HttpStatusCode.NotFound,
                Sobre.error("pedido-no-encontrado", "No existe el pedido $id"))
        } else {
            call.respond(mapOf("data" to pedido))
        }
    }
}
```

Lo distintivo está debajo: Ktor se apoya en las **corrutinas** (*coroutines*) de Kotlin, funciones que se suspenden mientras esperan (la base de datos, otro servicio) y liberan el hilo para otra petición. Es el modelo de `async` y `await` del [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html), pero el código se lee como si fuera secuencial. Los middlewares se llaman **plugins** (`install(CallLogging)`), y la inyección se hace a mano o con una biblioteca como Koin. Ktor es pequeño y explícito: se arma lo que se necesita y nada más.

## C# en el CLR: ASP.NET Core

**C#** es el lenguaje principal de **.NET**, la plataforma de Microsoft. Funciona como Java: compila a un código intermedio que ejecuta el **CLR** (*Common Language Runtime*, entorno común de ejecución), con compilación JIT y recolector de basura. Desde 2016 es de código abierto y corre en Windows, Linux y macOS. C# trajo `async` y `await` en 2012, años antes que JavaScript y Python, y su versión del patrón está en casi todas las bibliotecas.

**ASP.NET Core** salió en 2016 como una reescritura completa del ASP.NET de siempre. Trae su propio servidor HTTP, **Kestrel**, y desde .NET 6 (2021) permite escribir un servicio entero en un archivo con las **minimal APIs**:

```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IRepositorioPedidos, RepositorioPedidos>();
var app = builder.Build();

app.MapGet("/api/v1/pedidos/{pedidoId:long}", (long pedidoId, IRepositorioPedidos repositorio) =>
    repositorio.Buscar(pedidoId) is { } pedido
        ? Results.Ok(new { data = pedido })
        : Results.NotFound(Sobre.Error("pedido-no-encontrado", $"No existe el pedido {pedidoId}")));

app.Run();
```

Se leen las tres piezas del capítulo 7 en ocho líneas. `builder.Services` es la raíz de composición, con los ciclos de vida explícitos (`AddSingleton`, `AddScoped`, `AddTransient`). `MapGet` es la ruta, con una restricción de tipo en el patrón (`{pedidoId:long}`). Y la lambda recibe el número de la URL y el repositorio del contenedor, sin que nadie le diga de dónde sale cada uno. Para servicios grandes, ASP.NET Core sigue ofreciendo controladores en clases (`[ApiController]`), y la cadena de middlewares se arma con `app.Use(…)`. Es una de las plataformas con mejor rendimiento en las comparaciones públicas, y su documentación oficial es de las más completas del ecosistema.

## JavaScript y TypeScript: Express, Fastify, NestJS y Hono

**Node.js** ejecuta JavaScript fuera del navegador con el motor V8 de Chrome y un solo hilo con un **bucle de eventos** (*event loop*): mientras una petición espera la base de datos, el mismo hilo atiende otras. El bucle por dentro está en [JavaScript](https://aaramirez.github.io/javascript/temario.html), y qué pasa cuando se bloquea, en el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html). Para el servidor importa una consecuencia: Node rinde muy bien con muchas esperas cortas y muy mal si un manejador calcula mucho sin soltar el hilo.

**Express**, de 2010, es el framework mínimo por excelencia y la base de muchos otros. Una ruta es una función con `req` y `res`; un middleware, una función con `next`:

```
app.get('/api/v1/pedidos/:pedidoId', (req, res) => {
  const pedido = repositorio.buscar(Number(req.params.pedidoId));
  if (!pedido) {
    return res.status(404).json(
      sobreDeError('pedido-no-encontrado', `No existe el pedido ${req.params.pedidoId}`));
  }
  res.json({ data: pedido });
});
```

Su versión 5, publicada en 2024 después de años de espera, por fin atrapa los errores de los manejadores `async`. Express no trae validación, ni inyección, ni estructura: cada equipo elige. Los otros tres son respuestas a esa libertad.

- **Fastify** (2016) mantiene la forma de Express y agrega esquemas JSON por ruta: validan la entrada y permiten serializar la respuesta mucho más rápido. Sus middlewares se llaman *hooks* (`onRequest`, `preHandler`).
- **NestJS** (2017) va al otro extremo: clases con decoradores e inyección por constructor, copiados de Angular. Un `@Controller('api/v1/pedidos')` con un método `@Get(':pedidoId')` se lee casi igual que Spring. Por debajo corre sobre Express o Fastify. Cómo llegó esa forma desde Angular está en [TypeScript, cap. 11](https://aaramirez.github.io/typescript/11-backend.html).
- **Hono** (2021) se construye sobre `Request` y `Response`, las clases estándar de la web, así que el mismo código corre en Node, Deno, Bun y en funciones que se ejecutan en el borde de la red (*edge*), como Cloudflare Workers.

Con **TypeScript**, los cuatro ganan tipos: el parámetro de la ruta, el cuerpo y la respuesta se revisan al compilar. Los tipos generados desde un contrato OpenAPI y tRPC están en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html).

## Python: Django, Flask y FastAPI

**CPython**, el intérprete de Python que casi todos usan, ejecuta el código sin compilarlo a código de máquina, y su **candado global del intérprete** (*global interpreter lock*, GIL) deja que un solo hilo ejecute Python a la vez dentro de un proceso. Para atender muchas peticiones, los servidores de Python corren varios procesos o usan `async`. Entre el servidor y el framework hay un contrato: **WSGI** (*Web Server Gateway Interface*, PEP 333 de 2003 y PEP 3333 de 2010), síncrono, y su sucesor **ASGI** (*Asynchronous Server Gateway Interface*), que agrega `async` y WebSockets.

*Diagrama: **Del servidor al framework en Python.** Dos columnas. A la izquierda, WSGI: abajo, un servidor como Gunicorn o mod_wsgi, que llama a la aplicación una vez por petición y espera que termine; encima, Django y Flask; arriba, la ruta. A la derecha, ASGI: abajo, Uvicorn o Hypercorn, con un bucle de eventos; encima, Starlette; encima, FastAPI, que agrega validación con Pydantic, inyección con `Depends` y OpenAPI; arriba, la ruta. Una flecha marca que Django también habla ASGI desde la versión 3.0. A la derecha, una nota: el analizador de HTTP de Uvicorn puede ser `h11`, escrito en Python, o `httptools`, escrito en C; en las mediciones de este capítulo esa sola diferencia cuadruplicó las peticiones por segundo de una ruta mínima.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-2))

**Django** (2005) es el de «pilas incluidas»: trae ORM, migraciones, autenticación, formularios y un panel de administración que se genera solo a partir de los modelos. La ruta va en `urls.py` y la **vista** (así llama Django al controlador) en `views.py`. **Flask** (2010) es lo contrario, un **micro framework**: rutas con decoradores y poco más; el ORM y la validación se eligen aparte. **FastAPI** (diciembre de 2018) se construye sobre Starlette y Pydantic, y convierte las anotaciones de tipo de Python en validación, documentación OpenAPI e inyección:

```
@app.get("/api/v1/pedidos/{pedidoId}")
async def obtener_pedido(pedidoId: int, request: Request,
                         repo: Annotated[RepositorioEnMemoria, Depends(repositorio)]):
    pedido = repo.buscar(pedidoId)
    if pedido is None:
        cuerpo = sobre_de_error("pedido-no-encontrado", f"No existe el pedido {pedidoId}.",
                                request.state.trace_id)
        return JSONResponse(cuerpo, status_code=404)
    return {"data": pedido}
```

`pedidoId: int` hace que FastAPI rechace `/api/v1/pedidos/abc` antes de llamar a la función. Por defecto lo rechaza con su propio formato (`{"detail": [...]}`), que no es el sobre del curso; el proyecto agrega un `exception_handler` para responder con `entrada-invalida`. Es el tipo de detalle que separa usar un framework de adaptarlo a los lineamientos del equipo. El proyecto trae la misma ruta dos veces: en FastAPI y con la biblioteca estándar, sin framework.

### Práctica (en la terminal): La misma ruta con y sin framework

Vas a instalar FastAPI y Uvicorn solo para este capítulo, levantar las dos versiones en puertos distintos y comparar lo que responden. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la instalación está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html)). En una primera terminal, desde la carpeta `pedidos-ejemplo`:

```
pip install -r cap08_frameworks/requisitos.txt
python -m cap08_frameworks.servidor_stdlib
```

En una segunda terminal, con el entorno activado y desde la misma carpeta:

```
# Windows (PowerShell)
$env:PUERTO = "8001"
python -m cap08_frameworks.app_fastapi

# macOS y Linux
PUERTO=8001 python -m cap08_frameworks.app_fastapi
```

En una tercera terminal:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i http://127.0.0.1:8001/api/v1/pedidos/59521
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/abc
curl.exe -i http://127.0.0.1:8001/api/v1/pedidos/abc

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i http://127.0.0.1:8001/api/v1/pedidos/59521
curl -i http://127.0.0.1:8000/api/v1/pedidos/abc
curl -i http://127.0.0.1:8001/api/v1/pedidos/abc
```

1. Compara las dos primeras respuestas: el cuerpo, `Content-Length`, `Content-Type` y las cabeceras de traza.
2. Compara las dos últimas: el código de estado y el `codigo` del error.
3. Abre en el navegador `http://127.0.0.1:8001/docs` y prueba la ruta desde ahí.
4. Detén los dos servidores con Ctrl+C.

**Qué observar:** el pedido es el mismo, con el total `173.70`, pero FastAPI lo manda sin espacios (`Content-Length: 450` contra `494`), con `content-type: application/json` sin `charset` y con las cabeceras en minúsculas (`x-trace-id`), que en HTTP da igual. Con `abc`, la versión sin framework responde `404 ruta-no-encontrada`, porque su expresión regular no la reconoce, y FastAPI responde `422 entrada-invalida` con el detalle `path.pedidoId`: entendió que la ruta existe y que el parámetro no es un entero. La página `/docs` la generó FastAPI con OpenAPI a partir de los tipos, sin escribir una línea; el contrato primero con OpenAPI es el tema del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html).

## PHP: Laravel y Symfony; Ruby: Rails

**PHP** nació en 1995 para incrustar código en páginas HTML y sigue moviendo una parte enorme de la web. Su modelo de ejecución es distinto de todos los anteriores: **no comparte nada** (*shared nothing*) entre peticiones. Cada petición arranca el programa desde cero, lo ejecuta y lo descarta; un administrador de procesos como **PHP-FPM** (*FastCGI Process Manager*) mantiene un grupo de procesos listos. Es un modelo simple y robusto (una petición que falla no contamina a las demás), con el costo de rearmar todo en cada petición, que PHP compensa con cachés de código compilado y, desde PHP 8 (2020), un compilador JIT.

**Symfony** (2005) es un conjunto de componentes sueltos (enrutador, contenedor de inyección, HTTP) que también funcionan como framework completo, con rutas declaradas como atributos sobre el método. **Laravel** (2011) se apoya en varios de esos componentes y agrega convenciones fuertes, un ORM propio (Eloquent, del estilo Active Record del [capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html)) y un contenedor de servicios que inyecta por el tipo del parámetro:

```
class PedidosController extends Controller
{
    public function __construct(private RepositorioPedidos $repositorio) {}

    public function show(int $pedidoId): JsonResponse
    {
        $pedido = $this->repositorio->buscar($pedidoId);
        if ($pedido === null) {
            return response()->json(
                Sobre::error('pedido-no-encontrado', "No existe el pedido {$pedidoId}"), 404);
        }
        return response()->json(['data' => $pedido]);
    }
}
```

**Ruby on Rails** (2004) es el que popularizó la **convención sobre configuración** (*convention over configuration*): si el controlador se llama `PedidosController` y la ruta dice `resources :pedidos`, Rails los une sin que nadie lo escriba. La historia de cómo Rails cambió la forma de hacer aplicaciones web está en [Aplicaciones web, cap. 3](https://aaramirez.github.io/aplicaciones-web/03-soluciones-del-servidor.html). Ruby corre sobre **Rack**, el contrato entre servidores y aplicaciones del que vienen los middlewares del capítulo anterior, y en Rails casi no se usa inyección de dependencias: las clases se nombran directamente y el modelo es Active Record. A cambio, un equipo pequeño construye mucho en poco tiempo, que es justo lo que Rails promete.

## Go (net/http, Gin, Echo), Rust (Axum) y Elixir (Phoenix)

Los tres lenguajes de esta parada tienen modelos de concurrencia propios, y el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html) los explica a fondo.

**Go** compila a un **binario nativo** (un solo archivo ejecutable, sin máquina virtual ni intérprete) que arranca en milisegundos. Sus **goroutines** son hilos livianos que el propio Go reparte entre los núcleos, así que un servidor atiende cada petición en su goroutine sin pensar en `async`. Lo notable para el backend es la biblioteca estándar: `net/http` alcanza para un servicio en producción, y desde Go 1.22 (febrero de 2024) su enrutador entiende el método y los comodines, que antes exigían un framework:

```
mux := http.NewServeMux()
mux.HandleFunc("GET /api/v1/pedidos/{pedidoId}", func(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.Atoi(r.PathValue("pedidoId"))
	pedido, ok := repo.Buscar(id)
	if err != nil || !ok {
		w.WriteHeader(http.StatusNotFound)
		json.NewEncoder(w).Encode(sobreDeError("pedido-no-encontrado", "No existe el pedido"))
		return
	}
	json.NewEncoder(w).Encode(map[string]any{"data": pedido})
})
```

**Gin** (2014) y **Echo** (2015) agregan un contexto con atajos (`c.JSON`, `c.Param`), grupos de rutas y middlewares listos. En Go, la inyección se hace a mano, con un `struct` que guarda las dependencias: la cultura del lenguaje desconfía de la magia. El lenguaje se aprende en [Go](https://aaramirez.github.io/go/temario.html).

**Rust** también compila a binario nativo, sin recolector de basura: el compilador decide cuándo liberar cada dato gracias a su sistema de **propiedad** (*ownership*), y rechaza en la compilación los accesos que en otros lenguajes serían errores en producción. **Axum** (2021), del equipo de Tokio, el entorno asíncrono más usado en Rust, escribe el manejador como una función `async` cuyos parámetros son **extractores**: `Path(pedido_id): Path<u64>` saca el número de la URL y `State(repo)` el estado compartido, y si el tipo no coincide, el programa no compila. Los middlewares son capas de la biblioteca Tower. El lenguaje está en [Rust](https://aaramirez.github.io/rust/temario.html).

**Elixir**, que José Valim creó en 2012, corre en la **BEAM**, la máquina virtual de Erlang, pensada en los años ochenta para centrales telefónicas que no podían caerse. Cada petición es un **proceso** liviano de la BEAM (no del sistema operativo), aislado de los demás, y si uno falla, un supervisor lo reinicia. **Phoenix** (1.0 en 2015) arma la petición como una tubería de **plugs**, funciones que reciben la conexión (`conn`) y devuelven otra, y su LiveView mantiene la interfaz del navegador actualizada desde el servidor por una conexión abierta.

El laboratorio pone los veintiún fragmentos lado a lado.

> **Laboratorio interactivo: Comparador: `GET /pedidos/{id}` en cada framework, con líneas de código y rendimiento**
>
> Elige un framework y lee su versión de la ruta, con el lenguaje, dónde corre y desde cuándo existe. A la derecha, las líneas de cada fragmento, ordenadas, y las peticiones por segundo de los cinco que se midieron en esta máquina. Compara Python sin framework con FastAPI, y Node sin framework con Express: ¿cuánto cuesta lo que agrega el framework?
>
> El mismo `GET /api/v1/pedidos/{pedidoId}`, con el 404 en el sobre del curso. Los fragmentos son para leer: suponen un repositorio y un ayudante `sobre de error` ya escritos. Las líneas se cuentan sin las vacías ni los comentarios.
>
> Medido el 2 de diciembre de 2026 en una laptop con Windows 11 y 12 núcleos lógicos, con `cap08_frameworks/carga.py` (4 clientes, 10 s, mediana de 3 corridas después de calentar). El medidor en Python pone un techo cerca de 10.000: Go, Node y Express lo tocan. Los demás frameworks no se midieron aquí.
>
> Se usa en la página: https://aaramirez.github.io/backend/08-frameworks.html#08-lab-1

## Cómo elegir: equipo, ecosistema, rendimiento y lo que ya opera la empresa

Con veinte opciones, la pregunta obvia es cuál es la mejor. La respuesta honesta es que casi nunca es una pregunta técnica, y que el rendimiento, el criterio que más se discute, es el que menos decide.

> **Imagínalo así.** Elegir un framework se parece a elegir el idioma de trabajo de una oficina nueva. Que uno sea más preciso o más rápido de escribir importa poco si nadie en el equipo lo habla, si los proveedores no lo entienden o si la oficina de al lado ya trabaja en otro y hay que coordinarse todos los días.

Primero, las cifras, con todas sus advertencias. Diego midió la ruta del pedido 59521 en esta máquina, una laptop con Windows 11 y 12 núcleos lógicos, el 2 de diciembre de 2026, con el medidor del proyecto (`cap08_frameworks/carga.py`): 4 clientes durante 10 segundos, después de calentar, y la mediana de tres corridas. Los cinco servidores devolvían el mismo JSON desde memoria, sin base de datos, para medir el framework y no SQLite.

*Diagrama: **Peticiones por segundo medidas en esta máquina.** Barras horizontales, de mayor a menor: Go net/http 9.590, Node sin framework 8.785, Express 5.1 8.217, Python sin framework (`http.server`) 4.491 y FastAPI con Uvicorn 983. Una línea punteada vertical cerca de 10.000 marca el techo del medidor: las tres primeras barras lo tocan, así que su diferencia real no se ve. Debajo, tres barras más claras para FastAPI con cambios: con el analizador `httptools`, unas 1.400; además con un middleware ASGI puro en lugar del decorador, unas 2.400; y una ruta mínima sin middleware (también con `httptools`), unas 4.200. Al pie: medido el 2 de diciembre de 2026 en una laptop con Windows 11 y 12 núcleos lógicos, mediana de tres corridas de 10 s con 4 clientes; la máquina compartía la CPU con otros procesos, así que las cifras varían de una corrida a otra.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-3))

Tres lecciones salen de ahí, y valen más que los números. La primera: **el medidor también se mide**. El cliente de carga está escrito en Python y corre en la misma máquina, así que no puede pedir más de unas 10.000 respuestas por segundo; Go, Node y Express llegaron a ese techo, y la herramienta ya no los distingue. Para eso existen medidores como wrk, oha o k6, y comparaciones públicas como las rondas de **TechEmpower**, que miden cientos de frameworks en máquinas dedicadas con pruebas de serializar JSON, una consulta, varias consultas y otras.

La segunda: **lo que se mide es la pila completa, no el framework**. FastAPI salió más lento que Python sin framework, al revés de lo que dice su fama. No es un error: en Windows, `pip install uvicorn` usa un analizador de HTTP escrito en Python (`h11`); con `httptools`, escrito en C, la misma aplicación subió de unas 980 a unas 1.400 peticiones por segundo. El middleware de traza escrito con `@app.middleware("http")` también costaba: reescrito como middleware ASGI puro, llegó a unas 2.400. Y FastAPI valida cada parámetro y serializa con Pydantic, trabajo que `http.server` no hace. La fama de FastAPI viene de otro escenario: muchas peticiones que esperan a la base de datos o a otros servicios, donde `async` deja atender a otras mientras tanto. Esta prueba no espera nada.

La tercera: **en un servicio real, el framework rara vez es el cuello de botella**. La ruta del capítulo 7 hace una consulta a SQLite en cada petición; en producción serían una o varias consultas a una base en otra máquina, a uno o dos milisegundos cada una. Frente a eso, la diferencia entre 1.000 y 9.000 peticiones por segundo en una ruta vacía se diluye. Antes de cambiar de framework por rendimiento, conviene medir dónde se va el tiempo de verdad: casi siempre está en las consultas ([capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html)) y en las llamadas a otros servicios.

### Práctica (en la terminal): Mide tú mismo las dos versiones de la ruta

Vas a medir con el medidor del proyecto las dos versiones de la práctica anterior. Necesitas los dos servidores corriendo, el de la biblioteca estándar en el puerto 8000 y el de FastAPI en el 8001. En otra terminal, con el entorno activado y desde la carpeta `pedidos-ejemplo`:

```
python -m cap08_frameworks.carga http://127.0.0.1:8000/api/v1/pedidos/59521 --segundos 10 --clientes 4
python -m cap08_frameworks.carga http://127.0.0.1:8001/api/v1/pedidos/59521 --segundos 10 --clientes 4
python -m cap08_frameworks.carga http://127.0.0.1:8001/api/v1/pedidos/59521 --segundos 10 --clientes 1
```

1. Corre cada comando dos veces y anota las peticiones por segundo y la latencia mediana.
2. Compara la primera línea con la segunda: misma ruta, mismo JSON, mismo medidor.
3. Compara la segunda con la tercera: el mismo servidor con un solo cliente.

**Qué observar:** las cifras dependen de tu máquina y de lo que esté corriendo en ella, y cambian de una corrida a otra; no las compares con las de otra computadora. Lo que sí debería repetirse es el orden: en Windows con la instalación del proyecto, la biblioteca estándar suele responder más peticiones por segundo que FastAPI, por las razones de esta sección. Con un solo cliente, las peticiones por segundo de FastAPI bajan poco o nada, pero la latencia mediana cae mucho: con cuatro clientes, las peticiones hacen fila dentro del servidor. Si en macOS o Linux instalaste `uvicorn[standard]`, que trae `httptools`, la distancia se achica.

Con las cifras en su lugar, los criterios que de verdad deciden son estos, más o menos en este orden:

*Diagrama: **Qué pesa al elegir un framework.** Una tabla con cinco criterios en filas y una barra de peso para cada uno, de mayor a menor. El equipo: qué lenguaje saben y a quién se puede contratar. Lo que ya opera la empresa: cómo despliega, monitorea y asegura sus servicios, y qué bibliotecas internas existen. El ecosistema: bibliotecas para la base de datos, la mensajería, la autenticación y los pagos, documentación y comunidad. El tipo de carga: muchas esperas cortas, cálculo pesado, conexiones abiertas o funciones que arrancan en frío. El rendimiento bruto del framework, al final, con la nota «importa en pocos servicios, y se mide con la carga real».* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-4))

- **El equipo.** Un framework que nadie conoce cuesta meses de aprendizaje y errores de principiante en producción. El mejor framework para Tienda Ejemplo es, casi siempre, el que su equipo ya domina.
- **Lo que ya opera la empresa.** Cada servicio nuevo tiene que desplegarse, monitorearse, recibir parches de seguridad y conectarse con la autenticación central. Si la empresa ya sabe hacer todo eso con Java, un servicio en Elixir es un servicio que nadie más sabe operar a las tres de la mañana. Cómo se despliega y se observa está en [DevOps](https://aaramirez.github.io/devops/temario.html).
- **El ecosistema.** ¿Hay un cliente maduro para la base que se usa, para la cola de mensajes, para el proveedor de identidad? ¿La documentación está al día? ¿Se publican parches de seguridad?
- **El tipo de carga.** Muchas conexiones abiertas a la vez favorecen a Phoenix o a Node; el cálculo pesado, a Go, Rust, Java o C#; las funciones que arrancan en frío en la nube castigan a la JVM tradicional y favorecen a Go, Rust o Quarkus nativo.
- **El rendimiento**, medido con la carga real y no con una ruta vacía.

El segundo laboratorio muestra por qué cambiar de framework es menos dramático de lo que parece: las piezas son las mismas.

> **Laboratorio interactivo: Las mismas piezas con otro nombre: controlador, ruta, middleware e inyección en cada framework**
>
> Elige una pieza (la ruta, el controlador, el middleware o la inyección) y mira cómo se llama y cómo se escribe en cada uno de los diecinueve frameworks. Con la lista de abajo puedes resaltar uno y leer sus cuatro piezas juntas. Mira con atención la fila de la inyección: es la que más cambia.
>
> Se usa en la página: https://aaramirez.github.io/backend/08-frameworks.html#08-lab-2

> **Un caso real.** Muchas empresas grandes cuentan en público cómo combinan lenguajes en lugar de elegir uno solo, y casi siempre por las razones de esta sección. En los blogs técnicos de empresas de comercio electrónico y de pagos se repite el mismo patrón: un monolito en Rails, Django o PHP que sigue vivo y produce dinero, servicios nuevos en Java, Kotlin o Go donde la carga lo justifica, y un conjunto acotado de lenguajes «aprobados» para que operación, seguridad y las bibliotecas internas no se multipliquen. Shopify, por ejemplo, sigue construyendo sobre Rails y publica herramientas para mantener ordenado un monolito de ese tamaño; Packwerk, que el capítulo 4 menciona, es una de ellas. La lección para un equipo como el de Diego es la misma: el framework es una decisión de años, y se toma con el equipo y la operación en mente, no con una tabla de rendimiento.

## Lo que te llevas

**Los frameworks cambian; el esqueleto se repite.** Spring Boot y Quarkus en la JVM, Ktor en Kotlin, ASP.NET Core en el CLR, Express, Fastify, NestJS y Hono en Node, Django, Flask y FastAPI en Python, Laravel, Symfony y Rails, Go con o sin Gin y Echo, Axum en Rust y Phoenix en la BEAM: en todos hay un servidor HTTP, un enrutador, una cadena de middlewares, un controlador y servicios que llegan por inyección o a mano. Lo que cambia es el entorno de ejecución que hay debajo (una máquina virtual con JIT, un intérprete con un solo hilo activo, un binario nativo, procesos livianos aislados) y, con él, cómo se atienden muchas peticiones a la vez. Las cifras de rendimiento medidas en esta máquina enseñan más por sus advertencias que por sus números: el medidor tiene techo, se mide la pila completa y no solo el framework, y en un servicio real el tiempo se va en la base de datos. Por eso la elección se hace con el equipo, con lo que la empresa ya sabe operar y con el ecosistema, y el rendimiento se mide al final, con la carga de verdad. En el capítulo siguiente, la parte donde se va ese tiempo: la persistencia.

## Pruébate

### Pruébate

- **¿Qué es la compilación JIT y por qué un servicio Java llega a su mejor velocidad después de unos minutos?**
  Respuesta: La JVM (y el CLR) interpretan el código intermedio al principio y compilan a código de máquina las partes que más se ejecutan mientras el programa corre. Hasta que detecta y compila esas partes, el servicio va más lento: es el calentamiento.
- **¿En qué se diferencia el modelo de PHP con PHP-FPM del de un servidor Node o Java?**
  Respuesta: PHP no comparte nada entre peticiones: cada una arranca el programa desde cero y lo descarta al terminar. Node y Java mantienen un proceso vivo que atiende muchas peticiones y comparte memoria entre ellas.
- **¿Por qué FastAPI respondió menos peticiones por segundo que Python sin framework en la medición del capítulo?**
  Respuesta: Porque se midió la pila completa: Uvicorn usaba un analizador de HTTP escrito en Python (`h11`), el middleware de decorador agregaba trabajo, y FastAPI valida y serializa cada respuesta. Con `httptools` y un middleware ASGI puro la cifra subió mucho. Además, la ruta no esperaba nada, que es donde `async` ayuda.
- **¿Por qué no se puede concluir de la medición que Go es más rápido que Express?**
  Respuesta: Porque los dos llegaron al techo del medidor, que corre en Python en la misma máquina y no puede pedir más de unas 10.000 respuestas por segundo. La herramienta no alcanza a distinguirlos.
- **¿Qué tienen en común un filtro de Spring, un hook de Fastify, un plug de Phoenix y una capa de Axum?**
  Respuesta: Son la misma pieza, el middleware: algo que envuelve al manejador y ve pasar la petición de ida y la respuesta de vuelta, con la posibilidad de cortar la cadena.
- **¿Qué criterio suele pesar más que el rendimiento al elegir un framework, y por qué?**
  Respuesta: El equipo y lo que la empresa ya opera: un framework que nadie conoce o que nadie sabe desplegar, monitorear y parchar cuesta mucho más que la diferencia de rendimiento, que en un servicio real se diluye frente al tiempo de la base de datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la compilación anticipada (*ahead-of-time*, AOT) de GraalVM y qué limitaciones tiene frente a la JVM con JIT, por ejemplo con la reflexión?
   Pista: busca «GraalVM native image reflection configuration».
2. ¿Qué cambia en Python con la versión sin GIL (*free-threaded*) que se viene probando desde Python 3.13, y qué significaría para los servidores WSGI?
   Pista: busca «PEP 703 free-threaded CPython».
3. ¿Qué son las funciones en el borde (*edge functions*) y por qué Hono y otros frameworks se construyen sobre `Request` y `Response` del estándar web?
   Pista: busca «WinterCG» o «WinterTC web-interoperable runtimes».
4. ¿Cómo hace la BEAM para que un proceso que entra en un bucle infinito no congele a los demás?
   Pista: busca «BEAM preemptive scheduling reductions».
5. ¿Qué mide cada prueba de las rondas de TechEmpower (*fortunes*, *plaintext*, *updates*) y por qué la de *fortunes* se considera la más parecida a una aplicación real?
   Pista: busca «TechEmpower test types fortunes».

## Para saber más

### Para saber más

- [TechEmpower Framework Benchmarks](https://www.techempower.com/benchmarks/) · las rondas públicas que comparan cientos de frameworks con las mismas pruebas, en inglés
- [Spring Boot](https://docs.spring.io/spring-boot/index.html) · la documentación oficial, con la configuración automática y los iniciadores, en inglés
- [Minimal APIs overview](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/overview) · la documentación de las minimal APIs de ASP.NET Core, en inglés
- [FastAPI](https://fastapi.tiangolo.com/es/) · la documentación oficial, con tutorial en español
- [Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements) · el artículo oficial sobre los métodos y comodines del enrutador de la biblioteca estándar, en inglés
