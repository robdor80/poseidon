# SUB-01.8.10 — Cierre documental y transferencia de integración

ID: SUB-01.8.10 | v0.1 | Fecha 2027-01-02 | Responsable: ChatGPT. Entrega de SUB-01.8 autorizada con Sol Alto, en PR #6; pendiente revisión integral SUB-01.9 y auditoría independiente posterior. Sin ratificación, fusión, contrato, implementación ni certificación de software.

## Entregables

| Minifase | Resultado |
|---|---|
| [8.1](SUB-01.8.1.md) | Apertura, alcance, base, evidencia y diez minifases |
| [8.2](SUB-01.8.2.md) | Inventario lógico de pack frente a estado mutable, 91 registros referenciados |
| [8.3](SUB-01.8.3.md) | Responsabilidades, flujos y puntos mínimos de contrato |
| [8.4](SUB-01.8.4.md) | C-01–03: colectivos, escala, información |
| [8.5](SUB-01.8.5.md) | C-04–06: reloj, autoridad, persistencia |
| [8.6](SUB-01.8.6.md) | C-07–09: tecnología, prospectiva, corte histórico |
| [8.7](SUB-01.8.7.md) | C-10–12: consecuencias, roles, recursos |
| [8.8](SUB-01.8.8.md) | P-01–18: disposición precisa y puertas afectadas |
| [8.9](SUB-01.8.9.md) | 12 casos CP, trazados a C e INT-01–14, todos NOT_RUN |
| 8.10 | Índice inverso, evidencias y traspaso |

## Trazabilidad inversa GDD → C (R-LORE-02)

Esta tabla indexa correspondencias de las minifases 8.4–8.7, no nuevos requisitos ni equivalencias exclusivas. Para Q consultar su [registro histórico](../../01_DISENO_VIDEOJUEGO/TRAZABILIDAD.md) y el [addendum vigente](../../01_DISENO_VIDEOJUEGO/ACTUALIZACION_LORE-01.md); prevalecen las rectificaciones posteriores sobre Q-07/19/28, y el canon sobre cualquier resumen histórico. Los propietarios locales de reglas/UI siguen siendo 10/11/12 incluso si dependen de C.

| Q | C-xx único existente relacionado |
|---|---|
| Q-01 | C-10, C-11 |
| Q-02 | C-10, C-11 |
| Q-03 | C-01, C-02, C-04, C-09, C-10 |
| Q-04 | C-03, C-08 |
| Q-05 | C-01, C-02, C-07, C-10, C-12 |
| Q-06 | C-04, C-12 |
| Q-07 | C-09 |
| Q-08 | C-10, C-11 |
| Q-09 | C-11 |
| Q-10 | C-06, C-12 |
| Q-11 | C-05, C-10 |
| Q-12 | C-05 |
| Q-13 | C-05 |
| Q-14 | C-05 |
| Q-15 | C-05 |
| Q-16 | C-03, C-08 |
| Q-17 | C-03, C-04, C-08 |
| Q-18 | C-01, C-02, C-03, C-04, C-06, C-08, C-12 |
| Q-19 | C-07, C-10 |
| Q-20 | C-02, C-07, C-10 |
| Q-21 | C-02, C-09, C-12 |
| Q-22 | C-04, C-06, C-08, C-09, C-10, C-12 |
| Q-23 | C-01, C-02, C-10, C-11 |
| Q-24 | C-01, C-02, C-10, C-11, C-12 |
| Q-25 | C-01, C-03, C-10 |
| Q-26 | C-05, C-06, C-07, C-10, C-11 |
| Q-27 | C-07, C-10 |
| Q-28 | C-02, C-12 |
| Q-29 | C-05, C-09, C-10, C-11 |

Todos los 29 Q están relacionados; C-01–12 conservan sus identificadores/prioridades del [registro candidato](../../00_CONTROL_MAESTRO/09_PETICIONES_A_CORERPG/LORE-01_CANDIDATOS.md), origen LC, correspondencia GDD, antecedente integrado/plan/brecha de verificación, propietario y aceptación. C-05 y C-03 intersectan órdenes/privacidad, C-06 y C-08 distinguen rama real e hipótesis; no fusionar semánticas por compartir una prueba. Así se materializa la **consolidación semántica propuesta** R-LORE-02, sin doce peticiones nuevas ni duplicar motor. El registro oficial de Control Maestro sigue vigente; tras aceptación del área se podrá enlazar este expediente desde él conforme a autorización. No editar dicho registro ni el panel ahora.

## Evidencia de comprobación de SUB-01.8.1–9

- Fuente canónica recuperada en rama: conteo por patrón de ID de las cuatro fichas, 91 IDs únicos (87 A, 2 A*, 2 P). Las cinco matrices de fase conservan el vínculo individual, sin afirmar plena equivalencia semántica todavía.
- 9/9 documentos publicados y recuperados con texto exacto; comprobación automatizada de encabezados: 12/12 C únicos, 18/18 P únicos, 12/12 CP únicos. Recuento de enlaces de esos 9 documentos: 52 destinos relativos únicos recuperados correctamente, 26 enlaces externos únicos cotejados con documento fijado a SHA o metadatos de PR; cero destinos fallidos. No es comprobación de todos los enlaces del área ni de las pruebas externas.
- CoreRPG corte `362ece8d8920b3fb567e4de307900299ee2b328b`, PR #84 integrada, #85 abierta/no integrada, #86 integrada como planificación estratégica. Fuentes acotadas (no inspección exhaustiva de código o prueba de retorno). Ninguna escritura en CoreRPG, ninguna modificación del canon o GDD ni apertura de petición.
- Pendientes conservados, P-13 expresamente no dependencia, P-14 excluido; P-08 no resuelto. CP-01–12 e INT-01–14 son aceptación propuesta, no ensayos. Este incremento no construye Content Pack ni Host, no hay runtime o CI acreditada mediante estas lecturas.

## Puertas posteriores y traspaso

1. **SUB-01.9 (requiere luz verde):** revisión integral de SUB-01.1–8, no sólo conteo de IDs: comparar todos los LC con semántica completa y R/P, confirmar estados A/A*/P, precisión de las familias LC08-03/04 y modalidad/duración LC11-03/05, coherencia IA/mandato, pausa/ramas, valores aprobados, precedencia GDD y trazabilidad/aceptación. Revisar resúmenes históricos del README y de 7.12, incluyendo distinción P-13/14. Corregir sólo con fuentes aprobadas, preservar historia o registrar aclaración; no pedir al director decisiones no imprescindibles. Comprobar enlaces, diff, SHA, alcance y ausencia de modificaciones ajenas; producir lista de hallazgos y resoluciones. No se inicia ahora.
2. **SUB-01.10 (requiere luz verde y puertas):** solicitar TOTAL a Data según [PGAD](../../00_CONTROL_MAESTRO/06_AUDITORIAS/README.md) con PR #6 y SHA/base exactos después de la revisión. Subsanar hallazgos y renovar revisión si cambia HEAD. Ratificación, integración y registro Control Maestro separados conforme a autorización. Data audita, no ratifica.
3. **Desarrollo futuro:** Control Maestro coordina C-01–12 con CoreRPG en el análisis posterior a UD-03.08, sin alterar prioridad de .07/.08 ni asignar unidades/contratos. Revalidar main, políticas y diagnóstico actualizado. Aceptación documental del área 03 no certifica ni desbloquea las capacidades externas. Áreas 10/11/12 y datos mundiales desarrollarán sus respectivos contratos y verticales cuando se autoricen; ninguna implementación en este incremento.

Resultado: SUB-01.8 entregado documentalmente para revisión; la única siguiente fase de trabajo interno es SUB-01.9, previa autorización. La evidencia final de publicación y HEAD se reflejará en la PR.
