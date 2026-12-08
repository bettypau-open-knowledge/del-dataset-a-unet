# 🧪 Prácticas · Módulo 4

En esta sección encontrarás las actividades prácticas del [**Módulo 4 · Diseño experimental y pipeline de datos**](../../modulos/04-diseno-experimental-y-pipeline-datos/04-01-diseno-conjuntos-experimentales.md).

Las prácticas están organizadas de forma progresiva: primero aprenderás a diseñar conjuntos experimentales reproducibles y, posteriormente, construirás un pipeline de datos para preparar fotografías y máscaras de segmentación antes del entrenamiento. En ambos casos, trabajarás inicialmente con un minidataset y después aplicarás los conocimientos adquiridos al Oxford-IIIT Pet Dataset original.

# Diseño de conjuntos experimentales

---

> ## 🧪 01 · Diseño de los conjuntos experimentales del minidataset
>
> Construye conjuntos de entrenamiento, validación y prueba mediante particiones aleatorias estratificadas por raza utilizando scikit-learn. Compara las configuraciones 70/15/15 y 80/10/10, verifica la integridad de las particiones y guarda los resultados en archivos CSV.

[Ir a la práctica de diseño de conjuntos experimentales del minidataset →](./diseno-conjuntos-experimentales/01-diseno-conjuntos-experimentales-minidataset.md)

---

> ## 🐱🐶 02 · Diseño de conjuntos experimentales del Oxford-IIIT Pet Dataset
>
> Aplica los conocimientos adquiridos en la práctica anterior al Oxford-IIIT Pet Dataset original. Recupera el archivo de configuración y el inventario del proyecto, genera conjuntos experimentales reproducibles y verifica la distribución de las categorías y la integridad de las particiones.

[Ir a la práctica de diseño de conjuntos experimentales del Oxford-IIIT Pet Dataset →](./diseno-conjuntos-experimentales/02-diseno-conjuntos-experimentales-oxford-dataset.md)

---

# Construcción del pipeline de datos

---

> ## 🔄 03 · Construcción del pipeline de datos del minidataset con PyTorch
>
> Construye un pipeline de datos mediante las clases `Dataset` y `DataLoader` de PyTorch. Integra las transformaciones de Albumentations, convierte fotografías y máscaras a tensores, organiza las muestras en lotes y distingue entre el aumento de datos para entrenamiento y el procesamiento determinista para validación y prueba.

[Ir a la práctica de construcción del pipeline de datos del minidataset →](./construccion-pipeline-de-datos/03-construccion-pipeline-datos-minidataset.md)

---

> ## ⚙️ 04 · Construcción del pipeline de datos del Oxford-IIIT Pet Dataset
>
> Desarrolla el pipeline de datos de tu proyecto de segmentación reutilizando los archivos de configuración, inventario y particiones experimentales. Implementa una clase `Dataset` personalizada, configura los objetos `DataLoader` y verifica las dimensiones, los tipos de datos y la correspondencia espacial entre fotografías y máscaras.

[Ir a la práctica de construcción del pipeline de datos del Oxford-IIIT Pet Dataset →](./construccion-pipeline-de-datos/04-construccion-pipeline-datos-oxford-dataset.md)

---

[← Volver al Módulo 4](../../modulos/04-diseno-experimental-y-pipeline-datos/04-01-diseno-conjuntos-experimentales.md)