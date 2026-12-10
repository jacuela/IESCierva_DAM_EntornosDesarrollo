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
- En el pedido, tendremos un método para procesar el pago y para imprimir el pedido. 
- Tendremos un método para calcular el subtotal de cada línea.
- Podemos incrementar y decrementar el stock, ademas que comprobar si hay stock disponible para las cantidades de producto indicadas.
- El pago tendrá un método genérico llamado procesar(). Es un método abstracto que se terminará de implementar según se pague con tarjeta o con PayPal.


## Ejercicio04 - Hospital
Queremos hacer el diagrama de clases de un hospital. El nombre es Hospital del Rosario, en Albacete. Tiene ademas del nombre y localidad, un código de hospital que es el H1111. Un hospital se organiza en plantas, y cada planta en habitaciones con un número y si esta o no ocupada la habitación. 

Como es lógico, en el hospital hay ingresadas personas (en una habitación concreta de una planta concreta) y también trabajan médicos.

El hospital guarda una lista de todas las personas que estan vinculadas con el mismo. De todas las personas se guarda DNI, nombre y fecha de nacimiento, y se quiere conocer su edad (es calculada por medio de la fecha de nacimiento). Las personas pueden ser solamente dos cosas: o médicos (número de colegiado y especialidad, que es una de una lista entre PEDIATRIA, CARDIOLOGIA, SEXOLOGIA, OFTALMOLOGIA, ...) o pacientes (número de historia y sus alergias y si está o no ingresado). Algunos médicos supervisan a otros. 

Los pacientes piden citas con un médico, con fecha, hora y motivo. 

Cuando un paciente ingresa se registra el ingreso en una habitación, con fecha de entrada. También tendremos la fecha de alta, cuando el médico se la de. Además, tendremos un método para actualizar el estado del paciente. 

Tanto las citas como los ingresos se facturan y deben poder calcular su importe, por medio de un método llamado calcularImporte(). Este método pertenece a la interfaz Facturable.


Otros métodos:
- Podemos añadir habitaciones a una planta.
- Podemos dar de alta personas en el hospital, ya sean médicos que van a trabajar o pacientes.
- A los pacientes se les puede dar cita con un médico y se les puede hacer un ingreso.
- Los ingresos podemos finalizarlos.
- Como se ha dicho, tanto ingresos como citas podremos calcular el importe.  

## Ejercicio05 - Obtener el código
En IntelliJ, crea el código de las clases para el diagrama de clases del Ejercicio1

![alt text](img_soluciones/Ejer01.png)


## Ejercicio06 - Ingenieria inversa
Dado el siguiente código, obtén el diagrama de clases.

![alt text](img_soluciones/Ejer06_codigo.png)


## Ejercicio07 - MyPapeo
MyPapeo.com es una web de comida a domicilio. Los clientes (email, nombre y teléfono) seleccionan un restaurante (nombre, dirección y cuenta bancaria) y crean un pedido. Cada restaurante ofrece una carta formada por platos (nombre, precio y descripción) y menús (nombre y precio), y cada menú agrupa varios platos de la carta. Un pedido se compone de líneas, cada una con un plato o un menú, la cantidad y el precio; el total del pedido se calcula a partir de sus líneas. Al configurar el envío se indica la dirección de entrega y el método de pago (PayPal, VISA o Mastercard). El cobro se hace a través de una pasarela de pago externa y después el pedido se envía al restaurante. Al día siguiente se pide al cliente una crítica del pedido (puntuación, texto y fecha), que es opcional.


## Ejercicio08 - Obtener el código
En IntelliJ, crea el código de las clases para el siguiente diagrama de clases:

![alt text](img_soluciones/Ejer08.png)

