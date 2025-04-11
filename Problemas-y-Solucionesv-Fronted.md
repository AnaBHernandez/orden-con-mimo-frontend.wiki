# 🚀 Problemas y Soluciones Fronted
Este documento registra los problemas encontrados durante el desarrollo y las soluciones implementadas.

## 🏗️ Restructuración del Proyecto

### ❌ Problema: Cambio de Arquitectura de Proyecto
📌 **Contexto:** Necesidad de migrar de una arquitectura monolítica con Thymeleaf a una separación frontend-backend.  
⚠️ **Impacto:** Estructura del proyecto desorganizada y necesidad de replanificar.

### ✅ Solución:
- 🔄 Eliminación y recreación del proyecto en Jira
- 🧩 Reorganización de tareas por componentes funcionales
- 📝 Creación de nueva documentación de arquitectura
- 🔍 Revisión de dependencias entre tareas

### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible
- ✔️ Mejor visibilidad del progreso del proyecto
- ✔️ Adaptación exitosa a los nuevos requisitos arquitectónicos

## 📊 Gestión del Proyecto

### ❌ Problema: Renombrado del Repositorio Git
📌 **Contexto:** Necesidad de cambiar el nombre del repositorio para reflejar la nueva estructura.  
⚠️ **Impacto:** Problemas con URLs y referencias remotas.

### ✅ Solución:
- 🔄 Cambio de nombre en la plataforma GitHub
- 🔗 Actualización de URL remota en repositorio local
- 📋 Asegurar la sincronización de cambios locales
- 📝 Actualización de referencias en documentación

### 🎯 Resultado:
- ✔️ Repositorio correctamente renombrado
- ✔️ Sincronización exitosa de cambios
- ✔️ Coherencia entre nomenclatura y arquitectura

## 🖥️ Implementación Técnica

### ❌ Problema: Comunicación Frontend-Backend
📌 **Contexto:** Necesidad de configurar CORS para permitir comunicación entre frontend y backend separados.  
⚠️ **Impacto:** Errores de acceso y problemas de integración.

### ✅ Solución:
- ⚙️ Implementación de CorsConfig en el backend
- 🔐 Configuración específica para orígenes permitidos (`localhost:8081`)
- 🧪 Pruebas exhaustivas de comunicación
- 📝 Documentación del mecanismo de comunicación

### 🎯 Resultado:
- ✔️ Comunicación correcta entre componentes
- ✔️ Seguridad mantenida con configuración adecuada
- ✔️ Base sólida para integración frontend-backend

### ❌ Problema: Configuración de puertos y comunicación
📌 **Contexto:** Necesidad de ejecutar frontend y backend en puertos distintos con comunicación correcta.  
⚠️ **Impacto:** Inicialmente frontend intentaba usar mismo puerto que backend (8080).

### ✅ Solución:
- ⚙️ Configuración explícita del puerto 8081 en `application.properties` del frontend
- 🔄 Actualización de la configuración CORS en backend para incluir puerto 8081
- 🧪 Verificación de inicio correcto de ambos servicios
- 📝 Documentación clara de la configuración

### 🎯 Resultado:
- ✔️ Frontend ejecutándose en puerto 8081
- ✔️ Backend ejecutándose en puerto 8080
- ✔️ Comunicación cross-origin permitida
- ✔️ Base para integración completa

## 📂 Adaptación a Arquitectura Separada

### ❌ Problema: Organización por componentes
📌 **Contexto:** Necesidad de mantener coherencia entre backend y frontend.  
⚠️ **Impacto:** Riesgo de inconsistencia en la estructura de los proyectos.

### ✅ Solución:
- 📁 Organización por componentes funcionales en lugar de capas técnicas
- 🔍 Seguimiento del mismo patrón en frontend y backend
- 📦 Agrupación de archivos relacionados en mismo paquete/carpeta
- 🔄 Estructura de directorios paralela entre ambos proyectos

### 🎯 Resultado:
- ✔️ Mejor cohesión dentro de cada componente
- ✔️ Facilidad para encontrar archivos relacionados
- ✔️ Menor acoplamiento entre componentes diferentes
- ✔️ Coherencia en la organización de todo el proyecto

## 🧑‍💻 Problemas de Integración Git

### ❌ Problema: Conflictos al sincronizar cambios
📌 **Contexto:** Al intentar hacer push de los cambios locales, se encontraron conflictos con el repositorio remoto.  
⚠️ **Impacto:** Imposibilidad de subir implementaciones como EspacioRestController y CORS.

### ✅ Solución:
- 🔄 Uso de `git pull` para traer los cambios remotos primero
- 🛠️ Resolución manual de conflictos en el merge
- 📝 Mensaje descriptivo para el commit de merge
- 💾 Push de los cambios unificados

### 🎯 Resultado:
- ✔️ Integración exitosa de cambios locales y remotos
- ✔️ Implementaciones disponibles en el repositorio
- ✔️ Historial de cambios mantenido

## 📚 Lecciones Aprendidas
- 📚 Planificación arquitectónica anticipada: Definir claramente la arquitectura antes de comenzar el desarrollo para evitar cambios estructurales profundos.
- 📚 Control de versiones temprano: Establecer el repositorio Git con la estructura correcta desde el inicio del proyecto.
- 📚 Documentación continua: Actualizar la documentación en paralelo a los cambios de código para mantener la coherencia.
- 📚 Gestión ágil del cambio: Adaptar la metodología y herramientas para responder rápidamente a cambios de requisitos.
- 📚 Pruebas de integración temprana: Validar la comunicación entre componentes desde las fases iniciales del desarrollo.

# 🚀 Problemas Encontrados
### ❌ Error de Renderizado de Plantillas Thymeleaf
### ❌ Problema: El controlador TareaController.java retornaba la vista tarea/index pero Spring no podía encontrarla.
Error Específico: No static resource tarea/index - Spring estaba buscando la plantilla como recurso estático en vez de como plantilla Thymeleaf.
Causa: Configuración incorrecta de Thymeleaf - Spring estaba usando InternalResourceViewResolver en lugar de ThymeleafViewResolver.

### ❌ Error de Vista Circular
Problema: Al intentar usar una vista simple como tareas obteníamos un error de vista circular.
Error Específico: Circular view path [tareas]: would dispatch back to the current handler URL [/tareas] again.
Causa: Spring interpretaba el nombre de la vista como una ruta relativa en vez de como una plantilla Thymeleaf.

### ❌ Conflictos de Git al Intentar Subir Cambios
Problema: Al intentar hacer push, Git rechazó los cambios porque el repositorio remoto tenía cambios que no estaban en el local.
Error Específico: Updates were rejected because the remote contains work that you do not have locally.
Causa: Cambios realizados por otros desarrolladores o desde otra ubicación que no estaban en tu repositorio local.

### ✅ Soluciones Aplicadas
### ❌ 1. Para el Problema de Thymeleaf:
Solución Propuesta: Crear una clase de configuración explícita para Thymeleaf.

```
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

### ❌ 2. Para el Error de Vista Circular:
Solución Propuesta: Cambiar la estructura de carpetas y asegurarse de que el controlador devuelva una ruta que claramente no coincide con el mapping URL:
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


### ❌ 3. Para el Conflicto de Git:
Solución Aplicada: Realizar un pull para obtener los cambios remotos y luego hacer merge:
git pull origin main - Obtener cambios remotos
Resolver conflictos si los hay (en este caso, solo afectó al README.md)
Completar el merge editando el mensaje de commit en el editor
Continuar con git add . y git commit -m "mensaje" para los cambios propios
Finalmente, git push origin main para subir todos los cambios

## 📚 Lecciones Aprendidas
- 📚 Configuración Thymeleaf:
Spring Boot configura automáticamente Thymeleaf, pero a veces es necesario ser explícito con la configuración.
Las plantillas deben estar en src/main/resources/templates/ para ser detectadas correctamente.
Usar estructuras de carpetas claras para evitar confusiones entre rutas URL y nombres de plantillas.
Estrategias Git:

- 📚 Hacer git pull regularmente para mantener tu repositorio actualizado.
Considerar usar ramas de trabajo separadas para características específicas.
Documentar los problemas pendientes cuando se hacen commits con trabajo en progreso.

### 🎯 Estado Actual y Próximos Pasos

📌 **Estado Actual: Se ha implementado la estructura para comunicación API con mock en frontend, pero hay problemas con la resolución de plantillas Thymeleaf.

## 📂 Próximos Pasos:
- ✔️ Implementar la configuración Thymeleaf propuesta
- ✔️ Verificar la estructura de carpetas para las plantillas
- ✔️ Probar el funcionamiento de las plantillas existentes
- ✔️ Continuar con la implementación de las funcionalidades restantes
