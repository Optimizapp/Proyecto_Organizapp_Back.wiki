Arquitectura del Sistema

El backend de Organizapp fue desarrollado siguiendo una arquitectura por capas, la cual permite separar responsabilidades, facilitar el mantenimiento del código y mejorar la escalabilidad del sistema.

* Arquitectura general

El sistema está construido bajo el modelo de arquitectura en capas:

-Controller (Controladores)
-Service (Servicios)
-Repository (Repositorios)
-Model (Entidades)
-DTO (Data Transfer Objects)

Cada capa tiene una responsabilidad específica dentro del sistema.

* Capa de Controladores (Controller)

Esta capa se encarga de recibir las solicitudes HTTP desde el cliente y devolver las respuestas correspondientes.

Funciones principales:

- Exponer endpoints REST
- Validar datos de entrada
- Delegar la lógica de negocio a los servicios

Ejemplo de endpoints:

- GET /api/companies
- POST /api/companies
- PUT /api/companies/{id}
- DELETE /api/companies/{id}

* Capa de Servicios (Service)

Contiene la lógica de negocio del sistema.

Funciones principales:

- Procesar la información
- Aplicar reglas de negocio
- Manejar excepciones
- Coordinar el flujo entre controlador y repositorio

Ejemplo:

- Crear empresa
- Validar existencia de datos
- Actualizar información

* Capa de Repositorios (Repository)

Encargada de la persistencia de datos mediante Spring Data JPA.

Funciones principales:

- Acceso a la base de datos
- Operaciones CRUD
- Consultas personalizadas

Ejemplo:

- existsByNit()
- existsByName()

* Capa de Entidades (Model)

Representa las tablas de la base de datos.

Entidades principales:

- Company
- User
- Process

Cada entidad define sus atributos y relaciones.

* DTOs (Data Transfer Objects)

Se utilizan para separar la capa de persistencia de la capa de presentación.

Tipos:

- Request DTO → datos de entrada
- Response DTO → datos de salida

Beneficios:

- Evita exponer directamente las entidades
- Mejora la seguridad
- Reduce el acoplamiento

* Flujo de una solicitud

El flujo dentro del sistema es el siguiente:

1. El cliente realiza una solicitud HTTP
2. El Controller recibe la solicitud
3. El Controller llama al Service
4. El Service ejecuta la lógica de negocio
5. El Service consulta o guarda datos usando el Repository
6. El resultado se devuelve al cliente

* Base de datos

El sistema utiliza PostgreSQL como motor de base de datos.

Características:

- Conexión remota configurada
- Uso de JPA para mapeo objeto-relacional
- Generación automática de tablas (ddl-auto=update)

* Pruebas y calidad

Se implementaron pruebas unitarias para:

- Servicios
- Repositorios
- Controladores
- Entidades

Además:

- Uso de base de datos H2 para pruebas
- Validación de errores HTTP (400, 404, 409)

* Despliegue

El sistema está preparado para ser desplegado utilizando:

- Docker
- Kubernetes

Permitiendo escalabilidad y portabilidad del sistema.
