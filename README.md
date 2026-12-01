[readme_de_la_simulaci_n_aetherdc_os.md](https://github.com/user-attachments/files/35655216/readme_de_la_simulaci_n_aetherdc_os.md)
# Simulaci-n-AetherDC-OS
Esta es una simulación de un prototipo para un sistema operativo de un centro de datos, del proyecto final de la UNED de la materia Sistemas Operativos.
# Simulación Comparativa: SO Tradicional vs. AetherDC-OS

**Asignatura:** 00881 – Sistemas Operativos I (III Cuatrimestre 2026)  
**Institución:** Universidad Estatal a Distancia (UNED)  
**Proyecto:** Diseño de un Sistema Operativo Inteligente para un Entorno Especializado (Centros de Datos)

---

## Descripción general

Este script en Python modela y compara el comportamiento operativo de un **Sistema Operativo Tradicional (reactivo)** frente a la propuesta **AetherDC-OS (predictivo, consciente de energía y temperatura)** durante **60 segundos** de operación continua en un servidor físico individual (*single node*) de un centro de datos.

El perfil de carga simulado incluye tráfico base fluctuante y dos ráfagas súbitas de demanda:
* **Pico 1 (segundos 15 a 25):** Ráfaga de tráfico concurrente con efecto de «vecino ruidoso» (*noisy neighbor*).
* **Pico 2 (segundos 40 a 48):** Carga intensiva de inferencia computacional.

La simulación evalúa cómo la coordinación predictiva entre los módulos **NeuroSched** (CPU/NUMA/caché) y **EcoGovernor** (DVFS y estados de reposo) impacta directamente cuatro métricas críticas:
1. **Latencia de cola (ms)** y cumplimiento del acuerdo de nivel de servicio (**SLA $\le 50\text{ ms}$**).
2. **Consumo eléctrico (Watts).**
3. **Temperatura del procesador (°C)** frente al umbral de estrangulamiento térmico (**$82\text{ °C}$**).
4. **Cantidad de incumplimientos de SLA.**

---

## Requisitos previos

* **Python 3.8** o superior.
* Librería **`matplotlib`** para la generación de gráficos.

---

## Instalación y ejecución

1. Abrir una terminal en la carpeta del proyecto e instalar la dependencia requerida:
   ```bash
   pip install matplotlib
   ```
   *(En Windows, si `pip` no está en el PATH, utilizar `py -m pip install matplotlib`.)*

2. Ejecutar el script de simulación:
   ```bash
   python simulacion_aetherdc.py
   ```
   *(O bien `py simulacion_aetherdc.py` en Windows.)*

---

## Reproducibilidad y parámetros del modelo

El script utiliza una semilla aleatoria fija (`random.seed(42)`) para garantizar que los resultados numéricos y los gráficos sean 100 % reproducibles en cualquier equipo.

| Parámetro | Valor | Descripción |
| :--- | :--- | :--- |
| `TIEMPO` | `60` s | Duración total de la ventana simulada. |
| `UMBRAL_SLA_MS` | `50.0` ms | Límite máximo de latencia permitido por el SLA. |
| Umbral térmico | `82.0` °C | Temperatura a partir de la cual se activa el *thermal throttling*. |
| Horizonte predictivo | `+2` s | Anticipación del predictor de demanda de AetherDC-OS. |

---

## Salidas generadas

Al finalizar la ejecución, el programa produce dos salidas:

1. **Resumen en consola:** Una tabla comparativa con los promedios de latencia, consumo en Watts, temperatura máxima, total de incumplimientos de SLA y porcentajes de mejora.
2. **Gráfico comparativo (`resultados_aetherdc.png`):** Imagen en alta resolución (300 DPI) dividida en tres paneles (Latencia, Potencia y Temperatura), lista para integrarse en la documentación del proyecto.

---

## Estructura de archivos

```text
Simulación AetherDC-OS/
├── simulacion_aetherdc.py    # Código fuente de la simulación
├── resultados_aetherdc.png   # Gráfico generado automáticamente tras la ejecución
└── README.md                 # Documentación de uso y parámetros del modelo
```
