Los conjuntos de obstáculos son obstáculos individuales (como portales o muros) agrupados en un único game object padre. De esta manera se pueden diseñar escenarios pequeños que saldrán aleatoriamente dentro del juego.

Para crear un conjunto de obstáculos, solo hay que agrupar los prefabs obstáculos individuales dentro de un gameObject padre.

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet.PNG?raw=true)

El game object padre actuará como obstáculo para el generador y destructor de obstáculos, por lo tanto es necesario que tenga los componentes para entrar en los triggers. Hay que añadir los siguientes componentes:
* Rigidbody2D
* BoxColider2D

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet1.PNG?raw=true)

Además, habrá que configurar el rigidbody para que sea kinemático, ya se moverá por lógica y no por fuerzas físicas.

El box colider debería estar situado en la parte superior del conjunto, para que el trigger de destrucción lo detecte lo más tarde posible y así el conjunto de obstáculos esté ya fuera de la pantalla. Para moverlo y escalarlo habrá que usar las propiedades _offset_ y _size_ respectivamente.

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet2.PNG?raw=true)

Por último, para terminar el prefab del conjunto de obstáculos, habrá que añadir los componentes:
* ObstacleSet
* FixedLaneObject

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet3.PNG?raw=true)

En obstacle set habrá que configurar el tamaño en la propiedad _size_. Este valor se utilizar para calcular cuándo saldrá el siguiente obstáculo, por lo tanto debería ser aproximado a la longitud que tiene el obstáculo. Como referencia, un obstáculo simple como un portal tiene _size_ 5.
_Probability_ es la probabilidad de que salga ese obstáculo. Cuanta más probabilidad, más veces saldrá ese obstáculo durante las partidas.

En fixedLaneObject es importante poner Center en _Fixed position_ ya que al ser un conjunto siempre estará en el centro y los obstáculos hijos estarán situados según el diseño.

El último paso es añadir el conjunto de obstáculos al obstacle generator. Movemos el conjunto a una situación no visible en el juego y luego lo arrastramos a la lista de obstáculos que tiene el gameobject llamado ObstacleGenerator en la escena.

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet4.PNG?raw=true)

Lo primero es incrementar el tamaño de la lista, cambiando la propiedad _size_ de _Obstacles_. Esto añadirá nuevos huecos en la lista. Ahora hay que arrastrar a los nuevos huecos el gameObject padre del conjunto de obstacles (el que tiene el componente ObstacleSet).

![](https://github.com/moraxm/RanPortal/blob/master/Capturas/Wiki/ObstacleSet5.PNG?raw=true)
