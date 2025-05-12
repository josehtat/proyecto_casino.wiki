```
proyecto_casino/
│
├── public/                   # Carpeta de ficheros estáticos construidos del frontend
│   ├── assets/               # Recursos gráficos (sprites) y módulos construidos de Vite
│   ├── index.html            # Página principal (login) construida
│   └── game.html             # Página del juego construida 
├── src/                      # Código fuente del cliente
│   ├── index.html            # Página principal (login)
│   ├── game.html             # Página del juego
│   ├── main.js               # Configuración inicial de Phaser 3
│   ├── js/                   # Scripts de lógica de cliente
│   │   ├── index.js
│   │   └── loginRegister.js
│   ├── scenes/               # Escenas de Phaser (cada juego y pantallas)
│   │   ├── Title.js          # Pantalla de título
│   │   ├── Rooms.js          # Gestión de salas de juego
│   │   ├── MainGame.js       # Lobby principal del juego
│   │   ├── Chat.js           # Escena que gestiona el chat
│   │   ├── Blackjack.js
│   │   ├── Poker.js
│   │   ├── Slot.js
│   │   └── UI.js             # Escena que gestiona la interfaz
│   ├── Play.js               # Instancia de Phaser3 y gestiona las sesiones en cliente.
│   └── Preloader.js          # Pre-carga de recursos en Phaser
│
├── server/                   # Código fuente del servidor (backend)
│   ├── server.js             # Entrada principal del servidor Node.js/Express
│   ├── database.js           # Configuración y conexión a la base de datos MySQL
│   └── socket.js             # Lógica de eventos y salas de Socket.IO
│
├── vite.config.js            # Configuración de Vite para el cliente
├── package.json              # Dependencias y scripts del proyecto
├── .env                      # Variables de entorno (no se sube al repo)
├── .envexample               # Ejemplo de variables de entorno
└── README.md                 # Documentación del proyecto
```