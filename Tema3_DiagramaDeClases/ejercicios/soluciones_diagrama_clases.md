# Ejercicios de Diagrama de Clases: SOLUCIONES

## Ejercicio01 - Taller mecánico

Un taller quiere informatizar las reparacionesde los vehículos que pasan. Del taller, guardaremos el nombre y el cif del taller. El taller repara muchos vehículos, de diferentes clientes. De cada cliente guarda DNI, nombre y teléfono. Un cliente puede tener uno o varios vehículos, de los que se guarda matrícula, marca y modelo; cada vehículo pertenece a un único cliente. Cada vehículo puede haber pasado por el taller muchas veces: de cada reparación se guarda la fecha, kilometros a los que se ha hecho la reparación, una descripción, las horas empleadas y el importe, que se calcula con las horas y el precio por hora de los mecánicos. En una reparación trabajan un solo mecánicos, guardando de cada mecánico el código, nombre y su precio por hora.  

Navegabilidad:
- Desde el taller tenemos acceso a la lista de vehiculos con reparaciones.
- Podemos llegar al cliente accediendo al vehículo.
- Desde el vehículo podemos acceder a sus reparaciones y viceversa.
- En cada reparación podremos acceder al mecánico.

![](img_soluciones/Ejer01.png)

