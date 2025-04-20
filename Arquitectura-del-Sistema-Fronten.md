# 🏰 Planos de la Torre del Salón Real (Frontend)

Este pergamino real describe la estructura y organización del Reino MIMO tras la separación de las Torres principales.



## 🌐 El Gran Mapa del Reino

El Reino MIMO se divide en dos grandes torres:

- **Torre del Consejo (Backend)** 🔙: Centro de sabiduría que proporciona decretos y servicios a través de mensajeros reales (API REST).
- **Torre del Salón Real (Frontend)** 🖼️: La fachada visible del reino donde los ciudadanos interactúan con los servicios reales, decorada con el emblema de las cuatro provincias MIMO.



## 📁 Planos de las Torres

### Torre del Consejo (Backend)

La Torre del Consejo está organizada por provincias y servicios:

- `usuario`: Registros de ciudadanos y sus misiones.
- `espacio`: Territorios y jurisdicciones del reino.
- `seguridad`: Guardia real y protocolos de acceso.
- `comun`: Recursos compartidos por todas las provincias.
- `config`: Decretos generales del reino.

### Torre del Salón Real (Frontend)

La Torre del Salón Real se estructura de la siguiente manera:

- `pages`: Salones reales según función (misiones, territorios, etc.).
- `assets/css`: Tapices y decoraciones visuales (tema Reino MIMO).
- `assets/js`: Pergaminos mágicos (scripts) organizados por provincia.
- `assets/img`: Emblemas, estandartes y otros símbolos del reino.


## 📱 Niveles de la Torre del Salón Real

### Nivel Superior - Salones Reales 🎨

- **Tapices y Decoraciones**: HTML, CSS y pergaminos mágicos (JavaScript) para los salones.
- **Ventanas al Consejo**: Vistas a la Torre del Consejo a través de mensajeros (API REST).

### Nivel Medio - Cámara de Audiencias 💡

- Contiene el protocolo real para atender peticiones de los ciudadanos.
- Implementa ceremonias para la gestión de misiones y territorios.

### Nivel Inferior - Archivos Reales 💾

- Registros para acceso a los grandes libros del reino.
- Mapas que representan las provincias y territorios.



## 🔄 Los Mensajeros Reales (Comunicación)

- 📤 La Torre del Salón Real envía mensajeros (peticiones HTTP) a la Torre del Consejo.
- 📥 La Torre del Consejo responde con pergaminos reales (respuestas JSON).
- ⚙️ Los servicios implementan el protocolo real para cada petición.
- 💽 Los archiveros mantienen actualizado el Gran Libro del Reino.


```
+-------------------------+     +-------------------------+     +---------------------+
|    TORRE DEL SALÓN      |     |    TORRE DEL CONSEJO    |     |     GRAN ARCHIVO     |
|       REAL (8081)       |     |         (8082)          |     |                     |
+-------------------------+     +-------------------------+     +---------------------+
|  Tapices Mágicos        |<--->|  Mensajeros Reales      |<--->|  Libro Mágico H2     |
|  (Thymeleaf)            | REST|  (Spring Boot)          |     |                     |
|  Decoraciones (CSS)     |     |  Heraldos (Controladores)|    |                     |
|  Pergaminos (JavaScript)|     |  Servicios Reales       |     |                     |
+-------------------------+     +-------------------------+     +---------------------+
```


## 📊 Plano Detallado de la Torre del Salón Real

```
┌──────────────────────────────────────────────┐
│         TORRE DEL SALÓN REAL (8081)          │
└──────────────────────────────────────────────┘
               │
               ▼
┌────────────────────────────┐
│ Heraldos Reales            │
│ (Controladores)            │
│  - HomeController          │
│  - TareaController         │
│  - EspacioController       │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Tapices Mágicos            │
│ (Thymeleaf)                │
│  - index.html              │
│  - tarea/.html             │
│  - espacio/.html           │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐
│ Pergaminos (JavaScript)    │
│  - comun/                  │
│    - app.js                │
│    - config.js             │
│  - tarea/                  │
│    - tarea.js              │
│  - espacio/                │
│    - espacio.js            │
└────────────┬───────────────┘
             │
             ▼
┌────────────────────────────┐       ┌────────────────────┐
│ Decoraciones (CSS)         │       │ Emblemas (IMG)      │
│  - mimo-theme.css          │       │  - escudos          │
│  - bootstrap               │       │  - insignias        │
└────────────────────────────┘       └────────────────────┘
```

## 🌐 Rutas Reales de los Mensajeros (Endpoints)

### 📋 Misiones Reales (Tareas)

- `GET /api/tareas`: Obtener todas las misiones del reino.
- `GET /api/tareas/{id}`: Consultar una misión específica por su sello real.
- `GET /api/tareas/categoria/{categoria}`: Obtener misiones por provincia MIMO.
- `POST /api/tareas`: Crear una nueva misión real.
- `PUT /api/tareas/{id}`: Actualizar los detalles de una misión existente.
- `DELETE /api/tareas/{id}`: Retirar una misión del registro real.
- `PATCH /api/tareas/{id}/completar`: Marcar una misión como cumplida.

### 🏠 Territorios del Reino (Espacios)

- `GET /api/espacios`: Obtener un mapa de todos los territorios.
- `GET /api/espacios/{id}`: Consultar un territorio específico por su sello real.
- `POST /api/espacios`: Establecer un nuevo territorio en el reino.
- `PUT /api/espacios/{id}`: Modificar los límites o características de un territorio.
- `DELETE /api/espacios/{id}`: Retirar un territorio del mapa oficial.
- `GET /api/espacios/{id}/tareas`: Consultar todas las misiones asignadas a un territorio.
- `POST /api/espacios/{id}/tareas`: Asignar una nueva misión a un territorio.


## 📜 Glosario Mágico del Reino MIMO

- **Torre del Salón Real**: Frontend  
- **Torre del Consejo**: Backend  
- **Mensajeros Reales**: API REST  
- **Tapices Mágicos**: Plantillas Thymeleaf  
- **Decoraciones**: CSS  
- **Pergaminos**: JavaScript  
- **Heraldos**: Controladores  
- **Misiones**: Tareas  
- **Territorios**: Espacios  
- **Provincias MIMO**: Categorías  
- **Libro Mágico**: Base de datos H2

```
TORRE DEL SALÓN REAL (8081)
        |
        | Peticiones HTTP (Mensajeros)
        ▼
TORRE DEL CONSEJO (8082)
        |
        | Acceso a Datos (JPA)
        ▼
      GRAN ARCHIVO (H2)
```