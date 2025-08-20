# 📚 Challenge Literalura - #AluraLatam - Oracle Next Education G8

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-F2F4F9?style=for-the-badge&logo=spring-boot)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

---

## 📝 Descripción

**LiterAlura** es una aplicación de consola desarrollada como parte del Challenge del programa **ONE (Oracle Next Education)** en colaboración con **Alura**. El proyecto consolida habilidades en **Java**, **Spring Boot** y **persistencia de datos**, integrando una API externa para enriquecer la experiencia.

La aplicación se conecta a la API de [Gutendx](https://gutendx.com/) para consultar información sobre libros y autores, almacenándola en una base de datos PostgreSQL. Luego permite realizar búsquedas, filtros y consultas desde una interfaz de consola amigable.

---

## ✨ Características Principales

- 🔍 Búsqueda de libros por título desde la API Gutendx
- 🗃️ Registro automático de libros y autores en PostgreSQL
- 🧠 Consultas por idioma, período histórico y autor
- 📋 Listado completo de libros y autores registrados
- 🖥️ Interfaz de consola clara y navegable

---

## ⚙️ Tecnologías Utilizadas

| Tecnología        | Propósito                            |
|-------------------|--------------------------------------|
| Java 17+          | Lenguaje principal                   |
| Spring Boot       | Framework backend                    |
| Spring Data JPA   | Acceso y persistencia de datos       |
| PostgreSQL        | Base de datos relacional             |
| Gutendx API       | Fuente externa de datos bibliográficos |
| Jackson           | Mapeo de JSON a objetos Java         |
| Maven             | Gestión de dependencias              |

---

## 📂 Arquitectura del Proyecto


```
src/
├── main/java/com/alura/literalura/
│   ├── model/          # Entidades JPA y Record JSON Mapping
│   ├── repository/     # Repositorios Spring Data
│   ├── service/        # Lógica de negocio
│   └── LiteraluraApplication.java
└── resources/
    └── application.properties
```

## 📋 Requisitos previos:

- **Java 17** o superior
- **PostgreSQL 12** o superior
- **Maven 3.6** o superior
- **Jackson 2.16.0** o superior

## Instalación y Configuración

### 1. Clonar el repositorio
```bash
git clone [https://github.com/CloRevollo/challenge-literalura.git](https://github.com/CloRevollo/challenge-literalura.git)
```

### 2. Configurar la base de datos
```sql
CREATE DATABASE literalura;
```

### 3. Configurar el archivo: application.properties
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/literalura
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
---

## Guía de Uso

1. **Inicio**: Ejecutá la aplicación desde tu IDE o terminal y te aparecerá el menú principal
2. **Primera búsqueda**: Usá la opción 1 para realizar tu primera búsqueda y registrar tu primer libro
3. **Exploración**: Una vez tengas datos, explora las demás opciones/funcionalidades del menú
4. **Navegación**: Usa los números del **1-5** para navegar y salí del sistema con la opción **0**.
