# 🚀 Problemas y Soluciones Frontend
---
## 🏗️ Restructuración del Proyecto
### ❌ Problema: Cambio de Arquitectura de Proyecto
📌 **Contexto:** Necesidad de migrar de una arquitectura monolítica con Thymeleaf a una separación frontend-backend.  
⚠️ **Impacto:** Estructura del proyecto desorganizada y necesidad de replanificar.
#### ✅ Solución:
- 🔄 Eliminación y recreación del proyecto en Jira
- 🧩 Reorganización de tareas por componentes funcionales
- 📝 Creación de nueva documentación de arquitectura
- 🔍 Revisión de dependencias entre tareas
#### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible
- ✔️ Mejor visibilidad del progreso del proyecto
- ✔️ Adaptación exitosa a los nuevos requisitos arquitectónicos
---
## 📊 Gestión del Proyecto
### ❌ Problema: Renombrado del Repositorio Git
📌 **Contexto:** Necesidad de cambiar el nombre del repositorio para reflejar la nueva estructura.  
⚠️ **Impacto:** Problemas con URLs y referencias remotas.
#### ✅ Solución:
- 🔄 Cambio de nombre en la plataforma GitHub
- 🔗 Actualización de URL remota en repositorio local
- 📋 Asegurar la sincronización de cambios locales
- 📝 Actualización de referencias en documentación
#### 🎯 Resultado:
- ✔️ Repositorio correctamente renombrado
- ✔️ Sincronización exitosa de cambios
- ✔️ Coherencia entre nomenclatura y arquitectura
---
## 🖥️ Implementación Técnica
### ❌ Problema: Comunicación Frontend-Backend
📌 **Contexto:** Necesidad de configurar CORS para permitir comunicación entre frontend y backend separados.  
⚠️ **Impacto:** Errores de acceso y problemas de integración.
#### ✅ Solución:
- ⚙️ Implementación de CorsConfig en el backend
- 🔐 Configuración específica para orígenes permitidos (`localhost:8081`)
- 🧪 Pruebas exhaustivas de comunicación
- 📝 Documentación del mecanismo de comunicación
#### 🎯 Resultado:
- ✔️ Comunicación correcta entre componentes
- ✔️ Seguridad mantenida con configuración adecuada
- ✔️ Base sólida para integración frontend-backend
---
### ❌ Problema: Configuración de puertos y comunicación
📌 **Contexto:** Necesidad de ejecutar frontend y backend en puertos distintos con comunicación correcta.  
⚠️ **Impacto:** Inicialmente frontend intentaba usar mismo puerto que backend (8080).
#### ✅ Solución:
- ⚙️ Configuración explícita del puerto 8081 en `application.properties` del frontend
- 🔄 Actualización de la configuración CORS en backend para incluir puerto 8081
- 🧪 Verificación de inicio correcto de ambos servicios
- 📝 Documentación clara de la configuración
#### 🎯 Resultado:
- ✔️ Frontend ejecutándose en puerto 8081
- ✔️ Backend ejecutándose en puerto 8080
- ✔️ Comunicación cross-origin permitida
- ✔️ Base para integración completa
---
## 📂 Adaptación a Arquitectura Separada
### ❌ Problema: Organización por componentes
📌 **Contexto:** Necesidad de mantener coherencia entre backend y frontend.  
⚠️ **Impacto:** Riesgo de inconsistencia en la estructura de los proyectos.
#### ✅ Solución:
- 📁 Organización por componentes funcionales en lugar de capas técnicas
- 🔍 Seguimiento del mismo patrón en frontend y backend
- 📦 Agrupación de archivos relacionados en mismo paquete/carpeta
- 🔄 Estructura de directorios paralela entre ambos proyectos
#### 🎯 Resultado:
- ✔️ Mejor cohesión dentro de cada componente
- ✔️ Facilidad para encontrar archivos relacionados
- ✔️ Menor acoplamiento entre componentes diferentes
- ✔️ Coherencia en la organización de todo el proyecto
---
## 🧑‍💻 Problemas de Integración Git
### ❌ Problema: Conflictos al sincronizar cambios
📌 **Contexto:** Al intentar hacer push de los cambios locales, se encontraron conflictos con el repositorio remoto.  
⚠️ **Impacto:** Imposibilidad de subir implementaciones como EspacioRestController y CORS.
#### ✅ Solución:
- 🔄 Uso de `git pull` para traer los cambios remotos primero
- 🛠️ Resolución manual de conflictos en el merge
- 📝 Mensaje descriptivo para el commit de merge
- 💾 Push de los cambios unificados
#### 🎯 Resultado:
- ✔️ Integración exitosa de cambios locales y remotos
- ✔️ Implementaciones disponibles en el repositorio
- ✔️ Historial de cambios mantenido
---
## 🚀 Problemas Específicos de Frontend
### ❌ Problema: Error de Renderizado de Plantillas Thymeleaf
📌 **Contexto:** El controlador TareaController.java retornaba la vista tarea/index pero Spring no podía encontrarla.  
⚠️ **Impacto:** Error "No static resource tarea/index" - Spring buscaba la plantilla como recurso estático en vez de como plantilla Thymeleaf.
#### ✅ Solución:
- 🔧 Crear una clase de configuración explícita para Thymeleaf:
```java
@Configuration
public class ThymeleafConfig {
    @Bean
    public SpringResourceTemplateResolver templateResolver() {
        SpringResourceTemplateResolver templateResolver = new SpringResourceTemplateResolver();
        templateResolver.setPrefix("classpath:/templates/");
        templateResolver.setSuffix(".html");
        templateResolver.setCharacterEncoding("UTF-8");
        templateResolver.setCacheable(false);
        return templateResolver;
    }
    
    @Bean
    public SpringTemplateEngine templateEngine() {
        SpringTemplateEngine templateEngine = new SpringTemplateEngine();
        templateEngine.setTemplateResolver(templateResolver());
        return templateEngine;
    }
    
    @Bean
    public ThymeleafViewResolver thymeleafViewResolver() {
        ThymeleafViewResolver viewResolver = new ThymeleafViewResolver();
        viewResolver.setTemplateEngine(templateEngine());
        viewResolver.setCharacterEncoding("UTF-8");
        return viewResolver;
    }
}
```
#### 🎯 Resultado:
- ✔️ Configuración correcta de Thymeleaf
- ✔️ Resolución adecuada de plantillas
- ✔️ Renderizado correcto de vistas
---
### ❌ Problema: Error de Vista Circular
📌 **Contexto:** Al intentar usar una vista simple como "tareas" se obtenía un error de vista circular.  
⚠️ **Impacto:** Error "Circular view path [tareas]: would dispatch back to the current handler URL [/tareas] again."
#### ✅ Solución:
- 🔧 Cambiar la estructura de carpetas y asegurarse de que el controlador devuelva una ruta que claramente no coincide con el mapping URL:
```java
@Controller
@RequestMapping("/tareas")
public class TareaController {
    @GetMapping
    public String index(Model model) {
        model.addAttribute("mensaje", "Lista de Tareas");
        return "tareas/lista";  // Usar un nombre claro de plantilla que no coincida con la URL
    }
}
```
#### 🎯 Resultado:
- ✔️ Resolución correcta de plantillas
- ✔️ Eliminación de errores de vista circular
- ✔️ Estructura de vistas coherente
---
### ❌ Problema: Tests del frontend esperaban un controlador REST en lugar de MVC
📌 **Contexto:** Los tests de TareaControllerTest estaban estructurados para un controlador REST, pero el controlador real era un controlador MVC con Thymeleaf.  
⚠️ **Impacto:** Tests fallando con errores 404 y baja cobertura (36.48%).
#### ✅ Solución:
- 🔍 Identificación de la discrepancia entre expectativas de test y comportamiento real
- 🔄 Modificación de TareaControllerTest para probar correctamente un controlador MVC:
  - ✔️ Cambio de verificaciones REST (status, content) a verificaciones MVC (view name, model attributes)
  - ✔️ Adaptación de URLs en tests (/api/tareas → /tareas)
  - ✔️ Corrección de expectativas para redirecciones
- 📝 Actualización de mocks para simular correctamente el comportamiento del servicio
#### 🎯 Resultado:
- ✔️ Aumento de cobertura de pruebas de 36.48% a 44.64%
- ✔️ Tests pasando correctamente
- ✔️ Mejor comprensión de la arquitectura real de la aplicación
---
## 🔄 Integración y Comunicación
### ❌ Problema: Incompatibilidad entre nombres de campos en frontend y backend
📌 **Contexto:** El modelo de Tarea en frontend usaba "titulo" mientras que el backend esperaba "nombre" para el mismo campo.  
⚠️ **Impacto:** Creación de tareas fallando cuando se enviaban desde el frontend al backend.
#### ✅ Solución:
- 🔍 Identificación de la discrepancia en los nombres de campos
- 🔄 Implementación de mapeo en TareaApiService:
  - ✔️ Transformación de objeto frontend a formato esperado por backend
  - ✔️ Conversión de "titulo" a "nombre" al enviar datos
  - ✔️ Conversión de "nombre" a "titulo" al recibir datos
- 🧪 Verificación mediante pruebas de creación y listado de tareas
#### 🎯 Resultado:
- ✔️ Comunicación fluida entre frontend y backend
- ✔️ Creación exitosa de tareas desde la interfaz de usuario
- ✔️ Listado correcto de tareas existentes
- ✔️ Mantenimiento de la coherencia de modelos en cada sistema
---
## 📚 Lecciones Aprendidas
- 📚 **Planificación arquitectónica anticipada:** Definir claramente la arquitectura antes de comenzar el desarrollo para evitar cambios estructurales profundos.
- 📚 **Control de versiones temprano:** Establecer el repositorio Git con la estructura correcta desde el inicio del proyecto.
- 📚 **Documentación continua:** Actualizar la documentación en paralelo a los cambios de código para mantener la coherencia.
- 📚 **Gestión ágil del cambio:** Adaptar la metodología y herramientas para responder rápidamente a cambios de requisitos.
- 📚 **Pruebas de integración temprana:** Validar la comunicación entre componentes desde las fases iniciales del desarrollo.
- 📚 **Configuración Thymeleaf:** Spring Boot configura automáticamente Thymeleaf, pero a veces es necesario ser explícito con la configuración.
- 📚 **Estructura de carpetas:** Las plantillas deben estar en src/main/resources/templates/ para ser detectadas correctamente.
- 📚 **Estrategias Git:** Hacer git pull regularmente y considerar usar ramas de trabajo separadas para características específicas.
---
## 📂 Estado Actual y Próximos Pasos
📌 **Estado Actual:** Se ha implementado la estructura para comunicación API con mock en frontend, pero hay problemas con la resolución de plantillas Thymeleaf.

### Próximos Pasos:
- ✔️ Implementar la configuración Thymeleaf propuesta
- ✔️ Verificar la estructura de carpetas para las plantillas
- ✔️ Probar el funcionamiento de las plantillas existentes
- ✔️ Continuar con la implementación de las funcionalidades restantes