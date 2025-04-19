📄 Documento del Frontend
==========================

📱 FRONTEND - IMPLEMENTACIÓN DE ELIMINACIÓN DE TAREAS EN REINO MIMO
-------------------------------------------------------------------

🔍 ANÁLISIS DE LA SITUACIÓN ACTUAL
----------------------------------

📋 Archivos existentes:
- tareas.html → Vista que muestra la lista de tareas con botón de eliminar
- TareaController.java → Controlador que maneja la petición de eliminación
- TareaApiService.java → Servicio que se comunica con el backend (falta el método eliminarTarea)

✅ Componentes ya implementados:
-------------------------------

🖥️ En tareas.html - Botón de eliminar con confirmación:

<a th:href="@{/tareas/{id}/eliminar(id=${tarea.id})}" class="btn" 
   style="background-color: #f8d7da; color: #721c24;" 
   onclick="return confirm('¿Estás seguro de que deseas eliminar esta tarea?')">Eliminar</a>

🎮 En TareaController.java - Método para manejar la petición:

@GetMapping("/{id}/eliminar")
public String eliminarTarea(@PathVariable Long id) {
    try {
        boolean eliminado = tareaApiService.eliminarTarea(id);
        if (eliminado) {
            return "redirect:/tareas?mensaje=Tarea eliminada correctamente";
        } else {
            return "redirect:/tareas?error=No se pudo eliminar la tarea";
        }
    } catch (Exception e) {
        return "redirect:/tareas?error=" + e.getMessage();
    }
}

📝 IMPLEMENTACIÓN PENDIENTE
---------------------------

💻 Método eliminarTarea en TareaApiService.java:

public boolean eliminarTarea(Long id) {
    try {
        String url = apiUrl + "/" + id;
        System.out.println("Eliminando tarea en: " + url);
        
        HttpHeaders headers = new HttpHeaders();
        HttpEntity<Void> requestEntity = new HttpEntity<>(headers);
        
        ResponseEntity<Void> response = restTemplate.exchange(
                url,
                HttpMethod.DELETE,
                requestEntity,
                Void.class);
        
        System.out.println("Respuesta recibida, status: " + response.getStatusCode());
        
        return response.getStatusCode().is2xxSuccessful();
    } catch (HttpClientErrorException e) {
        System.err.println("Error HTTP: " + e.getStatusCode());
        System.err.println("Respuesta: " + e.getResponseBodyAsString());
        e.printStackTrace();
        return false;
    } catch (Exception e) {
        System.err.println("Error al eliminar tarea: " + e.getMessage());
        e.printStackTrace();
        return false;
    }
}

🔄 FLUJO DE ELIMINACIÓN EN EL FRONTEND
--------------------------------------

👆  Usuario hace clic en el botón "Eliminar" junto a una tarea  
🔍  Se muestra cuadro de confirmación  
✅  Si el usuario confirma:  
📡  Se envía petición GET a /tareas/{id}/eliminar  
🎮  TareaController recibe la petición  
📞  Controlador llama a tareaApiService.eliminarTarea(id)  
🔄  Se hace una petición HTTP DELETE al backend  
📊  Se analiza la respuesta y se devuelve true o false  
🔄  El controlador redirige a la página con mensaje de éxito o error

📝 TAREAS PENDIENTES
--------------------

Tarea                                                             | Estado
------------------------------------------------------------------|---------
Añadir método eliminarTarea en TareaApiService.java              | ⏳ Pendiente
Probar flujo completo de eliminación                             | ⏳ Pendiente
Verificar mensajes de éxito/error                                | ⏳ Pendiente

🎯 CRITERIOS DE ÉXITO (FRONTEND)
-------------------------------

✅ Botón de eliminar visible en cada tarea  
✅ Confirmación antes de eliminar  
⏳ Comunicación correcta con el backend  
✅ Actualización de la vista después de eliminar  
✅ Manejo adecuado de errores  
