# 📚 Sistema de Gestión de Libros

Sistema web para gestión de biblioteca personal desarrollado con Spring Boot, Spring Security, Thymeleaf y MySQL.

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Tecnologías](#tecnologías)
- [Características](#características)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Requisitos Previos](#requisitos-previos)
- [Instalación y Configuración](#instalación-y-configuración)
- [Ejecución Local](#ejecución-local)
- [Dockerización](#dockerización)
- [Endpoints de la API](#endpoints-de-la-api)
- [Modelo de Datos](#modelo-de-datos)
- [Seguridad](#seguridad)
- [Variables de Entorno](#variables-de-entorno)
- [Despliegue en Producción](#despliegue-en-producción)

---

## 📖 Descripción

Sistema de gestión de biblioteca personal que permite a los usuarios:
- Registrarse y autenticarse de forma segura
- Agregar, editar y eliminar libros de su biblioteca personal
- Hacer seguimiento del estado de lectura de cada libro
- Ver detalles completos de cada libro (título, autor, ISBN, categoría, reseña, etc.)
- Gestionar su perfil de usuario

## 🛠 Tecnologías

### Backend
- **Java 17** - Lenguaje de programación
- **Spring Boot 3.5.7** - Framework principal
- **Spring Data JPA** - Persistencia de datos
- **Spring Security** - Autenticación y autorización
- **Spring Web** - API REST y controladores web
- **Hibernate** - ORM (Object-Relational Mapping)

### Frontend
- **Thymeleaf** - Motor de plantillas
- **HTML5 / CSS3** - Estructura y estilos
- **Thymeleaf Extras Spring Security** - Integración de seguridad en vistas

### Base de Datos
- **MySQL 8.0** - Base de datos relacional
- **TiDB Cloud** - Base de datos distribuida compatible con MySQL (producción)

### DevOps
- **Maven 3.9** - Gestión de dependencias y construcción
- **Docker** - Contenedorización
- **Multi-stage Dockerfile** - Optimización de imágenes

## ✨ Características

- ✅ **Autenticación y Autorización**: Sistema seguro con Spring Security y BCrypt
- ✅ **CRUD Completo de Libros**: Crear, leer, actualizar y eliminar libros
- ✅ **Gestión de Usuarios**: Registro, login y gestión de perfil
- ✅ **Seguimiento de Lectura**: Estados (Por leer, Leyendo, Leído)
- ✅ **Relación Usuario-Libro**: Cada usuario gestiona su propia biblioteca
- ✅ **Validación de Datos**: Validaciones en backend
- ✅ **Interfaz Responsive**: Diseño adaptable a diferentes dispositivos
- ✅ **Dockerizado**: Listo para despliegue en contenedores

## 📁 Estructura del Proyecto

```
evaluacion/
├── src/
│   ├── main/
│   │   ├── java/com/example/evaluacion/
│   │   │   ├── EvaluacionApplication.java          # Clase principal de Spring Boot
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java             # Configuración de seguridad
│   │   │   │   └── GlobalControllerAdvice.java     # Manejo global de errores
│   │   │   ├── controllers/
│   │   │   │   ├── ViewController.java             # Controlador de vistas
│   │   │   │   ├── auth/
│   │   │   │   │   └── LoginController.java        # Autenticación
│   │   │   │   ├── libros/
│   │   │   │   │   └── LibrosController.java       # CRUD de libros
│   │   │   │   └── users/
│   │   │   │       └── UserController.java         # Gestión de usuarios
│   │   │   ├── dao/
│   │   │   │   ├── ILibrosDao.java                 # Repositorio de libros
│   │   │   │   └── IUsuariosDao.java               # Repositorio de usuarios
│   │   │   ├── entity/
│   │   │   │   ├── libros.java                     # Entidad Libro
│   │   │   │   └── usuarios.java                   # Entidad Usuario
│   │   │   └── service/
│   │   │       ├── CustomUserDetailsService.java   # Servicio de autenticación
│   │   │       ├── LibrosService.java              # Interface servicio libros
│   │   │       ├── UsuarioService.java             # Interface servicio usuarios
│   │   │       └── impl/
│   │   │           ├── LibroServiceImpl.java       # Implementación servicio libros
│   │   │           └── UsuarioServiceImpl.java     # Implementación servicio usuarios
│   │   └── resources/
│   │       ├── application.properties              # Configuración de la aplicación
│   │       ├── import.sql                          # Datos iniciales
│   │       ├── static/
│   │       │   └── css/
│   │       │       └── main.css                    # Estilos personalizados
│   │       └── templates/
│   │           ├── index.html                      # Página principal
│   │           ├── login.html                      # Formulario de login
│   │           ├── registro.html                   # Formulario de registro
│   │           ├── forms/
│   │           │   ├── form-crear.html             # Crear libro
│   │           │   ├── form-editar.html            # Editar libro
│   │           │   └── list.html                   # Listado de libros
│   │           ├── fragments/
│   │           │   ├── navbar.html                 # Barra de navegación
│   │           │   └── footer.html                 # Pie de página
│   │           └── user/
│   │               ├── profile.html                # Perfil de usuario
│   │               └── update.html                 # Actualizar perfil
│   └── test/
│       └── java/com/example/evaluacion/
│           └── EvaluacionApplicationTests.java     # Tests unitarios
├── target/                                         # Archivos compilados
├── dockerfile                                      # Configuración Docker
├── pom.xml                                         # Dependencias Maven
├── mvnw / mvnw.cmd                                # Maven Wrapper
└── README.md                                       # Este archivo
```

## 📦 Requisitos Previos

### Para ejecución local:
- **Java JDK 17** o superior
- **Maven 3.6+** (o usar el Maven Wrapper incluido)
- **MySQL 8.0+** o acceso a TiDB Cloud
- **IDE recomendado**: IntelliJ IDEA, Eclipse o VS Code

### Para ejecución con Docker:
- **Docker 20.10+**
- **Docker Compose 2.0+** (opcional)

## 🔧 Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd evaluacion
```

### 2. Configurar Base de Datos

Edita `src/main/resources/application.properties`:

```properties
# Configuración de MySQL local
spring.datasource.url=jdbc:mysql://localhost:3306/biblioteca_db?createDatabaseIfNotExist=true
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña

# O mantener la configuración de TiDB Cloud
spring.datasource.url=jdbc:mysql://[host]:[port]/test?sslMode=VERIFY_IDENTITY
```

### 3. Crear la Base de Datos (si usas MySQL local)

```sql
CREATE DATABASE biblioteca_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## 🚀 Ejecución Local

### Opción 1: Maven Wrapper (Recomendado)

```bash
# Windows
.\mvnw.cmd spring-boot:run

# Linux/Mac
./mvnw spring-boot:run
```

### Opción 2: Maven Instalado

```bash
mvn clean install
mvn spring-boot:run
```

### Opción 3: Ejecutar JAR compilado

```bash
mvn clean package
java -jar target/evaluacion-0.0.1-SNAPSHOT.jar
```

La aplicación estará disponible en: **http://localhost:8080**

## 🐳 Dockerización

### Arquitectura Multi-Stage

El proyecto usa un Dockerfile multi-stage optimizado que:
- **Etapa 1 (Build)**: Compila el código con Maven
- **Etapa 2 (Runtime)**: Ejecuta solo el JAR en una imagen JRE ligera

**Ventajas:**
- Imagen final ~150MB (vs ~800MB sin optimización)
- Compatible con puertos dinámicos (Koyeb, Render, Railway)
- Health checks integrados
- Variables de entorno para producción

### Comandos Docker

#### 1. Construir la imagen

```bash
docker build -t springboot-libros .
```

#### 2. Ejecutar el contenedor

```bash
# Ejecutar en puerto 8080
docker run -p 8080:8080 springboot-libros

# Ejecutar en background (detached)
docker run -d -p 8080:8080 --name app-libros springboot-libros
```

#### 3. Ejecutar con variables de entorno personalizadas

```bash
docker run -d -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://host:3306/db" \
  -e SPRING_DATASOURCE_USERNAME="user" \
  -e SPRING_DATASOURCE_PASSWORD="pass" \
  --name app-libros \
  springboot-libros
```

#### 4. Desarrollo con Hot Reload (Volúmenes)

**Windows (PowerShell):**
```powershell
docker run -d -p 8080:8080 `
  -v ${PWD}/src:/app/src `
  -v ${PWD}/target:/app/target `
  -v maven-repo:/root/.m2 `
  --name spring-dev `
  springboot-libros
```

**Linux/Mac:**
```bash
docker run -d -p 8080:8080 \
  -v $(pwd)/src:/app/src \
  -v $(pwd)/target:/app/target \
  -v maven-repo:/root/.m2 \
  --name spring-dev \
  springboot-libros
```

#### 5. Ver logs en tiempo real

```bash
docker logs -f app-libros
```

#### 6. Detener y eliminar contenedor

```bash
docker stop app-libros && docker rm app-libros
```

#### 7. Ver recursos consumidos

```bash
docker stats app-libros
```

### Docker Compose (Recomendado para desarrollo)

Crear archivo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    build: .
    container_name: app-libros
    ports:
      - "8080:8080"
    volumes:
      - ./src:/app/src
      - ./target:/app/target
      - maven-repo:/root/.m2
    environment:
      - SPRING_PROFILES_ACTIVE=development
      - SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/biblioteca_db
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=root_password
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: mysql:8.0
    container_name: mysql-libros
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: biblioteca_db
      MYSQL_USER: app_user
      MYSQL_PASSWORD: app_password
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - app-network

volumes:
  maven-repo:
  mysql-data:

networks:
  app-network:
    driver: bridge
```

**Ejecutar con Docker Compose:**

```bash
# Iniciar servicios
docker-compose up -d

# Ver logs
docker-compose logs -f

# Detener servicios
docker-compose down

# Eliminar volúmenes (reset completo)
docker-compose down -v
```

## 🔌 Endpoints de la API

### Autenticación

| Método | Endpoint | Descripción | Acceso |
|--------|----------|-------------|--------|
| GET | `/login` | Formulario de login | Público |
| POST | `/auth` | Procesar login | Público |
| GET | `/registro` | Formulario de registro | Público |
| POST | `/registro` | Procesar registro | Público |
| POST | `/logout` | Cerrar sesión | Autenticado |

### Libros

| Método | Endpoint | Descripción | Acceso |
|--------|----------|-------------|--------|
| GET | `/index` | Página principal (lista de libros) | Autenticado |
| GET | `/libros/listar` | Listar libros del usuario | Autenticado |
| GET | `/libros/form-crear` | Formulario crear libro | Autenticado |
| POST | `/libros/crear` | Crear nuevo libro | Autenticado |
| GET | `/libros/form-editar/{isbn}` | Formulario editar libro | Autenticado |
| POST | `/libros/editar` | Guardar cambios libro | Autenticado |
| GET | `/libros/eliminar/{isbn}` | Eliminar libro | Autenticado |
| GET | `/libros/detalle/{isbn}` | Ver detalle de libro | Autenticado |

### Usuario

| Método | Endpoint | Descripción | Acceso |
|--------|----------|-------------|--------|
| GET | `/usuario/perfil` | Ver perfil de usuario | Autenticado |
| GET | `/usuario/editar` | Formulario editar perfil | Autenticado |
| POST | `/usuario/actualizar` | Actualizar perfil | Autenticado |

## 📊 Modelo de Datos

### Entidad: usuarios

```java
@Entity
@Table(name = "usuarios")
public class usuarios {
    @Id
    @Column(nullable = false, unique = true)
    private String email;           // PK - Correo electrónico único
    
    private String nombre;          // Nombre del usuario
    private String apellido;        // Apellido del usuario
    private String password;        // Contraseña encriptada (BCrypt)
    private String telefono;        // Teléfono de contacto
    
    @OneToMany(mappedBy = "owner")
    private List<libros> libros;    // Relación con libros
}
```

### Entidad: libros

```java
@Entity
@Table(name = "libros")
public class libros {
    @Id
    @Column(nullable = false, unique = true)
    private String isbn;            // PK - ISBN único del libro
    
    private String titulo;          // Título del libro
    private String autor;           // Autor del libro
    private Integer rating;         // Calificación (1-5)
    private String categoria;       // Categoría/género
    private Integer paginas;        // Número de páginas
    private String resena;          // Reseña personal
    private LocalDate fechaInicio;  // Fecha inicio de lectura
    private LocalDate fechaFin;     // Fecha fin de lectura
    private String estado;          // Estado: Por leer, Leyendo, Leído
    
    @ManyToOne
    @JoinColumn(name = "owner_email")
    private usuarios owner;         // FK - Propietario del libro
}
```

### Relaciones

```
usuarios (1) ──────< (N) libros
   │                      │
   └─ email (PK)         └─ owner_email (FK)
```

## 🔒 Seguridad

### Características de Seguridad Implementadas

1. **Autenticación Basada en Formulario**
   - Login personalizado en `/login`
   - Procesamiento en `/auth`
   - Campo de usuario: `email`
   - Encriptación de contraseñas con **BCrypt**

2. **Autorización por Rutas**
   - **Públicas**: `/login`, `/registro`, `/css/**`, `/js/**`, `/images/**`
   - **Protegidas**: Todas las demás rutas requieren autenticación

3. **Protección CSRF**
   - Activada para todos los formularios
   - Excepción: H2 Console (desarrollo)

4. **Gestión de Sesiones**
   - Logout en `/logout`
   - Invalidación de sesión HTTP
   - Eliminación de cookies `JSESSIONID`

5. **Headers de Seguridad**
   - X-Frame-Options: SAMEORIGIN
   - Protección contra clickjacking

### Configuración en SecurityConfig.java

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/login", "/registro", "/css/**").permitAll()
            .anyRequest().authenticated()
        )
        .formLogin(form -> form
            .loginPage("/login")
            .loginProcessingUrl("/auth")
            .usernameParameter("email")
            .passwordParameter("password")
            .defaultSuccessUrl("/index", true)
        )
        .logout(logout -> logout
            .logoutUrl("/logout")
            .logoutSuccessUrl("/index")
        );
    return http.build();
}

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

## 🌍 Variables de Entorno

### Variables Soportadas (Docker/Producción)

| Variable | Descripción | Default | Ejemplo |
|----------|-------------|---------|---------|
| `PORT` | Puerto de la aplicación | 8000 | 8080 |
| `SPRING_DATASOURCE_URL` | URL de conexión a BD | - | jdbc:mysql://host:3306/db |
| `SPRING_DATASOURCE_USERNAME` | Usuario de BD | - | admin |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña de BD | - | password123 |
| `SPRING_PROFILES_ACTIVE` | Perfil de Spring | production | development |
| `JAVA_OPTS` | Opciones JVM | -Xms256m -Xmx512m | -Xms512m -Xmx1024m |

### Ejemplo de uso (Docker)

```bash
docker run -d \
  -e PORT=8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://db.example.com:3306/biblioteca" \
  -e SPRING_DATASOURCE_USERNAME="app_user" \
  -e SPRING_DATASOURCE_PASSWORD="secure_pass" \
  -e SPRING_PROFILES_ACTIVE="production" \
  -e JAVA_OPTS="-Xms512m -Xmx1024m" \
  -p 8080:8080 \
  springboot-libros
```

## 🚢 Despliegue en Producción

### Plataformas Compatibles

El Dockerfile está optimizado para:
- ✅ **Koyeb** (puerto dinámico con $PORT)
- ✅ **Render**
- ✅ **Railway**
- ✅ **Heroku**
- ✅ **AWS ECS/Fargate**
- ✅ **Google Cloud Run**
- ✅ **Azure Container Instances**

### Despliegue en Koyeb

1. **Crear cuenta en Koyeb**: https://www.koyeb.com
2. **Conectar repositorio Git**
3. **Configurar variables de entorno**:
   ```
   SPRING_DATASOURCE_URL=jdbc:mysql://tu-tidb-cloud-url
   SPRING_DATASOURCE_USERNAME=tu-usuario
   SPRING_DATASOURCE_PASSWORD=tu-password
   ```
4. **Koyeb detectará el Dockerfile automáticamente**
5. **Deploy** 🚀

### Health Check

El Dockerfile incluye health check que verifica:
- Endpoint: `/actuator/health` (agregar Spring Boot Actuator si es necesario)
- Intervalo: 30 segundos
- Timeout: 3 segundos
- Período de inicio: 60 segundos
- Reintentos: 3

Para habilitar Actuator, agregar en `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

## 📝 Configuración de application.properties

```properties
# Nombre de la aplicación
spring.application.name=evaluacion

# Configuración JPA/Hibernate
spring.jpa.hibernate.ddl-auto=create-drop     # Cambiar a 'update' en producción
spring.jpa.defer-datasource-initialization=true
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect

# Logs SQL (desactivar en producción)
logging.level.org.hibernate.SQL=debug

# Configuración de Base de Datos
spring.datasource.url=jdbc:mysql://host:port/database
spring.datasource.driverClassName=com.mysql.cj.jdbc.Driver

# Inicialización de datos
spring.sql.init.mode=always
spring.sql.init.encoding=UTF-8
```

## 🧪 Testing

```bash
# Ejecutar tests
mvn test

# Tests con cobertura
mvn clean test jacoco:report

# Ver reporte de cobertura
# target/site/jacoco/index.html
```


## 📄 Licencia

Este proyecto es parte de un trabajo académico para la asignatura **Desarrollo de Software Web II**.

