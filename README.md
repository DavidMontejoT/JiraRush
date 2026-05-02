## [REST API](http://localhost:8080/doc)

## Concept:

- Spring Modulith
    - [Introduction to Spring Modulith](https://www.baeldung.com/spring-modulith)
    - [Introducing Spring Modulith](https://spring.io/blog/2022/10/21/introducing-spring-modulith)
    - [Spring Modulith - Reference documentation](https://docs.spring.io/spring-modulith/docs/current-SNAPSHOT/reference/html/)

```
  url: jdbc:postgresql://localhost:5432/jira
  username: jira
  password: CodeGymJira
```

- There are two tables, which do not have foreign keys
    - _Reference_ - directory. Make the link using _code_ (using id is not allowed, as id is tied to the environment-specific base)
    - _UserBelong_ - link users with type (owner, lead, ...) to object (task, project, sprint, ...). FK will be checked manually

## Analogues

- https://java-source.net/open-source/issue-trackers

## Testing

- https://www.youtube.com/watch?v=aEW8ZH6wj2o

List of completed tasks:
1. ✅ Comprender la estructura del proyecto (incorporación)
2. ✅ Eliminar redes sociales: Facebook
3. ✅ Mover información confidencial a archivo de propiedades separado con variables de entorno
4. ✅ Rehacer pruebas para usar base de datos en memoria H2
5. ✅ Escribir tests para todos los métodos públicos de ProfileRestController
6. ✅ Refactorizar FileUtil#upload con enfoque moderno (java.nio.file)
7. ✅ Agregar funcionalidad de etiquetas a tareas (API REST + servicio)
8. ✅ Agregar conteo de tiempo de tarea en progreso (in_progress → ready_for_review) y prueba (ready_for_review → done)
9. ✅ Escribir Dockerfile para el servidor principal
10. ✅ Escribir docker-compose para servidor + PostgreSQL + nginx
11. ✅ Agregar localización (EN + ES) para templates de email e index.html
12. ✅ Rehacer autenticación de JSESSIONID a JWT