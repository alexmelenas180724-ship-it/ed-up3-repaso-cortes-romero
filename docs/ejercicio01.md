\# EJERCICIO 1. Validación de conocimientos



1\. ¿Qué diferencia existe entre una clase y un objeto? Pon un ejemplo.



Una clase es una plantilla que sirve para crear objetos. Un objeto es un elemento creado a partir de esa clase.



Por ejemplo, `Coche` sería una clase y un coche rojo sería un objeto.



2\. ¿Puede una clase abstracta contener únicamente métodos concretos?



Sí. Una clase abstracta puede tener solamente métodos concretos, aunque no tenga ningún método abstracto.



3\. ¿Qué diferencia existe entre una clase abstracta y una interfaz?



Una clase abstracta puede tener atributos, constructores y métodos. Una interfaz sirve para indicar qué métodos deben implementar las clases que la utilizan.



4\. ¿Qué representan los símbolos de visibilidad +, -, # y \\\~?



\- `+` Público: se puede acceder desde cualquier clase.

\- `-` Privado: solamente se puede acceder desde la propia clase.

\- `#` Protegido: se puede acceder desde la propia clase y sus subclases.

\- `\~` Paquete: se puede acceder desde las clases del mismo paquete.



5\. ¿Puede una subclase acceder directamente a un atributo privado de su superclase?



No. Los atributos privados solamente se pueden utilizar directamente desde su propia clase. Para acceder a ellos se pueden utilizar métodos públicos o protegidos, como los getters y setters.



6\. ¿Qué diferencia existe entre agregación y composición?



La agregación es una relación en la que dos objetos pueden existir por separado. En la composición, un objeto depende del otro y no puede existir sin él.



7\. ¿Qué diferencia existe entre dependencia y realización de una interfaz?



La dependencia ocurre cuando una clase utiliza otra de forma puntual. La realización ocurre cuando una clase implementa una interfaz y sus métodos.



8\. ¿Qué significan las multiplicidades 0..1, 0.. y 1..\\\*?\*



\- `0..1`: ninguno o uno.

\- `0..\*`: ninguno o muchos.

\- `1..\*`: uno o muchos.



9\. ¿Permite Java la herencia múltiple de clases? ¿Qué alternativas ofrece?



No, Java no permite heredar de varias clases. Como alternativa, permite implementar varias interfaces.



10\. ¿Todos los sustantivos de un enunciado deben convertirse en clases? Pon un ejemplo.



No. Algunos sustantivos pueden ser atributos de una clase. Por ejemplo, en un coche, el color sería un atributo y no una clase.



11\. Escribe la firma UML de un método público que recibe una cantidad de dinero y devuelve el saldo actualizado.



\+ actualizarSaldo(cantidad: double): double



12\. Un programador propone que Coche herede de Motor para reutilizar sus métodos. ¿Es correcto? ¿Qué alternativa propondrías?



No es correcto porque un coche no es un motor, sino que tiene un motor. Lo adecuado sería utilizar una relación de composición o asociación entre ambas clases.

