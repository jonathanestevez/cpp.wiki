# Clase 12: Bucle do

```cpp
#include<iostream>
using namespace std;
//#include<windows.h>

int main(){
    bool salida= false;
    int num;
    do{
      cout<<"\n Introduzca un numero valido: ";
      cin>>num;
      cout<<"Validando...";
      for(int i=0; i<9 ; i++){
         cout<<".";
  // Sleep(100); //milisegundos
      }
      if(num==10) salida = true; 
    }while(!salida);
return 0;
}
```
