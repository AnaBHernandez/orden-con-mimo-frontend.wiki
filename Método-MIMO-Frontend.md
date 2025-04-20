# Bienvenido a la Wiki del Frontend de Reino MIMO

## Interfaz del método MIMO: Conectando el orden exterior e interior

El frontend de Reino MIMO visualiza el método MIMO, un sistema original de organización que desarrollé durante mi práctica como organizadora profesional de espacios. Esta interfaz permite a los usuarios interactuar con las cuatro dimensiones fundamentales: Mírate, Imagina, Muévete y Ordena.

### Origen del método

El método MIMO lo creé basándome en mi filosofía de que "tu casa es tu mente", conectando la organización de espacios físicos con el bienestar mental. Durante mi trabajo como organizadora profesional (2018-2021), comprobé que el desorden exterior frecuentemente refleja un desorden interior y viceversa. Aunque dejé mi práctica como organizadora profesional, la programación me ha dado la oportunidad de revivir esta metodología y compartirla con más personas.

## Las cuatro dimensiones del método MIMO

El método MIMO divide la organización en cuatro dimensiones fundamentales, cada una representada con un color distintivo:

### 1. 👁️ Mírate (Morado #614385)
**Concepto**: Introspección y autoconocimiento  
**Aplicación original**: Ayudaba a mis clientes a reflexionar sobre sus necesidades reales, sus patrones de comportamiento y lo que realmente querían de sus espacios.  
**En la aplicación**: Tareas de reflexión, evaluación y análisis personal.

### 2. 💡 Imagina (Dorado #F1C40F)
**Concepto**: Creatividad y visualización  
**Aplicación original**: Guiaba a mis clientes para visualizar sus espacios ideales y desarrollar planes de organización adaptados a sus necesidades.  
**En la aplicación**: Tareas de planificación, diseño y generación de ideas.

### 3. 🏃‍♂️ Muévete (Naranja #E67E22)
**Concepto**: Acción e implementación  
**Aplicación original**: Implementaba con mis clientes los planes de organización, tomando medidas concretas para transformar sus espacios.  
**En la aplicación**: Tareas que requieren acción, implementación y movimiento.

### 4. 🗂️ Ordena (Verde #27AE60)
**Concepto**: Estructura y mantenimiento  
**Aplicación original**: Creaba sistemas de organización sostenibles y enseñaba hábitos de mantenimiento a largo plazo.  
**En la aplicación**: Tareas de organización, clasificación y sistemas de mantenimiento.

## Implementación visual del método MIMO

### Sistema de colores MIMO

La implementación visual se basa en el sistema cromático que desarrollé para el método original:

```css
:root {
    --mirate-color: #614385;
    --imagina-color: #F1C40F;
    --muevete-color: #E67E22;
    --ordena-color: #27AE60;
    --mirate-light: rgba(97, 67, 133, 0.2);
    --imagina-light: rgba(241, 196, 15, 0.2);
    --muevete-light: rgba(230, 126, 34, 0.2);
    --ordena-light: rgba(39, 174, 96, 0.2);
}