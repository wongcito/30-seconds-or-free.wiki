# Game Design Document
# 30 Seconds or Free

[Trello project.](https://trello.com/b/XOYYEWK9/thirty-seconds-or-less)

## Descripción
30 Seconds or Free es un juego estresante, en el que debemos entregar una pizza a clientes en estaciones espaciales, teniendo en cuenta la dificultad de realizar esta tarea en el espacio.

## Mecánicas básicas

### Moverse
La nave se controla con el movimiento rotacional y un propulsor que permite avanzar. Estos movimientos se ejecutan con las teclas o con toques en la pantalla (zona izquierda para girar, zona derecha para impulsarse).

### Recoger y entregar pizzas
La nave debe recoger pizzas de una estación de pizzas y dejarlas en las estaciones que hacen los pedidos. Para recoger y entregarlas debe presionar un botón (barra espaciadora) o tocar las estaciones cuando esté cerca.

### 30 segundos
Desde el momento que una estación pide una pizza comienza un contador de 30 segundos que termina cuando reciba la pizza. 

### Dinero
El objetivo de cada nivel es entregar un número determinado de pizzas en cada nivel y obtener la mayor cantidad de dinero posible, entregándolas a tiempo. Si la nave entrega la pizza con tiempo de sobra, obtiene el dinero de la pizza y propina (dependiendo del tiempo sobrante). Si no la entrega a tiempo, no obtiene nada.

## Level Design

30 Seconds or Free es un juego dividido en niveles. Para pasar al siguiente nivel hay que realizar una cierta cantidad de entregas de pizza en un tiempo determinado. Al finalizar, hay una puntuación de estrellas determinada por la cantidad de dinero que el repartidor ha logrado obtener.

## Obstáculos

### Dificultad para el movimiento de la nave
Es difícil maniobrar porque esta queda girando por la fuerza con la que rota.

### Gravedad de planetas cercanos
En algunos niveles habrán planetas que jalarán la nave hacia ellos si están dentro de su órbita.

### Asteroides
La nave podrá estrellarse con asteroides que están viajando por los niveles. Si lo hace, perderá dinero y será más lenta.

### Hoyos negros
La nave podrá teletransportarse a través de hoyos negros en los niveles.