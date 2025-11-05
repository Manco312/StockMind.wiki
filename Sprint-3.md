# Entregable Sprint 3 - Producto Final

## Riesgos y contingencias

### Principales Riesgos Identificados

### 1. **Riesgo Tecnológico**
- **Descripción**: Dependencia de APIs externas (OpenAI) y posibles interrupciones en servicios cloud
- **Impacto**: Alto - Afectaría la funcionalidad predictiva y disponibilidad del servicio
- **Probabilidad**: Media
- **Mitigación**: Implementar caché agresivo para consultas IA, tener proveedores cloud alternativos (AWS/Google Cloud), y asegurar funcionalidad offline completa para operaciones críticas

### 2. **Riesgo de Adopción/Mercado**
- **Descripción**: Resistencia al cambio por parte de tenderos acostumbrados a métodos tradicionales
- **Impacto**: Alto - Afectaría directamente las proyecciones de adquisición de clientes
- **Probabilidad**: Media-Alta
- **Mitigación**: Trial gratuito de 14 días, onboarding personalizado vía WhatsApp, interfaz extremadamente simple, y casos de éxito documentados. Ajustar estrategia de marketing según feedback de primeros 100 clientes

### 3. **Riesgo Financiero**
- **Descripción**: No alcanzar punto de equilibrio en mes 8 según proyección, requiriendo capital adicional
- **Impacto**: Medio - Podría retrasar crecimiento o requerir nueva ronda de inversión
- **Probabilidad**: Media
- **Mitigación**: Mantener runway de 12 meses mínimo, reducir costos fijos si no se alcanzan 150 clientes en mes 6, considerar modelo de ingresos alternativos (comisiones por ventas a distribuidoras)

### 4. **Riesgo Competitivo**
- **Descripción**: Entrada de competidores con mayor músculo financiero o soluciones similares
- **Impacto**: Medio - Podría erosionar market share y presionar precios
- **Probabilidad**: Media
- **Mitigación**: Enfoque en funcionalidad offline como diferenciador clave, construir switching costs mediante datos históricos valiosos, y establecer alianzas exclusivas con distribuidoras principales

### 5. **Riesgo Operacional**
- **Descripción**: Dificultad para escalar soporte al cliente con crecimiento acelerado
- **Impacto**: Medio - Afectaría satisfacción y retención (churn)
- **Probabilidad**: Media-Alta
- **Mitigación**: Chatbot IA desde día 1, documentación extensa y tutoriales en video, automatización de onboarding, y contratación proactiva de personal de soporte antes de superar 300 clientes

### 6. **Riesgo Regulatorio/Legal**
- **Descripción**: Cambios en normativa de protección de datos o comercio electrónico
- **Impacto**: Bajo-Medio
- **Probabilidad**: Baja
- **Mitigación**: Cumplimiento estricto con Ley 1581 de Protección de Datos desde el inicio, auditorías de seguridad periódicas, y asesoría legal continua

---

### Conclusión - Viabilidad del Proyecto

### Viabilidad Técnica: **ALTA**

El proyecto es técnicamente viable utilizando tecnologías probadas y accesibles:
- Stack moderno y escalable (Next.js + Supabase + OpenAI API)
- Arquitectura que permite funcionalidad offline crítica
- Equipo técnico capacitado con experiencia en desarrollo full-stack
- Infraestructura cloud con costos predecibles y escalables

### Viabilidad Económica: **ALTA**

Las proyecciones financieras demuestran sostenibilidad económica:
- **Punto de equilibrio operativo**: Mes 8 (realista con 256 clientes pagos)
- **Recuperación de inversión inicial**: Mes 13 ($13.6M invertidos)
- **Rentabilidad consolidada**: Año 2 genera $436M, Año 3 genera $1.178M
- **ROI acumulado a 3 años**: 11.700% sobre inversión inicial
- **CAC recuperable**: Con LTV estimado de $1.8M por cliente y CAC de $180K, ratio LTV:CAC de 10:1

El modelo SaaS con costos variables controlados ($16K/cliente) y precios competitivos ($69K promedio) genera márgenes saludables desde el punto de equilibrio.

### Viabilidad Operativa: **MEDIA-ALTA**

El modelo operativo es ejecutable con recursos planificados:
- Estrategia de adquisición diversificada (digital + alianzas + BTL)
- Procesos automatizados que permiten escalar sin crecimiento lineal de costos
- Equipo inicial suficiente para primeros 500 clientes
- Plan de expansión geográfica gradual reduce complejidad operativa

**Desafíos identificados**: La ejecución exitosa depende críticamente de (1) lograr conversión de trial del 35%, (2) mantener churn mensual bajo 5%, y (3) cerrar alianzas con al menos 2 distribuidoras principales en primer año.

## Conclusión Final: **PROYECTO VIABLE Y RECOMENDADO**

StockMind presenta una oportunidad de negocio sólida con:
- **Problema real y cuantificable**: Tenderos pierden hasta $450K/mes por mala gestión de inventarios
- **Solución diferenciada**: Funcionalidad offline + IA predictiva a precio accesible
- **Mercado amplio**: 1.3M tiendas en Colombia, objetivo conservador de 3.890 clientes (0.3% penetración)
- **Modelo escalable**: Costos variables controlados, margen bruto >70% post equilibrio
- **Retorno atractivo**: Rentabilidad positiva desde año 2, acumulado >$1.600M en 3 años

Los riesgos identificados son manejables mediante las estrategias de mitigación propuestas. Se recomienda proceder con la implementación manteniendo vigilancia especial sobre: tasas de conversión trial-pago, costo de adquisición real vs proyectado, y velocidad de cierre de alianzas estratégicas.

**Recomendación**: Ejecutar con inversión inicial de $13.6M, revisando KPIs críticos mensualmente y activando plan de contingencia si no se alcanzan 150 clientes pagos en mes 6.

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
