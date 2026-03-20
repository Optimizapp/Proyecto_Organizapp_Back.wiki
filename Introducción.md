Introducción

El proyecto Organizapp Backend es un sistema desarrollado con el objetivo de gestionar procesos empresariales dentro de múltiples organizaciones, permitiendo estructurar la información de manera clara, organizada y escalable.

Este sistema hace parte de un enfoque de arquitectura moderna basada en servicios, donde cada componente cumple una responsabilidad específica dentro del flujo de la aplicación.

* Problema a resolver

Muchas organizaciones necesitan herramientas que les permitan:

- Gestionar sus procesos internos
- Administrar usuarios dentro de la empresa
- Organizar la información de manera estructurada
- Mantener control sobre sus operaciones

Sin embargo, muchas soluciones existentes no permiten una correcta separación por empresa ni una gestión clara de los procesos.

* Objetivo del proyecto

Desarrollar un backend robusto que permita:

- Gestionar múltiples empresas (Company)
- Administrar usuarios (User)
- Crear y visualizar procesos (Process)
- Exponer funcionalidades mediante una API REST
- Garantizar calidad mediante pruebas unitarias

* Enfoque de la solución

El sistema se basa en una arquitectura por capas:

-Controladores (Controller): manejan las solicitudes HTTP
-Servicios (Service): contienen la lógica de negocio
-Repositorios (Repository): gestionan la persistencia de datos
-DTOs: permiten desacoplar la API del modelo de datos

Este enfoque permite:

- Escalabilidad
- Mantenibilidad
- Bajo acoplamiento entre componentes

* Tecnologías utilizadas

El desarrollo del proyecto se realizó utilizando:

- Java
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Maven
- Docker (para despliegue)
- Kubernetes (para orquestación)

* Trabajo en equipo

El desarrollo del proyecto se llevó a cabo de manera colaborativa mediante el uso de:

- Issues de GitHub para la gestión de tareas
- Actas de reunión para seguimiento del avance
- Control de versiones con Git

Esto permitió una adecuada organización del trabajo y cumplimiento de los objetivos planteados.

* Alcance

Este proyecto corresponde al desarrollo del backend del sistema, enfocándose en:

- Modelado de entidades
- Implementación de lógica de negocio
- Exposición de servicios REST
- Validaciones y manejo de errores
- Pruebas unitarias
