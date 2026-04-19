# M9-UF2
UF2: Processos y fils


# 09 - Sopar dels filòsofs (amb Lock)

## Classes  

 **1 - Forquilla**: Conté un `ReentrantLock` per gestionar-ne l'ús exclusiu.  
 **2 - Filòsof**: Agafa dues forquilles per menjar i després les allibera.  
 **3 - Taula**: Administra filòsofs i forquilles per coordinar la simulació.

## Salida por pantalla
![Captura](img/salidaPantalla09-FilosofsLock.png)


# 11 - El barber Mandrós

## Classes  

 **1 - Barber**: Representa el barber, que espera clients i els talla els cabells en un temps aleatori entre 0,9s i 1s. Quan no hi ha clients, s'adorm fent `wait()`.  
 **2 - Barberia**: Administra la cua d'espera dels clients i té un límit de cadires. També coordina la interacció entre clients i el barber amb `notify()`.  
 **3 - Client**: Representa els clients que arriben a la barberia. Si hi ha lloc, s'asseuen a l'espera; si no, se'n van.  

## Salida por pantalla
![Captura](img/salidaPantalla11-BarberMandros.png)

