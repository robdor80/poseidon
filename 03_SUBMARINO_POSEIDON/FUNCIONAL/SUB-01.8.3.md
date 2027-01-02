# SUB-01.8.3 — Fronteras de responsabilidad, flujos y puntos de contrato

ID: SUB-01.8.3 | v0.1 | 2027-01-02 | Responsable: ChatGPT | Propuesta de requisitos; no contrato acordado. [Base](SUB-01.8.1.md) y [contenido lógico](SUB-01.8.2.md).

## Propietarios y consumidores

| Productor / autoridad | Entrega lógica | Consumidor | No delegar ni duplicar |
|---|---|---|---|
| 02/03/08/09 | Canon, LC y capacidades concretas, perfiles y límites | 10/12/11 | 03 es dueño de protagonista y plataformas; 08 referencia identidad; 09 desarrolla familias mediante referencias |
| 04–07/13 | Identidades/atributos, pertenencias, relaciones, contexto global y redes; procedencia y fecha | 10/12 | No duplicar activos de Estado en agrupación ni confundir redes ficticias con hechos reales |
| 10 (sistemas) | Semántica funcional de decisiones, intervenciones, condiciones, visibilidad, continuidad | 12 y Core mediante contrato 00 | No implementar lógica autoritativa paralela; no atribuir al pack decisiones del mundo |
| 12 (pack futuro) | Definiciones, perfiles, políticas y datos declarativos compatibles con contrato acordado | Core/Host | Sin código ejecutable de pack, sin LLM, sin estado vivo persistido como fuente de verdad alternativa |
| CoreRPG | Catálogo validado, estado autoritativo, reloj, RNG, admisión, ejecución, efectos y persistencia; vistas autorizadas según contrato | Host y consumidores de simulación de confianza | Único escritor lógico; no exponer WorldState/Inspector, resultados internos o datos de terceros a UI, jugadores o IA narrativa |
| 11/Host | Entrada, interacción 2D, gestión física de almacenamiento, presentación, autenticación/contexto autorizado y solicitud de avance/acción/consulta | Regente-jugador y servicios autorizados | No mutar estado directamente, ni segundo reloj/planificador, ni hacer que una respuesta textual sea un hecho |
| IA narrativa opcional del Host | Interpretación/propuesta y verbalización a partir de vista autorizada | Jugador / Host mediante validación | No confundir con IA ficticia (una sola IA de mando/asistencia, conducta lógica parametrizada); no autoridad ni privilegios añadidos |
| Control Maestro | Coordinación, requisitos genéricos, contratos y evidencia/puertas | 03/10/11/12 y Core | No asignar versión/unidad externa ni dar aprobación unilateral |

Base: [arquitectura local](../../00_CONTROL_MAESTRO/02_ARQUITECTURA/README.md), [GDD-05-11](../../01_DISENO_VIDEOJUEGO/11_INTEGRACION_FUNCIONAL/DISENO.md), [CoreRPG README](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/README.md), [frontera Host/IA](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/docs/ai-host-boundary.md).

## Flujos lógicos que deben poder demostrar los contratos futuros

| Flujo | Petición y datos necesarios (conceptuales) | Invariante y salida | Necesidades existentes |
|---|---|---|---|
| Inicializar | Corte y catálogo versionados, identidad de campaña, fases, hechos y procedencia | Un estado coherente o rechazo sin publicación parcial; nada de historia futura en vistas | C-02/06/09 |
| Regente ordena | Intención expresada, ámbito, sujeto, autoridad, condición, política válida, identidad de solicitud | Interpretación no es admisión; condición evaluada sobre evidencia disponible, revalidación real de ejecución; consulta ante ambigüedad, rechazo seguro, resultado con recibo o estado pendiente | C-03/04/05/06 |
| IA ordinaria / defensa | Política previa, acontecimiento observado, ámbito y capacidad disponible | Una única fuente de autoridad/agenda; emergencia no crea mandato para ataque directo | C-04/05/06 |
| Nave presta servicio | Identidades, proveedor, destino, autorización, estado, recurso/entidad y restricción de capacidad | Servicio orbital registra efecto abstracto y conserva identidad; si falla no duplica ni crea recursos por error; comunicación y transporte físico separados | C-04/05/06/07 |
| Inteligencia e informe | Fuente, permiso, actor, fecha ocurrencia/adquisición, evidencia y consulta autorizada | Informe trazable, incertidumbre, contradicción, vigencia; no revelar inexistencia/existencia secreta por errores, métricas o cursores. Fuente individual se extingue al morir sin borrar archivo previo | C-03/08/09 |
| Predicción y recomendación | Pregunta, hipótesis explícitas, estado proyectado autorizado y horizonte | Escenario hipotético aislado, no mira futuro ni consume el RNG autoritativo; no publica efectos ni crea rama de partida automáticamente | C-03/06/08 |
| Intervención o revelación | Acción ficticia autorizada, alcance, evidencia observada, efectos tipados | Una sola publicación causal; respuestas autónomas de colectivos y población, revelación gubernamental confirmada activa protocolo, conocimiento no global instantáneo | C-01/03/05/07/10/11 |
| Pausa, guardar, restaurar, rama | Frontera causal, orden conocida, modo solicitado, referencia de punto explícito | Pausa absoluta; restaurar continuidad no crea rama ni permite retroceder para deshacer consecuencias de la partida; ramificación explícita recursiva independiente conserva pasado compartido; P-08 no resuelto | C-04/06/12 |
| Resolución y sucesión | Mandato, estado real, autorización de Consejo, condición terminal o continuidad | No sustituir autoridad del jugador por puntuación, un LLM, muerte de forma o automatismo; diferenciar reseteo narrativo de restauración | C-01/05/06/10/11 |

## Condiciones mínimas de un futuro contrato

Para cada flujo, productor y consumidor acordarán **versión/SHA y perfil compatible, identidad y ámbito, reglas de autoridad y visibilidad, semántica y unidades, entradas/precondiciones, efectos, estados pendientes y errores no reveladores, recibos/duplicados, orden causal/revocación, persistencia/migración, coste y oráculo independiente**. Cuando haya capacidad integrada se reutiliza sin duplicar; ante laguna comprobada tramitar una extensión genérica bajo C-xx; si sólo falta política específica, corresponde a 10/12/11. El contrato de pack de identidad no equivale a contrato de efectos. P-08 impide cerrar admisión/publicación/ejecución durante pausa. No diseñar un wire ni prometer atomicidad entre sistemas hasta demostrarla. Estas descripciones no crean nueve solicitudes adicionales.

Aceptación documental: toda mutación tiene autoridad Core y todo dato tiene propietario/procedencia; ninguna función de presentación ni recomendación obtiene capacidad de escritura. Aceptación futura: comparar estado autoritativo, observación y recibos, con una ejecución directa y otra interrumpida/reintentada; exigir decisiones autorizadas, ausencia de efectos repetidos y privacidad diferencial. NOT_RUN runtime.
