# Consolidación GDD-01–05

Estado: borrador funcional, REV-02 pendiente de auditoría y ratificación. Fecha: 2027-01-01.

- [Identidad y pilares](00_VISION_GENERAL/DISENO.md) — GDD-01; Q-01,02,03,11,21,26,27,28,29.
- [Experiencia y perspectiva](01_EXPERIENCIA_DEL_JUGADOR/DISENO.md) — GDD-01; Q-01,04,11,12,13,14,16,25,29.
- [Bucle de decisión](02_BUCLE_JUGABLE/DISENO.md) — GDD-02; Q-03,08,11,12,13,14,15,16.
- [Agencia y consecuencias](03_LIBERTAD_Y_DECISIONES/DISENO.md) — GDD-02; Q-02,03,13,14,15,25,26,29.
- [Mundo autónomo](04_SIMULACION_DEL_MUNDO/DISENO.md) — GDD-03; Q-05,18,20,21,22,23,24,25,28.
- [Tiempo y continuidad](05_TIEMPO_Y_EVOLUCION/DISENO.md) — GDD-03; Q-06,17,18,22,26,28.
- [Objetivos y evolución](06_OBJETIVOS_Y_PROGRESION/DISENO.md) — GDD-04; Q-01,08,09,19,20,29.
- [Emergencia y causalidad](07_EVENTOS_Y_SITUACIONES/DISENO.md) — GDD-03; Q-08,18,22,24,25,26.
- [Coherencia sin equilibrio](08_DIFICULTAD_Y_DESAFIOS/DISENO.md) — GDD-04; Q-01,19,26,27.
- [Inicio y persistencia](09_PARTIDAS_Y_RAMIFICACIONES/DISENO.md) — GDD-04; Q-07,09,10,22,26,29.
- [Alcance y exclusiones](10_ALCANCE_Y_LIMITES/DISENO.md) — GDD-01; Q-05,11,21,26,28,29.
- [Integración y dependencias](11_INTEGRACION_FUNCIONAL/DISENO.md) — GDD-05; Q-04,05,06,10,11,12,13,14,17,18,20,22,23,24,25,26,28.

## Puertas pendientes
- Contrastar historia, capacidades iniciales y día exacto con áreas propietarias.
- Contrastar viabilidad, granularidad, rendimiento y contratos con CoreRPG; no certificada.
- Control Maestro: registrar Q-01–29 como decisiones locales y coordinar formalización; no se modifica área 00 desde esta PR.
- GDD-06: revisión de cobertura, coherencia, enlaces y auditoría independiente; no fusionar antes de ratificación.

## Criterios de auditoría
Cobertura de Q-01–29; ausencia de canon inventado; primacía causal; separación conocimiento/hechos; órdenes ambiguas consultadas; autonomía y no equilibrio; persistencia y ramas; separación de áreas y dependencias explícitas. Revisar también infraestructura GDD-00. No exigir pruebas de código a un borrador documental.

## REV-02
H01–H04 y R01 tratados; pendientes de dictamen. [Matriz inversa](TRAZABILIDAD.md), [aceptación TOTAL](ACEPTACION.md). CM-01 integrado, [acta](https://github.com/robdor80/poseidon/pull/1#issuecomment-8268223576). Enero 2027 aprobado, día pendiente.
