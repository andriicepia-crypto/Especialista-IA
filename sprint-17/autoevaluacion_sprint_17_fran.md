# Autoevaluación y coevaluación · «La defensa»

## 1. Autoevaluación (cada persona, unos 5 minutos)

**Nombre:** Fran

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
| Corrección técnica | 4 | Preparé las diapositivas 6 y 7 asegurando que `AUC = 0,737`, `F1_macro = 0,561` y `254/284` aciertos coincidieran con `04_evaluacion_final_patatas.ipynb`. | Añadir en diapositivas de reserva la curva completa de elección del umbral `0,31`. |
| Reproducibilidad | 4 | Grabé con Andrii el vídeo Plan B de 90 s y dejé escritas las respuestas sobre métricas en `guion_defensa.md`. | Practicar la explicación de las diapositivas 4 y 5 por si tengo que cubrir la parte de datos. |
| Análisis y comunicación al cliente | 4 | Traduje el significado de `AUC = 0,737` y `umbral = 0,31` a ejemplos cotidianos («detecta 254 de 284 hojas enfermas»). | Simplificar aún más las etiquetas del gráfico de barras de la diapositiva 6. |
| IA responsable | 3 | Expliqué por qué asumimos falsas alarmas sobre las `16` fotos sanas de test para no dejar escapar brotes de tizón. | Vincular más directamente el margen ancho del `F1_macro` con la necesidad de ampliar la muestra sana. |

**Rúbrica del proyecto · criterio I, «Defensa»** (15 de los 100 puntos; marca con ✔ el nivel que crees que alcanza **tu equipo**):

| Nivel | Qué se ve | Mi equipo |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

**Por qué (una frase):** Presentamos resultados honestos respaldados por datos congelados, traducidos a un lenguaje que entiende cualquier responsable agrícola.

- **Lo que más me costó fue** explicar sin fórmulas por qué bajamos el umbral a `0,31` y cómo sube el `F1_macro` de `0,486` a `0,561`, **porque** con solo `16` fotos sanas en test es fácil confundir al público si se habla de matrices técnicas.
- **He usado IA para** simplificar la explicación de los resultados y ensayar preguntas difíciles sobre las métricas, **y lo que he comprobado a mano es** que todos los valores (`0,737`, `0,561`, `0,486`, `254/284` y `5/16`) salen exactamente de la evaluación final del Sprint 16.

---

## 2. Coevaluación (durante las defensas, unos 10 minutos)

**Trabajo revisado de (persona o equipo):** Bloque de datos y metodología (Andrii) · **Revisado por (yo):** Fran

**¿Está lo que pide el reto?** Marca ✔ (sí), ✘ (no) o — (no procede).

| Entregable (nómbralo) | ¿Está y se entiende? | Comentario breve |
|---|---|---|
| Diapositivas 4 y 5 (`presentacion_defensa.pdf`) | ✔ | Muestra con claridad las `300` fotos de `75` hojas en test y la diferencia frente a `Vecinos_15` de S15. |
| `plantilla_storytelling.md` (Argumento 2) | ✔ | Resume bien por qué aislar el test por hoja evita fugas de datos. |
| Respuestas sobre datos y comparación S15/S16 (`guion_defensa.md`) | ✔ | Explica de forma sencilla por qué se mide la imagen completa en el demostrador. |

**Puntuación (1–4) de quien revisa:**

| Criterio | Puntuación | Comentario breve |
|---|---|---|
| Corrección técnica | 4 | Cifras exactas (`300` fotos, `75` hojas, `4` hojas sanas, `Vecinos_15` `0,860`) verificadas. |
| Reproducibilidad | 4 | La tabla comparativa de la diapositiva 5 permite entender el cambio entre S15 y S16 sin ver código. |
| Análisis y comunicación al cliente | 4 | Explica el concepto de «partición por hoja» como un examen limpio sin trampas. |
| IA responsable | 4 | Señala desde el principio que haber solo `4` hojas sanas en test da un margen ancho. |

**Rúbrica del proyecto · criterio I, «Defensa»** (marca con ✔ el nivel de la defensa que has visto):

| Nivel | Qué se ve | Lo que he visto |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

- **Lo que está muy bien:** La claridad de la comparativa entre S15 (hoja recortada) y S16 (foto completa) en solo 30 segundos.
- **Lo que yo cambiaría, y por qué:** Enfatizar con una pausa breve el dato de las `4` hojas sanas en test para que el tribunal valore la transparencia del análisis.