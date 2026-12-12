---
titulo: "Tabla de contenido"
curso: "Backend y APIs"
url: https://aaramirez.github.io/backend/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
