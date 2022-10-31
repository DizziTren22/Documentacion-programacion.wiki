# Excepción
Eventos que alteran el flujo del programa

# Tipos de excepciones
* Checkeadas (Checked): Aquellas que derivan de la clase Exception, deben ser controladas preferiblemente por el try-catch.
* No Chekeadas (Unchecked): Las que derivan de RuntimeExcepcion, no necesitan ser controladas por el try-catch pero si se identifica la excepcion especifica se puede capturar en el catch para retornar un mensaje mas idoneo dado el caso.

<img width="771" alt="Captura de Pantalla 2022-10-31 a la(s) 8 22 50 a m" src="https://user-images.githubusercontent.com/49173553/199018081-84c9f99e-0478-4899-a599-656b8c399850.png">


# Jerarquia de excepciones

Imagen con una muestra de la jerarquía que cuenta java:

![image](https://user-images.githubusercontent.com/49173553/199020372-2277f55a-2800-4f60-8229-db69fccc67e7.png)

### Nota: Al hacer uso de del stack trace (Traza de la pila) se muestran los métodos llamados del mas reciente al mas antiguo
