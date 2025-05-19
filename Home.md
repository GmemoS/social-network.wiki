## Visión General

La aplicación está diseñada siguiendo los principios de la **Clean Architecture**, que promueven la separación de responsabilidades y aseguran que la lógica de negocio se mantenga independiente de frameworks, bases de datos o cualquier otro servicio externo. Esta arquitectura facilita la escalabilidad, el mantenimiento, y la facilidad de pruebas mediante capas bien definidas con roles específicos.

## Componentes Principales

### Capa de Casos de Uso

- **Responsabilidad**: Encapsular las reglas de negocio de la aplicación y coordinar la ejecución de operaciones de negocio.
- **Ejemplos**: `PublicationUseCase`, `TimelineUseCase`, `FollowUseCase`.
- **Funciones**: Manejan la lógica de creación de publicaciones, gestión de cronologías, y relaciones de seguimiento entre usuarios.

### Capa de Dominio

- **Responsabilidad**: Contener las entidades del negocio y la lógica central de la aplicación.
- **Ejemplos**: `Publication`, `Timeline`, `Follow`.
- **Definición**: Modelos que determinan los atributos y relaciones dentro del sistema.

### Capa de Infraestructura

- **Responsabilidad**: Gestionar la interacción con sistemas externos, como bases de datos y servidores web.
- **Componentes Principales**: Definidos por interfaces de repositorio que permiten la inyección de dependencias.
- **Repositorios**: `PublicationRepository`, `FollowRepository`, `TimelineRepository`.

## Base de Datos en Memoria

Actualmente, el proyecto utiliza una base de datos en memoria para simplificar el desarrollo y prueba. Sin embargo para un ambiente productivo se recomendaría utilizar un sistema mixto de SQL y NoSQL:

- **Información de cuentas de usuario**: PostgreSQL, esto debido a su capacidad para garantizar la consistencia de datos, ejecutar consultas complejas y ofrecer características de seguridad.
- **Publicaciones y cronologías**: Cassandra, esto por su escalabilidad horizontal, alta disponibilidad y rendimiento optimizado para operaciones intensivas de lectura/escritura, lo que lo hace perfecto para datos sociales masivos y distribuidos.

Esta combinación equilibrada permite asegurar la integridad de los datos críticos mientras se proporciona rendimiento y escalabilidad para datos de alta interacción.

## Cola de procesamiento

El sistema actual simula una cola de procesamiento para propagar publicaciones en las cronologías de los seguidores. En un entorno de producción, se recomienda implementar:

- **Amazon SQS**: Para manejar las colas de mensajes, asegurando la entrega eficiente y fiable de publicaciones a procesar.
- **AWS Lambda**: Para ejecutar las tareas de propagación de cronologías de manera escalable y sin necesidad de servidores fijos, optimizando los costos y adaptándose a variaciones en la carga de trabajo.

Esta configuración permitirá un procesamiento altamente escalable y eficiente, alineándose con los objetivos del sistema para soportar una gran base de usuarios y volúmenes de datos.