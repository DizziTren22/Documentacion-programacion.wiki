# Encapsulamiento

Consiste en controlar el acceso a los datos que conforman un objeto o instancia de una clase, es decir, configurar la clase para que solamente los métodos de esa clases con sus variables puedan referir a las variables de instancia.

# Modificadores de acceso
* public -> Puede ser llamada o accedido desde cualquier clase.
* private -> puede ser llamado solamente dentro de la misma clase.
* protected -> Puede ser llamado desde clases del mismo paquete o subclase.
* default (package private) -> Puede ser llamado solamente desde clases en el mismo paquete. No existe una palabra reservada para el acceso por defecto. Simplemente debes omitir el modificador de acceso.

<img width="729" alt="Captura de Pantalla 2022-10-31 a la(s) 9 18 25 a m" src="https://user-images.githubusercontent.com/49173553/199029749-07a07a92-3590-41e7-a4e4-6b2bf19d72d5.png">

# Herencia

Nos referimos al proceso en el cual la **clase hija o subclase** incluirá automáticamente cualquier comportamiento (Método), propiedades (Atributos) públicos o protegidos de otra clase existente

<img width="472" alt="Captura de Pantalla 2022-11-02 a la(s) 4 32 54 p m" src="https://user-images.githubusercontent.com/49173553/199606685-3cbee3d1-9204-40c8-9201-b0d0bebf6b11.png">

### Ventajas herencia
* Favorece la reutilización de código.
* Facilita el mantenimiento de las aplicaciones. Podemos cambiar las clases que usamos facilmente.
* Facilita la extensión de las aplicaciones. Podemos crear nueva clases a partir de otras existentes.