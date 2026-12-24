# 0001 - Los importes se guardan en centavos enteros

| Campo | Valor |
|---|---|
| Fecha | 2026-12-24 |
| Estado | Aceptada |

## Contexto

Las computadoras representan los números con decimales de forma aproximada. Sumar 0,1 y 0,2 no da exactamente 0,3. En importes de dinero, esas diferencias producen totales que no cierran por un centavo.

## Decisión

Todo importe se guarda y se calcula en centavos, como número entero. $ 2.000,00 se guarda como `200000`. Solo se convierte a pesos con decimales para mostrarlo.

## Consecuencias

- Los cálculos de dinero son exactos.
- Cuando un cálculo da fracciones de centavo (por ejemplo, un porcentaje), la regla del negocio tiene que decir cómo se redondea.
