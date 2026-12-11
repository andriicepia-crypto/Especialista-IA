# Autoevaluación y coevaluación · «La defensa»

## 1. Autoevaluación (cada persona, unos 5 minutos)

**Nombre:** Anzhela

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
| Corrección técnica | 4 | Probé la app Streamlit corregida en local con foto sana, foto enferma y `contraste = 5` (`NO FIABLE`), con el vídeo Plan B de 90 s listo. | Tener las tres imágenes de prueba preparadas en acceso rápido en el escritorio antes de empezar. |
| Reproducibilidad | 4 | Documenté los enlaces del vídeo y la tabla de roles en los README y comprobé que pasan las `6` pruebas de `pytest`. | Comprobar el arranque en un segundo ordenador limpio antes del día 14/12. |
| Análisis y comunicación al cliente | 4 | Estructuré la demostración en 3 pasos claros (hoja sana, hoja enferma y freno `NO FIABLE`) explicando qué ve el usuario en pantalla. | Narrar con más calma qué significa superar el umbral `0,31` mientras aparece el resultado. |
| IA responsable | 4 | Mostré en la demo cómo el sistema avisa con `NO FIABLE` ante `contraste = 5` (`< 15`) y expliqué el arreglo de la escala `0–1` si preguntan. | Añadir en diapositivas de reserva una captura del aviso `st.warning` por si falla la conexión. |

**Rúbrica del proyecto · criterio I, «Defensa»** (15 de los 100 puntos; marca con ✔ el nivel que crees que alcanza **tu equipo**):

| Nivel | Qué se ve | Mi equipo |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

**Por qué (una frase):** La demostración funciona en directo con casos reales y tiene respaldo en vídeo de 90 s listo, integrada dentro de una historia honesta contada por todo el equipo.

- **Lo que más me costó fue** alinear todos los documentos y preparar la demo tras los arreglos del 11/12 (escala `0–1`, partición por hoja y aviso `NO FIABLE`), **porque** había que asegurar que ninguna cifra antigua (`0,837` / `0,602` / `0,766`) quedara en los archivos.
- **He usado IA para** redactar las guías de entrega, estructurar el guion de la demo y organizar los archivos del sprint, **y lo que he comprobado a mano es** la ejecución local de `streamlit run app.py`, `pytest -q` (`6 passed`) y la coincidencia de todas las métricas con `sprint-16/README.md`.

---

## 2. Coevaluación (durante las defensas, unos 10 minutos)

**Trabajo revisado de (persona o equipo):** Revisión global de `plantilla_storytelling.md` y `guion_defensa.md` del Equipo 5 Green · **Revisado por (yo):** Anzhela

**¿Está lo que pide el reto?** Marca ✔ (sí), ✘ (no) o — (no procede).

| Entregable (nómbralo) | ¿Está y se entiende? | Comentario breve |
|---|---|---|
| `plantilla_storytelling.md` | ✔ | Todos los apartados rellenos con las cifras reales (`AUC = 0,737`, `F1_macro = 0,561`) y revisión con rúbrica. |
| `guion_defensa.md` | ✔ | Tiempos cuadrados a 10 minutos y 10 preguntas probables con responsable asignado. |
| `presentacion_defensa.pdf` | ✔ | 12 diapositivas limpias con una idea y título-conclusión en cada una. |

**Puntuación (1–4) de quien revisa:**

| Criterio | Puntuación | Comentario breve |
|---|---|---|
| Corrección técnica | 4 | Todas las cifras coinciden con la memoria congelada del Sprint 16 tras la revisión del 11/12. |
| Reproducibilidad | 4 | El guion y el storyboard permiten que cualquier integrante siga y defienda el relato completo. |
| Análisis y comunicación al cliente | 4 | Lenguaje cercano, sin jerga técnica sin traducir y con analogía muy clara. |
| IA responsable | 4 | Se declaran el uso de IA, los límites del modelo y las medidas de supervisión humana. |

**Rúbrica del proyecto · criterio I, «Defensa»** (marca con ✔ el nivel de la defensa que has visto):

| Nivel | Qué se ve | Lo que he visto |
|---|---|---|
| Insuficiente | No presenta todo el equipo o no responde | |
| Suficiente | Discurso correcto, demo con fallos | |
| Bueno | Relato claro, demo estable, respuestas sólidas | |
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ |

- **Lo que está muy bien:** La coordinación entre las 5 personas y la honestidad al explicar el cambio de métricas y el límite de `4` hojas sanas en test.
- **Lo que yo cambiaría, y por qué:** Tener abierto tanto Streamlit (`http://localhost:8501`) como el vídeo Plan B antes de empezar el turno para no perder ni un segundo al compartir pantalla.