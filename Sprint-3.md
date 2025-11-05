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
