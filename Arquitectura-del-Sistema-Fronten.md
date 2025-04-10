# 🏗️ Arquitectura del Sistema Fronten

Este documento describe la estructura y organización del sistema tras la separación de los componentes frontend.

---

## 🌐 Estructura Global

El sistema se divide en dos repositorios principales:

- **Backend (Spring Boot)** 🔙: Proporciona una API REST para la gestión de tareas y espacios.
- **Frontend (HTML/CSS/JavaScript)** 🖼️: Implementa la interfaz de usuario con una temática inspirada en el Reino MIMO.

---

## 📁 Estructura del Proyecto

### Backend

El backend está organizado por funcionalidades:

- `usuario`: Gestión de usuarios y tareas.
- `espacio`: Entidades y lógica de negocio relacionadas con espacios.
- `seguridad`: Configuración de seguridad y autenticación.
- `comun`: Utilidades y componentes compartidos.
- `config`: Configuraciones generales del sistema.

### Frontend

El frontend se estructura de la siguiente manera:

- `pages`: Páginas HTML según funcionalidad (tareas, espacios, etc.).
- `assets/css`: Hojas de estilo y diseño visual (tema Reino MIMO).
- `assets/js`: Scripts JavaScript organizados por módulo.
- `assets/img`: Imágenes, íconos y otros recursos gráficos.

---

## 📱 Capas de la Aplicación

### Capa de Presentación 🎨

- **Frontend**: HTML, CSS y JavaScript para la interfaz de usuario.
- **Backend**: API REST que expone los datos al frontend.

### Capa de Servicio 💡

- Contiene la lógica de negocio.
- Implementa servicios para la gestión de tareas y espacios.

### Capa de Persistencia 💾

- Repositorios para acceso a datos.
- Entidades JPA que representan las tablas en base de datos.

---

## 🔄 Comunicación entre Componentes

- 📤 El frontend realiza peticiones HTTP a la API REST.
- 📥 El backend procesa las peticiones y devuelve respuestas JSON.
- ⚙️ Los servicios implementan la lógica de negocio.
- 💽 Los repositorios gestionan la persistencia.
---

```
## 📊 Diagrama de Arquitectura
+-------------+         +---------------+         +------------------+
| HTML/CSS/JS | <---->  |   API REST    | <---->  | H2 (en memoria)  |
| Bootstrap 5 |  HTTP   |   Spring Boot |  JPA    |                  |
+-------------+         +---------------+         +------------------+
```

---

## 🌐 Endpoints de la API

### 📋 Tareas

- `GET /api/tareas`: Obtener todas las tareas.
- `GET /api/tareas/{id}`: Obtener una tarea por ID.
- `GET /api/tareas/categoria/{categoria}`: Obtener tareas por categoría MIMO.
- `POST /api/tareas`: Crear una nueva tarea.
- `PUT /api/tareas/{id}`: Actualizar una tarea existente.
- `DELETE /api/tareas/{id}`: Eliminar una tarea.
- `PATCH /api/tareas/{id}/completar`: Marcar una tarea como completada.

### 🏠 Espacios

- `GET /api/espacios`: Obtener todos los espacios.
- `GET /api/espacios/{id}`: Obtener un espacio por ID.
- `POST /api/espacios`: Crear un nuevo espacio.
- `PUT /api/espacios/{id}`: Actualizar un espacio.
- `DELETE /api/espacios/{id}`: Eliminar un espacio.
- `GET /api/espacios/{id}/tareas`: Obtener tareas asociadas a un espacio.
- `POST /api/espacios/{id}/tareas`: Agregar una tarea a un espacio.

---


