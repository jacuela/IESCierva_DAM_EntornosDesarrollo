# Ejercicios de Diagrama de Clases: ENUNCIADOS

## Consideraciones
- Haz los ejercicios con draw.io o cualquier otra herramienta UML. 
- Indica cardinalidades y navegabilidad. 
- Si el enunciado no indica la navegabilidad, supón que es **bidireccional**.
- En las composiciones y agregaciones, piensa en la navegación lógica, pero lo normal es que sea dirección desde el todo a la parte.
- Añade en negrita al final de las clases los atributos que se generen por las relaciones.



## Ejercicio01 - Taller mecánico

Un taller quiere informatizar las reparacionesde los vehículos que pasan. Del taller, guardaremos el nombre y el cif del taller. El taller repara muchos vehículos, de diferentes clientes. De cada cliente guarda DNI, nombre y teléfono. Un cliente puede tener uno o varios vehículos, de los que se guarda matrícula, marca y modelo; cada vehículo pertenece a un único cliente. Cada vehículo puede haber pasado por el taller muchas veces: de cada reparación se guarda la fecha, kilometros a los que se ha hecho la reparación, una descripción, las horas empleadas y el importe, que se calcula con las horas y el precio por hora de los mecánicos. En una reparación trabajan un solo mecánicos, guardando de cada mecánico el código, nombre y su precio por hora.  

Navegabilidad:
- Desde el taller tenemos acceso a la lista de vehiculos con reparaciones.
- Podemos llegar al cliente accediendo al vehículo.
- Desde el vehículo podemos acceder a sus reparaciones y viceversa.
- En cada reparación podremos acceder al mecánico.

## Ejercicio02 - Academia
Una academia quiere gestionar sus cursos. De cada curso se guarda el código, el nombre y el precio. Cada curso lo imparte un único profesor, que puede impartir varios cursos. Los alumnos se matriculan en cursos y por cada matrícula se guarda la fecha y si está pagada. De profesores y alumnos se guarda DNI y nombre; de los profesores también la especialidad.

Navegabilidad:
- Desde un curso debemos saber el profesor el profesor del mismo. Tambien podemos ver la lista de cursos que imparte un profesor desde el mismo profesor.
- Un alumno no tiene que guardar los cursos en los que está matricula. Es la academia la que tiene la lista de matriculas.


## Ejercicio03 - Tienda online
Una tienda online registra clientes (email y nombre) con una o varias direcciones de envío (calle, cp y ciudad), que no tienen sentido sin el cliente. Los clientes realizan pedidos. 

Cada pedido tiene número, fecha, un estado (pendiente, pagado, enviado, entregado o cancelado) y un total que se calcula a partir de sus líneas. Cada línea se compone de un producto y la cantidad del mismo, el precio unitario que se saca del producto y el importe de la línea (que es calculado a partir de las unidades y el precio unitario). 

Los de los productos guardaremos el nombre, precio y stock que queda en los almacenes.

Los productos pertenecen a una categoría, y las categorías pueden tener subcategorías. De las categorias guardamos el nombre. 

Un pedido se paga una sola vez, con tarjeta (guardaremos el numero de tarjeta) o con PayPal(guardaremos la cuenta de Paypal); de todo pago se guarda el importe y la fecha.

Métodos:
- Para crear una nueva dirección, llamaremos al método registrarse()
- En el pedido, tendremos un método para procesar le pago y para imprmir el pedido
- Tendremos un método para calcular el subtotal de cada línea.
- Podemos incrementar y decrementar el stock, ademas que comprobar si hay stock disponible para las cantidades de producto indicadas.
- El pago tendrá un método genérico llamado procesar(). Es un método abstracto que se terminará de implementar según se pague con tarjeta o con PayPal.

