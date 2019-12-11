# Structures 
## records

tipos compuestos formados por elementos heterogéneos

Se declaran con la palabra reservada struct−Cada elemento tiene un identificador y un tipo−Accedemos a los elementos con el operador punto .

```C

struct Position{
      int x;
      int y; 
};

struct Position ps;
ps.x = 15; ps.y = ps.x + 12;

struct Position pos = { 10, -15 };

printf("Position x=%d y=%d\n",  pos.x, pos.y);
```

```C
typedef struct {
   int x; int y; 
} Position;


Position ps;
ps.x = 15; ps.y = ps.x + 12;

Position pos = { 10, -15 };

printf("Position x=%d y=%d\n",  
      pos.x, 
      pos.y);

```

En sistemas que escalen es más conveniente usar punteros, osea, "siempre".
```C
#includen <stdio.h>
int main( int argc, char * argv[]) {
   typedef struct {
      int x; int y; 
      } Position;

   Position * pos = malloc( sizeof(Position));;
   
   pos->x = 10;
   pos->y = 20;

   printf("Position x=%d y=%d\n",  
      pos->x, 
      pos->y);
   return 0;
}
```

```C

//Pointers
struct Position * pos =
   (struct Position*) malloc(sizeof(struct Position));
pos->x = 10;
(*pos).x = 10;  //same as up, but mneee



struct ficha_alumno {
  char nombre[60];
  int nota;
};
struct ficha_alumno var1, var2;
struct ficha_alumno alumnos[100];

for (i=0; i<100; i++) {
  printf("%s\t\t%d\n", 
    alumnos[i].nombre, alumnos[i].nota);
}

```