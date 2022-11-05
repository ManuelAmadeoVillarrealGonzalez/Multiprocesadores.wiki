# Introduccion
El paralelismo es una forma de computación en la cual varios cálculos pueden realizarse simultáneamente,​ basado en el principio de dividir los problemas grandes para obtener varios problemas pequeños. En nuestro caso es bien sabido que los hoy en dia los procesadores convenicionales cuentan con mas de un nucleo para en su arquitectura, lo que esto nos permite es dividir la carga de tareas entre estos nucleos para que de esta forma el proceso sea mas rapido.

# Desarrollo
Ejecutar el código de muestra que se muestra a continuacion con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. Realice una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio.

```ruby
#include<stdio.h>
#include "omp.h"//Se agregan las librerias adecuadas, debido a que utilizaremos OMP nesecitaremos utilizar la libreria de OMP mas concretamente el archivo omp.h
#define NUM_THREADS 18//Elegimos la cantidad de Threads a utilizar para nuestro programa, esto es nesecario en cada uno de nuestros codigos para que el codigo sepa cuantos hilos a utilizar por el programa

int main()
{
    omp_set_num_threads(NUM_THREADS);//Esta linea de codigo nos especifica la cantidad de threads que utilizaremos durante la ejecuccion en paralelo de nuestro programa
    #pragma omp parallel//Esta directiva nos permite realizar programas en paralelo dando la instruccion de manera explicita de compilar la parte de codigo de manera paralela. 
    {
        int ID = omp_get_thread_num();//obtenemos el numero de thread que estamos utilizando en este momento.
        printf("Procesadores(%d)\n", ID);
        printf("Multiples(%d)\n", ID);
        printf("en accion(%d)----\n", ID);
    }
}
```

# Resultados
A continuacion se muestran los resutlados obtenidos para cada uno de los threads usados, asi como una grafica correspondiente a estos valores.
![TablaThreads](https://user-images.githubusercontent.com/108592635/200091495-57ee676f-6ea0-47df-aa0e-74494d95b74b.JPG)

En la siguiente tabla podemos observar el ID o que thread esta siendo utilizado para cada una de las iteraciones, entre menor es el numero de threads se repiten de manera mas seguida el ID del thread que se utiliza.

![GraficaThreads](https://user-images.githubusercontent.com/108592635/200091571-875aa20a-7ccf-4887-acf6-9964336aa7d0.JPG)

Y en la siguiente grafica podemos observar que thread es utilizado en cada iteracion de manera mas visual

# Conclusion

Como conclusion se puede observar que entre menor cantidad de threads utilizemos para nuestras iteraciones los threads con menor ID o los primeros threads seran los que haran el trabajo, pero conforme incrementamos el valor de los threads a utilizar se puede observar que toman threads intermedios o finales.
