\## EJERCICIO 4. PLATAFORMA DE VIDEOJUEGOS



\### 1. Identificar las clases



Las clases que necesitamos son:



\- Videojuego: clase abstracta que contiene los datos comunes.

\- VideojuegoDigital: representa los juegos digitales.

\- VideojuegoFisico: representa los juegos físicos.

\- Usuario: representa a los usuarios de la plataforma.

\- Pedido: almacena los pedidos realizados.

\- LineaPedido: representa cada videojuego incluido en un pedido.

\- ListaFavoritos: guarda los videojuegos favoritos de un usuario.

\- Descargable: interfaz para los videojuegos que se pueden descargar.



\### 2. Atributos y métodos



CLASE ABSTRACTA: Videojuego



\- codigo: String

\- titulo: String

\- precio: double

\- edadMinima: int



\+ calcularPrecioFinal(): double





CLASE: VideojuegoDigital



\- tamanoGB: double



\+ calcularPrecioFinal(): double

\+ descargar(): void





CLASE: VideojuegoFisico



\- unidadesDisponibles: int

\- costeEnvio: double



\+ calcularPrecioFinal(): double





INTERFAZ: Descargable



\+ descargar(): void





CLASE: Usuario



\- nombre: String

\- email: String

\- password: String



\+ registrarse(): void

\+ iniciarSesion(): boolean





CLASE: Pedido



\- id: int

\- fecha: Date

\- estado: String





CLASE: LineaPedido



\- cantidad: int

\- precioUnitario: double



\+ calcularSubtotal(): double





CLASE: ListaFavoritos



\- nombre: String



\+ agregarVideojuego(): void

\+ eliminarVideojuego(): void



\### \*\*3. Relaciones UML



1\. VideojuegoDigital hereda de Videojuego.



2\. VideojuegoFisico hereda de Videojuego.



3\. VideojuegoDigital implementa la interfaz Descargable.



4\. Un usuario puede tener varios pedidos o ninguno. Cada pedido pertenece a un usuario.



5\. Un pedido tiene una o varias líneas de pedido. Estas no pueden existir sin el pedido.



6\. Cada línea de pedido corresponde a un videojuego. Un videojuego puede aparecer en varias líneas.



7\. Un usuario puede tener varias listas de favoritos o ninguna. Cada lista pertenece a un usuario.



8\. Una lista de favoritos puede tener varios videojuegos y un videojuego puede estar en varias listas.



\### 4. Justificación de las decisiones



1\. Videojuego es una clase abstracta porque no queremos crear videojuegos genéricos. Solo queremos crear videojuegos digitales o físicos.



2\. Descargable es una interfaz porque define la operación descargar(), que debe realizar la clase VideojuegoDigital.



3\. VideojuegoDigital y VideojuegoFisico heredan de Videojuego porque comparten atributos como el código, título, precio y edad mínima.



4\. Utilizamos composición entre Usuario y Pedido porque cada pedido pertenece a un único usuario.



5\. Utilizamos composición entre Pedido y LineaPedido porque las líneas pertenecen a un pedido y no pueden existir sin él.



6\. Utilizamos una asociación entre ListaFavoritos y Videojuego porque una lista puede contener varios videojuegos y un videojuego puede estar en varias listas. Si se elimina una lista, los videojuegos siguen existiendo.



\## Diagrama UML



!\[Diagrama UML](../img/ejercicio04.png)



