📚 Documentación Base de Datos H2 - Proyecto "Orden con MIMO"

## Guía para presentación de "Orden con MIMO"
### 1. Preparación inicial
Asegúrate de que ambas aplicaciones estén ejecutándose (frontend en puerto 8081, backend en puerto 8082)
Verifica que existe un usuario y los cuatro espacios MIMO:
```
Verificar usuario
SELECT * FROM usuarios;
-- Verificar espacios MIMO
SELECT * FROM espacio;
```

### 2. Explicación del método MIMO
- Guion: "El método MIMO surgió de mi experiencia como organizadora profesional entre 2018 y 2021. Se basa en la filosofía 'tu casa es tu mente', organizando nuestras tareas en cuatro espacios fundamentales. Cada espacio tiene un color que representa su esencia:"

- Mírate (morado #614385): "Para tareas de introspección y autocuidado."
- Imagina (dorado #F1C40F): "Para tareas creativas y de planificación."
- Muévete (naranja #E67E22): "Para tareas de acción y actividad."
- Ordena (verde #27AE60): "Para tareas de organización y estructura."

### 3. Demostración del CRUD en las vistas
### A. Creación de tareas
Crea una tarea para cada espacio MIMO, explicando la relevancia de cada una:

### Para Mírate (morado):

Título: "Sesión de yoga matutina"
Descripción: "Practicar 20 minutos de yoga para comenzar el día con energía"
Categoría: MIRATE
Fecha límite: [fecha cercana]
Mientras la creas: "Las tareas de Mírate nos ayudan a conectar con nosotros mismos"

### Para Imagina (dorado):
Título: "Planificar proyecto MIMO"
Descripción: "Diseñar la estructura del proyecto para la presentación"
Categoría: IMAGINA
Fecha límite: [fecha cercana]
Mientras la creas: "Las tareas de Imagina nos ayudan a ser creativos y pensar a futuro"

### Para Muévete (naranja):
Título: "Realizar pruebas de la aplicación"
Descripción: "Ejecutar plan de pruebas para verificar funcionalidad"
Categoría: MUEVETE
Fecha límite: [fecha cercana]
Mientras la creas: "Las tareas de Muévete nos impulsan a tomar acción"

### Para Ordena (verde):
Título: "Organizar documentación del proyecto"
Descripción: "Estructurar y revisar documentos del proyecto"
Categoría: ORDENA
Fecha límite: [fecha cercana]
Mientras la creas: "Las tareas de Ordena nos ayudan a mantener estructura en nuestra vida"

### B. Edición de una tarea
Selecciona la tarea "Sesión de yoga matutina"
Modifica la descripción a: "Practicar 20 minutos de yoga para comenzar el día con energía y mindfulness"
Explica: "La aplicación permite editar tareas cuando necesitamos ajustar detalles"

### C. Marcar como completada
Selecciona la tarea "Realizar pruebas de la aplicación"
Márcala como completada
Explica: "Al completar tareas, podemos ver nuestro progreso visual en cada espacio"

### D. Eliminar una tarea
Crea una tarea adicional rápida (por ejemplo "Tarea de prueba")
Luego elimínala
Explica: "También podemos eliminar tareas cuando ya no son relevantes"

### 4. Verificación en H2 (consultas que funcionan)
Accede a la consola H2 ([http://localhost:8082/h2-console]
```
-- Ver todas las tareas creadas
SELECT 
    id,
    nombre,
    descripcion,
    categoria,
    CAST(fecha_limite AS DATE) as fecha_limite,
    CASE WHEN completada THEN 'Sí' ELSE 'No' END as completada,
    fecha_creacion
FROM tarea
ORDER BY categoria, nombre;
```
### Explicación: "Aquí podemos ver todas las tareas que hemos creado, organizadas por categoría MIMO. Cada tarea tiene su información básica, incluyendo la fecha límite y si está completada o no."
```
-- Mostrar tareas del espacio MIRATE (morado)
SELECT 
    id,
    nombre,
    descripcion,
    CAST(fecha_limite AS DATE) as fecha_limite,
    CASE WHEN completada THEN 'Sí' ELSE 'No' END as completada
FROM tarea
WHERE categoria = 'MIRATE'
ORDER BY nombre;
```
### Explicación: "Aquí vemos específicamente las tareas del espacio Mírate, que nos ayudan con el autocuidado y la introspección."
```
-- Mostrar balance de tareas por categoría MIMO
SELECT 
    categoria as espacio_mimo,
    COUNT(*) as total_tareas,
    SUM(CASE WHEN completada THEN 1 ELSE 0 END) as completadas,
    SUM(CASE WHEN NOT completada THEN 1 ELSE 0 END) as pendientes
FROM tarea
GROUP BY categoria
ORDER BY
    CASE categoria
        WHEN 'MIRATE' THEN 1
        WHEN 'IMAGINA' THEN 2
        WHEN 'MUEVETE' THEN 3
        WHEN 'ORDENA' THEN 4
        ELSE 5
    END;
```
- Explicación: "Esta consulta nos muestra la distribución de tareas entre los diferentes espacios MIMO. El objetivo del método es mantener un equilibrio entre estos cuatro espacios para una vida más organizada y consciente."
```
-- Mostrar tareas completadas
SELECT 
    id,
    nombre,
    categoria,
    CAST(fecha_limite AS DATE) as fecha_limite
FROM tarea
WHERE completada = TRUE
ORDER BY categoria, nombre;
```
- Explicación: "Aquí vemos las tareas que ya hemos completado, lo que nos permite visualizar nuestro progreso en el método MIMO."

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


