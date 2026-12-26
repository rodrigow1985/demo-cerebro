# Módulo Ventas

Documento vivo: describe lo que el módulo hace hoy en producción. Se actualiza cada vez que una funcionalidad llega a producción.

## Qué puede hacer hoy

| Funcionalidad | Desde la versión | Análisis |
|---|---|---|
| Consultar la lista de precios: código, nombre y precio unitario de cada producto | 1.0.0 | Funcionalidad inicial, sin análisis |
| Calcular el total de un pedido con descuento por cantidad: subtotal, descuento y total a cobrar | 1.0.0+60fdc69 | [FAB-7](funcionalidades/FAB-7-descuento-por-cantidad.md) |

### Calcular el total de un pedido

La usan los vendedores y el jefe de ventas, con la misma pantalla y sin diferencias entre ellos.

- **Armar el pedido:** se elige un producto de la lista de precios y se indica la cantidad. Si el producto ya estaba cargado, las cantidades se suman en el mismo renglón.
- **Corregir el pedido:** se puede cambiar la cantidad de un producto o quitarlo.
- **Ver los importes en el momento:** el subtotal, el descuento y el total a cobrar se actualizan con cada cambio.
- **Descuento por cantidad:** si el pedido suma 10 unidades o más, entre todos los productos, se descuenta el 10% del subtotal. Con menos de 10 unidades no hay descuento. Ejemplo: 9 Lámparas LED 10 W no tienen descuento; 10 Lámparas suman $ 20.000,00, con un descuento de $ 2.000,00 y un total de $ 18.000,00.
- **Cantidades no válidas:** la cantidad tiene que ser un número entero mayor que cero. Si no lo es, el sistema explica el motivo y no muestra el subtotal, el descuento ni el total hasta que se corrija.

Como el descuento alcanza a todo el pedido, agregar una unidad puede bajar el total. Es correcto y el requirente lo aceptó.

## Qué no hace hoy

- No guarda, imprime ni envía el pedido: solo muestra el cálculo en pantalla.
- No permite cambiar desde la pantalla los precios, el porcentaje de descuento ni la cantidad mínima.
- No aplica otros descuentos.
- No muestra el IVA por separado: los precios de la lista son finales.
- No controla el stock.

## Datos que maneja

| Dato | Descripción |
|---|---|
| Producto | Código, nombre y precio unitario en centavos |
| Pedido | Productos elegidos y cantidad de cada uno. No se guarda |
| Subtotal, descuento y total a cobrar | Importes calculados a partir del pedido, en centavos. No se guardan |

## Historial

| Fecha | Cambio |
|---|---|
| 2026-12-24 | Versión inicial del módulo: lista de precios |
| 2026-12-26 | Total de un pedido con descuento por cantidad (FAB-7), versión 1.0.0+60fdc69 |
