- [1. Reglas Generales](#1-reglas-generales)
- [2. Modelos](#2-modelos)
- [3. Vistas](#3-vistas)
- [4. Controladores](#4-controladores)
- [5. Rutas](#5-rutas)

### 1. Reglas Generales
- Toda función debe tener declarada su visibilidad (public, private, protected, ...), el o los tipos de retorno y 
el tipo de variable para cada una de las variables que recibe.
- El tag de apertura de PHP (```<? php```) no debe cerrarse al final del código (```?>```).
- El comando ```echo``` y la función ```dd()``` no deben ser invocadas en el código.
- Las clases externas que se importan deben de organizarse para que queden organizadas según su propósito, es decir, que todos los modelos que importe estén escritos en lineas consecutivas, lo mismo con las interfaces y otras clases que sean requeridas.


### 2. Modelos
- Se debe den de listar, al inicio de la clase, todos los atributos del respectivo modelo en el siguiente formato:
  ```php
    /*
    * -model name- ATTRIBUTES
    * $this->attributes['id'] - int - contains the -model name- primary key
    * .
    * .
    * .
    * $this->attributes['created_at'] - timestamp - contains the -model name- creation timestamp
    * $this->attributes['updated_at'] - timestamp - contains the -model name- last update timestamp
    */
  ```
- Setters y Getters: Cada atributo del modelo debe tener definido su respectivo Setter y Getter.<br>
  *Nota 1: Para el atributo único de cada modelo (Id), solo se debe de establecer el Getter.*<br>
  *Nota 2: Los atributos relacionados con "timestamps" también deben de tener su respectivo Getter*
- Si un modelo puede recibir datos a través de formularios, se deben definir en su respectiva clase un atributo fillable con los atributos del modelo que se reciben del formulario de la siguiente forma:
    ```php
        protected $fillable = ['attr1', 'attr2', 'attr3']
    ```
    y una función que valide los datos de la siguiente forma:
    ```php
        use Illuminate\Http\Request;

        public static function validate(Request $request): void
        {
            $request->validate([
                'attr1' => 'restricciones', 
                'attr2' => 'restricciones',
                'attr3' => 'restricciones',
            ])
        }
    ```
    donde *restricciones* son reglas de validacion que se pueden ver en la [página de validaciones de LARAVEL](https://laravel.com/docs/11.x/validation).

### 3. Vistas
- En las vistas se debe de hacer uso exclusivo de las etiquetas proporcionadas por *Blade* y asegurarse de nombrar los archivos con extensión ```*.blade.php``` para asegurarse de que haya una correcta lectura de dichas etiquetas.
- Los atributos de los objetos (modelos) deben de ser accedidos a través de los getters que se definieron en las respectivas clases.
- Se debe de definir un archivo ```.css``` por cada paquete de vistas. El archivo ```app.css``` debe de usarse únicamente para la definición de estilos para la barra de navegación y el pie de página.
- Cada vista debe de extender un layout que contiene el navbar y el pie de página asi:
    ```php
        @extends('layouts.admin')
    ```
    si es una página con acceso de administradores y
    ```php
        @extends('layouts.app')
    ```
    en cualquier otro caso.
- No deben de haber textos quemados en la vista. Todos los textos fijos, deben de ser agregados a un diccionario contenido en un archivo por idioma en carpeta ```lang```.
- Para redireccionar a otras secciones dentro de la misma aplicación, utilice los nombres que le asignó a la ruta a la cual se desea redirigir.

### 4. Controladores
- Se debe de inicializar una variable *viewData* y llenarla con los datos que han de ser enviados a la vista asi:
    ```php
        $viewData = [];
        $viewData['dato1'] = 'dato1';
        $viewData['dato2'] = 'dato2';
    ```
    Asegurese que si uno de estos datos es una consulta a la base de datos con multiples registros (arreglo de registros) el nombre de la variable a enviar debe de estar en plural.
- Use variables de sesión para mantener datos que deben de guardarse en memoria por cierto tiempo.

### 5. Rutas
- Todas las rutas deben de tener un nombre consistente con el cual pueden ser accedidas desde las vistas.
- Liste la ruta a los controladores que serán usados justo después de la declaración de clases que se importan así:
  ```php
    //Declaración de clases a importar.

    $nameControllerRoute = 'App\Http\Controllers\nameController@';
  ```
  y utilicelos en la ruta de la siguiente forma:
  ```php
    Route::get('/name', $ninjaControllerRoute.'index')->name('name.index');
  ```
  donde *name* es el nombre que recibe su controlador.
- Nombre las rutas sin hacer uso de redundancias. No repita lo que el método de llamado ya nos especifíca.