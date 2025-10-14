# Etapa 1. Construcción de modelos de analítica de textos

## Objetivo
- Aplicar la metodología de analítica de textos para la construcción de soluciones de analítica alineadas con los objetivos de organizaciones en un contexto de aplicación.

## Descripción de la etapa 1
En esta etapa se asume el rol de científico de datos. El científico de datos tiene la responsabilidad de seguir un proceso replicable y de calidad para:
1. Entender los datos.
2. Prepararlos.
3. Construir el modelo analítico.
4. Evaluarlo tanto a nivel cuantitativo como cualitativo.

Cada grupo debe trabajar con opiniones que representan la voz de los habitantes locales para identificar problemáticas de su entorno en términos de los **ODS 1, 3 y 4**, relacionados con:
- Fin de la pobreza (ODS 1)
- Salud y bienestar (ODS 3)
- Educación de calidad (ODS 4)

Se requiere construir un modelo analítico que permita:
- Relacionar de forma automática nuevas opiniones con los ODS correspondientes.
- Analizar las palabras que llevan a relacionar una opinión con un ODS.

---

## Sección 1. Documentación del proceso de aprendizaje automático

### Canvas de Aprendizaje Automático (OWNML adaptado)

| Elemento | Descripción |
|----------|-------------|
| **Tipo de aprendizaje** | Supervisado |
| **Qué se predice** | Se predice a qué ODS pertenece cada opinión/texto: <br>- 1 → Fin de la pobreza <br>- 3 → Salud y bienestar <br>- 4 → Educación de calidad |
| **Posibles resultados** | Etiquetado automático de nuevas opiniones según el ODS correspondiente |
| **Cuándo se observan los resultados** | Inmediatamente después de ejecutar el modelo sobre nuevos datos (tiempo real o por lotes) |
| **Decisiones** | Los resultados permiten priorizar acciones en programas sociales y educativos según las problemáticas detectadas: <br>- ODS 3 → enfocar recursos en salud mental y accesibilidad a servicios médicos <br>- ODS 4 → planificar mejoras en educación y formación docente |
| **Propuesta de valor** | - **Beneficiario final:** Instituciones públicas locales, ONGs o entidades educativas <br>- **Problemas abordados:** Falta de información clara sobre necesidades locales relacionadas con pobreza, salud y educación <br>- **Riesgos:** Etiquetado incorrecto puede generar decisiones erróneas; sesgo si el dataset no representa la diversidad de la población |
| **Recolección de datos** | Conjunto inicial obtenido de un archivo Excel con opiniones de ciudadanos y etiquetas ODS asignadas manualmente <br>**Actualización:** Incorporar nuevas opiniones periódicamente y reentrenar el modelo mensualmente |
| **Fuentes de datos** | Archivo Excel (`textos` y `labels`)|
| **Simulación de impacto** | - **Costos de decisiones incorrectas:** Recursos mal asignados <br>- **Beneficios:** Mejor focalización de recursos y políticas más efectivas <br>- **Criterios de éxito:** F1-score ≥ 0.8 <br>- **Restricciones de equidad:** Representar opiniones de todos los sectores de la población |
| **Aprendizaje / Uso del modelo** | Por lotes inicialmente; frecuencia semanal o mensual |
| **Construcción de modelos** | 3 modelos diferentes (cada estudiante responsable de uno): <br>1. SVM (Support Vector Machine) <br>2. Random Forest / Árbol de decisión <br>3. KNN (K-Nearest Neighbors) <br>**Actualización:** Cada 1–2 meses o cuando se incorpore nuevo dataset significativo <br>**Tiempo disponible:** 2–3 semanas incluyendo ingeniería de características y evaluación |
| **Ingeniería de características** | - Texto completo de la opinión (`textos`) → vectorización TF-IDF o CountVectorizer <br>- Lematización y eliminación de stopwords <br>- Tokenización, normalización a minúsculas <br>- Identificación de palabras clave relevantes para cada ODS |
| **Monitoreo** | No se diligencia en esta etapa |

## Sección 2. Entendimiento y preparación de los datos 

En esta sección realizamos el **perfilamiento y análisis de la calidad de los datos**, además de aplicar las transformaciones necesarias para preparar el dataset.  

### Objetivos
- Explorar y comprender la calidad del dataset.
- Detectar valores faltantes, duplicados o inconsistencias.
- Analizar la distribución de etiquetas (ODS 1, 3, 4).
- Preparar las transformaciones de texto necesarias (limpieza, tokenización, vectorización).

### Principales actividades realizadas
1. **Carga del dataset** desde un archivo Excel (`textos`, `labels`).
2. **Exploración inicial**:
   - Número de filas y columnas.
   - Tipos de datos.
   - Valores faltantes o duplicados.
3. **Análisis de distribución de etiquetas (ODS)** para identificar posibles desbalances.
4. **Tratamiento de datos**:
   - Normalización de textos (minúsculas, eliminación de puntuación, stopwords).
   - Tokenización.
   - Representación vectorial (TF-IDF, embeddings, según el algoritmo).
   
📌 **El siguiente link lleva al código que presenta todo el entendimiento de los datos**:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15sWmi7daojtKRy9yREYK3mavuvxzBt6d?usp=sharing)

## Sección 3. Modelado y Evaluación

En esta etapa se construyen y evalúan **tres modelos de aprendizaje automático** aplicados al problema de clasificación de opiniones según los Objetivos de Desarrollo Sostenible (ODS 1, 3 y 4).  
El propósito es comparar el rendimiento de diferentes algoritmos y seleccionar el más adecuado con base en métricas cuantitativas y cualitativas.

### Algoritmos seleccionados

#### 🔹 Support Vector Machine (SVM)
- **Descripción:**  
  Es un algoritmo de clasificación supervisada que busca encontrar un hiperplano óptimo que separe las clases con el mayor margen posible.  
- **Razón de uso:**  
  SVM es muy efectivo en problemas de **alta dimensionalidad** como los textos vectorizados con TF-IDF, ya que maneja bien espacios grandes de características y suele ofrecer alta precisión.  
- **Transformaciones utilizadas:**  
  - Textos vectorizados con **TF-IDF** (unigramas + bigramas).  
  - No requiere normalización adicional.  

---

#### 🔹 Random Forest
- **Descripción:**  
  Es un método de **ensamble** que combina múltiples árboles de decisión entrenados con subconjuntos de datos y características. La predicción final se obtiene por votación.  
- **Razón de uso:**  
  Random Forest es robusto frente al sobreajuste y permite interpretar la importancia de las características.  
- **Transformaciones utilizadas:**  
  - Textos vectorizados con **TF-IDF**.  
  - No requiere normalización.  

---

#### 🔹 K-Nearest Neighbors (KNN)
- **Descripción:**  
  Algoritmo de clasificación basado en la similitud: un texto se clasifica según las etiquetas de sus **K vecinos más cercanos** en el espacio vectorial.  
- **Razón de uso:**  
  Permite capturar relaciones de proximidad semántica entre textos, útil en clasificación de opiniones.  
- **Transformaciones utilizadas:**  
  - Textos vectorizados con **TF-IDF**.  
  - **Normalización (MinMaxScaler o StandardScaler)** aplicada tras la vectorización.  
  - Opcionalmente reducción de dimensionalidad (SVD).  


### Asignación de responsables

Cada estudiante del grupo se responsabilizó de un modelo analítico:  

- **SVM:** *Tomás Velasquez*  
- **Random Forest:** *Dilan Escobar*  
- **KNN:** *Daniel Espitia*  

---

### Código y experimentación

El código completo con la construcción de los modelos, entrenamiento y evaluación puede consultarse en el siguiente enlace:  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15sWmi7daojtKRy9yREYK3mavuvxzBt6d?usp=sharing)

---

## Sección 4. Resultados 

### Descripción de los resultados obtenidos
Se evaluaron tres algoritmos de clasificación de texto para asignar automáticamente opiniones a tres Objetivos de Desarrollo Sostenible (ODS): **ODS 1 (Fin de la pobreza)**, **ODS 3 (Salud y bienestar)** y **ODS 4 (Educación de calidad)**.  

Los principales hallazgos de las métricas son:

- **Random Forest**
  - Accuracy en prueba: **94.2%**
  - Precisión y recall altos en ODS 1 y ODS 3 (>0.91).
  - El mayor reto estuvo en ODS 4 (recall 0.86), donde algunos textos fueron confundidos con ODS 3.
  - Fortalezas: robustez y manejo de alta dimensionalidad.

- **SVM (Support Vector Machine)**
  - Accuracy en validación: **98.3%**
  - Accuracy en prueba: **96.7%**
  - Presenta el mejor desempeño general entre los tres modelos, con precisión y recall balanceados en las tres clases.
  - Errores mínimos en la clasificación, con una excelente capacidad de generalización.
  - Fortalezas: modelo lineal muy eficaz con textos vectorizados.

- **KNN (K-Nearest Neighbors con similitud coseno)**
  - Accuracy en validación: **95.9%**
  - Accuracy en prueba: **96.3%**
  - ODS 1 obtuvo recall casi perfecto (0.98), mostrando gran capacidad para identificar esta clase.
  - El ODS 4 tuvo recall algo menor (0.95), con algunos textos confundidos con ODS 3.
  - Fortalezas: simplicidad y buena capacidad de detección en clases balanceadas.

En general, **los tres modelos superaron el 94% de accuracy en prueba**, lo que confirma la viabilidad de aplicar técnicas de aprendizaje automático en la clasificación de opiniones según ODS.

###  Análisis de las palabras identificadas y su relación con los ODS

A partir de los modelos analíticos aplicados (Random Forest y otros clasificadores), se identificaron las palabras con mayor relevancia en la clasificación de los textos. Entre ellas destacan:

- **ODS relacionados con Pobreza (ODS 1):** términos como *pobrez*, *pobr*, *ingres*, *hogar* y *tas pobrez* aparecen como los más relevantes. Esto refleja que existe una fuerte preocupación en la población sobre las condiciones económicas, la desigualdad de ingresos y las limitaciones que la pobreza genera en otros ámbitos (educación, salud, bienestar general).

- **ODS relacionados con Salud (ODS 3):** palabras como *salud*, *medic*, *atencion*, *pacient*, *enfermedad*, *sanitari* y *atencion primari* evidencian que las opiniones recogen problemas de acceso a la atención médica, falta de recursos hospitalarios y dificultades en el sistema sanitario. Esto apunta a la necesidad de fortalecer políticas de atención primaria y garantizar cobertura médica equitativa.

- **ODS relacionados con Educación (ODS 4):** aparecen términos como *educ*, *escuel*, *estudi*, *aprendizaj*, *docent*, *alumn*, *enseñ* y *escol*. Esto sugiere que la población percibe falencias en la calidad educativa, la infraestructura escolar y la formación docente, aspectos centrales para garantizar una educación inclusiva y de calidad.

### Implicaciones estratégicas para la organización

1. **Priorización de iniciativas:** Los resultados permiten identificar los temas más sensibles para la población (pobreza, salud y educación), alineados directamente con los ODS 1, 3 y 4. La organización puede enfocar sus recursos en intervenciones que tengan mayor impacto social.

2. **Diseño de programas integrales:** Las palabras reflejan la interconexión entre pobreza, educación y salud. Por ejemplo, la pobreza limita el acceso a educación y servicios sanitarios, lo que perpetúa un ciclo de desigualdad. Estrategias integrales podrían incluir programas de becas, campañas de salud preventiva en comunidades vulnerables y apoyo económico a familias en situación de riesgo.

3. **Comunicación y políticas públicas:** La evidencia basada en datos fortalece la justificación de nuevas políticas. Al contar con un análisis objetivo de las preocupaciones ciudadanas, la organización puede comunicar de forma más efectiva las áreas prioritarias a gobiernos, donantes e instituciones asociadas.

### Justificación del valor de la información

El análisis de palabras no solo muestra la capacidad predictiva del modelo, sino que ofrece **insumos estratégicos para la toma de decisiones**.  
- Permite **detectar patrones temáticos** en grandes volúmenes de texto de forma automática.  
- Facilita la **alineación con los ODS**, mostrando qué metas requieren mayor atención.  
- Proporciona un **respaldo empírico** que valida la percepción ciudadana con herramientas analíticas.  

En síntesis, la utilidad de esta información radica en que ayuda a la organización a **priorizar acciones, optimizar recursos y diseñar estrategias más focalizadas**, asegurando que las iniciativas contribuyan de forma directa al cumplimiento de los Objetivos de Desarrollo Sostenible.

### Entrega de datos compartidos

La generación de las etiquetas para los datos entregados se puede visualizar en la ultima sección del notebook.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15sWmi7daojtKRy9yREYK3mavuvxzBt6d?usp=sharing)

### Generar un video de máximo 5 minutos explicando su proyecto y resultados.
El video lo pueden consultar desde este link:
[Video Proyecto](https://www.loom.com/share/34ae94261378433aa51dd0a3ed79d299?sid=b8fe9b9e-cb9e-497c-b585-7e3030c88e90)

## Sección 5.  Trabajo en equipo  

### Roles y tareas realizadas por cada integrante  

- **Tomás Velásquez – Líder de Analítica**  
  - **Rol:** Gestionó las tareas de analítica y verificó la calidad de los modelos.  
  - **Tareas:** Desarrollo y ajuste del modelo **SVM**, comparación de métricas, selección de hiperparámetros óptimos.  
  - **Tiempo dedicado:** ~5 horas.  
  - **Retos enfrentados:** Ajustar parámetros de regularización para lograr un desempeño estable.  
  - **Resolución:** Implementó validación cruzada para estructurar los experimentos de búsqueda de hiperparámetros.  

- **Dilan Escobar – Líder de Proyecto y de Negocio**  
  - **Rol:** Coordinador del proyecto y responsable de mantener la alineación con los objetivos de negocio.  
  - **Tareas:** Preparación de los datos, desarrollo del modelo **Random Forest**, documentación de resultados, coordinación de reuniones y consolidación de la entrega final.  
  - **Tiempo dedicado:** ~5 horas.  
  - **Retos enfrentados:** Manejar el balance entre calidad de contribución y cumplimiento de plazos del equipo.  
  - **Resolución:** Propuso cronogramas internos y utilizó ChatGPT para mejorar la redacción de entregables y correos al grupo.  

- **Daniel Espitia – Líder de Comunicaciones**  
  - **Rol:** Encargado de apoyar en la presentación final y la consolidación del material de entrega.  
  - **Tareas:** Entrenamiento del modelo **KNN**, consolidación de resultados y realización del **video final**.  
  - **Tiempo dedicado:** ~5 horas.  
  - **Retos enfrentados:** Sintetizar los aportes del grupo en el video y presentar los resultados de manera clara.  
  - **Resolución:** Se apoyó en herramientas de edición y generó el guión para el video.

---

### Uso de ChatGPT en el proceso  
- Ayuda en la estructuración de los experimentos analíticos (SVM y Random Forest).  
- Generación de ejemplos de código en Python para clasificación de textos.  
- Mejora en la redacción de la documentación, incluyendo esta wiki.  
- Orientación en la interpretación de métricas de desempeño (F1-score, precisión, recall).  

---

### Distribución de puntos (100)  
- Tomás Velásquez: **33 puntos** (análisis y modelo final con mejor desempeño).  
- Dilan Escobar: **33 puntos** (coordinación, preparación de datos y consolidación de la entrega).  
- Daniel Espitia: **33 puntos** (modelo KNN y realización del video final).  

---

### Reuniones del grupo  
Considerando que el proyecto inició el **lunes 28 de agosto de 2025** y finalizó el **13 de septiembre de 2025**, se llevaron a cabo las siguientes reuniones:  

- **Reunión de lanzamiento y planeación (28 de agosto de 2025):**  
  Definición de roles y forma de trabajo del grupo. Se generó una lluvia de ideas sobre cómo resolver el proyecto.  

- **Reunión de ideación (30 de agosto de 2025):**  
  Una vez explorados los datos, se definió la organización objetivo, el rol dentro de ella y la estrategia de cómo se beneficiaría de la solución analítica.  

- **Reuniones de seguimiento (4 y 8 de septiembre de 2025):**  
  Se hicieron reuniones cortas para verificar avances. También se intercambiaron correos con reportes de progreso entre integrantes.  

- **Reunión de finalización (12 de septiembre de 2025):**  
  Se consolidó el trabajo final, se verificaron los entregables y se analizaron los puntos a mejorar para la siguiente etapa del proyecto.  

# Etapa 2. Ajuste, automatización y uso de modelos de analítica de textos. 

## Sección 1. Aumentación de datos y reentrenamiento del modelo.

### Descripción general
En esta etapa se define y justifica la **estrategia de enriquecimiento de datos mediante prompting**, con el objetivo de mejorar el balance de clases y aumentar la robustez del modelo de clasificación.  
La técnica empleada consiste en generar nuevos ejemplos sintéticos para la clase minoritaria utilizando un modelo de lenguaje especializado en paráfrasis.  
Los ejemplos generados son pertinentes, contribuyen a equilibrar las clases y el proceso se documenta paso a paso.

### Estrategia de prompting utilizada
Se configura un modelo **T5 especializado en paráfrasis**:  
[`ramsrigouthamg/t5_paraphraser`](https://huggingface.co/ramsrigouthamg/t5_paraphraser)

Este modelo permite generar versiones alternativas de un texto dado, manteniendo el significado original pero modificando su estructura.  
La función `generar_parafrasis_t5` toma un texto de entrada y devuelve varias paráfrasis (por defecto 3).  
Se realiza un preprocesamiento del texto para adaptarlo al modelo, se generan las secuencias de manera probabilística (`do_sample=True`, `top_k=120`, `top_p=0.95`) para obtener diversidad, y finalmente se decodifican las salidas para obtener cadenas limpias.

### Aplicación práctica
La generación de paráfrasis se utiliza para **aumentación de datos**, específicamente para crear ejemplos sintéticos de la clase minoritaria.  
Esto permite mejorar el balance del conjunto de datos y entrenar modelos más estables y generalizables.

Posteriormente, se **reentrena el mejor modelo de la Etapa 1** con los datos enriquecidos, y se presenta una **tabla comparativa de métricas (Precision, Recall, F1)** evidenciando las mejoras obtenidas tras la aumentación.

### Acceso al entorno de ejecución
Puedes acceder a un entorno interactivo de Google Colab para ejecutar el proceso completo desde el siguiente enlace:  
[https://colab.research.google.com](https://colab.research.google.com/drive/11vP1juV99sqVOH4Nj7zAgmP_jfOnNWn6?usp=sharing)

##$ Análisis de Resultados

Los resultados presentados a continuación fueron obtenidos en **Google Colab**, tras ejecutar el proceso completo de enriquecimiento de datos, reentrenamiento del modelo y evaluación final.  
Se comparan las métricas de desempeño entre el **modelo original** (entrenado con los datos iniciales) y el **modelo reentrenado** (entrenado con los datos aumentados mediante prompting y paráfrasis generadas con el modelo T5).

**Resultados comparativos**

| Modelo              | Accuracy | Precision_macro | Recall_macro | F1_macro |
|---------------------|-----------|------------------|---------------|-----------|
| **Modelo Original** | 0.929293  | 0.943089         | 0.913252      | 0.922723  |
| **Modelo Reentrenado** | 0.959596  | 0.958533         | 0.968992      | 0.962289  |

Los valores evidencian una **mejora consistente en todas las métricas**, destacando el incremento en **Recall_macro** y **F1_macro**, indicadores de que el modelo ahora reconoce mejor las instancias de todas las clases, especialmente la clase minoritaria.

**Análisis de las matrices de confusión**

Para complementar el análisis cuantitativo, se presentan las **matrices de confusión** de ambos modelos, que permiten observar la distribución de aciertos y errores por clase.

Modelo original
- **Clase 1:** de 21 ejemplos, 17 se clasificaron correctamente, 3 se confundieron como clase 3 y 1 como clase 4.  
- **Clase 3:** los 35 ejemplos se clasificaron correctamente.  
- **Clase 4:** de 43 ejemplos, 40 se clasificaron correctamente y 3 se confundieron como clase 3.

Esto muestra que el modelo original presentaba errores principalmente en las clases **1 y 4**, mientras que la clase **3** fue clasificada sin fallos.

Modelo reentrenado con datos aumentados
- **Clase 1:** los 21 ejemplos se clasificaron correctamente.  
- **Clase 3:** los 35 ejemplos se clasificaron correctamente.  
- **Clase 4:** de 43 ejemplos, 39 se clasificaron correctamente, 3 se confundieron como clase 3 y 1 como clase 1.

La matriz del modelo reentrenado muestra una **mejor discriminación entre las clases**, eliminando por completo los errores en la clase minoritaria y reduciendo significativamente las confusiones en la clase 4.  

### Conclusión general
El análisis conjunto de las métricas y las matrices de confusión confirma que el **proceso de enriquecimiento de datos mediante prompting y generación de paráfrasis** tuvo un **impacto positivo y medible** en el desempeño del modelo.  
El reentrenamiento no solo incrementó la precisión global, sino que también **mejoró el balance de clasificación entre clases**, evidenciando que la estrategia aplicada fue efectiva y coherente con los objetivos planteados.

## Sección 2.  Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API.

### Descripción breve del funcionamiento del código

El código implementa un **sistema de clasificación de textos en español** utilizando un pipeline de `scikit-learn` compuesto por un `TfidfVectorizer` y un clasificador `LinearSVC`. Primero, los textos se **limpian y preprocesan**, eliminando URLs, números, signos de puntuación y palabras vacías (stopwords), además de aplicar **stemming**. Luego, los datos combinados (originales y nuevos) se usan para entrenar el pipeline, que se guarda con `joblib` para reutilización posterior. Adicionalmente, se implementa una **API con FastAPI** con dos endpoints: uno para predecir nuevas entradas y otro para reentrenar el modelo con datos adicionales, calculando métricas de rendimiento como precisión, recall y F1 macro.

---

### Definiciones de reentrenamiento

#### 1. Reentrenamiento completo (Full retraining)
**Descripción:** Cada vez que se reciben nuevos datos, se combina todo el dataset histórico con los datos nuevos y se vuelve a entrenar el modelo desde cero.  
**Ventajas:**
- Asegura que el modelo siempre vea toda la información disponible.
- Evita sesgos que puedan surgir de entrenar solo con los datos recientes.
**Desventajas:**
- Consume más tiempo y recursos a medida que el dataset crece.
- Puede ser innecesario si los datos nuevos son pocos y no aportan mucho.

#### 2. Reentrenamiento incremental (Incremental learning)
**Descripción:** Se actualiza el modelo existente únicamente con los nuevos datos sin volver a entrenar con los datos antiguos.  
**Ventajas:**
- Rápido y eficiente, adecuado para datasets grandes.
- Permite actualizar el modelo continuamente sin mucho costo computacional.
**Desventajas:**
- Puede perder información importante de los datos antiguos.
- No todos los modelos soportan aprendizaje incremental (LinearSVC no lo soporta de forma nativa).

### 3. Reentrenamiento por ventana deslizante (Sliding window)
**Descripción:** Se entrena el modelo solo con un subconjunto reciente de datos, descartando los más antiguos.  
**Ventajas:**
- Mantiene el modelo actualizado con tendencias recientes.
- Reduce el tamaño del dataset a entrenar, optimizando recursos.
**Desventajas:**
- Pierde información histórica importante.
- Puede generar inestabilidad si los datos recientes son muy distintos a los anteriores.

---

### Estrategia implementada en el proyecto

En este proyecto se implementa **el reentrenamiento completo (Full retraining)**. Cada vez que se reciben nuevos textos y labels, estos se combinan con los datos históricos almacenados en `datos_historicos.pkl` y se vuelve a entrenar todo el pipeline desde cero. Esta estrategia asegura que el modelo aproveche **toda la información disponible** y mantenga un rendimiento estable, aunque implique un mayor tiempo de entrenamiento a medida que el dataset crece.

## Sección 5. Trabajo en equipo.  

### Integrantes del grupo
- **Dilan Escobar**
- **Tomas Velásquez**
- **Daniel Espitia**

---

### Roles y Tareas Realizadas

| Integrante        | Rol Principal / Secundario                                     | Tareas Realizadas                                                                                          | Horas Dedicadas | Algoritmo / Herramienta Trabajada           |
|------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|----------------|--------------------------------------------|
| Dilan Escobar     | Líder de proyecto / Ingeniero de software (diseño)           | - Coordinación de reuniones y planeación de entregables<br>- Subida de entregables<br>- Revisión de tareas del grupo<br>- Diseño de la aplicación y generación de video de resultados | 8             | LinearSVC, Pipeline de preprocesamiento   |
| Tomas Velásquez   | Ingeniero de datos / Ingeniero de software (desarrollo)      | - Construcción del dataset combinado<br>- Limpieza y preprocesamiento de textos<br>- Desarrollo de la aplicación final con conexión y front, además del testing | 8             | TfidfVectorizer, FastAPI, React, Firebase Studio Code                    |
| Daniel Espitia    | Ingeniero de software (desarrollo) / Apoyo en datos          | - Implementación de endpoints de la API<br>- Integración del pipeline SVM<br>- Documentación de métricas y pruebas de rendimiento | 8             | FastAPI, Pandas, Joblib                     |

---

### Retos Enfrentados y Soluciones

- **Reto 1:** Inconsistencia en la cantidad de datos vs labels → causaba errores de entrenamiento  
  **Solución:** Verificación y corrección de datasets antes de entrenar, asegurando que `X` y `y` tengan la misma longitud.

- **Reto 2:** Configuración del `TfidfVectorizer` con pocos documentos → provocaba `ValueError`  
  **Solución:** Ajuste de `min_df` y `max_df` a valores compatibles con la cantidad de textos disponibles.

- **Reto 3:** Coordinación de tareas y seguimiento del proyecto  
  **Solución:** Establecimiento de reuniones semanales de seguimiento y asignación clara de roles.

---

### Distribución de Puntos (Total: 100)

| Integrante        | Puntos Asignados |
|------------------|----------------|
| Dilan Escobar     | 33,3             |
| Tomas Velásquez   | 33,3             |
| Daniel Espitia    | 33,3             |

**Comentarios:** La distribución se basa en compromiso, cumplimiento de tareas y participación equitativa. Para la siguiente entrega, se sugiere mejorar la documentación y la integración de los módulos de la aplicación para agilizar el proceso de pruebas y validación.

---

### Reuniones del Grupo

1. **Reunión de lanzamiento y planeación:** Definición de roles, asignación de tareas y lluvia de ideas sobre la implementación del proyecto.  
2. **Reuniones de seguimiento:** Mínimo dos reuniones semanales cortas y correos de avance según la necesidad del grupo.  
3. **Reunión de finalización:** Consolidación del trabajo, revisión de resultados, análisis de métricas y puntos a mejorar para el siguiente proyecto.

## Sección 3. Desarrollo de la aplicación y justificación.  

### Usuario / Rol y por qué le importa

El usuario natural de la aplicación es un **analista de políticas públicas o planificador del UNFPA** (o de una Secretaría de Planeación) que trabaja con **participación ciudadana y seguimiento de la Agenda 2030**.  
Su tarea es **leer grandes volúmenes de opiniones** y vincularlas con los ODS:

- **ODS 1:** Fin de la pobreza  
- **ODS 3:** Salud y bienestar  
- **ODS 4:** Educación de calidad  

El proyecto busca **automatizar esa clasificación** y ponerla en manos del usuario final mediante una **aplicación web** con capacidad de **predicción y reentrenamiento continuo**, lo que le permite pasar de lectura manual a **analítica reproducible**.

---

### Conexión con el proceso de negocio

La aplicación se integra en el flujo de planificación participativa:

> Captura de opiniones → Clasificación por ODS → Salidas accionables (tablas, gráficas, descargas) → Retroalimentación del modelo con nuevos datos etiquetados

Esta cadena responde a los requerimientos de la Etapa 2 del proyecto:

- Exponer un **endpoint de predicción** (`/predict`): lista de textos entra, lista de predicciones sale.  
- Exponer un **endpoint de reentrenamiento** (`/retrain`): devuelve métricas de desempeño (Precision, Recall, F1) y persiste la nueva versión del modelo.

En conjunto, esta app constituye la **“capa analítica”** conectada con la **“capa de decisión”** que usan los equipos del UNFPA o entidades públicas para análisis territorial y priorización.

---

### Utilidad práctica

1. **Acelera el mapeo de opiniones** a ODS 1, 3 y 4 para informes rápidos, mesas técnicas y priorización territorial.  
2. **Estandariza criterios:** la misma entrada produce la misma etiqueta, con trazabilidad y métricas que sustentan decisiones.  
3. **Aprende en producción:** el usuario puede reentrenar el modelo cuando cambia el lenguaje ciudadano (*drift*), validando mejoras con métricas antes de adoptarlo.

---

### Riesgos y mitigaciones

#### 1. Calidad y sesgo de datos
- **Riesgo:** clases minoritarias (por ejemplo ODS 1) subrepresentadas → modelo degradado.  
- **Mitigación:** aumentar datos por clase, monitorear métricas por clase y reentrenar al detectar caídas.

#### 2. Deriva temporal (*drift*)
- **Riesgo:** el vocabulario cambia con el tiempo.  
- **Mitigación:** usar el endpoint `/retrain` con gobernanza de versiones y evaluación previa antes de promover nuevos modelos.

#### 3. Riesgo operativo / tecnológico
- **Riesgo:** problemas de despliegue o consumo inconsistente de endpoints.  
- **Mitigación:** APIs REST bien documentadas, pipeline reproducible y registro de logs estandarizado.

---

### Beneficios para el rol y la organización

1. **Eficiencia y cobertura:** permite procesar cientos o miles de textos con el mismo esfuerzo, liberando tiempo del equipo para análisis de políticas e intervenciones.  
2. **Gobernanza y transparencia:** las métricas integradas (Precision, Recall, F1) justifican cuándo confiar o actualizar el modelo.  
3. **Impacto en decisiones:** conecta automáticamente la voz ciudadana con los ODS 1/3/4, apoyando la priorización de programas de pobreza, salud y educación con evidencia actual.

---

### Recursos informáticos y despliegue

#### Entrenamiento y reentrenamiento

- **CPU/RAM:** suficiente para TF-IDF + LinearSVC (no requiere GPU).  
  > Recomendado: 2–4 núcleos, 4–8 GB RAM.  
- **Almacenamiento:** dataset histórico (CSV/Parquet), artefacto del modelo (binario) y logs.  
- **Workers/Jobs:** para ejecutar el reentrenamiento disparado desde la app y registrar métricas (Precision, Recall, F1).  

#### Ejecución (inferencia)

- **Servicio web:** FastAPI con `/predict` que recibe una o más instancias y devuelve predicciones en el mismo orden.  
- **Infraestructura:** contenedor ligero con 1–2 vCPU y 1–2 GB RAM para carga moderada.  
- **Opcional:** caché o colero si hay picos de solicitudes.

#### Persistencia

- **Repositorio de modelos:** almacenamiento versionado del binario vigente (requisito del proyecto).  
- **Logs:** entradas/salidas y métricas posteriores al reentrenamiento, garantizando trazabilidad.

#### Despliegue

- **Frontend:** Next.js (con shadcn/ui) consume los endpoints `/predict` y `/retrain`.  
- **Backend:** FastAPI con CI/CD básico (reconstrucción de imagen + reinicio tras cambios de modelo).  
- **Acceso:** API disponible vía HTTPS, con documentación OpenAPI.

---

### Integración institucional

La aplicación se incorpora como **módulo analítico** dentro del ciclo de participación y planeación:

> Mesa de ideación → Captura de opiniones → Clasificación ODS → Exportación → Tableros institucionales o SIG

El uso puede ser **por lotes o en tiempo real**, lo que facilita su adopción como **microservicio reutilizable** por otras áreas de la organización.

---

### Riesgos para el usuario final

| Riesgo | Descripción | Mitigación |
|--------|--------------|-------------|
| **Errores de clasificación** | Una etiqueta incorrecta puede influir en decisiones de política. | Mostrar explicaciones y métricas; validar antes de adoptar versiones. |
| **Desactualización del modelo** | Drift lingüístico reduce desempeño. | Reentrenar periódicamente y comparar métricas. |
| **Sesgos de datos** | Clases o regiones subrepresentadas distorsionan resultados. | Aumentar datos y balancear clases. |
| **Privacidad** | Opiniones pueden contener información sensible. | Anonimizar antes del almacenamiento. |

---

### Resumen

El sistema entrega al analista una **aplicación web con predicción múltiple y reentrenamiento supervisado**, conectada directamente con el flujo de priorización de ODS.  
Aporta **velocidad, trazabilidad y mejora continua**, mitigando riesgos mediante métricas, versionado del modelo y buenas prácticas de gestión de datos.

## Pruebas de facilidad

### Prueba de facilidad de uso con AIESEC en Colombia

**Contexto.**  
Realizamos una prueba de facilidad de uso con **AIESEC en Colombia**, organización que trabaja por la paz y el desarrollo del potencial humano y alinea sus iniciativas con los **ODS**.  
El propósito fue evaluar qué tan fácil resulta para su equipo clasificar opiniones sobre proyectos de voluntariado en Colombia usando nuestra aplicación web, y explorar su utilidad para la toma de decisiones.

---

### Participación  
La sesión contó con **Jimena Tintinago**, Presidenta de AIESEC en Colombia  
(contacto: [presidencia@aieseccolombia.org](mailto:presidencia@aieseccolombia.org)), como usuaria representante.

---

### Tareas evaluadas
- Ingresar comentarios de voluntarios y ejecutar la clasificación automática.  
- Interpretar los resultados para priorizar respuestas y mejoras.  
- Explorar si la clasificación ayuda a verificar el alineamiento de cada proyecto con el ODS correspondiente.

---

### Hallazgos de facilidad y utilidad
- El flujo principal (**pegar textos → clasificar → leer resultados**) fue comprensible y rápido de ejecutar para un perfil no técnico.  
- AIESEC señaló que, más allá de la prueba, la herramienta podría usarse para evaluar con sus voluntarios si la opinión sobre lo realizado responde al objetivo del proyecto y al ODS que aborda (por ejemplo, detectar desalineaciones tempranas y ajustar actividades o mensajes).  
- Como oportunidades de mejora, se identificaron:
  - Funciones de **filtros por proyecto/ODS**  
  - **Etiquetas más visibles**  
  - **Estados de carga**  
  - **Exportación (CSV)** para facilitar reportes internos.

---
### Video
Link: https://www.loom.com/share/f2a7e13228f94e758dcd7e15e62ab456?sid=acc30724-3592-4caa-ae6a-dba93255b600
---
### Documento Entrega 2
[Proyecto1Etapa2Grupo43.pdf](https://github.com/user-attachments/files/22894742/Proyecto1Etapa2Grupo43.pdf)
---
### Conclusión  

La solución demuestra **viabilidad funcional** y **valor operativo** para clasificar y explicar retroalimentación de voluntariado contra ODS priorizados (1, 3, 4). Desde la perspectiva de ingeniería de software, el producto ya alcanza un **MVP sólido**: el flujo “pegar textos → clasificar → explorar resultados” es claro, rápido y consistente; la capa visual (cards, carruseles y gráficas) hace legible el resultado para perfiles no técnicos; y existen cimientos para **reentrenamiento** y **exportación**. A continuación, profundizo en lo que funciona, los riesgos/limitaciones y un plan pragmático para llevarlo a producción a escala.

---

## Qué funciona hoy

* **Usabilidad del flujo principal.** El camino crítico es corto y sin fricción: entrada de textos, separación automática, clasificación y explicación básica por ODS. Las visualizaciones de confianza y la distribución de etiquetas ayudan a contextualizar el lote.
* **Arquitectura orientada a mejora continua.** El pipeline TF-IDF + LinearSVC es **estable, rápido y económico** (latencias previsibles, footprint bajo). El módulo de reentrenamiento aporta una vía clara para adaptación local.
* **Visualización accionable.** Gráficos de probabilidad por clase, distribuciones y resúmenes por lote/ODS permiten pasar de “predicción” a **insight operativo** (p. ej., ver si un proyecto está desviando su señal ODS con el tiempo).
* **Base ética/privacidad.** Anonimización, mínima retención y transparencia de métricas están consideradas; esto reduce barreras de adopción institucional.

---

## Hallazgos de validación con AIESEC en Colombia

**Contexto.** Prueba de facilidad de uso con AIESEC en Colombia (organización enfocada en paz y desarrollo del potencial humano, alineada a ODS). Objetivo: evaluar facilidad para clasificar opiniones de voluntarios y utilidad para decisiones.

**Participación.** Sesión con **Jimena Tintinago**, Presidenta de AIESEC en Colombia ([[presidencia@aieseccolombia.org](mailto:presidencia@aieseccolombia.org)](mailto:presidencia@aieseccolombia.org)), como usuaria representante.

**Tareas evaluadas.**

1. Ingresar comentarios y ejecutar la clasificación.
2. Interpretar resultados para priorizar respuestas y mejoras.
3. Verificar si la clasificación ayuda a **comprobar el alineamiento** proyecto–ODS.

**Resultados.**

* **Facilidad:** El flujo principal fue **comprensible y rápido** para un perfil no técnico. La lectura de resultados por ODS resultó intuitiva.
* **Utilidad percibida:** Visualizan el uso de la herramienta para **cerrar el loop** entre lo que se planea y lo que se ejecuta: validar si la experiencia del voluntario **responde al ODS del proyecto**, detectar desalineaciones tempranas (p. ej., proyecto declarado ODS 4 con feedback que cae en ODS 1) y ajustar actividades o comunicación.
* **Oportunidades:** Filtros por proyecto/ODS/periodo, **etiquetas más visibles**, estados de carga más explícitos y **exportación CSV** para reportes internos.

**Implicación:** Hay **product–market fit preliminar** para equipos de impacto/operaciones; con pequeñas mejoras de interfaz y reporting, la herramienta puede integrarse en el ciclo operativo trimestral de proyectos.

---

## Riesgos y limitaciones técnicas actuales

* **Cobertura de clases.** Modelo entrenado para ODS 1, 3, 4. Si en campo emergen temas de otros ODS, habrá “fugas semánticas”. Mitigar con **detección de “fuera de dominio”** y cola de etiquetado.
* **Confianza/calibración.** LinearSVC no entrega probabilidades calibradas por defecto. Para decisiones automatizadas se requiere **Platt/Isotonic calibration** o migrar a modelos con scores calibrables y umbrales de aceptación.
* **Sesgo y drift.** Cambios en lenguaje/territorio pueden degradar el desempeño. Se necesita **monitoreo de drift** (por clase y por proyecto) y reentrenos guiados por métricas macro y por ODS minoritarios.
* **Trazabilidad de datos.** Sin un flujo de gobernanza explícito, el histórico puede fragmentarse. Hace falta **versionado de datasets y del modelo** (p. ej., MLflow/DVC) con ligadura a periodos/territorios.

---

## Qué falta para operar a escala (hoja de ruta priorizada)

### 1) Experiencia de usuario y reporting (alto impacto, baja complejidad)

* **Filtros y vistas guardadas** por proyecto, capítulo/ciudad, fecha y ODS.
* **Exportaciones** (CSV/Sheets/BigQuery) desde cada vista/segmento.
* **Estados de carga vacíos/errores** estandarizados; **toasts** con acciones (p. ej., “Ver registro”).
* **Etiquetas/Badges** más prominentes (color por ODS, contadores en tiempo real).
* **Panel “Salud del proyecto”**: % de feedback alineado vs. declarado, tendencia 4–12 semanas, alertas de desalineación.

### 2) Calidad de modelo (alto impacto, media complejidad)

* **Calibración de scores** + **umbral de abstención** (“Revisar manualmente”) para reducir falsos positivos.
* **Active learning**: cola de ejemplos inciertos para etiquetado por staff/voluntarios.
* **Reporte por clase** (F1/Precision/Recall) y **matrices de confusión** por periodo/territorio.
* **Ampliación de cobertura** (ODS adicionales) con estrategia incremental y pruebas A/B.

### 3) Plataforma y gobierno del dato (impacto sostenido)

* **Versionado** de dataset y modelo (MLflow/DVC + artefactos en almacenamiento gestionado).
* **Monitoreo** (prometheus/grafana o proveedor) de latencia, tasa de aciertos, tasa de abstención, distribución por ODS.
* **RBAC** y **bitácoras**: quién cargó, qué entrenó, con qué datos, qué métrica resultó.
* **Privacidad**: políticas de retención por periodo y región; anonimización en origen.

---

## Métricas de éxito (KPIs recomendados)

* **Utilidad operacional:**

  * % de proyectos con **≥80%** de feedback alineado al ODS declarado (por periodo).
  * **Tiempo de respuesta** a hallazgos de desalineación (detección → acción).
* **Calidad del modelo:**

  * **Macro-F1 ≥ 0.80** sostenido en validación ciega trimestral.
  * **Tasa de abstención** (cuando el modelo no está seguro) y precisión condicionada al “aceptado”.
* **Adopción:**

  * Usuarios activos mensuales, sesiones con exportaciones, vistas filtradas creadas.
  * **NPS interno** de usuarios de operaciones.
* **Mantenimiento:**

  * Frecuencia de reentrenos, **drift** por clase, **tiempo medio de publicación** de un nuevo modelo.

---

## Recomendación final

La aplicación es **usable** y **útil** para clasificar e interpretar retroalimentación de voluntarios y **monitorear el alineamiento proyecto–ODS**; la prueba con **AIESEC en Colombia** confirma su comprensión por perfiles no técnicos y su valor para decisiones. Para operar a escala, aconsejo:

1. **Potenciar la interfaz** con filtros, vistas y exportaciones listas para auditoría interna.
2. **Elevar la confiabilidad** del modelo con **calibración**, **abstención** y **active learning**.
3. **Institucionalizar gobernanza y monitoreo**, con versionado de datos/modelos y métricas visibles de desempeño y drift.

Con estas mejoras, el sistema puede convertirse en una **pieza estable de la operación**: aporta trazabilidad, reduce sesgos de interpretación, acelera ciclos de mejora y conecta de forma medible la experiencia del voluntario con los **ODS** que cada proyecto afirma impactar.