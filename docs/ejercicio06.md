\## EJERCICIO 6. REFLEXIÓN FINAL



1\. ¿Por qué Videojuego es una clase abstracta?



Videojuego es abstracta porque no queremos crear videojuegos generales, sino videojuegos digitales o físicos.



2\. ¿Por qué Descargable es una interfaz?



Porque permite indicar qué clases pueden descargar videojuegos y obliga a implementar el método descargar().



3\. ¿Qué tipo de relación existe entre Pedido y LineaPedido? ¿Y qué multiplicidades tienen?



Es una composición porque las líneas pertenecen a un pedido y no pueden existir sin él.



Un pedido tiene una o varias líneas y cada línea pertenece a un único pedido.



4\. ¿Por qué ListaFavoritos y Videojuego no tienen una composición?



Porque los videojuegos pueden existir aunque se elimine una lista de favoritos. Por eso utilizamos una asociación.



5\. ¿Qué pasaría si un pedido pudiera pertenecer a varios usuarios?



La relación tendría que permitir que un pedido estuviera relacionado con varios usuarios, en lugar de pertenecer solamente a uno.



6\. ¿Qué error o mejora se puede encontrar al revisar otro diagrama?



Una posible mejora sería comprobar que todas las clases tienen bien indicadas sus relaciones y multiplicidades, para que el diagrama sea más fácil de entender.



\### CONCLUSIÓN



Con esta actividad hemos repasado las clases, la herencia, las interfaces y las relaciones UML. También hemos aprendido a representar un proyecto mediante un diagrama.



