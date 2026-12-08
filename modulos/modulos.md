# 🧭 Módulos del taller

El taller **Del dataset a U-Net: segmentación de imágenes con Deep Learning**
está organizado en seis módulos que recorren progresivamente las etapas
necesarias para desarrollar un proyecto de segmentación de imágenes.

La idea central del recorrido es sencilla:

> **Entrenar una U-Net no empieza con la U-Net.**

Antes de construir y entrenar una red neuronal es necesario comprender los
datos, explorarlos, prepararlos, diseñar el experimento y construir un
pipeline que permita trabajar de manera organizada y reproducible.

---

## 📚 Nuestro recorrido

| Módulo | Tema | Contenido |
|:---:|---|---|
| **01** | 🖥️ **[Entorno de desarrollo y reproducibilidad](./01-entorno-y-reproducibilidad/01-01-entorno-y-reproducibilidad.md)** | Configuración del entorno, control de versiones y buenas prácticas. |
| **02** | 🗃️ **[Ingeniería del dataset](./02-ingenieria-del-dataset/02-01-exploracion-de-un-dataset.md)** | Obtención, organización, limpieza y análisis de datos. |
| **03** | ⚙️ **[Procesamiento de imágenes y máscaras](./03-procesamiento-de-imagenes-y-mascaras/03-01-fundamentos-y-procesamiento-basico.md)** | Técnicas de preprocesamiento, aumento de datos y manejo de máscaras de segmentación. |
| **04** | 🧩 **[Diseño experimental y pipeline de datos](./04-diseno-experimental-y-pipeline-datos/04-01-diseno-conjuntos-experimentales.md)** | Estrategias de experimentación y construcción de pipelines. |
| **05** | 🧠 **[De la convolución a U-Net](./05-de-la-convolucion-a-u-net/05-01-convolucion-y-fundamentos-de-cnn.md)** | Fundamentos de redes convolucionales y arquitectura U-Net para segmentación de imágenes. |
| **06** | 📊 **[Entrenamiento, evaluación y análisis](./06-entrenamiento-evaluacion-analisis/06-01-fundamentos-y-proceso-entrenamiento.md)** | Métricas de evaluación, visualización de resultados y análisis de desempeño. |

---

## 🔄 Del dataset al resultado

A lo largo de los módulos iremos construyendo las distintas etapas de un
flujo de trabajo para segmentación de imágenes:

**Datos → Exploración → Auditoría → Procesamiento → Train / Val / Test → Pipeline de datos → U-Net → Entrenamiento → Evaluación → Análisis**

No todas las etapas requieren inmediatamente una red neuronal. Parte del
trabajo consiste en aprender a **examinar, cuestionar y comprobar los datos
antes de utilizarlos para entrenar un modelo**.

---

## 🧪 ¿Cómo trabajaremos?

En cada módulo combinaremos cinco acciones:

**Comprender → Predecir → Resolver → Comprobar → Interpretar**

Esto significa que la práctica no consistirá únicamente en ejecutar código.

Antes de resolver un problema será necesario comprenderlo y anticipar qué
esperamos que ocurra. Después de obtener un resultado, habrá que comprobarlo
e interpretar qué significa.

Los módulos podrán incluir:

- 📖 explicaciones y material de consulta;
- 💻 fragmentos de código;
- 🧪 ejemplos y experimentos;
- ✏️ actividades prácticas;
- 🔎 puntos de comprobación;
- 🚀 enlaces a proyectos completos.

---

## 🗺️ ¿Por dónde empezar?

Si estás siguiendo el taller por primera vez, comienza por:

### [01 · Entorno de desarrollo y reproducibilidad →](./01-entorno-y-reproducibilidad/01-01-entorno-y-reproducibilidad.md)

Los módulos están diseñados para avanzar progresivamente, por lo que algunos
contenidos utilizan conceptos y herramientas introducidos anteriormente.

---

[← Volver a la portada del taller](../README.md)