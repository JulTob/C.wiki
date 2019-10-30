* Big proyects.
* Shared resources.
* Reuse.

## Ficheros Cabecera y Fuente

Los ficheros cabecera (extensión .h) contienen declaraciones de tipos, funciones, constantes, variables, etc. Los ficheros cabecera permite compartir las declaraciones entre distintos ficheros fuente

Los ficheros fuente (extensión .c) pueden incluirlas usando #include


## Guardas de Cabecera
```C
#ifndef  GUARD_NAME
#define  GUARD_NAME
/* File Content*/
#endif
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