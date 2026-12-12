---
titulo: "Arquitecturas monolíticas"
curso: "Backend y APIs"
posicion: "Capítulo 04 de 25"
url: https://aaramirez.github.io/backend/04-monoliticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitecturas monolíticas

*Hasta aquí el servicio de pedidos de Tienda Ejemplo era un servidor que contestaba. Ahora tiene que crecer sin volverse un nudo: pedidos, pagos y catálogo en un mismo programa. Este capítulo sigue a Diego Paz mientras organiza ese programa de cuatro maneras, todas dentro de un solo despliegue: en capas, con MVC, como cliente-servidor de dos o de tres niveles y como monolito modular con fronteras que se revisan solas. Y cierra con la pregunta que más se discute: cuándo un monolito es justo lo que conviene.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/04-monoliticas.html.

## El monolito: una aplicación, un despliegue y una base de datos

En los capítulos 1 a 3, Diego Paz escribió un servidor que contesta `GET /pedidos`, aprendió a hablar HTTP como corresponde y eligió cómo atender a muchos clientes a la vez. El servicio de pedidos de Tienda Ejemplo ya responde. Pero la tienda no vive solo de consultar pedidos: hay que cobrarlos, saber qué productos existen y a qué precio, avisar a la clienta. Antes de escribir una línea más, Diego tiene que decidir dónde va cada cosa. Esa decisión es la arquitectura del servicio, y este capítulo y los dos siguientes recorren las opciones.

> **Imagínalo así.** Piensa en un restaurante de barrio con una sola cocina. Ahí se preparan las entradas, los platos fuertes y los postres; los cocineros se pasan los ingredientes de mano en mano, y si la sopa necesita más sal, el cocinero de al lado la alcanza en un segundo. Abrir y cerrar es una sola operación: se prende la cocina y funciona todo. El problema llega cuando el restaurante crece: si se descompone el horno, no sale nada, y si veinte cocineros comparten la misma mesa, se estorban.

Un **monolito** (*monolith*) es una aplicación que se construye, se despliega y corre como una sola unidad: un proceso (o varias copias idénticas del mismo), un paquete que se instala de una vez y, casi siempre, una sola base de datos. Todas las funciones del servicio viven en el mismo programa y se llaman entre sí como funciones, no por la red. En el proyecto del curso, el monolito de pedidos sirve la API JSON y una página HTML desde el mismo proceso, con una base SQLite en memoria que comparten todas sus partes.

*Diagrama: **El monolito de pedidos: un proceso, un despliegue, una base.** Un recuadro grande, el proceso de Python, contiene tres bloques de código: pedidos, pagos y catálogo, unidos por flechas cortas rotuladas «llamada de función». Arriba, la clienta en la web y en la app entra por una sola puerta, el puerto 8000. Abajo, un solo cilindro: la base de datos con las tablas `pedidos`, `lineas`, `pagos` y `productos`. A la derecha, una flecha de «desplegar» que lleva todo el recuadro de una vez a producción, y un rótulo: «cambiar una línea de pagos es volver a desplegar todo».* ([ver el diagrama](https://aaramirez.github.io/backend/04-monoliticas.html#04-diagrama-1))

La palabra suena mal, pero describe virtudes concretas:

- **Llamar es barato.** Pasar de pedidos a pagos es llamar una función: nanosegundos, sin red que se caiga ni respuesta que se pierda.
- **Una transacción alcanza.** Crear el pedido y descontar el inventario pueden ir en la misma transacción de la base: o se guardan las dos cosas o ninguna. En un sistema repartido, lograr lo mismo exige las sagas del capítulo 22.
- **Se despliega una cosa.** Una versión, un paquete, una configuración. Se prueba entero en la computadora del desarrollador.
- **Se depura en un lugar.** Un error deja una sola traza de la pila, de la ruta hasta la consulta.

Y tiene costos que aparecen con el tamaño. Todo se despliega junto, así que un cambio de una línea en pagos obliga a desplegar también pedidos y catálogo. Todo escala junto: si el catálogo recibe cien veces más visitas que los pagos, hay que copiar el programa entero. Un solo lenguaje y un solo framework para todo. Y, sobre todo, nada impide que cualquier parte del código llame a cualquier otra: con los años, sin disciplina, el monolito se vuelve lo que Brian Foote y Joseph Yoder bautizaron en 1997 como **gran bola de barro** (*big ball of mud*), un sistema sin estructura reconocible en el que cada cambio toca diez archivos que nadie se anima a mover.

La diferencia entre un monolito sano y una bola de barro no es el despliegue, que es el mismo, sino **cómo se organiza el código por dentro**. Hay cuatro maneras clásicas de hacerlo, y el resto del capítulo las recorre con el mismo servicio de pedidos.

## Capas (*n-tier*): presentación, negocio y datos

La primera organización es la más difundida: repartir el código según el tipo de trabajo que hace. Una parte habla con el mundo de afuera, otra decide y otra guarda.

> **Imagínalo así.** En el restaurante, el mesero toma el pedido y lo trae a la mesa, la cocina decide cómo se prepara cada plato y la despensa guarda los ingredientes. El mesero no entra a la despensa ni le dice al cocinero cuánta sal ponerle: le pasa la comanda. Y el cocinero no atiende mesas. Si mañana cambia la despensa por una más grande, el mesero ni se entera.

Una **arquitectura en capas** (*layered architecture*) divide el código en niveles horizontales, cada uno con una responsabilidad, y fija una regla: **cada capa solo usa a la de abajo**. Las tres capas clásicas son:

- **Presentación** (*presentation layer*): recibe la petición y arma la respuesta. Sabe de HTTP, de rutas, de JSON o de HTML. No sabe de reglas ni de SQL.
- **Negocio** o **dominio** (*business layer*, *domain layer*): las reglas de la tienda. Aquí, cómo se calcula el total de un pedido. No sabe de HTTP ni de SQL.
- **Datos** o **acceso a datos** (*data access layer*): el único lugar que habla con la base. Sabe SQL; no sabe por qué se le pide cada cosa.

Martin Fowler ordenó estas capas en *Patterns of Enterprise Application Architecture* (2002) con los nombres presentación, dominio y fuente de datos, y en su artículo «PresentationDomainDataLayering» (2015) insiste en el porqué: cada capa se puede entender, probar y cambiar sin cargar con las otras en la cabeza. En el proyecto, las tres capas son tres archivos en `cap04_monoliticas/capas/`. La de negocio es la más corta y la más importante:

```
class ServicioPedidos:
    def __init__(self, repositorio: RepositorioPedidos) -> None:
        self.repositorio = repositorio

    def obtener(self, pedido_id: int) -> dict:
        pedido = self.repositorio.buscar(pedido_id)          # capa de datos
        if pedido is None:
            raise PedidoNoEncontrado(pedido_id)
        for linea in pedido["lineas"]:
            linea["subtotal"] = Decimal(linea["precio_unitario"]) * linea["cantidad"]
        pedido["total"] = sum((x["subtotal"] for x in pedido["lineas"]), Decimal("0.00"))
        return pedido
```

El total se suma con `Decimal`, no con números de coma flotante: 13,90 no tiene representación exacta en binario, y sumar muchos precios en `float` termina descuadrando centavos. Por eso la base guarda el dinero como texto decimal y la API lo devuelve como `{"monto": "173.70", "moneda": "USD"}`, como piden los lineamientos del capítulo 14.

*Diagrama: **`GET /api/v1/pedidos/59521` atraviesa las tres capas.** Cuatro participantes arriba, con su línea de vida: el cliente (`curl` o la app), la capa de presentación (`presentacion.py`), la de negocio (`negocio.py`) y la de datos (`datos.py`), con la base SQLite al final. ① El cliente manda `GET /api/v1/pedidos/59521`. ② La presentación reconoce la ruta y llama `obtener(59521)`. ③ El negocio llama `buscar(59521)`. ④ La capa de datos ejecuta dos `SELECT` (el pedido y sus líneas) y devuelve un diccionario. ⑤ El negocio calcula los subtotales y el total, 173,70. ⑥ La presentación lo traduce a JSON en `camelCase` dentro de `{"data": …}`. ⑦ Respuesta `200 OK`. A la derecha, una barra por capa con lo que sabe cada una: rutas y JSON; reglas; SQL.* ([ver el diagrama](https://aaramirez.github.io/backend/04-monoliticas.html#04-diagrama-2))

Dos palabras se confunden aquí. Una **capa lógica** (*layer*) es una división del código; un **nivel físico** (*tier*) es una máquina o un proceso separado. Las tres capas del proyecto corren en un mismo proceso: son tres capas y un solo nivel. Por eso «n-tier» se usa a veces para las dos ideas, y conviene preguntar cuál de las dos se quiere decir.

Las capas tienen un costo que se nota con el tiempo. Una funcionalidad nueva casi siempre atraviesa todas: agregar un campo al pedido toca la consulta, el cálculo y el JSON, tres archivos en tres carpetas. Y cuando una capa no hace nada más que pasarle la llamada a la de abajo, se vuelve un trámite (el antipatrón se llama **sumidero**, *architecture sinkhole*). El capítulo 5 muestra arquitecturas que responden a ese costo.

### Práctica (en la terminal): Levanta el monolito y míralo por capas

Vas a correr el monolito de pedidos, pedirle un pedido y ver el mapa de quién importa a quién. Necesitas `pedidos-ejemplo` con su entorno virtual, como en el capítulo 1. Desde la raíz del proyecto, en una terminal:

```
# Windows
.venv\Scripts\activate
python -m cap04_monoliticas.servidor

# macOS y Linux
source .venv/bin/activate
python -m cap04_monoliticas.servidor
```

En otra terminal, también con el entorno activado:

```
# Windows
curl.exe -i http://localhost:8000/api/v1/pedidos/59521
curl.exe -i http://localhost:8000/api/v1/pedidos/99999
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos/59521
python -m cap04_monoliticas.dependencias

# macOS y Linux
curl -i http://localhost:8000/api/v1/pedidos/59521
curl -i http://localhost:8000/api/v1/pedidos/99999
curl -i -X POST http://localhost:8000/api/v1/pedidos/59521
python -m cap04_monoliticas.dependencias
```

1. En la primera respuesta, busca el total y cómo viene escrito el dinero.
2. Compara el cuerpo del 404 con el del 405 y mira qué cabecera trae el 405.
3. En la salida de `dependencias`, lee las flechas del bloque «Capas (n-tier)».
4. Detén el servidor con Ctrl+C.

**Qué observar:** el pedido 59521 llega dentro de `{"data": …}` con `"total": {"monto": "173.70", "moneda": "USD"}` y `"creadoEn": "2026-10-14T19:32:05-05:00"`. El 404 trae el código `pedido-no-encontrado` y el 405, `metodo-no-permitido` y la cabecera `Allow: GET`; los dos tienen un `traceId` que cambia en cada petición. El mapa dice `presentacion -> negocio` y `negocio -> datos`, y «en un solo sentido: sí»: ninguna flecha sube. La terminal del servidor dejó una línea por cada petición.

## MVC en el servidor

La segunda organización viene de las interfaces gráficas y llegó a la web a fines de los noventa. **Modelo-Vista-Controlador** (*Model-View-Controller*, MVC) lo describió Trygve Reenskaug en 1979, en el Xerox PARC, para Smalltalk: el **modelo** son los datos y sus reglas, la **vista** los muestra y el **controlador** recibe las acciones del usuario y decide qué hacer. Cómo llegó a los servidores (la versión «Model 2» de JSP, Struts, Rails, Django y Laravel) está contado con detalle en [Aplicaciones web, cap. 3 «Soluciones del servidor»](https://aaramirez.github.io/aplicaciones-web/03-soluciones-del-servidor.html); aquí importa como forma de organizar el servicio.

En un servidor web, el ciclo es este: el framework recibe la petición y, según la ruta, llama a un **controlador**; el controlador le pide al **modelo** los datos (y que aplique sus reglas); con el resultado, elige una **vista**, que arma la respuesta. En el proyecto, la página `/pedidos/59521` se arma así:

```
def mostrar_pedido(con: sqlite3.Connection, pedido_id: int) -> tuple[int, str]:
    pedido = Pedido.buscar(con, pedido_id)        # el modelo se lee de la base
    if pedido is None:
        return 404, vista.pagina_no_encontrado(pedido_id)
    return 200, vista.pagina_pedido(pedido)       # la vista arma el HTML
```

El mismo controlador en Ruby on Rails, donde la vista se elige por convención (`app/views/pedidos/show.html.erb`):

```
class PedidosController < ApplicationController
  def show
    @pedido = Pedido.find(params[:id])   # modelo; la vista show se elige sola
  end
end
```

*Diagrama: **MVC en el servidor, con la página del pedido 59521.** Cinco participantes arriba: el navegador, el enrutador del framework, el controlador `mostrar_pedido`, el modelo `Pedido` y la vista `pagina_pedido`, con la base al costado del modelo. ① El navegador pide `GET /pedidos/59521`. ② El enrutador elige el controlador. ③ El controlador llama `Pedido.buscar(59521)`. ④ El modelo consulta la base y devuelve el pedido con sus líneas. ⑤ El controlador le pasa el modelo a la vista. ⑥ La vista arma el HTML con «Total: 173,70 USD». ⑦ La respuesta `200` vuelve al navegador. Abajo, la regla en una línea: la vista no consulta la base y el modelo no sabe de HTML.* ([ver el diagrama](https://aaramirez.github.io/backend/04-monoliticas.html#04-diagrama-3))

MVC y las capas no compiten: se combinan. El controlador y la vista son la capa de presentación; el modelo, en los frameworks como Rails o Django, junta negocio y datos en una sola clase que sabe leerse y guardarse, el patrón **Active Record** que Fowler describió en 2002. Es cómodo para empezar, y por eso esos frameworks son tan productivos; el precio es que la regla de negocio y el SQL viven en la misma clase, una cercanía que el capítulo 5 aprende a separar. En una API, la «vista» deja de ser HTML: es el código que convierte el resultado en JSON, como `a_json` en la capa de presentación del proyecto.

En el monolito del curso conviven las dos formas: la API sale de las tres capas y la página HTML sale de MVC, en el mismo proceso y con la misma base. Es lo normal en una aplicación real: un panel de administración con plantillas y una API para la app, en un solo despliegue.

## Cliente-servidor de 2 y de 3 capas

La tercera organización mira dónde corre cada parte. En los noventa, la forma dominante de las aplicaciones de empresa era **cliente-servidor de dos capas** (*two-tier client-server*): un programa de escritorio en cada computadora (hecho con Visual Basic, Delphi o PowerBuilder) que se conectaba directo a la base de datos de la empresa. La presentación y buena parte de las reglas vivían en el programa de escritorio; el resto, en **procedimientos almacenados** (*stored procedures*) dentro de la base.

> **Imagínalo así.** Es como si cada mesa del restaurante tuviera su propia llave de la despensa. Funciona con cinco mesas y clientes de confianza. Con quinientas, la despensa se llena de gente, cada cambio de receta hay que explicarlo mesa por mesa, y cualquiera puede llevarse lo que quiera.

Los problemas eran justamente esos: cada actualización había que instalarla en cientos de computadoras, cada una abría su propia conexión a la base (y la base tiene un límite), y las credenciales de la base viajaban en cada instalación. La respuesta fue agregar un nivel en el medio: **cliente-servidor de tres capas** (*three-tier*), con un **servidor de aplicaciones** (*application server*) entre el cliente y la base. El cliente solo muestra; el servidor de aplicaciones tiene las reglas y es el único que habla con la base; la base solo guarda. La web hizo de esa forma la norma: el navegador es el cliente, el servicio de pedidos es el servidor de aplicaciones y SQLite (o PostgreSQL en producción) es la base.

*Diagrama: **Dos capas contra tres capas.** Dos paneles lado a lado. A la izquierda, «2 capas»: cuatro computadoras de escritorio, cada una con su programa (pantallas y reglas), con cuatro líneas directas a una misma base de datos, que guarda también procedimientos almacenados; debajo, en naranja: «cada PC tiene credenciales de la base», «actualizar = instalar en cada PC», «una conexión por PC». A la derecha, «3 capas»: la web y la app de Tienda Ejemplo hablan por HTTPS con el servicio de pedidos, que es el único que habla con la base por SQL; debajo, en verde: «las credenciales quedan en el servidor», «actualizar = desplegar en un lugar», «el servidor reparte unas pocas conexiones».* ([ver el diagrama](https://aaramirez.github.io/backend/04-monoliticas.html#04-diagrama-4))

El servicio de pedidos es un monolito *y* una arquitectura de tres niveles: el navegador o la app, el proceso del servicio y la base son tres piezas físicas. «Monolito» describe cómo se despliega el código del servidor (una sola unidad); «tres capas», cuántos niveles físicos hay entre la clienta y el dato. Por eso no se contradicen. Las dos capas siguen vivas donde tienen sentido: una herramienta interna de pocos usuarios que lee una base directo, o una hoja de cálculo conectada a la base de reportes.

> **Laboratorio interactivo: El servicio de pedidos organizado de cada manera, con su mapa de dependencias**
>
> Elige una organización (capas, MVC, monolito modular, dos capas o tres capas) y manda la petición del pedido 59521. El laboratorio dibuja las piezas y sus flechas de dependencia, anima el recorrido de la petición y dice cuántas piezas toca, cuántas flechas hay, si van en un solo sentido y qué cambia si mañana hay que cambiar la base de datos. Las flechas son las que imprime `python -m cap04_monoliticas.dependencias`.
>
> Una flecha de A a B quiere decir «A importa a B». Las piezas que recorre la petición se marcan en rojo, una por una.
>
> Se usa en la página: https://aaramirez.github.io/backend/04-monoliticas.html#04-lab-1

## El monolito modular: módulos con fronteras claras dentro de un solo despliegue

Las capas cortan el código en horizontal. A medida que la tienda crece, aparece otro corte más útil: por **capacidad de negocio**. Pedidos, pagos y catálogo son tres cosas distintas, con reglas distintas y, muchas veces, personas distintas que las cuidan. La cuarta organización corta por ahí sin pagar el costo de separar despliegues.

> **Imagínalo así.** Un edificio de oficinas con varios departamentos. Todos comparten el edificio, el ascensor y la luz (un solo despliegue), pero cada departamento tiene su recepción. Si contabilidad necesita algo de ventas, se lo pide a la recepción de ventas; no entra a revisar sus cajones. Mientras se respete esa regla, cada departamento puede reordenar su oficina sin avisarle a nadie.

Un **monolito modular** (*modular monolith*) es un monolito dividido en **módulos** con fronteras explícitas: cada módulo tiene una parte **pública**, su interfaz, y una parte **interna** que nadie más toca, incluidas sus tablas. Un módulo puede usar a otro solo a través de su interfaz. En el proyecto, cada módulo de `cap04_monoliticas/modular/` tiene un `api.py` (lo público) y un `_repositorio.py` (lo interno, con el guion bajo que en Python señala «privado»). Pagos necesita saber cuánto cuesta un pedido para calcular el saldo, y se lo pregunta a pedidos por su puerta:

```
from cap04_monoliticas.modular.pagos import _repositorio        # lo interno de pagos: permitido
from cap04_monoliticas.modular.pedidos import api as pedidos    # lo público de pedidos: permitido

def saldo_pendiente(con, pedido_id: int) -> Decimal | None:
    total = pedidos.total_de(con, pedido_id)
    if total is None:
        return None
    pagado = sum((Decimal(p["monto"]) for p in _repositorio.pagos_de(con, pedido_id)
                  if p["estado"] == "aprobado"), Decimal("0.00"))
    return total - pagado
```

Pagos no lee la tabla `lineas` ni sabe cómo se calcula el total: si mañana pedidos agrega descuentos, `total_de` cambia por dentro y pagos sigue igual.

*Diagrama: **Los tres módulos del monolito y sus fronteras.** Tres recuadros dentro de un borde punteado rotulado «un solo despliegue»: catálogo, pedidos y pagos. Cada recuadro tiene arriba una franja de color, su `api.py` (público), y abajo una zona gris, `_repositorio.py` y sus tablas (interno). Flechas verdes: pagos → `pedidos/api.py` («total_de») y pedidos → `catalogo/api.py` («producto»). Una flecha roja tachada: pagos → `pedidos/_repositorio.py`, con el rótulo «prohibida: a pedidos solo se entra por su api». Una flecha naranja punteada de pedidos → `pagos/api.py`, con el rótulo «permitida, pero cierra un ciclo». Abajo, una barra: «fronteras.py revisa las flechas en cada cambio».* ([ver el diagrama](https://aaramirez.github.io/backend/04-monoliticas.html#04-diagrama-5))

El problema es que Python, como casi todos los lenguajes, no impide cruzar la frontera: cualquier archivo puede importar `_repositorio` de otro módulo. La frontera existe mientras alguien la revise, y la forma confiable de revisarla es una prueba automática. `cap04_monoliticas/fronteras.py` lee los `import` de cada archivo con el módulo `ast` (sin ejecutar nada) y falla si encuentra una **flecha prohibida** hacia lo interno de otro módulo o un **ciclo** entre módulos (pedidos depende de pagos y pagos de pedidos: ya no se puede entender ni cambiar uno sin el otro). Es la versión mínima de herramientas que usan muchos equipos: **import-linter** en Python, **ArchUnit** en Java, **Spring Modulith** para Spring Boot y **Packwerk**, que Shopify publicó para Ruby.

Shopify es el caso público más citado. En febrero de 2019 su equipo contó en «Deconstructing the Monolith» por qué, en lugar de partir su enorme aplicación de Rails en microservicios, eligió convertirla en un monolito modular: un solo código y un solo despliegue, con componentes de fronteras explícitas y herramientas que avisan cuando alguien las cruza.

> **Laboratorio interactivo: Rompe una frontera del monolito modular y mira la flecha prohibida**
>
> Elige un archivo de origen y un destino y agrega la importación. Las flechas hacia el `api.py` de otro módulo se dibujan en verde; las que entran a lo interno de otro módulo, en rojo, con el mensaje que imprimiría `fronteras.py`; las que cierran un ciclo, en naranja. La lectura cuenta flechas prohibidas y ciclos, y dice si la revisión pasaría. Prueba primero `pagos/api.py → pedidos/_repositorio.py` y después `pedidos/api.py → pagos/api.py`.
>
> Las cinco flechas que ya trae el proyecto están dibujadas. La lectura imita la salida de `fronteras.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/04-monoliticas.html#04-lab-2

### Práctica (en la terminal): Revisa las fronteras y rompe una

Vas a correr la revisión de fronteras, cruzar una a propósito y ver cómo la revisión lo detecta. Desde la raíz de `pedidos-ejemplo`, con el entorno virtual activado:

```
python -m cap04_monoliticas.fronteras
```

1. Lee las dos flechas permitidas y el resumen final.
2. Abre `cap04_monoliticas/modular/pagos/api.py` y agrega al final la línea `from cap04_monoliticas.modular.pedidos import _repositorio`. Vuelve a correr el comando.
3. Borra esa línea, agrega al final de `modular/pedidos/api.py` la línea `from cap04_monoliticas.modular.pagos import api as pagos` y córrelo otra vez.
4. Borra la línea y corre `python -m pytest cap04_monoliticas` para confirmar que todo quedó como estaba.

**Qué observar:** al principio, `0 flechas prohibidas, 0 ciclos`. En el paso 2 aparece `PROHIBIDA pagos/api.py -> pedidos/_repositorio.py (a pedidos solo se entra por pedidos/api.py)` y el resumen cambia a `1 flecha prohibida, 0 ciclos`. En el paso 3 la flecha es permitida, pero aparece `CICLO pagos -> pedidos -> pagos`. En los dos casos el comando sale con código 1: es lo que una integración continua usaría para rechazar el cambio. Las pruebas del paso 4 imprimen `12 passed`.

## Cuándo un monolito es la mejor opción

Con todo lo anterior, la pregunta del título tiene una respuesta incómoda para quien busca recetas: **casi siempre al principio, y muchas veces durante mucho tiempo**. Martin Fowler lo escribió en «MonolithFirst» (junio de 2015): casi todos los casos de éxito con microservicios que conocía empezaron como un monolito que creció demasiado y se partió, y casi todos los sistemas que nacieron como microservicios terminaron en problemas serios. La razón es que partir un sistema exige saber dónde están las fronteras buenas, y eso solo se aprende con el sistema funcionando. En un monolito modular, mover una frontera mal puesta es una tarde de trabajo; entre dos servicios con sus bases, es un proyecto.

David Heinemeier Hansson, el creador de Rails, defendió lo mismo en «The Majestic Monolith» (febrero de 2016) con Basecamp: una aplicación con la web y las apps nativas, atendida por un equipo pequeño desde un solo código. Los dos argumentos coinciden en lo esencial: la distribución tiene un costo fijo (la red, la consistencia, la operación de muchas piezas), que Fowler llamó el **sobreprecio de los microservicios** (*microservice premium*), y ese costo solo se recupera cuando el sistema y la organización son lo bastante grandes.

| Señal | Qué sugiere |
|---|---|
| Un equipo pequeño, un dominio que todavía se está descubriendo | Monolito, en capas o modular |
| Un monolito que crece y varios equipos que se pisan en el mismo código | Monolito modular con fronteras revisadas por pruebas |
| Una parte con una carga muy distinta (el catálogo recibe cien veces más visitas) | Escalar copias del monolito; si no alcanza, separar esa parte |
| Equipos que necesitan desplegar a ritmos distintos, varias veces al día, sin coordinarse | Considerar servicios separados (capítulo 6), empezando por la frontera más clara |
| Una parte que necesita otra tecnología (un modelo de IA en otro lenguaje) | Un servicio aparte para esa parte, no para todo |

Esa tabla no decide sola: es la entrada de una decisión de arquitectura, con sus atributos de calidad, sus opciones y sus consecuencias. Cómo se toma y cómo se deja por escrito en un registro de decisión de arquitectura, un ADR, está en [Ingeniería de software, cap. 9 «Arquitectura como decisión»](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html). Y si el monolito tiene que partirse algún día, la forma de hacerlo de a poco, sin reescribirlo todo, es el patrón *strangler fig* del [capítulo 23](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html).

> **En la práctica.** Muchos de los sistemas más usados del mundo siguen siendo monolitos bien cuidados. En la práctica, lo que distingue a un monolito sano es lo que no se ve en el diagrama de despliegue: carpetas por capacidad de negocio en lugar de una carpeta gigante de «servicios», una regla escrita sobre quién puede importar a quién y una prueba que la hace cumplir en cada *pull request*, una base con tablas que tienen dueño aunque estén en el mismo servidor, y una pregunta que se repite en cada revisión: «¿esto entra por la interfaz del módulo o se está metiendo en sus cajones?». Con eso, partir el sistema más adelante, si alguna vez hace falta, se parece más a mudar un departamento que a demoler el edificio.

## Lo que te llevas

**Capas y módulos con dependencias que apuntan en un solo sentido.** Un monolito es una aplicación que se construye, se despliega y corre como una sola unidad, con una base de datos; llamar entre sus partes es barato, una transacción alcanza para todo y se prueba entero en una computadora, a cambio de desplegar y escalar todo junto. Por dentro puede organizarse en capas (presentación, negocio y datos, cada una usando solo a la de abajo), con MVC (un controlador que pide al modelo y elige la vista), o repartido en niveles físicos de dos o de tres capas, que no es lo mismo que capas lógicas. Cuando crece, el corte por capacidad de negocio da el monolito modular: módulos con una puerta pública y un interior privado, cuyas fronteras solo existen si una prueba las revisa. Y casi siempre es la mejor forma de empezar, porque las fronteras buenas se descubren con el sistema funcionando. En el capítulo siguiente, el negocio pasa al centro: arquitectura limpia, hexagonal, Vertical Slice y DDD.

## Pruébate

### Pruébate

- **¿Qué tres cosas definen a un monolito?**
  Respuesta: Se construye y se despliega como una sola unidad, corre como un proceso (o copias idénticas del mismo) y casi siempre usa una sola base de datos. Sus partes se llaman como funciones, no por la red.
- **¿Qué regla hace que una arquitectura en capas funcione?**
  Respuesta: Que cada capa use solo a la de abajo: la presentación llama al negocio, el negocio a los datos, y ninguna flecha sube. Así se puede cambiar la base sin tocar la presentación.
- **¿Cuál es la diferencia entre una capa lógica y un nivel físico?**
  Respuesta: La capa (*layer*) es una división del código; el nivel (*tier*) es una máquina o un proceso aparte. Las tres capas del proyecto corren en un solo proceso: son tres capas y un nivel.
- **¿Por qué el total del pedido se suma con `Decimal` y no con `float`?**
  Respuesta: Porque los precios como 13,90 no tienen representación exacta en binario y la suma de muchos `float` descuadra centavos. `Decimal` suma exacto, y la API devuelve el monto como texto con su moneda.
- **¿Qué problemas del cliente-servidor de dos capas resolvió el de tres?**
  Respuesta: Las actualizaciones en cada computadora, una conexión a la base por cliente y las credenciales de la base en cada instalación. El servidor de aplicaciones concentra las reglas y es el único que habla con la base.
- **¿Por qué un monolito modular necesita una prueba que revise sus fronteras?**
  Respuesta: Porque el lenguaje no impide importar lo interno de otro módulo; sin una revisión automática, la frontera se rompe en el primer apuro. La prueba falla si aparece una flecha prohibida o un ciclo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué propone el patrón *Big Ball of Mud* de Foote y Yoder, además de describir el problema, y por qué dicen que es la arquitectura más común?
   Pista: busca «Big Ball of Mud Foote Yoder 1997 PLoP».
2. ¿Qué es un procedimiento almacenado y por qué algunos equipos ponen las reglas de negocio en la base y otros lo evitan?
   Pista: busca «stored procedures business logic pros and cons».
3. ¿Qué diferencia hay entre los patrones *Active Record* y *Data Mapper* de Fowler, y qué ORM populares usa cada uno?
   Pista: busca «Active Record vs Data Mapper» con Rails, Django, Hibernate y SQLAlchemy.
4. ¿Qué es la ley de Conway y por qué se cita al decidir cuándo partir un monolito?
   Pista: busca «Conway's law 1968» y «Team Topologies».
5. ¿Cómo declara Spring Modulith los módulos de una aplicación y qué verifica en sus pruebas?
   Pista: busca «Spring Modulith ApplicationModules verify».

## Para saber más

### Para saber más

- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · Martin Fowler (2015): por qué conviene empezar con un monolito, en inglés
- [Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html) · Martin Fowler (2015) sobre las tres capas clásicas, en inglés
- [The Majestic Monolith](https://signalvnoise.com/svn3/the-majestic-monolith/) · David Heinemeier Hansson (2016), el caso de Basecamp, en inglés
- [Deconstructing the Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) · Shopify Engineering (2019): de monolito a monolito modular, en inglés
- [import-linter](https://import-linter.readthedocs.io/) · contratos de importación entre módulos de Python, en inglés
- [Spring Modulith](https://docs.spring.io/spring-modulith/reference/) · la documentación oficial de los módulos verificados en Spring Boot, en inglés
