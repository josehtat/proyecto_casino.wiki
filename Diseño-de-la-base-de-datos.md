Nuestra base de datos es muy sencilla, consta de una tabla `users` con los campos:
* username
* password
* nickname
* score

La intención de tener los campos `username` y `nickname` separados es permitir de cara al futuro otros sistemas de login, ya que muchos servicios tienen un usuario con el que iniciar sesión y por otra parte un nombre para mostrar. 