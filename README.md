# Taller 02 — Árboles de Decisión, Random Forest, XGBoost y Ensemble Models

**Maestría en Aprendizaje de Máquina** · Taller 2

Predicción de enfermedad cardíaca mediante técnicas de clasificación supervisada y modelos ensemble avanzados.

## Dataset
Heart Failure Prediction — [Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)  
918 pacientes · 11 características clínicas · Variable objetivo: `HeartDisease` (binaria)

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Decision_Trees_RF_XGBoost_ORIGINAL.ipynb` | Notebook original del taller |
| `Decision_Trees_RF_XGBoost_COMPLETADO.ipynb` | Notebook completado con comentarios en español y las 8 actividades resueltas |
| `informe_taller.html` | Informe técnico detallado (abrir en navegador o imprimir como PDF) |

## Modelos implementados

- **Árbol de Decisión** — exploración de `min_samples_split` y `max_depth`
- **Random Forest** — 100 árboles, análisis de importancia de características
- **XGBoost** — early stopping + optimización con GridSearchCV
- **Stacked Ensemble** — KNN + Regresión Logística + Árbol → meta-learner LR
- **Weighted Ensemble** — MLP (0.75) + KNN (0.25)
- **Voting Ensemble** — Hard Voting vs. Soft Voting
- **AutoGluon** — AutoML tabular
- **Bagging (20 SVMs)** — BaggingClassifier con kernel RBF

## Resultados (Accuracy en conjunto de prueba)

| Modelo | Accuracy |
|---|---|
| AutoGluon (mejor) | ~0.920 |
| XGBoost + GridSearch | ~0.890 |
| Bagging 20 SVMs | ~0.885 |
| Random Forest | ~0.880 |
| Stacked Ensemble | ~0.880 |
| Soft Voting | ~0.880 |
| Árbol de Decisión | ~0.842 |

## Tecnologías
`Python 3` · `Scikit-learn` · `XGBoost` · `AutoGluon` · `TabPFN` · `Pandas` · `Matplotlib`

---
*Nancy Altamirano — Maestría en Aprendizaje de Máquina 2026*
