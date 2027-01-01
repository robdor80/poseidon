# Modelo PGAD v1.0
Plantilla no enviada; sustituir marcadores por valores reales. Consultar [norma local](../06_AUDITORIAS/README.md).
```text
[AUDITORIA][POSEIDON][AREA][PR-N][FASE][REV-NN][SOLICITUD]
PROTOCOLO: PGAD v1.0
REPOSITORIO: robdor80/poseidon
PR: [número y URL]
AREA: [área]
FASE: [fase]
REVISION: [revisión]
BASE_RAMA: [rama]
BASE_SHA: [40 hex]
HEAD_RAMA: [rama]
HEAD_SHA: [40 hex]
ALCANCE:
ORDEN_Y_CRITERIOS:
EVIDENCIAS:
DEPENDENCIAS:
PROFUNDIDAD:
RESTRICCIONES: lectura; sin Codex, Work, MSI, cambios ni fusión
SOLICITUD: dictamen independiente conforme a PGAD; responder al remitente autorizado.
```
Dictamen: conservar identidad y campos hasta HEAD_SHA, sustituir SOLICITUD por DICTAMEN en cabecera; completar DICTAMEN, ALCANCE_ACREDITADO, FUENTES_Y_DIFF, CRITERIOS, COHERENCIA, CI, HALLAZGOS, LIMITACIONES, RECOMENDACION según PGAD. Registro: fecha con zona, identidad, evidencia de envío/recepción, estado, acta y siguiente acción.
