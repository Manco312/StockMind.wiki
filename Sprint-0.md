# Entregable - Sprint 0

## Generalidades del proyecto

### Descripción del problema y su solución software

Las tiendas de barrio, que constituyen el 80% de los clientes de la distribuidora, gestionan su inventario de forma manual o empírica, lo que genera frecuentes desabastecimientos en productos de alta rotación como gaseosas, pan y arroz. Esto provoca pérdidas diarias de 5 a 15 ventas por tienda, equivalentes a entre $200.000 y $500.000 COP mensuales, además de afectar la satisfacción del cliente final. Los clientes preventa tampoco tienen visibilidad precisa del inventario, lo que lleva a pedidos inexactos, sobreinventario en productos de baja rotación y oportunidades de venta perdidas. A pesar de capacitaciones, la informalidad en la gestión persiste. 

La situación descrita exige el desarrollo de una aplicación web que permita gestionar el inventario de forma eficiente, precisa e inteligente. Esta herramienta debe incorporar analíticas, reportes automatizados y un sistema de notificaciones que anticipe desabastecimientos, optimice los pedidos y reduzca las pérdidas económicas. Para garantizar su usabilidad en contextos con conectividad limitada, la solución debe estar basada en una arquitectura de aplicación web progresiva (PWA), lo que permitirá su funcionamiento continuo incluso sin acceso a internet, asegurando una experiencia fluida y confiable en todo momento.

### Personas y roles del proyecto

| **Nombre**                         | **Correo**                    | **Rol**           |
|-----------------------------------|-------------------------------|-------------------|
| Sofia Isaareth Flores Suárez      | sifloress@eafit.edu.co        | Scrum Master      |
| Juan José Gomez Velez             | jjgomezv2@eafit.edu.co        | Tester            |
| Juan Carlos Citelly Guzmán        | jccitellyg@eafit.edu.co       | Arquitecto        |
| Santiago Gómez Ospina             | sgomezo14@eafit.edu.co        | UX                |
| Isabella Camacho Monsalve         | icamachom1@eafit.edu.co       | Desarrolladora    |
| Santiago Manco Maya               | smancom@eafit.edu.co          | Desarrollador     |

### Público objetivo y contexto

- **Encargado de inventario**: Responsable de controlar el stock de productos en la tienda, registrar ingresos y egresos, y mantener actualizado el inventario.
- **Preventista**: Vendedor de la distribuidora que visita tiendas para tomar pedidos, ofrecer productos y gestionar promociones.

![WhatsApp Image 2025-08-05 at 10 54 58 PM](https://github.com/user-attachments/assets/3266a39a-5438-43e6-b4cb-9a2cc276bd1c)

### Descripción del proceso de interacción

- **Encargado de inventario:**

![WhatsApp Image 2025-08-05 at 10 55 04 PM](https://github.com/user-attachments/assets/0391437d-d883-426e-880f-f90208750ea8)

- **Preventista:**

![WhatsApp Image 2025-08-05 at 10 55 11 PM](https://github.com/user-attachments/assets/4aee6978-1d6a-41da-a007-326d7d373023)

### Glosario de términos

- **Tienda de barrio:** Pequeño establecimiento comercial ubicado en zonas residenciales que vende productos de consumo diario. En este contexto, representa el 80% de los clientes de la distribuidora.

- **Distribuidora:** Empresa que se encarga de abastecer a las tiendas de barrio con productos para su reventa. En este caso, tiene una relación directa y recurrente con los tenderos.

- **Inventario:** Conjunto de productos que una tienda tiene disponibles para la venta. Aquí se refiere al control de las cantidades y disponibilidad de productos dentro de la tienda.

- **Desabastecimiento:** Situación en la que un producto no está disponible en la tienda cuando un cliente desea adquirirlo. Es una de las consecuencias principales de la falta de control de inventario.

- **Productos de alta rotación:** Bienes que se venden con mucha frecuencia y en grandes cantidades. En este contexto, se mencionan productos como gaseosas, pan, arroz y snacks.

- **Sobreinventario:** Acumulación innecesaria de productos que no tienen una alta demanda, lo que ocupa espacio, inmoviliza capital y puede derivar en pérdidas.

- **Productos de baja rotación:** Productos que se venden lentamente o con poca frecuencia. Tener demasiados de estos en inventario puede generar ineficiencias.

- **Pedidos incompletos:** Órdenes de compra realizadas por las tiendas a la distribuidora que no incluyen todos los productos necesarios o que presentan cantidades inadecuadas debido a errores en el control de inventario.

- **Oportunidades de venta:** Posibles transacciones que se pierden cuando el cliente no encuentra el producto que busca. La falta de inventario adecuado es la principal causa de estas pérdidas.

- **Gestión informal del inventario:** Manejo del stock sin procedimientos estandarizados ni herramientas digitales, basado en la experiencia o intuición del tendero, lo cual incrementa errores e ineficiencias.


## Determinación de necesidades

### Requisitos funcionales

* **RF1:** El sistema debe permitir el inicio de sesión de los usuarios.
* **RF2:** El sistema debe registrar automáticamente los ingresos y egresos de cada tienda.
* **RF3:** El sistema debe permitir al encargado de inventario seleccionar productos de la distribuidora mediante una lista desplegable para agregar al inventario de su tienda.
* **RF4:** El sistema debe permitir al encargado de inventario modificar el precio de venta de un producto de su tienda.
* **RF5:** El sistema debe permitir visualizar los productos disponibles en una tienda específica.
* **RF6:** El sistema debe generar alertas cuando haya escasez de productos en una tienda.
* **RF7:** El sistema debe realizar análisis de datos del inventario con base en ventas, pérdidas y existencias de productos.
* **RF8:** El sistema debe realizar análisis de datos de los pedidos hechos a la distribuidora.
* **RF9:** El sistema debe permitir al preventista consultar el historial de pedidos realizados por cada tienda, incluyendo fechas, productos solicitados, cantidades y estado del pedido.
* **RF10:** El sistema debe permitir que el preventista registre nuevos usuarios de tipo encargado de inventario.
* **RF11:** El sistema debe permitir al preventista registrar nuevas tiendas de barrio aliadas.
* **RF12:** El sistema debe reducir automáticamente el stock de un producto cuando existencias de este se hayan vencido.
* **RF13:** El sistema debe permitir al preventista realizar operaciones CRUD sobre los productos de la distribuidora.
* **RF14:** El sistema debe permitir al encargado de inventario enviar pedidos de existencias de productos a la distribuidora.
* **RF15:** El sistema debe permitir al preventista aceptar o rechazar los pedidos realizados por las tiendas.
* **RF16:** El sistema debe permitir al encargado de inventario confirmar la llegada de un envío.
* **RF17:** El sistema debe generar reportes de inventario utilizando inteligencia artificial.
* **RF18:** El sistema debe permitir al encargado de inventario especificar la ubicación de las existencias actuales de un producto en la tienda.
* **RF19:** El sistema debe notificar al preventista cuando un pedido ha sido completado.
* **RF20:** El sistema debe generar sugerencias con inteligencia artificial para la distribuidora basadas en los pedidos realizados por las tiendas.

Para la elicitación de los anteriores requisitos se utilizó una lluvia de ideas (por medio de un tablero virtual) para definir los requisitos que debía tener el sistema en base a un análisis profundo del problema planteado. Para ello, todos los miembros del equipo estuvieron presentes en la reunión donde se realizó lo anteriormente mencionado, aportando ideas y, finalmente, dando forma a la idea definitiva de la aplicación que se quiere en un futuro.

La siguiente imagen es evidencia de la reunión mencionada (29/07/25):
<img width="1600" height="600" alt="image" src="https://github.com/user-attachments/assets/2eb408e0-12db-4e20-8587-8b67d5f1e083" />

La siguiente imagen es evidencia del tablero virtual usado para la lluvia de ideas:
<img width="1465" height="600" alt="image" src="https://github.com/user-attachments/assets/91724a70-8f1c-41e1-b57c-26b11c964127" />

### Exploración de antecedentes
En esta parte de la sección 2 exploraremos algunas aplicaciones similares a nuestra propuesta de solución, StockMind, sin embargo, reconocemos el factor diferencial con el que cuenta nuestra aplicación respecto a otras soluciones similares encontradas en el mercado.

**1. Odoo Inventory**

**Url Acceso:** https://www.odoo.com/es/app/inventory

Este podría ser la mayor competencia de nuestra solución. Al ser un gestor de inventario bastante completo. Sin embargo, nuestra solución se enfoca en el mercado de las tiendas de barrio; solucionando una problemática puntual de un sector específico.

Odoo Inventory es una solución demasiado robusta, que sería accesible para compañías de un tamaño bastante grande; es allí donde StockMind se posiciona como una solución igual de completa, pero enfocada a ser más accesible a negocios de barrio o sin grandes capacidades financieras.

<img width="1865" height="600" alt="image" src="https://github.com/user-attachments/assets/28f2a39c-7dbe-4d06-89b8-c2a1b71f7e43" />

**2. Zoho Inventory**

**Url Acceso:** https://www.zoho.com/es-xl/inventory

StockMind ofrece a comparación de ZohoInventory, una accesibilidad offline a la aplicación. Además de esto, complementa las funcionalidades tradicionales de gestión de inventario con herramientas de IA para el análisis de datos y operaciones. Al igual que con el resto, StockMind se enfoca en la distribución y gestión de inventario a tiendas locales.

<img width="1861" height="600" alt="image" src="https://github.com/user-attachments/assets/273e7cf2-629f-42bd-a40f-1f69ce1400db" />

**3. Inflow Inventory**

**Url Acceso:** https://www.inflowinventory.com/
 
StockMind a diferencia de inFlow Inventory ofrece un PWA totalmente funcional offline, de modo que tenderos y preventistas nunca pierdan acceso por falta de señal. Además, añade IA que anticipa situaciones de riesgo o desabastecimientos y recomienda acciones a medida. Todo esto en una interfaz intuitiva pensada para tiendas de barrio, facilitando su uso y manteniendo a la distribuidora al tanto de las tiendas a las que vende sus productos. 

<img width="1864" height="600" alt="image" src="https://github.com/user-attachments/assets/267195a1-ef5d-40f1-8e99-78a54efc3948" />

## User Story Mapping y Backlog del Producto

### Story Mapping

![Mapping P2](https://github.com/user-attachments/assets/b5668485-6d10-4aa8-b1a0-c00aaafca23a)

Para mejor visualización, se puede visualizar el Miro con el siguiente link:

[https://miro.com/app/board/uXjVJXj7Ibg=/?share_link_id=279514069751](https://miro.com/app/board/uXjVJXj7Ibg=/?share_link_id=279514069751)

### Backlog

El link del Backlog del producto es el siguiente:

[https://github.com/users/Manco312/projects/2/views/1](https://github.com/users/Manco312/projects/2/views/1)

### Sprint 1 Planning

Cada historia de usuario dentro del Backlog cuenta con los items pedidos: una lista de tareas y unos criterios de aceptación (ambos en su descripción), estimación del esfuerzo (con la técnica t-shirt sizing con una talla como, por ejemplo, S ó M), una épica (según el user story mapping), un sprint asignado y uno o más responsables.

## Diseño de la Arquitectura

### Alcance

El MVP de StockMind estará enfocado en ofrecer una solución práctica y efectiva para distribuidores y tenderos, facilitando la gestión de inventario, la visualización de productos, y la comunicación entre ambos roles, dentro de una interfaz web responsive y accesible.

Este primer alcance contempla las funciones esenciales que permiten validar el modelo de negocio y recibir retroalimentación de los usuarios, incluyendo:

- Registro e inicio de sesión de distribuidores y tenderos.
- Gestión básica de productos e inventario por parte de los distribuidores.
- Visualización de productos por parte de los tenderos.
- Búsqueda, filtrado y exploración de productos.
- Interacción básica entre tenderos y distribuidores mediante solicitudes.
- Reportes estadísticos entre tiendas y productos.

Este alcance inicial permitirá verificar la propuesta de valor de la app: mejorar la organización del inventario y facilitar la toma de decisiones informadas en pequeños negocios.

### Dimensiones del sistema y Requisitos no funcionales

A continuación se encuentran los Requisitos No Funcionales (RNF) que dan cuenta de las dimensiones del sistema:

* **RNF1:** El sistema debe responder a las solicitudes de los usuarios en un tiempo inferior a 2 segundos en el 95% de los casos.
* **RNF2:** Las operaciones críticas (como registrar ventas o enviar pedidos) deben completarse en menos de 1 segundo en condiciones normales de carga.
* **RNF3:** El sistema debe soportar al menos 500 usuarios concurrentes sin degradar el rendimiento.
* **RNF4:** Debe ser capaz de procesar hasta 50 peticiones por segundo, considerando picos de actividad como eventos de promoción.
* **RNF5:** La interfaz debe ser intuitiva y permitir realizar las operaciones principales en máximo 6 clics.
* **RNF6:** El sistema debe estar disponible al menos el 99.5% del tiempo mensual, garantizando alta disponibilidad especialmente durante horas comerciales.
* **RNF7:** El sistema debe permitir un uso nativo de este, que permita visualizar los elementos guardados hasta el momento de la última conexión a internet a través de estrategias como el uso de la caché.

### Modelado del dominio
![Blank diagram (1)](https://github.com/user-attachments/assets/0db40c55-caa8-49bd-bd23-58f8db021e32)


### Descripción de los componentes

A continuación se encuentran descritos los distintos componentes de la aplicación, junto con sus responsabilidades principales (que incluyen sus respectivos nombres en el diagrama de componentes de la siguiente sección) y, finalmente, la tecnología a usar en el proyecto.

**1. Inventario**

**Descripción:**  
Gestiona todas las operaciones relacionadas con productos y existencias.

**Responsabilidades principales:**
- `registrarProducto`: Registrar nuevos productos.
- `añadirExistencias`: Añadir stock.
- `eliminarExistencias`: Retirar stock.
- `eliminarProductos`: Borrar productos.
- `mostrarProductos`: Listar productos.
- `mostrarExistencias`: Mostrar niveles de inventario.
- `calcularEstadoMonetario`: Calcular valor económico.
- `notificarBajoStock`: Alertar niveles bajos.

**2. Pedidos**

**Descripción:**  
Este componente permite manejar pedidos, su envío, revisión y confirmación.

**Responsabilidades principales:**
- `envioPedido`: Generar y enviar pedidos.
- `revisionPedido`: Revisar estado de pedidos.
- `confirmarLlegada`: Confirmar recepción.
- `alertasConfirmacion`: Notificaciones de confirmación.

**3. Cuentas**

**Descripción:**  
Gestión de cuentas de usuario y autenticación.

**Responsabilidades principales:**
- `signupCuenta`: Registro de usuario.
- `loginCuenta`: Inicio de sesión.
- `logoutCuenta`: Cierre de sesión.

**4. Inteligencia**

**Descripción:**  
Componente analítico y de inteligencia artificial que se encarga de generar recomendaciones y un análisis de datos de valor para el negocio.

**Responsabilidades principales:**
- `recoleccionDatos`: Obtención de datos de operaciones.
- `analisisDatosTienda`: Procesamiento de datos de tienda.
- `analisisDatosDistribuidora`: Procesamiento de datos de distribuidora.
- `sugerenciasIATienda`: Recomendaciones a la tienda.
- `sugerenciasIADistribuidora`: Recomendaciones a la distribuidora.

**Tecnologías Base del Proyecto**

- Como tecnología principal del proyecto (es decir, con esta se construirán todos los componentes de la aplicación), se tiene a **Next.js**, un Framework que permite un frontend con React y un Backend con manejo de APIs. Se escogió debido a su versatilidad y a que permite crear aplicaciones de tipo PWA, uno de los objetivos del proyecto. Aparte de lo anterior, se usará una Base de Datos SQL en el SGBD MySQL.
- En específico, en el componente de **Inteligencia** se integrará la **API de OpenAI** para realizar los informes generados con inteligencia artificial.

### Diagrama de componentes del sistema

<img width="1339" height="600" alt="Diagrama de componentes P2 (2)" src="https://github.com/user-attachments/assets/e43e3dd0-9dbe-4c3f-a14d-b39ebbc3456f" />

## Diseño de interfaces

### Prototipo

<img width="1117" height="634" alt="image" src="https://github.com/user-attachments/assets/eca0b1b6-4969-4a41-b1d6-ba23b95f6a9e" />

El prototipo completo y su flujo está diseñado en el siguiente figma:

https://www.figma.com/design/0VEs6UtnajU5XPeKoE9cfX/StockMind?node-id=0-1&t=c9OXIkvgPlfNRR2S-1

### Prueba de prototipo

Se realizaron pruebas de usabilidad con varios usuarios, estudiantes universitarios, quienes interactuaron con el prototipo sin haber recibido instrucciones previas. Estas sesiones permitieron observar comportamientos espontáneos y detectar oportunidades de mejora en la experiencia de usuario.

Durante las pruebas, se destacó positivamente el diseño visual, la organización clara del contenido y la facilidad para acceder a las distintas secciones y funcionalidades del sistema. La navegación resultó intuitiva para los usuarios, lo cual permitió completar las tareas propuestas sin necesidad de asistencia externa.

Uno de los comentarios recurrentes fue la importancia de poder regresar atrás desde cualquier pantalla o sección de la aplicación, funcionalidad que los usuarios valoraron como crítica para no sentirse atrapados o perdidos dentro del flujo de la interfaz. Este hallazgo permitió reforzar el enfoque en una navegación consistente y accesible.

Además, algunos usuarios sugirieron incorporar breves descripciones o ayudas contextuales para ciertas funciones, especialmente aquellas relacionadas con la gestión de inventario, con el fin de mejorar la curva de aprendizaje en los primeros usos.

En general, el prototipo superó satisfactoriamente las pruebas de usabilidad iniciales, validando tanto el diseño como la propuesta funcional del MVP.

![Imagen de WhatsApp 2025-08-06 a las 13 06 47_3c06482d](https://github.com/user-attachments/assets/1b37d48c-0558-4a8c-ae22-2a92551bf9eb)
![Imagen de WhatsApp 2025-08-06 a las 13 06 48_a55242ca](https://github.com/user-attachments/assets/325d9151-b1b0-4fbc-95b7-18fe437ba600)
