# 🖼️ Estructura del Frontend - Orden con MIMO

Este documento describe la estructura del **proyecto frontend** de Orden con MIMO, después de su separación del backend. La implementación visual refleja los principios del método MIMO.

---

## 🌐 Arquitectura General

El sistema está compuesto por dos componentes principales:

- **🔙 Backend:** Proporciona servicios y lógica de negocio a través de una API REST.
- **🖼️ Frontend:** Interfaz visual donde los usuarios interactúan con el método MIMO.

---

## 📁 Estructura de Directorios

### Backend

Organizado por dominios funcionales:

- `usuario/` – Gestión de usuarios y tareas personales.
- `espacio/` – Administración de espacios físicos.
- `seguridad/` – Autenticación y control de acceso.
- `comun/` – Utilidades y recursos compartidos.
- `config/` – Configuración general de la aplicación.

### Frontend

Organizado en capas de presentación y funcionalidad:

- `pages/` – Vistas para tareas, espacios, etc.
- `assets/css/` – Estilos personalizados (incluye tema MIMO y Bootstrap).
- `assets/js/` – Scripts JavaScript por componente.
- `assets/img/` – Recursos gráficos e íconos.

---

## 📱 Capas del Frontend

### 🎨 Capa de Presentación

- Interfaces construidas con **HTML, CSS y JavaScript**.
- Uso de **Thymeleaf** para renderizar vistas.
- Conexión con el backend mediante **API REST**.

### 💡 Capa de Lógica

- Gestiona las interacciones del usuario.
- Implementa funciones para creación, edición y eliminación de tareas y espacios.

### 💾 Capa de Datos

- Contiene **servicios de acceso a datos** del backend.
- Modelos que representan las entidades principales como `Tarea` y `Espacio`.

---

## 📐 Diagrama Arquitectura Cliente-Servidor


```
+----------------------------+        +----------------------------+        +----------------------+
|          FRONTEND          |        |           BACKEND          |        |     BASE DE DATOS     |
|          (8081)            |        |           (8082)           |        |         (H2)          |
+----------------------------+        +----------------------------+        +----------------------+
| - HTML (Thymeleaf)         |<------>| - API REST (Spring)        |<------>| - Entidades           |
| - CSS (Bootstrap / MIMO)   |  REST  | - Controladores            |  JPA   | - Relaciones          |
| - JS (Interactividad)      |        | - Servicios / Repositorios |        | - Datos Persistentes  |
+----------------------------+        +----------------------------+        +----------------------+

```


## 📂 Diagrama Estructura del Frontend (OrdenConMIMO)

```

              OrdenConMIMO-Frontend (8081)
                        │
                        ▼
        ┌───────────────────────────────────┐
        │           Controladores           │
        │  - HomeController.java            │
        │  - TareaController.java           │
        │  - EspacioController.java         │
        └───────────────────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────┐
        │             Vistas (HTML)         │
        │  - index.html                     │
        │  - tarea/listar.html              │
        │  - espacio/detalle.html           │
        └───────────────────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────┐
        │            JavaScript             │
        │  - comun/app.js                   │
        │  - comun/config.js                │
        │  - tarea/tarea.js                 │
        │  - espacio/espacio.js             │
        └───────────────────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────┐
        │               CSS                 │
        │  - mimo-theme.css                 │
        │  - bootstrap.css                  │
        └───────────────────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────┐
        │             Imágenes              │
        │  - iconos/                        │
        │  - recursos/                      │
        └───────────────────────────────────┘
```

## 🌐 Endpoints de la API

## 📋 Gestión de Tareas
```

- `GET /api/tareas` – Obtener todas las tareas.
- `GET /api/tareas/{id}` – Consultar una tarea específica.
- `GET /api/tareas/categoria/{categoria}` – Obtener tareas por categoría MIMO.
- `POST /api/tareas` – Crear nueva tarea.
- `PUT /api/tareas/{id}` – Editar tarea existente.
- `DELETE /api/tareas/{id}` – Eliminar tarea.
- `PATCH /api/tareas/{id}/completar` – Marcar como completada.
```

##  🏠 Gestión de Espacios

```
- `GET /api/espacios` – Obtener todos los espacios.
- `GET /api/espacios/{id}` – Consultar espacio por ID.
- `POST /api/espacios` – Crear nuevo espacio.
- `PUT /api/espacios/{id}` – Editar espacio.
- `DELETE /api/espacios/{id}` – Eliminar espacio.
- `GET /api/espacios/{id}/tareas` – Consultar tareas de un espacio.
- `POST /api/espacios/{id}/tareas` – Asignar tarea a un espacio.
```

## 🔄 Flujo de Comunicación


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