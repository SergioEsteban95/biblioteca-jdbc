# Biblioteca JDBC — Primeros pasos con PostgreSQL y DAO

Práctica de **Acceso a Datos (2.º DAM)** centrada en la conexión de una aplicación Java con PostgreSQL mediante JDBC puro, gestión de configuración externa con `.properties` y mapeo de resultados relacionales a objetos usando el patrón **DAO**.

## Tecnologías utilizadas

- **Java 21**
- **Maven** (driver `org.postgresql:postgresql:42.7.3`)
- **PostgreSQL 18**

## Estructura del proyecto

```text
src/main/
├── java/com/dam/ad/
│   ├── app/
│   │   └── Main.java          # Punto de entrada y salida por consola
│   ├── dao/
│   │   └── LibroDao.java      # Consultas SQL y mapeo ResultSet -> Libro
│   ├── db/
│   │   └── Db.java            # Carga de db.properties y obtención de Connection
│   └── model/
│       └── Libro.java         # Modelo de dominio
└── resources/
    └── db.properties.example  # Plantilla de configuración de conexión
