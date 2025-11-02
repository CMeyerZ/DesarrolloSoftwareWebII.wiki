## Descripción General
Este proyecto es una aplicación web llamada BookTrack, desarrollada con Spring Boot y Thymeleaf. Su objetivo es permitir a los usuarios gestionar su colección de libros de manera eficiente.

```
## Estructura del Proyecto
evaluacion/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/evaluacion/
│   │   │       ├── Book.java
│   │   │       ├── EvaluacionApplication.java
│   │   │       ├── LoginController.java
│   │   │       └── ViewController.java
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       │   ├── form-crear.html
│   │       │   ├── form-editar.html
│   │       │   ├── index.html
│   │       │   ├── login.html
│   │       │   └── registro.html
│   │       └── application.properties
│   └── test/
└── pom.xml
```
## Funcionalidades
Inicio de Sesión
La aplicación permite a los usuarios iniciar sesión mediante un formulario que solicita el nombre de usuario o correo electrónico y la contraseña. Si las credenciales son incorrectas, se muestra un mensaje de error.

```

## Registro de Usuarios
Los usuarios pueden crear una cuenta a través de un formulario que les permite ingresar su información personal.

```
## Gestión de Libros
Los usuarios pueden acceder a formularios para crear y editar libros, así como ver una lista de libros disponibles.

```
## Estilo y Diseño
La aplicación utiliza Bootstrap para el diseño responsivo y una interfaz de usuario atractiva. Las plantillas Thymeleaf permiten la generación dinámica de contenido HTML.

## Tecnologías Utilizadas
- Java 17
- Spring Boot 3.5.7
- Thymeleaf
- Spring Web
- Spring Boot DevTools
