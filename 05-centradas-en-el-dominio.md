---
titulo: "Arquitecturas centradas en el dominio"
curso: "Backend y APIs"
posicion: "Capítulo 05 de 25"
url: https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitecturas centradas en el dominio

*Tienda Ejemplo quiere que sus clientas puedan cancelar un pedido. La regla es corta: se cancela un pedido creado o pagado, y si estaba pagado se devuelve el dinero. Lo difícil es dónde ponerla para que no quede enterrada entre las rutas y el SQL. Este capítulo agrega «cancelar pedido» al servicio de Diego Paz cuatro veces: todo junto en el manejador, con arquitectura limpia, con arquitectura hexagonal y con Vertical Slice, y cuenta los archivos que toca cada una. Después, el diseño guiado por el dominio (DDD) le pone nombre a lo que hay en el centro: lenguaje ubicuo, contextos delimitados, entidades, objetos de valor, agregados y repositorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html.

## El problema: el negocio enterrado entre el framework y la base de datos

Renata Ortiz hizo un pedido nuevo por la app el 3 de noviembre de 2026: el 60234, una «Cafetera modelo A» (22,90) y una «Olla modelo E» (67,90), 90,80 USD en total. La tarjeta fue rechazada, pagó con la billetera y, siete minutos después, se arrepintió. Tienda Ejemplo no tenía cómo cancelar un pedido desde la API, y Diego Paz recibe el pedido de agregarlo. La regla de negocio cabe en dos líneas: **se cancela un pedido `creado` o `pagado`; si estaba pagado, se reembolsa el total**. Un pedido `enviado` o `entregado`, como el 59521, ya no se cancela: corresponde una devolución.

La forma más rápida de escribirlo es la que sale primero: un manejador que lee la ruta, consulta la base, revisa el estado, actualiza y responde. En el proyecto está en `cap05_centradas_en_el_dominio/acoplado.py`:

```
def manejar(con, metodo, ruta, ahora):
    m = re.match(r"^/api/v1/pedidos/(\d+)/cancelaciones$", ruta)
    ...
    fila = con.execute("SELECT estado FROM pedidos WHERE pedido_id = ?", (int(m.group(1)),)).fetchone()
    ...
    if fila["estado"] not in ("creado", "pagado"):    # <- la regla de negocio, entre el SQL y el JSON
        return 409, {"error": {"codigo": "pedido-no-cancelable", ...}, "traceId": "-"}
    con.execute("UPDATE pedidos SET estado = 'cancelado', cancelado_en = ? WHERE pedido_id = ?", ...)
```

Funciona, y las pruebas con base de datos pasan. Pero la regla, que es lo único que le importa a la tienda, está **enterrada**: rodeada de la expresión regular de la ruta, del SQL y del JSON.

> **Imagínalo así.** Imagina una receta de cocina escrita en los márgenes de la factura del proveedor de harina, mezclada con el número de pedido, la dirección de entrega y el precio por kilo. La receta está ahí, pero para leerla hay que esquivar todo lo demás; si cambias de proveedor, tiras la factura y la receta se va con ella; y si otro cocinero la necesita, la copia a mano con los errores incluidos. Las arquitecturas de este capítulo pasan la receta a su propia tarjeta.

Las consecuencias son concretas. **Para probar la regla hace falta una base de datos**: no hay forma de preguntarle al código «¿un pedido entregado se puede cancelar?» sin crear tablas y filas. **Cambiar de base obliga a tocar la regla**, porque viven en la misma función. Y si mañana la cancelación llega por otro camino (una tarea programada que cancela los pedidos sin pagar después de una hora, o un empleado desde la línea de comandos), la regla se **copia**, y dos copias de una regla terminan diciendo cosas distintas.

*Diagrama: **La regla enterrada y la regla en el centro.** A la izquierda, una sola caja larga, «manejar()», con cuatro franjas apiladas: la ruta (expresión regular), el SQL (`SELECT`, `UPDATE`), la regla (en color: «creado o pagado») y el JSON; tres flechas de afuera apuntan a la caja entera: «HTTP», «SQLite» y «una tarea programada (copia la regla)». A la derecha, la misma regla sola en un círculo central, «Pedido.cancelar()», rodeada por un anillo con HTTP, la terminal, SQLite y la memoria, todos con flechas que apuntan hacia el centro. Debajo de cada lado, cómo se prueba la regla: «con una base de datos» y «con un objeto, en milisegundos».* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-1))

### Práctica (en la terminal): Intenta probar la regla sin base de datos

Vas a correr una prueba que falla a propósito y ver por qué. Necesitas `pedidos-ejemplo` con su entorno virtual, como en el capítulo 1. Desde la raíz del proyecto:

```
# Windows
.venv\Scripts\activate
python -m pytest cap05_centradas_en_el_dominio/rojo_regla_sin_base.py

# macOS y Linux
source .venv/bin/activate
python -m pytest cap05_centradas_en_el_dominio/rojo_regla_sin_base.py
```

1. Lee el nombre de la prueba que falla y la última línea del error.
2. Abre `rojo_regla_sin_base.py` y compara las dos pruebas: qué le pasa cada una al código que prueba.

**Qué observar:** el resultado es `1 failed, 1 passed`. Falla `test_la_regla_acoplada_sin_base` con `AttributeError: 'NoneType' object has no attribute 'execute'`: para llegar a la regla de `acoplado.py` hay que pasar por el SQL. Pasa `test_la_regla_del_dominio_sin_base`, que crea un `Pedido` entregado y le pide `cancelar()`: la misma regla, en el centro, se prueba sin base, sin HTTP y en milisegundos. Es la diferencia que el resto del capítulo construye.

## Arquitectura limpia y la regla de dependencia

En las capas del capítulo 4, el negocio dependía de los datos: `negocio.py` importaba `datos.py`. Parece natural (para decidir hay que leer), pero tiene una consecuencia: lo más importante del sistema depende de lo más cambiante. Robert C. Martin juntó en agosto de 2012, en el artículo «The Clean Architecture», varias propuestas de la década anterior que daban vuelta esa flecha (entre ellas la arquitectura hexagonal de Alistair Cockburn y la **arquitectura cebolla**, *onion architecture*, que Jeffrey Palermo publicó en 2008), y en 2017 lo desarrolló en un libro.

La **arquitectura limpia** (*clean architecture*) dibuja el sistema como círculos concéntricos:

- **Entidades** (*entities*), en el centro: las reglas de negocio más generales. Aquí, el `Pedido` y su método `cancelar()`.
- **Casos de uso** (*use cases*): lo que la aplicación hace, paso a paso. `CancelarPedido`: buscar el pedido, cancelarlo, guardarlo.
- **Adaptadores de interfaz** (*interface adapters*): traducen entre los casos de uso y el mundo. El controlador HTTP, el presentador que arma el JSON, el repositorio que habla SQL.
- **Frameworks y controladores** (*frameworks and drivers*), afuera: el servidor web, la base de datos, las bibliotecas.

Y una sola ley, la **regla de dependencia** (*dependency rule*): **las dependencias del código fuente solo apuntan hacia adentro**. Un círculo interior no nombra nada de uno exterior: ni una clase, ni una función, ni una tabla.

*Diagrama: **Los círculos de la arquitectura limpia, con los archivos del proyecto.** Cuatro círculos concéntricos. En el centro, en color, «Entidades: `entidades.py` · Pedido.cancelar()». Luego «Casos de uso: `casos_de_uso.py` · CancelarPedido, y la interfaz RepositorioPedidos». Luego «Adaptadores: `adaptadores.py` · Controlador, presentador, RepositorioSQLite». Afuera, «Raíz y frameworks: `principal.py`, SQLite, HTTP». Cuatro flechas gruesas cruzan los anillos de afuera hacia adentro, rotuladas «importa». Una flecha punteada sale del repositorio SQLite hacia la interfaz del caso de uso con el rótulo «implementa»: así el caso de uso usa la base sin depender de ella.* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-2))

El truco para respetar la regla es el que Ingeniería de software llama **principio de inversión de dependencias**, la D de SOLID ([cap. 4](https://aaramirez.github.io/desarrollo-de-aplicaciones/04-codigo-limpio.html)): el caso de uso necesita guardar, pero no importa el repositorio SQLite; **declara la interfaz que necesita** y un adaptador de afuera la implementa:

```
class RepositorioPedidos(Protocol):            # la declara el caso de uso, adentro
    def buscar(self, pedido_id: int) -> Pedido | None: ...
    def guardar(self, pedido: Pedido) -> None: ...

class CancelarPedido:
    def __init__(self, repositorio: RepositorioPedidos, ahora: Callable[[], datetime]) -> None:
        self.repositorio = repositorio
        self.ahora = ahora

    def ejecutar(self, pedido_id: int) -> tuple[Pedido, Decimal | None]:
        pedido = ConsultarPedido(self.repositorio).ejecutar(pedido_id)
        reembolso = pedido.cancelar(self.ahora())     # la regla vive en la entidad
        self.repositorio.guardar(pedido)
        return pedido, reembolso
```

¿Quién le entrega al caso de uso el repositorio de verdad? La **raíz de composición** (*composition root*), el único lugar que conoce todas las piezas: en el proyecto, `limpia/principal.py`, de cuatro líneas. Es la inyección de dependencias por el constructor de [Ingeniería de software, cap. 6](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html), usada como herramienta de arquitectura. Con un `Protocol` de Python la interfaz no obliga a heredar de nada: cualquier objeto con `buscar` y `guardar` sirve, lo que en Python se llama tipado estructural.

La versión del proyecto es deliberadamente **básica**: cuatro archivos, uno por círculo, con el controlador, el presentador y el repositorio juntos en `adaptadores.py`. En un proyecto que crece, cada anillo se vuelve una carpeta; la regla es la misma. Y la regla se puede revisar con un programa, como las fronteras del capítulo 4: `python -m cap05_centradas_en_el_dominio.regla` asigna cada archivo a su anillo y falla si una flecha apunta hacia afuera.

## Hexagonal: puertos y adaptadores

Alistair Cockburn publicó en 2005 «Hexagonal architecture», con un nombre alternativo que explica mejor la idea: **puertos y adaptadores** (*ports and adapters*). Su punto de partida fue una asimetría que le molestaba en los dibujos de capas: la interfaz de usuario arriba y la base abajo, como si fueran cosas distintas. Para Cockburn son lo mismo: **cosas de afuera que hablan con la aplicación**. Unas la manejan (una persona en el navegador, una prueba automática, un programa de la línea de comandos) y otras son manejadas por ella (la base de datos, el reloj, la pasarela de pagos).

> **Imagínalo así.** Piensa en un cargador de viaje. El aparato (tu teléfono) tiene un solo enchufe, siempre el mismo: ese es el puerto. En cada país cambias el adaptador para la pared, y el teléfono ni se entera de si está en Quito o en Madrid. Si mañana inventan otro tipo de pared, se fabrica otro adaptador; el teléfono no se rediseña.

En la **arquitectura hexagonal** (*hexagonal architecture*), la aplicación es el hexágono. Sus bordes son **puertos** (*ports*): interfaces que define el propio hexágono, en su idioma. Hay dos clases:

- **Puertos de entrada** o **primarios** (*driving ports*): lo que la aplicación ofrece. En el proyecto, `ConsultarPedido` y `CancelarPedido`.
- **Puertos de salida** o **secundarios** (*driven ports*): lo que la aplicación necesita del mundo. `RepositorioPedidos` y `Reloj`.

Afuera están los **adaptadores** (*adapters*), que traducen entre una tecnología y un puerto. El proyecto tiene dos adaptadores de entrada (`http.py`, que entiende rutas y JSON, y `cli.py`, que entiende argumentos de la terminal) y tres de salida (`sqlite.py`, `memoria.py` y `reloj.py`). La forma de hexágono no significa nada en especial: Cockburn quería una figura con lados suficientes para dibujar varios puertos sin que pareciera un diagrama de capas.

*Diagrama: **El servicio de pedidos como hexágono.** En el centro, un hexágono con dos zonas: adentro, «dominio» (Pedido, Dinero, PedidoCancelado) y alrededor «aplicación» (ServicioPedidos). En el borde izquierdo, dos puertos de entrada como ranuras: ConsultarPedido y CancelarPedido. En el borde derecho, dos puertos de salida: RepositorioPedidos y Reloj. A la izquierda, afuera, los adaptadores que manejan: HTTP (`POST /api/v1/pedidos/{pedidoId}/cancelaciones`) y la línea de comandos, con flechas hacia los puertos de entrada. A la derecha, los adaptadores manejados: SQLite y memoria, enchufados por turno en RepositorioPedidos, y el reloj del sistema y el reloj fijo en Reloj; sus flechas de dependencia apuntan hacia el hexágono, rotuladas «implementa». Abajo, la raíz de composición elige qué adaptador va en cada puerto.* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-3))

El puerto de salida del repositorio, en `hexagonal/puertos/salida.py`, y la raíz de composición que elige el adaptador:

```
class RepositorioPedidos(Protocol):
    def buscar(self, pedido_id: int) -> Pedido | None: ...
    def guardar(self, pedido: Pedido) -> None: ...

def armar(repositorio: str = "sqlite", ahora: str = semilla.AHORA) -> ServicioPedidos:
    sqlite = RepositorioSQLite(semilla.conectar())
    if repositorio == "sqlite":
        elegido = sqlite
    elif repositorio == "memoria":
        elegido = RepositorioEnMemoria([sqlite.buscar(i) for i in (59521, semilla.PEDIDO_NUEVO)])
    ...
    return ServicioPedidos(elegido, RelojFijo(ahora))
```

Cambiar de base es cambiar una palabra en la raíz. Ni el dominio ni el servicio se enteran, y las pruebas lo demuestran: `test_dominio.py` corre las mismas pruebas con los dos adaptadores (un *fixture* de pytest con `params`), y las dos dan lo mismo. En el mundo real, el segundo adaptador sería PostgreSQL en lugar de SQLite, o una API de otra empresa en lugar de una tabla; lo que cambia es el adaptador.

La regla de dependencia de la arquitectura limpia vale igual aquí, y el revisor del proyecto encontró una violación real mientras se escribía este capítulo: la primera versión del adaptador de la línea de comandos importaba la raíz de composición para armarse el servicio, es decir, un adaptador dependía del anillo de más afuera. La corrección fue la de siempre: `cli.main()` recibe la función `armar` como parámetro, y es `__main__.py`, la raíz, quien se la pasa.

Limpia y hexagonal son, en el fondo, la misma idea con dos dibujos: el negocio en el centro, sin dependencias, y todo lo demás enchufado desde afuera. La limpia insiste en los anillos y en separar casos de uso de entidades; la hexagonal, en la simetría entre lo que maneja y lo que es manejado, y en tener varios adaptadores para un mismo puerto.

> **Laboratorio interactivo: Cambia el adaptador de la base de datos sin tocar el dominio**
>
> Enchufa en el puerto RepositorioPedidos el adaptador de SQLite o el de memoria y cancela el pedido 60234, o intenta cancelar el 59521. El laboratorio muestra qué archivos cambiaron al pasar de un adaptador a otro y qué respondió el servicio. Activa la versión acoplada (el dominio importa `sqlite3`) y repite el cambio: mira cuántos archivos del dominio hay que tocar ahora y qué dice la revisión de la regla de dependencia.
>
> Simulado con los mismos mensajes que imprime `python -m cap05_centradas_en_el_dominio.hexagonal`. Cada cambio de adaptador arranca una ejecución nueva, con la base recién cargada.
>
> Se usa en la página: https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-lab-2

### Práctica (en la terminal): Cancela un pedido con dos adaptadores distintos

Vas a manejar el hexágono desde la terminal con dos bases distintas y a revisar la regla de dependencia. Desde la raíz de `pedidos-ejemplo`, con el entorno virtual activado:

```
python -m cap05_centradas_en_el_dominio.hexagonal cancelar 60234 60234 59521
python -m cap05_centradas_en_el_dominio.hexagonal cancelar 60234 60234 59521 --repositorio memoria
python -m cap05_centradas_en_el_dominio.regla
```

1. Compara las dos primeras salidas línea por línea.
2. Fíjate en lo que pasa la segunda vez que se cancela el 60234 en la misma ejecución.
3. Abre `hexagonal/dominio/pedido.py`, agrega `import sqlite3` en la primera línea y vuelve a correr el tercer comando. Al terminar, borra esa línea.

**Qué observar:** las dos salidas son iguales salvo la primera línea, `Repositorio: sqlite (RepositorioSQLite)` contra `Repositorio: memoria (RepositorioEnMemoria)`: `Pedido 60234 cancelado el 2026-11-03T18:30:00-05:00` con `reembolso: 90.80 USD`, y después dos errores `pedido-no-cancelable`: el 60234 «está cancelado» (el adaptador guardó el cambio) y el 59521 «está entregado y ya no se puede cancelar; corresponde una devolución». La revisión dice `5 flechas revisadas, 0 problemas` para limpia y `22 flechas revisadas, 0 problemas` para hexagonal; con el `import sqlite3` en el dominio, aparece `PROBLEMA dominio/pedido.py (dominio) importa sqlite3: infraestructura en el centro` y el comando sale con código 1.

## Vertical Slice (VSA): organizar por funcionalidad y no por capa

Las dos arquitecturas anteriores protegen muy bien el centro, y cobran por eso: una funcionalidad nueva atraviesa todos los anillos. Jimmy Bogard, que había trabajado años con capas y con arquitectura limpia, publicó en abril de 2018 «Vertical Slice Architecture» con la propuesta opuesta: en lugar de cortar el sistema en capas horizontales, cortarlo en **rebanadas verticales**, una por cada cosa que el sistema hace.

> **Imagínalo así.** Una torta de varios pisos se puede servir de dos maneras: piso por piso (todos reciben bizcocho, después todos reciben crema, después todos fruta) o por porciones, cada una con un poco de cada piso. Nadie pide «el piso de crema»; cada invitado quiere su porción completa. Las rebanadas de VSA son porciones: cada una trae su ruta, su regla, su consulta y su respuesta.

En la **arquitectura de rebanadas verticales** (*Vertical Slice Architecture*, VSA), cada petición que el sistema atiende es una rebanada con todo lo que necesita, de la ruta a la base. La frase de Bogard lo resume: **minimizar el acoplamiento entre rebanadas y maximizarlo dentro de cada rebanada**. Cada rebanada decide cuánta estructura necesita: una consulta simple puede ser una función con SQL directo; una con muchas reglas puede tener adentro su pequeño modelo de dominio. En el proyecto, «cancelar pedido» es un archivo nuevo, `vsa/funcionalidades/cancelar_pedido.py`, y una línea en el registro de rutas:

```
METODO, RUTA = "POST", r"/api/v1/pedidos/(\d+)/cancelaciones"
CANCELABLES = ("creado", "pagado")

def manejar(con: sqlite3.Connection, pedido_id: int, ahora: str) -> tuple[int, dict]:
    fila = con.execute("SELECT estado FROM pedidos WHERE pedido_id = ?", (pedido_id,)).fetchone()
    if fila is None:
        return error(404, "pedido-no-encontrado", f"No existe el pedido {pedido_id}.")
    if fila["estado"] not in CANCELABLES:
        return error(409, "pedido-no-cancelable", ...)
    ...
```

¿No es esto el `acoplado.py` del principio? Se parece, y la diferencia está en los bordes: la rebanada vive sola en su archivo, con su nombre, no comparte código con las demás salvo lo mínimo (`compartido.py` arma las respuestas), y se prueba como una unidad, de la ruta a la base. Lo que VSA deja abierto a propósito es la duplicación: si «devolver pedido» necesitara saber qué estados se cancelan, habría que decidir si se copia `CANCELABLES` o si se sube a un modelo compartido. VSA dice: que la decisión llegue cuando duela, no antes.

*Diagrama: **Capas contra rebanadas, con las funcionalidades del servicio.** Una cuadrícula. Las filas son las capas: ruta, regla, acceso a datos. Las columnas son las funcionalidades: listar pedidos, ver un pedido, cancelar un pedido. A la izquierda, en la organización por capas, cada fila es una carpeta y «cancelar» pinta una celda en cada fila: un cambio horizontal que toca tres carpetas. A la derecha, la misma cuadrícula cortada en columnas: cada columna es un archivo de `vsa/funcionalidades/`, y «cancelar» es una columna nueva entera, en color, más un punto en `rutas.py`. Debajo, la frase de Bogard: «mínimo acoplamiento entre rebanadas, máximo dentro de cada una».* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-4))

En el ecosistema de .NET, VSA suele armarse con un mediador: cada rebanada es un mensaje con su manejador, y el controlador solo envía el mensaje. En Python, una carpeta por funcionalidad con un registro de rutas alcanza, como en el proyecto. Muchos frameworks empujan en esa dirección sin llamarlo así: los *routers* de FastAPI, los *blueprints* de Flask y las rutas por archivo de Next.js agrupan por funcionalidad.

> **Laboratorio interactivo: Agregar «cancelar pedido» en las tres arquitecturas y contar los archivos que toca**
>
> Elige una arquitectura (limpia, hexagonal o Vertical Slice) y toca «Agregar cancelar pedido». El árbol de archivos marca en verde los archivos nuevos y en ámbar los modificados, con lo que cambió en cada uno, y la lectura cuenta archivos nuevos, modificados y anillos o rebanadas que se cruzaron. Las listas son las mismas que imprime `python -m cap05_centradas_en_el_dominio.cambios`, y una prueba del proyecto comprueba que dicen la verdad. Compara después qué protege cada arquitectura a cambio de lo que cobra.
>
> Las listas son las del proyecto: `python -m cap05_centradas_en_el_dominio.cambios`. Verde: archivo nuevo. Ámbar: archivo modificado.
>
> Se usa en la página: https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-lab-1

### Práctica (en la terminal): Cuenta los archivos que tocó «cancelar pedido»

Vas a ver la lista de cambios de cada arquitectura y a comprobar que coincide con el código. Desde la raíz de `pedidos-ejemplo`, con el entorno virtual activado:

```
python -m cap05_centradas_en_el_dominio.cambios
python -m pytest cap05_centradas_en_el_dominio -k "cambios or conteos" -v
python -m pytest cap05_centradas_en_el_dominio
```

1. Anota cuántos archivos nuevos y modificados tiene cada arquitectura.
2. Abre `vsa/funcionalidades/cancelar_pedido.py` y `hexagonal/dominio/pedido.py` y compara dónde está la regla en cada uno.
3. Lee en la salida de la segunda línea qué prueba compara la lista con el código.

**Qué observar:** limpia toca 4 archivos (0 nuevos, 4 modificados), hexagonal 9 (1 nuevo, 8 modificados) y VSA 2 (1 nuevo, 1 modificado). Las tres partían de un servicio que solo consultaba, así que en todas aparece `guardar()`. En VSA la regla está junto al SQL, en la rebanada; en hexagonal, en el agregado, sin SQL a la vista. `test_la_lista_de_cambios_dice_la_verdad` pasa en las tres arquitecturas: busca los archivos que nombran la cancelación y los compara con la lista. La última línea imprime `22 passed`.

## DDD estratégico: lenguaje ubicuo y contextos delimitados

Las arquitecturas anteriores dicen dónde va el negocio. El **diseño guiado por el dominio** (*Domain-Driven Design*, DDD) dice cómo pensarlo. Lo propuso Eric Evans en su libro de 2003, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, y tiene dos mitades: la **estratégica**, sobre cómo repartir un sistema grande en partes con sentido, y la **táctica**, sobre cómo modelar el código adentro de cada parte.

La primera herramienta estratégica es el **lenguaje ubicuo** (*ubiquitous language*): las mismas palabras, con el mismo significado, en la conversación con el negocio, en los documentos y en el código. Si en la tienda se dice «cancelar» para lo que pasa antes del envío y «devolver» para lo que pasa después, el código tiene `cancelar()` y una devolución aparte, y el error dice «corresponde una devolución». Si la gente del negocio dice «pedido» y el código dice `Order`, `Compra` y `Transaccion` según el archivo, alguien está traduciendo todo el tiempo, y en cada traducción se pierde algo.

La segunda es más sutil. En una empresa de cierto tamaño, una misma palabra significa cosas distintas según quién la diga:

- Para **ventas**, un pedido es lo que Renata eligió: líneas, precios, total y estado.
- Para **pagos**, lo que importa es el cobro: monto, método, intentos rechazados y aprobados, reembolsos. El pedido es apenas un número de referencia.
- Para **envíos**, un pedido es un paquete: dirección en Quito, peso, transportista, fecha de entrega.

Forzar un único `Pedido` que sirva a los tres produce una clase gigante que nadie entiende y que todos tocan. DDD propone lo contrario: un **contexto delimitado** (*bounded context*) por cada uno, una frontera dentro de la cual cada palabra tiene un solo significado y su propio modelo. Entre contextos se habla con traducciones explícitas: ventas publica «el pedido 60234 se canceló», y pagos lo traduce a «hay que reembolsar 90,80 USD del pago 61563». El dibujo de los contextos y de cómo se relacionan se llama **mapa de contextos** (*context map*).

*Diagrama: **Tres contextos delimitados de Tienda Ejemplo y su mapa.** Tres regiones con borde de color: Ventas, Pagos y Envíos. En cada una, la misma palabra con su significado propio: en Ventas, «Pedido: líneas, total, estado»; en Pagos, «Pago: monto, método, intentos; el pedido es solo un número»; en Envíos, «Envío: dirección, paquete, transportista». Entre Ventas y Pagos, una flecha rotulada «PedidoCancelado → reembolsar 90,80 USD»; entre Ventas y Envíos, «PedidoPagado → preparar paquete». Al pie, el lenguaje ubicuo de Ventas: cancelar (antes del envío), devolver (después), con el código del proyecto al lado: `Pedido.cancelar()`, `pedido-no-cancelable`.* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-5))

Los contextos delimitados son, además, la mejor pista que existe para el corte del capítulo 4 y del 6: los módulos de un monolito modular y los servicios de un sistema distribuido salen mejor cuando siguen contextos del negocio que cuando siguen capas técnicas. En el capítulo 6, los servicios `pedidos`, `pagos` y `envios` son esos tres contextos.

## DDD táctico: entidades, objetos de valor, agregados y repositorios

Dentro de un contexto, la mitad táctica de DDD da los bloques para escribir el modelo. Todos están en `cap05_centradas_en_el_dominio/hexagonal/dominio/`:

- Una **entidad** (*entity*) es un objeto que se reconoce por su **identidad**, aunque cambien sus datos. El pedido 60234 sigue siendo el 60234 cuando pasa de `pagado` a `cancelado`. Dos pedidos con las mismas líneas y el mismo total son dos pedidos distintos.
- Un **objeto de valor** (*value object*) se reconoce por lo que vale, no tiene identidad y no cambia. Dos `Dinero("90.80")` son iguales e intercambiables, como dos billetes de diez. Por eso `Dinero` es una `dataclass(frozen=True)`: sumar no modifica, devuelve un `Dinero` nuevo.
- Un **agregado** (*aggregate*) es un grupo de entidades y objetos de valor que se tratan como una unidad para los cambios, con una **raíz** (*aggregate root*) que es la única puerta de entrada. `Pedido` es la raíz; sus `LineaPedido` solo se tocan a través de él. Así el agregado protege sus **invariantes**: reglas que tienen que cumplirse siempre, como «después de pagar, el pedido ya no cambia de contenido» o «el total es la suma de las líneas».
- Un **repositorio** (*repository*) es la colección que guarda y devuelve agregados enteros, uno por agregado: `RepositorioPedidos` devuelve un `Pedido` con sus líneas, nunca una línea suelta. El patrón a fondo, con su compañero Unit of Work, está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html).

El objeto de valor `Dinero` muestra también por qué el dinero no va en `float`: se niega a nacer de uno.

```
@dataclass(frozen=True)
class Dinero:
    monto: Decimal
    moneda: str = "USD"

    def __post_init__(self) -> None:
        if isinstance(self.monto, float):
            raise TypeError("El dinero no se crea desde un float: usa texto o Decimal, como Dinero('13.90').")
        object.__setattr__(self, "monto", Decimal(self.monto).quantize(CENTAVO))

    def __add__(self, otro: "Dinero") -> "Dinero":
        if otro.moneda != self.moneda:
            raise MonedasDistintas(f"No se suman {self.moneda} y {otro.moneda}.")
        return Dinero(self.monto + otro.monto, self.moneda)
```

Y el agregado, con la regla de cancelar y el **evento de dominio** (*domain event*) que produce, un hecho del negocio escrito en pasado:

```
def cancelar(self, ahora: datetime) -> PedidoCancelado:
    if self.estado not in CANCELABLES:
        raise PedidoNoCancelable(f"El pedido {self.pedido_id} está {self.estado} y ya no se puede cancelar; …")
    reembolso = self.total if self.estado == "pagado" else None
    self.estado = "cancelado"
    self.cancelado_en = ahora
    return PedidoCancelado(self.pedido_id, ahora, reembolso)
```

*Diagrama: **El agregado Pedido y sus piezas.** Un borde grueso rodea al agregado. Adentro, la raíz `Pedido` (entidad, identidad: `pedidoId` 60234) con sus métodos `agregar_linea()` y `cancelar()`; debajo, una `LineaPedido` (entidad interna: la línea 1 de 2, «Cafetera modelo A», cantidad 1) que solo se alcanza a través de la raíz, y dos objetos de valor `Dinero`: 22,90 USD como precio unitario de esa línea y 90,80 USD como total. Afuera del borde, a la izquierda, el `RepositorioPedidos` con una flecha «guarda y devuelve el agregado entero»; a la derecha, `cancelar()` emite el evento `PedidoCancelado(60234, 18:30, reembolso 90,80)`, que sale del borde hacia «otros contextos (capítulo 6)». Arriba, `clienteId 1042` dentro del pedido: los otros agregados se nombran por su identificador, no se contienen.* ([ver el diagrama](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html#05-diagrama-6))

Dos reglas prácticas de Vaughn Vernon, en *Implementing Domain-Driven Design* (2013), ayudan a dibujar los agregados: **agregados pequeños**, y **los otros agregados se referencian por su identificador**. El pedido guarda `cliente_id = 1042`, no un objeto `Cliente` con todo adentro: así cambiar el correo de Renata no obliga a cargar ni a bloquear sus pedidos. Y una transacción cambia un solo agregado; si cancelar el pedido tiene que producir un reembolso en pagos, eso viaja como evento, no dentro de la misma transacción. Cuando falta un lugar natural para una regla que involucra a varios agregados, DDD propone un **servicio de dominio** (*domain service*), que también trata el capítulo 7.

## Cuándo conviene cada una, según los lineamientos de referencia: VSA para servicios nuevos, hexagonal para núcleos transaccionales complejos y limpia básica para proyectos medianos

Con «cancelar pedido» escrito tres veces, la comparación tiene números: limpia básica tocó 4 archivos, hexagonal 9 y VSA 2. Ninguna cifra es buena o mala por sí misma; dice qué cobra cada arquitectura y qué entrega a cambio.

|  | Limpia básica | Hexagonal | Vertical Slice |
|---|---|---|---|
| Organiza por | anillos (entidades, casos de uso, adaptadores) | puertos y adaptadores alrededor del dominio | funcionalidad, de la ruta a la base |
| «Cancelar pedido» tocó | 4 archivos (0 nuevos) | 9 archivos (1 nuevo) | 2 archivos (1 nuevo) |
| La regla vive en | la entidad | el agregado | la rebanada, junto al SQL |
| Cambiar de base | un adaptador | un adaptador, sin tocar el dominio | cada rebanada que use la base |
| Lo que cobra | algo de ceremonia en cada caso de uso | más archivos e interfaces por funcionalidad | duplicación entre rebanadas, decisiones caso a caso |
| Brilla cuando | el dominio tiene algunas reglas y el equipo es mediano | las reglas son muchas, críticas y duran años | las funcionalidades son muchas e independientes |

Algunos lineamientos de referencia del área resumen esa tabla en una recomendación de partida:

- **VSA para servicios nuevos.** Al empezar, todavía no se sabe qué reglas se repiten ni dónde estarán las abstracciones buenas. Las rebanadas permiten avanzar rápido sin inventarlas antes de tiempo, y cada una puede crecer por dentro cuando lo necesite.
- **Hexagonal para núcleos transaccionales complejos.** Donde las reglas son muchas, el dinero está en juego y el código vive años (cobros, reembolsos, conciliaciones con la pasarela), el costo de los puertos se paga solo: el dominio se prueba sin infraestructura, la Pasarela Ejemplo se reemplaza por un doble en las pruebas y, el día que cambie de proveedor, se escribe un adaptador nuevo.
- **Limpia básica para proyectos medianos.** Entre los dos extremos, cuatro archivos por anillo dan la regla de dependencia y las pruebas sin infraestructura sin multiplicar las carpetas.

No son excluyentes. Un servicio organizado en rebanadas puede tener una rebanada cuyo interior sea hexagonal (por ejemplo, «cobrar pedido», con el puerto hacia la pasarela), y un monolito modular del capítulo 4 puede usar una arquitectura distinta en cada módulo. Y la elección, con sus razones y sus consecuencias, merece quedar escrita en un ADR, como enseña [Ingeniería de software, cap. 9](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html).

> **En la práctica.** En los equipos, estas arquitecturas casi nunca se ven puras. Lo que se ve son sus huellas: una carpeta `domain` o `dominio` que no importa nada del framework (y una prueba de arquitectura con import-linter o ArchUnit que lo hace cumplir), interfaces de repositorio declaradas junto a los casos de uso, una raíz de composición en el arranque de la aplicación o el contenedor de inyección del framework haciendo ese papel, adaptadores en memoria para las pruebas, y carpetas por funcionalidad en los servicios nuevos. El error más común es el opuesto al del capítulo 4: aplicar hexagonal con todas sus capas a un servicio de tres consultas, donde cada funcionalidad cuesta nueve archivos y no protege nada que valga la pena. La pregunta útil antes de elegir es la del capítulo: ¿dónde está la regla que más le importa al negocio, y qué tan fácil es probarla sola?

## Lo que te llevas

**El dominio no depende de nada; todo lo demás depende del dominio.** El problema era la regla de negocio enterrada entre la ruta, el SQL y el JSON: imposible de probar sin una base, atada a una tecnología y condenada a copiarse. La arquitectura limpia la saca al centro y fija la regla de dependencia: las flechas solo apuntan hacia adentro, y el caso de uso declara las interfaces que un adaptador de afuera implementa. La hexagonal dice lo mismo con puertos y adaptadores, y muestra su valor al cambiar SQLite por memoria sin tocar el dominio. Vertical Slice corta en sentido contrario, por funcionalidad, y por eso «cancelar pedido» le costó 2 archivos contra 4 y 9, a cambio de decidir caso a caso qué se comparte. DDD le pone nombre al centro: un lenguaje ubicuo, contextos delimitados donde cada palabra significa una sola cosa, y entidades, objetos de valor, agregados con sus invariantes, repositorios y eventos. En el capítulo siguiente, esos contextos se vuelven servicios separados que se hablan por la red.

## Pruébate

### Pruébate

- **¿Qué dice la regla de dependencia de la arquitectura limpia?**
  Respuesta: Que las dependencias del código fuente solo apuntan hacia adentro: un anillo interior (entidades, casos de uso) no nombra nada de uno exterior (adaptadores, frameworks, base de datos).
- **Si el caso de uso necesita guardar y no puede importar el repositorio SQLite, ¿cómo lo hace?**
  Respuesta: Declara la interfaz que necesita (un `Protocol` con `buscar` y `guardar`) y la raíz de composición le entrega por el constructor un adaptador que la implementa. Es la inversión de dependencias.
- **¿Qué diferencia hay entre un puerto de entrada y uno de salida?**
  Respuesta: El de entrada es lo que la aplicación ofrece y lo llaman los adaptadores que la manejan (HTTP, la línea de comandos); el de salida es lo que la aplicación necesita y lo implementan los adaptadores manejados (la base, el reloj).
- **¿Por qué «cancelar pedido» tocó 2 archivos en VSA y 9 en hexagonal?**
  Respuesta: Porque VSA agrupa todo lo de una funcionalidad en su rebanada (un archivo nuevo y el registro de rutas), mientras hexagonal reparte la funcionalidad en dominio, puertos, servicio y cada adaptador. Hexagonal cobra más archivos y entrega un dominio que se prueba solo y adaptadores intercambiables.
- **¿Qué distingue a una entidad de un objeto de valor?**
  Respuesta: La entidad se reconoce por su identidad aunque cambien sus datos (el pedido 60234); el objeto de valor, por lo que vale, sin identidad y sin cambiar (dos `Dinero("90.80")` son iguales).
- **¿Para qué sirve que el agregado tenga una raíz?**
  Respuesta: Para que sea la única puerta de entrada y pueda proteger las invariantes: las líneas de un pedido solo se agregan a través de `Pedido`, que se niega si el pedido ya fue pagado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una capa anticorrupción (*anticorruption layer*) en DDD y cuándo se pone entre dos contextos?
   Pista: busca «anticorruption layer Evans context map».
2. ¿Qué relaciones entre contextos nombra el mapa de contextos de DDD, como cliente-proveedor, conformista o núcleo compartido?
   Pista: busca «context mapping patterns DDD».
3. ¿Qué propone el *event storming* de Alberto Brandolini para descubrir los eventos y los contextos de un dominio?
   Pista: busca «EventStorming Brandolini».
4. ¿Qué es un modelo de dominio anémico (*anemic domain model*) y por qué Fowler lo considera un antipatrón?
   Pista: busca «AnemicDomainModel Fowler 2003».
5. ¿Cómo funciona un mediador como el de las rebanadas en .NET y qué críticas recibe?
   Pista: busca «mediator pattern vertical slice MediatR».

## Para saber más

### Para saber más

- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) · Robert C. Martin (2012): los círculos y la regla de dependencia, en inglés
- [Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/) · el artículo original de Alistair Cockburn (2005) sobre puertos y adaptadores, en inglés
- [Vertical Slice Architecture](https://www.jimmybogard.com/vertical-slice-architecture/) · Jimmy Bogard (2018), en inglés
- [The Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) · Jeffrey Palermo (2008), la primera parte de la serie, en inglés
- [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html) · Martin Fowler sobre los contextos delimitados de DDD, en inglés
- [DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html) · Martin Fowler sobre los agregados y sus raíces, en inglés
