# 🛠️ Problemas y Soluciones del Frontend

## 🏗️ Reestructuración del Proyecto
### ❌ Problema: Cambio en la arquitectura del proyecto
📌 **Contexto:** Necesidad de separar el frontend del backend.
⚠️ **Impacto:** Estructura desorganizada y necesidad de nuevo diseño.
#### ✅ Solución:
- 🔄 Reorganización de tareas en Jira
- 🧩 Reorganización de tareas por categorías MIMO
- 📝 Creación de nuevos diagramas de arquitectura
- 🔍 Revisión de dependencias entre componentes
#### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible
- ✔️ Mejor visibilidad del progreso
- ✔️ Adaptación exitosa a los nuevos requisitos

## 📊 Gestión del Proyecto
### ❌ Problema: Cambio de nombre del repositorio Git
📌 **Contexto:** Necesidad de cambiar el nombre del repositorio para reflejar la nueva estructura.
⚠️ **Impacto:** Confusión en rutas y referencias a archivos.
#### ✅ Solución:
- 🔄 Cambio de nombre en GitHub
- 🔗 Actualización de rutas en repositorios locales
- 📋 Asegurar sincronización de repositorios
- 📝 Actualización de referencias en la documentación
#### 🎯 Resultado:
- ✔️ Repositorio correctamente renombrado
- ✔️ Sincronización exitosa de código
- ✔️ Coherencia entre la estructura y los nombres

## 🖥️ Comunicación API REST
### ❌ Problema: Comunicación entre frontend y backend
📌 **Contexto:** Necesidad de establecer comunicación segura entre componentes.
⚠️ **Impacto:** Peticiones rechazadas y comunicación interrumpida.
#### ✅ Solución:
- ⚙️ Implementación de CORS (CorsConfig) en el backend
- 🔐 Definición de rutas autorizadas para el frontend (`localhost:8081`)
- 🧪 Pruebas exhaustivas de comunicación
- 📝 Documentación del protocolo
#### 🎯 Resultado:
- ✔️ Comunicación fluida entre componentes
- ✔️ Seguridad mantenida con rutas específicas
- ✔️ Base sólida para la integración

### ❌ Problema: Asignación de puertos para cada componente
📌 **Contexto:** Necesidad de asignar puertos distintos a frontend y backend.
⚠️ **Impacto:** Inicialmente el frontend intentaba usar el mismo puerto que el backend (8080).
#### ✅ Solución:
- ⚙️ Configuración del puerto 8081 para el frontend:
```properties
server.port=8081
