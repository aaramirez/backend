---
titulo: "Persistencia: SQL, ORM y migraciones"
curso: "Backend y APIs"
posicion: "Capítulo 09 de 25"
url: https://aaramirez.github.io/backend/09-persistencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Persistencia: SQL, ORM y migraciones

*En el capítulo anterior quedó claro que, en un servicio real, el tiempo casi nunca se va en el framework sino en la base de datos. Este capítulo baja a esa capa desde el código: la misma consulta de los pedidos de Renata Ortiz escrita con SQL a mano, con un query builder y con un ORM; Active Record frente a Data Mapper; migraciones versionadas que llevan el esquema de una versión a otra sin perder datos; transacciones desde el código, con la venta perdida que aparece cuando dos peticiones compran el último parlante a la vez; el problema N+1, que convierte una lista de 50 pedidos en 51 consultas; el pool de conexiones y por qué más conexiones no siempre es mejor; y cuándo un almacén NoSQL encaja en un servicio. Todo con SQLite, que viene con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/09-persistencia.html.

## SQL a mano, *query builders* y ORM

El servicio de pedidos de Diego Paz guarda todo en una base relacional: las tablas `clientes`, `productos`, `pedidos`, `detalle_pedido` y `pagos` de Tienda Ejemplo, más el `inventario` que agregó el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html). En el proyecto, la base es **SQLite**, un motor que vive en un solo archivo y viene incluido en Python; en producción sería PostgreSQL, MySQL o SQL Server, en otra máquina. El SQL a fondo (consultas, reuniones, índices, cómo se ejecuta una consulta por dentro) es de [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html). Este capítulo trata de lo que pasa del lado del código: cómo se escribe la consulta, quién la arma y cuántas veces se ejecuta.

> **Imagínalo así.** Pedir un libro en una biblioteca se puede hacer de tres maneras. Llenas tú mismo la ficha de préstamo, campo por campo, con el código exacto del estante. Usas un formulario con casillas que te obliga a no olvidar ningún dato. O le pides al bibliotecario «el libro de cocina que leí el mes pasado» y él se encarga del resto. Cuanto más delegas, más cómodo es, y menos sabes qué ficha se llenó en tu nombre.

Las tres formas existen en todos los lenguajes. Toma una consulta concreta, la de la pantalla «mis compras» de Renata Ortiz: sus pedidos entregados o pagados, del más nuevo al más viejo.

**SQL a mano.** El programa escribe la consulta como texto y le pasa los valores aparte, como **parámetros** (*parameters*), marcados con `?` (o `%s`, o `:nombre`, según la biblioteca):

```
sql = ("SELECT pedido_id, creado_en, estado FROM pedidos"
       " WHERE cliente_id = ? AND estado IN (?, ?) ORDER BY creado_en DESC")
con.execute(sql, (1042, "entregado", "pagado"))
```

Es la forma con más control: se ve exactamente lo que va a la base. Su costo es que el SQL queda en cadenas de texto que el editor no revisa, y que armar consultas variables (un filtro opcional, un orden que elige el usuario) obliga a concatenar pedazos. Ahí aparece el error más caro de todos: pegar un valor del usuario dentro del texto (`f"... WHERE estado = '{estado}'"`) en lugar de pasarlo como parámetro. Eso abre la puerta a la **inyección SQL** (*SQL injection*), el ataque que [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html) explica desde el lado del atacante. La regla es simple: los valores van siempre como parámetros; el motor los trata como datos, nunca como SQL.

**Un *query builder*** (constructor de consultas) arma el SQL con llamadas a funciones. El proyecto trae uno mínimo, de unas cuarenta líneas, para verlo por dentro:

```
sql, params = (Consulta("pedidos").select("pedido_id", "creado_en", "estado")
               .where("cliente_id", 1042).where("estado", ["entregado", "pagado"])
               .order_by("creado_en DESC").sql())
```

Genera exactamente el mismo texto y los mismos parámetros que la versión a mano. La ventaja es que un filtro opcional es un `if` que agrega un `.where(...)`, y que los parámetros se manejan solos. En el mercado están Knex y Kysely en JavaScript y TypeScript, jOOQ en Java, el *Query Builder* de Laravel y SQLAlchemy Core en Python.

**Un ORM** (*Object-Relational Mapper*, mapeador objeto-relacional) va un paso más allá: el programa declara clases que corresponden a las tablas, y el ORM traduce entre objetos y filas. En el proyecto, con **SQLAlchemy 2**:

```
class Pedido(Base):
    __tablename__ = "pedidos"
    pedido_id: Mapped[int] = mapped_column(primary_key=True)
    cliente_id: Mapped[int] = mapped_column(ForeignKey("clientes.cliente_id"))
    estado: Mapped[str]
    lineas: Mapped[list[LineaPedido]] = relationship(back_populates="pedido")

consulta = (select(Pedido.pedido_id, Pedido.creado_en, Pedido.estado)
            .where(Pedido.cliente_id == 1042, Pedido.estado.in_(["entregado", "pagado"]))
            .order_by(Pedido.creado_en.desc()))
```

El ORM agrega lo que ninguna de las otras dos formas tiene: relaciones navegables (`pedido.lineas`), objetos que se guardan solos al confirmar (la Unit of Work del capítulo 7 viene incluida en la `Session`) y migraciones generadas a partir de las clases. Los más conocidos son Hibernate y JPA en Java, Entity Framework Core en C#, el ORM de Django y SQLAlchemy en Python, Active Record en Rails, Eloquent en Laravel, y Prisma, TypeORM y Drizzle en TypeScript.

*Diagrama: **Tres maneras de escribir la misma consulta.** Tres columnas, de izquierda a derecha: SQL a mano, *query builder* y ORM. Arriba de cada una, cómo se escribe la consulta de los pedidos de Renata. Abajo, el SQL que llega a la base: idéntico en las tres, `SELECT … FROM pedidos WHERE cliente_id = ? AND estado IN (?, ?) ORDER BY creado_en DESC`, con los parámetros aparte. Debajo de las columnas, una flecha de doble punta: hacia la izquierda, «más control y más SQL a la vista»; hacia la derecha, «más comodidad y más SQL escondido». A la derecha, una nota: el ORM trae relaciones, Unit of Work y migraciones; también puede generar consultas que nadie pidió.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-1))

El precio del ORM es que esconde el SQL, y lo que no se ve no se revisa. Ted Neward llamó en 2006 a la distancia entre los objetos y las tablas «el Vietnam de la informática», y la expresión técnica que se usa es **desajuste de impedancia objeto-relacional** (*object-relational impedance mismatch*): los objetos se navegan de referencia en referencia, las tablas se consultan por conjuntos, y traducir uno al otro sin cuidado produce consultas de más. La sección sobre N+1 lo muestra con cifras. Por eso, el patrón de este capítulo no es «usa ORM» ni «no lo uses», sino **mirar siempre el SQL que se ejecuta**.

### Práctica (en la terminal): La misma consulta de tres maneras

Vas a correr la consulta de los pedidos de Renata con SQL a mano y con el *query builder*, y después instalar SQLAlchemy para verla con el ORM. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la instalación está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html)). Desde la carpeta `pedidos-ejemplo`:

```
python -m cap09_persistencia.tres_formas
pip install -r cap09_persistencia/requisitos.txt
python -m cap09_persistencia.tres_formas
```

1. En la primera corrida, compara el SQL de «SQL a mano» y de «Query builder», y sus parámetros.
2. La sección «ORM» dice que SQLAlchemy no está instalado. Instálalo con la segunda línea y corre otra vez.
3. Abre `cap09_persistencia/tres_formas.py` y mira la clase `Consulta`: cada método devuelve una consulta nueva.

**Qué observar:** las tres formas encuentran `25 pedidos` y empiezan por los mismos tres (`70026`, `70024`, `70022`). El SQL a mano y el del *query builder* son idénticos, con los parámetros `[1042, 'entregado', 'pagado']` aparte. El del ORM es el mismo con el nombre de la tabla delante de cada columna (`pedidos.pedido_id`) y los mismos `?`. Ninguno lleva los valores pegados en el texto. La base del capítulo es una muestra con 50 pedidos: el 59521 de siempre y 49 inventados con una regla fija, del 70001 al 70049.

## *Active Record* frente a *Data Mapper*

Los ORM siguen uno de dos patrones que Martin Fowler describió en *Patterns of Enterprise Application Architecture* (2002), y la diferencia define cómo se ve el código de todo el servicio.

> **Imagínalo así.** Piensa en dos formas de llevar la ropa a la lavandería. En una, cada prenda sabe ir sola a la lavandería y volver: tiene una etiqueta con instrucciones y se las arregla. En la otra, las prendas no saben nada; hay una persona encargada que las recoge, sabe cómo lavar cada una y las devuelve dobladas. La primera es más simple mientras tengas pocas prendas; la segunda permite cambiar de lavandería sin tocar la ropa.

En **Active Record** (*registro activo*), el objeto sabe guardarse y buscarse a sí mismo: la clase `Pedido` tiene los datos de una fila y, además, métodos como `guardar()` y `buscar(id)`. Es el patrón de Rails (que le da nombre a su ORM), de Eloquent en Laravel y, en buena medida, del ORM de Django (`Pedido.objects.get(pk=59521)`, `pedido.save()`). El proyecto trae uno en miniatura:

```
PedidoAR.conexion = con
pedido = PedidoAR.buscar(59521)        # la clase sabe consultar
pedido.estado = "devuelto"
pedido.guardar()                        # el objeto sabe escribirse
```

En **Data Mapper** (*mapeador de datos*), el objeto del dominio no sabe nada de la base, y un objeto aparte, el mapeador, lo traduce a filas y de vuelta. Es el patrón de Hibernate, de Entity Framework Core y de la `Session` de SQLAlchemy, y es lo que hizo a mano el repositorio `PedidosSQLite` del [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html): el `Pedido` de `dominio.py` es una *dataclass* sin una sola línea de SQL.

*Diagrama: **Active Record y Data Mapper.** A la izquierda, Active Record: una sola caja `PedidoAR` con dos mitades, arriba los datos (`pedido_id`, `estado`, `canal`) y abajo los métodos de la base (`buscar()`, `guardar()`); una flecha directa de la caja a la tabla `pedidos`. A la derecha, Data Mapper: la caja `Pedido` solo con datos y reglas (`total`), sin flecha a la base; en el medio, la caja `PedidosSQLite` (el mapeador) con flechas hacia el objeto y hacia las tablas `pedidos` y `detalle_pedido`. Debajo de cada lado, dónde se usa: Rails, Laravel y Django a la izquierda; Hibernate, Entity Framework Core y SQLAlchemy a la derecha.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-2))

¿Cuál conviene? Active Record es más corto y encaja bien cuando cada tabla es una entidad con pocas reglas. Su costo aparece cuando el dominio crece: las reglas quedan mezcladas con la persistencia, y probar una regla exige una base de datos. Data Mapper pide más código, pero deja el dominio limpio, que es lo que buscan las arquitecturas del [capítulo 5](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html). Una regla práctica: si tu servicio es casi un CRUD, Active Record es productivo; si tiene un núcleo de reglas como la del inventario, Data Mapper (o un repositorio delante del Active Record) evita que el negocio quede enterrado en el ORM.

## Migraciones versionadas

El esquema de la base cambia con el servicio: una columna nueva, un índice, una tabla. En la computadora de Diego basta con borrar la base y crearla de nuevo; en producción hay sesenta mil pedidos que no se pueden perder. Una **migración** (*migration*) es un cambio del esquema escrito como un archivo con número de versión, que se aplica una sola vez, en orden, en cada ambiente.

> **Imagínalo así.** Es como el control de cambios de un plano de una casa que ya está habitada. Nadie demuele la casa para agregar una ventana: se anota «cambio 3: abrir una ventana en la cocina», se ejecuta, y en la carpeta del plano queda registrado qué cambios ya se hicieron. Si mañana llega un albañil nuevo, mira la carpeta y sabe exactamente desde dónde seguir.

El proyecto trae cuatro migraciones y un migrador mínimo, `migrar.py`, que hace lo mismo que Alembic, Flyway, Liquibase o las migraciones de Django y Rails, en pequeño:

- `0001_crear_tablas.sql` crea las cinco tablas de la tienda;
- `0002_crear_inventario.sql` agrega `inventario`;
- `0003_indice_pedidos_por_cliente.sql` crea un índice para la consulta de «mis compras»;
- `0004_agregar_actualizado_en.sql` agrega la columna `actualizado_en` a `pedidos` y la rellena.

El migrador guarda en una tabla, `version_esquema`, qué versiones se aplicaron, cuándo y con qué **suma de verificación** (*checksum*) SHA-256 del archivo. Cada vez que corre, aplica en orden las que falten. Tres reglas de oro, que todas las herramientas comparten:

1. **Una migración aplicada no se edita.** Si el archivo `0002` cambia después de haberse aplicado en producción, los ambientes quedan distintos sin que nadie lo note. El migrador compara la suma y se niega a seguir; Flyway hace lo mismo. Para corregir algo, se escribe la `0005`.
2. **Cada migración es todo o nada.** El migrador aplica cada archivo dentro de una transacción. SQLite y PostgreSQL permiten deshacer también los `CREATE` y los `ALTER`; MySQL no, y por eso allí una migración a medias exige limpieza manual.
3. **El código y el esquema conviven un rato.** Durante un despliegue hay instancias viejas y nuevas corriendo a la vez. Por eso la `0004` *agrega* una columna que admite vacíos y la rellena, sin borrar ni renombrar nada: el código viejo la ignora y el nuevo la usa. Volverla obligatoria o borrar lo viejo es otra migración, en otro despliegue. A esta forma de cambiar en pasos se la llama **expandir y contraer** (*expand and contract*, o *parallel change*).

*Diagrama: **Las migraciones y sus versiones.** Arriba, una línea de tiempo con cuatro hitos: `0001` crear tablas, `0002` inventario, `0003` índice, `0004` agregar `actualizado_en`, cada uno con su suma SHA-256 abreviada. Debajo, tres ambientes como carriles: la computadora de Diego, ya en la `0004`; pruebas, en la `0003`; producción, en la `0002`. Cada carril muestra su tabla `version_esquema` con las filas aplicadas. Flechas punteadas indican que `migrar` lleva cada carril hasta la última versión, una migración a la vez y cada una en su transacción. A la derecha, un recuadro naranja: si alguien edita `0002` después de aplicada, la suma no coincide y el migrador se detiene.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-3))

### Práctica (en la terminal): Lleva una base nueva a la última versión, en dos pasos

Vas a crear un archivo SQLite vacío, aplicar solo las dos primeras migraciones, mirar el estado y luego aplicar el resto. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap09_persistencia.migrar tienda-cap09.db --hasta 2
python -m cap09_persistencia.migrar tienda-cap09.db --estado
python -m cap09_persistencia.migrar tienda-cap09.db
python -m cap09_persistencia.migrar tienda-cap09.db
```

1. Lee qué dice cada corrida en la línea «Aplicadas ahora».
2. Abre `cap09_persistencia/migraciones/0004_agregar_actualizado_en.sql` y agrega un espacio al final de la última línea. Guarda y corre otra vez la tercera línea.
3. Deshaz el cambio y borra el archivo `tienda-cap09.db`.

**Qué observar:** la primera corrida dice `Aplicadas ahora: 0001, 0002` y deja la `0003` y la `0004` como `pendiente`. La tercera aplica `0003, 0004`, y la cuarta dice `ninguna`: correr el migrador dos veces no hace daño, porque la tabla `version_esquema` recuerda lo hecho. En el paso 2, el migrador se detiene con `MigracionModificada: la migración 0004_agregar_actualizado_en cambió después de aplicarse`: un espacio basta para cambiar la suma SHA-256.

## Transacciones desde el código y niveles de aislamiento (la teoría está en Bases de datos)

La Unit of Work del capítulo 7 ya usa una **transacción** (*transaction*): un grupo de operaciones que se confirma o se deshace entero. Lo que falta ver es qué pasa cuando **dos** transacciones tocan los mismos datos al mismo tiempo, que en un servidor con muchas peticiones simultáneas pasa todos los días. Las propiedades ACID, los niveles de aislamiento en teoría y cómo los implementa un motor por dentro son de [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html); aquí, sus consecuencias en el código.

Quedan 3 Parlantes modelo D. Dos peticiones compran uno cada una, casi al mismo tiempo, con dos conexiones distintas. La forma ingenua lee el inventario, resta en Python y escribe el número. `transacciones.py` escribe el intercalado paso a paso para que siempre ocurra igual:

```
== Leer, restar en Python y escribir ==
  A lee 3
  B lee 3
  A escribe 2
  B escribe 2
  quedan 2 (deberían quedar 1)
```

Es una **actualización perdida** (*lost update*): la escritura de B pisó la de A, y la tienda vendió dos parlantes descontando uno. Hay tres formas de evitarla, de la más simple a la más general.

- **Que la base haga la cuenta.** `UPDATE inventario SET disponible = disponible - 1 WHERE producto_id = 88 AND disponible >= 1` lee y escribe en una sola sentencia atómica, y la condición impide bajar de cero. Es lo que hace el `descontar()` del capítulo 7, y en el proyecto deja `quedan 1`.
- **Bloquear antes de leer.** En SQLite, `BEGIN IMMEDIATE` toma el permiso de escritura al empezar la transacción: B ni siquiera puede abrir la suya (`database is locked`) hasta que A confirma, y al reintentar lee 2 y deja 1. En PostgreSQL y MySQL se bloquea por fila con `SELECT … FOR UPDATE`. Es el **bloqueo pesimista** (*pessimistic locking*).
- **Detectar el choque al escribir.** Cada fila lleva una columna de versión; la escritura dice `… WHERE producto_id = 88 AND version = 7`, y si otra transacción ya la cambió, no actualiza ninguna fila y el código reintenta. Es el **bloqueo optimista** (*optimistic locking*), el que usan JPA con `@Version` y Entity Framework Core con sus *concurrency tokens*.

*Diagrama: **La venta que se pierde.** Tres carriles verticales: la petición A, la base y la petición B; el tiempo corre hacia abajo. ① A lee `disponible = 3`. ② B lee `disponible = 3`. ③ A escribe `2`. ④ B escribe `2`, en naranja, pisando la escritura de A. Al pie del carril de la base, «quedan 2; se vendieron 2». A la derecha, dos versiones corregidas en miniatura: con una sentencia atómica (`disponible = disponible - 1`) quedan 1; con `BEGIN IMMEDIATE`, B espera hasta que A confirma, relee 2 y deja 1.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-4))

¿Y los **niveles de aislamiento** (*isolation levels*)? Son la respuesta de cada motor a la pregunta «¿qué ve una transacción de lo que hacen las demás mientras corre?». El estándar SQL define cuatro: *read uncommitted*, *read committed*, *repeatable read* y *serializable*, de menos a más estrictos. Desde el código, lo práctico es saber tres cosas. Primero, **el valor por defecto cambia de motor a motor**: PostgreSQL, SQL Server y Oracle usan *read committed*; MySQL con InnoDB, *repeatable read*; SQLite serializa las escrituras. Con *read committed*, la actualización perdida de arriba ocurre igual, porque cada sentencia ve lo último confirmado. Segundo, se elige por conexión o por transacción: `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE` en SQL, `isolation_level="SERIALIZABLE"` al crear el motor en SQLAlchemy, `@Transactional(isolation = Isolation.SERIALIZABLE)` en Spring. Tercero, los niveles más estrictos no bloquean más: hacen fallar más. En *serializable*, PostgreSQL aborta una de las dos transacciones que chocan con un error de serialización, y **el código tiene que estar listo para reintentar**. Por eso la sentencia atómica, cuando alcanza, sigue siendo la mejor opción.

Un detalle de Python: `sqlite3` abre transacciones por su cuenta antes de cada `INSERT` o `UPDATE`, salvo con `isolation_level=None`, que es lo que usa el proyecto para que cada `BEGIN` y cada `COMMIT` estén a la vista.

## El problema N+1 y la carga anticipada

La pantalla de administración de la tienda lista los últimos 50 pedidos con sus líneas. Diego la escribe con el ORM en cinco líneas y la prueba con tres pedidos. En producción, tarda varios segundos.

> **Imagínalo así.** Es como hacer las compras de la semana yendo al supermercado una vez por producto: sales, compras el pan, vuelves; sales, compras la leche, vuelves. Cada viaje es corto, pero cincuenta viajes cortos suman una tarde. Lo sensato es llevar la lista completa y hacer un solo viaje, o dos si una tienda no tiene algo.

El **problema N+1** (*N+1 query problem*) es eso: una consulta trae N filas (los pedidos) y, después, el código hace una consulta más por cada una (las líneas de ese pedido). Con 50 pedidos son 51 consultas. Con un ORM ocurre sin escribir ningún bucle sospechoso, porque la relación `pedido.lineas` se carga de forma **perezosa** (*lazy loading*): recién cuando el código la toca, el ORM sale a buscarla.

```
pedidos = sesion.scalars(select(Pedido)).all()     # 1 consulta
for p in pedidos:
    print(p.pedido_id, len(p.lineas))               # 1 consulta por pedido: 50 más
```

La corrección se llama **carga anticipada** (*eager loading*): decirle al ORM, antes de consultar, que también traiga las líneas. Hay dos maneras, y casi todos los ORM ofrecen las dos:

- **Con un JOIN**: una sola consulta que trae cada pedido repetido en cada una de sus líneas. En SQLAlchemy, `joinedload`; en Django, `select_related` (para claves foráneas); en Entity Framework Core, `Include`; en JPA, `JOIN FETCH`.
- **Con un IN**: dos consultas, los pedidos y luego todas sus líneas de una vez con `WHERE pedido_id IN (…)`. En SQLAlchemy, `selectinload`; en Django, `prefetch_related`; en Rails, `includes` elige entre las dos.

*Diagrama: **Cincuenta y una consultas o una sola.** Dos participantes, el servicio y la base, con el tiempo hacia abajo, en tres columnas. Perezosa: ① un `SELECT` de pedidos y después una escalera de 50 flechas cortas, cada una con su ida y vuelta por la red; al pie, «51 consultas, 101 líneas, 50 pedidos». Con JOIN: una sola flecha con `SELECT … LEFT JOIN detalle_pedido` que trae 101 filas, con los datos del pedido repetidos; al pie, «1 consulta». Con IN: dos flechas, los pedidos y `… WHERE pedido_id IN (59521, 70001, …)`; al pie, «2 consultas». A la derecha, una barra: con 2 ms de ida y vuelta por consulta, la perezosa pasa 102 ms solo esperando la red; la de JOIN, 2 ms.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-5))

En SQLite en memoria la diferencia casi no se nota, y por eso el problema pasa las pruebas en la computadora de Diego. En producción, cada consulta cruza la red, y se paga la **latencia de ida y vuelta** (*round-trip time*) de cada una. El laboratorio deja cambiar las tres cosas que importan: la estrategia, cuántos pedidos y cuánto tarda cada viaje.

> **Laboratorio interactivo: El problema N+1 en vivo: lista 50 pedidos con sus líneas y cuenta las consultas**
>
> Elige la estrategia (perezosa, con JOIN o con IN), cuántos pedidos se listan y dónde está la base (en el mismo proceso, en la misma red o en otra zona). El laboratorio dibuja un cuadradito por cada consulta, muestra las primeras del registro, y calcula cuántas filas viajan y cuánto tiempo se va solo en idas y vueltas. Empieza con 50 pedidos, la base en otra zona y la estrategia perezosa.
>
> Simulación con la muestra de `cap09_persistencia/muestra.py`: el pedido 59521 y pedidos inventados del 70001 en adelante, con 2, 3 o 1 líneas en ciclo (con 50 pedidos, 101 líneas). Las consultas son las de `n_mas_1.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/09-persistencia.html#09-lab-1

¿Siempre JOIN, entonces? No. El JOIN trae los datos del pedido repetidos en cada línea: con muchas líneas por pedido, o con dos relaciones a la vez (líneas y pagos), las filas se multiplican y el JOIN se vuelve más lento que dos consultas. Por eso muchos equipos usan IN por defecto para las colecciones y JOIN para las relaciones de una sola fila (el cliente de cada pedido). Lo que nunca conviene es no saber cuántas consultas hace una pantalla. Hay herramientas que las cuentan: Bullet en Rails, la barra de depuración de Django, el registro de consultas de cualquier ORM (`echo=True` en SQLAlchemy) y, en el proyecto, `ContadorDeConsultas`, que usa `set_trace_callback` de `sqlite3` para anotar cada sentencia. El mismo problema aparece en GraphQL, donde lo resuelve DataLoader, como cuenta el [capítulo 19](https://aaramirez.github.io/backend/19-otras-formas-de-api.html).

### Práctica (en la terminal): Cuenta las consultas de las tres estrategias

Vas a listar los 50 pedidos de la muestra con sus líneas de tres maneras con SQL a mano, y después con las estrategias de carga de SQLAlchemy. Necesitas el proyecto con su entorno virtual activado y SQLAlchemy instalado (la práctica de la primera sección). Desde la carpeta `pedidos-ejemplo`:

```
python -m cap09_persistencia.n_mas_1
python -m cap09_persistencia.n_mas_1 --orm
python -m cap09_persistencia.n_mas_1 --pedidos 200
```

1. Anota las consultas de cada estrategia en la primera corrida.
2. En la segunda, compara las del ORM con las de SQL a mano.
3. En la tercera, mira cómo crecen las consultas y los milisegundos con 200 pedidos.

**Qué observar:** con 50 pedidos, la estrategia perezosa hace `51 consultas`, la de JOIN `1 consulta` y la de IN `2 consultas`, y las tres traen los mismos `50 pedidos · 101 líneas`. SQLAlchemy da lo mismo: `perezosa 51`, `selectin 2`, `joined 1`; la carga perezosa del ORM es el N+1 sin un solo bucle escrito por ti. Con 200 pedidos, la perezosa sube a `201 consultas` y las otras dos no cambian. Los milisegundos son pequeños porque SQLite está en el mismo proceso; multiplica las consultas por 2 ms para imaginar una base en otra máquina.

## *Connection pooling*: cuántas conexiones y por qué

Abrir una conexión a PostgreSQL o MySQL no es gratis: socket, TLS, autenticación y un proceso o hilo nuevo en el servidor. Puede tardar más que la consulta misma. Por eso ningún servicio serio abre una conexión por petición.

> **Imagínalo así.** Una empresa de taxis no compra un auto cada vez que alguien pide un viaje ni lo vende al terminar. Tiene una flota fija: cuando llega un pedido, sale el primer auto libre; si están todos ocupados, el pedido espera un poco. Tener pocos autos deja clientes esperando; tener demasiados no sirve si las calles ya están atascadas.

Un **pool de conexiones** (*connection pool*) es esa flota: abre un número fijo de conexiones al arrancar y las presta. Cada petición pide una, la usa y la devuelve; si no hay ninguna libre, espera en fila hasta un tiempo máximo y, si no consigue, falla (en la API sería un 503). El proyecto trae uno de verdad, `PoolDeConexiones`, de unas treinta líneas, con una cola de Python, un tiempo de espera y un detalle importante: al devolver una conexión, deshace cualquier transacción que haya quedado abierta, para que nadie reciba una conexión a medias. En el mercado, HikariCP es el pool por defecto de Spring Boot (con 10 conexiones si no se configura otra cosa), SQLAlchemy trae `QueuePool` (5 conexiones más 10 de desborde), y PgBouncer es un pool externo que se pone delante de PostgreSQL para que muchas instancias compartan pocas conexiones.

¿Cuántas conexiones? La intuición dice «muchas, para que nadie espere», y la intuición se equivoca. La base de datos tiene un número limitado de núcleos y de discos; si se le mandan más consultas a la vez de las que puede procesar, no las termina antes, sino que las reparte y cada una tarda más, con más cambios de contexto y más bloqueos. La página «About Pool Sizing» de HikariCP lo resume con una fórmula que viene de la comunidad de PostgreSQL: un buen punto de partida es **conexiones = núcleos × 2 + discos efectivos**, y casi siempre el número correcto es más chico de lo que la gente cree. Además, PostgreSQL acepta 100 conexiones por defecto, y diez instancias del servicio con un pool de 20 cada una ya se pasan.

*Diagrama: **El pool entre el servicio y la base.** A la izquierda, las peticiones que llegan al servicio, como flechas que entran a una fila de espera con un reloj que marca el máximo de 1.000 ms. En el centro, el pool con 5 conexiones: tres ocupadas (en naranja, cada una con su consulta) y dos libres (en verde). A la derecha, la base de datos con 8 núcleos dibujados como casillas. Debajo, dos situaciones: con 5 conexiones y 200 peticiones por segundo, la fila crece (espera media 234 ms); con 30 conexiones y 400 por segundo, nadie se rinde, pero la espera sigue alta (446 ms de media) porque los 8 núcleos están saturados, y cada consulta tarda más del triple (112 ms). Al pie, la fórmula de partida: núcleos × 2 + discos.* ([ver el diagrama](https://aaramirez.github.io/backend/09-persistencia.html#09-diagrama-6))

El segundo laboratorio simula esa tensión. Las reglas son las mismas de `pool.py`, así que el laboratorio y la práctica dan las mismas cifras: llegan peticiones parejas durante 2 segundos, cada consulta dura entre 15 y 60 ms (31 en promedio), y la base tiene 8 núcleos: si hay más consultas activas que núcleos, cada una va más lenta en esa proporción.

> **Laboratorio interactivo: Un pool de conexiones bajo carga: cambia su tamaño y mira las esperas**
>
> Mueve el tamaño del pool (de 1 a 30 conexiones) y las peticiones por segundo (de 50 a 400). El gráfico muestra cuánto esperó cada petición por una conexión, y las lecturas dan la espera media, el percentil 95, cuántas se rindieron después de 1.000 ms y cuánto tardó en promedio cada consulta. Con 200 peticiones por segundo, sube el pool de 4 a 8 y después a 30. Repite con 400.
>
> Simulación determinista, la misma de `python -m cap09_persistencia.pool --tamano N --tasa T`: peticiones parejas durante 2 s, consultas de 15 a 60 ms (31 en promedio), espera máxima de 1.000 ms y una base de 8 núcleos.
>
> Se usa en la página: https://aaramirez.github.io/backend/09-persistencia.html#09-lab-2

Con 200 peticiones por segundo, el servicio necesita en promedio 200 × 0,031 ≈ 6,2 conexiones trabajando a la vez. Con 5, la fila crece sin parar (espera media de 234 ms); con 8, desaparece; con 30, no mejora nada, porque las conexiones de más se quedan quietas. Con 400 por segundo, harían falta unas 12,4, pero la base solo tiene 8 núcleos: ningún tamaño de pool resuelve el problema, porque ya no está en el pool sino en la base. Agrandar el pool solo mueve la fila de la aplicación a la base y alarga cada consulta (de 31 ms a más de 100 con 30 conexiones). La salida está en otra parte: consultas más baratas (el N+1 de la sección anterior), una caché ([capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html)) o una base más grande.

## Cuándo un almacén NoSQL encaja en un servicio (el modelado NoSQL está en Bases de datos)

Todo el capítulo usó una base relacional, y para el corazón de una tienda (pedidos, pagos, inventario, con reglas que cruzan tablas y transacciones que no pueden quedar a medias) es casi siempre la elección correcta. Pero un servicio no tiene por qué guardar todo en el mismo lugar. Las bases **NoSQL** (*not only SQL*) cambian el modelo relacional por otro pensado para un tipo de acceso: clave-valor, documentos, columnas anchas, grafos. Cómo se modela cada una a fondo está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html); aquí, cuándo aparecen en un servicio como el de Diego.

> **Imagínalo así.** Una casa no guarda todo en el mismo mueble. Los documentos importantes van en un archivador con carpetas y orden estricto; las llaves, en un gancho junto a la puerta, donde se encuentran en un segundo; las fotos, en cajas por año. Ninguno es mejor que los otros: cada uno sirve para la forma en que se busca lo que tiene adentro.

- **Clave-valor en memoria** (Redis, Valkey, Memcached): la sesión de un usuario, el carrito de compras antes de pagar, una caché del catálogo, un contador de peticiones para limitar la tasa. Se busca siempre por una clave y se tolera perder algo. El [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html) lo usa como caché.
- **Documentos** (MongoDB, Couchbase, Firestore): un catálogo donde cada categoría tiene atributos distintos (un parlante tiene potencia; una mochila, litros), que en una tabla relacional serían decenas de columnas vacías. Se lee el documento entero de una vez.
- **Búsqueda** (Elasticsearch, OpenSearch): el buscador del catálogo, con tolerancia a errores de escritura y relevancia, que un `LIKE` no da.

La pregunta que decide no es «¿SQL o NoSQL?», sino **«¿cómo se va a leer este dato?»**. Si se lee siempre por la misma clave, entero, y no hace falta una transacción que lo cruce con otros datos, un almacén NoSQL puede ser más simple y escalar mejor. Si hay que cruzarlo, filtrarlo de muchas formas y garantizar que dos cambios ocurren juntos, la base relacional sigue ganando. Usar varios almacenes en un mismo sistema, cada uno para lo suyo, se llama **persistencia políglota** (*polyglot persistence*), y tiene un costo que conviene decir: cada almacén nuevo es algo más que operar, respaldar y vigilar, y mantener dos almacenes de acuerdo entre sí es un problema de integración que la Parte 5 del curso, con el *outbox* del [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html), resuelve con cuidado.

> **En la práctica.** En un equipo, la persistencia se revisa con tres hábitos. Primero, **activar el registro de consultas en desarrollo** y mirar cuántas hace cada pantalla nueva: un número que crece con los datos es un N+1. Segundo, **las migraciones pasan por revisión de código** como cualquier otro cambio, y en una tabla grande se piensa en el bloqueo: agregar un índice o una columna obligatoria puede dejar la tabla bloqueada minutos, y muchos motores ofrecen formas que no bloquean (`CREATE INDEX CONCURRENTLY` en PostgreSQL). Tercero, **el pool se dimensiona con números** (núcleos de la base, instancias, límite de conexiones) y la espera por conexión se vigila como una métrica más ([DevOps](https://aaramirez.github.io/devops/temario.html)).

## Lo que te llevas

**Controlar las consultas que genera el ORM en lugar de confiar a ciegas.** SQL a mano, un *query builder* y un ORM pueden producir exactamente la misma consulta; cambian el control, la comodidad y cuánto SQL queda a la vista, y en las tres los valores van siempre como parámetros. Active Record pone la persistencia dentro del objeto y es productivo en servicios casi CRUD; Data Mapper la saca afuera y deja el dominio limpio. Las migraciones versionadas llevan el esquema de un ambiente a otro en orden, cada una en su transacción, sin editar las ya aplicadas y expandiendo antes de contraer. Las transacciones desde el código tienen que pensar en las demás transacciones: la venta perdida se evita con una sentencia atómica, con un bloqueo o con una columna de versión, y en los niveles más estrictos el código tiene que saber reintentar. El problema N+1 convierte una lista en cientos de consultas sin escribir un bucle, y se corrige con carga anticipada por JOIN o por IN. El pool de conexiones evita abrir una conexión por petición, y su tamaño correcto es menor de lo que parece: más conexiones que núcleos solo mueve la fila a la base. Y un almacén NoSQL entra cuando el dato se lee siempre de la misma forma, no por moda. En el capítulo siguiente, la caché que alivia todo esto.

## Pruébate

### Pruébate

- **¿Por qué `f"... WHERE estado = '{estado}'"` es peligroso y `con.execute("... WHERE estado = ?", (estado,))` no?**
  Respuesta: Porque en el primero el valor queda pegado dentro del texto SQL y un usuario puede meter SQL propio (inyección SQL). En el segundo el valor viaja aparte, como parámetro, y el motor lo trata siempre como dato.
- **¿Cuál es la diferencia esencial entre Active Record y Data Mapper?**
  Respuesta: En Active Record el objeto sabe guardarse y buscarse a sí mismo; en Data Mapper el objeto del dominio no sabe nada de la base y un objeto aparte (el mapeador o repositorio) lo traduce a filas.
- **¿Por qué no se edita una migración que ya se aplicó en producción?**
  Respuesta: Porque los ambientes quedarían con esquemas distintos sin que nadie lo note: los que ya la aplicaron no la vuelven a correr. Para corregir algo se escribe una migración nueva; el migrador del proyecto lo detecta con la suma SHA-256.
- **Dos peticiones leen `disponible = 3`, restan 1 en Python y escriben `2`. ¿Qué pasó y cómo se evita sin cambiar el nivel de aislamiento?**
  Respuesta: Una actualización perdida: la segunda escritura pisó la primera. Se evita haciendo la resta en la base con una sola sentencia (`SET disponible = disponible - 1 WHERE … AND disponible >= 1`), bloqueando antes de leer o con una columna de versión.
- **Una pantalla lista 200 pedidos con sus líneas usando la carga perezosa del ORM. ¿Cuántas consultas hace y cuántas con `selectinload`?**
  Respuesta: 201 con la carga perezosa (una para los pedidos y una por cada pedido) y 2 con `selectinload` (los pedidos y todas sus líneas con un `IN`).
- **Con 400 peticiones por segundo y una base de 8 núcleos, ¿por qué subir el pool de 8 a 30 conexiones no arregla las esperas?**
  Respuesta: Porque el cuello de botella ya es la base: hacen falta unas 12,4 conexiones trabajando a la vez y solo hay 8 núcleos. Más conexiones solo mueven la fila a la base y hacen que cada consulta tarde más.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *snapshot isolation* y por qué PostgreSQL llama *repeatable read* a algo que no es exactamente el *repeatable read* del estándar?
   Pista: busca «PostgreSQL repeatable read snapshot isolation».
2. ¿Qué hace el modo WAL de SQLite y por qué permite leer mientras otra conexión escribe?
   Pista: busca «SQLite write-ahead logging».
3. ¿Qué es el problema del producto cartesiano (*cartesian explosion*) cuando un ORM carga dos colecciones con JOIN a la vez?
   Pista: busca «EF Core split queries cartesian explosion».
4. ¿Cómo agrega PostgreSQL un índice sin bloquear las escrituras, y qué riesgo tiene si falla a la mitad?
   Pista: busca «CREATE INDEX CONCURRENTLY invalid index».
5. ¿Qué diferencia hay entre el modo *session* y el modo *transaction* de PgBouncer, y qué funciones de PostgreSQL deja de soportar el segundo?
   Pista: busca «PgBouncer pool_mode transaction prepared statements».

## Para saber más

### Para saber más

- [Relationship Loading Techniques](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html) · la documentación de SQLAlchemy sobre la carga perezosa, joinedload y selectinload, en inglés
- [About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) · la página de HikariCP sobre por qué un pool chico suele rendir más, con la fórmula de partida, en inglés
- [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) · los niveles de aislamiento de PostgreSQL y los errores de serialización que hay que reintentar, en inglés
- [Alembic](https://alembic.sqlalchemy.org/) · la herramienta de migraciones de SQLAlchemy, con su tutorial, en inglés
- [Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html) · la ficha del patrón en el catálogo de Martin Fowler, con el enlace a Active Record, en inglés
