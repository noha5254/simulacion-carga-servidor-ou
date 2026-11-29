# 📊 Simulación de la Carga de un Servidor Web mediante Procesos Estocásticos

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1soEzMrYi0W31nflkM8z0J92dSyfAk4Ag?usp=sharing)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Modelo](https://img.shields.io/badge/Modelo-Ornstein--Uhlenbeck-orange)
![Método](https://img.shields.io/badge/Simulación-Euler--Maruyama%20%7C%20Monte%20Carlo-green)

---

## 📌 Descripción del Proyecto

En las infraestructuras modernas de computación en la nube y servicios web, la carga computacional de un servidor (uso de CPU, memoria o volumen de peticiones concurrentes) no evoluciona de manera determinista. Por el contrario, está sujeta a fluctuaciones aleatorias provocadas por ráfagas repentinas de tráfico, variabilidad en los tiempos de respuesta y mecanismos automáticos de balanceo o liberación de recursos.

Este proyecto modela, simula y analiza el comportamiento dinámico de la carga de un servidor web a lo largo del tiempo utilizando **Procesos Estocásticos en tiempo continuo**, específicamente el **Proceso de Ornstein-Uhlenbeck (OU)**. A través de simulación numérica y experimentos de Monte Carlo en Python, se evalúa la estabilidad del sistema, su convergencia al estado estacionario y la probabilidad de superar umbrales críticos de saturación.

---

## 🚀 Acceso Directo al Cuaderno Interactivo

Puedes explorar el código completo, modificar los parámetros del servidor y ejecutar todas las simulaciones directamente en la nube sin necesidad de instalar dependencias locales haciendo clic en el siguiente botón:

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1soEzMrYi0W31nflkM8z0J92dSyfAk4Ag?usp=sharing)

---

## 🧮 Fundamento Matemático

### 1. Proceso de Ornstein-Uhlenbeck (OU)
La evolución temporal de la carga del servidor web, denotada como $X_t$, se modela mediante la siguiente **Ecuación Diferencial Estocástica (EDE)** de reversión a la media:

$$dX_t = \theta (\mu - X_t)\,dt + \sigma\,dW_t$$

Donde cada parámetro tiene una interpretación física y operativa directa dentro del servidor:

| Parámetro / Variable | Interpretación en el Servidor Web | Dominio |
| :--- | :--- | :--- |
| $X_t$ | Nivel instantáneo de carga del servidor en el tiempo $t$ (porcentaje de utilización o carga normalizada). | $X_t \in \mathbb{R}$ |
| $X_0$ | Carga inicial del servidor al comenzar la ventana de observación ($t = 0$). | $X_0 \ge 0$ |
| $\mu$ | **Carga media de equilibrio:** nivel nominal de operación al que tiende el servidor en condiciones normales. | $\mu > 0$ |
| $\theta$ | **Tasa de reversión a la media:** velocidad con la que el servidor absorbe picos de demanda, libera hilos y retorna al equilibrio $\mu$. | $\theta > 0$ |
| $\sigma$ | **Volatilidad del tráfico:** intensidad del ruido aleatorio generado por la llegada impredecible de peticiones HTTP y ráfagas de usuarios. | $\sigma > 0$ |
| $W_t$ | **Proceso de Wiener** (Movimiento Browniano estándar) con incrementos independientes $dW_t \sim \mathcal{N}(0, dt)$. | $t \ge 0$ |

### 2. Propiedades Analíticas y Estado Estacionario
A partir de la solución exacta de la EDE mediante el lema de Itô, se obtienen los momentos teóricos que permiten validar las simulaciones:

* **Valor esperado en el tiempo $t$:**
  $$\mathbb{E}[X_t] = X_0 e^{-\theta t} + \mu \left(1 - e^{-\theta t}\right)$$

* **Varianza en el tiempo $t$:**
  $$\text{Var}(X_t) = \frac{\sigma^2}{2\theta} \left(1 - e^{-2\theta t}\right)$$

* **Distribución estacionaria ($t \to \infty$):**
  $$X_\infty \sim \mathcal{N}\left(\mu,\; \frac{\sigma^2}{2\theta}\right)$$

---

## ⚙️ Esquema Numérico y Simulación

Para aproximar las trayectorias continuas del proceso estocástico en un entorno computacional discreto, se implementó el **método de Euler-Maruyama** sobre una partición temporal uniforme con paso $\Delta t$:

$$X_{t + \Delta t} = X_t + \theta(\mu - X_t)\,\Delta t + \sigma \sqrt{\Delta t}\,Z_t, \quad Z_t \sim \mathcal{N}(0, 1)$$

Posteriormente, se aplicó el **método de Monte Carlo** generando $N$ trayectorias estocásticas independientes para estimar métricas empíricas de desempeño y riesgo operativo.

---

## 🛠️ ¿Qué se hizo en todo el proyecto?

El desarrollo del proyecto se estructuró en cinco etapas principales:

1. **Formulación y Parametrización del Problema:**
   * Definición del fenómeno físico de carga en un servidor web como un proceso estocástico continuo con reversión a la media.
   * Selección de escenarios operativos (carga nominal estable, picos iniciales de arranque $X_0 > \mu$, y escenarios de alta volatilidad $\sigma$).
2. **Implementación del Motor de Simulación en Python:**
   * Codificación del generador de incrementos brownianos y del esquema iterativo de **Euler-Maruyama** en Google Colab.
   * Vectorización de operaciones matriciales con `NumPy` para simular simultáneamente cientos o miles de realizaciones estocásticas de forma eficiente.
3. **Experimentación con Monte Carlo y Análisis de Sensibilidad:**
   * Ejecución de múltiples réplicas ($N$ trayectorias) variando los parámetros $\theta$ (capacidad de recuperación del servidor) y $\sigma$ (turbulencia del tráfico entrante).
   * Evaluación del impacto de los parámetros sobre la dispersión de la carga y la estabilidad del sistema.
4. **Validación Teórica vs. Empírica:**
   * Contraste entre la media muestral y la desviación estándar obtenidas de las simulaciones frente a las curvas analíticas exactas $\mathbb{E}[X_t]$ y $\sqrt{\text{Var}(X_t)}$.
   * Verificación de la convergencia de la distribución empírica final hacia la distribución normal estacionaria $\mathcal{N}\left(\mu, \frac{\sigma^2}{2\theta}\right)$.
5. **Análisis de Riesgo (Saturación y SLA) y Visualización:**
   * Cálculo de la probabilidad empírica de que la carga supere un umbral crítico de saturación ($X_t > U_{\text{crit}}$) y análisis de tiempos de permanencia en sobrecarga.
   * Construcción de gráficas comparativas de trayectorias individuales, trayectorias promedio, bandas de confianza ($\mu \pm 2\sigma_{\text{est}}$) e histogramas de densidad.

---

## 📂 Estructura del Repositorio

```text
Proyecto-Estocasticos/
├── notebooks/
│   ├── Simulación de la Carga de un Servidor Web.ipynb   # Cuaderno principal con desarrollo y análisis
│   └── simulacion_carga_servidor_ou.ipynb               # Implementación modular del proceso Ornstein-Uhlenbeck
├── requirements.txt                                     # Dependencias de Python para ejecución local
└── README.md                                            # Documentación general del proyecto
```

---

## 💻 Tecnologías y Librerías Utilizadas

* **Lenguaje:** Python 3
* **Entorno de Ejecución:** Google Colaboratory / Jupyter Notebook
* **Cálculo Numérico y Estocástico:** `NumPy`
* **Estadística y Distribuciones:** `SciPy` (`scipy.stats`)
* **Análisis Tabular:** `Pandas`
* **Visualización de Datos:** `Matplotlib` / `Seaborn`

---

## ▶️ Cómo Ejecutar el Proyecto

### Opción 1: En la nube con Google Colab (Recomendado)
1. Haz clic en el botón **[Abrir en Google Colab](https://colab.research.google.com/drive/1soEzMrYi0W31nflkM8z0J92dSyfAk4Ag?usp=sharing)**.
2. En el menú superior de Colab, selecciona **`Entorno de ejecución` $\to$ `Ejecutar todas`** (o presiona `Ctrl + F9`).

### Opción 2: Ejecución en entorno local
1. Clona este repositorio en tu máquina local:
   ```bash
   git clone https://github.com/tu-usuario/Proyecto-Estocasticos.git
   cd Proyecto-Estocasticos
   ```
2. Crea e inicializa un entorno virtual e instala las librerías necesarias:
   ```bash
   python -m venv venv
   source venv/bin/activate        # En Windows: venv\Scripts\activate
   pip install numpy scipy pandas matplotlib seaborn jupyter
   ```
3. Inicia Jupyter Notebook y abre el archivo correspondiente:
   ```bash
   jupyter notebook
   ```

---

## 📈 Resultados y Conclusiones

* **Efecto estabilizador de $\theta$:** Valores altos de la tasa de reversión $\theta$ reducen drásticamente la varianza estacionaria $\frac{\sigma^2}{2\theta}$, lo que en la práctica equivale a contar con políticas eficientes de auto-escalado y liberación rápida de procesos en el servidor.
* **Impacto de la volatilidad $\sigma$:** Un incremento en $\sigma$ amplía las bandas de fluctuación de la carga y eleva la probabilidad de superar el umbral crítico de saturación, incluso cuando la carga promedio $\mu$ se mantiene en niveles seguros.
* **Fidelidad del método Euler-Maruyama:** Con pasos de discretización $\Delta t$ suficientemente pequeños y un número adecuado de simulaciones de Monte Carlo, los estadísticos muestrales convergen con alta precisión a la solución analítica del proceso de Ornstein-Uhlenbeck.

---

## 👥 Autores

* **Julián Felipe Donoso Hurtado**
* **Natalie Mariño Figueroa**

**Asignatura:** Procesos Estocásticos  
**Institución:** Universidad Distrital Francisco José de Caldas — Facultad de Ingeniería (Ingeniería de Sistemas)  
**Ubicación:** Bogotá D.C., Colombia