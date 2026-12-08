# 🧪 Prácticas · Módulo 2

En esta sección encontrarás las actividades prácticas del [**Módulo 2 · Ingeniería y auditoría del dataset**](../../modulos/02-ingenieria-del-dataset/02-01-exploracion-de-un-dataset.md).

Las prácticas están organizadas de forma progresiva: primero trabajarás con versiones reducidas y reorganizadas del Oxford-IIIT Pet Dataset para comprender los procedimientos de exploración, inventario y análisis de datos. Posteriormente, aplicarás los conocimientos adquiridos al dataset original, adaptando las herramientas y desarrollando tus propias soluciones.

# Configuración del entorno de trabajo

---

> ## 🐍 00 · Configuración del entorno local del taller
>
> Crea el entorno de Conda que utilizarás durante el resto del taller, instala las bibliotecas necesarias para trabajar con procesamiento de imágenes y Deep Learning, y verifica que estén disponibles en tu entorno de Python.

[Ir a la configuración del entorno del taller →](./00-environment-taller.md)

---

# Exploración de un dataset

---

> ## 🔎 01 · Exploración inicial de un dataset de segmentación
>
> Explora la estructura de un minidataset de segmentación mediante `pathlib`, consulta archivos de anotaciones JSON y XML, y visualiza fotografías, máscaras de segmentación y regiones de interés (*bounding boxes*).

[Ir a la práctica de exploración inicial de un dataset →](./exploracion-de-un-dataset/01-exploracion-inicial-de-un-dataset.md)

---

> ## 🐱🐶 02 · Exploración inicial del Oxford-IIIT Pet Dataset
>
> Aplica los conocimientos adquiridos en la práctica anterior al Oxford-IIIT Pet Dataset original. Identifica sus componentes, reconoce las diferencias en su organización y adapta las herramientas de exploración a un conjunto de datos real.

[Ir a la práctica de exploración del Oxford-IIIT Pet Dataset →](./exploracion-de-un-dataset/02-exploracion-inicial-del-oxford-dataset.md)

---

# Inventario y configuración del dataset

---

> ## 📋 03 · Inventario y configuración del minidataset
>
> Construye un inventario estructurado (*manifest*) que integre información sobre las imágenes, máscaras, categorías, dimensiones y anotaciones del minidataset. Crea un archivo de configuración JSON para centralizar las rutas del proyecto.

[Ir a la práctica de inventario y configuración del minidataset →](./inventario-y-configuracion-del-dataset/03-inventario-y-configuracion-de-minidataset.md)

---

> ## 🐱🐶 04 · Inventario y configuración del Oxford-IIIT Pet Dataset
>
> Desarrolla tu propio notebook para construir y validar el inventario del Oxford-IIIT Pet Dataset original. Adapta los procedimientos de la práctica anterior y genera los archivos `manifest.csv` y `dataset.json` que utilizarás en las siguientes etapas del proyecto.

[Ir a la práctica de inventario y configuración del Oxford-IIIT Pet Dataset →](./inventario-y-configuracion-del-dataset/04-inventario-y-configuracion-del-oxford-dataset.md)

---

# Análisis exploratorio del dataset

---

> ## 📊 05 · Análisis exploratorio del minidataset
>
> Utiliza el inventario generado anteriormente para realizar un análisis exploratorio de datos (EDA). Estudia la distribución de las categorías, las dimensiones y proporciones de las imágenes, así como la ocupación de los animales dentro de las máscaras de segmentación.

[Ir a la práctica de análisis exploratorio del minidataset →](./analisis-exploratorio-del-dataset/05-analisis-exploratorio-de-minidataset.md)

---

> ## 📊 06 · Análisis exploratorio del Oxford-IIIT Pet Dataset
>
> Desarrolla un análisis exploratorio del dataset original mediante estadísticas descriptivas y representaciones gráficas. Examina la distribución de especies y razas, las dimensiones y relaciones de aspecto de las imágenes, y las proporciones de píxeles correspondientes al animal, fondo y contorno.

[Ir a la práctica de análisis exploratorio del Oxford-IIIT Pet Dataset →](./analisis-exploratorio-del-dataset/06-analisis-exploratorio-del-oxford-dataset.md)

---

> ## 🐈 07 · Reto Unidad 2: ¡Encuentra al gato!
>
> Pon a prueba los conocimientos adquiridos durante el Módulo 2 mediante un cuestionario interactivo de 10 preguntas sobre exploración, inventario, configuración y análisis de datasets de segmentación. Utiliza un Jupyter Notebook en Google Colab o en un entorno local y responde correctamente todas las preguntas para conseguir que el gato aparezca.

[Ir al reto «¡Encuentra al gato!» →](./07-reto-modulo-2.md)

---

[← Volver al Módulo 2](../../modulos/02-ingenieria-del-dataset/02-01-exploracion-de-un-dataset.md)