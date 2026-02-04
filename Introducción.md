<a name="intro"></a>
## 1. Introducción
Bar MVVM es una aplicación para registrar pedidos de forma rápida.
El usuario puede crear un pedido para una mesa o un cliente, 
añadir productos con cantidades y consultar un resumen con el total.

<a name="requisitos"></a>
## 2. Requisitos y acceso
Para usar la aplicación:

1. Abre la app (emulador/dispositivo/navegador).
2. En la pantalla principal verás la lista de pedidos.
3. Pulsa en  **Nuevo pedido** para crear uno.

<a name="pedidos"></a>
## 3. Pantalla principal: Pedidos
En esta pantalla se muestra una lista de pedidos existentes.

Cada pedido incluye:
- Mesa o nombre del cliente.
- Número total de productos.
- Total del pedido.

Acción principal:
- **Nuevo pedido**: abre la pantalla de creación de pedido.

<a name="crear-pedido"></a>
## 4. Crear pedido
En esta pantalla se construye el pedido antes de guardarlo.

Pasos: 
1. Escribe **Mesa o nombre** (se permiten letras, números y guiones; ejemplo: "Mesa-5", "Jesús-5", "Jesús 5").
2. Pulsa **Añadir productos** para abrir la carta.
3. Revisa el **Resumen provisional**(productos, cantidades y subtotal).
4. Pulsa **Ver resumen** para comprobar el pedido final.
5. Pulsa **Guardar pedido** para confirmar y volver a la lista.
6. Pulsa **Cancelar** para salir sin guardar.

Validaciones:
- Si falta la mesa/nombre o no hay productos, la app mostrará un mensaje y no permitirá continuar.

<a name="seleccionar-productos"></a>
## 5. Seleccionar productos

Aquí se eligen productos y cantidades.

Cómo funciona:
1. Usa **+** para añadir unidades.
2. Usa **-** para quitar unidades (nunca baja de 0).
3. Pulsa **Confirmar** para devolver la selección al pedido.
4. Pulsa **Cancelar** para volver sin cambios.

Mensajes:
- Si confirmas sin seleccionar nada, aparece un aviso indicando que debes escoger al menos un producto.

<a name="resumen"></a>
## 6. Resumen del pedido
Muestra el pedido final con:

- Mesa/nombre.
- Listado de productos con precio, cantidad y subtotal.
- Total final del pedido.

Acción:
- **Volver**: regresa a la pantalla anterior.