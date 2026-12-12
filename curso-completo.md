# Backend y APIs

> Todo lo que corre del lado del servidor y cómo se hablan los sistemas: HTTP, concurrencia, arquitecturas, frameworks, datos, APIs REST con algunos lineamientos de referencia, mensajería, integración y resiliencia, con un servicio de pedidos y pagos que crece capítulo a capítulo.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/backend/

---

# Tabla de contenido

*Los 25 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/temario.html.

## Parte 1 · El servidor

Qué es un servidor, cómo habla HTTP y cómo atiende a muchos clientes a la vez.

### 01. Qué hace un servidor

Un proceso que escucha en un puerto, recibe una petición y devuelve una respuesta.

- Cliente y servidor: quién pregunta y quién contesta
- Proceso, puerto y *socket*: escuchar, aceptar y responder
- De los bytes a la petición: leer la línea de inicio, las cabeceras y el cuerpo
- Enrutar: qué código atiende cada ruta y método
- El servicio de pedidos, versión cero: `GET /pedidos` en 20 líneas
- Lo que falta para producción: errores, registros, configuración y apagado ordenado

**Laboratorios**

- Un servidor de 20 líneas que contesta: cambia la ruta o el método y mira la respuesta cruda
- Dos clientes a la vez contra un servidor que atiende de uno en uno

**Lo que te llevas:** Petición, enrutamiento, manejador y respuesta: el esqueleto de todo framework.

### 02. HTTP a fondo

Métodos, cabeceras, códigos, caché, cookies y lo que cambia con HTTP/2 y HTTP/3.

- Anatomía de un mensaje HTTP
- Métodos y sus propiedades: seguros e idempotentes
- Cabeceras que importan: `Content-Type`, `Accept`, `Authorization`, `Location`
- Las familias de códigos de estado: 2xx, 3xx, 4xx y 5xx
- Caché: `Cache-Control`, `ETag` y peticiones condicionales
- Cookies: atributos `Secure`, `HttpOnly` y `SameSite`
- HTTP/1.1, HTTP/2 y HTTP/3: conexiones, multiplexado y QUIC (las redes por debajo están en el curso del telco)

**Laboratorios**

- Inspector de una petición real: cabeceras, cuerpo y tiempos, campo por campo
- Caché en acción: repite la consulta de un pedido con `ETag` y mira llegar el 304
- Cascada de descargas de una página en HTTP/1.1 y en HTTP/2

**Lo que te llevas:** Usar la semántica de HTTP en lugar de inventar una propia.

### 03. Modelos de ejecución y de concurrencia

Procesos, hilos, event loop, async, goroutines, actores y serverless: cómo se atiende a mil clientes.

- Concurrencia y paralelismo: no son lo mismo
- Un proceso por petición: CGI y prefork
- Un hilo por petición: servlets, pools de hilos e hilos virtuales de Java
- El event loop: Node y el costo de bloquearlo (el event loop por dentro está en JavaScript)
- `async` y `await` en Python, C# y Rust
- Goroutines y canales en Go
- Actores: Erlang, Elixir y Akka
- Serverless: una función por evento y el arranque en frío

**Laboratorios**

- Simulador de carga: sube los usuarios y compara la latencia y la memoria de cada modelo
- Una tarea lenta que bloquea el event loop, y la misma tarea fuera del hilo principal

**Lo que te llevas:** Elegir el modelo de concurrencia según la carga: muchas esperas cortas o mucho cálculo.

## Parte 2 · Arquitecturas

Cómo se organiza el código de un servicio y cómo se reparte un sistema entre varios servicios.

### 04. Arquitecturas monolíticas

El monolito en capas y con MVC, cliente-servidor de 2 y 3 capas, y el monolito modular.

- El monolito: una aplicación, un despliegue y una base de datos
- Capas (*n-tier*): presentación, negocio y datos
- MVC en el servidor
- Cliente-servidor de 2 y de 3 capas
- El monolito modular: módulos con fronteras claras dentro de un solo despliegue
- Cuándo un monolito es la mejor opción (cómo documentar la decisión con un ADR está en Ingeniería de software)

**Laboratorios**

- El servicio de pedidos organizado de cada manera, con su mapa de dependencias
- Rompe una frontera del monolito modular y mira la flecha prohibida

**Lo que te llevas:** Capas y módulos con dependencias que apuntan en un solo sentido.

### 05. Arquitecturas centradas en el dominio

Arquitectura limpia, hexagonal, Vertical Slice y DDD: el negocio en el centro.

- El problema: el negocio enterrado entre el framework y la base de datos
- Arquitectura limpia y la regla de dependencia
- Hexagonal: puertos y adaptadores
- Vertical Slice (VSA): organizar por funcionalidad y no por capa
- DDD estratégico: lenguaje ubicuo y contextos delimitados
- DDD táctico: entidades, objetos de valor, agregados y repositorios
- Cuándo conviene cada una, según los lineamientos de referencia: VSA para servicios nuevos, hexagonal para núcleos transaccionales complejos y limpia básica para proyectos medianos

**Laboratorios**

- Agregar «cancelar pedido» en las tres arquitecturas y contar los archivos que toca
- Cambia el adaptador de la base de datos sin tocar el dominio

**Lo que te llevas:** El dominio no depende de nada; todo lo demás depende del dominio.

### 06. Arquitecturas distribuidas

SOA y ESB, microservicios, eventos, CQRS, event sourcing y serverless, con sus costos.

- Por qué distribuir: equipos, escala y despliegues independientes
- SOA y el bus de servicios empresarial (ESB)
- Microservicios: un servicio por capacidad de negocio y una base de datos por servicio
- Arquitectura orientada a eventos
- CQRS: separar lecturas y escrituras
- Event sourcing: guardar los hechos y no solo el estado
- Serverless (FaaS) como arquitectura
- Las falacias de la computación distribuida y el monolito distribuido

**Laboratorios**

- El mapa del sistema de pedidos en microservicios: apaga uno y mira qué se cae
- Reconstruye el saldo de un pedido reproduciendo sus eventos

**Lo que te llevas:** Distribuir solo cuando el costo de la red y la consistencia eventual valen la pena.

### 07. Patrones del backend

Repositorio, Unit of Work, servicio de dominio, CQRS, inyección de dependencias y Result en el servidor.

- Repositorio: la colección que esconde la base de datos
- Unit of Work: confirmar todo o nada
- Servicio de dominio y servicio de aplicación
- CQRS dentro de un servicio: comandos, consultas y manejadores
- Inyección de dependencias en el servidor (SOLID y los patrones GoF están en Ingeniería de software)
- El patrón Result en los casos de uso y su traducción a códigos HTTP
- Middleware y cadenas de filtros

**Laboratorios**

- Un caso de uso «crear pedido» con y sin Unit of Work: falla a la mitad y mira qué queda guardado
- Una tubería de middlewares: activa y desactiva cada uno y sigue la petición

**Lo que te llevas:** Repositorio, Unit of Work, CQRS y middleware.

## Parte 3 · Lenguajes, frameworks y datos

Los ecosistemas del servidor, la persistencia, las cachés y quién puede hacer qué.

### 08. Lenguajes y frameworks del servidor

Un tour por ecosistema con el mismo endpoint en cada uno, y lo justo del lenguaje para leerlo.

- Java en la JVM: Spring Boot y Quarkus
- Kotlin: Ktor
- C# en el CLR: ASP.NET Core
- JavaScript y TypeScript: Express, Fastify, NestJS y Hono
- Python: Django, Flask y FastAPI
- PHP: Laravel y Symfony; Ruby: Rails
- Go (net/http, Gin, Echo), Rust (Axum) y Elixir (Phoenix)
- Cómo elegir: equipo, ecosistema, rendimiento y lo que ya opera la empresa

**Laboratorios**

- Comparador: `GET /pedidos/{id}` en cada framework, con líneas de código y rendimiento
- Las mismas piezas con otro nombre: controlador, ruta, middleware e inyección en cada framework

**Lo que te llevas:** Los frameworks cambian; el esqueleto (ruta, manejador, middleware, inyección) se repite.

### 09. Persistencia: SQL, ORM y migraciones

SQL a mano o un ORM, migraciones, transacciones desde el código y *connection pooling*.

- SQL a mano, *query builders* y ORM
- *Active Record* frente a *Data Mapper*
- Migraciones versionadas
- Transacciones desde el código y niveles de aislamiento (la teoría está en Bases de datos)
- El problema N+1 y la carga anticipada
- *Connection pooling*: cuántas conexiones y por qué
- Cuándo un almacén NoSQL encaja en un servicio (el modelado NoSQL está en Bases de datos)

**Laboratorios**

- El problema N+1 en vivo: lista 50 pedidos con sus líneas y cuenta las consultas
- Un pool de conexiones bajo carga: cambia su tamaño y mira las esperas

**Lo que te llevas:** Controlar las consultas que genera el ORM en lugar de confiar a ciegas.

### 10. Cachés y trabajos en segundo plano

Redis, estrategias de caché, colas de tareas y tareas programadas.

- Dónde cachear: en el cliente, en un CDN, en el proceso y en Redis
- *Cache-aside*, *write-through* y *write-behind*
- Invalidar: TTL, eventos y el problema de la estampida
- Colas de tareas: Sidekiq, Celery, BullMQ y sus equivalentes
- Tareas programadas y el cuidado con varias réplicas
- Responder rápido y trabajar después: el correo de confirmación del pedido

**Laboratorios**

- El tiempo de respuesta del catálogo con caché y sin caché, y la tasa de aciertos
- Una estampida: vence la clave más popular y mira la base de datos

**Lo que te llevas:** Cache-aside y trabajo diferido a una cola.

### 11. Autenticación y autorización

Sesiones, JWT, OAuth 2.0 y OIDC, RBAC y ABAC, y la autenticación centralizada.

- Autenticar y autorizar: quién eres y qué puedes hacer
- Sesiones con cookie frente a tokens
- JWT por dentro: cabecera, carga y firma; expiración, rotación de claves y revocación
- OAuth 2.0: los flujos que se usan hoy, con PKCE para apps móviles y SPA
- OpenID Connect y el proveedor de identidad
- Autenticación centralizada: los servicios validan, no emiten (los lineamientos de referencia)
- RBAC y ABAC: roles y atributos
- Las contraseñas y el cifrado están en Protección de datos

**Laboratorios**

- Decodificar y validar un JWT: cambia un carácter de la carga y mira fallar la firma
- El flujo de OAuth con PKCE paso a paso, con cada redirección a la vista
- Un editor de políticas: el mismo usuario con RBAC y con ABAC frente a un pedido ajeno

**Lo que te llevas:** Autenticación centralizada y autorización cerca del recurso.

## Parte 4 · APIs

Cómo se integraban los sistemas antes, REST de verdad y los lineamientos de referencia que usa el resto de la biblioteca.

### 12. Qué es una API y cómo se integraban los sistemas antes

Archivos, bases de datos compartidas, RPC, CORBA y SOAP: qué problema dejó cada uno.

- Qué es una API: un contrato entre dos programas
- Transferencia de archivos y lotes nocturnos
- La base de datos compartida y su acoplamiento
- RPC, CORBA y DCOM: llamar a otra máquina como si fuera local
- SOAP y WSDL: contratos en XML
- Por qué la web ganó como forma de integrar

**Laboratorios**

- La misma consulta de un pedido en SOAP y en REST, lado a lado

**Lo que te llevas:** Integrar por contrato y no por base de datos compartida.

### 13. REST de verdad

Recursos, representaciones, verbos, sin estado, HATEOAS y el modelo de madurez de Richardson.

- La tesis de Roy Fielding (2000) y las restricciones de REST
- Recursos y representaciones
- Verbos sobre recursos en lugar de acciones en la URL
- Sin estado y cacheable
- HATEOAS: los enlaces como motor del estado
- El modelo de madurez de Richardson, nivel por nivel
- Cuando una acción no encaja en CRUD: subrecursos y recursos de operación

**Laboratorios**

- Subir la API de pedidos del nivel 0 al nivel 3, paso a paso
- Diseña las rutas de «pagar un pedido» y compáralas con las opciones habituales

**Lo que te llevas:** Modelar recursos, no procedimientos.

### 14. Algunos lineamientos de referencia

Nombres, versión en la ruta, códigos semánticos, el sobre de respuesta y la paginación.

- Recursos en plural y `kebab-case`; JSON en `camelCase`
- La versión en la ruta: `/api/v1`
- Códigos de estado semánticos: cuál usar en cada caso
- El sobre de respuesta: `data` para el éxito, sin campos redundantes como `success`
- Errores con código, mensaje, detalles y `traceId`
- Paginación, filtros y orden
- Fechas, dinero e identificadores en JSON

**Laboratorios**

- Revisor de APIs: pega una respuesta JSON y el lab marca lo que no cumple
- Elige el código de estado: diez situaciones del servicio de pedidos
- Paginación por desplazamiento y por cursor sobre una lista que cambia mientras la recorres

**Lo que te llevas:** Una API predecible: el mismo sobre, los mismos códigos y los mismos nombres en todos los servicios.

### 15. Contrato primero con OpenAPI

Escribir el contrato antes del código, generar documentación, clientes y servidores, y probar contra él.

- Contrato primero frente a código primero
- OpenAPI por dentro: rutas, operaciones, esquemas y componentes
- Reutilizar el sobre y los errores con `$ref`
- Documentación navegable
- Generar clientes y servidores (los tipos generados en TypeScript están en ese curso)
- Validar peticiones y respuestas contra el contrato
- Pruebas de contrato y cambios que rompen

**Laboratorios**

- Editor de OpenAPI con vista previa: escribe el contrato de pedidos y mira la documentación
- Detector de cambios que rompen: modifica el contrato y mira qué clientes se caen

**Lo que te llevas:** El contrato como única fuente de verdad entre equipos.

### 16. Idempotencia y reintentos

La clave de idempotencia enviada por el cliente, qué guarda el servidor y cómo reintentar sin cobrar dos veces.

- El problema: la respuesta se perdió, ¿se cobró o no?
- Métodos idempotentes por naturaleza y `POST`, que no lo es
- La clave de idempotencia: la genera el cliente y viaja en una cabecera
- Qué guarda el servidor: la clave, una huella de la petición y la respuesta
- Peticiones simultáneas con la misma clave
- Cuánto tiempo guardar las claves
- Reintentos seguros desde el cliente

**Laboratorios**

- Simulador: un pago reenviado con clave y sin clave, con la red que pierde respuestas a voluntad
- La misma clave con un cuerpo distinto: qué responde el servidor

**Lo que te llevas:** Idempotencia con clave del cliente: reintentar siempre es seguro.

### 17. Operaciones asíncronas, SSE y webhooks

`202 Accepted` con `Location`, avisos con SSE y webhooks firmados con HMAC y reintentos exponenciales.

- Cuando la respuesta tarda: `202 Accepted` con `Location`
- El recurso de estado y la consulta periódica
- SSE para avisar el final al cliente
- Webhooks: el servidor llama al sistema del cliente
- Firmar con HMAC-SHA256 y verificar: secreto, marca de tiempo y repetición
- Reintentos exponenciales y entrega al menos una vez
- El lado del receptor: responder rápido y procesar sin duplicar

**Laboratorios**

- Una conciliación de pagos larga seguida en vivo: `202`, consulta de estado y aviso por SSE
- Firmar y verificar un webhook: altera un byte del cuerpo o la marca de tiempo y mira el rechazo
- Un receptor que falla: mira la cola de reintentos y la espera que crece

**Lo que te llevas:** Trabajo largo como recurso con estado, y avisos firmados que se reintentan.

### 18. Seguridad de APIs

Lo propio de las APIs: autorización por recurso, límites de uso y claves, con el OWASP API Top 10 como guía.

- El OWASP API Top 10 (los ataques web, como la inyección, están en Seguridad informática, cap. 7 «Ataques web: inyección, XSS, CSRF y SSRF desde el lado del atacante»)
- Autorización rota a nivel de objeto (BOLA) y a nivel de función
- Asignación masiva y exposición excesiva de datos
- Limitación de tasa y de recursos
- Claves de API: emitirlas, guardarlas con *hash*, rotarlas y revocarlas (los ataques a credenciales y sesiones están en Seguridad informática, cap. 8 «Atacar la autenticación y las sesiones»)
- Validar la entrada en el borde
- CORS configurado desde el servidor
- Inventario de APIs: las versiones viejas que nadie apagó

**Laboratorios**

- Explotar y corregir una API con autorización rota a nivel de objeto: lee el pedido de otro cliente
- Un limitador de tasa con cubeta de fichas: ajusta la capacidad y mira los 429

**Lo que te llevas:** Verificar la autorización en cada objeto, no solo en cada ruta.

### 19. Otras formas de API: GraphQL, gRPC y WebSockets

Cuándo conviene cada una frente a REST.

- GraphQL: el cliente pide la forma de los datos
- Esquema, resolvers y el problema N+1 de GraphQL
- gRPC: contratos con Protocol Buffers y HTTP/2
- *Streaming* en gRPC
- WebSockets: un canal en ambos sentidos
- SSE, WebSockets o consultas periódicas
- Cómo elegir: REST hacia afuera, gRPC entre servicios, GraphQL para pantallas variadas

**Laboratorios**

- La misma consulta de un pedido con su cliente y sus líneas en REST, GraphQL y gRPC: viajes, bytes y campos
- Un chat de soporte con WebSockets frente a consultas periódicas

**Lo que te llevas:** Elegir la forma de API según quién la consume y cómo.

## Parte 5 · Integración y operación

Cuando el servicio de pedidos deja de estar solo: mensajes, sagas, fallos, puertas de entrada y pruebas.

### 20. Mensajería: colas y publicar/suscribir

RabbitMQ y Kafka entre servicios, garantías de entrega y orden.

- Por qué un mensaje y no una llamada: desacoplar en el tiempo
- Colas punto a punto y publicar/suscribir
- RabbitMQ: intercambios, colas y enlaces
- Kafka entre servicios: tópicos, particiones y grupos de consumidores (Kafka como plataforma de datos está en Ingeniería de datos)
- Confirmaciones, reintentos y la cola de mensajes muertos
- Al menos una vez, a lo sumo una vez y exactamente una vez
- El orden de los mensajes y la clave de partición
- Esquemas de mensajes y su evolución

**Laboratorios**

- Mensajes que fluyen entre productores y consumidores: agrega consumidores, apaga uno y mira la cola
- Un consumidor que falla: el mensaje vuelve, se reintenta y termina en la cola de muertos

**Lo que te llevas:** Comunicación asíncrona con entrega al menos una vez y consumidores idempotentes.

### 21. Patrones de integración empresarial

Canal, enrutador, traductor, agregador, saga, outbox transaccional y receptor idempotente.

- El catálogo EIP: un lenguaje para dibujar integraciones
- Canal, enrutador basado en contenido, traductor y agregador
- Transacciones que cruzan servicios: por qué no hay un `COMMIT` global
- Saga orquestada y saga coreografiada
- Compensaciones: deshacer con otra acción
- Outbox transaccional: guardar y publicar sin perder mensajes
- Receptor idempotente

**Laboratorios**

- Una saga de pedido (reservar inventario, cobrar, enviar) con compensaciones cuando un paso falla
- Guardar y publicar sin outbox y con outbox: corta el proceso entre los dos pasos

**Lo que te llevas:** Saga, outbox transaccional y receptor idempotente.

### 22. Resiliencia y escala

Timeouts, reintentos con espera exponencial y *jitter*, circuit breaker, bulkhead, escalado y balanceo.

- Todo falla: dependencias lentas y fallos en cascada
- Timeouts: el primer mecanismo de defensa
- Reintentos con espera exponencial y variación aleatoria (*jitter*)
- Circuit breaker: cerrado, abierto y medio abierto
- Bulkhead: compartimentos que aíslan el daño
- Degradar con elegancia: respuestas por defecto y funciones apagadas
- Escalado horizontal, balanceo de carga y servicios sin estado
- Limitación de tasa como protección propia

**Laboratorios**

- El circuit breaker que se abre y se cierra mientras la pasarela de pagos falla y se recupera
- Reintentos sincronizados frente a reintentos con *jitter*: mira la ola de peticiones
- Un fallo en cascada con y sin bulkhead

**Lo que te llevas:** Timeout, reintento con *jitter*, circuit breaker y bulkhead.

### 23. API Gateway, BFF, service mesh y la evolución de las APIs

La puerta de entrada, una API por tipo de cliente, la malla de servicios y cómo versionar y retirar APIs.

- API Gateway: enrutar, autenticar, limitar y observar en un solo lugar
- Backend for Frontend (BFF): una API para la web y otra para el móvil
- Service mesh: el tráfico entre servicios con *sidecars*
- Cambios compatibles y cambios que rompen
- Versionar: cuándo crear `/api/v2`
- Retirar una API: avisos, cabeceras de obsolescencia y fecha de apagado
- Strangler fig: reemplazar un sistema viejo por partes

**Laboratorios**

- Configura un API Gateway: rutas, autenticación y límites, y mira el recorrido de cada petición
- Strangler fig: mueve rutas del sistema viejo al nuevo una a una y mira el tráfico

**Lo que te llevas:** API Gateway, BFF y strangler fig.

### 24. Pruebas del backend

Unitarias por slice, de integración con contenedores y de contrato.

- Qué se prueba en un servicio (la pirámide, TDD y los dobles de prueba están en Ingeniería de software)
- Unitarias por slice: el caso de uso sin framework
- De integración con contenedores: una base de datos real en cada prueba
- Probar la API: peticiones, códigos y sobre de respuesta
- Pruebas de contrato dirigidas por el consumidor
- Probar la mensajería, la idempotencia y los reintentos
- Pruebas de carga y su lectura (la observabilidad en producción está en DevOps)

**Laboratorios**

- Una suite del servicio de pedidos: rompe el código y mira qué capa de pruebas lo atrapa
- Una prueba de contrato: el proveedor cambia un campo y el consumidor avisa

**Lo que te llevas:** Probar cada slice de punta a punta con dependencias reales en contenedores.

### 25. Prompts para generar un backend de producción

Qué pedirle a un asistente de IA para que el servicio que genera tenga contrato, validación, seguridad, pruebas y observabilidad, y no sea una demo.

- La distancia entre una demo y un servicio en producción: lo que el asistente omite si no se pide
- El archivo de instrucciones del servicio: arquitectura por funcionalidad, convenciones, comandos y reglas que no se negocian (el método general está en Ingeniería de software)
- Prompt para el esqueleto: estructura por funcionalidad, configuración por entorno, salud del servicio y registros estructurados
- Prompt para un endpoint completo: contrato OpenAPI primero, validación, errores con *Problem Details*, idempotencia y pruebas
- Prompt para la persistencia: migraciones, transacciones e índices
- Prompt para la seguridad: autenticación, autorización por recurso, límites de uso y secretos fuera del código
- Prompt para resiliencia y operación: tiempos de espera, reintentos, *circuit breaker*, métricas y trazas
- Revisar lo generado: la lista de criterios de producción y las pruebas que deben pasar

**Laboratorios**

- Demo o producción: el endpoint «crear pedido» generado con un prompt corto y con uno completo, y la lista de criterios que cumple cada uno
- Arma el prompt por piezas: activa cada criterio (validación, idempotencia, trazas, límites) y mira el código y las pruebas que se agregan

**Prácticas**

- Pide a un asistente el endpoint «cancelar pedido» con el prompt del capítulo y corre las pruebas de contrato y de integración. Qué observar: qué criterios cumplió solo y cuáles tuviste que volver a pedir

**Lo que te llevas:** Los criterios de producción se piden por escrito y se comprueban con pruebas; el asistente no los supone.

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

---

# HTTP a fondo

*HTTP no es solo el sobre que lleva el JSON de un lado a otro: trae un vocabulario completo, y cada palabra tiene un significado que los navegadores, los proxies y las bibliotecas respetan. Este capítulo recorre ese vocabulario con el servicio de pedidos de Tienda Ejemplo: qué promete cada método, qué cabeceras importan, qué dice cada familia de códigos de estado, cómo se evita mandar dos veces el mismo pedido con ETag y 304, qué protege cada atributo de una cookie, y qué cambió de HTTP/1.1 a HTTP/2 y HTTP/3. La idea que lo une todo: usar la semántica de HTTP en lugar de inventar una propia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/02-http-a-fondo.html.

## Anatomía de un mensaje HTTP

En el capítulo 1, Diego Paz escribió la versión cero del servicio de pedidos de Tienda Ejemplo y vio la petición cruda: una línea de inicio, unas cabeceras, una línea vacía y un cuerpo. Con eso alcanza para que el servidor conteste. Pero un servicio que otros sistemas usan necesita más que contestar: necesita que la web sepa si puede guardar la respuesta, que la app sepa si puede repetir una petición que se cortó, que el servicio de envíos sepa si un error es suyo o del servidor. Todo eso ya está resuelto en HTTP, y la regla de este capítulo es aprovecharlo.

> **Imagínalo así.** Piensa en el correo postal. Una carta no es solo el papel de adentro: el sobre tiene la dirección del destinatario, la del remitente, el franqueo, a veces un sello de «certificado» o «frágil». El cartero nunca abre la carta, pero lee el sobre y actúa según lo que dice: si es certificado, pide firma; si es frágil, no la tira al montón. Las cabeceras de HTTP son el sobre. Los proxies, las cachés y los navegadores que están en el camino no leen el JSON, pero leen las cabeceras y actúan según ellas. Si el servidor escribe mal el sobre, el cartero hace lo incorrecto aunque la carta esté perfecta.

Todo empieza con una **URL** (*Uniform Resource Locator*, localizador uniforme de recursos). En la URL del pedido de Renata en producción, `https://www.tienda.ejemplo.com/api/v1/pedidos/59521?campos=total`, cada parte va a un lugar distinto del mensaje. El **esquema** (*scheme*) `https` dice el protocolo y que la conexión va cifrada. El **host** `www.tienda.ejemplo.com` dice a qué máquina conectarse (después de preguntarle al DNS su dirección) y viaja también dentro del mensaje, en la cabecera `Host`, para que un mismo servidor pueda atender varios sitios. El puerto no se escribe porque `https` usa el 443 por defecto. La **ruta** (*path*) `/api/v1/pedidos/59521` y la **cadena de consulta** (*query string*) `?campos=total` van juntas en la línea de inicio.

*Diagrama: **De la URL al mensaje.** Arriba, la URL de producción del pedido 59521, partida en cuatro tramos de color: esquema, host, ruta y consulta. Flechas bajan desde cada tramo hasta dónde termina. El esquema y el host van a la conexión (una caja gris: DNS, TCP al puerto 443 y TLS), que se arma antes de mandar un solo byte de HTTP. La ruta y la consulta van a la línea de inicio, `GET /api/v1/pedidos/59521?campos=total HTTP/1.1`. El host aparece otra vez, en la cabecera `Host`. Debajo del mensaje, las cuatro partes ya conocidas del capítulo 1, con las cabeceras agrupadas por tipo: las de la petición (`Accept`, `Authorization`), las del cuerpo (`Content-Type`, `Content-Length`) y las de la respuesta (`ETag`, `Cache-Control`, `Location`).* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-1))

Las cabeceras se agrupan en las de la **petición**, las del **contenido** (en los dos sentidos) y las de la **respuesta**, como muestra la figura. Desde junio de 2022, la semántica de HTTP, lo que significan los métodos, las cabeceras y los códigos, está en un documento propio, el [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), separada de la forma en que cada versión pone los bytes en el cable ([RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) para HTTP/1.1, [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) para HTTP/2 y [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) para HTTP/3). Es una separación útil para pensar: todo lo que este capítulo dice sobre métodos, cabeceras y códigos vale igual para las tres versiones.

En la carpeta del capítulo, el servidor de la versión cero crece: `cap02_http_a_fondo/servidor.py` toma los datos y el total en `Decimal` del capítulo 1 y agrega todo lo que este capítulo explica. Lo primero se ve en una sola línea: `protocol_version = "HTTP/1.1"`. La versión cero contestaba `HTTP/1.0` y cerraba la conexión después de cada respuesta; con HTTP/1.1 la conexión queda abierta para la siguiente petición (la **conexión persistente**, *persistent connection* o *keep-alive*), y a cambio el servidor tiene que decir siempre el largo exacto del cuerpo. Si no, el cliente no sabría dónde termina una respuesta y empieza la siguiente.

> **Laboratorio interactivo: Inspector de una petición real: cabeceras, cuerpo y tiempos, campo por campo**
>
> Toca cada línea de la petición y de la respuesta del pedido 59521 para ver qué significa y quién la usa. Abajo, compara los tiempos de la misma consulta en tu propia máquina (medidos con `curl`) y contra una tienda en otro país (simulados): cuánto se va en el DNS, en conectar, en el cifrado, en esperar al servidor y en descargar.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-1

### Práctica (en la terminal): Mira el mensaje completo y sus tiempos con `curl`

Vas a levantar el servidor del capítulo y mirar con `curl` cada línea que va y que vuelve, y después cuánto tarda cada fase. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la descarga y la instalación están en la primera práctica del capítulo 1). En la primera terminal, desde la carpeta `pedidos-ejemplo`:

```
python -m cap02_http_a_fondo.servidor
```

En la segunda terminal:

```
# Windows (PowerShell)
curl.exe -v http://127.0.0.1:8000/pedidos/59521
curl.exe -s -o NUL -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://127.0.0.1:8000/pedidos/59521
curl.exe -s -o NUL -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://localhost:8000/pedidos/59521

# macOS y Linux
curl -v http://127.0.0.1:8000/pedidos/59521
curl -s -o /dev/null -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://127.0.0.1:8000/pedidos/59521
curl -s -o /dev/null -w "conectar %{time_connect} s, primer byte %{time_starttransfer} s, total %{time_total} s\n" http://localhost:8000/pedidos/59521
```

1. En la salida de `-v`, las líneas con `>` son las que manda `curl` y las que tienen `<` las que vuelven. Encuentra la línea de inicio, la línea de estado y las cabeceras `ETag` y `Cache-Control`.
2. Compara los tiempos de `127.0.0.1` y de `localhost`.

**Qué observar:** la respuesta dice `HTTP/1.1 200 OK`, `Content-Length: 323`, `ETag: "f84e849dd0c1af30"` y `Cache-Control: private, no-cache`, y al final `curl` avisa que deja la conexión abierta (*left intact*): es la conexión persistente. Con `127.0.0.1`, en la máquina del autor, todo tarda alrededor de 1 milisegundo. Con `localhost` en Windows, conectar puede tardar unos 200 ms: `curl` prueba primero la dirección IPv6 `::1`, donde el servidor no escucha (solo abrió `127.0.0.1`), espera el rechazo y recién entonces prueba IPv4. En macOS y Linux esa espera no suele aparecer. Detén el servidor con Ctrl+C.

## Métodos y sus propiedades: seguros e idempotentes

El método es el verbo de la petición, y HTTP no solo le da un nombre: le da propiedades que todos los que están en el camino conocen y aprovechan. Dos importan más que el resto.

Un método es **seguro** (*safe*) si no le pide al servidor cambiar nada. `GET` y `HEAD` lo son: leer un pedido no lo modifica. Por eso un navegador puede precargar un enlace, un buscador puede recorrer un sitio y una caché puede repetir una consulta sin preguntar a nadie. Un método es **idempotente** (*idempotent*) si hacerlo dos veces deja el servidor igual que hacerlo una. `PUT` (reemplazar un recurso completo) y `DELETE` (borrarlo) lo son: borrar el mismo pedido dos veces deja el pedido igual de borrado. `POST` no lo es: crear un pedido dos veces crea dos pedidos.

> **Imagínalo así.** Es la diferencia entre el botón del ascensor y la máquina de café. Apretar diez veces el botón del piso 5 deja el ascensor yendo al piso 5, igual que apretarlo una vez: es idempotente. Apretar diez veces el botón de la máquina de café te da diez cafés: no lo es. Y mirar por la ventanilla cuántos cafés quedan no cambia nada: eso es seguro.

*Diagrama: **Los métodos y sus propiedades.** Una tabla de ocho filas (`GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`, `DELETE`, `POST` y `PATCH`) y cuatro columnas: seguro, idempotente, cacheable y un ejemplo en el servicio de pedidos. Las celdas con «sí» van en verde y las que dicen «no», en naranja. Una llave agrupa las cuatro primeras filas: los seguros, que también son idempotentes. Otra agrupa `PUT` y `DELETE`: idempotentes sin ser seguros, que se pueden reintentar. Abajo, `POST` y `PATCH`, sin ninguna de las dos propiedades, con una nota: si la respuesta a un `POST /pedidos/{pedidoId}/pagos` se pierde, reintentar a ciegas puede cobrar dos veces; el capítulo 16 lo resuelve con la cabecera `Idempotency-Key`.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-2))

La nota de la figura es la razón práctica de todo esto. Las redes pierden respuestas. Cuando la app de Renata manda una petición y no recibe nada, no sabe si la petición se perdió de ida (el servidor nunca la vio) o de vuelta (el servidor la hizo y la respuesta se perdió). Si la petición era idempotente, la solución es simple: repetirla, porque repetirla no hace daño. Por eso las bibliotecas de clientes HTTP y muchos proxies reintentan solos los `GET`, `PUT` y `DELETE`, y nunca los `POST`. El pago de un pedido es un `POST`, y es exactamente el caso donde un reintento ciego cobra dos veces; el capítulo 16 lo hace idempotente con una clave que manda el cliente.

Que un método sea seguro o idempotente es una **promesa del servidor**, no algo que HTTP verifique. Nada impide escribir un `GET /pedidos/59521/cancelar` que cancele el pedido, y es un error clásico: el día que un navegador precarga ese enlace, o un rastreador recorre el sitio, los pedidos se cancelan solos. El [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo dice así: el servidor puede hacer otras cosas al atender un `GET` (escribir en el registro, contar visitas), pero el cliente no pidió esos efectos y no es responsable de ellos. Quien diseña la API es responsable de que cada ruta respete el significado de su método.

Dos pares de métodos se confunden seguido. `PUT` y `PATCH`: `PUT` reemplaza el recurso completo con lo que se envía (si falta un campo, ese campo queda vacío), mientras que `PATCH`, agregado en 2010 por el [RFC 5789](https://www.rfc-editor.org/rfc/rfc5789), cambia solo una parte. `POST` y `PUT`: los dos pueden crear, pero con `PUT` el cliente elige la dirección del recurso (`PUT /pedidos/59600`) y con `POST` la elige el servidor (`POST /pedidos` devuelve el número nuevo). En el servicio de pedidos el número lo asigna el servidor, así que se crea con `POST`. El proyecto trae la tabla completa en `cap02_http_a_fondo/metodos.py`; `python -m cap02_http_a_fondo.metodos` la imprime.

## Cabeceras que importan: `Content-Type`, `Accept`, `Authorization`, `Location`

HTTP define decenas de cabeceras, y las APIs usan pocas a diario. Estas cuatro aparecen en casi todas las peticiones del curso.

**`Content-Type`** dice qué hay en el cuerpo, con un **tipo de medio** (*media type*, antes llamado tipo MIME): `application/json; charset=utf-8` es JSON en UTF-8, `text/html` es una página, `multipart/form-data` es un formulario con archivos. Va en la respuesta y también en la petición, cuando trae cuerpo. El servidor del capítulo exige que el pedido nuevo llegue como `application/json`; si llega otra cosa, responde `415 Unsupported Media Type` con el código `tipo-no-soportado`. No adivina: si el cliente se equivocó de formato, es mejor que se entere.

**`Accept`** es la otra mitad de esa conversación: el cliente dice qué formatos puede recibir, en orden de preferencia, con un peso `q` entre 0 y 1. `Accept: text/html, application/json;q=0.9` quiere decir «prefiero HTML, pero JSON también me sirve». A ese intercambio se le llama **negociación de contenido** (*content negotiation*). El servicio de pedidos solo sabe responder JSON, así que acepta `application/json`, `application/*` y `*/*`; ante un `Accept: text/html` responde `406 Not Acceptable`, con el código `formato-no-disponible`.

**`Authorization`** lleva las credenciales de quien pide. La forma más común en una API es `Authorization: Bearer <token>`: «el portador de este token tiene permiso». El servidor lo revisa antes de hacer nada, y si falta o no sirve responde `401 Unauthorized` con una cabecera `WWW-Authenticate` que dice cómo autenticarse. Qué es un token, cómo se emite, cómo se verifica y la diferencia entre autenticar y autorizar están en el capítulo 11. Aquí importa una regla: la cabecera `Authorization` nunca se guarda en una caché compartida, y quien la registra completa en un log está guardando una llave.

**`Location`** acompaña a la respuesta que crea un recurso: `201 Created` con `Location: /pedidos/60234` le dice al cliente dónde quedó lo que acaba de crear, sin que tenga que adivinar el número. También acompaña a las redirecciones de la familia 3xx, donde dice adónde ir. El `POST /pedidos` del servidor del capítulo lo hace así:

```
POST /pedidos HTTP/1.1
Content-Type: application/json

{"clienteId": 1042, "lineas": [{"productoId": 40, "cantidad": 1}, {"productoId": 61, "cantidad": 1}]}

HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Content-Length: 325
Location: /pedidos/60234

{"data": {"pedidoId": 60234, "clienteId": 1042, "creadoEn": "2026-12-02T20:20:08-05:00", "estado": "creado", ..., "total": {"monto": "90.80", "moneda": "USD"}}}
```

Es el pedido nuevo de Renata, el 60234: una cafetera modelo A y una olla modelo E, 90,80 dólares, en estado `creado`, con la fecha en ISO 8601 y su zona (`-05:00`). Un pedido que llega con datos malos recibe otra respuesta: `422 Unprocessable Content`, con el código `pedido-invalido` y una lista `detalles` que dice qué campo falló y por qué. Los nombres de las cabeceras van con mayúsculas por costumbre, pero no las distinguen. Y las cabeceras que una aplicación inventa ya no llevan el prefijo `X-` que se usó durante años: el [RFC 6648](https://www.rfc-editor.org/rfc/rfc6648), de 2012, recomendó dejarlo, aunque muchas siguen vivas por historia, como la `X-Trace-Id` del capítulo 1.

## Las familias de códigos de estado: 2xx, 3xx, 4xx y 5xx

El código de estado es lo primero que un programa mira de una respuesta, antes que el cuerpo. Son tres dígitos, y el primero dice la familia. La regla que más sirve es saber **de quién es la culpa**: un 4xx dice «el problema está en tu petición; si la repites igual, va a fallar igual», y un 5xx dice «el problema es mío; quizás más tarde funcione».

*Diagrama: **Las familias de códigos de estado.** Cinco columnas, una por familia, cada una con su color y una frase. 1xx «sigue, que voy» (`100 Continue`, `103 Early Hints`). 2xx «salió bien» (`200 OK`, `201 Created` con `Location`, `204 No Content`). 3xx «busca en otro lado» (`301` y `308` para mudanzas definitivas, `302` y `307` para temporales, `304 Not Modified`). 4xx «el problema está en tu petición» (`400`, `401`, `403`, `404`, `405`, `406`, `409`, `415`, `422`, `429`). 5xx «el problema es mío» (`500`, `502`, `503`, `504`). Debajo de cada familia, qué hace un cliente bien escrito: seguir, usar el cuerpo, seguir el `Location` o usar la copia, corregir la petición antes de repetirla, y reintentar más tarde con espera creciente solo si la operación es idempotente.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-3))

En la familia 4xx hay tres pares que conviene distinguir. **401 y 403**: `401 Unauthorized` (pese al nombre) quiere decir «no sé quién eres», y `403 Forbidden` quiere decir «sé quién eres y no tienes permiso». **404 y 405**: el capítulo 1 ya los separó: la ruta no existe, o existe con otros métodos. **400 y 422**: `400 Bad Request` es para una petición que no se pudo ni leer (un JSON roto), y `422 Unprocessable Content` para una que se leyó bien pero tiene datos que no cumplen las reglas (un `clienteId` que es texto). Y dos códigos que llegan más adelante en el curso: `409 Conflict`, cuando la petición choca con el estado actual (pagar un pedido ya cancelado), y `429 Too Many Requests`, cuando un cliente se pasa del límite de peticiones (capítulo 18).

En la familia 5xx, la diferencia está en quién falló. `500 Internal Server Error` es el error inesperado del propio servicio, el que el borde del capítulo 1 atrapa y registra con su `traceId`. Los otros tres los suele poner algo que está delante del servicio, como un proxy o un *gateway*: `502 Bad Gateway` (el servicio de atrás respondió algo que no se entiende), `503 Service Unavailable` (está sobrecargado o en mantenimiento, a veces con una cabecera `Retry-After`) y `504 Gateway Timeout` (no respondió a tiempo). Los capítulos 22 y 23 vuelven sobre ellos, porque son los que disparan los reintentos y los *circuit breakers*.

El error más común con los códigos es no usarlos: responder `200 OK` a todo y poner `{"success": false}` dentro del cuerpo. Parece inofensivo y no lo es: la caché guarda el error como si fuera un éxito, el monitoreo cuenta cero fallas y cada cliente tiene que leer el cuerpo para saber si salió bien. Los lineamientos de este curso, desde el capítulo 1, dicen lo contrario: el código de estado dice cómo salió, el éxito va en `{"data": ...}` sin campos como `success`, y el error va en el sobre `{"error": {...}, "traceId": "..."}`.

## Caché: `Cache-Control`, `ETag` y peticiones condicionales

La respuesta más rápida es la que no se pide. Una **caché** (*cache*) guarda una copia de una respuesta para reusarla después sin volver al servidor. Hay cachés en el navegador de Renata, en los proxies de la empresa donde trabaja, en la red de distribución de contenido que la tienda pone delante de su web. Todas siguen el [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111), y todas obedecen a una cabecera que pone el servidor: **`Cache-Control`**. Sus valores más usados:

| Valor | Qué le dice a las cachés |
|---|---|
| `max-age=60` | la copia sirve por 60 segundos sin preguntar |
| `no-cache` | puedes guardarla, pero antes de usarla pregúntame si sigue vigente |
| `no-store` | no la guardes en ningún lado (datos sensibles) |
| `private` | solo la caché del navegador; nunca una compartida, porque es de una persona |
| `public` | cualquier caché, también las compartidas |

El pedido de Renata es suyo, y cambia (pasa de `creado` a `pagado`, a `enviado`), así que el servidor del capítulo responde `Cache-Control: private, no-cache`: el navegador puede guardarlo, pero tiene que preguntar antes de usarlo. Preguntar sigue costando una ida y vuelta, pero no tiene por qué costar el cuerpo completo. Para eso existe el **ETag** (*entity tag*, etiqueta de la entidad): una huella de la versión de la respuesta. El servidor del capítulo la calcula con los primeros 16 caracteres del SHA-256 del cuerpo, y la del pedido 59521 es `"f84e849dd0c1af30"`. Mientras el pedido no cambie, la huella es la misma.

*Diagrama: **La petición condicional y el 304.** Tres participantes: el navegador, su caché y el servicio de pedidos, con el tiempo hacia abajo. ① El navegador pide `GET /pedidos/59521`; la caché está vacía. ② El servidor responde `200 OK` con los 323 bytes del cuerpo, `ETag: "f84e849dd0c1af30"` y `Cache-Control: private, no-cache`. ③ La caché guarda la copia con su ETag. ④ Más tarde, el navegador pide lo mismo; la caché no puede usar la copia sin preguntar (`no-cache`), así que manda `GET` con `If-None-Match: "f84e849dd0c1af30"`. ⑤ El servidor calcula la huella actual, ve que coincide y responde `304 Not Modified`, sin cuerpo. ⑥ La caché entrega su copia. Abajo, una variante en naranja: si el pedido hubiera cambiado, la huella no coincidiría y el paso ⑤ sería un `200` con el cuerpo nuevo y otro ETag.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-4))

La pregunta del paso ④ es una **petición condicional** (*conditional request*): «dámelo solo si no es este». La cabecera `If-None-Match` lleva el ETag que el cliente ya tiene, y si coincide con el actual, el servidor responde **`304 Not Modified`** sin cuerpo: «lo que tienes sigue vigente». En el pedido de Renata el ahorro es pequeño (323 bytes), pero en una lista de mil pedidos, consultada cada pocos segundos por el servicio de envíos, es la diferencia entre mandar megabytes y mandar unas cabeceras. HTTP tiene también la versión por fecha, `Last-Modified` con `If-Modified-Since`, menos precisa porque solo distingue segundos.

El mismo ETag sirve para otra cosa, que el curso usa más adelante: evitar que dos personas se pisen. Con `If-Match: "f84e849dd0c1af30"` en un `PUT`, el cliente dice «cambia el pedido solo si sigue siendo la versión que yo vi»; si alguien lo cambió en el medio, el servidor responde `412 Precondition Failed`. Es el **control de concurrencia optimista** (*optimistic concurrency control*) hecho con cabeceras. Un ETag puede ser **fuerte** (`"f84e…"`, idéntico byte a byte) o **débil** (`W/"f84e…"`, equivalente en significado), y para comparar en `If-None-Match` los dos sirven.

> **Laboratorio interactivo: Caché en acción: repite la consulta de un pedido con `ETag` y mira llegar el 304**
>
> Consulta el pedido varias veces y mira qué viaja en cada intento: la primera vez llega el cuerpo completo con su ETag, y después la caché pregunta con `If-None-Match` y recibe un 304 sin cuerpo. Cambia el `Cache-Control` y deja pasar el tiempo para ver cuándo la caché ni siquiera pregunta. Con el pedido nuevo de Renata, aprueba el pago y mira cómo cambia la huella.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-2

### Práctica (en la terminal): El 304 con `curl`: guardar el ETag y preguntar con él

Vas a hacer a mano lo que hace la caché del navegador. Necesitas el servidor del capítulo corriendo en otra terminal (`python -m cap02_http_a_fondo.servidor`). `curl` sabe guardar el ETag en un archivo y mandarlo en `If-None-Match`, así no hay que pelear con las comillas de cada terminal. Desde la carpeta `pedidos-ejemplo`:

```
# Windows (PowerShell)
curl.exe -s -o NUL --etag-save etag.txt http://127.0.0.1:8000/pedidos/59521
Get-Content etag.txt
curl.exe -i --etag-compare etag.txt http://127.0.0.1:8000/pedidos/59521
curl.exe -I http://127.0.0.1:8000/pedidos/59521

# macOS y Linux
curl -s -o /dev/null --etag-save etag.txt http://127.0.0.1:8000/pedidos/59521
cat etag.txt
curl -i --etag-compare etag.txt http://127.0.0.1:8000/pedidos/59521
curl -I http://127.0.0.1:8000/pedidos/59521
```

1. Anota el ETag que quedó guardado en `etag.txt`.
2. Compara la respuesta del tercer comando con la del capítulo 1: qué falta.
3. El cuarto comando es un `HEAD`: compáralo con un `GET`.

**Qué observar:** `etag.txt` tiene `"f84e849dd0c1af30"`, el mismo valor que muestra el laboratorio, porque la huella sale del cuerpo y el cuerpo es el mismo en todas las máquinas. La respuesta condicional es `HTTP/1.1 304 Not Modified`, con el `ETag` y el `Cache-Control` pero sin `Content-Type`, sin `Content-Length` y sin cuerpo: no viajó ni un byte del pedido. El `HEAD` responde `200 OK` con las mismas cabeceras que el `GET`, incluido `Content-Length: 323`, y sin cuerpo: sirve para preguntar cuánto pesa algo o si cambió, sin descargarlo. Borra `etag.txt` al terminar.

## Cookies: atributos `Secure`, `HttpOnly` y `SameSite`

HTTP no tiene memoria: cada petición llega sola, y el servidor no sabe si la anterior vino de la misma persona. Para que una tienda recuerde el carrito, o que Renata ya inició sesión, hace falta que el navegador mande algo en cada petición que la identifique. Eso es una **cookie** (literalmente «galleta»): un par nombre y valor que el servidor pide guardar con la cabecera `Set-Cookie`, y que el navegador devuelve solo, en la cabecera `Cookie`, en cada petición siguiente al mismo sitio. Lou Montulli las inventó en Netscape en 1994; la norma vigente es el [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265), de 2011, y hay una revisión en curso.

*Diagrama: **Una cookie de sesión, ida y vuelta.** Dos participantes, el navegador de Renata y la web de la tienda. ① Renata inicia sesión. ② El servidor responde con `Set-Cookie: sesion=…; HttpOnly; Max-Age=1800; Path=/; SameSite=Lax; Secure`. ③ El navegador la guarda junto con sus atributos. ④ En cada petición siguiente al mismo sitio manda solo `Cookie: sesion=…`, sin atributos. A la derecha, los atributos con un candado cada uno y lo que impiden: `Secure`, que alguien la lea en una red Wi-Fi abierta; `HttpOnly`, que un script inyectado la robe con `document.cookie`; `SameSite=Lax`, que otro sitio dispare peticiones con ella por debajo; `Max-Age=1800`, que una sesión olvidada viva para siempre. Abajo, en naranja, un sitio ajeno que intenta un `POST` a la tienda: con `SameSite=Lax` la cookie no viaja.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-5))

Una cookie de sesión es, en la práctica, una llave: quien la tiene, entra como Renata. Por eso sus atributos importan tanto, y los tres del título son los que nunca deberían faltar en una cookie de sesión:

- **`Secure`**: la cookie solo viaja por HTTPS. Sin él, cualquiera que escuche una red Wi-Fi abierta la ve pasar en texto plano.
- **`HttpOnly`**: el JavaScript de la página no la puede leer con `document.cookie`. Si un atacante logra inyectar un script en la tienda (el ataque llamado XSS), no puede llevarse la sesión.
- **`SameSite`**: decide si la cookie viaja en peticiones que nacen en otro sitio. Con `Strict`, nunca; con `Lax`, solo cuando el usuario navega hacia la tienda haciendo clic en un enlace, no en un `POST`, un `fetch` o un `iframe` disparados desde otra página; con `None`, siempre, y entonces exige `Secure`. Desde Chrome 80, de febrero de 2020, una cookie sin `SameSite` se trata como `Lax`. Es la principal defensa contra el ataque CSRF, en el que una página ajena hace que el navegador mande una petición a la tienda con la sesión de Renata.

Otros atributos completan la cookie: `Max-Age` o `Expires` dicen cuándo vence (sin ellos, muere al cerrar el navegador), `Path` y `Domain` dicen a qué rutas y sitios viaja. El proyecto arma una con todos los recomendados: `python -m cap02_http_a_fondo.cookies` imprime la línea `Set-Cookie` completa, lo que el navegador devuelve y para qué sirve cada atributo. Cómo se atacan las sesiones y cómo funcionan XSS y CSRF desde el lado del atacante está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html), capítulos 7 y 8. Cómo nació la sesión con cookies en la historia de la web está en [Aplicaciones web, capítulo 3](https://aaramirez.github.io/aplicaciones-web/03-soluciones-del-servidor.html). Y si conviene una sesión con cookie o un token en la cabecera `Authorization` es una decisión que el capítulo 11 de este curso toma con calma.

## HTTP/1.1, HTTP/2 y HTTP/3: conexiones, multiplexado y QUIC (las redes por debajo están en el curso del telco)

Todo lo anterior es semántica, y vale igual para las tres versiones de HTTP que conviven hoy. Lo que cambia entre ellas es cómo viajan los mensajes, y eso se nota en la velocidad, sobre todo en redes lentas o lejanas.

**HTTP/1.1** ([RFC 2068](https://www.rfc-editor.org/rfc/rfc2068) en 1997, [RFC 2616](https://www.rfc-editor.org/rfc/rfc2616) en 1999) manda texto, una petición a la vez por conexión. La conexión persistente evita abrir una conexión nueva para cada petición, pero en cada una hay que esperar la respuesta completa antes de mandar la siguiente: si la primera es lenta, las demás esperan detrás. A eso se le llama **bloqueo de cabeza de línea** (*head-of-line blocking*). La salida práctica fue abrir varias conexiones a la vez al mismo sitio: los navegadores abren hasta seis.

**HTTP/2** ([RFC 7540](https://www.rfc-editor.org/rfc/rfc7540) en 2015, revisado como [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) en 2022) nació del protocolo experimental SPDY que Google presentó en 2009. Cambia el texto por **tramas binarias** (*binary frames*) y mete muchas conversaciones, llamadas **flujos** (*streams*), en una sola conexión TCP, intercalando sus trozos: es el **multiplexado** (*multiplexing*). Una página con 30 imágenes ya no necesita seis conexiones ni esperar en fila: pide las 30 de una vez por la misma conexión. Además comprime las cabeceras (HPACK), que en una API se repiten casi iguales en cada petición. Pero el bloqueo de cabeza de línea no desaparece del todo: baja a TCP. Si se pierde un paquete, TCP retiene todo lo que llegó después hasta que la pérdida se recupere, y eso detiene a todos los flujos a la vez, aunque el paquete perdido fuera de uno solo.

**HTTP/3** ([RFC 9114](https://www.rfc-editor.org/rfc/rfc9114), de 2022) resuelve eso cambiando lo que hay debajo. En lugar de TCP usa **QUIC**, un protocolo de transporte sobre UDP ([RFC 9000](https://www.rfc-editor.org/rfc/rfc9000), de 2021) que maneja los flujos por separado: un paquete perdido solo detiene a su propio flujo. QUIC trae TLS 1.3 adentro, así que conectar y cifrar cuesta una sola ida y vuelta en lugar de dos (y ninguna, si el cliente ya conocía al servidor). Y como identifica cada conexión con un número propio y no con la dirección IP, la conexión sobrevive cuando el celular de Renata pasa del Wi-Fi a los datos móviles. Un navegador descubre que un sitio habla HTTP/3 por la cabecera `Alt-Svc` de una respuesta anterior o por un registro del DNS, y desde ahí lo usa.

*Diagrama: **Las tres versiones, capa por capa.** Tres columnas, una por versión, con las capas apiladas de abajo hacia arriba en los colores de siempre. HTTP/1.1: IP, TCP, TLS (opcional) y HTTP/1.1 en texto, con seis conexiones dibujadas una al lado de otra. HTTP/2: IP, TCP, TLS y HTTP/2 con tramas binarias, en una sola conexión por la que pasan varios flujos de colores. HTTP/3: IP, UDP y QUIC, que en un mismo bloque incluye TLS 1.3 y los flujos, con HTTP/3 encima. Debajo de cada columna, cuántas idas y vueltas cuesta conectar antes del primer byte de HTTP con TLS 1.3 (dos, dos y una) y dónde ocurre el bloqueo de cabeza de línea: en HTTP, en TCP y en ningún flujo ajeno. Arriba de las tres, una franja común: la semántica del [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), igual para todas.* ([ver el diagrama](https://aaramirez.github.io/backend/02-http-a-fondo.html#02-diagrama-6))

Para un servicio como el de pedidos, la consecuencia es más tranquila de lo que parece: casi nunca hay que escribir código distinto. El servidor de aplicaciones o el proxy que va delante (Nginx, Caddy, el balanceador de la nube) habla HTTP/2 o HTTP/3 con los clientes, y muchas veces HTTP/1.1 con el servicio de atrás, dentro del centro de datos, donde la red es rápida y no se pierden paquetes. El servidor de este capítulo, hecho con `http.server`, solo habla HTTP/1.1, y para aprender alcanza. Donde HTTP/2 sí cambia el diseño es en gRPC, que lo exige y aprovecha sus flujos (capítulo 19). Cómo funcionan TCP, UDP y la pérdida de paquetes por dentro está en el [curso del telco, capítulo 7](https://aaramirez.github.io/telco/07-transporte.html), y el viaje completo de una página web, en su [capítulo 9](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html).

> **Laboratorio interactivo: Cascada de descargas de una página en HTTP/1.1 y en HTTP/2**
>
> Elige cuántos archivos tiene la página y qué tan lejos está el servidor, y mira la cascada de descargas en HTTP/1.1 (seis conexiones, cada una con un archivo a la vez), en HTTP/2 (una conexión con todo multiplexado) y en HTTP/3. Después pierde un paquete y mira a quién detiene en cada versión. Los tiempos son simulados con un modelo simple.
>
> Se usa en la página: https://aaramirez.github.io/backend/02-http-a-fondo.html#02-lab-3

### Práctica (en el navegador): ¿Qué versión de HTTP habla cada sitio?

Vas a mirar, con las herramientas de desarrollador del navegador (*DevTools*), qué versión de HTTP usa cada petición de una página pública. Sirve Chrome, Edge o Firefox.

1. Abre `https://www.wikipedia.org/` y presiona F12 (en macOS, Cmd+Opción+I). Ve a la pestaña **Red** (*Network*) y recarga la página.
2. Haz clic derecho sobre los títulos de las columnas y activa **Protocolo** (*Protocol*).
3. Recarga otra vez y mira la columna: `http/1.1`, `h2` o `h3`.
4. Haz clic en la primera petición (el documento) y busca en **Encabezados** (*Headers*) de la respuesta `cache-control`, `etag` o `last-modified`, y si hay, `alt-svc`.
5. Repite con otro sitio grande que uses a diario.

**Qué observar:** la mayoría de las peticiones de un sitio grande dicen `h2` o `h3`, y puede que veas las dos en la misma página: el navegador empieza con HTTP/2 y, cuando la cabecera `alt-svc` le avisa que el sitio también habla HTTP/3, cambia en las peticiones siguientes. En la respuesta del documento verás las cabeceras de caché de este capítulo, y al recargar, algunas filas marcadas como `304` o servidas desde la caché del disco o de la memoria. Lo que veas depende del sitio, de tu navegador y de tu red: algunas redes corporativas bloquean UDP y entonces HTTP/3 nunca aparece.

> **Un caso real.** Los navegadores y los sitios grandes adoptaron HTTP/2 y HTTP/3 casi sin que los usuarios lo notaran, porque la semántica no cambió: el mismo `GET`, las mismas cabeceras, los mismos códigos. Los informes públicos de Cloudflare y el capítulo de HTTP del Web Almanac de HTTP Archive muestran, año a año, que la mayor parte de las peticiones de la web ya viajan por HTTP/2 o HTTP/3. La lección para quien escribe un servicio como el de Tienda Ejemplo es la del capítulo: lo que sí depende de ti es usar bien los métodos, los códigos y las cabeceras, porque eso es lo que entienden por igual el navegador de Renata, el proxy de la nube y la biblioteca del servicio de envíos, hablen la versión que hablen.

## Lo que te llevas

**Usar la semántica de HTTP en lugar de inventar una propia.** El mensaje de HTTP tiene un vocabulario compartido, y cada pieza tiene a alguien que la lee: el método promete si la petición es segura o idempotente, y de eso dependen las precargas, las cachés y los reintentos; `Content-Type` y `Accept` negocian el formato (con 415 y 406 cuando no hay acuerdo); `Authorization` lleva la credencial; `Location` dice dónde quedó lo creado con un `201`. Los códigos de estado dicen de quién es la culpa: 4xx, corrige la petición; 5xx, inténtalo más tarde. La caché se controla con `Cache-Control` y se ahorra el cuerpo con `ETag`, `If-None-Match` y `304`. Las cookies de sesión son llaves, y `Secure`, `HttpOnly` y `SameSite` son sus cerraduras. Y las versiones del protocolo cambian cómo viajan los bytes, del texto en fila de HTTP/1.1 a los flujos multiplexados de HTTP/2 y a QUIC en HTTP/3, sin cambiar lo que significan. En el capítulo siguiente, el servicio de pedidos enfrenta su primer pico de tráfico, y la pregunta pasa a ser cómo atender a muchos clientes a la vez.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un método seguro y uno idempotente? Da un ejemplo de cada uno que no sea del otro tipo.**
  Respuesta: Seguro: no pide cambiar nada en el servidor; idempotente: repetirlo deja el servidor igual que hacerlo una vez. `DELETE` es idempotente pero no seguro; no hay seguros que no sean idempotentes, porque no cambiar nada es repetible.
- **¿Por qué un cliente puede reintentar un `PUT` que no recibió respuesta y no debería reintentar a ciegas un `POST /pedidos/{pedidoId}/pagos`?**
  Respuesta: Porque el `PUT` es idempotente: aunque el primero haya llegado, repetirlo deja todo igual. El `POST` no: si el primero llegó y solo se perdió la respuesta, el reintento puede cobrar dos veces.
- **El servidor del capítulo responde 415 a un pedido enviado como `text/plain` y 406 a un `Accept: text/html`. ¿Qué cabecera mira en cada caso?**
  Respuesta: Para el 415 mira `Content-Type` de la petición (lo que el cliente manda); para el 406 mira `Accept` (lo que el cliente puede recibir).
- **¿Qué distingue un 401 de un 403, y un 400 de un 422?**
  Respuesta: 401: no sé quién eres; 403: sé quién eres y no tienes permiso. 400: la petición no se pudo leer (por ejemplo, JSON roto); 422: se leyó, pero sus datos no cumplen las reglas.
- **¿Qué hace `Cache-Control: no-cache`, y en qué se diferencia de `no-store`?**
  Respuesta: `no-cache` deja guardar la copia, pero obliga a preguntar al servidor antes de usarla (con `If-None-Match`, por ejemplo); `no-store` prohíbe guardarla.
- **¿Qué atributo de una cookie impide que un script inyectado en la página se la lleve, y cuál impide que otro sitio la use para mandar un `POST`?**
  Respuesta: `HttpOnly` impide leerla con `document.cookie`; `SameSite` (`Lax` o `Strict`) impide que viaje en peticiones disparadas desde otro sitio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la compresión HPACK de HTTP/2 y por qué hizo falta otra, QPACK, para HTTP/3?
   Pista: busca «[RFC 7541](https://www.rfc-editor.org/rfc/rfc7541) HPACK» y «[RFC 9204](https://www.rfc-editor.org/rfc/rfc9204) QPACK».
2. ¿Qué fue el *server push* de HTTP/2 y por qué los navegadores lo abandonaron?
   Pista: busca «HTTP/2 server push removed Chrome».
3. ¿Qué es la cabecera `Vary` y qué problema causa en una caché compartida si el servidor la omite?
   Pista: busca «Vary header cache Accept-Encoding».
4. ¿Qué es el «0-RTT» de TLS 1.3 y QUIC, y por qué solo es seguro para peticiones idempotentes?
   Pista: busca «0-RTT replay attack».
5. ¿Qué son las cookies de terceros, y por qué los navegadores las están bloqueando?
   Pista: busca «third-party cookies phase out».

## Para saber más

### Para saber más

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) · la norma de la semántica de HTTP: métodos, cabeceras, códigos de estado y peticiones condicionales, en inglés
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) · la norma de la caché: Cache-Control, frescura y revalidación, en inglés
- [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) · la guía de MDN sobre la caché del navegador y las compartidas, con ejemplos de ETag y 304, en inglés
- [Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) · la guía de MDN sobre cookies y sus atributos Secure, HttpOnly y SameSite, en inglés
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) · la norma de HTTP/3 sobre QUIC, en inglés

---

# Modelos de ejecución y de concurrencia

*El servidor del capítulo 1 atendía de uno en uno, y con dos clientes ya se notaba. Una tienda en línea recibe cientos de peticiones a la vez, y casi todas pasan la mayor parte del tiempo esperando: a la base de datos, a la pasarela de pagos, a la red. Este capítulo recorre las maneras que inventó la industria para atender a muchos a la vez: un proceso por petición, un hilo por petición, el event loop, async y await, las goroutines de Go, los actores de Erlang y las funciones serverless con su arranque en frío. Cada modelo se mide en esta máquina o se simula, y la pregunta que los ordena es siempre la misma: ¿la carga es de muchas esperas cortas o de mucho cálculo?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/03-concurrencia.html.

## Concurrencia y paralelismo: no son lo mismo

El viernes por la noche, Tienda Ejemplo lanza una promoción y el servicio de pedidos recibe cientos de peticiones por segundo. Diego Paz mira el registro y ve algo curioso: el servidor está casi sin usar la CPU y, sin embargo, las peticiones se acumulan. La razón es la que el capítulo 1 dejó a la vista con dos clientes: el servidor atiende de uno en uno, y cada petición pasa casi todo su tiempo **esperando**. Espera a que la base de datos devuelva el pedido, a que Pasarela Ejemplo apruebe el pago, a que el cliente termine de mandar el cuerpo. Mientras espera, no hace nada, y nadie más puede usarlo.

> **Imagínalo así.** Piensa en un cocinero que prepara un desayuno: pone el agua para el café, mientras hierve tuesta el pan, mientras se tuesta bate los huevos. Es una sola persona, con dos manos, y no hace dos cosas en el mismo instante, pero tiene tres platos en curso porque aprovecha cada espera para avanzar con otro. Eso es **concurrencia**. Si llegan dos cocineros y cada uno hace un desayuno completo, en la misma cocina y al mismo tiempo, eso es **paralelismo**. Se pueden combinar: dos cocineros que, cada uno, alternan tres platos.

La **concurrencia** (*concurrency*) es tener varias tareas en curso a la vez, que avanzan intercaladas: es una manera de **organizar** el trabajo. El **paralelismo** (*parallelism*) es ejecutar varias tareas en el mismo instante, en varios núcleos de CPU: es una manera de **ejecutarlo**. Rob Pike, uno de los creadores de Go, lo resumió en una charla de 2012 con un título que se volvió frase: «La concurrencia no es paralelismo». Un servidor de un solo núcleo puede tener mil peticiones en curso sin ningún paralelismo.

*Diagrama: **Concurrencia y paralelismo, en una línea de tiempo.** Tres filas con el tiempo hacia la derecha y tres peticiones de colores (A, B y C), cada una con tramos sólidos (calcula) y tramos punteados (espera a la base de datos). Arriba, «secuencial»: A completa, después B, después C; el núcleo queda ocioso en cada espera. En el medio, «concurrente, un núcleo»: mientras A espera, el núcleo calcula B, y mientras B espera, C; las tres terminan mucho antes con el mismo núcleo. Abajo, «paralelo, dos núcleos»: dos carriles, A y C en uno, B en el otro, calculando a la vez. A la derecha, la regla: con esperas, gana la concurrencia; con cálculo, solo el paralelismo ayuda.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-1))

La distinción importa porque la carga de un servidor tiene dos sabores muy distintos. Una carga **de entrada y salida** (*I/O-bound*) pasa la mayor parte del tiempo esperando: consultar el pedido 59521 en la base de datos son unos milisegundos de CPU y decenas de milisegundos de espera. Para ella, lo que sirve es concurrencia: aprovechar cada espera para atender a otro. Una carga **de cálculo** (*CPU-bound*) usa la CPU todo el tiempo: generar el informe de ventas del mes, redimensionar las fotos de los productos, calcular un *hash* de contraseña. Para ella, la concurrencia no ayuda nada; solo el paralelismo, más núcleos trabajando a la vez. La mayoría de los servicios web, el de pedidos incluido, son del primer tipo. Por eso casi todos los modelos de este capítulo son, en el fondo, maneras de no desperdiciar las esperas.

### Práctica (en la terminal): Esperas y cálculo, medidos en tu máquina

Vas a medir la misma cantidad de trabajo con cuatro modelos: en secuencia, con hilos, con procesos y con `asyncio`. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la descarga y la instalación están en la primera práctica del capítulo 1). Desde la carpeta `pedidos-ejemplo`:

```
python -m cap03_concurrencia.medir
```

1. Lee la primera línea: tu versión de Python, cuántos núcleos lógicos tiene tu máquina y si el GIL está activo.
2. Compara, en el bloque de las esperas, la fila secuencial con las otras dos.
3. Compara, en el bloque del cálculo, los hilos con los procesos.

**Qué observar:** en la máquina del autor (Windows 11, 12 núcleos lógicos, Python 3.13), las 20 esperas de 0,1 segundos tardan 2,01 s en secuencia, 0,11 s con 20 hilos y 0,10 s con `asyncio` en un solo hilo: con esperas, la concurrencia lo resuelve todo, y no hace falta paralelismo. Las 20 tareas de cálculo tardan 2,48 s en secuencia, 2,36 s con hilos (casi igual) y 0,66 s con 12 procesos. Los hilos no ayudaron porque en Python, con el GIL activo, un solo hilo ejecuta código de Python a la vez; los procesos sí, porque cada uno tiene su propio intérprete y su propio núcleo. Tus números serán otros, pero la forma se repite.

## Un proceso por petición: CGI y prefork

La primera respuesta de la web al problema de atender a muchos fue la más directa: un proceso distinto para cada petición. Con **CGI** (*Common Gateway Interface*, interfaz común de pasarela), de 1993, el servidor web lanzaba un programa nuevo en cada visita, le pasaba la petición y devolvía lo que el programa imprimía. Cada petición quedaba aislada en su propio proceso: si uno fallaba, los demás ni se enteraban. El precio era crear y destruir un proceso cada vez, y no poder recordar nada entre una petición y la siguiente. La historia completa de CGI, con su script en Perl y en C, está en [Aplicaciones web, capítulo 2](https://aaramirez.github.io/aplicaciones-web/02-cgi.html).

La mejora natural fue el **prefork** (bifurcar de antemano): el servidor crea un grupo fijo de procesos al arrancar, cada uno con el programa ya cargado, y le entrega cada conexión a uno libre. El módulo de multiprocesamiento *prefork* de Apache trabaja así, y también Gunicorn con sus *workers* síncronos en Python y PHP-FPM en PHP. Cada proceso atiende una petición a la vez, de principio a fin, y el código no tiene que preocuparse por la concurrencia: dentro de su proceso, es el único.

El modelo tiene dos virtudes que lo mantienen vivo. La primera es el **aislamiento**: un proceso que se cuelga, pierde memoria o falla de mala manera no arrastra a los demás, y el proceso padre lo reemplaza. La segunda es el **paralelismo real**: cada proceso puede correr en su propio núcleo, también en Python, donde los hilos no lo logran. Su defecto es la memoria. Cada proceso es un intérprete completo con sus bibliotecas: en esta máquina, un proceso de Python con `http.server` ocupa unos 20 MB. Dieciséis procesos son 320 MB, y con dieciséis procesos solo hay dieciséis peticiones en curso: la diecisiete espera, aunque las dieciséis primeras estén todas esperando a la base de datos sin usar la CPU.

*Diagrama: **Los modelos de concurrencia, lado a lado.** Seis columnas con la misma pregunta: ¿qué atiende cada petición? Procesos (prefork): un proceso grande por petición, con su memoria separada; pocos a la vez. Pool de hilos: un proceso con muchos hilos, cada uno con su pila, compartiendo la memoria. Event loop: un solo hilo con una cola de eventos y muchas peticiones en espera, cada una apenas un registro. Hilos virtuales y goroutines: miles de tareas livianas repartidas por un planificador sobre unos pocos hilos del sistema operativo, uno por núcleo. Actores: procesos livianos aislados, cada uno con su buzón, que solo se hablan por mensajes. Serverless: una instancia efímera por evento, que la plataforma crea y apaga. Debajo de cada columna, tres marcas: memoria por petición, si usa varios núcleos y qué pasa si una petición calcula mucho.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-2))

## Un hilo por petición: servlets, pools de hilos e hilos virtuales de Java

Un **hilo** (*thread*) es una línea de ejecución dentro de un proceso: varios hilos comparten la misma memoria y el mismo programa, y el sistema operativo los reparte entre los núcleos. Crear un hilo es mucho más barato que crear un proceso, y por eso la siguiente generación de servidores atendió **un hilo por petición**. Los *servlets* de Java, de 1997, y los servidores que los ejecutan, como Tomcat y Jetty, se hicieron sobre esa idea. Para no crear y destruir un hilo en cada petición, mantienen un **pool de hilos** (*thread pool*), un grupo fijo que se reutiliza. Tomcat trae por defecto un máximo de 200.

El hilo tiene dos costos. El primero es la **pila** (*stack*), la memoria donde guarda sus llamadas en curso: un hilo de Java reserva por defecto 1 MB en sistemas de 64 bits, aunque no siempre lo use entero. El segundo es el **cambio de contexto** (*context switch*): cuando hay más hilos listos que núcleos, el sistema operativo los alterna, y cada cambio guarda y restaura su estado. Con cientos de hilos va bien. Con diez mil, el costo de alternarlos y la memoria de sus pilas empiezan a dominar. En 1999, Dan Kegel escribió un texto que le puso nombre al desafío de atender diez mil conexiones simultáneas en una sola máquina: el **problema C10K** (*C10K problem*). Buena parte de lo que sigue en este capítulo nació de ahí.

Los hilos tienen otra trampa: comparten memoria, y dos hilos que cambian el mismo dato a la vez lo pueden dejar inconsistente. Es una **condición de carrera** (*race condition*), que se evita con **cerrojos** (*locks*) y otras herramientas que se explican en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html). En un servicio web, lo compartido suele vivir en la base de datos, así que el problema aparece sobre todo en cachés en memoria y contadores.

En Python hay una particularidad. El intérprete más usado, CPython, tiene un **cerrojo global del intérprete** (*Global Interpreter Lock*, GIL), que deja que un solo hilo ejecute código de Python a la vez. Los hilos sirven perfectamente para esperar (mientras uno espera a la red, suelta el GIL y otro corre), pero no para calcular en paralelo: es lo que mostró la práctica anterior. El PEP 703 abrió el camino para quitarlo: Python 3.13 trajo una compilación experimental sin GIL (*free-threaded*), y en Python 3.14 esa compilación pasó a ser oficialmente soportada, aunque la versión por defecto sigue con GIL.

Java, por su parte, eligió otro camino para el problema C10K: los **hilos virtuales** (*virtual threads*), que llegaron de forma definitiva en Java 21, en septiembre de 2023 (JEP 444, fruto del proyecto Loom). Un hilo virtual se programa igual que un hilo normal, con código que se bloquea esperando, pero no es un hilo del sistema operativo: la propia máquina virtual de Java lo monta sobre unos pocos hilos reales y, cuando el hilo virtual se bloquea esperando a la red, lo desmonta y usa el hilo real para otro. Se pueden tener millones. El código se sigue escribiendo «de uno en uno», que es lo más fácil de leer, y la concurrencia la pone la plataforma:

```
try (var ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (var pedido : pedidosDeLaPromocion) {
        ejecutor.submit(() -> cobrar(pedido));   // un hilo virtual por pedido
    }
}
```

## El event loop: Node y el costo de bloquearlo (el event loop por dentro está en JavaScript)

La otra respuesta al problema C10K fue radical: en lugar de muchos hilos que esperan, **un solo hilo que nunca espera**. El **event loop** (bucle de eventos) es un bucle que le pregunta al sistema operativo «¿qué está listo?»: qué conexión trajo datos, qué consulta a la base de datos volvió, qué temporizador venció. Atiende eso, sin bloquearse, y vuelve a preguntar. Cada operación de entrada y salida se lanza y se deja en manos del sistema operativo, con una función que se ejecutará cuando termine (un *callback*, o una promesa). Mientras tanto, el hilo atiende a otro. Los sistemas operativos ofrecen la pieza clave para eso: `epoll` en Linux, `kqueue` en macOS y BSD, e IOCP en Windows, que avisan de miles de conexiones a la vez.

Nginx, de 2004, usó este modelo para servir archivos y hacer de proxy con muy poca memoria por conexión. **Node.js**, que Ryan Dahl presentó en 2009, lo llevó al código de las aplicaciones: JavaScript en el servidor, con un event loop (apoyado en la biblioteca libuv) y una regla que todo programador de Node aprende rápido: **no bloquees el event loop**. Como hay un solo hilo, cualquier cosa que lo ocupe mucho tiempo detiene a todos. Un cálculo de 500 ms dentro de un manejador no frena solo esa petición: frena a las mil que estaban en curso, durante esos 500 ms. Cómo funciona el event loop de JavaScript por dentro, con su pila, su cola de tareas y sus microtareas, está en el curso de [JavaScript](https://aaramirez.github.io/javascript/temario.html). Aquí interesa su consecuencia para el servidor.

*Diagrama: **Una llamada bloqueante detiene el event loop.** Dos carriles con el tiempo hacia la derecha, de 0 a 1.200 ms. Arriba, «en el hilo del loop»: latidos cortos cada 100 ms (las peticiones rápidas), hasta que a los 350 ms llega el informe y hace una llamada bloqueante de 500 ms, dibujada como un bloque naranja; durante ese bloque no hay ningún latido, y el siguiente aparece recién a los 850 ms: un hueco de 550 ms. Abajo, «con asyncio.to_thread»: el mismo informe corre en un hilo aparte (un carril secundario gris) y los latidos siguen cada 100 ms sin interrupción. A la derecha, los dos números medidos en la máquina del autor: 549 ms y 115 ms.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-3))

Eso no quiere decir que un servicio con event loop no pueda calcular. Quiere decir que el cálculo largo, o la llamada a una biblioteca que se bloquea (un *driver* de base de datos que no es asíncrono, por ejemplo), tiene que salir del hilo principal: a un hilo aparte, a un proceso aparte o a una cola de trabajos que atiende otro servicio (el capítulo 10 trata los trabajos en segundo plano). En Node, eso se hace con los *worker threads* o con procesos; en Python, con `asyncio.to_thread` para las llamadas que esperan, y con un `ProcessPoolExecutor` para el cálculo puro, por el GIL.

> **Laboratorio interactivo: Una tarea lenta que bloquea el event loop, y la misma tarea fuera del hilo principal**
>
> Mueve cuándo llega el informe y cuánto tarda su llamada bloqueante, y mira la línea de tiempo del event loop: los latidos de las peticiones rápidas, el hueco que deja la llamada cuando corre en el hilo del loop y lo que pasa cuando la mandas a un hilo aparte. La lectura muestra el hueco más largo y cuántas peticiones rápidas tuvieron que esperar. Los tiempos son simulados; los de la práctica, medidos.
>
> Se usa en la página: https://aaramirez.github.io/backend/03-concurrencia.html#03-lab-2

### Práctica (en la terminal): Bloquea el event loop y mídelo

Vas a medir el hueco que deja una llamada bloqueante de 500 ms dentro de un event loop de `asyncio`, y el que deja cuando la misma llamada corre con `asyncio.to_thread`. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap03_concurrencia.event_loop_bloqueado
python -m cap03_concurrencia.event_loop_bloqueado
```

1. Compara las dos líneas de cada corrida.
2. Abre `cap03_concurrencia/event_loop_bloqueado.py` y busca la única diferencia entre las dos versiones, en la función `informe()`.
3. Compara la primera cifra con la del laboratorio, con el informe a los 350 ms y la llamada de 500 ms.

**Qué observar:** en la máquina del autor, el hueco más largo entre dos latidos es de 549 ms cuando la llamada corre en el hilo del loop y de 115 ms con `asyncio.to_thread`. El primero es el que predice el laboratorio, 550 ms: el último latido fue a los 300 ms y el siguiente no pudo llegar hasta que la llamada terminó, a los 850. El segundo es apenas el latido normal de 100 ms, más unos 15 ms de la resolución del reloj de Windows. La única diferencia en el código es una línea: `llamada_bloqueante()` contra `await asyncio.to_thread(llamada_bloqueante)`. Entre corridas, la primera cifra varía unos milisegundos.

## `async` y `await` en Python, C# y Rust

Programar un event loop con *callbacks* es incómodo: cada operación que espera parte el código en dos, la parte de antes y la función que corre después, y con cinco esperas seguidas el código se vuelve una escalera de funciones anidadas. Las palabras **`async`** y **`await`** resolvieron eso. Una función marcada con `async` es una **corrutina** (*coroutine*): una función que se puede pausar a la mitad y retomar después. Dentro de ella, `await` dice «aquí espero; mientras tanto, que el event loop atienda otra cosa». El código se lee de arriba hacia abajo, como si fuera secuencial, y por debajo es un event loop.

C# fue el que popularizó la sintaxis, en su versión 5.0, de 2012. Python la adoptó en la versión 3.5, de 2015 (PEP 492), sobre el módulo `asyncio`, que había llegado en la 3.4. JavaScript la tiene desde 2017 y Rust desde la versión 1.39, de noviembre de 2019. El mismo caso, buscar un pedido y su pago, en los tres:

```
async def ver_pedido(pedido_id: int) -> dict:
    pedido = await repositorio.buscar(pedido_id)       # espera a la base de datos
    pago = await pasarela.consultar(pedido["pagoId"])  # espera a Pasarela Ejemplo
    return {**pedido, "pago": pago}
```

```
async Task<Pedido> VerPedido(int pedidoId) {
    var pedido = await repositorio.Buscar(pedidoId);
    var pago = await pasarela.Consultar(pedido.PagoId);
    return pedido with { Pago = pago };
}
```

```
async fn ver_pedido(pedido_id: u64) -> Result<Pedido, Error> {
    let pedido = repositorio.buscar(pedido_id).await?;
    let pago = pasarela.consultar(pedido.pago_id).await?;
    Ok(Pedido { pago: Some(pago), ..pedido })
}
```

Se leen casi igual, y por debajo difieren: C# reparte las continuaciones en un pool de hilos, `asyncio` corre en un solo hilo, y en Rust el event loop lo pone una biblioteca, el *runtime* (la más usada es Tokio, que usa varios hilos). La idea común: muchas tareas que esperan, pocos hilos que trabajan.

`async` tiene un costo que se conoce como el problema de las **funciones de colores** (*function coloring*), por un artículo de Bob Nystrom de 2015: una función `async` solo se puede esperar desde otra función `async`, así que la marca se contagia hacia arriba por todo el programa, y una función normal que se bloquea, llamada desde una `async`, congela el loop sin avisar. Es exactamente el error de la práctica anterior, y es fácil cometerlo con una biblioteca que no es asíncrona. Por eso los frameworks asíncronos de Python, como FastAPI, documentan qué pasa si un manejador se declara con `def` en lugar de `async def`: lo corren en un hilo aparte para que no bloquee. El capítulo 8 vuelve sobre eso con el mismo endpoint en varios frameworks.

## Goroutines y canales en Go

Go, que Google presentó en 2009, metió la concurrencia en el lenguaje. Una **goroutine** es una función que corre de forma concurrente, y se lanza anteponiendo la palabra `go` a una llamada. Es muy liviana: empieza con una pila de 2 KB que crece si hace falta, y un programa puede tener cientos de miles. El *runtime* de Go las reparte sobre unos pocos hilos del sistema operativo, normalmente uno por núcleo, con un planificador propio: es un modelo **M:N**, M goroutines sobre N hilos, la misma idea de los hilos virtuales de Java. Cuando una goroutine se bloquea esperando a la red, el planificador pone otra en su lugar. El programador escribe código bloqueante, simple de leer, y obtiene concurrencia y paralelismo a la vez.

Para que las goroutines se coordinen, Go ofrece los **canales** (*channels*): tubos con tipo por los que una goroutine manda valores y otra los recibe, esperando si hace falta. La idea viene de los **procesos secuenciales comunicantes** (*Communicating Sequential Processes*, CSP) que Tony Hoare publicó en 1978, y Go la resume en un proverbio: «no te comuniques compartiendo memoria; comparte memoria comunicándote». En lugar de que dos goroutines toquen la misma variable con un cerrojo, una le pasa el dato a la otra por un canal.

*Diagrama: **Goroutines sobre hilos, y un canal.** Abajo, cuatro núcleos de CPU. Encima, cuatro hilos del sistema operativo, uno por núcleo. Encima, el planificador de Go, una franja que reparte decenas de goroutines (círculos pequeños) entre los cuatro hilos; algunas aparecen atenuadas: están esperando a la red y no ocupan ningún hilo. A la derecha, un canal dibujado como un tubo: tres goroutines «cobradoras» toman pedidos del tubo `pedidos` y dejan resultados en el tubo `resultados`, que lee una goroutine final. Arriba, el proverbio: comparte memoria comunicándote.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-4))

El ejemplo clásico es un grupo de trabajadores que reparten una cola: tres goroutines cobran los pedidos de la promoción, tomándolos de un canal.

```
func cobrador(pedidos <-chan int, resultados chan<- string) {
    for id := range pedidos {        // espera el siguiente pedido
        resultados <- cobrar(id)     // mientras espera, la goroutine duerme
    }
}

pedidos, resultados := make(chan int), make(chan string)
for i := 0; i < 3; i++ {
    go cobrador(pedidos, resultados) // podrían ser tres mil
}
```

En Python, lo más parecido son las tareas de `asyncio` con una `asyncio.Queue` como canal: la misma estructura, pero en un solo hilo y con `await` en cada espera. Go la tiene en el lenguaje, con paralelismo real y sin colores en las funciones; Python la tiene en una biblioteca. El lenguaje se aprende en su curso, [Go](https://aaramirez.github.io/go/temario.html); para este capítulo, lo importante es dónde queda Go en el mapa: código que parece secuencial, tareas livianas por miles y todos los núcleos trabajando. Es una de las razones por las que tanta infraestructura de servidores, de Docker y Kubernetes en adelante, está escrita en Go.

> **Laboratorio interactivo: Simulador de carga: sube los usuarios y compara la latencia y la memoria de cada modelo**
>
> Elige cuántas peticiones llegan a la vez, cuánto espera cada una a la base de datos, cuánto calcula y cuántos núcleos hay, y compara cinco modelos: procesos (prefork), pool de hilos, event loop, hilos virtuales y serverless. Mira la latencia típica (p50), la de los peores casos (p95) y la memoria de cada uno. Es un modelo simplificado y simulado; el programa `simulador.py` del proyecto usa las mismas fórmulas y da las mismas cifras.
>
> Se usa en la página: https://aaramirez.github.io/backend/03-concurrencia.html#03-lab-1

Con los valores por defecto (100 peticiones, 50 ms de espera, 5 ms de cálculo, 4 núcleos), el prefork de 16 procesos atiende por tandas y su peor caso llega a 490 ms; el pool de hilos y los hilos virtuales terminan todas en 175 ms; el event loop, que calcula en un solo núcleo, llega a 550 ms, pero con 21 MB de memoria. `python -m cap03_concurrencia.simulador` imprime la misma tabla, y el `README.md` de la carpeta explica de dónde sale cada supuesto de memoria.

## Actores: Erlang, Elixir y Akka

El modelo de **actores** (*actor model*), que Carl Hewitt propuso en 1973, lleva el aislamiento al extremo. Un **actor** es una unidad con su propio estado privado y un **buzón** (*mailbox*). Nadie toca el estado de un actor desde afuera: se le mandan mensajes, y él los procesa de a uno, en orden, cambiando su estado o mandando mensajes a otros actores. Como cada actor procesa un solo mensaje a la vez y su estado no se comparte, no hacen falta cerrojos: las condiciones de carrera desaparecen por diseño.

> **Imagínalo así.** Piensa en una oficina donde cada empleado tiene una bandeja de entrada y un cajón con llave. Nadie abre el cajón de otro: si necesitas que Contabilidad registre un pago, le dejas una nota en su bandeja. Contabilidad lee las notas de a una, en orden, y actualiza su propio cajón. Si un empleado se enferma, su jefe de área lo reemplaza y el reemplazo sigue con las notas pendientes. Cada empleado es un actor, la bandeja es el buzón y el jefe de área es el supervisor.

**Erlang**, creado en Ericsson a partir de 1986 por Joe Armstrong, Robert Virding y Mike Williams para las centrales telefónicas, y liberado como código abierto en 1998, es el ejemplo más conocido. Sus procesos son actores muy livianos que la máquina virtual BEAM reparte entre los núcleos, y se crean por millones. Erlang agregó la idea que lo hizo famoso: **«que se caiga»** (*let it crash*). En lugar de anticipar cada error dentro de cada actor, se deja que el actor falle, y un **supervisor** (*supervisor*), otro actor cuyo único trabajo es vigilar, lo reinicia en un estado conocido. Las bibliotecas de Erlang, llamadas OTP, organizan los actores en árboles de supervisión. **Elixir**, que José Valim presentó en 2012, corre sobre la misma máquina virtual con una sintaxis más moderna, y su framework Phoenix lo trajo al desarrollo web. En la JVM, **Akka** llevó los actores a Scala y Java desde 2009; en 2022 cambió a una licencia comercial, y la comunidad siguió una copia de código abierto bajo la fundación Apache, llamada Pekko.

*Diagrama: **Un actor por pedido, con su buzón y su supervisor.** En el centro, el actor del pedido 59521, una caja con un candado: su estado privado (`creado`) y su buzón, una fila de sobres. A la izquierda, tres remitentes que mandan mensajes a la vez: el servicio de pagos (`pagar`), el de envíos (`enviar`) y un mensaje fuera de orden (`entregar`). El buzón los ordena y el actor los procesa de a uno. Arriba, el supervisor, unido al actor con una línea punteada. Abajo, la historia: `creado` → `pagado` → (el mensaje `entregar` falla: no se puede entregar algo que no se envió; el supervisor restablece el último estado bueno) → `enviado` → `entregado`. A la derecha, la regla: nadie toca el estado de otro; solo mensajes.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-5))

El proyecto trae una versión mínima con `asyncio`: `cap03_concurrencia/actores.py` crea un actor para el pedido 59521, con su buzón y su supervisor. Cinco mensajes llegan en un orden con un error a propósito, `pagar`, `entregar`, `enviar`, `entregar`, y el programa imprime:

```
supervisor: pedido 59521: no se puede «entregar» desde «pagado»; sigue en «pagado»
pedido 59521: creado -> pagado -> enviado -> entregado
```

El actor no se defendió del mensaje fuera de orden: falló, y el supervisor lo dejó en su último estado bueno. Erlang, Elixir y Akka llevan la misma idea a muchas máquinas; la mensajería entre servicios, que se le parece a otra escala, es el tema de la parte 5 del curso.

## Serverless: una función por evento y el arranque en frío

El último modelo saca el servidor del dibujo, al menos para quien escribe el código. En **serverless** (literalmente «sin servidor»; hay servidores, pero no los administras tú), o **funciones como servicio** (*Functions as a Service*, FaaS), escribes una función que atiende un evento (una petición HTTP, un mensaje en una cola, un archivo nuevo) y la plataforma se encarga del resto: crea una **instancia** (*instance*), un entorno aislado con tu código cargado, cuando llega un evento; reutiliza esa instancia para los eventos siguientes mientras siga caliente; crea más si llegan varios a la vez, una por evento simultáneo; y las apaga cuando no hay trabajo. Pagas por invocación y por el tiempo y la memoria que usó cada una. AWS Lambda, de 2014, abrió el camino; Azure Functions y Google Cloud Functions lo siguieron, y Cloudflare Workers usa entornos aislados más livianos, sin un proceso por instancia.

El precio de esa comodidad es el **arranque en frío** (*cold start*). Cuando llega un evento y no hay ninguna instancia libre, la plataforma tiene que crear una: conseguir dónde correrla, descargar el código, arrancar el intérprete, importar las bibliotecas e inicializar lo que la función prepara al empezar (la conexión a la base de datos, por ejemplo). Recién entonces atiende el evento. Las invocaciones siguientes, con la instancia ya caliente, se saltan todo eso.

*Diagrama: **Arranque en frío y en caliente.** Tres participantes: el cliente, la plataforma y una instancia de la función, con el tiempo hacia abajo. ① Llega un evento y no hay instancias. ② La plataforma crea una: prepara el entorno aislado, descarga el código, arranca el intérprete e importa las bibliotecas (un bloque naranja largo, «arranque en frío»). ③ La función atiende el evento y responde. ④ Llega otro evento poco después: la instancia sigue viva y lo atiende enseguida (un bloque verde corto, «en caliente»). ⑤ Pasan minutos sin eventos y la plataforma apaga la instancia. ⑥ El siguiente evento vuelve a pagar el arranque en frío. A la derecha, las cifras medidas en la máquina del autor para la parte local (un proceso nuevo de Python: unos 65 ms; una llamada en caliente: 0,3 µs) y una nota: en una plataforma real se suman la red, el aislamiento y las bibliotecas.* ([ver el diagrama](https://aaramirez.github.io/backend/03-concurrencia.html#03-diagrama-6))

En el proyecto, sin nube ni Docker, `serverless.py` mide la parte del arranque que se puede medir en una computadora (lanzar un proceso nuevo de Python) y simula el resto. En una plataforma real, el arranque en frío suma el entorno aislado, la descarga del código y las bibliotecas, y puede ir de cientos de milisegundos a varios segundos; por eso la simulación usa 250 ms.

Hay remedios: mantener instancias calientes pagándolas aunque no trabajen (la concurrencia aprovisionada de AWS Lambda) o restaurarlas desde una foto de su memoria ya inicializada (SnapStart, para Java). Para el servicio de pedidos, serverless encaja bien en lo que llega por rachas y tolera unos cientos de milisegundos de más (procesar la confirmación de un pago, generar una factura), y menos en lo que tiene tráfico constante y necesita responder siempre rápido. Serverless como arquitectura, con sus ventajas y sus costos para todo un sistema, está en el capítulo 6. Y cómo se despliega una función en una nube real está en [DevOps](https://aaramirez.github.io/devops/temario.html).

### Práctica (en la terminal): Arranque en frío sin nube

Vas a medir cuánto cuesta arrancar una «función» de Python desde cero contra llamarla en un proceso vivo, y a simular cuántos arranques en frío tiene un día de pedidos. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap03_concurrencia.serverless
python -m cap03_concurrencia.simulador --usuarios 1000 --cpu 1
```

1. En la primera salida, compara la mediana en frío con la mediana en caliente.
2. Compara las tres líneas de la simulación: qué pasa con los arranques en frío cuando la plataforma apaga antes las instancias ociosas.
3. En la segunda salida, busca la memoria de la fila serverless y compárala con la del event loop.

**Qué observar:** en la máquina del autor, el arranque en frío tarda unos 65 ms y la llamada en caliente 0,3 µs: más de cien mil veces menos. La simulación, que es igual en todas las máquinas porque usa la semilla 59521, da 296 arranques en frío de 519 si la plataforma apaga las instancias tras 1 minuto sin trabajo (el 57 %), 12 si espera 10 minutos y 3 si espera 30: con poco tráfico, casi todas las invocaciones pagan el arranque. En el simulador de carga, mil peticiones simultáneas en serverless son mil instancias de 128 MB, 128.000 MB reservados, contra 30 MB del event loop; la latencia es buena (301 ms) porque cada una tiene su propio entorno, y eso es justo lo que se paga.

> **En la práctica.** **Dónde vive cada modelo hoy.** Los servidores reales los combinan. Gunicorn, en Python, levanta varios procesos y, con *workers* de Uvicorn, cada uno corre su propio event loop: procesos para el paralelismo, event loop para las esperas. Nginx tiene un proceso por núcleo, cada uno con su bucle de eventos, y Node.js se escala con varios procesos detrás de un balanceador. Tomcat y Jetty usan pools de hilos, y desde Java 21 pueden usar hilos virtuales (Spring Boot los activa con una propiedad). Go y Erlang aprovechan todos los núcleos desde un solo proceso, y AWS Lambda, Azure Functions, Google Cloud Run functions y Cloudflare Workers esconden todo detrás de una instancia por evento. Son ejemplos públicos; la pregunta que decide entre ellos es la del capítulo: ¿esperas o cálculo, y cuánta memoria cuesta cada petición en curso?

## Lo que te llevas

**Elegir el modelo de concurrencia según la carga: muchas esperas cortas o mucho cálculo.** La concurrencia organiza muchas tareas en curso; el paralelismo las ejecuta a la vez en varios núcleos. Un servicio web pasa casi todo su tiempo esperando, y por eso casi todos los modelos son maneras de aprovechar las esperas. Un proceso por petición aísla y usa todos los núcleos, pero cuesta memoria y limita cuántas peticiones hay en curso. Un hilo por petición es más liviano y comparte memoria, con el riesgo de las carreras; en Python, el GIL lo deja esperar en paralelo pero no calcular. El event loop atiende a miles con un solo hilo mientras nadie lo bloquee, y `async` y `await` lo hacen legible a cambio de contagiar su color. Los hilos virtuales de Java y las goroutines de Go esconden el event loop detrás de código que parece secuencial y usan todos los núcleos. Los actores eliminan la memoria compartida y dejan que un supervisor reinicie al que falla. Y serverless le da una instancia a cada evento, a cambio del arranque en frío. En el capítulo siguiente, el servicio de pedidos deja de crecer en un solo archivo y necesita una arquitectura: empieza por el monolito.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre concurrencia y paralelismo?**
  Respuesta: La concurrencia es tener varias tareas en curso que avanzan intercaladas (una forma de organizar el trabajo); el paralelismo es ejecutar varias en el mismo instante, en varios núcleos. Un servidor de un núcleo puede ser muy concurrente sin ningún paralelismo.
- **En la práctica de las mediciones, ¿por qué los hilos aceleraron las esperas y no el cálculo?**
  Respuesta: Porque mientras un hilo espera suelta el GIL y otro puede correr, así que las esperas se solapan; pero para calcular, el GIL deja que un solo hilo ejecute código de Python a la vez. El cálculo solo se aceleró con procesos.
- **¿Qué ventaja tiene un servidor prefork sobre uno de hilos, y qué desventaja?**
  Respuesta: Ventaja: aislamiento (un proceso que falla no arrastra a los demás) y paralelismo real también en Python. Desventaja: cada proceso ocupa mucha memoria y limita cuántas peticiones hay en curso a la vez.
- **¿Por qué una llamada bloqueante de 500 ms dentro de un event loop frena a todas las peticiones, y no solo a la suya?**
  Respuesta: Porque el event loop corre en un solo hilo: mientras la llamada lo ocupa, el bucle no puede atender ningún otro evento. Por eso se manda a otro hilo (`asyncio.to_thread`) o a otro proceso.
- **¿Qué tienen en común los hilos virtuales de Java y las goroutines de Go?**
  Respuesta: Los dos son tareas muy livianas que un planificador de la plataforma reparte sobre unos pocos hilos del sistema operativo (modelo M:N). Cuando una se bloquea esperando, el planificador pone otra en su hilo, así que el código se escribe de forma bloqueante y aun así se atiende a millones.
- **¿Qué es el arranque en frío y cuándo lo paga una función serverless?**
  Respuesta: Es el tiempo de crear una instancia nueva: preparar el entorno, cargar el código, arrancar el intérprete e inicializar. Lo paga la invocación que llega cuando no hay ninguna instancia libre y caliente, por ejemplo después de un rato sin tráfico o en un pico de peticiones simultáneas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son `epoll`, `kqueue` e IOCP, y por qué `select` no alcanzaba para diez mil conexiones?
   Pista: busca «select vs epoll C10K».
2. ¿Qué es la «copia al escribir» (*copy-on-write*) de `fork` y por qué hace que un servidor prefork gaste menos memoria de la que parece?
   Pista: busca «fork copy-on-write prefork memory».
3. ¿Qué es el *work stealing* que usan los planificadores de Go y de Tokio?
   Pista: busca «work stealing scheduler Go runtime».
4. ¿Qué significa que un hilo virtual quede «anclado» (*pinned*) en Java 21, y por qué eso cambió en versiones posteriores?
   Pista: busca «virtual threads pinning synchronized JEP 491».
5. ¿Cómo funciona un árbol de supervisión de OTP y qué estrategias de reinicio ofrece (`one_for_one`, `one_for_all`)?
   Pista: busca «OTP supervision tree restart strategies».

## Para saber más

### Para saber más

- [The C10K problem](http://www.kegel.com/c10k.html) · el texto de Dan Kegel de 1999 que le puso nombre al desafío de atender diez mil conexiones, en inglés
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444) · la propuesta que llevó los hilos virtuales a Java 21, con su motivación y sus límites, en inglés
- [asyncio: Asynchronous I/O](https://docs.python.org/3/library/asyncio.html) · la documentación oficial de asyncio, con to_thread, tareas y colas, en inglés
- [Share Memory By Communicating](https://go.dev/blog/codelab-share) · el artículo oficial de Go sobre goroutines, canales y su proverbio, en inglés
- [Understanding the Lambda execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) · la documentación de AWS Lambda sobre el ciclo de vida de una instancia y el arranque en frío, en inglés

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

---

# Arquitecturas distribuidas

*Tienda Ejemplo crece: más equipos, más pedidos y la necesidad de desplegar pagos sin esperar a que envíos termine lo suyo. Repartir el sistema en servicios resuelve esos problemas y trae otros: la red se cae, las respuestas tardan y los datos dejan de estar de acuerdo al instante. Este capítulo recorre las formas de repartir un backend (SOA y el bus de servicios, microservicios, eventos, CQRS, event sourcing y serverless) con el sistema de pedidos partido en cinco servicios: apaga uno y mira qué se cae, reconstruye el saldo de un pedido desde sus eventos y conoce las ocho falacias que convierten un buen diseño en un monolito distribuido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/06-distribuidas.html.

## Por qué distribuir: equipos, escala y despliegues independientes

El monolito modular del capítulo 4 y el dominio bien protegido del capítulo 5 llevan a Tienda Ejemplo lejos. Pero un día la tienda tiene cuatro equipos tocando el mismo código: uno para pedidos, otro para pagos, otro para envíos y otro para los avisos a las clientas. Cada despliegue es una negociación («no despliegues hoy, que pagos está a medias»), una prueba que falla en envíos frena a todos, y la semana de descuentos el catálogo necesita veinte copias mientras pagos necesita dos. Diego Paz empieza a escuchar la palabra «microservicios» en cada reunión.

> **Imagínalo así.** Un restaurante que se volvió patio de comidas. Antes había una sola cocina; ahora hay cinco locales, cada uno con su cocina, su gente y su horario. La pizzería puede cambiar el menú sin pedirle permiso a la heladería, y si la heladería cierra por mantenimiento, las pizzas siguen saliendo. A cambio, cuando una familia quiere pizza y helado en una sola cuenta, alguien tiene que coordinar dos locales que no comparten caja, y si el mesero que lleva los pedidos se pierde en el pasillo, nadie se entera.

Una **arquitectura distribuida** (*distributed architecture*) reparte el sistema en varios procesos que corren por separado, a menudo en máquinas distintas, y se comunican por la red. Hay tres razones legítimas para pagar ese precio:

- **Equipos independientes.** Melvin Conway observó en 1968 que los sistemas terminan copiando la estructura de comunicación de las organizaciones que los construyen (la **ley de Conway**, *Conway's law*). Si cada equipo es dueño de un servicio, puede decidir, probar y desplegar sin coordinarse con los demás en cada cambio.
- **Escala distinta por parte.** El catálogo puede tener veinte copias y pagos dos, cada uno con la máquina que le conviene.
- **Despliegues y fallas aisladas.** Desplegar notificaciones no toca pagos, y una falla en notificaciones no tiene por qué impedir que Renata pague.

Las tres son razones de **organización y operación**, no de calidad del código. Un sistema distribuido no es más ordenado que un monolito modular: es el mismo orden, pagado con red. La red tarda, se cae y pierde mensajes; una operación que antes era una transacción ahora cruza tres bases de datos; y un error ya no deja una traza de la pila, sino pedazos en cinco registros. El resto del capítulo recorre las formas de repartir y lo que cobra cada una.

## SOA y el bus de servicios empresarial (ESB)

La primera gran ola de sistemas repartidos en las empresas se llamó **arquitectura orientada a servicios** (*service-oriented architecture*, SOA) y tomó fuerza a fines de los noventa y en la década de 2000. La idea era buena y sigue vigente: cada sistema de la empresa (el de clientes, el de facturación, el de inventario) expone sus capacidades como **servicios** con un contrato formal, y las aplicaciones nuevas se arman combinando servicios en lugar de reescribirlo todo. El contrato solía ser un documento WSDL y los mensajes, XML sobre SOAP, que el [capítulo 12](https://aaramirez.github.io/backend/12-antes-de-rest.html) cuenta con sus razones y sus problemas.

Para que tantos sistemas viejos se hablaran, la pieza central de muchas implementaciones fue el **bus de servicios empresarial** (*enterprise service bus*, ESB): un intermediario por el que pasaban todos los mensajes y que hacía mucho trabajo por su cuenta. Enrutaba (este pedido va a este sistema), transformaba (el XML de ventas al formato de facturación), orquestaba (primero esto, después aquello) y aplicaba seguridad. Productos como MuleSoft, IBM Integration Bus u Oracle Service Bus son ejemplos del mercado.

*Diagrama: **El bus inteligente contra los extremos inteligentes.** Dos paneles. A la izquierda, SOA con ESB: cinco sistemas (ventas, pagos, inventario, envíos, avisos) alrededor de un bus grueso en el centro, rotulado «ESB: enruta, transforma, orquesta, aplica reglas», con un equipo de integración dibujado al lado; las reglas de negocio aparecen en dos lugares: en los sistemas y en el bus. A la derecha, microservicios: los cinco servicios del curso, cada uno con su base de datos, conectados por flechas finas directas (HTTP) y por un tubo delgado (un broker de mensajes) rotulado «solo transporta»; las reglas viven solo dentro de cada servicio. Abajo, la frase de Lewis y Fowler: «extremos inteligentes y tubos tontos».* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-1))

El ESB resolvió problemas reales de integración, y su versión moderna sobrevive en las plataformas de integración. Pero en muchas empresas se volvió el cuello de botella: un solo componente central del que dependía todo, administrado por un equipo de integración que tenía que intervenir en cada cambio, y con reglas de negocio repartidas entre los sistemas y el bus. Los patrones de integración que sí siguen siendo valiosos (enrutador, traductor, canal) están en el [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

## Microservicios: un servicio por capacidad de negocio y una base de datos por servicio

En marzo de 2014, James Lewis y Martin Fowler publicaron «Microservices», el artículo que fijó el nombre y sus características. Una **arquitectura de microservicios** (*microservices architecture*) construye una aplicación como un conjunto de servicios pequeños, cada uno en su propio proceso, que se comunican por mecanismos livianos (HTTP o mensajes) y se despliegan de forma independiente. De sus características, tres separan a los microservicios de la SOA con ESB:

- **Organizados por capacidad de negocio** (*organized around business capabilities*), no por capa técnica: un servicio de pagos con su equipo completo, no un «equipo de base de datos» que atiende a todos. Son los contextos delimitados del capítulo 5.
- **Extremos inteligentes y tubos tontos** (*smart endpoints and dumb pipes*): las reglas viven en los servicios; lo que los conecta solo transporta.
- **Gestión descentralizada de los datos**: cada servicio es dueño de sus datos y nadie más entra a su base. El patrón se conoce como **una base de datos por servicio** (*database per service*). Si envíos necesita saber el estado de un pedido, se lo pregunta a pedidos por su API o escucha sus eventos; no lee la tabla `pedidos`.

En Tienda Ejemplo, el sistema queda en cinco servicios: `pedidos`, `pagos`, `inventario`, `envios` y `notificaciones`, más la Pasarela Ejemplo, que es externa. Crear y pagar un pedido pasa por varios: pedidos recibe la orden, le pide a inventario que reserve los productos, le pide a pagos que cobre (y pagos le pide a la pasarela) y, cuando el pago está aprobado, envíos tiene que preparar el paquete y notificaciones tiene que avisarle a Renata.

*Diagrama: **El mapa del sistema de pedidos en microservicios.** Arriba, la web y la app de Tienda Ejemplo entran por un gateway (capítulo 23) al servicio `pedidos`. De `pedidos` salen dos flechas sólidas (llamadas HTTP que esperan respuesta) hacia `inventario` («reservar») y `pagos` («cobrar»), y de `pagos` otra hacia la Pasarela Ejemplo, externa, en gris. De `pedidos` sale también una flecha punteada hacia un broker de mensajes, con el evento `PedidoPagado`, y del broker salen flechas punteadas hacia `envios` y `notificaciones`. Cada servicio tiene su propio cilindro de base de datos; ninguna flecha cruza hacia la base de otro. A la derecha, la leyenda: sólida, «espera la respuesta»; punteada, «avisa y sigue».* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-2))

Cada flecha sólida del mapa es una dependencia en tiempo real: si el servicio de la punta no responde, el que llama tampoco puede terminar. Y las disponibilidades en serie se multiplican, como enseña [Ingeniería de software, cap. 9](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html): si cada pieza está arriba el 99,5 % del tiempo y «crear y pagar» necesita las seis piezas en cadena (pedidos, inventario, pagos, la pasarela, envíos y notificaciones), el total es 99,5 % elevado a la sexta, 97,04 %. Si envíos y notificaciones se enteran por eventos en lugar de responder en el momento, la cadena queda en cuatro piezas y el total sube a 98,01 %. La mitad de la próxima sección sale de ese número.

> **Laboratorio interactivo: El mapa del sistema de pedidos en microservicios: apaga uno y mira qué se cae**
>
> Apaga servicios con un clic (`pedidos`, `pagos`, `inventario`, `envios`, `notificaciones` o la Pasarela Ejemplo) y elige cómo se avisa a envíos y a notificaciones: con llamadas que esperan respuesta o con eventos. El laboratorio marca qué operaciones funcionan, cuáles fallan y cuáles responden dejando eventos pendientes, y calcula la disponibilidad de «crear y pagar un pedido» con cada pieza al 99,5 %. Es simulado y da las mismas cifras que `python -m cap06_distribuidas.mapa`.
>
> Simulado: no hay red, solo el grafo de quién llama a quién. Cada pieza está arriba el 99,5 % del tiempo, un valor de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/backend/06-distribuidas.html#06-lab-1

### Práctica (en la terminal): Apaga servicios y mira qué se cae

Vas a simular el mapa de servicios en los dos modos de comunicación. Necesitas `pedidos-ejemplo` con su entorno virtual, como en el capítulo 1. Desde la raíz del proyecto:

```
# Windows
.venv\Scripts\activate
python -m cap06_distribuidas.mapa --modo sincrono --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar pasarela

# macOS y Linux
source .venv/bin/activate
python -m cap06_distribuidas.mapa --modo sincrono --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar notificaciones
python -m cap06_distribuidas.mapa --modo eventos --apagar pasarela
```

1. Compara la línea de «crear y pagar un pedido» en las dos primeras salidas.
2. Compara la última línea, la de la disponibilidad, en las dos primeras.
3. En la tercera, mira qué operaciones fallan aunque el modo sea con eventos.

**Qué observar:** con notificaciones apagado, el modo síncrono responde `falla no responde notificaciones` y el de eventos, `pendiente responde; quedan eventos para notificaciones`: la compra se completa y el aviso sale cuando el servicio vuelva. La disponibilidad pasa de `97,04 % (6 piezas en serie)` a `98,01 % (4 piezas en serie)`. Con la pasarela apagada, «crear y pagar» y «reembolsar» fallan igual: cobrar necesita una respuesta en el momento, y ningún evento la reemplaza. Para eso están los reintentos y el *circuit breaker* del [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

## Arquitectura orientada a eventos

En la **arquitectura orientada a eventos** (*event-driven architecture*), los servicios se comunican publicando **eventos**: hechos que ya ocurrieron, con nombre en pasado, como `PedidoPagado` o el `PedidoCancelado` del capítulo 5. Quien publica no sabe quién escucha ni espera respuesta; un **broker de mensajes** (*message broker*) guarda el evento y se lo entrega a cada interesado cuando puede recibirlo.

> **Imagínalo así.** La diferencia entre llamar por teléfono y dejar una nota en el tablero de la cocina. La llamada exige que el otro conteste ahora; si no contesta, no pasó nada. La nota queda ahí: el que llegue más tarde la lee y hace lo suyo. Quien la escribió no tiene que saber cuántos la leerán.

El cambio es menos técnico de lo que parece: pedidos deja de decir «envíos, prepará el paquete; notificaciones, mandá el correo» (órdenes a destinatarios que conoce) y pasa a decir «el pedido 59521 se pagó» (un hecho para quien le interese). Mañana, el equipo de datos de Natalia Herrera puede suscribirse al mismo evento para su tablero, sin que nadie toque pedidos. Ese desacople en el tiempo y en el conocimiento es lo que subió la disponibilidad del mapa.

*Diagrama: **El pago del pedido 59521 con eventos.** Cinco participantes arriba: `pedidos`, `pagos`, el broker, `envios` y `notificaciones`, con sus líneas de vida. ① `pedidos` llama a `pagos` y espera: «cobrar 173,70 USD». ② `pagos` responde «aprobado, pago 61561». ③ `pedidos` publica `PedidoPagado {pedidoId: 59521}` en el broker y responde a Renata sin esperar más. ④ El broker entrega el evento a `envios`, que prepara el paquete. ⑤ `notificaciones` está caído: el evento queda guardado. ⑥ Cuando vuelve, el broker se lo entrega y sale el correo. A la derecha, dos fases: «síncrono: Renata espera» (pasos 1 a 3) y «asíncrono: nadie espera» (pasos 4 a 6).* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-3))

Martin Fowler distinguió en 2017, en «What do you mean by Event-Driven?», varias cosas que se esconden bajo el mismo nombre. En la **notificación de evento** (*event notification*), el evento es apenas un aviso («el pedido 59521 se pagó») y quien lo necesita consulta el resto. En la **transferencia de estado por eventos** (*event-carried state transfer*), el evento lleva los datos que los demás necesitan (la dirección, las líneas) para que no tengan que preguntar, a cambio de copias de datos en varios servicios. Las otras dos ideas de su lista, CQRS y event sourcing, tienen secciones propias a continuación.

El precio de los eventos es la **consistencia eventual** (*eventual consistency*): durante un rato, los servicios no están de acuerdo. Pagos ya sabe que el pedido está pagado y envíos todavía no. Si nada más falla, terminan de acuerdo; mientras tanto, el sistema tiene que tolerar ese desfase. La teoría de por qué no se puede tener todo a la vez (el teorema CAP y sus parientes) está en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). El broker con confirmaciones, reintentos y cola de mensajes muertos se construye en el [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html), y Kafka como plataforma de flujos de datos está en [Ingeniería de datos, cap. 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html). Y cuando una operación de negocio cruza varios servicios (cobrar, reservar, y deshacer lo hecho si algo falla), hacen falta las sagas del [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

## CQRS: separar lecturas y escrituras

Bertrand Meyer propuso en 1988, en *Object-Oriented Software Construction*, separar los métodos que cambian el estado (**comandos**) de los que lo consultan (**consultas**): una pregunta no debería cambiar la respuesta. Greg Young llevó esa idea a la arquitectura a fines de la década de 2000 con el nombre **CQRS** (*Command Query Responsibility Segregation*, separación de responsabilidades de comando y consulta): usar **modelos distintos para escribir y para leer**.

La razón es que escribir y leer piden cosas opuestas. Para escribir, el modelo tiene que proteger reglas: el agregado `Pedido` del capítulo 5, que se niega a cancelar un pedido entregado. Para leer, lo que importa es responder rápido preguntas que cruzan muchos datos: «¿cuántos pedidos activos tiene Renata y cuánto pagó en neto?». Forzar al mismo modelo a hacer las dos cosas da agregados llenos de métodos de consulta o consultas que cargan agregados enteros para mostrar dos números.

Con CQRS, el **lado de escritura** recibe comandos, aplica las reglas y registra lo que cambió; el **lado de lectura** mantiene tablas hechas a la medida de cada pantalla, llamadas **proyecciones** (*projections*) o modelos de lectura, que se actualizan a partir de los cambios. En el proyecto, `cap06_distribuidas/cqrs.py` guarda eventos del lado de escritura y un **proyector** arma la tabla `resumen_clientes` del lado de lectura.

*Diagrama: **CQRS con el resumen de Renata.** Dos carriles horizontales. Arriba, el lado de escritura: el comando «cancelar 60234» entra al agregado Pedido, que aplica la regla y produce los eventos `PedidoCancelado` y `ReembolsoEmitido`, guardados en el almacén de eventos. Una flecha punteada baja al proyector, con el rótulo «después, no en la misma operación». Abajo, el lado de lectura: el proyector actualiza la tabla `resumen_clientes` (1042: 2 pedidos, 0 activos, pagado neto 173,70 USD), y la consulta «¿cómo está Renata?» la lee directo, sin reglas. Entre los dos carriles, un reloj con la palabra «desfase»: mientras el proyector no corre, la lectura dice 1 activo y 264,50 USD.* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-4))

El dibujo muestra el costo de inmediato: entre la escritura y la proyección hay un desfase, la misma consistencia eventual de los eventos. La práctica de la sección siguiente lo deja ver con números: después de cancelar el 60234, la lectura sigue diciendo «1 activo, pagado neto 264.50 USD» hasta que corre el proyector, y entonces pasa a «0 activos, 173.70 USD». CQRS también se usa **dentro** de un solo servicio, con comandos, consultas y manejadores separados y una sola base: esa versión, más liviana, está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html). Fowler advierte en su artículo de 2011 que, para la mayoría de los sistemas, CQRS agrega complejidad sin beneficio: conviene en las partes donde lectura y escritura son de verdad muy distintas.

## Event sourcing: guardar los hechos y no solo el estado

La tabla `pedidos` del capítulo 4 guarda el estado actual: el 60234 está `cancelado`. ¿Cuándo se pagó? ¿Hubo un pago rechazado antes? ¿Se reembolsó? Esa historia se perdió en cada `UPDATE`. Martin Fowler describió en diciembre de 2005 la alternativa: **event sourcing** (*event sourcing*, a veces traducido como «abastecimiento de eventos»), guardar como fuente de verdad **la secuencia de eventos** que le pasaron a cada entidad, y obtener el estado **reproduciéndolos** en orden.

> **Imagínalo así.** Una libreta de banco no guarda «saldo: 0»; guarda cada depósito y cada retiro con su fecha. El saldo se calcula sumando las líneas, y si alguien reclama, la libreta muestra exactamente qué pasó y cuándo. Nadie borra una línea equivocada: se agrega otra que la corrige.

El **almacén de eventos** (*event store*) solo agrega: nunca actualiza ni borra. En el proyecto, `cap06_distribuidas/eventos.py` guarda cada evento con el pedido, su versión, el tipo, los datos y la hora, y la historia del 60234 es la del capítulo 5 completa:

```
Pedido 60234: 5 eventos guardados
  v  ocurrido en                 evento               saldo  estado
  1  2026-11-03T18:20:00-05:00   PedidoCreado         90.80  creado
  2  2026-11-03T18:21:10-05:00   PagoRechazado        90.80  creado
  3  2026-11-03T18:22:40-05:00   PagoAprobado          0.00  pagado
  4  2026-11-03T18:30:00-05:00   PedidoCancelado     -90.80  cancelado
  5  2026-11-03T18:31:15-05:00   ReembolsoEmitido      0.00  cancelado
```

El saldo es lo que Renata le debe a la tienda. Después de cancelar es negativo: la tienda le debe 90,80 hasta que sale el reembolso. El estado de cada fila no se guardó en ningún lado: lo calcula `aplicar`, una función pura que recibe el estado anterior y un evento y devuelve el estado siguiente. Reproducir hasta la versión 3 da el pedido tal como estaba a las 18:22:40: **viajar en el tiempo** es gratis.

*Diagrama: **El saldo del pedido 60234 reconstruido evento por evento.** Arriba, cinco tarjetas en fila, una por evento, con su versión y su hora: PedidoCreado (90,80), PagoRechazado (tarjeta), PagoAprobado (billetera), PedidoCancelado y ReembolsoEmitido. Debajo, una línea escalonada del saldo con un punto por evento: 90,80; 90,80; 0,00; −90,80; 0,00, con la línea del cero marcada y la zona negativa sombreada como «la tienda le debe a Renata». Debajo de cada punto, el estado: creado, creado, pagado, cancelado, cancelado. A la derecha, la fórmula: estado = aplicar(aplicar(aplicar(vacío, e1), e2), e3)…* ([ver el diagrama](https://aaramirez.github.io/backend/06-distribuidas.html#06-diagrama-5))

Lo que se gana: una **auditoría completa** por construcción (cada cambio con su hora), la posibilidad de construir proyecciones nuevas desde el pasado (si mañana alguien pregunta cuántos pagos se rechazan antes de aprobarse, la respuesta está en los eventos de los últimos meses) y un encaje natural con CQRS y con los eventos que se publican a otros servicios. El almacén del proyecto, además, usa **control de concurrencia optimista** (*optimistic concurrency control*): agregar un evento exige decir en qué versión estaba el pedido, y si otro proceso escribió antes, falla con `ConflictoDeVersion` en lugar de pisarlo.

Lo que se paga: los eventos son para siempre, así que cambiar su forma obliga a convivir con versiones viejas; reproducir miles de eventos se vuelve lento y aparecen las **instantáneas** (*snapshots*); consultar «todos los pedidos cancelados» necesita una proyección; y borrar datos personales cuando la ley lo exige choca con un registro que nunca borra. Hay bases especializadas en guardar eventos y frameworks que los traen incorporados, como EventStoreDB o Axon en Java, pero muchos equipos empiezan con una tabla que solo crece, como la del proyecto.

> **Laboratorio interactivo: Reconstruye el saldo de un pedido reproduciendo sus eventos**
>
> Elige el pedido 59521 o el 60234 y mueve el deslizador para reproducir sus eventos hasta una versión. El laboratorio aplica cada evento sobre el estado anterior, dibuja el saldo en una línea escalonada y muestra el estado reconstruido: saldo, total debido, pagado y versión. Con el deslizador en una versión anterior, toca «Agregar un evento con la versión vieja» para ver el conflicto de concurrencia. Las cifras son las de `python -m cap06_distribuidas.eventos`.
>
> El saldo es lo que Renata le debe a la tienda: debido menos pagado. Las historias son las de `cap06_distribuidas/eventos.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/06-distribuidas.html#06-lab-2

### Práctica (en la terminal): Reproduce los eventos y mira la lectura vieja

Vas a reconstruir el estado de los dos pedidos desde sus eventos y a ver la consistencia eventual de CQRS. Desde la raíz de `pedidos-ejemplo`, con el entorno virtual activado:

```
python -m cap06_distribuidas.eventos 60234
python -m cap06_distribuidas.eventos 60234 --hasta 3
python -m cap06_distribuidas.eventos 59521
python -m cap06_distribuidas.cqrs
```

1. En la primera salida, sigue la columna del saldo y explica por qué pasa por un número negativo.
2. Con `--hasta 3`, lee la última línea: es el pedido como estaba antes de cancelarse.
3. En la salida de `cqrs`, busca la línea marcada `<- vieja`.

**Qué observar:** el saldo del 60234 va `90.80`, `90.80`, `0.00`, `-90.80`, `0.00`: el pago rechazado no cambia nada y, entre la cancelación y el reembolso, la tienda le debe 90,80 a Renata. Con `--hasta 3` la última línea dice `Estado reconstruido (hasta v3): pagado, saldo 0.00 USD`. El 59521 termina `entregado, saldo 0.00 USD` después de cuatro eventos. En `cqrs`, después de guardar la cancelación y el reembolso, la lectura sigue en `2 pedidos, 1 activo, pagado neto 264.50 USD <- vieja` hasta que el proyector procesa los 2 eventos nuevos y pasa a `2 pedidos, 0 activos, pagado neto 173.70 USD`.

## Serverless (FaaS) como arquitectura

En el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html), serverless apareció como modelo de ejecución: una función que nace con cada evento y el arranque en frío que eso cuesta. Aquí interesa como forma de organizar un sistema. Amazon presentó AWS Lambda el 13 de noviembre de 2014, y le siguieron Azure Functions y Google Cloud Functions. En la **función como servicio** (*Function as a Service*, FaaS), el equipo escribe funciones pequeñas que se disparan por eventos (una petición HTTP, un mensaje en una cola, un archivo nuevo, una hora del día) y el proveedor se ocupa de los servidores, de escalar de cero a miles de copias y de cobrar solo por el tiempo de ejecución.

Como arquitectura, serverless es una arquitectura orientada a eventos llevada al extremo: el sistema de pedidos podría ser una función «crear pedido» detrás de un gateway, otra que se dispara con cada `PedidoPagado` para preparar el envío y otra que manda los avisos. Encaja bien con cargas que suben y bajan mucho (la semana de descuentos) o que pasan horas sin tráfico, y con tareas que reaccionan a eventos. Cobra en tres monedas: el **arranque en frío** (*cold start*) en la primera invocación después de un rato sin uso, los **límites** del proveedor (tiempo máximo por invocación, memoria, conexiones a la base) y la **dependencia del proveedor** (*vendor lock-in*): los disparadores, los permisos y los servicios que rodean a las funciones son de cada nube. Y un sistema hecho de cien funciones tiene todos los problemas de los microservicios multiplicados: cada función es una pieza más que desplegar, observar y entender.

## Las falacias de la computación distribuida y el monolito distribuido

En 1994, L. Peter Deutsch y otros ingenieros de Sun Microsystems reunieron siete suposiciones que todo el que empieza a programar sistemas distribuidos hace sin darse cuenta, y que tarde o temprano le cuestan caro; alrededor de 1997, James Gosling agregó la octava. Son las **falacias de la computación distribuida** (*fallacies of distributed computing*):

1. La red es confiable.
2. La latencia es cero.
3. El ancho de banda es infinito.
4. La red es segura.
5. La topología no cambia.
6. Hay un solo administrador.
7. El costo de transporte es cero.
8. La red es homogénea.

Cada una tiene su versión en Tienda Ejemplo. La red no es confiable: la respuesta de la Pasarela Ejemplo puede perderse después de cobrar, y reenviar el pago sin una clave de idempotencia cobra dos veces ([capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html)). La latencia no es cero: una página que antes hacía cinco llamadas de función ahora hace cinco viajes por la red, y en cadena se suman. La topología cambia: los servicios se mueven de máquina en cada despliegue. Las redes por debajo de HTTP están en el curso [Cómo funciona un telco](https://aaramirez.github.io/telco/).

Ignorar las falacias produce el peor resultado posible, el **monolito distribuido** (*distributed monolith*): un sistema con todos los costos de la distribución y ninguno de sus beneficios. Se reconoce por sus síntomas: servicios que hay que desplegar juntos porque cambiar uno rompe a otro, varios servicios leyendo y escribiendo la misma base de datos, cadenas largas de llamadas síncronas en las que cualquier eslabón caído tumba la operación (el modo síncrono del laboratorio), y equipos que no pueden hacer nada sin coordinarse con otros tres. Es, a la letra, un monolito al que se le agregó la red.

> **Un caso real.** Los casos públicos de empresas que pasaron a microservicios y los de empresas que volvieron atrás cuentan la misma historia desde lados opuestos. Shopify, como se vio en el capítulo 4, eligió un monolito modular en lugar de partir su aplicación. Y varios equipos han contado en conferencias y blogs que unieron servicios que se desplegaban siempre juntos: cuando dos servicios cambian en cada *pull request* y se hablan en cada operación, están pagando la red para comportarse como un módulo. La pregunta que estos casos dejan para Tienda Ejemplo no es «¿monolito o microservicios?», sino «¿qué parte del sistema tiene un equipo, una carga o un ritmo de despliegue tan distinto que vale la pena separarla?». Para la mayoría de las tiendas de su tamaño, la respuesta empieza con pagos y con nada más.

## Lo que te llevas

**Distribuir solo cuando el costo de la red y la consistencia eventual valen la pena.** Repartir un sistema se justifica por equipos que necesitan independencia, partes con escalas distintas y fallas que no deben contagiarse; no hace el código más ordenado. SOA mostró el valor de los servicios con contrato, y el ESB, el riesgo de poner la inteligencia en el tubo. Los microservicios la devolvieron a los extremos: un servicio por capacidad de negocio, con su equipo y su base de datos. Los eventos desacoplan en el tiempo, como mostró la disponibilidad de «crear y pagar», que subió de 97,04 % a 98,01 % al pasar dos avisos a eventos, a cambio de consistencia eventual. CQRS separa el modelo que protege las reglas del que responde preguntas, y event sourcing guarda los hechos, de los que el saldo del 60234 se reconstruye en cualquier momento. Serverless lleva los eventos al extremo. Y las ocho falacias recuerdan que la red no es una llamada de función: quien las ignora construye un monolito distribuido. En el capítulo siguiente, los patrones que se usan dentro de cada servicio: repositorio, Unit of Work, CQRS en pequeño y middleware.

## Pruébate

### Pruébate

- **¿Cuáles son las tres razones legítimas para distribuir un sistema?**
  Respuesta: Equipos que necesitan decidir y desplegar sin coordinarse, partes con necesidades de escala distintas, y fallas o despliegues que no deben afectar al resto. Son razones de organización y operación, no de orden del código.
- **¿Qué diferencia de fondo hay entre un ESB y los «tubos tontos» de los microservicios?**
  Respuesta: El ESB enruta, transforma y orquesta, y suele terminar con reglas de negocio en el bus; en microservicios las reglas viven en los servicios y lo que los conecta solo transporta.
- **¿Por qué la disponibilidad de «crear y pagar» sube al pasar envíos y notificaciones a eventos?**
  Respuesta: Porque dejan de estar en la cadena de piezas que tienen que responder en el momento: de seis piezas en serie al 99,5 % (97,04 %) se pasa a cuatro (98,01 %). Si están caídas, el evento espera.
- **¿Qué es la consistencia eventual y dónde aparece en el capítulo?**
  Respuesta: Que durante un tiempo las partes del sistema no están de acuerdo, y terminan de acuerdo si nada más falla. Aparece entre servicios que se enteran por eventos y entre el lado de escritura y la proyección de CQRS (la lectura «vieja» de 264,50 USD).
- **¿Por qué el saldo del pedido 60234 llega a −90,80?**
  Respuesta: Porque después de cancelar un pedido pagado, el total debido pasa a cero pero lo pagado sigue en 90,80: la tienda le debe el dinero a Renata hasta que el evento ReembolsoEmitido lo devuelve.
- **¿Qué síntomas delatan un monolito distribuido?**
  Respuesta: Servicios que se despliegan siempre juntos, varios servicios sobre la misma base de datos, cadenas largas de llamadas síncronas y equipos que no pueden cambiar nada sin coordinarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema CAP y qué agrega PACELC sobre la latencia cuando la red funciona bien?
   Pista: busca «CAP theorem Brewer» y «PACELC Abadi».
2. ¿Qué es la maniobra inversa de Conway (*inverse Conway maneuver*) y cómo se usa al diseñar equipos?
   Pista: busca «inverse Conway maneuver Team Topologies».
3. ¿Cómo se versionan los eventos en un sistema con event sourcing cuando cambia su forma?
   Pista: busca «event versioning upcasting Greg Young».
4. ¿Qué es una malla de servicios (*service mesh*) y qué problemas de la comunicación entre microservicios resuelve fuera del código?
   Pista: busca «service mesh sidecar Istio Linkerd».
5. ¿Cómo se borran datos personales en un almacén de eventos que nunca borra, sin romper su historia?
   Pista: busca «crypto shredding event sourcing GDPR».

## Para saber más

### Para saber más

- [Microservices](https://martinfowler.com/articles/microservices.html) · James Lewis y Martin Fowler (2014), el artículo que fijó el término, en inglés
- [What do you mean by «Event-Driven»?](https://martinfowler.com/articles/201701-event-driven.html) · Martin Fowler (2017) sobre las cuatro ideas detrás de los eventos, en inglés
- [CQRS](https://martinfowler.com/bliki/CQRS.html) · Martin Fowler (2011), con la advertencia de cuándo no usarlo, en inglés
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) · Martin Fowler (2005), en inglés
- [Database per service](https://microservices.io/patterns/data/database-per-service.html) · el patrón explicado por Chris Richardson, en inglés
- [Serverless Architectures](https://martinfowler.com/articles/serverless.html) · Mike Roberts en el sitio de Martin Fowler, ventajas y costos de FaaS, en inglés
- [Fallacies of distributed computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) · las ocho falacias y su historia, en Wikipedia en inglés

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

---

# Lenguajes y frameworks del servidor

*El servicio de pedidos de Diego Paz se podría haber escrito en Java, en C#, en Go o en PHP, y por fuera nadie notaría la diferencia. Este capítulo recorre los ecosistemas del servidor con un mismo endpoint, GET /api/v1/pedidos/{pedidoId}, escrito en una veintena de frameworks: Spring Boot y Quarkus en la JVM, Ktor en Kotlin, ASP.NET Core en el CLR, Express, Fastify, NestJS y Hono en JavaScript, Django, Flask y FastAPI en Python, Laravel, Symfony y Rails, y Go, Rust y Elixir. En cada parada, lo justo del lenguaje para leer el código. Al final, cómo se elige, con cifras de rendimiento medidas en esta máquina y la advertencia de por qué casi nunca deciden solas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/08-frameworks.html.

## Java en la JVM: Spring Boot y Quarkus

Hasta aquí, Diego Paz escribió el servicio de pedidos de Tienda Ejemplo en Python con la biblioteca estándar, para que se viera cada pieza. En un equipo real casi nadie escribe un servidor así: usa un **framework** (*marco de trabajo*), un conjunto de bibliotecas que ya resuelve las partes repetidas y le deja al programador solo lo propio del negocio. Este capítulo es un recorrido por los más usados, con la misma ruta en todos: `GET /api/v1/pedidos/{pedidoId}`, que devuelve el pedido 59521 de Renata Ortiz dentro de `{"data": …}` o un 404 con el sobre de error del curso.

> **Imagínalo así.** Piensa en las cocinas de distintos restaurantes. Una tiene fogones a gas, otra de inducción, otra un horno de leña; los cocineros se llaman chef, jefe de partida o cocinero de línea. Pero en todas hay un lugar donde entra la comanda, alguien que la reparte, una estación que cocina y un pase por donde sale el plato. Quien sabe trabajar en una cocina reconoce las otras en una mañana. Los frameworks son eso: cocinas distintas con el mismo recorrido.

El recorrido que se repite es el que armó el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html): un servidor HTTP que acepta conexiones, un **enrutador** (*router*) que elige el código según el método y la ruta, una cadena de middlewares, el **controlador** (*controller*) o manejador que atiende la petición, y los servicios que recibe por inyección. Cambian los nombres y la sintaxis; el esqueleto no.

*Diagrama: **El esqueleto que se repite en todos los frameworks.** Seis estaciones de izquierda a derecha, unidas por flechas: ① el servidor HTTP acepta la conexión y lee la petición; ② el enrutador elige el manejador por método y ruta; ③ la cadena de middlewares (traza, registro, errores, autenticación); ④ el controlador o manejador convierte los parámetros y llama al caso de uso; ⑤ los servicios, que llegan por inyección; ⑥ la respuesta vuelve por la cadena. Debajo de cada estación, en letra chica, cómo se llama en varios ecosistemas: el servidor es Tomcat o Netty en Java, Kestrel en .NET, el módulo http en Node, Uvicorn o Gunicorn en Python, PHP-FPM, Puma en Ruby; el middleware es filtro en Spring, plug en Phoenix y capa en Axum.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-1))

**Java** compila a **bytecode** (*código de bytes*), un código intermedio que no entiende el procesador sino la **JVM** (*Java Virtual Machine*, máquina virtual de Java). La JVM lo interpreta al principio y, cuando detecta qué partes se ejecutan mucho, las compila a código de máquina mientras el programa corre: es la compilación **JIT** (*just-in-time*, justo a tiempo). Por eso un servicio Java arranca en segundos y llega a su mejor velocidad después de unos minutos de tráfico, el «calentamiento». La JVM también administra la memoria con un **recolector de basura** (*garbage collector*), y desde Java 21 (2023) tiene hilos virtuales, que el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html) explica.

**Spring** nació en 2004 como un contenedor de inyección de dependencias para no depender de los servidores de aplicaciones pesados de la época. **Spring Boot**, de 2014, le agregó configuración automática: con una dependencia y una clase `main`, el programa arranca con un Tomcat incluido. Su forma de trabajar son las **anotaciones** (*annotations*), etiquetas con `@` que el framework lee para decidir qué hacer con cada clase y cada método:

```
@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidosController {
    private final RepositorioPedidos repositorio;

    public PedidosController(RepositorioPedidos repositorio) {   // inyección
        this.repositorio = repositorio;
    }

    @GetMapping("/{pedidoId}")
    public ResponseEntity<?> obtener(@PathVariable long pedidoId) {
        return repositorio.buscar(pedidoId)
            .<ResponseEntity<?>>map(p -> ResponseEntity.ok(Map.of("data", p)))
            .orElseGet(() -> ResponseEntity.status(404).body(
                Sobre.error("pedido-no-encontrado", "No existe el pedido " + pedidoId)));
    }
}
```

`@RestController` marca la clase como controlador, `@GetMapping` es la ruta y `@PathVariable` saca el número de la URL. El repositorio llega por el constructor: Spring lo encuentra entre sus *beans* y lo inyecta. Spring es probablemente el framework de servidor más usado en empresas grandes, con un ecosistema que cubre datos, seguridad, mensajería y lotes.

**Quarkus**, que Red Hat publicó en 2019, apunta a otro problema: los contenedores y las funciones en la nube, donde un servicio que tarda segundos en arrancar y ocupa cientos de megas cuesta dinero. Usa los estándares Jakarta REST y CDI, con anotaciones muy parecidas (`@Path`, `@GET`, `@Inject`), hace en la compilación mucho de lo que Spring hace al arrancar, y puede compilar el servicio a un **binario nativo** con GraalVM, que arranca en milisegundos. El laboratorio de la parada de Go, Rust y Elixir trae los dos fragmentos completos para compararlos.

## Kotlin: Ktor

**Kotlin**, el lenguaje que JetBrains presentó en 2011, también compila para la JVM y puede usar cualquier biblioteca de Java. Es más conciso (sin punto y coma, con tipos que se deducen, sin `null` sorpresa: un `Pedido?` avisa que puede faltar) y es el lenguaje preferido para Android, como cuenta [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html). En el servidor se puede usar con Spring Boot, que lo soporta de primera, o con **Ktor**, el framework de JetBrains cuya versión 1.0 salió en 2018.

Ktor no usa anotaciones: las rutas son llamadas a funciones dentro de un bloque `routing { }`, y el manejador es una **lambda** (una función sin nombre escrita en el lugar):

```
routing {
    get("/api/v1/pedidos/{pedidoId}") {
        val id = call.parameters["pedidoId"]?.toLongOrNull()
        val pedido = id?.let { repositorio.buscar(it) }
        if (pedido == null) {
            call.respond(HttpStatusCode.NotFound,
                Sobre.error("pedido-no-encontrado", "No existe el pedido $id"))
        } else {
            call.respond(mapOf("data" to pedido))
        }
    }
}
```

Lo distintivo está debajo: Ktor se apoya en las **corrutinas** (*coroutines*) de Kotlin, funciones que se suspenden mientras esperan (la base de datos, otro servicio) y liberan el hilo para otra petición. Es el modelo de `async` y `await` del [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html), pero el código se lee como si fuera secuencial. Los middlewares se llaman **plugins** (`install(CallLogging)`), y la inyección se hace a mano o con una biblioteca como Koin. Ktor es pequeño y explícito: se arma lo que se necesita y nada más.

## C# en el CLR: ASP.NET Core

**C#** es el lenguaje principal de **.NET**, la plataforma de Microsoft. Funciona como Java: compila a un código intermedio que ejecuta el **CLR** (*Common Language Runtime*, entorno común de ejecución), con compilación JIT y recolector de basura. Desde 2016 es de código abierto y corre en Windows, Linux y macOS. C# trajo `async` y `await` en 2012, años antes que JavaScript y Python, y su versión del patrón está en casi todas las bibliotecas.

**ASP.NET Core** salió en 2016 como una reescritura completa del ASP.NET de siempre. Trae su propio servidor HTTP, **Kestrel**, y desde .NET 6 (2021) permite escribir un servicio entero en un archivo con las **minimal APIs**:

```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IRepositorioPedidos, RepositorioPedidos>();
var app = builder.Build();

app.MapGet("/api/v1/pedidos/{pedidoId:long}", (long pedidoId, IRepositorioPedidos repositorio) =>
    repositorio.Buscar(pedidoId) is { } pedido
        ? Results.Ok(new { data = pedido })
        : Results.NotFound(Sobre.Error("pedido-no-encontrado", $"No existe el pedido {pedidoId}")));

app.Run();
```

Se leen las tres piezas del capítulo 7 en ocho líneas. `builder.Services` es la raíz de composición, con los ciclos de vida explícitos (`AddSingleton`, `AddScoped`, `AddTransient`). `MapGet` es la ruta, con una restricción de tipo en el patrón (`{pedidoId:long}`). Y la lambda recibe el número de la URL y el repositorio del contenedor, sin que nadie le diga de dónde sale cada uno. Para servicios grandes, ASP.NET Core sigue ofreciendo controladores en clases (`[ApiController]`), y la cadena de middlewares se arma con `app.Use(…)`. Es una de las plataformas con mejor rendimiento en las comparaciones públicas, y su documentación oficial es de las más completas del ecosistema.

## JavaScript y TypeScript: Express, Fastify, NestJS y Hono

**Node.js** ejecuta JavaScript fuera del navegador con el motor V8 de Chrome y un solo hilo con un **bucle de eventos** (*event loop*): mientras una petición espera la base de datos, el mismo hilo atiende otras. El bucle por dentro está en [JavaScript](https://aaramirez.github.io/javascript/temario.html), y qué pasa cuando se bloquea, en el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html). Para el servidor importa una consecuencia: Node rinde muy bien con muchas esperas cortas y muy mal si un manejador calcula mucho sin soltar el hilo.

**Express**, de 2010, es el framework mínimo por excelencia y la base de muchos otros. Una ruta es una función con `req` y `res`; un middleware, una función con `next`:

```
app.get('/api/v1/pedidos/:pedidoId', (req, res) => {
  const pedido = repositorio.buscar(Number(req.params.pedidoId));
  if (!pedido) {
    return res.status(404).json(
      sobreDeError('pedido-no-encontrado', `No existe el pedido ${req.params.pedidoId}`));
  }
  res.json({ data: pedido });
});
```

Su versión 5, publicada en 2024 después de años de espera, por fin atrapa los errores de los manejadores `async`. Express no trae validación, ni inyección, ni estructura: cada equipo elige. Los otros tres son respuestas a esa libertad.

- **Fastify** (2016) mantiene la forma de Express y agrega esquemas JSON por ruta: validan la entrada y permiten serializar la respuesta mucho más rápido. Sus middlewares se llaman *hooks* (`onRequest`, `preHandler`).
- **NestJS** (2017) va al otro extremo: clases con decoradores e inyección por constructor, copiados de Angular. Un `@Controller('api/v1/pedidos')` con un método `@Get(':pedidoId')` se lee casi igual que Spring. Por debajo corre sobre Express o Fastify. Cómo llegó esa forma desde Angular está en [TypeScript, cap. 11](https://aaramirez.github.io/typescript/11-backend.html).
- **Hono** (2021) se construye sobre `Request` y `Response`, las clases estándar de la web, así que el mismo código corre en Node, Deno, Bun y en funciones que se ejecutan en el borde de la red (*edge*), como Cloudflare Workers.

Con **TypeScript**, los cuatro ganan tipos: el parámetro de la ruta, el cuerpo y la respuesta se revisan al compilar. Los tipos generados desde un contrato OpenAPI y tRPC están en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html).

## Python: Django, Flask y FastAPI

**CPython**, el intérprete de Python que casi todos usan, ejecuta el código sin compilarlo a código de máquina, y su **candado global del intérprete** (*global interpreter lock*, GIL) deja que un solo hilo ejecute Python a la vez dentro de un proceso. Para atender muchas peticiones, los servidores de Python corren varios procesos o usan `async`. Entre el servidor y el framework hay un contrato: **WSGI** (*Web Server Gateway Interface*, PEP 333 de 2003 y PEP 3333 de 2010), síncrono, y su sucesor **ASGI** (*Asynchronous Server Gateway Interface*), que agrega `async` y WebSockets.

*Diagrama: **Del servidor al framework en Python.** Dos columnas. A la izquierda, WSGI: abajo, un servidor como Gunicorn o mod_wsgi, que llama a la aplicación una vez por petición y espera que termine; encima, Django y Flask; arriba, la ruta. A la derecha, ASGI: abajo, Uvicorn o Hypercorn, con un bucle de eventos; encima, Starlette; encima, FastAPI, que agrega validación con Pydantic, inyección con `Depends` y OpenAPI; arriba, la ruta. Una flecha marca que Django también habla ASGI desde la versión 3.0. A la derecha, una nota: el analizador de HTTP de Uvicorn puede ser `h11`, escrito en Python, o `httptools`, escrito en C; en las mediciones de este capítulo esa sola diferencia cuadruplicó las peticiones por segundo de una ruta mínima.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-2))

**Django** (2005) es el de «pilas incluidas»: trae ORM, migraciones, autenticación, formularios y un panel de administración que se genera solo a partir de los modelos. La ruta va en `urls.py` y la **vista** (así llama Django al controlador) en `views.py`. **Flask** (2010) es lo contrario, un **micro framework**: rutas con decoradores y poco más; el ORM y la validación se eligen aparte. **FastAPI** (diciembre de 2018) se construye sobre Starlette y Pydantic, y convierte las anotaciones de tipo de Python en validación, documentación OpenAPI e inyección:

```
@app.get("/api/v1/pedidos/{pedidoId}")
async def obtener_pedido(pedidoId: int, request: Request,
                         repo: Annotated[RepositorioEnMemoria, Depends(repositorio)]):
    pedido = repo.buscar(pedidoId)
    if pedido is None:
        cuerpo = sobre_de_error("pedido-no-encontrado", f"No existe el pedido {pedidoId}.",
                                request.state.trace_id)
        return JSONResponse(cuerpo, status_code=404)
    return {"data": pedido}
```

`pedidoId: int` hace que FastAPI rechace `/api/v1/pedidos/abc` antes de llamar a la función. Por defecto lo rechaza con su propio formato (`{"detail": [...]}`), que no es el sobre del curso; el proyecto agrega un `exception_handler` para responder con `entrada-invalida`. Es el tipo de detalle que separa usar un framework de adaptarlo a los lineamientos del equipo. El proyecto trae la misma ruta dos veces: en FastAPI y con la biblioteca estándar, sin framework.

### Práctica (en la terminal): La misma ruta con y sin framework

Vas a instalar FastAPI y Uvicorn solo para este capítulo, levantar las dos versiones en puertos distintos y comparar lo que responden. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la instalación está en el [capítulo 7](https://aaramirez.github.io/backend/07-patrones-del-backend.html)). En una primera terminal, desde la carpeta `pedidos-ejemplo`:

```
pip install -r cap08_frameworks/requisitos.txt
python -m cap08_frameworks.servidor_stdlib
```

En una segunda terminal, con el entorno activado y desde la misma carpeta:

```
# Windows (PowerShell)
$env:PUERTO = "8001"
python -m cap08_frameworks.app_fastapi

# macOS y Linux
PUERTO=8001 python -m cap08_frameworks.app_fastapi
```

En una tercera terminal:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i http://127.0.0.1:8001/api/v1/pedidos/59521
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/abc
curl.exe -i http://127.0.0.1:8001/api/v1/pedidos/abc

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i http://127.0.0.1:8001/api/v1/pedidos/59521
curl -i http://127.0.0.1:8000/api/v1/pedidos/abc
curl -i http://127.0.0.1:8001/api/v1/pedidos/abc
```

1. Compara las dos primeras respuestas: el cuerpo, `Content-Length`, `Content-Type` y las cabeceras de traza.
2. Compara las dos últimas: el código de estado y el `codigo` del error.
3. Abre en el navegador `http://127.0.0.1:8001/docs` y prueba la ruta desde ahí.
4. Detén los dos servidores con Ctrl+C.

**Qué observar:** el pedido es el mismo, con el total `173.70`, pero FastAPI lo manda sin espacios (`Content-Length: 450` contra `494`), con `content-type: application/json` sin `charset` y con las cabeceras en minúsculas (`x-trace-id`), que en HTTP da igual. Con `abc`, la versión sin framework responde `404 ruta-no-encontrada`, porque su expresión regular no la reconoce, y FastAPI responde `422 entrada-invalida` con el detalle `path.pedidoId`: entendió que la ruta existe y que el parámetro no es un entero. La página `/docs` la generó FastAPI con OpenAPI a partir de los tipos, sin escribir una línea; el contrato primero con OpenAPI es el tema del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html).

## PHP: Laravel y Symfony; Ruby: Rails

**PHP** nació en 1995 para incrustar código en páginas HTML y sigue moviendo una parte enorme de la web. Su modelo de ejecución es distinto de todos los anteriores: **no comparte nada** (*shared nothing*) entre peticiones. Cada petición arranca el programa desde cero, lo ejecuta y lo descarta; un administrador de procesos como **PHP-FPM** (*FastCGI Process Manager*) mantiene un grupo de procesos listos. Es un modelo simple y robusto (una petición que falla no contamina a las demás), con el costo de rearmar todo en cada petición, que PHP compensa con cachés de código compilado y, desde PHP 8 (2020), un compilador JIT.

**Symfony** (2005) es un conjunto de componentes sueltos (enrutador, contenedor de inyección, HTTP) que también funcionan como framework completo, con rutas declaradas como atributos sobre el método. **Laravel** (2011) se apoya en varios de esos componentes y agrega convenciones fuertes, un ORM propio (Eloquent, del estilo Active Record del [capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html)) y un contenedor de servicios que inyecta por el tipo del parámetro:

```
class PedidosController extends Controller
{
    public function __construct(private RepositorioPedidos $repositorio) {}

    public function show(int $pedidoId): JsonResponse
    {
        $pedido = $this->repositorio->buscar($pedidoId);
        if ($pedido === null) {
            return response()->json(
                Sobre::error('pedido-no-encontrado', "No existe el pedido {$pedidoId}"), 404);
        }
        return response()->json(['data' => $pedido]);
    }
}
```

**Ruby on Rails** (2004) es el que popularizó la **convención sobre configuración** (*convention over configuration*): si el controlador se llama `PedidosController` y la ruta dice `resources :pedidos`, Rails los une sin que nadie lo escriba. La historia de cómo Rails cambió la forma de hacer aplicaciones web está en [Aplicaciones web, cap. 3](https://aaramirez.github.io/aplicaciones-web/03-soluciones-del-servidor.html). Ruby corre sobre **Rack**, el contrato entre servidores y aplicaciones del que vienen los middlewares del capítulo anterior, y en Rails casi no se usa inyección de dependencias: las clases se nombran directamente y el modelo es Active Record. A cambio, un equipo pequeño construye mucho en poco tiempo, que es justo lo que Rails promete.

## Go (net/http, Gin, Echo), Rust (Axum) y Elixir (Phoenix)

Los tres lenguajes de esta parada tienen modelos de concurrencia propios, y el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html) los explica a fondo.

**Go** compila a un **binario nativo** (un solo archivo ejecutable, sin máquina virtual ni intérprete) que arranca en milisegundos. Sus **goroutines** son hilos livianos que el propio Go reparte entre los núcleos, así que un servidor atiende cada petición en su goroutine sin pensar en `async`. Lo notable para el backend es la biblioteca estándar: `net/http` alcanza para un servicio en producción, y desde Go 1.22 (febrero de 2024) su enrutador entiende el método y los comodines, que antes exigían un framework:

```
mux := http.NewServeMux()
mux.HandleFunc("GET /api/v1/pedidos/{pedidoId}", func(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.Atoi(r.PathValue("pedidoId"))
	pedido, ok := repo.Buscar(id)
	if err != nil || !ok {
		w.WriteHeader(http.StatusNotFound)
		json.NewEncoder(w).Encode(sobreDeError("pedido-no-encontrado", "No existe el pedido"))
		return
	}
	json.NewEncoder(w).Encode(map[string]any{"data": pedido})
})
```

**Gin** (2014) y **Echo** (2015) agregan un contexto con atajos (`c.JSON`, `c.Param`), grupos de rutas y middlewares listos. En Go, la inyección se hace a mano, con un `struct` que guarda las dependencias: la cultura del lenguaje desconfía de la magia. El lenguaje se aprende en [Go](https://aaramirez.github.io/go/temario.html).

**Rust** también compila a binario nativo, sin recolector de basura: el compilador decide cuándo liberar cada dato gracias a su sistema de **propiedad** (*ownership*), y rechaza en la compilación los accesos que en otros lenguajes serían errores en producción. **Axum** (2021), del equipo de Tokio, el entorno asíncrono más usado en Rust, escribe el manejador como una función `async` cuyos parámetros son **extractores**: `Path(pedido_id): Path<u64>` saca el número de la URL y `State(repo)` el estado compartido, y si el tipo no coincide, el programa no compila. Los middlewares son capas de la biblioteca Tower. El lenguaje está en [Rust](https://aaramirez.github.io/rust/temario.html).

**Elixir**, que José Valim creó en 2012, corre en la **BEAM**, la máquina virtual de Erlang, pensada en los años ochenta para centrales telefónicas que no podían caerse. Cada petición es un **proceso** liviano de la BEAM (no del sistema operativo), aislado de los demás, y si uno falla, un supervisor lo reinicia. **Phoenix** (1.0 en 2015) arma la petición como una tubería de **plugs**, funciones que reciben la conexión (`conn`) y devuelven otra, y su LiveView mantiene la interfaz del navegador actualizada desde el servidor por una conexión abierta.

El laboratorio pone los veintiún fragmentos lado a lado.

> **Laboratorio interactivo: Comparador: `GET /pedidos/{id}` en cada framework, con líneas de código y rendimiento**
>
> Elige un framework y lee su versión de la ruta, con el lenguaje, dónde corre y desde cuándo existe. A la derecha, las líneas de cada fragmento, ordenadas, y las peticiones por segundo de los cinco que se midieron en esta máquina. Compara Python sin framework con FastAPI, y Node sin framework con Express: ¿cuánto cuesta lo que agrega el framework?
>
> El mismo `GET /api/v1/pedidos/{pedidoId}`, con el 404 en el sobre del curso. Los fragmentos son para leer: suponen un repositorio y un ayudante `sobre de error` ya escritos. Las líneas se cuentan sin las vacías ni los comentarios.
>
> Medido el 2 de diciembre de 2026 en una laptop con Windows 11 y 12 núcleos lógicos, con `cap08_frameworks/carga.py` (4 clientes, 10 s, mediana de 3 corridas después de calentar). El medidor en Python pone un techo cerca de 10.000: Go, Node y Express lo tocan. Los demás frameworks no se midieron aquí.
>
> Se usa en la página: https://aaramirez.github.io/backend/08-frameworks.html#08-lab-1

## Cómo elegir: equipo, ecosistema, rendimiento y lo que ya opera la empresa

Con veinte opciones, la pregunta obvia es cuál es la mejor. La respuesta honesta es que casi nunca es una pregunta técnica, y que el rendimiento, el criterio que más se discute, es el que menos decide.

> **Imagínalo así.** Elegir un framework se parece a elegir el idioma de trabajo de una oficina nueva. Que uno sea más preciso o más rápido de escribir importa poco si nadie en el equipo lo habla, si los proveedores no lo entienden o si la oficina de al lado ya trabaja en otro y hay que coordinarse todos los días.

Primero, las cifras, con todas sus advertencias. Diego midió la ruta del pedido 59521 en esta máquina, una laptop con Windows 11 y 12 núcleos lógicos, el 2 de diciembre de 2026, con el medidor del proyecto (`cap08_frameworks/carga.py`): 4 clientes durante 10 segundos, después de calentar, y la mediana de tres corridas. Los cinco servidores devolvían el mismo JSON desde memoria, sin base de datos, para medir el framework y no SQLite.

*Diagrama: **Peticiones por segundo medidas en esta máquina.** Barras horizontales, de mayor a menor: Go net/http 9.590, Node sin framework 8.785, Express 5.1 8.217, Python sin framework (`http.server`) 4.491 y FastAPI con Uvicorn 983. Una línea punteada vertical cerca de 10.000 marca el techo del medidor: las tres primeras barras lo tocan, así que su diferencia real no se ve. Debajo, tres barras más claras para FastAPI con cambios: con el analizador `httptools`, unas 1.400; además con un middleware ASGI puro en lugar del decorador, unas 2.400; y una ruta mínima sin middleware (también con `httptools`), unas 4.200. Al pie: medido el 2 de diciembre de 2026 en una laptop con Windows 11 y 12 núcleos lógicos, mediana de tres corridas de 10 s con 4 clientes; la máquina compartía la CPU con otros procesos, así que las cifras varían de una corrida a otra.* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-3))

Tres lecciones salen de ahí, y valen más que los números. La primera: **el medidor también se mide**. El cliente de carga está escrito en Python y corre en la misma máquina, así que no puede pedir más de unas 10.000 respuestas por segundo; Go, Node y Express llegaron a ese techo, y la herramienta ya no los distingue. Para eso existen medidores como wrk, oha o k6, y comparaciones públicas como las rondas de **TechEmpower**, que miden cientos de frameworks en máquinas dedicadas con pruebas de serializar JSON, una consulta, varias consultas y otras.

La segunda: **lo que se mide es la pila completa, no el framework**. FastAPI salió más lento que Python sin framework, al revés de lo que dice su fama. No es un error: en Windows, `pip install uvicorn` usa un analizador de HTTP escrito en Python (`h11`); con `httptools`, escrito en C, la misma aplicación subió de unas 980 a unas 1.400 peticiones por segundo. El middleware de traza escrito con `@app.middleware("http")` también costaba: reescrito como middleware ASGI puro, llegó a unas 2.400. Y FastAPI valida cada parámetro y serializa con Pydantic, trabajo que `http.server` no hace. La fama de FastAPI viene de otro escenario: muchas peticiones que esperan a la base de datos o a otros servicios, donde `async` deja atender a otras mientras tanto. Esta prueba no espera nada.

La tercera: **en un servicio real, el framework rara vez es el cuello de botella**. La ruta del capítulo 7 hace una consulta a SQLite en cada petición; en producción serían una o varias consultas a una base en otra máquina, a uno o dos milisegundos cada una. Frente a eso, la diferencia entre 1.000 y 9.000 peticiones por segundo en una ruta vacía se diluye. Antes de cambiar de framework por rendimiento, conviene medir dónde se va el tiempo de verdad: casi siempre está en las consultas ([capítulo 9](https://aaramirez.github.io/backend/09-persistencia.html)) y en las llamadas a otros servicios.

### Práctica (en la terminal): Mide tú mismo las dos versiones de la ruta

Vas a medir con el medidor del proyecto las dos versiones de la práctica anterior. Necesitas los dos servidores corriendo, el de la biblioteca estándar en el puerto 8000 y el de FastAPI en el 8001. En otra terminal, con el entorno activado y desde la carpeta `pedidos-ejemplo`:

```
python -m cap08_frameworks.carga http://127.0.0.1:8000/api/v1/pedidos/59521 --segundos 10 --clientes 4
python -m cap08_frameworks.carga http://127.0.0.1:8001/api/v1/pedidos/59521 --segundos 10 --clientes 4
python -m cap08_frameworks.carga http://127.0.0.1:8001/api/v1/pedidos/59521 --segundos 10 --clientes 1
```

1. Corre cada comando dos veces y anota las peticiones por segundo y la latencia mediana.
2. Compara la primera línea con la segunda: misma ruta, mismo JSON, mismo medidor.
3. Compara la segunda con la tercera: el mismo servidor con un solo cliente.

**Qué observar:** las cifras dependen de tu máquina y de lo que esté corriendo en ella, y cambian de una corrida a otra; no las compares con las de otra computadora. Lo que sí debería repetirse es el orden: en Windows con la instalación del proyecto, la biblioteca estándar suele responder más peticiones por segundo que FastAPI, por las razones de esta sección. Con un solo cliente, las peticiones por segundo de FastAPI bajan poco o nada, pero la latencia mediana cae mucho: con cuatro clientes, las peticiones hacen fila dentro del servidor. Si en macOS o Linux instalaste `uvicorn[standard]`, que trae `httptools`, la distancia se achica.

Con las cifras en su lugar, los criterios que de verdad deciden son estos, más o menos en este orden:

*Diagrama: **Qué pesa al elegir un framework.** Una tabla con cinco criterios en filas y una barra de peso para cada uno, de mayor a menor. El equipo: qué lenguaje saben y a quién se puede contratar. Lo que ya opera la empresa: cómo despliega, monitorea y asegura sus servicios, y qué bibliotecas internas existen. El ecosistema: bibliotecas para la base de datos, la mensajería, la autenticación y los pagos, documentación y comunidad. El tipo de carga: muchas esperas cortas, cálculo pesado, conexiones abiertas o funciones que arrancan en frío. El rendimiento bruto del framework, al final, con la nota «importa en pocos servicios, y se mide con la carga real».* ([ver el diagrama](https://aaramirez.github.io/backend/08-frameworks.html#08-diagrama-4))

- **El equipo.** Un framework que nadie conoce cuesta meses de aprendizaje y errores de principiante en producción. El mejor framework para Tienda Ejemplo es, casi siempre, el que su equipo ya domina.
- **Lo que ya opera la empresa.** Cada servicio nuevo tiene que desplegarse, monitorearse, recibir parches de seguridad y conectarse con la autenticación central. Si la empresa ya sabe hacer todo eso con Java, un servicio en Elixir es un servicio que nadie más sabe operar a las tres de la mañana. Cómo se despliega y se observa está en [DevOps](https://aaramirez.github.io/devops/temario.html).
- **El ecosistema.** ¿Hay un cliente maduro para la base que se usa, para la cola de mensajes, para el proveedor de identidad? ¿La documentación está al día? ¿Se publican parches de seguridad?
- **El tipo de carga.** Muchas conexiones abiertas a la vez favorecen a Phoenix o a Node; el cálculo pesado, a Go, Rust, Java o C#; las funciones que arrancan en frío en la nube castigan a la JVM tradicional y favorecen a Go, Rust o Quarkus nativo.
- **El rendimiento**, medido con la carga real y no con una ruta vacía.

El segundo laboratorio muestra por qué cambiar de framework es menos dramático de lo que parece: las piezas son las mismas.

> **Laboratorio interactivo: Las mismas piezas con otro nombre: controlador, ruta, middleware e inyección en cada framework**
>
> Elige una pieza (la ruta, el controlador, el middleware o la inyección) y mira cómo se llama y cómo se escribe en cada uno de los diecinueve frameworks. Con la lista de abajo puedes resaltar uno y leer sus cuatro piezas juntas. Mira con atención la fila de la inyección: es la que más cambia.
>
> Se usa en la página: https://aaramirez.github.io/backend/08-frameworks.html#08-lab-2

> **Un caso real.** Muchas empresas grandes cuentan en público cómo combinan lenguajes en lugar de elegir uno solo, y casi siempre por las razones de esta sección. En los blogs técnicos de empresas de comercio electrónico y de pagos se repite el mismo patrón: un monolito en Rails, Django o PHP que sigue vivo y produce dinero, servicios nuevos en Java, Kotlin o Go donde la carga lo justifica, y un conjunto acotado de lenguajes «aprobados» para que operación, seguridad y las bibliotecas internas no se multipliquen. Shopify, por ejemplo, sigue construyendo sobre Rails y publica herramientas para mantener ordenado un monolito de ese tamaño; Packwerk, que el capítulo 4 menciona, es una de ellas. La lección para un equipo como el de Diego es la misma: el framework es una decisión de años, y se toma con el equipo y la operación en mente, no con una tabla de rendimiento.

## Lo que te llevas

**Los frameworks cambian; el esqueleto se repite.** Spring Boot y Quarkus en la JVM, Ktor en Kotlin, ASP.NET Core en el CLR, Express, Fastify, NestJS y Hono en Node, Django, Flask y FastAPI en Python, Laravel, Symfony y Rails, Go con o sin Gin y Echo, Axum en Rust y Phoenix en la BEAM: en todos hay un servidor HTTP, un enrutador, una cadena de middlewares, un controlador y servicios que llegan por inyección o a mano. Lo que cambia es el entorno de ejecución que hay debajo (una máquina virtual con JIT, un intérprete con un solo hilo activo, un binario nativo, procesos livianos aislados) y, con él, cómo se atienden muchas peticiones a la vez. Las cifras de rendimiento medidas en esta máquina enseñan más por sus advertencias que por sus números: el medidor tiene techo, se mide la pila completa y no solo el framework, y en un servicio real el tiempo se va en la base de datos. Por eso la elección se hace con el equipo, con lo que la empresa ya sabe operar y con el ecosistema, y el rendimiento se mide al final, con la carga de verdad. En el capítulo siguiente, la parte donde se va ese tiempo: la persistencia.

## Pruébate

### Pruébate

- **¿Qué es la compilación JIT y por qué un servicio Java llega a su mejor velocidad después de unos minutos?**
  Respuesta: La JVM (y el CLR) interpretan el código intermedio al principio y compilan a código de máquina las partes que más se ejecutan mientras el programa corre. Hasta que detecta y compila esas partes, el servicio va más lento: es el calentamiento.
- **¿En qué se diferencia el modelo de PHP con PHP-FPM del de un servidor Node o Java?**
  Respuesta: PHP no comparte nada entre peticiones: cada una arranca el programa desde cero y lo descarta al terminar. Node y Java mantienen un proceso vivo que atiende muchas peticiones y comparte memoria entre ellas.
- **¿Por qué FastAPI respondió menos peticiones por segundo que Python sin framework en la medición del capítulo?**
  Respuesta: Porque se midió la pila completa: Uvicorn usaba un analizador de HTTP escrito en Python (`h11`), el middleware de decorador agregaba trabajo, y FastAPI valida y serializa cada respuesta. Con `httptools` y un middleware ASGI puro la cifra subió mucho. Además, la ruta no esperaba nada, que es donde `async` ayuda.
- **¿Por qué no se puede concluir de la medición que Go es más rápido que Express?**
  Respuesta: Porque los dos llegaron al techo del medidor, que corre en Python en la misma máquina y no puede pedir más de unas 10.000 respuestas por segundo. La herramienta no alcanza a distinguirlos.
- **¿Qué tienen en común un filtro de Spring, un hook de Fastify, un plug de Phoenix y una capa de Axum?**
  Respuesta: Son la misma pieza, el middleware: algo que envuelve al manejador y ve pasar la petición de ida y la respuesta de vuelta, con la posibilidad de cortar la cadena.
- **¿Qué criterio suele pesar más que el rendimiento al elegir un framework, y por qué?**
  Respuesta: El equipo y lo que la empresa ya opera: un framework que nadie conoce o que nadie sabe desplegar, monitorear y parchar cuesta mucho más que la diferencia de rendimiento, que en un servicio real se diluye frente al tiempo de la base de datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la compilación anticipada (*ahead-of-time*, AOT) de GraalVM y qué limitaciones tiene frente a la JVM con JIT, por ejemplo con la reflexión?
   Pista: busca «GraalVM native image reflection configuration».
2. ¿Qué cambia en Python con la versión sin GIL (*free-threaded*) que se viene probando desde Python 3.13, y qué significaría para los servidores WSGI?
   Pista: busca «PEP 703 free-threaded CPython».
3. ¿Qué son las funciones en el borde (*edge functions*) y por qué Hono y otros frameworks se construyen sobre `Request` y `Response` del estándar web?
   Pista: busca «WinterCG» o «WinterTC web-interoperable runtimes».
4. ¿Cómo hace la BEAM para que un proceso que entra en un bucle infinito no congele a los demás?
   Pista: busca «BEAM preemptive scheduling reductions».
5. ¿Qué mide cada prueba de las rondas de TechEmpower (*fortunes*, *plaintext*, *updates*) y por qué la de *fortunes* se considera la más parecida a una aplicación real?
   Pista: busca «TechEmpower test types fortunes».

## Para saber más

### Para saber más

- [TechEmpower Framework Benchmarks](https://www.techempower.com/benchmarks/) · las rondas públicas que comparan cientos de frameworks con las mismas pruebas, en inglés
- [Spring Boot](https://docs.spring.io/spring-boot/index.html) · la documentación oficial, con la configuración automática y los iniciadores, en inglés
- [Minimal APIs overview](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/overview) · la documentación de las minimal APIs de ASP.NET Core, en inglés
- [FastAPI](https://fastapi.tiangolo.com/es/) · la documentación oficial, con tutorial en español
- [Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements) · el artículo oficial sobre los métodos y comodines del enrutador de la biblioteca estándar, en inglés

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

---

# Cachés y trabajos en segundo plano

*El catálogo de Tienda Ejemplo se consulta miles de veces por hora y cambia unas pocas veces al día; el correo de confirmación de un pedido tarda dos segundos en salir y a Renata no le importa si sale ahora o en un minuto. Este capítulo enseña a no repetir trabajo y a no hacer esperar a nadie: dónde guardar copias (en el navegador, en un CDN, en el proceso o en Redis), cómo escribir cuando hay caché, cómo invalidar sin provocar una estampida contra la base, y cómo pasar lo lento a una cola de tareas o a una tarea programada que no se ejecute dos veces cuando hay dos réplicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html.

## Dónde cachear: en el cliente, en un CDN, en el proceso y en Redis

El servicio de pedidos de Diego Paz ya tiene su base de datos, su capa de persistencia y su framework. Funciona. Pero el lunes de una promoción, el registro muestra algo que se repite: el Parlante modelo D (el producto 88) se pidió 4.000 veces en una hora, y las 4.000 veces el servicio fue a la base, armó la misma consulta, recibió la misma fila y devolvió el mismo JSON. El precio de ese parlante cambió una sola vez en toda la semana.

> **Imagínalo así.** Piensa en la librería de un barrio. Cada vez que alguien pregunta «¿cuánto cuesta el diccionario?», el librero podría ir a la bodega, buscar la caja, leer la etiqueta y volver. Pero después de la tercera vez, anota el precio en un papelito pegado a la caja registradora. Responde al instante. El riesgo es evidente: si el precio cambia en la bodega y nadie cambia el papelito, el librero cobra mal. Toda caché es ese papelito: una copia rápida de un dato que vive en otro lugar, con la obligación de actualizarla o tirarla cuando el original cambia.

Una **caché** (*cache*) es una copia de un dato guardada más cerca de quien lo pide, para no volver a calcularlo o a buscarlo. En un backend se cachea lo que se lee mucho y cambia poco: el catálogo, la configuración, el resultado de una consulta costosa. Cada vez que el dato pedido está en la caché es un **acierto** (*hit*); cada vez que no está, un **fallo** (*miss*). La **tasa de aciertos** (*hit ratio*), los aciertos divididos por el total de lecturas, dice cuánto rinde.

Lo primero que hay que decidir es dónde poner la copia. Hay cuatro lugares habituales, del usuario hacia la base:

- **En el cliente.** El navegador o la app guardan las respuestas que el servidor marca como cacheables, con la cabecera `Cache-Control` que se vio en el [capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html) ([RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)). Es la caché más rápida, porque la petición ni sale del dispositivo, y la más difícil de invalidar: una vez que el navegador tiene una copia con `max-age=3600`, el servidor no puede pedirle que la borre.
- **En un CDN.** Una **red de distribución de contenido** (*Content Delivery Network*, CDN), como Cloudflare, Akamai, Amazon CloudFront o Fastly, es una red de servidores repartidos por el mundo que guardan copias de las respuestas públicas cerca del usuario. Sirve para las fotos de los productos, los archivos de la aplicación y el catálogo público. Nunca para un pedido: lo que es de una persona va con `Cache-Control: private`.
- **En el proceso.** Un diccionario en la memoria del propio servicio, o el decorador `functools.lru_cache` de Python. No hay red de por medio, pero cada réplica tiene su copia: si el servicio corre en cuatro réplicas y el precio cambia, hay que avisarles a las cuatro. Sirve para datos pequeños que casi no cambian, como la configuración o la lista de ciudades.
- **En una caché compartida.** Un servidor aparte, a un salto de red, que todas las réplicas consultan. El más usado es **Redis**, un almacén de datos en memoria que Salvatore Sanfilippo publicó en 2009: guarda claves con valores (texto, listas, conjuntos, contadores) y responde en una fracción de milisegundo dentro de la misma red. Antes que él, en 2003, Brad Fitzpatrick había creado **Memcached** para el sitio LiveJournal, más simple y todavía muy usado. En 2024 Redis cambió su licencia a una no abierta, y la Linux Foundation lanzó **Valkey**, una bifurcación con la licencia anterior; en 2025, Redis 8 volvió a ofrecer una licencia abierta, la AGPLv3. Los comandos que usa este capítulo son los mismos en los tres.

*Diagrama: **Dónde cachear, del usuario a la base de datos.** Cinco cajas en fila, de izquierda a derecha: el navegador o la app (caché HTTP, `Cache-Control: max-age`), el CDN (servidores de borde), la caché en el proceso (`lru_cache`, una por réplica), Redis (caché compartida, `GET` y `SET EX`) y la base de datos, la fuente de la verdad. Debajo de cada una, qué conviene guardar ahí (archivos estáticos, el catálogo público, la configuración, `producto:88` y los candados) y quién puede borrarla. La flecha de abajo resume el compromiso: cuanto más a la izquierda, más rápida y más cerca del usuario, pero más difícil de invalidar.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-1))

Estas capas se suman: la foto del parlante puede estar en el navegador y en el CDN, su JSON en Redis y su fila en la memoria de la propia base, que tiene su caché de páginas (está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)). Cada acierto ahorra el trabajo de las capas de su derecha.

Una regla práctica para elegir: cachea lo más cerca del usuario que permita la **frescura** (*freshness*) que el dato necesita. El logo de la tienda puede quedarse un año en el navegador. El catálogo aguanta un minuto desactualizado sin que nadie se queje. El stock de una oferta relámpago, quizá unos pocos segundos. El saldo de un pago, nunca: se lee de la fuente.

> **Laboratorio interactivo: El tiempo de respuesta del catálogo con caché y sin caché, y la tasa de aciertos**
>
> Mueve el tiempo de vida (TTL) de cada clave, lo que tarda la base y el número de productos del catálogo, y mira cómo cambian la tasa de aciertos, el tiempo medio y el percentil 95, minuto a minuto. Prueba un TTL de 0 (sin caché), luego 60 s con 100 productos, y después 10.000 productos con un TTL de 10 s. Fíjate en el primer minuto de cada caso y en el percentil 95.
>
> Simulación con semilla fija: 3.000 visitas al catálogo de Tienda Ejemplo en 10 minutos (5 por segundo). Unos pocos productos se piden mucho y la mayoría casi nunca (una distribución de Zipf, como en casi todos los catálogos). La caché sigue *cache-aside*: si la clave no está o venció, se consulta la base y se guarda con su TTL.
>
> Se usa en la página: https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-lab-1

El laboratorio enseña dos cosas que conviene llevarse. La primera: una caché rinde cuando las lecturas se repiten. En casi todos los catálogos unos pocos productos se llevan la mayoría de las visitas (es la ley de Zipf), y por eso cachear los cien más vistos ahorra mucho más que cachear los diez mil. La segunda: el tiempo medio engaña. Aunque el 90 % de las visitas salga de la memoria, el **percentil 95** (*p95*), el tiempo por debajo del cual queda el 95 % de las peticiones, sigue siendo una consulta completa mientras más del 5 % vaya a la base. Por eso los equipos miran los percentiles, no el promedio.

## *Cache-aside*, *write-through* y *write-behind*

Elegido el lugar, falta decidir quién escribe en la caché y cuándo. Hay tres estrategias clásicas, y la primera es, de lejos, la más usada.

En **cache-aside** (caché al lado), también llamada *lazy loading* (carga perezosa), la caché no sabe nada de la base. Es el código del servicio el que mira primero la caché y, si no encuentra el dato, va a la base y lo guarda para la próxima vez. En el proyecto, `catalogo.py` lo escribe en seis líneas:

```
def leer_cache_aside(cache, base, producto_id, ttl=60):
    guardado = cache.get(f"producto:{producto_id}")
    if guardado is not None:
        return json.loads(guardado)            # acierto: la base ni se entera
    producto = base.producto(producto_id)      # fallo: se consulta la base...
    if producto is not None:
        cache.set(f"producto:{producto_id}", json.dumps(producto), ex=ttl)   # ...y se guarda
    return producto
```

La `cache` del proyecto es una versión mínima de Redis en Python, `CacheTTL`, que vive dentro del proceso. No reemplaza a Redis, que es un servidor compartido por todas las réplicas, pero respeta la semántica de los comandos que se usan aquí, con los mismos nombres: `get` es `GET producto:88`, `set(…, ex=60)` es `SET producto:88 "…" EX 60` (guárdalo 60 segundos) y `delete` es `DEL`. Si tienes Redis o Valkey instalado, el README del capítulo dice cómo repetir lo mismo en `redis-cli`.

*Diagrama: **Cache-aside, paso a paso.** Cuatro participantes: el cliente, el servicio de pedidos, Redis y la base de datos. Arriba, la primera lectura, un fallo: ① el cliente pide `GET /api/v1/productos/88`; ② el servicio pide `GET producto:88`; ③ Redis responde que no existe (en naranja); ④ el servicio consulta la base, que tarda 200 ms; ⑤ recibe la fila; ⑥ la guarda con `SET producto:88 … EX 60`; ⑦ responde `200` con `X-Cache: MISS`. Debajo de la línea punteada, la segunda lectura, un acierto: ⑧ la misma petición; ⑨ `GET producto:88`; ⑩ Redis devuelve el valor (en verde); ⑪ el servicio responde `200` con `X-Cache: HIT`, sin tocar la base. A la derecha, el costo de cada camino.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-2))

Las otras dos estrategias ponen la caché en el camino de las escrituras. En **write-through** (escritura a través), cada vez que el servicio cambia un dato lo escribe en la base y en la caché en la misma operación. La caché está siempre al día, y el primer lector después del cambio ya encuentra el valor nuevo. A cambio, cada escritura cuesta dos, y se llenan de datos que quizá nadie lea. En **write-behind** (escritura por detrás), también llamada *write-back*, el servicio escribe solo en la caché y un proceso aparte pasa los cambios a la base después, en lote. Es la escritura más rápida, y la más arriesgada: si la caché se cae antes de vaciar el lote, los cambios se pierden.

*Diagrama: **Tres estrategias para escribir cuando hay caché.** Tres columnas: *cache-aside* (en verde), *write-through* (en azul) y *write-behind* (en naranja). En cada una, un pequeño esquema con el servicio, la caché y la base y las flechas de lo que se escribe (`DEL` y `UPDATE`; `SET` y `UPDATE`; solo `SET`, y la base «después, en lote»), con sus ventajas y desventajas. La última fila muestra qué ve el lector justo después de cambiar el precio del producto 88 de 79.90 a 74.90: con *cache-aside*, la caché vacía y la base en 74.90; con *write-through*, las dos en 74.90; con *write-behind*, la caché en 74.90 y la base todavía en 79.90.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-3))

Con *cache-aside*, lo correcto al escribir es **borrar** la clave, no actualizarla: `cambiar_precio_invalidando()` hace el `UPDATE` en la base y luego `DEL producto:88`. Si en lugar de borrarla la actualizaras, dos escrituras simultáneas podrían terminar en distinto orden en la base y en la caché, y la caché quedaría con el precio equivocado hasta que venza. Borrar es más seguro: lo peor que puede pasar es que el siguiente lector pague una consulta.

El *cache-aside* lo escribe uno mismo con cualquier cliente de Redis (redis-py, Lettuce, ioredis). El *write-through* y el *write-behind* vienen hechos en cachés que se integran con la base, como Hazelcast o Apache Ignite.

### Práctica (en la terminal): La primera lectura va a la base; la segunda, no

Vas a levantar el servicio del capítulo, pedir dos veces el Parlante modelo D y leer las cabeceras `X-Cache` y `X-Tiempo-Ms`. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el [capítulo 1](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html), y dos terminales abiertas en la carpeta del proyecto. En la primera, deja corriendo el servidor (puerto 8000, o el de la variable `PUERTO`):

```
python -m cap10_caches_y_segundo_plano.servidor
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/productos/88
curl.exe -i http://127.0.0.1:8000/api/v1/productos/88

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/productos/88
curl -i http://127.0.0.1:8000/api/v1/productos/88
```

1. Compara las cabeceras de las dos respuestas.
2. Mira lo que imprimió el servidor en la primera terminal.
3. Espera un minuto y repite el comando una vez más.

**Qué observar:** la primera respuesta trae `X-Cache: MISS` y `X-Tiempo-Ms: 201`: el servicio no encontró la clave, consultó la base (que el proyecto hace tardar 200 ms a propósito) y guardó el resultado. La segunda trae `X-Cache: HIT` y `X-Tiempo-Ms: 0`, con el mismo cuerpo. Pasado el minuto, la clave venció (su TTL era de 60 s) y vuelve a salir `MISS`. Los milisegundos pueden variar en uno o dos según la máquina. Las URL usan `127.0.0.1` y no `localhost` para que Windows no pruebe primero IPv6 y sume una espera que no es del servidor.

## Invalidar: TTL, eventos y el problema de la estampida

Hay una frase que se repite en todos los equipos de backend: «En informática hay solo dos cosas difíciles: invalidar la caché y ponerles nombre a las cosas». Se le atribuye a Phil Karlton, que trabajó en Netscape, y Martin Fowler la recoge en su sitio. **Invalidar** (*invalidate*) es quitar de la caché una copia que ya no coincide con el original, y es difícil porque el original cambia en un lugar y las copias viven en otros.

Hay dos formas básicas, y casi siempre se usan juntas:

- **Por tiempo.** Cada clave se guarda con un **tiempo de vida** (*time to live*, TTL), y al vencer desaparece sola. Es simple y no depende de que nadie se acuerde de nada. Su costo es la **ventana de inconsistencia**: durante el TTL, alguien puede ver el dato viejo. En el proyecto, si alguien cambia el precio directamente en la base sin tocar la caché, la prueba `test_sin_invalidar_la_cache_sirve_el_precio_viejo_hasta_que_vence` muestra que el viejo se sigue sirviendo hasta el segundo 60.
- **Por evento.** Quien cambia el dato avisa, y la clave se borra en ese momento. Puede ser el mismo servicio, con el `DEL` de *cache-aside*, o un mensaje que publica el servicio y escuchan todos los que tienen copias (la mensajería se ve en el [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html)). Es más fresco y más frágil: si un camino de escritura olvida avisar, la copia vieja queda hasta que algo la borre.

Lo habitual es combinar las dos: invalidar por evento cada vez que se puede y poner un TTL de todos modos, como red de seguridad. Si un aviso se pierde, el error dura un minuto y no para siempre.

El TTL trae su propio problema. Imagina que el Parlante modelo D se pide 200 veces por segundo y su clave vence. La siguiente petición no la encuentra y va a la base, que tarda 300 ms. Durante esos 300 ms siguen llegando peticiones, y ninguna encuentra la clave, porque la primera todavía no terminó de recargarla. Todas van a la base: 200 por segundo por 0,3 segundos son 60 consultas idénticas a la vez. Es la **estampida de la caché** (*cache stampede*), también llamada *dog-piling* o, en su forma general, el problema de la **manada atronadora** (*thundering herd*). Con una clave muy popular y una consulta lenta, puede tumbar la base justo cuando la caché debía protegerla.

*Diagrama: **La estampida de la caché.** Dos paneles con la misma línea de tiempo y la clave `producto:88` que vence en t = 0. Arriba, sin protección: cada punto es una petición; las naranjas, que llegan durante los 300 ms de la primera consulta, encuentran la clave vacía y sus flechas se amontonan sobre la base («60 consultas a la vez»); desde los 300 ms vuelve la clave y las verdes aciertan. Abajo, con candado: la primera petición (naranja) gana el candado con `SET candado:producto:88 1 NX EX 5` y es la única que consulta la base; las azules esperan el valor nuevo, y la base recibe una consulta.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-4))

Hay tres defensas conocidas:

- **Un candado** (*lock*), también llamado coalescencia de peticiones. La primera petición que no encuentra la clave toma un candado y recarga; las demás esperan el valor nuevo, o sirven el viejo si todavía lo tienen. En Redis, el candado es una clave con `NX` (solo si no existe) y un TTL corto, para que se libere solo si quien lo tomó se cae: `SET candado:producto:88 1 NX EX 5`. Go tiene esta idea en el paquete `singleflight`, y el artículo de Facebook sobre su uso de Memcached (Nishtala y otros, NSDI 2013) la describe con el nombre de *leases*.
- **La recarga anticipada.** Alguien recarga la clave un poco antes de que venza, y nadie la encuentra vacía. Puede hacerlo una tarea periódica o la misma petición, con una probabilidad que crece al acercarse el vencimiento: es la **expiración temprana probabilística** que Vattani, Chierichetti y Lowenstein analizaron en un artículo de VLDB en 2015.
- **TTL con algo de azar.** Si mil claves se cargaron a la vez con el mismo TTL, vencerán a la vez. Sumarle a cada una unos segundos al azar reparte los vencimientos. Es la misma idea del *jitter* en los reintentos, que se ve en el [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html).

> **Laboratorio interactivo: Una estampida: vence la clave más popular y mira la base de datos**
>
> Mueve las peticiones por segundo y lo que tarda la consulta, y elige la protección: ninguna, un candado o la recarga anticipada. Mira cuántas peticiones van a la base, el pico de consultas simultáneas y cuánto espera en promedio cada petición. Empieza con 200 peticiones por segundo y 300 ms, y duplica cada control por separado.
>
> Simulación determinista, con las mismas reglas que `estampida.py`: las peticiones del Parlante modelo D llegan parejas durante un segundo, la clave `producto:88` vence en t = 0 y cada consulta a la base tarda lo que diga el control.
>
> Se usa en la página: https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-lab-2

### Práctica (en la terminal): La estampida, simulada y con hilos de verdad

Vas a correr la demo del capítulo, que repite la estampida del laboratorio con las mismas reglas y luego la provoca con 50 hilos reales contra la caché y la base lenta del proyecto. Necesitas el proyecto con su entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap10_caches_y_segundo_plano.demo
python -m pytest cap10_caches_y_segundo_plano
```

1. En la salida de la demo, busca el bloque «Estampida simulada» y compara sus tres filas con lo que muestra el laboratorio con 200 peticiones por segundo y 300 ms.
2. Mira el bloque siguiente, «Estampida con 50 hilos de verdad».
3. Abre `cap10_caches_y_segundo_plano/estampida.py` y busca en `con_hilos` la línea con `nx=True`.

**Qué observar:** la simulación da 60 consultas, 60 simultáneas y una espera media de 90 ms sin protección; 1 consulta y 45,75 ms de espera media con candado; 1 consulta y 0 ms con recarga anticipada: las mismas cifras del laboratorio. Con hilos de verdad, los 50 hilos que arrancan a la vez frente a la caché vacía hacen 50 consultas; con el candado, una. La línea con `nx=True` es la que decide quién gana: `set` con `nx` devuelve `True` solo para el primero, como el `SET … NX` de Redis. Las pruebas deberían terminar con `17 passed`.

## Colas de tareas: Sidekiq, Celery, BullMQ y sus equivalentes

Cachear evita repetir trabajo. La otra mitad del capítulo trata de no hacer esperar a nadie por un trabajo que no tiene que estar listo ya. Cuando Renata paga su pedido, el servicio tiene que hacer varias cosas: guardar el pedido, mandarle un correo de confirmación, avisarle a Natalia Herrera, del equipo de datos, que hubo una venta, generar la factura en PDF. Solo la primera tiene que pasar antes de responderle. Las demás pueden pasar un segundo o un minuto después, y si alguna falla, el pedido igual existe.

> **Imagínalo así.** En una pizzería, quien atiende el teléfono no amasa la pizza mientras el cliente espera en la línea. Anota el pedido en un papel, lo cuelga en el riel de la cocina y le dice al cliente «en 30 minutos está». Los cocineros toman los papeles del riel en orden, uno por uno. Si hay mucho trabajo, se suman cocineros; si un horno se apaga, el papel vuelve al riel. El teléfono queda libre para la siguiente llamada.

Una **cola de tareas** (*task queue* o *job queue*) es ese riel. El servicio **encola** (*enqueue*) una tarea, un mensaje con el nombre de la función y sus argumentos, y sigue con lo suyo. Uno o varios **trabajadores** (*workers*), procesos aparte, toman las tareas de la cola y las ejecutan. La cola vive fuera de los dos, normalmente en Redis, en RabbitMQ o en la propia base de datos, para que las tareas sobrevivan a un reinicio y para que muchos trabajadores en muchas máquinas puedan tomarlas.

Cada ecosistema tiene la suya, y se parecen mucho:

| Lenguaje | Cola de tareas | Dónde guarda las tareas |
|---|---|---|
| Ruby | **Sidekiq** (Mike Perham, 2012), antes Resque | Redis |
| Python | **Celery** (2009), RQ, Dramatiq, Huey | RabbitMQ o Redis (Celery), Redis (RQ) |
| JavaScript y TypeScript | **BullMQ**, sucesora de Bull | Redis |
| Java | JobRunr, Quartz, o Spring con una cola de mensajes | una base de datos o un broker |
| C# | Hangfire | SQL Server, PostgreSQL o Redis |
| PHP | las colas de Laravel | Redis, una base de datos o Amazon SQS |
| Go | Asynq, River | Redis (Asynq), PostgreSQL (River) |
| Elixir | Oban | PostgreSQL |

En Celery, una tarea se declara con un decorador y se encola con `.delay()`:

```
@app.task(autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=3)
def enviar_confirmacion(pedido_id, para, total):
    servidor_de_correo.enviar(para, f"Recibimos tu pedido {pedido_id}", ...)

enviar_confirmacion.delay(60234, "renata.ortiz1042@ejemplo.com", "90.80")   # vuelve enseguida
```

Y en BullMQ, con TypeScript, la misma idea con otro nombre:

```
const cola = new Queue('correos', { connection });
await cola.add('enviar-confirmacion', { pedidoId: 60234, total: '90.80' },
               { attempts: 3, backoff: { type: 'exponential', delay: 1000 } });
```

El proyecto trae una versión mínima, `cola_tareas.py`, que vive en la memoria del proceso y lo dice. No sobrevive a un reinicio ni reparte tareas entre máquinas, pero respeta las cuatro reglas que comparten todas las colas de la tabla:

- `encolar()` devuelve enseguida el número de la tarea: quien encola no espera.
- Un trabajador toma la tarea y ejecuta la función registrada con ese nombre (el decorador `@cola.tarea("enviar-confirmacion")` hace lo que `@app.task` en Celery).
- Si la función lanza una excepción, la tarea se **reintenta con espera exponencial** (*exponential backoff*): 1 s, 2 s, 4 s. Así un servidor de correo que se cayó un momento no recibe una lluvia de reintentos.
- Después del último intento fallido, la tarea va a la **cola de muertos** (*dead letter queue*, DLQ), donde espera a que una persona la mire. Nunca se pierde en silencio.

Hay una quinta regla que ninguna cola puede cumplir por ti: **la tarea tiene que poder ejecutarse dos veces sin daño**. Si el trabajador manda el correo y se cae antes de marcar la tarea como hecha, la cola la entrega de nuevo, y Renata recibe dos correos. Casi todas las colas garantizan «al menos una vez», no «exactamente una vez». Cómo se diseña una operación que se puede repetir sin efectos duplicados, la **idempotencia**, es el tema del [capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html).

## Tareas programadas y el cuidado con varias réplicas

Algunas tareas no las dispara una petición, sino el reloj: el reporte de ventas de cada día a las 02:00, la limpieza de las claves de idempotencia vencidas, el recordatorio a quien dejó un carrito abandonado. Son **tareas programadas** (*scheduled jobs*).

La herramienta clásica es **cron**, el planificador de Unix, que lee una tabla con una línea por tarea: `0 2 * * *` significa «a los 0 minutos de las 2, todos los días, todos los meses, cualquier día de la semana». Cada framework tiene su versión: Celery Beat, la anotación `@Scheduled` de Spring, el `schedule` de Laravel, los `node-cron` de Node, y en Kubernetes el objeto `CronJob`, que arranca un contenedor a la hora indicada (los contenedores y Kubernetes están en [DevOps](https://aaramirez.github.io/devops/temario.html)).

El problema aparece al escalar. Mientras el servicio corría en una sola máquina, su cron mandaba el reporte una vez. Pero en el capítulo de arquitecturas distribuidas el servicio pasó a correr en varias réplicas, y cada réplica es una copia exacta, con su propio cron. A las 02:00 despiertan todas, y Diego recibe el reporte de ventas dos, tres o cuatro veces. Con un reporte es una molestia; con «cobrar las suscripciones del mes», es un desastre.

*Diagrama: **Una tarea programada con dos réplicas.** A la izquierda, sin coordinación: la réplica A y la réplica B, cada una con `cron: 0 2 * * *`, mandan a las 02:00 el mismo reporte, y el correo de Diego recibe dos (flechas naranjas). A la derecha, con un turno en la base: las dos intentan insertar la fila `reporte-ventas-diarias`, `2026-10-15T02:00` en la tabla `turnos`, cuya clave primaria es esa pareja; A llega primero y manda el reporte (en verde); B recibe `IntegrityError` y no hace nada. Abajo, otras tres formas de lograr lo mismo: un candado con `SET … NX EX` en Redis, elegir un líder, o un planificador externo como un `CronJob` con `concurrencyPolicy: Forbid`.* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-6))

Hay varias salidas, y todas se reducen a que alguien decida quién corre:

- **Un turno en la base.** Cada réplica intenta insertar una fila con la tarea y su ventana de tiempo, en una tabla donde esa pareja es clave única. Solo la primera lo logra; las demás reciben un error de clave duplicada y no hacen nada. Es lo que hace `programadas.py`, con SQLite. En PostgreSQL, lo mismo se logra con `INSERT … ON CONFLICT DO NOTHING` o con un candado consultivo (`pg_try_advisory_lock`).
- **Un candado en Redis**, como el de la estampida, con un TTL un poco mayor que lo que dura la tarea: `SET tarea:reporte 1 NX EX 600`. Bibliotecas como ShedLock (Java) lo empaquetan.
- **Elegir un líder** (*leader election*): las réplicas acuerdan cuál de ellas es la líder, y solo esa corre el cron. Kubernetes ofrece un objeto `Lease` para eso.
- **Sacar el cron del servicio.** Un planificador externo, uno solo, dispara la tarea: un `CronJob` de Kubernetes con `concurrencyPolicy: Forbid`, que no arranca una ejecución si la anterior sigue corriendo, o el programador de tareas del proveedor de nube.

Y como con las colas, la tarea programada debería ser idempotente de todos modos. Si la réplica que ganó el turno se cae a mitad del reporte, alguien tendrá que volver a correrlo, y es mejor que repetirlo no duplique nada.

> **En la práctica.** Las tareas programadas fallan en silencio: si el cron de las 02:00 no corrió, nadie recibe un error. Por eso se vigila la ausencia de una señal: servicios como Healthchecks.io o Cronitor reciben un aviso cada vez que la tarea termina y alertan si no llega a tiempo, y las herramientas de monitoreo hacen lo mismo con una métrica de «última ejecución exitosa».

## Responder rápido y trabajar después: el correo de confirmación del pedido

Ahora todo junto. Cuando Renata crea un pedido nuevo, el servicio de Diego hace dos cosas: lo guarda y le manda un correo de confirmación. El servidor de correo simulado del proyecto, `correo.py`, tarda 2 segundos por mensaje, que es poco para un proveedor real con un mal día. Si el servicio manda el correo antes de responder, Renata mira un botón girando durante dos segundos por algo que ni siquiera va a leer en ese momento. Y si el servidor de correo está caído, el pedido falla, aunque el pedido en sí estaba perfecto.

La alternativa es **responder rápido y trabajar después**: guardar el pedido, dejar el correo en la cola y responder `201 Created` de inmediato. Un trabajador lo manda cuando puede, y si falla, lo reintenta.

*Diagrama: **Responder rápido y trabajar después.** Cinco participantes: Renata, el servicio de pedidos, la cola de tareas, el trabajador y el servidor de correo. ① Renata envía `POST /api/v1/pedidos`. ② El servicio guarda el pedido 60234. ③ Encola la tarea con `encolar(…)`. ④ Responde `201 Created` (en verde), sin esperar el correo. Debajo de la línea punteada, lo que pasa sin ella: ⑤ el trabajador toma la tarea; ⑥ la manda al servidor de correo, que tarda 2 s; si responde `ConnectionError` (en naranja), ⑦ la tarea vuelve a la cola con reintentos en 1 s, 2 s y 4 s, y tras el último intento va a la cola de muertos. A la derecha, las dos fases: lo que espera Renata (milisegundos) y lo que pasa sin ella (segundos, y puede fallar sin afectar el pedido).* ([ver el diagrama](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html#10-diagrama-5))

El servidor del capítulo hace exactamente eso, y tiene un interruptor para comparar: con la variable `CORREO=sincrono`, manda el correo antes de responder. El cambio en el código es una línea:

```
if correo_sincrono:
    enviar_confirmacion(pedido_id, cliente["email"], total)       # Renata espera 2 s
else:
    cola.encolar("enviar-confirmacion", pedido_id=pedido_id,      # Renata no espera
                 para=cliente["email"], total=total)
```

El proyecto simplifica un detalle. En un servicio de verdad, el pedido va a la base y la tarea a Redis o RabbitMQ, y entre una escritura y la otra el proceso se puede caer: si cae después de guardar el pedido, el correo nunca sale. El patrón que lo resuelve, la **bandeja de salida transaccional** (*transactional outbox*), guarda la tarea en la misma transacción que el pedido y la publica después; se ve en el [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html).

### Práctica (en la terminal): El mismo pedido con el correo en la cola y con el correo antes de responder

Vas a crear un pedido nuevo de Renata dos veces, una con el servidor en su modo normal y otra con `CORREO=sincrono`, y a medir cuánto tarda cada respuesta. Necesitas el proyecto con su entorno virtual activado y dos terminales en la carpeta `pedidos-ejemplo`. En la primera, levanta el servidor en su modo normal:

```
python -m cap10_caches_y_segundo_plano.servidor
```

En la segunda, crea el pedido 60234 de Renata, una Cafetera modelo A y una Olla modelo E, y mide el tiempo:

```
# Windows (PowerShell)
curl.exe -s -o NUL -w "%{http_code} %{time_total}`n" -X POST http://127.0.0.1:8000/api/v1/pedidos -H "Content-Type: application/json" -d '{\"clienteId\": 1042, \"lineas\": [{\"productoId\": 40, \"cantidad\": 1}, {\"productoId\": 61, \"cantidad\": 1}]}'

# macOS y Linux
curl -s -o /dev/null -w "%{http_code} %{time_total}\n" -X POST http://127.0.0.1:8000/api/v1/pedidos -H "Content-Type: application/json" -d '{"clienteId": 1042, "lineas": [{"productoId": 40, "cantidad": 1}, {"productoId": 61, "cantidad": 1}]}'
```

1. Anota el código y el tiempo, y mira la primera terminal durante unos segundos.
2. Detén el servidor con Ctrl+C y vuelve a levantarlo en modo síncrono: en PowerShell, `$env:CORREO="sincrono"` y luego el mismo comando de antes; en macOS y Linux, `CORREO=sincrono python -m cap10_caches_y_segundo_plano.servidor`.
3. Repite el pedido desde la segunda terminal y compara los tiempos. Al terminar, en PowerShell, borra la variable con `Remove-Item Env:CORREO`.

**Qué observar:** en el modo normal, la respuesta es `201` en unas centésimas de segundo, y el servidor imprime `correo en la cola en 0 ms`; unos 2 segundos después aparece la línea `[correo] enviado a renata.ortiz1042@ejemplo.com: «Recibimos tu pedido 60234»`. En el modo síncrono, la misma respuesta tarda unos 2,2 s (`201 2.218114` en esta máquina) y el registro dice `correo enviado en 2001 ms`. El pedido es el mismo; lo único que cambió es quién espera al servidor de correo: Renata o el trabajador. El primer pedido nuevo es siempre el 60234 (90.80 USD), porque la numeración vuelve a empezar cada vez que reinicias el servidor.

¿Qué conviene mandar a la cola? Lo que el usuario no necesita para seguir. El cobro con la Pasarela Ejemplo, normalmente sí lo necesita; el correo, la factura en PDF, el aviso al equipo de datos o el redimensionado de una foto, no. Cuando el resultado tarda pero el usuario sí lo espera, como un reporte grande, la API puede responder `202 Accepted` con una dirección para consultar cómo va: es el patrón del [capítulo 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

> **Un caso real.** Las tiendas en línea grandes llevan esta idea al extremo en un Black Friday. Dentro de la petición pasa solo lo imprescindible para no vender dos veces el mismo producto: reservar el stock y aceptar el pago. Todo lo demás (correos, factura, aviso a la bodega, puntos de fidelidad, métricas) se encola, y si los trabajadores se atrasan, la cola crece unos minutos y se vacía cuando baja el tráfico, sin que ningún cliente vea un error. El catálogo se sirve casi entero desde el CDN y desde Redis, con los productos de la promoción recargados antes de que empiece, para que la estampida de las 00:00 no llegue a la base. Y los equipos lo ensayan con semanas de anticipación, simulando la carga esperada.

## Lo que te llevas

**Cache-aside y trabajo diferido a una cola.** El problema era repetir trabajo y hacer esperar a la gente. Una caché guarda una copia de lo que se lee mucho y cambia poco, en el lugar más cercano al usuario que permita la frescura que el dato necesita: el navegador, un CDN, la memoria del proceso o una caché compartida como Redis. La estrategia más usada es *cache-aside*: el código mira la caché, si no está va a la base y la guarda con un TTL, y al escribir borra la clave. Invalidar combina el TTL como red de seguridad con los avisos por evento, y una clave muy popular necesita protección contra la estampida: un candado con `SET NX`, la recarga anticipada o algo de azar en el TTL. Lo que el usuario no necesita para seguir se encola: un trabajador lo hace después, con reintentos y cola de muertos, y la tarea tiene que poder repetirse sin daño. Y una tarea programada en varias réplicas necesita que alguien decida quién la corre. En el capítulo siguiente, el servicio aprende a saber quién le está hablando.

## Pruébate

### Pruébate

- **¿Por qué el pedido de Renata nunca debería guardarse en un CDN, y qué cabecera lo impide?**
  Respuesta: Porque un CDN es una caché compartida: lo que guarda se le puede servir a otra persona. Las respuestas de una sola persona van con `Cache-Control: private` (o `no-store` si no deben guardarse en ningún lado).
- **Con *cache-aside*, ¿por qué al cambiar un precio se borra la clave en lugar de actualizarla?**
  Respuesta: Porque dos escrituras simultáneas podrían terminar en distinto orden en la base y en la caché, y la caché quedaría con el valor equivocado hasta que venza. Borrar es más seguro: lo peor que pasa es que el siguiente lector pague una consulta.
- **¿Cuál es el riesgo de *write-behind* que no tienen las otras dos estrategias?**
  Respuesta: Que los cambios viven un tiempo solo en la caché: si la caché se cae antes de pasarlos a la base, se pierden. Además, mientras tanto la base tiene el valor viejo.
- **Con 200 peticiones por segundo y una consulta de 300 ms, ¿cuántas consultas provoca la estampida sin protección, y cuántas con un candado?**
  Respuesta: 60 sin protección (todas las que llegan durante los 300 ms de la primera consulta) y 1 con candado, a cambio de que las demás esperen el valor nuevo.
- **¿Por qué una tarea de la cola tiene que poder ejecutarse dos veces sin daño?**
  Respuesta: Porque casi todas las colas garantizan entregarla al menos una vez, no exactamente una vez: si el trabajador la hace y se cae antes de confirmarla, la cola se la entrega a otro.
- **¿Qué pasa con un cron de las 02:00 cuando el servicio corre en tres réplicas, y cómo se evita?**
  Respuesta: Corre tres veces, una por réplica. Se evita con un turno o un candado compartido (una fila con clave única en la base, `SET … NX` en Redis), eligiendo un líder o sacando el cron a un planificador externo único.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué política usa Redis para decidir qué claves borrar cuando se llena la memoria, y qué diferencia hay entre LRU y LFU?
   Pista: busca «Redis maxmemory-policy allkeys-lru allkeys-lfu».
2. ¿Qué hacen las directivas `stale-while-revalidate` y `stale-if-error` de `Cache-Control`, y en qué se parecen a la recarga anticipada?
   Pista: busca «[RFC 5861](https://www.rfc-editor.org/rfc/rfc5861)».
3. ¿Qué es el hashing consistente y por qué lo usan los clientes de Memcached para repartir las claves entre varios servidores?
   Pista: busca «consistent hashing Karger 1997».
4. ¿Qué garantías de persistencia ofrecen las opciones RDB y AOF de Redis, y qué se pierde si el servidor se apaga de golpe?
   Pista: busca «Redis persistence RDB AOF».
5. ¿Qué significan los cinco campos de una línea de cron y qué pasa con una tarea de las 02:30 el día que se cambia la hora por el horario de verano?
   Pista: busca «crontab format» y «cron daylight saving time».

## Para saber más

### Para saber más

- [Caching patterns](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) · el capítulo del documento técnico de AWS sobre cache-aside, write-through y el TTL con Redis, en inglés
- [SET](https://redis.io/docs/latest/commands/set/) · la documentación oficial del comando de Redis, con sus opciones EX, NX y el patrón de candado, en inglés
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala) · el artículo de NSDI 2013 sobre la caché más grande del mundo en su momento, con los leases contra la estampida y la invalidación por eventos, en inglés
- [Optimal Probabilistic Cache Stampede Prevention](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) · el artículo de Vattani, Chierichetti y Lowenstein (VLDB 2015) sobre la expiración temprana probabilística, en inglés
- [Caché HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Caching) · la guía de MDN sobre Cache-Control, la frescura y la revalidación en navegadores y CDN, en español
- [Celery](https://docs.celeryq.dev/en/stable/) · la documentación de la cola de tareas de Python, con tareas, reintentos y Celery Beat para las tareas programadas, en inglés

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

---

# REST de verdad

*Casi todas las APIs de hoy se llaman REST, y muchas no lo son. Este capítulo vuelve a la fuente: la tesis de Roy Fielding de 2000, que definió REST como un conjunto de restricciones y no como una moda de URLs bonitas. Recorre los recursos y sus representaciones, los verbos de HTTP en lugar de acciones en la ruta, la falta de estado, la caché y los enlaces que guían al cliente, sube la API de pedidos de Tienda Ejemplo por los cuatro niveles del modelo de Richardson y termina con lo que más discusiones provoca: cómo modelar «pagar» o «cancelar», acciones que no encajan en crear, leer, actualizar y borrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/13-rest-de-verdad.html.

## La tesis de Roy Fielding (2000) y las restricciones de REST

En el capítulo anterior, Diego Paz conoció las formas en que los sistemas se hablaban antes: archivos que se dejan en una carpeta, una base de datos compartida, llamadas remotas y SOAP, con su sobre XML y su único punto de entrada. Ahora tiene que exponer el servicio de pedidos de Tienda Ejemplo para la app, la web y la bodega, y todos le dicen lo mismo: «hazlo REST». Cuando pregunta qué significa exactamente, recibe cinco respuestas distintas. Una dice que REST es usar JSON. Otra, que es tener URLs sin verbos. Otra, que es usar GET, POST, PUT y DELETE. Ninguna está del todo equivocada, y ninguna es la definición.

> **Imagínalo así.** Piensa en el reglamento de un deporte. El fútbol no se define por la pelota ni por el pasto: se define por reglas como «nadie, salvo el arquero, toca la pelota con la mano». Esa regla quita una libertad, y a cambio da un juego distinto del rugby. Si un equipo decide que sus jugadores pueden usar las manos «solo un poco», sigue jugando a algo, pero ya no es fútbol. REST funciona igual: no es una tecnología, es un conjunto de reglas que quitan libertades a cambio de propiedades. Una API que se salta las reglas puede funcionar muy bien, pero juega a otra cosa.

La definición tiene autor y fecha. **REST** (*Representational State Transfer*, transferencia de estado representacional) es el nombre que Roy Fielding le dio, en el capítulo 5 de su tesis doctoral en la Universidad de California en Irvine, *Architectural Styles and the Design of Network-based Software Architectures* (2000), al **estilo arquitectónico** (*architectural style*) de la Web: un conjunto de restricciones que, aplicadas juntas, producen un sistema con ciertas propiedades. Fielding no lo inventó en el vacío. Había trabajado en las especificaciones de HTTP/1.0 y HTTP/1.1 y en el servidor Apache, y usó el estilo como guía para decidir qué cambios a HTTP y a las URI encajaban con la arquitectura de la Web y cuáles no. La tesis explica, después de los hechos, por qué la Web había podido crecer a millones de servidores sin que nadie la coordinara.

El método de la tesis es lo que la vuelve útil. Fielding parte de un estilo «nulo», sin restricciones, y agrega una por una, diciendo en cada paso qué propiedad se gana y qué se paga:

1. **Cliente-servidor** (*client-server*): la interfaz y los datos viven en lados distintos. La app de la tienda y el servicio de pedidos evolucionan cada uno por su cuenta.
2. **Sin estado** (*stateless*): cada petición trae todo lo necesario para entenderla. El servidor no guarda una conversación con cada cliente.
3. **Caché** (*cache*): cada respuesta dice si se puede guardar y reutilizar, y por cuánto tiempo.
4. **Interfaz uniforme** (*uniform interface*): todos los recursos se usan de la misma manera. Es la restricción central y tiene cuatro partes: identificar los recursos (con URI), manipularlos por medio de representaciones, mensajes autodescriptivos y **hipermedia como motor del estado de la aplicación** (*hypermedia as the engine of application state*, HATEOAS).
5. **Sistema en capas** (*layered system*): entre el cliente y el servidor puede haber intermediarios (proxies, cachés, gateways) y cada componente solo ve la capa de al lado.
6. **Código bajo demanda** (*code on demand*): el servidor puede enviar código para que el cliente lo ejecute, como el JavaScript de una página. Es la única opcional.

*Diagrama: **Las restricciones de REST, una sobre otra.** Se lee de izquierda a derecha y de arriba abajo, como en el capítulo 5 de la tesis: desde un estilo nulo, sin restricciones, se agregan cliente-servidor, sin estado y caché; después la interfaz uniforme, resaltada, con sus cuatro partes (identificar recursos, manipular por representaciones, mensajes autodescriptivos e hipermedia como motor del estado); después el sistema en capas y, con borde punteado porque es opcional, el código bajo demanda. Abajo, la idea que recorre la figura: cada restricción quita una libertad y da una propiedad a cambio.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-1))

La palabra clave es **restricción** (*constraint*). Fielding no dice «usa JSON» ni «pon sustantivos en la URL»: la tesis no menciona JSON, que todavía no existía como formato con nombre, y casi no habla de cómo se escriben las URI. Dice qué no se puede hacer (guardar la sesión en el servidor, inventar operaciones propias por cada recurso, ocultar si una respuesta se puede guardar) y qué se obtiene a cambio: escala, sencillez, intermediarios que ayudan sin entender la aplicación, y componentes que cambian sin romper a los demás. Por eso, cuando alguien dice que su API «es REST», la pregunta útil no es si usa JSON, sino cuáles de esas restricciones cumple. El resto del capítulo las recorre con la API de pedidos.

## Recursos y representaciones

La pieza básica de REST es el **recurso** (*resource*): cualquier cosa a la que valga la pena ponerle nombre. El pedido 59521 de Renata Ortiz es un recurso. También lo son «los pedidos de Renata», «el pago 61561» o «la cancelación del pedido 60234». Fielding lo define con amplitud a propósito: un recurso es un concepto, no un archivo ni una fila de la base de datos. El pedido 59521 son, por dentro, una fila en la tabla de pedidos, dos filas de líneas, una de pago y las reglas que dicen qué se puede hacer con él. Nada de eso viaja por la red.

Cada recurso tiene un **identificador** (*identifier*), su URI: `/api/v1/pedidos/59521`. Es un nombre estable, como el número de un pedido en el papel. Lo que viaja no es el recurso, sino una **representación** (*representation*): una foto de su estado en un formato concreto, con metadatos que dicen qué formato es. El mismo pedido puede representarse en JSON para la app, en HTML para una página de seguimiento o en CSV para que el área de ventas lo abra en una planilla. El cliente pide el formato que prefiere con la cabecera `Accept`, y el servidor responde con `Content-Type`. A eso se le llama **negociación de contenido** (*content negotiation*), y está definida en la semántica de HTTP ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)).

*Diagrama: **Un recurso y sus representaciones.** A la izquierda, en la franja del servidor, el recurso: el pedido 59521, con la nota «nunca viaja», y su identificador `/api/v1/pedidos/59521`. A la derecha, tres representaciones del mismo pedido, cada una con la cabecera `Accept` que la pide: el JSON con `pedidoId`, `estado` y `total`; una página HTML con «Pedido 59521 · Entregado · 173,70 USD»; y dos líneas de CSV. Abajo, el camino de vuelta: para cambiar un recurso, el cliente también manda una representación, por ejemplo con `PATCH`, y el servidor decide cómo aplicarla.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-2))

La separación tiene consecuencias prácticas. Como el cliente nunca ve el recurso, el servidor puede cambiar cómo lo guarda (otra tabla, otra base, otro servicio) sin que nadie se entere, mientras la representación siga igual. Y como la representación es una copia, puede quedar vieja: si Renata mira su pedido en la app y en ese momento la bodega lo despacha, la app sigue mostrando «pagado» hasta que pida una representación nueva. Las cachés y las peticiones condicionales del capítulo 2 (`ETag`, `If-None-Match`) existen justamente para manejar esas copias.

En la API de pedidos, la representación JSON del pedido 59521 es esta (las líneas, abreviadas):

```
{
  "data": {
    "pedidoId": 59521,
    "clienteId": 1042,
    "estado": "entregado",
    "canal": "web",
    "creadoEn": "2026-10-14T19:32:05-05:00",
    "lineas": [ "… «Reloj de pared modelo C» y 2 «Parlante modelo D» …" ],
    "total": {"monto": "173.70", "moneda": "USD"}
  }
}
```

Por qué el pedido va dentro de `data`, por qué el total es un texto con su moneda y por qué la fecha lleva `-05:00` son decisiones de los lineamientos del capítulo 14. Aquí importa otra cosa: esa representación no es el pedido. Es lo que el servidor decidió mostrar de él, en el formato que el cliente pidió.

## Verbos sobre recursos en lugar de acciones en la URL

Si cada cosa tiene su nombre, ¿cómo se dice qué hacer con ella? En las llamadas remotas del capítulo anterior, la acción es el nombre: `obtenerPedido`, `crearPedido`, `pagarPedido`, `cancelarPedido`, cada una con su propia dirección y sus propios parámetros. Cada servicio inventa su vocabulario, y para usarlo hay que leer su documentación. REST hace lo contrario: pocos verbos, los mismos para todos los recursos, y el significado de cada uno lo fija HTTP, no la aplicación. Es la interfaz uniforme en acción.

> **Imagínalo así.** Es la diferencia entre una oficina donde cada trámite tiene su ventanilla con su propio formulario («ventanilla 7: solicitud de cambio de domicilio del pedido») y una biblioteca. En la biblioteca, cualquier libro se pide, se devuelve o se renueva de la misma manera; lo único que cambia es el código del libro. Nadie necesita un manual por cada libro.

Los verbos de HTTP son los **métodos** (*methods*) que el capítulo 2 estudió a fondo, con sus dos propiedades clave: un método es **seguro** (*safe*) si no cambia nada en el servidor, e **idempotente** (*idempotent*) si repetirlo deja el mismo resultado que hacerlo una vez. Sobre un recurso, quedan así:

| Método | Sobre `/api/v1/pedidos` (la colección) | Sobre `/api/v1/pedidos/59521` (uno) | Seguro | Idempotente |
|---|---|---|---|---|
| `GET` | lista los pedidos | devuelve el pedido | sí | sí |
| `POST` | crea un pedido nuevo | (poco común) | no | no |
| `PUT` | (poco común) | reemplaza el pedido entero | no | sí |
| `PATCH` | (poco común) | cambia algunos campos | no | no, en general |
| `DELETE` | (poco común) | lo borra | no | sí |

*Diagrama: **Acciones en la URL frente a verbos sobre recursos.** Cinco filas: consultar un pedido, listar los de Renata, crear un pedido, pagar el 60234 y cancelarlo. En la columna del medio, el estilo de acciones: `POST /obtenerPedido`, `GET /listarPedidosCliente?id=1042`, `POST /crearPedido`, `POST /pagarPedido` y, en naranja, `GET /cancelarPedido?id=60234`, con la advertencia de que un rastreador o una precarga que siga ese enlace cancela el pedido. En la columna de la derecha, los mismos casos como verbos sobre recursos, todos bajo `/api/v1/pedidos`. Abajo, lo que se gana: el método dice qué pasa, y cachés, proxies y navegadores saben que `GET` es seguro y `POST` no.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-3))

La fila naranja de la figura no es un ejemplo inventado para asustar. En 2005, Google lanzó **Google Web Accelerator**, un programa que aceleraba la navegación precargando los enlaces de cada página. En aplicaciones que borraban cosas con enlaces comunes (un `GET` a algo como `/borrar?id=…`), el acelerador «visitaba» esos enlaces y borraba datos sin que nadie hiciera clic. El acelerador cumplía HTTP: un `GET` debe ser seguro. Las aplicaciones no. Lo mismo hacen hoy los rastreadores de los buscadores, las vistas previas de enlaces en los chats y los antivirus que revisan las URL de un correo.

Que el método diga la intención le sirve a todo lo que hay en el camino. Una caché puede guardar un `GET` y nunca un `POST`. Un cliente HTTP puede reintentar solo un `PUT` o un `DELETE` que no recibió respuesta, porque repetirlos no cambia el resultado, y nunca un `POST`. Un registro de auditoría puede separar las lecturas de los cambios mirando solo la primera línea de cada petición. Nada de eso es posible si todo es `POST /servicio`, porque el significado está escondido en el cuerpo.

## Sin estado y cacheable

La restricción de no tener estado suele malentenderse. No significa que el servicio de pedidos no guarde nada: guarda pedidos, pagos y clientes, que son el **estado de los recursos** (*resource state*). Significa que el servidor no guarda el **estado de la conversación** (*session state* o *application state*) con cada cliente: en qué paso del proceso va, qué página de resultados está viendo, qué eligió antes. Ese estado lo lleva el cliente, y cada petición lo trae completo.

> **Imagínalo así.** Es el empleado de una ventanilla de información en una estación grande. No recuerda a nadie: atiende a cientos de personas. Si vuelves y le preguntas «¿y el siguiente?», no sabe de qué tren hablas. Tienes que decirlo todo: «¿cuál sale después del de las 10:15 a Valencia?». A cambio, te puede atender cualquier empleado, en cualquier orden, y si uno cambia de turno no se pierde nada.

En la API de pedidos, la diferencia se ve en la paginación. Una versión con estado haría que la app pidiera «la página siguiente», y el servidor tendría que recordar qué página le mostró a esa app. Una versión sin estado hace que la respuesta traiga un marcador (`"siguienteCursor": "YW50ZXNEZTo2MDIzNQ"` en el capítulo 14), y que la app lo devuelva en la petición siguiente. Lo mismo con la identidad: en lugar de una sesión guardada en la memoria de un servidor, cada petición trae su credencial (un token en la cabecera `Authorization`, como en el capítulo 11). Lo que se paga es repetir información en cada petición. Lo que se gana es enorme:

- **Escala horizontal**: cualquier copia del servicio puede atender cualquier petición, así que agregar servidores detrás de un balanceador no requiere coordinarlos.
- **Fiabilidad**: si un servidor se cae a mitad de la sesión de Renata, la petición siguiente la atiende otro y ella no lo nota.
- **Visibilidad**: un intermediario puede entender cada petición sola, sin conocer las anteriores.

La caché es la restricción que convierte esa visibilidad en velocidad. Como cada respuesta se entiende sola y el método dice si es una lectura, cualquier componente en el camino (el navegador, un proxy, una red de distribución de contenido) puede guardarla y responder la próxima vez sin molestar al servidor, siempre que la respuesta lo permita. Las cabeceras que lo controlan (`Cache-Control`, `ETag`, las peticiones condicionales y el 304) son del capítulo 2, y las cachés del lado del servidor, del capítulo 10. Lo que agrega REST es la regla de fondo: **toda respuesta debe decir, implícita o explícitamente, si se puede guardar**. Una lista de productos puede guardarse un minuto. El pedido de Renata, que cambia de estado, mejor con `ETag` y una revalidación. La respuesta a un pago, nunca.

## HATEOAS: los enlaces como motor del estado

La cuarta parte de la interfaz uniforme tiene el nombre más feo de la informática y la idea más ignorada de REST. **HATEOAS** (*Hypermedia As The Engine Of Application State*, la hipermedia como motor del estado de la aplicación) dice que el cliente no necesita saber de antemano qué puede hacer: cada respuesta trae los enlaces a lo que se puede hacer después, y el cliente avanza siguiéndolos.

> **Imagínalo así.** Es la diferencia entre un mapa impreso del metro y los carteles dentro de la estación. Con el mapa, tienes que saber de memoria qué líneas existen, y si mañana cierran una estación, tu mapa miente. Con los carteles, en cada pasillo ves a dónde puedes ir desde ahí: si una salida está cerrada, el cartel simplemente no aparece. La Web funciona con carteles: nadie memoriza las URL de un sitio, se llega a todas desde la portada.

Así funciona la Web para las personas. La página de un pedido en la tienda muestra el botón «Pagar» solo si el pedido no está pagado, y el navegador no sabe nada de pedidos: dibuja los enlaces y los formularios que vengan. HATEOAS pide lo mismo para los programas. En el nivel 3 de la API de pedidos, cada pedido trae un objeto `enlaces` que depende de su estado:

```
{
  "data": {
    "pedidoId": 60234,
    "estado": "creado",
    "total": {"monto": "90.80", "moneda": "USD"},
    "enlaces": {
      "self":     {"href": "/api/v1/pedidos/60234"},
      "pagos":    {"href": "/api/v1/pedidos/60234/pagos"},
      "pagar":    {"href": "/api/v1/pedidos/60234/pagos", "metodo": "POST"},
      "cancelar": {"href": "/api/v1/pedidos/60234/cancelaciones", "metodo": "POST"}
    }
  }
}
```

El pedido 60234 es el nuevo de Renata: una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD en total, recién creado. Como está «creado», trae `pagar` y `cancelar`. Después de pagarlo, la misma consulta trae `cancelar` pero ya no `pagar`. El pedido 59521, entregado, solo trae `self` y `pagos`. La app no necesita repetir la regla «solo se paga un pedido creado»: muestra el botón «Pagar» si existe el enlace, y llama al `href` que viene en él.

*Diagrama: **Los enlaces cambian con el estado del pedido.** Arriba, la máquina de estados de un pedido: `creado` pasa a `pagado` con un `POST` a pagos; `pagado` pasa a `enviado` y luego a `entregado` (transiciones de la bodega y del transportista, con línea punteada, que el cliente no dispara); `creado` y `pagado` pueden pasar a `cancelado`; `entregado` a `devuelto`, atenuado porque este capítulo no lo implementa. Debajo, los enlaces que trae el pedido en cada estado: `creado` tiene `self`, `pagos`, `pagar` y `cancelar`; `pagado`, `self`, `pagos` y `cancelar` (con reembolso); los demás, solo `self` y `pagos`.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-4))

El nombre `self` no es español a medias: es una de las **relaciones de enlace** (*link relations*) registradas por la IANA, que el [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) (*Web Linking*) define como vocabulario común; `next`, `prev` y `edit` son otras. Las demás (`pagar`, `cancelar`) son propias de esta API. Hay formatos públicos para escribir enlaces en JSON: **HAL** (*Hypertext Application Language*), propuesto por Mike Kelly, los pone bajo `_links`; **JSON:API** usa `links`; **Siren** agrega acciones con sus campos. La API del curso usa `enlaces`, en `camelCase` como el resto de su JSON.

Fielding fue tajante sobre esto. En 2008 escribió en su blog un artículo titulado «REST APIs must be hypertext-driven» (las APIs REST deben guiarse por hipertexto), molesto porque se llamaba REST a cualquier API HTTP con URLs ordenadas. Para él, una API donde el cliente arma las URL a partir de la documentación no es REST, por bonitas que sean esas URL. En la práctica, la mayoría de las APIs públicas no llegan hasta ahí: los clientes se escriben contra la documentación (o, mejor, contra un contrato, como en el capítulo 15), y los enlaces se usan sobre todo para la paginación y para los recursos relacionados. Pero donde se usan, ahorran exactamente el problema de la figura: un cliente que duplica las reglas del servidor y se rompe cuando cambian.

### Práctica (en la terminal): Sigue los enlaces de un pedido con `curl`

Vas a levantar la API de pedidos en el nivel 3, crear el pedido nuevo de Renata, pagarlo siguiendo su enlace y ver cómo cambian los enlaces. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap13_rest_de_verdad.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap13_rest_de_verdad.servidor
```

Deja esa terminal abierta. Abre otra, entra a `pedidos-ejemplo` y escribe:

```
# Windows (PowerShell)
curl.exe -i http://localhost:8000/api/v1/pedidos/59521
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/pagar.json"
curl.exe -i http://localhost:8000/api/v1/pedidos/60234
curl.exe -i -X DELETE http://localhost:8000/api/v1/pedidos/59521

# macOS y Linux
curl -i http://localhost:8000/api/v1/pedidos/59521
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/pagar.json"
curl -i http://localhost:8000/api/v1/pedidos/60234
curl -i -X DELETE http://localhost:8000/api/v1/pedidos/59521
```

1. En la primera respuesta, busca el objeto `enlaces` del pedido 59521.
2. En la segunda, copia la cabecera `Location` y compara el `href` de `pagar` con la ruta del tercer comando.
3. Compara los `enlaces` del pedido 60234 antes y después de pagarlo.
4. Detén el servidor con Ctrl+C en la primera terminal.

**Qué observar:** el pedido 59521, entregado, trae solo `self` y `pagos`. La creación responde `201 Created` con `Location: /api/v1/pedidos/60234`, y el pedido nuevo trae cuatro enlaces, entre ellos `"pagar": {"href": "/api/v1/pedidos/60234/pagos", "metodo": "POST"}`: el tercer comando no inventó esa ruta, la sacó del enlace. El pago responde `201` con `Location: /api/v1/pedidos/60234/pagos/61562`, y después el pedido está `pagado` y el enlace `pagar` desapareció. El `DELETE` responde `405 Method Not Allowed` con `Allow: GET`: la API dice qué métodos acepta ese recurso. Al reiniciar el servidor, el 60234 desaparece, porque los datos viven en memoria. Si usas Git Bash en Windows, escribe los comandos de macOS y Linux.

> **Un caso real.** PayPal es uno de los pocos proveedores grandes que pone HATEOAS en el centro de su API pública. Su documentación de respuestas explica que cada llamada devuelve, junto con los datos, un arreglo `links` de **enlaces HATEOAS**, cada uno con `href`, `rel` y `method`, para que el integrador construya el flujo a partir de lo que la respuesta ofrece: una orden recién creada trae, por ejemplo, el enlace para que el comprador la apruebe y el enlace para capturar el pago. Es la misma idea de la API de pedidos, con otros nombres. El beneficio es concreto para quien integra pagos: el paso siguiente no se arma a mano a partir de la documentación, se toma de la respuesta, y si el proveedor cambia una ruta, el cliente que sigue enlaces no se entera.

## El modelo de madurez de Richardson, nivel por nivel

Si casi ninguna API cumple todas las restricciones, ¿cómo se habla de cuán cerca está una de REST? En 2008, Leonard Richardson presentó en la conferencia QCon una escala de cuatro peldaños, y en marzo de 2010 Martin Fowler la explicó en un artículo, «Richardson Maturity Model», que la volvió famosa. El **modelo de madurez de Richardson** (*Richardson Maturity Model*) no mide si una API es buena. Mide cuánto aprovecha de la Web: sus recursos, sus métodos y sus enlaces.

*Diagrama: **La escalera de Richardson con la misma consulta del pedido 59521.** Cuatro peldaños que suben de izquierda a derecha. Nivel 0, «HTTP como túnel»: `POST /api/servicio` con `{"accion": "obtenerPedido"}`. Nivel 1, «recursos»: `POST /api/pedidos/59521` con `{"accion": "obtener"}`; cada cosa tiene su dirección y el problema se divide. Nivel 2, «verbos y códigos»: `GET /api/v1/pedidos/59521`, que responde 200, o 404 si no existe; lo mismo se resuelve igual en todas partes. Nivel 3, resaltado, «controles hipermedia»: la respuesta trae `"enlaces"` con `pagar` y `cancelar`; la API se descubre. Arriba, «REST según Fielding», que pide el nivel 3.* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-5))

El proyecto del curso tiene la misma API escrita cuatro veces, en `cap13_rest_de_verdad/niveles.py`, para recorrer la escalera con la misma historia: consultar el pedido 59521, crear el pedido nuevo de Renata, pagarlo y pedir uno que no existe, el 99999.

**Nivel 0: HTTP como túnel.** Hay un solo punto de entrada, `POST /api/servicio`, y la operación va escrita en el cuerpo: `{"accion": "obtenerPedido", "pedidoId": 59521}`. HTTP solo transporta mensajes, como en XML-RPC o en SOAP. Fowler lo describe como mandar «XML a secas» de un lado a otro (*plain old XML*, POX); hoy sería JSON, pero la idea es la misma. Todo responde `200 OK`, también el error: el pedido 99999 vuelve como `200` con `{"resultado": "error", "mensaje": "No existe el pedido 99999."}`. Para saber si algo salió bien hay que abrir el cuerpo.

**Nivel 1: recursos.** Cada cosa tiene su propia dirección: `POST /api/pedidos/59521` con `{"accion": "obtener"}`. Ya se puede hablar de «el pedido 59521» como algo con nombre, y la lógica se reparte por recursos en lugar de pasar toda por un único punto. Pero el verbo sigue siendo siempre `POST`, el cuerpo sigue diciendo qué hacer, y el 99999 sigue respondiendo `200`. Fowler lo resume como «divide y vencerás»: el problema grande se parte en recursos.

**Nivel 2: verbos y códigos de HTTP.** Aquí la API empieza a hablar el idioma de la Web: `GET /api/v1/pedidos/59521` lee, `POST /api/v1/pedidos` crea y responde `201 Created` con la cabecera `Location`, `POST /api/v1/pedidos/60234/pagos` paga y responde `201`, y el pedido 99999 responde `404 Not Found` con un error que trae su `traceId`. Pagar dos veces el mismo pedido responde `409 Conflict`; un `DELETE` sobre un pedido responde `405` con `Allow: GET`. Es lo que Fowler llama manejar las situaciones parecidas de la misma manera: un `404` significa lo mismo en esta API que en cualquier otra, y cualquier herramienta lo entiende. La mayoría de las APIs que se llaman REST están en este nivel, y para muchos usos es suficiente.

**Nivel 3: controles hipermedia.** La respuesta del nivel 2 más los enlaces de la sección anterior. Es el único nivel que Fielding acepta como REST, y el que menos APIs alcanzan. Lo que agrega es la **descubribilidad** (*discoverability*): un cliente que solo conoce el punto de entrada (`GET /api/v1`, que responde con el enlace a `pedidos`) puede llegar a todo lo demás.

> **Laboratorio interactivo: Subir la API de pedidos del nivel 0 al nivel 3, paso a paso**
>
> Elige un nivel de la escalera y una operación (consultar el pedido 59521, crear un pedido, pagar el 60234 o pedir el 99999) y mira lado a lado lo que envía la app y lo que responde el servidor, con las mismas cifras que el proyecto. Debajo, el laboratorio marca qué gana cada nivel: una URI por cosa, un método que dice la intención, un código que dice el resultado y una respuesta que dice qué hacer después. Prueba el pedido 99999 en los niveles 0 y 1.
>
> Se usa en la página: https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-lab-1

### Práctica (en la terminal): La misma historia en los cuatro niveles

Vas a correr la historia completa en los cuatro niveles, sin servidor: el programa llama a cada versión de la API directamente e imprime lo que se envía (`>`) y lo que vuelve (`<`). Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap13_rest_de_verdad.recorrido
python -m cap13_rest_de_verdad.recorrido 3
python -m pytest cap13_rest_de_verdad
```

1. En la salida del primer comando, compara la cuarta petición (el pedido 99999) en los cuatro niveles: el código de estado y el cuerpo.
2. Compara la segunda petición del nivel 1 con la del nivel 2: qué se movió del cuerpo a la primera línea.
3. En el segundo comando, busca qué enlaces trae el pedido 60234 recién creado y cuáles trae el pago.

**Qué observar:** el 99999 responde `200` con `"resultado": "error"` en los niveles 0 y 1, y `404` con `{"error": {"codigo": "pedido-no-encontrado", …}, "traceId": "4a6f188a424e617b"}` en los niveles 2 y 3. Del nivel 1 al 2, la acción `"crear"` desaparece del cuerpo y queda en el método (`POST /api/v1/pedidos`), y la respuesta pasa de `200` a `201` con `[Location: /api/v1/pedidos/60234]`. En el nivel 3, el pedido nuevo trae `self`, `pagos`, `pagar` y `cancelar`, y el pago 61562 trae `self` y `pedido`. Las cifras son las mismas en los cuatro niveles (173.70 y 90.80 USD): cambia la forma de pedir, no los datos. Las pruebas terminan con `10 passed`.

Una advertencia que Fowler mismo hace al final de su artículo: los niveles son una forma de pensar, no una calificación. Una API interna de nivel 2, bien documentada y estable, puede servir mejor a su equipo que una de nivel 3 que nadie aprovecha. Lo que sí conviene es saber en qué nivel está cada API y por qué: llamar REST a un nivel 0 confunde a quien la va a usar.

## Cuando una acción no encaja en CRUD: subrecursos y recursos de operación

Leer, crear, actualizar y borrar (**CRUD**, *Create, Read, Update, Delete*) cubren la mayoría de lo que se hace con los recursos. Pero el negocio está lleno de verbos que no son ninguno de los cuatro: pagar un pedido, cancelarlo, reembolsar un pago, reenviar una factura, aprobar una devolución. Es el punto donde más APIs vuelven a las acciones en la URL, y el que más discusiones provoca en las revisiones de diseño.

Hay cuatro formas habituales de modelar «cancelar el pedido 60234»:

1. **Cambiar un campo**: `PATCH /api/v1/pedidos/60234` con `{"estado": "cancelado"}`. Sirve cuando la acción es de verdad solo un dato (marcar una tarea como hecha, por ejemplo). Aquí esconde demasiado: cancelar un pedido pagado dispara un reembolso, guarda un motivo y una fecha, y no se puede deshacer. Nada de eso cabe en un campo.
2. **Un subrecurso sustantivo** (*sub-resource*): `POST /api/v1/pedidos/60234/cancelaciones` con `{"motivo": "me equivoqué de modelo"}`. La acción se vuelve una cosa: «la cancelación del pedido 60234», con su fecha, su motivo y si hubo reembolso. Se crea con `POST`, responde `201` con `Location`, y se puede consultar después. Es la que usa el curso, igual que el pago: `POST /api/v1/pedidos/60234/pagos` crea un pago, que tiene su identificador (61562) y su propia dirección.
3. **Un método personalizado** (*custom method*): `POST /api/v1/pedidos/60234:cancelar`. Las guías de diseño de APIs de Google (AIP-136) lo definen así: un verbo después de dos puntos, siempre con `POST` (o `GET` si es una lectura), para las acciones que no encajan en los métodos estándar. Es claro y honesto (dice que es una acción), pero deja un verbo en la URL.
4. **RPC**: `POST /cancelarPedido` con el identificador en el cuerpo. Funciona, pero es volver al nivel 0 para esa operación.

*Diagrama: **Cuatro formas de modelar «cancelar el pedido 60234».** Una tabla con la forma, la petición y cuándo conviene. Cambiar un campo (`PATCH` con `{"estado": "cancelado"}`): sirve si es solo un dato; aquí esconde el reembolso y el motivo. Subrecurso sustantivo (`POST …/60234/cancelaciones` con el motivo), en verde: deja un registro con fecha, motivo y reembolso; es la que usa el curso. Método personalizado (`POST …/60234:cancelar`): claro y documentado en la AIP-136 de Google, pero con un verbo en la URL. RPC (`POST /cancelarPedido`), en naranja: vuelve al nivel 0. Abajo, la pregunta que decide: ¿la acción deja algo que valga la pena consultar después?* ([ver el diagrama](https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-diagrama-6))

La pregunta del pie de la figura resuelve casi todos los casos. Si la acción deja algo que alguien va a querer consultar (un pago, una cancelación, un reembolso, una devolución), es un sustantivo y merece su propio recurso. Si la acción solo cambia un dato sin efectos secundarios, un `PATCH` alcanza. Y si de verdad es un cálculo sin rastro (convertir una moneda, validar una dirección), un método personalizado o un `GET` con parámetros son honestos.

Queda un caso: la acción que tarda. Si pagar depende de que la Pasarela Ejemplo confirme minutos después, el `POST` no puede esperar con la conexión abierta. El patrón es crear un **recurso de operación** (*operation resource*): el servidor responde `202 Accepted` con `Location` apuntando a la operación, y el cliente consulta su estado hasta que termina. Es del capítulo 17, junto con los webhooks.

> **Laboratorio interactivo: Diseña las rutas de «pagar un pedido» y compáralas con las opciones habituales**
>
> Escribe el método y la ruta con que pagarías el pedido 60234, o elige una de las ocho opciones que se ven en APIs reales (desde `POST /pagarPedido` hasta `PUT` con un identificador elegido por la app). El laboratorio revisa cinco criterios (si el método encaja, si hay un verbo en la ruta, si queda un pago que se pueda consultar, si se ve a qué pedido pertenece y si lleva la versión) y explica cada uno. Prueba también con `GET`.
>
> Escribe cómo pagarías el pedido 60234 (método y ruta) o elige una de las opciones que se ven en APIs reales.
>
> Se usa en la página: https://aaramirez.github.io/backend/13-rest-de-verdad.html#13-lab-2

Una nota sobre el `PUT` que aparece entre las opciones del laboratorio: si la app inventa el identificador del pago (`PUT /api/v1/pedidos/60234/pagos/a1b2c3`), repetir la petición deja el mismo resultado, porque `PUT` es idempotente. Es una forma de evitar el cobro doble cuando la red pierde la respuesta. La forma que usa el curso es otra, más común en las APIs de pagos: un `POST` con la cabecera `Idempotency-Key`, y es el tema completo del capítulo 16.

## Lo que te llevas

**Modelar recursos, no procedimientos.** El problema era que «REST» se había vuelto una palabra para cualquier API con JSON, y cada equipo la entendía distinto. La fuente es más precisa: la tesis de Roy Fielding define REST como un conjunto de restricciones (cliente-servidor, sin estado, caché, interfaz uniforme, capas y, opcional, código bajo demanda), cada una con su costo y su ganancia. De ahí salen las prácticas que el capítulo recorrió con la API de pedidos: cosas con nombre (los recursos) que viajan como representaciones, pocos verbos con significado fijo en lugar de una acción por URL, cada petición completa en sí misma y cada respuesta diciendo si se puede guardar, y enlaces que le dicen al cliente qué puede hacer después. El modelo de Richardson da un lenguaje para hablar de cuánto de eso aprovecha una API, del túnel del nivel 0 a los enlaces del nivel 3. Y las acciones que no encajan en CRUD se resuelven casi siempre con la misma pregunta: si dejan algo que se consulta después, son un sustantivo. El capítulo siguiente fija las reglas concretas que la API de pedidos sigue en todo el curso.

## Pruébate

### Pruébate

- **¿Por qué decir que una API «es REST porque usa JSON» no alcanza?**
  Respuesta: Porque REST es un conjunto de restricciones arquitectónicas (cliente-servidor, sin estado, caché, interfaz uniforme, capas y código bajo demanda), no un formato. La tesis de Fielding ni siquiera menciona JSON; una API puede usar JSON y estar en el nivel 0 de Richardson.
- **¿Qué diferencia hay entre un recurso y una representación?**
  Respuesta: El recurso es el concepto con nombre (el pedido 59521), que vive en el servidor y nunca viaja. La representación es una foto de su estado en un formato concreto (JSON, HTML, CSV), que es lo que va y viene por la red.
- **¿Por qué cancelar un pedido con un `GET` es peligroso?**
  Respuesta: Porque `GET` debe ser seguro: rastreadores, precargas, vistas previas de enlaces y antivirus siguen los enlaces sin preguntar. Si un `GET` cambia el estado, cualquiera de ellos cancela pedidos sin que nadie haga clic.
- **Si el servicio de pedidos guarda pedidos en una base de datos, ¿cómo puede ser «sin estado»?**
  Respuesta: Porque la restricción habla del estado de la conversación con cada cliente (en qué paso va, qué página está viendo), no del estado de los recursos. Cada petición trae todo lo necesario para entenderla, y cualquier copia del servidor la puede atender.
- **En el nivel 3, ¿cómo sabe la app si puede mostrar el botón «Pagar»?**
  Respuesta: Por el enlace `pagar` en la representación del pedido: solo aparece si el pedido está «creado». La app no repite la regla del servidor.
- **¿Qué cambia entre el nivel 1 y el nivel 2 de Richardson?**
  Respuesta: En el nivel 1 cada cosa tiene su URI, pero todo es `POST` y siempre responde 200. En el nivel 2 el método dice la intención (`GET`, `POST`) y el código de estado dice el resultado (201 con `Location`, 404, 409).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **tipo de medio** (*media type*) registrado en la IANA, como `application/hal+json`, y por qué Fielding dice que una API REST debería dedicar casi todo su esfuerzo de descripción a definirlos?
   Pista: busca «IANA media types» y el artículo de Fielding de 2008.
2. ¿Qué es la **plantilla de URI** (*URI Template*, [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570)) y cómo se usa en un enlace como `/pedidos/{pedidoId}`?
   Pista: busca «[RFC 6570](https://www.rfc-editor.org/rfc/rfc6570) URI Template levels».
3. ¿Por qué el método `PATCH` no está en la especificación original de HTTP/1.1 y qué problema vino a resolver el [RFC 5789](https://www.rfc-editor.org/rfc/rfc5789)?
   Pista: busca «[RFC 5789](https://www.rfc-editor.org/rfc/rfc5789) PATCH method history».
4. ¿Qué son **JSON Patch** y **JSON Merge Patch**, y en qué se diferencian al cambiar un campo a `null`?
   Pista: busca «[RFC 6902](https://www.rfc-editor.org/rfc/rfc6902) vs [RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)».
5. ¿Qué propone **HTMX** sobre volver a usar hipermedia (HTML) entre el servidor y el navegador, y qué tiene que ver con HATEOAS?
   Pista: busca «hypermedia systems htmx».

## Para saber más

### Para saber más

- [Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm) · la tesis de Roy Fielding (2000); el capítulo 5 define REST, en inglés
- [REST APIs must be hypertext-driven](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) · el artículo de 2008 en el que Fielding explica por qué una API sin hipermedia no es REST, en inglés
- [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html) · el artículo de Martin Fowler (2010) que explica los cuatro niveles con un ejemplo de turnos médicos, en inglés
- [AIP-136: Custom methods](https://google.aip.dev/136) · cómo modelan las guías de APIs de Google las acciones que no encajan en los métodos estándar, en inglés
- [JSON Hypertext Application Language](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) · el borrador de HAL, uno de los formatos públicos para escribir enlaces en JSON, en inglés

---

# Algunos lineamientos de referencia

*REST dice qué restricciones cumplir, pero no cómo nombrar una ruta, qué código devolver cuando un pedido ya está pagado ni cómo escribir un error. Si cada servicio decide por su cuenta, quien integra cinco servicios aprende cinco idiomas. Este capítulo fija unos lineamientos de referencia, los que sigue la API de pedidos en todo el curso y los que ya usan otros cursos de la biblioteca: nombres en plural y en kebab-case con JSON en camelCase, la versión en la ruta, códigos de estado con significado, un sobre con data para el éxito y errores con código, mensaje, detalles y traceId, paginación, filtros y orden, y cómo viajan en JSON las fechas, el dinero y los identificadores. También presenta el estándar alternativo para los errores, Problem Details (RFC 9457), y cuándo conviene cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/14-lineamientos.html.

## Recursos en plural y `kebab-case`; JSON en `camelCase`

Diego Paz terminó el capítulo anterior con una API de pedidos en el nivel 3 de Richardson. Funciona, pero cuando la bodega pide integrar el servicio de envíos y el área de pagos pide el suyo, aparece el problema de verdad: cada equipo escribe sus APIs a su manera. Uno usa `/api/Pedido/59521`, otro `/v2/pedido_detalle?id=59521`; uno responde `{"success": true, "result": …}`, otro `{"status": "OK", "pedido": …}`; uno manda el total como `173.7`, otro como `"173,70 USD"`. Cada integración empieza leyendo un manual distinto.

> **Imagínalo así.** Piensa en las señales de tránsito. Una señal de «PARE» es roja, octogonal y dice lo mismo en todo el continente, y un conductor que nunca pasó por esa calle sabe qué hacer sin leer un manual del barrio. Nadie diría que el octágono es la única forma posible de pedir que un auto se detenga: es una convención, y su valor está en que todos la usan. Unos lineamientos de API son eso: convenciones que no son las únicas razonables, pero que valen porque se repiten en todos los servicios.

Unos **lineamientos de API** (*API guidelines*, también *API style guide*) son las reglas que un equipo o una empresa fija para que todas sus APIs se parezcan: cómo se nombran las rutas, qué códigos se usan, cómo se escriben los errores. Hay guías públicas muy conocidas, como las *RESTful API Guidelines* de Zalando, las de Microsoft para sus APIs REST y las *API Improvement Proposals* (AIP) de Google, y casi toda empresa con muchos servicios tiene la suya. Este capítulo presenta **algunos lineamientos de referencia**: los que sigue la API de pedidos de aquí al capítulo 25, y los mismos que ya usan la lista de tareas de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/06-ajax.html), el servidor de [TypeScript, cap. 11](https://aaramirez.github.io/typescript/11-backend.html) y los errores de [Ingeniería de software, cap. 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html). Este curso es su dueño: aquí se explica por qué cada regla es como es.

La primera regla es sobre nombres. En la ruta, los recursos son **sustantivos en plural**, en minúsculas y con guiones entre palabras, el estilo llamado **kebab-case** (*kebab case*, por las palabras ensartadas como en un pincho):

```
/api/v1/pedidos
/api/v1/pedidos/59521
/api/v1/pedidos/59521/pagos
/api/v1/metodos-de-pago
```

En el JSON, las claves van en **camelCase** (*camel case*): la primera palabra en minúscula y las siguientes con mayúscula inicial, sin separadores: `pedidoId`, `creadoEn`, `precioUnitario`. Los parámetros de la consulta siguen al JSON: `?clienteId=1042`.

*Diagrama: **Anatomía de una petición según los lineamientos.** Arriba, una URL partida en piezas de colores (`https://www.tienda.ejemplo.com`, luego `/api/v1/pedidos/59521/pagos` y la consulta `?estado=aprobado&limite=20`): el servidor, el prefijo `/api`, la versión `/v1`, la colección `pedidos`, el identificador, la subcolección `pagos` y la consulta. Abajo a la izquierda, las reglas de la ruta: versión arriba de todo, colecciones en plural, kebab-case, sustantivos. A la derecha, el JSON de un pago con sus claves en camelCase. Al pie, la regla corta con un ejemplo de dos palabras: `/api/v1/metodos-de-pago` en la ruta y `"metodoDePago"` en el JSON.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-1))

Cada decisión tiene su porqué:

- **Plural**, porque la ruta nombra una colección y un elemento dentro de ella: `/pedidos` son todos, `/pedidos/59521` es uno de ellos. Con singular y plural mezclados (`/pedido/59521` pero `/pedidos`), quien integra tiene que adivinar cuál toca en cada caso.
- **Minúsculas con guiones** en la ruta, porque el [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) dice que la ruta de una URI distingue mayúsculas, pero algunos servidores no lo hacen, y porque los guiones bajos se pierden cuando un enlace aparece subrayado. Las minúsculas evitan las dos sorpresas.
- **camelCase** en el JSON, porque JavaScript, el lenguaje de casi todos los clientes web, lo usa para sus propiedades: `pedido.creadoEn` se lee sin traducir. Python, Ruby y las bases de datos prefieren `snake_case` (`creado_en`), y por eso los frameworks traen conversores (los alias de Pydantic, la estrategia de nombres de Jackson en Java). Lo importante no es cuál, sino que sea uno solo en toda la API.
- **Sustantivos**, porque el verbo ya lo dice el método HTTP, como vio el capítulo 13.

## La versión en la ruta: `/api/v1`

Una API pública no se puede cambiar como se cambia el código de una aplicación. Hay apps instaladas en miles de teléfonos que no se actualizan el mismo día, sistemas de otras áreas que se publicaron hace meses y socios que integraron una vez y no van a volver a tocar su código. Si Diego renombra `total` a `importe`, todos ellos se rompen a la vez. La **versión** (*version*) de una API es la forma de cambiar sin romper: la v1 sigue funcionando mientras los clientes pasan a la v2.

Los lineamientos ponen la versión **en la ruta**, justo después del prefijo: `/api/v1/pedidos`. Es lo más visible (se ve en el registro, en el navegador, en la documentación), lo más fácil de enrutar en un gateway y lo que menos sorprende a quien integra. No es la única opción:

| Dónde va la versión | Ejemplo | A favor | En contra |
|---|---|---|---|
| En la ruta (la de los lineamientos) | `/api/v1/pedidos` | visible, fácil de probar y de enrutar | la misma cosa tiene dos URI |
| En una cabecera propia | `Api-Version: 2` | URI estables | invisible en un enlace o en el navegador |
| En el tipo de medio | `Accept: application/vnd.tienda.v2+json` | la más fiel a REST | difícil de probar y de documentar |
| Por fecha | una cabecera con `2026-10-14` | cambios pequeños y frecuentes | exige guardar cada variante por fecha |

Dos reglas acompañan a la versión en la ruta. La primera: **solo el número mayor va en la ruta**, y solo cambia cuando hay un cambio que rompe a los clientes. Agregar un campo nuevo a la respuesta no rompe a nadie y no merece una v2. Quitar uno, renombrarlo o volverlo obligatorio en la petición, sí. Cómo distinguir un cambio de otro, y cómo detectarlo automáticamente, es del capítulo 15. La segunda: una versión vieja no se apaga de un día para otro. Se anuncia, se marca como obsoleta y se fija una fecha; la cabecera `Sunset` ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)) dice en cada respuesta cuándo dejará de funcionar. El ciclo completo de versiones, junto con el gateway, es del capítulo 23.

## Códigos de estado semánticos: cuál usar en cada caso

El capítulo 2 presentó las familias de códigos de estado: 2xx salió bien, 3xx mira en otro lado, 4xx el cliente hizo algo que no sirve, 5xx el servidor falló. Los lineamientos piden **códigos semánticos** (*semantic status codes*): el código más específico que describa lo que pasó, nunca un `200` para todo con el resultado escondido en el cuerpo, como en el nivel 0 de Richardson. El código es lo primero que mira cualquier programa: el cliente de la app decide si mostrar los datos o un error, el monitor cuenta los 5xx para despertar a alguien, el balanceador saca de servicio una copia que da muchos 503 y la caché solo guarda ciertos códigos.

*Diagrama: **Cómo elegir el código de estado.** Un árbol de preguntas que empieza en «¿Salió bien?». Por el sí, en verde: ¿se creó algo? 201 con `Location`; ¿termina después? 202 con `Location`; ¿nada que devolver? 204; si no, 200. Por el no, la pregunta «¿de quién es la culpa?». Del cliente, en naranja, en orden: ¿no se pudo leer? 400; ¿no sé quién eres? 401; ¿sé quién eres y no puedes? 403; ¿no existe, o no debes saber que existe? 404; ¿choca con el estado del recurso? 409; ¿se entiende pero no cumple las reglas? 422; ¿demasiadas peticiones? 429; además, 405 y 415. Del servidor: 500 por un error propio, 502 si falló un servicio del que depende, 503 por sobrecarga o mantenimiento y 504 si ese servicio no respondió a tiempo.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-2))

La API de pedidos usa estos, cada uno con su código de error en kebab-case:

| Estado | Cuándo, en el servicio de pedidos | `codigo` del error |
|---|---|---|
| `200 OK` | se leyó el pedido o la lista |  |
| `201 Created` | se creó un pedido, un pago o una cancelación; va con `Location` |  |
| `202 Accepted` | la Pasarela Ejemplo confirmará después (capítulo 17) |  |
| `204 No Content` | se borró algo y no hay nada que devolver |  |
| `400 Bad Request` | el JSON no se pudo leer, o un parámetro de la consulta no sirve | `json-invalido`, `parametro-invalido` |
| `401 Unauthorized` | falta el token o venció (capítulo 11) | `no-autenticado` |
| `403 Forbidden` | se sabe quién es, y no tiene permiso | `sin-permiso` |
| `404 Not Found` | el pedido no existe, o es de otra persona | `pedido-no-encontrado` |
| `405 Method Not Allowed` | el recurso existe, pero no con ese método; va con `Allow` | `metodo-no-permitido` |
| `409 Conflict` | pagar un pedido que no está «creado» | `pedido-no-pagable` |
| `415 Unsupported Media Type` | el cuerpo no es `application/json` | `tipo-no-soportado` |
| `422 Unprocessable Content` | el JSON se entiende, pero una línea tiene cantidad 0 | `pedido-invalido` |
| `500 Internal Server Error` | algo falló adentro; el detalle va al registro | `error-interno` |

Tres pares se confunden siempre, y conviene fijarlos:

- **400 o 422.** Los lineamientos usan `400` cuando el servidor no pudo leer la petición (JSON cortado, un `limite=mil` donde va un número) y `422` cuando la leyó bien y no cumple las reglas del negocio (una cantidad 0, un producto que no existe). El `422` nació en WebDAV y la semántica actual de HTTP ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)) lo adoptó con el nombre *Unprocessable Content*. Muchas APIs usan `400` para los dos casos; lo importante es elegir y no mezclar.
- **401 o 403.** El nombre del `401`, *Unauthorized*, es un error histórico: significa «no autenticado», no sé quién eres, y va con la cabecera `WWW-Authenticate`. El `403` es «sé quién eres, y no puedes».
- **403 o 404 para lo ajeno.** Si Renata pide un pedido de otra clienta, un `403` le confirma que ese pedido existe, y eso ya es información para un curioso que prueba números. Los lineamientos responden `404`, igual que la lista de tareas de Aplicaciones web cuando la tarea es de otro usuario. Los ataques que aprovechan estos descuidos están en el capítulo 18.

> **Laboratorio interactivo: Elige el código de estado: diez situaciones del servicio de pedidos**
>
> Diez tarjetas, cada una con una situación del servicio de pedidos: consultar el 59521, crear el pedido nuevo, un pago que confirma la Pasarela Ejemplo minutos después, una tarjeta guardada que se borra, un JSON cortado, una petición sin token, el pedido de otra clienta, pagar un pedido entregado, una cantidad 0 y la base de datos caída. Elige un código para cada una y lee por qué es ese, y qué dice el código que elegiste si te equivocaste.
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-2

## El sobre de respuesta: `data` para el éxito, sin campos redundantes como `success`

Una respuesta exitosa de la API de pedidos lleva su contenido dentro de un objeto con una sola clave, `data`. A esa envoltura se le llama **sobre** (*envelope*):

```
{"data": {"pedidoId": 59521, "estado": "entregado", "total": {"monto": "173.70", "moneda": "USD"}}}
```

Una lista también va en `data`, como un arreglo, y lo que no es un pedido sino información sobre la respuesta (cuántos se pidieron, dónde sigue la página) va en un segundo campo, `meta`. Nada más va en la raíz.

*Diagrama: **El sobre de respuesta, en tres tarjetas.** A la izquierda, un éxito `200` con `{"data": {…}}` y, tachado en naranja, lo que no va: `"success": true`, `"status": "ok"` y `"code": 200`, que repiten la primera línea de la respuesta. En el centro, una lista con `data` como arreglo y `meta` con `limite` y `siguienteCursor`. A la derecha, un error `404` con `error` (`codigo`, `mensaje`, `detalles`) y `traceId` afuera, cada campo con para quién es: el código para el programa, el mensaje para la persona, los detalles por campo y el `traceId` para encontrar el caso. Al pie: el código de estado dice si salió bien; el cuerpo dice qué.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-3))

¿Por qué un sobre, si el pedido solo ya es un objeto JSON? Por tres razones:

1. **Lugar para crecer.** Si el pedido va suelto en la raíz y mañana hace falta agregar información de paginación o un aviso de obsolescencia, no hay dónde ponerla sin mezclarla con los campos del pedido. Con el sobre, `meta` está ahí desde el principio.
2. **La misma forma en todas partes.** El cliente sabe que el éxito siempre está en `data` y el error siempre en `error`, en cualquier servicio. Un solo envoltorio en el código del cliente lee todas las respuestas.
3. **Nunca un arreglo en la raíz.** Hace años, en algunos navegadores, una respuesta que era un arreglo JSON suelto podía leerse desde otro sitio con un ataque llamado *JSON hijacking*. Los navegadores actuales ya no lo permiten, pero la costumbre de envolver quedó, y además deja lugar para `meta`.

El sobre de los lineamientos no lleva campos como `success`, `ok`, `status` o `code`. El motivo es que **repiten lo que ya dice el código de estado**, y lo repetido termina contradiciéndose. Todo equipo que mantuvo una API con `success` encontró alguna vez un `200 OK` con `{"success": false}` (¿salió bien o mal?) o un `500` con `{"success": true}`. Con el código de estado como única fuente, esa pregunta no existe. La regla corta del pie de la figura lo resume: el código dice si salió bien; el cuerpo dice qué. Y un `204` no lleva cuerpo.

## Errores con código, mensaje, detalles y `traceId`

Un error de la API de pedidos tiene siempre esta forma:

```
{
  "error": {
    "codigo": "pedido-invalido",
    "mensaje": "El pedido no cumple las reglas.",
    "detalles": [
      {"campo": "lineas[0].cantidad", "problema": "debe ser 1 o más"}
    ]
  },
  "traceId": "9daa37e51b591d75"
}
```

Cada parte es para alguien distinto, como vio Ingeniería de software en su capítulo de errores:

- **`codigo`** es para el programa. Es estable, en kebab-case, y no cambia aunque cambie la redacción o el idioma del mensaje: la app decide qué mostrar según `pedido-no-pagable`, nunca buscando palabras dentro del mensaje.
- **`mensaje`** es para la persona: en su idioma, sin jerga y, si se puede, con lo que puede hacer. Nunca la traza, el nombre de una tabla ni el texto de la excepción de la base de datos, que no le sirven a nadie afuera y le enseñan a un atacante cómo está hecho el sistema.
- **`detalles`** es opcional: una lista con un elemento por cada problema, para que un formulario marque cada campo. El revisor del proyecto exige que, si está, sea una lista.
- **`traceId`** está fuera de `error`, al lado. Es el identificador único de la petición: el mismo valor viaja en la cabecera `X-Trace-Id` de toda respuesta y en cada línea del registro del servidor que tenga que ver con ella. Cuando Renata llama porque «le salió un error», el código que dicta lleva a Diego a la línea exacta del registro.

Un error `500` sigue la misma forma, con un `codigo` genérico (`error-interno`), un mensaje genérico y el `traceId`. El detalle de lo que falló va al registro, nunca a la respuesta.

### El estándar alternativo: *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457))

El sobre de los lineamientos no es la única forma pública de escribir errores. Existe un estándar de la IETF para eso: ***Problem Details for HTTP APIs***, publicado en marzo de 2016 como [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807) y reemplazado en julio de 2023 por el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). Define un tipo de medio propio, `application/problem+json`, y cinco campos con nombre fijo: `type` (una URI que identifica el tipo de problema, `about:blank` si no hay uno), `title` (un resumen corto que no cambia de un caso a otro del mismo tipo), `status` (el código HTTP), `detail` (la explicación de este caso) e `instance` (una URI de este caso concreto). Admite **miembros de extensión** (*extension members*): campos propios como `traceId`.

*Diagrama: **El mismo error con el sobre de los lineamientos y con *Problem Details*.** Arriba, lado a lado: el sobre propio (`application/json`, con `error.codigo`, `error.mensaje` y `traceId`) y el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (`application/problem+json`, con `type`, `title`, `status`, `detail`, `instance` y `traceId` como extensión). Flechas unen los campos equivalentes: `codigo` con `type`, `mensaje` con `detail`, `traceId` con `traceId`. Abajo, cuándo conviene cada uno: el sobre propio si la casa ya lo usa en todos sus servicios y los clientes son propios; *Problem Details* si la API es pública, si conviven equipos y frameworks distintos o si el framework y el gateway ya lo producen.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-4))

La traducción es casi uno a uno, y el proyecto la tiene en `sobre.py` (`a_problem_details`). La diferencia de fondo no es técnica, es de quién lee. *Problem Details* tiene a su favor ser un estándar: Spring Framework 6 lo trae con la clase `ProblemDetail`, ASP.NET Core con su servicio de *Problem Details*, y muchas bibliotecas de clientes y gateways lo reconocen por su `Content-Type`, sin documentación extra. El sobre propio tiene a su favor la simetría (éxito en `data`, error en `error`, siempre un objeto con una clave conocida) y un código corto y legible en lugar de una URI. Una regla práctica:

- Si la casa ya tiene un sobre y lo usan todos sus servicios y sus clientes, se sigue con él. Cambiar la forma de los errores es un cambio que rompe a todos.
- Si la API es pública o la integran terceros, o si cada equipo usa un framework distinto que ya produce *Problem Details*, conviene el estándar.
- Mezclar los dos en una misma API es lo único claramente malo: el cliente tendría que preguntar en cada respuesta qué forma trae.

Este curso sigue el sobre propio porque es el que ya usan los demás cursos de la biblioteca, y el capítulo 25, al hablar de los prompts del backend, lo nombra igual.

> **Laboratorio interactivo: Revisor de APIs: pega una respuesta JSON y el lab marca lo que no cumple**
>
> Pega una respuesta JSON, elige su código de estado y, si quieres, escribe su ruta. El revisor aplica las mismas reglas que `revisor.py` del proyecto: el sobre (`data`, `meta`, `error`, `traceId`), los campos redundantes, camelCase en las claves, el código en kebab-case, el dinero como texto con su moneda, las fechas con zona, los identificadores demasiado grandes y las rutas (versión, plural, sin verbos). Empieza por los ejemplos «Mala» y «Pago raro», y prueba a cambiar el estado de una respuesta buena a 404.
>
> Pega una respuesta JSON (o elige un ejemplo), indica su código de estado y, si quieres, la ruta. El revisor aplica las mismas reglas que `cap14_lineamientos/revisor.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-1

### Práctica (en la terminal): Pasa respuestas por el revisor, también una de la API en vivo

Vas a revisar los tres ejemplos del capítulo y después una respuesta real de la API de pedidos v1. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del revisor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/respuesta-mala.json
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/error-malo.json --estado 404 --ruta /api/obtenerPedido/99999

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/respuesta-mala.json
python -m cap14_lineamientos.revisor cap14_lineamientos/ejemplos/error-malo.json --estado 404 --ruta /api/obtenerPedido/99999
```

Ahora levanta la API en esa terminal con `python -m cap14_lineamientos.servidor`, abre otra, entra a `pedidos-ejemplo`, activa el entorno y escribe:

```
# Windows (PowerShell)
curl.exe -s -o respuesta.json http://localhost:8000/api/v1/pedidos/99999
python -m cap14_lineamientos.revisor respuesta.json --estado 404
Get-Content respuesta.json

# macOS y Linux
curl -s -o respuesta.json http://localhost:8000/api/v1/pedidos/99999
python -m cap14_lineamientos.revisor respuesta.json --estado 404
cat respuesta.json
```

1. Compara los hallazgos de `respuesta-mala.json` con el archivo: busca cada clave que señala.
2. En el error malo, cuenta cuántos hallazgos son del cuerpo y cuántos de la ruta.
3. Revisa la respuesta real y mírala con tus ojos. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** la respuesta mala tiene cinco hallazgos: `campo-redundante` (`success`), dos `clave-no-camel` (`data.pedido_id` y `data.Estado`), `fecha-sin-zona` (`data.creadoEn` sin la `T` ni la zona) y `dinero-como-numero` (`data.total`). El error malo tiene tres del cuerpo (`success`, el código `PEDIDO_NO_ENCONTRADO` que no es kebab-case y el `traceId` que falta) y tres de la ruta (sin versión, `obtenerPedido` no es kebab-case y tiene un verbo). Cada vez que encuentra algo, el revisor sale con código 1, para poder usarlo en una revisión automática. La respuesta real dice `Cumple los lineamientos.`: un `404` con `pedido-no-encontrado`, su mensaje y un `traceId` de 16 caracteres que cambia en cada petición. Si usas Git Bash en Windows, escribe `MSYS_NO_PATHCONV=1` antes del segundo comando del revisor, o la ruta `/api/...` se convierte en una ruta de disco.

## Paginación, filtros y orden

La lista de pedidos de Tienda Ejemplo no cabe en una respuesta: en octubre de 2026 la tienda vendió por más de 780 mil dólares, y cada venta es un pedido. Una API que devuelve todo en un `GET /api/v1/pedidos` tarda, gasta memoria en los dos lados y se cae el día que la tabla crece. La **paginación** (*pagination*) parte la lista en páginas, y hay dos formas de pedir la siguiente.

La primera es por **desplazamiento** (*offset pagination*): «sáltate 40 y dame 20», `?desplazamiento=40&limite=20`. Es la más intuitiva, se traduce directo a `OFFSET 40 LIMIT 20` en SQL y permite saltar a la página 7. Tiene dos problemas. Uno de rendimiento: para saltarse 100 000 filas, la base de datos igual las recorre. Y uno de corrección, que es el que importa aquí: **las posiciones se mueven**. Si mientras Renata mira la página 1 llegan dos pedidos nuevos al principio, todo se corre dos lugares, y la página 2 le repite los dos últimos que ya vio. Si en cambio un pedido sale de la lista, otro queda sin ver.

La segunda es por **cursor** (*cursor pagination* o *keyset pagination*): «dame 20 más viejos que el último que viste». La respuesta trae un **cursor**, un marcador opaco que el cliente devuelve tal cual en la petición siguiente; el servidor lo traduce a una condición como `WHERE pedido_id < 59518`, que con un índice es rápida en cualquier página. Como el cursor recuerda un elemento y no una posición, los pedidos que llegan o salen no lo mueven. A cambio, no se puede saltar a la página 7: solo avanzar.

*Diagrama: **Paginación por desplazamiento y por cursor sobre una lista que cambia.** Arriba, la página 1 de 4 en 4: 59521, 59520, 59519 y 59518, en verde. En la segunda fila, mientras se lee, llegan 59523 y 59522 al principio y todo se corre dos lugares. Abajo a la izquierda, en naranja, la página 2 por desplazamiento (`?desplazamiento=4&limite=4`) trae 59519, 59518, 59517 y 59516: dos repetidos. Abajo a la derecha, en verde, la página 2 por cursor (más viejos que el 59518) trae 59517, 59516, 59515 y 59514, sin repetir. Al pie: el desplazamiento cuenta posiciones, y las posiciones se mueven; el cursor recuerda el último que viste.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-5))

Los lineamientos piden cursor para las listas que cambian, como los pedidos, y la API v1 lo implementa así:

```
GET /api/v1/pedidos?limite=2

200 OK
Link: </api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ>; rel="next"

{"data": [{"pedidoId": 60236, …}, {"pedidoId": 60235, …}],
 "meta": {"limite": 2, "siguienteCursor": "YW50ZXNEZTo2MDIzNQ"}}
```

El cursor viaja en dos lugares: en `meta.siguienteCursor` para quien lee el cuerpo, y en la cabecera `Link` con la relación `next`, el estándar de enlaces del [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) que usa, por ejemplo, la API REST de GitHub. Cuando no hay más páginas, `siguienteCursor` es `null` y la cabecera no aparece. El cursor parece un texto al azar, pero es solo `antesDe:60235` codificado en Base64: opaco no quiere decir secreto, quiere decir que el cliente no lo arma ni lo interpreta, y así el servidor puede cambiar su formato sin romper a nadie.

Los **filtros** y el **orden** son parámetros de la consulta, con nombres en camelCase y valores simples:

- `?estado=entregado&clienteId=1042`: cada filtro es un campo del recurso con el valor buscado.
- `?orden=-creadoEn`: el campo por el que se ordena, con un signo menos para el orden descendente. Es el valor por defecto: lo más nuevo primero.
- `?limite=20`: cuántos por página, con un máximo (100 en la API). Sin máximo, cualquiera pide un millón.

Un parámetro que no sirve responde `400` con el código `parametro-invalido` y un detalle por cada problema. Lo que los lineamientos no piden es el **total** de elementos en cada página: contar todos los pedidos que cumplen un filtro obliga a la base de datos a recorrerlos todos, y en una tabla grande es lo más caro de la consulta. Si una pantalla lo necesita, se ofrece aparte. Cómo se escriben esos índices y por qué el `OFFSET` grande es lento está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

> **Laboratorio interactivo: Paginación por desplazamiento y por cursor sobre una lista que cambia mientras la recorres**
>
> Doce pedidos simulados, del 59521 al 59510, y dos lectores que recorren la misma lista: uno por desplazamiento y otro por cursor. Pide la página siguiente, haz llegar pedidos nuevos o saca de la lista uno que ya se vio, cambia el límite, y mira en cada columna las páginas que recibe cada lector, con los repetidos en naranja y la cuenta de saltados. Las cifras son las mismas de `paginacion.py`.
>
> La lista en el servidor, del más nuevo al más viejo (simulada):
>
> Se usa en la página: https://aaramirez.github.io/backend/14-lineamientos.html#14-lab-3

### Práctica (en la terminal): Recorre la lista de pedidos con el cursor

Vas a crear tres pedidos en la API v1 y recorrer la lista de dos en dos siguiendo el cursor. Necesitas el proyecto con el entorno virtual activado. En una terminal, desde `pedidos-ejemplo`, levanta la API con `python -m cap14_lineamientos.servidor`. En otra, también desde `pedidos-ejemplo`:

```
# Windows (PowerShell)
python -m cap14_lineamientos.paginacion
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=2"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ"
curl.exe -i "http://localhost:8000/api/v1/pedidos?limite=mil&estado=perdido"

# macOS y Linux
python -m cap14_lineamientos.paginacion
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap13_rest_de_verdad/peticiones/nuevo-pedido.json"
curl -i "http://localhost:8000/api/v1/pedidos?limite=2"
curl -i "http://localhost:8000/api/v1/pedidos?limite=2&cursor=YW50ZXNEZTo2MDIzNQ"
curl -i "http://localhost:8000/api/v1/pedidos?limite=mil&estado=perdido"
```

1. En la salida de `paginacion.py`, busca los repetidos y los saltados de cada forma.
2. En la primera página de la API, busca la cabecera `Link` y el campo `meta`.
3. Compara el cursor de la primera página con el que usa el comando siguiente.
4. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** `paginacion.py` muestra la página 2 por desplazamiento con `repetidos: [59519, 59518]` cuando llegan dos pedidos, y con `saltados: [59517]` cuando el 59520 sale de la lista; por cursor, ninguno. En la API, los tres pedidos nuevos son el 60234, el 60235 y el 60236. La primera página trae el 60236 y el 60235, `"siguienteCursor": "YW50ZXNEZTo2MDIzNQ"` y una cabecera `Link` con la dirección de la página siguiente, el mismo cursor y `rel="next"`. La segunda trae el 60234 y el 59521 con `"siguienteCursor": null`, y sin cabecera `Link`. La última responde `400` con `parametro-invalido` y dos detalles, uno para `limite` y otro para `estado`. Toda respuesta trae `X-Trace-Id`. Si reinicias el servidor, los pedidos nuevos desaparecen y el cursor apunta a otra lista.

## Fechas, dinero e identificadores en JSON

JSON tiene pocos tipos: texto, número, verdadero o falso, nulo, arreglo y objeto. No tiene fechas ni dinero, y sus números esconden una trampa. Los lineamientos fijan cómo viaja cada cosa.

**Las fechas van en ISO 8601 con zona horaria**: `"creadoEn": "2026-10-14T19:32:05-05:00"`. La **ISO 8601** es la norma internacional para escribir fechas y horas, y el **[RFC 3339](https://www.rfc-editor.org/rfc/rfc3339)** es el perfil que usan los protocolos de Internet: año, mes y día con guiones, la letra `T`, la hora y la diferencia con UTC. El `-05:00` dice que es la hora de la tienda, cinco horas menos que UTC: la de Quito, donde vive Renata. Sin zona, «19:32» es ambiguo para una tienda que vende en diez ciudades, y una fecha como `14/10/2026` además se lee distinto según el país. Una fecha sin hora (un día de entrega, una fecha de nacimiento) va solo con la fecha: `"2026-10-20"`. Y nunca como número de segundos desde 1970: es exacto, pero nadie lo puede leer en un registro.

**El dinero va como texto decimal, con su moneda**: `"total": {"monto": "173.70", "moneda": "USD"}`. La moneda va con su código de tres letras de la norma **ISO 4217** (`USD`, `PEN`, `MXN`), porque un monto sin moneda no es dinero. El monto va como texto y no como número por una razón que el proyecto muestra en vivo: los números de JSON se leen, en casi todos los lenguajes, como **coma flotante binaria** (*binary floating point*, el formato IEEE 754 de 64 bits), y en ese formato 0,1 no tiene representación exacta, como 1/3 no la tiene en decimal. En Python, `13.90 + 79.90 * 2`, el total del pedido 59521, da `173.70000000000002`. Con `Decimal`, da `173.70`. El error es diminuto, pero no desaparece: se acumula al sumar miles de pedidos, hace fallar una comparación tan simple como «¿el pago cubre el total?» y, al redondear, puede mover un céntimo que después alguien tiene que explicar en el cierre del mes. El servidor calcula en decimal (`Decimal` en Python, `BigDecimal` en Java, `decimal` en C#) y manda texto, para que el cliente no lo convierta a coma flotante sin darse cuenta. Hay otra convención pública válida: enteros en la unidad más chica de la moneda, como hace la API de Stripe (`"amount": 17370` son 173,70). Los lineamientos eligen el texto decimal porque se lee igual que en la factura.

*Diagrama: **Fechas, dinero e identificadores en JSON.** Arriba a la izquierda, el dinero: `13.90 + 2 × 79.90` da `173.70000000000002` en coma flotante (naranja) y `173.70` en decimal (verde), y debajo el JSON con el monto como texto y la moneda `USD`. Arriba a la derecha, la fecha `2026-10-14T19:32:05-05:00` subrayada por partes: fecha, hora y zona, con la nota de que `-05:00` es la hora de la tienda (Quito). Abajo, los identificadores: JavaScript lee todo número de JSON como coma flotante de 64 bits, exacto solo hasta 9 007 199 254 740 991 (2⁵³ − 1); el `pedidoId` 59521 cabe de sobra, y un identificador de 64 bits generado al azar va como texto.* ([ver el diagrama](https://aaramirez.github.io/backend/14-lineamientos.html#14-diagrama-6))

**Los identificadores** van como números mientras quepan, y como texto cuando no. JavaScript lee cualquier número de JSON como coma flotante de 64 bits, que representa sin error los enteros solo hasta 2⁵³ − 1, es decir 9 007 199 254 740 991. El pedido 59521 cabe de sobra. Pero un identificador de 64 bits generado por un sistema distribuido puede pasarse, y entonces el navegador lo redondea sin avisar: dos pedidos distintos quedan con el mismo número en la pantalla. Le pasó a Twitter en 2010, cuando sus identificadores crecieron, y por eso su API empezó a mandar cada uno dos veces, como número (`id`) y como texto (`id_str`). Los identificadores que no son números (un UUID, un código como `SKU-00017`) siempre van como texto.

### Práctica (en la terminal): El mismo error en dos formatos, y el céntimo que se pierde

Vas a ver el error 404 de la API con el sobre de los lineamientos y con *Problem Details*, y a comprobar en tu Python el total del pedido 59521 en coma flotante y en decimal. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap14_lineamientos.demo
python -m cap14_lineamientos.codigos
python -m pytest cap14_lineamientos
```

1. En la primera parte de la demo, une cada campo del sobre con su equivalente en *Problem Details*.
2. Busca los dos `Content-Type` que imprime.
3. Lee la última parte: el total del pedido 59521 en `float` y en `Decimal`.

**Qué observar:** los dos errores llevan el mismo `traceId` (`9daa37e51b591d75`, de una semilla fija). El `codigo` `pedido-no-encontrado` reaparece al final de la URI de `type`, el `mensaje` pasa a `detail`, y `title` dice «Pedido no encontrado», igual para cualquier pedido que falte. El primero es `application/json` y el segundo `application/problem+json`. Al final, `0.1 + 0.2` da `0.30000000000000004` en `float` y `0.3` en `Decimal`, y el pedido 59521 da `173.70000000000002` contra `173.70`. `codigos.py` imprime las diez situaciones del laboratorio con su código y su porqué, y las pruebas terminan con `11 passed`: una de ellas pasa cada respuesta de la API por el revisor.

> **En la práctica.** Las guías públicas de APIs no se quedan en un documento: los equipos que las toman en serio las revisan con programas. Zalando, que publica sus *RESTful API Guidelines*, mantiene además **Zally**, un revisor de código abierto que lee la descripción OpenAPI de una API y marca las reglas que no cumple, como hace en pequeño `revisor.py` con una respuesta. Lo mismo hace **Spectral**, de Stoplight, con reglas que cada equipo escribe a su medida. El efecto en un equipo como el de Diego es que los lineamientos dejan de depender de la memoria del revisor de turno: la revisión automática marca el `success` o la ruta en singular antes de que llegue a una persona, y la discusión humana se queda con lo que un programa no puede juzgar, como si un recurso está bien elegido. El capítulo siguiente escribe esa descripción OpenAPI para la API de pedidos.

## Lo que te llevas

**Una API predecible: el mismo sobre, los mismos códigos y los mismos nombres en todos los servicios.** El problema era que REST dice qué restricciones cumplir, pero no cómo nombrar, versionar ni responder, y cada equipo resolvía a su manera. Estos lineamientos de referencia fijan esas decisiones para la API de pedidos y para los demás cursos de la biblioteca: recursos en plural y en kebab-case con JSON en camelCase, la versión mayor en la ruta, el código de estado más específico para cada caso (con 400 y 422, 401 y 403, y el 404 que esconde lo ajeno bien separados), el éxito dentro de `data` sin campos que repitan el código, los errores con `codigo`, `mensaje`, `detalles` y un `traceId` que lleva al registro, la paginación por cursor con `meta` y `Link`, y las fechas con zona, el dinero en decimal con su moneda y los identificadores grandes como texto. *Problem Details* ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) es la alternativa estándar para los errores, y la elección depende de quién lee la API. Lo que no se negocia es usar una sola forma en todos lados. El capítulo siguiente escribe todo esto en un contrato que una máquina puede leer.

## Pruébate

### Pruébate

- **¿Por qué la ruta usa kebab-case y el JSON camelCase, en lugar de un solo estilo?**
  Respuesta: En la ruta, las minúsculas con guiones evitan sorpresas con servidores que no distinguen mayúsculas y con guiones bajos que se esconden en un enlace subrayado. En el JSON, camelCase es la forma en que JavaScript, el lenguaje de casi todos los clientes, nombra sus propiedades.
- **¿Cuándo merece una API pasar de `/api/v1` a `/api/v2`?**
  Respuesta: Solo ante un cambio que rompe a los clientes: quitar o renombrar un campo de la respuesta, volver obligatorio uno de la petición, cambiar un tipo. Agregar un campo opcional no la merece.
- **¿Qué problema trae un campo `"success": true` en el cuerpo?**
  Respuesta: Repite lo que ya dice el código de estado, y lo repetido termina contradiciéndose: aparecen respuestas `200` con `"success": false`, y nadie sabe si salió bien.
- **Un pedido llega con una línea de cantidad 0. ¿400 o 422, y por qué?**
  Respuesta: 422, en estos lineamientos: el JSON se pudo leer, pero no cumple una regla del negocio. El 400 queda para lo que no se pudo leer (JSON roto, un parámetro con un valor imposible).
- **¿Para quién es cada parte de un error: `codigo`, `mensaje`, `detalles` y `traceId`?**
  Respuesta: El código es para el programa (estable, en kebab-case), el mensaje para la persona, los detalles para marcar cada campo y el `traceId` para encontrar la petición en el registro.
- **¿Por qué la paginación por desplazamiento repite pedidos cuando llegan pedidos nuevos, y el cursor no?**
  Respuesta: Porque el desplazamiento cuenta posiciones, y los pedidos nuevos al principio corren todo hacia atrás. El cursor recuerda el último elemento visto y pide los que vienen después de él.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el ***JSON hijacking*** y qué cambio en los navegadores lo volvió imposible?
   Pista: busca «JSON hijacking array constructor».
2. ¿Qué diferencia hay entre el **redondeo bancario** (*banker's rounding*, al par) y el redondeo hacia arriba en la mitad, y cuál usa `Decimal.quantize` de Python por defecto?
   Pista: busca «ROUND_HALF_EVEN Python decimal».
3. ¿Cómo se pagina por cursor cuando la lista se ordena por un campo que se repite, como una fecha con dos pedidos en el mismo segundo?
   Pista: busca «keyset pagination tie breaker».
4. ¿Qué son los **identificadores ordenables por tiempo** como Snowflake, ULID o UUID versión 7, y por qué se usan en sistemas distribuidos?
   Pista: busca «UUIDv7 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)».
5. ¿Qué es la cabecera `Deprecation` y en qué se diferencia de `Sunset`?
   Pista: busca «[RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) Deprecation header».

## Para saber más

### Para saber más

- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457) · el estándar alternativo para los errores, que reemplazó al RFC 7807, en inglés
- [RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/) · las guías públicas de Zalando, una de las más completas, con reglas numeradas y su porqué, en inglés
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) · las guías de Microsoft para sus APIs REST, en inglés
- [Using pagination in the REST API](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) · cómo pagina la API de GitHub con la cabecera Link, en inglés
- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) · el perfil de ISO 8601 que usan los protocolos de Internet, en inglés

---

# Contrato primero con OpenAPI

*Una API es una promesa entre equipos: la app promete pedir de cierta forma y el servicio de pedidos promete responder de cierta forma. Mientras esa promesa vive en la cabeza de Diego o en un documento que nadie actualiza, se rompe sin que nadie lo note. Este capítulo la escribe en un formato que leen las personas y las máquinas, OpenAPI 3.1: compara escribir el contrato antes del código con generarlo desde el código, recorre el documento por dentro, reutiliza el sobre y los errores de los lineamientos con referencias, y saca del mismo archivo la documentación navegable, un cliente generado, la validación en el borde, las pruebas de contrato y un detector de cambios que rompen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/15-openapi.html.

## Contrato primero frente a código primero

Con los lineamientos del capítulo anterior, la API de pedidos ya tiene reglas claras. Pero cuando el equipo de la app le pregunta a Diego Paz «¿qué campos trae un pago?», él abre su código y busca. Cuando la bodega quiere saber qué códigos de error puede recibir, Diego escribe un correo. Y el día que alguien del equipo de pagos cambia el nombre de un campo «porque se leía mejor», la app instalada en miles de teléfonos empieza a mostrar «NaN USD» en el total, y nadie entiende por qué hasta que alguien compara las respuestas a mano.

> **Imagínalo así.** Piensa en los planos de una casa. Un arquitecto los dibuja antes de que llegue el primer albañil, y todos trabajan con ellos: el electricista sabe dónde van los enchufes sin esperar a que se levanten las paredes, el carpintero corta las puertas a la medida y el inspector compara lo construido con lo dibujado. También se puede hacer al revés: construir primero y dibujar los planos de lo que quedó. Sirve para registrar, pero ya no para coordinar, y lo que el albañil hizo «porque se veía mejor» quedó en el plano como si se hubiera decidido.

Un **contrato de API** (*API contract*) es la descripción precisa de lo que la API acepta y devuelve: sus rutas, sus métodos, sus parámetros, los cuerpos de cada petición y de cada respuesta, y los errores posibles. Hay dos formas de llegar a él:

- **Contrato primero** (*contract-first*, también *design-first* o *API-first*): el equipo escribe el contrato antes que el código, lo discute con quienes lo van a usar, y después el servidor se programa para cumplirlo. El contrato es la fuente; el código lo cumple.
- **Código primero** (*code-first*): se programa el servidor y el contrato se genera desde el código, con anotaciones o con los tipos del framework. El código es la fuente; el contrato lo describe.

*Diagrama: **Contrato primero frente a código primero.** Arriba, contrato primero: la app, pagos, la bodega y Diego acuerdan, escriben `openapi.json` (resaltado como «la fuente») y de ahí salen, en paralelo desde el día 1, el servidor que se valida contra el contrato, la app que trabaja contra un servidor simulado y la documentación. Abajo, código primero: el código es la fuente, FastAPI genera el documento OpenAPI, los demás equipos lo ven después, y lo que el código hizo sin querer (un 422 con otra forma) ya es parte de la API. Al pie, cuándo conviene cada uno.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-1))

Las dos funcionan, y la diferencia está en quién se entera y cuándo. Con el contrato primero, el equipo de la app puede empezar el mismo día, contra un servidor simulado que responde con los ejemplos del contrato, sin esperar a que Diego termine. La discusión sobre si un campo se llama `total` o `importe` ocurre una vez, en una revisión del contrato, y no en producción. Con el código primero, el contrato nunca está desactualizado, porque sale del código; pero refleja todo lo que el código hace, también lo que nadie decidió.

El proyecto del curso tiene la prueba. `cap15_openapi/codigo_primero.py` escribe dos operaciones de la API de pedidos con **FastAPI**, el framework de Python que genera OpenAPI desde los tipos de Pydantic, y compara lo que genera con el contrato escrito a mano. FastAPI documenta, por su cuenta, un `422` en cada operación con un esquema propio, `HTTPValidationError`, cuyo único campo es `detail`: no es el sobre de errores de los lineamientos. Y no documenta el `404` del pedido que no existe, porque ese error se lanza adentro de la función y el framework no lo ve. Nada de eso está mal en FastAPI: el contrato generado describe con exactitud lo que el código hace. Para que diga lo que el equipo decidió, hay que decírselo al código (`responses=` en cada ruta y un manejador propio para los errores de validación).

Una regla práctica: contrato primero cuando varios equipos dependen de la API, cuando es pública o cuando el contrato se discute con alguien que no programa el servidor; código primero para un servicio interno de un solo equipo que cambia rápido. La API de pedidos, que usan la app, la web y la bodega, va con contrato primero. En el curso [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html), la API de la lista de tareas sigue el camino contrario, generando OpenAPI desde los esquemas de Zod, y es una buena comparación.

## OpenAPI por dentro: rutas, operaciones, esquemas y componentes

**OpenAPI** (*OpenAPI Specification*, OAS) es el formato estándar para escribir ese contrato, en JSON o en YAML. Nació en 2011 como **Swagger**, creado por Tony Tam en la empresa Wordnik. En noviembre de 2015 la especificación pasó a la **OpenAPI Initiative**, dentro de la Linux Foundation, y tomó su nombre actual; «Swagger» quedó como la marca de un grupo de herramientas. La versión 3.0 es de 2017. La 3.1.0, de febrero de 2021, adoptó por completo **JSON Schema** (*JSON Schema*, el estándar para describir la forma de un documento JSON), y la 3.1.1, de octubre de 2024, corrigió y aclaró su texto. La 3.2.0 salió en septiembre de 2025. El contrato de la API de pedidos usa la 3.1.1, igual que el de TypeScript.

*Diagrama: **Un documento OpenAPI por dentro.** A la izquierda, un árbol: la raíz `openapi: 3.1.1`, de la que cuelgan `info` (título y versión 1.0.0), `servers` (la dirección base con `/api/v1`), `paths` y `components`. Dentro de `paths`, la ruta `/pedidos/{pedidoId}`, con sus `parameters` comunes y la operación `get` (`operationId: obtenerPedido`, `summary` y `responses` con la 200 y la 404). A la derecha, la caja de `components` con sus cuatro cajones: `schemas` (Pedido, Dinero, Pago, Error, Meta…), `responses` (NoEncontrado, Conflicto, NoProcesable…), `parameters` (PedidoId, PagoId) y `headers` (XTraceId, Location). Flechas punteadas van de la operación a los componentes: son las referencias.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-2))

El contrato de la API de pedidos está en `cap15_openapi/openapi.json`, con 5 rutas, 7 operaciones y 22 esquemas. Sus partes, de arriba abajo:

- **`openapi`** dice qué versión de la especificación se usa.
- **`info`** tiene el título y la **versión del contrato** (`1.0.0`), que no es la de la ruta: la ruta lleva solo el número mayor (`v1`); el contrato puede ir por la 1.3.0 mientras siga siendo compatible.
- **`servers`** da la dirección base: `http://localhost:8000/api/v1`. Las rutas se escriben a partir de ahí.
- **`paths`** tiene una entrada por **ruta** (`/pedidos/{pedidoId}`), y dentro, una **operación** (*operation*) por método: `get`, `post`. Cada operación tiene un `operationId` único (`obtenerPedido`), que los generadores usan como nombre de función, un `summary`, sus `parameters` (en la ruta, en la consulta o en una cabecera), su `requestBody` si recibe un cuerpo, y sus `responses`, una por código de estado.
- **`components`** guarda lo que se reutiliza: esquemas, respuestas, parámetros y cabeceras.

Así se ve la operación que devuelve un pedido. El proyecto guarda el contrato en JSON, porque Python lo lee sin instalar nada; los fragmentos se muestran en YAML, que es lo mismo con menos llaves y comillas, y lo que la mayoría de los equipos escribe a mano:

```
paths:
  /pedidos/{pedidoId}:
    parameters:
      - $ref: "#/components/parameters/PedidoId"
    get:
      operationId: obtenerPedido
      tags: [pedidos]
      summary: Devuelve un pedido
      responses:
        "200":
          description: El pedido
          headers:
            X-Trace-Id:
              $ref: "#/components/headers/XTraceId"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/RespuestaPedido"
        "404":
          $ref: "#/components/responses/NoEncontrado"
```

Y así el esquema del dinero, en JSON Schema. Fíjate que el contrato no dice solo «texto»: el patrón exige dos decimales, como piden los lineamientos.

```
components:
  schemas:
    Dinero:
      type: object
      description: Un monto con su moneda. El monto es texto decimal, nunca un número de coma flotante.
      required: [monto, moneda]
      properties:
        monto:   {type: string, pattern: "^-?[0-9]+\\.[0-9]{2}$", examples: ["173.70"]}
        moneda:  {type: string, pattern: "^[A-Z]{3}$", examples: ["USD"]}
      additionalProperties: false
```

`required` lista los campos obligatorios, `additionalProperties: false` prohíbe campos que el contrato no nombra, y `examples` da valores de muestra que la documentación y los servidores simulados usan. Un detalle de la versión 3.1: un campo que puede ser nulo se escribe como en JSON Schema, con una lista de tipos (`type: [string, "null"]`, como `siguienteCursor` en el esquema `Meta`), y ya no con el `nullable: true` de la 3.0.

> **Laboratorio interactivo: Editor de OpenAPI con vista previa: escribe el contrato de pedidos y mira la documentación**
>
> A la izquierda, una versión corta del contrato de pedidos en YAML, que puedes editar; a la derecha, la documentación que sale de él, con cada operación, sus parámetros, su cuerpo y sus respuestas, y los esquemas con sus campos obligatorios marcados con asterisco. Debajo, los problemas que detendrían a un generador. Prueba las variantes: agregar la operación de pago, romper una referencia, olvidar declarar el parámetro de la ruta o dejar una operación sin respuestas.
>
> Escribe el contrato en YAML (a la izquierda) y mira la documentación que sale de él (a la derecha). El editor entiende un subconjunto de YAML: claves, listas con guion, listas entre corchetes y texto entre comillas.
>
> Se usa en la página: https://aaramirez.github.io/backend/15-openapi.html#15-lab-1

## Reutilizar el sobre y los errores con `$ref`

Las siete operaciones de la API de pedidos responden errores, y todos tienen la misma forma: `{"error": {"codigo", "mensaje", "detalles"}, "traceId"}`. Escribir ese esquema siete veces sería invitar a que una de las copias quede distinta. OpenAPI resuelve la repetición con **referencias**: un objeto con una sola clave, `$ref`, cuyo valor es la dirección de otra parte del documento. La dirección es un **puntero JSON** (*JSON Pointer*, [RFC 6901](https://www.rfc-editor.org/rfc/rfc6901)): `#` es la raíz del documento y cada `/` baja un nivel, así que `#/components/schemas/Error` es el esquema `Error` dentro de `components`.

El contrato usa referencias en tres niveles:

1. **Un esquema para el error.** `Error` se define una sola vez, con su patrón de kebab-case para `codigo` y su `traceId` de 16 caracteres hexadecimales.
2. **Una respuesta por tipo de error.** `components/responses` tiene `NoEncontrado`, `Conflicto`, `NoProcesable`, `PeticionInvalida` y `TipoNoSoportado`: cada una con su descripción, la cabecera `X-Trace-Id` y el esquema `Error`. Una operación que puede responder 404 escribe una línea que apunta a `NoEncontrado`.
3. **Un esquema por respuesta de éxito.** El sobre `data` envuelve cosas distintas en cada operación, así que no puede ser un solo esquema. El contrato define uno por forma: `RespuestaPedido` es `data` con un `Pedido` adentro, `RespuestaPago` es `data` con un `Pago`, `ListaPedidos` es `data` con un arreglo de pedidos más `meta`. Cada uno, a su vez, apunta a los esquemas de adentro.

```
components:
  schemas:
    RespuestaPedido:
      type: object
      required: [data]
      properties:
        data:
          $ref: "#/components/schemas/Pedido"
      additionalProperties: false
  responses:
    NoEncontrado:
      description: El recurso no existe
      headers:
        X-Trace-Id:
          $ref: "#/components/headers/XTraceId"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
```

*Diagrama: **Reutilizar el sobre y los errores con referencias.** A la izquierda, cuatro operaciones: `obtenerPedido`, `crearPedido`, `pagarPedido` y `cancelarPedido`. Sus errores (flechas naranjas) apuntan a tres respuestas reutilizables, `NoEncontrado`, `Conflicto` y `NoProcesable`, que apuntan las tres a un solo esquema, `Error`. Sus éxitos apuntan a `RespuestaPedido` y `RespuestaPago`, que apuntan a `Pedido` y `Pago`, y estos dos, a su vez, a `Dinero` (por `total`, `precioUnitario` y `monto`). Al pie: si mañana el error gana un campo, se cambia en un lugar y llega a las siete operaciones.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-3))

¿Por qué no un sobre «genérico», `Respuesta` de cualquier cosa? Porque OpenAPI no tiene genéricos como TypeScript o Java. La versión 3.1 heredó de JSON Schema una herramienta que se le parece (las referencias dinámicas), pero casi ningún generador la entiende todavía, y el resultado sería un contrato que solo algunas herramientas leen. Un esquema por forma de respuesta es más largo y lo entiende todo el mundo. La otra opción habitual es componer con `allOf` («esto es un sobre y además tiene un `data` de tipo `Pedido`»), que también funciona, a costa de documentación más difícil de leer.

Un aviso práctico sobre el editor de Swagger o cualquier visor: las referencias se resuelven dentro del mismo archivo, como aquí, o hacia otros archivos (`comun.yaml#/components/schemas/Error`). Un contrato partido en varios archivos sirve cuando varias APIs comparten el sobre y los errores: el error de los lineamientos se escribe una vez para todos los servicios de la casa.

## Documentación navegable

El primer producto de un contrato es la documentación, y sale sola. **Swagger UI**, la herramienta más conocida, lee el documento OpenAPI y dibuja una página con cada operación agrupada por etiqueta (`tags`), sus parámetros, sus esquemas desplegables y un botón **Try it out** que llama a la API desde la misma página. **Redoc** produce una página de tres columnas, más parecida a un manual. Las dos son de código abierto, y muchos frameworks las incluyen: FastAPI sirve Swagger UI en `/docs` y Redoc en `/redoc` sin configurar nada.

La ventaja de fondo no es estética: la documentación **no se puede desactualizar** mientras el contrato sea la fuente, porque es el contrato mismo, dibujado. El correo de Diego explicando los códigos de error deja de hacer falta. Y como la página permite probar, el equipo de la app puede explorar la API antes de escribir una línea de código.

### Práctica (en la terminal): Abre la documentación de la API de pedidos y pruébala desde el navegador

Vas a levantar la API validada contra el contrato y a navegar su documentación con Swagger UI. La página descarga Swagger UI de un CDN público, así que necesitas Internet. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea del servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m cap15_openapi.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m cap15_openapi.servidor
```

1. Abre `http://localhost:8000/docs` en el navegador.
2. Despliega `GET /pedidos/{pedidoId}`, presiona **Try it out**, escribe `59521` y presiona **Execute**. Repite con `99999`.
3. Despliega `POST /pedidos`, presiona **Try it out** y agrega al cuerpo de ejemplo un campo `"cupon": "GRATIS"`. Ejecuta.
4. Abre `http://localhost:8000/openapi.json` en otra pestaña. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** la página muestra las siete operaciones agrupadas en `pedidos` y `pagos`, con los esquemas al final; en `Dinero`, el patrón del monto. El 59521 responde `200` con el total `"173.70"`, y entre las cabeceras de la respuesta que muestra la página está `X-Trace-Id`. El 99999 responde `404` con `pedido-no-encontrado`. El cuerpo con el cupón responde `422` con el código `cuerpo-invalido` y el detalle `{"campo": "cuerpo.cupon", "problema": "no está en el contrato"}`: el borde lo rechazó antes de que llegara a la API, porque el esquema `NuevoPedido` tiene `additionalProperties: false`. En la terminal del servidor aparece una línea por petición. El documento de `/openapi.json` es el mismo archivo del proyecto, con `servers` cambiado para que la página llame a este servidor.

## Generar clientes y servidores (los tipos generados en TypeScript están en ese curso)

Si el contrato dice exactamente qué acepta y devuelve cada operación, el código que llama a la API se puede escribir solo. Un **generador de código** (*code generator*) lee el documento OpenAPI y produce un **cliente** (*client SDK*): una clase con un método por operación, que arma la URL, pone las cabeceras, convierte el JSON y lanza un error con forma cuando la respuesta no es un éxito. Del mismo documento puede salir un **esqueleto del servidor** (*server stub*): las rutas, los modelos y las firmas de cada manejador, para que el equipo solo escriba la lógica.

Las herramientas públicas más usadas:

- **OpenAPI Generator**, un proyecto comunitario que nació en 2018 como continuación de swagger-codegen, genera clientes y servidores para decenas de lenguajes y frameworks (Java con Spring, Kotlin, C#, Go, Python, TypeScript, PHP, Ruby, Rust…). Corre sobre Java.
- **openapi-python-client** genera clientes de Python con tipos, y **datamodel-code-generator** genera los modelos de Pydantic desde los esquemas.
- **openapi-typescript** genera los tipos de TypeScript, sin código que se ejecute, y **Orval** o **Hey API** generan además las funciones. Cómo se usan esos tipos de punta a punta está en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html).

*Diagrama: **Lo que sale de un contrato.** En el centro, `openapi.json`. Alrededor, seis cosas que salen de él, cada una con herramientas públicas de ejemplo y, cuando existe, su versión pequeña en el proyecto: la documentación navegable (Swagger UI, Redoc; en el proyecto, `/docs`), los clientes generados (OpenAPI Generator, openapi-python-client, openapi-typescript; `cliente_generado.py`), el esqueleto del servidor (OpenAPI Generator, datamodel-code-generator), el servidor simulado (Prism, que responde con los ejemplos del contrato antes de que exista el servidor de verdad), la validación en el borde (openapi-core, jsonschema; `validador.py` y `borde.py`) y las pruebas y los cambios (Schemathesis, oasdiff; `test_contrato.py` y `cambios.py`).* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-4))

El proyecto trae un generador de juguete, en lugar de instalar uno de verdad: `generar_cliente.py` lee el contrato y escribe `cliente_generado.py`, con una clase `ClientePedidos` que tiene un método por `operationId` (`obtener_pedido`, `crear_pedido`, `pagar_pedido`…) y un `ErrorApi` con el `codigo` y el `traceId` del sobre. Un fragmento de lo que escribe:

```
class ClientePedidos:
    def __init__(self, base: str = "http://localhost:8000/api/v1") -> None:
        self.base = base.rstrip("/")

    def obtener_pedido(self, pedido_id: int) -> dict:
        """GET /pedidos/{pedidoId}: Devuelve un pedido."""
        return self._llamar("GET", f"/pedidos/{pedido_id}", {}, None, {})

    def pagar_pedido(self, pedido_id: int, cuerpo: dict, *, idempotency_key=None) -> dict:
        """POST /pedidos/{pedidoId}/pagos: Paga un pedido que está «creado»."""
        return self._llamar("POST", f"/pedidos/{pedido_id}/pagos", {}, cuerpo,
                            {"Idempotency-Key": idempotency_key})
```

Fíjate en `idempotency_key`: el contrato declara la cabecera `Idempotency-Key` en la operación de pago, y el generador la convirtió en un argumento. Para qué sirve es el tema del capítulo 16. La regla más importante con el código generado es que **no se edita a mano**: si algo tiene que cambiar, se cambia el contrato y se vuelve a generar. Por eso el proyecto tiene una prueba que regenera el cliente y lo compara con el archivo guardado; si alguien cambió el contrato y se olvidó de regenerar, la prueba falla.

### Práctica (en la terminal): Genera el cliente y compáralo con el contrato que genera FastAPI

Vas a regenerar el cliente desde el contrato, usarlo contra el servidor, y después instalar FastAPI para ver el contrato que sale del código. Necesitas el proyecto con el entorno virtual activado. En una terminal, desde `pedidos-ejemplo`, levanta el servidor con `python -m cap15_openapi.servidor`. En otra, también desde `pedidos-ejemplo`:

```
python -m cap15_openapi.generar_cliente
python -c "from cap15_openapi.cliente_generado import ClientePedidos as C; print(C().obtener_pedido(59521)['data']['total'])"
python -c "from cap15_openapi.cliente_generado import ClientePedidos as C; C().obtener_pedido(99999)"
pip install -r cap15_openapi/requisitos.txt
python -m cap15_openapi.codigo_primero
```

1. Abre `cap15_openapi/cliente_generado.py` y busca el método de cada una de las siete operaciones.
2. Lee la última línea del error del tercer comando.
3. En la salida de `codigo_primero`, compara las respuestas que documenta FastAPI con las del contrato escrito.
4. Al terminar, detén el servidor con Ctrl+C.

**Qué observar:** el generador imprime `escrito cliente_generado.py`, y el archivo no cambia si el contrato no cambió. El segundo comando imprime `{'monto': '173.70', 'moneda': 'USD'}`. El tercero termina con `cap15_openapi.cliente_generado.ErrorApi: 404 pedido-no-encontrado: No existe el pedido 99999. (traceId …)`: el cliente convirtió el sobre de error en una excepción con el código y el `traceId`. `codigo_primero` imprime `FastAPI genera OpenAPI 3.1.0`, que cada operación responde `200, 422` o `201, 422`, que su 422 usa `HTTPValidationError` con el campo `['detail']`, y que el contrato escrito documenta además el `['404']`. FastAPI 0.163.2 es la única dependencia del capítulo y solo la usa este archivo; sin ella, todo lo demás funciona.

## Validar peticiones y respuestas contra el contrato

Un contrato que solo se lee es una promesa de palabra. Un contrato que se ejecuta en cada petición es una garantía. **Validar contra el contrato** (*contract validation*) es comprobar, en el borde del servicio, que cada petición que entra y cada respuesta que sale cumplen los esquemas del documento OpenAPI.

*Diagrama: **Validar en el borde.** Cuatro participantes: la app, el borde con el contrato (resaltado), la API de pedidos y el registro. Camino bueno: ① la app envía `POST /api/v1/pedidos`; ② el borde comprueba que el cuerpo cumple `NuevoPedido` y lo deja pasar; ③ la API crea el 60234; ④ el borde comprueba que la respuesta cumple `RespuestaPedido`; ⑤ la app recibe `201` con `Location`. Camino malo, en naranja: ⑥ la app envía un cuerpo con `"cupon": "GRATIS"`; ⑦ el borde responde `422 cuerpo-invalido` con el detalle «`cuerpo.cupon`: no está en el contrato», y la API ni se entera. Una línea punteada al registro: si es la respuesta la que se sale del contrato, pasa, y queda un aviso con su `traceId`.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-5))

Las dos direcciones protegen cosas distintas:

- **Validar la petición** protege a la API. Un campo con el tipo equivocado, un parámetro fuera de rango o un campo que nadie pidió se rechazan antes de llegar a la lógica, con un error que sigue los lineamientos: `400 parametro-invalido` si es la consulta, `422 cuerpo-invalido` si es el cuerpo, con un detalle por problema. La lógica del negocio no tiene que repetir esas comprobaciones.
- **Validar la respuesta** protege a los clientes. Si una refactorización hace que el total salga como número, el contrato lo detecta antes de que lo note la app. En desarrollo y en las pruebas conviene que eso falle; en producción, que avise en el registro sin cortar la respuesta, porque un cliente que tolera el cambio es mejor que uno que recibe un 500.

El proyecto lo hace con dos archivos. `validador.py` implementa, con la biblioteca estándar, el pedazo de JSON Schema que usa el contrato (tipos, campos obligatorios, campos extra, enumeraciones, patrones, mínimos y máximos, listas y fechas), resuelve las referencias y encuentra la operación que corresponde a cada ruta. `borde.py` lo pone delante de la API del capítulo 14. En un proyecto real no se escribe el validador: en Python se usan **jsonschema** u **openapi-core**; en Java, el validador de Atlassian o los filtros de Spring; en Node, middleware como express-openapi-validator. FastAPI, NestJS o ASP.NET validan la entrada con sus propios modelos, que es la misma idea con el código como fuente.

Un efecto que se ve en la práctica anterior: como el esquema `NuevoPedido` tiene `additionalProperties: false`, un campo de más se rechaza. Es una decisión de diseño, no una obligación. Rechazar lo desconocido evita errores silenciosos (un cliente que escribe `cantdad` y cree que mandó la cantidad), pero vuelve más difícil que un cliente nuevo mande campos que el servidor todavía no conoce. Para las respuestas, en cambio, el contrato es estricto con lo que promete, y los clientes harían bien en ser tolerantes con lo que no conocen.

## Pruebas de contrato y cambios que rompen

Validar en el borde detecta los problemas cuando ya están corriendo. Las **pruebas de contrato** (*contract tests*) los detectan antes, en cada cambio, como cualquier otra prueba automática. Hay dos familias:

- **Del lado del proveedor** (*provider-side*): el equipo del servicio comprueba que su API cumple el contrato. En el proyecto, `test_contrato.py` hace trece peticiones reales a la API (una o más por cada operación y por cada respuesta de éxito documentada, más los errores principales) y valida cada respuesta contra `openapi.json`. Una prueba más comprueba que **ninguna operación del contrato quedó sin probar**: si alguien agrega una ruta al contrato y no le escribe un caso, falla. Herramientas como **Schemathesis** van más lejos: generan miles de peticiones a partir del contrato, incluidas las raras (textos vacíos, números enormes, caracteres extraños), y avisan de cada respuesta que se sale de lo documentado.
- **Dirigidas por el consumidor** (*consumer-driven contracts*): cada cliente escribe lo que espera de la API (la app espera que el pedido traiga `total` con `monto` y `moneda`), y el proveedor corre esas expectativas en su propio proceso de integración. Así el servicio sabe, antes de publicar, qué cliente rompería un cambio. Ian Robinson describió el patrón en 2006, y **Pact** es la herramienta de código abierto más usada para aplicarlo.

El archivo `rojo_contrato.py` muestra por qué valen la pena. Simula una «mejora» que nadie revisó: el dinero pasa a salir como `float`. La API sigue respondiendo `200`, una prueba manual con el navegador no nota nada (el total se ve como `173.7`), y la prueba de contrato falla con tres problemas: los dos `precioUnitario` y el `total`, «se esperaba object y llegó float».

La otra mitad del problema es el contrato que cambia. No todo cambio en `openapi.json` es igual: algunos son **compatibles** (*backward compatible*), y los clientes que ya existen siguen funcionando sin tocar nada; otros son **cambios que rompen** (*breaking changes*). La regla de fondo es una sola: el cliente que ya existe debe seguir funcionando. En lo que el servidor devuelve, quitar o cambiar de tipo rompe, y agregar no rompe. En lo que el servidor recibe, exigir algo nuevo rompe, y aceptar algo más no rompe. Es una versión acotada de la vieja recomendación de Jon Postel en la especificación de TCP ([RFC 761](https://www.rfc-editor.org/rfc/rfc761), de 1980): ser conservador en lo que se hace y liberal en lo que se acepta.

*Diagrama: **Cambios que rompen y cambios compatibles.** Una tabla con ocho tipos de cambio y su efecto en lo que el servidor recibe y en lo que devuelve. Agregar un campo opcional: compatible en los dos lados. Exigir un campo nuevo o volver obligatorio uno: rompe en lo que recibe. Quitar o renombrar un campo (`total` → `importe`): rompe en lo que devuelve. Cambiar el tipo (el monto de texto a número): rompe en los dos. Que un campo deje de venir siempre: rompe en lo que devuelve. Quitar un valor de un enum: rompe en lo que recibe. Agregar un valor a un enum (un pago «pendiente»): compatible en lo que recibe y «cuidado» en lo que devuelve. Quitar una operación rompe; agregar una es compatible. Al pie, la regla del cliente que ya existe.* ([ver el diagrama](https://aaramirez.github.io/backend/15-openapi.html#15-diagrama-6))

El caso de la enumeración merece su palabra aparte. Agregar `pendiente` a los estados de un pago no cambia nada para un cliente que muestra el estado como texto. Pero una app que hizo un `switch` sobre los tres estados conocidos, sin caso por defecto, se encuentra con un valor que nunca vio. El contrato es compatible y el cliente igual se cae. Por eso el detector del proyecto lo marca «cuidado», y por eso los lineamientos de muchas empresas piden documentar desde el principio que una enumeración de respuesta puede crecer.

`cambios.py` compara dos versiones del contrato y clasifica cada diferencia. Con `--demo`, aplica uno por uno los ocho cambios del laboratorio siguiente. En producción se usan herramientas como **oasdiff**, que hacen lo mismo con cientos de reglas y se corren en el proceso de integración: si un cambio rompe, la revisión se detiene hasta que alguien decida si se publica una versión mayor. Un cambio que rompe no está prohibido; está prohibido publicarlo como si no rompiera. Sube el número mayor del contrato (`info.version: 2.0.0`), va en `/api/v2`, y la v1 sigue viva con su fecha de retiro, como vio el capítulo 14 y detalla el capítulo 23.

> **Laboratorio interactivo: Detector de cambios que rompen: modifica el contrato y mira qué clientes se caen**
>
> Ocho cambios posibles al contrato de pedidos (agregar un campo, renombrar el total, volver obligatorio el motivo de la cancelación, un estado de pago nuevo, quitar una operación, cambiar el tipo del monto, agregar una operación y volver obligatorio un parámetro) y tres clientes en producción: la app móvil instalada, la web de la tienda y el servicio de envíos de la bodega. Marca uno o varios cambios y mira la clasificación de cada uno, qué cliente se cae y por qué, y qué versión debería llevar el contrato. Las clasificaciones son las mismas que imprime `cambios.py --demo`.
>
> Marca uno o varios cambios al contrato de la API de pedidos y mira qué clientes, que ya están en producción, se caen.
>
> Se usa en la página: https://aaramirez.github.io/backend/15-openapi.html#15-lab-2

### Práctica (en la terminal): Corre las pruebas de contrato, rómpelas y clasifica los cambios

Vas a correr las pruebas de contrato del capítulo, la que falla a propósito y el detector de cambios. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m pytest cap15_openapi
python -m pytest cap15_openapi/rojo_contrato.py
python -m cap15_openapi.cambios --demo
```

1. Cuenta cuántas pruebas pasan en el primer comando y cuál se salta, si no instalaste FastAPI en la práctica anterior.
2. En el segundo, lee los problemas que encontró el contrato.
3. En el tercero, busca los dos cambios que no rompen nada y el que pide cuidado.
4. Abre `cap15_openapi/test_contrato.py` y busca la lista `CASOS`: cada línea es una petición con el código que debe responder.

**Qué observar:** con FastAPI instalado, el primer comando termina con `10 passed`; sin él, con `9 passed, 1 skipped`. El segundo falla a propósito con `1 failed`: la API respondió `200`, y el contrato encontró tres problemas, empezando por `data.lineas[0].precioUnitario: se esperaba object y llegó float`. El detector imprime `COMPATIBLE` para la propiedad opcional `notas` y para la operación nueva `GET /clientes/{clienteId}/pedidos`, `CUIDADO` para el estado de pago `pendiente` (en las tres operaciones que devuelven un pago) y `ROMPE` para los otros cinco: renombrar `total` aparece una vez por cada operación que devuelve un pedido, porque todas comparten el esquema.

> **Un caso real.** Varias de las APIs públicas más usadas publican su contrato OpenAPI como un producto más. Stripe mantiene en GitHub el repositorio de su especificación OpenAPI, actualizado con cada versión de su API, y recomienda usar esos archivos para generar bibliotecas cliente. GitHub publica también la descripción OpenAPI de su API REST en un repositorio propio, para que cualquiera genere clientes, pruebe o construya herramientas. La consecuencia para un equipo como el de Diego es la misma a menor escala: cuando el contrato es un archivo versionado, revisado y probado, el cliente de la app, la documentación y las pruebas salen del mismo lugar, y la pregunta «¿qué campos trae un pago?» se responde abriendo un archivo en lugar de buscar en el código.

## Lo que te llevas

**El contrato como única fuente de verdad entre equipos.** El problema era que la promesa entre la API de pedidos y quienes la usan vivía en el código de Diego y en sus correos, y se rompía sin que nadie lo notara. OpenAPI la escribe en un archivo que leen las personas y las máquinas: rutas y operaciones, esquemas en JSON Schema y componentes reutilizables con referencias, de modo que el sobre y los errores de los lineamientos se escriben una vez para las siete operaciones. Escrito primero, el contrato coordina a los equipos desde el primer día; generado desde el código, describe con exactitud lo que el código hace, también lo que nadie decidió. Del mismo archivo salen la documentación navegable, los clientes generados que no se editan a mano, la validación en el borde de lo que entra y de lo que sale, las pruebas de contrato y la revisión automática de los cambios que rompen, que no están prohibidos pero obligan a una versión mayor. El capítulo siguiente usa una línea de ese contrato, la cabecera `Idempotency-Key`, para que un pago reenviado no se cobre dos veces.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre contrato primero y código primero, y cuándo conviene cada uno?**
  Respuesta: En contrato primero se escribe el documento OpenAPI antes del código y el servidor lo cumple; en código primero el documento se genera desde el código. Contrato primero conviene cuando varios equipos dependen de la API o es pública; código primero, para un servicio interno de un solo equipo.
- **¿Por qué FastAPI documenta un 422 con `HTTPValidationError` y no el 404 de un pedido inexistente?**
  Respuesta: Porque documenta lo que ve en el código: sus propios errores de validación, con su propia forma, y no los errores que la función lanza por dentro. Para que el contrato generado siga los lineamientos hay que declararlo en el código.
- **¿A dónde apunta una referencia como `#/components/schemas/Error`?**
  Respuesta: Es un puntero JSON: `#` es la raíz del documento, y cada `/` baja un nivel. Apunta al esquema `Error` dentro de `schemas`, dentro de `components`.
- **¿Por qué el contrato tiene `RespuestaPedido` y `RespuestaPago` en lugar de un solo sobre genérico?**
  Respuesta: Porque OpenAPI no tiene genéricos que entiendan todas las herramientas. Un esquema por forma de respuesta, con `data` apuntando a `Pedido` o a `Pago`, es más largo pero lo lee cualquier generador.
- **¿Qué protege validar la petición y qué protege validar la respuesta?**
  Respuesta: Validar la petición protege a la API: rechaza en el borde lo que no cumple el contrato. Validar la respuesta protege a los clientes: detecta cuando el servidor devuelve algo distinto de lo prometido.
- **Agregar el estado «pendiente» a los pagos, ¿rompe o no rompe?**
  Respuesta: En el contrato es compatible, porque en la respuesta se agrega un valor. Pero rompe al cliente que hizo un `switch` sobre los estados conocidos sin caso por defecto; por eso se marca «cuidado».

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **AsyncAPI** y qué describe que OpenAPI no puede, como los mensajes de una cola o de un webhook?
   Pista: busca «AsyncAPI vs OpenAPI».
2. ¿Qué proponen las especificaciones **Arazzo** y **Overlay** de la OpenAPI Initiative?
   Pista: busca «OpenAPI Arazzo workflows» y «OpenAPI Overlay specification».
3. ¿Qué son las **pruebas basadas en propiedades** (*property-based testing*) y cómo las usa Schemathesis junto con la biblioteca Hypothesis?
   Pista: busca «Schemathesis Hypothesis property-based».
4. ¿Cómo se escribe un esquema «genérico» con `$dynamicRef` en JSON Schema 2020-12, y qué generadores lo soportan?
   Pista: busca «JSON Schema dynamicRef generics OpenAPI 3.1».
5. ¿Qué es el **versionado semántico** (*semantic versioning*) y cómo se aplica a la versión de un contrato y no solo a una biblioteca?
   Pista: busca «semver.org API versioning».

## Para saber más

### Para saber más

- [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · el texto oficial de la versión que usa el contrato de pedidos, en inglés
- [Learn OpenAPI](https://learn.openapis.org/) · la guía introductoria de la OpenAPI Initiative, con ejemplos de cada parte del documento, en inglés
- [Swagger Editor](https://editor.swagger.io/) · editor en el navegador, gratuito y sin registro, con vista previa de la documentación
- [Consumer-Driven Contracts: A Service Evolution Pattern](https://martinfowler.com/articles/consumerDrivenContracts.html) · el artículo de Ian Robinson (2006) sobre los contratos dirigidos por el consumidor, en inglés
- [oasdiff](https://github.com/oasdiff/oasdiff) · la herramienta de código abierto que compara dos versiones de un contrato y lista los cambios que rompen, en inglés

---

# Idempotencia y reintentos

*Renata toca «Pagar» en la app de Tienda Ejemplo, la pantalla se queda girando y al final dice «Error de conexión». ¿Se cobró o no? Si la app reintenta, puede cobrar dos veces; si no reintenta, puede dejar un pedido sin pagar. Este capítulo resuelve ese dilema con una pieza pequeña: una clave que el cliente genera una vez y manda en la cabecera Idempotency-Key. Verás qué guarda el servidor por cada clave, qué responde cuando la misma clave llega dos veces a la vez o con otro cuerpo, cuánto tiempo conviene recordarla y cómo reintenta un cliente sin miedo, con el pago de Renata contra la Pasarela Ejemplo, una pasarela simulada que pierde respuestas a voluntad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/16-idempotencia.html.

## El problema: la respuesta se perdió, ¿se cobró o no?

Diego Paz ya tiene la API de pedidos con los lineamientos del [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html) y su contrato en OpenAPI del [capítulo 15](https://aaramirez.github.io/backend/15-openapi.html). Ahora le toca la ruta que más le quita el sueño: `POST /api/v1/pedidos/{pedidoId}/pagos`, la que cobra. El caso de prueba es un pedido nuevo de Renata Ortiz, el **60234**: una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD, todavía en estado `creado`. El cobro lo hace la **Pasarela Ejemplo**, una pasarela de pagos ficticia que en el proyecto del curso está simulada y que, a pedido, pierde respuestas.

> **Imagínalo así.** Mandas una carta certificada con un cheque y esperas el acuse de recibo. Pasan dos semanas y el acuse no llega. ¿La carta se perdió en el camino, o llegó, cobraron el cheque y el que se perdió fue el acuse? Desde tu casa no hay forma de saberlo. Si mandas otro cheque «por si acaso», puedes pagar dos veces. Si no lo mandas, puedes quedar como moroso. La única salida limpia es que el cheque lleve un número que el banco reconozca: «este cheque ya lo cobré; no lo cobro otra vez».

En una red, la carta es la petición y el acuse es la respuesta. Entre la app de Renata, el servicio de pagos de Diego y la Pasarela Ejemplo hay dos tramos de red, y en cada uno la petición puede perderse a la ida o la respuesta a la vuelta. Si se pierde la petición, nadie hizo nada y reintentar es seguro. Si se pierde la respuesta, el trabajo **ya se hizo**, y quien preguntó no lo sabe. Lo único que ve el que espera es un **tiempo de espera agotado** (*timeout*): pasó el plazo y no llegó nada. Con un timeout no se puede distinguir un caso del otro. Por qué las redes pierden paquetes y cómo se recuperan está en [Cómo funciona un telco, cap. 7 «Transporte»](https://aaramirez.github.io/telco/07-transporte.html); aquí basta con aceptar que pasa, y que pasa todos los días.

*Diagrama: **La respuesta que se pierde.** Tres participantes de izquierda a derecha: la app de Renata, el servicio de pagos y la Pasarela Ejemplo, con sus líneas de vida. ① La app manda `POST /api/v1/pedidos/60234/pagos`. ② El servicio le pide a la pasarela que cobre 90.80. ③ La pasarela cobra (aparece el cobro `PE-7F3A21`) y responde, pero la flecha de vuelta se corta con una cruz naranja: la respuesta se perdió. ④ Al servicio se le agota la espera y responde `504 pasarela-sin-respuesta`. ⑤ La app reintenta y el servicio vuelve a pedir el cobro: aparece `PE-7F3A22`. A la derecha, una nota en naranja: «el timeout no dice si el cobro se hizo». Abajo, las dos preguntas que nadie puede contestar desde la app: «¿se perdió la petición o la respuesta?».* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-1))

Un sistema distribuido puede dar, como mucho, una de tres garantías sobre un mensaje. **Como mucho una vez** (*at most once*): se manda una sola vez y, si se pierde, se pierde. **Al menos una vez** (*at least once*): se reintenta hasta tener respuesta, aunque eso signifique que llegue repetido. **Exactamente una vez** (*exactly once*): lo que todos quieren y la red, sola, no puede dar. Los sistemas serios hacen la tercera con las otras dos: el cliente reintenta (al menos una vez) y el servidor reconoce los repetidos y no repite el efecto. A esa segunda mitad se le llama **idempotencia** (*idempotency*), y es el tema del capítulo.

### Práctica (en la terminal): El pago de Renata contra una pasarela que pierde respuestas

Vas a levantar la versión ingenua del servicio de pagos, sin clave de idempotencia, con la Pasarela Ejemplo configurada para perder sus dos primeras respuestas, y vas a mandar el mismo pago tres veces, como haría una app que reintenta. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea que levanta el servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:IDEMPOTENCIA = "no"
$env:PERDER_RESPUESTAS_PASARELA = "2"
python -m cap16_idempotencia.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
IDEMPOTENCIA=no PERDER_RESPUESTAS_PASARELA=2 python -m cap16_idempotencia.servidor
```

Abre una segunda terminal en la carpeta `pedidos-ejemplo` y manda el pago tres veces (el cuerpo está en `cap16_idempotencia/pago.json`). Al final, pregúntale a la pasarela simulada cuánto cobró:

```
# Windows (PowerShell)
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s http://localhost:8000/simulador/pasarela/cobros

# macOS y Linux
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s http://localhost:8000/simulador/pasarela/cobros
```

1. Lee las tres respuestas: las dos primeras son errores; la tercera, un éxito.
2. Lee la última: es lo que la pasarela dice que cobró (la ruta `/simulador/…` no es parte de la API; existe para mirar dentro de la simulación).
3. Deja el servidor levantado si vas a seguir con la práctica de la sección «Qué guarda el servidor»; si no, detenlo con Ctrl+C.

**Qué observar:** las dos primeras respuestas son `504` con el código `pasarela-sin-respuesta` y el mensaje «No sabemos si cobró: reintenta». La tercera es `201` con el pago 61562. La pasarela, en cambio, tiene **tres** cobros (`PE-7F3A21`, `PE-7F3A22` y `PE-7F3A23`) y un `totalCobrado` de `272.40` USD por un pedido de 90,80. La app hizo lo correcto (reintentar cuando no sabe), el servicio también (avisar que no sabe) y aun así Renata pagó tres veces: falta una pieza que una los tres intentos como un solo pago.

## Métodos idempotentes por naturaleza y `POST`, que no lo es

La palabra viene de las matemáticas: una operación es idempotente si aplicarla dos veces da lo mismo que aplicarla una. Poner el interruptor en «apagado» es idempotente (la segunda vez no cambia nada); apretar el botón que alterna encendido y apagado, no. En HTTP, la definición está en la [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (2022), la norma que define la semántica del protocolo: un método es **idempotente** si el efecto que se busca en el servidor con varias peticiones idénticas es el mismo que con una sola. Ojo con lo que dice y lo que no: habla del **efecto** en el servidor, no de la respuesta. Un segundo `DELETE` del mismo recurso puede responder `404` en lugar de `204`, y sigue siendo idempotente, porque el recurso sigue borrado y no se borró nada más.

La norma clasifica los métodos así (las propiedades de cada uno se vieron en el [capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html)):

| Método | ¿Seguro? | ¿Idempotente? | En la API de pedidos |
|---|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | sí | sí | leer el pedido 60234 cien veces no cambia nada |
| `PUT` | no | sí | reemplazar las indicaciones de entrega por «Dejar en portería»: la segunda vez quedan iguales |
| `DELETE` | no | sí | borrar un borrador de pedido: borrado queda |
| `POST` | no | **no** | crear un pago: cada petición puede crear uno nuevo |
| `PATCH` | no | no, en general | depende del cambio: «poner estado X» lo es; «sumar 1 a la cantidad», no |

Un método **seguro** (*safe*) es el que solo lee; todo método seguro es idempotente, pero no al revés. La consecuencia práctica de la tabla es que un cliente HTTP, un proxy o un navegador pueden reintentar por su cuenta un `GET` o un `PUT` que se quedó sin respuesta, y la [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo dice así: las peticiones idempotentes se pueden repetir automáticamente si la conexión falla antes de recibir la respuesta. Con un `POST` no pueden hacerlo, porque no saben qué efecto tendría la repetición. Por eso los navegadores preguntan «¿Confirmar reenvío del formulario?» cuando recargas una página que llegó por `POST`.

*Diagrama: **Qué métodos se pueden repetir sin miedo.** Una tabla de cinco filas (`GET`, `PUT`, `DELETE`, `PATCH` y `POST`) y tres columnas: «seguro», «idempotente» y «qué pasa si se repite» con un ejemplo de la API de pedidos. `GET`: sí, sí, «lees otra vez el pedido 60234». `PUT`: no, sí, «las indicaciones quedan iguales». `DELETE`: no, sí, «el borrador sigue borrado (la segunda vez, 404)». `PATCH`: no, depende, «"estado: pagado" sí; "cantidad + 1", no». `POST`: no, no, en naranja, «un pago nuevo: Renata paga dos veces». Debajo, una franja verde que abarca las tres primeras filas, «el cliente puede reintentar solo», y una naranja bajo `POST`, «necesita una clave de idempotencia».* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-2))

Se podría intentar esquivar el problema con un diseño más astuto. Por ejemplo, que el cliente elija el identificador del pago y haga `PUT /api/v1/pedidos/60234/pagos/{pagoId}`: como `PUT` es idempotente, repetirlo no crea otro pago. Funciona, y algunas APIs lo hacen. Pero obliga al cliente a fabricar identificadores del servidor, no sirve para operaciones que no crean un recurso (un reembolso, una transferencia, un «reenviar factura») y choca con el modelo de recursos del [capítulo 13](https://aaramirez.github.io/backend/13-rest-de-verdad.html), donde quien crea los pagos es la colección. También se podría pensar que basta con mirar el estado del pedido: «si ya está `pagado`, no cobres». Ayuda, y el servicio de Diego lo hace, pero la práctica anterior muestra por qué no alcanza: el servicio nunca se enteró de los dos primeros cobros, así que el pedido seguía `creado` cuando llegó cada reintento. La sección «Peticiones simultáneas» muestra el otro caso en que esa comprobación falla.

La salida que usa la industria es más general: hacer idempotente al `POST` agregándole un dato que identifique **la intención**, no la petición.

## La clave de idempotencia: la genera el cliente y viaja en una cabecera

Una **clave de idempotencia** (*idempotency key*) es un valor único que el cliente genera **una vez por intención**, cuando Renata toca «Pagar», y manda en cada intento de esa misma operación. Si la app reintenta tres veces, las tres peticiones llevan la misma clave; si mañana Renata hace otro pago, lleva otra. El servidor usa la clave para reconocer los repetidos: la primera petición con una clave se ejecuta; las siguientes reciben la respuesta guardada de la primera, sin volver a cobrar.

La clave viaja en una cabecera, `Idempotency-Key`, la que fijan los lineamientos del curso:

```
POST /api/v1/pedidos/60234/pagos HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324

{"metodo": "tarjeta", "importe": {"monto": "90.80", "moneda": "USD"}}
```

La cabecera no es un invento de este curso. La popularizó Stripe, que la usa en su API de pagos desde hace años, y hoy está en camino de ser norma: el grupo de trabajo HTTPAPI del IETF la describe en el borrador *The Idempotency-Key HTTP Header Field*. Su versión 09 es del 21 de noviembre de 2026 y todavía es un borrador, no una RFC, pero sus reglas ya son las que siguen muchas APIs. El borrador define el valor como una cadena de *Structured Fields* (por eso, en rigor, va entre comillas: `Idempotency-Key: "8e03…"`), recomienda que sea un **UUID** (*Universally Unique Identifier*, identificador único universal, [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) u otro identificador al azar, y fija tres respuestas que verás en este capítulo: `400` si la operación exige la clave y no vino, `422` si la clave se reutiliza con otro cuerpo y `409` si llega mientras la primera petición con esa clave todavía se procesa. El servicio de Diego acepta la clave con comillas y sin ellas.

¿Por qué la genera el cliente y no el servidor? Porque el que necesita reconocer el repetido es el servidor, pero el único que sabe que dos peticiones son «la misma intención» es el cliente. Si el servidor generara la clave, tendría que entregársela al cliente en una respuesta... que es justamente lo que se puede perder. Un **UUID versión 4** tiene 122 bits al azar: dos clientes que generan claves por su cuenta, sin coordinarse, prácticamente nunca chocan. En Python es `str(uuid.uuid4())`; en el navegador, `crypto.randomUUID()`; en Java, `UUID.randomUUID()`. Lo que no conviene es armar la clave con datos de la persona (el correo de Renata, su número de tarjeta): Stripe lo desaconseja de forma explícita, porque la clave viaja y se guarda en lugares que no se protegen como un dato personal.

Falta el otro tramo. Cuando el servicio cobra, se convierte a su vez en cliente de la Pasarela Ejemplo, y la respuesta de la pasarela también se puede perder. Por eso el servicio **reenvía** una clave a la pasarela, derivada de la que recibió (`cliente-1042:` seguido de la clave de Renata). Si el servicio tiene que repetir el cobro, la pasarela reconoce la clave y devuelve el cobro anterior. Las pasarelas reales funcionan así: aceptan una clave de idempotencia en cada operación que mueve dinero. La idempotencia, para servir, tiene que ir de punta a punta: un solo tramo sin clave basta para cobrar dos veces.

*Diagrama: **La clave de idempotencia, de punta a punta.** Cuatro participantes: la app de Renata, el servicio de pagos, la tabla de claves y la Pasarela Ejemplo. ① La app genera la clave `8e03…9324` al tocar «Pagar» y manda el `POST` con `Idempotency-Key`. ② El servicio inserta la clave en la tabla en estado «en-proceso». ③ El servicio pide el cobro a la pasarela con la clave derivada `cliente-1042:8e03…`; la pasarela cobra `PE-7F3A21`. ④ El servicio guarda la respuesta `201` en la tabla («terminada») y responde, pero la respuesta a la app se pierde (cruz naranja). ⑤ La app reintenta con **la misma** clave. ⑥ El servicio encuentra la clave terminada, con la misma huella, y devuelve el `201` guardado con la cabecera `Idempotent-Replayed: true`, sin llamar a la pasarela (la línea hacia la pasarela aparece tachada). A la derecha, el saldo: un solo cobro de 90.80.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-3))

> **Laboratorio interactivo: Simulador: un pago reenviado con clave y sin clave, con la red que pierde respuestas a voluntad**
>
> Elige en qué tramo se pierden las respuestas (entre la app y el servicio, o entre el servicio y la pasarela), cuántas se pierden o con qué probabilidad, y si la app manda la clave de idempotencia. Presiona «Pagar» y mira el recorrido de cada intento, la tabla de claves del servidor y lo que terminó cobrando la Pasarela Ejemplo. Con los valores iniciales (la pasarela pierde dos respuestas) da las mismas cifras que la demo del proyecto: tres cobros sin clave, uno con clave. Simulado, con semilla fija.
>
> Renata paga el pedido 60234 (90,80 USD) desde la app. Hasta 5 intentos, con la lógica de `cap16_idempotencia`: el servicio guarda la clave, la reenvía derivada a la Pasarela Ejemplo y la libera si responde 504. Simulado, con semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/backend/16-idempotencia.html#16-lab-1

## Qué guarda el servidor: la clave, una huella de la petición y la respuesta

Que el servidor «recuerde la clave» parece poco, pero hay que decidir con cuidado qué recuerda, porque de eso depende qué puede contestar. El servicio de Diego guarda una fila por clave en la tabla `claves_idempotencia` de SQLite (en producción, la misma base de datos del servicio o un almacén como Redis):

```
CREATE TABLE claves_idempotencia (
    ambito     TEXT    NOT NULL,   -- de quién es la clave: "cliente-1042"
    clave      TEXT    NOT NULL,   -- la Idempotency-Key tal como llegó
    huella     TEXT    NOT NULL,   -- SHA-256 de método, ruta y cuerpo canónico
    estado     TEXT    NOT NULL,   -- "en-proceso" o "terminada"
    codigo     INTEGER,            -- la respuesta: código de estado...
    cabeceras  TEXT,               -- ...cabeceras (Location, por ejemplo)...
    cuerpo     TEXT,               -- ...y cuerpo, para repetirla idéntica
    creada_en  REAL    NOT NULL,   -- para saber cuándo vence
    PRIMARY KEY (ambito, clave)
)
```

Cada columna responde una pregunta. **El ámbito** evita que la clave de un cliente choque con la de otro: dos clientes que, por mala suerte o por mala programación, usan la misma clave no deben recibir uno la respuesta del otro. Stripe, por ejemplo, separa las claves por cuenta. En el capítulo, el ámbito es el cliente dueño del pedido; en el [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html) sale de quién está autenticado. **La respuesta completa** (código, cabeceras y cuerpo) permite que el reintento reciba exactamente lo mismo que habría recibido la primera vez, incluido el `Location` del pago creado; así, para la app, un reintento con éxito es indistinguible del primer intento con éxito. Y **la huella** (*fingerprint*) permite detectar un error del cliente: usar la misma clave para una petición distinta.

La huella es un **hash** (*hash*, resumen criptográfico) SHA-256 de la petición en forma **canónica**: el método, la ruta y el cuerpo JSON con las claves ordenadas y sin espacios. Así, `{"metodo": "tarjeta", "importe": {…}}` y `{"importe": {…}, "metodo": "tarjeta"}` dan la misma huella, porque significan lo mismo; `"billetera"` en lugar de `"tarjeta"` da otra. El corazón del capítulo es la función `ejecutar_una_vez` de `almacen.py`:

```
def ejecutar_una_vez(almacen, ambito, clave, huella_peticion, operacion) -> Respuesta:
    previo = almacen.reservar(ambito, clave, huella_peticion)   # INSERT ... 'en-proceso'
    if previo is not None:                                      # la clave ya existía
        if previo.huella != huella_peticion:
            return error(422, "clave-reutilizada", "Esta clave ... ya se usó con otra petición.")
        if previo.estado == "en-proceso":
            return error(409, "peticion-en-curso", "...", cabeceras={"Retry-After": "1"})
        guardada = previo.respuesta
        return Respuesta(guardada.estado, guardada.cuerpo,
                         {**guardada.cabeceras, "Idempotent-Replayed": "true"})
    respuesta = operacion()                                     # aquí se cobra, una vez
    if respuesta.estado >= 500:
        almacen.liberar(ambito, clave)    # no terminó: que el reintento la repita
    else:
        almacen.terminar(ambito, clave, respuesta)   # 2xx y 4xx se guardan
    return respuesta
```

*Diagrama: **Qué hace el servidor con cada clave.** Un árbol de decisión que empieza arriba con «llega un `POST` con `Idempotency-Key`». Primera pregunta: «¿la clave existe en la tabla?». Si no, a la izquierda en verde: «reservar (fila en-proceso) → ejecutar → guardar la respuesta (2xx o 4xx) o liberar la clave (5xx)». Si sí, segunda pregunta: «¿la huella coincide?». Si no, en naranja: `422 clave-reutilizada`. Si sí, tercera pregunta: «¿estado?». «en-proceso», en naranja: `409 peticion-en-curso` con `Retry-After: 1`. «terminada», en verde: «devolver la respuesta guardada + `Idempotent-Replayed: true`». A la derecha, la fila de la tabla para la clave de Renata, columna por columna: ámbito `cliente-1042`, clave `8e03…9324`, huella `3f1c…`, estado `terminada`, código `201`, cuerpo `{"data": {"pagoId": 61562, …}}`.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-4))

La decisión más delicada es qué hacer cuando la operación falla. Un `4xx` dice que la petición está mal (un monto que no coincide con el total, un método de pago que no existe), y repetirla no la arregla: se guarda y se repite igual. Un `5xx` dice que el servidor no pudo terminar, y ahí hay dos escuelas. Stripe, en su API v1, guarda también los `500` y los repite; el servicio de Diego, en cambio, **libera** la clave, para que el reintento vuelva a ejecutar la operación. Es seguro porque el tramo siguiente también tiene clave: si el `504` fue porque la pasarela no respondió, el reintento llega a la pasarela con la misma clave derivada y ella devuelve el cobro que ya había hecho, en lugar de cobrar otra vez. Sin la clave de la pasarela, liberar sería peligroso. La regla general: **se puede volver a ejecutar solo lo que es idempotente hacia abajo**.

> **Laboratorio interactivo: La misma clave con un cuerpo distinto: qué responde el servidor**
>
> Primero se manda el pago de Renata con una clave. Después eliges la segunda petición: idéntica, con los campos en otro orden, con otros espacios, con otro método de pago, con otro monto o para otro pedido, y si la primera ya terminó o todavía se procesa. El laboratorio calcula las dos huellas (SHA-256 de verdad, en tu navegador), las compara carácter por carácter y muestra la respuesta del servidor: el `201` repetido, `422 clave-reutilizada` o `409 peticion-en-curso`.
>
> Primero llega el pago de Renata con `Idempotency-Key: 8e03978e-…-9324`. Después, otra petición con la **misma clave**. La huella es el SHA-256 de `POST ruta`, un salto de línea y el JSON canónico (claves ordenadas, sin espacios), como `huella()` de `almacen.py`; se calcula de verdad en tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/backend/16-idempotencia.html#16-lab-2

### Práctica (en la terminal): La misma clave tres veces, una cuarta y otra con otro cuerpo

Vas a levantar ahora la versión con clave, con la misma pasarela que pierde dos respuestas, y a repetir el experimento de la primera práctica, esta vez con una clave. Necesitas el proyecto con el entorno virtual activado. Si el servidor de la práctica anterior sigue levantado, detenlo con Ctrl+C. En la primera terminal:

```
# Windows (PowerShell)
Remove-Item Env:IDEMPOTENCIA
$env:PERDER_RESPUESTAS_PASARELA = "2"
python -m cap16_idempotencia.servidor

# macOS y Linux
PERDER_RESPUESTAS_PASARELA=2 python -m cap16_idempotencia.servidor
```

En la segunda terminal, manda el pago tres veces con la misma clave, una cuarta mirando las cabeceras, y una quinta con la misma clave y otro cuerpo (`pago_otro.json` paga con billetera):

```
# Windows (PowerShell)
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago_otro.json"
curl.exe -s http://localhost:8000/simulador/pasarela/cobros

# macOS y Linux
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago.json"
curl -s -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Idempotency-Key: renata-60234-pago-1" -H "Content-Type: application/json" -d "@cap16_idempotencia/pago_otro.json"
curl -s http://localhost:8000/simulador/pasarela/cobros
```

1. Compara las tres primeras respuestas con las de la primera práctica.
2. En la cuarta, busca las cabeceras `Location` e `Idempotent-Replayed`.
3. Lee el código de error de la quinta y el total de la última.
4. Mira la primera terminal: el servidor anota cada petición con su código.

**Qué observar:** las tres primeras dicen lo mismo que antes (`504`, `504`, `201` con el pago 61562), pero la pasarela tiene ahora **un solo** cobro, `PE-7F3A21`, y `totalCobrado` es `90.80`: los dos reintentos del servicio llegaron a la pasarela con la misma clave derivada y ella devolvió el cobro que ya había hecho. La cuarta es el mismo `201`, con `Location: /api/v1/pedidos/60234/pagos/61562` e `Idempotent-Replayed: true`: el servidor no volvió a cobrar, repitió la respuesta guardada. La quinta es `422` con `clave-reutilizada`: la huella de un pago con billetera no coincide con la del pago con tarjeta. En un caso real, ese `422` casi siempre delata un error de programación del cliente (reutilizar la clave de un pago viejo para uno nuevo), y el servidor hace bien en no adivinar.

## Peticiones simultáneas con la misma clave

Hasta aquí, los reintentos llegaban de a uno: la app esperaba, se rendía y volvía a mandar. Pero hay un caso en que dos peticiones con la misma clave llegan **a la vez**: Renata toca dos veces el botón «Pagar» (el famoso doble clic), o la app reintenta porque se cansó de esperar mientras el primer intento todavía se está procesando en el servidor. Un servidor web atiende cada petición en su propio hilo, o en su propia tarea del event loop (los modelos se compararon en el [capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html)), así que las dos corren en paralelo.

> **Imagínalo así.** Dos cajeros de un banco reciben, al mismo tiempo, dos copias del mismo cheque. Si cada uno mira el registro («¿este cheque ya se cobró?»), los dos leen «no», y los dos pagan. Revisar y después anotar no sirve si entre las dos cosas cabe el otro cajero. Lo que sirve es que haya **un solo** casillero por número de cheque, y que el primero que mete el cheque en el casillero se queda con él: el segundo encuentra el casillero ocupado.

Ese error tiene nombre: es una **condición de carrera** (*race condition*), en la variante «revisar y luego actuar» (*check-then-act*). La comprobación del estado del pedido la tiene: las dos peticiones leen `creado`, las dos cobran y las dos marcan `pagado`. La demo del proyecto lo muestra: sin clave, dos peticiones simultáneas responden `201, 201` y dejan dos cobros. El remedio es el casillero único, y una base de datos lo da gratis con una **restricción de unicidad** (*unique constraint*): la clave primaria `(ambito, clave)` de la tabla. Por eso `reservar` no pregunta «¿existe la clave?» antes de insertar; inserta directamente, y deja que la base de datos decida:

```
def reservar(self, ambito, clave, huella_peticion):
    try:
        self._con.execute("INSERT INTO claves_idempotencia (...) VALUES (?, ?, ?, 'en-proceso', ?)",
                          (ambito, clave, huella_peticion, self.reloj()))
        return None                         # la ganó esta petición
    except sqlite3.IntegrityError:
        return self._leer(ambito, clave)    # otra llegó antes: devuelve su fila
```

El `INSERT` es **atómico**: la base garantiza que, de dos inserciones con la misma clave primaria, una entra y la otra falla, por más que lleguen en el mismo microsegundo. La que falla lee la fila, encuentra el estado `en-proceso` y responde `409 Conflict` con el código `peticion-en-curso` y `Retry-After: 1`, como pide el borrador del IETF. El cliente espera y reintenta; para entonces, la primera ya terminó y recibe la respuesta guardada. En PostgreSQL se escribe igual, con `INSERT … ON CONFLICT DO NOTHING`; en Redis, con `SET clave valor NX`, que solo escribe si la clave no existe. Cómo garantiza la base esa atomicidad, y qué son las transacciones y sus niveles de aislamiento, está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

*Diagrama: **Dos peticiones con la misma clave, al mismo tiempo.** Dos columnas paralelas, «hilo A» y «hilo B», sobre una línea de tiempo vertical, y a la derecha la tabla de claves. A y B llegan juntos con la clave `8e03…`. A hace `INSERT … 'en-proceso'`: entra (marca verde). B hace el mismo `INSERT` un instante después: choca con la clave primaria (`IntegrityError`, marca naranja), lee la fila, ve «en-proceso» y responde `409 peticion-en-curso` con `Retry-After: 1`. A cobra en la pasarela (200 ms) y guarda `201`. Un segundo después, B reintenta y recibe el `201` repetido. Abajo, en gris, el mismo par sin clave: los dos leen el pedido «creado», los dos cobran, dos cobros.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-5))

Hay un detalle más. ¿Qué pasa si el proceso que reservó la clave muere a la mitad (se cae la máquina, se reinicia el contenedor) y la fila queda `en-proceso` para siempre? Todos los reintentos recibirían `409` hasta el fin de los tiempos. Por eso la reserva tiene un vencimiento corto: el servicio de Diego da por abandonada una fila `en-proceso` de más de un minuto y la borra en la purga. El plazo tiene que ser más largo que la operación más lenta que se espera (si no, una petición lenta pero viva perdería su reserva) y lo bastante corto para que el cliente no quede bloqueado mucho tiempo.

### Práctica (en la terminal): Los seis casos de la demo y la prueba que falla a propósito

Vas a correr la demo del capítulo, que repite sin servidor todos los casos (incluidas las peticiones simultáneas), sus pruebas y la prueba roja de la versión ingenua. Necesitas el proyecto con el entorno virtual activado; detén el servidor si sigue levantado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap16_idempotencia.demo
python -m pytest cap16_idempotencia
python -m pytest cap16_idempotencia/rojo_sin_clave.py
```

1. En la demo, compara los pares 1 y 2, 3a y 3b, y 4a y 4b: es el mismo caso sin clave y con clave.
2. Las pruebas deberían terminar con `18 passed`.
3. Lee el mensaje de error de la prueba roja.

**Qué observar:** con la pasarela perdiendo dos respuestas, sin clave se cobran `272.40` USD y con clave `90.80`. En el caso 3a (se pierde la respuesta del servicio a la app, sin clave) hay un solo cobro, pero la app recibe `409 pedido-ya-pagado` y le muestra un error a Renata, que sí pagó; en el 3b recibe `201 (repetida)`. En las peticiones simultáneas, sin clave salen `201, 201` y dos cobros; con la misma clave, `201, 409 peticion-en-curso` y uno. La prueba roja falla con `AssertionError: se cobró 272.40 USD`: pide un solo cobro a la versión ingenua y la versión ingenua no puede dárselo.

## Cuánto tiempo guardar las claves

Una tabla que recuerda cada clave para siempre crece sin fin, y no hace falta: la clave sirve para reconocer **reintentos**, y los reintentos ocurren en minutos, a lo sumo en horas. Pasado ese tiempo, la misma clave ya no es un reintento sino un error (o un ataque). Así que las claves **vencen**, y la política de vencimiento es parte del contrato de la API: el borrador del IETF pide que cada API la publique en su documentación.

Las APIs públicas de pagos eligen plazos distintos, y los publican. Stripe dice que puede borrar una clave cuando tiene al menos 24 horas; si llega después la misma clave, la trata como una petición nueva. Adyen guarda las claves entre 7 y 14 días desde el primer envío y limita su largo a 64 caracteres (Stripe permite hasta 255). El servicio de Diego guarda 24 horas las claves terminadas y un minuto las que quedaron `en-proceso`; la función `purgar` las borra, y en producción la correría una tarea periódica como las del [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html), o lo haría el propio almacén: en Redis, la clave se guarda con un tiempo de vida y desaparece sola.

*Diagrama: **La vida de una clave de idempotencia.** Una máquina de estados. A la izquierda, «no existe». Una flecha «llega el primer `POST`» lleva a «en-proceso» (amarillo). De «en-proceso» salen tres flechas: «la operación responde 2xx o 4xx» lleva a «terminada» (verde); «responde 5xx o lanza una excepción» vuelve a «no existe» con el rótulo «liberada: el reintento la repite»; «pasa 1 minuto sin terminar» vuelve a «no existe» con el rótulo «abandonada: la purga la borra». De «terminada» sale una flecha «pasan 24 horas» que vuelve a «no existe» con el rótulo «vencida». Debajo de cada estado, qué recibe un reintento: «no existe» → se ejecuta; «en-proceso» → `409`; «terminada» → la respuesta guardada. Al pie, los plazos de dos APIs públicas: Stripe, al menos 24 horas; Adyen, de 7 a 14 días.* ([ver el diagrama](https://aaramirez.github.io/backend/16-idempotencia.html#16-diagrama-6))

El plazo tiene que cubrir la ventana completa de reintentos del cliente, con margen. Si la app de Renata reintenta durante diez minutos y la clave vence a los cinco, el reintento del minuto ocho cobra otra vez. Por eso los plazos de las APIs de pagos son generosos comparados con lo que dura un reintento normal: cubren también a un cliente que se cayó, se reinició y retoma la cola de pagos pendientes horas después. Y una regla de seguridad del lado del cliente: una clave nunca se reutiliza para otra intención, aunque haya vencido.

## Reintentos seguros desde el cliente

Con el servidor idempotente, el cliente puede reintentar sin miedo. Pero reintentar bien tiene sus reglas, y la función `pagar_con_reintentos` de `cliente.py` las sigue todas:

1. **La clave se genera una vez, antes del primer intento**, y se guarda junto al pago pendiente. Si la app se cierra y se vuelve a abrir, retoma el pago con la misma clave, no con una nueva. Generar la clave dentro del bucle de reintentos es el error más común, y anula todo el mecanismo.
2. **Se reintenta solo lo que puede cambiar.** Un `504`, un `503`, una conexión que no respondió o un `409 peticion-en-curso` pueden salir bien la próxima vez. Un `422 pago-invalido` o un `409 pedido-ya-pagado` van a dar lo mismo siempre: repetirlos solo suma carga. Un `429 Too Many Requests` se reintenta, pero respetando lo que pida el servidor.
3. **Se espera cada vez más.** La espera crece de forma exponencial (0,5 s, 1 s, 2 s, 4 s…, con un tope) y se elige al azar dentro de ese rango, para que mil apps que fallaron al mismo tiempo no vuelvan todas en el mismo instante. Si la respuesta trae `Retry-After`, se espera al menos eso.
4. **Hay un límite.** Después de cinco intentos, la app deja de insistir y le dice a Renata la verdad: «No pudimos confirmar tu pago; te avisaremos». El pago queda pendiente con su clave, y el servicio lo puede resolver después, por ejemplo con la conciliación del [capítulo 17](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

```
def pagar_con_reintentos(enviar, cuerpo, clave, max_intentos=5, base=0.5, tope=8.0, rng=None,
                         dormir=time.sleep) -> Resultado:
    cabeceras = {"Content-Type": "application/json", "Idempotency-Key": clave}  # la MISMA siempre
    for n in range(max_intentos):
        try:
            resp = enviar(cabeceras, json.dumps(cuerpo).encode())
        except RespuestaPerdida:
            resp = None                                  # no sabemos qué pasó: se puede repetir
        else:
            if not conviene_reintentar(resp):            # 2xx, 422, 409 pedido-ya-pagado...
                return Resultado(resp, ...)
        espera = rng.uniform(0, min(tope, base * 2 ** n))   # exponencial con variación al azar
        if resp is not None and "Retry-After" in resp.cabeceras:
            espera = max(espera, float(resp.cabeceras["Retry-After"]))
        dormir(espera)
```

La espera exponencial con variación aleatoria (*exponential backoff with jitter*), por qué la variación al azar evita las olas de reintentos sincronizados y cómo se combina con los timeouts y el *circuit breaker* se explica a fondo en el [capítulo 22](https://aaramirez.github.io/backend/22-resiliencia.html). En este capítulo importa la otra mitad: **sin idempotencia en el servidor, ninguna estrategia de reintentos es segura para un `POST`**; con ella, cualquier estrategia razonable lo es. Los SDK oficiales de las pasarelas de pagos hacen las dos cosas por el programador: generan una clave por operación, la reutilizan en sus reintentos automáticos y esperan con *backoff*.

> **En la práctica.** Stripe contó cómo piensa este problema en un artículo de su blog de ingeniería de 2017, «Designing robust and predictable APIs with idempotency», de Brandur Leach, y sus decisiones se reconocen en todo el capítulo: el cliente genera la clave, el servidor guarda el resultado de la primera ejecución y lo repite, los reintentos esperan cada vez más y con variación al azar, y la idempotencia tiene que existir en cada llamada que el servidor hace hacia afuera. Su documentación pública agrega los detalles operativos que este capítulo copió en pequeño: claves de hasta 255 caracteres, comparación de los parámetros de la petición repetida, y claves que se pueden borrar a partir de las 24 horas. En la tienda de Diego, el resultado se ve en el soporte: los reclamos por «me cobraron dos veces» dejan de depender de la suerte de la red.

## Lo que te llevas

**Idempotencia con clave del cliente: reintentar siempre es seguro.** El problema de fondo es que un timeout no distingue entre la petición perdida y la respuesta perdida, y por eso el cliente que no sabe tiene que reintentar. HTTP ya hace idempotentes a `GET`, `PUT` y `DELETE`; `POST` no lo es, y para él existe la clave de idempotencia: un UUID que el cliente genera una vez por intención y manda en la cabecera `Idempotency-Key` en cada intento, como describe el borrador del IETF y como usan las APIs de pagos. El servidor guarda por cada clave un ámbito, una huella de la petición y la respuesta completa; con eso repite la respuesta a los reintentos, responde `422` cuando la misma clave llega con otro cuerpo y `409` cuando llega mientras la primera todavía corre, gracias a una restricción de unicidad que resuelve la carrera. Las claves vencen (24 horas en el servicio de Diego), la idempotencia tiene que llegar hasta la pasarela, y el cliente reintenta con la misma clave, solo lo que puede cambiar, esperando cada vez más. En el capítulo siguiente, las operaciones que tardan demasiado para una sola petición se convierten en recursos con estado.

## Pruébate

### Pruébate

- **¿Por qué un timeout no le dice a la app si el cobro se hizo?**
  Respuesta: Porque se ve igual si se perdió la petición (nadie cobró) que si se perdió la respuesta (el cobro ya se hizo). Desde el lado del que espera, en los dos casos simplemente no llega nada.
- **Un segundo `DELETE` del mismo pedido responde `404`. ¿Deja de ser idempotente?**
  Respuesta: No. La idempotencia habla del efecto en el servidor, no de la respuesta: después de uno o de diez `DELETE`, el recurso está borrado y no se borró nada más.
- **¿Por qué la clave la genera el cliente y no el servidor?**
  Respuesta: Porque solo el cliente sabe que dos peticiones son la misma intención. Si la generara el servidor, tendría que entregarla en una respuesta, que es justamente lo que se puede perder.
- **¿Para qué guarda el servidor una huella de la petición, además de la clave?**
  Respuesta: Para detectar que la misma clave se usa con otra petición (otro monto, otro método de pago) y responder `422 clave-reutilizada` en lugar de devolver la respuesta de una operación distinta.
- **¿Por qué `reservar` hace el `INSERT` directamente en lugar de preguntar antes si la clave existe?**
  Respuesta: Porque «revisar y después insertar» deja una ventana en la que dos peticiones simultáneas leen «no existe» y las dos siguen. La restricción de unicidad hace que la base de datos deje entrar a una sola, de forma atómica.
- **¿Por qué el servicio de Diego puede liberar la clave cuando la pasarela no responde, y volver a ejecutar el cobro?**
  Respuesta: Porque el cobro a la pasarela también lleva una clave derivada: al repetirlo, la pasarela reconoce la clave y devuelve el cobro anterior. Sin esa clave hacia abajo, liberar sería cobrar otra vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *Structured Fields* de HTTP ([RFC 9651](https://www.rfc-editor.org/rfc/rfc9651)) y por qué el borrador de `Idempotency-Key` define la clave como una cadena entre comillas?
   Pista: busca «[RFC 9651](https://www.rfc-editor.org/rfc/rfc9651) Structured Field Values for HTTP».
2. ¿En qué se diferencian las versiones de UUID 4 y 7, y por qué la versión 7 se recomienda para claves primarias de bases de datos?
   Pista: busca «[RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) UUIDv7».
3. ¿Cómo logra Kafka la entrega «exactamente una vez» entre productores y consumidores, y qué tiene que ver con la idempotencia del productor?
   Pista: busca «Kafka idempotent producer exactly once semantics».
4. ¿Qué es la deduplicación por identificador de mensaje en colas como Amazon SQS FIFO, y durante cuánto tiempo recuerda los identificadores?
   Pista: busca «SQS FIFO deduplication interval».
5. ¿Por qué el método `PATCH` con *JSON Merge Patch* ([RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)) puede ser idempotente y con *JSON Patch* ([RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)) a veces no?
   Pista: compara una operación «replace» con una «add» sobre un arreglo.

## Para saber más

### Para saber más

- [The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · el borrador del grupo HTTPAPI del IETF, con sus versiones y su estado, en inglés
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests) · la documentación de Stripe: qué guarda, cuánto tiempo y qué pasa si los parámetros cambian, en inglés
- [API idempotency](https://docs.adyen.com/development-resources/api-idempotency) · cómo lo hace Adyen: la cabecera, el largo máximo y la validez de 7 a 14 días, en inglés
- [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) · el artículo de 2017 del blog de ingeniería de Stripe sobre claves, reintentos y espera exponencial, en inglés
- [RFC 9110, sección 9.2.2: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods) · la definición normativa de método idempotente en HTTP, en inglés

---

# Operaciones asíncronas, SSE y webhooks

*La conciliación de pagos de Tienda Ejemplo revisa uno por uno los cobros de la Pasarela Ejemplo contra los pagos registrados, y tarda minutos: ninguna petición HTTP debería esperar tanto. Este capítulo convierte ese trabajo largo en un recurso con estado: la API responde 202 Accepted con un Location, el cliente consulta el avance o lo recibe en vivo con Server-Sent Events, y al terminar un webhook avisa al sistema que lo necesita. Ese aviso va firmado con HMAC-SHA256, con una marca de tiempo que impide repetirlo, se reintenta con esperas que crecen cuando el receptor no contesta, y llega a un receptor que responde rápido y no procesa dos veces el mismo mensaje.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html.

## Cuando la respuesta tarda: `202 Accepted` con `Location`

En el capítulo anterior, la versión ingenua del servicio de pagos le cobró tres veces a Renata Ortiz el pedido 60234. Diego Paz lo corrigió con la clave de idempotencia, pero el daño de ese día ya estaba hecho, y alguien tenía que encontrarlo. Para eso existe la **conciliación de pagos** (*payment reconciliation*): comparar, al final del día, los cobros que la Pasarela Ejemplo dice haber hecho con los pagos que el servicio registró. Cada diferencia es un problema: un cobro sin pago es dinero que hay que devolver; un pago sin cobro, dinero que no entró. La conciliación del 2 de diciembre de 2026 encuentra los dos cobros de más del pedido 60234: 181,60 USD para reembolsar.

En el proyecto del curso, la conciliación tiene cinco pasos (descargar la liquidación de la pasarela, revisar cada uno de los tres cobros y armar el informe) y tarda un segundo por paso. En una tienda de verdad, con miles de cobros, tarda minutos. Y una petición HTTP no puede quedarse abierta minutos: los navegadores, los *proxies* y los balanceadores de carga cortan las conexiones inactivas mucho antes (es habitual un límite de 30 a 60 segundos), el usuario cierra la pestaña, y mientras tanto el servidor tiene un hilo o una conexión ocupada sin hacer nada útil.

> **Imagínalo así.** Llevas un traje a la tintorería. Nadie espera parado en el mostrador las 48 horas que tarda el lavado en seco: te dan un comprobante con un número y te dicen «vuelva el jueves». Con ese número puedes llamar para preguntar si ya está, o dejar tu teléfono para que te avisen. El comprobante no es el traje limpio: es la prueba de que lo recibieron y la forma de encontrarlo después.

HTTP tiene un código para ese comprobante: **`202 Accepted`**. La [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) lo define como «la petición fue aceptada para procesarse, pero el procesamiento no terminó», y aclara que es intencionalmente evasivo: no promete que el trabajo vaya a salir bien. Lo que sí pide es que la respuesta describa el estado actual del trabajo y apunte a un lugar donde seguirlo. Ese lugar es un recurso nuevo, el **recurso de estado** (*status resource*), y la forma habitual de apuntarlo es la cabecera `Location` (las APIs de Azure usan una propia, `Operation-Location`, con la misma idea):

```
POST /api/v1/conciliaciones HTTP/1.1
Content-Type: application/json

{"fecha": "2026-12-02"}

HTTP/1.0 202 Accepted
Location: /api/v1/conciliaciones/conc-0001
Retry-After: 1
Content-Type: application/json; charset=utf-8

{"data": {"conciliacionId": "conc-0001", "fecha": "2026-12-02", "estado": "en-cola", "avance": 0,
          "paso": "", "enlaces": {"estado": "/api/v1/conciliaciones/conc-0001",
                                  "eventos": "/api/v1/conciliaciones/conc-0001/eventos"}}}
```

`Retry-After: 1` le sugiere al cliente cuántos segundos esperar antes de preguntar. El cuerpo sigue el sobre del [capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html) y trae los enlaces para seguir el trabajo, un pequeño ejemplo de HATEOAS, del [capítulo 13](https://aaramirez.github.io/backend/13-rest-de-verdad.html). Fíjate en la diferencia con un `201 Created`: el `201` dice «el recurso ya existe y está en `Location`»; el `202` dice «empecé; el resultado todavía no existe». En el servidor, `POST` crea el trabajo, lo lanza en un hilo aparte y responde de inmediato. El trabajo en segundo plano y las colas de tareas como Celery se vieron en el [capítulo 10](https://aaramirez.github.io/backend/10-caches-y-segundo-plano.html); aquí importa cómo se le presenta al cliente.

*Diagrama: **Un trabajo largo como recurso: `202`, `Location` y el resultado.** Tres participantes: el cliente (el panel de finanzas), la API de conciliaciones y el trabajador en segundo plano. ① El cliente manda `POST /api/v1/conciliaciones` con la fecha. ② La API crea `conc-0001` en estado «en-cola», se lo pasa al trabajador y responde enseguida `202 Accepted` con `Location: /api/v1/conciliaciones/conc-0001` y `Retry-After: 1`; la conexión se cierra. ③ El trabajador avanza paso a paso (20 %, 40 %… 100 %) y actualiza el estado. ④ El cliente pregunta `GET …/conc-0001` y recibe «en-proceso, 60 %». ⑤ Al final recibe «terminada» con el resultado: dos cobros sin pago, 181.60 USD para reembolsar. A la derecha, una barra que compara: la conexión del `POST` dura milisegundos; el trabajo, cinco segundos (o minutos, en producción).* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-1))

## El recurso de estado y la consulta periódica

El recurso de estado es un recurso como cualquier otro: tiene su URL, se lee con `GET` y su representación cambia con el tiempo. La del servicio de Diego tiene un `estado` que recorre una pequeña máquina de estados (`en-cola`, `en-proceso`, `terminada`; en un sistema real, también `fallida` y `cancelada`), un `avance` de 0 a 100, el `paso` en curso y, al final, el `resultado`. Mientras no termina, la respuesta lleva `Retry-After: 1`; cuando termina, ya no.

La forma más simple de seguirlo es la **consulta periódica** (*polling*): el cliente pregunta cada tanto, hasta que el estado es `terminada`. Es fácil de programar, funciona con cualquier cliente HTTP y atraviesa cualquier proxy. Su costo es el desperdicio: si el trabajo tarda cinco minutos y el cliente pregunta cada segundo, hace trescientas peticiones para enterarse de una sola noticia. Y si para ahorrar pregunta cada minuto, se entera del final con hasta un minuto de atraso. Entre esos dos extremos, `Retry-After` le permite al servidor marcar el ritmo: puede pedir que le pregunten más despacio cuando el trabajo va para largo.

Cuando el trabajo termina, hay dos estilos para entregar el resultado. El del servicio de Diego lo incluye en la representación del estado, porque es pequeño. Otras APIs crean un recurso aparte para el resultado (`/api/v1/informes/inf-0001`) y, al consultar el estado terminado, responden `303 See Other` con un `Location` hacia él; es lo natural cuando el resultado es grande, o cuando es un recurso que sigue viviendo después (un informe, un archivo exportado). Y si el trabajo falla, el estado `fallida` lleva el error con el mismo sobre de siempre, `{"codigo", "mensaje", "detalles"}`: la petición `GET` salió bien (es un `200`), lo que falló fue el trabajo.

### Práctica (en la terminal): Seguir una conciliación: 202, estado y eventos en vivo

Vas a lanzar la conciliación del 2 de diciembre y a seguirla de las dos formas del capítulo: preguntando por su estado y escuchando sus eventos. Si ya tienes `pedidos-ejemplo` con su entorno virtual de un capítulo anterior, actívalo y empieza por la línea que levanta el servidor.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
tar -xf pedidos-ejemplo.zip
cd pedidos-ejemplo
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DEMORA = "3"
python -m cap17_asincronas_y_webhooks.servidor

# macOS y Linux
curl -L -o pedidos-ejemplo.zip https://aaramirez.github.io/backend/pedidos-ejemplo.zip
unzip pedidos-ejemplo.zip
cd pedidos-ejemplo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
DEMORA=3 python -m cap17_asincronas_y_webhooks.servidor
```

Con `DEMORA=3`, cada uno de los cinco pasos tarda tres segundos, y la conciliación completa, quince. Abre una segunda terminal en `pedidos-ejemplo` y escribe, una tras otra y sin esperar entre ellas:

```
# Windows (PowerShell)
curl.exe -i -X POST http://localhost:8000/api/v1/conciliaciones -H "Content-Type: application/json" -d "@cap17_asincronas_y_webhooks/conciliacion.json"
curl.exe http://localhost:8000/api/v1/conciliaciones/conc-0001
curl.exe -N http://localhost:8000/api/v1/conciliaciones/conc-0001/eventos

# macOS y Linux
curl -i -X POST http://localhost:8000/api/v1/conciliaciones -H "Content-Type: application/json" -d "@cap17_asincronas_y_webhooks/conciliacion.json"
curl http://localhost:8000/api/v1/conciliaciones/conc-0001
curl -N http://localhost:8000/api/v1/conciliaciones/conc-0001/eventos
```

1. En la respuesta del `POST`, busca el código, `Location` y `Retry-After`.
2. En la segunda, lee `estado` y `avance`.
3. La tercera se queda abierta: mira cómo aparecen los eventos sin que tú hagas nada, y cómo se cierra sola al final.
4. Deja el servidor levantado si vas a seguir con la práctica de los webhooks.

**Qué observar:** el `POST` responde `202 Accepted` en milisegundos, con `Location: /api/v1/conciliaciones/conc-0001` y `Retry-After: 1`, aunque el trabajo va a tardar quince segundos. La consulta muestra `"estado": "en-cola"` o `"en-proceso"` con un avance parcial (depende de cuánto tardaste en escribirla). La tercera empieza con `retry: 2000` y va imprimiendo bloques `id`, `event: avance` y `data` cada tres segundos, hasta `event: terminada` con el resultado: dos diferencias del tipo `cobro-sin-pago` y `"aReembolsar": {"monto": "181.60", "moneda": "USD"}`. La opción `-N` le pide a curl que no guarde la salida en un búfer: sin ella, verías todos los eventos juntos al final.

## SSE para avisar el final al cliente

La consulta periódica es el cliente preguntando «¿ya?» una y otra vez. Lo natural sería que el servidor avisara cuando hay novedades. Para eso los navegadores traen, desde hace más de una década, **Server-Sent Events** (SSE, eventos enviados por el servidor): una respuesta HTTP que **no termina**. El cliente hace un `GET` común y el servidor contesta con `Content-Type: text/event-stream`, deja la conexión abierta y va escribiendo eventos a medida que ocurren. La norma está en el estándar HTML del WHATWG, y del lado del navegador la usa la interfaz `EventSource`.

El formato es texto plano, una línea por campo y una línea en blanco al final de cada evento:

```
retry: 2000

id: 3
event: avance
data: {"avance": 60, "paso": "revisar el cobro PE-7F3A22"}

id: 6
event: terminada
data: {"estado": "terminada", "resultado": {"aReembolsar": {"monto": "181.60", "moneda": "USD"}, ...}}
```

Hay cuatro campos. `data` es el contenido (si ocupa varias líneas, se repite el campo). `event` es el tipo, para que el cliente escuche cada uno por separado; sin él, el evento se llama `message`. `id` numera el evento. Y `retry` le dice al navegador cuántos milisegundos esperar para reconectarse si la conexión se corta. Una línea que empieza con dos puntos es un comentario: el servidor de Diego escribe `: sigo aqui` cuando pasa un rato sin eventos, para que ningún proxy cierre la conexión por inactiva.

El campo `id` tiene una función que lo hace valioso: si la conexión se corta, el navegador se reconecta solo y manda la cabecera **`Last-Event-ID`** con el último identificador que recibió. El servidor responde desde el siguiente, y el cliente no pierde nada. En el navegador, todo eso cabe en unas líneas:

```
const fuente = new EventSource('/api/v1/conciliaciones/conc-0001/eventos');
fuente.addEventListener('avance', (e) => mostrarAvance(JSON.parse(e.data).avance));
fuente.addEventListener('terminada', (e) => {
  mostrarResultado(JSON.parse(e.data).resultado);
  fuente.close();                     // si no se cierra, el navegador se reconecta
});
```

*Diagrama: **Una conexión SSE que se corta y se retoma.** Dos participantes: el navegador con `EventSource` y el servidor. ① El navegador hace `GET …/conc-0001/eventos`. ② El servidor responde `200` con `Content-Type: text/event-stream` y no cierra: llegan `retry: 2000`, el evento 1 (20 %), el 2 (40 %) y el 3 (60 %), cada uno con su `id`. ③ La conexión se corta (cruz naranja). ④ Dos segundos después, el navegador se reconecta solo con la cabecera `Last-Event-ID: 3`. ⑤ El servidor sigue desde el evento 4 (80 %), el 5 (100 %) y el 6 (`event: terminada`), y cierra. A la derecha, la anatomía de un evento en un recuadro: las líneas `id: 3`, `event: avance`, `data: {…}` y la línea en blanco que lo termina.* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-2))

SSE tiene límites que conviene conocer. Va en un solo sentido: del servidor al cliente; si el cliente necesita hablar, usa peticiones normales. Solo transporta texto. Y en HTTP/1.1 cada flujo ocupa una conexión, y los navegadores permiten pocas conexiones simultáneas por dominio (seis, en los principales), así que diez pestañas abiertas con SSE se estorban; con HTTP/2, que multiplexa muchos flujos en una conexión ([capítulo 2](https://aaramirez.github.io/backend/02-http-a-fondo.html)), el problema desaparece. Cuando hace falta hablar en los dos sentidos, como en un chat o un juego, la herramienta es WebSocket, que se compara con SSE en el [capítulo 19](https://aaramirez.github.io/backend/19-otras-formas-de-api.html). Para avisar el avance y el final de un trabajo, SSE alcanza y sobra: es HTTP común, pasa por los mismos proxies, usa la misma autenticación y se prueba con `curl`. Las APIs de los grandes modelos de lenguaje usan este mismo mecanismo para mandar la respuesta a medida que se genera.

*Diagrama: **Tres formas de enterarse de que el trabajo terminó.** Tres columnas, cada una con una línea de tiempo de 0 a 15 segundos y el trabajo terminando en el segundo 15. «Consulta periódica»: muchas flechas cortas del cliente al servidor, una por segundo, 15 peticiones, y la noticia llega con hasta un segundo de atraso. «SSE»: una sola petición con una conexión que queda abierta y seis flechas del servidor al cliente, una por evento, y la noticia llega al instante; quien escucha es un navegador o una app. «Webhook»: ninguna petición del cliente; al final, una sola flecha del servidor de la tienda hacia el servidor de otro sistema, firmada. Debajo de cada columna: «simple, pero desperdicia», «en vivo, para personas», «para sistemas, sin nadie mirando».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-3))

> **Laboratorio interactivo: Una conciliación de pagos larga seguida en vivo: `202`, consulta de estado y aviso por SSE**
>
> Lanza la conciliación del 2 de diciembre y elige cómo seguirla: con consulta periódica (y cada cuántos segundos preguntar) o con SSE. Mira la línea de tiempo de las peticiones, la barra de avance, cuántas peticiones hizo el cliente, cuántas fueron inútiles y con cuánto atraso se enteró del final. Corta la conexión SSE a la mitad y mira la reconexión con `Last-Event-ID`. Simulado: los cinco pasos y sus tiempos son los del proyecto con `DEMORA=3`.
>
> La conciliación `conc-0001` del 2 de diciembre: cinco pasos de 3 segundos (como el proyecto con `DEMORA=3`). Simulado, con un reloj que avanzas tú: nada corre solo.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-1

## Webhooks: el servidor llama al sistema del cliente

SSE sirve cuando del otro lado hay una persona mirando una pantalla. Pero muchas veces quien necesita enterarse es **otro sistema**: el de contabilidad, que tiene que registrar el reembolso de 181,60 USD, o el de un comercio que cobra a través de una pasarela y quiere saber cuándo se aprobó un pago. Ese sistema no tiene una pestaña abierta; es un servidor que corre solo. Para él existe el **webhook** (*webhook*): una petición HTTP que el servidor que tiene la noticia le hace al servidor que la necesita, a una URL que este registró de antemano. El término lo popularizó Jeff Lindsay en 2007, y hoy lo usan casi todas las plataformas: las pasarelas de pagos avisan los cobros, GitHub avisa los *push* y los *pull requests*, los servicios de mensajería avisan los mensajes entregados.

> **Imagínalo así.** Es la diferencia entre llamar a la tintorería todos los días para preguntar si el traje está listo, y dejarles tu número para que te llamen ellos. El webhook es la segunda opción. Pero tiene un riesgo nuevo: cuando suena el teléfono y alguien dice «soy la tintorería, su traje está listo, pase a pagar», ¿cómo sabes que es la tintorería y no un estafador? La tintorería y tú tienen que haber acordado algo de antemano: una contraseña que solo ustedes conocen.

Un webhook tiene tres momentos. La **suscripción**: el sistema receptor registra una URL (por ejemplo, la ruta `/webhooks/tienda` de su propio dominio) y los tipos de evento que le interesan, y recibe un **secreto** compartido. El **evento**: cuando ocurre algo (la conciliación termina), el emisor arma un mensaje con un identificador único y lo manda por `POST` a la URL registrada. Y la **respuesta**: el receptor contesta `2xx` si lo recibió; cualquier otra cosa, o ninguna respuesta, es un fallo, y el emisor reintentará. El cuerpo del aviso de la conciliación es pequeño, en JSON compacto:

```
{"tipo":"conciliacion.terminada","creadoEn":"2026-12-02T23:05:00-05:00","data":{"conciliacionId":"conc-0001","fecha":"2026-12-02","estado":"terminada","aReembolsar":{"monto":"181.60","moneda":"USD"}}}
```

Hay un debate de diseño sobre cuánto debe llevar el aviso. Un aviso «gordo» trae todos los datos y el receptor no necesita hacer nada más. Un aviso «flaco» (*thin event*) trae solo el tipo y el identificador, y el receptor consulta la API para obtener el estado actual; es más seguro, porque los datos sensibles no viajan a una URL de terceros, y nunca queda desactualizado si los avisos llegan en otro orden. Stripe, por ejemplo, ofrece las dos variantes. Sea cual sea el tamaño, la URL registrada es un dato que viene de afuera: un emisor que acepta cualquier URL puede terminar haciendo peticiones a su propia red interna por encargo de un atacante. Es la falsificación de peticiones del lado del servidor (SSRF), uno de los riesgos del [capítulo 18](https://aaramirez.github.io/backend/18-seguridad-de-apis.html).

## Firmar con HMAC-SHA256 y verificar: secreto, marca de tiempo y repetición

El receptor expone una URL pública que cualquiera en internet puede llamar con un `POST`. Si acepta todo lo que llega, un atacante le manda un aviso falso de «reembolso aprobado» y listo. El receptor necesita comprobar dos cosas: que el mensaje lo mandó quien dice (**autenticidad**) y que nadie lo cambió en el camino (**integridad**). HTTPS protege el viaje, pero no dice quién llamó. La herramienta es un **código de autenticación de mensajes basado en hash** (*HMAC*, *Hash-based Message Authentication Code*), definido en la [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (1997): una función que toma el mensaje y el secreto compartido y produce un valor de 32 bytes (con SHA-256) que solo puede calcular quien conoce el secreto. Si cambia un solo byte del mensaje, o se usa otro secreto, el valor cambia por completo. Qué es un hash criptográfico y por qué es imposible de invertir en la práctica se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

El servicio de Diego firma siguiendo la forma de **Standard Webhooks**, una especificación abierta presentada a fines de 2023 por personas de varias empresas que emiten webhooks (Svix, Zapier, Twilio, Kong y otras) para que todos firmen igual. Usa tres cabeceras: `webhook-id` (un identificador único del mensaje), `webhook-timestamp` (la marca de tiempo, en segundos desde 1970) y `webhook-signature`. Lo que se firma no es solo el cuerpo, sino los tres datos unidos por puntos:

```
def firmar(secreto: bytes, msg_id: str, marca: int, cuerpo: bytes) -> str:
    contenido = f"{msg_id}.{marca}.".encode() + cuerpo         # id.marca.cuerpo
    mac = hmac.new(secreto, contenido, hashlib.sha256).digest()
    return "v1," + base64.b64encode(mac).decode()
```

Con el secreto de ejemplo (obviamente falso: `secreto-de-ejemplo-no-usar-en-produccion`), el identificador `msg_conc-0001-terminada`, la marca `1796270700` (el 2 de diciembre de 2026 a las 23:05 de Quito) y el cuerpo de arriba, la firma es:

```
webhook-signature: v1,Q0Hzmzc+R9x3iGAPtdJTixLPdHzUUqViB23UsNLb6+g=
```

El prefijo `v1` dice qué esquema de firma se usó: si un día hay que cambiar de algoritmo, el receptor sabe cuál verificar. El receptor hace el mismo cálculo con su copia del secreto y compara. La verificación de `webhooks.py` tiene cuatro pasos, y cada uno cierra una puerta:

1. **Que estén las tres cabeceras.** Si falta alguna, `400 faltan-cabeceras`.
2. **Que la marca sea reciente.** Si difiere del reloj del receptor en más de cinco minutos, hacia atrás o hacia adelante, `400 marca-fuera-de-tolerancia`. Esto frena el **ataque de repetición** (*replay attack*): alguien que capturó un mensaje válido de ayer no puede volver a mandarlo hoy, porque la marca es parte de lo firmado y no la puede cambiar sin romper la firma. Stripe usa la misma tolerancia de cinco minutos por defecto.
3. **Que la firma coincida, comparando en tiempo constante.** Con `hmac.compare_digest`, nunca con `==`. Una comparación común se detiene en el primer carácter distinto, y un atacante paciente puede medir esos microsegundos para adivinar la firma carácter por carácter: es un **ataque de tiempo** (*timing attack*). GitHub, en su guía para validar sus webhooks, pide lo mismo.
4. **Que el identificador no se haya visto.** Dentro de los cinco minutos, la marca no alcanza: un mensaje repetido al instante pasa. Por eso el receptor anota cada `webhook-id` y no procesa dos veces el mismo, como se ve en la última sección.

La verificación se hace sobre los **bytes crudos** del cuerpo, tal como llegaron. Si el framework del receptor lee el JSON, lo convierte en un diccionario y lo vuelve a serializar para verificar, un espacio o el orden de las claves cambian y la firma ya no coincide. Es el error más común al integrar webhooks, y la documentación de Stripe lo advierte en mayúsculas.

*Diagrama: **La firma del webhook, de un lado y del otro.** A la izquierda, el emisor; a la derecha, el receptor; arriba, entre los dos, una llave con el rótulo «secreto compartido (se entregó al suscribirse)». Del lado del emisor, tres cajas que se unen con puntos: `msg_conc-0001-terminada`, `1796270700` y el cuerpo JSON; entran, junto con la llave, a una caja «HMAC-SHA256» y sale `v1,Q0Hzmzc…6+g=`. La petición viaja con las tres cabeceras (`webhook-id`, `webhook-timestamp`, `webhook-signature`) y el cuerpo. Del lado del receptor, cuatro controles en fila, cada uno con su rechazo en naranja: «¿están las tres cabeceras?» → `faltan-cabeceras`; «¿la marca tiene menos de 5 minutos?» → `marca-fuera-de-tolerancia`; «¿la firma recalculada coincide? (`compare_digest`)» → `firma-invalida`; «¿el id es nuevo?» → «200, duplicado: no se procesa». Al final, en verde, «procesar».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-4))

Dos detalles operativos completan el cuadro. El secreto se **rota**: durante el cambio, el emisor firma con el secreto viejo y con el nuevo, y manda las dos firmas separadas por un espacio; el receptor acepta si cualquiera coincide. Así se cambia el secreto sin perder avisos. Y cada plataforma tiene su variante del mismo esquema: Stripe manda `Stripe-Signature: t=…,v1=…` y firma `marca.cuerpo`; GitHub manda `X-Hub-Signature-256: sha256=…` en hexadecimal y firma solo el cuerpo, sin marca de tiempo. Standard Webhooks existe para que esas diferencias dejen de importar.

> **Laboratorio interactivo: Firmar y verificar un webhook: altera un byte del cuerpo o la marca de tiempo y mira el rechazo**
>
> El laboratorio calcula la firma HMAC-SHA256 de verdad, en tu navegador, con los mismos valores de la demo del proyecto: con los valores iniciales obtienes la misma firma de la demo, la que empieza con `v1,Q0Hzmzc`. Cambia un carácter del cuerpo, el secreto o la marca de tiempo, adelanta el reloj del receptor o manda el mismo mensaje dos veces, y mira cuál de los cuatro controles lo rechaza y por qué.
>
> La firma se calcula de verdad en tu navegador (HMAC-SHA256 escrito en JavaScript, igual que `webhooks.py`): se firma `id.marca.cuerpo` y la firma va en base64 con el prefijo `v1,`. El secreto es de ejemplo y obviamente falso.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-2

### Práctica (en la terminal): Un webhook firmado, uno alterado, uno viejo y uno repetido

Vas a levantar el receptor de webhooks y a mandarle cuatro avisos de la conciliación con el emisor del proyecto: uno bien firmado, uno con un byte cambiado después de firmar, uno con una marca de hace diez minutos y otra vez el primero. Necesitas el proyecto con el entorno virtual activado. El receptor usa el puerto 8001 para poder convivir con el servidor de conciliaciones. En una terminal:

```
python -m cap17_asincronas_y_webhooks.receptor
```

En otra terminal, desde `pedidos-ejemplo` y con el entorno activado:

```
python -m cap17_asincronas_y_webhooks.emisor
python -m cap17_asincronas_y_webhooks.emisor --alterar
python -m cap17_asincronas_y_webhooks.emisor --marca-vieja
python -m cap17_asincronas_y_webhooks.emisor
```

1. Cada comando imprime las tres cabeceras que mandó y la respuesta del receptor.
2. Compara las marcas y las firmas de los cuatro envíos.
3. Mira en la terminal del receptor qué peticiones procesó de verdad.

**Qué observar:** el primero responde `200` con `"duplicado": false`, y el receptor imprime una línea `procesado` con el identificador `msg_conc-0001-terminada`. El segundo, `400 firma-invalida`: el emisor firmó `"181.60"` y después cambió un solo byte, a `"181.61"`, y la firma recalculada ya no coincide. El tercero, `400 marca-fuera-de-tolerancia`, con el mensaje «La marca de tiempo difiere 600 s del reloj» (o uno o dos segundos más): la firma es válida, pero vieja. El cuarto es el mismo aviso con una marca nueva: la firma vale y la marca también, pero el receptor responde `200` con `"duplicado": true` y no lo procesa otra vez. Las marcas y las firmas cambian en cada corrida porque usan la hora de tu reloj; por eso no coinciden con la del laboratorio, que usa una marca fija.

## Reintentos exponenciales y entrega al menos una vez

¿Qué hace el emisor si el receptor no contesta, o contesta `503`? No puede dejar que el aviso se pierda, porque nadie más va a decirle a contabilidad que hay 181,60 USD para reembolsar. Así que reintenta. Pero no de inmediato ni sin fin: si el receptor está caído, insistir cada segundo no lo levanta, y si está sobrecargado, lo hunde más. La solución es la misma del capítulo anterior, a otra escala de tiempo: **esperas que crecen de forma exponencial**. El `Entregador` de `emisor.py` espera, después del intento *n*, la base multiplicada por 2 elevado a *n*, más una variación al azar de hasta un 10 % para que los reintentos de muchos avisos no coincidan:

```
def espera(intento: int, base: float, rng, variacion: float = 0.1) -> float:
    return base * 2 ** intento * (1 + rng.uniform(0, variacion))
```

Con una base de 60 segundos, las esperas son de 1, 2, 4, 8… minutos, y con diez intentos el último ocurre unas 8,7 horas después del primero. Si los diez fallan, el aviso no se borra: pasa a una **cola de entregas fallidas** (*dead letter queue*), donde una persona puede revisarlo y reenviarlo, y muchas plataformas además desactivan la suscripción y le escriben al dueño. Las plataformas públicas eligen calendarios parecidos: Stripe reintenta durante hasta tres días con espera exponencial; la especificación Standard Webhooks sugiere uno que va de 5 segundos a 24 horas y termina unas 75 horas después del primer intento; GitHub, en cambio, no reintenta solo y deja el reenvío en manos del usuario. Cada intento lleva **una marca nueva y una firma nueva** (si no, a partir del quinto minuto el receptor rechazaría los reintentos por viejos), pero **el mismo `webhook-id`**, que es lo que permite reconocerlos como el mismo mensaje.

*Diagrama: **Los reintentos de un aviso, con la espera que crece.** Una línea de tiempo horizontal de 0 a 8 minutos. Cuatro intentos marcados como flechas del emisor al receptor: en 0 s, `503`; en 1,1 min, `503`; en 3,2 min, `503`; en 7,6 min, `200` en verde. Entre cada par, una llave con la espera: 1,1 min, 2,2 min y 4,4 min, cada una el doble de la anterior. Debajo de cada flecha, las cabeceras de ese intento: el mismo `webhook-id: msg_conc-0001-terminada` en las cuatro, y una `webhook-timestamp` y una firma distintas en cada una. A la derecha, una caja gris: «si fallan los 10 intentos (unas 8,7 h con base de 60 s): cola de entregas fallidas».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-5))

Ese diseño tiene una consecuencia que el receptor no puede ignorar. Supón que el receptor procesó el aviso y respondió `200`, pero el `200` se perdió, o tardó más que la paciencia del emisor (GitHub, por ejemplo, da por fallida una entrega que tarda más de 10 segundos en responder). Para el emisor, el intento falló, y reintenta. El receptor recibe el **mismo aviso dos veces**. No es un error del emisor: es la garantía de **entrega al menos una vez** (*at-least-once delivery*), la única que se puede dar sobre una red que pierde respuestas, como se vio en el capítulo 16. La entrega exactamente una vez se construye del otro lado.

> **Laboratorio interactivo: Un receptor que falla: mira la cola de reintentos y la espera que crece**
>
> Elige cuántas veces falla el receptor antes de recuperarse (o si no se recupera nunca), la espera base, el máximo de intentos y si las esperas llevan variación al azar. Mira la línea de tiempo de los intentos, la tabla con la marca, el código y la espera de cada uno, y si el aviso termina entregado o en la cola de entregas fallidas. Con los valores iniciales da las cifras de la demo del proyecto: tres `503` y un `200` a los 7,6 minutos. Simulado, con semilla fija.
>
> El emisor de `emisor.py`: después del intento *n* espera base·2^n, más hasta un 10 % al azar. Cada intento lleva el mismo `webhook-id` y una marca y una firma nuevas. Simulado, con semilla fija.
>
> Se usa en la página: https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-lab-3

## El lado del receptor: responder rápido y procesar sin duplicar

Del otro lado, el receptor tiene tres obligaciones, y el `Receptor` de `receptor.py` las cumple en ese orden.

**Verificar antes de todo.** La firma, sobre los bytes crudos, antes de leer un solo campo del JSON. Un aviso que no verifica se rechaza con `400` y no toca nada más.

**Responder rápido.** El emisor espera la respuesta con un plazo corto, y si el receptor se pone a hacer el trabajo pesado (registrar el asiento contable, mandar un correo, llamar a otro sistema) antes de responder, cualquier demora se convierte en un timeout y en un reintento. La regla de todas las plataformas es la misma: anotar el aviso, ponerlo en una **cola** y responder `200` en milisegundos; el trabajo se hace después, en otro hilo o en otro proceso. El receptor del proyecto usa una `queue.Queue` y un hilo trabajador; en producción, la cola sería un broker de mensajería como los del [capítulo 20](https://aaramirez.github.io/backend/20-mensajeria.html).

**No procesar dos veces.** El receptor anota cada `webhook-id` en una tabla de SQLite cuya clave primaria es justamente ese identificador. Es el mismo truco de la tabla de claves del capítulo anterior: el `INSERT` atómico decide quién llegó primero, y si el identificador ya estaba, el receptor responde `200` (para que el emisor deje de reintentar) con `"duplicado": true`, sin volver a encolarlo:

```
try:   # la clave primaria hace el trabajo: un id que ya está no entra dos veces
    self._con.execute("INSERT INTO webhooks_recibidos VALUES (?, ?)", (msg_id, self.reloj()))
except sqlite3.IntegrityError:
    return exito(200, {"webhookId": msg_id, "duplicado": True})
self._cola.put({"webhookId": msg_id, "evento": json.loads(cuerpo)})
return exito(200, {"webhookId": msg_id, "duplicado": False})
```

A este patrón se lo llama **receptor idempotente** (*idempotent receiver*), y vuelve a aparecer, con mensajes de una cola en lugar de webhooks, entre los patrones de integración del [capítulo 21](https://aaramirez.github.io/backend/21-patrones-de-integracion.html). La especificación Standard Webhooks lo recomienda con estas palabras: usar el `webhook-id` como clave de idempotencia. Stripe sugiere lo mismo con los identificadores de sus eventos, y agrega otra advertencia que el receptor tiene que respetar: los avisos no llegan necesariamente en orden. Un `pago.reembolsado` puede llegar antes que el `pago.aprobado` del mismo pago, y el receptor no debe suponer lo contrario; si el orden importa, consulta el estado actual en la API.

*Diagrama: **El receptor: verificar, anotar, responder y procesar después.** De izquierda a derecha, un aviso entra por `POST /webhooks/tienda`. Primera caja: «verificar la firma sobre los bytes crudos»; si falla, salida naranja `400`. Segunda caja: «`INSERT` del `webhook-id` en `webhooks_recibidos` (clave primaria)»; si ya existía, salida gris «`200` duplicado: no se encola». Tercera caja: «poner en la cola» y, en paralelo, la respuesta `200` en verde con el rótulo «en milisegundos». Debajo, separado por una línea punteada, el hilo trabajador que toma de la cola y hace el trabajo lento: «registrar el reembolso de 181.60». Al pie, un reloj: «el emisor espera unos segundos; el trabajo puede tardar lo que haga falta».* ([ver el diagrama](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html#17-diagrama-6))

### Práctica (en la terminal): Un receptor que se cae tres veces, y la prueba roja del receptor ingenuo

Vas a ver los reintentos de verdad, con esperas cortas para no aburrirte: un receptor que responde `503` a las tres primeras peticiones y un emisor que reintenta con una base de un segundo. Después correrás la demo, las pruebas y la prueba roja del capítulo. Necesitas el proyecto con el entorno virtual activado; si el receptor de la práctica anterior sigue levantado, detenlo con Ctrl+C. En la primera terminal:

```
# Windows (PowerShell)
$env:FALLAR_PRIMERAS = "3"
python -m cap17_asincronas_y_webhooks.receptor

# macOS y Linux
FALLAR_PRIMERAS=3 python -m cap17_asincronas_y_webhooks.receptor
```

En la segunda:

```
python -m cap17_asincronas_y_webhooks.emisor --reintentos
python -m cap17_asincronas_y_webhooks.demo
python -m pytest cap17_asincronas_y_webhooks
python -m pytest cap17_asincronas_y_webhooks/rojo_receptor_ingenuo.py
```

1. Mientras corre el primer comando, mira las dos terminales a la vez.
2. En la demo, compara el caso 4 con lo que acabas de ver: es lo mismo con una base de 60 segundos.
3. Las pruebas deberían terminar con `19 passed`; lee el mensaje de error de la prueba roja.

**Qué observar:** el emisor imprime tres líneas `503` con esperas de unos 1, 2 y 4 segundos (un poco más, por la variación al azar), y `intento 4: 200` con `entregado`; en la terminal del receptor aparecen tres `503`, un `200` y una sola línea `procesado`. En la demo, el mismo caso con base de 60 segundos entrega a los 7,6 minutos, y el receptor que nunca se recupera agota sus 10 intentos en 8,7 horas y deja el aviso en la cola de entregas fallidas. La prueba roja falla con `AssertionError: procesado 2 veces`: un receptor que verifica bien la firma pero no anota los identificadores procesa dos veces el mismo aviso reenviado.

> **Un caso real.** Las pasarelas de pagos dependen tanto de los webhooks que los tratan como parte del contrato de su API, y su documentación pública es una buena lista de lo que sale mal en la práctica. Stripe pide verificar la firma con el cuerpo sin modificar, responder `2xx` rápido y antes de cualquier lógica compleja, procesar los eventos con una cola asíncrona para aguantar los picos (como el comienzo de mes, cuando se renuevan todas las suscripciones), anotar los identificadores de los eventos para descartar duplicados y no depender del orden de llegada. También documenta qué pasa si no se cumple: reintentos durante hasta tres días y, si siguen fallando, avisos al dueño de la cuenta. Es el mismo contrato que Diego implementó en pequeño para el aviso de la conciliación: firma, respuesta rápida, cola y receptor idempotente.

## Lo que te llevas

**Trabajo largo como recurso con estado, y avisos firmados que se reintentan.** Una operación que tarda más de lo que una conexión HTTP puede esperar se acepta con `202 Accepted`, que no promete el resultado, y un `Location` que apunta a un recurso de estado. El cliente puede consultarlo periódicamente, al ritmo que sugiere `Retry-After`, o escucharlo en vivo con Server-Sent Events: una respuesta `text/event-stream` que no termina, con eventos numerados que el navegador retoma solo gracias a `Last-Event-ID`. Cuando quien necesita la noticia es otro sistema, el servidor lo llama con un webhook, firmado con HMAC-SHA256 sobre el identificador, la marca de tiempo y el cuerpo; el receptor verifica sobre los bytes crudos, compara en tiempo constante, rechaza las marcas de más de cinco minutos y anota los identificadores. El emisor reintenta con esperas que se duplican, con el mismo identificador y una firma nueva, hasta entregar o mandar el aviso a la cola de entregas fallidas: entrega al menos una vez, que el receptor idempotente convierte en un solo efecto. En el capítulo siguiente, esa misma API se mira con ojos de atacante.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre responder `201 Created` y `202 Accepted` a un `POST`?**
  Respuesta: El `201` dice que el recurso ya existe, en la URL de `Location`. El `202` dice que el trabajo fue aceptado pero no terminó, y no promete que vaya a salir bien; su `Location` apunta a un recurso de estado para seguirlo.
- **¿Para qué sirve el campo `id` de un evento SSE?**
  Respuesta: Para retomar después de un corte: el navegador se reconecta solo y manda `Last-Event-ID` con el último identificador recibido, y el servidor sigue desde el siguiente sin que el cliente pierda eventos.
- **¿Por qué en la firma del webhook entra la marca de tiempo y no solo el cuerpo?**
  Respuesta: Para frenar los ataques de repetición: como la marca es parte de lo firmado, nadie puede cambiarla sin romper la firma, y el receptor rechaza las marcas de más de cinco minutos.
- **¿Por qué se compara la firma con `hmac.compare_digest` y no con `==`?**
  Respuesta: Porque `==` se detiene en el primer carácter distinto, y midiendo esos tiempos un atacante puede adivinar la firma de a un carácter. `compare_digest` tarda lo mismo sea cual sea la diferencia.
- **Si el receptor procesó el aviso y respondió `200`, ¿por qué puede recibirlo otra vez?**
  Respuesta: Porque el `200` pudo perderse o llegar tarde, y para el emisor eso es un intento fallido que reintenta. La entrega es al menos una vez; por eso el receptor anota el `webhook-id` y no procesa los duplicados.
- **¿Por qué el receptor responde antes de hacer el trabajo pesado?**
  Respuesta: Porque el emisor espera la respuesta con un plazo corto: si el trabajo tarda, se agota el plazo y llega un reintento. Anotar, encolar y responder en milisegundos evita esos reintentos, y el trabajo se hace después.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «long polling» y en qué se diferencia de la consulta periódica y de SSE?
   Pista: busca «long polling vs server-sent events».
2. ¿Por qué en HTTP/1.1 los navegadores limitan las conexiones simultáneas a un mismo dominio, y cuál es el límite en los principales navegadores?
   Pista: busca «max connections per host browser HTTP/1.1».
3. ¿Qué es una firma asimétrica con Ed25519 y qué ventaja tendría sobre HMAC para firmar webhooks?
   Pista: busca «Standard Webhooks asymmetric signatures v2a».
4. ¿Qué es NTP y por qué la verificación por marca de tiempo exige que los relojes del emisor y del receptor estén sincronizados?
   Pista: busca «Network Time Protocol clock skew».
5. ¿Cómo funciona la especificación CloudEvents de la CNCF y qué cabeceras define para describir un evento en HTTP?
   Pista: busca «CloudEvents HTTP binding».

## Para saber más

### Para saber más

- [RFC 9110, sección 15.3.3: 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted) · la definición del código y de lo que debe traer su respuesta, en inglés
- [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) · la sección del estándar HTML que define text/event-stream, EventSource y Last-Event-ID, en inglés
- [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) · la especificación: cabeceras, contenido firmado, rotación de secretos y calendario de reintentos, en inglés
- [Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks) · la guía de Stripe: firma, tolerancia de la marca, reintentos, duplicados y orden de llegada, en inglés
- [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) · cómo verifica GitHub la cabecera X-Hub-Signature-256 y por qué comparar en tiempo constante, en inglés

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

---

# Mensajería: colas y publicar/suscribir

*Cuando se crea un pedido, tres servicios tienen algo que hacer: pagos cobra, inventario reserva y notificaciones avisa a la clienta. Si pedidos los llama uno por uno y el servidor de correo está caído, el pedido falla por un correo. Este capítulo cambia las llamadas por mensajes: colas punto a punto y publicar/suscribir, RabbitMQ con sus intercambios y enlaces, Kafka con sus particiones y grupos de consumidores, las confirmaciones, los reintentos y la cola de mensajes muertos, las tres garantías de entrega, el orden por clave de partición y los esquemas que cambian sin romper a nadie. Todo con un broker en memoria del proyecto que respeta esa semántica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/20-mensajeria.html.

## Por qué un mensaje y no una llamada: desacoplar en el tiempo

En el capítulo 6, Diego Paz partió el servicio de pedidos en cinco: `pedidos`, `pagos`, `inventario`, `envios` y `notificaciones`. La primera versión hablaba como hablaba el monolito, con llamadas: al crear un pedido, `pedidos` llamaba por HTTP a `inventario` para reservar, a `pagos` para cobrar y a `notificaciones` para enviar el correo de «Recibimos tu pedido». Una noche, el servidor de correo dejó de responder. `notificaciones` tardaba 30 segundos en rendirse, `pedidos` esperaba esos 30 segundos y la app de la tienda mostraba un error. Nadie pudo comprar durante una hora, y la causa era un correo que podía haber salido diez minutos después.

> **Imagínalo así.** Llamar por teléfono obliga a que el otro conteste en ese momento: si no está, no hay conversación, y tú te quedas esperando con el teléfono en la mano. Dejar un mensaje en un buzón no: lo dejas y sigues con tu día, y el otro lo escucha cuando puede, aunque esté ocupado o de viaje. El buzón no hace que el otro trabaje más rápido; hace que su ausencia no te detenga. La mensajería entre servicios es ese buzón.

El problema tiene nombre: **acoplamiento temporal** (*temporal coupling*). Con una llamada síncrona, los dos servicios tienen que estar vivos y rápidos **al mismo tiempo**. Si el llamado se cae, el que llama falla; si se pone lento, el que llama se pone lento. Con cinco servicios en cadena, la disponibilidad de la operación es el producto de las disponibilidades de todos: cinco servicios que funcionan el 99 % del tiempo dan una operación que funciona alrededor del 95 %.

La alternativa es la **mensajería** (*messaging*): `pedidos` no llama a nadie; escribe un **mensaje** (*message*) que dice «se creó el pedido 59521» y lo entrega a un **broker de mensajes** (*message broker*), un servidor intermediario que lo guarda. Los servicios interesados lo leen cuando pueden. Quien escribe es el **productor** (*producer*) y quien lee, el **consumidor** (*consumer*). El productor no sabe quiénes consumen ni si están vivos, y por eso un servidor de correo caído ya no detiene una compra: el mensaje espera en el broker hasta que `notificaciones` vuelve.

*Diagrama: **Una llamada que espera frente a un mensaje que se deja.** Dos diagramas de secuencia lado a lado. A la izquierda, con llamadas: la app llama a `pedidos`, `pedidos` llama a `inventario` (ok), a `pagos` (ok) y a `notificaciones`, que espera 30 segundos al servidor de correo caído; la barra de espera, en naranja, se propaga hacia arriba hasta la app, que recibe un error. A la derecha, con mensajes: la app llama a `pedidos`, `pedidos` guarda el pedido y publica `pedido.creado` en el broker, y responde `201` a la app de inmediato; los tres consumidores leen del broker a su ritmo, y `notificaciones`, caído, deja su mensaje esperando en la cola hasta que vuelve. Abajo, la regla: la llamada acopla en el tiempo; el mensaje, no.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-1))

No todo se puede volver mensaje. Si la app necesita saber **ahora** si el pago se aprobó para mostrar «Gracias por tu compra», esa respuesta es síncrona por naturaleza. La mensajería sirve para lo que puede pasar después: avisar, reservar, preparar el envío, alimentar la analítica. Y cambia la manera de pensar los errores: ya no hay una excepción que sube hasta el usuario, sino un mensaje que se reintenta, se queda esperando o termina apartado. El resto del capítulo trata de eso.

## Colas punto a punto y publicar/suscribir

Hay dos formas básicas de repartir mensajes, y la diferencia está en **cuántos** consumidores reciben cada uno.

En una **cola punto a punto** (*point-to-point queue*), cada mensaje lo procesa **un solo** consumidor. Si hay varios consumidores leyendo la misma cola, se reparten los mensajes: es el patrón de los **consumidores que compiten** (*competing consumers*). Sirve para repartir trabajo. Si a `notificaciones` le llegan 2.000 avisos por minuto en una oferta, se levantan tres copias del consumidor sobre la misma cola y cada una toma un tercio. Si una se cae, las otras siguen, y lo que la caída no alcanzó a terminar vuelve a la cola para otra.

En **publicar/suscribir** (*publish/subscribe*, o *pub/sub*), cada mensaje llega a **todos** los suscriptores: cada uno recibe su propia copia. Sirve para avisar un hecho a quien le interese. `pedido.creado` le importa a `pagos`, a `inventario` y a `notificaciones`, y cada uno hace algo distinto con él. El productor no sabe cuántos suscriptores hay: el día que alguien agrega un servicio de fidelización que da puntos por cada compra, se suscribe y empieza a recibir, sin que nadie toque `pedidos`.

*Diagrama: **Punto a punto y publicar/suscribir.** Dos franjas. Arriba, punto a punto: un productor deja los mensajes 1 a 6 en una cola, y tres copias del consumidor de `notificaciones` los toman, cada mensaje una sola vez (1 y 4 a la primera, 2 y 5 a la segunda, 3 y 6 a la tercera); la etiqueta dice «repartir trabajo». Abajo, publicar/suscribir: `pedidos` publica `pedido.creado` una vez y el mensaje se copia en tres colas, una por servicio suscrito (`pagos`, `inventario`, `notificaciones`), cada una con su consumidor; la etiqueta dice «avisar un hecho a todos los interesados». A la derecha, la combinación que se usa en la práctica: publicar/suscribir entre servicios, y dentro de cada servicio, varios consumidores que compiten por su cola.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-2))

En la práctica se usan las dos a la vez: publicar/suscribir **entre** servicios, para que cada uno reciba su copia, y punto a punto **dentro** de cada servicio, para repartir su copia entre sus consumidores. Ese diseño tiene una consecuencia que conviene ver con los ojos: si una cola recibe más rápido de lo que sus consumidores procesan, crece. La **profundidad de la cola** (*queue depth*), cuántos mensajes esperan, es la primera métrica que se vigila en un sistema con mensajes.

> **Laboratorio interactivo: Mensajes que fluyen entre productores y consumidores: agrega consumidores, apaga uno y mira la cola**
>
> Ajusta cuántos pedidos por segundo publica `pedidos` y cuántos consumidores de `notificaciones` leen la cola, y cambia entre punto a punto y publicar/suscribir. Mira crecer o vaciarse la cola. Después apaga un consumidor mientras procesa: el mensaje que tenía sin confirmar vuelve a la cola y lo toma otro. La simulación usa una semilla fija y dice cuántos mensajes se procesaron, cuántos esperan y cuántos se entregaron dos veces.
>
> Simulación con semilla fija: cada paso son 0,5 segundos. `pedidos` publica `pedido.creado` y cada consumidor tarda entre 1 y 2 segundos por mensaje (unos 0,67 mensajes por segundo). Los números de cada cuadro son los identificadores de los mensajes; en naranja, los reentregados.
>
> Se usa en la página: https://aaramirez.github.io/backend/20-mensajeria.html#20-lab-1

## RabbitMQ: intercambios, colas y enlaces

**RabbitMQ** es uno de los brokers de colas más usados. Apareció en 2007, está escrito en Erlang y su modelo viene del protocolo **AMQP** (*Advanced Message Queuing Protocol*, protocolo avanzado de colas de mensajes) en su versión 0-9-1; desde la versión 4.0, de 2024, habla también AMQP 1.0 de forma nativa. Su vocabulario tiene tres piezas, y entenderlas es entender casi todo lo demás.

Un productor nunca escribe directamente en una cola: publica en un **intercambio** (*exchange*), con una **clave de enrutamiento** (*routing key*), por ejemplo `pedido.creado`. El intercambio no guarda nada; solo decide a qué colas copiar el mensaje. Una **cola** (*queue*) sí guarda los mensajes, en orden, hasta que un consumidor los procesa. Y un **enlace** (*binding*) es la regla que une un intercambio con una cola, con su propia **clave de enlace** (*binding key*). Hay cuatro tipos de intercambio:

- **direct**: copia en las colas cuya clave de enlace es igual a la clave de enrutamiento. Sirve para mandar a una cola precisa: los pagos con `tarjeta` a una, los de `transferencia` a otra.
- **fanout**: copia en todas las colas enlazadas, sin mirar la clave. Es publicar/suscribir puro.
- **topic**: la clave tiene palabras separadas por puntos y el enlace usa comodines: `*` es exactamente una palabra y `#` es cero o más. `pedido.*` recibe `pedido.creado` y `pedido.cancelado`, pero no `pago.aprobado`; `#` recibe todo.
- **headers**: decide por las cabeceras del mensaje en lugar de la clave. Se usa poco.

Además existe el **intercambio por defecto**, sin nombre, que entrega a la cola cuyo nombre coincide con la clave: es lo que usa quien «escribe en una cola» sin saberlo.

La tienda de Diego queda así en el broker en memoria del proyecto, que habla con este vocabulario sin instalar nada:

```
b.declarar_intercambio("tienda", "topic")
b.declarar_cola("pagos.pedidos")
b.declarar_cola("inventario.pedidos")
b.declarar_cola("notificaciones.eventos", max_intentos=3, cola_muertos="notificaciones.muertos")
b.enlazar("tienda", "pagos.pedidos", "pedido.creado")
b.enlazar("tienda", "inventario.pedidos", "pedido.*")
b.enlazar("tienda", "notificaciones.eventos", "#")   # notificaciones quiere todo
```

*Diagrama: **La topología de la tienda en RabbitMQ.** A la izquierda, dos productores: `pedidos`, que publica `pedido.creado`, y `pagos`, que publica `pago.aprobado`. En el centro, el intercambio `tienda`, de tipo `topic`, como un rombo gris. De él salen tres enlaces, cada uno con su clave escrita sobre la línea: `pedido.creado` hacia la cola `pagos.pedidos`, `pedido.*` hacia `inventario.pedidos` y `#` hacia `notificaciones.eventos`. Cada cola es un tubo con mensajes y tiene a su derecha su consumidor, del color de su servicio. Debajo de `notificaciones.eventos`, una línea punteada naranja lleva a `notificaciones.muertos`, rotulada «después de 3 entregas fallidas». Abajo, la lectura: `pedido.creado` llega a las tres colas; `pago.aprobado`, solo a la de notificaciones.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-3))

Con RabbitMQ de verdad, lo mismo se escribe con una biblioteca cliente (`pika` en Python, `amqplib` en Node, la de Spring AMQP en Java), y las colas se declaran con opciones que el broker del proyecto simplifica: si sobreviven a un reinicio (*durable*), si sus mensajes se guardan en disco, si son **colas quorum** (*quorum queues*), replicadas en varios nodos con un algoritmo de consenso, o **streams**, un tipo de cola que se puede releer y que se parece al registro de Kafka.

### Práctica (en la terminal): El broker del proyecto: tres colas, una cola de muertos y un tópico con particiones

Vas a correr la demo del capítulo, que publica `pedido.creado` y `pago.aprobado` en el intercambio `tienda`, procesa cada cola y después escribe los eventos de dos pedidos en un tópico de tres particiones. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado (la instalación está en el capítulo 19, o en el README del proyecto); este capítulo no necesita bibliotecas extra. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap20_mensajeria.demo
```

1. En el bloque de colas, mira a qué colas llegó cada mensaje y el estado de cada cola antes de procesar.
2. Sigue las seis líneas de `notificaciones: falla`: qué mensaje, qué intento y a dónde fue.
3. En el bloque del tópico, anota la partición de cada clave.

**Qué observar:** `pedido.creado` llega a las tres colas y `pago.aprobado` solo a `notificaciones.eventos`, por las claves de enlace. `pagos` e `inventario` confirman su mensaje, y la cola de notificaciones, con el correo caído, reintenta cada mensaje tres veces y lo deja en `notificaciones.muertos` con su motivo: «el servidor de correo no responde». En el tópico, los cuatro eventos del pedido 59521 caen todos en la partición 1, con desplazamientos 0 a 3, y los dos del pedido 60234 en la partición 0. Es el mismo cálculo que hace el cliente Java de Kafka, y las pruebas del capítulo lo comprueban con los casos de sus pruebas oficiales.

## Kafka entre servicios: tópicos, particiones y grupos de consumidores

**Apache Kafka** nació en LinkedIn y se abrió en 2011. Se parece a un broker de colas, pero por dentro es otra cosa: un **registro de solo agregar** (*append-only log*). Un mensaje no se borra cuando alguien lo lee; queda en el registro durante el tiempo de **retención** (*retention*) que se configure, días o semanas, y cada consumidor lleva la cuenta de hasta dónde leyó. Cómo se usa Kafka como plataforma de datos (ventanas, tiempo del evento, Flink, el lago) está en [Ingeniería de datos, cap. 8 «Streaming»](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html); aquí interesa entre servicios, y con el mismo vocabulario:

- **Tópico** o tema (*topic*): un registro con nombre, como `pedidos`.
- **Partición** (*partition*): cada tópico se divide en varios registros independientes, que pueden vivir en servidores distintos. Dentro de una partición, el orden está garantizado; entre particiones, no.
- **Desplazamiento** (*offset*): la posición de un mensaje dentro de su partición: 0, 1, 2…
- **Clave** (*key*): el productor elige la partición con un *hash* de la clave. Si la clave es el `pedidoId`, todos los eventos del pedido 59521 caen en la misma partición y se leen en orden.
- **Grupo de consumidores** (*consumer group*): dentro de un grupo, cada partición la lee **un solo** consumidor, y así el grupo se reparte el trabajo; grupos distintos leen el mismo tópico por separado, cada uno con sus desplazamientos.

*Diagrama: **El tópico pedidos, con tres particiones y dos grupos.** A la izquierda, `pedidos` publica con clave `pedidoId`; una caja pequeña muestra el cálculo: `murmur2("59521") % 3 = 1` y `murmur2("60234") % 3 = 0`. En el centro, las tres particiones como filas de celdas numeradas por desplazamiento: la partición 0 con `60234 creado` y `60234 pagado`; la 1 con `59521 creado`, `pagado`, `enviado` y `entregado`; la 2 vacía. A la derecha, dos grupos: `envios`, con dos consumidores (`envios-1` lee las particiones 0 y 1, `envios-2` la 2), y `analitica`, de Natalia, con un solo consumidor que lee las tres. Debajo de cada partición, una marca por grupo indica hasta dónde confirmó cada uno: leer no borra.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-4))

Los grupos de consumidores son la versión de Kafka de las dos formas de repartir. Dentro del grupo `envios`, los consumidores compiten, como en una cola punto a punto. Entre grupos, cada uno recibe todo, como en publicar/suscribir: Natalia Herrera, la ingeniera de datos de la tienda, lee el mismo tópico `pedidos` con su grupo `analitica` para el tablero de ventas, sin que Diego cambie nada y sin quitarle mensajes a `envios`. Y como el registro se guarda, un servicio nuevo puede leer los eventos desde el principio de la retención: algo imposible en una cola que borra al confirmar.

La regla «una partición, un consumidor por grupo» tiene una consecuencia práctica: las particiones son el **techo de paralelismo** del grupo. Con tres particiones, un cuarto consumidor en `envios` se queda sin trabajo. Y cuando un consumidor entra o sale, el grupo se **rebalancea** (*rebalance*): reparte otra vez las particiones, y el nuevo dueño de cada una sigue desde el último desplazamiento **confirmado** (*committed*), no desde el último leído. En la demo, `envios-1` lee los seis eventos sin confirmar, entra `envios-2`, y `envios-1` vuelve a leer los mismos seis. Nadie perdió nada, pero hubo duplicados: es la entrega al menos una vez, que vuelve más abajo.

|  | Colas (RabbitMQ) | Registro (Kafka) |
|---|---|---|
| Al confirmar un mensaje | se borra | queda; avanza el desplazamiento del grupo |
| Releer lo de ayer | no | sí, dentro de la retención |
| Repartir trabajo | consumidores que compiten por la cola | un consumidor por partición dentro del grupo |
| Orden | por cola, si hay un solo consumidor | por partición, siempre |
| Enrutar por contenido | intercambios y enlaces | se elige el tópico; el filtro lo hace el consumidor |
| Mensaje que falla | reintento y cola de muertos en el broker | lo resuelve el consumidor (tópicos de reintento) |

Ninguno es mejor en todo. RabbitMQ brilla en enrutar tareas y en reintentar mensaje por mensaje; Kafka, en guardar un historial de eventos que muchos leen a su ritmo. En la nube hay servicios administrados de los dos estilos, como Amazon SQS y SNS, Google Cloud Pub/Sub o Azure Service Bus, y alternativas abiertas como NATS o Apache Pulsar: todos son ejemplos públicos con las mismas ideas.

## Confirmaciones, reintentos y la cola de mensajes muertos

Un broker no sabe si un consumidor terminó su trabajo hasta que el consumidor se lo dice. Ese aviso es la **confirmación** (*acknowledgement*, o *ack*): «procesé este mensaje, puedes borrarlo». Mientras no llega, el mensaje queda **sin confirmar** (*unacked*): entregado, pero no olvidado. Si el consumidor se cae o se desconecta, el broker devuelve sus mensajes sin confirmar a la cola y se los da a otro, marcados como **reentregados** (*redelivered*). Si el consumidor puede decir que no, envía un **rechazo** (*negative acknowledgement*, o *nack*), con o sin pedido de volver a encolar.

> **Imagínalo así.** Una encomienda con firma de recibido. El repartidor no la da por entregada cuando la deja en la puerta, sino cuando alguien firma. Si nadie firma, vuelve al depósito y sale otra vez al día siguiente. Y si después de tres intentos nadie la recibe, no sigue dando vueltas para siempre: va a un estante aparte, el de «no entregadas», donde alguien la revisa a mano.

Reintentar es la respuesta correcta para un fallo pasajero: el servidor de correo tardó, la base estaba ocupada. Pero hay mensajes que fallan **siempre**: un JSON mal formado, un pedido que no existe, un campo con un valor imposible. Se les dice **mensajes venenosos** (*poison messages*), y si se reencolan sin límite, el consumidor se pasa la vida reintentándolos y la cola se atasca detrás. La salida es una **cola de mensajes muertos** (*dead letter queue*, *DLQ*): después de cierto número de entregas fallidas, el mensaje se aparta a otra cola, con cabeceras que dicen de dónde vino y por qué falló, para que una persona o un proceso lo revise.

En el broker del proyecto, el ciclo completo cabe en dos métodos:

```
def rechazar(self, entrega, motivo=""):
    m, c = entrega.mensaje, self.colas[entrega.cola]
    if m.entregas >= c.max_intentos and c.cola_muertos:
        m.cabeceras["x-motivo"] = motivo
        self.colas[c.cola_muertos].listos.append(m)      # a la cola de muertos
        return c.cola_muertos
    c.listos.appendleft(m)                                # vuelve a la cola
    return c.nombre
```

*Diagrama: **La vida de un mensaje en una cola.** Un diagrama de estados de izquierda a derecha. «En cola» pasa a «Entregado, sin confirmar» con la flecha `recibir` (entregas + 1). Desde ahí salen tres flechas: `ack` en verde lleva a «Borrado»; `nack` o «el consumidor se cae» en naranja vuelve a «En cola», rotulada «reentregado = sí»; y «nack con entregas ≥ 3» lleva a «Cola de muertos», con las cabeceras `x-motivo` y `x-cola-original`. Debajo, una línea de tiempo del mensaje `e59521-creado` en la demo: intento 1 falla, intento 2 falla, intento 3 falla, a `notificaciones.muertos`. Abajo, una nota: en Kafka no hay un estado «sin confirmar» por mensaje; el consumidor confirma un desplazamiento, y los reintentos y la cola de muertos los arma el propio consumidor con tópicos aparte.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-5))

En RabbitMQ, la cola de muertos se arma con un **intercambio de mensajes muertos** (*dead letter exchange*, *DLX*), declarado como argumento de la cola, y las colas quorum cuentan las entregas de cada mensaje y aplican un **límite de entregas** (*delivery limit*). En Kafka, que no tiene estado por mensaje, el patrón es del consumidor: si un mensaje falla, lo publica en un tópico de reintento (`pedidos.reintento`), confirma y sigue; otro consumidor lee el tópico de reintento más tarde, y si vuelve a fallar, lo publica en `pedidos.muertos`. Frameworks como Spring Kafka traen ese patrón armado.

Una cola de muertos que nadie mira es un basurero. Lo mínimo es una alarma cuando recibe algo, una forma de inspeccionar cada mensaje con su motivo y una herramienta para devolverlo a la cola original una vez corregida la causa. Y conviene espaciar los reintentos: reintentar tres veces en el mismo segundo no le da tiempo al servidor de correo de volver. Los reintentos con espera exponencial están en el capítulo 22.

> **Laboratorio interactivo: Un consumidor que falla: el mensaje vuelve, se reintenta y termina en la cola de muertos**
>
> Elige qué tipo de fallo tiene el consumidor de `notificaciones` (ninguno, pasajero en el primer intento, o permanente: un mensaje venenoso) y el máximo de intentos con el deslizador. Avanza paso a paso y mira por qué estado pasa cada mensaje: en cola, sin confirmar, confirmado, reentregado o en la cola de muertos, con las cabeceras que lleva. Después marca «sin cola de muertos» y mira qué le pasa a la cola detrás del mensaje venenoso.
>
> Cuatro mensajes en la cola `notificaciones.eventos` del broker en memoria del proyecto (simulado). Cada «Paso» es una entrega: el consumidor recibe el primer mensaje, lo procesa y lo confirma (ack) o lo rechaza (nack). Mismo comportamiento que `BrokerColas.procesar`.
>
> Se usa en la página: https://aaramirez.github.io/backend/20-mensajeria.html#20-lab-2

## Al menos una vez, a lo sumo una vez y exactamente una vez

Con confirmaciones de por medio, siempre hay un momento incómodo: el consumidor hizo su trabajo, pero todavía no confirmó. Si se cae justo ahí, el broker no tiene cómo saber si el trabajo se hizo. De esa ventana salen las tres **garantías de entrega** (*delivery guarantees*), que en el fondo son tres respuestas a la pregunta «¿cuándo confirmo?».

**A lo sumo una vez** (*at-most-once*): el consumidor confirma **antes** de procesar. Si se cae después de confirmar y antes de terminar, el mensaje se pierde: nadie lo vuelve a entregar. Sirve cuando perder alguno no importa: una métrica, una posición de GPS que se reemplaza a los dos segundos.

**Al menos una vez** (*at-least-once*): el consumidor confirma **después** de procesar. Si se cae después de terminar y antes de confirmar, el mensaje vuelve y se procesa otra vez: un duplicado. Nunca se pierde nada. Es lo que usan casi todos los sistemas, y es lo que hace el broker del proyecto por defecto.

**Exactamente una vez** (*exactly-once*): cada mensaje tiene efecto una sola vez, aunque haya caídas. Entre dos sistemas que no comparten una transacción, no se puede lograr solo con el broker: es un primo del **problema de los dos generales** (*two generals' problem*), que muestra que dos partes que se comunican por un canal que puede perder mensajes nunca pueden estar seguras de haberse puesto de acuerdo. Lo que sí se logra es el **efecto** de exactamente una vez: entrega al menos una vez y un **consumidor idempotente** (*idempotent consumer*), que reconoce un mensaje que ya procesó y no repite su efecto. Kafka ofrece exactamente una vez desde 2017 **dentro de su propio mundo**, con productores idempotentes y transacciones que escriben el resultado y confirman el desplazamiento juntos; hacia afuera (una base, un correo, Pasarela Ejemplo), vuelve a ser al menos una vez más idempotencia.

*Diagrama: **Cuándo se confirma, y qué pasa si el consumidor se cae.** Tres filas, una por garantía, con la misma línea de tiempo: recibir el mensaje del pago 04, procesar (enviar el correo), confirmar, y un rayo naranja que marca la caída. Fila 1, a lo sumo una vez: confirmar va antes de procesar y el rayo cae entre los dos; resultado: el correo del pago 04 nunca sale (perdido). Fila 2, al menos una vez: confirmar va después y el rayo cae entre procesar y confirmar; el mensaje vuelve y el correo sale dos veces (duplicado). Fila 3, al menos una vez con consumidor idempotente: igual que la fila 2, pero al volver el mensaje el consumidor encuentra su identificador en la tabla de procesados y solo confirma; resultado: un correo. A la derecha de cada fila, la cuenta de `garantias.py`: perdidos, duplicados.* ([ver el diagrama](https://aaramirez.github.io/backend/20-mensajeria.html#20-diagrama-6))

La conclusión práctica del capítulo es una regla de diseño: **todo consumidor de un sistema al menos una vez tiene que ser idempotente**. Para eso cada mensaje necesita un identificador único que viaje con él (el `id` del sobre, más abajo), y el consumidor necesita recordar cuáles procesó, en el mismo lugar y en la misma transacción que su efecto. Es la misma idea de la cabecera `Idempotency-Key` del capítulo 16, aplicada a mensajes, y el capítulo 21 la construye completa con SQLite: el receptor idempotente.

### Práctica (en la terminal): Tres garantías de entrega y un esquema que cambia sin romper

Vas a correr la simulación de las tres garantías con un consumidor que se cae en el cuarto de diez pagos, y después las pruebas de los esquemas. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap20_mensajeria.garantias
python -m pytest cap20_mensajeria -v -k "garantias or campo or sobre"
```

1. Compara las tres líneas de la primera salida: qué pago se perdió y cuál se duplicó.
2. Abre `cap20_mensajeria/garantias.py` y busca dónde se llama a `broker.confirmar(e)` en cada modo.
3. En `cap20_mensajeria/esquemas.py`, mira `PEDIDO_CREADO_V2` y `PEDIDO_CREADO_ROTO`.

**Qué observar:** confirmar antes pierde el pago 04; confirmar después lo duplica; y confirmar después con un consumidor que recuerda los identificadores no pierde ni duplica nada. Las pruebas seleccionadas pasan (`4 passed`): agregar el campo opcional `canal` con un valor por defecto es compatible en los dos sentidos, y renombrar `total` a `monto` rompe en los dos, porque un lector viejo ya no encuentra un campo requerido.

## El orden de los mensajes y la clave de partición

El orden importa más de lo que parece. Si `envios` recibe `pedido.cancelado` antes que `pedido.creado` del mismo pedido, puede crear un envío para un pedido que ya no existe. Si `notificaciones` recibe `pago.reembolsado` antes que `pago.aprobado`, Renata lee los correos al revés.

La garantía que dan los brokers es más chica de lo que uno quisiera: **orden dentro de una partición o de una cola, nunca entre ellas**. Y aun dentro de una cola, el orden se pierde en cuanto hay varios consumidores que compiten: si el consumidor A toma el mensaje 1 y el B el 2, el 2 puede terminar primero. Y se pierde con los reintentos: un mensaje que falla y vuelve a la cola queda detrás de otros que ya pasaron.

La salida es no pedir orden global, que es caro y casi nunca hace falta, sino **orden por entidad**: que todos los eventos de un mismo pedido vayan en orden, aunque los de pedidos distintos se mezclen. En Kafka eso se consigue con la **clave de partición** (*partition key*): con `pedidoId` como clave, el particionador por defecto del cliente Java de Kafka calcula `murmur2(clave) % particiones` (otros clientes usan otro *hash*, pero la idea es la misma), y todos los eventos del pedido 59521 caen en la partición 1, donde un solo consumidor del grupo los lee en el orden en que se escribieron. La misma clave que usa [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html) para su tablero, por la misma razón. En RabbitMQ, la opción equivalente es una cola con un **consumidor activo único** (*single active consumer*), o repartir los pedidos en varias colas según su número.

Elegir la clave es una decisión de diseño con dos riesgos. Si es demasiado gruesa (por ejemplo, la ciudad), una partición recibe casi todo y se vuelve una **partición caliente** (*hot partition*): si una ciudad concentra buena parte de los pedidos, el consumidor de su partición no da abasto mientras los otros esperan. Si es demasiado fina, puede romper el orden que se necesitaba: con el `pagoId` como clave, un pago rechazado y el segundo intento, ya aprobado, del mismo pedido son pagos distintos: pueden caer en particiones distintas y leerse en otro orden. Y cambiar el número de particiones cambia el resultado del módulo: las claves se reparten de otra manera y, durante el cambio, el orden por clave se rompe.

## Esquemas de mensajes y su evolución

Un mensaje es un contrato entre servicios que no se conocen y que se despliegan en días distintos. Si `pedidos` cambia la forma de `pedido.creado` y `notificaciones` sigue leyendo la vieja, el fallo no aparece al desplegar: aparece en la cola de muertos, horas después.

El primer acuerdo es el **sobre** (*envelope*): unos pocos campos fijos que todo mensaje lleva, y adentro los datos. El del proyecto sigue la idea de **CloudEvents**, la especificación de la CNCF que estandariza esos campos:

```
{"id": "e59521-creado", "tipo": "pedido.creado", "version": 2, "fuente": "pedidos",
 "ocurridoEn": "2026-10-14T19:32:05-05:00",
 "datos": {"pedidoId": 59521, "clienteId": 1042, "total": {"monto": "173.70", "moneda": "USD"}, "canal": "web"}}
```

El `id` es lo que usa el consumidor idempotente, el `tipo` es lo que enruta, la `version` dice qué forma tienen los datos, y la hora va en ISO 8601 con zona, como en la API. El JSON va en `camelCase` y el dinero en texto decimal, igual que en los lineamientos del capítulo 14: los mensajes también son una API.

El segundo acuerdo es cómo cambian los datos sin romper. Hay dos direcciones, y los **registros de esquemas** (*schema registry*), como el de Confluent para Kafka o el de AWS Glue, las nombran así:

- **Compatible hacia atrás** (*backward compatible*): un consumidor con el esquema **nuevo** puede leer mensajes escritos con el **viejo**. Permite actualizar primero a los consumidores.
- **Compatible hacia adelante** (*forward compatible*): un consumidor con el esquema **viejo** puede leer mensajes escritos con el **nuevo**. Permite actualizar primero al productor.
- **Compatibilidad completa** (*full*): las dos a la vez.

Las reglas que salen de ahí son pocas. Agregar un campo **opcional y con valor por defecto** es compatible en los dos sentidos: es lo que hace la versión 2 de `pedido.creado` con `canal`, que vale `"web"` si no viene. Quitar un campo requerido o renombrarlo rompe: para un lector viejo, `total` simplemente desapareció. Cambiar el tipo de un campo rompe. Y del lado del consumidor, conviene ser un **lector tolerante** (*tolerant reader*, el nombre que le dio Martin Fowler): tomar los campos que conoce, ignorar los que no conoce y no fallar por un campo nuevo.

Los formatos con esquema hacen cumplir estas reglas con herramientas. **Avro**, muy usado con Kafka, guarda el esquema en el registro y el mensaje solo lleva su número. **Protocol Buffers**, el del capítulo 19, tiene sus etiquetas numeradas que no se reutilizan. **JSON Schema** describe JSON. Y para documentar qué mensajes publica cada servicio existe **AsyncAPI**, que hace con los mensajes lo que OpenAPI hace con las rutas HTTP.

> **En la práctica.** **Lo que se vigila en un sistema con mensajes.** Cuando la tienda empezó a usar mensajes, el tablero de operación de Diego cambió. Ya no basta con mirar si los servicios responden: hay que mirar la **profundidad** de cada cola (cuántos mensajes esperan) y, en Kafka, el **atraso** (*consumer lag*) de cada grupo, cuántos mensajes le faltan por confirmar en cada partición. Una cola que crece sin parar es un consumidor caído o lento, aunque nadie vea un error. La cola de muertos tiene una alarma propia: cualquier mensaje que llega ahí es un caso que alguien tiene que mirar. La retención de Kafka se fija pensando en el peor fin de semana: si un consumidor puede estar caído tres días, la retención tiene que ser mayor. Y cada mensaje lleva su `id` y, en las cabeceras, el `traceId` de la petición que lo originó, para que una búsqueda en el registro muestre el recorrido completo de un pedido entre servicios. Cómo se arma esa observabilidad en producción está en [DevOps](https://aaramirez.github.io/devops/temario.html).

## Lo que te llevas

**Comunicación asíncrona con entrega al menos una vez y consumidores idempotentes.** Una llamada acopla en el tiempo: si el servidor de correo se cae, el pedido falla. Un mensaje dejado en un broker desacopla: el productor sigue y el consumidor lee cuando puede. Las colas punto a punto reparten trabajo entre consumidores que compiten, y publicar/suscribir le da a cada servicio su copia; RabbitMQ las arma con intercambios, colas y enlaces, y Kafka con un registro particionado que no borra al leer y grupos de consumidores que se reparten las particiones. Las confirmaciones deciden la garantía: confirmar antes pierde, confirmar después duplica, y el efecto de exactamente una vez sale de entregar al menos una vez a un consumidor idempotente. Los mensajes venenosos van a la cola de muertos después de unos pocos intentos. El orden solo existe dentro de una partición, y la clave `pedidoId` lo da por pedido. Y los mensajes son un contrato: un sobre con `id`, tipo y versión, y cambios compatibles hacia atrás y hacia adelante. En el capítulo siguiente, esos mensajes coordinan un pedido completo entre servicios.

## Pruébate

### Pruébate

- **¿Qué es el acoplamiento temporal y por qué la mensajería lo elimina?**
  Respuesta: Es que dos servicios tengan que estar vivos y rápidos al mismo tiempo para que una operación funcione. Con un mensaje, el productor lo deja en el broker y sigue; el consumidor lo procesa cuando puede, aunque en ese momento esté caído.
- **¿En qué se diferencian una cola punto a punto y publicar/suscribir?**
  Respuesta: En la cola punto a punto, cada mensaje lo procesa un solo consumidor, y varios consumidores se reparten el trabajo. En publicar/suscribir, cada suscriptor recibe su propia copia de cada mensaje.
- **En la tienda, ¿por qué `pago.aprobado` llega a `notificaciones.eventos` y no a `inventario.pedidos`?**
  Respuesta: Porque el intercambio `tienda` es de tipo topic: la cola de inventario está enlazada con `pedido.*`, que solo acepta claves que empiezan con `pedido.`, y la de notificaciones con `#`, que acepta todas.
- **¿Por qué un cuarto consumidor en un grupo que lee un tópico de tres particiones se queda sin trabajo?**
  Respuesta: Porque dentro de un grupo cada partición la lee un solo consumidor. Con tres particiones, tres consumidores ya las tienen todas; las particiones son el techo de paralelismo del grupo.
- **¿Qué garantía da confirmar después de procesar, y qué tiene que hacer el consumidor para que eso no duplique efectos?**
  Respuesta: Al menos una vez: si se cae entre procesar y confirmar, el mensaje vuelve y se procesa otra vez. El consumidor tiene que ser idempotente: guardar el identificador de cada mensaje procesado, en la misma transacción que su efecto, y no repetirlo.
- **¿Por qué agregar el campo `canal` con valor por defecto no rompe a nadie, y renombrar `total` sí?**
  Respuesta: Un lector nuevo rellena `canal` con el defecto si un mensaje viejo no lo trae, y un lector viejo ignora el campo que no conoce. Al renombrar `total`, los lectores viejos buscan un campo requerido que ya no viene y fallan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el *prefetch* (`basic.qos`) de RabbitMQ y por qué un valor muy alto reparte mal el trabajo entre consumidores?
   Pista: busca «RabbitMQ consumer prefetch».
2. ¿Cómo replica Kafka cada partición entre brokers, y qué significan el líder, las réplicas sincronizadas (ISR) y `acks=all`?
   Pista: busca «Kafka replication ISR acks».
3. ¿Qué es la compactación de registro (*log compaction*) de Kafka y para qué sirve un tópico compactado?
   Pista: busca «Kafka log compaction».
4. ¿Qué es KRaft y por qué Kafka dejó de necesitar ZooKeeper?
   Pista: busca «Kafka KRaft ZooKeeper removal».
5. ¿En qué se diferencian las colas FIFO de Amazon SQS de las estándar, y qué es su identificador de grupo de mensajes?
   Pista: busca «SQS FIFO message group ID».

## Para saber más

### Para saber más

- [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts) · la explicación oficial de RabbitMQ sobre intercambios, colas, enlaces y confirmaciones, en inglés
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) · la documentación de RabbitMQ sobre las colas de mensajes muertos y sus cabeceras, en inglés
- [Apache Kafka documentation](https://kafka.apache.org/documentation/) · la documentación oficial: tópicos, particiones, grupos de consumidores y semántica de entrega, en inglés
- [Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) · los modos de compatibilidad hacia atrás, hacia adelante y completa de un registro de esquemas, en inglés
- [CloudEvents](https://cloudevents.io/) · la especificación de la CNCF para el sobre de los eventos, en inglés

---

# Patrones de integración empresarial

*Con mensajes entre servicios aparecen problemas que se repiten en todas las empresas: a qué cola mandar cada mensaje, cómo traducir el formato de otro sistema, cómo juntar respuestas sueltas, cómo completar un pedido que toca tres bases de datos sin un COMMIT común y cómo guardar y publicar sin perder ni duplicar. Este capítulo usa el catálogo de Hohpe y Woolf para nombrarlos y construye con el pedido 60234 de Renata una saga orquestada y otra coreografiada con sus compensaciones, un outbox transaccional en SQLite y un receptor idempotente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/21-patrones-de-integracion.html.

## El catálogo EIP: un lenguaje para dibujar integraciones

En el capítulo anterior, los servicios de Tienda Ejemplo empezaron a dejarse mensajes. Al poco tiempo, las reuniones de Diego Paz con el equipo se llenaron de frases como «el mensaje del pago se va a una cola u otra según el método», «hay que convertir lo que manda Pasarela Ejemplo a nuestro formato» o «inventario responde línea por línea y alguien tiene que juntar las respuestas». Cada uno dibujaba esas ideas en la pizarra a su manera, con cajas y flechas distintas, y la mitad de la reunión se iba en entender el dibujo del otro.

> **Imagínalo así.** Los electricistas no dibujan una instalación con palabras: usan un plano con símbolos que todos conocen (un círculo con una cruz es un foco, dos rayitas paralelas son un enchufe). Cualquier electricista lee el plano de otro sin preguntar. Los patrones de integración son ese plano para los sistemas que se pasan mensajes: un nombre y un símbolo para cada pieza que aparece una y otra vez.

Ese plano existe desde 2003. Gregor Hohpe y Bobby Woolf publicaron *Enterprise Integration Patterns*, un catálogo de 65 **patrones de integración empresarial** (*enterprise integration patterns*, EIP) con su nombre, el problema que resuelven, cómo funcionan y un ícono para dibujarlos. Muchos ya aparecieron en el curso sin su nombre de catálogo: el **canal punto a punto** (*point-to-point channel*) y el **canal de publicar/suscribir** (*publish-subscribe channel*) son las dos formas de repartir del capítulo 20; el **canal de mensajes muertos** (*dead letter channel*) es la cola de muertos; la **entrega garantizada** (*guaranteed delivery*) es el mensaje que el broker guarda hasta que alguien lo confirma.

El catálogo se escribió antes de que existieran Kafka o los microservicios, y sigue vigente porque describe problemas, no productos. Hay herramientas que lo implementan casi al pie de la letra: **Apache Camel**, cuyo lenguaje de rutas usa los nombres del libro (`choice()` para el enrutador, `aggregate()` para el agregador), y **Spring Integration** en Java; en la nube, servicios como Amazon EventBridge o Azure Logic Apps arman enrutadores y traductores sin código. Todos son ejemplos públicos; el vocabulario es el mismo.

*Diagrama: **El flujo de un pago de la tienda dibujado con patrones EIP.** De izquierda a derecha: `pedidos` deja un mensaje de pago en un canal (un tubo); un enrutador basado en contenido (un rombo con tres salidas) lo envía a `pagos.tarjeta`, `pagos.transferencia` o `pagos.billetera` según el campo `metodo`, y lo que no reconoce, a `pagos.invalidos` (el canal de mensajes inválidos, en naranja). Desde `pagos.tarjeta`, el servicio `pagos` llama a Pasarela Ejemplo, y su respuesta pasa por un traductor (un rectángulo con dos formatos: `{"status": "APPROVED", "amount_cents": 9080}` entra, `{"estado": "aprobado", "monto": {"monto": "90.80"}}` sale). Abajo, en otra fila, inventario responde línea por línea al agregador (un embudo), que espera las dos líneas del pedido 60234 y publica una sola respuesta. Cada símbolo lleva debajo su nombre en el catálogo.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-1))

## Canal, enrutador basado en contenido, traductor y agregador

Cuatro patrones alcanzan para la mayoría de las integraciones de la tienda. El proyecto los tiene en `eip.py`, sobre el broker en memoria del capítulo 20.

Un **canal** (*message channel*) es el tubo por el que viaja un mensaje: una cola o un tópico con nombre. La decisión importante no es técnica sino de diseño: **un canal por tipo de mensaje**, con un nombre que diga qué lleva (`pagos.tarjeta`, `notificaciones.eventos`). Mezclar tipos en un canal obliga a cada consumidor a mirar todo para encontrar lo suyo.

Un **enrutador basado en contenido** (*content-based router*) mira un campo del mensaje y decide a qué canal mandarlo. En la tienda, los pagos con tarjeta, transferencia y billetera los procesan consumidores distintos, porque cada medio habla con un sistema distinto:

```
CANALES_DE_PAGO = {"tarjeta": "pagos.tarjeta", "transferencia": "pagos.transferencia",
                   "billetera": "pagos.billetera"}

def enrutar_pago(broker, mensaje):
    canal = CANALES_DE_PAGO.get(mensaje.get("metodo"), "pagos.invalidos")
    broker.publicar("", canal, mensaje)
    return canal
```

La última opción importa tanto como las otras: lo que el enrutador no reconoce (un pago con `cheque`, un campo vacío) no se descarta en silencio ni se manda a cualquier lado, sino al **canal de mensajes inválidos** (*invalid message channel*), donde alguien lo revisa. En RabbitMQ, un intercambio `direct` con un enlace por método hace este trabajo sin código; el patrón existe igual.

Un **traductor** (*message translator*) convierte un mensaje del formato de un sistema al de otro. Pasarela Ejemplo, la pasarela de pagos ficticia de la tienda, responde a su manera: nombres en `snake_case`, montos en centavos y estados en inglés. La tienda no deja que ese formato se filtre hacia adentro:

```
def traducir_respuesta_pasarela(r):
    centavos = Decimal(r["amount_cents"])
    return {"referenciaPasarela": r["txn_id"], "pedidoId": int(r["merchant_reference"]),
            "estado": {"APPROVED": "aprobado", "DECLINED": "rechazado"}[r["status"]],
            "monto": {"monto": str((centavos / 100).quantize(Decimal("0.01"))), "moneda": r["currency"]}}
```

Con 9080 centavos sale `{"monto": "90.80", "moneda": "USD"}`, el dinero de los lineamientos, en texto decimal. Si mañana la tienda agrega otra pasarela, se escribe otro traductor y el resto de los servicios no se entera. Cuando muchos sistemas se traducen a un mismo formato interno, ese formato tiene nombre en el catálogo: **modelo de datos canónico** (*canonical data model*). Y la idea, vista desde el diseño del dominio, es la **capa anticorrupción** (*anti-corruption layer*) del DDD estratégico del capítulo 5.

Un **agregador** (*aggregator*) junta varios mensajes relacionados y publica uno solo cuando el conjunto está completo. Para reservar el pedido 60234, inventario revisa cada línea por separado (puede que cada producto esté en una bodega distinta) y responde una por línea. Alguien tiene que juntar esas respuestas y decir «el pedido está reservado» o «falta stock». El agregador necesita tres decisiones: con qué **identificador de correlación** (*correlation identifier*) sabe que dos mensajes son del mismo conjunto (aquí, el `pedidoId`), cuándo el conjunto está **completo** (cuando llegaron las dos líneas, o cuando pasó cierto tiempo) y qué hace con los **duplicados** y los **tardíos**. En el proyecto, una respuesta repetida de la línea 1 pisa a la anterior en lugar de contar dos veces, y una que llega después de cerrar el conjunto se ignora. Son las mismas preguntas del capítulo anterior: en un sistema al menos una vez, todo lo que recibe mensajes tiene que tolerar repetidos.

### Práctica (en la terminal): Un enrutador, un traductor y un agregador con el pedido 60234

Vas a correr los tres patrones sobre el pedido nuevo de Renata, el 60234 (una cafetera y una olla, 90,80 USD). Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado; este capítulo no necesita bibliotecas extra. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.eip
```

1. En el enrutador, mira a qué canal va el pago con `cheque`.
2. En el traductor, compara campo por campo la respuesta de Pasarela Ejemplo con la versión de la tienda.
3. En el agregador, cuenta cuántas respuestas llegan y cuándo aparece el resultado.

**Qué observar:** el pago con `cheque` termina en `pagos.invalidos`, no se pierde. El traductor convierte `amount_cents: 9080` en `{"monto": "90.80", "moneda": "USD"}` y `APPROVED` en `aprobado`. El agregador recibe tres mensajes, dos de ellos repetidos de la línea 1, y solo publica al llegar la línea 2: `{'pedidoId': 60234, 'reservado': True, 'lineas': {1: True, 2: True}}`. El repetido no cuenta como una línea más.

## Transacciones que cruzan servicios: por qué no hay un `COMMIT` global

Cuando todo vivía en el monolito, crear un pedido era una transacción: reservar el stock, registrar el cobro y programar el envío, todo entre un `BEGIN` y un `COMMIT`. Si algo fallaba, un `ROLLBACK` deshacía todo, y nadie veía nunca un pedido a medias. Esa es la promesa de las transacciones **ACID** (*atomicity, consistency, isolation, durability*: atomicidad, consistencia, aislamiento y durabilidad), cuya teoría está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

Al partir la tienda en servicios, esa promesa se rompe por una regla del capítulo 6: **cada servicio es dueño de sus datos**. `inventario` tiene su base, `pagos` la suya y `envios` la suya, y nadie escribe en la base de otro. Reservar, cobrar y programar el envío son ahora tres transacciones en tres bases, y no hay un `COMMIT` que abarque las tres. Si el cobro sale bien y la creación del envío falla, el cobro ya está confirmado en la base de `pagos`. Además, el cobro de verdad lo hace Pasarela Ejemplo, un sistema de otra empresa, que no participa de ninguna transacción de la tienda.

Existe un protocolo para coordinar varias bases en una sola transacción: el **compromiso en dos fases** (*two-phase commit*, 2PC), que el estándar **XA** define para bases de datos y brokers. Un coordinador pregunta a todos «¿pueden confirmar?» (fase de preparación), y solo si todos dicen que sí les ordena confirmar (fase de compromiso). Funciona, y se usa dentro de algunas bases distribuidas, pero entre servicios casi nadie lo usa, por tres razones: mientras el coordinador decide, cada participante tiene sus filas **bloqueadas**, y si el coordinador se cae en el medio, quedan bloqueadas hasta que vuelva; todos tienen que estar vivos a la vez, que es justo el acoplamiento temporal que la mensajería quería quitar; y la mayoría de los participantes reales (una API HTTP, Pasarela Ejemplo, un broker como Kafka hacia afuera) no hablan XA.

*Diagrama: **Tres bases y ningún COMMIT común.** A la izquierda, el monolito: una sola base con tres tablas (stock, cobros, envíos) dentro de un recuadro `BEGIN … COMMIT`; si la tercera escritura falla, `ROLLBACK` deshace las tres. A la derecha, los servicios: tres bases separadas (`inventario`, `pagos`, `envios`), cada una con su propio `COMMIT` ya hecho, y la tercera con una cruz naranja. Entre ellas, un coordinador 2PC tachado, con tres notas: «bloquea filas mientras decide», «si se cae, todos esperan», «Pasarela Ejemplo no habla XA». Abajo, la salida que propone el capítulo: una saga, una secuencia de transacciones locales con una compensación para cada una.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-2))

La salida que usan los sistemas distribuidos acepta lo que 2PC intentaba evitar: durante un rato, el sistema está **a medias**. El stock ya se reservó y el cobro todavía no; o el cobro ya salió y el envío falló. Lo que se garantiza no es que nadie vea el estado intermedio, sino que el sistema **siempre termina** en un estado coherente: o todo hecho, o todo deshecho. A eso se le llama **consistencia eventual** (*eventual consistency*), y el patrón que la organiza es la saga.

## Saga orquestada y saga coreografiada

La palabra viene de un artículo de 1987. Hector García-Molina y Kenneth Salem, en Princeton, buscaban cómo manejar **transacciones de larga duración** (*long-lived transactions*) en una base de datos sin bloquearla horas: propusieron partir la transacción en una secuencia de transacciones cortas, T1, T2… Tn, cada una con una **transacción compensatoria** C1, C2… que deshace su efecto. La garantía de una **saga** (*saga*) es que se ejecuta T1… Tn completa o, si falla en el paso j, se ejecutan las compensaciones de los pasos ya hechos en orden inverso. Treinta años después, la misma idea resolvió el problema de las transacciones entre microservicios.

La saga del pedido 60234 tiene tres pasos, cada uno en su servicio y con su compensación:

| Paso | Servicio | Acción | Compensación |
|---|---|---|---|
| 1 | `inventario` | reservar la cafetera y la olla | liberar la reserva |
| 2 | `pagos` | cobrar 90,80 USD con Pasarela Ejemplo | reembolsar |
| 3 | `envios` | crear el envío a Quito | cancelar el envío |

Hay dos maneras de coordinarla. En la **saga orquestada** (*orchestrated saga*), un **orquestador** (*orchestrator*) sabe la receta completa: llama al paso 1, espera, llama al paso 2, espera, y así. Si un paso falla, el orquestador ejecuta las compensaciones de los pasos que ya se hicieron, en orden inverso. En el catálogo EIP, ese papel se llama **gestor de procesos** (*process manager*). En la tienda, el orquestador vive dentro de `pedidos`:

```
pasos = [("inventario.reservar", t.inventario.reservar, "inventario.liberar", t.inventario.liberar),
         ("pagos.cobrar", t.pagos.cobrar, "pagos.reembolsar", t.pagos.reembolsar),
         ("envios.crear", t.envios.crear, "envios.cancelar", t.envios.cancelar)]
hechos = []
for nombre, accion, nombre_comp, compensar in pasos:
    try:
        accion(pedido)
    except PasoFallido:
        for _, comp in reversed(hechos):
            comp(pedido)
        pedido.estado = "cancelado"
        return
    hechos.append((nombre_comp, compensar))
```

*Diagrama: **La saga orquestada del pedido 60234, cuando falla el envío.** Cinco participantes arriba: el orquestador (dentro de `pedidos`), `inventario`, `pagos`, Pasarela Ejemplo y `envios`. El tiempo corre hacia abajo. ① El orquestador pide `reservar` a inventario: ok, stock de la olla de 3 a 2. ② Pide `cobrar` a pagos, que cobra en Pasarela Ejemplo: aprobado; el pedido pasa a `pagado`. ③ Pide `crear` a envios: falla, «envios no responde» (cruz naranja). Desde aquí las flechas son naranjas y van hacia la izquierda: ④ `reembolsar` a pagos, que reembolsa en Pasarela Ejemplo (el pago queda `reembolsado`); ⑤ `liberar` a inventario (el stock vuelve a 3). ⑥ El pedido queda `cancelado`. A la derecha, la barra con la regla: las compensaciones van en orden inverso y solo para los pasos que se hicieron.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-3))

En la **saga coreografiada** (*choreographed saga*) no hay director: cada servicio escucha eventos y publica los suyos, y la saga avanza sola, como una coreografía en la que cada bailarín sabe qué hacer cuando ve el paso del otro. `pedidos` publica `pedido.creado`; `inventario` lo escucha, reserva y publica `inventario.reservado`; `pagos` lo escucha, cobra y publica `pago.aprobado`; `envios` lo escucha, crea el envío y publica `envio.creado`; `pedidos` lo escucha y marca el pedido. Si `envios` falla, publica `envio.fallido`, y cada servicio que hizo algo lo escucha y compensa lo suyo: `pagos` reembolsa e `inventario` libera.

*Diagrama: **La saga coreografiada: nadie manda, todos escuchan.** En el centro, el intercambio `tienda` del broker. Alrededor, los cuatro servicios con sus colores. Las flechas verdes muestran el camino feliz, numerado: ① `pedidos` publica `pedido.creado`; ② `inventario` publica `inventario.reservado`; ③ `pagos` publica `pago.aprobado`; ④ `envios` publica `envio.creado`; ⑤ `pedidos` marca el pedido. Las flechas naranjas, punteadas, muestran las compensaciones: `inventario.sin-stock` lleva a `pedidos` a cancelar; `pago.rechazado` lleva a `inventario` a liberar; `envio.fallido` lleva a `pagos` a reembolsar y a `inventario` a liberar. A un costado, la lista de suscripciones de cada servicio, la misma de `saga.py`.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-4))

Los dos estilos llegan al mismo estado final. Las pruebas del proyecto lo comprueban para las cuatro situaciones posibles: sin falla, sin stock, tarjeta rechazada y envíos caído. Lo que cambia es dónde vive la receta y qué se gana o se pierde:

|  | Orquestada | Coreografiada |
|---|---|---|
| Dónde está la receta | en un solo lugar, el orquestador | repartida entre los servicios |
| Ver en qué paso va un pedido | se pregunta al orquestador | hay que reconstruirlo desde los eventos |
| Agregar un paso | se cambia el orquestador | se suscribe un servicio nuevo, sin tocar a los demás |
| Riesgo | el orquestador concentra lógica y puede volverse un monolito | ciclos de eventos difíciles de seguir, y nadie ve el todo |
| Conviene | sagas largas, con muchas reglas y que alguien tiene que poder auditar | sagas cortas, de dos o tres pasos, entre servicios muy independientes |

Para sagas largas, muchos equipos no escriben el orquestador a mano, porque tiene que sobrevivir a sus propias caídas: guardar en una base en qué paso va cada saga y retomarla al reiniciar. Para eso existen motores de **flujos de trabajo durables** (*durable workflows*), como Temporal, Camunda o AWS Step Functions, que guardan el estado de cada paso y reintentan solos. Son ejemplos públicos; la saga que dibujan es la misma de la tabla.

## Compensaciones: deshacer con otra acción

Una compensación no es un `ROLLBACK`. El `ROLLBACK` de una base hace como si la transacción nunca hubiera existido; una compensación es **otra acción**, de negocio, que deja el sistema en un estado equivalente al de antes, pero con la historia a la vista.

> **Imagínalo así.** Si en una tienda física te cobran de más, la cajera no puede «des-cobrarte»: el cobro ya está en el sistema del banco y en tu estado de cuenta. Lo que hace es una devolución, que aparece como otra línea. Al final quedas con la misma plata, pero las dos líneas existen. Así son las compensaciones: no se borra el pasado, se agrega un hecho que lo contrarresta.

Por eso, en la tienda, la compensación de cobrar no borra el pago: lo **reembolsa**, y el pago queda en estado `reembolsado`, uno de los estados que la tienda ya tenía. Renata ve en su tarjeta el cobro y la devolución, y la tienda conserva el registro de los dos para la contabilidad. Las compensaciones tienen cuatro reglas que salen de esa idea:

- **Van en orden inverso** y solo para los pasos que se hicieron. Si falló el cobro, se libera el inventario y no se reembolsa nada, porque no hubo cobro: el pago queda `rechazado`.
- **No pueden fallar para siempre.** Una compensación que falla se reintenta hasta que funcione; si no hay forma, termina en manos de una persona. Una saga que no puede compensar deja el sistema a medias, que es justo lo que quería evitar.
- **Tienen que ser idempotentes**, porque se reintentan. En el proyecto, `liberar` dos veces no suma stock de más: la segunda vez ya no hay reserva que liberar. Y `reembolsar` solo reembolsa un pago `aprobado`, así que repetirlo no devuelve el dinero dos veces.
- **Algunas acciones no se pueden compensar.** Un correo enviado no se «des-envía»; un paquete que ya salió del depósito no vuelve con una llamada. Por eso esos pasos van **al final** de la saga, cuando ya no puede fallar nada que obligue a deshacerlos. Chris Richardson, que popularizó las sagas para microservicios, llama **paso pivote** (*pivot transaction*) al punto de no retorno: antes de él, todo se compensa; después, todo se reintenta hasta que funcione.

Hay un costo que la saga no resuelve sola: la falta de **aislamiento**. Mientras la saga del pedido 60234 está a medias, otro proceso puede ver el stock ya reservado de un pedido que va a terminar cancelado, o leer un pago aprobado que en un segundo será reembolsado. La defensa habitual es un **bloqueo semántico** (*semantic lock*): el pedido queda en un estado que dice «en proceso» (en la tienda, `creado` hasta que la saga termina) y las demás operaciones lo respetan; por ejemplo, no se permite cancelarlo a mano mientras su saga corre.

### Práctica (en la terminal): La saga del pedido 60234 con cada paso que puede fallar

Vas a correr la saga en sus dos estilos, sin falla y con cada uno de los tres pasos fallando, y comparar la bitácora y el estado final. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.saga
python -m pytest cap21_patrones_de_integracion -v -k "saga or orquestada or compensaciones or liberar"
```

1. En el caso «Falla: envios», lee la bitácora orquestada de izquierda a derecha: qué pasos se hicieron y en qué orden se compensaron.
2. Compara el «estado final» de la orquestada y la coreografiada en cada uno de los cuatro casos.
3. En la coreografiada, mira en qué orden aparecen las dos compensaciones del caso «envios».

**Qué observar:** con el envío caído, la orquestada reembolsa y luego libera, en orden inverso, y el pedido termina `cancelado`, con el pago `reembolsado` y el stock de vuelta en 12 y 3. Los dos estilos llegan al mismo estado final en los cuatro casos; las pruebas seleccionadas lo comprueban (`6 passed`). En la coreografiada, el orden entre las dos compensaciones lo decide el orden en que cada servicio atiende su cola, no un director: por eso cada compensación tiene que funcionar sola, sin suponer que la otra ya ocurrió.

> **Laboratorio interactivo: Una saga de pedido (reservar inventario, cobrar, enviar) con compensaciones cuando un paso falla**
>
> Elige el estilo (orquestada o coreografiada) y qué paso falla (ninguno, inventario sin stock, tarjeta rechazada o envíos caído). Avanza paso a paso y mira las flechas entre los servicios, el estado del pedido, del pago, del envío y del stock en cada momento. Después marca «la compensación falla una vez» y mira cómo se reintenta, y «sin compensaciones» para ver en qué estado a medias queda la tienda. Las cifras son las de `saga.py`.
>
> La saga del pedido 60234 de Renata: una «Cafetera modelo A» (`SKU-00040`) y una «Olla modelo E» (`SKU-00061`), 90,80 USD. El stock inicial (12 y 3) es inventado para la simulación. Mismos pasos y mismo estado final que `saga.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-lab-1

## Outbox transaccional: guardar y publicar sin perder mensajes

Hay un problema escondido en todo lo anterior. Cuando `pedidos` crea el pedido 60234, tiene que hacer dos cosas: guardarlo en su base y publicar `pedido.creado` en el broker. Son dos sistemas, y otra vez no hay un `COMMIT` que abarque los dos. Es el problema de la **doble escritura** (*dual write*), y falla de dos maneras según el orden:

- **Guardar y después publicar.** Si el proceso se cae después del `COMMIT` y antes de publicar, el pedido existe pero nadie se entera: inventario no reserva, pagos no cobra, Renata espera un correo que no llega.
- **Publicar y después guardar.** Si se cae después de publicar y antes del `COMMIT`, el evento salió pero el pedido no existe: inventario reserva stock y pagos intenta cobrar un pedido fantasma.

Ningún orden es seguro, y un `try`/`except` no ayuda, porque una caída del proceso no pasa por ningún `except`. La salida es el **outbox transaccional** (*transactional outbox*): el evento no se publica directamente, sino que se **escribe en una tabla** `outbox` de la misma base, dentro de la misma transacción que el pedido. Como es una sola base, ahora sí hay un `COMMIT` que abarca las dos cosas: o quedan el pedido y su evento, o ninguno.

```
conn.execute("BEGIN")
conn.execute("INSERT INTO pedidos VALUES (?, ?, 'creado', ?)", (60234, 1042, "90.80"))
conn.execute("INSERT INTO outbox (mensaje_id, tipo, cuerpo, creado_en) VALUES (?, ?, ?, ?)",
             ("pedido-60234-creado", "pedido.creado", json.dumps(evento), ahora))
conn.execute("COMMIT")
```

Después, un proceso aparte, el **relevo** (*message relay*), lee las filas del outbox que no se publicaron, las publica en el broker en orden y las marca como publicadas. Si el relevo se cae después de publicar y antes de marcar, al reiniciar vuelve a publicar esa fila: un **duplicado**. El outbox cambia «a veces se pierde» por «a veces se repite», que es exactamente la entrega al menos una vez del capítulo 20, y por eso viene siempre acompañado del receptor idempotente de la sección siguiente.

*Diagrama: **El outbox transaccional, de punta a punta.** Arriba, en gris, los dos caminos que fallan sin outbox, cada uno con un rayo naranja entre sus dos escrituras: «guardar y publicar» deja un pedido sin evento; «publicar y guardar» deja un evento sin pedido. Abajo, el camino con outbox, con cuatro participantes: `pedidos`, su base SQLite (con las tablas `pedidos` y `outbox` dentro de un mismo recuadro `BEGIN … COMMIT`), el relevo y el broker. ① `pedidos` inserta el pedido 60234 y su evento en la misma transacción. ② `COMMIT`: los dos o ninguno. ③ El relevo lee `SELECT … WHERE publicado_en IS NULL ORDER BY id`. ④ Publica `pedido.creado` en el broker. ⑤ Marca la fila con `publicado_en`. Un rayo entre ④ y ⑤ lleva a una nota: al reiniciar, publica otra vez; duplicado, nunca perdido. Abajo, una alternativa al relevo que consulta la tabla: un conector de CDC que lee el registro de la base.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-5))

El relevo tiene dos formas. La más simple es el **publicador por consulta periódica** (*polling publisher*): cada segundo, un `SELECT` de lo pendiente, como en el proyecto. La otra es leer el **registro de cambios** de la base con **CDC** (*Change Data Capture*, captura de cambios de datos): cada `INSERT` en `outbox` aparece en el registro de transacciones, y un conector lo publica sin consultar la tabla. Debezium, el conector que Natalia usa en [Ingeniería de datos, cap. 2 «Fuentes e ingesta»](https://aaramirez.github.io/ingenieria-de-datos/02-fuentes-e-ingesta.html) para llevar las tablas al lago, trae un enrutador de eventos de outbox pensado para esto. En los dos casos, la tabla se limpia de tanto en tanto, borrando lo ya publicado.

> **Laboratorio interactivo: Guardar y publicar sin outbox y con outbox: corta el proceso entre los dos pasos**
>
> Elige la estrategia (guardar y luego publicar, publicar y luego guardar, o con outbox) y en qué punto se cae el proceso. Mira qué queda en la base de pedidos, en la tabla outbox y en el broker, y qué recibe `notificaciones`. Con outbox, corta también el relevo entre publicar y marcar, reinícialo, y activa o desactiva el receptor idempotente para ver si Renata recibe uno o dos correos. Las cifras son las de `outbox.py` y `receptor.py`.
>
> `pedidos` crea el pedido 60234 (90,80 USD) y tiene que publicar `pedido.creado` para que `notificaciones` le mande a Renata el correo «Recibimos tu pedido». Simulación de `outbox.py` y `receptor.py`: la base de pedidos es SQLite y el broker, el del capítulo 20.
>
> Se usa en la página: https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-lab-2

## Receptor idempotente

El último patrón cierra el círculo. En un sistema que entrega al menos una vez (el broker que reentrega, el relevo del outbox que repite, el grupo de Kafka que se rebalancea), todo consumidor recibe tarde o temprano un mensaje dos veces. Un **receptor idempotente** (*idempotent receiver*) es el que, al procesar dos veces el mismo mensaje, deja el mismo resultado que al procesarlo una.

Hay dos maneras de lograrlo. La primera es que la operación ya sea **idempotente por naturaleza**: «marcar el pedido 60234 como pagado» da lo mismo una vez que cinco; un `INSERT … ON CONFLICT DO NOTHING` por clave primaria también. Cuando se puede, es lo mejor, porque no necesita nada extra. La segunda, para operaciones que no lo son (enviar un correo, sumar puntos, descontar stock), es **recordar** qué mensajes se procesaron. En el proyecto, `notificaciones` tiene una tabla con el identificador de cada mensaje procesado, y la escribe en la **misma transacción** que su efecto:

```
conn.execute("BEGIN")
nuevo = conn.execute("INSERT OR IGNORE INTO mensajes_procesados VALUES (?, ?)",
                     (mensaje["id"], ahora)).rowcount == 1
if nuevo:
    conn.execute("INSERT INTO correos (pedido_id, asunto) VALUES (?, ?)",
                 (60234, "Recibimos tu pedido 60234"))
conn.execute("COMMIT")
```

Si el mensaje es nuevo, se inserta su identificador y se registra el correo, juntos. Si ya estaba, el `INSERT OR IGNORE` no inserta nada, el correo no se registra y el mensaje se confirma igual. La clave está en la palabra «misma»: si el identificador se guardara en una transacción y el correo en otra, una caída entre las dos volvería a abrir la ventana que se quería cerrar.

*Diagrama: **El receptor idempotente recibe dos veces el mismo evento.** Tres participantes: el broker, `notificaciones` y su base (con las tablas `mensajes_procesados` y `correos`). Primera entrega: ① llega `pedido-60234-creado`; ② `BEGIN`, `INSERT OR IGNORE` del identificador: 1 fila; ③ `INSERT` del correo; ④ `COMMIT` y confirmación al broker. Segunda entrega, la del relevo que se repitió: ⑤ llega el mismo `pedido-60234-creado`; ⑥ `INSERT OR IGNORE`: 0 filas, en naranja, «ya procesado»; ⑦ no se registra correo; ⑧ `COMMIT` y confirmación. A la derecha, el contador de correos: 1 después de la primera entrega, 1 después de la segunda. Abajo, el receptor ingenuo para comparar: 2 correos.* ([ver el diagrama](https://aaramirez.github.io/backend/21-patrones-de-integracion.html#21-diagrama-6))

Tres detalles de producción. El identificador tiene que venir del **productor** y viajar con el mensaje (el `id` del sobre), nunca generarse al recibir. La tabla de procesados crece, y se limpia con un criterio de tiempo: si ningún mensaje puede reentregarse después de siete días, los identificadores más viejos sobran. Y si el efecto está en otro sistema que no comparte la transacción (por ejemplo, el correo lo envía un proveedor externo), el receptor le pasa el mismo identificador como clave de idempotencia: es la cabecera `Idempotency-Key` del capítulo 16, y el problema vuelve a resolverse del otro lado.

### Práctica (en la terminal): El outbox que repite, el receptor que no duplica y la prueba roja

Vas a correr el outbox con sus caídas, el receptor en sus dos versiones y una prueba que falla a propósito. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap21_patrones_de_integracion.outbox
python -m cap21_patrones_de_integracion.receptor
python -m pytest cap21_patrones_de_integracion/rojo_receptor.py
```

1. En la salida del outbox, mira qué queda (pedidos y mensajes) después de cada caída.
2. Compara las dos líneas del receptor.
3. Abre `cap21_patrones_de_integracion/rojo_receptor.py`, cambia `receptor.procesar_ingenuo` por `receptor.procesar`, guarda y corre otra vez la tercera línea. Al terminar, deshaz el cambio.

**Qué observar:** sin outbox, una caída deja un pedido sin evento (`{'pedidos': 1, 'mensajes': 0}`) o un evento sin pedido (`{'pedidos': 0, 'mensajes': 1}`); con outbox, una caída antes del `COMMIT` no deja nada, y el relevo que se cae entre publicar y marcar termina publicando dos veces (`'mensajes': 2`). El receptor ingenuo manda dos correos por esas dos entregas; el idempotente, uno. La prueba roja falla con `assert 2 == 1` y, con el cambio, pasa: el outbox y el receptor idempotente son dos mitades del mismo patrón.

> **Un caso real.** Las sagas orquestadas de larga duración se volvieron un producto. Uber publicó como código abierto Cadence, el motor de flujos de trabajo que usaba para coordinar procesos de muchos pasos entre servicios, y sus autores fundaron después Temporal, que hoy es uno de los motores de flujos durables más conocidos. La idea que venden es la del orquestador de este capítulo, con lo difícil resuelto: cada paso queda guardado, si el proceso se cae la saga sigue donde iba, los reintentos y los plazos se declaran en lugar de programarse, y las compensaciones se escriben como código normal. Del lado del outbox, Debezium documenta su enrutador de eventos de outbox como la forma recomendada de publicar eventos desde un servicio sin el problema de la doble escritura. En los dos casos, los productos no cambiaron el patrón: lo empaquetaron.

## Lo que te llevas

**Saga, outbox transaccional y receptor idempotente.** El catálogo de Hohpe y Woolf le da nombre y dibujo a las piezas que se repiten: canales con un tipo de mensaje cada uno, un enrutador basado en contenido que no pierde lo que no reconoce, un traductor que impide que el formato de Pasarela Ejemplo se filtre hacia adentro y un agregador que correlaciona, completa y tolera duplicados. Entre servicios no hay un `COMMIT` global, y el compromiso en dos fases bloquea y acopla demasiado; la saga reemplaza la transacción por una secuencia de transacciones locales con sus compensaciones, orquestadas por un director que sabe la receta o coreografiadas por eventos, y llega al mismo estado final. Las compensaciones son acciones de negocio, en orden inverso, que se reintentan y son idempotentes, y lo que no se puede compensar va después del paso pivote. El outbox transaccional guarda el pedido y su evento en un solo `COMMIT` y deja a un relevo publicar, a cambio de algún duplicado, que el receptor idempotente absorbe con una tabla de mensajes procesados en la misma transacción que su efecto. En el capítulo siguiente, el foco pasa a los servicios que no fallan del todo, sino que se ponen lentos.

## Pruébate

### Pruébate

- **¿Qué hace un enrutador basado en contenido con un mensaje que no sabe a dónde mandar?**
  Respuesta: Lo manda al canal de mensajes inválidos, donde alguien lo revisa. No lo descarta en silencio ni lo manda a un canal cualquiera.
- **¿Qué tres decisiones necesita un agregador?**
  Respuesta: Con qué identificador de correlación sabe que varios mensajes son del mismo conjunto, cuándo el conjunto está completo y qué hace con los duplicados y los que llegan tarde.
- **¿Por qué no se usa el compromiso en dos fases entre los servicios de la tienda?**
  Respuesta: Porque bloquea filas mientras el coordinador decide (y para siempre si se cae), exige que todos estén vivos a la vez, y participantes como Pasarela Ejemplo o una API HTTP no hablan XA.
- **Si en la saga del pedido 60234 falla el cobro, ¿qué compensaciones se ejecutan?**
  Respuesta: Solo la de inventario: se libera la reserva. El cobro no se hizo, así que no hay nada que reembolsar; el pago queda `rechazado` y el pedido, `cancelado`.
- **¿Por qué el envío del correo de confirmación debería ir después del paso pivote?**
  Respuesta: Porque un correo enviado no se puede compensar. Los pasos que no se pueden deshacer van al final, cuando ya no puede fallar nada que obligue a deshacerlos.
- **¿Por qué el outbox necesita un receptor idempotente?**
  Respuesta: Porque el relevo puede caerse después de publicar y antes de marcar la fila, y al reiniciar la publica otra vez. El outbox cambia «a veces se pierde» por «a veces se repite», y el receptor idempotente absorbe la repetición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón *Saga Execution Coordinator* y cómo guarda un orquestador el estado de cada saga para retomarla después de una caída?
   Pista: busca «saga log» y «saga execution coordinator».
2. ¿Qué son los niveles de aislamiento que faltan en una saga, y qué contramedidas propone el libro *Microservices Patterns* además del bloqueo semántico?
   Pista: busca «saga countermeasures commutative updates pessimistic view».
3. ¿Cómo lee Debezium el registro de transacciones de PostgreSQL o MySQL, y qué es el *write-ahead log*?
   Pista: busca «PostgreSQL logical decoding» y «MySQL binlog».
4. ¿Qué es el patrón *Inbox* y en qué se diferencia de la tabla de mensajes procesados?
   Pista: busca «transactional inbox pattern».
5. ¿Qué es el patrón «escucharse a sí mismo» (*listen to yourself*) como alternativa al outbox, y qué riesgo trae?
   Pista: busca «listen to yourself pattern event-driven».

## Para saber más

### Para saber más

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) · el sitio del catálogo de Hohpe y Woolf, con cada patrón, su problema y su ícono, en inglés
- [Sagas](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) · el artículo original de García-Molina y Salem (1987), en inglés
- [Pattern: Saga](https://microservices.io/patterns/data/saga.html) · la descripción de Chris Richardson de las sagas orquestadas y coreografiadas entre microservicios, en inglés
- [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) · el outbox, el relevo por consulta y el relevo por registro de cambios, en inglés
- [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) · la documentación de Debezium para publicar el outbox con CDC, en inglés

---

# Resiliencia y escala

*Un viernes por la noche la Pasarela Ejemplo empieza a tardar diez segundos en contestar, y en dos minutos la tienda entera deja de responder, aunque solo una pieza estaba enferma. Este capítulo arma, pieza por pieza, las defensas que impiden ese contagio: el timeout que pone un límite a la espera, el reintento con espera exponencial y jitter que no ahoga a quien se está recuperando, el circuit breaker que deja de llamar a quien no contesta y vuelve a probar con cuidado, el bulkhead que encierra el daño en un compartimento, la respuesta degradada que mantiene la tienda abierta, y el escalado horizontal y la limitación de tasa que la protegen de su propio éxito.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/22-resiliencia.html.

## Todo falla: dependencias lentas y fallos en cascada

En el capítulo anterior, el servicio de pedidos de Tienda Ejemplo aprendió a coordinarse con `pagos`, `inventario` y `envios` mediante una saga. Diego Paz quedó satisfecho: cada paso tiene su compensación y ningún mensaje se pierde. Un viernes a las 21:10, durante una promoción, la Pasarela Ejemplo empieza a tardar diez segundos en contestar cada cobro. No se cae: tarda. A las 21:12 la tienda entera deja de responder, también las páginas que no tienen nada que ver con pagos, como la lista de pedidos de Renata Ortiz. La saga no tuvo la culpa. El problema fue más simple y más traicionero: una dependencia lenta se contagió hacia arriba.

> **Imagínalo así.** Piensa en un peaje con diez casetas en una autopista. Si una caseta se traba porque su lector de tarjetas tarda un minuto, los autos de esa fila esperan. Pero los conductores impacientes cambian de fila, y los que llegan detrás no saben cuál caseta está trabada: se reparten entre todas. En media hora la fila de la caseta lenta llega hasta la autopista y bloquea la entrada a las otras nueve. Una sola pieza lenta paralizó el peaje entero. La solución no es que la caseta nunca falle, que es imposible, sino poner un límite: si el lector tarda más de diez segundos, el auto pasa por el carril de pago en efectivo.

Lo que ocurrió esa noche tiene nombre: un **fallo en cascada** (*cascading failure*), el que empieza en una pieza y se propaga a las que dependen de ella. El mecanismo es casi siempre el mismo. El servicio de pagos atiende cada petición con un hilo de un **pool** (*pool*, un conjunto fijo de hilos o conexiones que se reutilizan), por ejemplo de 20 hilos. Mientras la pasarela contesta en 200 milisegundos, cada hilo atiende cinco cobros por segundo y sobra capacidad. Cuando la pasarela pasa a tardar diez segundos, cada hilo queda bloqueado esperando. En pocos segundos los 20 hilos están dormidos, esperando a la pasarela, y la petición número 21 queda en una fila. Esa fila crece, ocupa memoria, y las peticiones de `pedidos` a `pagos` también empiezan a esperar, con sus propios hilos. El contagio sube un piso más.

Hay una fórmula que lo cuenta con precisión, la **ley de Little** (*Little's law*), que John Little demostró en 1961: el número de peticiones que hay dentro de un sistema es igual a las que llegan por segundo multiplicadas por el tiempo que cada una pasa adentro. Si llegan 30 cobros por segundo y cada uno tarda 0,2 segundos, hay 6 adentro en promedio: los 20 hilos alcanzan. Si cada uno tarda 10 segundos, harían falta 300 hilos. Nada cambió en la cantidad de clientes; solo cambió la espera, y la espera se convirtió en ocupación.

*Diagrama: **Un fallo en cascada, de abajo hacia arriba.** Cuatro pisos apilados. Abajo, la Pasarela Ejemplo: «contesta en 10 s en lugar de 0,2 s». Encima, el servicio `pagos` con su pool de 20 hilos dibujados como casillas, todas en naranja y rotuladas «esperando a la pasarela», y una fila de peticiones que crece a su lado. Encima, `pedidos`, con sus hilos esperando a `pagos`. Arriba, la web de la tienda: la página de pagar, pero también la lista de pedidos, que no usa la pasarela, muestran un reloj de arena. Flechas rojas suben de un piso al siguiente con la leyenda «la espera se convierte en ocupación». A la derecha, la ley de Little: peticiones adentro = llegadas por segundo × tiempo adentro, con 30 × 0,2 = 6 y 30 × 10 = 300.* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-1))

El capítulo 6 nombró las falacias de la computación distribuida, la primera de las cuales dice que la red es confiable. Este capítulo es la respuesta práctica: si la red y las dependencias van a fallar, el servicio tiene que estar preparado para que su falla no se contagie. Esa capacidad se llama **resiliencia** (*resilience*): seguir funcionando, aunque sea a medias, cuando algo de lo que dependes falla, y volver a la normalidad solo cuando el problema pasa. Las defensas de las secciones siguientes son las que Michael Nygard reunió en su libro *Release It!* (2007), que les dio los nombres que hoy usa toda la industria, y el capítulo las escribe a mano en `cap22_resiliencia/resiliencia.py` para que se vea lo que hacen por dentro.

## Timeouts: el primer mecanismo de defensa

La primera defensa es la más simple y la que más se olvida. Un **timeout** (*timeout*, tiempo de espera máximo) es el tiempo que un cliente acepta esperar una respuesta antes de rendirse. Muchas bibliotecas HTTP, si no se les dice nada, esperan para siempre: `urllib` de Python, sin el parámetro `timeout`, usa el valor global del módulo `socket`, que por defecto es ninguno. Y Requests, la biblioteca HTTP más usada de Python, lo dice en su documentación: casi todo el código de producción debería pasar un timeout en cada petición, porque sin él el programa puede quedar colgado.

Un timeout no hace que la pasarela conteste más rápido. Lo que hace es convertir una espera indefinida en un error rápido y conocido, y devolver el hilo al pool para que atienda a otro cliente. En la noche del viernes, un timeout de 2 segundos habría limitado la ocupación de cada hilo: con la ley de Little, 30 cobros por segundo por 2 segundos son 60 adentro, todavía demasiados para 20 hilos, pero el contagio habría sido mucho más lento, y las otras defensas del capítulo se encargan del resto.

¿Cuánto debe durar? No hay un número universal, pero sí un método. Se mira cuánto tarda la dependencia cuando funciona bien (la latencia en su **percentil 99**, *99th percentile*: el valor que solo el 1 % de las respuestas supera) y se pone el timeout un poco por encima. Si la pasarela responde en 300 milisegundos el 99 % de las veces, un timeout de 1 o 2 segundos deja pasar casi todo lo normal y corta lo anormal. Un timeout de 30 segundos, en cambio, no protege de nada.

En un sistema con varios saltos aparece otra regla: el **presupuesto de tiempo** (*deadline*, la hora límite de toda la operación). Si el navegador de Renata espera 5 segundos por el botón «Pagar», no tiene sentido que `pedidos` espere 5 segundos a `pagos` y que `pagos` espere otros 5 a la pasarela: cuando la respuesta llegue, nadie la estará esperando. Cada salto debe esperar menos que el anterior, o mejor, recibir la hora límite y descontar lo que ya se gastó. gRPC lo hace de serie con sus *deadlines*, que viajan con cada llamada.

*Diagrama: **El presupuesto de tiempo que se descuenta en cada salto.** Diagrama de secuencia con cinco participantes: el navegador de Renata, el gateway, `pedidos`, `pagos` y la Pasarela Ejemplo. El navegador envía «POST pagar» con un presupuesto de 5 s. Cada flecha hacia la derecha lleva el presupuesto que queda: 4,9 s al llegar al gateway, 4,8 s a `pedidos`, 4,5 s a `pagos`, y `pagos` llama a la pasarela con un timeout de 2 s, menor que lo que le queda. La pasarela no contesta: a los 2 s, `pagos` corta la espera y responde un error rápido, que vuelve hacia la izquierda como «pago por confirmar». Abajo, en gris, la versión sin presupuesto: cada salto espera 5 s por su cuenta y la respuesta llega cuando el navegador ya se rindió.* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-2))

Un timeout tiene un costo que conviene decir en voz alta, porque es el origen de la mitad de los problemas de pagos: **el timeout no cancela el trabajo del otro lado**. Cuando `pagos` se cansa de esperar, la pasarela no se entera; sigue procesando y quizás aprueba el cobro diez segundos después. Por eso `cliente.py` no dice «el pago falló», sino «el pago queda por confirmar». Lo que sigue (consultar el estado del cobro, o reintentar con la misma clave de idempotencia del capítulo 16) depende de eso.

### Práctica (en la terminal): Un cobro sin timeout y con timeout contra la pasarela lenta

Vas a levantar la Pasarela Ejemplo simulada en modo lento (tarda 5 segundos en contestar) y a cobrarle, con y sin timeout, el pedido nuevo de Renata: el 60234, una «Cafetera modelo A» y una «Olla modelo E» por 90,80 USD. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el capítulo 1, y dos terminales abiertas en la carpeta del proyecto. En la primera, deja corriendo la pasarela (escucha en el puerto 8000, o en el de la variable `PUERTO`):

```
python -m cap22_resiliencia.pasarela_http --modo lenta
```

En la segunda:

```
python -m cap22_resiliencia.cliente --sin-timeout
python -m cap22_resiliencia.cliente --timeout 1
```

1. Anota el tiempo total de cada comando.
2. Mira la terminal de la pasarela después del segundo comando y espera unos segundos.
3. Detén la pasarela con Ctrl+C.

**Qué observar:** sin timeout, el cobro sale aprobado pero tarda `5.0 s`: un hilo del servicio estuvo bloqueado todo ese tiempo. Con `--timeout 1`, el cliente se rinde a `1.0 s` y dice `Sin respuesta: el pago queda «por confirmar»`. Pero la pasarela, cuatro segundos después, escribe `cobro PE-7F3A22 aprobado por 90.80 USD`: el cobro existió aunque el cliente no se enteró. El timeout protegió al servicio, no al pago.

## Reintentos con espera exponencial y variación aleatoria (*jitter*)

Muchos fallos son pasajeros: un paquete perdido, un servidor que se reinicia, un pico de un segundo. Para esos, la respuesta natural es probar otra vez. Un **reintento** (*retry*) es repetir una operación que falló, con la esperanza de que la causa ya no esté. Bien usado, convierte errores en éxitos sin que el usuario se entere. Mal usado, convierte un tropiezo de medio segundo en un apagón de un minuto.

La primera regla es decidir **qué** se reintenta. Un timeout, una conexión rechazada o un `503 Service Unavailable` pueden ser pasajeros. Un `422` porque el monto no es válido o un pago rechazado por fondos insuficientes no lo son: repetirlos da el mismo resultado y suma carga. La función `reintentar` recibe la lista de errores reintentables, y su prueba `test_reintentar_no_repite_un_error_que_no_es_pasajero` lo comprueba. La segunda regla ya la conoces del capítulo 16: **solo se reintenta lo que es idempotente**. Un `GET` lo es por naturaleza; un `POST` de cobro lo es solo si lleva su `Idempotency-Key`, la misma en cada reintento.

La tercera regla es **cuánto esperar** entre intentos. Reintentar al instante es lo peor: si la pasarela está sobrecargada, el reintento la sobrecarga más. La **espera exponencial** (*exponential backoff*) duplica la espera en cada intento: 0,2 segundos, después 0,4, 0,8, 1,6, hasta un tope. Así, un servicio enfermo recibe cada vez menos presión de cada cliente.

```
def espera_exponencial(intento: int, base: float, tope: float) -> float:
    return min(tope, base * 2 ** intento)

def espera_con_jitter(intento: int, base: float, tope: float, azar) -> float:
    return azar() * espera_exponencial(intento, base, tope)
```

La espera exponencial sola tiene un defecto, y aparece justo cuando más importa. Si cien clientes fallan en el mismo instante (porque la pasarela tuvo un tropiezo), los cien esperan exactamente 0,2 segundos y reintentan juntos; fallan juntos, esperan 0,4 y vuelven juntos. Es la **manada atronadora** (*thundering herd*): una ola de peticiones sincronizadas que golpea al servicio cada vez que intenta levantarse. El remedio es la **variación aleatoria** (*jitter*): cada cliente espera un tiempo al azar entre cero y la espera exponencial, el «full jitter» de la segunda función. Marc Brooker comparó en 2015, en el blog de arquitectura de AWS, varias formas de jitter con simulaciones, y mostró que agregar azar reduce mucho el trabajo total y el tiempo hasta que todos terminan.

*Diagrama: **Reintentos sincronizados frente a reintentos con jitter.** Dos líneas de tiempo de 0 a 3 segundos, una sobre otra, con una franja gris de 0 a 0,5 s rotulada «tropiezo de la pasarela» y una línea horizontal punteada «capacidad: 25 por cada 100 ms». Arriba, «sin jitter»: cinco barras altas y aisladas en 0, 0,2, 0,6, 1,4 y 3,0 s, de 100, 100, 100, 75 y 50 peticiones, todas por encima de la capacidad. Abajo, «con jitter»: muchas barras bajas repartidas entre 0 y 2 s, casi todas por debajo de la línea después de 0,5 s. Al pie, los totales de la simulación: sin jitter, 75 cobros atendidos y 25 clientes que se rinden; con jitter, 94 atendidos y 6 que se rinden.* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-3))

Hay una cuarta regla que se descubre tarde: **los reintentos se multiplican entre capas**. Si el navegador reintenta 3 veces, el gateway 3 veces y `pagos` 3 veces, una sola acción de Renata puede convertirse en 27 llamadas a la pasarela. La práctica recomendada es reintentar en una sola capa, la más cercana a la dependencia, y que las demás fallen rápido. Algunos equipos ponen además un **presupuesto de reintentos** (*retry budget*): los reintentos no pueden superar, digamos, el 10 % de las peticiones normales, para que en una caída general no dupliquen la carga.

En producción nadie escribe esto a mano. En Python se usan tenacity o stamina; en Java, Resilience4j; en .NET, Polly; y los SDK de los proveedores de nube traen reintentos con jitter de serie. Lo que sí hay que escribir es la configuración: qué errores se reintentan, cuántas veces, con qué tope, y en qué capa.

> **Laboratorio interactivo: Reintentos sincronizados frente a reintentos con *jitter*: mira la ola de peticiones**
>
> Cien clientes fallan a la vez porque la Pasarela Ejemplo tuvo un tropiezo de medio segundo, y después ella atiende 25 peticiones cada 100 milisegundos. Cambia entre reintentos sin jitter y con jitter, mueve la cantidad de clientes, la capacidad, la espera base y los intentos, y mira el histograma de llegadas, el pico después de la recuperación, cuántos cobros se atienden y cuántos clientes se rinden. Simulado, con semilla fija: con los valores iniciales da las mismas cifras que `python -m cap22_resiliencia.ola`.
>
> Barras: peticiones que llegan a la pasarela en cada tramo de 100 ms (en verde, las que caben). Línea punteada azul: la capacidad. Franja gris: el tropiezo.
>
> Se usa en la página: https://aaramirez.github.io/backend/22-resiliencia.html#22-lab-2

### Práctica (en la terminal): Reintentos con clave y sin clave, y la ola de reintentos

Vas a reintentar un cobro contra la pasarela lenta, primero con `Idempotency-Key` y después sin ella, y luego a correr la simulación de la ola. Necesitas el proyecto con el entorno virtual activado. En una terminal, deja corriendo la pasarela:

```
python -m cap22_resiliencia.pasarela_http --modo lenta
```

En otra:

```
python -m cap22_resiliencia.cliente --timeout 1 --intentos 3
python -m cap22_resiliencia.cliente --timeout 1 --intentos 3 --sin-clave
python -m cap22_resiliencia.ola
```

1. Después de los dos primeros comandos, espera unos segundos y cuenta en la terminal de la pasarela cuántos cobros se aprobaron en cada caso.
2. En la salida del tercero, compara las dos líneas de resumen y los dos histogramas.

**Qué observar:** los dos clientes dicen lo mismo (tres intentos fallidos por timeout y `Sin respuesta`), pero la pasarela cuenta otra historia: con clave, un `cobro … aprobado` y dos `clave repetida: devuelve el cobro … sin cobrar otra vez`; sin clave, tres cobros aprobados a Renata por el mismo pedido. En la ola, sin jitter las llegadas son cinco bloques de `100`, `100`, `100`, `75` y `50` y se atienden 75 cobros; con jitter, el pico después de la recuperación baja a `18` y se atienden 94. Son las cifras del laboratorio con sus valores iniciales.

## Circuit breaker: cerrado, abierto y medio abierto

Los timeouts y los reintentos protegen una llamada. Pero si la pasarela lleva treinta segundos sin contestar, cada cobro nuevo sigue esperando su timeout completo, y cada reintento suma presión a un servicio que no puede más. Hace falta algo que recuerde lo que pasó con las llamadas anteriores y decida no llamar.

> **Imagínalo así.** Es el disyuntor del tablero eléctrico de una casa. Mientras todo anda bien, está cerrado y la corriente pasa. Si un aparato hace cortocircuito, el disyuntor salta y abre el circuito: deja de pasar corriente, para que no se queme el cable ni la casa. No se queda abierto para siempre: alguien lo vuelve a subir para probar, y si el cortocircuito sigue, vuelve a saltar al instante. Si ya se arregló, la luz vuelve.

El **circuit breaker** (*circuit breaker*, disyuntor) es ese mecanismo en el software, y Nygard lo describió en *Release It!* con tres estados:

- **Cerrado** (*closed*): las llamadas pasan a la dependencia. El breaker cuenta los fallos seguidos; si llegan a un umbral (cinco, en el proyecto), se abre.
- **Abierto** (*open*): el breaker no llama a la dependencia. Cada llamada falla al instante con un error propio, `CircuitoAbierto`, sin esperar ningún timeout. Así el servicio no gasta hilos y la pasarela no recibe presión mientras se recupera.
- **Medio abierto** (*half-open*): pasado un tiempo de espera (diez segundos en el proyecto), el breaker deja pasar una llamada de prueba. Si sale bien, se cierra y todo vuelve a la normalidad. Si falla, se abre otra vez y la espera vuelve a empezar.

*Diagrama: **Los tres estados del circuit breaker.** Tres círculos grandes en triángulo. «Cerrado», en verde: las llamadas pasan, se cuentan los fallos seguidos. «Abierto», en naranja: se falla al instante con CircuitoAbierto, sin llamar. «Medio abierto», en azul: se deja pasar una llamada de prueba. Flechas entre ellos con su condición: de cerrado a abierto, «5 fallos seguidos»; de abierto a medio abierto, «pasaron 10 s»; de medio abierto a cerrado, «la prueba sale bien»; de medio abierto a abierto, «la prueba falla». Un lazo sobre cerrado: «un éxito reinicia la cuenta». Debajo, la línea de tiempo de la simulación del capítulo: 60 segundos, la pasarela caída entre 10 y 40, el circuito abierto en 14, tres pruebas en 24, 34 y 44, y cerrado otra vez en 44.* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-4))

En el proyecto, la clase completa ocupa unas cincuenta líneas. Su corazón es la decisión antes de cada llamada y el registro después:

```
def llamar(self, operacion):
    if self.estado_actual() == ABIERTO:     # ¿pasó la espera? abierto -> medio abierto
        raise CircuitoAbierto("circuito abierto: no se llama a la dependencia")
    try:
        resultado = operacion()
    except Exception:
        self._registrar_fallo()             # en medio abierto, reabre
        raise
    self._registrar_exito()                 # cierra y reinicia la cuenta
    return resultado
```

`demo_breaker.py` simula sesenta segundos con un intento de cobro por segundo, y la pasarela caída entre el segundo 10 y el 40. Los primeros cinco cobros de la caída fallan después de esperar su timeout de 2 segundos; en el segundo 14 el circuito se abre, y durante los diez segundos siguientes los cobros se rechazan al instante. En los segundos 24 y 34 la llamada de prueba falla y el circuito vuelve a abrirse; en el 44 la prueba sale bien y el circuito se cierra. Resultado: la pasarela enferma recibió 7 llamadas en lugar de 30, y los clientes pasaron 14 segundos esperando timeouts en lugar de 60. El precio también se ve: entre el segundo 40 y el 43 la pasarela ya estaba sana y el circuito seguía rechazando cobros. Un breaker siempre tarda un poco en darse cuenta de que el problema pasó.

¿Qué hace el servicio con un `CircuitoAbierto`? Lo mismo que con cualquier error esperado: decide una respuesta útil. Para Renata, «no pudimos procesar el pago ahora, tu pedido quedó guardado y te avisaremos», con el pedido en estado `creado` y el cobro en una cola para más tarde. Eso ya es degradar con elegancia, el tema de dos secciones más abajo.

> **Laboratorio interactivo: El circuit breaker que se abre y se cierra mientras la pasarela de pagos falla y se recupera**
>
> Sesenta segundos con un cobro por segundo frente a la Pasarela Ejemplo simulada. Mueve cuándo empieza y cuándo termina la caída, el umbral de fallos y la espera en abierto, o apaga el breaker, y mira la línea de tiempo con el estado del circuito y el resultado de cada cobro, las transiciones y cuántas llamadas recibió la pasarela enferma. Con los valores iniciales da las mismas cifras que `python -m cap22_resiliencia.demo_breaker`.
>
> Se usa en la página: https://aaramirez.github.io/backend/22-resiliencia.html#22-lab-1

### Práctica (en la terminal): El circuit breaker, segundo a segundo

Vas a correr la simulación del breaker con su configuración inicial, sin breaker y con otra configuración. Necesitas el proyecto con el entorno virtual activado. Desde la carpeta `pedidos-ejemplo`:

```
python -m cap22_resiliencia.demo_breaker
python -m cap22_resiliencia.demo_breaker --sin-breaker
python -m cap22_resiliencia.demo_breaker --umbral 3 --espera 5
python -m pytest cap22_resiliencia/test_resiliencia.py
```

1. En la primera salida, ubica las letras `M` de la línea `circuito` y lo que pasa con el cobro de ese mismo segundo.
2. Compara la última línea de las tres simulaciones.
3. Abre `cap22_resiliencia/test_resiliencia.py` y busca cómo la prueba hace pasar el tiempo sin esperar.

**Qué observar:** con el breaker, `Llamadas a la pasarela: 33 fallidas: 7 rechazadas al instante: 27 segundos esperando timeouts: 14`; sin él, `60`, `30`, `0` y `60`. Con umbral 3 y espera 5, el circuito se abre antes y prueba más seguido: 8 fallidas, pero se cierra en el segundo 42 en lugar del 44. Las pruebas pasan sin esperar un solo segundo porque el breaker recibe el reloj desde afuera y la prueba lo adelanta con `reloj.t = 10`, el mismo truco del reloj fijo de «Ingeniería de software».

## Bulkhead: compartimentos que aíslan el daño

El circuit breaker protege a la pasarela y a quien la llama. Pero mientras se abre, los primeros fallos ya ocuparon hilos, y si el servicio de pedidos usa un solo pool para todo (cobrar, consultar pedidos, calcular envíos), unos segundos de pasarela lenta bastan para que Renata no pueda ni ver su pedido 59521. Hace falta encerrar el daño.

> **Imagínalo así.** Los barcos grandes tienen el casco dividido en compartimentos estancos, separados por mamparos. Si un choque abre un agujero en la proa, entra agua en ese compartimento y en ningún otro: el barco se inclina, pero no se hunde. Sin mamparos, el agua de un agujero llena todo el casco.

El patrón se llama precisamente así, **bulkhead** (*bulkhead*, mamparo), y también viene de Nygard: dividir los recursos compartidos (hilos, conexiones, memoria) en compartimentos, uno por dependencia o por tipo de trabajo, para que el agotamiento de uno no agote a los demás. En el servicio de pedidos: un compartimento de 6 hilos para cobrar en la pasarela y otro de 14 para todo lo demás. Si la pasarela se pone lenta, los 6 hilos de pagos se llenan y la llamada número 7 se rechaza al instante, sin esperar, mientras las consultas siguen con sus 14 hilos intactos.

```
pagos = Bulkhead("pagos", maximo=6)

def cobrar(pedido):
    with pagos:                       # si ya hay 6 cobros en curso: CompartimentoLleno, al instante
        return pasarela.cobrar(pedido)
```

*Diagrama: **Un pool compartido frente a compartimentos.** Dos mitades. A la izquierda, «sin bulkhead»: un solo pool de 20 hilos del servicio de pedidos, todos en naranja con la etiqueta «esperando a la pasarela», y las peticiones de consulta de pedidos, en azul, haciendo fila afuera con un reloj de arena. A la derecha, «con bulkhead»: el mismo servicio con dos compartimentos separados por una pared gruesa: «pagos, 6 hilos», todos en naranja y una petición rechazada al instante con «CompartimentoLleno», y «consultas, 14 hilos», en verde, atendiendo a Renata con «GET /api/v1/pedidos/59521 → 200». Abajo, la Pasarela Ejemplo lenta, conectada solo al compartimento de pagos.* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-5))

El bulkhead aparece en muchas escalas. Dentro de un proceso, como pools de hilos o semáforos separados (`Bulkhead` en el proyecto usa un semáforo de la biblioteca estándar). Entre procesos, como réplicas dedicadas: un grupo de instancias para la web y otro para la app, de modo que una avalancha en una no tire a la otra. Y en la nube, como cuentas, regiones o celdas separadas. La idea es siempre la misma: decidir de antemano cuánto puede consumir cada parte, para que ninguna se quede con todo.

> **Laboratorio interactivo: Un fallo en cascada con y sin bulkhead**
>
> El servicio de pedidos atiende cobros y consultas con 20 hilos, y la Pasarela Ejemplo simulada se pone lenta a mitad de la simulación. Activa o quita el bulkhead, mueve cuántos hilos van al compartimento de pagos, la lentitud de la pasarela y la proporción de cobros, y mira los hilos ocupados segundo a segundo y el porcentaje de consultas que siguen respondiendo. Simulado, con tiempos deterministas.
>
> Llegan 40 peticiones por segundo. Una consulta tarda 0,05 s; un cobro, 0,2 s, salvo entre el segundo 10 y el 40, cuando la pasarela se pone lenta. Una petición que espera un hilo más de 1 s se da por perdida. Sin timeouts ni circuit breaker, para ver solo el efecto del bulkhead.
>
> Se usa en la página: https://aaramirez.github.io/backend/22-resiliencia.html#22-lab-3

## Degradar con elegancia: respuestas por defecto y funciones apagadas

Cuando una dependencia falla y el breaker está abierto, el servicio tiene una decisión que no es técnica sino de negocio: ¿qué le respondo al cliente? Responder un error es la opción más fácil y casi nunca la mejor. **Degradar con elegancia** (*graceful degradation*) es seguir ofreciendo una versión reducida pero útil del servicio cuando una parte no está disponible.

En Tienda Ejemplo, cada dependencia tiene su respuesta degradada, decidida con anticipación junto con negocio:

| Si falla | En lugar de un error | Lo que se pierde |
|---|---|---|
| La Pasarela Ejemplo | El pedido queda `creado` con el pago «por confirmar» y se cobra desde una cola cuando la pasarela vuelve; Renata recibe un aviso | El cobro inmediato |
| `envios` (el cálculo de la fecha de entrega) | Un valor por defecto: «de 3 a 5 días hábiles» | La fecha exacta |
| Las recomendaciones | La lista de los más vendidos, guardada en la caché del capítulo 10 | La personalización |
| `inventario` | Aceptar el pedido y confirmar la existencia después, con la compensación de la saga si no hay | La certeza inmediata |

En código, el patrón es un **respaldo** (*fallback*): si la operación falla, se usa otra respuesta, y se dice que es degradada. `con_respaldo` devuelve el resultado y una marca, para que el servicio pueda registrar cuántas respuestas degradadas está dando, una métrica que alguien debería estar mirando:

```
estimado, degradado = con_respaldo(lambda: envios.fecha_estimada(pedido),
                                   lambda: "de 3 a 5 días hábiles")
```

Hay una segunda forma de degradar, más drástica: **apagar funciones** enteras durante una emergencia, como las recomendaciones o la búsqueda avanzada, para liberar capacidad para lo esencial, que es vender. Se hace con interruptores de configuración que se cambian sin desplegar, las *feature flags*, que se explican en [DevOps](https://aaramirez.github.io/devops/temario.html). La degradación más importante, sin embargo, es la que se diseña antes del incidente: una lista escrita de qué funciones son esenciales y cuáles se pueden sacrificar, para que el viernes a las 21:10 nadie tenga que decidirlo improvisando.

## Escalado horizontal, balanceo de carga y servicios sin estado

Hasta aquí, el capítulo se defendió de las fallas de otros. Pero a veces el problema es el éxito propio: la promoción funciona y llegan cuatro veces más pedidos de los que una instancia del servicio puede atender. Hay dos formas de crecer. El **escalado vertical** (*vertical scaling*) es poner una máquina más grande: más núcleos, más memoria. Es simple, pero tiene techo y deja un único punto de falla. El **escalado horizontal** (*horizontal scaling*) es poner más copias del mismo servicio, una al lado de la otra, y repartir el trabajo entre ellas. No tiene techo práctico y, si una copia muere, las demás siguen.

Para repartir las peticiones hace falta un **balanceador de carga** (*load balancer*): un intermediario que recibe cada petición y la envía a una de las réplicas. Los algoritmos más comunes son tres. **Por turnos** (*round robin*): una a cada réplica, en orden. **Menos conexiones** (*least connections*): a la réplica con menos peticiones en curso, que funciona mejor cuando unas peticiones tardan mucho más que otras. Y **por hash** (*hashing*) de algún dato, como el cliente, para que las peticiones de Renata vayan siempre a la misma réplica. El balanceador también hace **chequeos de salud** (*health checks*): consulta cada pocos segundos una ruta como `/salud` de cada réplica y deja de enviarle tráfico a la que no contesta. Nginx, HAProxy y Envoy son balanceadores de código abierto muy usados, y cada nube tiene el suyo.

*Diagrama: **Escalado horizontal con servicios sin estado.** A la izquierda, los clientes (la web y la app de Tienda Ejemplo). En el centro, un balanceador de carga con sus tres algoritmos anotados: por turnos, menos conexiones, por hash. A la derecha, tres réplicas iguales del servicio `pedidos`, cada una con su chequeo de salud (`GET /salud → 200`); la tercera no responde y el balanceador ya no le envía tráfico. Debajo de las réplicas, compartidos por todas, la base de datos y la caché, rotuladas «el estado vive aquí». Una nota al costado, tachada: «sesión guardada en la memoria de la réplica 2», con la explicación «si Renata cae en la réplica 1, la sesión no existe».* ([ver el diagrama](https://aaramirez.github.io/backend/22-resiliencia.html#22-diagrama-6))

El escalado horizontal tiene una condición: que cualquier réplica pueda atender cualquier petición. Si la réplica 2 guarda en su memoria el carrito de Renata y la siguiente petición cae en la réplica 1, el carrito desaparece. Un **servicio sin estado** (*stateless service*) es el que no guarda nada entre una petición y la siguiente: todo lo que necesita viaja en la petición (el token del capítulo 11) o está en un almacén compartido (la base de datos, la caché). Es el factor VI, «Procesos», de *The Twelve-Factor App*, una lista de prácticas para servicios en la nube que publicó Heroku en 2011. La alternativa, las **sesiones pegajosas** (*sticky sessions*), en las que el balanceador manda a cada cliente siempre a la misma réplica, funciona, pero cada réplica que muere se lleva las sesiones de sus clientes.

Que las réplicas aparezcan solas cuando sube la carga y desaparezcan cuando baja es el **escalado automático** (*autoscaling*), y es tema de [DevOps](https://aaramirez.github.io/devops/temario.html) (en Kubernetes, por ejemplo). Desde el código, lo que le toca al backend es ser escalable: sin estado en memoria, con arranque rápido, con su ruta de salud y con un apagado ordenado que termine las peticiones en curso, como pedía el capítulo 1.

## Limitación de tasa como protección propia

El capítulo 18 usó la **limitación de tasa** (*rate limiting*) para proteger la API de un cliente abusivo, con la cubeta de fichas y el `429 Too Many Requests` (definido en el [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585), de 2012). Aquí aparece con otro propósito: que el servicio se proteja a sí mismo de una carga que no puede atender, venga de quien venga.

La idea es aceptar solo el trabajo que se puede terminar bien. Si el servicio de pedidos sabe que con 20 hilos atiende a lo sumo 100 peticiones por segundo con buena latencia, la petición 101 tiene dos destinos posibles: entrar a una fila donde esperará, ocupará memoria y probablemente llegará tarde, o recibir de inmediato un `503 Service Unavailable` con una cabecera `Retry-After: 2` que dice cuándo volver a intentar (los dos están en el [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)). La segunda opción se llama **descarte de carga** (*load shedding*): rechazar a tiempo una parte para atender bien al resto. Parece cruel, pero es lo contrario: sin descarte, la fila crece hasta que todas las peticiones llegan tarde y el servicio no atiende bien a nadie.

Dos detalles hacen la diferencia en la práctica. Primero, **descartar por prioridad**: un pago en curso vale más que una consulta de recomendaciones, así que cuando hay que rechazar, se rechaza primero lo prescindible. Segundo, el descarte y los reintentos tienen que entenderse: un cliente que recibe un `503` con `Retry-After` debe respetarlo, y uno que recibe `429` no debe reintentar al instante. Si los clientes no respetan esas señales, el descarte solo cambia de lugar la manada atronadora.

> **Un caso real.** El libro de Google sobre ingeniería de confiabilidad, *Site Reliability Engineering* (2016), dedica un capítulo entero a los fallos en cascada, y sus recomendaciones coinciden con las de este capítulo: limitar las filas en lugar de dejarlas crecer, descartar carga cuando el servicio está cerca de su límite, reintentar con espera exponencial y jitter en una sola capa, propagar la hora límite entre servicios y probar el sistema bajo sobrecarga antes de que la sobrecarga llegue sola. El libro se puede leer completo y gratis en su sitio, sre.google.

> **En la práctica.** Pocos equipos escriben estos mecanismos a mano. En Java, Resilience4j trae circuit breaker, bulkhead, reintentos, limitador y timeouts como decoradores que se combinan; reemplazó a Hystrix, de Netflix, que pasó a modo de mantenimiento en 2018. En .NET, Polly arma «tuberías de resiliencia» con las mismas piezas. En Python, tenacity y stamina hacen los reintentos, y pybreaker, el circuit breaker. Y cada vez más, estas defensas se configuran fuera del código, en la malla de servicios del próximo capítulo: Envoy, por ejemplo, tiene timeouts, reintentos con jitter, límites de conexiones y detección de réplicas enfermas en su configuración. Lo que no cambia es el criterio: qué se reintenta, qué se corta, qué se rechaza y qué se le responde al cliente cuando algo falla.

## Lo que te llevas

**Timeout, reintento con *jitter*, circuit breaker y bulkhead.** Todo falla, y una dependencia lenta es más peligrosa que una caída, porque su espera se convierte en ocupación y se contagia hacia arriba: es el fallo en cascada que explica la ley de Little. El timeout pone un límite a cada espera, sin olvidar que no cancela el trabajo del otro lado. El reintento convierte fallos pasajeros en éxitos, siempre que solo repita lo idempotente, espere cada vez más y agregue azar para que los clientes no vuelvan en manada. El circuit breaker recuerda los fallos, deja de llamar a quien no contesta y prueba con una sola llamada antes de volver a confiar. El bulkhead encierra el daño en un compartimento. Y cuando todo eso actúa, la respuesta degradada mantiene la tienda abierta, el escalado horizontal con servicios sin estado reparte el éxito, y el descarte de carga rechaza a tiempo lo que no se puede atender bien. En el capítulo siguiente, todas esas llamadas entre servicios pasan por una puerta de entrada común: el API Gateway.

## Pruébate

### Pruébate

- **¿Por qué una pasarela que tarda diez segundos puede tirar la tienda entera, aunque solo se use para pagar?**
  Respuesta: Porque cada cobro ocupa un hilo mientras espera. Con la ley de Little, 30 cobros por segundo de 10 segundos son 300 peticiones adentro, más que los hilos disponibles; las demás peticiones, también las que no usan la pasarela, quedan en fila. La espera se convierte en ocupación y se contagia a quienes llaman a pagos.
- **Si `pagos` corta la espera a los 2 segundos, ¿quedó claro que el cobro no se hizo?**
  Respuesta: No. El timeout no cancela el trabajo del otro lado: la pasarela puede aprobar el cobro después. Por eso el pago queda «por confirmar» y se reintenta solo con la misma clave de idempotencia, o se consulta su estado.
- **¿Qué problema resuelve el jitter que la espera exponencial sola no resuelve?**
  Respuesta: La sincronización. Con espera exponencial pura, los clientes que fallaron juntos esperan lo mismo y vuelven juntos, en olas que golpean al servicio cada vez que intenta recuperarse. El jitter le da a cada cliente una espera al azar y reparte las llegadas.
- **¿Para qué sirve el estado medio abierto del circuit breaker?**
  Respuesta: Para probar con cuidado si la dependencia se recuperó: deja pasar una sola llamada. Si sale bien, cierra; si falla, vuelve a abrir. Sin él, el breaker tendría que cerrarse a ciegas y recibir de golpe todo el tráfico.
- **¿En qué se diferencian el circuit breaker y el bulkhead?**
  Respuesta: El breaker decide si llamar a una dependencia según lo que pasó con las llamadas anteriores. El bulkhead limita cuántos recursos puede ocupar cada parte, para que el agotamiento de una no deje sin recursos a las demás. Se complementan.
- **¿Por qué el escalado horizontal exige servicios sin estado?**
  Respuesta: Porque el balanceador puede mandar cada petición a cualquier réplica. Si una réplica guarda en su memoria la sesión o el carrito, la siguiente petición puede caer en otra que no lo tiene. El estado tiene que viajar en la petición o vivir en un almacén compartido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «latencia de cola» y por qué en un sistema que hace muchas llamadas en paralelo el percentil 99 de cada servicio termina siendo la experiencia normal del usuario?
   Pista: busca «The Tail at Scale Dean Barroso 2013».
2. ¿Qué son las «peticiones de cobertura» (*hedged requests*) y en qué se diferencian de un reintento?
   Pista: busca «hedged requests tail latency».
3. ¿Qué es la «detección de valores atípicos» (*outlier detection*) de Envoy y en qué se parece a un circuit breaker por réplica?
   Pista: busca «Envoy outlier detection».
4. ¿Qué es la ingeniería del caos y qué hacía Chaos Monkey en Netflix?
   Pista: busca «Principles of Chaos Engineering», «Chaos Monkey».
5. ¿Por qué la teoría de colas dice que la espera crece de golpe cuando la utilización se acerca al 100 %?
   Pista: busca «cola M/M/1 utilización tiempo de espera».
6. ¿Qué es una arquitectura por celdas (*cell-based architecture*) y qué tamaño de daño intenta limitar?
   Pista: busca «cell-based architecture blast radius».

## Para saber más

### Para saber más

- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) · el artículo de Marc Brooker (2015) que compara la espera exponencial con y sin jitter con simulaciones, en inglés
- [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) · Martin Fowler explica el circuit breaker de Nygard con un ejemplo de código, en inglés
- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) · el capítulo de Site Reliability Engineering de Google sobre fallos en cascada, en inglés
- [Resilience4j](https://resilience4j.readme.io/docs/getting-started) · la documentación de la biblioteca de resiliencia de Java: circuit breaker, bulkhead, reintentos y limitador, en inglés
- [Los doce factores: procesos](https://12factor.net/es/processes) · el factor de The Twelve-Factor App que pide procesos sin estado, en español
- [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · un artículo de la Amazon Builders' Library sobre cómo elegir timeouts y limitar los reintentos entre capas, en inglés

---

# API Gateway, BFF, service mesh y la evolución de las APIs

*Con cinco servicios, cada cliente tendría que saber dónde vive cada uno, cómo autenticarse en cada uno y qué hacer cuando uno cambia de forma. Este capítulo pone una sola puerta de entrada delante de todos (el API Gateway), una API hecha a la medida de cada pantalla (el BFF) y una malla que se ocupa del tráfico entre servicios (el service mesh). Después mira el tiempo: qué cambios rompen a los clientes, cuándo crear /api/v2, cómo avisar con las cabeceras Deprecation y Sunset que una versión se va a apagar, y cómo reemplazar el sistema viejo de la tienda por partes, ruta por ruta, sin que nadie lo note: el strangler fig.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/23-gateway-y-evolucion.html.

## API Gateway: enrutar, autenticar, limitar y observar en un solo lugar

El servicio de pedidos de Tienda Ejemplo ya no está solo. Desde el capítulo 20 conversa con `pagos`, `inventario`, `envios` y `notificaciones`, y desde el anterior se defiende cuando alguno falla. Pero visto desde afuera, el sistema tiene un problema de modales: la app de la tienda tendría que saber la dirección de cada servicio, autenticarse en cada uno, conocer el límite de peticiones de cada uno y, cuando Diego Paz mueva `envios` a otra máquina, recibir una actualización. Cinco puertas para una sola casa.

> **Imagínalo así.** Piensa en la recepción de un edificio de oficinas. Quien llega no recorre los pisos buscando a quién preguntarle: se anuncia en la recepción, muestra su identificación, le dan una credencial y le dicen a qué piso ir. Si una empresa se muda del piso 3 al 7, el visitante ni se entera: la recepción ya lo sabe. Y la recepción lleva un registro de quién entró, a qué hora y a dónde fue. Una sola entrada hace el control una vez, en lugar de que cada oficina lo repita.

Esa recepción es el **API Gateway** (*API gateway*, puerta de entrada de la API): un servicio que se pone delante de todos los demás y por el que pasan todas las peticiones de afuera. Hace, en un solo lugar, lo que de otro modo cada servicio repetiría:

- **Enrutar** (*routing*): mira la ruta de la petición y decide a qué servicio va. `/api/v1/pedidos` al servicio de pedidos, `/api/v1/productos` al catálogo.
- **Autenticar** (*authentication*): verifica el token del capítulo 11 y le pasa al servicio la identidad ya comprobada, en una cabecera como `X-Cliente-Id`. El servicio deja de ver el token.
- **Limitar** (*rate limiting*): aplica la cubeta de fichas del capítulo 18 por cliente, y responde `429` con `Retry-After` a quien se pasa.
- **Observar** (*observability*): le pone a cada petición un traceId y escribe una línea de registro con quién pidió qué, a dónde fue, qué código volvió y cuánto tardó. Las métricas y trazas que se arman con eso son tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

Puede hacer más (terminar TLS, comprimir, guardar en caché, transformar peticiones), pero esas cuatro son el núcleo. El proyecto trae un gateway de unas cien líneas en `cap23_gateway_y_evolucion/gateway.py`, escrito con la biblioteca estándar para que se vea cada paso:

```
def _atender(self, trace_id, linea):
    ruta = buscar_por_prefijo_mas_largo(self.path)
    if ruta is None:
        return self._error(404, "ruta-desconocida", ...)
    if not ruta.publica:
        token = token_de(self.headers.get("Authorization", ""))
        if token not in tokens:
            return self._error(401, "no-autenticado", ...)   # con WWW-Authenticate: Bearer
    espera = cubeta.tomar(cliente)
    if espera:
        return self._error(429, "demasiadas-peticiones", ...)  # con Retry-After
    return self._reenviar(ruta, cliente, trace_id)   # timeout 2 s, X-Trace-Id, X-Cliente-Id
```

*Diagrama: **El recorrido de una petición por el API Gateway.** A la izquierda, la web y la app de Tienda Ejemplo. En el centro, el gateway como una banda con cinco estaciones en fila: «traceId» (le pone uno o respeta el que trae), «ruta» (busca el prefijo más largo), «token» (valida el Bearer y anota el cliente 1042), «límite» (una cubeta de fichas por cliente) y «reenvío» (timeout de 2 s, con X-Trace-Id y X-Cliente-Id). De cada estación sale hacia abajo, en naranja, su respuesta de error con el sobre del capítulo 14: 404 ruta-desconocida, 401 no-autenticado, 429 demasiadas-peticiones con Retry-After, 502 o 504. A la derecha, los servicios detrás: el sistema viejo, `pedidos` y el BFF. Abajo, una línea de registro en JSON con el traceId, la ruta, el cliente, el destino, el código y los milisegundos.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-1))

Los errores del gateway usan el mismo sobre que los servicios, `{"error": {"codigo", "mensaje"}, "traceId"}`, con códigos en `kebab-case`: para el cliente, el gateway y los servicios son una sola API. Y hay un límite que conviene tener claro: el gateway **autentica**, pero no **autoriza** cada recurso. Sabe que quien llama es Renata, pero no sabe si el pedido que pide es de ella. Esa autorización por objeto, la que evita el BOLA del capítulo 18, la sigue haciendo el servicio de pedidos.

En producción el gateway es un producto. Kong y Tyk son gateways de código abierto; Envoy, NGINX y Traefik son proxies que se configuran como gateway; y cada nube tiene el suyo (Amazon API Gateway, Azure API Management, Google Apigee). Todos hacen las cuatro tareas del núcleo, configuradas en un archivo o una consola, en lugar de escritas a mano. El riesgo que comparten también es uno: el gateway es un punto por donde pasa todo, así que se despliega con varias réplicas y se mantiene delgado. Si empieza a contener reglas de negocio, deja de ser una recepción y se convierte en un monolito escondido.

> **Laboratorio interactivo: Configura un API Gateway: rutas, autenticación y límites, y mira el recorrido de cada petición**
>
> Elige una petición (sin token, con el token de Renata, a una ruta que no existe, a la versión 2, o una ráfaga de ocho seguidas), cambia la tabla de rutas, haz pública o privada cada ruta, ajusta la capacidad de la cubeta y apaga el servicio de pedidos. Mira por qué estaciones del gateway pasa cada petición, dónde se detiene, qué responde y la línea de registro que deja. Simulado, con las mismas reglas que `gateway.py`.
>
> Se usa en la página: https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-lab-1

### Práctica (en la terminal): Un gateway delante de tres servicios

Vas a levantar el sistema del capítulo (el sistema viejo, el servicio de pedidos nuevo, el BFF y el gateway delante) y a pedirle el pedido 59521 de Renata de cuatro formas. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado y dos terminales en la carpeta del proyecto. En la primera:

```
python -m cap23_gateway_y_evolucion.principal
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v2/pedidos/59521
curl.exe -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/bff/movil/pedidos/59521

# macOS y Linux
curl -i http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v2/pedidos/59521
curl -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/bff/movil/pedidos/59521
```

1. Compara el código de estado, la cabecera `X-Servicio` y el `X-Trace-Id` de cada respuesta.
2. Mira la primera terminal: una línea de registro en JSON por cada petición.
3. Detén todo con Ctrl+C en la primera terminal.

**Qué observar:** sin token, `401 Unauthorized` con `WWW-Authenticate: Bearer` y el sobre `{"error": {"codigo": "no-autenticado", …}, "traceId": "…"}`, con el mismo traceId que la cabecera. Con token, `X-Servicio: viejo` y el pedido con `"total": {"monto": "173.70", "moneda": "USD"}`. La versión 2 llega de `X-Servicio: pedidos` y cambia `clienteId` por un objeto `cliente`. El BFF devuelve solo cinco campos, pensados para la pantalla de la app. En el registro, la petición sin token tiene `"cliente": null` y `"destino": null`: el gateway la cortó antes de molestar a ningún servicio.

## Backend for Frontend (BFF): una API para la web y otra para el móvil

La pantalla «Mis pedidos» de la app de la tienda muestra, por cada pedido, el número, el estado, el total y una frase como «Reloj de pared modelo C y 1 producto más». La página de la web muestra mucho más: cada línea con su precio, la dirección, la ciudad de la clienta. Si las dos usan la misma API general, la app descarga en una red móvil campos que nunca muestra, y la web hace tres llamadas (pedido, cliente, productos) para armar una página.

El patrón **Backend for Frontend** (BFF, *backend for frontend*) propone un backend delgado por cada tipo de cliente, que arma exactamente la vista que esa pantalla necesita a partir de los servicios generales. Sam Newman lo describió en 2015, después de verlo funcionar en SoundCloud, donde Phil Calçado le había dado el nombre, y el criterio que propone es organizativo: un BFF por experiencia de usuario, mantenido por el mismo equipo que hace esa interfaz.

```
def movil(m, ctx):                          # GET /bff/movil/pedidos/59521
    p = obtener(f"{url_pedidos}/api/v2/pedidos/{m.group(1)}")
    otros = len(p["lineas"]) - 1
    return 200, {"data": {"pedidoId": p["pedidoId"], "estado": p["estado"], "total": p["total"],
                          "articulos": sum(li["cantidad"] for li in p["lineas"]),
                          "resumen": p["lineas"][0]["nombre"] + f" y {otros} producto más"}}, {}
```

*Diagrama: **Un BFF por tipo de cliente.** Arriba, dos clientes: la app de la tienda (un teléfono) y la web (una pantalla ancha). Cada uno habla con su propio backend: «BFF móvil» y «BFF web», cada uno con la respuesta que arma al lado. El BFF móvil devuelve cinco campos: pedidoId, estado, total, artículos y resumen («Reloj de pared modelo C y 1 producto más»). El BFF web devuelve el pedido completo, con las dos líneas y la ciudad de la clienta, Quito. Abajo, los servicios generales que los dos usan: `pedidos` (API v2) y el sistema viejo (clientes). Una nota al costado: «cada BFF lo mantiene el equipo de su pantalla; la lógica de negocio sigue en los servicios».* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-2))

El BFF es parecido al gateway, y se pueden confundir. La diferencia es de propósito: el gateway resuelve lo que todas las peticiones tienen en común (rutas, identidad, límites) y no sabe nada de pantallas; el BFF sabe exactamente qué muestra la app y solo eso. En el proyecto, el BFF vive detrás del gateway, en la ruta `/bff`, y aprovecha todo lo que el gateway ya hizo. GraphQL, del capítulo 19, es una alternativa con la misma motivación: en lugar de un backend por pantalla, un esquema donde cada pantalla pide la forma que necesita.

El riesgo del BFF es la duplicación: si el BFF móvil y el BFF web calculan cada uno, a su manera, si un pedido se puede cancelar, tarde o temprano darán respuestas distintas. La regla es que el BFF **arma y traduce**, pero no **decide**: las reglas de negocio siguen en los servicios.

## Service mesh: el tráfico entre servicios con *sidecars*

El gateway cuida la frontera, el tráfico que entra desde afuera, al que se le llama **norte-sur** (*north-south*). Pero en un sistema distribuido la mayor parte del tráfico es interno: `pedidos` llama a `inventario`, `pagos` llama a la pasarela, `envios` avisa a `notificaciones`. Ese tráfico, el **este-oeste** (*east-west*), también necesita timeouts, reintentos, circuit breakers, cifrado y trazas. El capítulo anterior los escribió dentro del código de cada servicio. Con cinco servicios en dos lenguajes, eso son diez implementaciones de lo mismo.

> **Imagínalo así.** Piensa en una flota de camiones donde cada camión lleva su propio copiloto profesional. El conductor solo conduce: decide a dónde ir y qué entregar. El copiloto se encarga del resto: el mapa, los peajes, avisar a la central dónde está, desviarse si una ruta está cortada. Todos los copilotos reciben las instrucciones de la misma central, que puede cambiar la regla para toda la flota con una sola llamada.

Un **service mesh** (*service mesh*, malla de servicios) es esa flota de copilotos. Junto a cada instancia de cada servicio corre un pequeño proxy, el **sidecar** (*sidecar*, el sidecar de una moto), y todo el tráfico del servicio entra y sale a través de él. El servicio cree que llama directamente a `inventario`; en realidad, su sidecar recibe la llamada, la cifra, le aplica el timeout y los reintentos configurados, la registra y la envía al sidecar de `inventario`, que la descifra y la entrega. El conjunto de sidecars es el **plano de datos** (*data plane*), y un componente central, el **plano de control** (*control plane*), les reparte la configuración: qué timeouts, qué reintentos, quién puede hablar con quién.

*Diagrama: **Un service mesh: sidecars y plano de control.** Tres recuadros de servicio, `pedidos`, `inventario` y `pagos`, cada uno con un proxy sidecar pegado a su costado. Las flechas entre servicios no van de servicio a servicio, sino de sidecar a sidecar, con un candado (mTLS) y una etiqueta con lo que agrega el sidecar: timeout, reintentos, circuit breaker, métricas y trazas. Arriba, separado por una línea punteada, el plano de control, con flechas finas hacia cada sidecar: «configuración: timeouts, reintentos, quién puede llamar a quién, certificados». Al costado, en gris, el gateway en el borde con la etiqueta «norte-sur», frente a las flechas entre sidecars con la etiqueta «este-oeste».* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-3))

Lo que gana el sistema es que la resiliencia, la seguridad y la observación del tráfico interno dejan de estar en el código y pasan a ser configuración común. La más valiosa suele ser el **TLS mutuo** (*mutual TLS*, mTLS): cada sidecar tiene un certificado que identifica a su servicio, y cada conexión interna se cifra y se autentica en los dos sentidos, sin que nadie escriba una línea de criptografía. El cifrado por dentro está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

Los nombres que hay que conocer son pocos. Linkerd, de la empresa Buoyant, fue el primero en llamarse a sí mismo malla de servicios, en 2016. Istio, que presentaron Google, IBM y Lyft en 2017, usa como sidecar a Envoy, el proxy que Lyft había liberado en 2016. El costo también es claro: un proxy más por cada instancia (memoria, CPU y unos milisegundos por salto) y un sistema más que operar. Por eso las mallas recientes ofrecen modos sin sidecar por instancia, como el modo «ambient» de Istio, estable desde finales de 2024, con un proxy compartido por máquina. Para tres servicios, una biblioteca de resiliencia en el código suele alcanzar; para cincuenta servicios en varios lenguajes, la malla empieza a pagar su costo. Cómo se instala sobre Kubernetes es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

## Cambios compatibles y cambios que rompen

Hasta aquí, el capítulo miró el espacio: quién está delante de quién. Ahora mira el tiempo. La API de pedidos va a cambiar, porque la tienda cambia, y del otro lado hay clientes que no controla Diego: la app que los usuarios no actualizan, el sistema de un socio logístico, el script de Natalia Herrera que lee los pedidos para el equipo de datos. La pregunta de cada cambio es una sola: ¿algún cliente que hoy funciona deja de funcionar?

Un **cambio compatible** (*backward-compatible change*) es el que los clientes actuales pueden ignorar sin romperse. Un **cambio que rompe** (*breaking change*) es el que obliga a algún cliente a cambiar su código. La lista práctica es corta:

| Cambio en la respuesta o la petición | ¿Rompe? | Por qué |
|---|---|---|
| Agregar un campo a la respuesta (`fechaEstimada`) | No, si el cliente ignora lo que no conoce | Nadie lo estaba leyendo |
| Agregar un campo opcional a la petición | No | Quien no lo manda recibe el comportamiento de antes |
| Agregar un endpoint o un método | No | Nadie lo usaba |
| Quitar un campo de la respuesta (`clienteId`) | Sí | El cliente que lo leía recibe vacío |
| Cambiar el nombre de un campo (`sku` → `codigo`) | Sí | Es quitar uno y agregar otro |
| Cambiar el tipo de un campo (`"173.70"` → `173.7`) | Sí | El cliente que esperaba texto recibe un número |
| Hacer obligatorio un campo de la petición | Sí | Las peticiones de antes ahora reciben 422 |
| Agregar un valor a una lista cerrada (un estado nuevo, `en-revision`) | Depende | Rompe a quien hacía un `switch` sin caso por defecto |

La primera fila tiene una condición importante. Agregar un campo es compatible solo si los clientes son **lectores tolerantes** (*tolerant readers*), el nombre que Martin Fowler le dio en 2011 a la costumbre de leer de una respuesta solo lo que se necesita e ignorar el resto. Un cliente que valida la respuesta contra un esquema que prohíbe campos extra se rompe con cualquier campo nuevo. Por eso conviene pedirle lo mismo a quien consume: ignora lo que no conoces.

`compatibilidad.py` compara dos respuestas de ejemplo, campo por campo, y clasifica cada diferencia. Es una versión mínima de lo que herramientas como oasdiff hacen sobre dos contratos OpenAPI completos (el contrato es el tema del capítulo 15), y que muchos equipos corren en la integración continua para que un cambio que rompe no llegue a producción por descuido.

## Versionar: cuándo crear `/api/v2`

La mejor versión nueva es la que no hace falta. Muchos cambios que parecen romper se pueden hacer compatibles con un poco de paciencia, con el patrón **expandir y contraer** (*expand and contract*, también llamado cambio en paralelo): primero se **agrega** lo nuevo junto a lo viejo (el campo `cliente` además de `clienteId`), se espera a que los clientes migren mirando quién sigue leyendo lo viejo, y solo entonces se **quita** lo viejo. Es lento, pero ningún cliente se rompe en el camino.

Cuando el cambio de fondo es grande (otra forma de representar los recursos, otras reglas de validación, un modelo nuevo), hace falta una **versión nueva** de la API: un contrato distinto que convive con el anterior durante un tiempo. Los lineamientos del capítulo 14 ponen la versión en la ruta, `/api/v1`, y la regla para pasar a `/api/v2` es simple: **solo por cambios que rompen**. Agregar un campo nunca justifica una versión.

En el proyecto, la versión 2 del pedido tiene un único cambio que rompe: el campo `clienteId` desaparece y en su lugar llega un objeto `cliente`, con el número y el nombre, para que la app no tenga que pedir el cliente aparte.

```
// GET /api/v1/pedidos/59521            // GET /api/v2/pedidos/59521
{"data": {"pedidoId": 59521,            {"data": {"pedidoId": 59521,
          "clienteId": 1042,                      "cliente": {"clienteId": 1042,
          "total": {...}, ...}}                               "nombre": "Renata Ortiz"},
                                                  "total": {...}, ...}}
```

La versión en la ruta no es la única opción. Hay APIs que la ponen en una cabecera (`Accept: application/vnd.tienda.v2+json`), en un parámetro (`?version=2`) o la fechan: Stripe, por ejemplo, identifica cada versión con una fecha y cada cuenta queda fijada en la versión del día en que empezó a usar la API. Lo que todas comparten es más importante que dónde va el número: las versiones conviven, cada una se prueba contra su propio contrato, y la vieja tiene fecha de retiro.

*Diagrama: **La vida de una versión: de nueva a apagada.** Una línea de tiempo horizontal con dos franjas, una por versión. La de `/api/v1` empieza en verde («activa»), pasa a ámbar el 1 de diciembre de 2026 («obsoleta: sigue respondiendo igual») y termina en gris el 30 de junio de 2027 («apagada: 410 Gone»). La de `/api/v2` empieza en verde poco antes del 1 de diciembre y sigue. Sobre la franja ámbar, las cabeceras que lleva cada respuesta de la v1: `Deprecation: @1796083200`, `Sunset: Wed, 30 Jun 2027 23:59:59 GMT` y `Link` con `rel="deprecation"`. Debajo, una curva que baja: el tráfico de la v1 según el registro del gateway, y los avisos a los clientes que siguen usándola.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-4))

## Retirar una API: avisos, cabeceras de obsolescencia y fecha de apagado

Publicar `/api/v2` es la parte fácil. Apagar `/api/v1` es la difícil, porque siempre hay alguien que sigue usándola. Retirar una versión con cuidado tiene tres pasos: declararla **obsoleta** (*deprecated*: sigue funcionando igual, pero ya no se recomienda y tiene fecha de fin), avisar por todos los medios, y **apagarla** (*sunset*) en la fecha anunciada.

Los avisos humanos son los de siempre: la documentación, un correo a los desarrolladores registrados, una nota en el registro de cambios. Pero hay un aviso que llega a todos los clientes, incluso a los que nadie conoce: la propia respuesta. Dos cabeceras estándar lo dicen en cada respuesta de la versión vieja:

- **`Deprecation`**, del [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) (marzo de 2025): la fecha desde la que el recurso es obsoleto. Su valor es una fecha de los campos estructurados de HTTP: una arroba seguida de los segundos desde el 1 de enero de 1970, en UTC. `Deprecation: @1796083200` es el 1 de diciembre de 2026 a las 00:00 UTC. La fecha puede estar en el pasado (ya es obsoleto) o en el futuro (lo será).
- **`Sunset`**, del [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) (mayo de 2019): cuándo es probable que el recurso deje de responder. Por razones históricas usa otro formato, la fecha HTTP de siempre: `Sunset: Wed, 30 Jun 2027 23:59:59 GMT`.

Las dos se acompañan de una cabecera `Link` que dice dónde leer la guía de migración, con la relación `rel="deprecation"` (definida en el [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)) o `rel="sunset"` (en el [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)). El [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) agrega dos reglas que conviene respetar: la fecha de `Sunset` no puede ser anterior a la de `Deprecation`, y declarar un recurso obsoleto **no cambia lo que hace**: sigue respondiendo exactamente igual hasta el apagado. `retiro.py` las arma así:

```
def cabeceras_de_retiro(obsoleto=OBSOLETO_V1, apagado=APAGADO_V1, guia=GUIA) -> dict[str, str]:
    if apagado < obsoleto:
        raise ValueError("Sunset no puede ser anterior a Deprecation (RFC 9745, sección 4)")
    return {"Deprecation": f"@{int(obsoleto.timestamp())}",
            "Sunset": format_datetime(apagado.astimezone(UTC), usegmt=True),
            "Link": f'<{guia}>; rel="deprecation"; type="text/html", <{guia}>; rel="sunset"; type="text/html"'}
```

Después de la fecha de apagado, la versión vieja no desaparece en silencio: responde `410 Gone` ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)), que dice «esto existió y ya no existe», con un código de error propio, `version-retirada`, y un mensaje que dice a dónde ir. Es mejor que un `404`, que deja a quien llama dudando si escribió mal la ruta.

Antes de apagar, se mira quién sigue llamando. El registro del gateway, con su campo `cliente`, dice exactamente quién usó `/api/v1` la última semana; con esa lista se escribe uno por uno, y si un cliente importante no llega a tiempo, se decide si se mueve la fecha. El capítulo 18 nombraba el riesgo contrario: las versiones viejas que nadie apagó, sin parches y sin dueño, son una puerta abierta.

### Práctica (en la terminal): Migrar una ruta al servicio nuevo y leer las cabeceras de retiro

Vas a levantar el sistema con la ruta `/api/v1/pedidos` ya migrada al servicio nuevo y a comparar las cabeceras con las del sistema viejo. Necesitas el proyecto con su entorno virtual activado y dos terminales. En la primera:

```
python -m cap23_gateway_y_evolucion.principal --migradas pedidos
```

En la segunda:

```
# Windows (PowerShell)
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/clientes/1042
python -c "import datetime as d; print(d.datetime.fromtimestamp(1796083200, d.UTC))"

# macOS y Linux
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/pedidos/59521
curl -i -H "Authorization: Bearer token-demo-renata" http://127.0.0.1:8000/api/v1/clientes/1042
python -c "import datetime as d; print(d.datetime.fromtimestamp(1796083200, d.UTC))"
```

1. Compara la tabla de rutas que imprime la primera terminal con la de la práctica anterior.
2. En la primera respuesta, busca `X-Servicio`, `Deprecation`, `Sunset` y `Link`, y compara el cuerpo con el que daba el sistema viejo.
3. Detén todo con Ctrl+C.

**Qué observar:** la tabla dice `/api/v1/pedidos -> pedidos (nuevo)` y la respuesta llega de `X-Servicio: pedidos` con `Deprecation: @1796083200`, `Sunset: Wed, 30 Jun 2027 23:59:59 GMT` y dos enlaces en `Link`, pero el cuerpo es idéntico al del sistema viejo: Renata no notó la mudanza. El comando de Python convierte la arroba en `2026-12-01 00:00:00+00:00`. El cliente 1042 sigue llegando de `X-Servicio: viejo`, porque esa ruta todavía no se migró.

## Strangler fig: reemplazar un sistema viejo por partes

El sistema viejo de Tienda Ejemplo, el monolito con el que todo empezó, tiene diez años de reglas acumuladas. Reescribirlo de una vez es tentador y casi siempre sale mal: durante meses hay dos sistemas, el nuevo no hace todo lo que hacía el viejo, y el día del cambio aparecen las reglas que nadie había documentado. Hay un camino más seguro.

> **Imagínalo así.** En las selvas tropicales crece una higuera estranguladora. Su semilla germina en lo alto de un árbol, echa raíces que bajan hasta el suelo y, año tras año, envuelve el tronco del árbol huésped. El árbol viejo sigue en pie y vivo mientras la higuera crece a su alrededor. Cuando por fin muere, la higuera ya se sostiene sola, con la misma forma que tenía el árbol.

Martin Fowler tomó esa imagen en 2004 para nombrar el patrón **strangler fig** (*strangler fig application*, la aplicación higuera estranguladora): reemplazar un sistema viejo construyendo el nuevo a su alrededor, una funcionalidad a la vez, mientras el viejo sigue atendiendo todo lo demás. La pieza que lo hace posible es una **fachada** (*facade*) delante de los dos que decide, ruta por ruta, quién atiende. En el proyecto, esa fachada es el gateway, y migrar una ruta es cambiar una línea de la tabla:

```
def tabla_de_rutas(viejo, nuevo, bff, migradas):
    return [Ruta("/api/v1/pedidos", nuevo if "pedidos" in migradas else viejo),
            Ruta("/api/v1/clientes", nuevo if "clientes" in migradas else viejo),
            Ruta("/api/v1/productos", viejo, publica=True),
            Ruta("/api/v2/pedidos", nuevo),
            Ruta("/bff", bff)]
```

*Diagrama: **El strangler fig en cuatro etapas.** Cuatro columnas de izquierda a derecha, cada una con la fachada (el gateway) arriba y los dos sistemas abajo. Etapa 1: todas las rutas (pedidos, clientes, productos, pagos) van al sistema viejo, grande y gris; el servicio nuevo es un brote pequeño. Etapa 2: la ruta de pedidos va al nuevo, con un 10 % de tráfico de prueba primero; el resto sigue al viejo. Etapa 3: pedidos y pagos van al nuevo; el viejo atiende clientes y productos y se ve más chico. Etapa 4: todo va al nuevo y el viejo aparece tachado, «se apaga». Debajo de cada etapa, una barra con el porcentaje de tráfico de cada sistema.* ([ver el diagrama](https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-diagrama-5))

Cada migración sigue el mismo ciclo. Se escribe la funcionalidad en el servicio nuevo, respetando **el mismo contrato** que el viejo (el cuerpo que comparó la práctica es idéntico). Se prueba con las pruebas de contrato del capítulo 24. Se manda primero una parte pequeña del tráfico, como en un despliegue canario de [DevOps](https://aaramirez.github.io/devops/temario.html), y se comparan errores y latencias. Si algo anda mal, se vuelve a apuntar la ruta al viejo con un cambio de configuración: esa reversión instantánea es la gran ventaja del patrón. Y cuando la última ruta se migra, el sistema viejo se apaga.

Dos cosas complican el camino en la vida real. Los datos: si el sistema viejo y el nuevo escriben en bases distintas, durante la migración hay que sincronizarlas, con el outbox o con los eventos de los capítulos 20 y 21. Y la tentación de mejorar el contrato al migrar: si el servicio nuevo cambia la forma de la respuesta, la migración deja de ser invisible y se convierte en un cambio que rompe, con su versión, sus avisos y su fecha de retiro.

> **Laboratorio interactivo: Strangler fig: mueve rutas del sistema viejo al nuevo una a una y mira el tráfico**
>
> Cinco rutas de la tienda, cada una con su tráfico por minuto. Para cada una, elige si la atiende el sistema viejo, un 10 % el nuevo (canario) o el nuevo completo, y mira cómo se reparte el tráfico, qué errores aparecen y cuándo el sistema viejo queda sin tráfico y se puede apagar. Una de las rutas esconde un error en el servicio nuevo: el canario lo descubre con poco daño. Simulado, con tráfico y tasas de error fijas.
>
> Tráfico simulado por minuto. El sistema viejo falla en el 0,5 % de las peticiones; el servicio nuevo, en el 0,1 %, salvo en una ruta.
>
> Se usa en la página: https://aaramirez.github.io/backend/23-gateway-y-evolucion.html#23-lab-2

> **Un caso real.** Fowler cuenta en su artículo de dónde salió la imagen: en unas vacaciones en las selvas de Queensland, en 2001, vio higueras estranguladoras, y el reemplazo gradual del árbol huésped le recordó la forma en que veía a sus colegas modernizar sistemas viejos. Un par de años después publicó la metáfora con el título «Strangler Application». Más tarde le cambió el nombre a «Strangler Fig Application», porque, a medida que el término se hacía popular, le incomodaba la violencia de «estrangular» sola. El patrón quedó como la forma recomendada de modernizar sistemas grandes, y los proveedores de nube lo incluyen hoy en sus guías públicas de arquitectura.

> **En la práctica.** Un buen orden para Tienda Ejemplo: primero el gateway delante del sistema viejo, sin cambiar nada (ya se gana el registro de quién usa qué). Después, la versión 2 solo donde haga falta un cambio que rompe, con `Deprecation` y `Sunset` en la versión 1 desde el primer día, y el registro del gateway para saber quién falta migrar. Y en paralelo, el strangler fig para mover el monolito al servicio de pedidos, una ruta a la vez, siempre con el mismo contrato. El BFF aparece cuando la app y la web empiezan a pedir cosas distintas, y la malla de servicios, cuando son tantos servicios que la resiliencia en el código ya no se puede mantener igual en todos.

## Lo que te llevas

**API Gateway, BFF y strangler fig.** Una sola puerta de entrada resuelve una vez lo que todas las peticiones tienen en común: enrutar, autenticar, limitar y observar, con el mismo sobre de error que los servicios, aunque la autorización de cada recurso siga siendo de cada servicio. El BFF le da a cada pantalla la vista que necesita, sin llevarse las reglas de negocio. La malla de servicios saca del código el tráfico interno (timeouts, reintentos, mTLS y trazas) y lo pone en sidecars configurados desde un plano de control. Con el tiempo, la API cambia: agregar es compatible si los clientes leen con tolerancia; quitar, renombrar o cambiar un tipo rompe, y solo eso justifica `/api/v2`. La versión vieja se retira con aviso, con `Deprecation` y `Sunset` en cada respuesta, y se apaga con un `410 Gone`. Y un sistema viejo se reemplaza ruta por ruta, detrás de una fachada que permite volver atrás. En el capítulo siguiente, todo esto se prueba: el caso de uso, la base de datos, la API, el contrato y los mensajes.

## Pruébate

### Pruébate

- **¿Qué cuatro tareas resuelve un API Gateway en un solo lugar?**
  Respuesta: Enrutar cada petición al servicio que corresponde, autenticar al cliente con su token, limitar la tasa de peticiones por cliente y observar: ponerle un traceId a cada petición y registrar qué pasó con ella.
- **Si el gateway ya verificó el token de Renata, ¿por qué el servicio de pedidos todavía tiene que revisar algo?**
  Respuesta: Porque el gateway autentica (sabe quién es), pero no autoriza cada recurso: no sabe si el pedido que pide es de ella. Esa autorización por objeto, la que evita el BOLA, la hace el servicio.
- **¿En qué se diferencia un BFF de un API Gateway?**
  Respuesta: El gateway resuelve lo común a todas las peticiones y no sabe nada de pantallas. El BFF es un backend por tipo de cliente que arma exactamente la vista que esa pantalla necesita, a partir de los servicios generales.
- **¿Por qué agregar un campo a la respuesta es compatible, pero cambiar `"173.70"` por `173.7` rompe?**
  Respuesta: Un campo nuevo no lo lee nadie, y un lector tolerante lo ignora. Cambiar el tipo de un campo que los clientes ya leen hace que reciban un número donde esperaban un texto, y su código falla.
- **¿Qué dicen `Deprecation: @1796083200` y `Sunset: Wed, 30 Jun 2027 23:59:59 GMT`?**
  Respuesta: Que el recurso es obsoleto desde el 1 de diciembre de 2026 a las 00:00 UTC (los segundos desde 1970, [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)), y que probablemente dejará de responder el 30 de junio de 2027 ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)). Mientras tanto, sigue funcionando igual.
- **¿Qué hace posible el strangler fig y qué ventaja da?**
  Respuesta: Una fachada delante del sistema viejo y del nuevo que decide, ruta por ruta, quién atiende. Permite migrar una funcionalidad a la vez y volver atrás con solo cambiar la configuración de una ruta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los campos estructurados de HTTP ([RFC 9651](https://www.rfc-editor.org/rfc/rfc9651)) y qué otros tipos de valores define, además de las fechas con arroba?
   Pista: busca «[RFC 9651](https://www.rfc-editor.org/rfc/rfc9651) Structured Field Values for HTTP».
2. ¿Qué es el «tiempo Unix» y qué pasará en 2038 con los programas que lo guardan en 32 bits?
   Pista: busca «problema del año 2038».
3. ¿Qué es la Ley de Hyrum y qué dice sobre los cambios que «no deberían» romper a nadie?
   Pista: busca «Hyrum's Law».
4. ¿Cómo funciona el versionado por fechas de Stripe y qué hace su capa de compatibilidad con las versiones viejas?
   Pista: busca «Stripe APIs as infrastructure: future-proofing Stripe with versioning».
5. ¿Qué es el patrón de «captura de cambios de datos» (*change data capture*) y por qué se usa para sincronizar un sistema viejo con uno nuevo durante un strangler fig?
   Pista: busca «change data capture Debezium strangler».

## Para saber más

### Para saber más

- [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html) · el artículo de Martin Fowler que nombró el patrón, con la historia de la higuera, en inglés
- [Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/) · Sam Newman describe el BFF, cuándo conviene y sus riesgos, en inglés
- [RFC 9745: The Deprecation HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc9745.html) · la norma de la cabecera Deprecation y la relación de enlace deprecation, en inglés
- [RFC 8594: The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594.html) · la norma de la cabecera Sunset, en inglés
- [Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html) · Martin Fowler explica por qué un cliente debe leer solo lo que necesita, en inglés
- [What is Istio?](https://istio.io/latest/docs/overview/what-is-istio/) · la documentación de Istio sobre la malla de servicios, sus sidecars y el modo ambient, en inglés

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

---

# Prompts para generar un backend de producción

*Pídele a un asistente de IA «un endpoint para crear pedidos» y en un minuto tendrás uno que funciona en la demo: recibe un JSON y devuelve otro. También tendrá el precio en manos del cliente, el dinero en coma flotante, un secreto en el código y ninguna prueba. Este capítulo convierte todo lo que el curso enseñó en instrucciones por escrito: el archivo de instrucciones del servicio, un prompt para cada pieza (el esqueleto, el endpoint con su contrato, la persistencia, la seguridad y la resiliencia) y una lista de criterios de producción que se comprueba con pruebas, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/backend/25-prompts-backend-produccion.html.

## La distancia entre una demo y un servicio en producción: lo que el asistente omite si no se pide

Diego Paz quiere probar un asistente de código con el servicio de pedidos de Tienda Ejemplo. Escribe lo más natural:

```
Haz un endpoint en Python para crear pedidos.
```

En un minuto tiene una función de doce líneas que recibe un JSON, suma el total, avisa al inventario y devuelve `{"success": true, "pedido": {...}}`. La prueba a mano y funciona. El código está en `cap25_prompts_backend_produccion/generado/demo.py` (lo escribió a mano el autor del curso, imitando lo que suele devolver un asistente con un pedido así, y el archivo lo dice). Leído con lo que enseñó este curso, tiene un problema en casi cada línea:

```
PASARELA_TOKEN = "tok_demo_9f8e7d"            # el secreto, en el código

def crear_pedido(cuerpo: str) -> dict:
    datos = json.loads(cuerpo)
    total = 0.0
    for linea in datos["lineas"]:
        total += linea["precio"] * linea["cantidad"]          # el precio lo manda el cliente
    urllib.request.urlopen("http://inventario.interno/reservar",  # sin timeout
                           data=json.dumps(datos).encode())
    print("pedido creado para", datos["email"], "por", total)  # un dato personal en el registro
    return {"success": True, "pedido": {"cliente": datos["clienteId"], "total": total}}
```

> **Imagínalo así.** Es como pedirle a un constructor «hazme una casa» sin planos. Te entrega, rápido, cuatro paredes y un techo: desde la calle parece una casa. Pero no tiene cimientos calculados para el suelo, la instalación eléctrica no tiene disyuntor, la puerta no tiene cerradura y nadie inspeccionó nada. No es que el constructor sea malo: hizo exactamente lo que le pediste, y lo que no pediste lo resolvió de la forma más rápida. Los planos, las normas y la inspección son los que convierten cuatro paredes en una casa habitable.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es el código de un tutorial. El código de un tutorial resuelve el camino feliz y nada más. Todo lo que separa una demo de un servicio en producción son, justamente, las cosas que nadie ve cuando todo sale bien: qué pasa con una entrada mala, con un cliente que no es el dueño, con un reintento, con una dependencia caída, con un secreto, con un registro que alguien lee. Este curso dedicó un capítulo a cada una, y ninguna aparece si no se pide.

El método general para trabajar con asistentes y agentes de código (pedir con contexto, objetivo, restricciones y criterio de terminado, pedir un plan antes del código, escribir instrucciones permanentes para el proyecto y revisar lo generado con más desconfianza, no con menos) está en [Ingeniería de software, cap. 11 «Programar con asistentes y agentes de IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), y este capítulo lo da por sabido. Lo que agrega son los prompts especializados de un backend: qué escribir para que el servicio que sale tenga contrato, validación, seguridad, persistencia correcta, resiliencia y pruebas. Los prompts propios de TypeScript (modo estricto, validación con Zod, tipos compartidos) están en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html), y se combinan con estos cuando el backend se escribe en ese lenguaje.

*Diagrama: **Lo que se ve y lo que falta: la demo frente al servicio de producción.** Un iceberg. Sobre la línea del agua, la parte pequeña que la demo sí tiene: recibe un JSON, suma un total, devuelve un JSON. Bajo el agua, la parte grande que falta, en franjas, cada una con el capítulo del curso que la explica: contrato y sobre de respuesta (14 y 15), validación en el borde (14), dinero en Decimal (14), idempotencia (16), autenticación y autorización por recurso (11 y 18), secretos fuera del código (18), migraciones y transacciones (9), timeouts, reintentos y circuit breaker (22), registros y trazas (23), pruebas por capa (24). A la derecha, el contador de criterios: la demo cumple 0 de 12; la versión de producción, 12 de 12.* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-1))

### Práctica (en la terminal): Revisa la demo y la versión de producción con la lista de criterios

Vas a pasar las dos versiones de «crear pedido» por la revisión automática de criterios del capítulo y a correr las pruebas de la versión de producción. Necesitas el proyecto `pedidos-ejemplo` con su entorno virtual activado, como en el capítulo 1. Desde la carpeta del proyecto:

```
python -m cap25_prompts_backend_produccion.criterios
python -m pytest cap25_prompts_backend_produccion/generado/test_produccion.py -v
```

1. Lee la tabla de cada archivo: qué criterios marca `sí` y cuáles `NO`.
2. Abre `cap25_prompts_backend_produccion/generado/demo.py` y encuentra, para tres criterios en `NO`, la línea que los incumple.
3. En la salida del segundo comando, empareja cada prueba con un criterio de la tabla.

**Qué observar:** `demo.py: cumple 0 de 12` y `produccion.py: cumple 12 de 12`. Las nueve pruebas de la versión de producción pasan, y casi todas prueban un error, no el camino feliz: `test_sin_identidad_es_401`, `test_el_cuerpo_no_puede_traer_precio_ni_estado`, `test_con_inventario_caido_el_pedido_se_crea_y_el_circuito_se_abre`. La tabla es una heurística que busca texto en el código; lo que de verdad vigila cada criterio es su prueba.

## El archivo de instrucciones del servicio: arquitectura por funcionalidad, convenciones, comandos y reglas que no se negocian (el método general está en Ingeniería de software)

Repetir en cada prompt que el dinero va en `Decimal` y que el error lleva `traceId` es tedioso y frágil: el día que se olvida, el asistente vuelve al tutorial. Lo que vale para todo el servicio va una sola vez en el **archivo de instrucciones** (*instructions file*) del repositorio, que el agente lee al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta, como explica el capítulo 11 de «Ingeniería de software». Lo que ese capítulo enseña en general, aquí se llena con lo que un backend no puede negociar.

El proyecto trae uno de ejemplo, `cap25_prompts_backend_produccion/AGENTS.ejemplo.md`, en siete partes. La parte que más pesa es el contrato de la API, porque es la que el asistente inventa distinto cada vez si no se le dice:

```
## Contrato de la API (no se negocia)
- Rutas bajo /api/v1, recursos en plural y kebab-case; JSON en camelCase.
- Éxito: {"data": ...}. Nunca "success" ni otros campos al lado de data.
- Error: {"error": {"codigo": "kebab-case", "mensaje": "...", "detalles": [...]}, "traceId": "..."}.
- Dinero: {"monto": "173.70", "moneda": "USD"}, con Decimal; nunca float. Fechas: ISO 8601 con zona.
- POST que crea o cobra: acepta Idempotency-Key y la respeta.
- Primero el contrato: si cambias una respuesta, cambia antes contrato/ y las pruebas de contrato.
```

Las otras seis partes dicen qué es el servicio; la **arquitectura** (por funcionalidad, como las rebanadas verticales del capítulo 5, con el caso de uso sin HTTP ni SQL y la configuración por variables de entorno); la **seguridad** (la identidad llega del gateway en `X-Cliente-Id`, el pedido de otro cliente responde `404`, ningún secreto ni dato personal en los registros); la **operación** (registros JSON con traceId, timeout en toda llamada de red, circuit breaker delante de la pasarela); los **comandos** con que el agente se comprueba solo (`python -m pytest` y `python -m ruff check .`); las **reglas para el agente** (sin paquetes nuevos sin preguntar, sin `noqa` para callar al linter, un plan antes de cada cambio no trivial); y qué significa **terminado**.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones del servicio (`AGENTS.md`): lo que vale siempre, con sus siete partes como etiquetas (qué es, arquitectura, contrato, seguridad, operación, comandos, reglas y terminado). En el medio, los prompts por pieza, uno al lado del otro: esqueleto, endpoint, persistencia, seguridad, resiliencia; cada uno agrega lo propio de su tarea. Debajo, el pedido del día: «cancelar pedido», con su objetivo y su criterio de terminado. Abajo, separada por una línea gruesa, la comprobación: la lista de 12 criterios y las pruebas que vigilan cada uno, con la nota «el asistente lee las tres de arriba y casi siempre las sigue; la de abajo es la que no se salta».* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-2))

Dos advertencias del capítulo 11 valen doble en un backend. El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso las reglas que no pueden fallar (el sobre, la autorización por recurso, la idempotencia) tienen además una prueba que las vigila. Y el archivo es **corto y concreto**: «el error es `{"error": {"codigo", …}, "traceId"}`» rinde mucho más que «maneja bien los errores». Si una regla no cabe en una línea, probablemente es un prompt, no una instrucción permanente.

## Prompt para el esqueleto: estructura por funcionalidad, configuración por entorno, salud del servicio y registros estructurados

Con el archivo de instrucciones en su lugar, el primer prompt pide el esqueleto: lo que todo servicio necesita antes de su primera funcionalidad, y lo que más cuesta agregar después. Los prompts del capítulo están en `cap25_prompts_backend_produccion/prompts/`, cada uno en su archivo:

### Prompt para la IA: Prompt para el esqueleto del servicio de pedidos

```
Contexto: servicio de pedidos de Tienda Ejemplo, Python 3.11, solo biblioteca estándar y SQLite.
Lee AGENTS.md antes de empezar y síguelo.

Objetivo: el esqueleto del servicio, todavía sin funcionalidades de negocio.
- Estructura por funcionalidad: pedidos/crear/ y pedidos/consultar/, cada una con su caso de uso,
  su repositorio, su ruta y sus pruebas.
- Configuración por variables de entorno (PUERTO, RUTA_BASE, NIVEL_REGISTRO), leída en un solo lugar,
  con valores por defecto para desarrollo y un error claro si falta una obligatoria en producción.
- GET /salud (el proceso vive) y GET /salud/lista (puede atender: la base responde), sin autenticación.
- Registros en JSON, una línea por petición, con traceId (el de X-Trace-Id o uno nuevo), método, ruta,
  código y milisegundos.
- Apagado ordenado: al recibir la señal de terminar, deja de aceptar y termina las peticiones en curso.

Restricciones: sin paquetes nuevos; nada de print; ningún secreto ni valor de producción en el código.
Terminado: pruebas de /salud, de una variable obligatoria que falta y de una línea de registro con su
traceId; python -m pytest y python -m ruff check . en verde.
Antes de escribir código, dame un plan corto y espera mi visto bueno.
```

Cada línea del objetivo viene de un capítulo del curso. Las dos rutas de salud son las que usan el balanceador y el orquestador del capítulo 22 para decidir si mandarle tráfico a una réplica: una dice «estoy vivo», la otra «puedo atender». Los registros con traceId son los que el gateway del capítulo 23 ya escribe, y el mismo traceId une una línea del gateway con la del servicio. El apagado ordenado es el que el capítulo 1 dejó pendiente para producción. Al revisar la respuesta, mira tres cosas: que no haya un `print` escondido, que la configuración se lea en un solo lugar (y no con `os.environ` repartido por todo el código) y que `/salud/lista` de verdad consulte la base.

## Prompt para un endpoint completo: contrato OpenAPI primero, validación, errores con *Problem Details*, idempotencia y pruebas

El segundo prompt es el más largo, porque un endpoint es donde se juntan casi todos los criterios. Y empieza por donde el capítulo 15 enseñó a empezar: **el contrato primero**. Pedir el contrato antes del código obliga al asistente (y a ti) a decidir la forma de la petición, de la respuesta y de cada error antes de escribir una línea, y deja un documento que los consumidores pueden revisar.

### Prompt para la IA: Prompt para el endpoint «crear pedido»

```
Contexto: el esqueleto ya existe; sigue AGENTS.md.
Objetivo: POST /api/v1/pedidos, la funcionalidad «crear pedido», con el contrato primero.

1. Contrato: agrega la operación a contrato/openapi.yaml: la petición, el 201 con Location y
   {"data": Pedido}, y los errores 400, 401 y 422 con el sobre de error del proyecto, reutilizado
   desde components. Muéstrame el contrato y espera mi visto bueno antes del código.
2. Validación en el borde: el cliente sale de X-Cliente-Id, nunca del cuerpo; lineas no vacía; cada
   sku existe en el catálogo; cantidad es un entero de 1 a 99. Error 422 pedido-invalido con un detalle
   por campo: {"campo": "lineas[1].cantidad", "codigo": "cantidad-invalida"}.
3. Errores con el sobre del proyecto: {"error": {"codigo", "mensaje", "detalles"}, "traceId"}, con
   códigos en kebab-case. No uses application/problem+json (Problem Details, RFC 9457): el proyecto
   eligió su propio sobre.
4. Idempotency-Key: la misma clave con el mismo cuerpo devuelve la respuesta guardada; la misma clave
   con otro cuerpo responde 422 clave-reutilizada.
5. Dinero en Decimal y en JSON como {"monto": "173.70", "moneda": "USD"}.

Terminado: pruebas unitarias del caso de uso; de API (201 con Location y cada error con su código y su
traceId); de idempotencia (reintento con la misma clave y con otro cuerpo); y la prueba de contrato
en verde.
```

El punto 3 merece una explicación, porque es donde el asistente más duda. El formato de error tiene un estándar público: **Problem Details** (*problem details for HTTP APIs*), definido en el [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (julio de 2023, que reemplazó al [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807)), con el tipo de contenido `application/problem+json` y los campos `type`, `title`, `status`, `detail` e `instance`. Muchos asistentes lo proponen por su cuenta, y es una buena elección para una API nueva sin lineamientos propios. Pero Tienda Ejemplo ya eligió su sobre en el capítulo 14, el mismo que usan sus otros servicios, sus clientes y los cursos vecinos; mezclar los dos en un mismo sistema obliga a cada cliente a entender dos formatos de error. Por eso el prompt **nombra la alternativa y la descarta por escrito**: si no lo hiciera, cada endpoint podría salir con un formato distinto según el día. Si tu proyecto eligió Problem Details, el prompt dice lo contrario con la misma claridad, y el capítulo 14 explica cuándo conviene cada uno.

Al revisar la respuesta, busca tres trampas habituales. La primera: el `clienteId` leído del cuerpo, que permite crear pedidos a nombre de otro. La segunda: la validación que solo comprueba el tipo (`cantidad` es un número) y deja pasar el cero, el negativo o el `true`, que en Python es un entero. La tercera: la idempotencia que guarda la clave, pero no la huella del cuerpo, y devuelve el pedido viejo cuando llega la misma clave con otro pedido.

## Prompt para la persistencia: migraciones, transacciones e índices

La persistencia es donde el código generado parece más correcto y falla más tarde. Un repositorio que funciona contra la base vacía de la demo puede no tener transacciones, guardar el dinero como `REAL`, armar el SQL concatenando texto o depender de un índice que nadie creó. Ninguna de esas cosas se nota con diez pedidos. Este prompt las pide todas, con lo que enseñó el capítulo 9:

### Prompt para la IA: Prompt para la persistencia de pedidos

```
Objetivo: el repositorio SQLite de pedidos; sigue AGENTS.md.
- Migraciones numeradas (PRAGMA user_version) que se aplican solas al arrancar. Una migración publicada
  no se edita: los cambios van en una nueva.
- El pedido y sus líneas se guardan en una sola transacción: si algo falla, no queda nada.
- Restricciones en la base, no solo en el código: CHECK del estado y de cantidad > 0, claves primarias y
  foráneas (PRAGMA foreign_keys = ON).
- Dinero como TEXT decimal, nunca REAL. Fechas ISO 8601 con zona.
- Índices para las consultas que existen (pedidos por cliente_id ordenados por creado_en). Muéstrame el
  EXPLAIN QUERY PLAN de cada consulta antes y después del índice.
- Solo consultas parametrizadas; nunca SQL armado con texto.

Terminado: pruebas de integración contra un archivo SQLite nuevo en cada prueba: ida y vuelta, una
restricción violada, una transacción que se deshace y una base que empieza limpia.
```

Dos líneas de este prompt son las que más rinden. La que pide **el plan de la consulta** antes y después del índice convierte «agregué un índice» en algo que se puede comprobar: si el plan sigue diciendo que recorre la tabla entera, el índice no sirve. Y el criterio de terminado pide exactamente las cuatro pruebas de integración del capítulo 24: sin la de la transacción que se deshace, un repositorio sin transacción pasa todas las demás. El SQL a fondo y la teoría de las transacciones están en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

## Prompt para la seguridad: autenticación, autorización por recurso, límites de uso y secretos fuera del código

La seguridad es el criterio que un asistente menos supone, porque el camino feliz nunca la necesita. El prompt lleva al código lo que el capítulo 18 enseñó con el OWASP API Security Top 10, y le pide una prueba a cada punto:

### Prompt para la IA: Prompt para la seguridad del servicio de pedidos

```
Objetivo: la seguridad del servicio de pedidos; sigue AGENTS.md.
- Autenticación: la identidad llega en X-Cliente-Id, que pone el gateway; sin ella, 401 no-autenticado.
  Nunca tomes la identidad del cuerpo ni de la ruta.
- Autorización por recurso: en cada lectura y cada cambio de un pedido, compara su cliente con el
  autenticado. Si no es suyo, 404 pedido-no-encontrado (no 403: no reveles que existe).
- Asignación masiva: el cuerpo solo puede traer los campos del contrato; estado, total y pedidoId nunca
  vienen del cliente. Un campo de más es 422 con su detalle.
- Límites de uso: cuerpo de hasta 64 KB (413 si se pasa) y hasta 50 líneas por pedido (422).
- Secretos desde el entorno; ninguno en el código, en las pruebas ni en los registros. Nada de correos ni
  teléfonos en los registros.

Terminado: pruebas de 401, de un pedido ajeno (404), de un campo prohibido en el cuerpo y de un cuerpo
demasiado grande.
```

La autorización por recurso es la que más se escapa, porque el código que la olvida funciona perfectamente para su dueño: Renata ve su pedido, y también el de cualquiera si cambia el número en la ruta. Es el BOLA del capítulo 18, el primero de la lista de OWASP. El prompt no se conforma con pedirla: exige la prueba de un pedido ajeno, la única que lo detecta. Y fija la respuesta (`404`, no `403`) para que el servicio no confirme que el pedido existe. Los ataques en sí, desde el lado de quien los hace, están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

## Prompt para resiliencia y operación: tiempos de espera, reintentos, *circuit breaker*, métricas y trazas

El último prompt de construcción pide lo que el capítulo 22 armó a mano. Un asistente casi nunca pone un timeout por su cuenta, porque el código del tutorial llama a una dependencia que siempre contesta:

### Prompt para la IA: Prompt para la resiliencia y la operación

```
Objetivo: la resiliencia y la operación de las llamadas a inventario y a la Pasarela Ejemplo; sigue AGENTS.md.
- Timeout en cada llamada: 2 s a inventario y 5 s a la pasarela, dentro del presupuesto de la petición.
- Reintentos solo de lo idempotente (el cobro, con su Idempotency-Key): 3 intentos, espera exponencial con
  jitter, en esta capa y en ninguna otra.
- Un circuit breaker por dependencia: se abre con 5 fallos seguidos y prueba a los 10 s. Con el circuito
  abierto, el pedido queda creado con el pago «por confirmar»; nunca un 500.
- Métricas: peticiones por ruta y código, latencia en histograma (p50, p95 y p99) y estado de cada circuito.
- Trazas: propaga la cabecera traceparent (W3C Trace Context) a inventario y a la pasarela.

Terminado: pruebas con una pasarela simulada lenta, caída y que se recupera, con un reloj falso: ninguna
prueba espera de verdad.
```

Fíjate en que el prompt no dice «haz el servicio resiliente»: da números (2 s, 3 intentos, 5 fallos, 10 s) y la respuesta degradada exacta. Con «resiliente», el asistente elige por ti, y suele elegir reintentar todo, en todas las capas, sin jitter, que es la manada atronadora del capítulo 22. Las métricas en histograma son las que permiten leer percentiles en producción, como pedía el capítulo 24, y la cabecera `traceparent`, del estándar W3C Trace Context, es la que usan OpenTelemetry y la mayoría de las herramientas de trazas. Cómo se recogen y se miran en producción es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **Un prompt por pieza, en orden, y lo que cada uno agrega.** Una fila de seis estaciones conectadas por flechas: esqueleto, endpoint, persistencia, seguridad, resiliencia y revisar. Debajo de cada estación, lo que agrega al servicio: el esqueleto, estructura, configuración, salud y registros; el endpoint, contrato, validación, sobre e idempotencia; la persistencia, migraciones, transacciones e índices; la seguridad, 401, autorización por recurso, límites y secretos; la resiliencia, timeouts, reintentos, breaker, métricas y trazas; la revisión, la lista de criterios y sus pruebas. Una barra por debajo de toda la fila que crece de izquierda a derecha: los criterios cumplidos, de 0 a 12. Encima de todo, una franja fija: el archivo AGENTS.md, que cada estación lee.* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-3))

> **Laboratorio interactivo: Arma el prompt por piezas: activa cada criterio (validación, idempotencia, trazas, límites) y mira el código y las pruebas que se agregan**
>
> Empieza con el prompt corto «crea un endpoint para crear pedidos» y agrega, una a una, las piezas del capítulo: el archivo de instrucciones, el contrato primero, la validación, la idempotencia, la autorización, los límites, los timeouts y el breaker, y las trazas. Mira cómo crece el prompt, qué líneas aparecen en el código simulado que devuelve el asistente, qué pruebas se suman y cuántos de los 12 criterios se cumplen. Fíjate en qué criterios no llegan nunca si no los pides.
>
> Se usa en la página: https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-lab-2

## Revisar lo generado: la lista de criterios de producción y las pruebas que deben pasar

Con los cinco prompts, el asistente devuelve algo parecido a `generado/produccion.py`. Parecido, no igual: el mismo prompt da respuestas distintas cada vez, y alguna puede olvidar un criterio aunque el prompt lo pida. Por eso el trabajo no termina cuando el asistente dice «listo»: termina cuando cada criterio de la lista tiene una prueba que lo vigila y esa prueba pasa.

La lista de criterios de producción del capítulo está en `criterios.py`. Son doce, y cada uno trae la prueba que de verdad lo vigila:

| Criterio | Qué se pide | La prueba que lo vigila |
|---|---|---|
| sobre | el éxito en `{"data": ...}`, sin `success` | una de API que mira las claves del cuerpo |
| errores | código en `kebab-case`, mensaje y `traceId` | una de API por cada error |
| validacion | la entrada se valida en el borde: 422 con detalles por campo | una con una línea inválida |
| dinero | `Decimal`, nunca `float` | una unitaria que suma 90,80 exactos |
| idempotencia | los `POST` respetan `Idempotency-Key` | una que reintenta con la misma clave |
| autorizacion | sin identidad, 401; el recurso de otro, 404 | una de 401 y una de recurso ajeno |
| asignacion-masiva | el cuerpo no trae precios, estados ni identificadores | una con un campo prohibido |
| secretos | ningún secreto en el código | un escáner de secretos en la integración continua |
| timeouts | toda llamada de red lleva timeout | una con la dependencia lenta |
| registros | JSON con `traceId`, sin `print` ni datos personales | una que lee la línea de registro |
| resiliencia | circuit breaker y degradación, sin 500 | una con la dependencia caída |
| pruebas | cubren los errores, no solo el camino feliz | las pruebas mismas, rotas a propósito |

`criterios.py` también busca en el código una señal de cada criterio: que aparezca `Idempotency-Key`, que no haya `print(`, que toda llamada a `urlopen(` lleve `timeout=`. Es una revisión gruesa, a propósito: sirve para que ningún criterio se olvide en la revisión, no para aprobar un cambio. Un código puede mencionar `Idempotency-Key` y no respetarla. La aprobación la da la columna de la derecha.

*Diagrama: **El ciclo de revisión de lo generado.** Un círculo de cinco pasos en el sentido del reloj. ① Pedir: el prompt de la pieza, con el archivo de instrucciones detrás. ② Generar: el asistente devuelve el código y dice «listo». ③ Revisar con la lista: la revisión gruesa de criterios.py marca los que faltan. ④ Correr las pruebas: las de contrato, integración, API y las de cada criterio; en naranja, «una prueba que pasa sin el código nuevo no prueba nada». ⑤ Volver a pedir lo que falta, citando el criterio y la prueba que falla. Del paso ④ sale una flecha hacia afuera, en verde: «todas pasan y se leyó el código: terminado». En el centro: «el asistente no supone los criterios: se piden por escrito y se comprueban con pruebas».* ([ver el diagrama](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-diagrama-4))

Para revisar lo que generó, el asistente mismo puede ayudar, con un prompt que le pida contrastar su código con la lista **sin cambiar nada** (`prompts/06-revisar.md`): por cada criterio, dónde se cumple (archivo y línea) o qué falta, y qué prueba fallaría si se rompiera. La respuesta no se cree a ciegas, pero ordena la revisión: es más fácil comprobar «la línea 74 respeta la clave» que buscar la idempotencia en todo el archivo. Y la última comprobación es la del capítulo 11 de «Ingeniería de software»: rompe el código a propósito y mira si alguna prueba se pone roja. Si quitas la comparación del cliente con el dueño del pedido y todas las pruebas siguen en verde, el criterio de autorización no tiene quien lo vigile.

> **Laboratorio interactivo: Demo o producción: el endpoint «crear pedido» generado con un prompt corto y con uno completo, y la lista de criterios que cumple cada uno**
>
> Compara lado a lado las dos versiones de «crear pedido» del proyecto. Elige un criterio de la lista y mira, en cada versión, la línea que lo cumple o lo incumple; o elige una petición (sin identidad, con el precio en el cuerpo, un reintento con la misma clave, el inventario caído) y mira qué responde cada versión. El código es el de `generado/demo.py` y `generado/produccion.py`, y las respuestas son las que dan sus pruebas.
>
> Se usa en la página: https://aaramirez.github.io/backend/25-prompts-backend-produccion.html#25-lab-1

### Práctica (en la terminal): Pide «cancelar pedido» a un asistente y corre sus pruebas de contrato y de integración

Vas a pedirle a un asistente de IA (el que uses: un chat o un agente de código) el endpoint «cancelar pedido» con el prompt del capítulo, y a comprobarlo con las pruebas que ya están escritas. Necesitas el proyecto con su entorno virtual activado. Primero, mira las pruebas fallar:

```
python -m pytest cap25_prompts_backend_produccion/rojo_cancelar.py
```

1. Copia en el asistente el contenido de `cap25_prompts_backend_produccion/prompts/07-cancelar.md`. Si es un chat que no ve tus archivos, pega también `AGENTS.ejemplo.md` y `generado/produccion.py`.
2. Pon lo que te devuelva en `cap25_prompts_backend_produccion/cancelar.py` y corre:

```
python -m pytest cap25_prompts_backend_produccion/rojo_cancelar.py
python -m cap25_prompts_backend_produccion.criterios cap25_prompts_backend_produccion/cancelar.py
python -m ruff check .
```

3. Por cada prueba que falle, vuelve a pedirle al asistente lo que falta, citando el nombre de la prueba y su mensaje, hasta llegar a `7 passed`.
4. Compara tu `cancelar.py` con `cancelar_resuelto.py`.

**Qué observar:** al principio, `7 failed` con `NotImplementedError`. Anota qué pruebas pasaron con la primera respuesta del asistente y cuáles tuviste que volver a pedir: las que más se escapan suelen ser el pedido de otro cliente (que tiene que dar el mismo `404` que uno inexistente), cancelar dos veces (que tiene que dar la misma respuesta) y la línea de registro con el traceId. El resultado depende del asistente y del día: el mismo prompt puede dar respuestas distintas, y por eso lo que decide son las pruebas, no la confianza en la respuesta.

> **En la práctica.** En un equipo que ya trabaja así, el archivo de instrucciones vive en el repositorio y se revisa en las *pull requests* como cualquier otro código; los prompts por pieza se guardan en una carpeta compartida y se mejoran cada vez que un asistente olvida algo; y la lista de criterios es la misma que usa la revisión humana del capítulo 10 de «Ingeniería de software». La integración continua corre las pruebas de cada criterio, el escáner de secretos y el linter en cada cambio, lo haya escrito una persona o un asistente. Y una regla simple evita la mayoría de los problemas: ningún código generado se integra sin que alguien lo haya leído y haya visto fallar la prueba que lo vigila.

## Lo que te llevas

**Los criterios de producción se piden por escrito y se comprueban con pruebas; el asistente no los supone.** Un prompt corto da una demo: el camino feliz de un tutorial, sin contrato, sin validación, sin seguridad y sin pruebas. Lo que separa una demo de un servicio en producción es lo que nadie ve cuando todo sale bien, y cada pieza se pide por separado: el archivo de instrucciones dice lo que vale siempre (la arquitectura, el sobre, la seguridad, la operación y qué significa terminado); el prompt del esqueleto pide estructura, configuración, salud y registros; el del endpoint, el contrato primero, la validación, el sobre del proyecto (nombrando Problem Details como la alternativa que no se eligió) y la idempotencia; el de la persistencia, migraciones, transacciones e índices comprobados; el de la seguridad, la autorización por recurso con su prueba; y el de la resiliencia, números concretos de timeouts, reintentos y breaker. Al final, una lista de doce criterios, cada uno con la prueba que lo vigila, y la práctica de romper el código para ver que la prueba se pone roja. Ese es el cierre del curso: el servicio de pedidos que empezó como veinte líneas que contestaban `GET /pedidos` termina como un sistema que se puede describir, pedir, construir y comprobar por escrito.

## Pruébate

### Pruébate

- **¿Por qué el asistente devolvió `{"success": true}` y el dinero en `float` si nadie se lo pidió?**
  Respuesta: Porque rellena lo que no se especifica con lo más probable, y lo más probable es el código de un tutorial. Nadie le dijo que el proyecto usa otro sobre ni que el dinero va en Decimal.
- **¿Qué va en el archivo de instrucciones del servicio y qué va en un prompt?**
  Respuesta: En el archivo, lo que vale para todo el servicio y siempre: arquitectura, contrato de la API, seguridad, operación, comandos, reglas y qué es terminado. En el prompt, lo propio de la tarea: el objetivo, sus restricciones y su criterio de terminado.
- **¿Por qué el prompt del endpoint nombra Problem Details si no lo va a usar?**
  Respuesta: Para descartarlo por escrito. Es el estándar ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) y muchos asistentes lo proponen solos; si el prompt no dice qué formato usar, cada endpoint podría salir con uno distinto.
- **¿Qué prueba detecta que el código olvidó la autorización por recurso?**
  Respuesta: Una que pide el pedido de otro cliente y espera 404. El código sin autorización funciona perfectamente para el dueño, así que ninguna prueba del camino feliz lo nota.
- **¿Por qué el prompt de resiliencia da números en lugar de pedir un servicio «resiliente»?**
  Respuesta: Porque con una palabra vaga el asistente elige por ti, y suele elegir mal: reintentar todo, en todas las capas, sin jitter. Los números y la respuesta degradada exacta se pueden comprobar con una prueba.
- **Si `criterios.py` marca todos los criterios en `sí`, ¿el código está listo?**
  Respuesta: No. Sus señales buscan texto en el código: un archivo puede mencionar Idempotency-Key y no respetarla. Lo que aprueba cada criterio es su prueba, y haber visto esa prueba fallar cuando el código se rompe.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es W3C Trace Context y qué información viaja en cada parte de la cabecera `traceparent`?
   Pista: busca «W3C Trace Context traceparent format».
2. ¿Qué es OpenTelemetry y qué diferencia hay entre sus trazas, sus métricas y sus registros?
   Pista: busca «OpenTelemetry signals traces metrics logs».
3. ¿Qué es un escáner de secretos y cómo detecta un token en el código o en el historial de git?
   Pista: busca «gitleaks», «secret scanning».
4. ¿Qué es el *Model Context Protocol* y cómo le da a un agente acceso a herramientas como la base de datos o el contrato OpenAPI?
   Pista: busca «Model Context Protocol servers».
5. ¿Qué son las evaluaciones (*evals*) de un modelo y cómo se aplicaría la idea a un conjunto de prompts de un equipo?
   Pista: busca «LLM evals prompt regression testing».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el sitio del formato abierto de archivos de instrucciones para agentes de código, con ejemplos, en inglés
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) · la norma de Problem Details, la alternativa estándar al sobre de error propio, en inglés
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · la lista de riesgos de seguridad de APIs en la que se basa el prompt de seguridad, en inglés
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) · la recomendación del W3C que define la cabecera traceparent, en inglés
- [OpenTelemetry](https://opentelemetry.io/docs/) · la documentación del estándar abierto de trazas, métricas y registros, en inglés
