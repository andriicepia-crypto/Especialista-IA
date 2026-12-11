# Autoevaluación y coevaluación · «La defensa»

## 1. Autoevaluación (cada persona, unos 5 minutos)

**Nombre:** Miguel

**Repaso rápido** (las mismas preguntas de la «Definition of Done» del README del sprint; contesta Sí / No / A medias):

| Pregunta | Mi respuesta |
|---|---|
| ¿Presentación de ≤ 12 diapositivas en PDF, con título-conclusión y una idea en cada una? | Sí |
| ¿El mensaje único está en una frase, en la diapositiva 1 y en el cierre? | Sí |
| ¿La pirámide y el arco narrativo están completos y **todas** las personas tienen turno? | Sí |
| ¿Demo probada el 11/12 y **plan B** en vídeo disponible? | Sí |
| ¿El ensayo general entra en el tiempo del turno? | Sí |
| ¿Tenemos 10 preguntas probables con respuesta (con datos) y **quién responde**? | Sí |
| ¿Todas las cifras coinciden con la memoria congelada? | Sí |
| ¿La recomendación es accionable y explicamos límites y riesgos? | Sí |

**Puntúate de 1 a 4** en cada criterio de la rúbrica:

| Criterio | Mi puntuación (1–4) | Por qué (una frase) | Qué haría para subir un punto |
|---|---|---|---|
| Corrección técnica | 4 | Audité todas las diapositivas contra `metadatos.json` y `sprint-16/README.md` para asegurar que solo aparezcan las cifras honestas (`AUC = 0,737`, `F1_macro = 0,561`). | Preparar un apéndice extra con el detalle de la validación cruzada por hoja (`0,481` a `0,652`). |
| Reproducibilidad | 4 | Coordiné el reparto de tiempos y voces de las 5 personas en `plantilla_storytelling.md` y `guion_defensa.md`. | Hacer una ronda adicional de ensayo intercambiando bloques entre compañeros. |
| Análisis y comunicación al cliente | 4 | Estructuré la pirámide de comunicación empezando por la conclusión y formulé el mensaje único y la analogía de triaje. | Reducir aún más el texto de las diapositivas 2 y 3 para que sean todavía más visuales. |
| IA responsable | 4 | Incluí el límite principal en el mensaje único de portada y cierre y declaré el uso de IA en la plantilla. | Detallar todavía más por qué la cifra bajó tras corregir la fuga por foto de la primera versión. |

**Rúbrica del proyecto · criterio I, «Defensa»** (15 de los 100 puntos; marca con ✔ el nivel que crees que alcanza **tu equipo**):

| Nivel | Qué se ve | Mi equipo |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

**Por qué (una frase):** El relato empieza por la conclusión, reparte el protagonismo entre las 5 personas, entra en los 10 minutos y respalda cada afirmación con las cifras verificadas del Sprint 16.

- **Lo que más me costó fue** condensar todo el recorrido del proyecto y la explicación honesta del cambio de métricas en un único mensaje y 12 diapositivas, **porque** había mucha información técnica que debía reservarse para el turno de preguntas.
- **He usado IA para** pulir el gancho de apertura, el pitch de 3 minutos y la estructura de pirámide, **y lo que he comprobado a mano es** cada cifra (`AUC = 0,737`, `F1_macro = 0,561`, `umbral = 0,31`, `300` fotos de `75` hojas, `4` hojas sanas) frente a `metadatos.json`.

---

## 2. Coevaluación (durante las defensas, unos 10 minutos)

**Trabajo revisado de (persona o equipo):** Bloque de límites, riesgos y plan de acción (Cristina) · **Revisado por (yo):** Miguel

**¿Está lo que pide el reto?** Marca ✔ (sí), ✘ (no) o — (no procede).

| Entregable (nómbralo) | ¿Está y se entiende? | Comentario breve |
|---|---|---|
| Diapositivas 9, 10 y 11 (`presentacion_defensa.pdf`) | ✔ | Títulos-conclusión directos y separación clara entre fallos, riesgos y 3 acciones. |
| `plantilla_storytelling.md` (Argumento 3 y Momento 6–7) | ✔ | Explica con honestidad los resultados fuera de dominio y el límite de `4` hojas sanas. |
| Respuestas a preguntas de IA responsable (`guion_defensa.md`) | ✔ | Respuestas concretas respaldadas con las 3 reglas de `NO FIABLE` y revisión humana. |

**Puntuación (1–4) de quien revisa:**

| Criterio | Puntuación | Comentario breve |
|---|---|---|
| Corrección técnica | 4 | Todos los umbrales y ejemplos de fallo coinciden con `sprint-16/README.md`. |
| Reproducibilidad | 4 | Las 3 acciones para el lunes son claras y aplicables por cualquier técnico agrícola. |
| Análisis y comunicación al cliente | 4 | Explica por qué el modelo falla sin lenguaje técnico innecesario. |
| IA responsable | 4 | Aporta mucha credibilidad al contar abiertamente lo que el modelo no sabe hacer. |

**Rúbrica del proyecto · criterio I, «Defensa»** (marca con ✔ el nivel de la defensa que has visto):

| Nivel | Qué se ve | Lo que he visto |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

- **Lo que está muy bien:** La claridad con la que conecta los fallos reales del modelo con medidas prácticas de control humano.
- **Lo que yo cambiaría, y por qué:** Asegurar que la transición hacia el cierre final (diapositiva 12) sea rápida para no consumir tiempo extra.