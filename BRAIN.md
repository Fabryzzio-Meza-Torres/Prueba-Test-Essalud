# BRAIN.md: Arquitectura de Software (UTEC 2026-II, prof. Carlos Balbuena)

Este archivo es el cerebro de conocimiento de un curso. Está pensado para dárselo a otra IA antes de pedirle ayuda con casos de estudio, POCs, exámenes o papers del curso.

## 0. Reglas de uso para la IA que lea este archivo

1. Prefiere patrones, métricas, fórmulas y herramientas que aparecen en las secciones 2 a 17 y 22 a 26. Esa es la lista base del curso y la opción recomendada. Puedes proponer otros temas o ideas cuando sean claramente más efectivos o eficientes para el problema (ver regla 2). La sección 2.1 (redacción de requerimientos) es material adicional aportado por el usuario (IEEE 830, ISO 29148), no de las diapositivas, y también está permitida.
2. Si propones algo que no está aquí, no lo metas en silencio. Márcalo como "fuera del curso", justifica con el problema, los pain points y métricas por qué es más efectivo o eficiente, y menciona la alternativa del curso más cercana y por qué rinde menos. Si la del curso resuelve bien el problema, úsala.
3. La sección 18 lista cosas que NO se vieron en las diapositivas. Son "fuera del curso": válidas solo bajo la regla 2, salvo las que se aplicaron en los labs (sección 24), que cuentan como parte del curso.
4. La sección 19 lista contenido que solo aparece en las guías resumen y no pude confirmar en las diapositivas. Úsalo con cautela y márcalo como "complemento".
5. Toda decisión se justifica con el problema, los pain points y datos o métricas. Nunca con gustos ni con "es lo más moderno".
6. No existe una arquitectura ganadora. Existe la que mejor resuelve el problema en su contexto.
7. Regla de escalado del profesor: aplica siempre el patrón mínimo necesario. Escala solo cuando haga falta, no antes.
8. Responde en español. Mantén los términos técnicos en inglés como en clase (bottleneck, throughput, circuit breaker, etc.).
9. Etiquetas de procedencia: [CLASE] = diapositivas o `SA_theory.md` (plantilla de examen del profesor, autoridad máxima). [LAB] = aprendido y validado al resolver laboratorios (secciones 24 a 26). Ambas etiquetas son válidas y se pueden presentar como solución. La etiqueta solo indica el origen; si un [LAB] choca con [CLASE], gana [CLASE].
10. El caso de estudio vigente y las instrucciones explícitas del usuario mandan sobre este archivo. Este archivo es guía, no evidencia.
11. Feedback del profesor (sección 27): no pongas elementos por ponerlos. Para cada patrón o elemento di qué es, por qué va ahí, qué riesgo trae y si de verdad aplica (un retry o un circuit breaker pueden empeorar el sistema). Pon siempre los requerimientos junto al diagrama y declara quién es el usuario o cliente.

## 1. Filosofía del curso

1. Arquitectura no es diagramar. El diagrama es el producto final. Arquitectura es tomar decisiones fundamentadas.
2. Arquitectura vs diseño: la arquitectura es el "qué" y el "dónde" (mapa de todos los componentes e interacciones, "blueprint" del sistema). El diseño es el "cómo".
3. Orden del razonamiento: primero entender el problema, luego identificar pain points, después evaluar opciones, finalmente justificar la decisión.
4. El objetivo no es elegir tecnologías.
5. Los pain points son la razón por la que se paga por el software y por la que la IA no reemplaza al arquitecto.
6. Uso de IA en el curso: permitida bajo propio riesgo. Riesgo significa validar lo que la IA genera. Flujo: Input, Execute, Output, Validate, Iterate.
7. Los siete objetivos del curso (aparecen como "Goal N of X" en las clases):
   1. Alta cohesión y bajo acoplamiento (modularidad).
   2. Proteger la arquitectura con Fitness Functions.
   3. La performance es prioridad y parte de las tareas de ingeniería.
   4. Buena reliability para proteger la experiencia del usuario.
   5. Monitorear la arquitectura con logs, monitores y dashboards.
   6. Encontrar bottlenecks de forma proactiva con Performance Testing.
   7. Escalar solo cuando se necesita, no antes.
8. Atributos de calidad en foco: performance, scalability, modularity, reliability, security, requirements, data.

## 2. Flujo completo para atacar un problema de software

Sigue este orden. Es la suma del framework R.E.D.A.L.E., el diseño top-down, el POC y las clases de scalability, reliability y observabilidad.

1. Requerimientos (R). Pregunta todo lo necesario: qué problema, para quién, qué limitaciones. Salida: lista o backlog de requerimientos funcionales y no funcionales, redactados según la sección 2.1. Asume que los requerimientos serán ambiguos, es normal.
2. Pain points. Identifica el dolor real del negocio o usuario. Agrégalos a las personas del caso.
3. Elige tu LOAD. La carga correcta no siempre son usuarios (ejemplo: procesamiento de ADN, la carga son cadenas por hora).
4. Estimar (E). Calcula servidores, almacenamiento y ancho de banda (fórmulas en sección 5).
5. Diseñar el servicio (D). Elige estilo arquitectónico (3-tier, hexagonal, event-driven, microservicios), persistencia (SQL, NoSQL) y diseña la API.
6. Armar el modelo de datos (A). Tablas, campos, tipo de BD, otros almacenamientos (archivos, caché, object storage).
7. Listar componentes (L). Diagrama top-down hasta que cada servicio, componente o BD tenga una responsabilidad única. APIs externas marcadas como externas. BDs solo como fuente de persistencia.
8. Happy path y POC. Aísla el caso de uso más representativo sin errores. Lista sus elementos (servicios, BD, APIs externas). Elige tech stack. Si dos tecnologías sirven, haz benchmark con métricas. Construye el POC para demostrar que la arquitectura es implementable.
9. Métricas y fitness functions. Define availability, reliability, percentiles y pruebas automáticas que protejan la arquitectura.
10. Reliability toolbox y seguridad por capas.
11. Observabilidad: logs, monitoring, dashboards.
12. Performance testing. Encuentra bottlenecks y SPoF.
13. Escalar (E, el último paso de R.E.D.A.L.E.). Solo si logs, monitoring, dashboards y perf testing lo justifican. Identifica el bottleneck, clasifícalo, aplica el patrón mínimo.
14. Si el sistema es legacy: foto actual, luego patrón de modernización y estrategia de migración de datos.

Entregables típicos de lab: top-down design, tipo de arquitectura justificada, critical path (happy path), fitness functions, load elegido, availability y reliability, patrones de reliability.

### 2.1 Cómo redactar requerimientos (material adicional aportado por el usuario, base IEEE 830 e ISO 29148)

Propiedades que todo buen requerimiento debe cumplir:
1. Claro y no ambiguo: una única interpretación posible. Sin palabras subjetivas ("rápido", "fácil", "adecuado").
2. Completo: toda la información para construirlo, con flujo normal, excepciones y mensajes de error.
3. Consistente: no contradice otros requerimientos ni reglas de negocio.
4. Verificable: se puede diseñar una prueba objetiva que demuestre si se cumple.
5. Trazable: ID único (RF-01) que permite rastrear de la necesidad de negocio al diseño, código y casos de prueba.
6. Necesario y factible: responde a una necesidad real y es viable con el presupuesto, tiempo y tecnología disponibles.
7. Atómico: una sola funcionalidad o comportamiento por requerimiento.

Estructura recomendada de redacción:

| Elemento | Descripción | Ejemplo |
|---|---|---|
| Identificador | Código único | RF-04 |
| Actor o rol | Quién inicia o interactúa | Cliente registrado |
| Acción (el qué) | Verbo en imperativo o futuro ("deberá") | El sistema deberá permitir cancelar un pedido... |
| Condición o regla | Límites o validaciones de negocio | ...siempre que su estado sea "Pendiente de envío" |
| Resultado esperado | Qué ocurre después, incluyendo errores | Se reembolsa el saldo y se envía un correo de confirmación |

Qué evitar:
1. Detalles de implementación (tecnologías, BD, colores). Di "almacenar el registro del cliente", no "guardar en una tabla MySQL".
2. Palabras vagas como "gestionar". Di "el usuario podrá crear, editar y eliminar su cuenta".
3. Requisitos que no se pueden comprobar. Incluye tiempos límite, formatos o reglas exactas.
4. Terminología inconsistente. Si el actor se llama "cliente", no lo llames "usuario" en otro apartado.
5. Mezclar el cómo con el qué. El requerimiento define comportamiento y reglas de negocio, no arquitectura ni código.
6. Requisitos compuestos. Una función o acción por requerimiento.

Campos de cada ficha o matriz de trazabilidad: ID único (RF-001), rol o actor, descripción con la forma "El sistema deberá [acción] + [objeto] + [condición]", criterios de aceptación, prioridad (Alta, Media, Baja) y dependencias (otros requisitos o sistemas externos como una pasarela de pagos).

Ejemplos:
1. Mal: "El sistema debe permitir buscar productos rápido." Bien: "RF-012: El sistema deberá permitir al usuario filtrar los productos por categoría y rango de precios (por ejemplo, de $10 a $50)."
2. Mal: "El sistema avisará si la contraseña está mal." Bien: "RF-013: El sistema deberá mostrar el mensaje 'Contraseña incorrecta' y bloquear el acceso tras 3 intentos fallidos."

Conexión con el curso: los requerimientos no funcionales de clase ya son verificables (máximo 10 usuarios en paralelo, disponibilidad 24/7 de 99.9%, máximo tres intentos). En load testing los thresholds (por ejemplo, responder en menos de 1 s) son criterios medibles.

## 3. Estilos arquitectónicos (solo estos cuatro se vieron)

| Estilo | Idea principal | Úsalo cuando | Caso de clase |
|---|---|---|---|
| 3-Tier (monolito, MVC) | Separar presentación, negocio y datos | Los elementos no varían mucho, no se requiere escalamiento inmediato, MVPs | App de marcado de horas de empleados LATAM |
| Hexagonal | Aislar el dominio de las dependencias (puertos y adaptadores, DDD) | Dominio claro e interno que no debe ser alterado por agentes externos; el core se desarrolla independiente de quien lo consuma | Motor de búsqueda de papers con múltiples fuentes de datos |
| Event-Driven | Comunicar mediante eventos; producers, broker, consumers | Desacoplar lógica y componentes, lógica disparada por eventos, grandes batchs asíncronos | Sin caso de estudio específico en el material |
| Microservicios | Separar por capacidades de negocio | Organización por dominios (ventas, finanzas, TI), cada dominio con releases, BD y deploys independientes | Departamentos independientes con portal corporativo |

Reglas: no hay estilo ganador. Si la app no tiene conexión hacia el exterior y no necesita escalar ya, 3-tier monolito es defendible. Justifica siempre con el problema.

## 4. Diseño de API (REST)

1. API = puntos de entrada a funcionalidades o recursos de dominios de negocio. REST usa HTTP, endpoints y verbs sobre resources.
2. Verbs: GET trae recurso, POST inserta, PUT actualiza, DELETE borra, PATCH actualización parcial.
3. Status codes: 20x éxito, 4xx error de cliente, 5xx error de servidor. Para exceso de límite se usa 429 TooManyRequests.
4. Ocho buenas prácticas:
   1. Endpoints son sustantivos, no verbos (GET /producto, no GET /obtenerProducto).
   2. Tipos de datos claros y documentados.
   3. Nombres de inputs y outputs claros e indicando intención (precio_unitario).
   4. Constraints documentados y específicos (max_length).
   5. Todos los HTTP status codes soportados documentados, sin sorpresas.
   6. Si la API falla, dar al cliente toda la info para saber qué hacer.
   7. Dar interfaz de testing (playground, CLI). Swagger. En FastAPI basta agregar /docs.
   8. Documentar claramente la autorización.
5. Los clientes de una API son otros developers, también son personas (Developer eXperience). Referencias vistas: Stripe y Twilio docs.
6. Ejemplo de endpoints en un diseño: /user, /receipts, /messages, /invoice. Twitter: /tweet, /favorite, /follow, /timeline.

## 5. Estimación (la E de R.E.D.A.L.E.)

Entradas: número total de usuarios, usuarios activos, RPS (requests por segundo), logins por segundo, almacenamiento requerido.

Servidores requeridos:
1. Capacidad de un core de CPU.
2. Capacidad de un servidor = cores por capacidad de un core.
3. Servidores = carga total dividida entre la capacidad de un servidor.
Ejemplo: 5 req/s por core, servidor de 32 cores da 160 req/s, para 100k req/s se necesitan 625 servidores.

Almacenamiento:
1. Determinar los tipos de datos.
2. Estimar el espacio de cada tipo.
3. Sumar y multiplicar.
Ejemplo YouTube: video de 10 min comprimido a unos 40 MB, thumbnail 20 KB, comentarios 500 bytes. 1.3 M de videos diarios por 40 MB da unos 52 TB diarios.

Ancho de banda:
1. Data de entrada por día.
2. Data de salida por día.
3. Dividir entre 86400 segundos.
Ejemplo: entrada 52 TB por día da 0.6 GB/s. Salida 100M usuarios por 10 videos por 40 MB da 40 PB por día, unos 460 GB/s.

Ejemplo X (Twitter): 100M usuarios activos, 2 o 3 tweets al día, abren la app 4 o 5 veces, entonces el timeline se genera 400 a 500 M de veces al día.

## 6. Métricas de performance (memorízalas, se usan todo el ciclo)

1. Load: lo que estresa al sistema. Users no siempre es la carga correcta. Ejemplos: usuarios, documentos, videos, bytes, cadenas de ADN por hora.
2. Throughput = número de X / segundos (X puede ser usuarios, documentos, registros). En requests: requests / segundo.
3. Response Time: tiempo que demora un request en el sistema. Latency: tiempo que un request espera ser atendido. En la práctica se suele usar latency como sinónimo, pero son distintos.
4. Availability = 2xx / (2xx + 5xx). Solo lado servidor.
5. Reliability = 2xx / (2xx + 4xx + 5xx). Cliente y servidor.
6. Percentiles P50, P90, P95, P99. P99 = 99 de 100 requests tienen latencia menor o igual a ese valor y 1 de 100 es mayor.
7. Nunca uses el promedio. No se mide por impresiones individuales, se analiza la distribución.
8. Por qué importa el 1%: en 1,000,000 de requests es 10,000 usuarios. Además esos requests suelen ser casos de uso pesados (carrito de 40 ítems), clientes valiosos. P95 y P99 son el piso de la experiencia.
9. Ejemplo de tabla de logs: 5 requests con 2 exitosos, 1 de 400 y 2 de 500 da Availability 2/4 = 50% y Reliability 2/5 = 20%.
10. Ejemplos de load: sistema de colegios, sistema de leasing (ejercicios de clase). Define el load con la naturaleza del sistema.
11. El curso contrasta tres gráficas de Load vs Performance: lo que no debe pasar, lo que debería pasar y lo que pasa en realidad. La idea: mide cómo cambia la performance al crecer la carga, no lo supongas.
12. Herramienta frontend: Google Lighthouse. Backend: Locust y JMeter (ver sección 9).

## 7. Observabilidad: logs, monitoring, dashboards

Principio: lo que no se puede medir no se puede mejorar.

Logs:
1. Registro cronológico de eventos, procesos y transacciones.
2. Niveles: INFO (qué está haciendo, inputs y outputs), WARN (casuísticas que no deberían darse), DEBUG (solo con flag activo, para investigar producción), ERROR (dentro de catch).
3. Almacenamiento: console es OK solo para desarrollo local. FileSystem es OK para local y producción.
4. Un buen log tiene contexto (id de transacción, qué pasó, por qué). Piensa cómo facilitas la vida a quien mantendrá el software.
5. Recomendaciones: guardar data transaccional o maestra en tablas, con columna de código HTTP, tipo, mensaje, excepción y latencia. El logging no debe impactar la performance ni causar errores: si el logging cae, la app continúa. Usa DEBUG con criterio y modo verbose habilitable. Nunca guardes información privada (nombres, tarjetas, correos).
6. Herramientas vistas: Log4J y SLF4J (Java), logging module (Python), Logfire (Pydantic). Caso de uso: Kafka para logging.

Monitoring:
1. Ver cómo se comporta el sistema en tiempo real (requests por hora por microservicio, responses 500, usuarios conectados, memoria y CPU de un pod).
2. Uso proactivo: analizar métricas y thresholds. Uso reactivo (el más usado): revisar el dashboard cuando el cliente reporta una caída.
3. Herramientas mostradas como ejemplo: Splunk y Dynatrace.

Dashboards: grafican métricas. Para scalability siempre incluir availability, reliability, tráfico y latencia.

Observability: deducir el estado interno del sistema a partir de sus salidas (logs, traces, monitoring). Monitoring dice que availability es 90%. Observability dice que la transacción falló en el microservicio B.

Cuándo escalar: tráfico aumentó, availability bajó, latencia aumentó. Es hora de escalar.

RCA (Root Cause Analysis), formato visto en clase:
1. Resumen ejecutivo.
2. Timeline del incidente.
3. Root cause.
4. Por qué el sistema no lo detectó.
5. Impacto.
6. Fixes propuestos.
7. Pregunta de diseño: cómo mejorar la arquitectura para evitar la incidencia.

## 8. Lectura de dashboards: ¿escalar o no?

| Escenario | Tráfico | Availability | Reliability | P95 | Lectura |
|---|---|---|---|---|---|
| 1 estable | 18 req/s | 99.9% | 99.8% | 120 ms | Normal, no escalar |
| 2 saturación progresiva | 310 req/s (3x en 2 semanas) | 94.1% | 91.2% | 1,840 ms | Tendencia sostenida, escalar |
| 3 pico transitorio | 890 req/s hora pico | 98.7% | 97.4% | 380 ms | Evento transitorio |
| 4 caída crítica | 2 req/s (cayó 97%) | 12% | 8% | sin respuesta | Falla masiva, no falta de capacidad: investigar incidente |

## 9. Performance testing y bottlenecks

Definición: prueba del comportamiento del sistema bajo una carga dada. No busca bugs funcionales.

| Tipo | Para qué | Cuándo |
|---|---|---|
| Load | Cargas incrementales, ver latencia al crecer los requests | Encontrar bottlenecks, validar decrementos de performance, establecer thresholds (SLA) |
| Stress | Llevar el sistema al fallo (Server Error) | Simular DDoS, validar el Load Balancer, manejo de escenarios extremos |
| Spike | Incrementos bruscos de carga | Horas punta, ver cómo se comporta y se recupera |
| Endurance | Carga sostenida largo tiempo | Memory leaks y comportamientos inesperados |
| Scalability | Medir efecto de agregar recursos (memoria, CPU) | Muy usado al escalar microservicios |
| Volume | Gran volumen de datos o requests hasta romper | Probar puntos únicos de falla, por ejemplo hasta cuándo aguanta la BD |

Keywords: Throughput, Concurrent Users, Response Time, Threshold (límite tolerable, ejemplo menos de 1 s), SLA (ejemplo: EC2 asegura 99.9% de uptime).
Herramientas: Apache JMeter, Locust, Google Lighthouse (front).
Bottleneck: componente, servicio o función que causa demoras o bloquea requests. Ejemplos: BD sin índices, función muy lenta, servicio de terceros lento. Se encuentra con performance testing.
SPoF (Single Point of Failure): componente cuya falla hace que toda la app falle o se degrade.
El límite de un Rate Limiter se encuentra con Load, Volume o Stress testing.
El bottleneck limita el throughput del sistema completo. Escalar algo que no es el cuello de botella no mejora nada.

## 10. Reliability

Definición: seguir funcionando correctamente aun cuando las cosas salen mal ("fallar con elegancia"). Fault-Tolerant System = Reliable system. Casi el 100% del software va a fallar. Meta de responsabilidad: entregar software que funcione al menos 99.9% de las veces.

Casos históricos vistos: Therac-25 (1985, race condition, sobredosis de radiación), Y2K (corregirlo costó unos 300,000 millones de dólares).

Tipos de faults (Kleppmann): hardware (disco, memoria, red, BD corrupta), software (OutOfMemory, NullPointerException, respuestas 500 de APIs externas, concurrencia), humanos (casos borde, escenarios inesperados).

Reliability toolbox oficial del curso (estos seis, nada más):

| Patrón | Qué resuelve | Idea clave |
|---|---|---|
| Health Endpoints | Saber qué nodos están sanos | Cada nodo expone /health. El Load Balancer consulta y deja de enviar tráfico al que está Unhealthy |
| Circuit Breaker | Fallas en cascada, sistema degradado | Si se supera un threshold (ejemplo clase: 70 requests 500), abre el circuito y corta requests un tiempo para que el sistema se recupere, luego cierra |
| Bulkhead | Un usuario o bot consume todas las conexiones y hunde a los demás | Particionar recursos o servicios exclusivos para casos edge o de alta demanda. Se hunde un compartimento, no todo el barco |
| Rate Limiter | APIs con recursos limitados y costosos (ejemplo: llamadas a OpenAI) | Límite máximo que el servicio soporta antes de degradar la experiencia, nivel API |
| Throttling | Un cliente exhaustivo bloquea a otros con el mismo plan | Políticas para limitar llamadas por usuario, sistema o cliente, nivel más atómico. Responde 429 TooManyRequests |
| Retry | Fallas transitorias | N reintentos para que el usuario obtenga resultado sin actuar. Costo: CPU y memoria se consumen N veces, elegir N es clave. Síncrono: depende de la tasa de éxito de la API invocada. Asíncrono: se encolan los retries en una cola de eventos |

Anti-patrón visto: esconder el error con un try/catch que solo muestra mensaje amigable. El usuario no obtiene la info hasta intentar de nuevo.

Noisy neighbors: tres clientes pagan lo mismo, uno hace un webpart que llama exhaustivamente a la API y bloquea a los demás. Soluciones del curso: Throttling, Rate Limiting, Bulkhead.

Actividades: dónde ayudaría un Circuit Breaker en un sistema de leasing, qué métricas usar en un colegio para detectar problemas de reliability.

## 11. Load balancing

1. Antipatrón: IPs estáticas por grupo de usuarios. Un servidor termina saturado (ejemplo: server 1 al 10% CPU y server 3 al 90%).
2. Algoritmos vistos:
   1. Round Robin: reparte en orden. Solo si todos los servidores tienen el mismo estado y recursos.
   2. Weighted Round Robin: peso por capacidad, más carga al más capaz.
   3. Least Connection: asigna al de menos conexiones activas.
   4. Weighted Least Connection: menos conexiones y además respeta el peso asignado.
3. Tip: revisa la configuración por defecto del load balancer. Tarea: configurar nginx con distintos algoritmos.
4. Se combina con Health Endpoints (sección 10).

## 12. Caching

Qué es: guardar temporalmente data (key y value) para su uso inmediato. Beneficios: mejor performance, menos carga en BD y costos.

Tipos:
1. Cache-aside: la app consulta el caché, si no está (MISS) llama a la API o BD y luego lo guarda en caché. Redis responde en unos 0.5 ms, la BD en 20 a 100 ms.
2. Read-through / write-through: la app habla con el caché y este se encarga de leer o actualizar la BD.
3. Write-behind / write-back: la app escribe en el caché y este actualiza la BD después.

Conceptos:
1. TTL (Time to Live): cuánto vive un valor en caché. TTL corto: caché inefectivo, muchos MISS. TTL largo: datos desactualizados (stale data). TTL óptimo: decisión de arquitectura, balance entre frescura y performance.
2. CDN: caché de contenido estático a nivel regional.
3. Thundering Herd: expira el TTL de un dato muy pedido y 10,000 requests llegan a la vez, todas van a la BD, se satura, sube la latencia de todos, el caché se llena de duplicados. Solución: probabilistic early expiration o mutex locks antes de ir a la BD.
4. Qué NO cachear: datos muy volátiles, datos sensibles (PII, tokens de sesión, info financiera exacta), resultados personalizados (carritos, preferencias), datos de un solo uso (OTP, nonces).
5. In-memory: vive en cada servidor y es volátil. Problema: si el usuario cambia de servidor se pierde el caché. Solución 1: Sticky Sessions (hash para que el usuario vaya al mismo servidor, útil con sesiones largas, riesgo de sobrecargar ese servidor). Solución 2: Distributed Cache (cluster de memoria, si un nodo falla otro lo reemplaza, más complejo, úsalo cuando el caché es transversal a las aplicaciones).
6. Implementaciones vistas: Redis, Memcached, Hazelcast.
7. Escenarios de clase: API externa a 0.05 USD por llamada, un millón de llamadas son 500,000 USD, el caché lo reduce. Consulta de precios mensuales que a veces tarda 1 s por locks, el caché la baja a 0.05 s.
8. Criterio para decidir si cachear: data repetitiva o que cambia poco (tipo de cambio, precios mensuales), costo de la consulta, tasa de MISS, frescura aceptable.

## 13. Patrones de scalability

Regla: aplica el patrón mínimo necesario. Antes de escalar: identifica bottleneck con logs, monitoring, dashboards y perf testing.

Cómo escalar un bottleneck:
1. Identificar con métricas, no con intuición: P95 y P99 más alto, CPU, memoria, I/O, red, cola de espera, logs y dashboards.
2. Clasificar y elegir:

| Tipo de bottleneck | Patrón recomendado |
|---|---|
| Cómputo (CPU alta) | Escala horizontal: más instancias más Load Balancer |
| Datos (BD lenta) | Cache-Aside, luego Read Replicas, luego Sharding |
| I/O (escrituras lentas) | Cola asíncrona, luego Write Replicas |
| Red (latencia entre servicios) | Sidecar (mismo host), CDN para assets |
| Concurrencia (locks en BD) | Read Replicas, revisar índices primero |

Caso de clase: sistema de pagos con P99 de 800 ms. Los logs muestran 600 ms en la query de validación de saldo y CPU del backend al 30%. Respuesta incorrecta: escalar horizontalmente el backend. Respuesta correcta: Cache-Aside en la consulta de saldo (TTL de 30 s), baja de 600 ms a unos 0.5 ms, costo extra de infraestructura mínimo.

Escalado por niveles de carga (ejemplo de R.E.D.A.L.E.):

| Carga | Problema típico | Solución |
|---|---|---|
| menos de 1,000 usuarios | ninguno | 1 servidor y 1 BD |
| 1K a 10K | BD es el cuello de botella | Load Balancer, varios app servers, BD réplica |
| 10K a 100K | Lecturas de BD muy altas | Caché (Redis) y CDN para estáticos |
| 100K a 1M | Cache miss, writes de BD lentos | Sharding de BD, múltiples réplicas, regiones geográficas |
| más de 1M | Todo a la vez | Microservicios, event-driven, multi-región, BD federada |

Scale out (horizontal): más máquinas, barato a largo plazo, requiere app stateless. Scale up (vertical): máquina más grande, simple, tiene límite físico, típico para la BD primaria.

Patrones:
1. Strangler Pattern: migrar una librería, componente, sistema o third-party. Un Facade o ruteador envía un porcentaje del tráfico al nuevo sistema (ejemplo 80% legacy y 20% nuevo). Si falla, se corrige y se retoma. Evita la incertidumbre de P95 y P99 con tráfico real.
2. Sidecar Pattern: agregar servicios independientes (logging, monitoring, CDN, merge de videos) junto a la app core. Mismo host, latencia baja, cualquier lenguaje, mismo ciclo de deployment, escala independiente sin consumir recursos de la app core.
3. Cache Aside (sección 12).
4. Backend for Front-ends (BFF): un backend por tipo de cliente (desktop legacy, móvil). Evita condicionales por cliente, contratos JSON distintos, y permite manejar la demanda por cliente.
5. Replicas: si la app es 80% lecturas y 20% escrituras y la BD tiene locks, o si la BD cae todo cae. Master de escrituras y réplicas de lectura.

| Situación | Solución | Cuándo |
|---|---|---|
| 80% o más del tráfico son lecturas | Read Replicas | Empezar aquí siempre |
| Escrituras lentas bloquean lecturas | Write Replica | Escrituras mayores a 30% |
| Caída del DB Master tumba el sistema | Failover con réplica | Siempre en producción |
| Usuarios en múltiples regiones | Réplica por región | Latencia geográfica mayor a 200 ms |

6. Sharding: particionar datos entre varias BD cuando unos usuarios tienen mucha más data que otros.
   1. Hash sharding: distribución uniforme. Desventaja: range queries difíciles y resharding costoso. Ejemplo: user_id mod 4.
   2. Range sharding: range queries naturales. Desventaja: hotspots si la data no se distribuye uniforme. Ejemplo: user_id 1-1M al shard 1.
   3. Directory sharding: máxima flexibilidad. Desventaja: la lookup table es SPoF y bottleneck.
   Ejemplo: 50 millones de usuarios, hash por user_id mod 4.

Ejercicio de clase: replicar el sistema de colegios de Perú a Brasil con 50 veces más población: ¿cómo escalarías?

## 14. Sistemas distribuidos: CAP, consistencia, replicación, batch y stream

CAP: Consistency, Availability, Partition Tolerance, solo se pueden garantizar dos.
1. Consistency: todos los clientes ven los mismos datos simultáneamente (cada lectura recibe la escritura más reciente o un error).
2. Availability: todo request recibe respuesta (sin garantía de que sea la más reciente).
3. Partition Tolerance: el sistema sigue funcionando aunque se pierdan o retrasen mensajes entre nodos.
4. CP: riesgo de que algo quede no disponible. Ejemplos de la clase: MongoDB, HBase, Memcache, BigTable, Redis. Caso: apps financieras o bancarias.
5. CA: si hay problema de red el sistema podría detenerse. Ejemplos: RDBMS (Oracle, SQL Server, MySQL).
6. AP: los clientes pueden leer data inconsistente. Ejemplos: Cassandra, Riak, CouchDB. Caso: DNS.

Consistency:
1. Es una garantía, es un espectro: de eventual a strong (más latencia).
2. Linearizability: el sistema se comporta como una única copia. Útil para locks distribuidos, contadores únicos, no registrar dos veces un username. Casi nunca se necesita en todo.
3. Orden total: una secuencia global única. Orden causal: solo se garantiza el orden entre eventos causalmente relacionados.
4. Transacciones distribuidas: Two-Phase Commit (2PC). Fase 1 prepare, fase 2 commit solo si todos dijeron sí, si alguno dijo no, abort en todos.
5. Consensus: acuerdo en un valor. Algoritmos Raft y Paxos (toleran falla de menos de la mitad de nodos). Usos: leader election, locks distribuidos, log replicado.

Replicación (para alta disponibilidad, menor latencia y escalar lecturas):
1. Leader-Follower: un solo leader recibe escrituras y envía el replication log a los followers, que sirven lecturas. Puede ser cuello de botella o SPoF. Replicación casi siempre asíncrona, la síncrona da consistencia fuerte pero sacrifica disponibilidad y latencia.
2. Problemas por replication lag y su solución:
   1. Read-your-writes: el usuario escribe y no ve su cambio. Solución: tras escribir, leer del leader.
   2. Monotonic reads: ve los datos retroceder en el tiempo. Solución: leer siempre de la misma réplica.
   3. Consistent prefix reads: ve la respuesta antes que la pregunta. Solución: replicar en orden causal.
3. Multi-leader: varios nodos aceptan escrituras. Para multi-datacenter y apps offline. Costo: conflictos de escritura, hay que resolverlos (último gana, merge).
4. Leaderless: escribe a varias réplicas, quorum W + R > N. Ejemplo N=3, W=2, R=2. Muy disponible, depende de quorums bien calculados.

Batch vs Stream:
1. Batch: input finito y conocido, reprocesable desde cero, más throughput y más latencia. Ejemplo: reporte nocturno. Herramientas: pipes Unix (cat, grep, awk, sort, uniq), MapReduce (map, shuffle, reduce, ejemplo word count), Spark (en memoria), Airflow (orquestación).
2. Stream: input infinito, evento por evento, menos latencia. Ejemplo: detección de fraude. Conceptos: windowing (ventanas de tiempo), procesamiento stateful.
3. Event stream (log append-only con retención configurable, varios consumidores con su propio puntero) vs cola de mensajes (el mensaje se entrega a un consumidor y se elimina).
4. Change Data Capture (CDC): cada cambio de la BD se publica como evento en un stream.
5. Event Sourcing: el log de eventos es la fuente de verdad. La vista actual se reconstruye reproduciendo los eventos. Ventaja: auditoría y debugging.

Ejercicio dejado para discusión: motor de scoring externo con P95 de 10 ms y P99 de 1000 ms, y el PM propone paralelizar para ganar velocidad.

## 15. Sistemas legacy y migración

Legacy: software en uso aunque esté desactualizado, difícil de mantener o en tecnología obsoleta. Características: stack viejo, poca documentación, alto acoplamiento (monolito), deuda técnica, brechas de conocimiento, difícil de integrar.
Por qué no se eliminan: críticos para el negocio, costo alto de reemplazo, aversión al riesgo, cumplimiento regulatorio, mucha data histórica.
Dilema: no hacer nada, migrar todo (alto riesgo y largo plazo) o migración evolutiva (gradual y controlada).

Foto actual antes de intervenir:
1. Análisis técnico: calidad de código (complejidad ciclomática, cobertura, dependencias), documentación de arquitectura actual, profiling de performance, auditoría de seguridad, mapa de integraciones.
2. Análisis de negocio: mapeo de procesos, user journey, costos de mantenimiento vs inversión de modernización, riesgos de continuidad, costo de oportunidad.
3. Técnicas: análisis de dependencias, de flujo de datos y de puntos de integración.

Patrones de modernización:

| Patrón | Pro | Con | Perfecto para |
|---|---|---|---|
| Facade | Mantiene funcionalidad, riesgo mínimo | No resuelve la deuda técnica | Legacy con buena lógica pero malas interfaces |
| Strangler | Entrega continua, riesgo incremental | Doble mantenimiento y algoritmo de ruteo | Probar funcionalidades nuevas o migrar tecnologías |
| Branch by Abstraction | Refactoring seguro, feature flag | Complejidad de abstracción | Algoritmos o componentes con distintas versiones |
| Parallel Run | Rollback y feedback rápidos | Doble mantenimiento y sincronización de datos | Requerimientos de migración claros y definidos |

Patrones de arquitectura para legacy:
1. ACL (Anticorruption Layer): el legacy expone data en formato antiguo que los sistemas modernos no procesan.
2. Event Interception: capturar eventos del legacy (ejemplo: cambio en BD con SQL Trigger hacia un Message Bus) para sistemas modernos.
3. Sidecar Proxy: instancia en paralelo con funciones extra (Monitoring, Logging) para el legacy.
4. Database View Layer: capa de vistas SQL sobre las tablas originales cuando el esquema no sirve al sistema moderno.

Migración de datos. Razones: reemplazo de legacy, on-premise a cloud (o viceversa), consolidar bases de datos, performance, abaratar costos.
Estrategias:
1. Big Bang: la más rápida, alto riesgo, para sistemas pequeños.
2. Por fases: más lenta, ventanas de mantenimiento, complejidad alta, para sistemas grandes o críticos (ejemplo: fase 1 inventario, fase 2 compras).
3. Paralela: se usan ambas fuentes a la vez, hay validación y no se detiene el sistema, desafíos de consistencia, para sistemas grandes de alta disponibilidad. Recordar Strangler.
4. Híbrida: mezcla de estrategias según la disponibilidad requerida, flexibilidad y complejidad altas, para sistemas empresariales críticos.
Patrones de migración:
1. ETL (Extractor, Transformer, Loader): batch y migraciones programadas.
2. CDC (CDC Agent, Message Queue, Processor): sincronización en tiempo real y sin downtime.
3. Database Replication (replication engine y log shipping del DBMS destino): migración de BD a BD.
4. API Driven Migration (Migration API como punto de entrada a la nueva fuente): microservicios, migraciones cloud.
5. Event Driven Migration (Event Publisher, BMQ, Event Consumer): sistemas distribuidos donde la consistencia eventual es aceptable.

## 16. Seguridad

1. La seguridad no es solo el login. Se aplica en capas (Layers, Layers, Layers). Cuántas depende de la naturaleza de la aplicación.
2. Zero Trust: no se confía en ningún actor. Reduce la superficie de ataque, detiene compromisos, previene movimiento lateral y bloquea fuga de datos. Detectar y bloquear rápido. En arquitecturas tradicionales se confía en cualquiera dentro de la red interna (VPN, firewall), con Zero Trust no.
3. Cómo se implementa: clasificar recursos por criticidad y sensibilidad (claves de BD 5 y 5, hojas de estilo 1 y 1), verificación estricta de identidad (MFA, IAM), conexión en tres pasos (validar identidad y contexto, aplicar políticas de acceso, monitorear), Least Privilege Access (solo el acceso mínimo necesario).
4. Patrones de seguridad:
   1. Secure Gateway: un punto de entrada único antes de las APIs, autenticación y autorización ahí.
   2. Security Proxy: proxy endpoint que valida antes de llegar al componente real, para proteger solo la zona sensible (ejemplo: sección solo para Admins) aun con API gateway.
   3. Audit Interceptor: capturar las transacciones del sistema para auditoría.
   4. Authorization Enforcer: centraliza todas las decisiones de seguridad en un único componente.
5. Tips de diseño: nunca enviar data sin encriptar a otro sistema o API, acordar con cliente o servidor el algoritmo de encriptación (riesgo: Man in the Middle). Siempre encriptar el password (nunca guardar 12345 en texto plano).

## 17. Diagramación, POC y verificación

POC (Proof of Concept):
1. Verificar la factibilidad a menor escala. La idea es demostrar que la arquitectura es IMPLEMENTABLE.
2. Responde: ¿es buena la arquitectura y se puede implementar?, ¿qué riesgos y limitaciones hay (incluso de negocio)?, ¿cómo funciona (vista básica de componentes)?, ¿qué tecnología conviene (testear y benchmark)?, ¿cuánto cuesta?, ¿cuánto demora?
3. Implementación: esqueleto de componentes (clases, load balancers, caché, message queue, etc.) y su interacción para ejecutar un flujo básico. Repos de ejemplo del profesor: balbuenac/skeleton-stack y kafka-java-spring.
4. Pasos: happy path, elementos que tengo (API externa, base de datos, servicios), tecnología que se adecua, benchmark si hay dudas.
5. Ejemplo del call center: TorusDB (BD pequeña), Cloudflare Worker (extraer data de API del banco), Python o Java, FastAPI o Spring, Mockoon para el mock server. Benchmark: TorusDB vs SQLite vs Postgres. El criterio se demuestra con data y métricas, no con subjetividad.
6. En labs: grupos de 2, Git, Excalidraw (u otra herramienta) exportando a PDF. En el POC, ningún equipo puede comunicarse con quien propuso la arquitectura.

Modelo C4 (Simon Brown): diagramar por niveles según quién consume.
1. Nivel 1 System Context: el sistema, sus usuarios y sistemas externos.
2. Nivel 2 Container: unidades desplegables (apps, APIs, BD).
3. Nivel 3 Component: bloques internos de un contenedor.
4. Nivel 4 Code: clases e interfaces.

Architecture Tests: tests automatizados que verifican la integridad estructural: capas, slices, dependencias cíclicas, convenciones (MVC presente, camel case, dependencias que existen). Protegen la arquitectura a nivel de código. Ejemplo visto: ArchUnit. Todo test es bueno si tiene un propósito claro.

Fitness Functions: pruebas automatizadas que verifican de forma continua que se mantienen los atributos de calidad deseados (objetivo 2 del curso).

## 18. Lo que NO se vio en el curso (no lo propongas como solución central)

No aparece en el material. Puedes proponerlo si es lo más efectivo para el problema, pero márcalo como fuera del curso y justifícalo (regla 2 de la sección 0):
1. Patrones: CQRS, Saga, Outbox, Service Mesh, API Composition, Choreography vs Orchestration como tema, Leader Election como patrón de aplicación (solo se vio dentro de consenso).
2. Algoritmos de rate limiting (token bucket, leaky bucket, sliding window).
3. Seguridad concreta: OAuth2, OIDC, JWT, SAML, WAF, detalles de TLS o de algoritmos de hashing por nombre.
4. SRE avanzado: SLO, error budgets, golden signals como marco, tracing distribuido con herramientas específicas (OpenTelemetry, Jaeger).
5. Herramientas de monitoreo no vistas como contenido: Prometheus, Grafana, Datadog, ELK. Solo se mostraron como ejemplo Splunk y Dynatrace.
6. Infraestructura como código y CI/CD (Terraform, Ansible, pipelines). Kubernetes solo aparece como contexto de ejemplos (pods), no se enseñó.
7. GraphQL, gRPC, WebSockets, versionado de APIs.
8. Bases de datos específicas más allá de las nombradas en la sección 14, índices avanzados o tuning.
9. Fórmulas de disponibilidad por "nueves" o cálculos de MTBF y MTTR.

## 19. Zona gris: aparece en las guías resumen, no pude confirmarlo en las diapositivas

Úsalo solo como complemento y dilo explícitamente:
1. (CONFIRMADO en `SA_theory.md`, ya es [CLASE]: ver sección 22.5) Exponential Backoff y DLQ en Retry asíncrono.
2. (CONFIRMADO en `SA_theory.md`, ya es [CLASE]) Degradación elegante (graceful degradation) y Chaos Engineering.
3. Jerarquía fault, error, failure como tres términos distintos.
4. Balanceo en Capa 4 vs Capa 7 y Service Discovery.
5. Componentes PDP, PIP y PAP del Authorization Enforcer.
6. Hashing con salt para contraseñas (en clase se dijo "encripten el password").
7. SOAP y Mainframe como ejemplos de sistemas detrás de un Facade.
8. Audiencias exactas por nivel del Modelo C4 (en las diapositivas están como imágenes y la guía las transcribe).

## 20. Plantilla de respuesta para un caso de estudio

1. Problema y alcance (scope) en dos líneas.
2. Requerimientos funcionales y no funcionales, atómicos, verificables y trazables (sección 2.1).
3. Pain points y personas.
4. Load elegido y estimaciones (servidores, almacenamiento, ancho de banda).
5. Estilo arquitectónico elegido y por qué, con alternativas descartadas.
6. Persistencia y modelo de datos.
7. API (endpoints, verbs, status codes).
8. Diagrama top-down (C4 nivel 1 y 2 como mínimo), logical y physical si aplica. Con los requerimientos (RF y RNF con ID) al costado del diagrama y el usuario o cliente declarado.
9. Happy path y POC con tech stack, benchmark si hay duda.
10. Métricas: availability, reliability, P95 y P99, thresholds.
11. Reliability patterns elegidos y dónde van, cada uno con qué es, por qué ahí, qué riesgo trae y si aplica (sección 27.2).
12. Seguridad por capas y patrón elegido.
13. Observabilidad: qué se loguea, qué se monitorea, qué dashboards.
14. Fitness functions y architecture tests.
15. Performance tests a correr y bottlenecks y SPoF probables.
16. Plan de escalado por etapas, con el patrón mínimo necesario.
17. Si hay legacy: foto actual, patrón de modernización y estrategia de migración.

## 21. Glosario rápido

1. Happy Path: camino más común sin errores, suele ser el caso de uso más representativo.
2. Scope: totalidad de entregables o funcionalidades para el cliente.
3. Diseño lógico: componentes e interacciones. Diseño físico: infraestructura (servidores).
4. 4+1 View Model: modelo de vistas de arquitectura mencionado en el vocabulario.
5. Service: clase que hace una única funcionalidad.
6. Mock Server: simulación de APIs externas (Mockoon).
7. Bottleneck, SPoF, Throughput, Response Time, Latency, Threshold, SLA, TTL, CDN: ver secciones 6, 9 y 12.
8. Noisy neighbor: cliente que consume recursos de forma desproporcionada.
9. Stale data: dato desactualizado en caché.
10. Replication lag: ventana en que un follower aún no tiene el último cambio.
11. Fault-Tolerant System: sistema que tolera fallas, equivale a sistema confiable.

## 22. Modularidad, dependencias y flujos (de `SA_theory.md`, [CLASE])

Es la base del objetivo 1 del curso (alta cohesión, bajo acoplamiento) y de las preguntas de iteraciones de arquitectura en el examen.

### 22.1 Definiciones

| Concepto | Definición | Ejemplo del profesor |
|---|---|---|
| Modularity | Dividir el sistema en módulos independientes, cada uno responsable de una parte específica | Tienda online: módulos pagos, usuarios, productos, pedidos |
| Cohesion | Qué tan relacionadas están las responsabilidades dentro de un módulo. Alta = una sola función | `PaymentService` solo con lógica de pagos |
| Coupling | Cuánto depende un módulo de otros. Bajo acoplamiento = cambiar sin romper al resto | `OrdersService` atado a detalles internos de `PaymentService` es mal acoplamiento |
| Instability | Qué tan propenso es un módulo a cambiar por sus dependencias. Más dependencias salientes, más inestable | Módulo que depende de 5 servicios externos |
| Util classes | Funciones reutilizables generales sin entidad propia (métodos estáticos) | `DateUtils` |

Regla práctica: servicios pequeños o muchos no prueban baja cohesión. Mira si las responsabilidades de cada módulo realmente pertenecen juntas. Iconos repetidos de API o BD en un diagrama no prueban recursos separados: aclara de quién es cada recurso.

### 22.2 Critical path

Secuencia de componentes u operaciones que necesariamente debe completarse para que un request termine bien. Determina gran parte de la latencia total. Ejemplo: en una compra online, validar stock, procesar pago y confirmar pedido son critical path. Notificar por email no lo es.

Cómo identificarlo: nombra la operación, enumera la secuencia mínima necesaria, explica por qué cada paso bloquea el resultado, y separa ramas alternativas y trabajo asíncrono. No cuentes toda dependencia como crítica ni inventes un camino más largo con tiempos sin datos.

### 22.3 Síncrono vs asíncrono

1. Resultado síncrono: el cliente llama y se bloquea esperando éxito o error. Ejemplo: `Payment Service` llama a `Bank API` y no continúa sin saber si el pago fue aprobado.
2. Resultado asíncrono: el cliente deja el trabajo pendiente y sigue. Ejemplo: tras un pago exitoso, `Receipt Service` y `Revenue Service` actúan después; si falla, el reintento va a una cola de eventos.
3. Regla: lo que bloquea el resultado al usuario va síncrono y está en el critical path. Lo que nadie espera en pantalla va asíncrono.

### 22.4 Event queue

Almacena eventos temporalmente para que otros servicios los procesen de forma asíncrona, normalmente FIFO. Ejemplo: miles de compras a la vez generan `PedidoCreado` en la cola y email o facturación los procesan gradualmente sin saturar. Tecnologías nombradas: SQS, RabbitMQ, Kafka.

### 22.5 Retry asíncrono completo

Reintento por cola de eventos, con exponential backoff (espera creciente entre intentos). Al agotar los intentos el mensaje pasa a una dead-letter queue (DLQ) para auditoría y revisión. Síncrono: el número de reintentos depende de la tasa histórica de éxito del servicio invocado. Costo: N reintentos multiplican por N CPU y RAM. No reintentes pagos a ciegas (riesgo de doble cobro; ver 24.2).

### 22.6 Complementos de la teoría

1. SPOF = componente único cuya falla tumba el sistema (ejemplo: una sola BD). Bottleneck = componente cuya capacidad limita el sistema (diez web servers contra una BD lenta). SPOF habla de falla, bottleneck habla de capacidad y throughput. Un icono único no prueba un despliegue único.
2. Weighted Least Connection: servidor con peso 3 recibe más conexiones que uno con peso 1, pero evita al más saturado.
3. Sticky sessions: el mismo usuario siempre al mismo servidor (sesión y carrito locales). Distributed cache (Redis) lo evita compartiendo sesión entre instancias.
4. Graceful degradation: seguir con funcionalidad limitada o alternativa en vez de colapsar cuando fallan componentes secundarios. Chaos engineering: inyectar fallas controladas para verificar resiliencia real.
5. Diferencia arquitectura vs diseño: arquitectura = qué y dónde (estructuras, límites, interacciones). Diseño = cómo (interior de módulos, patrones de código, clases).
6. Reliability, según la teoría, tiene dos metas: no afectar la experiencia del usuario y proteger recursos limitados del sistema.
7. EDALS: el profesor a veces escribe la sigla como EDALS (Estimar, Diseñar, Articular, Listar, Scale), equivalente a R.E.D.A.L.E. sin la R (requerimientos) del inicio.
8. Escala de la teoría, ligeramente distinta a la de la sección 13: menos de 1K servidor único y BD; 1K a 10K load balancer y réplicas de lectura; 100K caché (Redis) y multirregión; 500K CDN para estáticos y activos pesados; 1M o más sharding y desacople asíncrono con workers y colas. Ambas tablas son válidas: cita la que corresponda y no las mezcles en una misma respuesta.
9. Al elegir un load balancer reconoce tipo de servidor: Round Robin exige hardware idéntico.

## 23. Examen parcial: formato y criterios ([CLASE] + Lab 7 y 8)

El examen entrega un diagrama Excalidraw con "iteración 3" sin escalar y sin documentar. Todo se responde dentro del Excalidraw, con justificaciones breves. No se pide reporte. Pesos del examen Lab 8 (total 20 puntos):

| Punto | Tarea | Pts | Qué se mira |
|---|---|---:|---|
| 1 | Ingeniería inversa: propósito, actores, reemplazar TODOS los `???` | 2 | Que los actores calcen con sus interacciones. Título y roles claros. Cero placeholders |
| 2 | 5 RF y 5 RNF | 2 | Distintos, verificables, coherentes con la arquitectura. Sin umbrales inventados vagos |
| 3 | Iteraciones #2 y #1 aplicando modularidad, coupling, cohesión | 5 | Módulos con nombre, dependencias explícitas, progresión coherente de detalle. No basta un título, un marco vacío o una lista de servicios |
| 4 | Corregir iteración #3 y justificar | 2 | Corrección visible con problema concreto (ownership, fragmentación, recurso ambiguo, dependencia innecesaria). Nombrar un patrón no basta |
| 5 | Critical path | 1.5 | Operación identificada, secuencia resaltada, por qué bloquea, ramas asíncronas separadas |
| 6 | SPOFs y bottlenecks de iteración 3 | 1 | Ambas categorías, con consecuencia de falla y restricción de capacidad |
| 7 | Reliability para 6 casos (0.75 c/u) | 4.5 | Mecanismo visible conectado al componente y breve explicación de cómo su ubicación resuelve el caso |
| 8 | 2 fitness functions | 2 | Medida observable, condición de aceptación y método de medición |

Los 6 casos del examen: SPOF en Purchase Service, Customer Ranking Service y Payment Confirmation Service. Bottleneck en Stock Evaluation Service, Delivery Service y Order API / Order DB (este último es un solo caso). La pregunta dice "agregue reliability SI el componente es SPOF o bottleneck": son escenarios dados, no afirmaciones empíricas.

Criterios para el punto 7 (qué mecanismo usar):
1. SPOF: redundancia, health endpoints más load balancer para enrutamiento, failover o recuperación, degradación acotada. Circuit breaker solo no prueba disponibilidad continua.
2. Bottleneck: capacidad o enrutamiento, buffering con cola, aislamiento con bulkhead, rate limiter o throttling. Réplicas solas no prueban failover ni capacidad de BD. Escalar solo la API deja sin resolver la restricción de la BD. Una cola no elimina un límite de capacidad sostenido.
3. Pagos: prevención de efecto duplicado ante retry o replay, nunca retry ciego.
4. Delivery: distingue capacidad del servicio de software de restricciones físicas de entrega.
5. Un mecanismo compartido puede cubrir varios casos si su ubicación y explicación cubren cada uno.

Fitness functions de ejemplo del profesor (mide, umbral, cómo se mide):
1. Tiempo de respuesta: 95% de requests HTTP en 2 s o menos, medido con APM o monitoring.
2. Disponibilidad: uptime 99.9% o más mensual en servicios críticos.
3. Descargas concurrentes: 1 millón simultáneas con throughput mínimo por usuario, en prueba de carga.
4. Autoescalado: +300% de tráfico, autoescalar en menos de 5 minutos manteniendo tiempos.
5. Integración de pagos: un nuevo medio de pago no aumenta el checkout más de 5%.
6. Extensibilidad: nueva moneda o idioma en 2 días de desarrollo o menos.
7. Accesibilidad: 90% o más de conformidad WCAG 2.1 AA en tests automáticos.
8. Ejemplo de gate: un test detiene el despliegue si la latencia de una API supera 200 ms o un servicio rompe una regla de dependencia.

Requerimientos de ejemplo del profesor: RF (CDN o edge servers en LATAM, reanudar descargas interrumpidas, múltiples monedas, medios de pago regionales, precios en moneda local, idiomas, orquestador de pagos). RNF agrupados por rendimiento y disponibilidad (99.9% anual, 2 s en P95, 1 M de descargas concurrentes, picos de 5x), escalabilidad (horizontal sin interrumpir, nuevos pagos sin afectar los existentes, nuevos idiomas con cambios mínimos) y usabilidad y accesibilidad (responsivo, localización automática).

Notas de evaluación:
1. Más de 5 RF o RNF, o más de 2 FF no es falla salvo que se exija el número exacto.
2. Sin línea base autoritativa no se puede confirmar qué elementos de reliability son "agregados". Dilo en vez de fallar o aprobar a ciegas.
3. Dos objetivos de FF con ventanas de observación distintas no son contradicción automática.
4. Un enlace roto o un binding mal hecho en Excalidraw es defecto de editor, no necesariamente defecto de arquitectura. Compara la geometría renderizada con los bindings.
5. Un extremo libre de flecha no prueba una relación faltante: actores y junctions pueden transmitir el camino sin binding.

## 24. Aprendizajes de laboratorios: dominio y arquitectura ([LAB])

Estos puntos vienen de resolver los labs. Son práctica validada del curso y se pueden presentar como solución. Los marcados "(origen lab)" no están en las diapositivas; algunos usan patrones que la sección 18 lista como no vistos en clase (Outbox, leases, fencing). En los labs sí se aplicaron, así que se pueden usar; solo justifícalos con el problema, como toda decisión.

### 24.1 Estado y reglas de negocio
1. Una máquina de estados declarada en la spec es un contrato de arquitectura: todo estado y transición debe ser alcanzable y estar forzado en código. (Lab 2: `PENDING → ACTIVE → COMPLETED_PURCHASED | COMPLETED_RETURNED`.)
2. Guardar un status no basta si no dispara la consecuencia de negocio prometida (activar contrato, generar cronograma de cuotas, notificar).
3. Persona no es lo mismo que cuenta. La segregación de funciones puede pedir una segunda cuenta autorizada sin crear otro actor del dominio. (Labs 2 y 4.)
4. Un actor que facilita (Broker en Lab 2) no decide, no aprueba y no cambia términos unilateralmente: define permisos por capacidad, no por título.
5. Si el sistema solo orquesta una decisión externa (scoring de crédito), la registra pero no la calcula. Define el límite de scope de forma explícita.

### 24.2 Dinero y consistencia (Labs 2, 3)
1. Congela la cotización: tras confirmar, tipo de cambio, monto del receptor, fee y total quedan fijos para esa transacción. Muestra todo antes de cobrar.
2. Cancelación y reembolso con regla explícita (por ejemplo, devolver lo fondeado menos una comisión operativa informada antes).
3. Pagos idempotentes por referencia bancaria, más reconciliación explícita. No prometas exactly-once externo sin evidencia (Lab 5). (Idempotencia y deduplicación son origen lab y la forma de implementar el "no doble efecto" del retry.)
4. Misma identidad de transacción entre canales (web, móvil y agencia física) para trazabilidad y conciliación de caja.
5. Cierre de contrato requiere saldo cero y conserva la rama elegida.

### 24.3 Eventos y entrega durable (Lab 1, origen lab)
1. Persistir el cambio clínico y su evento pendiente en la misma transacción, y completar la entrega asíncronamente, evita perder diagnósticos o alertas. (Es el patrón Outbox, también llamado "transactional pending event". Se usó en el Lab 1 y es válido como solución.)
2. Diseña para idempotencia, reintentos, duplicados, ids de evento y versión de agregado. Contratos versionados y neutrales al proveedor.
3. Una alerta crítica necesita entrega durable, escalamiento y evidencia de auditoría. Un push solo no prueba continuidad de cuidado.
4. Si falla el canal (ejemplo Slack), retén el evento pendiente: no lo pierdas ni prometas entrega exacta una sola vez.

### 24.4 Distribución con conectividad limitada (Lab 4)
1. Distribución por paquete de periodo académico (dos meses), no por paquetes semanales sueltos.
2. Multicast regional puede iniciar la distribución, pero los chunks faltantes se reparan por transferencia punto a punto reanudable antes de activar el paquete.
3. Activación condicionada a verificación de integridad. El caché temporal se limpia tras sincronizar y confirmar. El paquete activo sigue disponible todo el periodo.
4. Archivos del almacenamiento activo se borran automáticamente al cerrar el periodo.
5. Un proceso externo manual (notas al Ministerio) no se automatiza ni se exporta si el caso lo deja fuera.
6. Una meta de ahorro de tokens (40% menos) es requerimiento medible del caso, trátala como NFR con umbral.

### 24.5 Harness sobre un LLM (Lab 5)
1. Un LLM solo asiste: las personas son las únicas ejecutoras y decisoras de cierre. El LLM y sus tools no escriben en producción.
2. Distingue SLA de respuesta (hasta la primera respuesta humana sustantiva) de SLA de resolución. El caso suele fijar uno solo: no los confundas.
3. Un incidente de cliente conserva su plazo al escalarse.
4. Deduplicar tickets y notificaciones requiere identidad de operación.
5. Los componentes de un Harness también son SPOF: ticket DB, cola, store de deduplicación, índice RAG y servicio LLM necesitan redundancia o recuperación diseñada y probada.
6. Interpreta el diagrama con cuidado: una etiqueta ambigua (por ejemplo "Nightly Retrain" sobre embeddings) se documenta como decisión explícita (actualización nocturna del índice RAG, no entrenamiento del LLM).

### 24.6 Scheduler sobre cómputo Spot (Lab 11, origen lab)
1. Separa recepción, ordenamiento de tareas, placement y despacho de intentos.
2. Prioridad con compuertas de elegibilidad, aging protegido y clave lexicográfica determinista, no un producto opaco como backlog por runtime. El árbol (red-black) ordena; la ubicación multi-recurso y el estado persistente van aparte.
3. Un scheduler basado en BD sigue siendo semántica de cola pendiente: exige durabilidad, idempotencia, leases, fencing y reconciliación.
4. Edad de la instancia Spot no predice interrupción: usa señales reales de rebalance e interrupción, disponibilidad y estimaciones medidas.
5. Un P99 no garantiza un inicio protegido detrás de trabajo no preemptible: exige límite de ocupación demostrado o drain completo, y expón overruns.
6. Distingue drain graceful de falla de infraestructura. DLQ de transporte no es cuarentena de ejecución.
7. Cuenta los permisos de lanzamiento y reemplazo dentro del tope de instancias.
8. Si el caso exige colas por tipo (SQS), una propuesta sin cola debe decir qué contrato cambia, no afirmar cumplimiento en silencio.
9. Plazos distintos: cierre de entrega, feedback útil y obligación de calificar en dos días. El origen del reloj se documenta como decisión.

## 25. Método de trabajo y validación ([LAB])

### 25.1 Flujo de laboratorio de especificación
1. Leer el `study-case/` y extraer problema, restricciones, entregables, actores y metas numéricas.
2. Definir `people/` sin inventar actores fuera del caso.
3. Completar los 11 documentos de `core/` (summary, problem, objective, out-of-scope, key-product-concepts, users-and-their-needs, key-product-decisions, expected-user-experience, main-flows, staged-scope, acceptance-criteria).
4. Redactar `requirements/` en el formato que pida el caso (Lab 1: texto autocontenido. Labs 3 y 4: títulos cortos atómicos en tabla `ID | requirement`, con el detalle en flujos y criterios de aceptación).
5. Configurar `agents/eval-spec.md` con readiness gate, rúbrica y salida explícitos.
6. Evaluar de cero y guardar un archivo nuevo en `reports/` por iteración. Nunca sobrescribir.
7. Aplicar mejoras, re-evaluar, registrar lo duradero.

### 25.2 Calidad de requerimientos (refuerza la sección 2.1)
1. Lenguaje obligatorio, observable y testeable. Nada de "rápido", "adecuado" o "amigable" sin condición objetiva.
2. Atómico: detección, clasificación, alerta, degradación y escalamiento pueden ser IDs separados.
3. No dupliques umbrales: referencia el ID autoritativo (si un RF depende de un NFR, cita el NFR).
4. Ante resiliencia, escribe condición de falla, mitigación, límite y resultado observable.
5. Todo umbral viene del caso o de una decisión de producto documentada. No inventes umbrales.
6. Dos requerimientos que regulan el mismo evento de forma distinta son una contradicción, no más cobertura.
7. Un NFR de performance o disponibilidad debe decir qué degradación se espera al superar el objetivo.
8. Tras borrar o renumerar requerimientos, verifica IDs, referencias y enlaces mecánicamente.

### 25.3 Evaluación independiente
1. No pre-etiquetes la relación persona-requerimiento: sesga la relevancia. Que el evaluador la infiera.
2. Detecta necesidades con cero cobertura antes de puntuar pares.
3. Respeta el readiness gate: si falta una sección obligatoria, reporta `NOT EVALUABLE` o `FAILED — insufficient spec`, nunca un cero numérico inventado.
4. Todo puntaje parcial incluye el camino concreto al máximo.
5. "Aceptable" no es perfecto: conserva gaps críticos y rutas de mejora aun al pasar el umbral.
6. Mantén trazabilidad inversa: cada requerimiento se justifica por una necesidad, decisión, flujo o criterio de aceptación.
7. Los reportes históricos usan rúbricas viejas; lee siempre el `eval-spec.md` vigente antes de comparar.
8. Conflictos entre documentos autoritativos (quién configura la estructura académica en Lab 4, mínimo de POC en Lab 2) se explicitan y resuelven en todos los documentos a la vez, no se elige la interpretación más cómoda.

### 25.4 Qué prueba cada validación (no confundas)
1. Un chequeo de enlaces, IDs o estructura no prueba que el evaluador corrió ni que un POC funciona.
2. Una matriz de cobertura es evidencia declarativa, no prueba de runtime.
3. Un happy path end-to-end ejerce la interfaz de cada actor (formularios, uploads, decisiones, cambios de rol). Llamar la API directo valida otra capa.
4. Una propuesta de arquitectura sin app, deploy, benchmark o evaluador ejecutado debe decir exactamente eso en "open issues".
5. Un diagrama exportado o traducido se valida con render visual, cobertura fuente-render y bindings recíprocos de flechas.

### 25.5 Diagramas
1. Mermaid: compílalo y verifica que umbrales y nombres sigan coincidiendo con los RF y NFR vigentes.
2. Excalidraw: colores semánticos si el usuario los fija (Lab 11: azul servicios, amarillo patrones de reliability, verde bases de datos, rojo condiciones). El color del usuario pisa la paleta genérica.
3. En Windows (sistema de archivos insensible a mayúsculas) evita directorios que difieran solo por mayúsculas (`Diagram/` vs `diagram/`): normaliza a minúsculas.

## 26. Detalles de implementación útiles en POCs ([LAB])
1. React: si un handler necesita `event.currentTarget` después de un `await`, captura la referencia antes (`const form = event.currentTarget`) o fallará de forma intermitente.
2. POC multi-actor: FastAPI más React, con pruebas de backend, frontend, E2E en navegador, accesibilidad y build. Documenta la cobertura de requerimientos y los límites en un `REQUIREMENTS-COVERAGE.md`.
3. Un caso puede traer un POC con un camino feliz por usuario: ejecútalo con las UI reales de cada actor.
4. Estructura estándar de laboratorio nuevo: `agents/`, `core/`, `people/`, `reports/`, `requirements/`, `study-case/` en minúsculas, todo en inglés. Se puede extender con `design/` o una carpeta de implementación, pero sin reemplazar la base.

## 27. Feedback del profesor sobre los labs (prioridad alta para el final) [CLASE]

Cuatro mensajes. Cada uno se traduce en una regla de trabajo.

### 27.1 Entender cuándo y qué escalar, y por qué
Poner elementos no es arquitectura. Cada elemento que se añade para escalar o mejorar reliability debe responder: qué problema resuelve, qué métrica lo prueba, y si realmente aplica a ese componente. Pregunta del profesor: "¿un retry mejora o empeora la disponibilidad?"

Prueba antes de añadir cualquier elemento (checklist de 5 preguntas):
1. ¿Cuál es el bottleneck o la falla concreta, y con qué métrica se midió (P95, P99, CPU, availability)?
2. ¿Qué tipo de problema es (cómputo, datos, I/O, red, concurrencia, falla)? El tipo decide el patrón (sección 13).
3. ¿Este elemento ataca ese problema y no otro? Escalar algo que no es el cuello de botella no mejora nada.
4. ¿Qué costo o riesgo trae (recursos, complejidad, consistencia, nuevo SPoF)?
5. ¿Con qué prueba o fitness function verifico que mejoró?

### 27.2 Cuándo cada patrón ayuda y cuándo daña
Cada patrón tiene un "cuándo sí", un "cuándo no" y un riesgo. Usa esta tabla (la columna "riesgo" es derivación lógica de las definiciones de clase, no cita literal).

| Patrón | Ayuda cuando | Daña o no aplica cuando |
|---|---|---|
| Retry | Falla transitoria (timeout puntual, blip de red). Mejora el éxito percibido y la reliability | La falla es sostenida o es saturación: N reintentos multiplican por N la carga y CPU/RAM sobre un servicio ya caído o saturado, empeoran latencia y pueden bajar la availability. Con pagos, riesgo de efecto duplicado. Mejora con exponential backoff, tope de N y DLQ (sección 22.5) |
| Circuit Breaker | Dependencia que falla repetidamente: corta las llamadas, evita cascada y da tiempo de recuperarse | Antipatrón si solo oculta el problema: responde un fallback amigable y nadie ve que hay un problema de performance o de falla real. Un breaker abierto no es availability: solo evita propagar. Exige monitoreo y alertas cuando se abre, y un fallback con consecuencia de negocio definida |
| Health Endpoints | Nodos que pueden quedar unhealthy y hay un load balancer que enrute | Sin load balancer ni réplicas no hay a dónde enrutar: el endpoint solo informa |
| Load Balancer (más réplicas) | Cómputo saturado y app stateless | El bottleneck es la BD u otro recurso compartido: más app servers solo aumentan la presión sobre la BD. El LB solo es un nuevo SPoF si no es redundante |
| Cache (aside, distribuido) | Data repetitiva o que cambia poco, consulta costosa, tasa de MISS aceptable | Datos volátiles, sensibles o de un solo uso. TTL mal elegido produce stale data o muchos MISS. Riesgo de thundering herd |
| Cola asíncrona | Trabajo que nadie espera en pantalla, picos, desacople | Camino síncrono del critical path (el usuario espera la respuesta). No elimina un límite de capacidad sostenido: solo lo posterga |
| Read Replicas | 80% o más del tráfico son lecturas | Escrituras dominantes. Introduce replication lag (read-your-writes, monotonic reads) |
| Sharding | Datos desbalanceados por usuario y una sola BD no aguanta | Antes de cache y réplicas es prematuro. Complejidad de range queries y resharding |
| Rate Limiter / Throttling | Recursos limitados y costosos, noisy neighbors | Rechazar con 429 a clientes legítimos si el límite está mal calculado. Calcúlalo con Load, Volume o Stress testing |
| Bulkhead | Un cliente o caso edge puede hundir a los demás | Particiones mal dimensionadas dejan recursos ociosos |
| Strangler / Facade | Migrar legacy sin riesgo de big bang | Doble mantenimiento y algoritmo de ruteo |

Regla del profesor: aplica el patrón mínimo necesario y escala solo cuando logs, monitoring, dashboards y performance testing lo justifiquen (objetivo 7). Para cada patrón que propongas escribe en una línea: qué es, por qué aquí, qué riesgo trae.

### 27.3 Requerimientos siempre junto al diagrama
Toda arquitectura nace de una necesidad de negocio. Ninguna arquitectura existe sin requerimientos.
1. Pon los requerimientos (RF y RNF, con ID) al costado del diagrama, visibles en el mismo lienzo o página. En el examen Excalidraw van dentro del mismo drawing (sección 23).
2. Cada componente o decisión importante debe poder rastrearse a un requerimiento (trazabilidad, sección 2.1). Si un elemento no responde a ninguno, cuestiona si debe existir.
3. Los RNF deben tener umbral medible (por ejemplo "P95 menor a 2 s", "99.9% de availability") para que las fitness functions los verifiquen.

### 27.4 Tener claro quién es el usuario o cliente
1. Antes de diseñar, declara quién es el usuario o cliente de la arquitectura, qué actores existen y cuál es su pain point. No uses "usuario" para todo: si en el caso se llaman Client Company y Leasing Company, usa esos nombres en todos los documentos.
2. Distingue actor del dominio (con necesidades) de cuenta técnica o de control (segregación de funciones). Ver sección 24.1.
3. Las decisiones se justifican con las necesidades de ese actor, y la carga (load) y las métricas se eligen según lo que ese actor hace.
4. En ingeniería inversa de un diagrama sin documentar (examen), infiere los actores desde las interacciones y verifica que cada actor calce con sus flujos.
