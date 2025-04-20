# 🏰 Problemas y Soluciones de la Torre del Salón Real (Frontend)

## 🏗️ Reconstrucción del Reino
### ❌ Problema: Cambio en la Gran Arquitectura del Reino
📌 **Contexto:** Necesidad de separar la Torre del Salón Real (frontend) de la Torre del Consejo (backend).
⚠️ **Impacto:** Estructura del reino desorganizada y necesidad de nuevos planos.

#### ✅ Solución:
- 🔄 Eliminación y recreación del mapa de misiones en Jira
- 🧩 Reorganización de misiones por provincias MIMO
- 📝 Creación de nuevos planos arquitectónicos
- 🔍 Revisión de dependencias entre las Torres

#### 🎯 Resultado:
- ✔️ Estructura más clara y mantenible del reino
- ✔️ Mejor visibilidad del progreso de construcción
- ✔️ Adaptación exitosa a los nuevos decretos reales

## 📊 Administración del Reino
### ❌ Problema: Cambio de Nombre en los Archivos Históricos (Git)
📌 **Contexto:** Necesidad de cambiar el nombre de los registros históricos para reflejar la nueva estructura.
⚠️ **Impacto:** Confusión en las rutas y referencias a documentos antiguos.

#### ✅ Solución:
- 🔄 Cambio de nombre en la Biblioteca Central (GitHub)
- 🔗 Actualización de rutas en los pergaminos locales
- 📋 Asegurar la sincronización de crónicas locales
- 📝 Actualización de referencias en la documentación real

#### 🎯 Resultado:
- ✔️ Archivos históricos correctamente renombrados
- ✔️ Sincronización exitosa de crónicas
- ✔️ Coherencia entre la nueva estructura y los nombres

## 🖥️ Los Mensajeros del Reino (Implementación Técnica)
### ❌ Problema: Comunicación Entre Torres del Reino
📌 **Contexto:** Necesidad de establecer rutas seguras para mensajeros entre las torres.
⚠️ **Impacto:** Mensajeros rechazados en las puertas de las torres.

#### ✅ Solución:
- ⚙️ Implementación de un decreto real (CorsConfig) en la Torre del Consejo
- 🔐 Definición de rutas autorizadas para los mensajeros del Salón Real (`localhost:8081`)
- 🧪 Pruebas exhaustivas del sistema de mensajería
- 📝 Documentación del protocolo de comunicación

#### 🎯 Resultado:
- ✔️ Comunicación fluida entre las torres
- ✔️ Seguridad mantenida con rutas específicas
- ✔️ Base sólida para la unidad del reino

### ❌ Problema: Territorios asignados para cada Torre
📌 **Contexto:** Necesidad de asignar territorios distintos a cada Torre del reino.
⚠️ **Impacto:** Inicialmente la Torre del Salón Real intentaba ocupar el mismo territorio que la Torre del Consejo (puerto 8080).

#### ✅ Solución:
- ⚙️ Decreto real asignando el territorio 8081 a la Torre del Salón Real:
```properties
server.port=8081
```
- 🔄 Actualización del decreto de mensajeros en la Torre del Consejo
- 🧪 Verificación de la coexistencia pacífica de ambas torres
- 📝 Documentación clara de la división territorial

#### 🎯 Resultado:
- ✔️ Torre del Salón Real en territorio 8081
- ✔️ Torre del Consejo en territorio 8080
- ✔️ Mensajeros viajando libremente entre territorios
- ✔️ Base para la unificación del reino

## 📂 Organización del Reino
❌ Problema: Estructura de las Provincias MIMO
📌 Contexto: Necesidad de mantener coherencia entre ambas torres.
⚠️ Impacto: Riesgo de inconsistencia en la organización del reino.

✅ Solución:
- 📁 Organización por provincias MIMO en lugar de oficios
- 🔍 Seguimiento del mismo patrón en ambas torres
- 📦 Agrupación de documentos relacionados en mismas cámaras
- 🔄 Estructura de cámaras en espejo entre ambas torres

#### 🎯 Resultado:
- ✔️ Mejor cohesión dentro de cada provincia
- ✔️ Facilidad para encontrar documentos relacionados
- ✔️ Menor dependencia entre provincias diferentes
- ✔️ Coherencia en la organización de todo el reino

## 🧑‍💻 Archivos Históricos del Reino
❌ Problema: Conflictos en la Biblioteca Central
📌 Contexto: Al intentar actualizar los registros históricos, se encontraron conflictos con la Biblioteca Central.
⚠️ Impacto: Imposibilidad de registrar los nuevos mensajeros y decretos de comunicación.

✅ Solución:
- 🔄 Uso de magia antigua (git pull) para traer las crónicas centrales primero
- 🛠️ Resolución manual de conflictos en las crónicas
- 📝 Mensaje descriptivo para la reconciliación de historias
- 💾 Actualización de los registros unificados

#### 🎯 Resultado:
- ✔️ Integración exitosa de crónicas locales y centrales
- ✔️ Nuevos decretos disponibles en la biblioteca
- ✔️ Cronología de eventos preservada

## 🚀 Desafíos de la Torre del Salón Real
❌ Problema: Tapices Reales Invisible (Plantillas Thymeleaf)
📌 Contexto: Los heraldos anunciaban tapices (tarea/index) que los magos no podían encontrar.
⚠️ Impacto: Error "No static resource tarea/index" - Los magos buscaban los tapices en las cámaras equivocadas.

✅ Solución:
- 🔧 Crear un decreto real para la magia de los tapices:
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
- 🎯 Resultado:
- ✔️ Configuración correcta de tapices reales
- ✔️ Resolución adecuada de decoración de salones
- ✔️ Visualización correcta de todos los salones reales

❌ Problema: Pasadizos Circulares en el Castillo
📌 Contexto: Al intentar visitar un salón llamado "tareas" aparecía un bucle infinito en los pasadizos.
⚠️ Impacto: Error "Circular view path [tareas]: would dispatch back to the current handler URL [/tareas] again."

✅ Solución:
- 🔧 Cambiar el mapa del castillo y asegurarse de que los heraldos anuncien salones con nombres distintos a los pasadizos:
```java
@Controller
@RequestMapping("/tareas")
public class TareaController {
    @GetMapping
    public String index(Model model) {
        model.addAttribute("mensaje", "Lista de Tareas");
        return "tareas/lista";  // Usar un nombre claro de salón que no coincida con el pasadizo
    }
}
```

#### 🎯 Resultado:
- ✔️ Resolución correcta de salones reales
- ✔️ Eliminación de bucles infinitos
- ✔️ Estructura de salones coherente

❌ Problema: Rituales de protección confundidos
📌 Contexto: Los rituales mágicos (tests) esperaban mensajeros (REST) cuando realmente había heraldos (MVC con Thymeleaf).
⚠️ Impacto: Rituales fallidos con errores 404 y protección mágica insuficiente (36.48%).

✅ Solución:
- 🔍 Identificación de la discrepancia entre expectativas y roles reales
- 🔄 Modificación de los rituales para verificar correctamente a los heraldos:
  - ✔️ Cambio de pruebas de mensajeros (status, content) a pruebas de heraldos (view name, model attributes)
  - ✔️ Adaptación de rutas en rituales (/api/tareas → /tareas)
  - ✔️ Corrección de expectativas para proclamas reales

- 📝 Actualización de ilusiones mágicas para simular correctamente el comportamiento de heraldos

#### 🎯 Resultado:
- ✔️ Aumento de protección mágica de 36.48% a 44.64%
- ✔️ Rituales completados correctamente
- ✔️ Mejor comprensión de la estructura real del castillo

## 🔄 Unificación del Reino
❌ Problema: Diferentes dialectos en las Torres
📌 Contexto: La Torre del Salón Real usaba "titulo" mientras que la Torre del Consejo usaba "nombre" para referirse a las misiones.
⚠️ Impacto: Confusión en los mensajes y misiones perdidas entre torres.

✅ Solución:
- 🔍 Identificación de las diferencias dialectales
- 🔄 Implementación de traducción en los mensajeros reales (TareaApiService):
  - ✔️ Transformación de lenguaje del Salón Real a lenguaje del Consejo
  - ✔️ Conversión de "titulo" a "nombre" al enviar misiones
  - ✔️ Conversión de "nombre" a "titulo" al recibir misiones

- 🧪 Verificación mediante pruebas de creación y listado de misiones

#### 🎯 Resultado:
- ✔️ Comunicación fluida entre torres del reino
- ✔️ Creación exitosa de misiones desde el Salón Real
- ✔️ Listado correcto de misiones existentes
- ✔️ Mantenimiento de la coherencia de cada torre

## 📚 Sabiduría Ancestral del Reino
📚 Planificación arquitectónica anticipada: Diseñar los planos del reino antes de comenzar la construcción para evitar reconstrucciones profundas.
📚 Control de registros tempranos: Establecer la Biblioteca Histórica con la estructura correcta desde el inicio.
📚 Documentación continua: Actualizar los pergaminos en paralelo a los cambios en las torres.
📚 Gestión ágil del reino: Adaptar los métodos para responder rápidamente a los cambios en los decretos reales.
📚 Pruebas de mensajeros tempranas: Verificar la comunicación entre torres desde las primeras etapas.
📚 Configuración de tapices mágicos: Los tapices se configuran automáticamente, pero a veces es necesario ser explícito con los hechizos.
📚 Estructura de cámaras: Los tapices deben estar en src/main/resources/templates/ para ser detectados correctamente por los magos.
📚 Estrategias de Biblioteca: Consultar la Biblioteca Central regularmente y considerar usar pergaminos separados para diferentes proyectos.

## 📂 Estado Actual de la Torre del Salón Real
📌 Estado Actual: Se ha implementado la estructura para comunicación con la Torre del Consejo, pero hay desafíos con la visibilidad de tapices mágicos (Thymeleaf).

Próximos Decretos Reales:
- ✔️ Implementar el decreto para tapices mágicos propuesto
- ✔️ Verificar la estructura de cámaras para tapices
- ✔️ Probar el funcionamiento de los tapices existentes
- ✔️ Continuar con la implementación de las funcionalidades restantes del reino