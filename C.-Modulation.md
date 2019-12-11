# Headers
* Big proyects.
* Shared resources.
* Reuse.

## Ficheros Cabecera y Fuente
.h  
Declaraciones de tipos y funciones, variables, constantes…  
Se enlazan (copypasting) con `#include` con   
Los ficheros cabecera (extensión .h) contienen declaraciones de tipos, funciones, constantes, variables, etc. Los ficheros cabecera permite compartir las declaraciones entre distintos ficheros fuente

Los ficheros fuente (extensión .c) pueden incluirlas usando #include
```C
//player.h
struct player { … };
```
```C
// IA.c
#include "player.h"
void decide_move( 
   struct player *p) {....};
```
```C
// graphics.c
#include "player.h"
void draw( 
   struct player *p) {....};
```
Para evitar colisiones se usan guardas de preprocesador.


## Guardas de Cabecera
```C
#ifndef  GUARD_NAME
#define  GUARD_NAME
/* File Content*/
#endif
```

On the  previous example
```C
//player.h
#ifndef PLAYER
#define PLAYER

struct player { ... };

#endif
```
Para declarar variables que se usen fuera del modulo usamos el qualificador extern. Extern = public.
```C
//player.h
...  
extern struct player * main_player   
extern int foo(int arg1, char arg2);   
extern int var;
```
Para mantener variables y funciones privadas dentro del módulo
```C
//player.h
...  

static struct player * dead_playe;
static void initiate_player(){...};

```
## Variables compartidas (y fuera de scope)
```C
#ifndef  PLAYERS_H
#define  PLAYERS_H
//*.. .h file .*//
extern player_type * Current_Player;
   // Definido en .c
#endif
```
```C
//*.. .c file .*//
player_type * Current_Player;
initialize(Current_Player);
   // El que usa .h
#endif
```

### Variables secretas (scope interno)
```C
#ifndef  PLAYERS_H
#define  PLAYERS_H
//*.. .h file .*//
static Configuraion_Settings mySettings;
   // Escondido para .c
static void Change(Configuraion_Settings * Set){
  Set->Active = 1;
};
#endif
```
```C
//*.. .c file .*//
Change(&mySettings); // Error! Todo es secreto
   // Definido en .c
#endif
```