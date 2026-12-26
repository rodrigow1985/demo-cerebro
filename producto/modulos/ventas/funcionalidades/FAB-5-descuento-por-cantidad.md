# Ventas: calcular el total de un pedido con descuento por cantidad

| Campo | Valor |
|---|---|
| Clave de Jira | FAB-5 |
| Módulo | Ventas |
| Requirente | Rodrigo Weichert (informante de la tarjeta) |
| Versión | 1.0 |
| Estado | Implementado |
| Fecha | 2026-12-26 |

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

Queda fuera de esta funcionalidad, porque la ficha no lo pide o porque el requirente lo descartó para esta versión:

- Guardar, imprimir o enviar el pedido.
- Registrar los datos del cliente.
- Modificar la lista de precios o el porcentaje de descuento desde la pantalla.
- Otros descuentos: en esta versión, el único es el descuento por cantidad.
- Mostrar el IVA por separado: los precios de la lista son finales (RN-08).
- Recargos.
- Controlar el stock disponible.

## 4. Usuarios y permisos

| Rol | Qué puede hacer |
|---|---|
| Vendedor | Cargar productos y cantidades, y ver el subtotal, el descuento y el total |
| Jefe de ventas | Lo mismo que el vendedor, en la misma pantalla y sin diferencias. La usa para controlar los precios |

## 5. Flujo

### 5.1 Flujo principal

1. El vendedor elige los productos de la lista de precios y carga la cantidad de cada uno.
2. El sistema valida las cantidades (RN-05).
3. El sistema calcula el subtotal (RN-01) y suma las unidades de todo el pedido.
4. El sistema aplica el descuento que corresponde (RN-02 o RN-03), redondeado al centavo (RN-07), y calcula el total (RN-04).
5. El vendedor ve el subtotal, el descuento y el total. Si cambia una cantidad, los tres importes se actualizan en el momento.

### 5.2 Flujos alternativos

- **Cantidad no válida:** si una cantidad es cero, negativa o no es un número entero, el sistema no deja seguir, muestra el motivo y no muestra el subtotal, el descuento ni el total. Cuando el vendedor la corrige, los importes vuelven a mostrarse y continúa el flujo principal desde el paso 2.

### 5.3 Comportamiento implementado que el análisis no definía

El análisis no definía estos dos casos. El código los resolvió como supuestos a confirmar, declarados en el [pull request 11 de demo-ventas](https://github.com/rodrigow1985/demo-ventas/pull/11), que el dueño del producto integró. Se registran como lo que el sistema hace hoy: no son respuestas del requirente.

- **Campo vacío:** un producto sin cantidad cargada no forma parte del pedido. Si no hay ninguna cantidad cargada, no se muestran los importes.
- **Formato de la cantidad:** se escribe solo con dígitos, hasta 6. Un texto como "1.000" o "abc" se rechaza con el motivo "La cantidad tiene que ser un número entero".

## 6. Reglas del negocio

| Id | Regla |
|---|---|
| RN-01 | El subtotal es la suma de precio unitario por cantidad de cada producto del pedido |
| RN-02 | Si el pedido suma 10 unidades o más, contando todos los productos juntos, se aplica un 10% de descuento sobre el subtotal |
| RN-03 | Si el pedido suma menos de 10 unidades, no hay descuento |
| RN-04 | El total a cobrar es el subtotal menos el descuento |
| RN-05 | Las cantidades son números enteros mayores que cero. Si una cantidad no cumple, el sistema no deja seguir, explica el motivo y no muestra los importes hasta que se corrija |
| RN-06 | Los importes se muestran en pesos, con dos decimales |
| RN-07 | El descuento se redondea al centavo más cercano. El medio centavo exacto se redondea hacia arriba |
| RN-08 | Los precios de la lista son finales. No se suma ni se muestra el IVA por separado |

RN-04 no está escrita como regla en la ficha: se deduce del resultado esperado ("el subtotal, el descuento aplicado y el total a cobrar"). RN-07, RN-08 y la última parte de RN-05 salen de las respuestas del requirente en la tarjeta (2026-12-25 y 2026-12-26).

## 7. Datos

| Dato | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Producto | Producto de la lista de precios | Sí | Tiene que existir en la lista de precios |
| Cantidad | Número entero | Sí, para cada producto del pedido | Mayor que cero (RN-05) |
| Precio unitario | Importe en centavos | Sí | Sale de la lista de precios, el vendedor no lo carga. Es el precio final (RN-08) |
| Subtotal | Importe en centavos | Calculado | RN-01 |
| Descuento | Importe en centavos | Calculado | RN-02, RN-03 y RN-07 |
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
- El subtotal, el descuento y el total a cobrar. Si hay una cantidad no válida, no se muestran hasta que se corrija.

El vendedor y el jefe de ventas usan la misma pantalla.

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
| CA-08 | Un pedido de Lámpara LED 10 W | Cargo la cantidad 0 | El sistema no me deja seguir y explica que la cantidad tiene que ser mayor que cero. No se muestran el subtotal, el descuento ni el total hasta que la corrija |
| CA-09 | Un pedido de Lámpara LED 10 W | Cargo la cantidad -1 | El sistema no me deja seguir y explica que la cantidad tiene que ser mayor que cero. No se muestran el subtotal, el descuento ni el total hasta que la corrija |
| CA-10 | Un pedido de Lámpara LED 10 W | Cargo la cantidad 2,5 | El sistema no me deja seguir y explica que la cantidad tiene que ser un número entero. No se muestran el subtotal, el descuento ni el total hasta que la corrija |
| CA-11 | Un pedido con varios productos | Cargo 5 lámparas y 5 tiras (10 unidades en total) | Subtotal $ 52.500,00, descuento $ 5.250,00, total $ 47.250,00 |
| CA-12 | Un producto con un precio supuesto de $ 2.000,06, solo para probar el redondeo | Cargo 11 unidades (el 10% da $ 2.200,066) | Subtotal $ 22.000,66, descuento $ 2.200,07, total $ 19.800,59 |
| CA-13 | Un producto con un precio supuesto de $ 2.000,05, solo para probar el redondeo del medio centavo exacto | Cargo 11 unidades (el 10% da $ 2.200,055) | Subtotal $ 22.000,55, descuento $ 2.200,06, total $ 19.800,49 |

Reglas cubiertas: RN-01, RN-04 y RN-08 en CA-01 a CA-07 y CA-11 a CA-13; RN-02 en CA-02, CA-03, CA-04 y CA-11 a CA-13; RN-03 en CA-01, CA-05, CA-06 y CA-07; RN-05 en CA-08, CA-09 y CA-10; RN-06 en todos los importes; RN-07 en CA-12 y CA-13.

## 11. Impacto

- **Módulo Ventas:** suma la primera funcionalidad de cálculo. La consulta de la lista de precios no cambia.
- **Forma de trabajar:** el cálculo del sistema reemplaza la planilla de los vendedores.
- **Efecto de la regla en los precios:** cerca del límite, un pedido más grande puede costar igual o menos que uno más chico. El requirente lo acepta en esta versión (P-01).
- **Documentación:** [modulo.md](../modulo.md) describe la funcionalidad desde su llegada a producción. El [glosario](../../../glosario.md) suma los términos pedido, subtotal, descuento por cantidad y total.

## 12. Requisitos no funcionales

- Los importes se calculan en centavos enteros (decisión [0001](../../../../decisiones/0001-importes-en-centavos.md)).
- El resultado se ve en el momento, sin recargar la página.

## 13. Preguntas abiertas

| Id | Pregunta | Quién responde | Estado |
|---|---|---|---|
| P-01 | Con la regla actual, agregar una unidad puede bajar el total: 9 rollos de cable cuestan $ 405.000,00, y esos 9 rollos más 1 lámpara cuestan $ 366.300,00. ¿Es el comportamiento buscado? **Respuesta:** sí, se acepta en esta versión. | Requirente | Respondida 2026-12-25 |
| P-02 | ¿Cómo se redondea el descuento si el 10% da una fracción de centavo? Con los precios de ejemplo no ocurre, pero la decisión 0001 pide que la regla lo defina. **Respuesta:** se redondea al centavo más cercano (RN-07). | Requirente y líder técnico | Respondida 2026-12-25 |
| P-03 | ¿Los precios de la lista incluyen IVA? ¿El total a cobrar tiene que mostrarlo por separado? **Respuesta:** los precios son finales. No se muestra el IVA por separado (RN-08). | Requirente | Respondida 2026-12-25 |
| P-04 | ¿El jefe de ventas necesita ver o hacer algo distinto del vendedor en esta pantalla? **Respuesta:** usa la misma pantalla, sin diferencias. | Requirente | Respondida 2026-12-25 |
| P-05 | Cuando hay una cantidad no válida, ¿qué se muestra en el subtotal, el descuento y el total: nada, o el último cálculo válido? **Respuesta:** no se muestran los importes hasta que se corrija (RN-05). | Requirente | Respondida 2026-12-25 |
| P-06 | La ficha menciona una lista de precios adjunta, pero la tarjeta no tiene archivos adjuntos. ¿Alcanza con la tabla de la descripción o falta un archivo? **Respuesta:** alcanza con la tabla de la descripción. | Requirente | Respondida 2026-12-25 |
| P-07 | Si el 10% da medio centavo exacto, ¿el descuento se redondea para arriba o para abajo? "Al centavo más cercano" no lo define. Por ejemplo, 11 unidades a $ 2.000,05 suman $ 22.000,55 y el 10% es $ 2.200,055: ¿el descuento es $ 2.200,06 o $ 2.200,05? Con los precios de ejemplo no ocurre. **Respuesta:** se redondea hacia arriba. En el ejemplo, el descuento es $ 2.200,06 (RN-07). | Requirente y líder técnico | Respondida 2026-12-26 |

## 14. Historial de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-25 | Versión inicial |
| 0.2 | 2026-12-25 | Incorpora las respuestas del requirente a P-01 a P-06: suma RN-07 y RN-08, completa RN-05, ajusta CA-08 a CA-10, agrega CA-11 y CA-12, y abre P-07 |
| 0.3 | 2026-12-26 | Incorpora la respuesta del requirente a P-07: completa RN-07 y agrega CA-13. No quedan preguntas abiertas |
| 1.0 | 2026-12-26 | Implementado: en producción desde la versión 1.0.0+ff1a97c (tarea FAB-6). Agrega la sección 5.3, con el comportamiento que salió del pull request 11 de demo-ventas. Las reglas y los criterios no cambian |
