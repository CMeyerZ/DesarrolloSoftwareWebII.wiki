# Documentación del proyecto — Visión general

Resumen:
- Proyecto Spring Boot con arquitectura MVC para gestión de usuarios y libros.
- Paquetes documentados: controllers, service, dao, entity, templates (vistas).
- Esta documentación explica responsabilidad de cada clase, flujos principales, puntos de integración y rutas esperadas.

Convenciones usadas:
- Controllers manejan peticiones HTTP y retornan vistas Thymeleaf.
- Services contienen la lógica de negocio y usan los DAOs para persistencia.
- DAOs son interfaces de Spring Data (JpaRepository u otra) que exponen CRUD.
- Entities representan tablas de la base de datos.

Siguientes archivos de la documentación:
- docs/controllers.md
- docs/service.md
- docs/dao.md
- docs/entities.md
- docs/templates.md

# Package: controllers

Este documento describe cada controlador y su responsabilidad, rutas esperadas, parámetros y comportamiento general.

## com.example.evaluacion.controllers.ViewController
Responsabilidad:
- Servir vistas públicas y páginas generales (p. ej. `/`, `/home`, `/index`).
Rutas/acciones típicas:
- GET `/` o `/index` → retorna `index.html`.
Notas:
- No contiene lógica de negocio; delega a servicios si necesita datos dinámicos.

## com.example.evaluacion.controllers.auth.LoginController
Responsabilidad:
- Manejar autenticación y flujo de inicio de sesión/registro.
Rutas/acciones típicas:
- GET `/login` → retorna `login.html`.
- POST `/login` → procesa credenciales (delegando a UsuarioService).
- GET `/registro` → retorna `registro.html`.
- POST `/registro` → crea nuevo usuario (validación y persistencia).
Parámetros y validaciones:
- Campos esperados: email/username, password y posibles confirmaciones.
- Validar existencia previa del usuario y manejo de errores (mensajes en la vista).
Notas de seguridad:
- Passwords deben guardarse hasheadas (bcrypt u otro). Si no está implementado, documentar y corregir.

## com.example.evaluacion.controllers.libros.LibrosController
Responsabilidad:
- CRUD de libros y vistas relacionadas (`list`, `crear`, `editar`).
Rutas/acciones típicas:
- GET `/libros` → lista libros → retorna `forms/list.html` o similar.
- GET `/libros/crear` → formulario creación → `forms/form-crear.html`.
- POST `/libros` → guardar nuevo libro (validación).
- GET `/libros/editar/{id}` → formulario edición → `forms/form-editar.html`.
- POST `/libros/editar/{id}` o PUT → actualizar libro.
- POST/DELETE `/libros/{id}/eliminar` → eliminar libro.
Interacciones:
- Usa `LibrosService` para las operaciones de negocio/persistencia.
Errores comunes:
- Manejar entidad no encontrada (404) y validaciones de campos.

## com.example.evaluacion.controllers.users.UserController
Responsabilidad:
- Gestión y administración de usuarios (listado, edición, perfil).
Rutas/acciones típicas:
- GET `/usuarios` → lista usuarios.
- GET `/usuarios/editar/{id}` → formulario edición usuario.
- POST `/usuarios/editar/{id}` → actualizar datos de usuario.
- Acciones de habilitar/deshabilitar o eliminar según implementación.
Interacciones:
- Usa `UsuarioService`.
Notas:
- Controlar visibilidad de rutas según roles (si aplica).

### Observaciones generales sobre controllers
- Validar inputs y mostrar mensajes de error en las plantillas (atributos del modelo).
- Usar Redirect-after-POST para evitar reenvíos.
- Manejo de excepciones: se recomienda usar @ControllerAdvice para errores comunes.

# Package: service

Describe interfaces y implementaciones del servicio (lógica de negocio).

## com.example.evaluacion.service.LibrosService (interface)
Responsabilidad:
- Definir operaciones sobre libros: listar, obtener por id, crear, actualizar, eliminar y posiblemente búsquedas.
Métodos esperados (ejemplo):
- List<libros> findAll();
- Optional<libros> findById(Long id);
- libros save(libros libro);
- void deleteById(Long id);

## com.example.evaluacion.service.UsuarioService (interface)
Responsabilidad:
- Operaciones sobre usuarios: registro, búsqueda por credenciales, listado, actualización.
Métodos esperados:
- usuarios findByEmail(String email) o Optional<usuarios> findById(Long id);
- usuarios save(usuarios usuario);
- List<usuarios> findAll();

## com.example.evaluacion.service.impl.LibroServiceImpl
Responsabilidad:
- Implementación concreta de LibrosService.
Comportamiento:
- Inyecta ILibrosDao para realizar operaciones.
- Implementa validaciones adicionales antes de persistir (por ejemplo, campos obligatorios, formato).
- Maneja conversiones entre DTOs y entidades si aplica.

## com.example.evaluacion.service.impl.UsuarioServiceImpl
Responsabilidad:
- Implementación concreta de UsuarioService.
Comportamiento:
- Registra usuarios hasheando contraseñas.
- Valida existencia duplicada.
- Provee métodos auxiliares para autenticación si no hay Spring Security configurado.

### Observaciones
- Los services no deben conocer detalles de la presentación (vistas).
- Colocar la lógica transaccional en el service y usar @Transactional si se realizan varias operaciones atómicas.

# Package: dao

Las interfaces DAO son responsables del acceso a datos. Se espera que extiendan repositorios de Spring Data.

## com.example.evaluacion.dao.ILibrosDao
Responsabilidad:
- Acceso a la tabla/entidad `libros`.
Interfaz esperada:
- interface ILibrosDao extends JpaRepository<libros, Long> { /* consultas adicionales */ }
Consultas adicionales posibles:
- List<libros> findByTituloContainingIgnoreCase(String titulo);
- List<libros> findByAutor(String autor);

## com.example.evaluacion.dao.IUsuariosDao
Responsabilidad:
- Acceso a la tabla/entidad `usuarios`.
Interfaz esperada:
- interface IUsuariosDao extends JpaRepository<usuarios, Long> { Optional<usuarios> findByEmail(String email); }
Notas:
- Definir índices/unique constraint en email en la entidad para evitar duplicados.

### Observaciones sobre DAOs
- Aprovechar consultas derivadas de Spring Data para evitar SQL manual.
- Añadir @Repository (opcional) para semántica, Spring detecta interfaces JpaRepository automáticamente.

# Package: entity

Descripción de entidades persistentes (modelo relacional en Java).

> Nota: los nombres de archivos son `libros.java` y `usuarios.java`. A continuación la documentación conceptual de campos comunes.

## com.example.evaluacion.entity.libros
Responsabilidad:
- Representar la entidad libro en la base de datos.
Campos esperados:
- Long id — PK (annotated @Id, @GeneratedValue)
- String titulo — título del libro
- String autor — autor
- String isbn — identificador (opcional)
- Integer anio — año de publicación (opcional)
- String descripcion — sinopsis / descripción (opcional)
Relaciones:
- Puede no tener relaciones o podría relacionarse con `usuarios` (p. ej. usuario que creó el libro).
Anotaciones recomendadas:
- @Entity, @Table(name = "libros")
- Validaciones: @NotBlank en título/autor según necesidades.

## com.example.evaluacion.entity.usuarios
Responsabilidad:
- Representar usuarios de la aplicación.
Campos esperados:
- Long id — PK
- String nombre — nombre completo
- String email — correo (único)
- String password — contraseña (almacenada hasheada)
- String rol — rol del usuario (ROLE_USER, ROLE_ADMIN) (opcional)
Relaciones:
- Puede tener lista de libros si hay relación propietario-libro.
Anotaciones recomendadas:
- @Entity, @Table(name = "usuarios")
- @Column(unique = true) en email
- Validaciones: @Email, @NotBlank.

### Observaciones sobre entidades
- Nunca almacenar contraseñas en texto plano.
- Añadir equals/hashCode con el ID y usar DTOs para exposición en vistas/APIs si fuera necesario.

# Plantillas (Thymeleaf) y recursos estáticos

Ubicación: src/main/resources/templates y static

## Templates principales
- index.html — Página de inicio.
- login.html — Formulario de acceso.
- registro.html — Formulario de registro de usuario.

## Forms (libros)
- forms/form-crear.html — Formulario para crear un libro.
- forms/form-editar.html — Formulario para editar un libro.
- forms/list.html — Lista de libros (tabla o cards).

## Fragments
- fragments/navbar.html — Barra de navegación reutilizable.
- fragments/footer.html — Pie de página.

## Estilos
- static/css/main.css — Reglas CSS globales.

### Notas de integración
- Los controllers deben poblar el Model con atributos esperados en las plantillas (p. ej. "libros", "usuario", "errores").
- Usar fragments para consistencia (navbar/footer).
- Controlar mensajes flash (RedirectAttributes) para notificaciones post-redirect.

