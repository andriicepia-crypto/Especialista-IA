# Sprint 17 · Reto «La defensa» · Equipo 5 Green

- **Proyecto:** *¿Hoja de papa sana o enferma, y cuándo no fiarnos del modelo?* (Brief 2 · Cultivos)
- **Datos:** PlantVillage-Dataset, carpetas de papa (`CC BY-SA 3.0`) · **Semilla:** `42`
- **Equipo 5 Green:** Cristina, Miguel, Fran, Andrii y Anzhela
- **Fechas clave:** 11/12/2026 (ensayo general) · 14/12/2026 (subida del PDF antes de las 8:30 y defensa final)
- **Fuente única de datos y cifras:** Memoria técnica congelada y demostrador del Sprint 16 (`04_evaluacion_final_patatas.ipynb`, `metadatos.json` y `sprint-16/README.md`).

---

## 1. Mensaje único del proyecto
> «Recomendamos usar nuestro demostrador como filtro previo de apoyo para priorizar hojas de patata sospechosas porque ordena el riesgo en más de 7 de cada 10 comparaciones (`AUC = 0,737`) y detecta `254` de `284` hojas enfermas en test (`umbral = 0,31`), con la precaución de derivar siempre a revisión humana los avisos `NO FIABLE` y cualquier foto fuera del cultivo de patata.»

---

## 2. Estructura de entrega en `sprint-17/`
- `sprint-17/README.md`: resumen del sprint, reparto de voces y lista de comprobación.
- `sprint-17/presentacion_defensa.pdf`: presentación final de 12 diapositivas (una idea y un título-conclusión por diapositiva).
- `sprint-17/plantilla_storytelling.md`: audiencia, traducción de términos, pirámide de comunicación, arco narrativo, storyboard, pitch de 3 minutos y revisión con la rúbrica.
- `sprint-17/guion_defensa.md`: guion completo de 10 minutos repartido entre las 5 personas, guion de demostración en vivo + Plan B y 10 preguntas probables con respuesta.
- `sprint-17/autoevaluacion_cristina.md`: autoevaluación y coevaluación de Cristina.
- `sprint-17/autoevaluacion_miguel.md`: autoevaluación y coevaluación de Miguel.
- `sprint-17/autoevaluacion_fran.md`: autoevaluación y coevaluación de Fran.
- `sprint-17/autoevaluacion_andrii.md`: autoevaluación y coevaluación de Andrii.
- `sprint-17/autoevaluacion_anzhela.md`: autoevaluación y coevaluación de Anzhela.

---

## 3. Reparto de voces (hablan las 5 personas)
1. **Miguel (Diapositivas 1, 2, 3 y 12 · ~2 min 30 s):** apertura con mensaje único, problema del agricultor/técnico, pregunta de negocio y cierre.
2. **Andrii (Diapositivas 4 y 5 · ~1 min):** datos de `PlantVillage-Dataset` (`2.152` imágenes, test aislado por hoja de `300` fotos de `75` hojas con solo `16` fotos sanas = `4` hojas) y diferencia entre S15 (`Vecinos_15`, hoja recortada) y S16 (imagen completa).
3. **Fran (Diapositivas 6 y 7 · ~2 min):** resultados del modelo mitigado (`AUC = 0,737`, `F1_macro = 0,561` con umbral `0,31` frente a `0,486` sin mitigar) y variables visuales que explican la alerta.
4. **Anzhela (Diapositiva 8 · ~2 min 30 s):** demostración en vivo de la app Streamlit (hoja sana, hoja enferma y alerta `NO FIABLE` con `contraste = 5`), con el vídeo Plan B de 90 s abierto en otra pestaña.
5. **Cristina (Diapositivas 9, 10 y 11 · ~2 min):** dónde falla el modelo (imagen completa con fondo incluido, pocas hojas sanas en test y pruebas fuera de dominio con tomatera, vid, platanera y mano), 3 riesgos con sus medidas y 3 acciones para empezar «el lunes».

---

## 4. Definition of Done (comprobación antes de defender)
- [x] Presentación de 12 diapositivas exportada a `presentacion_defensa.pdf` y subida antes de las 8:30 del 14/12.
- [x] Mensaje único en una frase en la diapositiva 1 y en la diapositiva 12.
- [x] Pirámide de comunicación, arco narrativo y storyboard completos en `plantilla_storytelling.md`.
- [x] Todas las personas del equipo tienen turno escrito y preparado.
- [x] Demo en Streamlit probada en local (`6 passed` en `pytest`) y vídeo Plan B de 90 s listo en otra pestaña.
- [x] Todas las cifras coinciden exactamente con la memoria congelada del Sprint 16 (`AUC = 0,737`, `F1_macro = 0,561`, `umbral = 0,31`).
- [x] Las 5 hojas individuales `autoevaluacion_<nombre>.md` subidas desde la cuenta de GitHub de cada integrante.