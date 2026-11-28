# Tienda Digital — preview aislada

Frontend estático tipo marketplace, con productos cargados desde `products.json`. La propietaria puede editar ese archivo para agregar nombre, categoría, precio, descripción, ícono, envío, stock y prioridad.

Incluye buscador, filtros automáticos por categoría, orden, ficha de producto, carrito y consulta de compra por WhatsApp con nombre y código postal. Tiene una pantalla de seguimiento con códigos de ejemplo.

## Publicar
Se puede alojar como sitio estático gratis (por ejemplo GitHub Pages); el dominio propio puede apuntar a ese hosting cuando la propietaria lo decida. El archivo `products.json` debe quedar junto a `index.html` en la raíz.

## Límites
- No hay pagos, stock o pedidos reales guardados; la consulta se abre en WhatsApp.
- No calcula envío; solicita código postal para cotizar manualmente.
- Seguimiento solo demostrativo; los estados y códigos no representan compras reales.
- El número de WhatsApp heredado del prototipo debe verificarse antes de usar públicamente.
- Para editar productos basta modificar `products.json` con JSON válido. `price: null` muestra “Consultar precio”; usar un número publica el precio indicado.
