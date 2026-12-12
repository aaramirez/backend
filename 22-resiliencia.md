---
titulo: "Resiliencia y escala"
curso: "Backend y APIs"
posicion: "Capítulo 22 de 25"
url: https://aaramirez.github.io/backend/22-resiliencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
