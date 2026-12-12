---
titulo: "Qué hace un servidor"
curso: "Backend y APIs"
posicion: "Capítulo 01 de 25"
url: https://aaramirez.github.io/backend/01-que-hace-un-servidor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hace un servidor

*Detrás de cada botón de una tienda en línea hay un programa que espera. No hace nada hasta que alguien le pregunta algo, y entonces contesta. Este capítulo abre ese programa: el proceso que escucha en un puerto, los bytes que llegan por el socket, cómo se convierten en una petición con su línea de inicio, sus cabeceras y su cuerpo, cómo se decide qué código la atiende y cómo vuelve la respuesta. Al final, Diego Paz escribe la versión cero del servicio de pedidos de Tienda Ejemplo, un servidor de 20 líneas que contesta GET /pedidos, y hace la lista de todo lo que le falta para llegar a producción.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/01-que-hace-un-servidor.html.

## Cliente y servidor: quién pregunta y quién contesta

Tienda Ejemplo vende por su web y por su app a diez ciudades de Latinoamérica. Diego Paz, el desarrollador que conoce la base de datos de la tienda mejor que nadie, recibe un encargo: construir el **servicio de pedidos y pagos**, el programa que guarda cada pedido, lo cobra y avisa a los demás sistemas. Este curso lo acompaña de principio a fin. Hoy empieza por lo más pequeño posible: un programa que, cuando alguien le pregunta por los pedidos, contesta con la lista. El primer pedido de la lista es el **59521** de Renata Ortiz, una clienta de Quito, que compró un reloj de pared y dos parlantes por 173,70 dólares.

> **Imagínalo así.** Piensa en el mostrador de una farmacia de turno. El farmacéutico no sale a la calle a ofrecer remedios: se queda detrás del mostrador, con la puerta abierta, esperando. Llega alguien, pide algo con unas palabras que los dos entienden («¿tiene ibuprofeno de 400?»), el farmacéutico busca, contesta y vuelve a esperar. Quien llega es el cliente; el farmacéutico es el servidor; la puerta con su número en la calle es el puerto; y las palabras que los dos entienden son el protocolo.

En software, un **cliente** (*client*) es el programa que inicia la conversación: pide algo. Un **servidor** (*server*) es el programa que espera peticiones y las contesta. La palabra «servidor» también se usa para la máquina donde corre ese programa, y conviene no mezclarlas: en este curso, salvo que se diga otra cosa, el servidor es el programa. Una misma computadora puede tener decenas de servidores corriendo a la vez, y un mismo programa puede ser servidor para unos y cliente para otros: el servicio de pedidos contesta a la web de la tienda, pero le pregunta a la pasarela de pagos si una tarjeta tiene fondos.

El **modelo cliente-servidor** (*client-server model*) tiene tres reglas que se cumplen casi siempre:

- **El cliente empieza.** El servidor no llama a nadie: espera. Si el servidor necesita avisar algo por su cuenta, hace falta otro mecanismo (los *webhooks* y los WebSockets llegan en la parte 4 del curso).
- **Cada petición recibe una respuesta.** Aunque sea un error. Un cliente que no recibe nada no sabe si su petición llegó, y esa duda es el origen de muchos problemas que el curso resuelve más adelante, como el pago que se cobra dos veces.
- **Los dos hablan el mismo idioma.** Ese idioma es un **protocolo** (*protocol*), un acuerdo sobre qué se dice, en qué orden y con qué forma. En la web, el protocolo es **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), que el capítulo 2 recorre a fondo.

*Diagrama: **Los clientes del servicio de pedidos.** A la izquierda, cuatro clientes distintos: el navegador con la web de la tienda, la app en el celular, otro servicio de la tienda (el de envíos, que pregunta qué pedidos están pagados) y `curl` en la terminal de Diego. Todos le mandan una petición HTTP al mismo servidor, en el centro: el servicio de pedidos, un proceso que escucha en el puerto 8000. A la derecha, lo que el servidor consulta para contestar: el archivo `datos/tienda.json` (en capítulos siguientes, una base de datos). Abajo, la regla que une todo: los clientes preguntan, el servidor contesta, y nadie le habla al servidor sin pasar por HTTP.* ([ver el diagrama](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-diagrama-1))

Fíjate en que los clientes de la figura son muy distintos entre sí: una persona con un navegador, una app, otro programa sin pantalla y un desarrollador con una terminal. Al servidor le da igual. Solo ve peticiones que llegan con la forma que dice el protocolo, y contesta a todas de la misma manera. Esa indiferencia es la gran virtud del modelo: el servicio de pedidos se escribe una vez y lo usan la web, la app y cualquier sistema que aparezca después. Por eso, cuando el servidor contesta datos en lugar de páginas, se dice que expone una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): un contrato para que otros programas lo usen. Este curso es, en buena parte, un curso sobre cómo diseñar ese contrato.

## Proceso, puerto y *socket*: escuchar, aceptar y responder

Un servidor es, antes que nada, un **proceso** (*process*): un programa en ejecución, con su memoria y su identificador, que el sistema operativo administra. Lo que distingue a un proceso servidor de cualquier otro es que le pide al sistema operativo un **puerto** (*port*) y se queda escuchando ahí. Un puerto es un número de 0 a 65535 que, junto con la dirección IP de la máquina, dice a qué proceso le toca cada conexión que llega. Si la dirección IP es la dirección del edificio, el puerto es el número del departamento.

Algunos puertos tienen dueño por costumbre y por registro: el 80 es el de HTTP, el 443 el de HTTPS y el 5432 el de PostgreSQL. La IANA (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet) los divide en tres rangos: del 0 al 1023, los **puertos bien conocidos** (*well-known ports*), que en Linux, por defecto, solo puede abrir un administrador; del 1024 al 49151, los registrados; y del 49152 al 65535, los **efímeros** (*ephemeral ports*), que el sistema operativo le presta al lado cliente de cada conexión. Por eso el servicio de pedidos del curso escucha en el 8000: está por encima del 1023 y no hace falta ser administrador.

La pieza que une al proceso con la red es el **socket** (literalmente «enchufe»): un extremo de una conexión, que el programa usa como si fuera un archivo donde escribe y del que lee. La interfaz de *sockets* que usan casi todos los lenguajes viene de la versión 4.2 del Unix de Berkeley (4.2BSD), de 1983, y por eso se la llama *sockets* de Berkeley. Un servidor la usa en cinco pasos, siempre los mismos:

1. **Crear** el socket y **asociarlo** a un puerto (`bind`): «quiero el 8000». Si otro proceso ya lo tiene, el sistema dice que no («*address already in use*»).
2. **Escuchar** (`listen`): «acepto conexiones en este puerto». Desde ese momento, el sistema operativo encola las conexiones que lleguen, aunque el programa todavía no las atienda.
3. **Aceptar** (`accept`): tomar la siguiente conexión de la cola. Si no hay ninguna, el programa se queda detenido en esta línea, esperando. Cada conexión aceptada es un socket nuevo, solo para ese cliente.
4. **Leer y escribir**: recibir los bytes de la petición (`recv`) y mandar los de la respuesta (`send`).
5. **Cerrar** la conexión, y volver al paso 3.

*Diagrama: **La vida de una conexión, paso a paso.** Dos participantes, el cliente (`curl`) a la izquierda y el servidor a la derecha, con el tiempo hacia abajo. Del lado del servidor, antes de que llegue nadie: ① `bind(8000)` y ② `listen()`; después, ③ `accept()` se queda esperando (la barra punteada). ④ El cliente se conecta con `connect()`: el sistema operativo hace por debajo el saludo de tres mensajes de TCP, que se ve como una franja gris, y `accept()` devuelve un socket nuevo solo para ese cliente. ⑤ El cliente manda los bytes de la petición. ⑥ El servidor los lee, decide la respuesta y manda sus bytes. ⑦ Los dos cierran la conexión, y el servidor vuelve a `accept()`. A la derecha, una nota: entre ③ y ④ el proceso no consume CPU, solo espera.* ([ver el diagrama](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-diagrama-2))

El saludo de la franja gris pertenece a **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión), el protocolo que entrega los bytes en orden y sin pérdidas entre las dos máquinas. El programa no lo ve: para él, `connect` y `accept` simplemente terminan. Cómo funciona TCP por dentro, con sus ventanas y retransmisiones, está en el [curso del telco, capítulo 7](https://aaramirez.github.io/telco/07-transporte.html) y en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html). Lo mismo con los procesos y su memoria: qué es un proceso para el sistema operativo y cómo reparte la CPU se explica en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html). Aquí basta con la idea de que hay un proceso, un puerto y un socket por conexión.

Mira el paso 3 con atención. En el bucle más simple, el servidor acepta una conexión, la atiende completa y recién entonces vuelve a aceptar la siguiente. Si atender a un cliente toma un segundo (porque la base de datos tarda), el segundo cliente espera ese segundo en la cola sin que nadie lo atienda, y el tercero espera dos. Un servidor así atiende **de uno en uno**. Funciona, pero no escala. El laboratorio lo muestra con dos clientes, y el capítulo 3 dedica todo su espacio a las maneras de atender a muchos a la vez: procesos, hilos, event loop, corrutinas y actores.

> **Laboratorio interactivo: Dos clientes a la vez contra un servidor que atiende de uno en uno**
>
> Elige cuántos clientes llegan juntos y cuánto tarda el servidor en atender a cada uno, y mira la línea de tiempo: cuándo acepta a cada cliente, cuánto espera cada uno en la cola y cuándo recibe su respuesta. Después cambia el servidor a «un hilo por conexión» y compara. Los tiempos son simulados; los del proyecto, medidos, salen casi iguales.
>
> Se usa en la página: https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-lab-2

El proyecto del curso trae esa misma comparación medida de verdad: `dos_clientes.py` levanta un servidor que tarda un segundo en cada petición, lanza dos clientes al mismo tiempo y mide cuándo recibe su respuesta cada uno. En la máquina del autor, con el servidor de uno en uno, el primero la recibe a los 1,05 segundos y el segundo a los 2,06; con un hilo por conexión, los dos a los 1,00. El comando está en el `README.md` de la carpeta del capítulo.

## De los bytes a la petición: leer la línea de inicio, las cabeceras y el cuerpo

Por el socket no llegan «peticiones»: llegan **bytes**. Que esos bytes formen una petición es un acuerdo, y HTTP/1.1 lo define en el [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112), de 2022: la petición es texto, dividido en líneas que terminan con dos caracteres, un retorno de carro y un salto de línea (en los lenguajes de programación, `\r\n`), y tiene cuatro partes en un orden fijo.

```
GET /pedidos/59521 HTTP/1.1\r\n         ← línea de inicio: método, ruta, versión
Host: 127.0.0.1:8000\r\n                ← cabeceras: nombre, dos puntos, valor
Accept: application/json\r\n
\r\n                                    ← línea vacía: se acabaron las cabeceras
                                        ← cuerpo: vacío en un GET
```

La **línea de inicio** (*start line* o *request line*) tiene tres palabras separadas por un espacio: el **método** (*method*), que dice qué se quiere hacer (`GET` es «dame»), la **ruta** (*path* o *request target*), que dice sobre qué recurso, y la versión del protocolo. Después vienen las **cabeceras** (*headers*), una por línea, con la forma `Nombre: valor`, que agregan detalles: a qué servidor va dirigida la petición (`Host`), en qué formato se quiere la respuesta (`Accept`), cuántos bytes trae el cuerpo (`Content-Length`). Una **línea vacía** marca el fin de las cabeceras, y después de ella viene el **cuerpo** (*body*), que puede estar vacío (un `GET`) o traer datos (el pedido nuevo en un `POST`). La respuesta tiene la misma forma, con una **línea de estado** (*status line*) en lugar de la línea de inicio: `HTTP/1.1 200 OK`.

*Diagrama: **La petición y la respuesta, crudas.** Dos columnas de texto monoespaciado. A la izquierda, la petición `GET /pedidos/59521` que manda el cliente; a la derecha, la respuesta del servidor. En cada una, las cuatro partes están encerradas en un recuadro de color con su nombre: la línea de inicio (o de estado), las cabeceras, la línea vacía y el cuerpo, que en la respuesta es el JSON del pedido 59521 con su total de 173,70 dólares. Al final de cada línea aparece `\r\n` en gris. Entre las dos columnas, una flecha que dice «por el mismo socket, en sentido contrario». Abajo, una regla: el servidor sabe dónde termina el cuerpo porque `Content-Length` le dijo cuántos bytes leer.* ([ver el diagrama](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-diagrama-3))

Leer una petición es, entonces, un pequeño trabajo de **análisis** (*parsing*): buscar la primera línea vacía, partir lo de arriba en líneas, separar la primera en tres palabras, separar las demás en nombre y valor, y leer del cuerpo tantos bytes como diga `Content-Length`. El archivo `http_crudo.py` del proyecto lo hace en unas 20 líneas, sin ninguna biblioteca de HTTP:

```
def parsear(datos: bytes) -> Peticion:
    cabeza, separador, cuerpo = datos.partition(b"\r\n\r\n")
    if not separador:
        raise PeticionInvalida("falta la línea vacía que cierra las cabeceras")
    lineas = cabeza.decode("iso-8859-1").split("\r\n")
    partes = lineas[0].split(" ")
    if len(partes) != 3 or not partes[2].startswith("HTTP/"):
        raise PeticionInvalida(f"línea de inicio inválida: {lineas[0]!r}")
    metodo, ruta, version = partes
    cabeceras = {}
    for linea in lineas[1:]:
        nombre, dos_puntos, valor = linea.partition(":")
        if not dos_puntos:
            raise PeticionInvalida(f"cabecera inválida: {linea!r}")
        cabeceras[nombre.strip().lower()] = valor.strip()
    largo = int(cabeceras.get("content-length", "0"))
    return Peticion(metodo, ruta, version, cabeceras, cuerpo[:largo])
```

Tres detalles de ese código enseñan cosas del protocolo. Los nombres de las cabeceras se guardan en minúsculas porque HTTP dice que no distinguen mayúsculas: `Accept`, `accept` y `ACCEPT` son la misma cabecera. Las cabeceras se decodifican como ISO-8859-1 y no como UTF-8, porque así lo fijó la historia del protocolo; el cuerpo, en cambio, puede venir en cualquier codificación, y la dice la cabecera `Content-Type`. Y cualquier cosa que no tenga la forma esperada termina en `PeticionInvalida`, que el servidor convierte en una respuesta `400 Bad Request`. Lo que llega por la red viene de afuera, y lo de afuera siempre puede venir mal, por error o a propósito.

Este analizador es didáctico y deja afuera casos reales: cabeceras repetidas, cuerpos que llegan en trozos sin `Content-Length` (la **codificación por trozos**, *chunked transfer encoding*), conexiones que quedan abiertas para varias peticiones, límites de tamaño para que nadie mande un gigabyte de cabeceras. Por eso nadie escribe su propio analizador de HTTP para producción: lo hacen los servidores web y los frameworks, probados contra millones de peticiones raras. Escribirlo una vez, eso sí, es la mejor manera de entender qué hacen ellos por ti.

### Práctica (en la terminal): Habla HTTP a mano con un socket

Vas a descargar el proyecto del curso, levantar el servidor que trabaja directo sobre el socket y mandarle peticiones escritas a mano, viendo cada `\r\n`. Necesitas Python 3.11 o más nuevo. En una primera terminal:

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap01_que_hace_un_servidor.socket_crudo

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap01_que_hace_un_servidor.socket_crudo
```

Abre una segunda terminal, entra a la carpeta `pedidos-ejemplo`, activa el entorno virtual como en la primera y escribe:

```
python -m cap01_que_hace_un_servidor.cliente_crudo GET /pedidos/59521
python -m cap01_que_hace_un_servidor.cliente_crudo DELETE /pedidos
python -m cap01_que_hace_un_servidor.cliente_crudo GET "/pedidos de Renata"
```

1. En la salida de cada comando, separa las cuatro partes de lo enviado y de lo recibido: la línea de inicio, las cabeceras, la línea vacía y el cuerpo.
2. Compara el `Content-Length` de la primera respuesta con el tamaño del JSON.
3. Mira lo que imprime la primera terminal después de cada petición.
4. Detén el servidor con Ctrl+C.

**Qué observar:** la primera respuesta es `HTTP/1.1 200 OK` con `Content-Length: 323`, exactamente los bytes del JSON del pedido 59521. La segunda es `405 Method Not Allowed` con la cabecera `Allow: GET`: la ruta existe, pero no con ese método. La tercera es `400 Bad Request` con el código `peticion-invalida`: los espacios de la ruta dejaron la línea de inicio con cinco palabras en lugar de tres, y el analizador la rechazó (por eso, en una URL, el espacio se escribe `%20`). La primera terminal muestra una línea por conexión, con un puerto de cliente distinto cada vez: son los puertos efímeros. Si usas Git Bash en Windows en lugar de PowerShell, antepón `MSYS_NO_PATHCONV=1` a cada comando, o Git Bash convertirá `/pedidos` en una ruta de archivo.

## Enrutar: qué código atiende cada ruta y método

Con la petición ya convertida en datos, el servidor tiene que decidir qué código la atiende. Esa decisión se llama **enrutamiento** (*routing*), y la pieza que la toma, **enrutador** (*router*). La idea es una tabla con dos columnas de entrada, el método y la ruta, y una de salida, la función que atiende esa combinación, a la que se llama **manejador** (*handler*). El servicio de pedidos de este capítulo tiene dos filas:

| Método | Ruta | Manejador | Qué devuelve |
|---|---|---|---|
| `GET` | `/pedidos` | `listar_pedidos()` | la lista de pedidos |
| `GET` | `/pedidos/{pedidoId}` | `ver_pedido(pedidoId)` | un pedido, o 404 si no existe |

La segunda fila tiene un **parámetro de ruta** (*path parameter*): `{pedidoId}` coincide con cualquier valor en esa posición, y el enrutador se lo pasa al manejador. Así, `/pedidos/59521` llama a `ver_pedido("59521")`. Cuando ninguna fila coincide, hay dos respuestas posibles, y la diferencia importa. Si **la ruta no existe**, la respuesta es `404 Not Found`. Si la ruta existe pero **no con ese método** (un `DELETE /pedidos`, por ejemplo), la respuesta correcta es `405 Method Not Allowed`, con una cabecera `Allow` que dice qué métodos sí acepta. Un cliente bien hecho lee esa cabecera; uno que recibe 404 cree que se equivocó de dirección.

*Diagrama: **Cómo decide el enrutador.** Una petición entra por la izquierda con su método y su ruta. Primera pregunta, en un rombo: «¿alguna fila de la tabla tiene esta ruta?». Si no, la flecha baja a una caja naranja: `404 Not Found`, código `ruta-no-encontrada`. Si sí, segunda pregunta: «¿con este método?». Si no, otra caja naranja: `405 Method Not Allowed` con `Allow: GET`. Si sí, la flecha verde llega al manejador, que recibe los parámetros de la ruta (`pedidoId = "59521"`) y devuelve un estado y un cuerpo. A la derecha, la tabla de rutas del servicio con sus dos filas, y una nota: el manejador no sabe nada de sockets ni de bytes; solo recibe datos y devuelve datos.* ([ver el diagrama](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-diagrama-4))

La nota de la figura es la idea más importante de la sección. En el proyecto, los manejadores viven en `pedidos.py` y no importan nada de HTTP: reciben un `pedidoId` y devuelven una tupla con el estado y un diccionario. El enrutador (`enrutador.py`) no sabe qué hace cada manejador. Y el socket (`socket_crudo.py`) no sabe de rutas: lee bytes, se los pasa al analizador, le pregunta al enrutador y escribe la respuesta. Tres piezas que se pueden cambiar por separado: mañana el socket se reemplaza por un framework y los manejadores ni se enteran.

Esa separación tiene una forma que se repite en todos los frameworks del servidor, en todos los lenguajes. Flask y FastAPI la escriben con decoradores (`@app.get("/pedidos/{pedido_id}")`), Express con llamadas (`app.get("/pedidos/:pedidoId", manejador)`), Spring Boot con anotaciones (`@GetMapping("/pedidos/{pedidoId}")`) y ASP.NET Core con `app.MapGet`. Cambia la sintaxis; la tabla es la misma. El capítulo 8 recorre esos frameworks con el mismo endpoint en cada uno.

## El servicio de pedidos, versión cero: `GET /pedidos` en 20 líneas

Escribir el socket, el analizador y la respuesta a mano sirvió para ver qué pasa por dentro. Para la versión cero del servicio, Diego usa lo que trae Python: el módulo `http.server` de la biblioteca estándar, que ya sabe aceptar conexiones, leer la petición y escribir la línea de estado y las cabeceras. A él solo le toca decir qué hacer con cada `GET`. Son 20 líneas sin contar las importaciones:

```
TIENDA = json.loads((Path(__file__).parent.parent / "datos" / "tienda.json").read_text("utf-8"))

def total(pedido):  # el dinero se suma en Decimal, nunca en float
    suma = sum(Decimal(str(ln["precioUnitario"])) * ln["cantidad"] for ln in pedido["lineas"])
    return {"monto": f"{suma:.2f}", "moneda": TIENDA["moneda"]}

class Manejador(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/pedidos":
            error = {"codigo": "ruta-no-encontrada", "mensaje": f"No existe la ruta {self.path}."}
            return self.responder(404, {"error": error, "traceId": secrets.token_hex(8)})
        self.responder(200, {"data": [{**p, "total": total(p)} for p in TIENDA["pedidos"]]})

    def responder(self, estado, cuerpo):
        datos = json.dumps(cuerpo, ensure_ascii=False).encode("utf-8")
        self.send_response(estado)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(datos)))
        self.end_headers()
        self.wfile.write(datos)

if __name__ == "__main__":
    puerto = int(os.environ.get("PUERTO", "8000"))
    print(f"Escuchando en http://127.0.0.1:{puerto}/pedidos (Ctrl+C para detener)")
    HTTPServer(("127.0.0.1", puerto), Manejador).serve_forever()
```

Cada pieza de las secciones anteriores está ahí, escondida o a la vista. `HTTPServer(("127.0.0.1", puerto), ...)` hace el `bind` y el `listen`, y `serve_forever()` es el bucle de `accept`. `BaseHTTPRequestHandler` analiza la petición y llama a un método según el verbo: `do_GET` para `GET`. El `if` sobre `self.path` es el enrutador más pequeño posible, con una sola fila. Y `responder()` arma la respuesta con su estado, sus dos cabeceras y su cuerpo. La dirección `127.0.0.1` es la de la propia máquina (*localhost*): el servidor solo acepta conexiones que vienen de tu computadora, que es lo seguro mientras se aprende.

Tres decisiones de la versión cero ya siguen los lineamientos de la API que este curso usa de punta a punta, y que el capítulo 14 explica a fondo:

- **El éxito va dentro de `{"data": ...}`**, y el error en un sobre fijo: `{"error": {"codigo": "...", "mensaje": "..."}, "traceId": "..."}`, con códigos en minúsculas y con guiones. Es el mismo sobre que usan los cursos de Aplicaciones web, TypeScript e Ingeniería de software.
- **El dinero va como texto decimal con su moneda**: `{"monto": "173.70", "moneda": "USD"}`. La suma se hace con `Decimal` porque los números de coma flotante no representan exactamente 13,90 ni 79,90: en Python, `13.9 + 2 * 79.9` da `173.70000000000002`. Con dinero, ese error de redondeo termina en un centavo que no cuadra.
- **El JSON va en `camelCase`**: `pedidoId`, `clienteId`, `creadoEn`.

Otras todavía no: la ruta no va bajo `/api/v1`, la fecha `creadoEn` no dice su zona horaria y los precios de cada línea salen como números. Son deudas anotadas, y se pagan en el capítulo 14.

> **Laboratorio interactivo: Un servidor de 20 líneas que contesta: cambia la ruta o el método y mira la respuesta cruda**
>
> Elige el método y la ruta, y mira la petición cruda que sale del cliente y la respuesta cruda que vuelve, con su línea de estado, sus cabeceras y su cuerpo. Compara dos servidores: la versión cero, hecha con `http.server`, y la del socket con enrutador. Prueba un `POST` en cada uno: en la versión cero contesta la biblioteca, no el código de Diego.
>
> Se usa en la página: https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-lab-1

### Práctica (en la terminal): Levanta la versión cero y pregúntale con `curl`

Vas a correr el servicio de pedidos en su versión cero y hacerle tres preguntas desde otra terminal. Necesitas el proyecto con su entorno virtual activado (la instalación está en la práctica anterior). En la primera terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap01_que_hace_un_servidor.servidor
```

En la segunda terminal:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/pedidos
curl.exe -i http://127.0.0.1:8000/productos
curl.exe -i -X POST http://127.0.0.1:8000/pedidos

# macOS y Linux
curl -i http://127.0.0.1:8000/pedidos
curl -i http://127.0.0.1:8000/productos
curl -i -X POST http://127.0.0.1:8000/pedidos
```

1. En la primera respuesta, busca el pedido 59521 y su `total`.
2. Compara las tres líneas de estado y los tres `Content-Type`.
3. Mira lo que escribió la primera terminal y detén el servidor con Ctrl+C.

**Qué observar:** la primera respuesta es `HTTP/1.0 200 OK` con `Content-Length: 325` y el total `{"monto": "173.70", "moneda": "USD"}`. La segunda es un 404 con el sobre de error del curso y un `traceId` distinto en cada intento. La tercera es `501 Unsupported method ('POST')`, con `Content-Type: text/html` y una página en inglés: la clase no tiene `do_POST`, así que contestó `http.server` con su respuesta por defecto, que no sigue los lineamientos. La primera terminal anota cada petición en una línea con la fecha y el código, en el formato de registro de `http.server`. Fíjate también en la versión: `http.server` contesta `HTTP/1.0` y cierra la conexión después de cada respuesta; el capítulo 2 la sube a HTTP/1.1.

## Lo que falta para producción: errores, registros, configuración y apagado ordenado

La versión cero funciona en la computadora de Diego. Ponerla delante de los clientes de Tienda Ejemplo es otra cosa. Un servidor de **producción** (*production*), el ambiente donde lo usan clientes reales, tiene que sobrevivir a lo que la computadora de un desarrollador nunca ve: peticiones malformadas, picos de tráfico, discos que se llenan, despliegues en mitad del día. La documentación de Python lo dice sin rodeos: `http.server` no se recomienda para producción, porque solo implementa lo básico. La lista de lo que falta es larga, y este curso la recorre entera; cuatro cosas, al menos, se pueden ver ya.

*Diagrama: **La versión cero y lo que le falta.** En el centro, una caja pequeña: `servidor.py`, 20 líneas. Arriba, en verde, las cuatro cosas que el archivo `produccion.py` agrega en este capítulo: errores en el sobre JSON con `traceId` (también el 405 y el 500), un registro por petición, configuración por variables de entorno que se valida al arrancar, y apagado ordenado con `SIGINT` y `SIGTERM`. Abajo, en gris y con línea punteada, lo que llega en capítulos siguientes, cada caja con su número: atender a muchos a la vez (3), una arquitectura que ordene el código (4 a 7), base de datos y cachés (9 y 10), autenticación (11), los lineamientos completos de la API (14), resiliencia ante fallas (22) y pruebas del servidor (24). La última caja recuerda que un framework resuelve varias de las grises de una vez, pero ninguna herramienta decide por ti cómo se comporta tu servicio cuando algo falla.* ([ver el diagrama](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html#01-diagrama-5))

**Errores que siempre contestan en el sobre.** La versión cero contesta 404 con el sobre del curso, pero un `POST` recibe la página HTML de `http.server`, y si el código lanza una excepción, el cliente recibe la conexión cortada. En `produccion.py`, todos los métodos pasan por el enrutador del capítulo (así el `POST` recibe un 405 en JSON con `Allow: GET`), y cualquier excepción inesperada termina en un solo lugar, el **borde** (*edge*) del servicio: se registra completa con su `traceId` y el cliente recibe un `500` con un mensaje genérico y ese mismo identificador. El detalle técnico nunca va en la respuesta. Cómo separar los errores esperados de los inesperados, y por qué el borde es el único lugar donde se atrapa todo, está en [Ingeniería de software, capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html).

**Un registro por petición.** Un **registro** (*log*) es la bitácora del servidor: una línea por cada cosa que pasa. La de `produccion.py` dice el `traceId`, el método, la ruta, el estado y cuánto tardó: `traceId=c699280111fd9c0f GET /pedidos -> 200 (0.2 ms)`. Cuando un cliente reclama con el `traceId` que vio en pantalla, esa línea es lo primero que se busca. En producción se prefiere un registro estructurado (una línea JSON por evento) que un sistema central pueda filtrar; cómo se recoge y se consulta eso en un sistema real está en [DevOps](https://aaramirez.github.io/devops/temario.html).

**Configuración que viene de afuera.** El puerto, la dirección de la base de datos o la clave de la pasarela de pagos cambian de una computadora a otra, de pruebas a producción. Si viven en el código, cada cambio es un cambio de código. La práctica que popularizó la metodología de las doce factores (*The Twelve-Factor App*) es leerlas de **variables de entorno** (*environment variables*). El servicio lee `PUERTO`, y `produccion.py` agrega algo más: si el valor no sirve, no arranca. `PUERTO=ocho` termina con un mensaje claro antes de atender a nadie. Fallar pronto y en voz alta es mejor que arrancar con un valor inventado.

**Apagado ordenado.** Un servidor en producción se detiene muchas veces al día: en cada despliegue, cada vez que se mueve a otra máquina. Si se detiene de golpe, las peticiones que estaba atendiendo se cortan a la mitad, y un pago cortado a la mitad es un problema serio. El **apagado ordenado** (*graceful shutdown*) tiene dos pasos: dejar de aceptar conexiones nuevas y esperar a que terminen las que ya están en curso. El aviso llega como una **señal** (*signal*) del sistema operativo: Ctrl+C en la terminal envía `SIGINT`, y los orquestadores envían `SIGTERM`. `produccion.py` atiende las dos: deja de aceptar, espera a los hilos que siguen respondiendo y recién entonces termina.

### Práctica (en la terminal): El servidor con lo mínimo para producción

Vas a ver los cuatro agregados de `produccion.py`: el registro, los errores en JSON, la configuración validada y el apagado ordenado. Necesitas el proyecto con su entorno virtual activado. En la primera terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap01_que_hace_un_servidor.produccion
```

En la segunda terminal:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/pedidos/59521
curl.exe -i -X POST http://127.0.0.1:8000/pedidos

# macOS y Linux
curl -i http://127.0.0.1:8000/pedidos/59521
curl -i -X POST http://127.0.0.1:8000/pedidos
```

Detén el servidor con Ctrl+C y vuelve a arrancarlo con un puerto que no sirve:

```
# Windows (PowerShell)
$env:PUERTO = "ocho"
python -m cap01_que_hace_un_servidor.produccion
Remove-Item Env:PUERTO

# macOS y Linux
PUERTO=ocho python -m cap01_que_hace_un_servidor.produccion
```

1. Compara la cabecera `X-Trace-Id` de la respuesta al `POST` con el `traceId` del cuerpo y con la línea del registro.
2. Lee las tres últimas líneas que escribe el servidor al detenerlo.

**Qué observar:** el `POST` ya no recibe la página HTML de la versión cero: recibe `405 Method Not Allowed` con `Allow: GET` y el sobre `{"error": {"codigo": "metodo-no-permitido", ...}, "traceId": "..."}`, y ese mismo valor aparece en la cabecera `X-Trace-Id` y en la línea del registro. Al pulsar Ctrl+C, el servidor escribe «Ctrl+C recibido», «apagando: espero a que terminen las peticiones en curso» y «apagado». Con `PUERTO=ocho` no llega a escuchar: imprime `PUERTO inválido: 'ocho'. Usa un número entre 1 y 65535.` y termina.

> **En la práctica.** **Dónde vive un servidor hoy.** Casi nadie pone su propio bucle de `accept` delante de los clientes. En Python, el código de la aplicación se escribe con un framework (Flask, Django, FastAPI) y lo sirve un **servidor de aplicaciones** (*application server*) separado, como Gunicorn o Uvicorn, que maneja los sockets, los procesos y los hilos; los dos se entienden por una interfaz estándar, WSGI (PEP 3333) o ASGI. Delante suele ir un **proxy inverso** (*reverse proxy*), como Nginx, Caddy o el balanceador de un proveedor de nube, que recibe las conexiones de Internet, termina el cifrado HTTPS y reparte las peticiones entre varias copias del servicio. En Java, Spring Boot trae su servidor adentro (Tomcat, Jetty o Undertow); en Node, el propio entorno abre el socket. Los orquestadores como Kubernetes avisan con `SIGTERM` antes de detener un servicio y, por defecto, esperan 30 segundos antes de forzarlo: es el tiempo que tiene el apagado ordenado para terminar. Todos son ejemplos públicos; las piezas son las de este capítulo: un proceso, un puerto, un socket por conexión, un enrutador y unos manejadores.

## Lo que te llevas

**Petición, enrutamiento, manejador y respuesta: el esqueleto de todo framework.** Un servidor es un proceso que pide un puerto, escucha, acepta una conexión, lee bytes y escribe bytes. Que esos bytes sean una petición es un acuerdo del protocolo: una línea de inicio con el método, la ruta y la versión, unas cabeceras, una línea vacía y un cuerpo cuyo largo dice `Content-Length`. Con la petición ya convertida en datos, el enrutador elige el manejador según el método y la ruta, y distingue la ruta que no existe (404) de la que existe con otro método (405 con `Allow`). El manejador no sabe nada de sockets: recibe datos y devuelve datos. La versión cero del servicio de pedidos de Tienda Ejemplo cabe en 20 líneas con `http.server`, ya devuelve el pedido 59521 de Renata dentro de `{"data": ...}` con su total en decimal, y deja anotada su deuda: errores siempre en el sobre, un registro por petición, configuración desde afuera y apagado ordenado. En el capítulo siguiente, el mismo servidor aprende a hablar HTTP de verdad: métodos con su significado, códigos de estado, caché y cookies.

## Pruébate

### Pruébate

- **¿Qué distingue a un cliente de un servidor, si los dos son programas?**
  Respuesta: El cliente inicia la conversación con una petición; el servidor espera en un puerto y contesta. Un mismo programa puede ser servidor para unos y cliente para otros, como el servicio de pedidos, que contesta a la web y le pregunta a la pasarela de pagos.
- **¿Por qué el servicio del curso escucha en el puerto 8000 y no en el 80?**
  Respuesta: Porque los puertos del 0 al 1023 son los bien conocidos y, en Linux, por defecto solo un administrador puede abrirlos. El 8000 está en el rango de los registrados y lo abre cualquier usuario.
- **¿Cómo sabe el servidor dónde terminan las cabeceras y dónde termina el cuerpo?**
  Respuesta: Las cabeceras terminan en la primera línea vacía (`\r\n\r\n`); el cuerpo tiene tantos bytes como diga la cabecera `Content-Length`.
- **¿Cuándo corresponde un 404 y cuándo un 405?**
  Respuesta: 404 cuando ninguna ruta coincide; 405 cuando la ruta existe pero no acepta ese método, y en ese caso la respuesta lleva la cabecera `Allow` con los métodos que sí acepta.
- **¿Por qué la versión cero suma el total con `Decimal` y lo devuelve como texto?**
  Respuesta: Porque un número de coma flotante no representa exactamente 13,90 ni 79,90 (`13.9 + 2 * 79.9` da `173.70000000000002`), y con dinero ese error termina en centavos que no cuadran. El texto `"173.70"` con su moneda llega exacto a cualquier cliente.
- **¿Qué hace un apagado ordenado que no hace un apagado de golpe?**
  Respuesta: Deja de aceptar conexiones nuevas y espera a que terminen las peticiones en curso antes de detener el proceso, para no cortar un pedido o un pago a la mitad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la cola de conexiones pendientes (*backlog*) del `listen` y qué pasa cuando se llena?
   Pista: busca «listen backlog SYN queue accept queue».
2. ¿Por qué un servidor que se reinicia a veces no puede volver a abrir su puerto durante unos segundos, y qué tiene que ver el estado `TIME_WAIT`?
   Pista: busca «TIME_WAIT SO_REUSEADDR».
3. ¿Qué es la codificación por trozos (*chunked transfer encoding*) y cuándo la usa un servidor en lugar de `Content-Length`?
   Pista: busca «HTTP chunked transfer encoding».
4. ¿Qué diferencia hay entre `SIGTERM`, `SIGINT` y `SIGKILL`, y por qué un programa no puede atrapar `SIGKILL`?
   Pista: busca «Unix signals SIGKILL cannot be caught».
5. ¿Qué son WSGI y ASGI, y por qué Python necesitó una segunda interfaz?
   Pista: busca «PEP 3333» y «ASGI specification».

## Para saber más

### Para saber más

- [http.server: HTTP servers](https://docs.python.org/3/library/http.server.html) · la documentación oficial del módulo que usa la versión cero, con su advertencia sobre producción, en inglés
- [Socket Programming HOWTO](https://docs.python.org/3/howto/sockets.html) · la guía oficial de Python sobre sockets: crear, conectar, escuchar y aceptar, en inglés
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) · la norma que define la forma de los mensajes de HTTP/1.1: línea de inicio, cabeceras y cuerpo, en inglés
- [Generalidades del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview) · la introducción de MDN a clientes, servidores y mensajes de HTTP
- [La aplicación de doce factores](https://12factor.net/es/) · la metodología que popularizó la configuración en variables de entorno y los procesos desechables con apagado ordenado
