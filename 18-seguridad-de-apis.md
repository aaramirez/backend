---
titulo: "Seguridad de APIs"
curso: "Backend y APIs"
posicion: "Capítulo 18 de 25"
url: https://aaramirez.github.io/backend/18-seguridad-de-apis.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad de APIs

*Renata cambia un número en la URL de su pedido y la API le devuelve el pedido de otra clienta, con su correo y una nota interna. No hizo falta ningún ataque sofisticado: la API comprobaba que Renata había iniciado sesión, pero no de quién era el pedido. Este capítulo recorre lo que es propio de la seguridad de las APIs, con el OWASP API Security Top 10 de 2023 como guía: la autorización en cada objeto y en cada función, la asignación masiva y los datos de más, la limitación de tasa con una cubeta de fichas, las claves de API guardadas con hash, la validación en el borde, CORS configurado desde el servidor y el inventario de versiones que nadie apagó. Cada falla se explota y se corrige en tu propia máquina, en localhost.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/18-seguridad-de-apis.html.

## El OWASP API Top 10

La API de pedidos de Diego Paz ya cobra sin duplicar ([capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html)) y avisa con webhooks firmados ([capítulo 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html)). Antes de abrirla a la app móvil y a un marketplace aliado, Diego quiere mirarla como la miraría alguien que busca abusar de ella. Para eso hay una lista de referencia.

> **Imagínalo así.** Un edificio de oficinas puede tener la mejor cerradura en la puerta de la calle y, aun así, estar mal protegido: si una vez adentro cualquier llave abre cualquier oficina, si el ascensor lleva a cualquiera al piso de la gerencia, si nadie cuenta cuántas veces pasa la misma persona por el torniquete o si hay una puerta trasera de la reforma de hace cinco años que nadie cerró. La puerta de la calle es la autenticación. Todo lo demás es lo que este capítulo revisa.

La **OWASP** (*Open Worldwide Application Security Project*, proyecto abierto y mundial de seguridad de aplicaciones) es una fundación sin fines de lucro que publica guías y herramientas libres. Su lista más conocida es el OWASP Top 10 de las aplicaciones web; desde 2019 publica además una propia para APIs, el **OWASP API Security Top 10**, porque los riesgos de una API no son los mismos que los de una página. La edición vigente es la de 2023:

|  | Riesgo (en inglés) | En pocas palabras | Dónde se trata |
|---|---|---|---|
| API1 | *Broken Object Level Authorization* | leer o cambiar un objeto ajeno cambiando su identificador | este capítulo |
| API2 | *Broken Authentication* | autenticación débil o mal implementada | [capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html) y Seguridad informática, cap. 8 |
| API3 | *Broken Object Property Level Authorization* | leer o escribir propiedades que no corresponden | este capítulo |
| API4 | *Unrestricted Resource Consumption* | sin límites de peticiones, tamaño o costo | este capítulo |
| API5 | *Broken Function Level Authorization* | usar funciones de otro rol (de administración, por ejemplo) | este capítulo |
| API6 | *Unrestricted Access to Sensitive Business Flows* | automatizar un flujo de negocio hasta abusarlo | este capítulo, en una línea |
| API7 | *Server Side Request Forgery* | hacer que el servidor pida una URL elegida por el atacante | Seguridad informática, cap. 7 |
| API8 | *Security Misconfiguration* | configuración insegura: CORS, cabeceras, errores detallados | este capítulo (CORS) |
| API9 | *Improper Inventory Management* | versiones y rutas viejas o sin documentar que siguen vivas | este capítulo |
| API10 | *Unsafe Consumption of APIs* | confiar a ciegas en las respuestas de APIs de terceros | este capítulo, en una línea |

Dos riesgos de la lista se nombran aquí y se desarrollan en otro lado. La autenticación (API2) se construyó en el [capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html), y cómo se ataca (robo de sesiones, fuerza bruta, tokens mal validados) está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), cap. 8 «Atacar la autenticación y las sesiones». La falsificación de peticiones del lado del servidor (API7) y los ataques web en general, como la inyección de SQL o el XSS, están en ese mismo curso, cap. 7 «Ataques web: inyección, XSS, CSRF y SSRF desde el lado del atacante»; en esta API aparece cada vez que el servidor llama a una URL que vino de afuera, como la de un webhook registrado. API6 es el bot que compra en un segundo todo el stock de una oferta: no rompe ninguna regla técnica, abusa de un flujo legítimo. Y API10 recuerda que la respuesta de la Pasarela Ejemplo también es una entrada que se valida.

*Diagrama: **Dónde vive cada riesgo del OWASP API Top 10 en una petición.** Una petición recorre de izquierda a derecha: el navegador o la app, el borde de la API, la lógica, los datos y, a la derecha, una API de terceros (la Pasarela Ejemplo). Sobre cada tramo, una etiqueta con los riesgos que se juegan ahí. En el navegador: API8 (CORS). En el borde: API2 (autenticación), API4 (límites de tasa y tamaño) y la validación de la entrada. En la lógica: API1 (¿el objeto es suyo?), API5 (¿la función es para su rol?), API6 (flujos de negocio). En los datos: API3 (qué propiedades se leen y escriben). Hacia afuera: API7 (SSRF, la URL de un webhook) y API10 (la respuesta de la pasarela). Debajo de todo, una franja gris: API9, el inventario, con una ruta vieja `/api/v0` que entra por un costado sin pasar por el borde. Los riesgos que el capítulo explota en localhost llevan un borde grueso.* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-1))

En el proyecto del curso, la carpeta `cap18_seguridad_de_apis` tiene la API de pedidos en dos versiones, `vulnerable` y `corregido`, con las fallas marcadas en el código por su número del Top 10. **Solo se usan en tu máquina.** Probar estas técnicas contra una API que no es tuya, aunque «se deje», es un delito en casi todos los países; para practicar sobre sistemas reales existen los programas de recompensas por fallas (*bug bounty*), que dan permiso por escrito y fijan las reglas.

## Autorización rota a nivel de objeto (BOLA) y a nivel de función

La falla número uno de la lista es también la más simple. La **autorización rota a nivel de objeto** (*Broken Object Level Authorization*, BOLA), que antes se llamaba **referencia directa insegura a objetos** (*Insecure Direct Object Reference*, IDOR), ocurre cuando la API comprueba **quién** es el usuario, pero no si el objeto que pide **es suyo**. En la versión vulnerable, el manejador de `GET /api/v1/pedidos/{pedidoId}` hace esto:

```
usuario = TOKENS.get(token)
if usuario is None:
    return error(401, "no-autenticado", "Falta un token válido.")
pedido = self.pedidos.get(pid)
return exito(200, pedido)          # ¿de quién es el pedido? Nadie lo preguntó
```

Renata pide su pedido, el 59521, y funciona. Después cambia el número en la URL por el 59530, el pedido de Martina García, otra clienta, de Lima. También funciona, y la respuesta trae el correo de Martina, su ciudad, la IP desde la que compró y una nota interna de soporte. No hizo falta ninguna herramienta. Los identificadores secuenciales lo facilitan, pero cambiarlos por UUID no corrige nada: solo los hace más difíciles de adivinar, y los identificadores se filtran por mil lados.

La corrección es una sola condición, y tiene que estar en **cada** operación que recibe un identificador:

```
def _leer(self, pedido, pid, usuario):
    if not self._es_suyo(pedido, usuario):
        return self._no_existe(pid)     # 404, igual que si no existiera
    return exito(200, self._publico(pedido))

@staticmethod
def _es_suyo(pedido, usuario) -> bool:
    if pedido is None:
        return False
    return usuario["rol"] == "soporte" or pedido["clienteId"] == usuario["clienteId"]
```

Fíjate en la respuesta: **404, no 403**. Un `403 Forbidden` le confirmaría a Renata que el pedido 59530 existe y es de otra persona, y eso ya es información; con un `404` igual al de un pedido inexistente, no puede distinguir uno de otro. La comprobación va en la capa que conoce el recurso, no en una regla global de rutas: es el patrón del capítulo, «verificar la autorización en cada objeto, no solo en cada ruta», y la razón por la que el [capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html) dejó la autorización «cerca del recurso». Una forma de no olvidarla es buscar directamente entre los pedidos del usuario (`WHERE pedido_id = ? AND cliente_id = ?`): un pedido ajeno sencillamente no aparece.

*Diagrama: **La BOLA, explotada y corregida.** Dos franjas, una sobre otra, con los mismos tres participantes: Renata (con `tok-renata-ejemplo`), la API y la tabla de pedidos. Arriba, «vulnerable»: ① Renata pide `GET /api/v1/pedidos/59530`. ② La API comprueba el token: válido (marca verde). ③ La API busca el pedido 59530 y lo devuelve sin preguntar de quién es. ④ `200` con el pedido de Martina, su correo, su IP y la nota interna, en naranja. Abajo, «corregida»: los pasos ① y ② iguales; ③ la API compara `clienteId` del pedido (2318) con el de Renata (1042): no coinciden (marca naranja); ④ `404 pedido-no-encontrado`, la misma respuesta que para un pedido que no existe. A la derecha, una nota: «autenticado no es autorizado».* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-2))

La falla hermana es la **autorización rota a nivel de función** (*Broken Function Level Authorization*, API5): ya no es el objeto ajeno, sino la operación ajena. La API tiene una ruta para el equipo de soporte, `GET /api/v1/admin/pedidos`, que lista todos los pedidos. La versión vulnerable solo pide un token válido, cualquiera; la corregida exige el rol `soporte` y responde `403 permiso-insuficiente` a una clienta. Aquí sí corresponde el `403`: la existencia de la ruta no es un secreto, y esconderla tras un `404` no agrega seguridad. Estas rutas se descubren solas: en la pestaña Red de las DevTools o probando patrones predecibles (`/admin`, `/internal`).

> **Laboratorio interactivo: Explotar y corregir una API con autorización rota a nivel de objeto: lee el pedido de otro cliente**
>
> Inicia sesión como Renata, Martina o alguien de soporte, escribe el número de pedido en la URL (el propio, el de la otra clienta o uno que no existe) y elige entre la versión vulnerable y la corregida. Mira la petición, el camino que recorre el código (qué comprobaciones hace y cuáles se salta) y la respuesta completa. Después prueba la ruta de soporte y marca «responder 403 en lugar de 404» para ver qué información le regala esa respuesta a quien prueba números.
>
> Las dos versiones de `cap18_seguridad_de_apis/api.py`, simuladas en tu navegador con sus mismas respuestas. Los tokens son de ejemplo, obviamente falsos.
>
> Se usa en la página: https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-lab-1

### Práctica (en la terminal): Leer el pedido de Martina en la versión vulnerable, y no poder en la corregida

Vas a levantar la API vulnerable en tu máquina, a pedir con el token de Renata su pedido y el de Martina, y a repetir lo mismo contra la versión corregida. Todo ocurre en `localhost`. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea que levanta el servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:MODO = "vulnerable"
python -m cap18_seguridad_de_apis.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
MODO=vulnerable python -m cap18_seguridad_de_apis.servidor
```

En una segunda terminal:

```
# Windows (PowerShell)
curl.exe http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo"
curl.exe http://localhost:8000/api/v1/pedidos/59530 -H "Authorization: Bearer tok-renata-ejemplo"
curl.exe http://localhost:8000/api/v1/admin/pedidos -H "Authorization: Bearer tok-renata-ejemplo"

# macOS y Linux
curl http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo"
curl http://localhost:8000/api/v1/pedidos/59530 -H "Authorization: Bearer tok-renata-ejemplo"
curl http://localhost:8000/api/v1/admin/pedidos -H "Authorization: Bearer tok-renata-ejemplo"
```

1. Lee la respuesta del pedido 59530: ¿de quién es?
2. Detén el servidor con Ctrl+C y levántalo en la versión corregida: en PowerShell, `Remove-Item Env:MODO` y luego `python -m cap18_seguridad_de_apis.servidor`; en macOS y Linux, el mismo comando sin `MODO=vulnerable`.
3. Repite los tres comandos de la segunda terminal.

**Qué observar:** contra la versión vulnerable, los tres responden `200`. El segundo trae el pedido de Martina (`"clienteId": 2318`) con un objeto `cliente` que incluye `martina.garcia2318@ejemplo.com` y `Lima`, y además `riesgoFraude`, `ipCompra` y `notaInterna`, que ni siquiera Martina debería ver. El tercero devuelve la lista de soporte a una clienta. Contra la versión corregida, el primero sigue en `200` (y trae `total` en lugar de los campos internos), el segundo responde `404` con `pedido-no-encontrado`, exactamente lo mismo que un pedido que no existe, y el tercero `403` con `permiso-insuficiente`.

## Asignación masiva y exposición excesiva de datos

El tercer riesgo de la lista junta dos fallas que en la edición de 2019 iban por separado y que tienen la misma raíz: la API no controla **qué propiedades** de un objeto se pueden leer y cuáles se pueden escribir.

La **exposición excesiva de datos** (*excessive data exposure*) es la de leer. La versión vulnerable devuelve el registro entero, con `riesgoFraude`, `ipCompra` y `notaInterna`, y confía en que la app «muestre solo lo que corresponde». Pero cualquiera lee la respuesta cruda con `curl` o con las DevTools. La corrección es una **lista de campos permitidos en la salida**: la función `_publico` arma la respuesta campo por campo con `pedido_json`, y lo que no está en esa lista no sale, aunque mañana alguien agregue a la tabla una columna con datos sensibles. Es la razón de ser de los **DTO** (*Data Transfer Object*, objeto de transferencia de datos) o de los esquemas de respuesta de un framework: una forma explícita de lo que la API publica, separada de la forma de la base. Que esa forma coincida con el contrato OpenAPI del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html) se puede comprobar en las pruebas.

La **asignación masiva** (*mass assignment*) es la de escribir. Renata puede cambiar las indicaciones de entrega de su pedido 60234 con un `PATCH`. La versión vulnerable hace lo más cómodo, copiar todo el cuerpo sobre el objeto:

```
pedido.update(cuerpo)     # {"indicacionesEntrega": "Dejar en portería", "estado": "pagado"}
```

Y si el cuerpo trae `"estado": "pagado"`, el pedido queda pagado sin que nadie pague. Los frameworks que vinculan solos los campos de la petición con los del modelo la hacen muy fácil de cometer. El caso más recordado es de marzo de 2012: Egor Homakov aprovechó la asignación masiva de Ruby on Rails en el formulario de claves públicas de GitHub para asociar su clave a la organización de Rails y publicar un *commit* en su repositorio. Poco después, Rails cambió el enfoque y adoptó los «parámetros fuertes» (*strong parameters*), que obligan a declarar qué campos se aceptan.

*Diagrama: **Lo que entra y lo que sale: listas de permitidos.** Dos mitades. Arriba, «escribir»: el cuerpo del `PATCH` con dos campos, `indicacionesEntrega` y `estado`. En la versión vulnerable, los dos pasan al pedido y el estado cambia de `creado` a `pagado` (en naranja). En la corregida, un filtro con la lista `indicacionesEntrega`, `telefonoContacto` deja pasar el primero y rechaza el segundo: `422 datos-invalidos`, detalle `estado: no se puede cambiar`. Abajo, «leer»: el registro de la base con diez campos. En la vulnerable salen todos, incluidos `riesgoFraude`, `ipCompra`, `notaInterna` y el correo del cliente (en naranja). En la corregida, un filtro con la lista de salida deja pasar `pedidoId`, `clienteId`, `creadoEn`, `estado`, `canal`, `lineas` y `total`.* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-3))

La corrección es la misma idea al revés: una **lista de campos permitidos en la entrada**. El esquema de `validacion.py` dice que de un pedido el cliente solo puede cambiar `indicacionesEntrega` y `telefonoContacto`; cualquier otro campo se rechaza con `422` y un detalle por campo. Rechazar es mejor que ignorar en silencio, porque el cliente se entera de que mandó algo que no corresponde. Y la lista es **de permitidos**, no de prohibidos: una lista de campos prohibidos (`estado`, `total`, `clienteId`) se queda corta el día que la tabla gana una columna nueva.

## Limitación de tasa y de recursos

Una API sin límites le entrega su capacidad al primero que la pida. El riesgo API4, **consumo de recursos sin restricciones** (*Unrestricted Resource Consumption*), cubre todo lo que se puede gastar: peticiones por segundo, tamaño de los cuerpos, tamaño de las páginas de resultados, tiempo de CPU de una consulta costosa y, cada vez más, dinero, cuando cada petición dispara un mensaje de texto, un correo o una llamada a un servicio que se paga por uso. Sin límites, un error en un cliente (un bucle que no termina) o un ataque tumba el servicio para todos, y una fuerza bruta contra el inicio de sesión puede probar millones de contraseñas.

La herramienta clásica es la **limitación de tasa** (*rate limiting*), y el algoritmo más usado es la **cubeta de fichas** (*token bucket*).

> **Imagínalo así.** Piensa en una máquina de café de oficina que funciona con fichas. Cada persona tiene una cubeta donde caben cinco fichas, y cada cinco segundos le cae una nueva, hasta llenar la cubeta. Cada café cuesta una ficha. Quien llega con la cubeta llena puede servirse cinco cafés seguidos (una ráfaga), pero después tiene que esperar a que caigan fichas: uno cada cinco segundos, como mucho. Nadie puede acaparar la máquina, y quien la usa con calma nunca nota el límite.

El `Limitador` de `limitador.py` da a cada credencial su propia `CubetaDeFichas`, con capacidad para 5 fichas y una recarga de 0,2 fichas por segundo (una cada 5 segundos, 12 peticiones por minuto sostenidas). Cada petición gasta una ficha; si no hay, la respuesta es **`429 Too Many Requests`**, el código que agregó la [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) en 2012, con `Retry-After` diciendo cuántos segundos faltan para la próxima ficha:

```
def tomar(self) -> Decision:
    ahora = self.reloj()
    self.fichas = min(self.capacidad, self.fichas + (ahora - self.ultima) * self.recarga)
    self.ultima = ahora
    if self.fichas >= 1:
        self.fichas -= 1
        return Decision(True, int(self.fichas), 0, self._llena_en())
    return Decision(False, 0, math.ceil((1 - self.fichas) / self.recarga), self._llena_en())
```

La cubeta no necesita un temporizador: al recibir cada petición, calcula cuántas fichas cayeron desde la última. Es barata, y la usan productos como el *throttling* de Amazon API Gateway. Las alternativas son la **ventana fija** (*fixed window*), simple pero que deja pasar el doble en el borde entre dos ventanas, la **ventana deslizante** (*sliding window*), que lo corrige, y la **cubeta con fuga** (*leaky bucket*), que suaviza la salida a un ritmo constante.

Además de `429` y `Retry-After`, la API anuncia sus límites para que los clientes se porten bien antes de chocar con ellos. Durante años cada API inventó sus cabeceras (`X-RateLimit-Limit`, `X-RateLimit-Remaining`); el IETF trabaja en el borrador *RateLimit header fields for HTTP*, cuya versión 12 (noviembre de 2026) define `RateLimit-Policy` (la política: cuota y ventana) y `RateLimit` (lo que queda). El servicio de Diego las manda así, sabiendo que un borrador todavía puede cambiar:

```
RateLimit-Policy: "por-credencial";q=5;w=25
RateLimit: "por-credencial";a=0;w=25
Retry-After: 5
```

*Diagrama: **La cubeta de fichas.** A la izquierda, una cubeta con capacidad para 5 fichas y un grifo arriba que deja caer una ficha cada 5 segundos («recarga: 0,2 por segundo»); el sobrante se derrama por el borde («no pasa de 5»). A la derecha, una línea de tiempo con 8 peticiones seguidas de Renata en el segundo 0: las cinco primeras toman una ficha cada una y responden `200` (verde); la sexta, la séptima y la octava encuentran la cubeta vacía y responden `429` con `Retry-After: 5` (naranja). Debajo, la curva de fichas: baja de 5 a 0 en un instante y sube en escalones de una ficha cada 5 segundos; en el segundo 10 hay 2 fichas, y de 3 peticiones nuevas pasan 2. Al pie: «la capacidad decide la ráfaga; la recarga, el ritmo sostenido».* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-4))

Se cuenta por credencial cuando la hay, y por dirección IP para lo anónimo (detrás de una IP puede haber una oficina entera). Los límites van en varias capas: gruesos por cliente en el **API gateway** del [capítulo 23](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html), finos por operación en el servicio (el inicio de sesión, mucho más estricto que leer un pedido). Con varias réplicas, las cubetas viven en un almacén compartido, como Redis. El otro lado de los límites, cuando el servicio descarta carga para protegerse de su propio éxito, está en el [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html). Y no todo es contar peticiones: la API corregida rechaza con `413` cualquier cuerpo de más de 16 KB sin siquiera leerlo, y una lista sin un tope de página es una forma elegante de pedir la base entera.

> **Laboratorio interactivo: Un limitador de tasa con cubeta de fichas: ajusta la capacidad y mira los 429**
>
> Ajusta la capacidad de la cubeta y su recarga, y elige un patrón de tráfico: una ráfaga de 8 peticiones, un cliente constante, un bucle desbocado o un usuario normal con picos. Mira la curva de fichas en el tiempo, cada petición marcada como `200` o `429`, el `Retry-After` de cada rechazo y el total aceptado. Con los valores iniciales (5 fichas, una cada 5 segundos, ráfaga de 8) da las cifras de la práctica: cinco `200` y tres `429`.
>
> Una cubeta por credencial, con la misma lógica que `CubetaDeFichas` de `limitador.py`: empieza llena, recarga de forma continua sin pasar de la capacidad, y cada petición gasta una ficha; sin ficha, 429 con `Retry-After`. Treinta segundos de tráfico simulado, con semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-lab-2

### Práctica (en la terminal): Ocho peticiones seguidas contra la cubeta de fichas

Vas a mandar ocho peticiones seguidas con el token de Renata contra la versión corregida de la API, que limita a cada credencial con una cubeta de 5 fichas que recarga una cada 5 segundos. Necesitas el proyecto con el entorno virtual activado y la API levantada en la versión corregida (como al final de la práctica anterior). En la segunda terminal:

```
# Windows (PowerShell)
1..8 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code} " http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo" }
curl.exe -i http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo"
curl.exe -s -o NUL -w "%{http_code}" http://localhost:8000/api/v1/pedidos/59530 -H "Authorization: Bearer tok-martina-ejemplo"

# macOS y Linux
for i in 1 2 3 4 5 6 7 8; do curl -s -o /dev/null -w "%{http_code} " http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo"; done
curl -i http://localhost:8000/api/v1/pedidos/59521 -H "Authorization: Bearer tok-renata-ejemplo"
curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/api/v1/pedidos/59530 -H "Authorization: Bearer tok-martina-ejemplo"
```

1. El primer comando imprime solo los ocho códigos de estado.
2. El segundo, una petición más con las cabeceras: busca `Retry-After`, `RateLimit-Policy` y `RateLimit`.
3. El tercero es Martina pidiendo su propio pedido justo después.
4. Espera unos diez segundos y repite el primero.

**Qué observar:** el primero imprime `200 200 200 200 200 429 429 429`: la ráfaga de cinco pasa entera y después la cubeta está vacía. El segundo es otro `429` con `Retry-After` de unos pocos segundos (lo que falta para la próxima ficha), `RateLimit-Policy: "por-credencial";q=5;w=25` y `RateLimit` con `a=0`. El tercero responde `200`: Martina tiene su propia cubeta, llena, y el abuso de una credencial no castiga a las demás. Diez segundos después caen dos fichas, y la repetición del primer comando muestra dos `200` antes de volver a los `429`. Si tu terminal tarda mucho entre petición y petición, puede colarse alguna ficha nueva y verás un `200` de más.

## Claves de API: emitirlas, guardarlas con *hash*, rotarlas y revocarlas

Un marketplace aliado que publica los productos de la tienda consulta y crea pedidos desde su propio servidor, sin nadie que inicie sesión. Para esos casos, la credencial más común es una **clave de API** (*API key*): un valor largo y al azar que identifica a la integración y viaja en una cabecera de cada petición. Es menos sofisticada que OAuth ([capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html)), pero simple, y la usan casi todas las APIs públicas entre servidores. Cómo se roban y se abusan las credenciales está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), cap. 8 «Atacar la autenticación y las sesiones»; aquí, cómo se administran.

El `Llavero` de `claves.py` sigue cuatro reglas.

**Emitir con azar de verdad y un prefijo.** La clave es `pe_prueba_` seguido de 32 bytes de `secrets.token_urlsafe`, 256 bits de azar. El prefijo dice de qué sistema es y de qué entorno (aquí, «prueba», para que nadie la confunda con una de producción), y sirve para algo más: si alguien sube por error una clave a un repositorio público, los escáneres de secretos la reconocen por el prefijo. GitHub adoptó prefijos en sus tokens en 2021 justamente por eso. La clave completa se muestra **una sola vez**, al emitirla.

**Guardar solo el hash.** El servidor guarda el prefijo visible (los primeros 18 caracteres, que identifican la clave y permiten que una persona la reconozca en un panel) y el SHA-256 de la clave completa. Si mañana alguien copia la tabla, no obtiene ninguna clave que funcione. Para autenticar, el servidor busca por el prefijo, calcula el hash de lo que llegó y compara en tiempo constante, como la firma del capítulo anterior. ¿Por qué SHA-256 y no un algoritmo lento como los de las contraseñas? Porque una clave de 256 bits al azar no se puede adivinar probando, por más rápido que sea el hash; las contraseñas que elige una persona sí, y por eso necesitan bcrypt, scrypt o Argon2, como explica [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

```
def autenticar(self, clave: str) -> str | None:
    guardada = self._por_id.get(clave[: len(PREFIJO) + 8])
    if guardada is None or guardada.revocada:
        return None
    if guardada.vence_en is not None and self.reloj() >= guardada.vence_en:
        return None
    if not hmac.compare_digest(guardada.hash_hex, _hash(clave)):
        return None
    return guardada.integracion
```

**Rotar con gracia.** Las claves se cambian periódicamente, y siempre que haya sospecha de una filtración. Si el cambio fuera instantáneo, la integración dejaría de funcionar hasta que su dueño copie la clave nueva; por eso `rotar` emite una nueva y deja la vieja viva siete días. Es la misma idea de las dos firmas durante la rotación del secreto de un webhook.

**Revocar al instante.** Una clave filtrada se revoca, y desde ese momento ninguna petición con ella pasa. Por eso conviene que cada integración tenga su propia clave (y cada entorno la suya): revocar la del marketplace no debe tumbar a nadie más.

*Diagrama: **La vida de una clave de API.** Cuatro etapas de izquierda a derecha. «Emitir»: `secrets.token_urlsafe(32)` produce `pe_prueba_KLqq…` (53 caracteres); se muestra una sola vez al dueño de la integración. «Guardar»: en la tabla quedan dos columnas, el prefijo `pe_prueba_KLqqQZkS` y `sha256 c130…`; la clave completa no está en ningún lado (un candado tachado sobre «texto claro»). «Usar»: en cada petición, buscar por el prefijo, calcular el SHA-256 de lo que llegó y compararlo con `compare_digest`. «Rotar y revocar»: una línea de tiempo de 8 días; la clave nueva vale desde el día 0; la vieja, hasta el día 7 (gracia); una X naranja marca la revocación, que corta en el acto.* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-5))

## Validar la entrada en el borde

Todo lo que entra puede venir mal, por error o a propósito. **Validar en el borde** (*validate at the edge*) significa rechazar lo inválido en la primera capa que lo toca, antes de que llegue a la lógica de negocio o a la base de datos, con una respuesta clara para quien lo mandó. La validación de `validacion.py` revisa, en este orden:

1. **El tamaño**, antes de leer: un cuerpo de más de 16 KB recibe `413` sin que el servidor lo cargue en memoria.
2. **La forma**: que sea JSON y que sea un objeto (`400 json-invalido` si no).
3. **Los campos**: solo los permitidos (la lista de la asignación masiva).
4. **Los tipos**: que `indicacionesEntrega` sea un texto, no un número ni un arreglo.
5. **Los límites y formatos**: hasta 200 caracteres, y un teléfono que parezca un teléfono.

Cada problema vuelve como un detalle del sobre de errores del [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html), `{"campo": "estado", "problema": "no se puede cambiar"}`, todos juntos y no de a uno, para que el cliente los corrija de una vez. En un proyecto real, esto no se escribe a mano: lo hace el framework a partir de un esquema (Pydantic en FastAPI, Bean Validation en Spring, Zod en el mundo de TypeScript) o un validador contra el contrato OpenAPI del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html). Lo importante es que la validación se haga **en el servidor**, aunque la app ya valide lo mismo: la validación de la app es comodidad para el usuario; la del servidor es seguridad.

Validar no reemplaza las otras defensas: no evita la inyección de SQL si el texto se concatena después en una consulta (la evitan las consultas parametrizadas del [capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html)), ni el XSS si se muestra sin escapar. Cada ataque se defiende donde el dato se usa, y eso es tema de Seguridad informática y de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/temario.html).

## CORS configurado desde el servidor

El navegador tiene una regla de seguridad de origen antiguo: la **política del mismo origen** (*same-origin policy*). Un script de la página `https://atacante.ejemplo.net` no puede leer las respuestas de `https://api.tienda.ejemplo.com`, aunque el navegador tenga una sesión abierta con la tienda. Sin esa regla, cualquier página que visitaras podría leer tus pedidos usando tus cookies. Pero la regla también estorba a lo legítimo: la web de la tienda, en `https://www.tienda.ejemplo.com`, es otro origen que su API. Para eso existe **CORS** (*Cross-Origin Resource Sharing*, intercambio de recursos entre orígenes), definido en el estándar Fetch del WHATWG: un mecanismo por el que **el servidor** le dice al navegador qué otros orígenes pueden leer sus respuestas.

Para las peticiones que no son «simples» (un `PATCH`, o cualquiera con la cabecera `Authorization`), el navegador primero pregunta con una **petición de verificación previa** (*preflight*): un `OPTIONS` con las cabeceras `Origin` y `Access-Control-Request-Method`. Solo si la respuesta autoriza ese origen, manda la petición de verdad.

*Diagrama: **La verificación previa de CORS.** Tres participantes: una página en el navegador, el navegador mismo y la API. Arriba, la página de la tienda (`https://www.tienda.ejemplo.com`) quiere hacer `PATCH /api/v1/pedidos/60234` con `Authorization`. ① El navegador manda primero `OPTIONS` con `Origin: https://www.tienda.ejemplo.com` y `Access-Control-Request-Method: PATCH`. ② La API compara el origen con su lista y responde `204` con `Access-Control-Allow-Origin: https://www.tienda.ejemplo.com`, `Allow-Methods: GET, PATCH`, `Allow-Headers: Authorization, Content-Type` y `Max-Age: 600`. ③ El navegador manda el `PATCH` real y entrega la respuesta a la página (verde). Abajo, la misma secuencia desde `https://atacante.ejemplo.net`: la API responde `204` sin `Access-Control-Allow-Origin`, y el navegador bloquea (X naranja) sin mandar el `PATCH`. A la derecha, una nota: «curl no hace preflight: CORS protege al usuario del navegador, no a la API».* ([ver el diagrama](https://aaramirez.github.io/backend/18-seguridad-de-apis.html#18-diagrama-6))

La versión vulnerable comete el error de configuración más común (el riesgo API8): refleja en `Access-Control-Allow-Origin` cualquier origen que llegue y agrega `Access-Control-Allow-Credentials: true`. Eso equivale a decirle al navegador «cualquier página puede leer mis respuestas con las cookies del usuario», y anula la política del mismo origen. Suele empezar como un parche («no funciona desde localhost, que acepte todo») que nadie quita. La versión corregida tiene una **lista de orígenes permitidos** (solo `https://www.tienda.ejemplo.com`), responde la verificación previa sin `Access-Control-Allow-Origin` a cualquier otro origen y agrega `Vary: Origin`, para que una caché intermedia no sirva a un origen la respuesta preparada para otro. El comodín `*` existe, pero el estándar prohíbe combinarlo con credenciales, y solo tiene sentido en una API pública de verdad, sin sesiones.

CORS **no** protege la API: es una regla que cumple el navegador para proteger a su usuario, y `curl`, un script o el servidor de un atacante la ignoran. La API sigue necesitando autenticación, autorización y límites. Las demás cabeceras de seguridad de una página son de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/temario.html).

### Práctica (en la terminal): La verificación previa de CORS desde dos orígenes, y las pruebas del capítulo

Vas a hacer con curl lo que hace el navegador antes de un `PATCH`: la verificación previa, desde el origen de la tienda y desde uno ajeno, contra las dos versiones de la API. Después correrás la demo, las pruebas y las pruebas rojas. Necesitas el proyecto con el entorno virtual activado y la API corregida levantada. En la segunda terminal:

```
# Windows (PowerShell)
curl.exe -i -X OPTIONS http://localhost:8000/api/v1/pedidos/60234 -H "Origin: https://www.tienda.ejemplo.com" -H "Access-Control-Request-Method: PATCH"
curl.exe -i -X OPTIONS http://localhost:8000/api/v1/pedidos/60234 -H "Origin: https://atacante.ejemplo.net" -H "Access-Control-Request-Method: PATCH"

# macOS y Linux
curl -i -X OPTIONS http://localhost:8000/api/v1/pedidos/60234 -H "Origin: https://www.tienda.ejemplo.com" -H "Access-Control-Request-Method: PATCH"
curl -i -X OPTIONS http://localhost:8000/api/v1/pedidos/60234 -H "Origin: https://atacante.ejemplo.net" -H "Access-Control-Request-Method: PATCH"
```

Luego detén el servidor y corre:

```
python -m cap18_seguridad_de_apis.demo
python -m pytest cap18_seguridad_de_apis
python -m pytest cap18_seguridad_de_apis/rojo_bola.py
```

1. Compara las cabeceras `Access-Control-…` de las dos respuestas a `OPTIONS`.
2. En la demo, lee los casos 7 (CORS) y 8 (inventario) para las dos versiones.
3. Las pruebas deberían terminar con `20 passed`, y las rojas con `3 failed`.

**Qué observar:** desde la tienda, la respuesta es `204` con `Access-Control-Allow-Origin: https://www.tienda.ejemplo.com`, `Access-Control-Allow-Methods: GET, PATCH` y `Vary: Origin`; desde `atacante.ejemplo.net`, también `204`, pero sin ninguna cabecera `Access-Control-Allow-…`: un navegador no mandaría el `PATCH`. En la demo, la versión vulnerable le da `Allow-Origin` al atacante, y en el caso 8 responde una ruta que nadie documentó, `GET /api/v0/pedidos/59521`; la corregida, ninguna. Las tres pruebas rojas fallan contra la versión vulnerable: Renata lee el pedido de Martina, la respuesta trae `riesgoFraude` y un `PATCH` deja el pedido 60234 en `pagado`.

## Inventario de APIs: las versiones viejas que nadie apagó

El último riesgo es de organización, no de código. La **gestión inadecuada del inventario** (*Improper Inventory Management*, API9) es no saber qué APIs, versiones y rutas tiene uno publicadas. La versión vulnerable tiene una: `/api/v0/pedidos/{pedidoId}`, de antes de los lineamientos, que nadie apagó cuando salió `/api/v1` y que devuelve cualquier pedido **sin pedir token**. Todas las correcciones del capítulo quedan anuladas por esa puerta trasera.

Las APIs olvidadas son versiones viejas que siguen respondiendo, entornos de prueba expuestos con datos reales, rutas de diagnóstico publicadas por error o servicios heredados sin documentación. La defensa tiene tres partes. **Un inventario**: la lista de todas las APIs con su versión, su dueño, su entorno y su contrato; el contrato OpenAPI del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html) es la base, y la demo del capítulo hace la comparación más simple posible: qué rutas responden y cuáles no están documentadas. **Un retiro ordenado**: anunciar la fecha de apagado (la cabecera `Sunset`, de la [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594), que se ve con el versionado en el [capítulo 23](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html)), medir quién sigue usando la versión vieja y, al llegar la fecha, apagarla de verdad; la versión corregida responde `410 Gone` con el código `version-retirada`. Y **una sola puerta**: que todas las APIs pasen por el mismo gateway, donde se aplican la autenticación y los límites, de modo que no exista un camino que lo rodee.

> **Un caso real.** La BOLA ocupa el primer lugar de la lista de OWASP desde su primera edición, de 2019, por la misma razón que en la API de Diego: es fácil de cometer (basta olvidar una condición en una ruta), fácil de explotar (basta cambiar un número en una URL) y ningún escáner la detecta si no sabe de quién es cada objeto. Por eso la defensa que más funciona en los equipos es una prueba por cada ruta que pide un objeto ajeno con un usuario legítimo y espera un `404`, como las de `test_seguridad_de_apis.py`.

## Lo que te llevas

**Verificar la autorización en cada objeto, no solo en cada ruta.** El OWASP API Security Top 10 de 2023 ordena lo que es propio de las APIs, y su primer lugar es el más simple: una API que comprueba quién eres pero no si el pedido es tuyo deja leer el pedido de otra clienta cambiando un número, y se corrige con una condición en cada operación y un `404` que no confirma nada. La función ajena se corta con roles (aquí sí, `403`). Las propiedades se controlan con listas de permitidos, para lo que sale (nada de campos internos) y para lo que entra (nada de `"estado": "pagado"` por asignación masiva). Los recursos se limitan con una cubeta de fichas por credencial, que permite ráfagas y frena el ritmo sostenido con `429` y `Retry-After`, y con topes de tamaño. Las claves de API se emiten con azar y prefijo, se guardan solo con su hash, se rotan con gracia y se revocan al instante. La entrada se valida en el borde y en el servidor; CORS se configura con una lista de orígenes, sabiendo que protege al usuario del navegador y no a la API; y el inventario evita que una versión vieja, sin defensas, anule todo lo demás. En el capítulo siguiente, la misma API se escribe en GraphQL, gRPC y WebSockets.

## Pruébate

### Pruébate

- **¿Por qué cambiar los identificadores secuenciales por UUID no corrige una BOLA?**
  Respuesta: Porque solo hace más difícil adivinarlos. Los identificadores se filtran (en enlaces, registros, historiales), y la API seguiría entregando el objeto ajeno a quien tenga el identificador. Lo que corrige es comprobar, en cada operación, que el objeto es del usuario.
- **¿Por qué la versión corregida responde 404 al pedido ajeno y 403 a la ruta de soporte?**
  Respuesta: Un 403 al pedido ajeno confirmaría que ese pedido existe y es de otra persona; el 404 es igual al de un pedido inexistente. En la ruta de soporte, la existencia de la función no es un secreto, y el 403 explica mejor qué pasa.
- **¿Por qué una lista de campos permitidos es mejor que una de campos prohibidos?**
  Respuesta: Porque la de prohibidos se queda corta el día que se agrega una columna nueva: el campo nuevo queda expuesto o escribible sin que nadie lo decida. Con la de permitidos, lo nuevo queda cerrado hasta que alguien lo agregue a propósito.
- **En una cubeta de 5 fichas que recarga una cada 5 segundos, ¿qué decide la capacidad y qué decide la recarga?**
  Respuesta: La capacidad decide el tamaño de la ráfaga (hasta 5 peticiones seguidas). La recarga decide el ritmo sostenido (12 peticiones por minuto a la larga).
- **¿Por qué las claves de API se guardan con SHA-256 y las contraseñas necesitan un algoritmo lento?**
  Respuesta: Una clave de 256 bits al azar no se puede adivinar probando, por más rápido que sea el hash. Una contraseña elegida por una persona sí, y un hash lento hace que cada intento cueste caro.
- **Si CORS está bien configurado, ¿la API ya está protegida de llamadas no autorizadas?**
  Respuesta: No. CORS es una regla que cumple el navegador para proteger a su usuario; curl, un script o el servidor de un atacante la ignoran. La API sigue necesitando autenticación, autorización y límites.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cambió entre la edición de 2019 y la de 2023 del OWASP API Security Top 10, y qué riesgos entraron o salieron de la lista?
   Pista: busca «OWASP API Security Top 10 2019 vs 2023».
2. ¿Qué es la limitación de tasa «adaptativa» y en qué se diferencia de una cubeta de fichas con valores fijos?
   Pista: busca «adaptive rate limiting» y «load shedding».
3. ¿Cómo funciona el escaneo de secretos (*secret scanning*) de GitHub y qué hace cuando detecta una clave de un proveedor en un repositorio público?
   Pista: busca «GitHub secret scanning partner program».
4. ¿Qué son las peticiones «simples» de CORS y por qué un `POST` con `Content-Type: application/json` no lo es?
   Pista: busca «CORS simple requests CORS-safelisted request header».
5. ¿Qué es mTLS (TLS mutuo) y por qué algunas APIs entre empresas lo prefieren a las claves de API?
   Pista: busca «mutual TLS API authentication».

## Para saber más

### Para saber más

- [OWASP Top 10 API Security Risks – 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · la lista oficial, con una página por riesgo, sus escenarios de ataque y cómo prevenirlo, en inglés
- [Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) · la guía de OWASP sobre la asignación masiva, con soluciones para varios frameworks, en inglés
- [RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) · el borrador del IETF que define RateLimit-Policy y RateLimit, con sus versiones y su estado, en inglés
- [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/CORS) · la guía de MDN sobre la verificación previa, las credenciales y cada cabecera
- [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585) · la norma de 2012 que agregó el 429 Too Many Requests, en inglés
