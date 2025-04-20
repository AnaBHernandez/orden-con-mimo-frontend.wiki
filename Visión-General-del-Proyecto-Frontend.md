# 🖼️ Visión General del Frontend - Orden con MIMO

Este documento proporciona una visión general del componente frontend del proyecto Orden con MIMO, que implementa visualmente el método MIMO.

## 🎯 Propósito

El frontend de Orden con MIMO tiene como objetivo principal:

1. Proporcionar una interfaz de usuario intuitiva y atractiva para gestionar tareas y espacios según el método MIMO.
2. Implementar visualmente las cuatro categorías MIMO con sus colores distintivos.
3. Facilitar la organización de tareas en espacios específicos.
4. Comunicarse eficientemente con el backend para persistir y recuperar datos.

## 🏛️ Arquitectura

El frontend está desarrollado con Spring Boot y Thymeleaf, siguiendo el patrón MVC:

- **Controladores**: Manejan las peticiones HTTP y preparan los modelos para las vistas
- **Servicios API**: Gestionan la comunicación con el backend REST
- **Vistas Thymeleaf**: Plantillas HTML que renderizan la interfaz de usuario
- **JavaScript**: Agrega interactividad y comunicación asíncrona con el backend
- **CSS**: Implementa el tema visual MIMO con sus colores característicos

## 🎨 Tema Visual MIMO

El tema visual del frontend está basado en los colores del método MIMO:

- **Mírate** (Morado #614385): Para tareas de introspección y reflexión
- **Imagina** (Dorado #F1C40F): Para tareas creativas y de planificación
- **Muévete** (Naranja #E67E22): Para tareas de acción e implementación
- **Ordena** (Verde #27AE60): Para tareas de organización y estructura

Estos colores se aplican de manera consistente a través de toda la interfaz para proporcionar una experiencia coherente con el método.

## 🧩 Componentes Principales

### Página Principal

La página principal muestra un resumen visual de:
- Distribución de tareas por categoría MIMO
- Lista de espacios disponibles
- Tareas pendientes más urgentes
- Acceso rápido a creación de nuevas tareas y espacios

### Gestión de Tareas

El módulo de gestión de tareas permite:
- Ver todas las tareas con filtros por categoría MIMO
- Crear nuevas tareas asignando categoría y espacio
- Editar tareas existentes
- Marcar tareas como completadas
- Eliminar tareas

### Gestión de Espacios

El módulo de gestión de espacios permite:
- Visualizar todos los espacios disponibles
- Ver tareas asociadas a cada espacio
- Crear nuevos espacios
- Editar espacios existentes
- Eliminar espacios (solo si no tienen tareas asociadas)

### Comunicación con Backend

La comunicación con el backend se realiza a través de:
- Peticiones síncronas para operaciones de navegación
- Peticiones asíncronas (AJAX) para operaciones dinámicas
- TareaApiService: Servicio que encapsula la comunicación con endpoints de tareas
- EspacioApiService: Servicio que encapsula la comunicación con endpoints de espacios

## 📱 Responsividad

El frontend está diseñado para ser completamente responsive:
- Diseño adaptable a diferentes tamaños de pantalla
- Menú colapsable en dispositivos móviles
- Disposición optimizada de formularios para pantallas pequeñas
- Experiencia de usuario consistente en desktop, tablet y móvil

## 🛠️ Tecnologías Utilizadas

- **Spring Boot**: Framework principal para backend de la aplicación frontend
- **Thymeleaf**: Motor de plantillas para vistas
- **Bootstrap**: Framework CSS para diseño responsive
- **jQuery**: Biblioteca JavaScript para manipulación DOM y AJAX
- **FontAwesome**: Iconos vectoriales
- **Moment.js**: Biblioteca para manipulación de fechas

## 🔄 Integración con Backend

El frontend se comunica con el backend a través de la API REST:
- URL base configurable (por defecto: http://localhost:8082/api)
- Transformación automática entre modelos frontend y backend
- Manejo centralizado de errores y excepciones
- Feedback visual para operaciones exitosas y fallidas

## 📊 Estado Actual

- **Implementación completa** de todas las funcionalidades CRUD para tareas y espacios
- **Cobertura de pruebas** del 70.17%
- **Tema visual MIMO** implementado al 100%
- **Responsividad** comprobada en múltiples dispositivos
- **Comunicación con backend** funcionando correctamente

## 🚀 Próximos Pasos

1. **Análisis de distribución MIMO**: Visualización gráfica de la distribución de tareas
2. **Panel de usuario personalizado**: Dashboard con métricas específicas del usuario
3. **Optimización de rendimiento**: Mejora de tiempos de carga y respuesta
4. **Tema oscuro**: Implementación de un modo oscuro manteniendo los colores MIMO
5. **Funcionalidades offline**: Capacidad básica de funcionamiento sin conexión