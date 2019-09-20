# Clase 4: Entradas y salidas de texto

```c
#include <stdio.h> //c

int main(){
     int a;
     printf("Hola Mundo");
     scanf("%d",a);
     printf("...%d",&a);
     return 0;
}
```

## Variaciones

```c
#include <stdio.h> //c

int main(){
      int a,b;
      printf("De 2 números...");
      scanf("%d %d", &a, &b);
      printf("La suma de %d con %d es %d, a, b, a+b);
      return 0;
}

```

```c++
#include <iostream> //c++
using namespace std;

int main(){
       std::cout << "Introducir dos números: "<< std::endl; //salto de linea \n
       int n1, n2;
       std:: cin>>n1>>n2;
       std::cout<<"La suma de "<<n1<<"+"<<n2<<"es"<<n1+n2<< td::endl;
       return 0;
}
```
