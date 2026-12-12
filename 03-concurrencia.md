---
titulo: "Modelos de ejecución y de concurrencia"
curso: "Backend y APIs"
posicion: "Capítulo 03 de 25"
url: https://aaramirez.github.io/backend/03-concurrencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
