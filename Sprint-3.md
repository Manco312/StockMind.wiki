# Entregable Sprint 3 - Producto Final

## Riesgos y contingencias

## Conclusión y viabilidad

## Resultados pruebas de usabilidad

## Manual de usuario
Visita la página del [Manual de uso de StockMind](https://github.com/Manco312/StockMind/wiki/Manual-de-Usuario)

## Despliegue de la aplicación

### Descripción del despliegue

StockMind está desplegado en Google Cloud Platform (GCP) utilizando Docker y Watchtower para habilitar un sistema de despliegue continuo y automatizado.
Gracias a la integración con GitHub Actions y Docker Hub, cada vez que se realiza un push al repositorio se construye una nueva imagen y se actualiza automáticamente el contenedor en producción.

Este enfoque garantiza un proceso mantenible, escalable y confiable.
La aplicación está disponible en el siguiente enlace:

[http://34.63.74.154](http://34.63.74.154)

### Proceso de despliegue

<img width="1155" height="490" alt="image" src="https://github.com/user-attachments/assets/9e750d60-2a1d-44f8-885a-9d63e6fd1004" />

1. A través de GitHub Actions se actualiza la imagen en DockerHub con cada push a la rama main.
2. Watchtower revisa constantemente si la imagen de DockerHub se actualiza.
3. Si la imagen de DockerHub se actualiza, Watchtower tumba el contenedor de la aplicación y lo vuelve a montar con la imagen actualizada.

## Desarrollo de código

El Sprint 3 del proyecto StockMind ha concluido exitosamente, logrando la implementación completa de los requisitos funcionales planificados y manteniendo una gestión técnica robusta.

### Cumplimiento Funcional

Todas las funcionalidades planificadas fueron desarrolladas, probadas e integradas exitosamente al Producto Mínimo Viable (MVP), cumpliendo con los criterios de aceptación definidos para cada historia de usuario.

### Gestión Técnica del Desarrollo

El equipo utilizó Git de manera apropiada durante todo el proyecto, siguiendo las mejores prácticas de control de versiones con commits descriptivos, uso adecuado de ramas para desarrollo de features, pull requests revisados y mantenimiento de un historial de cambios claro y trazable.

**El repositorio contiene todo el código correspondiente al MVP.**

El repositorio está completo y actualizado con todo el código fuente del MVP, configuraciones necesarias, documentación técnica y de usuario, pruebas automatizadas (unitarias, integración y E2E), y scripts de deployment.

### Requisitos Desarrollados en Sprint 3

Durante este sprint se completaron 6 Historias de Usuario (H.U. 8, H.U. 17, H.U. 19, H.U. 20, H.U. 21 y H.U. 22) enfocadas en:

- Generación de reportes de inventario con inteligencia artificial para detectar patrones y hacer proyecciones
- Análisis de datos de pedidos para optimización logística y distribución
- Disminución de stock disponible
- Notificaciones de pedidos completados para seguimiento al cliente
- Sugerencias generadas por IA basadas en pedidos para anticipar la demanda
- Visualización del inventario de distribuidora

### Impacto del Sprint 3

Este sprint ha fortalecido significativamente las capacidades del sistema StockMind en áreas clave como la implementación de funcionalidades de IA para análisis predictivo, mejoras en la gestión de inventario, optimización logística mediante análisis de datos, sistemas de notificaciones y herramientas de visualización de datos para monitoreo del inventario.
