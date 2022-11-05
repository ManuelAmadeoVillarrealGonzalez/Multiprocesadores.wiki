# Introduccion
los threads son muy utiles cuando hablamos de programacion en paralelo ya que nos permite realizar varias tareas a la vez con la cantidad de threads disponibles , para que las tareas se realicen de manera rapida y eficiente

# Desarrollo
Usando el programa del área bajo la curva, determinaremos el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura de mi procesador.

```ruby
//Este programa se encargara de calcular el valor de pi y nos dara el tiempo de respuesta obtenido por nuestra maquina, ademas de esto se utiliza la programacion en paralelo para ver como esto afecta el tiempo de respuesta

#include <stdio.h>
#include <omp.h>//Se agregan las librerias adecuadas, debido a que utilizaremos OMP nesecitaremos utilizar la libreria de OMP mas concretamente el archivo omp.h

static long num_pasos = 1000000000;//Se eligen el numero de pasos que utilizaremos en nuestro programa
double paso;
#define NUM_THREADS 1000//Elegimos la cantidad de Threads a utilizar para nuestro programa, esto es nesecario en cada uno de nuestros codigos para que el codigo sepa cuantos hilos a utilizar por el programa

void main(){
	int i, nthreads;
	double pi, sum[NUM_THREADS], t1, t2, tiempo; //Se crean las variables nesecarias que utilizaremos en la ejecuccion de nuestro codigo
	paso = 1.0/num_pasos;
	omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
	
    #pragma omp parallel//Esta directiva nos permite realizar programas en paralelo dando la instruccion de manera explicita de compilar la parte de codigo de manera paralela. 
	{
		int i, id, nthrds;
		double x; //Se crean las variables nesecarias que utilizaremos en la ejecuccion de nuestro codigo dentro de la paralelizacion
		id = omp_get_thread_num();//obtenemos el thread que estamos utilizando en este momento.
		nthrds = omp_get_num_threads();//obtenemos el numero de threads que estamos utilizando en este momento.
		if(id == 0)
			nthreads = nthrds;
		for(i = id, sum[id]=0.0; i<num_pasos;i=i+nthrds){
			x=(i+0.5)*paso;
			sum[id]+=4.0/(1.0+x*x); //Recorremos el for haciendo uso del numero de pasos asi como tambien la cantidad de threads que utilizaremos en nuestro programa
		}
	}

	for(i=0, pi=0.0; i<nthreads; i++){
		pi+=sum[i]*paso;//Se calcula el valor de pi con cada uno de los threads a utilizar por el tamaño de paso correspondiente defino al inicio del programa
	}
	const double endTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.


	printf("pi = (%lf)\n", pi);
	printf("tomo (%lf) segundos\n", (endTime - startTime)); //Imprimos los valores obtenidos tanto por pi como el tiempo de respuesta
}
```

# Resultados

Se fue probando el numero de pasos que nuestro procesador podria aceptar , empezando desde 1e^6 hasta 1e^9 donde teniamos un tiempo de respuesta con un thread de 2.7434, apartir de este momento se empezo a aumentar el numero de threads para poder corroborar el numero optimo de threads que podemos utilizar en nuestro procesador.

![TablaThreads1 4](https://user-images.githubusercontent.com/108592635/200092658-45f49e2e-893c-4635-ae6f-744616972708.JPG)


En la siguiente tabla podemos observar como al incrementar el numero de threads utilizando durante la ejeccucion de este codigo el tiempo de respuesta fue disminuyendo hasta llegar a un punto estable entre los 800 y 900 threads con un tiempo de respuesta aproximado de 1.55segundos de tiempo de ejecuccion.

![GraficaThreads1 4](https://user-images.githubusercontent.com/108592635/200092728-d5e04aa6-3ce4-4b60-853b-2b4471759b36.JPG)


Y en la siguiente grafica podemos observar como conforme incrementamos el numero de thread el tiempo de respuesta va siendo menor hasta que se estabiliza en un punto el cual seria la cantidad optima de threads que podemos utilizar en nuestra computadora.

# Conclusion

En conclusión los resultados obtenidos fueron muy favorables y nos permiten observar como se comporta nuestro procesador al ser utilizado por una cantidad mayor de hilos, entre mayor sea la  cantidad de hilos utilizados el menor tiempo de respuesta que obtendremos de nuestro procesador.
