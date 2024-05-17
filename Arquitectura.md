# Análisis arquitectónico

## Patrones Utilizados:
1. ECS.
2. Service Locator.

## Componentes:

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

Este componente es usado por la mayoria de los systemas como se puede ver en la grafica de abajo.

![image](https://github.com/shiomar-salazar/MISW-4407-NoobPower/assets/111320185/518f48a3-74d3-4f8a-855a-b793164bfd5a)

### C_Tag_Enemy:

### C_Input_Command:

### C_Tag_Player_Bullet:

### C_Tag_

### C_Tag_Enemy:

### C_Tag_Explosion:

### C_Tag_Player:

### C_Tag_Star:

### C_Blinking:

### C_Reload:

### C_Score:

### C_transform:

### C_Velocity:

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

### System_Score:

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
