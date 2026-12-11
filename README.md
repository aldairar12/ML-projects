# Machine Learning on environmental projects
ML projects to rescue lost records by predicting past data based on other variables 

## Contenido del repositorio

### Carpeta `QMD Palma Central/`
Reconstrucción del caudal medio diario (QMD) de la estación Palma Central (río Sinú, Córdoba, Colombia) para el periodo 2011–2025, a partir de estaciones vecinas.

| Archivo | Qué es |
|---|---|
| `CODIGO VOBO (corregido).ipynb` | Versión final del modelo de aprendizaje automático. Compara Random Forest (RF) y XGBoost (XGB) con validación walk-forward en 3 ventanas temporales, y reporta R², NSE, RMSE, MAE, PBIAS, KGE e IOA en entrenamiento y prueba. Predictores: caudal y nivel de Cotoca Abajo y Sabananueva (con rezago de un día) y precipitación de Chimá, Momil y La Doctrina (1991–2010). |
| `CAUDALES_PROCESOLOC.ipynb` | Método de referencia: correlación de línea orgánica (LOC), para estimar el caudal de Palma Central a partir de Sabananueva y, por separado, de Cotoca Abajo. Calibra la ecuación con el periodo común 1991–2010 y la aplica a 2011–2025. |

### Archivos en la raíz (versiones anteriores, se conservan sin cambios)

| Archivo | Qué es |
|---|---|
| `CODIGO VOBO.ipynb` | Versión anterior del notebook de RF y XGB. |
| `Script_ML.ipynb` | Versión de trabajo anterior del modelo. |
| `VoBo_de_Untitled1.ipynb` | Versión de trabajo anterior del modelo. |
| `ML Script VoBo for QMD using XGB and RF.ipynb` | Archivo vacío. |
