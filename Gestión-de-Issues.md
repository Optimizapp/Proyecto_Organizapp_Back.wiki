Gestión del Trabajo (Issues)

El desarrollo del backend del proyecto Organizapp se gestionó mediante el uso de issues en GitHub, permitiendo organizar el trabajo, asignar responsabilidades y hacer seguimiento al avance del proyecto.

A través de reuniones periódicas, el equipo definió tareas específicas, responsables y fechas de entrega, asegurando el cumplimiento de los objetivos.

* Metodología de trabajo

El equipo utilizó:

- GitHub Issues para dividir el trabajo
- Pull Requests para revisión de código
- Actas de reunión para seguimiento del avance
- Trabajo colaborativo por roles

* Desarrollo de Issues

* Issue #1 – Configuración de JPA y conexión a PostgreSQL

Responsable: Diego  
Estado: Completado  
Descripción: 
Se configuró el backend para usar Spring Data JPA con una base de datos PostgreSQL remota.

* Trabajo realizado:
- Configuración de dependencias (JPA, PostgreSQL, Lombok, ModelMapper)
- Configuración de conexión en application.properties
- Uso de variables de entorno para credenciales
- Activación de ddl-auto y show-sql

* Resultado:
- Conexión exitosa a la base de datos
- Creación automática del esquema

* Issue #2 – CompanyRepository

Responsable: Camila  
Estado: Completado  
Descripción: 
Se implementó la capa de persistencia para la entidad Company.
Trabajo realizado:
- Creación de CompanyRepository
- Extensión de JpaRepository
- Implementación de métodos existsByNit y existsByName
Resultado:
- Repositorio funcional detectado por Spring

* Issue #3 – CompanyService y CompanyController

Responsable: Camila  
Estado: Completado  

Descripción:
Implementación de la lógica de negocio y exposición de endpoints REST.

Trabajo realizado:
- Creación de servicios
- Implementación de CRUD
- Creación de controlador REST
Resultado:
- Endpoints funcionales probados en Postman

* Issue #4 – Pruebas Unitarias (Company)

Responsable: Diego  
Estado: Completado  
Descripción:  
Implementación de pruebas unitarias para la entidad Company.
Trabajo realizado:
- Pruebas de servicio, repositorio, controlador y entidad
- Uso de base de datos H2
- Validaciones y manejo de errores
Resultado:
- 33 pruebas ejecutadas correctamente

* Issue #5 – Perfiles y externalización de credenciales

Responsable: Andrés  
Estado: Completado  
Descripción:
Configuración de perfiles y manejo seguro de credenciales.
Resultado:
- Mejora en seguridad y despliegue

* Issue #6 – Controladores REST
Responsable: Nicolás  
Estado: Completado  
Descripción:  
Implementación de controladores REST adicionales.
Resultado:
- Exposición de nuevas funcionalidades

* Issue #7 – Repositorios faltantes

Responsable: Andrés  
Estado: Completado  

Descripción:  
Creación de repositorios faltantes para completar la arquitectura.
Resultado:
- Todas las entidades cuentan con persistencia

* Issue #8 – Servicios para User y Process

Responsable: Diego  
Estado: Completado  

Descripción:  
Implementación de servicios para User y Process siguiendo la arquitectura por capas.
Trabajo realizado:
- Creación de interfaces y clases de servicio
- Implementación de CRUD
- Uso de DTOs y ModelMapper
Resultado:
- Lógica de negocio correctamente estructurada

* Issue #9 – Pruebas Unitarias (User y Process)
Responsable: Diego  
Estado: Completado  
Descripción:  
Extensión de pruebas unitarias a nuevas entidades.
Resultado:
- Mayor cobertura del sistema

* Issue #10 – DTOs para User y Process
Responsable: Daniel  
Estado: Completado  
Descripción: 
Creación de DTOs para desacoplar la API de las entidades.
Resultado:
- Mejora en seguridad y mantenibilidad

*  Relación con las actas

El avance de los issues fue discutido y validado en reuniones del equipo.

Se asignaron tareas, se revisaron avances y se establecieron fechas de entrega, lo que permitió una correcta organización del proyecto.
