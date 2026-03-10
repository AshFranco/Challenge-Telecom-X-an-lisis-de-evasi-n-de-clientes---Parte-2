# 🤖 TelecomX — Parte 2: Prediciendo la Evasión de Clientes

> Construcción de modelos de Machine Learning para predecir qué clientes tienen mayor riesgo de abandonar Telecom X, con conclusiones estratégicas accionables.

---

## 📌 Propósito

Este proyecto es la continuación del análisis exploratorio de la Parte 1. Como científico/a de datos, el objetivo es:

- Preparar los datos limpios para modelado predictivo.
- Construir y comparar 3 modelos de clasificación.
- Identificar las variables que más influyen en el churn.
- Entregar recomendaciones estratégicas basadas en datos.

---

## 🗂️ Estructura del Proyecto

```
TelecomX-Parte2/
│
├── TelecomX_Parte2_ML.ipynb     # Notebook principal con modelos y análisis
├── datos_tratados.csv           # Dataset limpio proveniente de la Parte 1
├── predicciones_churn.csv       # Predicciones del mejor modelo (Random Forest)
└── README.md                    # Este archivo
```

---

## 🔧 Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| Python 3 | Lenguaje principal |
| Pandas / NumPy | Manipulación de datos |
| Scikit-learn | Modelos ML y métricas |
| Matplotlib / Seaborn | Visualizaciones |

---

## 🤖 Modelos Entrenados

| Modelo | Descripción |
|---|---|
| **Regresión Logística** | Modelo lineal baseline, interpretable |
| **Árbol de Decisión** | Modelo no lineal, fácil de visualizar |
| **Random Forest** | Ensamble de árboles, mayor robustez ✅ Recomendado |

Todos los modelos usan `class_weight='balanced'` para manejar el desbalance de clases (73.5% No Churn vs 26.5% Churn).

---

## 📊 Proceso

### 1. Preparación de datos
- Eliminación de columnas irrelevantes (`customerID`, `DailyCharges`)
- Verificación del desbalance de clases
- Codificación de variables categóricas con `LabelEncoder`
- División train/test 80-20 con `stratify`
- Normalización con `StandardScaler` (solo para Regresión Logística)

### 2. Análisis de correlación
- Identificación de variables más correlacionadas con Churn
- Selección de features relevantes

### 3. Entrenamiento y evaluación
- Métricas: Precisión, Recall, F1-Score, ROC-AUC
- Visualización: Matriz de confusión + Curva ROC por modelo
- Comparación final de los 3 modelos

### 4. Análisis de importancia de variables
- Coeficientes de Regresión Logística
- Feature importance de Árbol de Decisión y Random Forest
- Gráfico de consenso entre modelos

---

## 🔑 Variables Más Importantes

1. **tenure** — Tiempo de permanencia del cliente
2. **Contract** — Tipo de contrato
3. **MonthlyCharges** — Cargo mensual
4. **TotalCharges** — Total acumulado
5. **InternetService** — Tipo de internet

---

## 👤 Perfil de Alto Riesgo

Cliente con mayor probabilidad de churn:
- Contrato mes a mes
- Internet de fibra óptica
- Menos de 12 meses de antigüedad
- Pago por cheque electrónico
- Sin servicios adicionales

---

## ▶️ Instrucciones de Ejecución

1. Asegúrate de tener el archivo `datos_tratados.csv` (generado en la Parte 1)
2. Abre el notebook en Google Colab:
```bash
jupyter notebook TelecomX_Parte2_ML.ipynb
```
3. Ejecuta todas las celdas en orden
4. Al finalizar se genera `predicciones_churn.csv` con la probabilidad de churn por cliente

---

## 📈 Resultado del Mejor Modelo

El **Random Forest** obtuvo el mejor desempeño con un **ROC-AUC > 0.84**, siendo el modelo recomendado para implementación en producción.

---

*📅 2024 | TelecomX Challenge Parte 2 — Alura LATAM*
