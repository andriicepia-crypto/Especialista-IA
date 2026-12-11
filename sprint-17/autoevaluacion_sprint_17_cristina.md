# Autoevaluación y coevaluación · «La defensa»

## 1. Autoevaluación (cada persona, unos 5 minutos)

**Nombre:** Cristina

**Repaso rápido** (las mismas preguntas de la «Definition of Done» del README del sprint; contesta Sí / No / A medias):

| Pregunta | Mi respuesta | 
| ----- | ----- | 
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
| ----- | ----- | ----- | ----- | 
| Corrección técnica | 4 | Verifiqué que las cifras de las diapositivas 9, 10 y 11 (`4` hojas sanas en test, `IC 95 %: 0,646–0,869`, reglas `NO FIABLE`) coinciden con `sprint-16/README.md`. | Añadir en diapositivas de reserva la tabla completa de pruebas fuera de dominio. | 
| Reproducibilidad | 4 | Tras comprobar en limpio el arranque del README de S16, dejé escritas mis partes del storyboard y del guion de 10 preguntas. | Practicar el cambio de turno con Anzhela para poder cubrir su bloque si hiciera falta. | 
| Análisis y comunicación al cliente | 4 | Traduje las limitaciones técnicas (imagen completa con fondo, `4` hojas sanas y fuera de dominio) a 3 pasos claros para el lunes. | Hacer una pausa breve de 2 segundos tras citar los resultados fuera de dominio (`0,71–0,99`). | 
| IA responsable | 4 | Expliqué abiertamente los fallos reales con tomatera, vid, platanera y mano y los 3 filtros automáticos de `NO FIABLE`. | Recopilar fotos propias de cultivo con licencia abierta para reducir el sesgo en futuras versiones. | 

**Rúbrica del proyecto · criterio I, «Defensa»** (15 de los 100 puntos; marca con ✔ el nivel que crees que alcanza **tu equipo**):

| Nivel | Qué se ve | Mi equipo | 
| ----- | ----- | ----- | 
| Insuficiente | No presenta todo el equipo o no responde |  | 
| Suficiente | Discurso correcto, demo con fallos |  | 
| Bueno | Relato claro, demo estable, respuestas sólidas |  | 
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ | 

**Por qué (una frase):** Hablamos las 5 personas con un mensaje único claro, demo probada con Plan B de 90 s y transparencia total sobre las cifras reales (`AUC = 0,737`, `F1_macro = 0,561`) y los límites del modelo.

* **Lo que más me costó fue** explicar sin tecnicismos por qué el modelo da entre `0,71` y `0,99` de «enferma» con otras plantas o una mano, **porque** el público espera que la herramienta reconozca si la imagen es una patata antes de clasificarla.

* **He usado IA para** resumir los riesgos y redactar las 3 acciones para el lunes en lenguaje sencillo, **y lo que he comprobado a mano es** que todas las cifras y umbrales (`contraste < 15`, brillo `45–215`, duda `35 %–65 %`) coinciden con `sprint-16/README.md` y `metadatos.json`.

## 2. Coevaluación (durante las defensas, unos 10 minutos)

**Trabajo revisado de (persona o equipo):** Bloque técnico y demo del Equipo 5 Green (Fran y Anzhela) · **Revisado por (yo):** Cristina

**¿Está lo que pide el reto?** Marca ✔ (sí), ✘ (no) o — (no procede).

| Entregable (nómbralo) | ¿Está y se entiende? | Comentario breve | 
| ----- | ----- | ----- | 
| `presentacion_defensa.pdf` (diapositivas 6–8) | ✔ | Títulos-conclusión claros con `AUC = 0,737`, `F1_macro = 0,561` y casos de demo. | 
| `plantilla_storytelling.md` | ✔ | Traducción clara de `AUC`, `F1_macro` y `umbral 0,31` para audiencia no técnica. | 
| Demo Streamlit + vídeo Plan B (90 s) | ✔ | Muestra hoja sana, hoja enferma y el aviso amarillo `NO FIABLE` con `contraste = 5`. | 

**Puntuación (1–4) de quien revisa:**

| Criterio | Puntuación | Comentario breve | 
| ----- | ----- | ----- | 
| Corrección técnica | 4 | Las métricas mostradas coinciden exactamente con `metadatos.json` tras corregir la partición por hoja. | 
| Reproducibilidad | 4 | Cualquier miembro puede arrancar `streamlit run app.py` siguiendo los pasos del README. | 
| Análisis y comunicación al cliente | 4 | Explica con sencillez por qué elegimos el umbral `0,31` para detectar `254` de `284` hojas enfermas. | 
| IA responsable | 4 | En la demo se enseña explícitamente cuándo el sistema pide revisión humana. | 

**Rúbrica del proyecto · criterio I, «Defensa»** (marca con ✔ el nivel de la defensa que has visto):

| Nivel | Qué se ve | Lo que he visto | 
| ----- | ----- | ----- | 
| Insuficiente | No presenta todo el equipo o no responde |  | 
| Suficiente | Discurso correcto, demo con fallos |  | 
| Bueno | Relato claro, demo estable, respuestas sólidas |  | 
| Excelente | Además relato memorable para público no técnico, gestiona el tiempo y responde con datos | ✔ | 

* **Lo que está muy bien:** La fluidez al pasar de explicar el umbral `0,31` a enseñar en vivo cómo salta el aviso `NO FIABLE` con `contraste = 5`.

* **Lo que yo cambiaría, y por qué:** Controlar con cronómetro que la demostración en directo no supere los 2 minutos y medio para dejar margen cómodo al cierre.