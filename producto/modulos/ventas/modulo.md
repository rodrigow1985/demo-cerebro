# Módulo Ventas

Documento vivo: describe lo que el módulo hace hoy en producción. Se actualiza cada vez que una funcionalidad llega a producción.

## Qué puede hacer hoy

| Funcionalidad | Desde la versión | Análisis |
|---|---|---|
| Consultar la lista de precios: código, nombre y precio unitario de cada producto | 1.0.0 | Funcionalidad inicial, sin análisis |
| Calcular el total de un pedido: el vendedor carga la cantidad de cada producto y ve, en el momento, el subtotal, el descuento por cantidad y el total a cobrar | 1.0.0+d3efe1e | [FAB-9](funcionalidades/FAB-9-total-del-pedido.md) |

### Cómo funciona el total del pedido

- Si el pedido suma 10 unidades o más, contando todos los productos juntos, se descuenta el 10% del subtotal. Con menos de 10 unidades no hay descuento.
- Al llegar a las 10 unidades, el total puede bajar aunque se agregue un producto. Es correcto.
- Las cantidades son números enteros mayores que cero. Si una no es válida, el sistema explica por qué y no muestra los importes hasta que se corrija.
- El descuento se redondea al centavo más cercano. El medio centavo exacto va hacia arriba.
- Los precios son finales: no se suma IVA ni se muestra por separado.
- El vendedor y el jefe de ventas usan la misma pantalla.

### Qué no hace todavía

- No guarda el pedido: solo calcula y muestra el total.
- No aplica otros descuentos.

### Comportamiento actual, a confirmar por el requirente

El análisis no define estos dos casos. Se describe lo que el sistema hace hoy, no una regla aprobada.

| Caso | Qué hace hoy | Pregunta en el análisis |
|---|---|---|
| Pedido vacío | Muestra el subtotal, el descuento y el total en $ 0,00 | P-05 |
| Producto sin cantidad cargada | No forma parte del pedido y no muestra error | P-06 |

## Datos que maneja

| Dato | Descripción |
|---|---|
| Producto | Código, nombre y precio unitario en centavos |
| Cantidad | Unidades de cada producto del pedido. No se guarda |
| Subtotal, descuento y total | Importes en centavos que el sistema calcula. No se guardan |

## Historial

| Fecha | Cambio |
|---|---|
| 2026-12-24 | Versión inicial del módulo: lista de precios |
| 2026-12-26 | Suma el total del pedido con descuento por cantidad (FAB-9), versión 1.0.0+d3efe1e |
