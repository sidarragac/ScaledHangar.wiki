## Paso a paso para ejecutar LARAVEL PINT previo a un "commit":


### Paso 1
- En caso de no tener instalado LARAVEL PINT, ejecute en la terminal el siguiente comando:
    ```
        composer require laravel/pint --dev
    ```

### Paso 2
- Escriba el código necesario y verifique el correcto funcionamiento de todas las funcionalidades que se han desarrollado.

### Paso 3
- Abra la terminal y ubiquese en la carpeta raíz del proyecto.

### Paso 4
- Ejecute el siguiente comando:
    ```
        ./vendor/bin/pint --dirty
    ```
    Esto analizará los archivos que tienen cambios sin enviar a la rama de GIT.

### Paso 5
- Envie su commit normalmente.