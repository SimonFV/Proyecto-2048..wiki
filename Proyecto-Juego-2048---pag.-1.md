Proyecto Juego 2048
Simón Fallas Villalobos

Descripción del Proyecto:
El proyecto consiste en desarrollar una versión del juego 2048, disponible en https://play2048.co/, en la que el usuario podrá escoger la base en la que desea jugar y el tipo de operación: suma o multiplicación.

Planificación del Proyecto:


Descripción de los algoritmos:

La siguiente función se en carga de crear la matriz de 4x4 de ceros. Luego le agrega un valor aleatorio entre 2 y 4 a dos casillas aleatorias.

`def gam():
    x=[[0,0,0,0],[0,0,0,0],[0,0,0,0],[0,0,0,0]]
    m=[0,1,2,3]
    a=ran(m)
    b=ran(m)
    c=ran1(a,b,m)
    x[a][b]=ran([2,2,2,2,4])
    x[c[0]][c[1]]=ran([2,2,2,4])
    print("",x[0],"\n",x[1],"\n",x[2],"\n",x[3])`

Esta función se encarga de escoger y devolver un valor aleatorio de entre los valores de la matriz ingresada.

`def ran(m):
    y=random.choice(m)
    return y`

Esta función se encarga de asegurarse que la segunda posición generada para la matriz principal no sea igual a la primera, así siempre se obtienen dos posiciones iniciales diferentes con un 2 o un 4.

`def ran1(a,b,m):
    a2=ran(m)
    b2=ran(m)
    if(a==a2 and b==b2):
        return ran1(a,b,m)
    else:
        return [a2,b2]`