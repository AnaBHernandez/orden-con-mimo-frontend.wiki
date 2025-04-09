# Orden con MIMO Frontend - Wiki

Bienvenido a la documentación oficial del frontend de **Orden con MIMO**, una aplicación de organización personal basada en el método MIMO (Mírate, Imagina, Muévete, Ordena) con temática de reino fantástico.

## 📑 Índice
- Visión general del proyecto
- Arquitectura
- Guía de instalación
- Estructura del proyecto
- Estilos y tema
- API y comunicación con backend
- Diario de desarrollo
- Problemas y soluciones

---

## Visión general del proyecto

**"Orden con MIMO"** es una aplicación de organización personal que implementa el método MIMO para ayudar a los usuarios a gestionar sus tareas y espacios. La aplicación está construida con una arquitectura separada, con un frontend basado en Spring Boot con Thymeleaf y un backend Spring Boot que proporciona APIs REST.

El frontend implementa una interfaz de usuario con temática de reino fantástico, donde cada categoría MIMO tiene un color distintivo:

- **Mírate:** Púrpura (#614385)
- **Imagina:** Dorado (#F1C40F)
- **Muévete:** Naranja (#E67E22)
- **Ordena:** Verde (#27AE60)

El esquema de colores principal de la aplicación es:

- **Primary:** #98D8C8 (Verde menta)
- **Accent:** #F5E6A8 (Amarillo suave)
- **Secondary:** #89CFF0 (Azul bebé)

---

## Arquitectura

La aplicación sigue una arquitectura separada:

- **Frontend:** Spring Boot con Thymeleaf (Puerto 8081)
  - Renderizado de páginas con Thymeleaf
  - JavaScript para interactividad y comunicación con la API
  - CSS para estilos y tema de Reino MIMO

- **Backend:** Spring Boot REST API (Puerto 8080)
  - APIs REST para la gestión de espacios y tareas
  - Organizado por componentes funcionales
  - Configuración CORS para permitir comunicación desde el frontend

La comunicación entre frontend y backend se realiza mediante llamadas HTTP a las APIs REST expuestas por el backend.

---

## Guía de instalación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/orden-con-mimo-frontend.git
   cd orden-con-mimo-frontend
   ```

2. **Compilar el proyecto:**
   ```bash
   ./mvnw clean package
   ```

3. **Ejecutar la aplicación:**
   ```bash
   ./mvnw spring-boot:run
   ```

Accede a la aplicación en: [http://localhost:8081](http://localhost:8081)

**Nota:** Asegúrate de que el backend esté ejecutándose en el puerto 8080 antes de utilizar las funcionalidades que requieren comunicación con la API.

---

## Estructura del proyecto

La estructura del proyecto sigue una organización por componentes funcionales, similar al backend:

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── ordenconmimo/
│   │           └── orden_con_mimo_frontend/
│   │               ├── controllers/
│   │               │   └── HomeController.java
│   │               └── config/
│   └── resources/
│       ├── static/
│       │   ├── css/
│       │   │   └── mimo-theme.css
│       │   ├── js/
│       │   │   ├── comun/
│       │   │   │   ├── app.js
│       │   │   │   └── config.js
│       │   │   ├── tarea/
│       │   │   │   └── tarea.js
│       │   │   └── espacio/
│       │   │       └── espacio.js
│       │   └── img/
│       └── templates/
│           ├── index.html
│           ├── tarea/
│           │   └── index.html
│           └── espacio/
│               └── index.html
```

Esta estructura está organizada por componentes funcionales en lugar de por capas técnicas, lo que mejora la cohesión y mantenibilidad del código.

---

## Estilos y tema

El frontend implementa el tema **"Reino MIMO"** con los colores característicos:

### Colores de categorías MIMO
- **Mírate:** Púrpura (#614385)
- **Imagina:** Dorado (#F1C40F)
- **Muévete:** Naranja (#E67E22)
- **Ordena:** Verde (#27AE60)

### Colores principales de la aplicación
- **Primary:** #98D8C8 (Verde menta)
- **Accent:** #F5E6A8 (Amarillo suave)
- **Secondary:** #89CFF0 (Azul bebé)

Estos colores están definidos en `mimo-theme.css` y se utilizan de manera consistente en toda la aplicación.

---

## API y comunicación con backend

El frontend se comunica con el backend a través de las siguientes APIs:

### API de Tareas
- **GET** `/api/tareas`: Obtener todas las tareas
- **GET** `/api/tareas/{id}`: Obtener una tarea específica
- **POST** `/api/tareas`: Crear una nueva tarea
- **PUT** `/api/tareas/{id}`: Actualizar una tarea existente
- **DELETE** `/api/tareas/{id}`: Eliminar una tarea
- **PATCH** `/api/tareas/{id}/completar`: Marcar una tarea como completada

### API de Espacios
- **GET** `/api/espacios`: Obtener todos los espacios
- **GET** `/api/espacios/{id}`: Obtener un espacio específico
- **POST** `/api/espacios`: Crear un nuevo espacio
- **PUT** `/api/espacios/{id}`: Actualizar un espacio existente
- **DELETE** `/api/espacios/{id}`: Eliminar un espacio
- **GET** `/api/espacios/{id}/tareas`: Obtener tareas de un espacio


