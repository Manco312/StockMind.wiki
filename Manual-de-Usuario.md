# **Introducción**

Bienvenido al manual de usuario de **StockMind**, una herramienta diseñada para optimizar la gestión de inventarios, pedidos y ventas de manera eficiente y automatizada.
En este documento encontrarás las instrucciones necesarias para utilizar cada una de las funcionalidades del sistema, desde la creación de productos hasta el seguimiento de órdenes.

> Es importante tener en cuenta que, a lo largo de este manual, las palabras **“orden”** y **“pedido”** se emplean como **sinónimos**, refiriéndose al mismo proceso dentro de la plataforma.

StockMind busca facilitar tu trabajo diario y mejorar el control de tu negocio. ¡Comencemos!

## Inicio de sesión
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/3b7cea53-7166-4dda-9ed8-9cff245399c6" />

Al entrar a la página de inicio dar clic en Entrar.

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/add86622-0681-4ff2-8309-d3c8d80079ef" />

Iniciar sesión como dueño de tienda o distribuidor con las credenciales previamente asignadas para finalmente iniciar sesión.

# Flujo de uso: Encargado de Inventario en tienda

## Dashboard Principal
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/1f243978-f641-4b9e-92eb-660d8ea7cda3" />

1. **Campana de notificaciones:** Desde aquí se reciben las notificaciones del estado de ordenes. Es una herramienta de fácil acceso para la gestión de las mismas.

2. **Resumen de inventario:** Aquí se ve un resumen general del inventario de la tienda.

3. **Barra lateral:** Desde esta se puede desplazar a las diferentes secciones de la página.

4. **Botón agregar productos:** Un enlace directo para añadir un nuevo producto al inventario de la tienda.

5. **Botón alertas activas:** Enlace directo a vista de alertas de la página.

## Inventario 
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/b90b3d4d-187c-4822-806b-396098023814" />

Esta es la vista principal del inventario. Desde esta se puede acceder al menú de alertas, añadir nuevos productos al inventario y buscar productos. También se ve una información general de cada producto.

### Vista específica de producto
<img width="auto" height="200" alt="image" src="https://github.com/user-attachments/assets/e24949f3-73b0-49fb-91c3-2902a66315ab" />

Acá se puede ver precio de venta en la tienda, stock actual y stcok mínimo de cada producto. Las etiquetas en la imagen corresponden a:
1. **Etiqueta de disponibilidad:** Indica si el producto está disponible en la distribuidora.
2. **Botón Editar:** Para acceder a la página de edición de producto.
3. **Botón Historial:** Para acceder a la página de historial de actualizaciones de un producto.

### Página de edición de producto
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/a0b41f0d-e8e3-4f49-8b24-fe37fc0f1baa" />

Acá se puede editar el precio de venta, stock mínimo y/o cantidad actual de un producto específico.
> Para editar la cantidad actual de un producto marcar la casilla "Modificar Stock", seleccionar el lote correspondiente e ingresar la nueva cantidad. Si el cambio de stock viene de una orden, se ajusta automáticamente.

### Página de historial de actualizaciones
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/789cfdc2-b0a8-43e5-80aa-394a16784065" />

Acá se pueden visualizar todas las actualizaciones de un producto para tener control de historial de precios y cantidades. 

### Página para añadir productos al inventario
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e73fc2ac-99b1-4ec6-bd80-41e9f05363eb" />

Seguir las indicaciones. Para seleccionar un producto, hacer click en la tarjeta de este.

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/9de34a13-ea69-46ba-817b-f8985cf0fee2" />

Al seleccionar todos los productos que se quieren añadir, dar click en "Agregar n productos".


### Página de alertas
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/550c9bc5-7366-49b7-bb2d-c54d2ea7516f" />


Acá se pueden visualizar las alertas de stock bajo y de productos vencidos en caso de que haya alguno. Desde aquí se puede hacer una orden para un producto con bajo stock desde el botón "Hacer pedido". En caso de que ya haya un pedido en curso, se muestra el mensaje de notificación.


## Pedidos

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/7900b144-3421-4da4-b944-4f9c949cf580" />

Esta es la vista principal de los pedidos. Desde esta se puede hacer un nuevo pedido, visualizar y gestionar los pedidos actuales. También se ve una información general de todos los pedidos de la tienda.

### Página de Nuevo Pedido
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/9d62eeba-9f8e-4c60-8dfa-d99505f1c3fc" />

Para hacer un nuevo pedido, seleccionar un producto del inventario del menú desplegable e indicar la cantidad. Para confirmar presionar "Crear pedido". Al crear un nuevo pedido, este se encontraá en estado "pending" hasta que sea aceptado o rechazado por la distribuidora.

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e5db26dc-c268-4933-b442-016294031ac2" />

Una vez la distribuidora responde a la petición de un nuevo pedido, llega una notificación. Al dar clic en esta se puede acceder a la vista para marcar una orden como recibida (cuando lleguen las existencias del producto ordenado).

### Alternativa: Página "Gestionar Pedidos"
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/5684fbf0-ef72-4648-a146-94b3bf474bf4" />

También se puede acceder a la vista para recibir una orden desde la vista "Gestión de pedidos" del encargado del inventario.
> En esta página se puede visualizar todo el historial de pedidos de la tienda. Estos se clasifican en aceptados, pendientes, rechazados y recibidos.

### Vista para aceptar pedido
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e89f0155-6c02-42ad-a152-281b3e3247d5" />

Cuando se recibe el pedido, se puede ver la información general de este. También se debe llenar el campo para guardar la ubicación del producto en la tienda. Finalmente presionar "Confirmar recepción".

### Página de analítica y estadísticas
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/03912532-eaaa-45eb-b000-3cc3640c93a2" />

En esta sección se divide en varias partes que facilitan la gestión del inventario del dueño de tienda, entre estas están:
1. Filtros de análisis: Para filtrar las ventas por rango de días y categorías.
2. Análisis con IA: Para generar reportes con IA de flujo de ventas y rotación de productos. 

Sección de productos
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/41bc455a-7443-4a7b-b1e1-c5d6602fb0ae" />

Sección de insights y recomendaciones y descarga de análisis mensual y de rotación de productos
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/5e3a8006-9ea0-49db-909c-01eaad93d286" />

Para acceder a los reportes, dar click en el botón "Descargar".









# Flujo de uso: Distribuidor

## Dashboard Principal
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/5bbc6335-96aa-4c9b-a99a-b8470e944c19" />

1. **Campana de notificaciones:** Desde aquí se reciben las notificaciones del estado de ordenes. Es una herramienta de fácil acceso para la gestión de las mismas.

2. **Barra lateral:** Desde esta se puede desplazar a las diferentes secciones de la página.

3. **Resumen de inventario:** Aquí se ve un resumen general de las tiendas aliadas y del inventario de la distribuidora.

4. **Botón añadir tienda:** Un enlace directo para añadir una nueva tienda aliada.

5. **Botón registrar encargado:** Enlace directo para registrar un nuevo encardado de tienda para asociarlo a esta.

## Vista de inventario del distribuidor
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/084d7edd-cad8-4194-9378-9c39b90fc73e" />

1. **Agregar nuevo producto:** Se puede diligenciar la información del formulario para agregar un nuevo producto al catálogo de la distribuidora. Para finalizar, dar clic en "Agregar".

2. **Botón Editar:** Al dar clic en este botón se puede editar un producto específico. Los campos de edición son los mismos que al agregar un nuevo producto. Para finalizar, dar clic en "Actualizar".

3. **Botón Eliminar:** Presionar para eliminar un producto del catálogo.

4. **Catálogo de productos:** Aquí se ve un catálogo de todos los productos ofrecidos por la distribuidora.

### Vista Tiendas Aliadas
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/496b5ad2-06fd-4126-8535-bc3f1da4cce0" />
Aquí se pueden visualizar todas las tiendas aliadas de la distribuidora.

1. **Botón Ver Historial:** Enlace directo para registrar un nuevo encardado de tienda para asociarlo a esta.

2. **Botón Añadir Tienda:** Un enlace directo para añadir una nueva tienda aliada.

3. **Ver historial:** Para visualizar el historial de pedidos de una tienda. Se puede visualizar la interfaz de esta página abajo, bajo el título "Alternativa: Historial de pedidos de Tienda Aliada".

### Vista para registrar Nueva Tienda
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/1153ee71-c8ea-41ed-b848-90c7351f6007" />

Llenar los campos correspondientes y presionar "Añadir tienda".
> Se debe registrar una nueva tienda antes de registrar un nuevo encargado.

### Vista para registrar Nuevo Encargado
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/3211051c-7d32-4745-b5b1-a14b1804aa3a" />
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/6b28bef4-550b-45d2-97aa-9278bff40add" />

Llenar los campos correspondientes, seleccionar la tienda respectiva del menú desplegable y presionar "Registrar Encargado".


### Recepción de nueva orden
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/468e986c-4728-4163-b786-a8d40e5e2251" />

Al recibir una nueva orden, se visualizará una notificación en la campana. Al dar click en esta se puede entrar a la vista para responder una orden pendiente. 

### Vista para responder orden
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/bf7a1d54-ffae-46aa-931b-c6ebdfebe937" />

Para responder una orden se especifica el lote (batch) que se va a enviar y la fecha de expiración de los productos en el lote. Finalmente dar clic en "Aceptar orden". También se puede rechazar la orden con el botón "Rechazar".

### Alternativa: Historial de pedidos de Tienda Aliada
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/7d6dc26b-736c-4282-aaa9-54edc17889de" />

También se puede acceder a la vista para responder orden desde la visualización general de los pedidos de una tienda específica. Se accede a esta con el botón "Responder".

### Orden marcada como recibida por tienda
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e372c381-d357-4eb1-ac77-b5677159f0b9" />

Cuando el encargado de inventario de una tienda marca una orden como recibida, llega la notificación. Al presionar esta se puede acceder a toda la información del historial de pedidos de la tienda en la página correspondiente.


### Sección de estadísticas
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/fb7a8028-cb1b-4cbc-bbe6-9110cc70d7fb" />

Se pueden filtrar las estadístcias por periodo de tiempo y categorías.
> Al presionar el botón "Ver análisis" se puede acceder a:

Resúmen de actividad de tiendas
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e880d002-bdb5-4b63-8cff-86e18380ca73" />

### Rotación de productos
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/b588e51a-df2b-4735-9d25-a53ee7a2c8fa" />

### Insights y recomendaciones
<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/e1bf09ba-6f56-4191-bddc-03256190d42f" />

Aquí se incluye un análisis detallado de que productos priorizar, cuales sacar del mercado e información de valor sobre ventas y las tiendas aliadas.







