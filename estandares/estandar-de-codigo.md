# Estándar de código

## Reglas

| Id | Regla |
|---|---|
| EC-01 | TypeScript en modo estricto. Sin `any` |
| EC-02 | La lógica del negocio va en funciones puras, separada de la pantalla. La pantalla solo dibuja y conecta eventos |
| EC-03 | Los importes se manejan en centavos enteros (ver [decisión 0001](../decisiones/0001-importes-en-centavos.md)). Para mostrarlos se usa la función de formato del módulo |
| EC-04 | Toda regla del negocio tiene al menos una prueba automatizada, y cada criterio de aceptación tiene una prueba con su identificador en el nombre |
| EC-05 | Los datos que ingresa el usuario se validan antes de usarse y nunca se insertan en la página sin escapar |
| EC-06 | Nombres en español, descriptivos, del vocabulario del glosario |
| EC-07 | Sin claves, contraseñas ni tokens en el código |
| EC-08 | Cobertura mínima de pruebas: 80% |
