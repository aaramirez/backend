---
titulo: "Autenticación y autorización"
curso: "Backend y APIs"
posicion: "Capítulo 11 de 25"
url: https://aaramirez.github.io/backend/11-autenticacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Autenticación y autorización

*Hasta aquí, el servicio de pedidos le contesta a cualquiera que le pregunte. Este capítulo le enseña a hacer dos preguntas en orden: quién eres (autenticar) y qué puedes hacer con este pedido (autorizar). Recorre las sesiones con cookie y los tokens, abre un JWT para ver su cabecera, su carga y su firma, sigue el flujo de OAuth 2.0 con PKCE y OpenID Connect contra un proveedor de identidad simulado en tu máquina, fija la regla de que los servicios validan tokens pero no los emiten, y compara RBAC con ABAC frente al pedido 59521 de Renata y a uno ajeno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/11-autenticacion.html.

## Autenticar y autorizar: quién eres y qué puedes hacer

El servicio de pedidos de Diego Paz ya responde rápido, gracias a la caché del capítulo anterior. Pero tiene un problema que nadie notó mientras solo lo usaban las pruebas: `GET /api/v1/pedidos/59521` le devuelve el pedido de Renata Ortiz, con su total y su estado, a cualquiera que escriba esa dirección. Y cambiar el número por otro devuelve el pedido de otra persona. Antes de abrir la tienda al público, el servicio tiene que aprender a hacer dos preguntas.

> **Imagínalo así.** Piensa en un edificio de oficinas. En la entrada, el guardia te pide la cédula y te da una credencial con tu nombre y tu foto: eso es **identificarte**. Más tarde, frente a la puerta del piso 7, un lector mira tu credencial y decide si te deja pasar: eso es **dar permiso**. Son dos momentos distintos y dos preguntas distintas. El guardia no sabe a qué pisos vas; el lector de la puerta no te pide la cédula otra vez, confía en la credencial. Y que tengas credencial no significa que entres a todos lados.

La primera pregunta es la **autenticación** (*authentication*, *authn*): comprobar quién está del otro lado, con algo que la persona sabe (una contraseña), tiene (un teléfono, una llave de seguridad) o es (una huella). Su resultado es una **identidad**: «esta petición es de la clienta 1042». La segunda es la **autorización** (*authorization*, *authz*): decidir si esa identidad puede hacer esa acción sobre ese recurso. ¿Puede la clienta 1042 ver el pedido 59521? Sí, es suyo. ¿Y el 59530? No: es de Martina García, otra clienta.

El orden importa, y HTTP tiene un código para cada falla:

- **401 Unauthorized**: no sé quién eres. Falta la credencial, venció o no es válida. La respuesta lleva la cabecera `WWW-Authenticate`, que dice cómo identificarse (`Bearer`, en una API con tokens). El nombre es un error histórico de la norma: debería llamarse «no autenticado».
- **403 Forbidden**: sé quién eres y no puedes. Reintentar con la misma credencial no sirve.

*Diagrama: **Autenticar y autorizar, en orden.** Una petición `GET /pedidos/59521` entra por la izquierda. Primera caja, en azul, «① Autenticar: ¿quién eres?», que mira `Authorization: Bearer eyJ…` o `Cookie: sid=…`; si falta o no vale, sale hacia abajo a `401 Unauthorized` con `WWW-Authenticate: Bearer`. Si vale, sigue a la segunda caja, en verde, «② Autorizar: ¿qué puedes hacer con esto?», que compara la identidad (`sub=cliente-1042`, `roles=[cliente]`) con el pedido (`clienteId = 1042`); si la política dice que no, sale a `403 Forbidden` con el código `sin-permiso`. Si dice que sí, `200` con el pedido. Abajo, la diferencia en una línea: 401 es «no sé quién eres» y 403 es «sé quién eres y no puedes».* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-1))

Las dos respuestas usan el sobre de error del curso, con códigos como `no-autenticado`, `token-invalido`, `token-vencido` y `sin-permiso`. Un matiz que se ve en el [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html): cuando el recurso es de otra persona, muchas APIs responden `404` en lugar de `403`, para no confirmar que ese pedido existe. Aquí el servicio responde `403` para que se vea la diferencia.

## Sesiones con cookie frente a tokens

Una vez que alguien se identificó, ¿cómo se acuerda el servidor en la petición siguiente? HTTP no tiene memoria: cada petición llega sola. Hay dos respuestas, y las dos se usan hoy.

La primera es la **sesión con cookie** (*session cookie*). Al iniciar sesión, el servidor guarda en un almacén una fila con un identificador al azar, el **id de sesión** (*session ID*), y los datos del usuario, y le manda al navegador solo el identificador: `Set-Cookie: sid=A2qM…; HttpOnly; Secure; SameSite=Lax`. En cada petición, el navegador devuelve la cookie y el servidor busca el `sid`. Es el modelo de la web desde los noventa, y el que usan por omisión Django, Rails, Laravel o ASP.NET. Los atributos de la cookie se vieron en el [capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html).

La segunda es el **token** (*token*). En lugar de guardar quién eres, el servidor te entrega un texto que lo dice, firmado para que nadie pueda falsificarlo, y tú lo mandas en cada petición: `Authorization: Bearer eyJ…`. Un **token portador** (*bearer token*, [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)) funciona como un billete: quien lo porta, lo usa. El servidor no busca nada en ninguna base; le basta con comprobar la firma y el vencimiento. Es lo que usan las apps móviles, las integraciones entre servidores y los sistemas con muchos servicios.

*Diagrama: **Sesión con cookie frente a token.** Arriba, la sesión: tres participantes (el navegador, el servicio y el almacén de sesiones, en Redis o en la base). ① El navegador inicia sesión; el servicio guarda `sid → cliente-1042`; ② responde `Set-Cookie: sid=A2qM…; HttpOnly`; ③ en cada petición llega `Cookie: sid=A2qM…` y el servicio pregunta al almacén «¿quién es A2qM…?». Abajo, el token: la aplicación ya tiene un token firmado, ② lo manda en `Authorization: Bearer eyJ…` y ③ el servicio comprueba la firma y `exp` con la clave pública que tiene en memoria, sin consultar ninguna base. A la derecha, una tabla: dónde vive el estado, cómo se revoca, quién lo usa bien y el riesgo típico de cada uno.* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-2))

La diferencia que más pesa es la **revocación**. Con una sesión, cerrarla es borrar una fila, y la cookie deja de servir en ese instante. Con un token autocontenido no hay nada que borrar: vale hasta que vence. Por eso los tokens de acceso duran poco, entre 5 y 15 minutos.

¿Cuál conviene? Para una aplicación web servida por el mismo backend, la sesión con cookie sigue siendo lo más simple y seguro. Para una app móvil, una integración entre servidores o muchos servicios que necesitan saber quién eres, el token. Para una aplicación de una sola página (*SPA*), el borrador «OAuth 2.0 for Browser-Based Applications» de la IETF recomienda una mezcla: un pequeño **backend para el frontend** (*Backend for Frontend*, BFF) guarda los tokens y el navegador solo tiene una cookie con él, así un ataque de XSS no puede leer el token. Cómo se roba una sesión o un token está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), capítulo 8.

## JWT por dentro: cabecera, carga y firma; expiración, rotación de claves y revocación

El formato de token más usado es el **JWT** (*JSON Web Token*, token web de JSON), definido en [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) (2015), que se pronuncia como la palabra inglesa *jot*. Ya apareció en el proyecto final de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/16-proyecto-integrador.html); aquí se abre del todo. Un JWT son tres trozos de texto separados por puntos:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjbGllbnRlLTEwNDIiLCJuYW1lIjoiUmVuYXRhIE9ydGl6Iiwicm9sZXMiOlsiY2xpZW50ZSJdLCJpYXQiOjE3OTIwMjQ1MDUsImV4cCI6MTc5MjAyNTQwNX0.voL3fbbR5LslEIvvtIxdOlVrEnSk8vfVSoHU5eHHfpk
```

- La **cabecera** (*header*) dice cómo se firmó: `{"alg": "HS256", "typ": "JWT"}`. Con varias claves, lleva también `kid` (*key ID*), cuál de ellas.
- La **carga** (*payload*) lleva los **reclamos** (*claims*), afirmaciones sobre el usuario: `{"sub": "cliente-1042", "name": "Renata Ortiz", "roles": ["cliente"], "iat": 1792024505, "exp": 1792025405}`.
- La **firma** (*signature*) es un código calculado sobre los dos primeros trozos con una clave. Con HS256, es un HMAC-SHA256 con un secreto compartido.

Los dos primeros trozos están en **Base64URL**, una forma de escribir bytes con letras, números, guiones y guiones bajos, que se puede poner en una URL. Eso significa que cualquiera puede leerlos, sin ninguna clave: un JWT está **codificado, no cifrado**. Nunca lleva datos secretos. Lo que lo protege es la firma: si alguien cambia una sola letra de la carga, la firma que el servidor recalcula deja de coincidir.

*Diagrama: **Un JWT por dentro.** Arriba, el token de Renata en tres colores: la cabecera en naranja, la carga en azul y la firma en verde, separadas por puntos. Debajo, cada trozo decodificado: la cabecera `{"alg": "HS256", "typ": "JWT"}`; la carga con `sub`, `name`, `roles`, `iat` y `exp`; y la firma, `HMAC-SHA256(cabecera + "." + carga, secreto)`, 32 bytes en Base64URL. Una nota: codificado no es cifrado. Abajo, los siete reclamos registrados de [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519), cada uno en su caja: `iss` (quién lo emitió), `sub` (de quién es), `aud` (para quién es), `exp` (cuándo vence), `nbf` (desde cuándo vale), `iat` (cuándo se emitió) y `jti` (su identificador único), y la lista de lo que todo servicio valida.* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-3))

Los números de `iat` y `exp` son segundos desde el 1 de enero de 1970 en UTC: `1792024505` es el 14 de octubre de 2026 a las 19:35:05 en Quito, el momento en que se aprobó el pago del pedido 59521, y `exp` es 900 segundos después. El token vale 15 minutos.

Validar un JWT es más que comprobar la firma. El servicio tiene que revisar, en este orden:

1. **El algoritmo**, contra una lista fija que decide el servidor. Nunca el que diga el token. En 2015 se publicaron vulnerabilidades en varias bibliotecas que aceptaban tokens con `"alg": "none"` (sin firma) o que confundían una clave pública con un secreto HMAC. [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) (2020), las buenas prácticas de JWT, lo dice sin rodeos: el validador elige el algoritmo.
2. **La firma**, con la clave que corresponde al `kid`.
3. **El tiempo**: `exp` en el futuro y `nbf` en el pasado, con unos segundos de tolerancia para los relojes desfasados.
4. **El emisor** (`iss`) y **la audiencia** (`aud`): que lo haya emitido quien debe, y que sea para este servicio. Un token para la API de pagos no debería abrir la de pedidos.

El proyecto lo escribe con la biblioteca estándar en `jwt_hs256.py`, como lo hizo Aplicaciones web, para que se vea cada paso. En un servicio de verdad se usa una biblioteca probada: PyJWT o Authlib en Python, jjwt o Nimbus en Java, `jose` en Node, `System.IdentityModel.Tokens.Jwt` en .NET.

> **Laboratorio interactivo: Decodificar y validar un JWT: cambia un carácter de la carga y mira fallar la firma**
>
> El token de Renata, con su cabecera, su carga y su firma de colores. Edítalo a mano o usa los botones: cambia una letra del nombre, hazte administrador o quita la firma con `"alg": "none"`. Mueve el reloj para ver cuándo vence y cambia el secreto con que valida el servidor. Al final, prueba «volver a firmar» y piensa quién podría hacer eso.
>
> El token de Renata Ortiz que imprime `python -m cap11_autenticacion.demo`, firmado con HS256 y el secreto de ejemplo. Todo se calcula aquí, en tu navegador (SHA-256 y HMAC escritos en JavaScript); nada viaja a ningún servidor. No pegues aquí tokens de verdad.
>
> Se usa en la página: https://aaramirez.github.io/backend/11-autenticacion.html#11-lab-1

**Expiración y renovación.** Para que Renata no inicie sesión cada 15 minutos existe el **token de refresco** (*refresh token*): uno de vida larga que solo sirve para pedirle al emisor tokens de acceso nuevos, nunca para llamar a la API. Hoy se recomienda **rotarlo**: cada uso entrega uno nuevo e invalida el anterior, y si alguien usa uno viejo, el emisor detecta el robo y corta toda la familia.

**Rotación de claves.** Las claves de firma también se cambian. Para que los tokens vivos no se rompan, el emisor publica la nueva junto a la vieja, cada una con su `kid`, en un **JWKS** (*JSON Web Key Set*, conjunto de claves web de JSON, [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517)); los tokens nuevos se firman con la nueva, los viejos se validan con la vieja hasta que vencen, y después la vieja se retira. El `ValidadorJWKS` del proyecto guarda las claves en memoria y, si le llega un `kid` desconocido, vuelve a bajarlas una vez.

**Revocación.** Para cortar un token antes de que venza (un teléfono robado, un empleado que se va), hay tres caminos: tokens tan cortos que la espera no importe; una **lista de revocados** (*denylist*) con el `jti` de cada token cortado; o tokens **opacos** que el servicio verifica preguntándole al emisor, con la **introspección** de [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662). El proyecto usa la lista, con la caché con TTL del [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html): cada `jti` se guarda solo hasta que su token habría vencido. La ironía es que la lista vuelve a poner un almacén compartido en cada petición, justo lo que el token quería evitar; por eso se usa para casos puntuales.

### Práctica (en el navegador): Un JWT por dentro, en jwt.io y en tu terminal

Vas a leer el token de ejemplo de Renata en jwt.io, una herramienta pública y sin registro, y a compararlo con lo que imprime la demo del capítulo. Usa solo este token de ejemplo: nunca pegues en una página web un token de un sistema de verdad. Primero, en la terminal, con el proyecto y su entorno virtual activado, desde la carpeta `pedidos-ejemplo`:

```
python -m cap11_autenticacion.demo
```

1. Copia la primera línea larga que imprime, el token, y pégala en el cuadro «Encoded» de https://jwt.io.
2. Mira la cabecera y la carga decodificadas a la derecha. Escribe en el campo del secreto `secreto-de-ejemplo-no-usar-en-produccion`.
3. Cambia una letra de la parte azul del token y mira el aviso sobre la firma.

**Qué observar:** jwt.io muestra la misma cabecera y la misma carga que la demo, sin ninguna clave: un JWT está codificado, no cifrado. Con el secreto correcto, la firma aparece como verificada; con una letra cambiada, deja de serlo, igual que en las líneas de la demo que terminan en `token-invalido`. La demo también rechaza el token con `"alg": "none"` y marca `token-vencido` 16 minutos después. Las etiquetas de jwt.io pueden cambiar con el tiempo.

## OAuth 2.0: los flujos que se usan hoy, con PKCE para apps móviles y SPA

Hasta aquí, el token aparecía «ya emitido». ¿Quién lo emite, y cómo lo obtiene la app de la tienda sin que Renata le entregue su contraseña? Ese es el problema que resuelve **OAuth 2.0** ([RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [2012](https://www.rfc-editor.org/rfc/rfc2012)), un marco de **autorización delegada**: Renata autoriza a una aplicación a actuar en su nombre ante una API, sin darle su contraseña.

> **Imagínalo así.** Es como la llave de valet de un auto. Cuando dejas el auto en el estacionamiento de un restaurante, no le das al valet tu llavero completo con la llave de tu casa: le das una llave que solo arranca el motor, no abre la cajuela y quizá no deja pasar de cierta velocidad. Si el valet la pierde, cambias esa llave, no todas las cerraduras de tu vida. OAuth le da a cada aplicación su llave de valet: un token con permisos limitados y vida corta.

OAuth define cuatro papeles: el **dueño del recurso** (*resource owner*), Renata; el **cliente** (*client*), la aplicación de la tienda; el **servidor de autorización** (*authorization server*), que autentica y emite los tokens; y el **servidor de recursos** (*resource server*), la API de pedidos. Y define varios **flujos** (*grants*) para obtener el token. [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) (enero de 2025), las buenas prácticas de seguridad de OAuth 2.0, dejó claro cuáles siguen vigentes:

| Flujo | Para qué | Hoy |
|---|---|---|
| Código de autorización con PKCE | una persona usa una app (web, SPA, móvil) | el recomendado para todos los clientes |
| Credenciales del cliente (*client credentials*) | un servidor llama a otro, sin persona | vigente |
| Autorización de dispositivo ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)) | un televisor o una consola, sin teclado cómodo | vigente |
| Token de refresco | renovar el token de acceso | vigente, con rotación |
| Implícito (*implicit*) | SPA, el token en la URL | desaconsejado |
| Contraseña del dueño (*password grant*) | la app pide la contraseña y la reenvía | no debe usarse |

El flujo central es el de **código de autorización** (*authorization code*). La aplicación manda a Renata al servidor de autorización, ella inicia sesión allí, y el servidor la devuelve con un **código** de un solo uso que la aplicación cambia por los tokens en una llamada directa. Una aplicación de servidor se identifica en ese canje con su `client_secret`. Pero una SPA o una app móvil no pueden guardar un secreto, porque cualquiera puede leer su código: son **clientes públicos** (*public clients*). Y el código viaja por la URL del navegador, donde puede quedar en el historial o, en un teléfono, en manos de otra app que registró la misma dirección de regreso. Si un atacante lo roba, ¿qué impide que lo canjee primero?

La respuesta es **PKCE** (*Proof Key for Code Exchange*, prueba de clave para el canje del código, [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) de 2015), que se pronuncia como el inglés *pixy*. La aplicación inventa un secreto de un solo uso, el **verificador** (`code_verifier`, de 43 a 128 caracteres), y manda a `/authorize` solo su huella, el **reto** (`code_challenge`, su SHA-256 en Base64URL). Al canjear el código, manda el verificador, y el servidor comprueba que su SHA-256 es el reto guardado. Quien robó el código no tiene el verificador, que nunca pasó por la URL. Nació para las apps móviles; [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) lo recomienda para todos los clientes y el borrador de OAuth 2.1 lo hace obligatorio.

*Diagrama: **El flujo de código de autorización con PKCE.** Cuatro participantes: Renata, la aplicación web (cliente público), el proveedor de identidad («el único que emite») y la API de pedidos («solo valida»). ① La aplicación crea un `code_verifier` al azar y calcula `code_challenge = BASE64URL(SHA256(v))`. ② Redirige el navegador a `/authorize` con `client_id=tienda-web`, `redirect_uri`, `scope`, `state`, `code_challenge` y `S256` (flecha azul). ③ Renata se autentica en el proveedor (contraseña, passkey, segundo factor). ④ El proveedor responde `302` a `/callback?code=Splx…&state` (flecha azul): el código dura segundos y sirve una vez. ⑤ La aplicación hace `POST /token` con el código y el `code_verifier`. El proveedor comprueba que `SHA256(verifier)` es igual al reto. ⑥ Responde `200` con `access_token` e `id_token`, `token_type: Bearer` y `expires_in: 300`. ⑦ La aplicación llama a `GET /api/v1/pedidos/59521` con `Authorization: Bearer`. La API valida la firma con la clave pública, revisa `iss`, `aud` y `exp`, y autoriza; ⑧ responde `200`. A la derecha, las tres fases: el canal del navegador (pasos ② a ④, donde solo viaja el reto), el canal directo (⑤ y ⑥, donde viaja el verificador) y la API (⑦ y ⑧).* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-4))

Tres detalles más evitan ataques conocidos. El `state`, un valor al azar que la aplicación comprueba al volver, impide que la hagan terminar un flujo que no empezó (CSRF). La `redirect_uri` tiene que ser exactamente una de las registradas. Y las apps móviles abren el inicio de sesión en el navegador del sistema, no en una vista incrustada, como pide [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) (2017): así la app nunca toca la contraseña.

> **Laboratorio interactivo: El flujo de OAuth con PKCE paso a paso, con cada redirección a la vista**
>
> Avanza paso a paso y mira, en cada uno, la flecha del diagrama y el mensaje exacto que viaja: la URL de `/authorize`, el `302` con el código, el `POST /token` y la llamada a la API. Pide otro `code_verifier` y mira cómo cambia el reto. Después marca «un atacante intercepta el código», recorre el flujo con PKCE y sin PKCE, y compara qué consigue el atacante en cada caso.
>
> Simulación del flujo de código de autorización con PKCE (RFC 6749 y RFC 7636) entre la aplicación web de Tienda Ejemplo, el proveedor de identidad y la API de pedidos, con las mismas direcciones que `cliente_pkce.py`. El reto se calcula de verdad con SHA-256 en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/backend/11-autenticacion.html#11-lab-2

## OpenID Connect y el proveedor de identidad

OAuth 2.0 resuelve la autorización delegada, pero no dice quién es el usuario: el token de acceso es para la API, y la aplicación no debería abrirlo para saber el nombre de Renata. Durante años, cada proveedor resolvió eso a su manera, hasta que en febrero de 2014 la OpenID Foundation publicó **OpenID Connect** (OIDC) 1.0, una capa de identidad sobre OAuth 2.0. Agrega tres piezas:

- El **token de identidad** (`id_token`): un JWT para la aplicación, no para la API, con quién es el usuario (`sub`, `name`, `email`), cuándo se autenticó y un `nonce` que la aplicación mandó para evitar que le reinyecten un token viejo. Su `aud` es el `client_id` de la aplicación.
- El alcance (`scope`) `openid`, que pide un `id_token`, y otros estándar como `profile` y `email`, más un punto `userinfo` para pedir los datos del usuario.
- El **descubrimiento** (*discovery*): un documento en `/.well-known/openid-configuration` que dice dónde están `/authorize`, `/token` y las claves públicas (`jwks_uri`), con qué algoritmos firma y qué flujos admite. Con esa sola dirección, una biblioteca se configura sola.

El servidor que hace todo esto es el **proveedor de identidad** (*identity provider*, IdP). Se puede operar uno propio, como Keycloak u Ory, o usar uno administrado, como Auth0, Okta, Microsoft Entra ID o Amazon Cognito. El botón «Iniciar sesión con Google» es OIDC.

El proyecto trae uno mínimo, `proveedor_identidad.py`, que corre en tu máquina y lo dice: no tiene contraseñas ni tokens de refresco, y simula el inicio de sesión con un parámetro `usuario`. Pero respeta la semántica: descubrimiento, `jwks.json`, `/authorize` con PKCE obligatorio, un código que dura 60 segundos y sirve una vez, y `/token`, que entrega un `access_token` para la API (`aud: api-pedidos`) y un `id_token` para la aplicación (`aud: tienda-web`), firmados con RS256 por `rs256.py`, una versión didáctica de RSA en Python puro.

### Práctica (en la terminal): El flujo completo con un proveedor de identidad en tu máquina

Vas a levantar el proveedor de identidad simulado y el servicio de pedidos protegido, y a correr el flujo de código con PKCE como lo haría la aplicación web. Necesitas el proyecto con su entorno virtual activado y tres terminales en la carpeta `pedidos-ejemplo`. En la primera, el proveedor (puerto 9000, o el de `PUERTO_IDP`):

```
python -m cap11_autenticacion.proveedor_identidad
```

En la segunda, el servicio de pedidos (puerto 8000, o el de `PUERTO`):

```
python -m cap11_autenticacion.api_pedidos
```

En la tercera:

```
# Windows (PowerShell)
python -m cap11_autenticacion.cliente_pkce
curl.exe http://127.0.0.1:9000/.well-known/openid-configuration
curl.exe http://127.0.0.1:9000/jwks.json
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521

# macOS y Linux
python -m cap11_autenticacion.cliente_pkce
curl http://127.0.0.1:9000/.well-known/openid-configuration
curl http://127.0.0.1:9000/jwks.json
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
```

1. Sigue los seis pasos que imprime el cliente y compáralos con el diagrama del flujo.
2. En el documento de descubrimiento, busca `jwks_uri`; en `jwks.json`, busca el `kid`.
3. Mira la respuesta de la última petición, sin token.

**Qué observar:** en el paso ② el proveedor responde `302` con una `Location` que lleva el `code` y el mismo `state`; en el ④, `200` con un `access_token` de unos 690 caracteres. El `id_token` tiene `aud=tienda-web` y el `access_token`, `aud=api-pedidos`. La API devuelve el pedido 59521 con `200`, y el atacante del paso ⑥ recibe `400` con `invalid_grant`. El descubrimiento admite solo `S256`, y `jwks.json` publica la clave `clave-1`. Sin token, la API responde `401` con `WWW-Authenticate: Bearer` y `no-autenticado`. Los valores al azar cambian en cada corrida.

## Autenticación centralizada: los servicios validan, no emiten (los lineamientos de referencia)

Cuando el sistema de Tienda Ejemplo se divide en servicios (`pedidos`, `pagos`, `inventario`, `envios` y `notificaciones`), la peor opción es que cada uno tenga su tabla de usuarios: cinco lugares con contraseñas y Renata iniciando sesión cinco veces. La alternativa es la **autenticación centralizada**: un solo proveedor de identidad autentica y emite; todos los demás validan.

Los lineamientos de referencia que sigue este curso, y con él el resto de la biblioteca, la resumen en una regla corta: **los servicios validan tokens, no los emiten**. En detalle:

- **Un solo emisor.** Solo el proveedor de identidad autentica a las personas y firma tokens. Ningún servicio de negocio ve una contraseña ni guarda una clave privada.
- **Firma asimétrica.** Los tokens se firman con RS256 o ES256: el proveedor tiene la clave privada y publica la pública en su `jwks_uri`. Con HS256, el mismo secreto sirve para validar y para emitir, así que cualquier servicio que valida podría fabricar tokens; queda solo para casos de un único servicio, como el proyecto de Aplicaciones web.
- **Validar todo, en cada servicio.** Algoritmo de una lista fija, firma con la clave del `kid`, `exp` y `nbf`, `iss` y `aud`. Las claves públicas se bajan una vez, se guardan en memoria y se vuelven a bajar si llega un `kid` desconocido.
- **Tokens cortos.** Acceso de 5 a 15 minutos; la renovación, con tokens de refresco que rotan, la hace la aplicación con el proveedor.
- **Nada secreto en la carga**, y el token nunca en un registro ni en una URL.
- **Autenticar en el borde, autorizar cerca del recurso.** El gateway puede rechazar temprano lo que no trae un token válido, pero la decisión de si Renata puede ver el pedido 59530 la toma el servicio de pedidos, que es el que sabe de quién es ese pedido.
- **Errores con el sobre del curso**: `401` con `no-autenticado`, `token-invalido` o `token-vencido`, y `WWW-Authenticate`; `403` con `sin-permiso`.

*Diagrama: **Autenticación centralizada: los servicios validan, no emiten.** Dentro de la franja de los sistemas de Tienda Ejemplo, a la izquierda, el proveedor de identidad (en morado): autentica a las personas, emite los tokens, tiene la clave privada y publica `/.well-known/openid-configuration` y `/jwks.json`. En el centro, el gateway de la API (primera validación, límites de tráfico), que reparte el `Bearer eyJ…` a cuatro servicios en verde: pedidos, pagos, inventario y envíos, cada uno con la etiqueta «valida · autoriza». Una flecha verde punteada vuelve de los servicios al proveedor: bajan las claves públicas una vez y las guardan en memoria. A la derecha, la lista de lo que valida cada servicio: `alg ∈ {RS256}`, firma con el `kid`, `iss`, `aud` y `exp`. Abajo, la regla: un solo emisor, muchos validadores.* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-5))

El servicio de pedidos del proyecto, `api_pedidos.py`, es un validador puro: con la primera petición baja `jwks.json` del proveedor y desde entonces valida cada token en memoria. Si el proveedor rota su clave, la demo muestra que el token viejo y el nuevo siguen valiendo, con una sola descarga más.

> **En la práctica.** Una discusión frecuente es si el gateway valida el token y les pasa a los servicios solo la identidad, en una cabecera como `X-Cliente-Id`, o si cada servicio vuelve a validar. Lo primero es más simple, pero convierte la red interna en zona de confianza: cualquier proceso que llegue a un servicio sin pasar por el gateway puede inventarse esa cabecera. Validar en cada servicio es la idea de la **confianza cero** (*zero trust*), y cuesta poco: una firma con la clave en memoria se valida en microsegundos. Muchos equipos combinan las dos; el [capítulo 23](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html) vuelve sobre el gateway.

## RBAC y ABAC: roles y atributos

Autenticado el usuario, falta la segunda pregunta. La respuesta más extendida es el **control de acceso basado en roles** (*Role-Based Access Control*, RBAC): los permisos se asignan a roles y los roles a las personas. «El rol cliente puede ver y cancelar pedidos.» David Ferraiolo y Richard Kuhn, del NIST, lo formalizaron en 1992, y en 2004 se volvió la norma ANSI INCITS 359. Es fácil de auditar, y en los frameworks es un decorador: `@PreAuthorize("hasRole('ADMIN')")` en Spring o `[Authorize(Roles = "Admin")]` en ASP.NET Core.

El problema de RBAC es que no sabe nada del recurso. «El rol cliente puede ver pedidos» deja que Renata vea el pedido 59530 de Martina, porque el rol no pregunta de quién es. Es el riesgo número uno del OWASP API Security Top 10 de 2023: la **autorización rota a nivel de objeto** (*Broken Object Level Authorization*, BOLA), que el [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html) explota y corrige.

El **control de acceso basado en atributos** (*Attribute-Based Access Control*, ABAC) decide con atributos del usuario (su `clienteId`, su rol, su ciudad), del recurso (de quién es el pedido, su estado, su monto), de la acción y del entorno (la hora, la red). El NIST lo describió en la guía SP 800-162 (2014). Las reglas del proyecto, en `politicas.py`, son las de una tienda real:

- un cliente ve y cancela **sus** pedidos, y solo cancela uno `creado` o `pagado`;
- soporte ve los pedidos **de su ciudad**;
- soporte reembolsa un pedido `entregado` de **hasta 200 USD**; más, lo aprueba administración.

*Diagrama: **RBAC frente a ABAC.** Arriba, RBAC: Renata, con `roles: [cliente]`, tiene el rol cliente, que incluye `{ver, cancelar}`; resultado, en verde, «puede ver cualquier pedido, también el 59530». Abajo, ABAC: tres cajas de atributos (del usuario, del recurso, de la acción y el entorno) entran a una política, en morado, con las reglas del proyecto; resultado, en naranja, «59530: no, es de la 2318». A la derecha, dónde vive cada uno: RBAC en los roles del token o en un decorador del framework; ABAC en el servicio, junto a los datos, o en un motor de políticas como Open Policy Agent, Cedar, Casbin o XACML. Abajo, la nota: lo común es usar los dos juntos.* ([ver el diagrama](https://aaramirez.github.io/backend/11-autenticacion.html#11-diagrama-6))

ABAC expresa mejor el negocio, pero necesita los datos del recurso: para saber si el pedido es de Renata hay que leerlo. Por eso se decide en el servicio, no en el gateway. Cuando las reglas crecen, se sacan del código a un **motor de políticas** (*policy engine*): Open Policy Agent, con su lenguaje Rego; Cedar, que Amazon publicó como código abierto en 2023; o Casbin. Un tercer modelo, el **control basado en relaciones** (*ReBAC*), decide por relaciones como «Renata es dueña de este pedido»; lo popularizó el sistema Zanzibar que Google describió en 2019.

> **Laboratorio interactivo: Un editor de políticas: el mismo usuario con RBAC y con ABAC frente a un pedido ajeno**
>
> Elige quién pide (Renata, un agente de soporte de Quito o administración), qué pedido (el 59521 de Renata o el 59530 de Martina) y qué acción (ver, cancelar o reembolsar). Mira la decisión de RBAC y la de ABAC lado a lado, con cada condición evaluada, y la matriz de las nueve combinaciones. Desmarca una condición de la política o mueve el límite de reembolso y mira qué deja pasar.
>
> Las mismas reglas que `politicas.py`. El pedido 59521 es el de Renata Ortiz (Quito, entregado, 173,70 USD); el 59530 es un pedido inventado de la clienta 2318, de Lima.
>
> Se usa en la página: https://aaramirez.github.io/backend/11-autenticacion.html#11-lab-3

### Práctica (en la terminal): La misma API, tres usuarios, dos pedidos

Vas a pedir los dos pedidos con los tres usuarios del proveedor simulado y a comparar las respuestas con la matriz del laboratorio. Necesitas el proveedor y el servicio de la práctica anterior corriendo, cada uno en su terminal. En la tercera, desde la carpeta `pedidos-ejemplo`:

```
python -m cap11_autenticacion.cliente_pkce renata 59530
python -m cap11_autenticacion.cliente_pkce soporte-quito 59521
python -m cap11_autenticacion.cliente_pkce soporte-quito 59530
python -m cap11_autenticacion.cliente_pkce admin 59530
```

1. En cada salida, mira solo el paso ⑤: el código de estado y el mensaje.
2. Abre `cap11_autenticacion/politicas.py` y busca la regla que produjo cada `403`.
3. Corre las pruebas del capítulo con `python -m pytest cap11_autenticacion`.

**Qué observar:** Renata recibe `403` con `sin-permiso` y «el pedido es del cliente 2318, no del 1042»: está autenticada, pero no autorizada para ese pedido. El agente de soporte de Quito ve el 59521 y recibe `403` con el 59530, de Lima. Administración ve los dos. Con RBAC puro, los cuatro habrían recibido `200`. Las pruebas deberían terminar con `18 passed`, entre ellas los vectores oficiales de [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515) y [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636).

## Las contraseñas y el cifrado están en Protección de datos

Este capítulo no guardó ninguna contraseña, a propósito: con la autenticación centralizada, viven en un solo lugar, el proveedor de identidad. Cómo se guardan allí (con una función lenta y con sal, como Argon2id, bcrypt o PBKDF2, nunca con un resumen rápido), cómo se reemplazan por llaves de acceso (*passkeys*), el cifrado que hay debajo de RS256 y de HTTPS, y lo que piden las leyes de datos personales está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). El proyecto final de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/16-proyecto-integrador.html) sí guarda contraseñas, con PBKDF2, porque allí no hay proveedor de identidad.

La regla que se desprende es de este curso: si tu servicio necesita una contraseña para algo, probablemente le falta un proveedor de identidad.

> **Un caso real.** Muchas empresas empiezan con una tabla `usuarios` en su aplicación principal y, al crecer, descubren el costo: cada sistema nuevo (el panel de soporte, la app móvil, el portal de socios) reimplementa el inicio de sesión con sus propios errores. La migración típica es poner un proveedor de identidad, conectar primero los sistemas internos con OIDC, para que los empleados entren una sola vez, y después mover a los clientes. Los servicios dejan de tener pantallas de inicio de sesión y pasan a validar tokens. Lo más delicado suele ser no obligar a todos a cambiar su contraseña: se importan los resúmenes tal cual y se recalculan con el algoritmo nuevo la próxima vez que cada persona entra.

## Lo que te llevas

**Autenticación centralizada y autorización cerca del recurso.** El problema era un servicio que le contestaba a cualquiera. Autenticar responde quién eres (si falla, 401); autorizar, qué puedes hacer con este recurso (si falla, 403). El servidor recuerda la identidad con una sesión con cookie, que se revoca borrando una fila, o con un token portador, que se valida sin consultar a nadie y por eso dura poco. Un JWT es cabecera, carga y firma, codificado y no cifrado, y validarlo es mucho más que la firma: el algoritmo de una lista fija, `exp`, `iss` y `aud`, con las claves rotando por `kid` en un JWKS. OAuth 2.0 con PKCE le da a cada aplicación su llave de valet sin que vea la contraseña, y OpenID Connect agrega quién es el usuario. La regla de los lineamientos de referencia es corta: un solo proveedor emite, los servicios validan. Y la autorización vive cerca de los datos: RBAC dice qué puede hacer un rol, ABAC decide con el dueño, el estado y el monto. En el capítulo siguiente empieza la parte de APIs, con lo que había antes de REST.

## Pruébate

### Pruébate

- **Renata manda un token válido y pide el pedido 59530, de Martina. ¿Qué código responde el servicio de este capítulo y por qué no es 401?**
  Respuesta: `403`, con `sin-permiso`. No es `401` porque la autenticación funcionó: el servicio sabe que es la clienta 1042. Lo que falla es la autorización: el pedido es de otra clienta. (El capítulo 18 explica por qué muchas APIs prefieren responder `404` en ese caso.)
- **¿Por qué un JWT nunca debe llevar datos secretos en la carga?**
  Respuesta: Porque la cabecera y la carga solo están codificadas en Base64URL, no cifradas: cualquiera que tenga el token puede leerlas sin ninguna clave. La firma impide cambiarlas, no leerlas.
- **¿Por qué el validador decide el algoritmo y no lee el que trae la cabecera del token?**
  Respuesta: Porque si confiara en la cabecera, un atacante podría mandar `"alg": "none"` (sin firma) o cambiar un algoritmo asimétrico por HS256 usando la clave pública como secreto. El servidor acepta solo los algoritmos de su lista fija.
- **¿Qué problema resuelve PKCE que el código de autorización solo no resolvía?**
  Respuesta: El robo del código en un cliente público (SPA o app móvil), que no puede guardar un `client_secret`: el código viaja por la URL del navegador y otro puede interceptarlo. Con PKCE, canjearlo exige el `code_verifier`, que nunca salió de la aplicación.
- **¿Para quién es el `id_token` y para quién el `access_token`?**
  Respuesta: El `id_token` (OpenID Connect) es para la aplicación: le dice quién es el usuario y su `aud` es el `client_id`. El `access_token` es para la API: su `aud` es la API (`api-pedidos`) y la aplicación no debería abrirlo.
- **¿Por qué, con varios servicios, se firma con RS256 o ES256 y no con HS256?**
  Respuesta: Porque con HS256 el mismo secreto sirve para validar y para emitir: cualquier servicio que valida podría fabricar tokens. Con una firma asimétrica, solo el proveedor tiene la clave privada y los servicios validan con la pública.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la autenticación mutua con TLS (mTLS) y cómo la usan los servicios para identificarse entre sí sin tokens de usuario?
   Pista: busca «mutual TLS service to service» y «[RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)».
2. ¿Qué son los tokens con prueba de posesión (DPoP) y qué problema de los tokens portadores resuelven?
   Pista: busca «[RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) DPoP».
3. ¿Qué son las passkeys, qué tienen que ver con WebAuthn y FIDO2, y por qué no se pueden robar con una página falsa como una contraseña?
   Pista: busca «passkeys WebAuthn phishing resistant».
4. ¿En qué se diferencian las firmas ES256 y EdDSA de RS256, y por qué sus claves y firmas son mucho más cortas?
   Pista: busca «JWT ES256 vs RS256 key size».
5. ¿Qué es SAML 2.0 y por qué todavía lo usan muchas empresas para el inicio de sesión único de sus empleados?
   Pista: busca «SAML vs OIDC single sign-on».

## Para saber más

### Para saber más

- [RFC 7519: JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519) · la especificación de los JWT, con los reclamos registrados iss, sub, aud, exp, nbf, iat y jti, en inglés
- [RFC 7636: Proof Key for Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636) · PKCE, con el ataque de intercepción del código que lo motivó y los vectores de prueba del apéndice B, en inglés
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://datatracker.ietf.org/doc/html/rfc9700) · las buenas prácticas de 2025: PKCE para todos, sin flujo implícito ni contraseñas, en inglés
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) · la especificación de OIDC, con el id_token, el nonce y el punto userinfo, en inglés
- [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · la guía de OWASP para implementar la autorización: negar por omisión, validar en cada petición y preferir ABAC o ReBAC a RBAC puro, en inglés
- [NIST SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) · la guía del NIST que define ABAC y lo compara con RBAC, en inglés
