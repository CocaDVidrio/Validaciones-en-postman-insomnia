Este proyecto implementa una API RESTful escalable utilizando Node.js y Express. El núcleo del diseño se basa en la estricta separación de responsabilidades mediante el patrón **Modelo-Vista-Controlador (MVC)**, garantizando un código modular, comprobable y fácil de mantener.

 Arquitectura del Proyecto
La estructura del código está diseñada para desacoplar la lógica de negocio de las rutas y la persistencia de datos:
El Modelo (`Model`)
Actúa como la única fuente de verdad. Es "agnóstico" (no conoce HTTP ni reglas de negocio complejas).
Simulación de base de datos en memoria utilizando `arrays`.
Generación de claves primarias UUID v4 mediante `crypto.randomUUID` para garantizar atomicidad y evitar colisiones.
Estructura de Datos:
    * `id` (UUID)
    * `nombre` (String)
    * `email` (String)
    * `edad` (Int)
    * `activo` (Boolean)

El Controlador (`Controller`)
Es el cerebro de la aplicación. Intercepta solicitudes, orquesta el flujo y protege al modelo.
Recibe `req`, consulta al Modelo y formatea `res` en JSON estricto.
Retorna códigos HTTP adecuados (**404** Not Found, **400** Bad Request).
Validaciones Estrictas (Data Sanitization):
    Nombre: Rechaza cadenas que contengan caracteres numéricos.
    Edad: Fuerza un rango lógico (1 - 100 años).
    Email: Verifica sintaxis básica (presencia de `@` y `.`).

3. 🚦 Las Rutas (`Routes`)
Actúa como despachador de tráfico, mapeando URLs a funciones del controlador. Permite cambiar la estructura de URLs sin afectar la lógica interna.

API Endpoints

El servicio se expone bajo el prefijo `/api/users`:


 `GET`  `/api/users`  Recuperación total de usuarios.  `findAll` 
 `GET`  `/api/users/:id`  Búsqueda granular por ID.  `findById` 
 `POST`  `/api/users`  Creación segura de usuario.  `addUser` 
 `PUT`  `/api/users/:id`  Mutación controlada (actualización).  `updateUser` 
