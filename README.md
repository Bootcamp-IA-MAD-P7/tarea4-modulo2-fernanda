# Modelos Ensemble en Machine Learning supervisado

Este proyecto responde la Parte 1 de la consigna `Refactor Módulos - IA.pdf` mediante el notebook `modelos_ensemble_aprendizaje.ipynb`.

## Cobertura de la consigna

- Define qué es un ensemble, su propósito y el papel de la diversidad de errores.
- Explica Bagging frente a Boosting e incluye algoritmos representativos.
- Explica Stacking y su diferencia frente a Bagging, Boosting y Voting.
- Relaciona ensembles, sesgo, varianza, sobreajuste y generalización.
- Describe mecanismo, ventajas y casos de uso de AdaBoost, Gradient Boosting, XGBoost, LightGBM, CatBoost, Voting Classifier y Stacking Classifier.
- Incluye ejemplos ejecutables, fronteras de decisión, métricas y una comparación final sobre el mismo conjunto de prueba.

## Instalación

Desde PowerShell, situado en la carpeta del proyecto:

```powershell
Set-Location 'C:\Users\Coder\Factoria\tarea-modelos-ensembles'
& '.venv312\Scripts\python.exe' -m pip install -r requirements_ensemble.txt
```

El entorno `.venv312` se creó con Python 3.12 porque el `.venv` original contenía un launcher de Python que no podía ejecutarse en este equipo.

## Abrir y revisar en JupyterLab

```powershell
Set-Location 'C:\Users\Coder\Factoria\tarea-modelos-ensembles'
& '.venv312\Scripts\jupyter.exe' lab
```

Luego abrir `modelos_ensemble_aprendizaje.ipynb` y usar **Kernel > Restart Kernel and Run All Cells**.

Alternativa con la interfaz clásica:

```powershell
& '.venv312\Scripts\jupyter.exe' notebook
```

## Validación completa desde PowerShell

Este comando ejecuta todas las celdas y genera una copia con salidas:

```powershell
& '.venv312\Scripts\jupyter.exe' nbconvert --to notebook --execute `
  'modelos_ensemble_aprendizaje.ipynb' `
  --output 'modelos_ensemble_aprendizaje_ejecutado.ipynb' `
  --ExecutePreprocessor.timeout=300
```

La ejecución debe terminar con `Writing ... modelos_ensemble_aprendizaje_ejecutado.ipynb` y sin celdas con error.

## Archivos principales

- `modelos_ensemble_aprendizaje.ipynb`: entrega editable y ejecutable.
- `requirements_ensemble.txt`: dependencias científicas, los tres algoritmos solicitados y JupyterLab.
- `modelos_ensemble_aprendizaje_ejecutado.ipynb`: copia validada con resultados, generada al ejecutar el comando anterior.
