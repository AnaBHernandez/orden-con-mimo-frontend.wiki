📚 Documentación Base de Datos H2 - Proyecto "Orden con MIMO"

## Ver todas las tareas
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea;
```
Ver tareas por categoría MIMO
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE categoria = 'MIRATE';
```

## Ver más categorías
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE categoria = 'IMAGINA';
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE categoria = 'MUEVETE';
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE categoria = 'ORDENA';
```

## Ver tareas pendientes (no completadas)
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE completada = false;
```

## Ver tareas con fecha límite próxima (próximos 3 días)
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE fecha_limite <= DATEADD('DAY', 3, CURRENT_DATE);
```

## Buscar tareas por palabras clave en nombre o descripción
```
SELECT id, nombre, descripcion, categoria, 
       CAST(fecha_creacion AS DATE) as fecha_creacion, 
       fecha_limite, 
       completada
FROM tarea 
WHERE nombre LIKE '%organizar%' OR descripcion LIKE '%organizar%';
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


