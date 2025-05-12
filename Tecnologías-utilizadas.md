# Tecnologías utilizadas
## Front end
* HTML: Nuestro formulario de login y el juego principal son dos páginas HTML distintas. Esto tiene dos motivos de peso: 
  1. Separar los componentes del cliente en partes más separadas. Si bien podríamos haber implementado el login dentro del motor de juego (con sus dificultades ya que hay que hacer trucos porque Phaser3 no integra input de textos) nos parece más adecuado tener un login universal que pueda ser ampliado a la infinitud de librerías de login existentes.
  2. No ejecutar código del juego hasta tener una sesión. Esto nos permite controlar desde el juego si se ha hecho login y redirigir al usuario al login si es necesario. 
* CSS: Formato visual del login y adaptación del juego al 100% del navegador.
* JavaScript: JS es el único lenguaje de programación utilizado en todo el proyecto, utilizado en el control del formulario del login y su llamada a la api del servidor, el juego en Phaser3 y el servidor en NodeJS-Express.
* Phaser3: Este es nuestro motor de juego. Phaser3 es una opción muy cómoda, sobre todo si has utilizado antes otros motores como Unity. Phaser controla un tag html canvas y te permite controlar un sinfín de opciones de gráficos y físicas. Como en cualquier motor de juego hay que usarlo con cuidado, ya que es muy sencillo hacer bucles que se ejecuten 60 veces por segundo.
* Vite: hay dos formas de programar en Phaser3, todo en un único fichero y de forma secuencial o la más moderna, con clases y ficheros importados. Para programar un videojuego se suele hacer de la moderna, y a más grande el proyecto más cómodo se vuelve. Vite te permite empaquetar tus ficheros estáticos de forma súper sencilla. Phaser también necesita ser servido con un web server, y para el desarrollo Vite es de los más cómodos ya que incluye recarga de módulos en caliente. Si bien muchas plantillas oficiales ya integran Vite nosotros lo hemos instalado de 0 por la naturaleza de nuestro juego, ya que nuestro servidor es un NodeJS-Express y contiene múltiples HTML que servir. 
* Socket.io client: Socket.io es nuestro pilar para el netcode del juego, y el cliente de Socket.io es servido automáticamente al instalarlo en NodeJS. 
* Tiled: Este programa es muy utilizado para usar y editar tilesets y darless el formato de un mapa para un juego, y permite crear diversas capas tanto de baldosas como de objetos con las que interactuar desde Phaser3.

## Back end
* NodeJS: a pesar de que la mayoría del curso hemos programado los servidores en PHP para nuestro proyecto NodeJS nos facilita muchas herramientas y además nos ha servido para aprender un tipo de desarrollo fullstack, ya que únicamente hemos utilizado JavaScript. 
  * Express: este es el módulo más utilizado en un servidor de NodeJS, agiliza el proceso de levantar el servidor acortando líneas de código.
  * Vite-express: este middleware nos permite hacer que Express levante el servidor de desarrollo de Vite, agilizando muchísimo las tareas de prueba en medio del desarrollo.
  * Express-session: Nos permite mantener sesiones en un servidor de Node-Express de la misma forma que con sesiones PHP.
  * mysql2 y sequelize: Nos habilita la conexión con una BBDD MySQL.
  * Nodemon: agiliza el desarrollo del servidor, recargando al momento el proyecto tras cada cambio guardado.
  * dotenv: nos permite guardar las variables de entorno en un fichero .env
  * Socket.io: El pilar de nuestra aplicación. Socket.io en el lado del servidor crea una ruta virtual en /socket.io/socket.io.js para servir el fichero necesario al cliente y gestiona todo el netcode con subscripciones a eventos mediante websockets. También relega a otros tipos de comunicaciones en caso de fallo como polling y nos permite gestionar las reconexiones y desconexiones.
