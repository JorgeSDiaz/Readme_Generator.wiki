# Documento de Requisitos del Proyecto

## Descripción General

Una aplicación que permite a los usuarios crear y editar archivos Markdown (.md) con una interfaz amigable. Los usuarios pueden añadir o retirar secciones predefinidas, editar el contenido mientras previsualizan los cambios en tiempo real y exportar el archivo listo para usar.

## Requisitos del Proyecto

- **Crear y editar archivos Markdown.**
- **Añadir y retirar secciones predefinidas.**
- **Editar contenido con previsualización en tiempo real.**
- **Exportar el archivo en formato .md.**
- **Gestión de plantillas de secciones, historial de ediciones y autenticación de usuarios.**

## Tecnologías

- **Back-end:** Python con FastAPI.
- **Front-end:** Angular con Angular Material.

## Detalles del Proyecto

### Funcionalidades Principales

1. **Creación y Edición de Archivos Markdown**
    - Los usuarios deben poder crear nuevos archivos Markdown y editar archivos existentes.
    - La interfaz debe permitir la edición de texto con formato Markdown.

2. **Gestión de Secciones Predefinidas**
    - Los usuarios pueden añadir secciones predefinidas al documento.
    - Los usuarios pueden retirar secciones predefinidas del documento.

3. **Previsualización en Tiempo Real**
    - La aplicación debe mostrar una previsualización en tiempo real de los cambios realizados en el documento.

4. **Exportación de Archivos**
    - Los usuarios deben poder exportar el documento en formato .md listo para usar.

5. **Gestión de Plantillas y Historial**
    - La aplicación debe permitir la gestión de plantillas de secciones.
    - Debe mantener un historial de ediciones realizadas en los documentos.
    - Autenticación de usuarios para acceder a sus documentos y configuraciones personalizadas.

### Requisitos Técnicos

1. **Back-end**
    - Utilizar FastAPI para construir la API del servidor.
    - Implementar endpoints para la gestión de archivos, autenticación y funcionalidades de edición.

2. **Front-end**
    - Utilizar Angular junto con Angular Material para la construcción de la interfaz de usuario.
    - Implementar componentes para la edición de Markdown, previsualización en tiempo real, y gestión de secciones.

## Consideraciones Adicionales

- **Seguridad:** Implementar medidas de seguridad básicas para la autenticación de usuarios y protección de datos.
- **Escalabilidad:** Diseñar la aplicación de manera que pueda escalar con el aumento de usuarios y datos, aunque sea en fases posteriores.
- **Usabilidad:** La interfaz de usuario debe ser intuitiva y fácil de usar, minimizando la curva de aprendizaje.

## Plan de Desarrollo

### Fases del Proyecto

1. **Planificación**
    - Definir claramente los requisitos y el alcance del proyecto. 
    - Crear un plan de acción paso a paso, priorizando las funcionalidades más importantes.

2. **Desarrollo**
    - **Backend:**
        - Comenzar con la configuración básica de FastAPI.
        - Implementar las funcionalidades una por una, verificando que cada una funcione correctamente antes de avanzar.
    - **Frontend:**
        - Configurar Angular y Angular Material.
        - Desarrollar la interfaz comenzando por las partes esenciales (edición de Markdown) y añadiendo gradualmente otras funcionalidades.

3. **Pruebas**
    - Realizar pruebas manuales para cada funcionalidad.
    - Asegurarse de que todas las funcionalidades se integran bien y funcionan correctamente.

4. **Despliegue**
    - Configurar un entorno de producción básico.
    - Desplegar la aplicación, asegurándose de que funciona como se espera.

5. **Mantenimiento**
    - Monitorear el funcionamiento de la aplicación.
    - Realizar mejoras y resolver problemas según se presenten.

---

### Anexos
- Diagrama de Componentes
![Diagrama de Componentes RG drawio](https://github.com/JorgeSDiaz/Readme_Generator/assets/74196015/29f4c7b7-8f61-4817-be49-90a575d118cf)

---

Este documento será actualizado conforme avance el desarrollo del proyecto y se identifiquen nuevos requisitos o ajustes necesarios.