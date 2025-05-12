# Objetivos
* Diseño de desarrollo modular y orientado a una fácil expansión
* Uso de tecnologías y métodos de desarrollo modernos
* Login y persistencia de datos
* Creación automática de salas de juego públicas y privadas, con una lista de salas públicas que se actualiza en tiempo real para que los jugadores puedan escoger dónde jugar.
* Sistema para compartir la sala del jugador con sus amigos: la forma más cómoda para los usuarios es compartir un enlace.
* Hub principal del juego: habitación donde los jugadores pueden ver al resto de jugadores de la sala moverse en tiempo real.
* Chat de sala: chat básico que permite a los jugadores comunicarse entre ellos. Debe acentuarse cuando está activo y tener un scroll que permita ver los últimos 100 mensajes.
* Interfaz del juego separada: modular la interfaz nos permitirá comunicarle información desde cualquier escena.
* Minijuego 1: Escena de un juego con facetas multijugador. Hemos escogido el Blackjack siguiendo la temática de nuestro proyecto. Debe poder jugarse con de 1 a 4 jugadores en la mesa.
* Minijuego 2: Escena de un juego completamente multijugador. Hemos escogido el Texas Hold'em poker. No queremos realizar un sistema de apuestas complejo, esta no es una aplicación de apuestas sino un juego con chat, las fichas se reinician en cada partida como decisión de diseño.
* Minijuego 3: Escena de un juego para un jugador. Hemos escogido unas tragaperras. No hay apuesta alguna, solo un mensaje de victoria.
* Minijuego 4: Roulette. Este minijuego no llegó a implementarse debido a la falta de tiempo y a la complejidad añadida conforme a las físicas sincronizadas de la bola entre los clientes y el servidor, pero precisamente por esto suponía una buena fuente de aprendizaje.
* Sistema de puntuación: puntuación persistente de los jugadores al jugar a minijuegos. Esto es algo que es útil en este tipo de proyectos y más adelante esta puntuación puede ser utilizada para comprar items permanentes en el juego, como trajes o mascotas. Debido a la falta de tiempo y a la complejidad de aplicar este sistema en la temática de nuestro juego (ya que absolutamente no queremos apuestas) este sistema está a medio implementar.
* Tienda de cosméticos: lugar que permite desbloquear cosméticos para los jugadores, completando la experiencia social. Este objetivo no llegó a desarrollarse, pero los avatares de los jugadores están implementados con este objetivo en mente.
