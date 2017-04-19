# Uso de la clase Scanner en Java

<p align="justify"> La clase Scanner de Java provee métodos para leer valores de entrada
de varios tipos y está localizada en el paquete java.util. Los valores de
entrada pueden venir de varias fuentes, incluyendo valores que se entren por
el teclado o datos almacenados en un archivo.
Para utilizar esa clase tenemos que crear primero un objeto de ella
para poder invocar sus métodos. La siguiente declaración crea un objeto de la
clase Scanner que lee valores de entrada del teclado.
Scanner teclado = new Scanner(System.in);
El propósito de pasar a System.in como argumento es conectar o
establecer una relación entre el objeto tipo Scanner, con nombre teclado en la
declaración anterior, y el objeto System.in, que representa el sistema
estándar de entrada de información en Java. Si no se indica lo contrario, el
teclado es, por omisión, el sistema estándar de entrada de información en
Java.
Luego que se tenga un objeto de la clase Scanner asociado al sistema
estándar de entrada System.in, llamamos, por ejemplo, su método nextInt
para entrar un valor del tipo int. Para entrar otros valores de otros tipos de
datos primitivos, se usan los métodos correspondientes como nextByte o
nextDouble. </p>

## Método

* nextByte()
* nextDouble()
* nextFloat()
* nextInt()
* nextLong()
* nextShort()
* next()
* nextLine()
