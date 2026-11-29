# Predicción del valor de la vivienda en California con árboles de decisión

Proyecto 3 del curso **Laboratorio de Aprendizaje Estadístico** (ITESO).
Juan Pablo Moran y Fernando González.

Se predice el valor mediano de la vivienda de 20,433 zonas de California (censo de 1990) con un **Random Forest** y un **XGBoost**. Los hiperparámetros de cada modelo se optimizan con optimización bayesiana (proceso gaussiano) y los modelos se comparan contra un árbol de decisión simple con validación cruzada de 10 folds.

## Contenido

- **Notebook:** [P03_Arboles.ipynb](P03_Arboles.ipynb)
- **Dataset:** [housing.csv](housing.csv), California Housing Prices (Pace y Barry, 1997; disponible en [Kaggle](https://www.kaggle.com/datasets/camnugent/california-housing-prices))
- **Diagrama del pipeline:** [pipeline.png](pipeline.png)

## Cómo correrlo

```
pip install pandas numpy matplotlib scikit-learn xgboost
jupyter notebook P03_Arboles.ipynb
```
