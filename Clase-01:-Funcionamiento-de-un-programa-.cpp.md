#  Clase 1: Funcionamiento de un programa .cpp

1. Abrimos un archivo de texto .txt
2. Escribimos en él el programa.
3. Lo guardamos como _NOMBRE_.cpp
4. Abrimos el terminal.
5. Escribimos: g++ -o _PROGRAMA NOMBRE_.cpp
6. Nos aparecerá un ejecutable con el nombre _PROGRAMA_
7. Para ejecutarlo, escribimos en el terminal: ./PROGRAMA

__________________
```cpp
//Mifuncion.h
int Mifuncion(int,int);
int Mifuncion2(int,int);
```
_______________
```cpp
//Mifuncion.cpp
#include "Mifuncion.h"
int Mifuncion(int a,int b){
    \\codigo
}
int ...
```
____________
```cpp
//principal.cpp
#include "Mifuncion.h"

//se puede utilizar la funcion
```
_____________

```cpp
g++ principal.cpp Mifuncion.cpp //sale a.out
```

```cpp
g++ -o ejecutable principal.cpp Mifuncion.cpp //sale ejecutable
```
