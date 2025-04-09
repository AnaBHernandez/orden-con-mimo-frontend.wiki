# Orden con MIMO Frontend - Wiki

Bienvenido a la documentación oficial del frontend de Orden con MIMO, una aplicación de organización personal basada en el método MIMO (Mírate, Imagina, Muévete, Ordena) con temática de reino fantástico.

## 📑 Índice

1. [Visión general del proyecto](#visión-general-del-proyecto)
2. [Arquitectura](#arquitectura)
3. [Guía de instalación](#guía-de-instalación)
4. [Estructura del proyecto](#estructura-del-proyecto)
5. [Estilos y tema](#estilos-y-tema)
6. [API y comunicación con backend](#api-y-comunicación-con-backend)
7. [Diario de desarrollo](./Diario-de-Desarrollo.md)
8. [Problemas y soluciones](./Problemas-y-Soluciones.md)

## Visión general del proyecto

"Orden con MIMO" es una aplicación de organización personal que implementa el método MIMO para ayudar a los usuarios a gestionar sus tareas y espacios. La aplicación está construida con una arquitectura separada, con un frontend basado en Spring Boot con Thymeleaf y un backend Spring Boot que proporciona APIs REST.

El frontend implementa una interfaz de usuario con temática de reino fantástico, donde cada categoría MIMO tiene un color distintivo:
- Mírate: Púrpura (#614385)
- Imagina: Dorado (#F1C40F)
- Muévete: Naranja (#E67E22)
- Ordena: Verde (#27AE60)

El esquema de colores principal de la aplicación es:
- Primary: #98D8C8 (Verde menta)
- Accent: #F5E6A8 (Amarillo suave)
- Secondary: #89CFF0 (Azul bebé)

## Arquitectura

La aplicación sigue una arquitectura separada:

- **Frontend**: Spring Boot con Thymeleaf (Puerto 8081)
  - Renderizado de páginas con Thymeleaf
  - JavaScript para interactividad y comunicación con API
  - CSS para estilos y tema de Reino MIMO

- **Backend**: Spring Boot REST API (Puerto 8080)
  - APIs REST para la gestión de espacios y tareas
  - Organizado por componentes funcionales
  - Configuración CORS para permitir comunicación desde el frontend

La comunicación entre frontend y backend se realiza mediante llamadas HTTP a las APIs REST expuestas por el backend.

## Guía de instalación

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/orden-con-mimo-frontend.git
   cd orden-con-mimo-frontend