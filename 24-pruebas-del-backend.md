---
titulo: "Pruebas del backend"
curso: "Backend y APIs"
posicion: "Capítulo 24 de 25"
url: https://aaramirez.github.io/backend/24-pruebas-del-backend.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pruebas del backend

*Un servicio no se prueba solo con funciones: tiene una base de datos, una API que otros consumen, mensajes que llegan dos veces y una carga que algún día se dispara. Este capítulo prueba la rebanada «crear pedido» del servicio de Tienda Ejemplo capa por capa: el caso de uso sin framework, la persistencia contra una base SQLite real y nueva en cada prueba, la API por HTTP de verdad, un contrato que escribe el consumidor y verifica el proveedor, la mensajería con duplicados y cola de muertos, la clave de idempotencia y una prueba de carga cuyos números hay que saber leer. La pirámide, TDD y los dobles de prueba están en Ingeniería de software; aquí se aplican al backend.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/24-pruebas-del-backend.html.

## Qué se prueba en un servicio (la pirámide, TDD y los dobles de prueba están en Ingeniería de software)

El servicio de pedidos de Tienda Ejemplo creció mucho en este curso: tiene una API con sus lineamientos, una base de datos, una clave de idempotencia, mensajes que van y vienen, un gateway delante y defensas contra la Pasarela Ejemplo. Diego Paz tiene que cambiarlo cada semana, y cada cambio puede romper algo que no está a la vista: un campo que el servicio de envíos lee, una transacción que deja un pedido a medias, un mensaje que, si llega dos veces, marca un pago doble.

La metodología general de las pruebas (por qué probar, la pirámide de pruebas, cómo se escribe una buena prueba unitaria, los dobles de prueba, la cobertura y TDD) está en [Ingeniería de software, cap. 8 «Pruebas: de la pirámide a TDD»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html), y este capítulo la da por sabida. Lo que agrega es lo propio de un servicio: qué cosas tiene un backend que una función suelta no tiene, y qué prueba atrapa cada una.

> **Imagínalo así.** Piensa en la inspección de un edificio nuevo. El ingeniero no revisa solo los planos: revisa que cada viga aguante (la pieza sola), que las cañerías conecten de verdad con la red de agua del barrio (la pieza con lo que tiene alrededor), que las puertas abran hacia donde dicen los planos de evacuación que reciben los bomberos (lo que otros esperan del edificio) y que el ascensor aguante a diez personas a la vez (la carga). Cada revisión encuentra fallas que las otras no pueden ver.

Un servicio tiene, por lo menos, cinco cosas que pueden romperse por separado, y cada una tiene su tipo de prueba:

| Lo que puede romperse | La prueba que lo atrapa | En el proyecto |
|---|---|---|
| Una regla de negocio (el total, una validación) | **Unitaria** del caso de uso, sin framework | `test_unitarias.py` |
| La conversación con la base (SQL, restricciones, transacciones) | **De integración** contra una base real | `test_integracion.py` |
| El borde HTTP (códigos, cabeceras, el sobre de respuesta) | **De API**, con peticiones de verdad | `test_api.py` |
| Lo que otro servicio espera de la respuesta | **De contrato**, escrita por el consumidor | `test_contrato.py` |
| Los mensajes duplicados, los reintentos, la clave de idempotencia | **De mensajería e idempotencia** | `test_mensajeria.py`, `test_idempotencia.py` |

Y hay una sexta, de otra naturaleza: cuánto aguanta. Esa se mide con una **prueba de carga**, al final del capítulo. Todas viven en `cap24_pruebas_del_backend/`, que trae la rebanada «crear pedido» completa: el caso de uso, la base, la API, el broker en memoria y el contrato.

*Diagrama: **Qué prueba atrapa cada parte de un servicio.** En el centro, la rebanada «crear pedido» como una columna vertical de cuatro bloques apilados: la API (HTTP, el sobre, los códigos), el caso de uso (`CrearPedido`, las reglas, el `Decimal`), el repositorio (SQL y transacciones) y la base SQLite. A la izquierda, cada tipo de prueba con un corchete que abarca los bloques que ejercita: las unitarias solo el caso de uso, con un repositorio falso; las de integración, el repositorio y la base real; las de API, la columna completa por HTTP. A la derecha, fuera de la columna, el servicio `envios` con su contrato apuntando a la API, y un broker con un mensaje duplicado apuntando al consumidor. Abajo, el número de pruebas y el tiempo de cada archivo: 7 unitarias en 0,03 s, 6 de integración en 0,41 s, 6 de API en 0,81 s.* ([ver el diagrama](https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-diagrama-1))

### Práctica (en la terminal): Corre la suite del servicio capa por capa

Vas a correr cada capa de pruebas por separado y a comparar cuántas pruebas tiene y cuánto tarda. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el capítulo 1. Desde la carpeta del proyecto:

```
python -m pytest cap24_pruebas_del_backend/test_unitarias.py
python -m pytest cap24_pruebas_del_backend/test_integracion.py
python -m pytest cap24_pruebas_del_backend/test_api.py
python -m pytest cap24_pruebas_del_backend --durations=3
```

1. Anota cuántas pruebas pasan en cada comando y el tiempo que informa.
2. En el último, lee la lista de las tres pruebas más lentas y busca en qué archivo está cada una.

**Qué observar:** `7 passed`, `6 passed` y `6 passed`, y el último, `29 passed`. Las siete unitarias terminan en centésimas de segundo; las de integración y de API tardan diez o veinte veces más, porque abren archivos, crean bases y levantan un servidor. Entre las más lentas no aparece ninguna unitaria. En la máquina donde se escribió el curso fueron 0,03 s, 0,41 s y 0,81 s; en la tuya serán otros, pero la proporción se parece.

## Unitarias por slice: el caso de uso sin framework

El capítulo 5 presentó la organización por **rebanadas verticales** (*vertical slices*): cada funcionalidad, como «crear pedido», con su caso de uso, su acceso a datos y su ruta HTTP juntos. Esa organización paga en las pruebas. Si el caso de uso no sabe nada de HTTP ni de SQL, y recibe su repositorio y su reloj desde afuera, se puede probar en milisegundos con un repositorio falso:

```
class RepositorioEnMemoria:                 # un fake: funciona de verdad, con un diccionario
    def __init__(self): self.pedidos = {}
    def guardar(self, pedido):
        pedido_id = 60234 + len(self.pedidos)
        self.pedidos[pedido_id] = pedido
        return pedido_id

def test_el_pedido_nuevo_de_renata_suma_90_80_exactos():
    caso, repo = nuevo_caso()               # CrearPedido(RepositorioEnMemoria(), catálogo, reloj fijo)
    pedido = caso.ejecutar(1042, [{"sku": "SKU-00040", "cantidad": 1}, {"sku": "SKU-00061", "cantidad": 1}])
    assert pedido.total == Decimal("90.80")
    assert repo.buscar(60234) is pedido
```

Lo que se prueba aquí son las reglas: que el total del pedido nuevo de Renata, el 60234, dé exactamente 90,80 (una «Cafetera modelo A» de 22,90 más una «Olla modelo E» de 67,90), que un pedido sin líneas se rechace con `pedido-sin-lineas`, que una cantidad cero, una cantidad `"2"` escrita como texto o un `true` produzcan el detalle `cantidad-invalida` en el campo correcto, y que nada de eso llegue al repositorio. La prueba `test_con_float_la_suma_no_da_exacto` deja escrito por qué el dinero va en `Decimal`: en Python, `22.9 + 67.9` da `90.80000000000001`.

Lo que **no** se prueba aquí es lo que no es del caso de uso: ni el SQL, ni los códigos HTTP, ni el JSON. Una prueba unitaria que levanta un servidor deja de ser unitaria, y una que mockea el SQL línea por línea prueba la implementación y no el comportamiento, la discusión de clásicos y mockistas del capítulo 8 de «Ingeniería de software». El repositorio falso es un *fake* en el vocabulario de Meszaros: funciona, con un atajo. El reloj fijo es un *stub*.

## De integración con contenedores: una base de datos real en cada prueba

El repositorio falso hace que las unitarias sean rápidas, pero esconde todo lo que pasa en la base: un SQL mal escrito, una restricción que rechaza un dato, una transacción que deja un pedido sin sus líneas, un dinero que vuelve de la base como `90.8` en lugar de `"90.80"`. Para eso están las **pruebas de integración** (*integration tests*) contra la base de verdad.

La regla de oro es que **cada prueba empiece con una base real y limpia**. Real, porque una base en memoria de otro motor (probar con SQLite lo que en producción corre en PostgreSQL) no tiene los mismos tipos, las mismas restricciones ni los mismos errores. Limpia, porque una prueba que depende de lo que dejó la anterior falla según el orden en que se corran: es una prueba inestable. Muchos equipos lo resuelven con **Testcontainers**, una biblioteca que levanta en un contenedor una base del mismo motor y la misma versión que producción para cada prueba o conjunto de pruebas; necesita Docker, y los contenedores son tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

El proyecto sigue la misma idea sin Docker, porque su base de producción es SQLite: cada prueba recibe un **archivo nuevo**, con las migraciones aplicadas y la semilla cargada. Lo hace una *fixture* de pytest:

```
@pytest.fixture
def base(tmp_path):                                   # tmp_path: una carpeta nueva por prueba
    conexion = abrir_base(tmp_path / "pedidos.db")    # migraciones + el pedido 59521 de la semilla
    yield conexion
    conexion.close()
```

*Diagrama: **Una base real y nueva en cada prueba.** Tres carriles horizontales, uno por prueba de `test_integracion.py`. Cada carril tiene cuatro pasos: «carpeta nueva» (tmp_path), «migraciones» (las cuatro tablas, `PRAGMA user_version = 4`), «semilla» (el pedido 59521) y «la prueba» (guardar el 60234, provocar un error de integridad, revisar la cuenta). Al final de cada carril, la base se descarta con una papelera. Una flecha vertical punteada entre el carril 1 y el 2, tachada: «nada pasa de una prueba a la otra». Al costado, en gris, la misma idea con Testcontainers: un contenedor de PostgreSQL por conjunto de pruebas, con la nota «necesita Docker».* ([ver el diagrama](https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-diagrama-2))

Con eso, las pruebas de integración pueden comprobar lo que el fake escondía. `test_guardar_y_leer_devuelve_el_mismo_pedido` guarda un pedido y lo vuelve a leer: el total vuelve como `Decimal("90.80")` porque se guardó como texto, y la fecha vuelve con su zona horaria. `test_la_base_rechaza_una_cantidad_cero` comprueba que la restricción `CHECK (cantidad > 0)` existe de verdad. Y la más importante, `test_si_una_linea_falla_no_queda_el_pedido_a_medias`, intenta guardar un pedido con dos líneas número 1: la segunda viola la clave primaria, y la prueba verifica que el pedido tampoco quedó, porque las dos inserciones estaban en una sola transacción. Sin la transacción, esa es la única prueba de toda la suite que se pone roja.

`test_cada_prueba_empieza_con_una_base_limpia` parece obvia, pero es la red de seguridad de todas las demás: comprueba que el pedido que creó otra prueba no está.

## Probar la API: peticiones, códigos y sobre de respuesta

La API es lo que ven los clientes, y tiene sus propias formas de romperse: un `200` donde iba un `201`, una `Location` que falta, un campo `success` que se coló en el sobre, un error sin `traceId`. Se prueba desde afuera, con peticiones HTTP de verdad a un servidor que corre en un puerto libre, con su propia base nueva. La fixture `api` del proyecto lo levanta para cada prueba con un reloj fijo, para que `creadoEn` sea siempre `2026-12-02T10:00:00-05:00`.

```
def test_crear_responde_201_con_location_y_el_sobre_data(api):
    codigo, cabeceras, cuerpo = api.pedir("POST", "/api/v1/pedidos", PEDIDO)
    assert codigo == 201
    assert cabeceras["Location"] == "/api/v1/pedidos/60234"
    assert list(cuerpo) == ["data"]                       # solo data: sin success ni otros campos
    assert cuerpo["data"]["total"] == {"monto": "90.80", "moneda": "USD"}
```

Las pruebas de la API comprueban los lineamientos del capítulo 14, uno por uno: el éxito dentro de `data` y nada más; el error con `codigo`, `mensaje`, `detalles` cuando corresponde, y `traceId`; el `404` con el código `pedido-no-encontrado`; el `422` con el detalle de la línea mala; el `400` cuando el cuerpo ni siquiera es JSON; y que lo que se creó se pueda leer en la `Location`. No repiten todas las reglas del caso de uso: una sola línea inválida alcanza para comprobar que el error de negocio llega bien traducido a HTTP. Las combinaciones de reglas ya las cubren las unitarias, que son mucho más baratas.

En un framework como FastAPI o Spring, estas pruebas se escriben con un cliente de pruebas que llama a la aplicación sin abrir un puerto (`TestClient` en FastAPI, `MockMvc` en Spring). Es más rápido, y válido; abrir un puerto real, como hace el proyecto, prueba además el servidor HTTP y sus cabeceras.

## Pruebas de contrato dirigidas por el consumidor

El servicio de envíos lee la API de pedidos para saber qué despachar: el número del pedido, su estado, el SKU y la cantidad de cada línea, y el total para el seguro del envío. Un día, el equipo de pedidos decide que `total` se llame `importe` y que `cantidad` viaje como texto, por una buena razón interna. Actualiza sus pruebas de la API y todo queda en verde. El lunes, envíos deja de despachar.

El problema es que las pruebas de la API las escribe el proveedor, y prueban lo que el proveedor cree que importa. Una **prueba de contrato dirigida por el consumidor** (*consumer-driven contract test*) invierte quién escribe: el consumidor deja por escrito qué peticiones hace y qué campos, con qué tipos, necesita de cada respuesta, y el proveedor corre esa lista contra su servicio real en su propia integración continua. Ian Robinson describió el patrón en 2006, en un artículo publicado en el sitio de Martin Fowler, y la herramienta más usada para hacerlo hoy es Pact, de código abierto, con versiones para Java, JavaScript, Python, Go y otros lenguajes.

El contrato de envíos está en `contrato/envios.json`, y dice solo lo que envíos usa:

```
{"descripcion": "el pedido 59521 existe",
 "peticion": {"metodo": "GET", "ruta": "/api/v1/pedidos/59521"},
 "respuesta": {"estado": 200,
               "cuerpo": {"data": {"pedidoId": "número", "estado": "texto",
                                   "lineas": [{"sku": "texto", "cantidad": "número"}],
                                   "total": {"monto": "texto", "moneda": "texto"}}}}}
```

*Diagrama: **Un contrato dirigido por el consumidor, de punta a punta.** Tres columnas. A la izquierda, el equipo de `envios` escribe el contrato: dos interacciones, con los campos y tipos que usa. En el centro, el contrato publicado, compartido por los dos equipos (en Pact, en un servidor llamado broker). A la derecha, el equipo de `pedidos` corre el verificador en su integración continua: levanta el servicio con una base nueva, hace cada petición del contrato y compara la forma de la respuesta. Abajo, dos desenlaces: en verde, «el contrato se cumple: se puede desplegar»; en naranja, «data.total: falta · data.lineas[].cantidad: se esperaba número», y el despliegue se detiene antes de llegar a producción.* ([ver el diagrama](https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-diagrama-3))

Los valores del contrato son **tipos**, no valores: a envíos no le importa que el estado sea `"entregado"`, sino que haya un estado y sea un texto. Y los campos de más se ignoran: si pedidos agrega `fechaEstimada`, el contrato sigue cumpliéndose, la regla del lector tolerante del capítulo anterior. El verificador, `contrato/verificar.py`, levanta el proveedor con una base nueva, hace cada petición y compara la forma de la respuesta campo por campo.

Las pruebas de contrato tienen un lugar preciso. No reemplazan las pruebas de la API, que comprueban el comportamiento del proveedor; comprueban que el proveedor no le quite a nadie algo que usa. Y no reemplazan las de punta a punta, pero evitan la mayoría de ellas: en lugar de levantar los cinco servicios juntos para ver si se entienden, cada par se verifica por separado, en segundos. Con muchos consumidores, el contrato de cada uno se publica en un servidor compartido (el Pact Broker, en el caso de Pact), y antes de desplegar se pregunta si la versión nueva cumple todos los contratos vigentes.

> **Laboratorio interactivo: Una prueba de contrato: el proveedor cambia un campo y el consumidor avisa**
>
> Tres consumidores leen la API de pedidos (envíos, la web y el script del equipo de datos), y cada uno declaró en su contrato los campos que usa. Haz un cambio en la respuesta del proveedor (renombrar, quitar, cambiar un tipo, agregar un campo o cambiar un valor) y mira qué contratos fallan, con qué mensaje, y si el proveedor puede desplegar. Después cambia un consumidor a «copia toda la respuesta» y mira qué pasa con un cambio inofensivo.
>
> Se usa en la página: https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-lab-2

### Práctica (en la terminal): El proveedor «mejora» su respuesta y el contrato lo detiene

Vas a verificar el contrato de envíos contra el servicio de pedidos, y después a correr una prueba que simula el cambio de `total` por `importe` y de `cantidad` a texto. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta del proyecto:

```
python -m cap24_pruebas_del_backend.contrato.verificar
python -m pytest cap24_pruebas_del_backend/test_api.py
python -m pytest cap24_pruebas_del_backend/rojo_contrato.py
```

1. Lee lo que imprime el verificador para cada interacción.
2. Abre `cap24_pruebas_del_backend/rojo_contrato.py` y mira qué hace `formato_mejorado` con la respuesta.
3. Lee el mensaje con que falla el tercer comando.

**Qué observar:** el verificador dice `ok` en `el pedido 59521 existe` y en `un pedido que no existe`, y termina en `El contrato se cumple.` El tercer comando falla a propósito con `El contrato de envios no se cumple: data.lineas[].cantidad: se esperaba número, llegó "1"; data.lineas[].cantidad: se esperaba número, llegó "2"; data.total: falta`. Si el equipo de pedidos hubiera hecho ese cambio, habría actualizado `test_api.py` para que siguiera en verde; el contrato, que escribe envíos, es lo que lo habría detenido.

## Probar la mensajería, la idempotencia y los reintentos

Los capítulos 16, 20 y 21 dejaron tres promesas que solo una prueba puede cumplir: un pago reenviado con la misma `Idempotency-Key` no crea un segundo pedido; un mensaje que llega dos veces (porque la entrega es «al menos una vez») no se aplica dos veces; y un mensaje que siempre falla termina en la cola de muertos en lugar de reintentarse para siempre. Son promesas sobre **lo que pasa cuando algo se repite**, y las pruebas normales nunca repiten nada. Hay que provocarlo a propósito.

El proyecto usa un broker en memoria, una versión mínima de RabbitMQ o Kafka con su semántica: si el manejador lanza una excepción, el mensaje vuelve a la cola; al tercer intento fallido, va a la cola de muertos. Con él, las pruebas de `test_mensajeria.py` provocan cada caso:

```
def test_el_mismo_mensaje_dos_veces_se_aplica_una_sola_vez(base):
    crear_pedido_60234(base)
    broker = BrokerEnMemoria()
    broker.publicar("pagos", pago())
    broker.publicar("pagos", pago())                        # el broker lo entrega de nuevo
    assert broker.procesar("pagos", ConsumidorPagoAprobado(base)) == 2   # los dos se confirman…
    assert estado(base) == "pagado"                          # …y el pedido cambió una vez
    assert base.execute("SELECT count(*) FROM mensajes_procesados").fetchone()[0] == 1
```

*Diagrama: **Tres pruebas de mensajería, tres repeticiones provocadas.** Tres filas, una por prueba, cada una con el broker a la izquierda, el consumidor de `pago-aprobado` en el centro y la base a la derecha. Fila 1, «duplicado»: el mensaje `pago-61562` entra dos veces; la primera cambia el pedido 60234 a `pagado` y anota el id en `mensajes_procesados`; la segunda encuentra el id y no hace nada; las dos se confirman. Fila 2, «fallo pasajero»: el primer intento lanza `ConnectionError` y el mensaje vuelve a la cola; el segundo sale bien. Fila 3, «siempre falla»: el pedido 99999 no existe; tres intentos, y el mensaje termina en la cola de muertos, con la base sin cambios.* ([ver el diagrama](https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-diagrama-4))

El consumidor es un **receptor idempotente** (*idempotent receiver*), el patrón del capítulo 21: anota el identificador de cada mensaje en la misma transacción en que cambia el pedido, y antes de aplicar uno, mira si ya lo anotó. La clave está en «la misma transacción»: si se anotara después, un corte entre los dos pasos dejaría el pedido pagado sin anotar, y el reenvío lo procesaría otra vez.

La idempotencia de la API se prueba igual, por HTTP: dos `POST` con la misma `Idempotency-Key` devuelven el mismo pedido, el segundo con la cabecera `Idempotent-Replayed: true`, y el pedido 60235 no existe; dos `POST` sin clave crean dos pedidos, que es justo lo que la clave evita; y la misma clave con otro cuerpo responde `422` con `clave-reutilizada`. Los reintentos con espera, el timeout y el circuit breaker se probaron en el capítulo 22 con un reloj que la prueba adelanta a mano, sin esperar un solo segundo: la misma técnica sirve para cualquier lógica que dependa del tiempo.

> **Laboratorio interactivo: Una suite del servicio de pedidos: rompe el código y mira qué capa de pruebas lo atrapa**
>
> Ocho errores que se cuelan en el servicio de pedidos: el dinero en coma flotante, la cantidad sin validar, el guardado sin transacción, un `success` en el sobre, la cantidad como texto, el consumidor que no es idempotente, la clave de idempotencia ignorada y un código de error renombrado. Activa uno o varios y mira qué archivos de pruebas se ponen en rojo y cuáles siguen en verde. Los resultados no son inventados: salen de aplicar cada error al proyecto y correr sus 29 pruebas.
>
> Se usa en la página: https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-lab-1

## Pruebas de carga y su lectura (la observabilidad en producción está en DevOps)

Todas las pruebas anteriores preguntan si el servicio hace lo correcto. Una **prueba de carga** (*load test*) pregunta otra cosa: cuánto tarda y cuánto aguanta cuando muchos clientes piden a la vez. Se generan peticiones desde varios hilos o procesos, se mide el tiempo de cada una y se resume. Las herramientas más conocidas son k6, Locust (escrita en Python), Gatling y JMeter. El proyecto trae una mínima, `carga.py`, para aprender a leer los números, que es la parte difícil.

*Diagrama: **El promedio esconde la cola.** Dos histogramas de tiempos de respuesta, uno sobre otro, con el eje horizontal en milisegundos (de 0 a 40 ms arriba y de 0 a 500 ms abajo). Arriba, la corrida normal: casi todas las respuestas entre 3 y 15 ms, con el promedio (7,9 ms), la mediana o p50 (7,1 ms), el p95 (14,8 ms) y el p99 (26,4 ms) marcados con líneas verticales muy juntas. Abajo, la corrida con una respuesta lenta de cada cincuenta: el mismo bulto a la izquierda y un grupo pequeño y aislado cerca de 300 ms. El promedio apenas se mueve, a 12,9 ms, y la mediana hasta baja, a 4,3 ms; el p99 salta a 304 ms. Una nota: «uno de cada cien clientes espera eso, y en una página con veinte llamadas, casi todos se cruzan con al menos una».* ([ver el diagrama](https://aaramirez.github.io/backend/24-pruebas-del-backend.html#24-diagrama-5))

La primera regla es **no leer el promedio solo**. El promedio mezcla en un número a los clientes rápidos y a los lentos, y los lentos casi desaparecen. Los **percentiles** (*percentiles*) dicen lo que vive cada grupo: el p50, o mediana, es el tiempo que la mitad de las peticiones no supera; el p95 y el p99, el que no supera el 95 y el 99 %. En la corrida de la práctica, con una respuesta lenta de cada cincuenta, el promedio pasa de 7,9 a 12,9 ms (nadie se alarmaría) y el p99 pasa de 26 a 304 ms. Uno de cada cien clientes espera más de tres décimas de segundo; y si la página de Renata hace veinte llamadas al servicio, la probabilidad de que al menos una caiga en ese 1 % lento es de casi una en cinco.

Las otras reglas son de método:

- **Calentar antes de medir.** Las primeras peticiones pagan el arranque: conexiones nuevas, cachés vacías, código que todavía no se compiló a máquina en los lenguajes que lo hacen. `carga.py` hace cincuenta peticiones que no cuenta.
- **No medir en la misma máquina.** Si el generador de carga y el servicio comparten procesador, se roban tiempo, y los números miden a los dos juntos. El proyecto lo hace en la misma máquina porque es un ejemplo; una prueba de verdad lanza la carga desde otra máquina.
- **Cuidado con la omisión coordinada** (*coordinated omission*). Un generador que espera la respuesta antes de enviar la siguiente petición deja de enviar justo cuando el servicio está lento, y sin querer omite las mediciones peores. Gil Tene, que le dio nombre al problema, recomienda generar la carga a un ritmo fijo, independiente de las respuestas, como hacen k6 o wrk2.
- **Comparar contra un objetivo.** «983 peticiones por segundo» no dice nada sin una meta: el p99 que el servicio promete (sus objetivos de nivel de servicio, tema de [DevOps](https://aaramirez.github.io/devops/temario.html)) y la carga que espera la promoción del viernes.

Las pruebas de carga no se corren en cada cambio, como las demás, porque tardan minutos y necesitan un ambiente parecido a producción. Se corren antes de una fecha importante, después de cambios grandes y de forma periódica, comparando con la corrida anterior para notar si el servicio se volvió más lento. Y una vez en producción, lo que se mira son los percentiles reales con métricas y trazas, que también son tema de DevOps.

### Práctica (en la terminal): Lee una prueba de carga: el promedio y el p99

Vas a correr la prueba de carga mínima dos veces: con el servicio normal y con una respuesta lenta de cada cincuenta. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta del proyecto:

```
python -m cap24_pruebas_del_backend.carga
python -m cap24_pruebas_del_backend.carga --lento-cada 50
```

1. Anota, de cada corrida, las peticiones por segundo, el promedio, el p50, el p99 y el máximo.
2. Calcula cuánto cambió cada número de una corrida a la otra.

**Qué observar:** en la máquina donde se escribió el curso, la primera dio unas 980 peticiones por segundo, `promedio 7.9 ms` y `p99 26.4 ms`; la segunda, `promedio 12.9 ms` y `p99 304.3 ms`. Tus números serán otros (dependen del equipo y de lo que esté corriendo), pero la forma se repite: el promedio sube poco, la mediana casi no cambia y el p99 se dispara por encima de 300 ms, porque el 2 % de las respuestas tarda 0,3 s más. Si solo miraras el promedio, no verías el problema.

> **En la práctica.** En un equipo con este servicio, las capas se reparten así en la integración continua: las unitarias, las de integración, las de API, las de contrato y las de mensajería corren en cada cambio, y la suite completa del proyecto tarda unos dos segundos, lo que permite correrla cien veces por día sin pensarlo. Las de contrato del lado del consumidor corren en el repositorio de envíos y publican el contrato; las del lado del proveedor lo verifican antes de cada despliegue. Las de carga corren de noche contra un ambiente de pruebas, y su informe se compara con el de la noche anterior. Y cada error que llega a producción trae, antes de su arreglo, la prueba que lo habría atrapado, en la capa más baja que pueda verlo.

## Lo que te llevas

**Probar cada slice de punta a punta con dependencias reales en contenedores.** Un servicio tiene más formas de romperse que una función, y cada una tiene su prueba. Las unitarias prueban las reglas del caso de uso, sin framework y con dobles, en milisegundos. Las de integración prueban la conversación con la base contra una base real y limpia en cada prueba: un contenedor del mismo motor con Testcontainers, o en el proyecto, un archivo SQLite nuevo. Las de API prueban el borde HTTP desde afuera, con los códigos, las cabeceras y el sobre de los lineamientos. Las de contrato las escribe el consumidor y las corre el proveedor, para no quitarle a nadie lo que usa. Las de mensajería e idempotencia repiten a propósito lo que en producción se repite solo: mensajes duplicados, fallos pasajeros, reintentos con la misma clave. Y las de carga se leen por percentiles, porque el promedio esconde la cola. En el capítulo siguiente, todo lo que este curso enseñó se convierte en instrucciones para pedirle a un asistente de IA un backend de producción, y estas pruebas son la forma de comprobar que lo entregó.

## Pruébate

### Pruébate

- **¿Por qué el caso de uso `CrearPedido` se puede probar en milisegundos?**
  Respuesta: Porque no sabe nada de HTTP ni de SQL: recibe su repositorio, su catálogo y su reloj desde afuera, y la prueba le pasa un repositorio falso en memoria y un reloj fijo.
- **¿Qué error dejaría pasar la suite si no existieran las pruebas de integración?**
  Respuesta: Por ejemplo, guardar el pedido y sus líneas sin transacción: el repositorio falso no tiene transacciones, y solo la prueba contra la base real comprueba que un fallo en una línea no deja el pedido a medias.
- **¿Por qué cada prueba de integración usa una base nueva?**
  Respuesta: Para que sea repetible e independiente: si las pruebas compartieran la base, cada una dependería de lo que dejaron las anteriores y fallaría según el orden en que se corran.
- **¿Quién escribe una prueba de contrato dirigida por el consumidor y quién la corre?**
  Respuesta: La escribe el consumidor (envíos), con las peticiones que hace y los campos que necesita; la corre el proveedor (pedidos) contra su servicio real, antes de desplegar.
- **¿Por qué el consumidor de `pago-aprobado` anota el id del mensaje en la misma transacción en que cambia el pedido?**
  Respuesta: Para que las dos cosas pasen juntas o ninguna: si se anotara después, un corte entre los dos pasos dejaría el pedido pagado sin anotar, y el mensaje reenviado se aplicaría otra vez.
- **En la prueba de carga, ¿por qué el p99 cambia tanto y el promedio tan poco?**
  Respuesta: Porque solo el 2 % de las respuestas se volvió lento: en el promedio se diluye entre las demás, pero el p99, que mira al 1 % más lento, cae justo dentro de ese grupo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una prueba de contrato «dirigida por el proveedor», como las de Spring Cloud Contract, y en qué se diferencia de Pact?
   Pista: busca «Spring Cloud Contract vs Pact».
2. ¿Qué pregunta responde el comando `can-i-deploy` del Pact Broker?
   Pista: busca «Pact Broker can-i-deploy».
3. ¿Qué es una prueba de picos (*spike test*) y qué defensa del capítulo 22 pone a prueba?
   Pista: busca «spike testing load shedding».
4. ¿Qué son los histogramas HDR y por qué se usan para guardar latencias en lugar de un promedio?
   Pista: busca «HdrHistogram».
5. ¿Qué es una prueba de resistencia (*soak test*) y qué tipo de error encuentra que una prueba de carga corta no ve?
   Pista: busca «soak test memory leak».
6. ¿Qué son las pruebas de mutación y cómo se parece el laboratorio de este capítulo a lo que hace una herramienta como mutmut?
   Pista: busca «mutation testing mutmut».

## Para saber más

### Para saber más

- [Consumer-Driven Contracts: A Service Evolution Pattern](https://martinfowler.com/articles/consumerDrivenContracts.html) · el artículo de Ian Robinson (2006) que describió los contratos dirigidos por el consumidor, en inglés
- [Pact](https://docs.pact.io/) · la documentación de Pact, la herramienta de contratos dirigidos por el consumidor, en inglés
- [Testcontainers](https://testcontainers.com/) · el sitio de la biblioteca que levanta dependencias reales en contenedores para las pruebas, en inglés
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) · Ham Vocke recorre las pruebas de un servicio, incluidas las de contrato, en inglés
- [Grafana k6](https://grafana.com/docs/k6/latest/) · la documentación de k6, una herramienta de pruebas de carga de código abierto, en inglés
- [Locust](https://docs.locust.io/en/stable/) · la documentación de Locust, una herramienta de pruebas de carga escrita en Python, en inglés
