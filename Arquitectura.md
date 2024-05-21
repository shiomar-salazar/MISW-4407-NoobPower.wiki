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
Este componente tiene la intencion de poder identificar a las entidades jugador.

Este componente no tiene elements asociados y sirve unicamente como etiqueta.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/7bbcf345-5e1f-4098-aa71-586c5676a7de)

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

### System_Rendering:

### System_Input:

### System_Screen_Bullet:

### System_Player_Bullet_Align:

### System_Movement: 

### System_Blinking_Text:

### System_Bullet_Shoot:

### System_Moving_Text:

### System_Collision_Enemy_Bullet:

### System_Collision_Player_Bullet:

### System_Block_Movement:

### System_Enemy_Fire:

### System_Explosion_Kill:

### System_Player_Limits:

### System_Starfield:

## Escenas:
### Play_Scene:

### Menu_Scene:

### Start_Scene:

## Servicios:
### Image Service:

### Sound Service:

### Cfg Service:

### Fonts Service
