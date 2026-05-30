# Simulación Bancaria — Banco de Colombia

Simulación de eventos discretos con modelo **M/M/1** para evaluar el desempeño de los cajeros del banco. Implementada en un Jupyter Notebook con Python.

---

## Requisitos

- Python 3.9 o superior
- Entorno virtual ubicado en `../simulacion/.venv`

### Dependencias

| Paquete | Uso |
|---|---|
| `numpy` | Generación de números aleatorios y cálculos estadísticos |
| `pandas` | Manejo de tablas y DataFrames |
| `matplotlib` | Gráficas de resultados |
| `seaborn` | Heatmap de usuarios por réplica |
| `scipy` | Estadísticas adicionales |

---

## Configuración del entorno

### 1. Activar el entorno virtual

Desde la terminal, estando en cualquier ubicación del proyecto:

```bash
source /Users/samuel_rosero/Documents/personal/universidad/simulacion/.venv/bin/activate
```

Verifica que el entorno está activo — el prompt del terminal debe mostrar `(.venv)` al inicio.

### 2. Instalar dependencias (solo la primera vez)

Si el entorno virtual es nuevo o faltan paquetes:

```bash
pip install numpy pandas matplotlib seaborn scipy nbformat
```

### 3. Abrir Jupyter

```bash
cd /Users/samuel_rosero/Documents/personal/universidad/simulacion/problema_bancario
jupyter notebook simulacion_bancaria.ipynb
```

O con Jupyter Lab:

```bash
jupyter lab simulacion_bancaria.ipynb
```

---

## Ejecución del notebook

> **Importante:** las celdas deben ejecutarse **en orden de arriba hacia abajo**. Las celdas posteriores dependen de variables definidas en celdas anteriores.

### Opción A — Ejecutar celda por celda (recomendado para explorar)

1. Abre el notebook en Jupyter.
2. Selecciona la primera celda.
3. Presiona `Shift + Enter` para ejecutar y avanzar a la siguiente.
4. Repite hasta llegar al resumen final.

### Opción B — Ejecutar todo de una vez

En el menú de Jupyter: **Kernel → Restart & Run All**

O desde la terminal (sin abrir el navegador):

```bash
source /Users/samuel_rosero/Documents/personal/universidad/simulacion/.venv/bin/activate
cd /Users/samuel_rosero/Documents/personal/universidad/simulacion/problema_bancario
jupyter nbconvert --to notebook --execute simulacion_bancaria.ipynb --output simulacion_bancaria.ipynb
```

---

## Estructura del notebook

El notebook tiene **9 secciones** que se deben ejecutar en el siguiente orden:

| # | Sección | Descripción |
|---|---|---|
| 1 | **Importaciones** | Carga de librerías |
| 2 | **Parámetros del modelo** | Tipos de usuario, probabilidades, tasas de llegada y servicio |
| 3 | **Función de simulación** | Lógica DES M/M/1 + ejecución de 10 réplicas × 3 escenarios |
| 4 | **Consolidación** | Construcción de DataFrames `df_caj` y `df_tipos` |
| 5 | **Punto 1** | Cajero con menor y mayor tiempo promedio de atención |
| 6 | **Punto 2** | Promedio de usuarios de cada tipo en todos los cajeros |
| 7 | **Punto 3** | Total de usuarios por tipo por réplica; réplica con menos usuarios |
| 8 | **Punto 4** | Análisis de si se necesita un cajero adicional |
| 9 | **Punto 5** | Comparación de escenarios y recomendación de distribución de cajeros |
| 10 | **Resumen** | Tabla consolidada con todos los resultados |

---

## Parámetros modificables

Los siguientes parámetros se encuentran al inicio de la **sección 2** y pueden ajustarse según necesidad:

```python
SIM_TIME   = 480   # Duración de la jornada en minutos (8 horas)
N_REPLICAS = 10    # Número de réplicas a ejecutar
BASE_SEED  = 2024  # Semilla base para reproducibilidad
```

Para cambiar el número de réplicas, por ejemplo a 20:

```python
N_REPLICAS = 20
```

Luego vuelve a ejecutar todo el notebook con **Kernel → Restart & Run All**.

---

## Resultados esperados

Al finalizar la ejecución, el notebook muestra:

- **Tablas** con estadísticas por cajero y por tipo de usuario
- **Boxplots** de tiempos de atención y espera por cajero
- **Gráfica de barras** de usuarios promedio por tipo
- **Heatmap** de usuarios por tipo y réplica
- **Gráfica de líneas** de la evolución del tiempo de espera por réplica
- **Gráficas comparativas** entre los tres escenarios de distribución de cajeros
- **Resumen ejecutivo** con la respuesta a los 5 puntos del problema

### Valores de referencia (10 réplicas, semilla 2024)

| Indicador | Valor |
|---|---|
| Usuarios promedio por día | ~200 |
| Tiempo medio de servicio ponderado | 3.198 min |
| Utilización ρ por cajero (mixto) | 0.44 (44%) |
| Wq analítico (espera en cola) | 2.56 min |
| Réplica con menor demanda | Réplica 8 (161 usuarios) |
| Configuración recomendada | Mixto — 3 cajeros |

---

## Archivos del proyecto

```
problema_bancario/
├── simulacion_bancaria.ipynb     ← Notebook principal (este archivo)
├── tabla1.png                    ← Tabla de tiempos de llegada y servicio
├── tabla2.png                    ← Tabla de probabilidades por tipo
```

---

## Solución de problemas

**`ModuleNotFoundError`** — alguna librería no está instalada:
```bash
pip install numpy pandas matplotlib seaborn scipy
```

**`display` no reconocido** — el kernel no es el del entorno virtual. En Jupyter, ve a **Kernel → Change Kernel** y selecciona el entorno correcto.

**Las celdas de resultados muestran error** — probablemente se ejecutó una celda de análisis antes de la de simulación. Reinicia con **Kernel → Restart & Run All**.
