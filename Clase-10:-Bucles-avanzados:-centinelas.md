```c
  #include<stdio.h>
 /* Ejemplo de evitar errores */
  int main(){
      int contador=1;
      while(contador<25){
         printf("%d \n",contador);
          contador++;
         }
   return 0;
 }
```

```c
#include<stdio.h>

  int main(){
      const int centinela =-1;
      int nota;
      printf("Introduzca la primera nota: ");
      scanf("%d",&nota);
      while( nota != centinela){
         printf("Introduzca la siguiente nota: ");
         scanf("%d", &nota);
}
return 0;
}
```

```c
#include<stdio.h>

  int main(){
      bool condicion1 = true, condicion2=true;
     while(condicion1){
        if(condicion2){
            break;}
           condicion2 = false;
} 
return 0;
}
```