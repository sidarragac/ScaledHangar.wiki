Las funcionalidades más interesantes de ScaledHangar son los filtros de búsqueda, que permiten a los usuarios encontrar modelos de aviones y automóviles a escala de manera eficiente. Estos filtros incluyen opciones para ordenar productos por número de ventas, precio, categoría y marca, facilitando la selección del modelo ideal.

A continuación, se describen estas funcionalidades y los archivos donde están implementadas:

## 1. Ordenar por número de ventas:
Este filtro permite a los usuarios ordenar los productos según la cantidad de unidades vendidas, mostrando primero los modelos más populares o menos vendidos según la preferencia del usuario.

* **Archivo:** app/Http/Controllers/ProductController.php

* **Línea de implementación:** A partir de la línea 16.

![image](https://github.com/user-attachments/assets/5a2c7b5e-3952-4e73-97bb-7f2b3608e04c)


## 2. Ordenar por precio:
Con esta opción, los usuarios pueden ordenar los productos de menor a mayor precio o viceversa, ayudándolos a encontrar modelos dentro de su presupuesto.

* **Archivo:** app/Http/Controllers/ProductController.php

* **Línea de implementación:** A partir de la línea 20.

![image](https://github.com/user-attachments/assets/692b231e-6da2-4461-a5cd-ac61ef0ab6f8)

## 3. Filtrar por categoría:
Este filtro permite seleccionar modelos según su categoría, mostrando únicamente los productos de interés para el usuario.

* **Archivo:** app/Http/Controllers/ProductController.php

* **Línea de implementación:** A partir de la línea 24.

![image](https://github.com/user-attachments/assets/b202f881-7e01-4f29-9fa3-c15945c4a083)

## 4. Filtrar por marca:
Los usuarios pueden filtrar los productos según la marca del modelo a escala, facilitando la búsqueda de autos y aviones de fabricantes específicos.

* **Archivo:** app/Http/Controllers/ProductController.php

* **Línea de implementación:** A partir de la línea 28.

![image](https://github.com/user-attachments/assets/df4c519b-45a5-4f38-8d58-753be7e3c7ce)

Estos filtros mejoran significativamente la experiencia de compra, permitiendo que los usuarios encuentren rápidamente los modelos que desean.







