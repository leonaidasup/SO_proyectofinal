# Predicción asimétrica de la demanda diaria de recursos por usuario en un clúster de Google

Proyecto final del curso **Sistemas Operativos y Laboratorio**, Facultad de Ingeniería, Universidad de Antioquia.

**Autor:** Leonardo Jose Amaris Dominguez

## Descripción

Un planificador de clúster tiene que decidir cada día cuántos recursos reservar para cada usuario. Si reserva poco, las tareas no caben; si reserva mucho, se desperdician máquinas.

Este proyecto adapta el promedio exponencial que usa el planificador SJF para estimar la próxima ráfaga de CPU y lo vuelve **asimétrico**: sube rápido ante los picos y baja despacio. Un solo parámetro, `a`, controla qué tan conservadora es la reserva.

El predictor se evalúa con 20 usuarios reales de la traza pública de Google de 2019 (celda *a*), frente a hasta ocho métodos de referencia. La evaluación usa partición temporal entre calibración y prueba, pruebas de Friedman y Wilcoxon con corrección de Holm, e intervalos de confianza por bootstrap.

El informe completo está en `informe/`.

## Estructura del repositorio

```
.
├── README.md
├── requirements.txt
├── Cluster_Prediction.ipynb        # todo el código: exploración, experimentos y figuras
├── datos_multiusuario.parquet      # datos agregados de los 20 usuarios (evita consultar BigQuery)
├── resultados/                     # tablas (CSV, Excel, LaTeX) y figuras generadas
└── informe/                        # informe en PDF (formato IEEE)
```

## Requisitos del sistema

- **Python 3.10 o superior.** El proyecto se ejecutó con Python 3.13 en Google Colab.
- **Memoria:** 4 GB de RAM son suficientes para la parte experimental.
- **Conexión a internet:** para instalar las dependencias y, si se quiere, consultar los datos originales en BigQuery.
- **Cuenta de Google Cloud con un proyecto que tenga BigQuery activo:** solo para la Parte 1 (ver más abajo). La capa gratuita de BigQuery incluye 1 TB de consultas al mes.

Dependencias principales: `numpy`, `pandas`, `scipy`, `matplotlib`, `pyarrow`, `openpyxl`, `jinja2` y `google-cloud-bigquery`. Las versiones están en `requirements.txt`.

## Cómo ejecutar

El notebook tiene dos partes:

| Parte | Celdas | Necesita BigQuery | Descripción |
|---|---|---|---|
| 1. Exploración | desde el inicio hasta antes de "Diseño experimental y análisis estadístico" | **Sí** (cada consulta lee unos 300 GB) | Consumo del clúster y prototipo del predictor con un usuario |
| 2. Experimentos | desde "Configuración del experimento" hasta el final | **No**, si está `datos_multiusuario.parquet` | Experimento principal, robustez, sensibilidad y experimento ampliado |

Para reproducir los resultados del informe basta con la **Parte 2**, que corre en pocos minutos sin conexión a BigQuery.

### Opción A: Google Colab (recomendada)

1. Abra `Cluster_Prediction.ipynb` en [Google Colab](https://colab.research.google.com/) (*Archivo → Subir notebook*).
2. En el panel de archivos de la izquierda, suba `datos_multiusuario.parquet` a `/content`.
3. Ejecute la celda **"Configuración del experimento"** y todas las siguientes (*Entorno de ejecución → Ejecutar después*).
4. Los resultados quedan en la carpeta `resultados/` y comprimidos en `resultados.zip`.

Colab ya trae todas las dependencias.

### Opción B: ejecución local

```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
python -m venv venv
source venv/bin/activate          # en Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Cluster_Prediction.ipynb
```

Luego ejecute desde la celda **"Configuración del experimento"** hasta el final. El archivo `datos_multiusuario.parquet` debe estar en la misma carpeta que el notebook.

### Volver a descargar los datos desde BigQuery (opcional)

Solo es necesario para la Parte 1 o para regenerar el parquet desde cero.

1. Cree un proyecto en [Google Cloud](https://console.cloud.google.com/) y active la API de BigQuery.
2. En la primera celda del notebook, reemplace `cluster-trace-511217` por el ID de su proyecto.
3. Autenticación:
   - **En Colab:** la primera celda abre la ventana de autorización de Google.
   - **En local:** instale el [Google Cloud CLI](https://cloud.google.com/sdk/docs/install), ejecute `gcloud auth application-default login` y, en la primera celda, borre las dos líneas de `google.colab` (el `import` y la autenticación).
4. Para regenerar el parquet, borre o renombre `datos_multiusuario.parquet` y ejecute la primera celda, la de **"Configuración del experimento"** y la de **"Datos de varios usuarios en una sola consulta"**.
   - Antes de lanzar la consulta, la celda muestra cuántos GB va a leer (unos 304 GB).
   - Si la consulta supera `LIMITE_GB`, la celda se detiene.

> **Costo:** cada consulta sobre la traza lee alrededor de 300 GB. La Parte 1 completa puede superar la capa gratuita mensual de 1 TB. Revise siempre el tamaño estimado antes de ejecutar.

## Resultados generados

Al ejecutar la Parte 2 se crean en `resultados/`:

- `resultados_experimento_ampliado.xlsx`: las tablas del experimento ampliado, una por hoja.
- `tabla_medianas_ic95.csv`, `pruebas_costo.csv`, `sensibilidad_costo_falta.csv`, `robustez_m_k.csv`: experimento principal.
- `*.tex`: tablas listas para LaTeX.
- `fig_compromiso.png`, `fig_costo_boxplot.png`, `amp_fig_ranking.png`, `amp_fig_veredictos.png`: figuras a 300 ppp.

Los parámetros del experimento principal están en una sola celda (el ampliado define los suyos aparte) y el bootstrap usa la semilla fija `SEED = 42`.

## Datos

Se usa la traza [Google cluster-usage traces v3](https://github.com/google/cluster-data) (2019), celda *a*, publicada por Google bajo la licencia CC-BY. Los identificadores de usuario vienen anonimizados por Google.
