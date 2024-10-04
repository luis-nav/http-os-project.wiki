# http-os-pro Wiki 
¡Bienvenidos a la Wiki de http-os-project!

A continuación se encuentran los siguientes apartados:

1. Documentación detallada de la arquitectura
    1. Descripción del servidor y manejo de concurrencia
    3. Implementación de cookies
    4. Comandos para ejecutar y probar
    5. Estructura de archivos
2. [Resultados de pruebas unitarias](https://github.com/luis-nav/http-os-project/wiki/Pruebas-unitarias)
3. Manual de Usuario
    1. Tipos del servidor
    1. Uso de la librería


## Descripción del servidor y manejo de concurrencia
La aplicación está construida según el siguiente diseño.

![Disenno HttpServer](https://github.com/user-attachments/assets/4b61f50f-aa67-49cd-94dd-4de8e0b01862)

El servidor como tal está constituido por 2 partes principales: una pool de threads y un hashmap de controladores. La pool de threads, tiene el número que indique el desarrollador en el constructor y están esperando por ser utilizadas por el servidor. El servidor recibe los request en el puerto indicado y procede a delegarle el procesamiento a alguno de los threads instanciados. El hashmap de controladores es el que se encarga del enrutamiento de los diferentes requests a su debido controlador. Los controladores son creados por los usuarios de la librería como funciones que reciben un objeto de tipo Request y devuelven un objeto de tipo Response. Después de ser definidos, pueden ser añadidos al servidor utilizando los diferentes métodos get, post, put, patch o delete. A estos métodos, se les añade la ruta que deben procesar y el puntero de la función. La concurrencia en este caso es manejada por la aplicación directamente. En este caso, se hace uso de los recursos de Arc, Mutex, RWLock, Lazy Static y Atomic ofrecidos por el lenguaje, mencionados y explicados brevemente a continuación.
* Arc (Atomic Reference Counted): Es un puntero inteligente utilizado para la gestión segura de referencias compartidas entre múltiples threads.
* Mutex (Mutual Exclusion): Es un mecanismo de sincronización que asegura que solo un hilo puede acceder a un recurso compartido a la vez.
* RWLock: Es un bloqueo de lectura/escritura que permite a múltiples threads leer datos simultáneamente, pero asegura que solo un thread pueda escribir en un momento dado, previniendo así condiciones de carrera.
* Lazy Static: Es útil para inicializar variables globales que no tienen un valor constante, y cuyo valor debe ser calculado o depende de datos que no están disponibles en tiempo de compilación.
* Atomic: Es un tipo de variable que permite realizar operaciones atomícas, lo cual es crucial para asegurar que ciertos cálculos se realicen sin interrupciones y para prevenir problemas de sincronización.

## Manejo de cookies
El manejo de cookies está implementado dentro de las funciones de parsing de los requests y las responses. Ambos objetos tienen un hashmap de string a string que es procesado al recibir un request o al mandar la response respectivamente. Los cookies se limitan a ser cookies de sesión, por lo que expiran cuando el usuario termina su "navegación" en la respectiva plataforma que está utilizando.

## Comandos para ejecutar y probar

Para ejecutar la aplicación, se utilizó la herramienta de docker para abstraer complicaciones con dependencias, versiones y sistemas operativos. En el repositorio se cuenta con el _Dockerfile_ que se utiliza para crear la imagen de la aplicación.
```bash
docker build . -t httprust
```
Una vez construida la imagen de la aplicación, se debe de crear un contenedor que corra la imagen. Es importante indicar el puerto que se quiere exponer para la aplicación, ya que sino no podrá ser accedido desde afuera de la máquina virtual. Además, para sacar provecho a la concurrencia, se debe indicar la fracción del número de cpus que se le asignarán a la máquina virtual. Para esto, se debe utilizar el siguiente comando.
```bash
docker run --cpus 0.5 -p 8080:8080 --name http_instance httprust
```
Para las pruebas, se incluyó la colección de requests de postman que se utilizaron, se encuentran en el archivo _SOHTTP.postman_collection.json_. Este archivo puede ser abierto en postman y servirá para las rutas de la mini-app.

## Estructura de archivos
La estructura de archivos del proyecto es relativamente sencilla. Se cuenta con la carpeta base, que tiene archivos generales del proyecto como _.gitignore_ y _Cargo.toml_. Después se cuenta con la carpeta de _src_, que contiene los archivos rust del proyecto. Los archivos siguen la estructura que se muestra en el diseño del proyecto. Se tienen los 3 crates principales: _main_, _app_ y _http_. El _main_ contiene el punto de entrada de la aplicación. El archivo _app_ contiene todas las funcionalidades de la mini-aplicación desarrollada sobre el servidor. Por último, el crate _http_ está conformado por el archivo principal del crate y la carpeta con archivos que cumplen la función de submódulos de _http_, que son: _parser_, _pool_ y _router_.
* src
    * main.rs
    * app.rs
    * http.rs
    * http
        * parser.rs
        * pool.rs
        * router.rs