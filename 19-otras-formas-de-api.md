---
titulo: "Otras formas de API: GraphQL, gRPC y WebSockets"
curso: "Backend y APIs"
posicion: "Capítulo 19 de 25"
url: https://aaramirez.github.io/backend/19-otras-formas-de-api.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Otras formas de API: GraphQL, gRPC y WebSockets

*REST no es la única manera de exponer un servicio. La app de Tienda Ejemplo quiere armar la pantalla del pedido 59521 en un solo viaje, el servicio de envíos quiere hablar con pedidos en binario y sin rodeos, y el chat de soporte necesita que el servidor hable primero. Este capítulo arma esa misma pantalla en REST, GraphQL y gRPC, cuenta viajes, bytes y campos, muestra el problema N+1 de GraphQL y el streaming de gRPC, abre un WebSocket escrito a mano y termina con un criterio para elegir: quién consume la API y cómo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/19-otras-formas-de-api.html.

## GraphQL: el cliente pide la forma de los datos

Diego Paz tiene la API REST de pedidos funcionando y bien diseñada: recursos en plural, el sobre `{"data": …}`, el dinero en texto decimal. Un lunes llega el pedido del equipo de la app: la pantalla «detalle del pedido» tarda en aparecer en los celulares con mala señal. Diego abre las DevTools y cuenta. Para mostrar el pedido 59521 de Renata Ortiz, con su estado, su total, el nombre de la clienta y el nombre de cada producto, la app hace **cuatro** peticiones: el pedido, la clienta 1042 y los productos 17 y 88. Y cada respuesta trae el recurso entero, aunque la pantalla use una parte.

> **Imagínalo así.** Piensa en dos maneras de pedir en un restaurante. En la primera hay menús fijos: pides el «menú del día» y te traen entrada, plato, postre y bebida, aunque solo querías el plato; si además quieres pan, es otro viaje del mesero. En la segunda, escribes en una hoja exactamente lo que quieres («el plato sin salsa, pan y agua») y el mesero vuelve una sola vez con eso. REST es el menú fijo: recursos completos, uno por viaje. GraphQL es la hoja: el cliente describe la forma de lo que quiere y recibe esa forma.

Los dos problemas que Diego encontró tienen nombre. **Traer de más** (*over-fetching*) es recibir campos que la pantalla no usa: el correo y la ciudad de Renata, el SKU, la categoría y el precio de cada producto. **Traer de menos** (*under-fetching*) es que un recurso no alcance y haya que pedir otro, y otro: el pedido trae el `productoId` de cada línea, pero no su nombre. En una red de oficina no se nota; en un celular con 300 milisegundos de latencia, cuatro viajes en cadena son más de un segundo de pantalla en blanco.

**GraphQL** (*Graph Query Language*, lenguaje de consulta de grafos) nació en Facebook en 2012 por el mismo problema, con la app de noticias en celulares, y se publicó como especificación abierta en 2015. Hoy la cuida la GraphQL Foundation, dentro de la Linux Foundation. La idea central es que el servidor publica un **esquema** (*schema*) con los tipos y sus relaciones, y el cliente envía una **consulta** (*query*) que dice qué campos quiere, anidados como los quiere:

```
query DetallePedido($id: ID!) {
  pedido(id: $id) {
    pedidoId
    estado
    total { monto moneda }
    cliente { nombre }
    lineas { cantidad producto { nombre } }
  }
}
```

La respuesta tiene exactamente esa forma, ni un campo más:

```
{"data": {"pedido": {"pedidoId": "59521", "estado": "entregado",
  "total": {"monto": "173.70", "moneda": "USD"}, "cliente": {"nombre": "Renata Ortiz"},
  "lineas": [{"cantidad": 1, "producto": {"nombre": "Reloj de pared modelo C"}},
             {"cantidad": 2, "producto": {"nombre": "Parlante modelo D"}}]}}}
```

Tres cosas cambian respecto de REST. Hay **un solo punto de entrada**, casi siempre `POST /graphql`, en lugar de una URL por recurso: el «qué» va en la consulta, no en la ruta. Las operaciones se llaman de otra manera: **consultas** (*queries*) para leer, **mutaciones** (*mutations*) para escribir y **suscripciones** (*subscriptions*) para recibir avisos, que suelen viajar por WebSockets. Y los errores no usan los códigos de estado de HTTP de la misma forma: una respuesta GraphQL suele llegar con `200 OK` y, si algo falló, con una lista `errors` junto a `data`, que puede venir a medias. Para quien opera la API, eso significa que el 200 ya no dice si la petición salió bien; hay que mirar adentro.

En el proyecto, la misma pantalla con las tres formas da estas cifras, contadas sobre el cuerpo de cada respuesta:

*Diagrama: **La misma pantalla en REST, GraphQL y gRPC.** Tres columnas, una por forma de API, con la pantalla «detalle del pedido 59521» arriba de las tres: estado, total, nombre de la clienta y, por línea, producto y cantidad, 9 campos en total. REST: cuatro flechas de ida y vuelta (`/pedidos/59521`, `/clientes/1042`, `/productos/17`, `/productos/88`), 743 bytes y 33 campos recibidos, de los que sobran 24 (en naranja). GraphQL: una flecha a `POST /graphql`, 270 bytes de respuesta (más 190 de la consulta que sube) y 9 campos. gRPC: una flecha a `Pedidos/ObtenerPedido`, 98 bytes en Protocol Buffers y 9 campos. Abajo, la regla: REST cuesta viajes y campos de más; GraphQL y gRPC, un contrato más estricto del lado del servidor.* ([ver el diagrama](https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-diagrama-1))

GraphQL no es gratis, y conviene decirlo pronto. La caché de HTTP, que en el capítulo 2 hacía el trabajo con `ETag` y `Cache-Control`, se apoya en que cada recurso tiene su URL y se lee con `GET`; con un único `POST /graphql`, esa caché no sirve y hay que resolverla en el cliente (Apollo Client y Relay guardan los objetos por su identificador) o con **consultas persistidas** (*persisted queries*), en las que el cliente envía el *hash* de una consulta ya registrada. Y como el cliente decide la forma, también puede pedir algo enorme: los servidores en producción limitan la profundidad y el costo de cada consulta.

## Esquema, resolvers y el problema N+1 de GraphQL

El esquema es el contrato. Se escribe en **SDL** (*Schema Definition Language*, lenguaje de definición de esquemas), que se lee casi como una lista de tipos:

```
type Query { pedido(id: ID!): Pedido }

type Pedido {
  pedidoId: ID!
  estado: String!
  total: Dinero!
  cliente: Cliente!
  lineas: [Linea!]!
}

type Linea { cantidad: Int! precioUnitario: Dinero! producto: Producto! }
type Dinero { monto: String! moneda: String! }
```

El signo `!` dice que el campo nunca es nulo, y `[Linea!]!` es una lista no nula de líneas no nulas. `Dinero` repite la decisión de los lineamientos del curso: el monto viaja como texto decimal con su moneda, nunca como un número de coma flotante. Con el esquema, el servidor **valida** cada consulta antes de ejecutarla: si alguien pide `pedido { tarjeta }`, la respuesta es un error «Cannot query field 'tarjeta'» sin tocar la base. Y el esquema se puede preguntar a sí mismo con la **introspección** (*introspection*), que es lo que usan las herramientas como GraphiQL para autocompletar mientras escribes.

Cada campo que necesita datos tiene un **resolver** (*resolver*, resolutor): una función que recibe el objeto padre y devuelve el valor del campo. En el proyecto, con graphql-core (la versión en Python de la implementación de referencia), el resolver de `Pedido.cliente` es una línea:

```
campos["cliente"].resolve = lambda p, info: dict(info.context["base"].cliente(p["cliente_id"]))
```

Ejecutar una consulta es recorrer el árbol: el resolver de `pedido` trae la fila del pedido; con ella, el de `cliente` trae la clienta y el de `lineas` trae las líneas; y por **cada** línea, el resolver de `producto` trae su producto. Esa última frase esconde el problema más conocido de GraphQL. Si cada resolver hace su propia consulta, un pedido con N líneas cuesta una consulta para el pedido, una para la clienta, una para las líneas y **N** para los productos. Es el **problema N+1** (*N+1 problem*): una consulta para la lista y una más por cada elemento.

*Diagrama: **Los resolvers recorren el árbol, y el N+1 aparece en las hojas.** A la izquierda, el árbol de la consulta `DetallePedido`: `pedido` arriba, y debajo `total`, `cliente` y `lineas`; de `lineas` cuelgan dos nodos `producto`. A cada nodo lo acompaña la consulta SQL que hace su resolver. En la columna del medio, la versión ingenua: `SELECT … FROM pedidos`, `SELECT … FROM lineas`, `SELECT … FROM clientes` y dos `SELECT … FROM productos WHERE producto_id = ?`, cinco en total, con las dos últimas en naranja. En la columna de la derecha, la versión por lotes: las dos consultas de productos se juntan en una sola `WHERE producto_id IN (17, 88)`, cuatro en total. Abajo, la curva: con 10 líneas, 13 consultas contra 4.* ([ver el diagrama](https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-diagrama-2))

Con las dos líneas del pedido 59521 la diferencia es chica: cinco consultas contra cuatro. Pero la cuenta crece con el pedido. Las pruebas del proyecto arman un pedido de prueba con los diez productos de la muestra, y ahí son 13 consultas contra 4. En una pantalla que lista 50 pedidos con su clienta, el N+1 son 51 consultas, y nadie lo nota en la oficina hasta que la base se pone lenta.

La solución clásica es el **DataLoader**, una biblioteca que Facebook publicó en 2015 junto con GraphQL: en lugar de ir a la base de inmediato, cada resolver le pide su producto al cargador; el cargador espera a que todos los resolvers de esa ronda hayan pedido, junta las claves y hace una sola consulta `WHERE producto_id IN (…)`. Además guarda lo que trajo durante la petición, así que dos líneas del mismo producto no lo leen dos veces. En el proyecto, la versión por lotes hace lo mismo sin la biblioteca: el resolver de `lineas` trae todos los productos de una vez y los deja colgados de cada línea.

### Práctica (en la terminal): La misma pantalla en REST, GraphQL y gRPC, y el N+1 contado

Vas a descargar el proyecto, instalar las bibliotecas de este capítulo y comparar las tres formas de API con las cifras de la figura. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del `requisitos.txt`.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -r cap19_otras_formas_de_api/requisitos.txt
python -m cap19_otras_formas_de_api.comparar
python -m pytest cap19_otras_formas_de_api -v

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r cap19_otras_formas_de_api/requisitos.txt
python -m cap19_otras_formas_de_api.comparar
python -m pytest cap19_otras_formas_de_api -v
```

1. En la tabla de `comparar`, anota viajes, bytes y campos de cada forma.
2. En la salida de las pruebas, busca `test_n_mas_uno_con_el_pedido_59521` y `test_n_mas_uno_crece_con_las_lineas`.
3. Abre `cap19_otras_formas_de_api/api_graphql.py` y busca la función `linea_producto`: es el resolver que hace una consulta por línea.

**Qué observar:** REST hace 4 viajes y trae 743 bytes con 33 campos; GraphQL, 1 viaje, 270 bytes y los 9 campos que la pantalla usa; gRPC, 1 viaje y 98 bytes. Las pruebas terminan en `16 passed`. La base cuenta cada `SELECT` (`tienda.py` usa `set_trace_callback` de `sqlite3`), y por eso las pruebas pueden afirmar 5 consultas contra 4 para el pedido 59521, y 13 contra 4 para el pedido de diez líneas. El N+1 no se ve en la respuesta: se ve contando lo que llega a la base.

## gRPC: contratos con Protocol Buffers y HTTP/2

GraphQL resuelve el problema de las pantallas. Entre servicios el problema es otro. Cuando el servicio `envios` le pregunta a `pedidos` por un pedido, no hay un celular con mala señal ni una pantalla que cambie cada semana: hay dos programas del mismo equipo, en el mismo centro de datos, que se llaman miles de veces por minuto y quieren un contrato estricto, rápido y con tipos.

> **Imagínalo así.** Un formulario impreso en una oficina pública: cada casilla tiene un número y un tipo (fecha, número, texto), y quien lo procesa no necesita leer etiquetas, solo mira la casilla 4. Es más rígido que una carta libre, pero se llena y se lee mucho más rápido, y nadie confunde «fecha de nacimiento» con «fecha de hoy». gRPC es ese formulario: el contrato numera cada campo y ambos lados lo conocen de antemano.

**gRPC** es un sistema de **llamadas a procedimientos remotos** (*RPC*, *Remote Procedure Call*): el cliente llama a una función como si fuera local, `stub.ObtenerPedido(...)`, y la llamada viaja por la red al servidor. Google lo publicó como código abierto en 2015, a partir de un sistema interno llamado Stubby, y hoy es un proyecto de la **CNCF** (*Cloud Native Computing Foundation*). Se apoya en dos piezas.

La primera son los **Protocol Buffers** (*protobuf*), el formato de Google para describir y serializar datos, abierto en 2008. El contrato se escribe en un archivo `.proto`:

```
syntax = "proto3";
package tienda.pedidos.v1;

service Pedidos {
  rpc ObtenerPedido (ObtenerPedidoRequest) returns (Pedido);
  rpc SeguirPedido (SeguirPedidoRequest) returns (stream EventoPedido);
}

message Pedido {
  int64 pedido_id = 1;
  string estado = 2;
  Dinero total = 3;
  Cliente cliente = 4;
  repeated Linea lineas = 5;
}
```

Los números `= 1`, `= 2` no son valores: son las **etiquetas de campo** (*field numbers*), y son lo que viaja por la red en lugar del nombre. Por eso el mensaje del pedido 59521 pesa 98 bytes en lugar de los 270 del JSON de GraphQL: `estado` no se escribe como siete letras entre comillas, sino como la etiqueta 2 y el largo del texto. Y por eso hay una regla sagrada al cambiar un `.proto`: una etiqueta no se cambia ni se reutiliza nunca, porque los programas que ya están en producción la siguen leyendo con el significado viejo.

Del `.proto`, el compilador `protoc` genera el código de los dos lados en el lenguaje de cada uno: el **stub** del cliente (en inglés, «talón»: el representante local del servicio remoto), con un método por cada `rpc`, y la clase base del servidor, que el programador completa. Un servicio en Go y otro en Python comparten el mismo `.proto` y se entienden sin que nadie escriba un analizador de JSON. En el proyecto ni siquiera hay archivos generados: `grpc.protos_and_services` compila el `.proto` al importar el módulo.

La segunda pieza es **HTTP/2** ([RFC 9113](https://www.rfc-editor.org/rfc/rfc9113)): gRPC viaja sobre una sola conexión TCP en la que cada llamada es un **flujo** (*stream*) independiente, multiplexado con los demás, con las cabeceras comprimidas. Cada mensaje va precedido de un marco de 5 bytes (un indicador de compresión y el largo), y el resultado de la llamada viaja al final como un **tráiler** (*trailer*) con un estado propio de gRPC: `OK`, `NOT_FOUND`, `DEADLINE_EXCEEDED`, `UNAVAILABLE` y una docena más. Cada llamada lleva además un **plazo** (*deadline*): el `timeout=5` del cliente del proyecto viaja al servidor, que sabe cuánto le queda para contestar.

*Diagrama: **De un archivo .proto a una llamada gRPC.** Arriba, `pedidos.proto` entra en `protoc`, que genera dos piezas: el *stub* del cliente (en el servicio `envios`) y la base del servidor (en el servicio `pedidos`). Abajo, el diagrama de secuencia sobre una conexión HTTP/2: ① `envios` llama `ObtenerPedido(pedido_id=59521)`; viaja como un flujo con cabeceras (`:path /tienda.pedidos.v1.Pedidos/ObtenerPedido`, `content-type: application/grpc`, `grpc-timeout: 5S`) y un marco de datos de 5 + 4 bytes. ② `pedidos` responde con un marco de datos de 5 + 98 bytes. ③ El tráiler cierra el flujo con `grpc-status: 0` (OK). Abajo, una nota: un pedido que no existe vuelve con `grpc-status: 5` (NOT_FOUND) y sin datos.* ([ver el diagrama](https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-diagrama-3))

gRPC tiene su costo. Un navegador no puede hablarle directamente, porque no expone los tráileres de HTTP/2 a JavaScript; para eso existe **gRPC-Web**, que necesita un traductor en el medio (un proxy como Envoy), o protocolos compatibles como Connect. Un mensaje binario no se lee con `curl` ni en las DevTools sin el `.proto` a mano. Y el contrato estricto obliga a coordinar: cambiar un campo es cambiar el `.proto` y volver a generar en todos los servicios que lo usan.

## *Streaming* en gRPC

Un `rpc` no tiene por qué ser una pregunta y una respuesta. La palabra `stream` en el `.proto` cambia la forma de la llamada, y gRPC tiene cuatro:

| Tipo | En el `.proto` | Ejemplo en la tienda |
|---|---|---|
| Unaria (*unary*) | `rpc F (A) returns (B)` | `ObtenerPedido`: un pedido, una respuesta |
| Streaming del servidor | `rpc F (A) returns (stream B)` | `SeguirPedido`: un pedido, y un evento por cada cambio de estado |
| Streaming del cliente | `rpc F (stream A) returns (B)` | `envios` sube las lecturas de un lote de etiquetas y recibe un resumen |
| Bidireccional | `rpc F (stream A) returns (stream B)` | un canal de chat entre dos servicios |

En el streaming del servidor, el cliente hace una sola llamada y lee mensajes a medida que llegan, sobre el mismo flujo de HTTP/2. En el proyecto, `SeguirPedido(59521)` devuelve cuatro eventos, uno cada 0,3 segundos (simulados): `creado` a las 19:32:05, `pagado` a las 19:35:05, `enviado` y `entregado`, estos dos sin hora porque la muestra de la tienda no la trae. En Python, el servidor es un generador que hace `yield` por cada evento, y el cliente, un `for` sobre la llamada:

```
for evento in stub.SeguirPedido(pb.SeguirPedidoRequest(pedido_id=59521), timeout=10):
    print(evento.estado, evento.ocurrido_en)
```

El flujo es de HTTP/2, así que hereda su **control de flujo** (*flow control*): si el cliente lee despacio, el servidor no puede llenarle la memoria, porque HTTP/2 solo le deja enviar lo que el otro lado anunció que puede recibir.

### Práctica (en la terminal): Un servidor gRPC, una llamada unaria y un streaming

Vas a levantar el servidor gRPC de pedidos y llamarlo desde otra terminal. Necesitas el proyecto con el entorno virtual activado y el `requisitos.txt` del capítulo instalado (la práctica anterior). En la primera terminal:

```
python -m cap19_otras_formas_de_api.servidor_grpc
```

En una segunda terminal, desde la carpeta `pedidos-ejemplo` y con el entorno virtual activado:

```
python -m cap19_otras_formas_de_api.cliente_grpc
```

1. Mira cómo los eventos de `SeguirPedido` aparecen de a uno, no todos juntos.
2. Abre `cap19_otras_formas_de_api/servidor_grpc.py` y busca el `yield` de `SeguirPedido`.
3. Detén el servidor con Ctrl+C y corre el cliente otra vez.

**Qué observar:** la llamada unaria trae el pedido 59521 en 98 bytes de Protocol Buffers, y el streaming entrega `creado`, `pagado`, `enviado` y `entregado` por la misma llamada, cada uno cuando el servidor lo produce. El pedido 1 vuelve como `NOT_FOUND: pedido-no-encontrado: 1`, con el código estable de los lineamientos dentro del detalle. Con el servidor detenido, el cliente falla con `UNAVAILABLE`: es el estado de gRPC para «no hay nadie al otro lado», el que el capítulo 22 trata como un fallo que se puede reintentar.

> **Laboratorio interactivo: La misma consulta de un pedido con su cliente y sus líneas en REST, GraphQL y gRPC: viajes, bytes y campos**
>
> Marca qué campos necesita la pantalla y cuántas líneas tiene el pedido, y elige la latencia de la red. Mira, para cada forma, cuántos viajes hace, cuántos bytes trae, cuántos campos sobran y cuánto tarda en total. Con GraphQL, activa «resolvers por lotes» y mira cómo cambia el número de consultas a la base. Con el pedido 59521 tal como está, las cifras son las de `comparar.py`.
>
> La pantalla «detalle del pedido» de la app, armada con las tres formas de API del proyecto. Los bytes son los del cuerpo de cada respuesta (JSON compacto o Protocol Buffers), calculados con los datos de la muestra de Tienda Ejemplo; el tiempo es solo la latencia por la cantidad de rondas (simulado).
>
> Se usa en la página: https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-lab-1

## WebSockets: un canal en ambos sentidos

Hay un caso que ni REST, ni GraphQL, ni el gRPC de los navegadores resuelven bien: cuando el servidor tiene algo que decir y el cliente no lo preguntó. El chat de soporte de la tienda es el ejemplo: Renata escribe «¿Dónde está mi pedido 59521?» y, unos segundos después, quien atiende contesta. En HTTP, el servidor solo responde peticiones; para recibir esa respuesta, el navegador tendría que estar preguntando todo el tiempo.

> **Imagínalo así.** HTTP es el correo: mandas una carta y esperas la respuesta, y si quieres saber si hay novedades, tienes que escribir otra vez. Un WebSocket es una llamada telefónica: se marca una vez, el otro contesta, y desde ahí los dos hablan cuando quieren, por la misma línea, hasta que alguien cuelga.

El protocolo **WebSocket** ([RFC 6455](https://www.rfc-editor.org/rfc/rfc6455), de 2011) abre un canal **bidireccional** (*full-duplex*, en ambos sentidos a la vez) sobre una conexión TCP. Empieza como una petición HTTP normal con un pedido de cambio, el **saludo** (*handshake*):

```
GET /chat HTTP/1.1
Host: localhost:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

Si el servidor acepta, responde `101 Switching Protocols` y una prueba de que entendió el pedido: `Sec-WebSocket-Accept`, que es el SHA-1 de la clave del cliente concatenada con un identificador fijo que define la RFC, en Base64. Para la clave de arriba, la RFC dice que debe salir `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`, y es lo que responde el chat del proyecto. Desde ese momento, la conexión deja de hablar HTTP: por ella viajan **marcos** (*frames*), pequeños paquetes con un tipo (texto, binario, cierre, *ping*, *pong*) y un largo. Los marcos que manda el cliente van **enmascarados** con cuatro bytes al azar, una protección que la RFC exige para que un proxy viejo no confunda los datos con peticiones HTTP.

*Diagrama: **El saludo de un WebSocket y la conversación que sigue.** Tres participantes: el navegador de Renata, el servidor del chat y la pestaña de quien atiende. ① El navegador envía `GET /chat` con `Upgrade: websocket` y su `Sec-WebSocket-Key`. ② El servidor responde `101 Switching Protocols` con `Sec-WebSocket-Accept`; desde aquí la línea de la conexión cambia de color: ya no es HTTP. ③ Renata envía un marco de texto enmascarado: «¿Dónde está mi pedido 59521?». ④ El servidor lo difunde a la otra pestaña. ⑤ El asistente responde «El pedido 59521 está entregado.» en un marco sin máscara, que llega a las dos pestañas sin que nadie lo haya pedido. ⑥ *Ping* y *pong* cada cierto tiempo mantienen viva la conexión. ⑦ Un marco de cierre con el código 1000 la termina. A la derecha, la barra: un viaje de ida y vuelta para abrir, y después, ninguno por mensaje.* ([ver el diagrama](https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-diagrama-4))

El chat del proyecto está escrito solo con la biblioteca estándar, en unas 150 líneas, para que se vea todo: el saludo, la máscara y el largo de 7, 16 o 64 bits. En producción nadie lo escribe a mano: se usa la biblioteca `websockets` en Python, Socket.IO o `ws` en Node, o el soporte que traen FastAPI, Django Channels, Spring o ASP.NET Core con SignalR. Esas bibliotecas resuelven lo que el ejemplo deja fuera: mensajes partidos en varios marcos, compresión, límites de tamaño y reconexión.

Un WebSocket abierto cambia la manera de operar el servidor. Cada cliente es una conexión que vive minutos u horas, y el servidor guarda en memoria quién está conectado. Eso tiene tres consecuencias: el servidor necesita un modelo de concurrencia que aguante miles de conexiones quietas (el event loop o los hilos virtuales del capítulo 3); un balanceador de carga tiene que dejar pasar el `Upgrade` y no cortar las conexiones largas; y si hay varias copias del servidor, un mensaje que llega a una tiene que llegar a los clientes conectados a las otras, cosa que se resuelve con un canal de publicar/suscribir como el del capítulo 20. Además, el saludo es HTTP: la autenticación se hace ahí, con la cookie o con un token, y conviene revisar la cabecera `Origin`, porque el navegador no aplica CORS a los WebSockets.

### Práctica (en el navegador): Mira el saludo 101 y los marcos de un chat real

Vas a levantar el chat de soporte del proyecto y abrirlo en dos pestañas del navegador, con las DevTools abiertas. Necesitas el proyecto con el entorno virtual activado (no hace falta el `requisitos.txt`). En una terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap19_otras_formas_de_api.chat_websocket
```

1. Abre `http://localhost:8000/` en dos pestañas. En la primera, abre las DevTools (F12), pestaña Red (*Network*), filtra por `WS` y recarga la página.
2. Escribe en la segunda pestaña «¿Dónde está mi pedido 59521?» y presiona «Enviar».
3. En la primera pestaña, haz clic en la petición `chat` de las DevTools y mira sus cabeceras y la pestaña Mensajes (*Messages*).
4. Si quieres ver el saludo sin navegador, en otra terminal corre el `curl` del README del capítulo, que usa la clave de ejemplo de la [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455).

**Qué observar:** la petición `chat` tiene el estado `101 Switching Protocols` y las cabeceras `Upgrade: websocket` y `Sec-WebSocket-Accept`. En Mensajes aparecen dos marcos que la primera pestaña no pidió: tu mensaje y la respuesta del asistente, «El pedido 59521 está entregado.». No hay una petición nueva por mensaje: todo viaja por la misma conexión, que sigue abierta mientras la página lo esté. El `curl` devuelve `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`, el valor que la RFC da para esa clave.

## SSE, WebSockets o consultas periódicas

Un canal bidireccional es mucho para lo que muchas pantallas necesitan. Hay cuatro maneras de que el navegador se entere de algo que pasó en el servidor, y conviene compararlas con el mismo caso: un minuto de chat en el que quien atiende escribe en los segundos 7, 19, 42 y 50.

Las **consultas periódicas** (*polling*) son lo más simple: cada cierto intervalo, el navegador pregunta «¿hay algo nuevo?». Funcionan con cualquier servidor y cualquier proxy, pero cuestan peticiones vacías y espera. Con una consulta cada 5 segundos, el navegador hace 12 peticiones en el minuto, 8 vuelven vacías, y cada mensaje tarda en promedio 1,75 segundos en aparecer. Preguntar cada 2 segundos baja la espera a medio segundo a cambio de 30 peticiones, 26 de ellas vacías; preguntar cada 10 la sube a 3 segundos.

Las **consultas largas** (*long polling*) son un truco sobre lo mismo: el navegador pregunta y el servidor **retiene** la respuesta hasta que tiene algo que contar (o hasta un tiempo máximo). Al recibir, el navegador vuelve a preguntar de inmediato. Son 5 peticiones en el minuto, una por mensaje más la que queda esperando, ninguna vacía y casi sin espera. Fue la técnica de los chats web de los años 2000, antes de que existieran los WebSockets.

Los **eventos enviados por el servidor** (*SSE*, *Server-Sent Events*) son una sola petición `GET` que el servidor deja abierta y en la que va escribiendo eventos, con el tipo `text/event-stream`. Los define el estándar HTML, y el navegador los lee con `EventSource`, que además **se reconecta solo** y le dice al servidor, con la cabecera `Last-Event-ID`, cuál fue el último evento que recibió. Es el mismo mecanismo que el capítulo 17 usa para avisar el final de una conciliación larga. SSE va en un solo sentido, del servidor al cliente: lo que escribe Renata viaja en peticiones `POST` normales. Y viaja sobre HTTP corriente, así que pasa por los proxies, aprovecha HTTP/2 y usa la autenticación de siempre.

Los **WebSockets**, por último, son una conexión en ambos sentidos: un saludo y después marcos sin costo de petición. Son lo indicado cuando los dos lados hablan seguido: un chat, un juego, un editor compartido, una pantalla de operaciones que también envía órdenes.

*Diagrama: **Un minuto de chat con cuatro técnicas.** Cuatro líneas de tiempo de 0 a 60 segundos, una debajo de otra, con los cuatro mensajes del agente marcados en 7, 19, 42 y 50 como rombos. Consultas cada 5 segundos: doce marcas, ocho grises (vacías) y cuatro de color, y una línea corta desde cada rombo hasta la consulta que lo recoge (la espera); a la derecha, «12 peticiones · 8 vacías · espera media 1,75 s». Consulta larga: cinco peticiones largas encadenadas, cada una cerrada por un mensaje; «5 · 0 · ~0 s». SSE: una sola barra larga del servidor al navegador con cuatro eventos; «1 · 0 · ~0 s, solo del servidor al cliente». WebSocket: una barra con flechas en ambos sentidos; «1 · 0 · ~0 s, en ambos sentidos».* ([ver el diagrama](https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-diagrama-5))

> **Laboratorio interactivo: Un chat de soporte con WebSockets frente a consultas periódicas**
>
> Elige la técnica (consultas periódicas, consulta larga, SSE o WebSocket) y, para las periódicas, el intervalo con el deslizador. Mira en la línea de tiempo cuándo pregunta el navegador, cuáles peticiones vuelven vacías y cuánto espera cada mensaje del agente en aparecer. Después marca «Renata también escribe» y mira qué técnicas necesitan peticiones aparte para el otro sentido. Las cifras son las de `consultas_periodicas.py`.
>
> Simulación de 60 segundos. Arriba, los mensajes del agente; abajo, el navegador; las líneas verticales son sus peticiones.
>
> Se usa en la página: https://aaramirez.github.io/backend/19-otras-formas-de-api.html#19-lab-2

## Cómo elegir: REST hacia afuera, gRPC entre servicios, GraphQL para pantallas variadas

Con las cuatro formas sobre la mesa, la pregunta útil no es cuál es mejor, sino **quién consume la API y cómo**. La regla del título resume lo que hacen muchos equipos, y cada parte tiene una razón.

**REST hacia afuera.** Una API pública o de socios (la que usan las integraciones de las tiendas que venden en Tienda Ejemplo, o Pasarela Ejemplo al avisar un pago) la consumen programas que el equipo no controla, escritos en cualquier lenguaje, con `curl` para probar. REST es lo que todos entienden, se documenta con OpenAPI (capítulo 15), se cachea con HTTP y se protege con lo que ya existe: gateways, límites de tasa y claves. Los lineamientos del capítulo 14 son para esta API.

**gRPC entre servicios.** Entre `pedidos`, `pagos`, `inventario` y `envios`, del mismo equipo y en la misma red, pesan el rendimiento, los tipos y los plazos que viajan con cada llamada. El `.proto` es un contrato que se compila: si `envios` espera un campo que `pedidos` borró, el error aparece al generar el código, no a las tres de la mañana. Y el streaming sirve para seguir cambios sin inventar nada.

**GraphQL para pantallas variadas.** Cuando hay muchas pantallas (web, app, la vista de quien atiende el soporte) que cambian cada semana y necesitan combinaciones distintas de los mismos datos, GraphQL deja que cada una pida su forma sin que el backend agregue un endpoint por pantalla. Suele vivir como una capa delante de los servicios, que a su vez hablan REST o gRPC entre ellos. El capítulo 23 vuelve sobre esta idea con el **BFF** (*Backend for Frontend*), su pariente más simple.

**WebSockets o SSE para lo que pasa en vivo.** SSE si el servidor avisa y el cliente solo escucha (el estado de un pedido, una barra de progreso); WebSockets si los dos hablan seguido.

| Si quien consume es… | Y necesita… | Conviene |
|---|---|---|
| un sistema de terceros | estabilidad, documentación, caché | REST con OpenAPI |
| otro servicio del equipo | rendimiento, tipos, plazos, streaming | gRPC |
| varias pantallas que cambian seguido | pedir la forma exacta en un viaje | GraphQL (o un BFF) |
| un navegador que espera avisos | que el servidor hable primero | SSE |
| un navegador que conversa | los dos sentidos, seguido | WebSockets |

Nada obliga a elegir una sola. La misma tienda puede tener una API REST pública, gRPC entre sus servicios, una capa GraphQL para la app y un WebSocket para el chat, todos sobre el mismo servicio de pedidos. Lo que sí conviene es no mezclar sin razón: cada forma suma herramientas, pruebas y personas que la entiendan. Y cuando el cliente es una app en TypeScript del mismo equipo, existe una cuarta vía que comparte los tipos sin esquema aparte, tRPC, que se cuenta en [TypeScript, cap. 12 «Una aplicación de punta a punta»](https://aaramirez.github.io/typescript/12-punta-a-punta.html).

> **Un caso real.** GitHub anunció su API GraphQL en 2016, al lado de su API REST, con un argumento parecido al de Diego: sus integradores hacían muchas llamadas REST para armar una sola vista y recibían más datos de los que usaban. Las dos APIs conviven hasta hoy. La GraphQL no limita por cantidad de peticiones, como la REST, sino por **puntos**: cada consulta se cuesta según cuántos nodos puede llegar a traer, y una consulta demasiado grande se rechaza antes de ejecutarse. Es la respuesta de producción al riesgo que trae dejar que el cliente elija la forma. Del lado de gRPC, la propia documentación del proyecto cuenta que nació de Stubby, el sistema de RPC con el que los servicios internos de Google se llamaban entre sí desde hacía más de una década antes de abrirlo.

## Lo que te llevas

**Elegir la forma de API según quién la consume y cómo.** La pantalla del pedido 59521 mostró los dos costos de REST para una app: cuatro viajes en cadena y 24 campos de más. GraphQL los resuelve dejando que el cliente pida la forma exacta con un esquema que valida cada consulta, a cambio de perder la caché de HTTP, de vigilar el costo de lo que el cliente pide y de cuidar el N+1, que se esconde en los resolvers y se corrige con un DataLoader. gRPC es la opción entre servicios: un contrato `.proto` que se compila, mensajes binarios de 98 bytes en lugar de 743, plazos que viajan con la llamada y cuatro formas de streaming sobre HTTP/2. Para que el servidor hable primero, SSE alcanza cuando el aviso va en un solo sentido y los WebSockets abren un canal en ambos sentidos con un saludo `101`. Las consultas periódicas siguen siendo válidas cuando la espera no importa. En el capítulo siguiente, los servicios dejan de llamarse y empiezan a dejarse mensajes.

## Pruébate

### Pruébate

- **¿Qué son «traer de más» y «traer de menos», y cuál de los dos causó los cuatro viajes de la pantalla del pedido 59521?**
  Respuesta: Traer de más es recibir campos que no se usan (el correo de la clienta, el SKU de cada producto); traer de menos es que un recurso no alcance y haya que pedir otro. Los cuatro viajes vienen de traer de menos: el pedido trae el `productoId`, pero no el nombre del producto ni el de la clienta.
- **¿Por qué un pedido con 10 líneas cuesta 13 consultas con los resolvers ingenuos y 4 con los resolvers por lotes?**
  Respuesta: Porque el resolver de `producto` se ejecuta una vez por línea y cada vez hace su propia consulta: 3 consultas fijas (pedido, clienta, líneas) más 10. Por lotes, las 10 se juntan en una sola `WHERE producto_id IN (…)`: 3 más 1.
- **¿Por qué el mensaje gRPC del pedido pesa 98 bytes y el JSON de GraphQL 270, si traen los mismos 9 campos?**
  Respuesta: Porque Protocol Buffers no envía los nombres de los campos ni comillas ni llaves: envía la etiqueta numérica de cada campo, su tipo y su valor en binario. El JSON repite `"estado":`, `"nombre":` y los demás en cada respuesta.
- **¿Qué pasa si alguien cambia la etiqueta `= 2` de un campo en un `.proto` que ya está en producción?**
  Respuesta: Los programas que siguen con el `.proto` viejo leen la etiqueta 2 con el significado anterior: datos mal interpretados sin ningún error. Por eso una etiqueta no se cambia ni se reutiliza.
- **¿Qué responde un servidor que acepta un WebSocket, y qué viaja después por esa conexión?**
  Respuesta: Responde `101 Switching Protocols` con `Sec-WebSocket-Accept`, calculado a partir de la clave del cliente. Después la conexión deja de hablar HTTP y viajan marcos de texto, binarios, de *ping*, *pong* y cierre, en ambos sentidos.
- **¿Cuándo alcanza SSE y cuándo hace falta un WebSocket?**
  Respuesta: SSE alcanza cuando el servidor avisa y el cliente solo escucha, como el estado de un pedido; viaja sobre HTTP normal y se reconecta solo. Un WebSocket hace falta cuando los dos lados hablan seguido, como en un chat o un juego.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la federación de GraphQL y qué problema resuelve cuando cada servicio tiene su propio esquema?
   Pista: busca «GraphQL federation» y «Apollo Federation».
2. ¿Cómo codifica Protocol Buffers un número entero con el formato *varint*, y por qué los números chicos ocupan menos bytes?
   Pista: busca «protobuf encoding varint».
3. ¿Qué es la reflexión del servidor en gRPC (*server reflection*) y cómo la usan herramientas como grpcurl?
   Pista: busca «gRPC server reflection grpcurl».
4. ¿Cómo se abre un WebSocket sobre HTTP/2 y qué cambia respecto del saludo de HTTP/1.1?
   Pista: busca «[RFC 8441](https://www.rfc-editor.org/rfc/rfc8441) extended CONNECT».
5. ¿Qué es WebTransport y en qué se diferencia de un WebSocket?
   Pista: busca «WebTransport HTTP/3».

## Para saber más

### Para saber más

- [Introduction to GraphQL](https://graphql.org/learn/) · la guía oficial: esquema, consultas, mutaciones, suscripciones e introspección, en inglés
- [DataLoader](https://github.com/graphql/dataloader) · el repositorio de la biblioteca de agrupar y guardar consultas que corrige el N+1, con la explicación de cómo junta las claves, en inglés
- [Core concepts, architecture and lifecycle](https://grpc.io/docs/what-is-grpc/core-concepts/) · la documentación de gRPC sobre los cuatro tipos de llamada, los plazos y la cancelación, en inglés
- [Language Guide (proto 3)](https://protobuf.dev/programming-guides/proto3/) · la guía oficial de Protocol Buffers, con las reglas para cambiar un mensaje sin romper a nadie, en inglés
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455) · la norma del saludo, los marcos y la máscara, con el ejemplo de la clave que usa el capítulo, en inglés
- [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) · la sección del estándar HTML que define EventSource y el formato text/event-stream, en inglés
