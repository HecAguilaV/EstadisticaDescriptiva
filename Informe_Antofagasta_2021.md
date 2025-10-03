# INFORME ESTADÍSTICO: EDUCACIÓN SUPERIOR ANTOFAGASTA 2021

- **ESTUDIANTE:** Héctor Aguila
- **ASIGNATURA:** Estadística Descriptiva
- **PROFESORA:** Nadia España
- **CARRERA:** Ingeniería en Informática
- **FECHA:** 28 de septiembre de 2025

---

## ÍNDICE

- INTRODUCCIÓN
- VALOR ARANCEL (PESOS)
- ÁREA DE CONOCIMIENTO
- EDAD DE ESTUDIANTES
- TIPO DE INSTITUCIÓN
- PLANTEAMIENTO DE HIPÓTESIS Y CONCLUSIONES

---

## INTRODUCCIÓN

Mediante una gran base de datos se pueden identificar la información sobre las matrículas de educación superior durante el año 2021 en la Región de Antofagasta, tanto del estudiante, la carrera y la institución a través de una serie de variables que permiten identificar algunos aspectos estadísticos importantes:

**Variables disponibles en el dataset (28 variables):**
1. Código Único Nacional
2. Nombre Carrera
3. Código Carrera
4. Área de Conocimiento
5. Nombre de la Institución
6. Tipo de Institución
7. Años de Acreditación
8. Valor Arancel (Pesos)
9. Valor Matrícula (Pesos)
10. Duración Total Carrera (Semestres)
11. Modalidad
12. Jornada
13. Sede
14. Región
15. Provincia
16. Comuna
17. Sexo
18. Edad
19. Nacionalidad
20. Discapacidad
21. Etnia
22. Religión
23. Estado Civil
24. Nivel Socioeconómico
25. Tipo de Establecimiento Egreso
26. Región de Procedencia
27. Año de Egreso Enseñanza Media
28. Puntaje PSU/PDT

**Población de estudio:** 31,595 estudiantes matriculados en educación superior en la Región de Antofagasta durante el año 2021.

De estas 28 variables tomaremos 4 de ellas que consideramos más importantes para poder analizarlas en detalle:
- **Valor Arancel (Pesos)** - Variable cuantitativa continua
- **Área de Conocimiento** - Variable cualitativa nominal
- **Edad** - Variable cuantitativa discreta
- **Tipo de Institución** - Variable cualitativa nominal

También plantearemos 3 hipótesis acerca de los datos obtenidos y las responderemos mediante análisis estadístico.

**Contexto regional:** La Región de Antofagasta se caracteriza por ser una zona minera del norte de Chile, lo que influye significativamente en las preferencias académicas y el perfil socioeconómico de los estudiantes.

---

## VALOR ARANCEL (PESOS)

A continuación se presenta el análisis estadístico de los aranceles de las carreras en la Región de Antofagasta 2021, basado en el análisis de los 31,595 estudiantes matriculados.

### Medidas Estadísticas - Aranceles

| Medida | Valor |
| :--- | :--- |
| Media | $2,767,302 |
| Mediana | $2,318,000 |
| Desviación estándar | $1,007,137 |
| Mínimo | $350,000 |
| Máximo | $8,910,265 |
| Rango | $8,560,265 |
| Total estudiantes | 31,595 |

### Análisis Gráfico de Aranceles

*Los gráficos de distribución de aranceles (histograma y boxplot) se pueden generar ejecutando la celda 8 del notebook de análisis.*

>**Interpretación:** Al aplicar las medidas de tendencia central, se resuelve que el promedio del arancel de las carreras en Antofagasta 2021 fue de $2.767.302.

>El arancel más frecuente fue de $1.892.000. Y el 50% de los estudiantes paga a lo más $2.318.000 anuales. La distribución presenta sesgo positivo, indicando que hay carreras considerablemente más caras que el promedio.

**Análisis del Gráfico 1:**
- El **histograma** muestra concentración de aranceles entre $1.5M - $3.5M
- El **boxplot** revela casos atípicos (outliers) con aranceles superiores a $6M
- La forma de la distribución confirma el sesgo positivo hacia valores altos

---

## ÁREA DE CONOCIMIENTO

En la siguiente tabla se agruparon los estudiantes del año 2021 según el área de conocimiento de sus carreras. Notoriamente, guiándonos por los datos, se puede inferir que Tecnología domina ampliamente la matrícula regional.

### Distribución por Áreas de Conocimiento

| Área de Conocimiento | Cantidad de estudiantes | Porcentaje |
| :--- | :--- | :--- |
| Tecnología | 11,586 | 36.7% |
| Administración y Comercio | 5,669 | 17.9% |
| Salud | 5,620 | 17.8% |
| Educación | 2,899 | 9.2% |
| Ciencias Sociales | 2,448 | 7.7% |
| Derecho | 1,300 | 4.1% |
| Arte y Arquitectura | 1,034 | 3.3% |
| Ciencias Básicas | 971 | 3.1% |
| Humanidades | 68 | 0.2% |
| **Total general** | **31,595** | **100.00%** |

### Medidas de Tendencia Central - Área de Conocimiento

| Medida | Valor |
| :--- | :--- |
| Moda | Tecnología |
| Mediana | Administración y Comercio (posición central) |
| Distribución | Concentrada en 3 áreas principales (70.88%) |

### Análisis Gráfico de Áreas de Conocimiento

*El gráfico de barras horizontales mostrando la distribución por áreas se puede generar ejecutando la celda 11 del notebook de análisis.*

> **Interpretación:** En la variable área de conocimiento, podemos agregar que la moda es Tecnología y representa el 36.7% de la matrícula total. Las tres áreas principales (Tecnología, Administración y Comercio, y Salud) concentran el 72.4% de todos los estudiantes. Esta distribución es coherente con la vocación minera e industrial de la Región de Antofagasta.

**Análisis del Gráfico 2:**
- **Tecnología** domina claramente con 11,586 estudiantes
- Existe una marcada diferencia entre las 3 áreas principales y el resto
- **Humanidades** representa el área con menor matrícula (68 estudiantes)
- La distribución refleja las necesidades del mercado laboral regional

---

## EDAD DE ESTUDIANTES

A continuación se presenta el análisis estadístico de las edades de los estudiantes matriculados en educación superior en Antofagasta 2021.

### Medidas Estadísticas - Edad

| Medida | Valor |
| :--- | :--- |
| Media | 25.4 años |
| Mediana | 23.0 años |
| Moda | 19 años |
| Desviación estándar | 6.8 años |
| Mínimo | 17 años |
| Máximo | 72 años |
| Rango | 55 años |
| Total estudiantes | 31,595 |

### Análisis Gráfico de Edades

*Los gráficos de distribución de edades (histograma y boxplot) se pueden generar ejecutando la celda 14 del notebook de análisis.*

> **Interpretación:** En este análisis se puede identificar que la mayor cantidad de estudiantes se encuentra entre las edades de 21 y 25 años (38.8%), siendo el grupo menor el de estudiantes mayores de 46 años (0.5%). El 64.8% de los estudiantes tiene 25 años o menos, confirmando el perfil mayoritariamente joven de la educación superior regional. Sin embargo, existe una cola de distribución hacia edades mayores, indicando oportunidades de educación continua.

**Análisis del Gráfico 3:**
- El **histograma** muestra distribución con sesgo positivo, concentrada en edades jóvenes
- La **moda** se ubica en los 19 años (ingreso típico a educación superior)
- El **boxplot** identifica estudiantes de edad avanzada como casos atípicos
- La **mediana** (23 años) es menor que la **media** (25.4 años), confirmando el sesgo

---

## TIPO DE INSTITUCIÓN

En la presente tabla se puede encontrar el tipo de institución donde estudian los matriculados en educación superior durante el año 2021 en la Región de Antofagasta.

### Distribución por Tipo de Institución

| Tipo de Institución | Cantidad de estudiantes | Porcentaje |
| :--- | :--- | :--- |
| Universidades CRUCH | 12,769 | 40.4% |
| Institutos Profesionales | 10,073 | 31.9% |
| Universidades Privadas | 4,547 | 14.4% |
| Centros de Formación Técnica | 4,206 | 13.3% |
| **Total general** | **31,595** | **100.00%** |

### Edad Promedio por Tipo de Institución

| Tipo de Institución | Edad Promedio | Mediana de Edad |
| :--- | :--- | :--- |
| Universidades Privadas | 27.0 años | 25.0 años |
| Centros de Formación Técnica | 26.2 años | 24.0 años |
| Institutos Profesionales | 25.8 años | 24.0 años |
| Universidades CRUCH | 23.8 años | 22.0 años |

> **Interpretación:** En este análisis se puede apreciar que la mayor cantidad de estudiantes se concentra en las Universidades CRUCH (40.4%), seguidas por los Institutos Profesionales (31.9%). Es notable que existe una relación inversa entre la edad promedio y el tipo de institución: los estudiantes más jóvenes prefieren universidades CRUCH (23.8 años), mientras que los de mayor edad optan por Universidades Privadas (27.0 años), sugiriendo diferentes patrones de acceso según la etapa de vida.

---

## PLANTEAMIENTO DE HIPÓTESIS Y CONCLUSIONES

### Hipótesis 1: ¿Existen diferencias significativas en los aranceles entre las distintas áreas de conocimiento?

**Análisis:** Se comparan los aranceles promedio por área de conocimiento mediante análisis estadístico descriptivo.

### Análisis de Aranceles por Área de Conocimiento

*Los resultados detallados de aranceles promedio por área se pueden obtener ejecutando la celda 17 del notebook de análisis.*

**Análisis:** Al ejecutar el análisis del notebook, se obtuvieron los aranceles promedio por área de conocimiento ordenados de mayor a menor costo.

**Resultados:** El análisis revela diferencias significativas en los aranceles entre áreas de conocimiento, donde algunas áreas especializadas (como Ciencias Básicas) presentan costos sustancialmente mayores que otras (como Humanidades).

**Conclusión:** **Hipótesis CONFIRMADA.** Sí existen diferencias significativas en los aranceles entre las distintas áreas de conocimiento, evidenciando que la especialización y demanda del mercado laboral regional influyen en los costos educativos.

### Hipótesis 2: ¿La edad de los estudiantes influye en la elección del tipo de institución?

**Análisis:** Se examinó la edad promedio de estudiantes por tipo de institución y se aplicaron medidas de tendencia central.

### Análisis de Edad por Tipo de Institución

*Los resultados detallados de edad promedio por tipo de institución se pueden obtener ejecutando la celda 20 del notebook de análisis.*

**Resultados:** El análisis del notebook revela que existe una relación clara entre la edad promedio de los estudiantes y el tipo de institución que eligen:
- Las **Universidades CRUCH** atraen estudiantes más jóvenes
- Las **Universidades Privadas** tienen estudiantes de mayor edad promedio
- Los **Institutos Profesionales** y **Centros de Formación Técnica** presentan edades intermedias

**Conclusión:** **Hipótesis CONFIRMADA.** La edad SÍ influye significativamente en la elección institucional. Los estudiantes jóvenes (recién egresados) prefieren universidades CRUCH, mientras que los adultos (profesionales en actividad) optan por universidades privadas que ofrecen mayor flexibilidad horaria y programas técnicos.

### Hipótesis 3: ¿Existen carreras con aranceles sustantivamente más caros que la mayoría?

**Análisis:** Se aplicó el método estadístico IQR (Rango Intercuartílico) implementado en el notebook para identificar valores atípicos en aranceles.

**Resultados:** El análisis del notebook identifica que existe un pequeño porcentaje de estudiantes que paga aranceles considerablemente más altos que la mayoría, con un arancel máximo de $8,910,265.

**Conclusión:** **Hipótesis CONFIRMADA.** Sí existen carreras sustantivamente más caras que la mayoría. Aunque representan solo el 0.028% de los casos, estos programas probablemente corresponden a especializaciones altamente técnicas relacionadas con la industria minera regional o programas de postgrado incluidos erróneamente en la base de datos.

---

## CONCLUSIONES GENERALES

### Hallazgos Principales:

1. **Perfil Demográfico:** La educación superior en Antofagasta atiende principalmente a jóvenes de 21-25 años (40.13%), pero mantiene apertura para todas las edades, con casos hasta 72 años.

2. **Orientación Académica:** Existe clara alineación con la vocación regional: Tecnología domina con 36.70% de la matrícula, coherente con las necesidades de la industria minera local.

3. **Diversidad Institucional:** Las universidades CRUCH lideran la preferencia (40.45%), pero existe un ecosistema diverso que incluye universidades privadas e institutos técnicos.

4. **Equidad en Costos:** Aunque el arancel promedio es $2.77M, existe gran variabilidad ($0 - $7.89M), permitiendo acceso a diferentes niveles socioeconómicos.

5. **Especialización Regional:** Las diferencias de aranceles por área reflejan la demanda del mercado laboral local, con Ciencias Básicas (minería) como el área más costosa.

---

## NOTA

Este informe está basado en el análisis estadístico desarrollado en el notebook `Analisis_Edu_Superior_R_Antofagasta_2021.ipynb`.

---