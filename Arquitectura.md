# Análisis arquitectónico

## Patrones Utilizados:
1. ECS.
2. Service Locator.

## Componentes:
### C_Tag_Enemy:
Este componente tiene la intencion de poder identificar a las entidades enemigas.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/6675ff8a-588a-4ff5-9489-57e61d071f55)

### C_Tag_Player_Bullet:
Este componente tiene la intencion de poder identificar a las entidades de balas de enemigos.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/704ffc71-2c67-49db-9231-56c0961e2301)

### C_Tag_Explosion:
Este componente tiene la intencion de poder identificar a las entidades del tipo explosion.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/dc773643-5ac7-454e-a5aa-142184320570)

### C_Tag_Player:
> Seria conveniente convertir esto a un componente normal, pero por restricciones de tiempo queda como pendiente.

Este componente tiene la intencion de poder identificar a las entidades jugador.

Este componente tiene los siguiente elementos asociodos:
- `_invencible` un booleano que ayuda a establecer invencibilidad despues de que el jugador sea destruido.
- `actual_time` un flotante que ayuda a que determinar cuanto tiempo estamos en modo invencibles despues de recibir un ataque del enemigo.
- `_godMode` un booleano que sirve para la funcionalidad extra de Modo Dios Invencible con la tecla `G`.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/1b384b1f-7bcb-4f1c-9bb6-91aa4893b56c)

### C_Tag_Star:
Este componente tiene la intencion de poder identificar a las entidades estrellas usadas en el fondo.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/32ceff52-e998-427e-bfc5-9cd248109383)

### C_Tag_Bullet:
Este componente tiene la intencion de poder identificar a las entidades de Balas sin importar el origen de estas.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/9502d1e4-875c-434b-b992-70008e3e985e)

### C_Tag_Enemy_Bullet:
Este componente tiene la intencion de poder identificar a las entidades de Balas disparadas por los enemigos.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/8a44c75f-06b2-4b03-a1c1-bdd673d7a587)

### C_Input_Command:
Este componente contiene los datos necesarios para poder ejecutar los comandos de teclado que realiza el usuario.

Este componente tiene un enum para comprobar el estado de la tecla o boton. Ademas posee un campo para identificar la tecla o boton y un nombre del input para asociarlo mas facilmente.

Este componente es usado por el `System_Input` y se crean tres entidades con este componente que corresponden a las tres acciones del usuario.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/9f462113-6513-43a1-b45d-30b94b9a7f69)

### C_Blinking:
Este componente tiene la intencion de contener la informacion necesario para hacer que diferentes entidades tengan la capacidad de parpadear.

Este componente tiene la informacion de delta time para calcular si la entidad debe desaparecer o aparecer y un valor de Alpha que se refiere a la transparencia de la entidad.

Este componente es utilizado en el `System_Blinking_Text`.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/5214658c-9ef1-4044-aa18-843017f45eeb)

### C_Transform:
Este Componente contiene la informacion de Posicion de las entidades.

Este componente es usado por la mayoria de los Sistemas y Entidades como se puede ver a continuacion:

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/f2f953ac-ff34-430f-8f01-5329ae094648)

### C_Velocity:
Este componente guarda la informacion de la velocidad de movimiento de las entidades. Este junto al deltatime es usado para generar los cambios de posicion en las diferentes entidades.

Este componente es usado por la mayoria de los Sistemas y Entidades como se puede ver a continuacion:

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/9f3878d0-ae0b-41fd-b454-331cd5c0a555)

### C_Animation:

Este componente se encarga de los aspectos de Animacion de las entidades, tiene el numero de frames, el frame de inicio y el frame de finalizacion, asi como su framerate.

Las entidades que tienen este componente son iterados en el `System Animation` y `System_Explosion_Kill` para lograr se vea la animacion.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/10977f6e-0922-47d4-a131-addf262d86d5)

### C_Surface:

Este componente agrupa los elementos de Color y Tamaño que corresponden a una Superficie de Pygame.

Este componente tiene tres Metodos de Clase que ayudan:
- A crear Superficies a partir de otras superficies (para las animaciones).
  - `from_surface`
- A crear Superficies a partir de Textos (para poder desplegar textos estaticos).
  - `from_text`
- A obtener el area relativa (Para poder hacer calculos de colisiones)
  - `get_area_relative`

Este componente es usado por la mayoría de los sistemas como se puede ver en la grafica de abajo.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/518f48a3-74d3-4f8a-855a-b793164bfd5a)

### C_Reload:

Este componente se encarga del tiempo de recarga entre los disparos de los enemigos. Es utilizado por el sistema "system_enemy_fire"

## Sistemas:

### System_Animation:
Controla la animación de los sprites (naves, balas, explosiones), cambiando los cuadros de animación según el tiempo transcurrido.
<br>
**Componentes usados:** CSurface, CAnimation

### System_Rendering:
Hace blit de los componentes en pantalla con el fin de mostrarlos
<br>
**Componentes usados:** CTransform, CSurface

### System_Input:
Cambia la fase de los inputs dependiendo de si se esta oprimiendo o soltando una tecla con el fin de disparar eventos dentro del juego. Dentro de este sistema si una tecla se oprime se cambia su fase a START y cuando se suelta se cambia a END, sin embargo, en el caso de que la acción sea 'PAUSE' el cambio de fase se mantendrá hasta que se vuelva a oprimir y la fase cambiara entre ACTIVA e INACTIVA
<br>
**Componentes usados:** CInputCommand

### System_Screen_Bullet:
Se encarga de eliminar la bala cuando esta llega al limite de la pantalla
<br>
**Componentes usados:** CTransform, CSurface, CTagBullet

### System_Player_Bullet_Align:
Alinea las balas disparadas por el jugador para que salgan desde la posición actual de la nave del jugador.
<br>
**Componentes usados:** CSurface, CTransform, CTagPlayer, CVelocity, CTagPlayerBullet

### System_Movement: 
Se encarga de manejar el movimiento de las entidades que deben presentar cambios de posiciones y velocidades en pantalla. Esto se logra mediante cambiar la posición del elemento de acuerdo a una velocidad y un delta de tiempo para realizar un movimiento estable
<br>
**Componentes usados:** CTransform, CVelocity

### System_Blinking_Text:
Hace parpadear el texto en la pantalla alternando su visibilidad a intervalos regulares. La forma de hacer esto es aumentando y disminuyendo la transparencia (alpha) del color del texto en intervalos. 
<br>
**Componentes usados:** CSurface, CBlinking

### System_Bullet_Shoot:
Mueve las balas disparadas por el jugador y los enemigos a lo largo de la pantalla basándose en su velocidad y dirección. Además, reproduce el sonido característico de una bala al ser disparada
<br>
**Componentes usados:** CVelocity, CTransform, CTagPlayerBullet

### System_Moving_Text:
Se encarga del texto que presenta movimiento, este altera la posición del texto hasta que se alcance el lugar deseado.
<br>
**Componentes usados:** CTransform

### System_Collision_Enemy_Bullet:
Detecta colisiones entre las balas del jugador y los enemigos, eliminando ambos cuando colisionan y aumentando un contador de puntaje a medida que se eliminan enemigos. 
<br>
**Componentes usados:** CSurface, CTransform, CTagEnemy, CTagPlayerBullet

### System_Collision_Player_Bullet:
Se encarga de manejar las colisiones entre balas enemigas y el jugador, lleva al jugador a su posición inicial y muestra un texto de ready en pantalla para indicar que fue impactado y se esta usando una nueva vida. 
<br>
**Componentes usados:** CSurface, CTransform, CTagPlayer, CTagEnemyBullet, CTagPlayerBullet

### System_Block_Movement:
Controla el movimiento en bloque de los enemigos, moviéndolos en formación a lo largo de la pantalla y generando el efecto de rebote con el borde del bloque enemigo
<br>
**Componentes usados:** CTransform, CVelocity, CSurface, CTagEnemy

### System_Enemy_Fire:
Gestiona el disparo de balas por parte de los enemigos, creando nuevas balas en la posición de los enemigos y limitando al cantidad de disparos que pueden haber al tiempo
<br>
**Componentes usados:** CTagEnemyBullet, CTransform, CSurface, CReload, CTagEnemy

### System_Explosion_Kill:
Maneja las explosiones de los enemigos y del jugador generando la animación cada vez que se llama a este sistema.
<br>
**Componentes usados:** CAnimation, CTagExplosion

### System_Player_Limits:
Se encarga de gestionar los limites del jugador, es decir, que este no pueda salir de los limites de la pantalla.
<br>
**Componentes usados:** CTransform, CVelocity, CSurface, CTagPlayer

### System_Starfield:
Se encarga de generar y mover las estrellas de fondo en la pantalla. Este sistema no se detiene cuando el juego esta pausado.
<br>
**Componentes usados:** CSurface, CTransform, CTagStar

### System_rendering_debug_rects
Con la barra espaciadora se activa un modo de cajas para poder visualizar ciertos elementos desde otra perspectiva.
Se dibugan los limites de la superficie y el punto de anclaje de las mismas, esta vista es similar a la vista en clase, pero se omite los textos de debug por ser mucho y entorpecer la lectura.
Se utilizo mas que nada para el depurado de animaciones de explosiones.
<br>
**Componentes usados:** CTransform, CSurface

### System_toggle_god_mode:
Con la tecla `G` se activa el poder espacila God Mode, que nos permite ser intocable para las bala enemigas, esta funcionalidad extra sirve tanto para el jugador como para el desarrollador que tiene q probar el juego.
<br>
**Componentes usados:** CSurface, CTransform, CTagPlayer

## Escenas:
### Play_Scene:
Esta escena es dedicada a todo lo relacionado con el juego como tal, aquí se manejan funciones que tienen que ver con la creación de sprites de enemigos y jugadores, manejo de eventos de input relacionados con el movimiento, disparo del jugador y pausa.

### Menu_Scene:
Esta escena esta dedicada a todo lo relacionado con la introducción al juego y el menu inicial, es decir, aquí se muestran elementos como el titulo del juego y se indica el comando para empezar a jugar. 

### Start_Scene:
Esta escena es dedicada a la transición entre la pantalla de menú y el inicio del juego, aquí se indica que el juego va a empezar. 

## Servicios:
### Image Service:
Se encarga de cargar a memoria las imágenes necesarias para el juego en una estructura de datos. de esta forma no se deberá cargar una imagen cada vez que esta deba ser usada. 

### Sound Service:
Se encarga de cargar y hacer sonar los sonidos necesarios para diferentes elementos del juego.

### Cfg Service:
Se encarga de cargar todos los archivos de configuración necesarios para el correcto funcionamiento del juego, de forma que no hay que cargarlos cada vez que se necesite algún elemento de un archivo de configuración

### Fonts Service
Se encarga de cargar las diferentes fuentes usadas para los textos del juego, de esta forma al crear un texto no se debe cargar la fuente sino solo se hará el llamado a la estructura que lo almacena