# Clase 11: Bucle for

```c
#include<stdio.h>
/* Ejemplo 1 */

int main(){
     int i=0;
    for(i=0;  i <=10; i++){
       prinf("El valor de i es: %d \n",i);
    }
return 0;
}
```

```c
#include<stdio.h>
/* Ejemplo 2 */

int main(){
     int i,m=0;
    for(i=0;  i <=10; i++){
       m=m+i
       prinf("m= %d \n",m);
    }
return 0;
}
```

```c
#include<stdio.h>
/* Mejorar la memoria del Ejemplo 2 */

int main(){
     int m=0;
    for(int i=0;  i <=10; i++){
       m=m+i
       prinf("m= %d \n",m);
    } /*La variable i solo esta definida dentro del bucle for */
return 0;
}
```
