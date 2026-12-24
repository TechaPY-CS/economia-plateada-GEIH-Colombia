# Economía Plateada 50+ en Colombia (GEIH-DANE, sep 2025)

**Pregunta central:** ¿Qué factores sociodemográficos y educativos se asocian con la probabilidad de permanencia en el mercado laboral para cada bloque de edad (**50–59 años** y **60+ años**) en Colombia, según la Gran Encuesta Integrada de Hogares (GEIH) de septiembre de 2025?

**Tablero interactivo en vivo (GitHub Pages):**  
https://techapy-cs.github.io/economia-plateada-GEIH-Colombia/

**Autora:** Claudia Patricia Suárez · **TechaPÿ** (*Transformando datos en decisiones*)

## Alcance y datos auditados

- **Fuente:** DANE — GEIH, septiembre 2025 (corte transversal de un solo mes).
- **Muestra analizada:** **20.480 personas** de 50 años o más (**7.921** en 50–59 años; **12.559** en 60+ años).
- **Lectura metodológica:** cifras de muestra **sin factor de expansión** (`FEX_C18` incluido en el Excel solo para referencia). Todos los resultados describen **asociaciones, no causalidad**.
- **Ocupación vs. desempleo:** en el tablero se distingue estar *no ocupado* de estar *desempleado*; la mayoría de los no ocupados de 60+ no buscan trabajo ni desean hacerlo.

## Hallazgos clave (brechas y asociaciones)

- **Género:** es la brecha más consistente en ambos bloques. Diferencia Hombre vs. Mujer de **30,8 pp** en 50–59 años (**OR mujer = 0,20**) y **26,3 pp** en 60+ (**OR mujer = 0,26**).
- **Nivel educativo:** pesa fuerte entre los 50 y 59 años (**17,1 pp** entre universitaria/posgrado y hasta primaria; **OR = 2,20**), pero se reduce drásticamente en 60+ (**6,9 pp**; **OR = 1,19**).
- **Movilidad:** no tener dificultad frente a tener mucha dificultad o no poder marca una brecha de **39,5 pp** en 50–59 (**OR = 0,16**) y **29,6 pp** en 60+ (**OR = 0,24**).
- **Rol en el hogar:** diferencia de **39,6 pp** en 50–59 y **36,5 pp** en 60+ entre la categoría con mayor tasa y padre/madre dependiente.
- **Zona geográfica:** se invierte con la edad. En 50–59 años, la zona urbana supera por **3,1 pp** a la rural (**OR rural = 0,95**, no significativo); en 60+, la zona rural supera por **8,0 pp** a la urbana (**OR rural = 1,32**, significativo).

## Resultados del modelado (conjunto de prueba 20 %)

El **modelo final** seleccionado es la **Regresión logística** (por interpretabilidad y estabilidad). Se compara frente al *modelo tonto* (predecir siempre la clase más frecuente), exactitud y detección real de ocupados/no ocupados (*Recall*).

| Bloque | Modelo | Acc. prueba | Acc. base (tonto) | Mejora | Precisión ocup. | Recall ocup. | Recall no ocup. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 50–59 | **Regresión logística (Final)** | **72,9 %** | 67,1 % | **+5,9 pp** | 76,4 % | 86,4 % | 45,6 % |
| 50–59 | Regresión logística balanceada | 69,7 % | 67,1 % | +2,6 pp | 85,2 % | 66,2 % | 76,6 % |
| 50–59 | Random Forest | 71,4 % | 67,1 % | +4,4 pp | 74,1 % | 88,2 % | 37,4 % |
| 60+ | **Regresión logística (Final)** | **75,7 %** | 69,1 % | **+6,6 pp** | 64,4 % | 48,0 % | 88,1 % |
| 60+ | Regresión logística balanceada | 71,5 % | 69,1 % | +2,4 pp | 52,8 % | 75,4 % | 69,7 % |
| 60+ | Random Forest | 77,1 % | 69,1 % | +8,0 pp | 71,8 % | 42,9 % | 92,5 % |

### Límites honestos del modelo

- La mejora frente a predecir la clase más frecuente es modesta (**+5,9 pp** en 50–59 y **+6,6 pp** en 60+), por lo que el modelo **sirve para explicar asociaciones, no para tomar decisiones individuales**.
- **Dónde falla más:** en **mujeres de 60+** (`n = 1.436`), la exactitud general es **79,3 %**, pero el *Recall* de ocupadas cae a **6,7 %** (18,7 % reales vs. 4,5 % predichas). En mayores de 75 años ocurre un efecto similar (`2,2 %` en 75–79 y `0,0 %` en 80+).
- La separación entre ocupación **formal e informal** (cotización a pensión) se analiza en el cuaderno de Python, mientras que el tablero interactivo muestra ocupación total.

## Estructura del repositorio

- `index.html`: tablero interactivo en 3 pestañas (*Factores clave*, *Barreras y situación*, *Modelo y límites*) con los 20.480 registros y las tablas v4 integradas.
- `Proyecto_Final_Senior_Economia_Plateada_v4.ipynb`: cuaderno completo de limpieza, análisis exploratorio, pruebas de robustez y modelado (126 celdas, sin credenciales expuestas).
- `Datos_Dashboard_Economia_Plateada.xlsx`: libro limpio con 8 hojas (`Leeme`, `Personas`, `Tasas_Factores`, `Brechas_Factores`, `Modelo_Metricas`, `Modelo_OddsRatios`, `Modelo_Importancia`, `Modelo_DondeFalla`).
- `Proyecto_Final_Senior_ClaudiaSuarez.pbix`: archivo de Power BI Desktop.
- `Economía Plateada 50+ · TechaPY.pptx`: presentación ejecutiva final (9 diapositivas).

## Herramientas utilizadas

Python (`pandas`, `scikit-learn`, `openpyxl`), Power BI Desktop, Excel, HTML/CSS/JavaScript puro (sin dependencias externas de visualización) y GitHub Pages.
