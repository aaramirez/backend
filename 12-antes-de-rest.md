---
titulo: "Qué es una API y cómo se integraban los sistemas antes"
curso: "Backend y APIs"
posicion: "Capítulo 12 de 25"
url: https://aaramirez.github.io/backend/12-antes-de-rest.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es una API y cómo se integraban los sistemas antes

*El sistema de envíos de Tienda Ejemplo necesita saber qué pedidos preparar, y el de reportes, cuánto se vendió. Antes de que existiera REST, los sistemas ya se hablaban de cuatro maneras: dejándose archivos, leyendo la misma base de datos, llamando a una función de otra máquina como si fuera local y mandándose sobres XML con un contrato formal. Este capítulo arranca la parte de APIs con esa historia, con el pedido 59521 de Renata en cada época: qué resolvió cada forma, qué problema dejó y por qué al final ganó la web. El laboratorio pone lado a lado la misma consulta en SOAP y en REST, byte por byte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/12-antes-de-rest.html.

## Qué es una API: un contrato entre dos programas

El servicio de pedidos de Diego Paz ya sabe atender peticiones, guardar datos, cachear lo que se repite y saber quién le habla. Ahora le llegan pedidos de otros equipos. Envíos quiere saber cada día qué pedidos están pagados para preparar los paquetes. El equipo de datos de Natalia Herrera quiere las ventas para sus reportes. La app móvil quiere consultar el estado de un pedido. Cada uno podría resolverlo a su manera, y durante décadas así se hizo. Esta parte del curso trata de cómo hacerlo bien, y empieza por la palabra que lo ordena todo.

> **Imagínalo así.** Piensa en la carta de un restaurante. Dice qué puedes pedir, cómo se llama cada plato, qué trae y cuánto cuesta. No dice quién cocina, en qué orden se pican las verduras ni dónde está la despensa. El restaurante puede cambiar de cocinero, de proveedor o de horno, y mientras la carta se cumpla, tú no te enteras. Y si un plato se acaba, la carta (o el mesero) te lo dice de una forma prevista: «hoy no hay». La carta es un contrato entre el que pide y el que cocina.

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es esa carta entre dos programas: el contrato que dice qué le puede pedir un programa a otro, cómo pedirlo y qué recibe a cambio. El término se usa desde finales de los años sesenta, primero para las bibliotecas que un programa llama dentro de la misma máquina (la API de un sistema operativo, la de una biblioteca gráfica) y después, sobre todo, para los servicios que se llaman por la red. Este curso usa la segunda acepción: una **API web** es la que se expone por HTTP.

Un buen contrato responde cinco preguntas:

- **Qué se puede pedir**: las operaciones (consultar un pedido, crear un pago) o los recursos (el pedido 59521).
- **Con qué forma**: el formato de lo que entra y lo que sale, con sus tipos. El dinero como texto decimal con su moneda, las fechas en ISO 8601 con zona.
- **Qué pasa si sale mal**: los errores, con un código estable para cada uno.
- **Qué garantías hay**: cuánto tarda, cuántas peticiones acepta, quién puede pedir qué.
- **Cómo cambia**: las versiones, y qué se promete a quien ya usa la anterior.

*Diagrama: **Una API es un contrato entre dos programas.** A la izquierda, en azul, el que pide (la app de la tienda, el sistema de envíos, un socio): el cliente o consumidor. En el centro, en morado, el contrato, con sus cinco cláusulas: qué se puede pedir, con qué forma, qué pasa si sale mal, qué garantías y cómo cambia; debajo, las formas que toma por escrito (WSDL, OpenAPI, un `.proto`, un documento). A la derecha, detrás de una línea punteada, lo que no se ve: el servicio de pedidos, con su código y su lenguaje, y su base de datos, con sus tablas y columnas. La nota de la derecha: puede cambiar todo eso mientras cumpla el contrato.* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-1))

La línea punteada del diagrama es lo más importante de esta parte del curso. Una API **encapsula** (*encapsulates*): esconde cómo está hecho el servicio. Por eso Diego puede cambiar de base de datos, partir el servicio en dos o reescribirlo en otro lenguaje sin avisarle a nadie, siempre que el contrato se cumpla. Y por eso, cuando dos sistemas se integran sin un contrato, cualquier cambio interno de uno puede romper al otro. Las cuatro formas clásicas de integrar sistemas, que Gregor Hohpe y Bobby Woolf ordenaron en *Enterprise Integration Patterns* (2003), se pueden leer como cuatro respuestas a la pregunta de dónde poner esa línea:

| Estilo | Cómo se hablan | Dónde queda el contrato |
|---|---|---|
| Transferencia de archivos | uno escribe un archivo, el otro lo lee | en el formato del archivo, a menudo de palabra |
| Base de datos compartida | los dos leen y escriben las mismas tablas | en el esquema de la base, sin dueño claro |
| Invocación remota (RPC) | uno llama a una función del otro | en la firma de las funciones |
| Mensajería | se mandan mensajes por un intermediario | en el formato de los mensajes |

Las tres primeras son las de este capítulo. La mensajería es la protagonista de la parte 5, desde el [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html).

## Transferencia de archivos y lotes nocturnos

La forma más antigua, y todavía una de las más comunes, es dejarse archivos. El sistema de pedidos escribe cada noche un archivo con los pedidos pagados del día; el sistema de envíos lo lee a la mañana. El archivo puede ser de texto con campos de ancho fijo, como en los sistemas de los años setenta, un CSV con una fila por pedido, un XML o un JSON. Viaja por una carpeta compartida, por **FTP** (*File Transfer Protocol*, protocolo de transferencia de archivos, normalizado en [RFC 959](https://www.rfc-editor.org/rfc/rfc959) de 1985) o, hoy, por **SFTP**, su equivalente sobre SSH, o por un balde de almacenamiento en la nube como Amazon S3.

Al proceso que corre de noche, sobre todos los datos del día de una vez, se le llama **proceso por lotes** (*batch*). Los bancos y las aseguradoras viven de ellos desde la época de los *mainframes*: el cierre del día, la conciliación, la nómina. Y el comercio entre empresas tiene su propia versión normalizada, el **intercambio electrónico de datos** (*Electronic Data Interchange*, EDI), con formatos como ANSI X12, cuyo comité se creó en 1979, y UN/EDIFACT, de las Naciones Unidas: una orden de compra, una factura o un aviso de despacho como un archivo con una estructura acordada, que las cadenas de supermercados y sus proveedores se mandan todavía hoy.

En el proyecto, `lotes.py` arma el CSV que el sistema de pedidos le pasa a envíos:

```
pedidoId,clienteId,total,moneda,creadoEn
59521,1042,173.70,USD,2026-10-14T19:32:05-05:00
```

*Diagrama: **El lote nocturno, en una línea de tiempo.** De las 18:00 del 14 de octubre de 2026 a las 06:00 del 15. A las 19:32, Renata crea el pedido 59521 (punto azul). A las 23:59, el sistema de pedidos escribe el CSV del día (punto morado). A las 02:00, el sistema de envíos lo lee y recién entonces se entera (punto verde). Una flecha naranja une el primer punto con el último: «6 h 27 min de demora». Debajo, el archivo `pedidos-2026-10-14.csv` con su encabezado y la fila del pedido, y a su lado las ventajas y desventajas: lo entiende cualquier sistema; los datos llegan una vez al día; el formato es un acuerdo de palabra; si falla, se sabe a la mañana siguiente.* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-2))

El archivo tiene virtudes que explican por qué sigue vivo: lo entiende cualquier sistema, de cualquier época y en cualquier lenguaje; los dos lados no tienen que estar encendidos a la vez; y si algo sale mal, el archivo queda ahí para volver a procesarlo. Pero carga tres problemas:

- **La demora.** El pedido de Renata llega a envíos 6 horas y 27 minutos después. Para un reporte mensual no importa; para una tienda que promete «despacho en el día», sí.
- **El contrato implícito.** Nadie escribió que la tercera columna es el total. Si el equipo de pedidos agrega una columna `canal` en medio, el sistema que lee por posición toma `web` como el total, sin ningún error. Leer por el nombre de la columna aguanta mejor, pero tampoco sobrevive a que una columna cambie de nombre.
- **Los errores tardíos.** Si el archivo llega cortado o con una fila mal formada, se sabe a la mañana siguiente, cuando alguien pregunta por qué no salieron los paquetes.

La transferencia de archivos no es cosa del pasado. Es la forma natural de mover grandes volúmenes una vez al día: la carga nocturna de un almacén de datos, la exportación de un catálogo de un millón de productos para un socio, el archivo de pagos que una empresa le manda a su banco. Hoy suele llevar un formato con esquema (Parquet o Avro en lugar de CSV) y avisa cuando llega, pero la idea es la misma. Cómo se construyen esas cargas a escala está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

## La base de datos compartida y su acoplamiento

Para acabar con la demora, la siguiente idea fue obvia: si los dos sistemas necesitan los mismos datos, que lean la misma base. El reporte de ventas ya no espera un archivo: hace su `SELECT` directamente sobre la tabla `pedidos` del servicio de Diego, y siempre ve los datos al minuto. Envíos hace lo mismo. Es rápido de armar, los datos están siempre al día y la base garantiza la consistencia con sus transacciones.

*Diagrama: **La base de datos compartida y su acoplamiento.** En el centro, la tabla `pedidos` con sus columnas `pedido_id`, `cliente_id` y `total`, esta última tachada y reemplazada, en naranja, por `total_monto`. A la izquierda, tres sistemas: el servicio de pedidos (en verde, el dueño de la tabla), que aplica `RENAME COLUMN`; el reporte de ventas y el sistema de envíos (en azul, otros equipos), que leen la tabla con SQL escrito contra los nombres de las columnas. La flecha del reporte, en naranja, termina en el error `sqlite3.OperationalError: no such column: total`. A la derecha, la lección: la tabla se volvió un contrato que nadie firmó.* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-3))

El problema llega el día en que el dueño de la tabla la cambia. En el proyecto, `base_compartida.py` lo reproduce en tres pasos: el reporte de ventas funciona (`ventas: 173.70 USD`); el equipo de pedidos mejora su esquema y renombra `total` a `total_monto`, y actualiza su propio código; el reporte, del que nadie se acordó, se rompe con `no such column: total`. El equipo de pedidos no hizo nada mal desde su punto de vista. Simplemente, sin saberlo, su tabla se había vuelto un contrato con todos los que la leían.

Eso es el **acoplamiento** (*coupling*): cuánto tiene que saber un sistema de otro, y cuánto lo afecta un cambio ajeno. La base compartida acopla todo:

- **El esquema.** Cada columna, cada tipo y cada significado («¿`total` incluye el envío?») es una promesa a todos los lectores, y nadie sabe bien quiénes son.
- **El rendimiento.** La consulta pesada del reporte de fin de mes compite con las ventas de la tienda por la misma base.
- **Las reglas.** Si envíos escribe en la tabla de pedidos (para marcar uno como `enviado`), puede saltarse las reglas que el servicio de pedidos aplica en su código: que un pedido cancelado no se envía, por ejemplo.
- **El despliegue.** Ningún equipo puede cambiar su base sin coordinarse con todos los demás, y los cambios se vuelven lentos y temidos.

Por eso las arquitecturas de servicios del [capítulo 6](https://aaramirez.github.io/backend/06-distribuidas.html) tienen una regla tan firme: **cada servicio es dueño de sus datos**, y los demás se los piden por su API. La base compartida sigue siendo razonable dentro de un mismo sistema, mantenido por un mismo equipo, como un monolito bien organizado. El problema es cuando cruza la frontera entre equipos. Y hay una excepción que se usa mucho: dar a otro equipo una **réplica de solo lectura** o una **vista** pensada para él, con nombres que el dueño se compromete a mantener. Eso ya es un contrato, aunque esté hecho de SQL.

### Práctica (en la terminal): El lote que se equivoca sin avisar y la base que se rompe

Vas a correr la demo del capítulo y a mirar con calma sus dos primeros bloques: el CSV nocturno y la base compartida. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el [capítulo 1](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html). Desde la carpeta del proyecto:

```
python -m cap12_antes_de_rest.demo
python -m pytest cap12_antes_de_rest
```

1. En el bloque «Archivos», compara las dos últimas líneas: lo que lee envíos por posición y por nombre.
2. En el bloque «Base de datos compartida», lee el error.
3. Abre `cap12_antes_de_rest/base_compartida.py` y busca la función que escribió el otro equipo.

**Qué observar:** con la columna `canal` agregada en medio, el lector por posición devuelve `'total': 'web'`: un dato falso, sin ningún error, que llegaría hasta la etiqueta del paquete. El lector por nombre devuelve `'173.70'`. La demora del lote es `6 h 27 min`. En la base compartida, el reporte pasa de `ventas: 173.70 USD` a `sqlite3.OperationalError: no such column: total`, y el código que falla, `reporte_de_ventas`, ni siquiera es del equipo que hizo el cambio. Las pruebas deberían terminar con `8 passed`.

## RPC, CORBA y DCOM: llamar a otra máquina como si fuera local

La tercera idea vino de los lenguajes de programación. Si un programa sabe llamar a una función, ¿por qué no llamar a una función que está en otra máquina? En 1984, Andrew Birrell y Bruce Nelson, del centro de investigación de Xerox en Palo Alto, publicaron «Implementing Remote Procedure Calls», el artículo que dio forma a la **llamada a procedimiento remoto** (*Remote Procedure Call*, RPC). El programa cliente llama a `consultar_pedido(59521)` y recibe el pedido, sin enterarse de que la función corrió en otro lado.

El truco está en dos piezas generadas automáticamente a partir de la definición de la función. Del lado del cliente, un **stub** (sustituto) que tiene la misma firma que la función real: cuando el programa lo llama, empaqueta el nombre y los argumentos en un mensaje, lo que se llama **serializar** o *marshalling*, y lo manda por la red. Del lado del servidor, un **skeleton** (esqueleto) que recibe el mensaje, lo desempaqueta y llama a la función de verdad. La respuesta hace el camino inverso.

*Diagrama: **Una llamada a procedimiento remoto.** Arriba, la máquina del cliente: el código llama a `servicio.consultar_pedido(59521)` ①, que en realidad entra al stub, que empaqueta el nombre y los argumentos. ② ③ El mensaje cruza la red, representada en el centro. Abajo, la máquina del servidor: el skeleton desempaqueta y ④ llama a la función de verdad, que ⑤ devuelve el pedido. ⑥ ⑦ La respuesta vuelve por la red y ⑧ el stub se la entrega al código como si nada. A la derecha, lo que la llamada «local» esconde: la red tarda, el mensaje o la respuesta se pierden, el servidor cae a mitad, las dos versiones dejan de coincidir; y la pregunta sin respuesta fácil: si se agotó el tiempo, ¿se ejecutó o no?* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-4))

Durante los años ochenta y noventa hubo muchas versiones de la idea. Sun Microsystems publicó la suya, Sun RPC (después ONC RPC), en [RFC 1057](https://www.rfc-editor.org/rfc/rfc1057) (1988), con un formato de datos llamado XDR; es la que todavía usa NFS, el sistema de archivos en red. Después llegó la ambición de los **objetos distribuidos**: no solo funciones remotas, sino objetos remotos con métodos, que se podían pasar de una máquina a otra.

- **CORBA** (*Common Object Request Broker Architecture*), del consorcio OMG, cuya versión 1.0 se adoptó en 1991. Prometía que un objeto escrito en C++ en una máquina Unix pudiera llamar a otro escrito en Java en otra. Las interfaces se escribían en un lenguaje neutral, **IDL** (*Interface Definition Language*, lenguaje de definición de interfaces), y un compilador generaba los stubs para cada lenguaje. Un intermediario, el **ORB** (*Object Request Broker*), encontraba los objetos y movía las llamadas. La primera versión no lograba que los ORB de distintos fabricantes se hablaran entre sí; la 2.0 (1996) agregó el protocolo IIOP para eso.
- **DCOM** (*Distributed Component Object Model*), la respuesta de Microsoft, que llegó con Windows NT 4.0 en 1996 y extendía por la red los componentes COM de Windows. Funcionaba bien entre máquinas Windows y casi nada fuera de ellas.
- **Java RMI** (*Remote Method Invocation*), que llegó con el JDK 1.1 en 1997: objetos remotos entre programas Java, sin IDL, porque la interfaz era una interfaz de Java.

Las tres tuvieron éxito en su momento (CORBA movió por años sistemas de telecomunicaciones, de bancos y de aerolíneas) y las tres retrocedieron. Las razones que se repiten en los análisis de la época son técnicas y prácticas: eran complejas de usar y de configurar; sus protocolos binarios no pasaban por los cortafuegos de las empresas, que dejaban salir HTTP por el puerto 80 y poco más; cada cambio de interfaz obligaba a regenerar y redistribuir los stubs en todos los clientes a la vez; y los productos de distintos fabricantes rara vez se entendían. Michi Henning, que trabajó años en CORBA, lo contó en el artículo «The Rise and Fall of CORBA» (*ACM Queue*, 2006).

Pero el problema de fondo era la promesa misma. En 1994, Jim Waldo y sus colegas de Sun Labs publicaron «A Note on Distributed Computing», un artículo que decía, con todas sus letras, que tratar una llamada remota como una local es un error: la latencia, las fallas parciales y la concurrencia son distintas, y esconderlas no las hace desaparecer. Ese mismo año, Peter Deutsch, también en Sun, había empezado a circular su lista de **las falacias de la computación distribuida**, suposiciones falsas que todo programador hace la primera vez: la red es confiable, la latencia es cero, el ancho de banda es infinito, la red es segura, la topología no cambia, hay un solo administrador, el transporte no cuesta nada (James Gosling agregó después la octava: la red es homogénea).

La pregunta del diagrama es la más incómoda. Si `consultar_pedido` tarda demasiado y el cliente se cansa de esperar, no sabe si la llamada llegó y se perdió la respuesta, o si nunca llegó. Para una consulta da igual: se repite. Para `cobrar_pedido`, repetirla puede cobrar dos veces. Una función local nunca deja esa duda. La respuesta moderna, la **idempotencia**, es el tema del [capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html).

### Práctica (en la terminal): Una función de otra máquina que parece local, hasta que la red se pone lenta

Vas a usar XML-RPC, el abuelo sencillo de SOAP, que viene en la biblioteca estándar de Python, para llamar a `consultar_pedido` en un servidor aparte. Necesitas el proyecto con su entorno virtual activado y dos terminales en la carpeta `pedidos-ejemplo`. En la primera, levanta el servidor XML-RPC (puerto 8000, o el de `PUERTO`):

```
python -m cap12_antes_de_rest.rpc
```

En la segunda, abre Python con `python` y escribe estas líneas una por una:

```
import xmlrpc.client
servicio = xmlrpc.client.ServerProxy("http://127.0.0.1:8000/RPC2")
servicio.consultar_pedido(59521)
servicio.consultar_pedido(99999)
servicio.system.listMethods()
```

1. Mira qué devuelve cada llamada y cómo se ve la tercera línea: como cualquier llamada a una función.
2. Detén el servidor con Ctrl+C en la primera terminal y vuelve a escribir `servicio.consultar_pedido(59521)` en la segunda.
3. Sal de Python con `exit()`.

**Qué observar:** la llamada devuelve un diccionario con el pedido de Renata, con `'estado': 'entregado'` y `'total': {'monto': '173.70', 'moneda': 'USD'}`, y la del 99999 devuelve `None`, como lo haría una función local. `listMethods` muestra lo que el servidor anuncia, incluido `consultar_pedido`. Con el servidor apagado, la misma línea lanza `ConnectionRefusedError`: una excepción que ninguna función local de tu programa lanzaría. La demo del capítulo muestra el otro caso, el más traicionero: un servidor lento y un `TimeoutError`, después del cual no sabes si la función se ejecutó.

## SOAP y WSDL: contratos en XML

A fines de los noventa, dos cosas habían cambiado. HTTP estaba en todas partes y pasaba por todos los cortafuegos, y el XML, publicado por el W3C en 1998, prometía un formato de texto que cualquier lenguaje podía leer. La combinación era evidente: llamadas remotas en XML, sobre HTTP. En 1998, Dave Winer, de UserLand, publicó XML-RPC, simple y pequeño. El mismo grupo, con Don Box y otros ingenieros de Microsoft y DevelopMentor, siguió trabajando en una versión más completa: **SOAP**, que el W3C publicó como nota en mayo de 2000 (SOAP 1.1, con el apoyo de IBM y Microsoft, entre otros) y como recomendación en junio de 2003 (SOAP 1.2). Al principio sus siglas querían decir *Simple Object Access Protocol*; la versión 1.2 dejó de explicarlas, en parte porque ya no era simple ni trataba de objetos.

Un mensaje SOAP es un sobre XML. El **sobre** (`Envelope`) envuelve todo; una **cabecera** opcional (`Header`) lleva lo que no es del negocio, como la seguridad o un identificador de transacción; y el **cuerpo** (`Body`) lleva la operación con sus datos. En SOAP 1.1, todo viaja por `POST` a una sola dirección, y la cabecera HTTP `SOAPAction` dice qué operación se pide. La consulta del pedido de Renata, tal como la arma `soap.py`, ocupa 279 bytes:

```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:p="urn:tienda-ejemplo:pedidos">
  <soap:Body>
    <p:ConsultarPedido>
      <p:pedidoId>59521</p:pedidoId>
    </p:ConsultarPedido>
  </soap:Body>
</soap:Envelope>
```

Si algo sale mal, el cuerpo lleva una **falla** (`Fault`) con un `faultcode` (`soap:Client` si la culpa es de quien pide, `soap:Server` si es del servidor), un `faultstring` legible y un `detail` libre. Y, por regla de SOAP 1.1, la respuesta HTTP es un `500`, aunque la culpa sea del cliente.

La otra mitad de SOAP es el contrato. **WSDL** (*Web Services Description Language*, lenguaje de descripción de servicios web), publicado como nota del W3C en marzo de 2001 (la versión 1.1, la que más se usó; la 2.0 llegó en 2007), describe un servicio en XML con cinco partes, de lo abstracto a lo concreto: los tipos de datos (`types`, con un esquema XML), los mensajes que entran y salen (`message`), las operaciones (`portType`), cómo viajan (`binding`, SOAP sobre HTTP) y dónde está el servicio (`service`). El proyecto trae el de la consulta del pedido, `pedidos.wsdl`.

*Diagrama: **SOAP y WSDL por dentro.** A la izquierda, un mensaje SOAP 1.1 como cajas anidadas: la petición HTTP (`POST /soap`, `Content-Type: text/xml` y `SOAPAction`); dentro, en morado, el `soap:Envelope` con su espacio de nombres; dentro, el `soap:Header` opcional (seguridad con WS-Security, transacción, enrutamiento) y, en azul, el `soap:Body` con `ConsultarPedido` y su `pedidoId` 59521, o, si algo falla, un `soap:Fault` con `faultcode`, `faultstring` y `detail`, con HTTP 500. La nota: la operación viaja dentro del mensaje. A la derecha, las cinco partes del WSDL 1.1 en cajas apiladas, de lo abstracto a lo concreto: `types`, `message`, `portType` (azul), `binding` (morado) y `service` (verde, con `http://localhost:8000/soap`). Abajo, de ese archivo las herramientas generan el stub: wsimport, svcutil, zeep.* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-5))

Con el WSDL, SOAP cumplió lo que RPC prometía: un contrato formal, legible por máquinas, del que cada lenguaje genera su cliente. En Java, `wsimport` lo convierte en clases; en .NET, Visual Studio agregaba una «referencia de servicio» con un clic; en Python, la biblioteca zeep lo lee y arma el cliente en tiempo de ejecución. A su alrededor creció una familia de normas, conocidas en conjunto como **WS-\***: WS-Security (OASIS, 2004) para firmar y cifrar partes del mensaje, WS-ReliableMessaging para la entrega garantizada, WS-AtomicTransaction para transacciones entre servicios, UDDI para publicar y descubrir servicios en un registro. Y el consorcio WS-I publicó perfiles, como el Basic Profile de 2004, para que las implementaciones de distintos fabricantes se entendieran.

SOAP no murió. Sigue en los bancos, en las aseguradoras, en las integraciones con sistemas empresariales grandes y en muchos servicios de gobierno: varias administraciones tributarias de la región reciben las facturas electrónicas por servicios SOAP. Un backend de hoy se lo puede encontrar del lado de los clientes, al integrarse con alguno de esos sistemas. Lo que perdió fue el lugar de forma por omisión para integrar.

> **Laboratorio interactivo: La misma consulta de un pedido en SOAP y en REST, lado a lado**
>
> Mira lo que viaja de verdad en cada estilo para consultar el pedido 59521: la petición y la respuesta, con o sin las cabeceras HTTP, y los bytes de cada cuerpo. Cambia al pedido 99999, que no existe, y compara cómo se expresa el error. Después mira «el contrato»: un extracto del WSDL junto al de OpenAPI.
>
> Lo que viaja de verdad cuando el servicio de pedidos responde por SOAP 1.1 y por REST: los mismos textos que imprime `python -m cap12_antes_de_rest.cliente`, byte por byte. El resaltado marca dónde va el nombre de la operación.
>
> Se usa en la página: https://aaramirez.github.io/backend/12-antes-de-rest.html#12-lab-1

### Práctica (en la terminal): El mismo pedido por SOAP y por REST, en tu máquina

Vas a levantar el servidor del capítulo, que expone la consulta del pedido de las dos maneras, y a pedirla con el cliente del proyecto y con `curl`. Necesitas el proyecto con su entorno virtual activado y dos terminales en la carpeta `pedidos-ejemplo`. En la primera (puerto 8000, o el de `PUERTO`):

```
python -m cap12_antes_de_rest.servidor
```

En la segunda:

```
# Windows (PowerShell)
python -m cap12_antes_de_rest.cliente
python -m cap12_antes_de_rest.cliente 99999
curl.exe -X POST http://127.0.0.1:8000/soap -H "Content-Type: text/xml; charset=utf-8" --data-binary "@cap12_antes_de_rest/peticion.xml"
curl.exe http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe "http://127.0.0.1:8000/soap?wsdl"

# macOS y Linux
python -m cap12_antes_de_rest.cliente
python -m cap12_antes_de_rest.cliente 99999
curl -X POST http://127.0.0.1:8000/soap -H "Content-Type: text/xml; charset=utf-8" --data-binary @cap12_antes_de_rest/peticion.xml
curl http://127.0.0.1:8000/api/v1/pedidos/59521
curl "http://127.0.0.1:8000/soap?wsdl"
```

1. En la salida del primer comando, compara la respuesta SOAP con la REST: ¿qué datos trae cada una?
2. En la del segundo, compara el `soap:Fault` con el error REST.
3. En el WSDL, busca `portType` y `soap:address`.

**Qué observar:** las dos respuestas traen el mismo pedido (59521, `entregado`, 173.70 USD, dos líneas), pero el cliente imprime al final `SOAP: petición 279 + respuesta 869 = 1148` y `REST: petición 0 + respuesta 355 = 355`, las mismas cifras del laboratorio. En SOAP, la operación `ConsultarPedido` va dentro del sobre y todo es `POST /soap`; en REST, la URL dice qué recurso se pide y la petición `GET` no lleva cuerpo. Con el pedido inexistente, SOAP responde `500` con `faultcode` `soap:Client`, y REST `404` con `pedido-no-encontrado` y su `traceId`. El servidor de ejemplo no exige la cabecera `SOAPAction`, aunque muchos servidores SOAP sí.

## Por qué la web ganó como forma de integrar

El mismo año de SOAP 1.1, en 2000, Roy Fielding presentó en la Universidad de California en Irvine su tesis doctoral, *Architectural Styles and the Design of Network-based Software Architectures*. Fielding había sido uno de los autores de HTTP/1.1, y en el capítulo 5 de su tesis describió el estilo de arquitectura que hacía funcionar a la web, y que llamó **REST** (*Representational State Transfer*, transferencia de estado representacional). REST no proponía otra capa encima de HTTP, como SOAP: proponía usar HTTP como lo que era, un protocolo de aplicación con recursos, verbos, códigos de estado y caché. Qué es REST de verdad, restricción por restricción, es el tema del [capítulo 13](https://aaramirez.github.io/backend/13-rest-de-verdad.html).

*Diagrama: **Línea de tiempo de la integración entre sistemas, de 1975 a 2005.** Sobre un eje con marcas cada cinco años, puntos de colores con su fecha: en naranja, archivos y lotes (1979, EDI con ANSI X12; 1985, FTP en [RFC 959](https://www.rfc-editor.org/rfc/rfc959)); en azul, RPC (1984, Birrell y Nelson; 1988, Sun RPC en [RFC 1057](https://www.rfc-editor.org/rfc/rfc1057)); en morado, objetos distribuidos (1991, CORBA 1.0; 1996 y 1997, DCOM y Java RMI); en rosa, los servicios web en XML y la web (1998, XML-RPC; 2000, SOAP 1.1 y la tesis de Fielding; 2001, WSDL 1.1; 2003, SOAP 1.2; y, fuera del eje, 2007, WSDL 2.0). Abajo, la idea que se repite: cada generación intentó que la otra máquina pareciera local, y la web ganó por lo contrario, no esconder la red.* ([ver el diagrama](https://aaramirez.github.io/backend/12-antes-de-rest.html#12-diagrama-6))

Durante la década siguiente, las APIs públicas se movieron hacia ese estilo, por razones más prácticas que teóricas:

- **HTTP ya estaba en todos lados.** Cada lenguaje tenía un cliente HTTP, cada cortafuegos lo dejaba pasar, y para probar una API bastaba un navegador o `curl`. Con SOAP hacía falta generar un cliente desde el WSDL antes de la primera llamada.
- **Lo simple se adoptaba solo.** Para consultar un pedido, `GET /api/v1/pedidos/59521` y un JSON de 355 bytes, contra 1.148 bytes de XML y un sobre que hay que entender. Cuando Salesforce y eBay abrieron sus APIs en 2000, y después Amazon, Flickr y Twitter, los programadores eligieron con los pies, y las variantes simples ganaron uso.
- **JSON y el navegador.** Douglas Crockford describió JSON a principios de los 2000 como un subconjunto de JavaScript, y con la llegada de Ajax, en 2005, el navegador se volvió el cliente más importante: leer JSON era una línea, leer un sobre SOAP no. JSON se normalizó en [RFC 4627](https://www.rfc-editor.org/rfc/rfc4627) (2006) y en ECMA-404 (2013).
- **La caché y los intermediarios.** Un `GET` se puede guardar en el navegador, en un CDN o en un proxy, como se vio en el [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html). Un `POST` de SOAP, todos a la misma URL, no.
- **No esconder la red.** REST no finge que el servidor es un objeto local: cada petición es explícitamente una petición, con su código de estado. Es, en el fondo, lo que pedían Waldo y Deutsch.

Hay una anécdota que se cuenta en todos los cursos de APIs. En 2011, Steve Yegge, que había trabajado en Amazon, publicó por error un texto interno en el que contaba que, hacia 2002, Jeff Bezos había ordenado que todos los equipos de Amazon expusieran sus datos y funciones solo a través de interfaces de servicio, sin leer la base de otro equipo ni compartir memoria, y diseñadas como si fueran a usarlas clientes externos. Sea exacta o no la historia, describe bien la decisión de este capítulo: integrar por contrato, no por base compartida.

La historia no terminó en REST. Cuando se necesitaba algo que REST no daba bien, volvieron las ideas de antes con forma nueva: **gRPC** (Google, 2015) es RPC con contrato en un `.proto`, stubs generados y un formato binario, y **GraphQL** (Facebook, 2015) le deja al cliente pedir exactamente los campos que quiere. Los dos están en el [capítulo 19](https://aaramirez.github.io/backend/19-otras-formas-de-api.html). La lección que deja la historia no es «REST siempre», sino lo que sobrevivió a todas las épocas: un contrato explícito y sin dependencias de cómo está hecho el otro lado.

> **En la práctica.** Casi ningún backend de hoy usa una sola de estas formas. Un mismo servicio de pedidos puede exponer una API REST para la app y la web, recibir de un socio grande un archivo nocturno de devoluciones por SFTP, consultar la facturación electrónica del gobierno por SOAP, y darle al equipo de datos una réplica de solo lectura para sus cargas. Lo que distingue a un buen equipo no es usar la forma de moda, sino saber qué contrato hay detrás de cada integración, quién es su dueño y qué se rompe si cambia. Una lista escrita de las integraciones de un sistema, con su estilo, su dueño y su contrato, ahorra muchas sorpresas.

## Lo que te llevas

**Integrar por contrato y no por base de datos compartida.** El problema era que dos sistemas que necesitan hablarse terminan sabiendo demasiado el uno del otro. Una API es un contrato: qué se puede pedir, con qué forma, qué pasa si sale mal, qué garantías y cómo cambia, y esconde todo lo demás. Los archivos nocturnos funcionan con cualquier sistema, pero llegan tarde y su formato es un acuerdo de palabra. La base compartida está siempre al día, pero convierte cada columna en una promesa a lectores que nadie conoce. RPC, CORBA, DCOM y RMI hicieron que la otra máquina pareciera local, y por eso tropezaron con la red que querían esconder. SOAP y WSDL trajeron por fin un contrato formal en XML, pesado de usar. La web ganó porque HTTP ya estaba en todas partes, porque lo simple se adoptó solo y porque no escondía la red. En el capítulo siguiente, qué significa de verdad que una API sea REST.

## Pruébate

### Pruébate

- **¿Qué cinco preguntas responde un buen contrato de API?**
  Respuesta: Qué se puede pedir (operaciones o recursos), con qué forma (los formatos), qué pasa si sale mal (los errores), qué garantías hay (tiempos, límites, seguridad) y cómo cambia (las versiones).
- **En el lote nocturno del proyecto, ¿por qué el lector por posición devuelve `'total': 'web'` sin ningún error?**
  Respuesta: Porque lee la tercera columna como el total sin mirar el encabezado. Al agregar `canal` en medio, la tercera columna pasó a ser el canal. El formato era un acuerdo de palabra, y nadie avisó.
- **¿Por qué se rompió el reporte de ventas si el equipo de pedidos actualizó todo su código?**
  Respuesta: Porque el reporte era de otro equipo y leía la tabla de pedidos directamente, con el nombre `total`. La tabla se había vuelto un contrato con lectores que el dueño no conocía.
- **¿Qué hacen el stub y el skeleton en una llamada RPC?**
  Respuesta: El stub, del lado del cliente, tiene la firma de la función real; empaqueta el nombre y los argumentos (marshalling) y los manda por la red. El skeleton, del lado del servidor, desempaqueta el mensaje y llama a la función de verdad. La respuesta hace el camino inverso.
- **¿Por qué la duda «si se agotó el tiempo, ¿se ejecutó o no?» es más grave en `cobrar_pedido` que en `consultar_pedido`?**
  Respuesta: Porque una consulta se puede repetir sin efectos, pero repetir un cobro puede cobrar dos veces. Por eso las operaciones que cambian algo necesitan idempotencia.
- **En SOAP 1.1, ¿dónde va el nombre de la operación y qué código HTTP acompaña a un `Fault`?**
  Respuesta: La operación va dentro del cuerpo del sobre (`ConsultarPedido`) y en la cabecera `SOAPAction`, y todo viaja por `POST` a una sola URL. Un `Fault` se responde con HTTP `500`, aunque la culpa sea del cliente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es AS2 y por qué muchas cadenas de comercio la usan para intercambiar documentos EDI por Internet?
   Pista: busca «AS2 EDI [RFC 4130](https://www.rfc-editor.org/rfc/rfc4130)».
2. ¿Qué diferencia hay entre los estilos «RPC/encoded» y «document/literal» de un WSDL, y por qué el segundo terminó siendo el recomendado?
   Pista: busca «WSDL document literal vs rpc encoded WS-I».
3. ¿Qué es MTOM y cómo resolvió SOAP el envío de archivos binarios grandes dentro de un sobre XML?
   Pista: busca «SOAP MTOM XOP».
4. ¿Qué es un ataque de entidad externa XML (XXE) y por qué un servidor SOAP mal configurado puede ser vulnerable?
   Pista: busca «XXE OWASP» y «defusedxml».
5. ¿Qué es el patrón de captura de datos de cambios (CDC) y cómo reemplaza a la base compartida para que otros sistemas sigan los cambios de una tabla?
   Pista: busca «change data capture Debezium».

## Para saber más

### Para saber más

- [Introduction to Integration Styles](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IntegrationStylesIntro.html) · las cuatro formas de integrar (archivos, base compartida, RPC y mensajería) según Hohpe y Woolf, en inglés
- [Implementing Remote Procedure Calls](https://web.eecs.umich.edu/~mosharaf/Readings/RPC.pdf) · el artículo de Birrell y Nelson (1984) que dio forma a RPC, con los stubs y el problema de las fallas, en inglés
- [Simple Object Access Protocol (SOAP) 1.1](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/) · la nota del W3C de mayo de 2000, con el sobre, la falla y la regla del HTTP 500, en inglés
- [Web Services Description Language (WSDL) 1.1](https://www.w3.org/TR/2001/NOTE-wsdl-20010315) · la nota del W3C de marzo de 2001 con las cinco partes de un WSDL, en inglés
- [La tesis de Roy Fielding](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm) · Architectural Styles and the Design of Network-based Software Architectures (2000); el capítulo 5 define REST, en inglés
- [xmlrpc](https://docs.python.org/3/library/xmlrpc.html) · la documentación del paquete de la biblioteca estándar de Python con el cliente y el servidor XML-RPC de la práctica, en inglés
