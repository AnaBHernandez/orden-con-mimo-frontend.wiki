# 🌈 Implementación del Método MIMO en el Frontend

Este documento describe cómo se ha implementado visualmente el método MIMO en la interfaz de usuario del proyecto Orden con MIMO.

## 📊 Representación Visual de las Categorías MIMO

Las cuatro categorías del método MIMO se representan consistentemente a través de colores específicos:

### 🟣 Mírate (Morado #614385)
- **Elementos visuales**:
  - Botones con fondo morado
  - Bordes de tarjetas en morado
  - Iconos de introspección
- **Indicadores**:
  - Etiquetas de categoría con texto "Mírate"
  - Badges morados para conteo de tareas
  - Barras de progreso en tono morado

### 🟡 Imagina (Dorado #F1C40F)
- **Elementos visuales**:
  - Botones con fondo dorado
  - Bordes de tarjetas en dorado
  - Iconos de bombilla o ideas
- **Indicadores**:
  - Etiquetas de categoría con texto "Imagina"
  - Badges dorados para conteo de tareas
  - Barras de progreso en tono dorado

### 🟠 Muévete (Naranja #E67E22)
- **Elementos visuales**:
  - Botones con fondo naranja
  - Bordes de tarjetas en naranja
  - Iconos de movimiento o acción
- **Indicadores**:
  - Etiquetas de categoría con texto "Muévete"
  - Badges naranjas para conteo de tareas
  - Barras de progreso en tono naranja

### 🟢 Ordena (Verde #27AE60)
- **Elementos visuales**:
  - Botones con fondo verde
  - Bordes de tarjetas en verde
  - Iconos de organización o estructura
- **Indicadores**:
  - Etiquetas de categoría con texto "Ordena"
  - Badges verdes para conteo de tareas
  - Barras de progreso en tono verde

## 🎨 Implementación del Tema MIMO

### CSS Base MIMO

El archivo `mimo-theme.css` define las variables de colores y estilos básicos:

```css
:root {
  --mimo-mirate: #614385;
  --mimo-imagina: #F1C40F;
  --mimo-muevete: #E67E22;
  --mimo-ordena: #27AE60;
  
  --mimo-mirate-light: #8a68b1;
  --mimo-imagina-light: #f7dc6f;
  --mimo-muevete-light: #f0b27a;
  --mimo-ordena-light: #7dcea0;
  
  --mimo-background: #f8f9fa;
  --mimo-text: #343a40;
}

.bg-mimo-mirate { background-color: var(--mimo-mirate); color: white; }
.bg-mimo-imagina { background-color: var(--mimo-imagina); color: white; }
.bg-mimo-muevete { background-color: var(--mimo-muevete); color: white; }
.bg-mimo-ordena { background-color: var(--mimo-ordena); color: white; }

.text-mimo-mirate { color: var(--mimo-mirate); }
.text-mimo-imagina { color: var(--mimo-imagina); }
.text-mimo-muevete { color: var(--mimo-muevete); }
.text-mimo-ordena { color: var(--mimo-ordena); }

.border-mimo-mirate { border-color: var(--mimo-mirate) !important; }
.border-mimo-imagina { border-color: var(--mimo-imagina) !important; }
.border-mimo-muevete { border-color: var(--mimo-muevete) !important; }
.border-mimo-ordena { border-color: var(--mimo-ordena) !important; }