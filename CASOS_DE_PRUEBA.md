| ID    | Historia | Escenario (Dado/Cuando/Entonces)                          | Datos de entrada                             | Resultado esperado                         |
| ----- | -------: | --------------------------------------------------------- | -------------------------------------------- | ------------------------------------------ |
| CA-01 |      HU1 | Dado carrito vacío; cuando agrego A x1; entonces A x1     | Producto A precio 10.0, cantidad 1           | Total items=1, Total monto=10.0, not empty |
| CA-02 |      HU2 | Dado A x1; cuando actualizo a 3; entonces A x3            | Producto A precio 10.0, nueva cantidad 3     | Total items=3, Total monto=30.0            |
| CA-03 |      HU3 | Dado A x1; cuando elimino A; entonces carrito vacío       | Producto A en carrito                        | Total items=0, Total monto=0.0             |
| CA-04 |      HU1 | Dado A x1; cuando agrego 2 más del mismo A; entonces A x3 | Producto A precio 10.0, cantidad adicional 2 | Total items=3, Total monto=30.0            |
| CA-05 |        — | Dado carrito vacío; cuando elimino X inexistente; error   | ID producto X no está en carrito             | Lanzar IllegalArgumentException            |
