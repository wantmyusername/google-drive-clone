# 🚀 Google Drive Clonador entre Cuentas

Herramienta para Google Colab que permite analizar, comparar, sincronizar y clonar carpetas de Google Drive de forma sencilla mediante una interfaz web creada con Gradio.

## ✨ Características

### 📊 Analizar Carpetas

Obtiene información detallada de una carpeta:

* Ruta real
* Tamaño total
* Número de archivos
* Número de subcarpetas

### 🔗 Resolver Shortcuts

Detecta accesos directos (shortcuts) de Google Drive y muestra:

* Ruta original
* Ruta real del contenido

### 🔍 Comparar Carpetas

Compara una carpeta origen contra una carpeta destino y muestra:

* Total de archivos en origen
* Total de archivos en destino
* Archivos nuevos
* Archivos modificados

Ideal para verificar qué falta antes de sincronizar.

### ⚡ Sync Nuevos

Copia únicamente los archivos que aún no existen en el destino.

Ventajas:

* Evita duplicados
* Reduce tiempo de copia
* Ahorra operaciones innecesarias

### ♻️ Sync Nuevos + Cambios

Copia:

* Archivos nuevos
* Archivos modificados

Comparando tamaños de archivo para detectar cambios.

### 📁 Clonar Completo

Realiza una copia completa de una carpeta hacia otra ubicación.

Incluye:

* Tiempo de ejecución
* Ruta origen
* Ruta destino

---

## 🛠 Requisitos

Google Colab

Dependencias:

```bash
pip install gradio
```

---

## 🚀 Instalación

### 1. Montar Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

### 2. Ejecutar el notebook

Abrir el archivo:

```text
Drive_Clone_Toolkit_PRO.ipynb
```

y ejecutar todas las celdas.

---

## 📂 Ejemplos de rutas

### Mi Unidad

```text
/content/drive/MyDrive/MiCarpeta
```

### Unidad Compartida

```text
/content/drive/Shareddrives/Proyecto
```

---

## 📋 Flujo recomendado

### Primera copia

1. Analizar origen
2. Verificar ruta real
3. Clonar completo

### Sincronizaciones posteriores

1. Comparar carpetas
2. Revisar diferencias
3. Ejecutar Sync Nuevos o Sync Nuevos + Cambios

Esto evita volver a copiar toda la información desde cero.

---
