# Documentación del proyecto — Visión general

Resumen:
- Proyecto Spring Boot con arquitectura MVC para gestión de usuarios y libros.
- Paquetes documentados: controllers, service, dao, entity, templates (vistas).
- Esta documentación explica responsabilidad de cada clase, flujos principales, puntos de integración y rutas esperadas.

# Tabla de contenido

Enlaces rápidos a la documentación generada para el código fuente.

- [Clase principal]
- [Controladores]
  - `ViewController` (index, estadísticas)
  - `LoginController` (login, registro, auth, logout)
  - `LibrosController` (CRUD libros, normalización ISBN)
  - `UserController` (CRUD usuarios, cambio de contraseña)
- [Servicios]
  - `LibrosService` / `LibroServiceImpl`
  - `UsuarioService` / `UsuarioServiceImpl`
- [Repositorios (DAOs)]
- [Entidades (Entities)]
  - `libros` (ISBN identificador, owner -> usuarios)
  - `usuarios` (email identificador)

# Clase principal

## `EvaluacionApplication`

- **Paquete:** `com.example.evaluacion`
- **Archivo:** `src/main/java/com/example/evaluacion/EvaluacionApplication.java`
- **Descripción:** Clase de arranque de Spring Boot anotada con `@SpringBootApplication`.
- **Método principal:** `public static void main(String[] args)` que invoca `SpringApplication.run(EvaluacionApplication.class, args)`.

No contiene lógica adicional; su responsabilidad es inicializar el contexto de Spring.

# Controladores

Resumen de los controladores principales, rutas expuestas y comportamiento relevante.

## `ViewController`

- **Paquete:** `com.example.evaluacion.controllers`
- **Responsabilidad:** Rutas públicas/índice y cálculo de estadísticas para la vista principal.
- **Rutas:**
  - `GET /` : redirige a `/login`.
  - `GET /index` : muestra la vista `index` con contadores basados en los libros del usuario en sesión.
- **Detalles:** Obtiene el usuario desde la `HttpSession` (atributo `user`) y consulta `LibrosService.obtenerLibrosPorUsuario(email)` para calcular: total, leídos (`estado == "leido"`) y pendientes.

## `LoginController`

- **Paquete:** `com.example.evaluacion.controllers.auth`
- **Responsabilidad:** Login, registro y logout.
- **Rutas y comportamiento:**
  - `GET /login` (`/login.html`) : muestra página de login. Acepta parámetro opcional `redirect` para redirección posterior.
  - `POST /auth` : procesa login con `email` y `password`. Si las credenciales coinciden con `UsuarioService.obtenerUsuarioPorEmail(email)` se guarda el usuario en sesión (`session.setAttribute("user", u)`) y se redirige a `/index` o al `redirect` seguro.
  - `GET /registro` (`/registro.html`) : muestra formulario de registro.
  - `POST /registro` : procesa registro, valida que las contraseñas coincidan y que no exista un usuario con el email; guarda el usuario con `UsuarioService.guardarUsuario(u)` y establece sesión.
  - `POST /logout` : invalida la sesión (`session.invalidate()`) y redirige a `/index`.
  - `GET /form-crear` : redirige a `/libros/crear`.

## `LibrosController`

- **Paquete:** `com.example.evaluacion.controllers.libros`
- **Responsabilidad:** CRUD de libros y vistas relacionadas. Base path: `/libros`.
- **Rutas principales:**
  - `GET /libros` o `GET /libros/list` : redirige a `/libros/user`.
  - `GET /libros/crear` : muestra `forms/form-crear`; requiere usuario en sesión.
  - `POST /libros/crear` : crea un libro. Normaliza ISBN, valida longitud (13), verifica unicidad (por ISBN), asigna `owner` (usuario de la BD) y guarda con `LibrosService.guardarLibro`.
  - `GET /libros/editar?isbn=...` : carga formulario de edición (`forms/form-editar`) tras comprobar ownership y normalizar ISBN.
  - `POST /libros/editar` : actualiza libro. Si cambia ISBN, valida y crea nuevo registro con nuevo ISBN conservando `owner`, elimina el antiguo. Si no cambia, actualiza el registro existente.
  - `GET /libros/user` : muestra lista de libros del usuario en sesión en `forms/list` (usa `obtenerLibrosPorUsuario`).
  - `GET /libros/delete?isbn=...` : elimina libro si el usuario en sesión es propietario; intenta eliminar por ISBN normalizado y por valor raw.
- **Validaciones y utilidades:**
  - Método `normalizeIsbn(String raw)` : elimina caracteres no alfanuméricos y convierte a mayúsculas.
  - Comprobaciones estrictas de ownership (compara `owner.email`) antes de permitir edición o eliminación.

## `UserController`

- **Paquete:** `com.example.evaluacion.controllers.users`
- **Responsabilidad:** Gestión CRUD de usuarios y páginas de perfil/configuración. Base path: `/users`.
- **Rutas destacadas:**
  - `GET /users/profile` : muestra `user/profile`.
  - `GET /users/settings` : muestra `user/settings`.
  - `GET /users/create` y `POST /users/create` : formulario y creación de usuario (`guardarUsuario`).
  - `GET /users/read?email=...` : carga usuario por `email` y lo pone en modelo.
  - `GET /users/list` : lista todos los usuarios (`UsuarioService.obtenerTodosLosUsuarios`).
  - `GET /users/update` y `POST /users/update` : formulario y guardado. Si el campo `password` viene vacío en el POST se conserva la contraseña existente.
  - `GET /users/change-password` y `POST /users/change-password` : formularios y lógica para cambiar contraseña; valida la contraseña actual y la confirmación.
  - `GET /users/delete?email=...` : elimina usuario por email.

---

# Servicios

Resumen de las interfaces de servicio y sus implementaciones.

## `LibrosService` (interfaz)

- **Paquete:** `com.example.evaluacion.service`
- **Métodos:**
  - `libros guardarLibro(libros libro)` : guarda o actualiza un libro.
  - `void eliminarLibro(String id)` : elimina un libro por su ISBN.
  - `libros obtenerLibroPorId(String id)` : obtiene libro por ISBN (o `null`).
  - `List<libros> obtenerTodosLosLibros()` : devuelve todos los libros.
  - `List<libros> obtenerLibrosPorUsuario(String email)` : devuelve libros cuyo `owner.email` coincide.

## `LibroServiceImpl` (implementación)

- **Paquete:** `com.example.evaluacion.service.impl`
- **Características:**
  - Anotada con `@Service`.
  - Usa `ILibrosDao` para persistencia.
  - Métodos anotados con `@Transactional`.
  - Implementa las operaciones CRUD declaradas en la interfaz.

## `UsuarioService` (interfaz)

- **Paquete:** `com.example.evaluacion.service`
- **Métodos:**
  - `void eliminarUsuario(String email)`
  - `usuarios guardarUsuario(usuarios usuario)`
  - `usuarios obtenerUsuarioPorEmail(String email)`
  - `List<usuarios> obtenerTodosLosUsuarios()`

## `UsuarioServiceImpl` (implementación)

- **Paquete:** `com.example.evaluacion.service.impl`
- **Características:**
  - Anotada con `@Service`.
  - Inyecta `IUsuariosDao` con `@Autowired`.
  - Métodos anotados con `@Transactional`.
  - `obtenerTodosLosUsuarios()` construye una `ArrayList` y acumula los elementos devueltos por `usuarioDao.findAll()`.

---

# DAOs (Repositorios JPA)

Resumen de los repositorios JPA presentes en el proyecto.

## `ILibrosDao`

- **Paquete:** `com.example.evaluacion.dao`
- **Declaración:** `public interface ILibrosDao extends JpaRepository<libros, String>`
- **Consultas adicionales:**
  - `List<libros> findByOwner_Email(String email)` : devuelve libros filtrados por `owner.email`.

## `IUsuariosDao`

- **Paquete:** `com.example.evaluacion.dao`
- **Declaración:** `public interface IUsuariosDao extends JpaRepository<usuarios, String>`
- **Notas:** No contiene métodos personalizados; hereda operaciones básicas de `JpaRepository`.

---

# Entidades JPA

Descripción de las entidades mapeadas a la base de datos.

## `libros`

- **Paquete:** `com.example.evaluacion.entity`
- **Tabla:** `libros` (por `@Table(name = "libros")`).
- **Identificador:** `@Id` campo `isbn` (`String`, `@Column(nullable = false, unique = true)`).
- **Campos relevantes:**
  - `String titulo`
  - `String autor`
  - `Integer rating`
  - `String categoria`
  - `Integer paginas`
  - `String resena`
  - `LocalDate fechaInicio`
  - `LocalDate fechaFin`
  - `String estado` (por ejemplo `"leido"` o null)
  - `usuarios owner` : relación `@ManyToOne` con `@JoinColumn(name = "owner_email")` (propietario del libro)

- **Comportamiento observado en controladores:**
  - ISBN se normaliza eliminando caracteres no alfanuméricos y convirtiendo a mayúsculas.
  - La aplicación valida que el ISBN normalizado tenga exactamente 13 caracteres antes de aceptar creación o cambios.

## `usuarios`

- **Paquete:** `com.example.evaluacion.entity`
- **Tabla:** `usuarios` (por `@Table(name = "usuarios")`).
- **Identificador:** `@Id` campo `email` (`String`, `@Column(nullable = false, unique = true)`).
- **Campos relevantes:**
  - `String nombre`
  - `String apellido`
  - `String email` (clave primaria)
  - `String password` (texto plano en el código actual)

---