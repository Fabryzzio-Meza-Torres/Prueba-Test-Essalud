# BRAIN.md: Arquitectura de Software (UTEC 2026-II, prof. Carlos Balbuena)

Este archivo es el cerebro de conocimiento de un curso. Está pensado para dárselo a otra IA antes de pedirle ayuda con casos de estudio, POCs, exámenes o papers del curso.

## 0. Reglas de uso para la IA que lea este archivo

1. Usa solo patrones, métricas, fórmulas y herramientas que aparecen en las secciones 2 a 17. Esa es la lista blanca del curso. La sección 2.1 (redacción de requerimientos) es material adicional aportado por el usuario (IEEE 830, ISO 29148), no de las diapositivas, y también está permitida.
2. Si el usuario necesita algo que no está aquí, no lo metas en silencio. Dilo así: "esto no se vio en el curso" y propón la alternativa más cercana del curso.
3. La sección 18 lista cosas que NO se vieron. No las uses como solución principal.
4. La sección 19 lista contenido que solo aparece en las guías resumen y no pude confirmar en las diapositivas. Úsalo con cautela y márcalo como "complemento".
5. Toda decisión se justifica con el problema, los pain points y datos o métricas. Nunca con gustos ni con "es lo más moderno".
6. No existe una arquitectura ganadora. Existe la que mejor resuelve el problema en su contexto.
7. Regla de escalado del profesor: aplica siempre el patrón mínimo necesario. Escala solo cuando haga falta, no antes.
8. Responde en español. Mantén los términos técnicos en inglés como en clase (bottleneck, throughput, circuit breaker, etc.).
9. Si te piden un diagrama o el diseño de una arquitectura (Excalidraw u otra herramienta), sigue la sección 22: formato, colores, nombres, conexiones y organización. Las tecnologías que aparecen en los diagramas de ejemplo (Spot, DynamoDB, Redis, etc.) pertenecen a esos casos, no a la lista blanca del curso. De los ejemplos se copia el formato, no la tecnología.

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

Fuente: Semana 13, Scalability Part III (advanced). Cinco bloques: CAP Theorem, Consistency, Replication, Batch Processing y Stream Processing. Libro recomendado por el profesor para profundizar: Designing Data-Intensive Applications (Martin Kleppmann, O'Reilly, 2017; el profesor avisó que ya salió la segunda edición).

### 14.1 Sistema distribuido y CAP

1. Definiciones de clase: Tanenbaum (1995), un sistema distribuido es una colección de computadoras autónomas enlazadas por una red y equipadas con un sistema de software distribuido. Coulouris (2001), un sistema donde los componentes de hardware o software, ubicados en computadoras unidas por red, comunican y coordinan sus acciones solo mediante paso de mensajes.
2. Ejemplo mostrado, el sistema distribuido de Twitter (X): clientes web y móvil entran por un Load Balancer que reparte a un Tweets Writer (escribe el tweet en la base de datos), un Timeline service (timeline home y de usuario), un Search service (Earlybird, basado en Lucene) y un servicio de conexión persistente (HTTP push con websocket). El Tweets Writer dispara un FANOUT asíncrono que actualiza el caché con las entradas de los seguidores, en un Redis cluster mantenido con Zookeeper, y otro flujo (Apache Storm o Heron) procesa las tendencias. Lo que se debe rescatar es el patrón de diseño (balanceador, servicios separados, fanout asíncrono, caché), no esas tecnologías, que no están en la lista blanca.
3. CAP: de Consistency, Availability y Partition Tolerance solo se pueden garantizar dos.
   1. Consistency (coherencia): todos los clientes ven los mismos datos simultáneamente. Toda lectura recibe la escritura más reciente o un error. Diagrama de clase: se actualiza el registro A a las 11:50 en una de las dos instancias del sistema y los dos lectores ven el registro A de las 11:50.
   2. Availability (disponibilidad): todos los clientes pueden leer y escribir en cualquier momento porque el sistema siempre responde, sin garantía de que la respuesta contenga la escritura más reciente. Diagrama: las instancias no están sincronizadas (Non-Sync), un lector ve el registro de las 11:50 y otro el de las 11:45, pero ambos reciben respuesta.
   3. Partition Tolerance: el sistema sigue funcionando como un todo aunque los nodos de la red fallen o no se comuniquen entre sí, es decir, aunque se pierda o se retrase un número arbitrario de mensajes entre nodos. Diagrama: entre el cliente y las instancias hay una cola (QUEUE) y un retry si hay falla de red, y las instancias intentan sincronizarse (Sync).
4. Combinaciones válidas, con lo que dicen las diapositivas:
   1. CP: hay riesgo de que parte de los datos quede no disponible. Ejemplos: MongoDB, HBase, Memcache, BigTable, Redis. Caso: aplicaciones financieras o bancarias. La disponibilidad es una propiedad muy importante, así que los CP son poco habituales, pero en finanzas se justifican porque dependen de la coherencia y de la seguridad de partición para descartar anotaciones incorrectas, incluso si se interrumpe el tráfico de datos.
   2. CA: un problema de red podría detener el sistema. Ejemplos: RDBMS (Oracle, SQL Server, MySQL). Se caracterizan por su gran coherencia y su máxima disponibilidad, pero ante un conflicto la disponibilidad puede disminuir a favor de la coherencia. La tolerancia a la partición queda en segundo plano.
   3. AP: los clientes pueden leer datos inconsistentes. Ejemplos: Cassandra, Riak, CouchDB. Caso: DNS (domain name system). Está disponible casi sin excepción (si cae un servidor, el siguiente se hace cargo), pero no ofrece coherencia: si se modifica un registro, el cambio puede tardar incluso varios días en propagarse por toda la jerarquía.
5. Al justificar una decisión di qué se sacrifica. Banco o pagos: se prioriza consistencia. Feed social o DNS: se prioriza disponibilidad con consistencia eventual.

### 14.2 Consistency

1. Idea inicial de clase: publicaste algo, refrescaste y no lo viste. Leíste de una réplica que aún no tenía tu escritura. Eso es un problema de consistency.
2. Consistency es una garantía, no una propiedad física. Define qué puede esperar una app sobre el orden y la actualidad de los datos cuando hay varias copias del mismo dato.
3. El problema existe porque los datos están replicados (con una sola copia no habría nada que coordinar). Es un espectro, no un sí o no: de eventual (en algún momento todas las réplicas convergen) a strong (todas ven siempre el mismo valor, al costo de más latencia). Sin garantías claras, cada equipo inventa una solución ad hoc para explicar por qué el usuario vio datos raros, normalmente descubierta en producción.
4. Linearizability, la garantía más fuerte: el sistema se comporta como si existiera una única copia de los datos y todas las operaciones ocurrieran en orden, una tras otra.
   1. Una vez que un valor es visible, todos lo ven. Si un cliente lee el nuevo valor de x, cualquier lectura posterior de cualquier cliente debe devolver ese valor o uno más reciente, nunca uno más viejo (no hay saltos hacia atrás en el tiempo).
   2. Cada operación parece instantánea en algún punto entre su inicio y su fin, y ese orden es el mismo para todos los observadores. Ejemplo de la línea de tiempo: el cliente A hace write(x=1) y luego write(x=2); el cliente B lee 1 y después 2. Nunca puede leer 1 después de haber leído 2.
   3. Es costosa pero necesaria en ciertos casos: locks distribuidos, contadores únicos, garantizar que un username no se registre dos veces. Casi nunca se necesita en todo el sistema: el feed de una red social no muestra el último post al instante y a nadie le importa. La mayoría de las apps usa consistencia eventual.
5. Garantías de orden (para qué sirven: sin orden garantizado dos réplicas pueden aplicar los mismos cambios en secuencias distintas y terminar con estados distintos):
   1. Orden total: todos los eventos caen en una única secuencia global en la que todos están de acuerdo, como una fila numerada sin ambigüedad.
   2. Orden causal ("pasó antes que"): solo se garantiza el orden entre eventos causalmente relacionados. Ejemplo: A es una pregunta, B es la respuesta a A, C es un evento no relacionado. Órdenes válidos: A, B, C y también C, A, B. Inválido: A, C, B, porque B depende de A y todo observador debe ver A antes que B; C es independiente y su posición no importa.
6. Transacciones distribuidas (ACID, pero a través de varios nodos): varios nodos aplican un cambio como una sola unidad, o todos hacen commit o todos hacen abort, nunca a medias.
   1. El problema son las fallas parciales: un nodo puede caerse a la mitad, perder la red o tardar en responder justo después de haber dicho sí, y el coordinador debe decidir sin saber con certeza qué pasó. Se necesita un protocolo de acuerdo.
   2. Two-Phase Commit (2PC): un coordinador y varios participantes (ejemplo de clase: inventario, pagos y envíos). Fase 1, prepare: el coordinador pregunta si todos pueden confirmar y cada uno responde sí o no. Fase 2, commit: solo si todos dijeron sí se confirma en firme en los tres; si alguno dijo no, abort en los tres.
7. Consensus: varios nodos (algunos pueden fallar) deben acordar un único valor. Es la base de Raft y Paxos, que lo resuelven de forma tolerante a fallas siempre que falle menos de la mitad de los nodos a la vez. Aplicaciones: leader election, locks distribuidos y mantener un log replicado consistente, base de muchas bases de datos distribuidas.

### 14.3 Replication

1. Qué es: mantener copias idénticas de los mismos datos en varias máquinas (réplicas), normalmente en ubicaciones distintas. Cada cambio escrito en una réplica debe propagarse, tarde o temprano, a las demás. No es gratis: más copias significan más coordinación, más complejidad y decisiones sobre consistencia.
2. Por qué replicar: alta disponibilidad, menor latencia (servir desde el nodo más cercano) y escalar lecturas repartiendo consultas. Analogía de clase: Netflix no se cae cuando un datacenter entero se apaga porque los datos viven replicados en varios nodos y si uno falla otro responde.
3. Leader-based (Leader-Follower): todas las escrituras pasan por el leader y ningún follower acepta escrituras directas.
   1. El leader envía un log de cambios (replication log) a cada follower, que lo aplica en el mismo orden. Las lecturas pueden ir al leader o a cualquier follower, repartiendo la carga de lectura a costo de posible desactualización.
   2. La replicación es casi siempre asíncrona por diseño. Hacerla síncrona (esperar a todos antes de responder) da consistencia fuerte pero sacrifica disponibilidad y latencia.
   3. Replication lag: ventana de tiempo en que un follower todavía no tiene tu último cambio. Es fuente de bugs sutiles y difíciles de reproducir: el usuario escribe algo y al leer un segundo después, de un follower rezagado, parece que desapareció aunque sí se guardó. Tres problemas típicos y su solución:
      1. Read-your-writes: el usuario escribe y al releer no lo ve. Solución: tras escribir, leer del leader.
      2. Monotonic reads: un mismo usuario ve los datos retroceder en el tiempo. Solución: que siempre lea de la misma réplica.
      3. Consistent prefix reads: se ve una respuesta antes que la pregunta que la originó. Solución: replicar en el mismo orden causal.
4. Multi-leader: más de un nodo acepta escrituras y las replica a los demás (replicación bidireccional).
   1. Cuándo tiene sentido: multi-datacenter (cada región escribe local, sin esperar al otro lado del mundo; ejemplo de clase, un leader en el DC de Lima y otro en el de Madrid) y apps que funcionan offline y sincronizan al reconectarse.
   2. Costo: conflictos de escritura. Dos leaders pueden aceptar escrituras distintas sobre el mismo dato casi al mismo tiempo y el sistema debe resolverlo (el último gana, merge, etc.).
5. Leaderless: ningún nodo es el leader. El cliente escribe directamente a varias réplicas a la vez, en lugar de pasar por un único punto de entrada.
   1. Se usa un quorum: W es cuántas réplicas deben confirmar una escritura y R cuántas se consultan en una lectura. Regla: W + R > N (N es el total de réplicas), así toda lectura verá al menos una escritura reciente.
   2. Ejemplo de clase: N = 3, W = 2, R = 2, 2 + 2 = 4 > 3, toda lectura intersecta con al menos una réplica que tiene la escritura reciente (aunque una réplica no haya sido escrita).
6. Comparación de las tres estrategias:
   1. Leader-Follower: un punto único de escritura, simple de razonar, puede ser cuello de botella o SPoF.
   2. Multi-leader: varios puntos de escritura, mejor para multi-región y offline, requiere resolver conflictos.
   3. Leaderless: sin punto único de escritura, muy disponible ante fallas, depende de quorums bien calculados.

### 14.4 Batch processing

1. Gancho de clase: el reporte de ventas llega a las 6 am y no al instante porque corrió como batch job durante la noche, procesó todo el día anterior de una sola vez y no evento por evento.
2. Qué es: procesa un conjunto de datos finito y conocido. A diferencia de un stream (que nunca termina), un batch job toma un input de tamaño fijo, lo procesa entero y termina. Es reproducible: se puede volver a correr y, si falla a la mitad, normalmente se reintenta desde cero sin efectos secundarios extraños. Ejemplos: reportes nocturnos, recalcular recomendaciones, construir índices de búsqueda, entrenar modelos sobre datos históricos.
3. Batch con herramientas Unix: ejemplo de clase, contar visitas a /checkout por IP con una cadena de pipes: cat access.log, grep '/checkout', awk '{print $1}', sort y uniq -c. Resultado: el conteo por IP, ordenado, sin escribir un programa propio. Cada programa hace una sola cosa bien y se comunica con el siguiente por texto plano; el pipe los encadena.
4. Filosofía Unix aplicada a datos: composability (programas pequeños y especializados que se combinan sin saber del resto del pipeline) e interfaz uniforme (texto plano, cualquier programa se conecta con cualquier otro). El mismo principio escala a MapReduce, pero distribuido en miles de máquinas.
5. MapReduce (map y reduce, nada más): procesa enormes volúmenes repartidos en muchas máquinas con solo dos funciones que define el desarrollador.
   1. Map transforma cada registro en paralelo; cada nodo aplica map() a su porción de datos de forma independiente.
   2. Shuffle mueve datos por la red agrupándolos por clave.
   3. Reduce combina cada grupo en el resultado final.
   4. Ejemplo clásico, word count: "el perro corre, el gato duerme" genera (el,1) (perro,1) (corre,1) (el,1) (gato,1) (duerme,1); el shuffle agrupa (el,[1,1]); reduce suma y da (el,2).
6. Batch hoy: MapReduce puro casi no se usa directo, fue reemplazado por motores más flexibles y rápidos con la misma idea. Spark y similares procesan en memoria cuando es posible (mucho más rápido que escribir a disco entre pasos). Orquestadores como Airflow programan y encadenan jobs batch (ejemplo: cada noche a las 2 am recalcular reportes) y manejan reintentos.

### 14.5 Stream processing

1. Gancho de clase: el banco avisa de un cargo sospechoso en segundos porque no espera al reporte nocturno, evalúa cada transacción al instante.
2. Qué es: procesa datos que nunca terminan, una secuencia continua de eventos que sigue llegando mientras el sistema está vivo. Reacciona casi en tiempo real, evento por evento o en pequeños grupos. Ejemplos: detección de fraude en pagos, alertas de monitoreo, feeds de actividad en vivo, inventario en tiempo real.
3. Event streams: una secuencia ordenada de eventos, un log append-only (solo se agrega al final, nunca se modifica ni se borra). Representan hechos que ya pasaron ("el usuario X hizo click en Y a las 10:03" es inmutable, si algo cambia se agrega un evento nuevo). Varios consumidores pueden leer el mismo stream, cada uno a su ritmo.
4. Cola de mensajes contra event stream:
   1. Cola: el mensaje se entrega y normalmente se elimina tras ser consumido, un mensaje para un consumidor, pensada para "tarea pendiente, hazla una vez".
   2. Event stream: los eventos se conservan (retención configurable), varios consumidores leen el mismo evento cada uno con su propio puntero, pensado para "esto ocurrió, que lo sepa quien le interese".
5. Procesando streams: windowing (como el stream no termina, las agregaciones, por ejemplo el promedio de los últimos 5 minutos, se calculan sobre ventanas de tiempo) y procesamiento stateful (muchos jobs deben recordar algo entre eventos, lo que agrega complejidad frente al batch sin estado). Ejemplo: detección de fraude, cada transacción se evalúa al instante contra el historial reciente del usuario; si se espera al batch nocturno, el fraude ya ocurrió.
6. Change Data Capture (CDC): en vez de que otros sistemas consulten la base de datos directamente, cada cambio de la base (fuente de verdad) se publica como evento en un stream de cambios. Consumidores del ejemplo: índice de búsqueda, caché, data warehouse y servicio de notificaciones. Cada consumidor lee el mismo stream a su propio ritmo sin tocar la base original.
7. Event Sourcing: guardar el cambio y no solo el estado final. En vez de guardar "el saldo actual es 100", se guarda la secuencia de eventos que llevó ahí y el estado se reconstruye sumando. El log de eventos es la fuente de verdad y la vista actual se reconstruye en cualquier momento reproduciéndolo desde el inicio. Ventaja: auditoría y debugging, se ve qué pasó y cuándo.
8. En esta unidad no se nombró ningún motor de stream concreto. Si propones uno, márcalo como opción externa.

### 14.6 Batch contra stream

1. Batch: input finito y conocido, se puede reprocesar desde cero, más throughput y más latencia. Ejemplo: reporte nocturno.
2. Stream: input infinito y continuo, procesa evento por evento, menos latencia y reacciona al instante. Ejemplo: detección de fraude.

### 14.7 Ejercicio de discusión y cómo razonarlo

Enunciado de clase: un sistema de ranking usa scores de un motor de scoring externo con P95 de 10 ms y P99 de 1000 ms. El PM pregunta por qué no se paraleliza para tener mayor velocidad de respuesta. La diapositiva solo dice "lets discuss", no da solución. Razonamiento propio basado en lo visto de percentiles (márcalo como tal si lo usas):
1. El problema no es la velocidad típica sino la cola: el 1 por ciento de las llamadas es unas 100 veces más lento que el P95. Paralelizar acelera el trabajo que se puede repartir, pero no arregla la latencia de una dependencia lenta.
2. Si cada request paralelizado necesita N respuestas del motor, espera a la más lenta. Con N = 10 llamadas independientes, la probabilidad de que al menos una caiga en la cola de 1000 ms es 1 - 0.99 elevado a 10, cerca de 9.6 por ciento, mucho más que el 1 por ciento original. Paralelizar puede empeorar el P99 de tu propio servicio.
3. Paralelizar además sube la carga sobre un tercero que no controlas.
4. Herramientas del curso para atacar el problema: timeout más Circuit Breaker, Retry con cuidado, Rate Limiter, caché para scores repetidos y medir con P95 y P99, nunca con el promedio.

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

Fuente: Capítulo 14, Security in Architecture (más los extras de C4 y architecture tests, ver sección 17).

### 16.1 Idea central

1. La seguridad no es solo el login. Se aplica en capas (Layers, Layers, Layers): varios controles de seguridad en distintas capas. Cuántos depende de la naturaleza de la aplicación.
2. Pregunta de clase para el diseño: ¿dónde creen que sus arquitecturas están teniendo problemas de seguridad?

### 16.2 Zero Trust

1. Definición (fuente citada: Zscaler): una arquitectura de seguridad construida para reducir la superficie de ataque de una organización, detener compromisos, prevenir el movimiento lateral de amenazas y bloquear la pérdida de datos. En palabras del profesor: no se confía en ningún actor que esté accediendo al sistema. Detectar y bloquear rápidamente.
2. La arquitectura tradicional se basa en tres rasgos:
   1. Perímetro de seguridad: todo lo de adentro de la red se asume confiable, lo de afuera no, y los firewalls actúan como porteros entre ambos.
   2. Backhaul traffic: los usuarios remotos se conectan por VPN a data centers centralizados para acceder a las aplicaciones (incluso las que están en la nube), lo que agrega latencia y complejidad.
   3. Scan traffic: los firewalls hacen escaneos superficiales del tráfico que entra y sale, pero muchas amenazas pasan sin ser vistas y les cuesta asegurar el tráfico encriptado.
   La conclusión del profesor: se asume que cualquier usuario que ya está en el sistema o red interna es de confianza.
3. Las cuatro debilidades de las arquitecturas tradicionales (diapositiva citada):
   1. Superficie de ataque ampliada: firewalls y VPNs tienen IP pública por diseño para dejar entrar a usuarios legítimos, y a más ubicaciones, nubes y trabajadores remotos hay más firewalls, más VPNs y más IPs públicas, por lo que la superficie de ataque y la vulnerabilidad crecen.
   2. Compromiso: los firewalls (físicos o virtuales) no tienen el rendimiento para inspeccionar tráfico encriptado a escala. Con cerca del 95 por ciento del tráfico web actual encriptado, las organizaciones quedan ciegas a la mayoría de las amenazas, que hoy se esconden en tráfico TLS o SSL.
   3. Movimiento lateral de amenazas: una vez que el atacante cruza el perímetro puede moverse por la red y acceder a los recursos conectados. Segmentar con más firewalls suele proponerse como solución, pero solo atiende el síntoma y no el problema de fondo, que es la propia arquitectura basada en firewall y perímetro.
   4. Pérdida de datos: sin inspección del tráfico encriptado, la data sensible puede salir sin ser detectada, y las herramientas tradicionales no están preparadas para fugas modernas como compartir archivos dentro de aplicaciones SaaS.
   Traducción del profesor: una VPN puede dejar accesos al tener una IP pública, los firewalls no funcionan bien con data encriptada, y una vez que el actor accede al sistema ya puede acceder a todo, incluso tu cuenta bancaria.
4. Los cuatro principios de Zero Trust (diapositiva citada):
   1. Verificar la identidad: todo pedido de acceso empieza autenticando la identidad del usuario o entidad que intenta acceder.
   2. Determinar el destino: la plataforma identifica el destino solicitado y se asegura de que sea legítimo y seguro.
   3. Evaluar el riesgo: se evalúa el contexto del intento de acceso (comportamiento del usuario, postura del dispositivo, ubicación, entre otras variables) para entender el riesgo.
   4. Aplicar la política: se aplica en tiempo real, por sesión, otorgando, negando o dando un nivel intermedio de acceso según el riesgo, para asegurar el acceso de mínimo privilegio.
   Traducción del profesor: Least Privileged Access significa dar a los usuarios solo el acceso mínimo para que ejecuten la acción solicitada, verificar que el destino exista y validar en forma constante que sus accesos sean válidos.
5. Cómo se implementa:
   1. Clasificar los recursos por criticidad y sensibilidad con una escala de 1 a 5. Ejemplos de clase: claves de acceso a la base de datos, criticidad 5 y sensibilidad 5; hojas de estilo, criticidad 1 y sensibilidad 1. Lo más crítico y sensible se protege más.
   2. Verificación de identidad estricta: MFA (autenticación multifactor) e IAM (gestión centralizada de identidades).
   3. Proceso de conexión en tres pasos: validar identidad y contexto, aplicar políticas de acceso y monitorear.
   4. Principio de acceso mínimo necesario: asignar solo los permisos necesarios para que la persona haga su trabajo.

### 16.3 Patrones de arquitectura de seguridad

1. Secure Gateway: definir un punto de entrada único antes de tener acceso a nuestras APIs. Es el API gateway pattern: un API gateway se ubica entre el cliente y una colección de microservicios y actúa como único punto de entrada, de modo que los clientes interactúan como si fuera un solo servicio. Puede encargarse de autenticación, rate limiting y caching. La diapositiva marca "Authentication + Authorization are here". Diagrama de clase: aplicaciones cliente (web server-side tradicional con View, Controller y Model, y una app de navegador o nativa) entran por el API Gateway (single entry point, con client specific APIs y protocol translation) hacia servicios REST (Product Info, Recommendation) y un servicio AMQP (Review). Las tecnologías REST y AMQP son parte del ejemplo.
2. Security Proxy: para cuando no se quiere proteger toda la API sino solo el punto más sensible, por ejemplo una API pública con una sección que solo usan los admins, o cuando ya hay API gateway pero se quiere proteger una zona sensible. Se expone un proxy endpoint al cliente, este hace las validaciones y, si todo está bien, accede a la API o componente real. Diagrama de clase (Proxy pattern): el Client llama request() al Proxy, el Proxy llama request() al RealSubject, el result vuelve al Proxy y de ahí al Client.
3. Audit Interceptor: como medida de seguridad o auditoría hay que capturar las transacciones que se hacen en el sistema. Diagrama de clase (flujo de auditoría de un repositorio de datos de salud de Oracle): el HTTP Request llega al REST Server, pasa por el Audit Interceptor (resaltado), luego por un OAuth 2.0 Interceptor y llega al FHIR Resource Provider; las respuestas vuelven por el mismo camino hasta el HTTP Response. OAuth 2.0 y FHIR son etiquetas del ejemplo, no contenido del curso.
4. Authorization Enforcer: centralizar todas las decisiones de seguridad en un único componente. Diagrama: el Client pasa por el Authorization Enforcer antes de llegar a la Business Logic; el enforcer consulta un Policy Decision Point (PDP), y este se apoya en un Policy Info Point (PIP) y un Policy Admin Point (PAP).
5. La diapositiva "Y más patrones" no desarrolla patrones adicionales. No inventes otros patrones de seguridad como parte del curso.
6. Cómo combinarlos (síntesis propia, el profesor los presentó por separado; dilo así si lo usas): Secure Gateway en el borde para autenticar y autorizar el acceso general, Security Proxy delante de la zona sensible (admin), Authorization Enforcer para centralizar las decisiones y Audit Interceptor para dejar registro de las transacciones. La cantidad de capas depende de la criticidad de lo que se protege.

### 16.4 Tips básicos de seguridad al diseñar

1. Si te comunicas con otro sistema o invocas una API, nunca envíes data sin encriptar. Hay que acordar con el cliente o servidor qué algoritmo de encriptación se usará. Enviar data sin encriptar expone al robo de datos. Extra de clase: el ataque Man in the Middle (MitM), donde un tercero se interpone en la comunicación.
2. Siempre encripta el password. Ver un password como 12345 en la base de datos es una vergüenza. (El detalle de hashing con salt es zona gris, ver sección 19.)
3. En un caso de estudio, la seguridad se justifica con criticidad y sensibilidad de los recursos y se dibuja como capas, no como "agregar login".

## 17. Diagramación, POC y verificación

POC (Proof of Concept):
1. Verificar la factibilidad a menor escala. La idea es demostrar que la arquitectura es IMPLEMENTABLE.
2. Responde: ¿es buena la arquitectura y se puede implementar?, ¿qué riesgos y limitaciones hay (incluso de negocio)?, ¿cómo funciona (vista básica de componentes)?, ¿qué tecnología conviene (testear y benchmark)?, ¿cuánto cuesta?, ¿cuánto demora?
3. Implementación: esqueleto de componentes (clases, load balancers, caché, message queue, etc.) y su interacción para ejecutar un flujo básico. Repos de ejemplo del profesor: balbuenac/skeleton-stack y kafka-java-spring.
4. Pasos: happy path, elementos que tengo (API externa, base de datos, servicios), tecnología que se adecua, benchmark si hay dudas.
5. Ejemplo del call center: TorusDB (BD pequeña), Cloudflare Worker (extraer data de API del banco), Python o Java, FastAPI o Spring, Mockoon para el mock server. Benchmark: TorusDB vs SQLite vs Postgres. El criterio se demuestra con data y métricas, no con subjetividad.
6. En labs: grupos de 2, Git, Excalidraw (u otra herramienta) exportando a PDF. En el POC, ningún equipo puede comunicarse con quien propuso la arquitectura.

Modelo C4 (Simon Brown): diagramar por niveles según quién consume.
1. Nivel 1 System Context: el sistema, sus usuarios y sistemas externos. Dirigido a: dirección, product managers, analistas de negocio, nuevos miembros del equipo, equipos de seguridad.
2. Nivel 2 Container: unidades desplegables (apps, APIs, BD). Dirigido a: arquitectos de solución, líderes técnicos, DevOps e infraestructura, arquitectos de seguridad, project managers.
3. Nivel 3 Component: bloques internos de un contenedor. Dirigido a: arquitectos de software, desarrolladores senior, team leads, revisores de código, QA.
4. Nivel 4 Code: clases e interfaces (a menudo UML generado por el IDE). Dirigido a: desarrolladores, revisores de código, mantenedores, desarrolladores junior.

Ejemplo C4 del material (Internet Banking System, tomado de la presentación de Simon Brown en Devoxx PL 2023; libro recomendado: Visualising Software Architecture). Sirve para copiar el formato, las tecnologías que muestra (Java, Spring MVC, Angular, Xamarin, Microsoft Exchange) no son lista blanca:
1. Nivel 1: el Personal Banking Customer (persona) usa el Internet Banking System (caja central), que usa el Mainframe Banking System y envía correos mediante un E-mail System. Los dos sistemas externos van en gris y el sistema propio en azul.
2. Nivel 2: dentro de la frontera punteada del Internet Banking System hay una Web Application (entrega la Single-Page Application), la Single-Page Application, una Mobile App, una API Application y una Database. Las apps usan la API Application por JSON/HTTPS, la API lee y escribe en la Database por JDBC, llama al Mainframe por XML/HTTPS y envía correo por SMTP.
3. Nivel 3: se abre la API Application. Un Sign In Controller usa un Security Component, y un Accounts Summary Controller usa un Mainframe Banking System Facade que habla con el Mainframe. El Security Component lee y escribe en la Database. Nótese el uso del patrón Facade para aislar el sistema externo.
4. Nivel 4: un diagrama de clases UML de uno de los componentes.
5. Convenciones visibles que conviene replicar: cada caja lleva nombre, tipo entre corchetes (Person, Software System, Container, Component), tecnología y una descripción corta; cada flecha lleva un verbo y, si aplica, el protocolo (Uses, JSON/HTTPS); la frontera punteada tiene el nombre del sistema o contenedor.

Architecture Tests: tests automatizados que verifican la integridad estructural: capas, slices, dependencias cíclicas, convenciones (MVC presente, camel case, dependencias que existen). Protegen la arquitectura a nivel de código. Ejemplo visto: ArchUnit, con un test de ejemplo en GitHub (repo archunit-examples de JonasHavers, clase ApplicationComponentsTest, que valida las reglas de los componentes de la aplicación). Todo test es bueno si tiene un propósito claro.

Fitness Functions: pruebas automatizadas que verifican de forma continua que se mantienen los atributos de calidad deseados (objetivo 2 del curso).

## 18. Lo que NO se vio en el curso (no lo propongas como solución central)

No aparece en el material, evítalo o márcalo como externo:
1. Patrones: CQRS, Saga, Outbox, Service Mesh, API Composition, Choreography vs Orchestration como tema, Leader Election como patrón de aplicación (solo se vio dentro de consenso).
2. Algoritmos de rate limiting (token bucket, leaky bucket, sliding window).
3. Seguridad concreta: OAuth2 (solo aparece como etiqueta en un diagrama de ejemplo del Audit Interceptor, sin explicarse), OIDC, JWT, SAML, WAF, detalles de TLS o de algoritmos de hashing por nombre.
4. SRE avanzado: SLO, error budgets, golden signals como marco, tracing distribuido con herramientas específicas (OpenTelemetry, Jaeger).
5. Herramientas de monitoreo no vistas como contenido: Prometheus, Grafana, Datadog, ELK. Solo se mostraron como ejemplo Splunk y Dynatrace.
6. Infraestructura como código y CI/CD (Terraform, Ansible, pipelines). Kubernetes solo aparece como contexto de ejemplos (pods), no se enseñó.
7. GraphQL, gRPC, WebSockets, versionado de APIs.
8. Bases de datos específicas más allá de las nombradas en la sección 14, índices avanzados o tuning.
9. Fórmulas de disponibilidad por "nueves" o cálculos de MTBF y MTTR.

## 19. Zona gris: aparece en las guías resumen, no pude confirmarlo en las diapositivas

Úsalo solo como complemento y dilo explícitamente:
1. Exponential Backoff en Retry.
2. Degradación elegante (graceful degradation) y Chaos Engineering.
3. Jerarquía fault, error, failure como tres términos distintos.
4. Balanceo en Capa 4 vs Capa 7 y Service Discovery.
5. Hashing con salt para contraseñas (en clase se dijo "encripten el password").
6. SOAP y Mainframe como ejemplos de sistemas detrás de un Facade.

## 20. Plantilla de respuesta para un caso de estudio

1. Problema y alcance (scope) en dos líneas.
2. Requerimientos funcionales y no funcionales, atómicos, verificables y trazables (sección 2.1).
3. Pain points y personas.
4. Load elegido y estimaciones (servidores, almacenamiento, ancho de banda).
5. Estilo arquitectónico elegido y por qué, con alternativas descartadas.
6. Persistencia y modelo de datos.
7. API (endpoints, verbs, status codes).
8. Diagrama top-down (C4 nivel 1 y 2 como mínimo), logical y physical si aplica, con el formato de la sección 22.
9. Happy path y POC con tech stack, benchmark si hay duda.
10. Métricas: availability, reliability, P95 y P99, thresholds.
11. Reliability patterns elegidos y dónde van.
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

## 22. Cómo diseñar los diagramas de arquitectura en Excalidraw

Esta sección se dedujo de dos diagramas de ejemplo que entregó el usuario: el Lab 6.2 de Balbuena Leasing Company (Requerimientos elegidos, Arquitectura Base, Arquitectura Escalada, primeras iteraciones y un diagrama de secuencia) y un diagrama llamado Arquitectura 3 (plataforma de tareas con migración Strangler, ejecución con checkpoint, seguridad previa y observabilidad). Los valores de color, tamaño y fuente se midieron en el archivo .excalidraw. Donde los dos ejemplos difieren se indica.

### 22.1 Principios generales

1. Una vista por diagrama y con propósito claro. El Lab separa dos vistas: Arquitectura Base (solo el happy path con servicios, BDs y APIs externas) y Arquitectura Escalada (la misma base más los patrones de reliability y scalability). Escalada reutiliza el layout de Base y solo agrega lo nuevo, para que se pueda comparar a simple vista.
2. Todo diagrama lleva título grande con versión y nombre del sistema (por ejemplo "Arquitectura Base, Balbuena Leasing Company"). Arriba o al costado va la sección "Requerimientos elegidos" como referencia. El logo del cliente es opcional.
3. El flujo se lee de izquierda a derecha. El actor que inicia va a la izquierda. El happy path forma una línea horizontal central con los servicios alineados y del mismo tamaño.
4. Las ramas secundarias salen del happy path: aprobadores y roles internos arriba, notificaciones y retornos de error abajo. Las líneas de retorno rodean por debajo en lugar de cruzar el camino principal.
5. Se numera el orden del flujo con números pequeños (1, 2, 3...) sobre el happy path, escritos en azul.
6. Un componente, una responsabilidad. Se aplica el diseño top-down: se baja de nivel hasta que cada caja hace una sola cosa.
7. Las APIs externas se dibujan como externas y las bases de datos solo como persistencia.
8. En el diagrama grande de zonas (Arquitectura 3) se agrupa por responsabilidad con contenedores punteados y título arriba: Clientes, Enrutamiento y coexistencia, Servicios, Capa de datos, Migración, Planificación, Pre-ejecución (Seguridad), Ejecución, Observabilidad y confiabilidad. El flujo va de arriba hacia abajo y de izquierda a derecha, por zonas.

### 22.2 Paleta de colores y qué significa cada uno

Paleta por defecto: la del Lab 6.2 (colores estándar de Excalidraw). Siempre se incluye una leyenda en el diagrama. Nunca se mezclan dos paletas en el mismo diagrama.

| Elemento | Forma | Relleno | Borde | Texto | Qué representa | Ejemplos |
|---|---|---|---|---|---|---|
| Servicio propio | Rectángulo redondeado | Azul claro #a5d8ff | Negro #1e1e1e | Negro | Un servicio con una sola responsabilidad | Register Service, Validation Service, Purchase Status Service |
| Base de datos | Elipse | Amarillo #ffec99 | Naranja #f08c00 | Naranja | Persistencia, con el dato que guarda entre paréntesis | BD (pyme), BD (contracts), BD (providers) |
| API o sistema externo | Rectángulo redondeado | Verde #b2f2bb | Verde #2f9e44 | Verde | Tercero fuera de nuestro control | SUNAT API, Sentinel API, Bank API, Gmail API |
| Patrón de reliability o scalability | Rectángulo redondeado | Rosado #ffc9c9 | Negro | Negro | Un patrón del curso aplicado en ese punto | Rate Limiter, Distributed Cache, Re-try Pattern |
| Decisión o pregunta | Rombo | Rosado #ffc9c9 | Negro | Negro | Bifurcación con salidas rotuladas Sí y No | ¿Acept? |
| Frontera de patrón | Rectángulo grande redondeado sin texto interno | Naranja claro #ffd8a8 | Negro | Título grande afuera | Agrupa los servicios que protege un patrón | Circuit Breaker, Bulkhead Pattern |
| Servicio transversal de notificación | Rectángulo redondeado | Morado #d0bfff | Morado #9c36b5 | Morado | Notifica resultados y errores al actor | Notificacion Service |
| Actor | Figura de palito | Azul claro | Azul #1971c2 | Azul #1971c2 | Persona o rol que usa el sistema, con rol y nombre | pyme (cliente), Gerente de Ventas |
| Load balancer | Cuadrado negro con texto debajo | Negro | Negro | Negro | Balanceo, con el algoritmo escrito debajo | Weighted Least Connection |
| Servidores | Ícono de BD azul con etiqueta debajo | Imagen | Sin borde | Negro | Instancias detrás del balanceador | Servidor 1, 2, 3 |

Colores del texto suelto sobre las conexiones:
1. Verde: éxito o estado correcto ("Ok", "val ok", "status: val_pre_contract").
2. Rojo: fallo o rama de error ("val failed", "fail: no_providers").
3. Negro: datos que viajan o preguntas ("RUC", "Razón Social", "yes", "No").
4. Rosado: nota del patrón junto al servicio donde se aplica ("retry pattern").
5. Azul: etiquetas de actores y números de orden del flujo.

Variante vista en el diagrama Arquitectura 3 (usar solo si se pide, y con leyenda): azul para servicios, amarillo redondeado para componentes o mecanismos clave (BFF, Strangler Router, Fair Planner, Sandbox, Re-encolar, Alerts), verde para almacenamiento y cachés (Tasks DB, Redis Cache), rombo rosado para decisiones con ramas Sí y No, gris para legacy (Legacy System, Legacy DB) y contenedores punteados para zonas. Ojo con los conflictos: en esa variante el amarillo es mecanismo y el verde es datos, en la paleta del Lab el amarillo es BD y el verde es externo. Por eso la leyenda manda.

### 22.3 Formas, tamaños y tipografía

1. Rectángulos con esquinas redondeadas para servicios, patrones, APIs y notificaciones. Elipses para BDs. Rombos para decisiones. Figura de palito para actores.
2. Todas las cajas de servicio del mismo tamaño (alrededor de 140 por 48 px, o 160 por 41 px) y alineadas a la cuadrícula de 20 px de Excalidraw.
3. Fuente a mano alzada de Excalidraw (Excalifont), trazo estándar con roughness 1. El texto va centrado horizontal y verticalmente dentro de la caja.
4. Tamaños de texto: servicios 16 a 20 px, etiquetas de actores y notas 16 px, títulos de patrón (Circuit Breaker, Bulkhead Pattern) 36 px, título de versión alrededor de 90 px, título del lab más grande aún.
5. Fondo blanco. Trazo negro #1e1e1e por defecto. El borde de color solo se usa en BD (naranja), API externa (verde), notificación (morado) y actores (azul).

### 22.4 Nombres: bien definidos y cortos

1. Servicios: de dos a cuatro palabras con la forma Dominio y Service (Validation Service, Financial Service, Pre Contract Service, Purchase Status Service). Un nombre dice qué hace, sin verbos largos ni frases.
2. Bases de datos: "BD (qué guarda)", por ejemplo BD (contracts). Una BD por dominio, sin nombrar tecnología hasta que el POC la justifique.
3. Externos: "Proveedor API" (SUNAT API, Bank API).
4. Patrones: el nombre del curso, tal cual (Rate Limiter, Distributed Cache, Re-try Pattern, Circuit Breaker, Bulkhead Pattern, Load Balancer).
5. Actores: rol y nombre (Gerente de Ventas, pyme (cliente)).
6. Un solo idioma y la misma palabra para lo mismo en todo el diagrama (si es "cliente", no "usuario" en otro lado). Se revisa la ortografía: en los ejemplos hay erratas como "Distribued" y "Finantial" que no deben copiarse.
7. Las notas son breves y concisas. Si hace falta explicar algo largo, va en un recuadro punteado aparte con la forma input y output (como las notas de contrato del diagrama Arquitectura 3).

### 22.5 Conexiones claras y con fundamento

1. Flechas negras sólidas, de grosor 2, con punta solo en el extremo de destino. Una flecha por relación, con dirección clara: de quien llama hacia quien recibe.
2. Las flechas se anclan a las cajas de ambos extremos con los conectores de Excalidraw (en el ejemplo, 159 de 189 flechas están ancladas por los dos lados). Al mover una caja, la flecha la sigue.
3. Se usan flechas con codos (elbow) para rutas largas y para rodear, y se evitan los cruces innecesarios. Si un cruce es inevitable, se reubica una caja.
4. Flecha punteada para flujos asíncronos, copias en sombra o retroalimentación opcional (por ejemplo la observación del cliente o la copia asíncrona a otro sistema). Flecha de doble punta solo para sincronización real entre dos componentes.
5. Cada flecha importante lleva una etiqueta corta con el dato o el estado que viaja (RUC, Razón Social, status: val_pre_contract, fail: no_providers). Éxito en verde, error en rojo.
6. Las decisiones salen del rombo con dos ramas rotuladas (Sí y No, o yes y No). Nunca una salida sin rótulo.
7. Servicio hacia API externa: flecha del servicio hacia el externo con la etiqueta del dato que se envía. Servicio hacia BD: flecha directa. Si hay patrón entre ambos, va en el medio: servicio, luego Distributed Cache o Re-try Pattern, luego BD.
8. Rate Limiter se coloca pegado al servicio que protege, con la flecha apuntando a ese servicio. Circuit Breaker y Bulkhead se dibujan como contenedor naranja alrededor de los servicios que protegen, con su título afuera y una flecha de entrada.
9. Fundamento: cada conexión y cada patrón agregado debe poder responder para qué existe. El fundamento sale de un requerimiento, un pain point, una métrica (por ejemplo P95 1.5 s y P99 2.0 s anotados junto al servicio crítico, o ">3 seg" de timeout junto a la API lenta) o un bottleneck o SPoF identificado.

### 22.6 Organización y orden

1. Alinear: servicios del happy path en una misma línea horizontal con espaciado uniforme. Actores a la izquierda. Aprobadores o roles internos agrupados arriba. Notificaciones abajo.
2. Cada BD se coloca cerca del servicio dueño, arriba o abajo de él. Se evita una BD compartida con flechas largas que crucen todo el diagrama.
3. Las APIs externas se ubican junto al servicio que las invoca, arriba o a un costado.
4. Los contenedores (patrón o zona) no se superponen entre sí y llevan su título afuera o arriba a la izquierda.
5. El diagrama debe poder leerse al exportarlo a PDF. Si hay demasiados elementos, se parte en zonas o en varias vistas.
6. Se conservan las primeras iteraciones en un área aparte ("Firsts iterations") para mostrar cómo evolucionó el diseño.
7. Para el happy path se puede agregar un diagrama de secuencia (actor, servicios en columnas con líneas de vida punteadas y mensajes en orden).

### 22.7 De Arquitectura Base a Escalada: qué agregar y por qué

La Base solo muestra el happy path. La Escalada agrega, cada uno con un motivo explícito:

1. Load Balancer (cuadrado negro) y Servidor 1, 2, 3 delante del primer servicio, con el algoritmo escrito (Weighted Least Connection). Motivo: evitar saturar un servidor y quitar el SPoF.
2. Circuit Breaker como contenedor naranja alrededor del servicio que llama a APIs externas (SUNAT API, Sentinel API) junto con esas APIs. Motivo: una API de tercero lenta o caída no debe arrastrar al sistema.
3. Distributed Cache (rosado) entre el servicio y la BD que recibe lecturas repetitivas (pyme, providers, managers). Motivo: bajar latencia y carga de BD.
4. Rate Limiter pegado a los servicios con recursos limitados o costosos. Motivo: proteger la estabilidad y el costo.
5. Re-try Pattern antes de las escrituras a BD con fallas transitorias (contracts, delivery receipts). Motivo: fallas transitorias de red o de BD.
6. Bulkhead Pattern como contenedor naranja alrededor de los servicios de login y aprobación de los gerentes. Motivo: aislar recursos para que un grupo de usuarios no hunda al resto.
7. Métricas P95 y P99 anotadas junto al servicio crítico, y estados rotulados (Ok, val failed, fail: no_providers) en cada rama.

### 22.8 Ejemplo de flujo bien conectado (descrito en texto)

1. pyme (cliente) hacia Load Balancer (Weighted Least Connection), que reparte entre Servidor 1, 2 y 3, y estos hacia Register Service. Etiqueta: RUC y Razón Social.
2. Register Service hacia Validation Service. Validation Service está dentro de la frontera Circuit Breaker junto con SUNAT API y Sentinel API (verdes). Validation Service guarda en BD (pyme) pasando por Distributed Cache.
3. Si la validación falla, Validation Service va hacia Notificacion Service (morado) con etiqueta "val failed" en rojo, y de ahí vuelve al cliente por una línea que rodea el diagrama por abajo.
4. Si valida, sigue hacia Create Purchase Request Service (con Rate Limiter pegado), luego Financial Service (con Bank API verde), luego Providers Availability Service (con Distributed Cache y BD (providers)), luego Provider Ranking Service, y así hasta Purchase Status Service, que recibe las flechas de estado de cada paso con etiquetas "Ok" en verde.
5. Los gerentes (actores azules) entran por Login Service dentro de la frontera Bulkhead Pattern, hacia Aprove Purchase Service, Evaluate Deadlines Service y Quotas and Plan Service, que convergen en Evaluate Pre-Contract Service.

### 22.9 Parámetros técnicos para generar un archivo .excalidraw

Si hay que producir el JSON del diagrama:
1. Relleno sólido (fillStyle solid), roughness 1, strokeWidth 2 en flechas, fontFamily 5 (Excalifont), fontSize 16 a 20 para servicios, texto centrado con el texto contenido dentro de cada caja (containerId).
2. Colores: servicio #a5d8ff con borde #1e1e1e, BD #ffec99 con borde #f08c00, externo #b2f2bb con borde #2f9e44, patrón o decisión #ffc9c9, frontera #ffd8a8, notificación #d0bfff con borde #9c36b5, actor con borde y texto #1971c2.
3. Flechas con startBinding y endBinding hacia los ids de las cajas, endArrowhead "arrow", y strokeStyle "dashed" solo para flujos asíncronos.
4. Posiciones múltiplos de 20 (gridSize 20). Cajas de servicio del mismo ancho y alto.
5. Agregar una leyenda dentro del lienzo con un ejemplo de cada color usado.

### 22.10 Lista de verificación antes de entregar un diagrama

1. ¿Tiene título con versión y sistema, requerimientos de referencia y leyenda de colores?
2. ¿Cada caja tiene un nombre corto, único y una sola responsabilidad?
3. ¿Los colores y formas son los de la leyenda y no se mezclan paletas?
4. ¿El happy path se lee de izquierda a derecha, alineado y numerado?
5. ¿Cada flecha tiene dirección, está anclada y lleva etiqueta cuando mueve un dato o un estado?
6. ¿Los errores van en rojo y los éxitos en verde, y las decisiones tienen dos salidas rotuladas?
7. ¿Se evitaron los cruces y las líneas de retorno rodean por abajo?
8. ¿Las APIs externas están en verde y las BDs solo como persistencia (sin tecnología)?
9. ¿Cada patrón tiene su motivo (bottleneck, SPoF o métrica) y solo hay patrones del curso?
10. ¿Se puede leer al exportar a PDF y se revisó la ortografía?