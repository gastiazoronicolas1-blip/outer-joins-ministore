1. ¿Por qué LEFT JOIN y no INNER JOIN?
2. Porque necesitamos conservar todos los productos, incluso aquellos que nunca fueron vendidos. Un INNER JOIN solamente mostraría productos que tienen al menos una venta y ocultaría, por ejemplo, los productos 108 y 109.
3. 2. ¿Por qué RIGHT JOIN?

Porque queremos conservar todas las ventas. En nuestra consulta productos está a la izquierda y ventas a la derecha. El RIGHT JOIN garantiza que la venta con producto_id = 999 no desaparezca aunque no exista ese producto en el catálogo.
3. ¿Qué significa NULL?

En la Consulta 1, venta_id = NULL significa que ese producto existe en el catálogo pero no tiene ninguna venta asociada. Por ejemplo, el producto 108.

En la Consulta 2, p.producto_id = NULL significa que existe una venta pero no existe el producto correspondiente en el catálogo. Es el caso de la venta 10, cuyo producto_id es 999.

4. ¿Cuándo usar FULL OUTER JOIN?

Lo usaría en una auditoría o comparación de dos fuentes de datos cuando necesito detectar tanto los registros que existen en una fuente pero no en la otra como los que existen en ambas. Por ejemplo, comparar un catálogo de productos con un sistema de ventas para detectar productos sin movimientos y ventas con productos inexistentes.
