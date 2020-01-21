# Apuntes de php 

`getTrace()` Devuelve una matriz que contiene la info de una función debur_backtrace().

`getTraceasString()` Devuelve como getTrace pero en una cadena de formato.

`toSting` permite aplicar formato de cadena al objeto junto a print o echo.

`getMessage` Devuelve mensaje de error de la clase excepción.

**Interfaces**: vincular clases en más de un lugar. Son funciones vacias(se definen en clases de implementación) Todas las clases de implementación de una interfaz deben proporcionar una implementación de todos los métodos definidos en la interfaz para garantizar que los usuarios del código sepan qué métodos esperar. 

**Iteradores** biblioteca de interfaces y clases. 
La clase iterador es una interfaz incorporada que le permite realizar un buclepor todo lo que permita ejecutar bucles con una instrucción `foreach():
tiene sus **propios métodos**:

`Iterator: :current()` Devuelve el elemento actual,
`Iterator: :key()`Devuelve la clave del elemento actual,
`Iterator: :next()`Devuelve el puntero hasta el siguiente elemento.
`Iterator: :valid()`Comprueba si existe un elemento tras invocar next() o rewind().
