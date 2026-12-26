# Ventas: total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-9 |
| Módulo | Ventas |
| Requirente | Rodrigo Weichert (informador de la tarjeta) |
| Versión | 0.3 |
| Estado | Implementado |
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
- Guardar el pedido. En esta versión solo se calcula y se muestra el total.
- Mostrar el IVA por separado.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Armar el pedido y ver el subtotal, el descuento y el total |
| Jefe de ventas | Controlar los precios. Usa la misma pantalla que el vendedor, sin diferencias |

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor ve la lista de precios.
2. Carga la cantidad de cada producto del pedido.
3. El sistema valida las cantidades.
4. El sistema muestra, en el momento, el subtotal, el descuento y el total.
5. Si el vendedor cambia una cantidad, el sistema vuelve a calcular.

### 5.2 Flujos alternativos

- **Cantidad no válida**: el sistema no deja seguir, explica por qué y no muestra los importes. Cuando el vendedor corrige la cantidad, vuelve al paso 3.

## 6. Reglas del negocio

| Id | Regla |
|---|---|
| RN-01 | El subtotal es la suma de precio unitario por cantidad de cada producto del pedido |
| RN-02 | Si el pedido suma 10 unidades o más, contando todos los productos juntos, se aplica un descuento del 10% sobre el subtotal |
| RN-03 | Si el pedido suma menos de 10 unidades, el descuento es cero |
| RN-04 | El total a cobrar es el subtotal menos el descuento |
| RN-05 | Las cantidades son números enteros mayores que cero. Con una cantidad no válida, el sistema no deja seguir, explica por qué y no muestra los importes hasta que se corrija |
| RN-06 | Los importes se muestran en pesos, con dos decimales |
| RN-07 | El descuento se redondea al centavo más cercano. Si da medio centavo exacto, se redondea hacia arriba |
| RN-08 | Los precios de la lista son finales. El total no suma IVA ni lo muestra por separado |

El requirente acepta que agregar una unidad pueda bajar el total del pedido, al alcanzar las 10 unidades (ver CA-13).

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Producto de la lista de precios | Sí | Existe en la lista |
| Precio unitario | Importe en centavos enteros | Sí | Sale de la lista de precios |
| Cantidad | Número entero | Sí, para cada producto del pedido | Mayor que cero (RN-05) |
| Subtotal, descuento y total | Importes en centavos enteros | Calculados | No se cargan a mano |

## 8. Pantallas

Pantalla de pedido, con la lista de precios, un campo de cantidad por producto, el mensaje de error junto a la cantidad no válida y un resumen con subtotal, descuento y total. Mientras haya una cantidad no válida, el resumen no muestra importes. La usan por igual el vendedor y el jefe de ventas.

## 9. Integraciones

No tiene.

## 10. Criterios de aceptación

Los ejemplos usan los precios ficticios de la ficha: Lámpara LED 10 W $ 2.000,00; Tira LED 5 m $ 8.500,00; Rollo de cable 2,5 mm, 100 m $ 45.000,00. CA-11 y CA-12 usan precios inventados para probar el redondeo, porque con los de la ficha no hay fracciones de centavo.

| Id | Dado | Cuando | Entonces |
|---|---|---|---|
| CA-01 | Un pedido de 9 lámparas (caso límite) | Se calcula el total | Subtotal $ 18.000,00, descuento $ 0,00, total $ 18.000,00 |
| CA-02 | Un pedido de exactamente 10 lámparas (caso límite) | Se calcula el total | Subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-03 | Un pedido de 11 tiras LED | Se calcula el total | Subtotal $ 93.500,00, descuento $ 9.350,00, total $ 84.150,00 |
| CA-04 | Un pedido de 4 lámparas, 3 tiras LED y 3 rollos de cable (10 unidades en total) | Se calcula el total | Subtotal $ 168.500,00, descuento $ 16.850,00, total $ 151.650,00 |
| CA-05 | Un pedido de 4 lámparas, 3 tiras LED y 2 rollos de cable (9 unidades en total) | Se calcula el total | Subtotal $ 123.500,00, descuento $ 0,00, total $ 123.500,00 |
| CA-06 | Un pedido de 9 lámparas ya calculado | El vendedor cambia la cantidad a 10 | El resumen se actualiza en el momento: descuento $ 2.000,00, total $ 18.000,00 |
| CA-07 | Un pedido con lámparas | El vendedor carga la cantidad 0 | El sistema no deja seguir, explica que la cantidad debe ser un entero mayor que cero y no muestra los importes |
| CA-08 | Un pedido con lámparas | El vendedor carga la cantidad -1 | El sistema no deja seguir, explica que la cantidad debe ser un entero mayor que cero y no muestra los importes |
| CA-09 | Un pedido con lámparas | El vendedor carga la cantidad 1,5 | El sistema no deja seguir, explica que la cantidad debe ser un entero mayor que cero y no muestra los importes |
| CA-10 | Un pedido de 5 lámparas y 5 tiras LED (10 unidades en total) | Se calcula el total | Subtotal $ 52.500,00, descuento $ 5.250,00, total $ 47.250,00 |
| CA-11 | Un pedido de 11 unidades de un producto de $ 10,01 (el 10% da $ 11,011) | Se calcula el total | Subtotal $ 110,11, descuento $ 11,01, total $ 99,10 |
| CA-12 | Un pedido de 11 unidades de un producto de $ 10,05 (el 10% da $ 11,055, medio centavo exacto) | Se calcula el total | Subtotal $ 110,55, descuento $ 11,06, total $ 99,49 |
| CA-13 | Un pedido de 9 rollos de cable, con total $ 405.000,00 | El vendedor agrega 1 lámpara y llega a 10 unidades | Subtotal $ 407.000,00, descuento $ 40.700,00, total $ 366.300,00. El total baja y es correcto |
| CA-14 | Un pedido con la cantidad de lámparas en 0 y los importes sin mostrar | El vendedor corrige la cantidad a 10 | El error desaparece y se muestran subtotal $ 20.000,00, descuento $ 2.000,00, total $ 18.000,00 |
| CA-15 | Un pedido de 1 lámpara | Se calcula el total | Total $ 2.000,00, el precio de la lista, sin IVA sumado ni mostrado por separado |

## 11. Impacto

- La lista de precios actual se sigue consultando igual.
- El módulo suma el cálculo del pedido. Los precios no cambian.

## 12. Requisitos no funcionales

- El resultado se ve en el momento, sin recargar la página.
- Los importes se calculan en centavos enteros ([decisión 0001](../../../../decisiones/0001-importes-en-centavos.md)).

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| P-01 | Si el 10% de descuento da una fracción de centavo, ¿cómo se redondea? Con los precios de ejemplo no ocurre, pero puede ocurrir con otros precios | Requirente | Respondida (2026-12-26): se redondea al centavo más cercano. Si da medio centavo exacto, hacia arriba. Ver RN-07 |
| P-02 | ¿El pedido se guarda o esta funcionalidad solo calcula y muestra el total? | Requirente | Respondida (2026-12-26): en esta versión no se guarda. Solo calcula y muestra el total |
| P-03 | ¿El jefe de ventas necesita ver o hacer algo distinto del vendedor para controlar los precios? | Requirente | Respondida (2026-12-26): usa la misma pantalla, sin diferencias |
| P-04 | ¿Los precios de la lista incluyen IVA? Si no lo incluyen, ¿el total a cobrar tiene que sumarlo? | Requirente | Respondida (2026-12-26): son precios finales. No se muestra el IVA por separado. Ver RN-08 |
| P-05 | ¿Qué se muestra cuando el pedido está vacío? Comportamiento actual en producción: subtotal, descuento y total en $ 0,00. No es una regla aprobada | Requirente | Abierta: a confirmar |
| P-06 | ¿Qué pasa con un producto sin cantidad cargada? Comportamiento actual en producción: no forma parte del pedido y no muestra error. No es una regla aprobada | Requirente | Abierta: a confirmar |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-26 | Versión inicial |
| 0.2 | 2026-12-26 | Incorpora las respuestas del requirente a P-01, P-02, P-03 y P-04. Cambia RN-05 y CA-07 a CA-09. Agrega RN-07, RN-08 y CA-10 a CA-15 |
| 0.2 | 2026-12-26 | Aprobado. Firma 2: Rodrigo Weichert, al integrar el [pull request 9](https://github.com/rodrigow1985/demo-cerebro/pull/9) |
| 0.3 | 2026-12-26 | Implementado en la versión 1.0.0+d3efe1e de Ventas (tarea FAB-10, [pull request 17](https://github.com/rodrigow1985/demo-ventas/pull/17)). Las reglas y los criterios no cambian. Agrega P-05 y P-06, dos casos que el análisis no definía |
