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