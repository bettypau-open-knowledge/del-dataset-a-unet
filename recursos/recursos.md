# 📖 Recursos

En esta sección encontrarás materiales de consulta y apoyo para el taller
**Del dataset a U-Net: segmentación de imágenes con Deep Learning**.

Los recursos están organizados por módulo e incluyen las presentaciones utilizadas durante las sesiones, notebooks, archivos de configuración, código fuente y materiales complementarios para el desarrollo de las actividades prácticas.

---

## 📽️ Presentaciones

### Presentación del taller

Introducción al recorrido, dinámica de trabajo, módulos y calendario.

[Ver presentación →](presentaciones/00-presentacion-del-taller.pdf)

### 1. Entorno y reproducibilidad

Introducción a la gestión de dependencias de software, la creación de entornos reproducibles, el manejo de rutas y el uso de herramientas para el control de versiones y la ejecución de código en entornos locales y remotos.

[Ver presentación de Entorno y reproducibilidad →](presentaciones/01-01-entorno-y-reproducibilidad.pdf)

[Ver presentación de Directorio de trabajo y tipos de rutas →](presentaciones/01-02-directorios-trabajo-y-tipos-rutas.pdf)

[Ver presentación de Git, GitHub, Google Colab y Google Drive →](presentaciones/01-03-git-github-colab.pdf)

### 2. Ingeniería y auditoría del dataset

Fundamentos para la exploración, organización y análisis de conjuntos de datos de segmentación de imágenes, así como para la construcción de inventarios y archivos de configuración.

[Ver presentación de Ingeniería del dataset →](presentaciones/02-01-ingenieria-del-dataset.pdf)

[Ver presentación de Inventario y configuración del dataset →](presentaciones/02-02-Inventario-y-configuracion-del-dataset.pdf)

### 3. Procesamiento de imágenes y máscaras

Fundamentos de la representación digital de imágenes, operaciones básicas de procesamiento, redimensionamiento, interpolación y preparación de fotografías y máscaras para tareas de segmentación.

[Ver presentación de Fundamentos y procesamiento básico →](presentaciones/03-01-fundamentos-y-procesamiento-basico.pdf)

### 4. Diseño experimental y pipeline de datos

Fundamentos para la construcción de conjuntos experimentales reproducibles y el desarrollo de pipelines de datos mediante las clases `Dataset` y `DataLoader` de PyTorch.

[Ver presentación de Diseño de conjuntos experimentales →](presentaciones/04-01-diseno-conjuntos-experimentales.pdf)

[Ver presentación de Construcción del pipeline de datos →](presentaciones/04-02-construccion-del-pipeline-de-datos.pdf)

### 5. De la convolución a U-Net

Fundamentos de las redes neuronales convolucionales, operaciones sobre mapas de características y organización de arquitecturas neuronales para la segmentación de imágenes.

[Ver presentación de Convolución y fundamentos de las CNN →](presentaciones/05-01-convolucion-y-fundamentos-de-las-CNN.pdf)

[Ver presentación de Arquitectura U-Net →](presentaciones/05-02-arquitectura-u-net.pdf)

### 6. Entrenamiento, evaluación y análisis de resultados

Fundamentos del entrenamiento de redes neuronales, funciones de pérdida, optimización, validación y evaluación del desempeño de modelos de segmentación de imágenes.

[Ver presentación de Fundamentos y proceso de entrenamiento →](presentaciones/06-01-fundamentos-y-proceso-de-entrenamiento.pdf)

[Ver presentación de Entrenamiento, evaluación y análisis de resultados →](presentaciones/06-02-entrenamiento-evaluacion-analisis.pdf)

---

## 🛠️ Código y materiales de apoyo

En esta sección encontrarás los archivos utilizados durante las demostraciones y actividades prácticas del taller. Estos materiales complementan las instrucciones de las prácticas y pueden utilizarse como referencia para desarrollar tus propias implementaciones.

### 1. Entorno y reproducibilidad

Notebooks para familiarizarte con la ejecución de código en entornos locales y remotos, así como con la integración de las herramientas utilizadas durante el taller.

- [Introducción a Jupyter Notebooks en VS Code](codigo/01-entorno-y-reproducibilidad/notebook_vscode.ipynb)
- [Introducción a Google Colab desde VS Code](codigo/01-entorno-y-reproducibilidad/vscode-colab.ipynb)
- [Conexión entre Google Colab, GitHub y Google Drive](codigo/01-entorno-y-reproducibilidad/connect_colab_github_drive.ipynb)
- [Reto Unidad 1: ¡Encuentra al gato!](codigo/01-entorno-y-reproducibilidad/encuentra-al-gato-1.ipynb)

### 2. Ingeniería y auditoría del dataset

Archivo de configuración del entorno de Conda que reúne las dependencias de software utilizadas durante el taller.

- [Archivo de configuración `environment_taller.yml`](codigo/02-ingenieria-del-dataset/environment_taller.yml)

### 3. Procesamiento de imágenes y máscaras

Notebooks de referencia para experimentar con operaciones de procesamiento de imágenes, aumento de datos y diferentes estrategias de redimensionamiento.

**Notebooks**

- [Procesamiento básico de imágenes](codigo/03-procesamiento-de-imagenes-y-mascaras/procesamiento_imagenes.ipynb)
- [Aumento de datos con Albumentations](codigo/03-procesamiento-de-imagenes-y-mascaras/aumento_datos.ipynb)
- [Estrategias de redimensionamiento](codigo/03-procesamiento-de-imagenes-y-mascaras/diferentes_resize.ipynb)

**Imágenes de ejemplo**

Fotografía y máscara de segmentación correspondientes a una muestra del Oxford-IIIT Pet Dataset.

- [Fotografía de ejemplo (`Sphynx_176.jpg`)](codigo/03-procesamiento-de-imagenes-y-mascaras/Sphynx_176.jpg)
- [Máscara de segmentación (`Sphynx_176.png`)](codigo/03-procesamiento-de-imagenes-y-mascaras/Sphynx_176.png)

### 4. Diseño experimental y pipeline de datos

Notebook de referencia para la construcción de un pipeline de datos destinado a tareas de segmentación de imágenes con PyTorch.

- [Construcción del pipeline de datos](codigo/04-diseno-experimental-y-pipeline-datos/pipeline_de_datos.ipynb)

### 5. De la convolución a U-Net

Material de referencia para experimentar con los componentes de las redes neuronales convolucionales y su integración en arquitecturas de segmentación.

- [Repositorio de Introducción a las CNN](https://github.com/bettypau-open-knowledge/del-dataset-a-unet_introduccion_cnn)
- [Implementación de la arquitectura U-Net con PyTorch](codigo/05-de-la-convolucion-a-u-net/arquitectura-u-net.ipynb)

### 6. Entrenamiento, evaluación y análisis de resultados

Notebook y módulos de Python utilizados para la implementación y el entrenamiento de una Mini U-Net.

**Notebook**

- [Entrenamiento de una Mini U-Net](codigo/06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento/notebooks/entrenamiento_mini_u-net.ipynb)

**Código fuente**

- [`dataset.py` · Definición del dataset](codigo/06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento/src/dataset.py)
- [`transforms.py` · Transformaciones de imágenes y máscaras](codigo/06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento/src/transforms.py)
- [`models.py` · Definición de la arquitectura neuronal](codigo/06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento/src/models.py)
- [Directorio completo de código fuente (`src/`)](codigo/06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento/src/)

**Proyecto integrador**

Repositorio que reúne las etapas de preparación del dataset, implementación, entrenamiento, evaluación y comparación de modelos de segmentación de imágenes.

- [Repositorio del proyecto integrador de segmentación](https://github.com/bettypau-open-knowledge/del-dataset-a-unet_proyecto-segmentacion)

---

[← Volver a la portada del taller](../README.md)