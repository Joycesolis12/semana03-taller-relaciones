//1. ¿Tuviste que poner Cliente, Producto y Pedido en el mismo paquete? ¿Por qué sí o por qué no?
Por que va en el mismo paquete porque estan relacionados entre si, y no tiene sentido separarlos en paquetes diferentes. 
//2. ¿Qué problema aparecería si intentaras separar Producto en un paquete aparte cuando Pedido lo tiene anidado?
Saldria un error al momento de importar, porque Pedido necesita importar Producto para usarlo.
//3. Comparando con el Día A (donde usamos IDs): ¿qué ventaja tiene el modelo con IDs para organizar el código en paquetes?
Con el ID solo nos muestra el ID, en cambio con el paquete podemos ver toda la información