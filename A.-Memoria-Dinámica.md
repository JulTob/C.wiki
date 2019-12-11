# Dynamic Memory ,Heap

### `<stdlib.h>`
* `malloc() `
reserva una cantidad determinada de bytes en tiempo de ejecución
Devuelve NULLsi no se dispone de memoria suficiente

* `free() `
libera memoria solicitada anteriormente con malloc()

```C
#include <stdlib.h>
// ...
int * buff = malloc( sizeof(int) * 64);
// ...
free(buff);



int * buffer = (int*) malloc(sizeof(int) * 64);
…
free( buffer);
```