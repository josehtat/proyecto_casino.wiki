# Arquitectura General de la Aplicación
## Arquitectura Lógica
La aplicación sigue una arquitectura cliente-servidor con comunicación en tiempo real:

### Cliente (Frontend):

* Desarrollado con Phaser 3 y Vite.
* Gestiona la interfaz gráfica, la lógica de usuario y la interacción con los juegos.
* Se comunica con el servidor mediante Socket.IO para eventos en tiempo real y mediante HTTP para autenticación y registro.

### Servidor (Backend):

Desarrollado en Node.js con Express.
Gestiona la lógica de negocio, la autenticación, la persistencia de datos y la lógica de los juegos.
Utiliza Socket.IO para la comunicación en tiempo real con los clientes.
Se conecta a una base de datos MySQL para almacenar usuarios y puntuaciones.

### Base de Datos:

* MySQL almacena la información de usuarios, puntuaciones y otros datos persistentes.


## Arquitectura Física
### Servidor de Aplicaciones:

* Ejecuta Node.js y el servidor Express.
* Sirve los archivos estáticos del cliente (build de Vite).
* Gestiona las conexiones WebSocket y HTTP.

### Proxy Inverso (Apache2):

* Recibe todas las peticiones externas (HTTP/HTTPS).
* Redirige las peticiones HTTP a HTTPS.
* Redirige el tráfico WebSocket y HTTP al servidor Node.js.

### Servidor de Base de Datos:

* MySQL, puede estar en la misma máquina o en una máquina separada.

### Clientes:
* Navegadores web de los usuarios.

# Diagrama de arquitectura:
![casinoX drawio](https://github.com/user-attachments/assets/d567742f-9a51-42ce-98c3-2836e44cc14f)

