# 📚 Documentación Base de Datos H2 - Proyecto "Orden con MIMO"

## 🛠️ Configuración de la Base de Datos H2

La aplicación **Orden con MIMO** utiliza **H2** como base de datos en memoria para desarrollo y pruebas. A continuación se detalla su configuración y uso.

🗂️ Estructura del Esquema (schema.sql)
El archivo schema.sql define la estructura de las tablas principales:

## Tabla de usuarios
```
CREATE TABLE IF NOT EXISTS usuario (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE,
    password VARCHAR(255),
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Tabla de espacios (categorías MIMO)
```
CREATE TABLE IF NOT EXISTS espacio (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    descripcion VARCHAR(1000),
    icono VARCHAR(100),
    color VARCHAR(20),
    usuario_id BIGINT,
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (usuario_id) REFERENCES usuario(id)
);
```

## Tabla de tareas
```
CREATE TABLE IF NOT EXISTS tarea (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    descripcion VARCHAR(1000),
    categoria VARCHAR(50),
    fecha_creacion TIMESTAMP,
    fecha_limite DATE,
    completada BOOLEAN DEFAULT FALSE,
    usuario_id BIGINT,
    espacio_id BIGINT,
    FOREIGN KEY (usuario_id) REFERENCES usuario(id),
    FOREIGN KEY (espacio_id) REFERENCES espacio(id)
);
```

## 📝 Datos de Ejemplo (data-dev.sql)
## El archivo data-dev.sql carga datos iniciales para desarrollo y pruebas:
```
-- Usuario por defecto
INSERT INTO usuario (id, nombre, email, password, fecha_creacion) 
VALUES (1, 'Mi Nombre', 'hola@ordenconmimo.com', 'password', CURRENT_TIMESTAMP);

-- Espacios MIMO
INSERT INTO espacio (id, nombre, descripcion, icono, color, usuario_id, fecha_creacion) 
VALUES 
(1, 'Mírate', 'Espacio para tareas de autocuidado y reflexión', 'user', '#614385', 1, CURRENT_TIMESTAMP),
(2, 'Imagina', 'Espacio para tareas creativas y de planificación', 'lightbulb', '#F1C40F', 1, CURRENT_TIMESTAMP),
(3, 'Muévete', 'Espacio para tareas de actividad y acción', 'running', '#E67E22', 1, CURRENT_TIMESTAMP),
(4, 'Ordena', 'Espacio para tareas de organización y estructura', 'list-check', '#27AE60', 1, CURRENT_TIMESTAMP);

-- Tareas para "Mírate"
INSERT INTO tarea (id, nombre, descripcion, completada, categoria, fecha_creacion, fecha_limite, espacio_id, usuario_id) 
VALUES 
(1, 'Reflexionar sobre mi desarrollo profesional', 'Dedicar 20 minutos a evaluar mi situación actual y definir áreas de mejora', false, 'MIRATE', CURRENT_TIMESTAMP, DATEADD('DAY', 2, CURRENT_TIMESTAMP), 1, 1),
(5, 'Preparar espacio tranquilo para leer', 'Acondicionar rincón de lectura con iluminación adecuada y cojines cómodos', false, 'MIRATE', CURRENT_TIMESTAMP, DATEADD('DAY', 5, CURRENT_TIMESTAMP), 1, 1),
(9, 'Sesión de meditación matutina', 'Dedicar 15 minutos a meditar enfocándome en la respiración', false, 'MIRATE', CURRENT_TIMESTAMP, DATEADD('DAY', 1, CURRENT_TIMESTAMP), 1, 1),
(13, 'Disfrutar de baño relajante', 'Prepararme un baño con sales y música tranquila', false, 'MIRATE', CURRENT_TIMESTAMP, DATEADD('DAY', 1, CURRENT_TIMESTAMP), 1, 1);
```

## 🔍 Comandos y Consultas Útiles
## Verificación de Tablas

```
SHOW COLUMNS FROM espacio;
SHOW COLUMNS FROM tarea;
SHOW COLUMNS FROM usuario;
```

## Consultas para Análisis MIMO
```
-- Espacios MIMO con sus colores
SELECT id, nombre, descripcion, icono, color 
FROM espacio 
ORDER BY id;
```

## Tareas por categoría MIMO
```
SELECT 
    e.nombre AS espacio_mimo, 
    e.color,
    t.nombre AS tarea, 
    t.descripcion,
    CASE WHEN t.completada THEN 'Completada' ELSE 'Pendiente' END AS estado,
    t.fecha_limite
FROM tarea t
JOIN espacio e ON t.espacio_id = e.id
ORDER BY e.id, t.nombre;
```
## Estadísticas de tareas por categoría MIMO

```
SELECT 
    e.nombre AS categoria_mimo, 
    e.color,
    COUNT(t.id) AS total_tareas,
    SUM(CASE WHEN t.completada THEN 1 ELSE 0 END) AS completadas,
    SUM(CASE WHEN t.completada = FALSE THEN 1 ELSE 0 END) AS pendientes
FROM espacio e
LEFT JOIN tarea t ON e.id = t.espacio_id
GROUP BY e.nombre, e.color
ORDER BY e.id;
```

## 🌐 Acceso a la Consola H2
```
Pasos para acceder a la consola web de H2:

Iniciar la aplicación backend.

Acceder en navegador a: http://localhost:8082/h2-console

Configurar conexión:

JDBC URL: jdbc:h2:mem:mimodb

Usuario: sa

Contraseña: (dejar en blanco)
```

## 🔄 Reinicio de la Base de Datos
```
# Limpiar el proyecto (eliminar carpeta target)
./mvnw clean

## 🧪 Compilar el proyecto
./mvnw compile

##  Ejecutar la aplicación
./mvnw spring-boot:run
```
🧪 Ejecución de Pruebas
# Ejecutar todas las pruebas
```
./mvnw test
```


