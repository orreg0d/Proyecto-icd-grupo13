# Predicción del Orden Absoluto de Selecciones en la Copa Mundial de la FIFA

**Curso:** IMT2200 — Introducción a la Ciencia de Datos (2026-2) · **Grupo 13**  
**Integrantes:** Juan Pablo Orrego Blamey, Enrique Sepúlveda Banda, Vicente Lara Muñoz, Joaquín Loayza Campos y Felipe Villavicencio Schulz.

## Descripción breve
Este proyecto estudia qué factores observables **antes de que comience una Copa Mundial de la FIFA** permiten anticipar el **orden absoluto final de sus selecciones participantes ($1^\circ$ a $N_t^\circ$)** minimizando la diferencia de posiciones respecto a la realidad, y cómo contrastan esos indicadores previos con las variables tácticas y disciplinarias observadas recién **durante** el torneo.

A partir de cinco bases de datos públicas sobre partidos internacionales desde 1872, ediciones mundialistas, plantillas y alineaciones tácticas, se construye un flujo íntegro y reproducible de limpieza, auditoría de calidad, análisis exploratorio, validación temporal estricta sin fuga de datos (*0% data leakage*) y contraste estadístico de hipótesis.

## Contexto
El fútbol internacional reúne más de un siglo de registros competitivos sobre marcadores, sedes, clasificaciones, plantillas, entrenadores y eventos de partido. Sin embargo, las evaluaciones previas a un Mundial suelen mezclar intuiciones o estadísticas ocurridas dentro del mismo campeonato con la capacidad real de predicción previa.

Integrar el historial internacional completo (`1872–2026`) con los registros oficiales de los Mundiales (`1930–2026`, $23$ ediciones, $N = 537$ participaciones selección–torneo) permite separar con rigor ambos planos: predecir la tabla completa antes del partido inaugural y evaluar por separado las hipótesis tácticas intra-torneo.

## Motivación
Explicar y proyectar qué lugar ocupará cada selección al finalizar un Mundial resulta relevante tanto para analistas deportivos y cuerpos técnicos como para la ciencia de datos aplicada a eventos con muestras históricas acotadas y alta varianza. Más que limitarse a clasificar si un equipo supera una ronda aislada, ordenar toda la tabla del $1^\circ$ al último puesto permite distinguir matices competitivos reales y **proyectar el orden completo de un Mundial que aún no ha comenzado (como la edición de 2030)**.

Todos los resultados se reportan con sus fronteras metodológicas explícitas: las fuentes abiertas presentan distintas ventanas temporales, las unificaciones geopolíticas responden a criterios FIFA documentados y las asociaciones predictivas no implican relaciones causales.

## Audiencia
Este proyecto está orientado a:

- Estudiantes y docentes de ciencia de datos interesados en pipelines reproducibles de validación temporal y *ranking* sin fuga de información.
- Analistas deportivos, cuerpos técnicos y aficionados al fútbol interesados en un enfoque cuantitativo basado en evidencia.

## Pregunta de investigación y definición operacional única
La pregunta central del proyecto es:

> **¿Qué factores conocidos antes del inicio de una Copa Mundial permiten predecir el orden absoluto final de sus selecciones participantes minimizando el error en posiciones, y cómo contrastan estos factores previos con las variables tácticas y disciplinarias observadas dentro del torneo?**

Para cada Mundial $t$ con $N_t$ selecciones clasificadas ($13$ a $48$ equipos entre 1930 y 2026), se define una única meta operacional:

- **Posición final absoluta ($P_{i,t} \in \{1, 2, \dots, N_t\}$):** orden oficial FIFA sin empates ($1^\circ$ campeón, $N_t^\circ$ último lugar), respetando el cuadro de honor oficial ($1^\circ\text{–}4^\circ$) y ordenando del $5^\circ$ al $N_t^\circ$ por fase alcanzada (partidos jugados desde 1986), puntos, diferencia de gol y goles anotados.
- **Desempeño relativo normalizado ($S_{i,t} \in [0, 1]$):**
  $$S_{i,t} = 1 - \frac{P_{i,t} - 1}{N_t - 1}$$
  Al ordenar de mayor a menor los puntajes predichos antes del debut ($\hat{s}_{i,t}$), se induce una permutación estricta $\hat{P}_{i,t} \in \{1, \dots, N_t\}$ cuyo objetivo es **minimizar el error absoluto en puestos $|\hat{P}_{i,t} - P_{i,t}|$** (`MAE_Puestos` y `MAE_Rel_%`).

## Objetivos

### Objetivo general
Construir, auditar y modelar una base histórica integrada de participaciones mundialistas (1930–2026) para predecir sin fuga temporal el orden absoluto final de las selecciones antes de iniciar un Mundial y contrastar empíricamente las hipótesis tácticas planteadas en el proyecto.

### Objetivos específicos
- Auditar la calidad de las cinco fuentes públicas y resolver de forma trazable filas en blanco, partidos duplicados, homologación histórica de selecciones y reglas FIFA de Fair Play y clasificación por fase.
- Explorar patrones históricos ex-ante (localía, fuerza Elo, ciclo previo) e indicadores intra-torneo (ventaja al descanso, tasas goleadoras por partido, esquemas defensivos y rotación).
- Entrenar y comparar progresivamente modelos de predicción del orden absoluto bajo validación temporal expansiva y anidada, evaluando su desempeño en torneos fuera de muestra (`2022` y `2026`) y proyectando un Mundial aún no iniciado (`2030`).
- Contrastar estadísticamente las hipótesis intra-torneo sobre agresividad disciplinaria ($H_1$), formaciones, estabilidad del once y nacionalidad del DT ($H_2$), y ventaja al descanso/solidez defensiva ($H_3$).

## Fuentes de datos públicas
El proyecto integra cinco bases públicas con licencias abiertas:

| Archivo | Autor / Fuente | Licencia | Cobertura | Unidad de observación |
|---|---|---|---|---|
| `results.csv` | `martj42` (Kaggle) | CC0 (Dominio Público) | 1872–2026 (49.945 partidos) | Partido internacional oficial/amistoso |
| `WorldCups.csv` | `abecklas` / Archivo FIFA | Dominio Público | 1930–2014 (20 ediciones) | Edición de la Copa Mundial |
| `WorldCupMatches.csv` | `abecklas` / Archivo FIFA | Dominio Público | 1930–2014 (836 partidos únicos) | Partido mundialista |
| `WorldCupPlayers.csv` | `abecklas` / Archivo FIFA | Dominio Público | 1930–2014 (37.048 registros únicos) | Jugador por partido mundialista |
| `formaciones_reales_statsbomb.csv` | StatsBomb Open Data | CC BY 4.0 abierta | 1958–2022 (294 registros; $N=88$) | Selección por partido con alineación táctica |

## Análisis desarrollado y modelamiento (Entrega 3)
En esta entrega final se ejecuta el flujo completo separando estrictamente la **predicción pre-torneo del orden absoluto (Bloque A)** del **contraste estadístico intra-torneo (Bloque B)**:

1. **Auditoría de calidad y homologación histórica:** eliminación de **3.720 líneas vacías** y **16 partidos duplicados de Brasil 2014** en `WorldCupMatches.csv` (`4.572` $\rightarrow$ **836 partidos únicos**; `37.784` $\rightarrow$ **37.048 registros de jugadores**), descarte documentado de `Edad_Promedio` por ausencia de fechas de nacimiento, descuento explícito de **52 expulsiones por doble amarilla (`RSY`)** que generaban triple conteo desde México 1970, homologación geopolítica manteniendo a `German DR` (1974) separada y reconciliación **425/425 sin discrepancias** en 1930–2014 para extender la serie oficial a **23 Mundiales (1930–2026, $N = 537$)**.
2. **Ingeniería de 12 predictores 100% previos al debut (`fecha < fecha_inicio`, `máx. VIF = 2,94`):** Rating Elo relativo (`Elo_Z_Torneo`) calculado desde 1872 hasta el día previo a cada Mundial, goles a favor y en contra por partido en los 4 años previos, rendimiento y participación en eliminatorias, volumen y efectividad en amistosos (24 meses), mundiales previos disputados, tasa histórica Top 5 suavizada, diferencia de gol histórica en Mundiales, condición de anfitrión y cupos del torneo (`13` a `48`).
3. **Benchmark progresivo de 6 modelos de orden absoluto:** evaluados en **8 Mundiales rodantes (1990–2018, $n = 240$)** con imputación por mediana, escalado y ajuste de hiperparámetros anidado exclusivamente dentro del pasado (`< año t`), bootstrap pareado por torneo (`2.000` réplicas), dos pruebas ciegas fuera de muestra (**Qatar 2022** con 32 equipos y **Mundial 2026** con 48 equipos) y proyección prospectiva del **Mundial 2030**.
4. **Explicabilidad y verificación formal de hipótesis ($H_1\text{–}H_3$):** descomposición mediante **valores SHAP** y efectos estandarizados traducidos a puestos de una tabla de 48 selecciones, junto a regresión cuadrática `OLS HC3` en era oficial de tarjetas ($\ge 1970$) y pruebas no paramétricas (Mann-Whitney U, Kruskal-Wallis, Spearman fijando `Partidos_Jugados = 3` y test exacto de Fisher).

### Resumen de modelos ejecutados (8 Mundiales en validación temporal: 1990–2018, $n = 240$)

| Modelo evaluado (ordenamiento pre-torneo $1^\circ$ a $N_t^\circ$) | MAE Puestos $\downarrow$ [IC 95%] | MAE Rel. $\downarrow$ | RMSE $\downarrow$ | Spearman $\rho$ $\uparrow$ | NDCG@5 $\uparrow$ | Aciertos Top 5 |
|---|---|---|---|---|---|---|
| **Modelo 1: Regresión Ridge L2 ($\alpha = 80$) ★ GANADOR** | **6,07 [5,40–6,78]** | **20,6%** | **8,07** | **0,583** | **0,568** | **57,5%** |
| **Modelo 2: Random Forest (400 árboles)** | 6,22 [5,58–6,91] | 21,2% | 8,18 | 0,573 | 0,483 | 52,5% |
| **Modelo 3: XGBoost regularizado** | 6,28 [5,65–7,02] | 21,3% | 8,33 | 0,562 | 0,495 | 50,0% |
| **Baseline 2: Solo Rating Elo Previo** | 6,31 [5,63–6,98] | 21,5% | 8,29 | 0,554 | 0,447 | 45,0% |
| **Modelo 4: LightGBMRanker (*LambdaMART*)** | 6,59 [5,90–7,34] | 22,3% | 8,75 | 0,522 | 0,504 | 52,5% |
| **Baseline 1: Historial Mundialista («camiseta»)** | 7,83 [7,12–8,57] | 26,6% | 9,80 | 0,390 | 0,518 | 47,5% |

## Conclusiones principales basadas en evidencia
- **La Regresión Ridge L2 minimiza el error del orden absoluto frente a modelos complejos:** modelar el desempeño continuo $S_{i,t} \in [0, 1]$ aprovecha la señal de toda la tabla y logra **`MAE = 6,07 puestos`** (`20,6%` del rango del torneo frente al `33,3%` del azar), **`Spearman = 0,583`** y **`57,5%` de aciertos en el Top 5**, superando al historial puro en el **100,0%** de las réplicas bootstrap ($\Delta\text{MAE} = -1,76$) y al Elo solo en el **89,5%** ($\Delta\text{MAE} = -0,25$). Con ventanas de $230\text{–}457$ equipos, los modelos de árboles no logran superar la generalización del modelo lineal regularizado.
- **Desempeño fuera de muestra (`2022` y `2026`) y proyección de un Mundial no iniciado (`2030`):**
  - En **Qatar 2022 (`32` selecciones, `MAE = 7,56 puestos`, `Spearman = 0,460`)**, anticipa antes del debut a Argentina ($2^\circ$ predicho vs. $1^\circ$ real), Francia ($4^\circ \rightarrow 2^\circ$), Países Bajos ($6^\circ \rightarrow 5^\circ$), Inglaterra ($7^\circ \rightarrow 6^\circ$) y Portugal ($9^\circ \rightarrow 8^\circ$), mientras Alemania ($17^\circ$), Bélgica ($23^\circ$) y Marruecos ($4^\circ$) ilustran la varianza de eliminación directa.
  - En el **Mundial 2026 de 48 selecciones (`MAE = 7,92 puestos`, `MAE_Rel = 16,8%`, `Spearman = 0,745`, `NDCG@5 = 0,674`)**, reduce el error relativo a la mitad del azar y sitúa a **los 4 semifinalistas reales dentro de su Top 7 previo** (Argentina $1^\circ \rightarrow 2^\circ$, España $4^\circ \rightarrow 1^\circ$, Francia $5^\circ \rightarrow 4^\circ$, Inglaterra $7^\circ \rightarrow 3^\circ$).
  - Aplicado al **Mundial 2030 aún no iniciado (`48` cupos)** mediante `predecir_mundial_no_iniciado(...)`, proyecta la tabla completa $1^\circ\text{–}48^\circ$ liderada por **1° Argentina, 2° España, 3° Portugal, 4° Uruguay, 5° Inglaterra, 6° Marruecos, 7° Brasil y 8° Francia**.
- **Fuerza ajustada por rival e historia > porcentajes brutos en eliminatorias:** en escala de 48 selecciones (`+1 DE`), hacen escalar posiciones el **Rating Elo relativo (`+4,26 puestos`, `|SHAP| = 0,0738`)**, **ser anfitrión (`+2,55 puestos por DE`, ~11 puestos al ser sede)**, la **diferencia de gol histórica en Mundiales (`+2,14 puestos`)**, los **mundiales previos (`+2,08 puestos`)** y la **efectividad en amistosos (`+0,92 puestos`)**; una vez controlado el Elo, el porcentaje bruto de puntos en eliminatorias (`0,22 puestos`) casi no mueve la tabla.
- **Verificación estadística de hipótesis intra-torneo (Bloque B):**
  - **$H_1$ (Agresividad óptima en U invertida) — *No confirmada al 5%*:** en la era oficial de tarjetas (`1970–2014`, $n=304$), la regresión cuadrática `OLS HC3` entrega $b_2 = -0,0162$ ($p = 0,0910, R^2 = 0,0224$).
  - **$H_{2a}$ (Superioridad de línea de 4 defensores) — *Refutada*:** en `StatsBomb` ($N=88$, 1958–2022), jugar con línea de 4 (`79,3%` de uso) no supera en posición final a línea de 3 o 5 (Mann-Whitney $p = 0,8320$).
  - **$H_{2b}$ (Estabilidad del once titular) — *Confirmada con efecto moderado*:** fijando exposición idéntica en `Partidos_Jugados = 3` ($n=182$), menor rotación se asocia significativamente con mejor desempeño ($\rho = -0,194, p = 0,0087$).
  - **$H_{2c}$ (Director técnico nacional) — *Asociación histórica confirmada*:** en 1930–2014 ($N=425$), selecciones con DT local alcanzan mayor desempeño mediano (`0,533` vs. `0,419`, Mann-Whitney $p = 0,0043$; Fisher Top 5 $\text{OR} = 2,98, p = 1,57\times 10^{-4}$).
  - **$H_3$ (Ventaja al descanso y defensa) — *Endógena intra-torneo*:** irse en ventaja al descanso (`80,3%` de victorias; $\rho = +0,534$) y recibir pocos goles dentro del Mundial ($\rho = -0,577$) son simultáneos al resultado; su señal previa sin fuga es absorbida por el Rating Elo ($\rho = +0,549$).

## Estructura del repositorio
```text
proyecto-intro/
├── notebook copy.ipynb                        # Notebook principal resumido y ejecutado (20 celdas, Entrega 3)
├── notebook.ipynb                             # Notebook histórico extendido previo (conservado como respaldo)
├── Presentacion_Final_Grupo13_IMT2200.pptx    # Presentación final grabada (14 diapositivas con notas)
├── e3-felipe.pdf                              # Guion individual de exposición (Felipe, láminas 6 a 9)
├── README.md                                  # Documentación general y guía de reproducción
├── requirements.txt                           # Dependencias fijadas para entorno virtual Python
├── figuras_ppt/                               # Figuras en 300 DPI generadas directo desde el notebook
│   ├── fig0_eda_clave_ppt.png
│   ├── fig1_comparacion_modelos_cv.png
│   ├── fig2_calibracion_y_confusion.png
│   ├── fig3_holdout_2022_2026.png
│   ├── fig4_shap_explicabilidad.png
│   └── fig5_hipotesis_tacticas_bloque_b.png
├── Guia_preguntas_bases_de_datos_Mundial (1).docx
├── Guia_preguntas_bases_de_datos_Mundial (1).docx.pdf
└── BaseDatosKike/
    ├── DataCargada.ipynb
    ├── NotebookPreguntas.ipynb
    └── Datos/
        ├── results.csv
        ├── WorldCups.csv
        ├── WorldCupMatches.csv
        ├── WorldCupPlayers.csv
        ├── formaciones_reales_statsbomb.csv
        ├── df_pretorneo_1930_2026.csv
        ├── df_final_integrado.csv
        ├── df_tactico_statsbomb.csv
        └── NuevasVariablesTacticas.ipynb
```

## Dependencias e instalación
El proyecto utiliza Python (`3.11+` / `3.12`) con `polars`, `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `xgboost`, `lightgbm`, `shap`, `matplotlib`, `python-pptx`, `pillow`, `ipykernel`, `nbformat` y `nbclient`.

Desde la raíz del repositorio en Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name proyecto-mundiales --display-name "Python (Mundiales)"
```

## Reproducción paso a paso
1. Ubicarse en la raíz `proyecto-intro` con el entorno virtual `.venv` activado.
2. Abrir **`notebook copy.ipynb`** (versión depurada y autocontenida de **20 celdas**) en VS Code o Jupyter Lab y ejecutar **Restart & Run All** con el kernel del entorno `.venv`.
3. El notebook localiza automáticamente las 5 fuentes originales en `BaseDatosKike/Datos/` (o `Datos/`), verifica con `assert` la ausencia total de fuga temporal (`0% leakage`) y la reconciliación histórica (`425/425`), reproduce todas las tablas y exporta automáticamente en 300 DPI las figuras utilizadas en `Presentacion_Final_Grupo13_IMT2200.pptx` dentro de `figuras_ppt/`.
4. Los notebooks exploratorios iniciales en `BaseDatosKike/` y `notebook.ipynb` permanecen disponibles para consulta del proceso iterativo de las Entregas 1 y 2.

## Supuestos, limitaciones y trabajo futuro
- **Varianza en eliminación directa:** eliminaciones tempranas de selecciones con `6+` participaciones (ej. Alemania o Bélgica en fase de grupos) y definiciones por penales establecen un piso irreductible al error en posiciones para cualquier modelo estrictamente pre-torneo.
- **Cobertura de fuentes abiertas:** `WorldCupMatches.csv` y `WorldCupPlayers.csv` cubren el detalle granular hasta 2014 (y carecen de fechas de nacimiento, por lo que `Edad_Promedio` se descarta sin imputar datos artificiales), mientras `StatsBomb` cubre $N = 88$ selecciones–torneo (100% de 2018 y 2022).
- **Variables no observables en datos públicos gratuitos:** lesiones previas al Mundial, carga física en clubes, cotizaciones de mercado (*Transfermarkt*) y goles esperados (*xG*) pre-torneo representan extensiones naturales junto con la simulación Monte Carlo del cuadro oficial de llaves.

## Integración del equipo a lo largo del proyecto

### Entrega 1: propuesta inicial del proyecto

**Participación en la elaboración del proyecto**

| Componente | Integrante responsable |
|---|---|
| Título y contexto | Juan Pablo Orrego Blamey |
| Motivación | Enrique Sepúlveda Banda |
| Objetivos | Joaquín Loayza Campos |
| Pregunta de investigación | Vicente Lara Muñoz |
| Datos y diseño tentativo | Felipe Villavicencio Schulz |

**Reuniones realizadas**
- 22 de agosto: avance del proyecto.
- 29 de agosto: avance del proyecto.

---

### Entrega 2: video de avance

**Reuniones y actividades realizadas**
- 10 de octubre: reunión de trabajo.
- 13 de octubre: presentación del avance.
- 15 de octubre: presentación del avance.
- 16 de octubre: grabación y edición del video.

**Distribución del trabajo**

| Actividad | Integrante responsable | Estado |
|---|---|---|
| Actualización del problema y la pregunta de investigación | Vicente Lara Muñoz | Realizado |
| Revisión y preparación inicial de los datos | Enrique Sepúlveda Banda | Realizado |
| Análisis exploratorio de datos | Juan Pablo, Joaquín, Felipe, Enrique y Vicente | Realizado |
| Decisiones preliminares y ruta metodológica | Felipe Villavicencio Schulz | Realizado |
| Comunicación visual y narrativa del video | Todo el equipo | Realizado |
| Plan de trabajo para la entrega final | Todo el equipo | Realizado |

**Distribución del análisis exploratorio**
- Juan Pablo: preguntas 1 a 8.
- Joaquín: preguntas 9 a 16.
- Felipe: preguntas 17 a 19.
- Enrique: preguntas 20 y 21.
- Vicente: preguntas 22 y 23.

**Estructura del video (Entrega 2)**

| Sección | Duración aproximada | Integrante responsable |
|---|---|---|
| Introducción | 1 minuto 30 segundos | Vicente Lara Muñoz |
| Datos | 1 minuto | Enrique Sepúlveda Banda |
| Análisis exploratorio de datos | 2 minutos | Juan Pablo y Joaquín |
| Ruta metodológica | 1 minuto 30 segundos | Felipe Villavicencio Schulz |

---

### Entrega 3: código reproducible, presentación (14 diapositivas) y video final

**Distribución del trabajo**

| Componente | Integrante responsable |
|---|---|
| Documentación del repositorio, contexto, pregunta de investigación y cierre | Joaquín Loayza Campos |
| Arquitectura de integración de las 5 fuentes y construcción de matrices en Polars | Enrique Sepúlveda Banda |
| Auditoría de calidad, limpieza de duplicados, homologación y EDA histórico | Vicente Lara Muñoz |
| Modelamiento de orden absoluto, validación temporal sin fuga, SHAP y presentación PPT | Felipe Villavicencio Schulz |
| Interpretación de resultados, verificación de hipótesis, limitaciones y edición de video | Juan Pablo Orrego Blamey |

**Estructura de la presentación final (`Presentacion_Final_Grupo13_IMT2200.pptx` — 14 láminas, 9 min 25 s)**

| Tramo | Láminas | Integrante responsable | Contenido principal |
|---|---|---|---|
| `0:00 – 1:05` | 1 – 2 | Joaquín Loayza | Portada, motivación y pregunta única de orden absoluto ($1^\circ$ a $N_t^\circ$) |
| `1:05 – 1:55` | 3 | Enrique Sepúlveda | Arquitectura e integración reproducible de las 5 fuentes públicas |
| `1:55 – 2:45` | 4 | Vicente Lara | Auditoría de calidad (`836` partidos, `RSY`, orden FIFA por fase, `VIF = 2,94`) |
| `2:45 – 3:35` | 5 | Vicente y Enrique | Hallazgos clave del EDA conectados con los bloques A y B |
| `3:35 – 6:25` | 6 – 9 | Felipe Villavicencio | Diseño sin fuga, familias de modelos, benchmark CV (`Ridge L2`) y predicción `2022`/`2026`/`2030` |
| `6:25 – 8:45` | 10 – 13 | Juan Pablo Orrego | Explicabilidad SHAP en puestos, pruebas Bloque B, síntesis de hipótesis y limitaciones |
| `8:45 – 9:25` | 14 | Joaquín + Cierre | Tres conclusiones en evidencia, contribuciones, reproducibilidad y equipo |

**Reuniones realizadas (Etapa final)**
- 11 de octubre.
- 17 de noviembre.
- 18 de noviembre.
- 25 de noviembre.
- 27 de noviembre: acuerdo final de enfoque en predicción del orden absoluto pre-torneo, simplificación del notebook y estructura del video.
- 30 de noviembre: consolidación final de presentación de 14 diapositivas, revisión de conclusiones y sincronización del repositorio.
