# Arquitectura documental y responsabilidades
Cada área es propietaria de sus datos específicos; Control Maestro conserva referencias, no copias divergentes.
| Área | Responsabilidad |
|---|---|
| 00 | Gobierno, decisiones, coordinación |
| 01_DISENO_VIDEOJUEGO | Visión y reglas de diseño |
| 02_HISTORIA_Y_LORE | Canon y narrativa |
| 03_SUBMARINO_POSEIDON | Protagonista y plataforma ficticia según estructura vigente |
| 04 y 05 | Entidades estatales y actores estratégicos según sus rutas vigentes |
| 06_ORGANIZACIONES_INTERNACIONALES | Organizaciones y relaciones de pertenencia |
| 07_MUNDO_GLOBAL | Variables y relaciones globales |
| 08_PERSONAJES | Personajes y referencias a entidades |
| 09_TECNOLOGIAS | Tecnologías específicas del juego |
| 10_SISTEMAS_JUGABLES | Mecánicas y requisitos |
| 11_INTERFAZ_2D | Presentación e interacción |
| 12_CONTENT_PACK | Empaquetado de contenido específico |
Las rutas src, schemas, config, tests, tools y assets se reservan para su finalidad técnica; no implican autorización de implementación.
Dependencias: diseño y canon condicionan contenido; entidades y mundo alimentan sistemas jugables; estos definen necesidades de interfaz y empaquetado. Las organizaciones referencian recursos nacionales sin duplicarlos. El núcleo genérico vive exclusivamente en CoreRPG; POSEIDÓN consume interfaces verificadas. Toda dependencia transversal se registra mediante contrato o referencia explícita. Los ciclos de dependencia se elevan a Control Maestro.
