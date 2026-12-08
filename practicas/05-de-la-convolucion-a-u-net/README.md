# 🧪 Prácticas · Módulo 5

En esta sección encontrarás las actividades prácticas del [**Módulo 5 · De la convolución a U-Net**](../../modulos/05-de-la-convolucion-a-u-net/05-01-convolucion-y-fundamentos-de-cnn.md).

Las prácticas están organizadas de forma progresiva: primero explorarás las operaciones fundamentales de las redes neuronales convolucionales (CNN) mediante ejemplos individuales en PyTorch y, posteriormente, integrarás estos componentes para implementar arquitecturas neuronales destinadas a la segmentación de imágenes.

# Convolución y fundamentos de las CNN

---

> ## 🧩 01 · Introducción a las redes neuronales convolucionales
>
> Experimenta con las operaciones fundamentales de las CNN mediante PyTorch. Analiza el efecto del tamaño del kernel, el *stride* y el *padding* sobre las dimensiones de los mapas de características, identifica los parámetros entrenables de las capas convolucionales y explora las operaciones de normalización, activación, *pooling* y convolución transpuesta.
>
> El material de esta práctica se encuentra disponible en un repositorio independiente de GitHub.

[Ir al repositorio de Introducción a las CNN →](https://github.com/bettypau-open-knowledge/del-dataset-a-unet_introduccion_cnn)

---

# Arquitectura U-Net

---

> ## 🏗️ 02 · Implementación de la arquitectura U-Net con PyTorch
>
> Integra las operaciones estudiadas anteriormente mediante la construcción de bloques convolucionales reutilizables y la implementación de dos arquitecturas: Mini U-Net y U-Net completa. Explora la organización del *encoder*, el *bottleneck*, el *decoder* y las conexiones de salto (*skip connections*), y verifica el flujo de información y las dimensiones de los tensores mediante una propagación hacia adelante (*forward pass*).

[Ir al notebook de implementación de U-Net →](../../recursos/codigo/05-de-la-convolucion-a-u-net/arquitectura-u-net.ipynb)

---

[← Volver al Módulo 5](../../modulos/05-de-la-convolucion-a-u-net/05-01-convolucion-y-fundamentos-de-cnn.md)