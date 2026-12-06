\## Ejercicio 2. Detectives UML



1\. ContenidoMultimedia debería ser una clase abstracta.



El enunciado dice que no se pueden crear contenidos multimedia genéricos. Por eso, no debería poder crearse directamente un objeto de esta clase.



2\. Los atributos deberían ser privados.



Los atributos `titulo` y `duracion` aparecen como públicos (`+`). Deberían ser privados (`-`) para cumplir la encapsulación.



3\. El método reproducir() debería ser abstracto.



Cada tipo de contenido se reproduce de una manera diferente. Por eso, la clase `ContenidoMultimedia` debería declarar este método como abstracto y las clases hijas implementarlo.



4\. Hay atributos repetidos.



Las clases `Cancion` y `Podcast` vuelven a tener los atributos `titulo` y `duracion`, aunque ya existen en `ContenidoMultimedia`. No hace falta repetirlos porque los heredan.



5\. Los métodos reproducir() también están mal planteados.



Deberían aparecer implementados en `Cancion` y `Podcast`, utilizando `@Override` en Java para indicar que sobrescriben el método heredado.



6\. La interfaz Descargable está bien planteada.



Tanto `Cancion` como `Podcast` implementan esta interfaz porque los dos permiten descargar contenido. La relación debe mantenerse como realización de interfaz.



\## Diagrama UML corregido



!\[Diagrama UML corregido](../img/ejercicio02.png)



\## Justificación



Hemos cambiado el diseño porque la clase `ContenidoMultimedia` debe ser abstracta, sus atributos deben estar protegidos mediante encapsulación y cada tipo de contenido debe tener su propia implementación de `reproducir()`. Además, utilizamos la interfaz `Descargable` para que las canciones y los podcasts puedan descargarse.



