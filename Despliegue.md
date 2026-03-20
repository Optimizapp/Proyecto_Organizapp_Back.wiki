Despliegue

El backend de **Organizapp** fue configurado para ejecutarse en entornos locales y preparado para su despliegue en entornos productivos utilizando tecnologías modernas.

* Ejecución en entorno local

Para ejecutar el proyecto de manera local se deben seguir los siguientes pasos:

1. Clonar el repositorio:
   ```bash
   git clone <url-del-repositorio>

2. Ingresar al directorio del proyecto:

cd Proyecto_Organizapp_Back

3. Configurar variables de entorno:

DB_PASSWORD (contraseña de la base de datos)

4. Ejecutar la aplicación:

./mvnw spring-boot:run

* Base de datos

El sistema utiliza una base de datos PostgreSQL remota con la siguiente configuración:

URL: jdbc:postgresql://190.146.2.119:2345/grupo14

Usuario: grupo14_user

Contraseña: definida mediante variable de entorno (DB_PASSWORD)

Se utiliza Spring Data JPA para la persistencia y la creación automática del esquema mediante ddl-auto=update.

* Docker

El proyecto está preparado para ser contenerizado utilizando Docker, lo que permite:

Portabilidad del sistema

Consistencia entre entornos

Facilidad de despliegue

* Kubernetes

Se contempló el uso de Kubernetes para el despliegue del sistema, permitiendo:

Escalabilidad

Orquestación de contenedores

Gestión eficiente de recursos

* Seguridad

Se implementaron buenas prácticas de seguridad:

Uso de variables de entorno para credenciales

No se almacenan contraseñas directamente en el código

Separación de configuraciones mediante perfiles

* Resultado

El sistema puede ejecutarse correctamente en entorno local y se encuentra preparado para su despliegue en entornos más avanzados, cumpliendo con buenas prácticas de desarrollo y seguridad.