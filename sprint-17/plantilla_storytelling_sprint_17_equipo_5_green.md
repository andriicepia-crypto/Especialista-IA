# Plantilla de storytelling · Salud de Cultivos (Papas) · Equipo 5 Green

## 1. Audiencia
| Pregunta | Respuesta |
|---|---|
| ¿Quién escucha? (cliente, directivos, tribunal, compañeros) | El cliente (responsable técnico de sanidad vegetal y cooperativa agrícola), el tribunal docente y los compañeros de curso, que evalúan utilidad, claridad y honestidad sin necesitar jerga técnica. |
| ¿Qué saben ya del tema? ¿Qué **no** saben? | Saben detectar tizón temprano y tardío en campo y conocen el coste de tratar tarde o malgastar fitosanitarios; **no** conocen métricas como `AUC` o `F1_macro`, particiones por hoja ni calibración de umbrales. |
| ¿Qué decisión tienen que tomar o qué quieren entender? | Cómo usar el demostrador como filtro orientativo de inspección, qué significa el umbral `0,31` y en qué situaciones exactas **no** deben fiarse del aviso automático. |
| ¿Qué les preocupa? (coste, riesgo, tiempo, confianza) | Dejar escapar hojas enfermas por revisar tarde, dar falsas alarmas sobre hojas sanas o confiar a ciegas en fotos borrosas, mal iluminadas o de otras plantas. |
| ¿Qué palabras técnicas hay que **traducir**? | `AUC`, `F1_macro`, `Umbral 0,31`, `Partición por hoja` y `Fuera de dominio / Abstención`. |

**Tabla de traducción (rellenad al menos 4):**
| Término técnico | Frase que entiende la audiencia |
|---|---|
| AUC 0,737 | «Si comparamos una hoja enferma y una sana al azar, el sistema acierta cuál tiene más riesgo más de 7 de cada 10 veces.» |
| F1_macro 0,561 | «Es el equilibrio entre detectar casi todas las hojas enfermas (`254` de `284`) y acertar con las pocas hojas sanas disponibles (`5` de `16`).» |
| Umbral 0,31 | «Bajamos el listón de alerta del `50 %` al `31 %` para no dejar escapar hojas enfermas, aunque eso genere más avisos preventivos.» |
| Partición por hoja | «Guardamos todas las fotos de una misma hoja juntas para que el examen final (`300` fotos de `75` hojas) sea limpio y sin trampas.» |
| Fuera de dominio | «Cualquier foto que no sea una hoja suelta de patata con fondo liso (por ejemplo, tomatera, vid o una mano), donde el sistema contesta igual pero sin validez.» |

---

## 2. Mensaje único

**Nuestro mensaje único:**
> «Recomendamos usar nuestro demostrador como filtro previo de apoyo para priorizar hojas de patata sospechosas porque ordena el riesgo en más de 7 de cada 10 comparaciones (`AUC = 0,737`) y detecta `254` de `284` hojas enfermas en test (`umbral = 0,31`), con la precaución de derivar siempre a revisión humana los avisos `NO FIABLE` y cualquier foto fuera del cultivo de patata.»

**Test del ascensor (20 segundos):** Probado en voz alta con personas ajenas al código; repiten la idea principal («ayuda a priorizar hojas de patata enfermas, pero siempre pide revisión humana si la foto sale mal o es de otra planta»). ☑ sí ☐ no

---

## 3. Pirámide de la comunicación (de arriba abajo)

| Nivel | Contenido | Evidencia (figura / tabla de la memoria) |
|---|---|---|
| **Conclusión** | Implantar el demostrador como herramienta orientativa de triaje previo en finca, combinando sensibilidad alta frente al tizón (`umbral = 0,31`) con bloqueo visual `NO FIABLE` cuando la imagen no cumple calidad mínima. | Memoria congelada S16 (`04_evaluacion_final_patatas.ipynb`, `metadatos.json`, `sprint-16/README.md`). |
| **Argumento 1** (por qué importa: problema y valor) | En el cultivo de patata, el tizón temprano y tardío avanzan rápido y revisar hoja a hoja a ojo es lento; priorizar los casos de mayor riesgo permite inspeccionar antes las plantas sospechosas. | Inventario `PlantVillage-Dataset` (`2.152` imágenes de papa, `CC BY-SA 3.0`; `93 %` enfermas y `7 %` sanas). |
| **Argumento 2** (cómo lo sabemos: método y resultados) | Evaluamos el modelo sobre un test aislado por hoja (`300` fotos de `75` hojas, `SEMILLA = 42`) y mitigamos el desbalanceo con pesos y umbral `0,31`, subiendo el `F1_macro` de `0,486` a `0,561` (`AUC = 0,737`). | Tabla de resultados S16 y validación cruzada por hoja (`0,481` → `0,605` → `0,639` → `0,652` con filtro). |
| **Argumento 3** (qué límites y riesgos hay, y qué proponemos) | Al medir la foto entera (fondo incluido) y contar con solo `4` hojas sanas (`16` fotos) en el test, el margen es ancho (`IC 95 % AUC: 0,646–0,869`) y falla fuera de dominio; por eso la app marca `NO FIABLE` y exige supervisión humana. | Pruebas fuera de dominio (`0,71–0,99` en tomatera, vid, platanera y mano) y `6` tests `pytest`. |

---

## 4. Arco narrativo

| Momento | Pregunta que responde | Nuestro contenido | Tiempo |
|---|---|---|---|
| **1. Situación** | ¿Cuál es el mundo actual del cliente? | En el cultivo de patata, detectar pronto enfermedades como el tizón temprano y tardío es clave para proteger la cosecha. Hoy esa revisión se hace hoja a hoja a simple vista. | 1 min |
| **2. Complicación** | ¿Qué problema o coste aparece? ¿Por qué duele? | Cuando hay cientos de plantas, inspeccionar manualmente lleva tiempo, depende de la luz y el cansancio, y los brotes iniciales pueden pasar desapercibidos. | 0,5 min |
| **3. Pregunta** | ¿Qué necesitamos saber para decidir? | ¿Cómo podemos ayudar al técnico a priorizar qué hojas de patata revisar primero y, sobre todo, avisarle cuándo **no** fiarse del modelo? | 0,5 min |
| **4. Resolución** | ¿Qué hicimos y qué encontramos? | Probamos el modelo en `300` fotos de `75` hojas nunca vistas; con umbral `0,31` detecta `254` de `284` hojas enfermas (`AUC = 0,737`, `F1_macro = 0,561` frente a `0,486` sin mitigar). | 3 min |
| **5. Demostración** | ¿Cómo se usa? (el momento «ajá») | Mostramos la app web en Streamlit: subimos una foto sana («SANA»), una foto enferma («ENFERMA») y probamos `contraste = 5` para ver saltar el aviso `NO FIABLE: derivar a revisión humana`. | 2,5 min |
| **6. Límites y riesgos** | ¿De qué **no** fiarse? ¿Qué hicimos para mitigarlo? | El modelo mide la imagen completa (con fondo), solo tuvo `4` hojas sanas en test y responde igual ante otras plantas (`0,71–0,99`). Mitigamos esto con reglas de calidad (`contraste < 15`, brillo `45–215`, duda `35 %–65 %`). | 1 min |
| **7. Llamada a la acción** | ¿Qué proponemos al cliente que haga **el lunes**? | Usarlo como filtro previo en 3 pasos: fotografiar hojas sueltas sobre fondo liso y buena luz, revisar primero las alertas «ENFERMA» y derivar al técnico todo aviso `NO FIABLE`. | 1,5 min |

**Gancho de apertura:** «En una parcela de papas, una mancha de tizón que hoy pasa desapercibida puede comprometer toda la cosecha en pocos días; pero tan arriesgado como no tener ayuda es confiar en una herramienta que nunca dice "no estoy segura".»  
**Frase de cierre:** «Nuestro demostrador funciona como un filtro previo de triaje: ayuda a detectar `254` de `284` hojas enfermas (`AUC = 0,737`), pero deja siempre la decisión final al técnico cuando la foto pierde calidad o sale del cultivo de patata.»

---

## 5. Storyboard (máximo 12 diapositivas)

| Nº | Título-conclusión | Elemento visual | Persona que habla | Tiempo |
|---|---|---|---|---|
| 1 | Priorizamos hojas de patata enfermas sabiendo cuándo pedir revisión humana | Portada limpia con el mensaje único y el Equipo 5 Green | **Miguel** | 0:45 |
| 2 | Revisar cientos de hojas a ojo es lento y el tizón avanza sin esperar | Esquema visual del problema en parcela y coste de detectar tarde | **Miguel** | 0:45 |
| 3 | Nuestro objetivo: detectar hojas enfermas y marcar cuándo no fiarse | Pregunta de negocio y tabla de decisión operativa del técnico | **Miguel** | 0:30 |
| 4 | Evaluamos el modelo en 300 fotos de 75 hojas, con solo 4 hojas sanas en test | Gráfico del reparto del test aislado por hoja (`284` enfermas / `16` sanas) | **Andrii** | 0:30 |
| 5 | Medimos la imagen completa para que funcione con cualquier foto real | Comparativa clara entre S15 (`Vecinos_15` recortada) y S16 (foto completa) | **Andrii** | 0:30 |
| 6 | La mitigación sube el equilibrio F1 macro de 0,486 a 0,561 (AUC = 0,737) | Gráfico de barras comparando sin mitigar (`0,486`) vs. umbral `0,31` (`0,561`) | **Fran** | 1:00 |
| 7 | El umbral 0,31 prioriza detectar 254 de 284 hojas enfermas sin cajas negras | Desglose de aciertos en test (`254/284` enfermas, `5/16` sanas) y 5 métricas | **Fran** | 1:00 |
| 8 | Demostración en vivo: caso sano, caso enfermo y freno automático NO FIABLE | Pantalla real de Streamlit + pestaña lista con vídeo Plan B (90 s) | **Anzhela** | 2:30 |
| 9 | El modelo falla si cambia el fondo, falta luz o la foto no es de patata | Resultados reales fuera de dominio (`0,71–0,99` en tomatera, vid, platanera y mano) | **Cristina** | 0:30 |
| 10 | Tres riesgos controlados con reglas automáticas y supervisión humana | Tabla de 3 riesgos y 3 filtros (`contraste < 15`, brillo `45–215`, duda `35–65 %`) | **Cristina** | 0:30 |
| 11 | Tres pasos para empezar el lunes sin sustituir al ojo experto | Hoja de ruta en 3 acciones priorizadas para el técnico agrícola | **Cristina** | 1:00 |
| 12 | Detectar antes, decidir mejor y dudar a tiempo: mensaje único del equipo | Frase repetida y contacto del Equipo 5 Green | **Miguel** | 0:30 |

---

## 6. El pitch de 3 minutos

| Segundos | Contenido | Nuestra frase |
|---|---|---|
| 0-20 | **Gancho**: dato o escena | «En el cultivo de patata, detectar tarde el tizón puede arruinar una cosecha en pocos días, pero revisar miles de hojas a ojo agota al equipo.» |
| 20-50 | **Problema** y quién lo sufre | «Hoy el técnico agrícola inspecciona parcela por parcela a simple vista, sin una herramienta que ordene qué hojas mirar primero ni que avise cuando una foto no sirve.» |
| 50-100 | **Solución**: qué hicimos, en lenguaje llano | «Hemos construido una aplicación web sencilla que analiza 5 indicadores visuales de la imagen —tamaño, brillo, contraste y verdor— y estima si la hoja parece sana o enferma.» |
| 100-150 | **Resultado**: la cifra que importa frente a lo que hay hoy | «En un examen aislado con `300` fotos de `75` hojas nunca vistas, nuestro modelo mitigado alcanza un `AUC` de `0,737`, sube el `F1_macro` de `0,486` a `0,561` y detecta `254` de `284` hojas enfermas.» |
| 150-170 | **Límite** honesto | «Con total transparencia: solo tuvimos `4` hojas sanas en test, el modelo mira toda la imagen con fondo incluido y responde igual si le enseñas otra planta; por eso marca `NO FIABLE` ante bajo contraste o duda.» |
| 170-180 | **Petición**: qué necesitamos que decida | «Proponemos usarlo desde el lunes como filtro orientativo sobre hojas sueltas en fondo liso, dejando siempre al técnico los avisos `NO FIABLE`.» |

---

## 7. Técnicas para que se recuerde
- **Una cifra grande por diapositiva:** `254 de 284` hojas enfermas detectadas en test (`umbral = 0,31`) y `AUC = 0,737`.
- **Comparación siempre:** frente al modelo sin mitigar (`F1_macro = 0,486` → `0,561`) y frente al candidato de S15 (`Vecinos_15` sobre hoja recortada).
- **Analogía cotidiana:** «Es como un termómetro de triaje: te ayuda a decidir a quién atender primero, pero no sustituye al médico y te avisa si la medición no es fiable.»
- **Regla de tres:** 3 filtros de calidad (`contraste < 15`, brillo `45–215`, duda `35 %–65 %`), 3 riesgos y 3 acciones para el lunes.
- **Honestidad:** contar abiertamente el límite de las `4` hojas sanas en test (`IC 95 %: 0,646–0,869`) y las pruebas fuera de dominio (`0,71–0,99` en tomatera, vid, platanera y mano).

---

## 8. Comprobación final
- [x] ¿Se entiende el mensaje único en 20 segundos?
- [x] ¿Cada título de diapositiva se entiende sin oír al orador?
- [x] ¿Las cifras coinciden con la memoria congelada del Sprint 16?
- [x] ¿Hablan **todas** las personas y el reparto está equilibrado?
- [x] ¿Está la demo probada y el plan B abierto?
- [x] ¿Hay una recomendación accionable y una frase sobre los límites?
- [x] ¿Cabe en el tiempo del turno con margen de 30 segundos?

---

## Revisión con la rúbrica

**Revisado por:** Miguel · **Fecha:** 11/12/2026

**Uso de IA en la preparación de la defensa:** Se utilizó un asistente de IA para estructurar la plantilla de storytelling, traducir términos técnicos (`AUC`, `F1_macro`, `umbral 0,31`, `fuera de dominio`) a lenguaje de cliente y redactar las 10 preguntas probables. Todas las cifras (`AUC = 0,737`, `F1_macro = 0,561`, `umbral = 0,31`, `300` fotos de `75` hojas, `4` hojas sanas en test, `254/284` enfermas y `5/16` sanas) se comprobaron manualmente contra `sprint-16/README.md` y `metadatos.json`.

| Criterio | Nivel (1–4) | Prueba: una frase de lo que has comprobado |
|---|---|---|
| Corrección técnica | 4 | Presentación de 12 diapositivas en PDF con todas las cifras verificadas frente a `metadatos.json` y `sprint-16/README.md`, demo probada y vídeo Plan B de 90 s listo. |
| Reproducibilidad | 4 | Storyboard con reparto escrito de las 5 personas, comandos probados en carpeta limpia por Cristina y guion subido con las 10 preguntas y responsables. |
| Análisis y comunicación al cliente | 4 | Conclusión primero con mensaje único en portada y cierre, títulos-conclusión de una idea, 5 términos traducidos y analogía de triaje clara. |
| IA responsable | 4 | Se explican con honestidad el margen ancho por haber solo `4` hojas sanas en test, las pruebas fuera de dominio (`0,71–0,99`), las reglas `NO FIABLE` y el uso declarado de IA. |

**Lo primero que mejoraríamos:** Incorporar segmentación automática del fondo en una segunda versión para acercar el rendimiento en foto real al del candidato de S15 (`Vecinos_15`, `F1 = 0,860`).