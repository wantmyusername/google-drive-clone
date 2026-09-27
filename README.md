# Google Drive Clone Toolkit PRO

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wantmyusername/google-drive-clone/blob/main/Drive_Clone_Toolkit_PRO.ipynb)

Herramienta para **Google Colab** que permite **analizar, comparar, sincronizar y clonar** carpetas de Google Drive mediante una interfaz web creada con **Gradio**.

Ideal para copiar o mantener sincronizada una carpeta entre dos cuentas o unidades de Drive (por ejemplo, de *Mi unidad* a una *Unidad compartida*).

## Características

| Botón | Qué hace |
|---|---|
| 📊 **Analizar** | Muestra la ruta real, el tamaño total, el número de archivos y de subcarpetas. |
| 🔗 **Ruta Real** | Detecta *shortcuts* de Google Drive y muestra la ruta original y la ruta real del contenido. |
| 🔍 **Comparar** | Compara origen contra destino: total de archivos en cada uno, archivos nuevos y modificados. |
| ⚡ **Sync Nuevos** | Copia únicamente los archivos que aún **no existen** en el destino (evita duplicados). |
| ♻️ **Sync Nuevos + Cambios** | Copia archivos nuevos **y modificados** (los cambios se detectan por tamaño). |
| 📁 **Clonar Completo** | Copia completa de la carpeta origen dentro del destino, e informa el tiempo de ejecución. |

## Requisitos

- **Google Colab** (recomendado) o cualquier entorno Linux con Python.
- La librería **Gradio** (ya viene en Colab; si no, `pip install gradio`).
- Utilidades del sistema `du` y `find` (incluidas en Colab/Linux).

## Uso

1. Pulsa el badge **Open In Colab** de arriba (o abre `Drive_Clone_Toolkit_PRO.ipynb` en Colab).
2. Ejecuta la primera celda para montar tu Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Ejecuta el resto de celdas. Se abrirá la interfaz de Gradio.
4. Escribe la **ruta origen** y la **ruta destino** y pulsa el botón que necesites.

> Con `demo.launch(share=True)` Gradio genera un **enlace público temporal**. Ciérralo (detén la celda) cuando termines.

## Rutas de ejemplo

**Mi unidad:**

```text
/content/drive/MyDrive/MiCarpeta
```

**Unidad compartida (Shared drive):**

```text
/content/drive/Shareddrives/Proyecto
```

## Flujo recomendado

**Primera copia**

1. **Analizar** el origen y verificar la ruta real.
2. **Clonar Completo** hacia el destino.

**Sincronizaciones posteriores**

1. **Comparar** carpetas y revisar las diferencias.
2. Ejecutar **Sync Nuevos** o **Sync Nuevos + Cambios**.

Así no vuelves a copiar todo desde cero cada vez.

## Notas y limitaciones

- La detección de cambios se basa en el **tamaño** del archivo (no en la fecha ni en un hash): si editas un archivo y conserva el mismo tamaño, puede que no se detecte como modificado.
- `du` y `find` pueden tardar bastante en carpetas con muchos archivos o con contenido en la nube que aún no está descargado.
- Se opera sobre el Drive montado en `/content/drive`; asegúrate de tener permisos de lectura en el origen y de escritura en el destino.
- El clonado se hace a `destino/nombre_de_la_carpeta_origen`.

## Estructura

```text
.
└── Drive_Clone_Toolkit_PRO.ipynb   # Notebook de Colab con la interfaz Gradio
```
