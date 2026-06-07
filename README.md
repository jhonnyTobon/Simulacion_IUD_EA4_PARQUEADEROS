# 🏬 Simulación de Centro Comercial Supercentro

Este proyecto implementa una **simulación de colas M/M/1** en un centro comercial con múltiples cajeros, utilizando Python.  
El objetivo es analizar métricas de servicio, tiempos de espera y proponer estrategias de mejora en la atención al cliente.

---

## 📌 Características principales

- Simulación con **30 réplicas** y **3000 clientes por réplica**.
- **3 cajeros** en el escenario base.
- Diferentes **tipos de usuarios**:
  - Rápido
  - Normal
  - Lento
  - Muy Lento
- Algoritmo de asignación de clientes al **cajero con menor cola**.
- Eliminación del **estado transitorio** (primer 10% de clientes).
- Análisis estadístico con intervalos de confianza.
- Comparación de **estrategias de mejora**:
  - Agregar un cajero adicional.
  - Cajero express.
  - Cajeros especializados.

---

## ⚙️ Tecnologías utilizadas

- **Python 3**
- `numpy`
- `pandas`
- `matplotlib`
- `scipy.stats`
- `seaborn`

---

## 📊 Resultados principales

### 1. Análisis de cajeros
- Se calculan medias, desviaciones estándar e intervalos de confianza.
- Identificación del cajero con **menor y mayor tiempo promedio de servicio**.

### 2. Distribución de usuarios
- Porcentaje de cada tipo de usuario atendido por cajero.
- Cantidad absoluta de usuarios por tipo.

### 3. Estrategias de mejora
Comparación de escenarios:

| Estrategia                | Tiempo de espera (min) | Utilización (%) | Mejora en espera |
|----------------------------|------------------------|-----------------|------------------|
| Actual (3 cajeros)        | X.XX                   | YY.Y%           | 0%               |
| 4 cajeros                 | X.XX                   | YY.Y%           | +AA.A%           |
| 3 cajeros + Express       | X.XX                   | YY.Y%           | +BB.B%           |
| 3 cajeros especializados  | X.XX                   | YY.Y%           | +CC.C%           |

> ✅ La estrategia recomendada es la que logra la mayor reducción en tiempos de espera.

### 4. Estado transitorio
- Se descarta el 10% inicial de clientes para estabilizar métricas.
- Comparación de promedios **antes y después** de eliminar el transitorio.

---

## 📈 Visualizaciones

El código genera gráficos que muestran:

- Distribución de tipos de usuario por cajero.
- Comparación de tiempos de espera entre estrategias.
- Evolución del tiempo de servicio con y sin transitorio.

---


