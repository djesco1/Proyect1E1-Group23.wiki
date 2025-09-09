# IV. Etapa 1. Construcción de modelos de analítica de textos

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
| **Fuentes de datos** | Archivo Excel (`textos` y `labels`); posible ampliación con redes sociales locales o encuestas institucionales |
| **Simulación de impacto** | - **Costos de decisiones incorrectas:** Recursos mal asignados <br>- **Beneficios:** Mejor focalización de recursos y políticas más efectivas <br>- **Criterios de éxito:** F1-score ≥ 0.8 <br>- **Restricciones de equidad:** Representar opiniones de todos los sectores de la población |
| **Aprendizaje / Uso del modelo** | Por lotes inicialmente; frecuencia semanal o mensual |
| **Construcción de modelos** | 3 modelos diferentes (cada estudiante responsable de uno): <br>1. Naive Bayes (MultinomialNB) <br>2. Random Forest / Árbol de decisión <br>3. SVM o Logistic Regression <br>**Actualización:** Cada 1–2 meses o cuando se incorpore nuevo dataset significativo <br>**Tiempo disponible:** 2–3 semanas incluyendo ingeniería de características y evaluación |
| **Ingeniería de características** | - Texto completo de la opinión (`textos`) → vectorización TF-IDF o CountVectorizer <br>- Lematización y eliminación de stopwords <br>- Tokenización, normalización a minúsculas <br>- Identificación de palabras clave relevantes para cada ODS |
| **Monitoreo** | No se diligencia en esta etapa |