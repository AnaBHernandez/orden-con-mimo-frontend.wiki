# 🏰 Torre del Salón Real (Frontend) - Orden con MIMO

## 📖 Visión General

La Torre del Salón Real (frontend) de Orden con MIMO es una aplicación Spring Boot con Thymeleaf que proporciona la interfaz de usuario para gestionar tareas y espacios según el método MIMO. Este método, creado por Ana Belén Hernández durante su práctica como organizadora profesional (2018-2021), se basa en la filosofía de que "tu casa es tu mente", conectando la organización del espacio físico con el bienestar mental.

## 📘 Método MIMO

El método MIMO divide las tareas en cuatro dimensiones esenciales:

- **Mírate** (Morado #614385): Introspección, autoconocimiento, reflexión
- **Imagina** (Dorado #F1C40F): Creatividad, planificación, visualización
- **Muévete** (Naranja #E67E22): Acción, implementación, movimiento
- **Ordena** (Verde #27AE60): Estructura, mantenimiento, organización

## 🏛️ Arquitectura

La Torre del Salón Real está estructurada siguiendo el patrón MVC:

- **Controladores**: Gestionan las peticiones de los usuarios y la navegación
- **Servicios API**: Comunican con la Torre del Consejo (backend)
- **Vistas**: Plantillas Thymeleaf que muestran la interfaz de usuario
- **Recursos estáticos**: CSS, JavaScript e imágenes

## 🧩 Componentes Principales

### Controladores

- **HomeController**: Gestiona la página principal
- **TareaController**: Gestiona las vistas relacionadas con tareas
- **EspacioController**: Gestiona las vistas relacionadas con espacios

### Servicios API

- **TareaApiService**: Comunica con el backend para la gestión de tareas
- **EspacioApiService**: Comunica con el backend para la gestión de espacios

### Configuración

- **ThymeleafConfig**: Configura el motor de plantillas Thymeleaf
- **WebConfig**: Configura aspectos generales de la aplicación web

## 🎨 Implementación del método MIMO

### Sistema visual con los colores MIMO

La aplicación utiliza consistentemente los colores originales del método para una identificación visual inmediata:

- **Mírate**: Morado (#614385) - Para tareas de introspección y autoconocimiento
- **Imagina**: Dorado (#F1C40F) - Para tareas de creatividad y visualización
- **Muévete**: Naranja (#E67E22) - Para tareas de acción e implementación
- **Ordena**: Verde (#27AE60) - Para tareas de estructura y mantenimiento

Este sistema de colores se aplica a todos los elementos relacionados con las cuatro dimensiones, facilitando la identificación inmediata de categorías.

### Gestión completa de tareas por dimensiones MIMO

Se ha implementado la funcionalidad completa CRUD (Crear, Leer, Actualizar, Eliminar) para tareas, incluyendo:

- Formularios de creación y edición con validación
- Categorización según las cuatro dimensiones MIMO
- Visualización con colores específicos según la categoría
- Gestión de fechas límite y estados
- Mensajes de feedback con estilo coherente
- Confirmación antes de eliminar tareas

### Gestión completa de espacios

Siguiendo la filosofía de que "tu casa es tu mente", la aplicación permite la gestión completa de espacios:

- Listado de todos los espacios disponibles
- Creación y edición de espacios mediante formularios
- Visualización de tareas asociadas a cada espacio
- Vista detallada para cada espacio mostrando sus tareas
- Implementación de filtros para espacios por categoría

### Análisis visual de la distribución MIMO

La aplicación presenta una visualización clara de cómo se distribuyen las tareas entre las cuatro dimensiones mediante:

- Aplicación de colores MIMO según categoría a todos los elementos
- Iconografía personalizada para cada categoría del método
- Interfaz intuitiva que muestra la distribución de tareas

## 🔄 Comunicación con el Backend

La Torre del Salón Real se comunica con la Torre del Consejo (backend) a través de servicios API que consumen los endpoints REST. La comunicación está correctamente configurada para trabajar entre los puertos 8081 (frontend) y 8082 (backend).

## 📊 Cobertura de Pruebas

La cobertura general del frontend ha alcanzado el 70.17%, asegurando la calidad y robustez de la implementación.

## 📱 Diseño Responsive

La implementación incluye un diseño responsive completo:

- Visualización adecuada en diferentes dispositivos
- Integración de Bootstrap para mejorar la responsividad
- Pruebas en diferentes tamaños de pantalla

## 🔮 Funcionalidades planificadas

Para futuras iteraciones, se planea implementar:

1. **Sistema de análisis de equilibrio MIMO**: Desarrollar algoritmos que analicen la distribución de tareas entre las cuatro dimensiones y evalúen el equilibrio.

2. **Sistema de recomendaciones personalizadas**: Basado en el análisis de equilibrio, ofrecer sugerencias específicas para mejorar la distribución de tareas.

3. **Ejercicios de reflexión guiados**: Digitalizar los ejercicios específicos utilizados en la práctica profesional para la dimensión Mírate.

4. **Rituales MIMO**: Implementar un sistema de hábitos y rutinas basado en las cuatro dimensiones.

## ⚙️ Configuración Técnica

- **Puerto**: 8081
- **Framework**: Spring Boot con Thymeleaf
- **Estilos**: Bootstrap + CSS personalizado
- **JavaScript**: Vanilla JS
- **Gestión de dependencias**: Maven