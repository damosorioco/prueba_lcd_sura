Versión de python usada: 3.9.13

| Librería | Uso |
|---|---|
| pandas, numpy | Carga, preparación de datos y bootstrap |
| statsmodels | Prueba z e intervalos de confianza para proporciones |
| scikit-learn | Regresión logística, imputación, escalado, AUC y Brier |
| lightgbm | Modelo de fuga nuevo |
| matplotlib | Gráficas |
| jupyter, ipykernel, ipython | Ejecución de los notebooks |

## Ejecución
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
Abrir los notebooks desde `2. NOTEBOOKS_SCRIPTS` y ejecutarlos completos, en este orden:
1. `00_exploracion_datos.ipynb`
2. `01_venta_cruzada.ipynb`
3. `21_validaciones_modelo_actual.ipynb`
4. `22_modelo_fuga_nuevo.ipynb`
5. `31_pqrs_clasificaciones.ipynb`

Las rutas son relativas, los datos se leen de `1. DATA` y la semilla es 42.
La muestra de PQRS ya está etiquetada en `4. RESULTS/muestra_pqrs_etiquetar.csv`.