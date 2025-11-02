## Descripción
Sistema de gestión de biblioteca personal desarrollado con Spring Boot que permite administrar una colección de libros, incluyendo sus detalles, estado de lectura y reseñas.

## Tecnologías Utilizadas
- Java 17
- Spring Boot 3.5.7
- Thymeleaf
- Spring Web
- Spring Boot DevTools

## Estructura del Proyecto
```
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

## Modelo de Datos

### Clase Book
```java
public class Book {
    private Long id;          // ID único
    private String title;     // Título del libro
    private String author;    // Autor
    private Integer rating;   // Calificación (1-5)
    private String category;  // Categoría/Género
    private Integer pages;    // Número de páginas
    private String review;    // Reseña
    private LocalDate startDate; // Fecha inicio lectura
    private LocalDate endDate;   // Fecha fin lectura
    private String status;    // Estado de lectura
    private boolean favorite; // Marcado como favorito
    private String tags;      // Etiquetas
    private String coverUrl;  // URL de portada
}
```

## Requisitos del Sistema
```bash
# Verificar versión de Java
java -version # Debe ser 17 o superior

# Verificar versión de Maven
mvn -version # Debe ser 3.6 o superior
```

## Instalación y Configuración

### Clonar el Repositorio
```bash
# Clonar el proyecto
git clone <url-repositorio>

# Navegar al directorio
cd evaluacion
```

### Compilar y Ejecutar
```bash
# Compilar el proyecto
./mvnw clean package

# Ejecutar la aplicación
./mvnw spring-boot:run
```

## Endpoints de la API

| Método | URL | Descripción |
|--------|-----|-------------|
| GET | / | Página principal |
| GET | /login | Página de login |
| GET | /registro | Página de registro |
| GET | /libros | Lista de libros |
| GET | /libros/crear | Formulario nuevo libro |
| POST | /libros | Crear libro |
| GET | /libros/{id} | Ver detalles de libro |
| PUT | /libros/{id} | Actualizar libro |
| DELETE | /libros/{id} | Eliminar libro |