# 🚢 Titanic Survival Prediction – Optuna + LightGBM

Este proyecto utiliza el clásico dataset de **Titanic (Kaggle)** para predecir la probabilidad de supervivencia de los pasajeros del Titanic usando **Machine Learning**.  
El enfoque combina **Optuna** para la optimización de hiperparámetros y **LightGBM** como modelo base, junto con **SMOTE** para balancear las clases.

---

## 🎯 Objetivo

Predecir si un pasajero sobrevivió (`1`) o no (`0`) al hundimiento del Titanic utilizando datos demográficos y de ticket.

---

## ⚙️ Tecnologías utilizadas

- 🐍 **Python 3.10+**
- 📊 **pandas**, **numpy**, **matplotlib**, **seaborn**
- 🤖 **scikit-learn** (para pipeline, métricas y validación cruzada)
- 🌳 **LightGBM** (modelo principal)
- ⚖️ **SMOTE** (`imbalanced-learn`) para balancear datos
- 🎯 **Optuna** para optimización de hiperparámetros

---

## 🚀 Funcionalidades

- Preprocesamiento de variables numéricas y categóricas.  
- Creación de variables derivadas:  
  - `HasCabin`: indica si el pasajero tenía cabina asignada.  
  - `FamilySize`: total de familiares a bordo.  
- Pipeline completo con `ColumnTransformer` y `SMOTE`.
- Búsqueda de hiperparámetros usando **Optuna**.
- Entrenamiento y evaluación del modelo con métricas:  
  - **Accuracy**  
  - **AUC-ROC**  
  - **F1-Score**

---

## 📊 Resultados del modelo

| Métrica | Valor |
|:--|--:|
| **Accuracy** | 0.80 |
| **AUC-ROC** | 0.78 |
| **F1-Score** | 0.73 |

### 🔹 Matriz de confusión

![Confusion Matrix](Matriz.png)

---

## 🧠 Conclusión

El modelo logra un buen equilibrio entre **precisión** y **recuperación**, alcanzando una **AUC-ROC de 0.78** y una **exactitud del 80 %**.  
La optimización con **Optuna** permitió encontrar un conjunto de hiperparámetros más robusto, mejorando el rendimiento respecto a una configuración por defecto.  
Este flujo puede ser fácilmente adaptado a otros conjuntos de datos tabulares.

---

## 📦 Instalación y uso

1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu_usuario/titanic-optuna-lightgbm.git
   cd titanic-optuna-lightgbm

