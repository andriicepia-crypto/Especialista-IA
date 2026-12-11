# Guion de defensa (10 minutos) y 10 preguntas probables · Equipo 5 Green

- **Proyecto:** *¿Hoja de papa sana o enferma, y cuándo no fiarnos del modelo?* (Brief 2 · Cultivos)
- **Duración total:** 10 minutos (9 min 30 s de exposición + 30 s de margen)
- **Participantes:** Miguel, Andrii, Fran, Anzhela y Cristina (hablan las 5 personas)

---

## 1. Guion por diapositivas y reparto de voces

### Bloque 1 · Apertura y problema (Miguel · 2 min 00 s)
- **Diapositiva 1 · *Priorizamos hojas de patata enfermas sabiendo cuándo pedir revisión humana* (0:45):**
  > «Buenos días. Somos el Equipo 5 Green. En una parcela de papas, una mancha de tizón que pasa desapercibida hoy puede comprometer toda la cosecha en pocos días; pero tan arriesgado como no tener ayuda es confiar en una herramienta que nunca dice "no estoy segura". Por eso recomendamos usar nuestro demostrador como filtro previo de apoyo: ordena el riesgo en más de 7 de cada 10 comparaciones (`AUC = 0,737`) y detecta `254` de `284` hojas enfermas en test (`umbral = 0,31`), derivando siempre a revisión humana los avisos `NO FIABLE` y cualquier foto fuera del cultivo de patata.»
- **Diapositiva 2 · *Revisar cientos de hojas a ojo es lento y el tizón avanza sin esperar* (0:45):**
  > «Hoy en día, el técnico agrícola inspecciona parcela por parcela a simple vista. Cuando hay cientos de plantas, ese trabajo lleva mucho tiempo, depende de la luz y del cansancio, y no permite priorizar qué hojas revisar antes.»
- **Diapositiva 3 · *Nuestro objetivo: detectar hojas enfermas y marcar cuándo no fiarse* (0:30):**
  > «Nuestra pregunta de negocio es clara: ¿cómo ayudar al técnico a priorizar qué hojas revisar primero y, sobre todo, saber cuándo **no** fiarse del aviso automático?»

### Bloque 2 · Datos y enfoque sin trampas (Andrii · 1 min 00 s)
- **Diapositiva 4 · *Evaluamos el modelo en 300 fotos de 75 hojas, con solo 4 hojas sanas en test* (0:30):**
  > «Partimos de `2.152` imágenes de papa de `PlantVillage-Dataset` (`CC BY-SA 3.0`), donde el `93 %` ya están enfermas y solo el `7 %` son sanas. Para que el examen final fuera honesto y sin fugas, aislamos el test agrupando por hoja completa (`SEMILLA = 42`): `300` fotos de `75` hojas, con `284` fotos enfermas y solo `16` fotos sanas (`4` hojas).»
- **Diapositiva 5 · *Medimos la imagen completa para que funcione con cualquier foto real* (0:30):**
  > «En el Sprint 15 obtuvimos un `F1` de `0,860` con `Vecinos_15` porque medía solo la hoja ya recortada. Pero una foto real del usuario no viene recortada; por eso en el Sprint 16 entrenamos el modelo sobre los 5 indicadores de la imagen completa (`ancho`, `alto`, `brillo`, `contraste` y `verdor`), asumiendo cifras más modestas pero realistas.»

### Bloque 3 · Resultados e interpretación (Fran · 2 min 00 s)
- **Diapositiva 6 · *La mitigación sube el equilibrio F1 macro de 0,486 a 0,561 (AUC = 0,737)* (1:00):**
  > «Con el corte por defecto (`0,50`) sin mitigar, el modelo se quedaba en un `F1_macro` de `0,486`. Al aplicar pesos balanceados y elegir el umbral `0,31` en validación cruzada por hoja, subimos el `F1_macro` en test a `0,561`, con un `AUC` de `0,737` —es decir, ordena bien cuál tiene más riesgo más de 7 de cada 10 veces—.»
- **Diapositiva 7 · *El umbral 0,31 prioriza detectar 254 de 284 hojas enfermas sin cajas negras* (1:00):**
  > «¿Qué supone ese umbral `0,31` en la práctica? Que en el test detecta `254` de las `284` fotos enfermas (`89,4 %`) y acierta `5` de las `16` fotos sanas. Preferimos avisar de más antes que dejar escapar un brote de tizón, usando siempre variables visuales comprensibles como el verdor y el contraste.»

### Bloque 4 · Demostración en vivo + Plan B (Anzhela · 2 min 30 s)
- **Diapositiva 8 · *Demostración en vivo: caso sano, caso enfermo y freno automático NO FIABLE* (2:30):**
  1. **Caso 1 (hoja sana):** subimos una foto de `Potato___healthy` → el sistema muestra diagnóstico **SANA** y estado fiable.
  2. **Caso 2 (hoja enferma):** subimos una foto de `Potato___Early_blight` → supera el umbral `0,31` y muestra **ENFERMA**.
  3. **Caso 3 (freno de seguridad `NO FIABLE`):** introducimos `contraste = 5` (`< 15`) → la app muestra en amarillo (`st.warning`) **NO FIABLE: derivar a revisión humana**.
  *(Si falla el entorno en directo, cambiar inmediatamente a la pestaña con el vídeo Plan B de 90 s).*

### Bloque 5 · Límites, riesgos y plan para el lunes (Cristina · 2 min 00 s)
- **Diapositiva 9 · *El modelo falla si cambia el fondo, falta luz o la foto no es de patata* (0:30):**
  > «Con total honestidad: al tener solo `4` hojas sanas en test, el margen de incertidumbre es ancho (`IC 95 % AUC: 0,646–0,869`). Además, como mide toda la foto con fondo incluido y no sabe decir "esto no es patata", en nuestras pruebas fuera de dominio dio entre `0,71` y `0,99` de "enferma" con tomatera, vid, platanera y hasta una mano.»
- **Diapositiva 10 · *Tres riesgos controlados con reglas automáticas y supervisión humana* (0:30):**
  > «Para controlar estos riesgos, la app bloquea la confianza y marca `NO FIABLE` en tres casos: si el contraste es menor de `15`, si el brillo sale del rango `45–215` o si la probabilidad cae en zona dudosa entre `35 %` y `65 %`.»
- **Diapositiva 11 · *Tres pasos para empezar el lunes sin sustituir al ojo experto* (1:00):**
  > «El lunes recomendamos tres pasos: primero, fotografiar hojas sueltas sobre fondo liso y con buena luz; segundo, usar la app como filtro orientativo para priorizar inspecciones; y tercero, revisar en persona todo aviso `NO FIABLE`.»

### Cierre (Miguel · 0:30)
- **Diapositiva 12 · *Detectar antes, decidir mejor y dudar a tiempo: mensaje único del equipo* (0:30):**
  > «En resumen: funciona como un termómetro de triaje para el cultivo de patata. Ayuda a detectar `254` de `284` hojas enfermas (`AUC = 0,737`), pero deja siempre la última palabra al técnico cuando la foto no es fiable. Muchas gracias; quedamos a vuestra disposición para preguntas.»

---

## 2. Guion de las 10 preguntas más probables del tribunal

| Nº | Pregunta probable | Quién responde | Respuesta con datos de la memoria congelada |
|---|---|---|---|
| 1 | **¿Por qué bajó el `AUC` de `0,837` a `0,737` tras la revisión del Sprint 16?** | **Miguel** | Porque en la primera versión el test estaba repartido por foto en lugar de por hoja (había fuga entre fotos de la misma hoja) y había un desajuste de escala `0–255` frente a `0–1`. Al usar `particion_hojas.csv` (`300` fotos de `75` hojas), `0,737` es la cifra honesta y sin trampas. |
| 2 | **¿Por qué en el Sprint 15 teníais `F1 = 0,860` con `Vecinos_15` y aquí `0,561`?** | **Andrii** | Porque el modelo de S15 (`Vecinos_15`) medía solo la hoja ya recortada sobre fondo negro, mientras que el demostrador de S16 recibe una foto entera sin recortar y extrae las 5 métricas de toda la imagen, incluido el fondo. |
| 3 | **¿Qué significa que haya solo `4` hojas sanas (`16` fotos) en el test?** | **Cristina** | Que el margen estadístico es ancho (`IC 95 %` del AUC sin mitigar entre `0,646` y `0,869`). Por eso presentamos la herramienta como ayuda orientativa y no como diagnóstico definitivo. |
| 4 | **¿Por qué elegisteis el umbral `0,31` en vez de `0,50`?** | **Fran** | Porque en agricultura dejar escapar una hoja con tizón cuesta más que revisar una hoja sana de más. Con `0,31` (elegido en validación cruzada por hoja) detectamos `254` de `284` hojas enfermas y subimos el `F1_macro` de `0,486` a `0,561`. |
| 5 | **¿Qué pasa si subo la foto de una tomatera, una vid o una mano?** | **Cristina** | El modelo no tiene categoría «no es patata» e intenta clasificarla igual: en nuestras pruebas fuera de dominio dio entre `0,71` y `0,99` de «enferma». Por eso avisamos que solo debe usarse con hojas sueltas de patata. |
| 6 | **¿Cuándo exactamente muestra la app el aviso `NO FIABLE`?** | **Anzhela** | Cuando se cumple cualquiera de estas tres reglas: `contraste < 15`, `brillo` fuera del rango `45–215` o probabilidad en zona dudosa entre `35 %` y `65 %`. En esos casos muestra un aviso `st.warning` pidiendo revisión humana. |
| 7 | **¿Qué corregisteis cuando el demostrador daba siempre `0,766`?** | **Anzhela** | El modelo se había entrenado con métricas normalizadas en escala `0–1` y la app enviaba valores en `0–255`. Se corrigió la escala y añadimos pruebas en `pytest` (`6 passed`) que fallan si una hoja sana y una enferma dan la misma salida. |
| 8 | **¿Cómo sabéis que otra persona puede instalar y arrancar la app?** | **Cristina** | Hicimos una prueba en limpio clonando el repositorio en una carpeta nueva con Python 3.13 siguiendo el `sprint-16/README.md`: pasaron las `6` pruebas `pytest` y la app abrió en `localhost:8501`. |
| 9 | **¿Cómo mejoraríais el modelo en una segunda fase?** | **Andrii** | Añadiendo segmentación automática para separar la hoja del fondo antes de medir las variables (como en S15) y recogiendo fotos propias de campo con más ejemplos de hojas sanas. |
| 10 | **¿Qué diferencia hay entre la validación cruzada y el test final en S16?** | **Miguel** | En validación cruzada por hoja el `F1_macro` subió de `0,481` (sin mitigar) a `0,605` (pesos balanceados), `0,639` (umbral `0,31`) y `0,652` (con filtro de fiabilidad); luego evaluamos una sola vez en el test aislado (`0,561`). |