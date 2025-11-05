# Entregable Sprint 3 - Producto Final

## Riesgos y contingencias

## Conclusión y viabilidad

## Resultados pruebas de usabilidad

Se ejecutaron las pruebas de usabilidad siguiendo el protocolo definido. Por motivos de disponibilidad y logística, no fue posible realizar las pruebas con tenderos ni personal de distribuidora, por lo que participaron 9 usuarios comunes. Aun así, las pruebas permitieron identificar problemas de uso generales y oportunidades claras de mejora en la interfaz y los flujos principales.

### 1. Ejecución del protocolo

* ¿Se aplicaron todas las tareas del protocolo?
Sí. Se realizaron las 5 tareas planificadas (login, crear producto, registrar venta, notificación→pedido y consulta de reportes.

* ¿Los participantes representaron al público objetivo?
No completamente. No se logró reclutar tenderos ni personal de distribuidora. En su lugar se utilizaron personas comunes que presentan un nivel de familiaridad tecnológica.

* ¿Se siguió el protocolo de preguntas de seguimiento/entrevista?
Sí. Se aplicaron las preguntas del protocolo, además de preguntas de sondeo.

### 2. Datos recogidos

* Datos recopilados: tiempos por tarea, tasas de éxito (sin ayuda), errores, notas observacionales y comentarios.

* Organización: participantes codificados (U01…U09); dataset con métricas crudas usado para análisis comparativo.

### 3. Resultados cuantitativos (resumen)

Nota: Los tiempos y las dificultades pueden ser ligeramente mayores debido a que los usuarios no pertenecen al público objetivo.

Participantes: 9 usuarios.

Tiempos promedio:

Login: 35–45 s (dentro del rango esperado).

Registrar producto: 2:10 min.

Actualizar stock por venta: 1 min.

Notificación → pedido: 3 min.

Errores críticos: promedio 0.6 por tarea.

Satisfacción (1–5): 4.6

### 4. Resultados cualitativos

Puntos fuertes

* La navegación principal es intuitiva incluso para usuarios sin experiencia en inventarios.

* El flujo de actualización de stock es rápido de entender.

* El flujo de manejo de inventario de la distribuidora es fácil de entender.

Problemas recurrentes

* Complejidad en creación de pedidos.

### 5. Conclusiones y recomendaciones

Aunque los participantes no coincidieron con el público objetivo, las pruebas revelaron problemas de usabilidad generales que igualmente afectarían a tenderos o personal preventista.

## Manual de usuario
Visita la página del [Manual de uso de StockMind](https://github.com/Manco312/StockMind/wiki/Manual-de-Usuario)

## Despliegue de la aplicación

### Descripción del despliegue

StockMind está desplegado en Google Cloud Platform (GCP) utilizando Docker y Watchtower para habilitar un sistema de despliegue continuo y automatizado.
Gracias a la integración con GitHub Actions y Docker Hub, cada vez que se realiza un push al repositorio se construye una nueva imagen y se actualiza automáticamente el contenedor en producción.

Este enfoque garantiza un proceso mantenible, escalable y confiable.
La aplicación está disponible en el siguiente enlace:

[http://34.29.53.93](http://34.29.53.93)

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
