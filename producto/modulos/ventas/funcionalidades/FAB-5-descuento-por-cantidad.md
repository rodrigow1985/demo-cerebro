# Ventas: calcular el total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-5 |
| Módulo | Ventas |
| Requirente | Rodrigo Weichert (informante de la tarjeta) |
| Versión | 0.1 |
| Estado | En aprobación |
| Fecha | 2026-12-25 |

## 1. Necesidad

Hoy los vendedores calculan el descuento por cantidad a mano, en una planilla. A veces se equivocan y dos clientes con el mismo pedido reciben precios distintos.

## 2. Resultado esperado

El vendedor carga los productos y las cantidades de un pedido y ve, en el momento, el subtotal, el descuento aplicado y el total a cobrar.

## 3. Alcance

### 3.1 Incluye

- Cargar la cantidad de uno o más productos de la lista de precios.
- Calcular y mostrar el subtotal, el descuento por cantidad y el total a cobrar.
- Rechazar cantidades no válidas y explicar el motivo.

### 3.2 No incluye

La ficha no pide lo siguiente, por eso queda fuera de esta funcionalidad:

- Guardar, imprimir o enviar el pedido.
- Registrar los datos del cliente.
- Modificar la lista de precios o el porcentaje de descuento desde la pantalla.
- Otros descuentos, impuestos o recargos (ver P-03).
- Controlar el stock disponible.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Cargar productos y cantidades, y ver el subtotal, el descuento y el total |
| Jefe de ventas | Controla los precios. La ficha no dice si necesita algo distinto del vendedor (ver P-04) |

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor elige los productos de la lista de precios y carga la cantidad de cada uno.
2. El sistema valida las cantidades (RN-05).
3. El sistema calcula el subtotal (RN-01) y suma las unidades de todo el pedido.
4. El sistema aplica el descuento que corresponde (RN-02 o RN-03) y calcula el total (RN-04).
5. El vendedor ve el subtotal, el descuento y el total. Si cambia una cantidad, los tres importes se actualizan en el momento.

### 5.2 Flujos alternativos

- **Cantidad no válida:** si una cantidad es cero, negativa o no es un número entero, el sistema no deja seguir y muestra el motivo. Cuando el vendedor la corrige, continúa el flujo principal desde el paso 2.

## 6. Reglas del negocio

| Id | Regla |
|---|---|
| RN-01 | El subtotal es la suma de precio unitario por cantidad de cada producto del pedido |
| RN-02 | Si el pedido suma 10 unidades o más, contando todos los productos juntos, se aplica un 10% de descuento sobre el subtotal |
| RN-03 | Si el pedido suma menos de 10 unidades, no hay descuento |
| RN-04 | El total a cobrar es el subtotal menos el descuento |
| RN-05 | Las cantidades son números enteros mayores que cero. Si una cantidad no cumple, el sistema no deja seguir y explica el motivo |
| RN-06 | Los importes se muestran en pesos, con dos decimales |

RN-04 no está escrita como regla en la ficha: se deduce del resultado esperado ("el subtotal, el descuento aplicado y el total a cobrar").

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Producto de la lista de precios | Sí | Tiene que existir en la lista de precios |
| Cantidad | Número entero | Sí, para cada producto del pedido | Mayor que cero (RN-05) |
| Precio unitario | Importe en centavos | Sí | Sale de la lista de precios, el vendedor no lo carga |
| Subtotal | Importe en centavos | Calculado | RN-01 |
| Descuento | Importe en centavos | Calculado | RN-02 y RN-03 |
| Total | Importe en centavos | Calculado | RN-04 |

Precios de ejemplo de la ficha, ficticios, que coinciden con la lista de precios actual del módulo:

| Producto | Precio unitario |
|---|---|
| Lámpara LED 10 W | $ 2.000,00 |
| Tira LED 5 m | $ 8.500,00 |
| Rollo de cable 2,5 mm, 100 m | $ 45.000,00 |

## 8. Pantallas

El módulo ya muestra la lista de precios. Se suma la carga del pedido, con:

- Los productos con su precio unitario y un lugar para cargar la cantidad de cada uno.
- El mensaje de error, visible junto a la cantidad que hay que corregir.
- El subtotal, el descuento y el total a cobrar.

## 9. Integraciones

No tiene. Usa la lista de precios del propio módulo.

## 10. Criterios de aceptación

| Id | Dado | Cuando | Entonces |
|---|---|---|---|
| CA-01 | Un pedido de Lámpara LED 10 W a $ 2.000,00 | Cargo 9 unidades (última cantidad sin descuento) | Subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-02 | Un pedido de Lámpara LED 10 W a $ 2.000,00 | Cargo exactamente 10 unidades (primera cantidad con descuento) | Subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-03 | Un pedido de Tira LED 5 m a $ 8.500,00 | Cargo 11 unidades | Subtotal $ 93.500,00, descuento $ 9.350,00, total $ 84.150,00 |
| CA-04 | Un pedido con varios productos | Cargo 4 lámparas, 5 tiras y 1 rollo de cable (10 unidades en total) | Subtotal $ 95.500,00, descuento $ 9.550,00, total $ 85.950,00 |
| CA-05 | Un pedido con varios productos | Cargo 4 lámparas, 4 tiras y 1 rollo de cable (9 unidades en total) | Subtotal $ 87.000,00, descuento $ 0,00, total $ 87.000,00 |
| CA-06 | Un pedido de Rollo de cable a $ 45.000,00 | Cargo 1 unidad (cantidad mínima) | Subtotal $ 45.000,00, descuento $ 0,00, total $ 45.000,00 |
| CA-07 | Un pedido de 10 lámparas, con descuento de $ 2.000,00 | Cambio la cantidad a 9 | Los importes se actualizan en el momento: subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-08 | Un pedido de Lámpara LED 10 W | Cargo la cantidad 0 | El sistema no me deja seguir y explica que la cantidad tiene que ser mayor que cero |
| CA-09 | Un pedido de Lámpara LED 10 W | Cargo la cantidad -1 | El sistema no me deja seguir y explica que la cantidad tiene que ser mayor que cero |
| CA-10 | Un pedido de Lámpara LED 10 W | Cargo la cantidad 2,5 | El sistema no me deja seguir y explica que la cantidad tiene que ser un número entero |

Reglas cubiertas: RN-01 y RN-04 en CA-01 a CA-07; RN-02 en CA-02, CA-03 y CA-04; RN-03 en CA-01, CA-05, CA-06 y CA-07; RN-05 en CA-08, CA-09 y CA-10; RN-06 en todos los importes.

## 11. Impacto

- **Módulo Ventas:** suma la primera funcionalidad de cálculo. La consulta de la lista de precios no cambia.
- **Forma de trabajar:** el cálculo del sistema reemplaza la planilla de los vendedores.
- **Efecto de la regla en los precios:** cerca del límite, un pedido más grande puede costar igual o menos que uno más chico (ver P-01).
- **Documentación:** `modulo.md` se actualiza cuando la funcionalidad llega a producción. Al glosario le faltan los términos pedido, subtotal, descuento por cantidad y total.

## 12. Requisitos no funcionales

- Los importes se calculan en centavos enteros (decisión [0001](../../../../decisiones/0001-importes-en-centavos.md)).
- El resultado se ve en el momento, sin recargar la página.

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| P-01 | Con la regla actual, agregar una unidad puede bajar el total: 9 rollos de cable cuestan $ 405.000,00, y esos 9 rollos más 1 lámpara cuestan $ 366.300,00. ¿Es el comportamiento buscado? | Requirente | Abierta |
| P-02 | ¿Cómo se redondea el descuento si el 10% da una fracción de centavo? Con los precios de ejemplo no ocurre, pero la decisión 0001 pide que la regla lo defina | Requirente y líder técnico | Abierta |
| P-03 | ¿Los precios de la lista incluyen IVA? ¿El total a cobrar tiene que mostrarlo por separado? | Requirente | Abierta |
| P-04 | ¿El jefe de ventas necesita ver o hacer algo distinto del vendedor en esta pantalla? | Requirente | Abierta |
| P-05 | Cuando hay una cantidad no válida, ¿qué se muestra en el subtotal, el descuento y el total: nada, o el último cálculo válido? | Requirente | Abierta |
| P-06 | La ficha menciona una lista de precios adjunta, pero la tarjeta no tiene archivos adjuntos. ¿Alcanza con la tabla de la descripción o falta un archivo? | Requirente | Abierta |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-25 | Versión inicial |
