Para nuestro proyecto hemos utilizado la metodología Waterfall porque desde un principio teníamos claro las principales metas del proyecto, pero es un proyecto que de tener más tiempo de desarrollo se beneficiaría muchísimo de Scrum ya que es expandible hasta el infinito: Hay un sinfín de funcionalidades extra posibles para añadir y sobretodo minijuegos. Este proyecto supone la plantilla ideal para hacer juegos 2D multijugador, si bien hemos optado por minijuegos de casino y cartas bien se podría hacer un futbolín, un among us, un shooter estilo 2D como CS2D, un Dead by Daylight 2D... La imaginación de los desarrolladores es el límite!

Este era nuestro esquema inicial:
Fase 1: Documentación y selección del framework apropiado. 
Explicación: pese a que creemos que todos los frameworks que hemos mencionado 
previamente nos pueden servir debemos investigar mejor cuál se adecua más a nuestras 
necesidades. 10h 
Fase 2: Diseño de las interfaces. 10h. 
Fase 3: Desarrollo del sistema de autentificación de usuarios. 7h. 
Fase 4: Desarrollo del sistema de lobby multijugador: generación de distintas salas de forma 
dinámica. 40h. 
Fase 5: Desarrollo del sistema íntegro del lobby: los jugadores pueden verse moviéndose en 
tiempo real y pueden chatear.40h. 
Fase 6: Desarrollo del menú de usuario: gestión de cuenta e historial de partidas. 20h 
Fase 7: Desarrollo de un juego en el lobby: Al interactuar con una mesa los jugadores pueden 
jugar al juego determinado. El primero será el BlackJack. 20h. 
Fase 8: Desarrollo de otro juego en el lobby. Desarrollaremos una mesa para póquer. 20h. 
Fase 9: Desarrollo de tienda de cosméticos y personalización del avatar: Esto sería ideal si nos 
da tiempo. 

Este esquema tuvo que evolucionar con el desarrollo ya que nos surgieron dificultades e imprevistos: tener una primera plantilla de servidor NodeJS/Express que sirviese correctamente Phaser3 con un bundler como Vite y Socket.io nos llevó mucho más de lo esperado (todo el primer mes lo dedicamos a esto), pecamos de novatos y habían muchas cosas que no sabíamos de antemano: ni siquiera sabíamos que necesitábamos un bundler. Como resultado decidimos dejar para el final la Fase 6 sobre el menú de gestión de usuario con historial, ya que nos pareció que infravaloramos las horas a dedicarle y a la vez nos resultaba una opción menos atractiva si teníamos que elegir entre esto o mayor funcionalidad jugable. También es cierto que realmente infravaloramos todo el proyecto y le hemos dedicado muchísimas más horas de lo estimado, nos habría encantado tener este menú simplemente por poner un elemento común en este tipo de proyectos más y hacer una plantilla más amplia. 