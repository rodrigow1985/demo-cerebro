# Ventas: total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-9 |
| Módulo | Ventas |
| Requirente | Rodrigo Weichert (informador de la tarjeta) |
| Versión | 0.1 |
| Estado | En aprobación |
| Fecha | 2026-12-26 |

## 1. Necesidad

Hoy los vendedores calculan el descuento por cantidad a mano, en una planilla. A veces se equivocan y dos clientes con el mismo pedido reciben precios distintos.

## 2. Resultado esperado

El vendedor carga los productos y las cantidades de un pedido y ve, en el momento, el subtotal, el descuento aplicado y el total a cobrar.

## 3. Alcance

### 3.1 Incluye

- Cargar la cantidad de cada producto de la lista de precios.
- Calcular y mostrar el subtotal, el descuento por cantidad y el total.
- Validar las cantidades y explicar el error.

### 3.2 No incluye

- Cambiar los precios de la lista.
- Otros descuentos distintos del descuento por cantidad.

Guardar el pedido no figura en la ficha: ver P-02.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Armar el pedido y ver el subtotal, el descuento y el total |
| Jefe de ventas | Controlar los precios. La ficha no detalla qué necesita ver o hacer: ver P-03 |

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor ve la lista de precios.
2. Carga la cantidad de cada producto del pedido.
3. El sistema valida las cantidades.
4. El sistema muestra, en el momento, el subtotal, el descuento y el total.
5. Si el vendedor cambia una cantidad, el sistema vuelve a calcular.

### 5.2 Flujos alternativos

- **Cantidad no válida**: el sistema no deja seguir y explica por qué. Cuando el vendedor corrige la cantidad, vuelve al paso 3.

## 6. Reglas del negocio

| Id | Regla |
|---|---|
| RN-01 | El subtotal es la suma de precio unitario por cantidad de cada producto del pedido |
| RN-02 | Si el pedido suma 10 unidades o más, contando todos los productos juntos, se aplica un descuento del 10% sobre el subtotal |
| RN-03 | Si el pedido suma menos de 10 unidades, el descuento es cero |
| RN-04 | El total a cobrar es el subtotal menos el descuento |
| RN-05 | Las cantidades son números enteros mayores que cero. Con una cantidad no válida, el sistema no deja seguir y explica por qué |
| RN-06 | Los importes se muestran en pesos, con dos decimales |

El redondeo del descuento no está definido: ver P-01.

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Producto de la lista de precios | Sí | Existe en la lista |
| Precio unitario | Importe en centavos enteros | Sí | Sale de la lista de precios |
| Cantidad | Número entero | Sí, para cada producto del pedido | Mayor que cero (RN-05) |
| Subtotal, descuento y total | Importes en centavos enteros | Calculados | No se cargan a mano |

## 8. Pantallas

Pantalla de pedido, con la lista de precios, un campo de cantidad por producto, el mensaje de error junto a la cantidad no válida y un resumen con subtotal, descuento y total.

## 9. Integraciones

No tiene.

## 10. Criterios de aceptación

Los ejemplos usan los precios ficticios de la ficha: Lámpara LED 10 W $ 2.000,00; Tira LED 5 m $ 8.500,00; Rollo de cable 2,5 mm, 100 m $ 45.000,00.

| Id | Dado | Cuando | Entonces |
|---|---|---|---|
| CA-01 | Un pedido de 9 lámparas (caso límite) | Se calcula el total | Subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-02 | Un pedido de exactamente 10 lámparas (caso límite) | Se calcula el total | Subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-03 | Un pedido de 11 tiras LED | Se calcula el total | Subtotal $ 93.500,00, descuento $ 9.350,00, total $ 84.150,00 |
| CA-04 | Un pedido de 4 lámparas, 3 tiras LED y 3 rollos de cable (10 unidades en total) | Se calcula el total | Subtotal $ 168.500,00, descuento $ 16.850,00, total $ 151.650,00 |
| CA-05 | Un pedido de 4 lámparas, 3 tiras LED y 2 rollos de cable (9 unidades en total) | Se calcula el total | Subtotal $ 123.500,00, descuento $ 0,00, total $ 123.500,00 |
| CA-06 | Un pedido de 9 lámparas ya calculado | El vendedor cambia la cantidad a 10 | El resumen se actualiza en el momento: descuento $ 2.000,00, total $ 18.000,00 |
| CA-07 | Un pedido con lámparas | El vendedor carga la cantidad 0 | El sistema no deja seguir y explica que la cantidad debe ser un entero mayor que cero |
| CA-08 | Un pedido con lámparas | El vendedor carga la cantidad -1 | El sistema no deja seguir y explica que la cantidad debe ser un entero mayor que cero |
| CA-09 | Un pedido con lámparas | El vendedor carga la cantidad 1,5 | El sistema no deja seguir y explica que la cantidad debe ser un entero mayor que cero |

## 11. Impacto

- La lista de precios actual se sigue consultando igual.
- El módulo suma el cálculo del pedido. Los precios no cambian.

## 12. Requisitos no funcionales

- El resultado se ve en el momento, sin recargar la página.
- Los importes se calculan en centavos enteros ([decisión 0001](../../../../decisiones/0001-importes-en-centavos.md)).

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| P-01 | Si el 10% de descuento da una fracción de centavo, ¿cómo se redondea? Con los precios de ejemplo no ocurre, pero puede ocurrir con otros precios | Requirente | Abierta |
| P-02 | ¿El pedido se guarda o esta funcionalidad solo calcula y muestra el total? | Requirente | Abierta |
| P-03 | ¿El jefe de ventas necesita ver o hacer algo distinto del vendedor para controlar los precios? | Requirente | Abierta |
| P-04 | ¿Los precios de la lista incluyen IVA? Si no lo incluyen, ¿el total a cobrar tiene que sumarlo? | Requirente | Abierta |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-26 | Versión inicial |
