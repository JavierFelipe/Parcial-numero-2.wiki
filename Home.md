# Programa:
# 1 EJERCICIO #

#Desarrollar un programa que determine si en una lista hay elementos repetidos#

l = [1, 2, 3, 4, 5]

t = len(l)

def elementos_repetidos():
    r = 0
    for x in range(1, t):
        if l[r] != l[x]:
            r = x
        else:
            print("Hay elementos repetidos")

elementos_repetidos()

    

# 2 EJERCICIO #

#Desarrollar un programa que determine si en una lista se encuentra una cadena de carácteres con dos o más vocales#
# si la cadena existe debe imprimirla y si no existe debe imprimir no existe #

s = ["In", "Es", "Ju", "sol"]

v = ("aeiouAEIOUáéíóúÁÉÍÓÚ")

def palabra():

    for i in s:
        list(i)
        e = 0
        for n in range(1, len(i)):
            for c in range (len(v)):
                if i[n] == v[c]:
                    e += 1
                    if e >= 2:
                        print(i)
            
                else:
                    print("No existe")
                    break   
#palabra()           
            


# 3 EJERCICIO #

# Desarrollar un programa que dadas dos listas determine qué elementos tiene la primera lista que no tiene la segunda lista #

j = [6, 10, 7, 8, 9]

i = [5, 6, 7, 8, 9]

def g():

    for c in j:
        if c not in i:
            print( c, end = ", ")    
        break         
    else:
        print("Las dos listas tienen los mismos elementos")


# 4 EJERCICIO #

# Desarrollar un algoritmo que calcule el promedio de un arreglo de reales #

arreglo_reales = [0.1, 5/2, 3/4, 100, -50, -3/2]

def prom():
    s = 0

    cantidad = len(v)

    for d in range(cantidad):
        s += v[d]

    d = s/cantidad

    print("El promedio del arreglo de reales anterior es: ", d)  

#prom()  



# 5 EJERCICIO #

# Desarrollar un algoritmo que determine la mediana de un arreglo de enteros. La mediana es el número que queda en la mitad del arreglo #
# después de ser ordenado #

e = [1, 2, 2, 4, 5]

e.sort()
 
f = 0

def mediana():
    t = 0
    for j in range(len(e)):
        t =+ j
    
    r = t//2

    print("La mediana es: ", r)


mediana()

