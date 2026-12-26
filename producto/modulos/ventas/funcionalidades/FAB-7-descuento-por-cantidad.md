# Ventas: total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-7 |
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

- Cargar un pedido con uno o más productos de la lista de precios y la cantidad de cada uno.
- Calcular y mostrar el subtotal, el descuento por cantidad y el total a cobrar.
- Rechazar las cantidades no válidas y explicar el motivo.

### 3.2 No incluye

La ficha no pide lo siguiente, por lo que queda fuera de esta funcionalidad:

- Guardar, imprimir o enviar el pedido (ver PA-04).
- Cambiar los precios, el porcentaje de descuento o la cantidad mínima desde la pantalla (ver PA-03).
- Otros descuentos: por cliente, por producto o por forma de pago.
- Control de stock.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Cargar los productos y las cantidades, y ver el subtotal, el descuento y el total |
| Jefe de ventas | Controla los precios. La ficha no dice qué necesita hacer en esta pantalla (ver PA-03) |

El módulo hoy no distingue usuarios: la pantalla es la misma para los dos roles.

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor elige un producto de la lista de precios e indica la cantidad.
2. El sistema valida la cantidad y agrega el producto al pedido.
3. El sistema calcula y muestra el subtotal, el descuento y el total.
4. El vendedor repite los pasos 1 a 3 con cada producto. Los importes se actualizan con cada cambio.

### 5.2 Flujos alternativos

- **Cantidad no válida:** el sistema no agrega el producto, explica el motivo y conserva el resto del pedido como estaba.
- **El pedido llega a 10 unidades:** el descuento aparece en ese momento, sobre todo el subtotal.
- **Pedido sin productos:** no hay nada para calcular y no se aplica descuento.

## 6. Reglas del negocio

| Id | Regla |
|---|---|
| RN-01 | El subtotal es la suma de precio unitario por cantidad de cada producto del pedido |
| RN-02 | Si el pedido suma 10 unidades o más, se aplica un 10% de descuento sobre el subtotal. Se cuentan las unidades de todos los productos juntos |
| RN-03 | Si el pedido suma menos de 10 unidades, el descuento es $ 0,00 |
| RN-04 | El total a cobrar es el subtotal menos el descuento |
| RN-05 | La cantidad de cada producto es un número entero mayor que cero. Si no lo es, el sistema no deja seguir y explica el motivo |
| RN-06 | Los importes se muestran en pesos, con dos decimales |

RN-04 no figura en la lista de reglas de la ficha: se deduce de su resultado esperado.

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Elección de la lista de precios | Sí | Tiene que existir en la lista de precios |
| Cantidad | Número entero | Sí | Mayor que cero (RN-05) |
| Subtotal | Importe calculado | - | RN-01 |
| Descuento | Importe calculado | - | RN-02 y RN-03 |
| Total a cobrar | Importe calculado | - | RN-04 |

Los importes se guardan y calculan en centavos enteros ([decisión 0001](../../../../decisiones/0001-importes-en-centavos.md)).

Precios usados en los ejemplos (ficticios):

| Producto | Precio unitario |
|---|---|
| Lámpara LED 10 W | $ 2.000,00 |
| Tira LED 5 m | $ 8.500,00 |
| Rollo de cable 2,5 mm, 100 m | $ 45.000,00 |

## 8. Pantallas

Se suma una sección "Pedido" a la página actual, junto a la lista de precios:

- Selector de producto, campo de cantidad y botón para agregar.
- Detalle del pedido: producto, precio unitario, cantidad e importe de cada uno.
- Resumen: subtotal, descuento y total a cobrar. El descuento se muestra siempre, también cuando es $ 0,00.
- Mensaje de error junto al campo de cantidad. Texto propuesto: "La cantidad tiene que ser un número entero mayor que cero".

La disposición y los textos son una propuesta: se validan en la Firma 2.

## 9. Integraciones

No tiene. Usa la lista de precios que ya está en el módulo.

## 10. Criterios de aceptación

| Id | Dado | Cuando | Entonces |
|---|---|---|---|
| CA-01 | Un pedido vacío | Cargo 9 Lámparas LED 10 W (9 unidades, una menos que el límite) | Subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-02 | Un pedido vacío | Cargo 10 Lámparas LED 10 W (10 unidades, el límite exacto) | Subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-03 | Un pedido vacío | Cargo 11 Tiras LED 5 m (11 unidades, una más que el límite) | Subtotal $ 93.500,00, descuento $ 9.350,00, total $ 84.150,00 |
| CA-04 | Un pedido vacío | Cargo 6 Lámparas, 3 Tiras y 1 Rollo de cable (10 unidades entre productos distintos) | Subtotal $ 82.500,00, descuento $ 8.250,00, total $ 74.250,00 |
| CA-05 | Un pedido vacío | Cargo 5 Lámparas, 3 Tiras y 1 Rollo de cable (9 unidades entre productos distintos) | Subtotal $ 80.500,00, descuento $ 0,00, total $ 80.500,00 |
| CA-06 | Un pedido con 9 Lámparas, sin descuento | Agrego 1 Tira LED 5 m y llego a 10 unidades | Los importes se actualizan en el momento: subtotal $ 26.500,00, descuento $ 2.650,00, total $ 23.850,00 |
| CA-07 | Un pedido vacío | Cargo 1 Rollo de cable (la cantidad mínima válida) | Subtotal $ 45.000,00, descuento $ 0,00, total $ 45.000,00 |
| CA-08 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad 0 | El sistema no la agrega y explica que la cantidad tiene que ser un entero mayor que cero. El total sigue en $ 18.000,00 |
| CA-09 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad -1 | Igual que CA-08 |
| CA-10 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad 1,5 o sin cantidad | Igual que CA-08 |

Qué regla verifica cada criterio:

| Regla | Criterios |
|---|---|
| RN-01 | CA-01 a CA-07 |
| RN-02 | CA-02, CA-03, CA-04, CA-06 |
| RN-03 | CA-01, CA-05, CA-07 |
| RN-04 | CA-01 a CA-07 |
| RN-05 | CA-07 a CA-10 |
| RN-06 | CA-01 a CA-07 |

## 11. Impacto

- **Vendedores:** dejan de usar la planilla para calcular el descuento.
- **Módulo Ventas:** suma una sección a la página. La lista de precios no cambia.
- **Cerebro:** cuando llegue a producción, se actualiza el documento del módulo y se agregan al glosario "pedido", "subtotal" y "descuento por cantidad".
- **Efecto comercial a tener en cuenta:** como el descuento alcanza a todo el pedido, 10 Lámparas cuestan lo mismo que 9 ($ 18.000,00, CA-01 y CA-02). Es el resultado de la regla pedida, no un error de cálculo.

## 12. Requisitos no funcionales

- Los importes se actualizan en el momento, sin recargar la página.
- El mismo pedido da siempre el mismo resultado, sin importar el orden de carga.

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| PA-01 | Si el 10% de descuento da una fracción de centavo, ¿cómo se redondea? Con los precios actuales no ocurre, pero sí puede pasar con otros precios: 11 unidades de $ 10,05 dan un descuento de $ 11,055. La decisión 0001 pide que la regla lo defina | Requirente | Abierta |
| PA-02 | Si el vendedor carga dos veces el mismo producto, ¿se suman las cantidades en un solo renglón o quedan dos renglones? El total es el mismo en los dos casos | Requirente | Abierta |
| PA-03 | ¿Qué necesita hacer el jefe de ventas en esta pantalla: solo consultar, o también cambiar el porcentaje y la cantidad mínima del descuento? | Requirente | Abierta |
| PA-04 | ¿El pedido se tiene que guardar, o alcanza con ver el cálculo en pantalla? El análisis asume que alcanza con verlo | Requirente | Abierta |
| PA-05 | ¿Los precios de la lista incluyen IVA? Define si el total calculado es el importe final que paga el cliente | Requirente | Abierta |
| PA-06 | ¿El vendedor puede corregir la cantidad o quitar un producto ya cargado? La ficha no lo menciona | Requirente | Abierta |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-26 | Versión inicial |
