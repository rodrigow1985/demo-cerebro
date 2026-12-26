# Módulo Ventas

Documento vivo: describe lo que el módulo hace hoy en producción. Se actualiza cada vez que una funcionalidad llega a producción.

## Qué puede hacer hoy

| Funcionalidad | Desde la versión | Análisis |
|---|---|---|
| Consultar la lista de precios: código, nombre y precio unitario de cada producto | 1.0.0 | Funcionalidad inicial, sin análisis |
| Calcular el total de un pedido con descuento por cantidad: el vendedor carga las cantidades y ve en el momento el subtotal, el descuento y el total a cobrar | 1.0.0+ff1a97c | [FAB-5](funcionalidades/FAB-5-descuento-por-cantidad.md) |

### Cómo se calcula el total de un pedido

- Si el pedido suma 10 unidades o más, contando todos los productos juntos, se descuenta el 10% del subtotal. Con menos de 10 unidades no hay descuento.
- El descuento se redondea al centavo más cercano, y el medio centavo exacto, hacia arriba.
- Los precios son finales: no se suma ni se muestra el IVA por separado.
- Las cantidades son números enteros mayores que cero. Si una no es válida, la pantalla explica el motivo y no muestra los importes hasta que se corrija.
- Un producto sin cantidad cargada no forma parte del pedido.

El pedido no se guarda, no se imprime ni se envía: la pantalla solo calcula los importes. El vendedor y el jefe de ventas usan la misma pantalla.

## Datos que maneja

| Dato | Descripción |
|---|---|
| Producto | Código, nombre y precio unitario en centavos |
| Pedido | Productos elegidos y la cantidad de cada uno. No se guarda |
| Importes del pedido | Subtotal, descuento y total, calculados en centavos. No se guardan |

## Historial

| Fecha | Cambio |
|---|---|
| 2026-12-24 | Versión inicial del módulo: lista de precios |
| 2026-12-26 | Suma el cálculo del total de un pedido con descuento por cantidad (FAB-5), versión 1.0.0+ff1a97c |
