# Usar servidor http-os

Para utilizar la funcionalidades de http-os se debe hacer uso del crate de http y sus archivos.

## El objeto HttpServer.

Para instanciar el server, se debe declarar una variable mutable usando _HttpServer::new(n)_, donde n es el número de threads por utilizar. Después de instanciarlo, el objeto del server se utiliza para registrar los diferentes controllers en sus rutas y por último, para que el servidor escuche peticiones se deberá hacer uso del método _listen_.
```js
let mut server = http::HttpServer::new(10);
```

## _listen_
El método _HttpServer.listen(port, callback)_ deja al servidor en un loop escuchando a los requests que entran en el puerto especificado. El puerto se debe indicar al método como un número u16 y el callback es un closure que se ejecuta cuando se hizo el setup y se empieza a escuchar en el puerto.
```js
server.listen(port, move || println!("Listening from port {}", port));
```
## Añadir métodos
### Definir funciones
Para hacer los diferentes controladores se deben definir funciones _Controller_, que utilizan los tipos _Request_ y _Response_ que se encuentran en el módulo http::parser. Las funciones reciben una _Request_ y pueden utilizar los diferentes atributos parseados en el cuerpo de la función. Después se puede construir la _Response_ manual o hacer uso de la función _create\_respose_ que se encuentra en el mismo módulo. Más información de los tipos al final.
```go
fn controller1 (req: http::parser::Request) -> http::parser::Response {
    println!("{}", req.method);
    create_response(200, Some(format!("Welcome")), None::HashMap<String, String>)
}
```
### Asignar funciones
Para asignar las funciones se puede hacer uso de los siguientes métodos del servidor: _get_, _post_, _put_, _patch_, _delete_. Todos estos métodos aceptan dos argumentos. El primero es un string que contenga la ruta que van a atender. El segundo argumento es un puntero a la función definida de tipo _Controller_, que se encargará de la ruta.
```js
server.post("/login", app::login_controller);
```

### Tipos:
```js
pub struct Request {
    pub method: String, // Método del request
    pub path: String, // Ruta a la que llego
    pub headers: HashMap<String, String>, // Headers del request
    pub body: Option<Body>, // Body del request (Opcional)
    pub params: HashMap<String, String>, // Query params del request
    pub cookies: HashMap<String, String>, // Cookies que venían en el request.
}

// Tipos posibles de body del request.
pub enum Body {
    Text(String),
    Json(serde_json::Value),
}

pub struct Response {
    pub status_code: u16, // Código de estado de la respuesta a dar
    pub headers: HashMap<String, String>, // Headers de la respuesta
    pub body: Option<String>, // Body del response (Opcional)
    pub cookies: Option<HashMap<String, String>>, // Cookies del response. Cualquier valor que se añada al hashmap será enviado al navegador como cookie de sesión. Si no se requiere añadir una cookie, se puede usar None::HashMap<String, String>
}
```