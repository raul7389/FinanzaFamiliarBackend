# FinanzaFamiliar Backend

Módulo backend desarrollado en **Java 17** y **Apache Maven** para la gestión de usuarios y movimientos financieros familiares con persistencia en **MySQL** mediante **JDBC**.

> **Evidencia:** GA7-220501096-AA2-EV01 — Codificación de módulos del software según requerimientos del proyecto  
> **Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) — SENA (Ficha 3336061)  
> **Autor:** Raúl Ricardo Gómez Zamudio

---

## Stack Tecnológico

* **Lenguaje:** Java 17 (OpenJDK)
* **Gestor de dependencias y compilación:** Apache Maven 3.x
* **Base de datos:** MySQL 8.x
* **Conectividad:** JDBC (`mysql-connector-j`)
* **Control de versiones:** Git / GitHub

---

## Arquitectura del Proyecto

El código sigue el patrón **DAO (Data Access Object)** separando el modelo de dominio, la conexión a base de datos, el acceso a datos y el punto de entrada:
```text
FinanzaFamiliarBackend/
├── pom.xml
├── sql/
│   ├── crear_usuario_bd.sql
│   └── finanzafamiliar_movimientos.sql
└── src/main/java/com/finanzafamiliar/contabilidad/
    ├── app/
    │   └── Main.java
    ├── conexion/
    │   └── ConexionBD.java
    ├── dao/
    │   ├── MovimientoDAO.java
    │   └── UsuarioDAO.java
    └── modelo/
        ├── Movimiento.java
        └── Usuario.java
```

---

## Funcionalidades Implementadas (CRUD)

| Entidad | Operaciones JDBC (`PreparedStatement`) |
| :--- | :--- |
| **Usuario** | Inserción, consulta general, consulta por ID, actualización de datos y eliminación |
| **Movimiento** | Registro de ingresos/gastos, listado completo, búsqueda por ID, edición y borrado |

---

## Instalación y Ejecución

1. **Clonar el repositorio:** `git clone [https://github.com/raul7389/FinanzaFamiliarBackend.git](https://github.com/raul7389/FinanzaFamiliarBackend.git)`
2. **Preparar la base de datos en MySQL:** Ejecuta primero `sql/crear_usuario_bd.sql` y luego `sql/finanzafamiliar_movimientos.sql`. Si tus credenciales locales son distintas, ajústalas en `ConexionBD.java`.
3. **Compilar el proyecto:** Ejecuta `mvn clean compile` en la raíz del proyecto.
4. **Ejecutar las pruebas:** Corre la clase `com.finanzafamiliar.contabilidad.app.Main` desde VS Code o IntelliJ para validar la conexión JDBC y el ciclo CRUD completo sobre usuarios y movimientos.