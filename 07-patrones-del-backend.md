---
titulo: "Patrones del backend"
curso: "Backend y APIs"
posicion: "Capítulo 07 de 25"
url: https://aaramirez.github.io/backend/07-patrones-del-backend.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones del backend

*Crear un pedido parece una sola acción, pero por dentro son cinco escrituras en la base, una regla de inventario, un error que hay que traducir a HTTP y una petición que pasa por varias capas antes de llegar al código. Este capítulo pone nombre a las piezas que se repiten en casi todo servidor: el repositorio que esconde la base de datos, la Unit of Work que confirma todo o nada, los servicios de dominio y de aplicación, CQRS dentro de un servicio, la inyección de dependencias con sus ciclos de vida, el Result que se vuelve un código HTTP y la cadena de middlewares. Todo con el servicio de pedidos de Tienda Ejemplo, que aquí deja de ser un script y pasa a tener forma.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/07-patrones-del-backend.html.

## Repositorio: la colección que esconde la base de datos

En los capítulos anteriores, Diego Paz armó el servicio de pedidos de Tienda Ejemplo como un servidor pequeño y lo organizó en capas y alrededor del dominio. Ahora le toca la tarea que más se repite en cualquier tienda: **crear un pedido**. Renata Ortiz, la clienta de Quito, quiere comprar una Cafetera modelo A y una Olla modelo E. El servicio tiene que comprobar que ella existe, que los productos existen y que hay unidades, guardar el pedido con sus dos líneas y descontar el inventario. Si Diego escribe todo eso en la función que atiende `POST /api/v1/pedidos`, con el SQL mezclado entre las reglas, funciona, y a la vez queda imposible de probar sin una base de datos y difícil de cambiar sin romper algo.

Los patrones de este capítulo resuelven eso, y casi todos tienen nombre desde *Patterns of Enterprise Application Architecture* (Martin Fowler, 2002) y *Domain-Driven Design* (Eric Evans, 2003). Los patrones generales que están debajo (SOLID, los de la banda de los cuatro, la inyección de dependencias como idea) se explican en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html); aquí se ven del lado del servidor.

> **Imagínalo así.** Piensa en el depósito de la tienda. Quien arma un pedido no entra a buscar entre los estantes: le pide al encargado «dame el pedido 59521» o «guarda este pedido», y el encargado sabe en qué pasillo está cada cosa, si se guarda en cajas o en estantes, y si ayer cambió el orden de los pasillos. Para quien arma el pedido, el depósito es una colección de cosas que se piden y se entregan. El encargado es el repositorio.

Un **repositorio** (*repository*) es un objeto que se comporta como una colección de objetos del dominio y esconde cómo se guardan. El resto del código le pide `buscar(59521)` o `agregar(pedido)` y recibe o entrega objetos `Pedido`, no filas, cursores ni SQL. Fowler lo define en su catálogo como el mediador entre el dominio y la capa que traduce los datos, y Evans lo pone como la puerta de entrada a cada **agregado** (*aggregate*), el grupo de objetos que se guarda y se carga junto: aquí, el pedido con sus líneas. El [capítulo 5](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html) lo presentó como pieza del DDD táctico; este capítulo lo implementa.

En el proyecto, el repositorio se escribe dos veces. Primero el **contrato**, lo único que conoce el resto del código, como un `Protocol` de Python (una interfaz que se cumple por forma, sin heredar):

```
class RepositorioPedidos(Protocol):
    def buscar(self, pedido_id: int) -> Pedido | None: ...
    def agregar(self, pedido: Pedido) -> int: ...
```

Después, una implementación con SQLite que sabe en qué tablas vive cada cosa. `buscar` lee la cabecera en `pedidos` y las líneas en `detalle_pedido`, y arma un `Pedido` con su `total` en `Decimal`; `agregar` hace lo contrario:

```
class PedidosSQLite:
    def __init__(self, con) -> None:
        self.con = con

    def agregar(self, pedido: Pedido) -> int:
        cur = self.con.execute(
            "INSERT INTO pedidos (cliente_id, creado_en, estado, canal)"
            " VALUES (?, ?, ?, ?)",
            (pedido.cliente_id, pedido.creado_en.isoformat(),
             pedido.estado, pedido.canal))
        pedido.pedido_id = cur.lastrowid
        for ln in pedido.lineas:
            self.con.execute(
                "INSERT INTO detalle_pedido VALUES (?, ?, ?, ?, ?)", (...))
        return pedido.pedido_id
```

Hay una tercera versión, en memoria, con un diccionario, que las pruebas usan para correr el caso de uso en milisegundos. Ese es el primer beneficio del patrón: **el código que usa el repositorio no cambia** cuando cambia dónde se guardan los datos, sea SQLite, PostgreSQL, un diccionario o una API ajena.

*Diagrama: **El repositorio entre el caso de uso y la base.** Arriba, el caso de uso «crear pedido» habla solo con el contrato `RepositorioPedidos`, que ofrece `buscar(id)` y `agregar(pedido)` y trabaja con objetos `Pedido`. Debajo del contrato, dos implementaciones intercambiables: `PedidosSQLite`, que traduce a `INSERT` y `SELECT` sobre las tablas `pedidos` y `detalle_pedido`, y `PedidosEnMemoria`, un diccionario que usan las pruebas. Las flechas de dependencia apuntan hacia el contrato: el caso de uso no sabe cuál de las dos recibe. A la derecha, una nota con lo que el repositorio esconde: el SQL, los nombres de las tablas y columnas, el dinero guardado como texto y la conversión de filas a objetos.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-1))

Dos advertencias evitan los errores más comunes. La primera: un repositorio es **por agregado**, no por tabla. No hay un `RepositorioDetallePedido`, porque una línea no tiene sentido sin su pedido; se guarda y se carga con él. La segunda: el repositorio no debe crecer hasta tener un método por cada pantalla (`buscar_pedidos_de_quito_pagados_en_octubre_con_parlantes`). Esas consultas para mostrar datos tienen un lugar mejor, que aparece más abajo con CQRS. Muchos frameworks traen repositorios ya hechos: Spring Data genera la implementación a partir de una interfaz (`interface PedidoRepository extends JpaRepository<Pedido, Long>`), y en Entity Framework Core cada `DbSet<Pedido>` ya se comporta como uno. Cómo se habla con la base por debajo, con SQL a mano o con un ORM, es el tema del [capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html).

## Unit of Work: confirmar todo o nada

Crear el pedido de Renata son cinco escrituras en la base, en este orden: la cabecera en `pedidos`, la línea 1, la línea 2, el descuento de la cafetera en `inventario` y el descuento de la olla. Diego las prueba un día en que el disco del servidor falla justo en la tercera. El caso de uso lanza un error, el cliente recibe un 500… y en la base queda el pedido 60234 con una sola línea, por 22,90 USD en lugar de 90,80. Nadie lo pidió así. Si la falla hubiera sido en la cuarta escritura, el pedido estaría completo pero el inventario seguiría diciendo que hay 15 cafeteras y 8 ollas: la tienda vendería unidades que ya no tiene.

> **Imagínalo así.** Es como una transferencia entre dos cuentas en el banco. Nadie acepta que el dinero salga de una cuenta y, por un corte de luz, nunca llegue a la otra. El banco anota los dos movimientos en una misma hoja, y la hoja se firma completa o se rompe completa. La Unit of Work es esa hoja: junta todo lo que el caso de uso cambia y lo confirma de una sola vez.

La **Unit of Work** (*unidad de trabajo*) es el patrón que agrupa todos los cambios de una operación de negocio para confirmarlos juntos o descartarlos juntos. Fowler la describe en el mismo libro de 2002: lleva la cuenta de lo que se leyó y se cambió, y al final escribe todo dentro de una **transacción** (*transaction*) de la base de datos. En la práctica, en un servicio como este, la unidad hace tres cosas: abre la transacción al empezar el caso de uso, entrega los repositorios ya conectados a esa transacción, y al terminar confirma (*commit*) si todo salió bien o deshace (*rollback*) si algo falló.

En el proyecto, la unidad es un administrador de contexto de Python (`with`), así que el «deshacer si algo falló» no depende de que alguien se acuerde de escribirlo:

```
class UnidadDeTrabajoSQLite:
    def __init__(self, con) -> None:
        self.con = con
        # todos los repositorios comparten la conexión y la transacción
        self.pedidos = PedidosSQLite(con)
        self.inventario = InventarioSQLite(con)
        ...

    def __enter__(self):
        self.con.execute("BEGIN")
        self._confirmada = False
        return self

    def confirmar(self) -> None:
        self.con.execute("COMMIT")
        self._confirmada = True

    def __exit__(self, *exc) -> None:
        if not self._confirmada:   # una excepción, o un return sin confirmar
            self.con.execute("ROLLBACK")
```

Y el caso de uso la usa así, sin una sola línea de SQL:

```
with self.abrir_unidad() as uow:
    ...                        # revisa cliente, productos e inventario
    pedido_id = uow.pedidos.agregar(pedido)
    for producto_id, cantidad in pedidas.items():
        uow.inventario.descontar(producto_id, cantidad)
    uow.confirmar()
    return Ok(pedido_id)
```

*Diagrama: **Crear un pedido con Unit of Work.** Cuatro participantes de izquierda a derecha: el caso de uso, la Unit of Work, los repositorios y la base SQLite. ① El caso de uso abre la unidad con `with`, y la unidad envía `BEGIN`. ② El caso de uso pide `agregar(pedido)` y el repositorio de pedidos envía tres `INSERT`: la cabecera y dos líneas. ③ Pide `descontar` dos veces y el repositorio de inventario envía dos `UPDATE`. ④ El caso de uso llama a `confirmar()` y la unidad envía `COMMIT`: las cinco escrituras se vuelven visibles juntas. Abajo, en naranja, el camino de la falla: si la tercera escritura lanza un error, la excepción sale del `with`, la unidad envía `ROLLBACK` y la base queda como antes de empezar. A la derecha, una barra: sin unidad, cada escritura se confirma sola en el momento en que se ejecuta.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-2))

El laboratorio repite la prueba de Diego. Puedes elegir en cuál de las cinco escrituras falla el disco y comparar qué queda guardado con y sin unidad.

> **Laboratorio interactivo: Un caso de uso «crear pedido» con y sin Unit of Work: falla a la mitad y mira qué queda guardado**
>
> Elige en qué escritura falla la base (de la 1 a la 5, o ninguna) y si el caso de uso usa Unit of Work. El laboratorio ejecuta las cinco escrituras del pedido de Renata, marca cuáles alcanzaron a correr, y muestra lo que quedó en las tablas `pedidos`, `detalle_pedido` e `inventario`. Prueba la falla en la escritura 3 y en la 5 sin unidad, y después las mismas con unidad.
>
> Simulación del pedido nuevo de Renata Ortiz: 1 Cafetera modelo A (22.90) y 1 Olla modelo E (67.90), total 90.80 USD. Antes de empezar hay 15 cafeteras y 8 ollas. Son las mismas cinco escrituras de `python -m cap07_patrones_del_backend.demo --falla N`.
>
> Se usa en la página: https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-lab-1

Fíjate en un detalle del caso de uso: el `return Ok(pedido_id)` está **después** de `confirmar()`. Si una regla falla antes (el cliente no existe, no hay stock), la función devuelve un `Err` sin confirmar, y al salir del `with` la unidad deshace lo poco que se hubiera escrito.

En los frameworks, la Unit of Work casi siempre viene incluida y con otro nombre. La `Session` de SQLAlchemy y la de Hibernate llevan la cuenta de los objetos que cambiaste y los escriben todos en el `commit()`; el `DbContext` de Entity Framework Core hace lo mismo con `SaveChanges()`; y en Spring basta con anotar el método con `@Transactional` para que el framework abra la transacción al entrar y la confirme o la deshaga al salir. La teoría de las transacciones (atomicidad, aislamiento, qué pasa por dentro cuando dos se cruzan) es de [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html); cómo se manejan desde el código, con sus niveles de aislamiento, está en el [capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html).

### Práctica (en la terminal): Rompe el disco en la tercera escritura y mira qué queda

Vas a descargar el proyecto, correr la demostración del capítulo con la falla en distintas escrituras y luego sus pruebas. Necesitas Python 3.11 o más nuevo. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea de la demostración.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap07_patrones_del_backend.demo --falla 3
python -m cap07_patrones_del_backend.demo --falla 5
python -m pytest cap07_patrones_del_backend

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap07_patrones_del_backend.demo --falla 3
python -m cap07_patrones_del_backend.demo --falla 5
python -m pytest cap07_patrones_del_backend
```

1. En la salida de `--falla 3`, compara los dos primeros bloques: «Sin Unit of Work» y «Con Unit of Work». Lee la línea «quedó guardado» de cada uno.
2. Haz lo mismo con `--falla 5`.
3. Las pruebas deberían terminar con `36 passed`. Abre `cap07_patrones_del_backend/test_patrones.py` y busca las dos pruebas que recorren las cinco fallas.

**Qué observar:** con la falla en la escritura 3, sin unidad queda `60234 (1 línea)`, un pedido a medias, y con unidad solo queda el `59521` de siempre. Con la falla en la 5, sin unidad el pedido queda completo pero el inventario dice `Cafetera 14, Olla 8`: se descontó una cosa y la otra no. Con unidad, otra vez, nada. El error es el mismo `OperationalError` en los cuatro casos; lo que cambia es el estado en que queda la base. Son las mismas cifras del laboratorio.

## Servicio de dominio y servicio de aplicación

Con el repositorio y la unidad resueltos, falta decidir **dónde vive cada regla**. La palabra «servicio» se usa para dos cosas distintas, y mezclarlas es la forma más rápida de volver a enterrar el negocio entre la infraestructura.

> **Imagínalo así.** En un restaurante, la receta dice cuánta sal lleva el plato y en qué punto se saca del fuego: eso es saber cocinar, y no depende de quién pidió el plato ni de cómo llegó el pedido. El jefe de salón, en cambio, toma la comanda, se la pasa a la cocina, avisa cuando sale y cobra: coordina, pero no cocina. Si el jefe de salón empieza a decidir la sal, la receta deja de estar en un solo lugar.

Un **servicio de dominio** (*domain service*) contiene una regla del negocio que no pertenece naturalmente a una sola entidad. Evans lo propone para esos casos: la regla «no se vende más de lo que hay» mira el pedido y el inventario a la vez, y no es responsabilidad ni del `Pedido` ni de un producto. En el proyecto es una función pura, sin base de datos ni HTTP:

```
def verificar_existencias(pedidas: dict[int, int],
                          disponibles: dict[int, int]) -> Resultado[None, ErrorDeNegocio]:
    faltan = tuple(
        {"productoId": pid, "pedidas": n, "disponibles": disponibles.get(pid, 0)}
        for pid, n in pedidas.items() if n > disponibles.get(pid, 0))
    if faltan:
        return Err(ErrorDeNegocio("stock-insuficiente", "No hay unidades…", faltan))
    return Ok(None)
```

Un **servicio de aplicación** (*application service*) coordina un caso de uso: recibe la intención (crear un pedido), abre la unidad de trabajo, pide los datos a los repositorios, llama al dominio para que decida, guarda el resultado y confirma. No tiene reglas de negocio propias. Fowler llama **capa de servicio** (*service layer*) al conjunto de estos servicios, porque define la frontera de la aplicación: todo lo que entra desde HTTP, desde una cola o desde una tarea programada pasa por ahí. En el proyecto, el servicio de aplicación es `ManejadorCrearPedido`.

*Diagrama: **Quién hace qué al crear un pedido.** Cuatro franjas de arriba abajo. Arriba, «HTTP»: la ruta `POST /api/v1/pedidos` lee el JSON y lo convierte en el comando `CrearPedido`. Debajo, «servicio de aplicación»: `ManejadorCrearPedido` abre la unidad, pide cliente, precios e inventario, llama al dominio, guarda y confirma; una nota dice «coordina, no decide». Debajo, «dominio»: `Pedido` con su `total` y el servicio de dominio `verificar_existencias`; una nota dice «decide, no sabe de bases ni de HTTP». Abajo, «infraestructura»: los repositorios SQLite y la Unit of Work. Las flechas de dependencia apuntan hacia el dominio, que no depende de nadie.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-3))

¿Cómo saber si una línea va en uno o en otro? Una pregunta lo resuelve casi siempre: **¿la entendería alguien del negocio?** «Si no alcanzan las unidades, se rechaza el pedido y se dice qué falta» la entiende cualquiera en la tienda: es dominio. «Abrir una transacción, leer el inventario, confirmar» no le dice nada a nadie fuera del equipo técnico: es aplicación. El síntoma de que algo se movió de lugar es el **modelo anémico** (*anemic domain model*), nombre que Fowler le dio en 2003 a un dominio hecho solo de datos, sin comportamiento, con todas las reglas metidas en servicios de aplicación gigantes. En un servicio que crece, las reglas terminan copiadas en varios manejadores, cada copia con una pequeña diferencia.

## CQRS dentro de un servicio: comandos, consultas y manejadores

Hasta aquí, el servicio escribe. Pero la mayoría de las peticiones que recibe la tienda son lecturas: ver un pedido, listar los de un cliente, mostrar la pantalla de «mis compras». Si cada lectura pasa por el repositorio, carga el agregado completo y lo convierte a JSON, el código hace un trabajo que nadie le pidió: el `Pedido` del dominio no tiene el nombre de la clienta ni el nombre de cada producto, y la pantalla sí los necesita.

La idea de separar las dos cosas es vieja. Bertrand Meyer propuso en 1988, en *Object-Oriented Software Construction*, la **separación entre comandos y consultas** (*command-query separation*, CQS): un método o cambia el estado o responde una pregunta, nunca las dos cosas. Hacia 2010, Greg Young llevó la idea al nivel de la arquitectura y la llamó **CQRS** (*Command Query Responsibility Segregation*, segregación de responsabilidades entre comandos y consultas): el modelo que escribe y el modelo que lee pueden ser distintos.

En un servicio, CQRS no exige dos bases de datos ni eventos. La versión de este capítulo tiene tres piezas:

- Un **comando** (*command*) es un mensaje con una intención de cambiar algo, en imperativo: `CrearPedido(cliente_id=1042, canal="web", lineas=((1, 1), (40, 2)))`. Lo atiende un manejador que pasa por el dominio y por la unidad de trabajo, y devuelve poco: el identificador nuevo o un error.
- Una **consulta** (*query*) es un mensaje con una pregunta que no cambia nada: `ObtenerPedido(pedido_id=59521)`. Su manejador puede saltarse el dominio y leer con el SQL que mejor sirva a la pantalla: en el proyecto, un solo `SELECT` con tres `JOIN` que trae la clienta, las líneas y los nombres de los productos, y arma el diccionario que va al JSON.
- Un **despachador** (*dispatcher*), a veces llamado mediador, recibe cualquier mensaje y lo entrega a su manejador según su tipo.

```
despachador = Despachador()
despachador.registrar(CrearPedido, ManejadorCrearPedido(abrir_unidad, reloj))
despachador.registrar(ObtenerPedido, ManejadorObtenerPedido(abrir_conexion))

despachador.despachar(ObtenerPedido(59521))
# Ok({"pedidoId": 59521, "cliente": "Renata Ortiz", ...})
```

*Diagrama: **Dos caminos dentro del mismo servicio.** A la izquierda entra la petición HTTP y se convierte en un mensaje; en el centro, el despachador lo reparte según su tipo. Camino de arriba, el de escritura: `CrearPedido` → `ManejadorCrearPedido` → dominio (`Pedido`, `verificar_existencias`) → Unit of Work y repositorios → la base; devuelve `Ok(60234)` o un `Err`. Camino de abajo, el de lectura: `ObtenerPedido` → `ManejadorObtenerPedido` → un `SELECT` con `JOIN` directo a la base → un diccionario listo para JSON con el nombre de la clienta y de cada producto. Las dos franjas comparten la misma base. A la derecha, una nota: el capítulo 6 lleva esta idea más lejos, con un modelo de lectura en otra base que se actualiza con eventos.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-4))

El beneficio más inmediato es que cada lado se optimiza por separado: la escritura cuida las reglas; la lectura, la forma de la respuesta y la velocidad, con una vista, un índice o una caché ([capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html)). El segundo beneficio es que el despachador se vuelve un lugar natural para cosas que valen para todos los mensajes: registrar cuánto tardó cada manejador, validar el comando antes de ejecutarlo o abrir la transacción. La biblioteca MediatR, muy usada en .NET, llama a eso *pipeline behaviors*; es la misma idea de los middlewares del final del capítulo, aplicada a los mensajes en lugar de a las peticiones HTTP.

El costo también es real: un CRUD sencillo con comandos, consultas y despachador tiene tres archivos donde bastaba uno. Conviene donde lecturas y escrituras de verdad son distintas, como en los pedidos. La versión distribuida, con un modelo de lectura en otra base que se alimenta de eventos y la consistencia eventual que eso trae, está en el [capítulo 6](https://aaramirez.github.io/backend/06-distribuidas.html).

## Inyección de dependencias en el servidor (SOLID y los patrones GoF están en Ingeniería de software)

El `ManejadorCrearPedido` no crea su unidad de trabajo ni consulta la hora del sistema: los recibe en el constructor. Es **inyección de dependencias** (*dependency injection*), y su fundamento (qué es, la inyección por constructor, la raíz de composición, los contenedores) está en [Ingeniería de software, cap. 6 «Patrones de comportamiento e inyección de dependencias»](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html). Lo que cambia en un servidor es una pregunta que en un programa de escritorio casi no aparece: **¿cuánto tiempo vive cada pieza?**

> **Imagínalo así.** En una cafetería, la máquina de espresso se compra una vez y la usan todos los baristas durante años. Las tazas se lavan y se reparten de a una por cliente: nadie toma café en la taza del cliente anterior. Y las servilletas se sacan cada vez que alguien pide una. Repartir las cosas al revés (una máquina nueva por cliente, una sola taza para todo el día) sería caro en el primer caso y asqueroso en el segundo.

Un servidor atiende miles de peticiones, a veces al mismo tiempo, y cada dependencia tiene un **ciclo de vida** (*lifetime*) que hay que elegir bien:

| Ciclo de vida | Qué significa | En el servicio de pedidos |
|---|---|---|
| **Único** (*singleton*) | una sola instancia para todo el proceso | la configuración, el reloj, el despachador, la cadena de middlewares |
| **Por petición** (*scoped*) | una instancia nueva por cada petición HTTP, que se cierra al terminar | la conexión a la base y la Unit of Work |
| **Transitorio** (*transient*) | una instancia nueva cada vez que alguien la pide | objetos baratos y sin estado, como un validador |

La regla que más errores evita es que **la unidad de trabajo es por petición**. Si dos peticiones simultáneas compartieran la misma conexión y la misma transacción, el `ROLLBACK` de una desharía las escrituras de la otra. Por eso ASP.NET Core registra el `DbContext` de Entity Framework como *scoped* por defecto, Spring ata cada transacción al hilo que atiende la petición, y en FastAPI la dependencia que entrega la sesión suele escribirse con `yield`, para abrirla al empezar la petición y cerrarla al terminar. El error simétrico también existe: una pieza única que guarda dentro una por petición (un servicio *singleton* que recibe una conexión en su constructor) la retiene para siempre y la comparte entre todas las peticiones. Mark Seemann lo llamó **dependencia cautiva** (*captive dependency*), y ASP.NET Core lo detecta al arrancar en el ambiente de desarrollo, con su validación de ámbitos.

En el proyecto, la raíz de composición del servidor es `armar_aplicacion()`, el único lugar que nombra las clases concretas:

```
def armar_aplicacion(ruta_base, *, reloj=reloj_del_sistema, escribir=print):
    abrir_con = lambda: abrir(ruta_base)              # por petición
    def abrir_unidad():                               # por petición, se cierra sola
        return UnidadDeTrabajoConCierre(abrir_con())

    despachador = Despachador()                       # único
    despachador.registrar(CrearPedido, ManejadorCrearPedido(abrir_unidad, reloj))
    despachador.registrar(ObtenerPedido, ManejadorObtenerPedido(abrir_con))
    return componer(rutas(despachador),               # la cadena: única
                    [traza(), registro(escribir), errores(escribir), ...])
```

El manejador no recibe *una* unidad, sino una **fábrica** de unidades (`abrir_unidad`): es único, pero pide una unidad nueva por cada comando, y así un ciclo de vida no atrapa al otro. Y como todo entra por parámetros, las pruebas arman la misma aplicación con un reloj fijo (el 2 de diciembre de 2026 a las 10:15 en Quito), identificadores de traza predecibles y una lista en lugar de la consola, sin tocar una línea del servicio. En el [capítulo 8](https://aaramirez.github.io/backend/08-frameworks.html) verás la misma idea con el nombre que le da cada framework: `@Autowired` o el constructor en Spring, `AddScoped` en ASP.NET Core, `Depends()` en FastAPI.

## El patrón Result en los casos de uso y su traducción a códigos HTTP

El caso de uso puede terminar de cinco maneras: bien, o con una de cuatro reglas que dicen que no (el cliente no existe, un producto no existe, no hay unidades, la entrada no sirve). Son **errores esperados**, parte del contrato. El patrón **Result** (*Result pattern*) los mete en el tipo de retorno: la función devuelve `Ok(valor)` o `Err(error)`, y quien la llama tiene que mirar cuál le tocó. Cómo funciona, por qué no reemplaza a las excepciones para lo inesperado y cómo se ve en Rust, Go, TypeScript y Kotlin está en [Ingeniería de software, cap. 7 «Manejo de errores»](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html). El proyecto usa el mismo `Ok`, `Err` y `Resultado`, con un error de negocio que tiene un código estable, un mensaje para la persona y, si hace falta, detalles:

```
@dataclass(frozen=True)
class ErrorDeNegocio:
    codigo: str                  # "stock-insuficiente", "pedido-no-encontrado"…
    mensaje: str
    detalles: tuple[dict, ...] = ()
```

Lo propio del servidor es la **traducción**. El caso de uso no sabe de HTTP, y está bien: el mismo `ManejadorCrearPedido` puede atender una petición web o un mensaje de una cola. Alguien, en el borde HTTP, decide qué código de estado le toca a cada error. Si esa decisión se reparte por los manejadores de cada ruta, tarde o temprano `stock-insuficiente` responde 409 en una ruta y 400 en otra. Por eso conviene que viva en **un solo lugar**, una tabla:

```
ESTADO_POR_CODIGO = {
    "entrada-invalida": 422,
    "cliente-no-encontrado": 422,   # el cliente viene en el cuerpo: la URL sí existe
    "producto-no-encontrado": 422,
    "stock-insuficiente": 409,      # choca con el estado actual del inventario
    "pedido-no-encontrado": 404,    # el recurso de la URL no existe
}

def a_http(r: Resultado, trace_id: str, estado_ok: int = 200) -> tuple[int, dict]:
    match r:
        case Ok(valor):
            return estado_ok, {"data": valor}
        case Err(error):
            return ESTADO_POR_CODIGO[error.codigo], sobre_de_error(error, trace_id)
```

*Diagrama: **Del Result al código HTTP.** Una tabla de seis filas con cuatro columnas: lo que pasó, lo que devuelve el caso de uso, el código de estado y por qué. El pedido de Renata se crea: `Ok(60234)`, `201 Created` con la cabecera `Location`. Pide 4 parlantes y quedan 3: `Err(stock-insuficiente)`, `409 Conflict`, porque choca con el estado actual. El producto 999 no existe: `Err(producto-no-encontrado)`, `422`, porque el JSON es válido pero su contenido no. Una línea con cantidad cero: `Err(entrada-invalida)`, `422`. Se pide el pedido 1: `Err(pedido-no-encontrado)`, `404`, porque es el recurso de la URL. La base no responde: ningún `Err`, una excepción que llega al middleware de errores y responde `500` con un mensaje genérico. Debajo, el sobre que comparten todas las filas de error, con `codigo`, `mensaje`, `detalles` y `traceId`.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-5))

Con el sobre del curso, `{"data": …}` para el éxito y `{"error": {"codigo", "mensaje", "detalles"}, "traceId"}` para el error, el pedido de cuatro parlantes responde así:

```
409
{"error": {"codigo": "stock-insuficiente",
           "mensaje": "No hay unidades suficientes de uno o más productos.",
           "detalles": [{"productoId": 88, "pedidas": 4, "disponibles": 3}]},
 "traceId": "891088af92b30ea9"}
```

Dos decisiones de la tabla merecen una explicación. ¿Por qué `cliente-no-encontrado` es 422 y `pedido-no-encontrado` es 404? Porque el 404 habla del recurso de la URL: `GET /api/v1/pedidos/1` pide un pedido que no existe. En `POST /api/v1/pedidos` la URL existe; lo que no sirve es un dato del cuerpo, y para eso está el 422 (*Unprocessable Content* en [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)). ¿Y por qué la tabla usa `ESTADO_POR_CODIGO[error.codigo]` y no un `.get()` con un valor por defecto? Para que un código nuevo sin fila sea un error del programador, visible en las pruebas y en el registro como un 500, y no un 400 silencioso que nadie revisa. Cómo se elige el código de cada situación, la paginación y el resto de los lineamientos del sobre están en el [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html), con *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) como el estándar alternativo.

Lo que **no** pasa por el Result son los errores inesperados: la base que no responde, el disco lleno, un `KeyError` por un nombre mal escrito. Esos siguen siendo excepciones, no los atrapa nadie en el medio y llegan al borde. Ese borde, en un servidor, es un middleware.

## Middleware y cadenas de filtros

Hay cosas que toda petición necesita, sin importar la ruta: un identificador de traza, una línea en el registro, una red que atrape lo inesperado, la comprobación del token, la lectura del JSON. Escribirlas en cada manejador sería copiar las mismas veinte líneas en todas las rutas. El patrón que lo resuelve es tan común que cada ecosistema lo inventó con su nombre: **middleware** (en Express, Django, ASP.NET Core y Rack), **filtro** (*filter*) en los servlets de Java, **plug** en Phoenix.

> **Imagínalo así.** Piensa en la entrada de un edificio de oficinas. Primero el guardia te pide el documento, después la recepción te anota en el libro con la hora, después te dan una tarjeta de visita y recién entonces subes a la oficina que buscabas. A la salida haces el camino al revés: devuelves la tarjeta y la recepción anota la hora de salida. Si el guardia no te deja pasar, no llegas ni a la recepción, pero la recepción igual anota que alguien intentó entrar, si está antes que el guardia.

Un **middleware** es una función que envuelve al manejador: recibe la petición y una función `siguiente` que representa el resto de la cadena. Puede hacer algo antes de llamar a `siguiente`, algo después, rodearla con un `try`, o responder él mismo sin llamarla, lo que se llama **cortar la cadena** (*short-circuit*). Es el patrón **cadena de responsabilidad** (*chain of responsibility*) de la banda de los cuatro, con un toque del **decorador** (*decorator*): cada capa agrega algo sin que el manejador lo sepa. Las cadenas de filtros aparecieron en la especificación Servlet 2.3 de Java en 2001; WSGI, el contrato entre servidores y aplicaciones de Python (PEP 333, de 2003), ya contemplaba los middlewares; Rack los llevó a Ruby en 2007, y de ahí pasaron a Express y a casi todos los demás.

En el proyecto, un middleware es una función de dos argumentos y la cadena se arma con `componer`:

```
def autenticacion(tokens: set[str]):
    def middleware(p: Peticion, siguiente):
        if p.ruta.startswith("/api/"):
            valor = p.cabeceras.get("authorization", "")
            if not valor.startswith("Bearer ") or valor[7:] not in tokens:
                # corta la cadena: no llama a siguiente
                return error(p, 401, "no-autenticado", "Falta un token válido…")
        return siguiente(p)
    return middleware

app = componer(rutas(despachador), [
    traza(), registro(), errores(), autenticacion(TOKENS), json_entrada()])
```

`componer` envuelve de adentro hacia afuera, así que el primero de la lista es la capa exterior: la petición entra por `traza`, pasa por `registro`, `errores`, `autenticacion` y `json_entrada`, llega a las rutas, y la respuesta vuelve por el mismo camino al revés.

*Diagrama: **La cadena como una cebolla.** Cinco anillos concéntricos alrededor del manejador de rutas, del exterior al interior: `traza` (pone el `traceId` y la cabecera `X-Trace-Id`), `registro` (una línea por petición con estado y milisegundos), `errores` (atrapa lo inesperado y responde 500), `autenticacion` (sin token, 401) y `json_entrada` (sin JSON, 415; JSON roto, 400). Una flecha verde entra desde la izquierda atravesando los anillos hasta el centro y otra sale por la derecha de vuelta. Dos flechas cortas en naranja muestran cortes de la cadena: una que rebota en `autenticacion` con un 401 y otra que rebota en `json_entrada` con un 400; las dos vuelven a salir pasando por `errores`, `registro` y `traza`, así que llevan `traceId` y quedan en el registro.* ([ver el diagrama](https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-diagrama-6))

**El orden importa**, y es donde se cometen los errores. Si `autenticacion` estuviera antes que `traza`, el 401 saldría sin `traceId`: quien reclame no tendría un número para buscar. Si `registro` estuviera después de `autenticacion`, los intentos sin token no quedarían en el registro, que es justo lo que alguien de seguridad querría ver. Y si `errores` estuviera más adentro que una capa que puede fallar, la excepción de esa capa llegaría al servidor HTTP sin el sobre del curso. El laboratorio deja moverlos y apagarlos.

> **Laboratorio interactivo: Una tubería de middlewares: activa y desactiva cada uno y sigue la petición**
>
> Elige una de cinco peticiones (un `GET` con token, uno sin token, un `POST` con JSON roto, un `POST` sin `Content-Type` y uno que hace fallar al reloj por dentro) y mira cómo atraviesa la cadena: qué capas la ven entrar, cuál la corta, qué respuesta vuelve y qué queda en el registro. Apaga capas y cambia su orden con los botones: prueba a poner `autenticacion` antes que `traza`, o a apagar `errores` y pedir la petición que hace fallar al reloj.
>
> Simulación de la cadena de `cap07_patrones_del_backend/aplicacion.py`. La lista va de la capa de afuera (arriba) a la de adentro (abajo), justo antes de las rutas. El `traceId` de ejemplo es siempre el mismo para poder comparar.
>
> Se usa en la página: https://aaramirez.github.io/backend/07-patrones-del-backend.html#07-lab-2

### Práctica (en la terminal): El servicio con su cadena, por HTTP

Vas a levantar el servidor del capítulo y mandarle cinco peticiones con `curl`: una buena, una sin token, una sin stock, una con JSON roto y el pedido nuevo de Renata. Necesitas el proyecto con su entorno virtual activado. En una primera terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap07_patrones_del_backend.servidor
```

En una segunda terminal, desde la misma carpeta:

```
# Windows (PowerShell)
curl.exe -i -H "Authorization: Bearer token-de-ejemplo" http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_sin_stock.json" http://127.0.0.1:8000/api/v1/pedidos
curl.exe -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_roto.json" http://127.0.0.1:8000/api/v1/pedidos
curl.exe -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_renata.json" http://127.0.0.1:8000/api/v1/pedidos

# macOS y Linux
curl -i -H "Authorization: Bearer token-de-ejemplo" http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_sin_stock.json" http://127.0.0.1:8000/api/v1/pedidos
curl -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_roto.json" http://127.0.0.1:8000/api/v1/pedidos
curl -i -X POST -H "Authorization: Bearer token-de-ejemplo" -H "Content-Type: application/json" --data-binary "@cap07_patrones_del_backend/pedido_renata.json" http://127.0.0.1:8000/api/v1/pedidos
```

1. En cada respuesta, anota el código de estado, el `codigo` del error si lo hay y la cabecera `X-Trace-Id`.
2. Mira la primera terminal: hay una línea `[registro]` por petición.
3. Busca en el registro el `traceId` de la respuesta 401 y compáralo con el de la cabecera.
4. Detén el servidor con Ctrl+C.

**Qué observar:** la primera responde `200` con el pedido 59521 y su total `173.70`. La segunda, `401` con `no-autenticado` y la cabecera `WWW-Authenticate: Bearer`: la cortó `autenticacion`, pero igual lleva `traceId` y aparece en el registro, porque `traza` y `registro` están afuera. La tercera, `409` con `stock-insuficiente` y el detalle `{"productoId": 88, "pedidas": 4, "disponibles": 3}`: es el `Err` del servicio de dominio, traducido por la tabla. La cuarta, `400` con `json-invalido`: la cortó `json_entrada` antes de llegar a las rutas. La última crea el pedido `60234` con `201`, la cabecera `Location: /api/v1/pedidos/60234` y el total `90.80`. Los `traceId` cambian en cada corrida; los códigos, no.

Todos los frameworks traen esta pieza con otra sintaxis (`app.use` en Express, `app.Use` en ASP.NET Core, `OncePerRequestFilter` en Spring, que con Spring Security es por dentro una cadena de una docena de filtros); el [capítulo 8](https://aaramirez.github.io/backend/08-frameworks.html) los pone lado a lado.

> **En la práctica.** En un equipo, estos patrones se notan sobre todo en tres momentos. En las pruebas: el caso de uso «crear pedido» tiene diez pruebas que corren con la Unit of Work en memoria en milisegundos, y solo dos o tres van contra SQLite de verdad ([capítulo 24](https://aaramirez.github.io/backend/24-pruebas-del-backend.html)). En los incidentes: cuando un pedido aparece a medias en producción, la primera pregunta es si ese camino pasa por la unidad de trabajo, y casi siempre la respuesta es que alguien escribió directo con una conexión suelta. Y en las revisiones de código: un manejador de ruta con SQL adentro, un `except Exception` fuera del middleware de errores o un código de estado elegido a mano en una ruta son tres señales de que algo se salió de su lugar.

## Lo que te llevas

**Repositorio, Unit of Work, CQRS y middleware.** El servicio de pedidos de Diego dejó de ser una función que hace todo. El repositorio esconde dónde viven los datos y se cambia por uno en memoria para probar. La Unit of Work junta las cinco escrituras de un pedido en una transacción y garantiza que no quede nada a medias, falle donde falle. La regla de inventario vive en un servicio de dominio que no sabe de bases ni de HTTP, y el servicio de aplicación solo coordina. Comandos y consultas siguen caminos distintos: el que escribe pasa por las reglas; el que lee va directo a la forma que pide la pantalla. La inyección de dependencias arma todo en una raíz de composición, con la unidad de trabajo por petición y lo demás único. El Result lleva los errores esperados hasta el borde, donde una sola tabla los traduce a 404, 409 o 422 con el sobre del curso, y lo inesperado sube como excepción hasta el middleware de errores. Y la cadena de middlewares, en el orden correcto, le da a cada petición su `traceId`, su línea en el registro y su control de acceso. En el capítulo siguiente, las mismas piezas aparecen en una docena de frameworks con otros nombres.

## Pruébate

### Pruébate

- **¿Por qué hay un repositorio de pedidos y no uno de líneas de pedido?**
  Respuesta: Porque el repositorio es por agregado, no por tabla. Una línea no tiene sentido sin su pedido: se guarda y se carga con él, a través del repositorio del pedido.
- **Sin Unit of Work, la quinta escritura del pedido de Renata falla. ¿Qué queda en la base?**
  Respuesta: El pedido completo con sus dos líneas y la cafetera descontada (14), pero la olla sin descontar (8): cada escritura se confirmó sola en el momento en que se ejecutó.
- **¿Dónde va la regla «no se vende más de lo que hay», y dónde va «abrir la transacción y confirmar»?**
  Respuesta: La primera es del negocio y mira el pedido y el inventario a la vez: va en un servicio de dominio. La segunda es coordinación técnica: va en el servicio de aplicación.
- **¿Qué gana la consulta `ObtenerPedido` al no pasar por el repositorio ni por el dominio?**
  Respuesta: Puede leer con un solo `SELECT` con `JOIN` lo que la pantalla necesita (el nombre de la clienta, el de cada producto) y devolverlo listo para JSON, sin cargar el agregado ni pasar por reglas que una lectura no usa.
- **¿Por qué la Unit of Work debe tener ciclo de vida por petición y no ser única?**
  Respuesta: Porque si dos peticiones simultáneas compartieran la conexión y la transacción, el `ROLLBACK` de una desharía las escrituras de la otra. Cada petición necesita su propia transacción.
- **Si `autenticacion` se pone antes que `traza` en la cadena, ¿qué pierde la respuesta 401?**
  Respuesta: El `traceId`: cuando `autenticacion` corta la cadena, `traza` todavía no corrió, así que la respuesta sale sin identificador y no hay cómo encontrarla en el registro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *identity map* y por qué la `Session` de SQLAlchemy y la de Hibernate devuelven el mismo objeto si buscas dos veces el mismo pedido?
   Pista: busca «identity map pattern Fowler» y «SQLAlchemy identity map».
2. ¿Qué problema resuelve el patrón *transactional outbox* que la Unit of Work sola no resuelve cuando, además de guardar, hay que publicar un mensaje?
   Pista: busca «transactional outbox pattern».
3. ¿Qué son los *pipeline behaviors* de MediatR y en qué se parecen a un middleware de ASP.NET Core?
   Pista: busca «MediatR pipeline behavior».
4. ¿Qué es un middleware ASGI «puro» en Python y por qué algunos equipos lo prefieren al decorador `@app.middleware("http")` de FastAPI?
   Pista: busca «pure ASGI middleware Starlette».
5. ¿Qué significa que Spring maneje las transacciones con proxies, y por qué un método `@Transactional` llamado desde la misma clase no abre transacción?
   Pista: busca «Spring Transactional self-invocation proxy».

## Para saber más

### Para saber más

- [Repository](https://martinfowler.com/eaaCatalog/repository.html) · la ficha del patrón en el catálogo de Patterns of Enterprise Application Architecture, en inglés
- [Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html) · la ficha de la Unit of Work en el mismo catálogo, en inglés
- [CQRS](https://martinfowler.com/bliki/CQRS.html) · el artículo de Martin Fowler sobre separar los modelos de lectura y escritura, con sus advertencias, en inglés
- [Unit of Work Pattern](https://www.cosmicpython.com/book/chapter_06_uow.html) · el capítulo de Architecture Patterns with Python (libre en línea) que arma repositorio y Unit of Work en Python, en inglés
- [ASP.NET Core Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/) · la documentación oficial de la cadena de middlewares, con el diagrama del orden y los cortes, en inglés
