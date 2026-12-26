# Ventas: total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-7 |
| Módulo | Ventas |
| Requirente | Rodrigo Weichert (informador de la tarjeta) |
| Versión | 0.4 |
| Estado | Implementado |
| Fecha | 2026-12-26 |

## 1. Necesidad

Hoy los vendedores calculan el descuento por cantidad a mano, en una planilla. A veces se equivocan y dos clientes con el mismo pedido reciben precios distintos.

## 2. Resultado esperado

El vendedor carga los productos y las cantidades de un pedido y ve, en el momento, el subtotal, el descuento aplicado y el total a cobrar.

## 3. Alcance

### 3.1 Incluye

- Cargar un pedido con uno o más productos de la lista de precios y la cantidad de cada uno.
- Calcular y mostrar el subtotal, el descuento por cantidad y el total a cobrar.
- Corregir la cantidad de un producto ya cargado o quitarlo del pedido.
- Rechazar las cantidades no válidas y explicar el motivo.

### 3.2 No incluye

Queda fuera de esta funcionalidad:

- Guardar el pedido: en esta versión alcanza con ver el cálculo en pantalla (PA-04). Tampoco se imprime ni se envía.
- Cambiar los precios, el porcentaje de descuento o la cantidad mínima desde la pantalla (PA-03).
- Otros descuentos: por cliente, por producto o por forma de pago (RN-10).
- Mostrar el IVA por separado (RN-11).
- Control de stock.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Cargar los productos, corregir las cantidades, quitar productos y ver el subtotal, el descuento y el total |
| Jefe de ventas | Lo mismo que el vendedor. No cambia el porcentaje ni la cantidad mínima del descuento |

La pantalla es la misma para los dos roles, sin diferencias (PA-03).

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor elige un producto de la lista de precios e indica la cantidad.
2. El sistema valida la cantidad y agrega el producto al pedido.
3. El sistema calcula y muestra el subtotal, el descuento y el total.
4. El vendedor repite los pasos 1 a 3 con cada producto. Los importes se actualizan con cada cambio.

### 5.2 Flujos alternativos

- **Cantidad no válida:** el sistema no la acepta, explica el motivo y conserva los productos ya cargados. El subtotal, el descuento y el total dejan de mostrarse. Cuando el vendedor corrige la cantidad, vuelven a mostrarse, recalculados (RN-12).
- **El pedido llega a 10 unidades:** el descuento aparece en ese momento, sobre todo el subtotal.
- **Producto ya cargado:** si el vendedor agrega un producto que ya está en el pedido, el sistema suma las cantidades en el mismo renglón.
- **Corregir una cantidad:** el vendedor cambia la cantidad de un renglón y el sistema la valida y recalcula los importes.
- **Quitar un producto:** el sistema lo saca del pedido y recalcula los importes. Si el pedido baja de 10 unidades, el descuento deja de aplicarse.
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
| RN-07 | El descuento se redondea al centavo más cercano. Si da medio centavo exacto, se redondea hacia arriba |
| RN-08 | Cada producto ocupa un solo renglón del pedido. Si se carga de nuevo, se suman las cantidades |
| RN-09 | El vendedor puede corregir la cantidad de un producto cargado y quitarlo del pedido. El subtotal, el descuento y el total se recalculan con las unidades que quedan |
| RN-10 | El descuento por cantidad es el único que se aplica en esta versión |
| RN-11 | Los precios de la lista son finales. El IVA no se muestra por separado |
| RN-12 | Mientras hay una cantidad no válida, el subtotal, el descuento y el total no se muestran. Vuelven a mostrarse, recalculados, cuando se corrige |

RN-04 no figura en la lista de reglas de la ficha: se deduce de su resultado esperado. RN-07 a RN-12 salen de las respuestas del requirente del 2026-12-26.

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Elección de la lista de precios | Sí | Tiene que existir en la lista de precios |
| Cantidad | Número entero | Sí | Mayor que cero (RN-05) |
| Subtotal | Importe calculado | - | RN-01 |
| Descuento | Importe calculado | - | RN-02, RN-03 y RN-07 |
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
- Detalle del pedido: producto, precio unitario, cantidad e importe de cada uno, con la opción de corregir la cantidad y de quitar el producto.
- Resumen: subtotal, descuento y total a cobrar. El descuento se muestra siempre, también cuando es $ 0,00, salvo que haya una cantidad no válida: en ese caso no se muestra ninguno de los tres importes (RN-12).
- Mensaje de error junto al campo de cantidad. Texto propuesto: "La cantidad tiene que ser un número entero mayor que cero".
- Si el vendedor desiste de agregar el producto, borra la cantidad no válida y los importes vuelven a mostrarse. La respuesta a PA-07 no menciona este caso: es una propuesta.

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
| CA-08 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad 0 | El sistema no la agrega, explica que la cantidad tiene que ser un entero mayor que cero y no muestra el subtotal, el descuento ni el total. Cuando corrijo la cantidad a 1 y la agrego, vuelven a mostrarse: subtotal $ 26.500,00, descuento $ 2.650,00, total $ 23.850,00 |
| CA-09 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad -1 | Igual que CA-08, también al corregirla a 1 |
| CA-10 | Un pedido con 9 Lámparas | Intento agregar una Tira con cantidad 1,5 o sin cantidad | Igual que CA-08, también al corregirla a 1 |
| CA-11 | Un pedido vacío | Cargo 5 Lámparas LED 10 W y 5 Tiras LED 5 m (10 unidades) | Subtotal $ 52.500,00, descuento $ 5.250,00, total $ 47.250,00 |
| CA-12 | Un producto de prueba con precio $ 10,05 | Cargo 11 unidades (el 10% da $ 11,055, medio centavo exacto) | Subtotal $ 110,55, descuento $ 11,06, total $ 99,49 |
| CA-13 | Un producto de prueba con precio $ 10,01 | Cargo 11 unidades (el 10% da $ 11,011, menos de medio centavo) | Subtotal $ 110,11, descuento $ 11,01, total $ 99,10 |
| CA-14 | Un pedido con 6 Lámparas | Agrego otras 4 Lámparas | Queda un solo renglón con 10 Lámparas. Subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-15 | Un pedido con 10 Lámparas, con descuento | Corrijo la cantidad a 9 | El descuento deja de aplicarse: subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-16 | Un pedido con 9 Lámparas y 1 Tira, con descuento | Quito la Tira | Quedan 9 unidades: subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-17 | Un pedido con 1 Rollo de cable como único producto | Quito el Rollo | El pedido queda sin productos y no se aplica descuento |
| CA-18 | Un pedido con 9 Tiras, total $ 76.500,00 | Agrego 1 Lámpara y llego a 10 unidades | Subtotal $ 78.500,00, descuento $ 7.850,00, total $ 70.650,00. El total baja y es correcto |
| CA-19 | Un pedido con 9 Lámparas | Intento corregir la cantidad a 0, -1, 1,5 o vacía | El sistema no acepta la cantidad y explica el motivo. No quita el producto y no muestra el subtotal, el descuento ni el total. Cuando la corrijo a 8, vuelven a mostrarse: subtotal $ 16.000,00, descuento $ 0,00, total $ 16.000,00 |

CA-12 y CA-13 usan precios de prueba porque con la lista actual el descuento nunca da fracciones de centavo.

Qué regla verifica cada criterio:

| Regla | Criterios |
|---|---|
| RN-01 | CA-01 a CA-07, CA-11 a CA-16, CA-18 |
| RN-02 | CA-02, CA-03, CA-04, CA-06, CA-11 a CA-14, CA-18 |
| RN-03 | CA-01, CA-05, CA-07, CA-15, CA-16 |
| RN-04 | CA-01 a CA-07, CA-11 a CA-16, CA-18 |
| RN-05 | CA-07 a CA-10, CA-19 |
| RN-06 | CA-01 a CA-07, CA-11 a CA-16, CA-18 |
| RN-07 | CA-12, CA-13 |
| RN-08 | CA-14 |
| RN-09 | CA-15, CA-16, CA-17, CA-19 |
| RN-10 | CA-02, CA-11 (el único descuento es el 10%) |
| RN-11 | CA-01, CA-11 (el total sale de los precios de la lista, sin sumar IVA) |
| RN-12 | CA-08, CA-09, CA-10, CA-19 |

## 11. Impacto

- **Vendedores:** dejan de usar la planilla para calcular el descuento.
- **Módulo Ventas:** suma una sección a la página. La lista de precios no cambia.
- **Cerebro:** cuando llegue a producción, se actualiza el documento del módulo y se agregan al glosario "pedido", "subtotal" y "descuento por cantidad".
- **Efecto comercial a tener en cuenta:** como el descuento alcanza a todo el pedido, 10 Lámparas cuestan lo mismo que 9 ($ 18.000,00, CA-01 y CA-02). Agregar una unidad también puede bajar el total (CA-18). El requirente lo aceptó el 2026-12-26.

## 12. Requisitos no funcionales

- Los importes se actualizan, se ocultan y vuelven a mostrarse en el momento, sin recargar la página.
- El mismo pedido da siempre el mismo resultado, sin importar el orden de carga.

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| PA-01 | Si el 10% de descuento da una fracción de centavo, ¿cómo se redondea? Con los precios actuales no ocurre, pero sí puede pasar con otros precios: 11 unidades de $ 10,05 dan un descuento de $ 11,055. La decisión 0001 pide que la regla lo defina | Requirente | Respondida el 2026-12-26: se redondea al centavo más cercano; si da medio centavo exacto, hacia arriba (RN-07) |
| PA-02 | Si el vendedor carga dos veces el mismo producto, ¿se suman las cantidades en un solo renglón o quedan dos renglones? El total es el mismo en los dos casos | Requirente | Respondida el 2026-12-26: se suman en un solo renglón (RN-08) |
| PA-03 | ¿Qué necesita hacer el jefe de ventas en esta pantalla: solo consultar, o también cambiar el porcentaje y la cantidad mínima del descuento? | Requirente | Respondida el 2026-12-26: usa la misma pantalla, sin diferencias; no cambia el porcentaje ni la cantidad mínima |
| PA-04 | ¿El pedido se tiene que guardar, o alcanza con ver el cálculo en pantalla? El análisis asume que alcanza con verlo | Requirente | Respondida el 2026-12-26: alcanza con verlo en pantalla; el pedido no se guarda en esta versión |
| PA-05 | ¿Los precios de la lista incluyen IVA? Define si el total calculado es el importe final que paga el cliente | Requirente | Respondida el 2026-12-26: son precios finales; no se muestra el IVA por separado (RN-11) |
| PA-06 | ¿El vendedor puede corregir la cantidad o quitar un producto ya cargado? La ficha no lo menciona | Requirente | Respondida el 2026-12-26: sí, puede corregir la cantidad y quitar un producto (RN-09) |
| PA-07 | Mientras hay una cantidad no válida, ¿qué importes se muestran: los últimos válidos, o ninguno hasta corregirla? La ficha pide que el sistema no deje seguir, pero no lo define | Requirente | Respondida el 2026-12-26: los importes no se muestran hasta que se corrija (RN-12) |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-26 | Versión inicial |
| 0.2 | 2026-12-26 | Incorpora las respuestas a PA-01 a PA-06: agrega RN-07 a RN-11 y CA-11 a CA-19. Abre PA-07 |
| 0.3 | 2026-12-26 | Incorpora la respuesta a PA-07: agrega RN-12 y actualiza CA-08, CA-09, CA-10 y CA-19 |
| 0.4 | 2026-12-26 | Aprobado en la Firma 2, con la integración del pull request 6 del cerebro. Implementado en la versión 1.0.0+60fdc69 del módulo Ventas. Sin cambios en las reglas ni en los criterios |
