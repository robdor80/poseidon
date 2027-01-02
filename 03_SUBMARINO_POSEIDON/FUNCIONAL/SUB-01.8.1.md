# SUB-01.8.1 — Apertura y corte de evidencia para integración

ID: SUB-01.8.1 | Versión 0.1 | Fecha 2027-01-02 | Responsable: ChatGPT | Autoridad: director, luz verde expresa SUB-01.8 con Sol Alto. Estado: propuesta documental en PR #6. Escalado justificado por la frontera de arquitectura y contratos críticos; no autoriza SUB-01.9, código, peticiones externas, auditoría TOTAL ni fusión.

## Punto de partida verificable

- POSEIDÓN main/base PR #6: `17728bd7e258a00d0b9c1e2c72632b9caba6890a`; rama `design/sub-01`, HEAD de entrada `7e15b35f901e89ef4c6c91c99dae3328e8988166`, 73 commits, 67 archivos cambiados, PR borrador abierta. [PR #6](https://github.com/robdor80/poseidon/pull/6).
- [Control Maestro](../../00_CONTROL_MAESTRO/README.md), [gobierno](../../00_CONTROL_MAESTRO/01_PRINCIPIOS_RECTORES/GOBIERNO.md), [arquitectura](../../00_CONTROL_MAESTRO/02_ARQUITECTURA/README.md), [plan](../../00_CONTROL_MAESTRO/03_PLANIFICACION/README.md), [contratos](../../00_CONTROL_MAESTRO/08_CONTRATOS/README.md), [peticiones](../../00_CONTROL_MAESTRO/09_PETICIONES_A_CORERPG/README.md), [acta LORE-01](../../00_CONTROL_MAESTRO/05_ACTAS/LORE-01-CIERRE.md), [C-01–12](../../00_CONTROL_MAESTRO/09_PETICIONES_A_CORERPG/LORE-01_CANDIDATOS.md), [GDD histórico](../../01_DISENO_VIDEOJUEGO/TRAZABILIDAD.md), [addendum ratificado](../../01_DISENO_VIDEOJUEGO/ACTUALIZACION_LORE-01.md), [integración GDD](../../01_DISENO_VIDEOJUEGO/11_INTEGRACION_FUNCIONAL/DISENO.md). Se consultaron también principios, decisiones, panel, auditorías, actas y plantillas.
- SUB-01.1–7 entregados: matrices de 29/22/12/15/13 registros LC (91; 87 A, 2 A*, 2 P), 22 R, 18 P y [14 escenarios INT](SUB-01.7.11.md). Cobertura de referencia, no certificación semántica. Fuente canónica: fichas [Poseidón](../POSEIDON.md), [Regente](../REGENTE.md), [nave](../NAVE_ESTELAR.md), [IA](../IA.md) y [rectificaciones](../../02_HISTORIA_Y_LORE/RECTIFICACIONES.md).
- Las carpetas 10_SISTEMAS_JUGABLES y 12_CONTENT_PACK contenían solo .gitkeep al inventariarlas. No se crea pack ejecutable, schema ni sistema aquí. Área 03 entrega requisitos y contenido lógico; sus consumidores se desarrollarán con su propio encargo.
- CoreRPG main consultada por referencia de rama: `362ece8d8920b3fb567e4de307900299ee2b328b`, mismo corte que LORE-01. [README](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/README.md), [contrato inicial de packs 4.2](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/docs/phases/4.2-content-pack-contract.md), [continuidad posterior a .08](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/docs/control/ud-continuidad-post-0308.md), [hoja de ruta](https://github.com/robdor80/CoreRPG/blob/362ece8d8920b3fb567e4de307900299ee2b328b/docs/control/ud-roadmap-id-transfer.md). El README histórico no refleja por sí solo todos los incrementos posteriores; se contrasta con contratos, actas y PR.
- CoreRPG [PR #84](https://github.com/robdor80/CoreRPG/pull/84) fusionada (merge `afc9d7c727723ed6d67a330c80747de0bbc6042b`); su banco contractual y alcance precedentes NO certifican POSEIDÓN. [PR #85](https://github.com/robdor80/CoreRPG/pull/85) abierta y no fusionada, entrega parcial UD-03.07 en HEAD observado `f94f5c90043f8130bf9feb575a58ddb5567c5659`; no se usa como capacidad integrada. [PR #86](https://github.com/robdor80/CoreRPG/pull/86) fusionada (main citado), continuidad estratégica posterior a UD-03.08, no aprobación del índice candidato ni certificación de ampliaciones.

## Regla de evidencia y estado

**I**: antecedente integrado documentado, sólo dentro de su alcance. **D**: diseño/plan externo contrastado, sin acreditación funcional para POSEIDÓN. **V**: brecha de verificación, resultados/contrato específico NO verificados, no afirmación de ausencia de código. Un candidato puede combinar I/D/V. Se inspeccionan fuentes documentales seleccionadas, no todo el código ni todas las pruebas de CoreRPG; no se ejecutan ensayos externos. No confundir prioridad sugerida del producto con orden de CoreRPG. Mantener C-01–12 existentes como únicas familias, sin duplicados; la consolidación semántica prepara la coordinación de R-LORE-02, no constituye petición remitida.

## Minifases secuenciales

1. Apertura/evidencia (este documento).
2. Inventario declarativo y frontera pack/estado.
3. Responsabilidades, flujos y criterios de contrato.
4. Consolidación C-01–03: colectivos, multiescala, conocimiento.
5. C-04–06: tiempo, autoridad, persistencia.
6. C-07–09: tecnología, predicción, inicialización.
7. C-10–12: consecuencias, roles, escala.
8. Pendientes P-01–18: disposiciones y dependencias.
9. Aceptación de integración, casos positivos, negativos y de aislamiento.
10. Cierre, índice inverso, evidencias, transferencia para revisión.

Cada bloque se publica y recupera antes de continuar. Mantener GDD, lore y fichas fuente sin modificación. No asignar nuevos contratos, versiones, unidades, presupuestos ni API. Al cierre presentar entrega para autorización de SUB-01.9; no autoaprobar.
