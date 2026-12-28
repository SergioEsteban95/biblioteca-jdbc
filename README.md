# Biblioteca JDBC — CRUD con PostgreSQL y patrón DAO

Prácticas de **Acceso a Datos (2.º DAM)** centradas en la conexión de una aplicación Java con PostgreSQL mediante JDBC puro, gestión de configuración externa con `.properties` y operaciones CRUD completas usando el patrón **DAO**.

## Tecnologías utilizadas

- **Java 21**
- **Maven** (driver `org.postgresql:postgresql:42.7.3`)
- **PostgreSQL 18**

## Estructura del proyecto

```text
src/main/
├── java/com/dam/ad/
│   ├── app/
│   │   ├── Main.java          # Práctica 1: listado inicial con findAll()
│   │   └── CrudDemo.java      # Práctica 2: flujo CRUD completo (insert -> findById -> update -> delete)
│   ├── dao/
│   │   └── LibroDao.java      # Consultas parametrizadas (findAll, findById, insert, update, deleteById)
│   ├── db/
│   │   └── Db.java            # Carga de db.properties y obtención de Connection
│   └── model/
│       └── Libro.java         # Modelo de dominio con id nullable y getters/setters
└── resources/
    └── db.properties.example  # Plantilla de configuración de conexión
