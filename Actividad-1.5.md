# Introduccion
Para esta actividad se va a recurrir a los hilos con diferente destino de uso de recursos, en un código se usará la RAM, en otro el Disco Duro y éstos dos ultimos se compararán con la caché para medir tiempos y ver cuál sería el más tardado. Y de esta forma poder saber que proceso tarda mas, como hipotesis se formulo que el tiempo mas tardado seria el de Disco duro debido a la escritura de los datos a este, posteriormente se procedera a verificar esta hipotesis.



# Desarrollo
Lo primero que nesecitamos realizar es verificar el tiempo utilizado por la memoria cache para tener un tiempo en el cual basarnos para hacer la comparacion de los codigos.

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
Para el programa de cache tenemos un tiempo de respuesta muy optimo, a continuacion se presentan los tiempos de respuesta con diferente numero de pasos.

![Tiempocache](https://user-images.githubusercontent.com/108592635/200093126-613297ec-7225-4d09-b291-7a03ee0469e7.JPG)

Como podemos observar tenemos una base de datos que nos permitirá conocer la velocidad a comparar 
de nuestros siguientes códigos a utilizar, pero podemos decir que los resultados fueron los esperados y 
que a mayor cantidad de pasos manteniendo una base de 6 threads apreciamos un incremento de 
tiempo entre el mismo código.


Ahora procederemos a revisar el tiempo de respuesta de la memoria RAM

```ruby
#include <stdio.h>
#include <omp.h>//Se agregan las librerias adecuadas, debido a que utilizaremos OMP nesecitaremos utilizar la libreria de OMP mas concretamente el archivo omp.h
#include <math.h>
FILE *fptr;

#define NUM_THREADS 6//Elegimos la cantidad de Threads a utilizar para nuestro programa, esto es nesecario en cada uno de nuestros codigos para que el codigo sepa cuantos hilos a utilizar por el programa

int main()
{
int N = 10000000;//Se eligen el numero de pasos que utilizaremos en nuestro programa para el metodo de euler

fptr=fopen("Euler_n_01.txt","w");
printf("Numero de pasos:%d \n", N);
fprintf(fptr, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t[N],w[N],ab;
    int thrd[N];
    double w0=0.5,a=0,b=2;
    double t1, t2, tiempo;
    int i;
    omp_set_num_threads(NUM_THREADS);//Esta linea de codigo nos especifica la cantidad de threads que utilizaremos durante la ejecuccion en paralelo de nuestro programa
    const double startTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
    #pragma omp parallel//Esta directiva nos permite realizar programas en paralelo dando la instruccion de manera explicita de compilar la parte de codigo de manera paralela. 
    {    
    h=(b-a)/N;
    w[0] = w0;
    t[0] = a;
    for(i=0;i<N;i++){
        thrd[i] = omp_get_thread_num();
        t[i]=a+(h*i);
        w[i]=w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]);
       }
    }

    const double endTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
  
    for(i=0;i<N;i++){
        fprintf(fptr, "%f\t %lf\t thread: %d\n", t[i], w[i], thrd[i]);
    }
    printf("tomo (%lf) segundos\n",(endTime-startTime));

fclose(fptr);
}
```
Y por ultimo probaremos el tiempo de Respuesta que se obtuvo con el codigo para medir el tiempo de respuesta en la escritura al disco duro. El codigo seria el siguiente:

```ruby
#include <stdio.h>
#include <omp.h>//Se agregan las librerias adecuadas, debido a que utilizaremos OMP nesecitaremos utilizar la libreria de OMP mas concretamente el archivo omp.h
#include <math.h>
#define NUM_THREADS 6//Elegimos la cantidad de Threads a utilizar para nuestro programa, esto es nesecario en cada uno de nuestros codigos para que el codigo sepa cuantos hilos a utilizar por el programa
int N = 1000000/6;//Se eligen el numero de pasos que utilizaremos en nuestro programa para el metodo de euler

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5; //Dependiendo del numero de threads crearemos la cantidad correspondiente de archivos nesecarios para poder visualizar los valores de cada uno de los threads correspondientes

void Euler(int N,FILE *x);//Creamos la funcion iteracion que sera utilizada despues en cada una de nuestras secciones del codigo


int main()
{  
  omp_set_num_threads(NUM_THREADS);//Esta linea de codigo nos especifica la cantidad de threads que utilizaremos durante la ejecuccion en paralelo de nuestro programa
  const double startTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.

  fptr=fopen("Euler_n_0.txt","w");
  fptr1=fopen("Euler_n_1.txt","w");
  fptr2=fopen("Euler_n_2.txt","w");
  fptr3=fopen("Euler_n_3.txt","w");
  fptr4=fopen("Euler_n_4.txt","w");
  fptr5=fopen("Euler_n_5.txt","w");//Creamos los archivos de texto que almacenaran cada uno de los valores obtenidos por el metodo de euler por thread a utilizar

  #pragma omp parallel//Esta directiva nos permite realizar programas en paralelo dando la instruccion de manera explicita de compilar la parte de codigo de manera paralela. 
{
    #pragma omp sections//Esta directiva nos permite realizar diferentes tareas para cada uno de los threads que nosotros utilizaremos, en este caso como definimos 6 threads utilizaremos cada uno de ellos para realizar una tarea. En caso de no tener suficientes secciones los threads que no se utilizan se quedan esperando sin realizar accion alguna
    {
       #pragma omp section//Dividimos las secciones que utilizaremos en nuestro programa, debido a que tenemos 6 threads utilizaremos 6 secciones para que cada thread realice una tarea de manera independiente. Y vamos de manera ascendente donde la primera seccion utilizara el primer thread y asi de manera sucesiva
         (void)Euler(N,fptr);//Corremos la funcion Euler que se encargara de realizar los calculos para el metodo de euler
       #pragma omp section
         (void)Euler(N,fptr1);//Para esta funcion recibiremos 2 variables, N que sera el numero de pasos previamente definido y fptr que sera el puntero de cada uno de los archivos de texto que creamos con anterioridad
       #pragma omp section
         (void)Euler(N,fptr2);
       #pragma omp section
         (void)Euler(N,fptr3);
       #pragma omp section
         (void)Euler(N,fptr4);
       #pragma omp section
         (void)Euler(N,fptr5);
   }
}
  const double endTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
  printf("tomo (%lf) segundos\n",(endTime-startTime));
  fclose(fptr);
  fclose(fptr1);
  fclose(fptr2);
  fclose(fptr3);
  fclose(fptr4);
  fclose(fptr5);//Una vez hayamos terminado con todos los valores obtenidos, cerraremos los archivos obtenidos para poder hacer la inspeccion de los datos correspondientes
  return (0);}

void Euler(int N, FILE *x){//Funcion de Euler que se encargara de realizar los calculos correspondientes del metodo de euler
	printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
	fprintf(x, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
      double h,t,w,ab;
      double w0=0.5,a=0,b=2;
      int i;
      w=w0;
      fprintf(x, "%f\t %f\n", a, w);
      for(i=0;i<N;i++){
          h=(b-a)/N;
          t=a+(h*i);
          ab=t*t;//utilizamos una variable para hacer el calculo de t^2
          w=w+h*(1+(ab-w,2)); //La aplicacion del metodo de Euler nos entrega: ωi+1 = ω + h(ω −t^2 + 1)
          fprintf(x, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
         } 
  }

```
En este inciso trataremos de ver de igual manera el tiempo que tarda nuestro programa en realizar la 
escritura de 6 archivos en nuestro disco duro, para esto se utiliza la función pragma parallel que nos 
permitirá ejecutar de manera paralela nuestro Código. Y donde solo tenemos que modificar el valor del 
numero de pasos para tener una clara comparativa contra el tiempo que toma contra la memoria RAM.

![TiempRAM](https://user-images.githubusercontent.com/108592635/200093636-2c309bb5-7215-4295-95e3-42e26d75ee36.JPG)

Como podemos observar en esta prueba si tuvimos resultados totalmente diferentes en donde a medida 
que incrementábamos el número de pasos podíamos apreciar un incremento masivo en el tiempo de 
respuesta de nuestra computadora, y claro es obvio en primera esto debido que el programa esta 
mandando a escribir no solo 1 sino 6 archivos diferentes a nuestro disco duro con una cantidad de datos 
de manera masiva. Si bien es cierto que el numero de threads utilizado fue pequeño y esto se podría
modificar para hacerlo más rápido nos da una idea clara de lo que está pasando aquí

Por ultimo trateremos de modificar las operaciones matematicas realizadas por el metodo de euler para de esta forma poder verificar cual de las operaciones matematicas tomarian la mayor cantidad de tiempo para ser realizadas. Y utilizaremos el siguiente codigo para hacer esto:

```ruby
#include <stdio.h>
#include <omp.h>//Se agregan las librerias adecuadas, debido a que utilizaremos OMP nesecitaremos utilizar la libreria de OMP mas concretamente el archivo omp.h
#include <math.h>

FILE *fptr;

int N = 1000000/6;//Se eligen el numero de pasos que utilizaremos en nuestro programa para el metodo de euler
#define NUM_THREADS 6//Elegimos la cantidad de Threads a utilizar para nuestro programa, esto es nesecario en cada uno de nuestros codigos para que el codigo sepa cuantos hilos a utilizar por el programa

void Euler(int N,FILE *x,int j);//Creamos la funcion Euler que sera utilizada despues en cada una de nuestras secciones del codigo

int main()
{
    omp_set_num_threads(NUM_THREADS);//Esta linea de codigo nos especifica la cantidad de threads que utilizaremos durante la ejecuccion en paralelo de nuestro programa
    const double startTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
    fptr=fopen("Euler_n_0.txt","w");
    #pragma omp parallel//Esta directiva nos permite realizar programas en paralelo dando la instruccion de manera explicita de compilar la parte de codigo de manera paralela. 
    {
     #pragma omp sections//Esta directiva nos permite realizar diferentes tareas para cada uno de los threads que nosotros utilizaremos, en este caso como definimos 6 threads utilizaremos cada uno de ellos para realizar una tarea. En caso de no tener suficientes secciones los threads que no se utilizan se quedan esperando sin realizar accion alguna
        {
       #pragma omp section//Dividimos las secciones que utilizaremos en nuestro programa, debido a que tenemos 6 threads utilizaremos 6 secciones para que cada thread realice una tarea de manera independiente. Y vamos de manera ascendente donde la primera seccion utilizara el primer thread y asi de manera sucesiva
         (void)Euler(N,fptr,1);//Corremos la funcion Euler que se encargara de realizar los calculos para el metodo de euler
       #pragma omp section
         (void)Euler(N,fptr,2);
       #pragma omp section
         (void)Euler(N,fptr,3);
       #pragma omp section
         (void)Euler(N,fptr,4);
       #pragma omp section
         (void)Euler(N,fptr,5);
       #pragma omp section
         (void)Euler(N,fptr,6);
        }
    }
    const double endTime = omp_get_wtime();//La funcion omp_get_wtime nos ayuda a medir la respuesta del sistema, en este caso la utilizamos al inicio y final de nuestro programa para poder calcular cuanto tiempo tarda todo el programa en correr.
    printf("tomo (%lf) segundos\n",(endTime-startTime));
    fclose(fptr);  
}
void Euler(int N, FILE *ptr,int j){//Funcion de Euler que se encargara de realizar los calculos correspondientes del metodo de euler
    printf("Numero de pasos:%d \n", N);
    fprintf(fptr, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t[N],w[N],ab;
    double w0=0.5,a=0,b=2;
    int i;
    h=(b-a)/N;
    w[0] = w0;
    t[0] = a;

    for(i=0;i<N;i++){
        t[i]=a+(h*i);
        w[i]=w[i-1]+h*(1+exp(t[i-1]*t[i-1])-exp(w[i-1]));
       }
    for(i=0;i<N;i++){
        fprintf(fptr, "%f\t %f\n en el thread numero %i\t", t[i], w[i],j);
    }
}
```
En este inciso utilizaremos el siguiente Código para poder verificar el tiempo que toma en hacer algunas 
de las operaciones matemáticas y saber cual de estas es la que tarda una cantidad mayor de tiempo 
dependiendo también de los pasos utilizados en ellas. Para comenzar utilizaremos la misma cantidad de 
threads que los incisos anteriores y la misma cantidad de pasos, empezando por la operación
matemática de SUMA

![Suma](https://user-images.githubusercontent.com/108592635/200093760-9646dd61-f8b7-43ac-9a56-4008ac39a352.JPG)

Como podemos apreciar debido a la gran cantidad de numero de pasos utilizados para este ejemplo al 
llegar a 10 millones de pasos el programa nos regresa un segmentation fault lo que nos indica que no se 
puede realizar esta cantidad de pasos para el programa. Por lo tanto, a partir de este momento solo 
utilizaremos como base para este inciso 100mil pasos y 1 millón de pasos

Utilizando Pow 
![Pow](https://user-images.githubusercontent.com/108592635/200093811-d7b84bc5-67ff-4594-a30c-f16c5019e928.JPG)

Utilizando Exp
![Exp](https://user-images.githubusercontent.com/108592635/200093814-64235ff1-61f4-4167-b0fa-c1b7c4613a55.JPG)

# Resultados

En la siguiente tabla observamos los tiempos que tomo a cada una de las diferentes pruebas realizadas 
por los códigos y donde podemos observar una clara diferencia entre cada una de las pruebas, si bien es
cierto que entre la memoria RAM y el disco duro hubo una gran diferencia debido al proceso por el que 
está sometido.

![Tabla1 5](https://user-images.githubusercontent.com/108592635/200093859-eedc99b9-4dd1-4986-ac09-78a61d70c04d.JPG)


Y donde como respuesta al inciso de que operacion matematica toma un mayor tiempo nos damos cuenta que la operación matemática que lleva mas tiempo se encuentra muy reñida, ya que si podemos apreciar los tiempo no fueron muy diferentes y entre mayor cantidad de pasos pudimos observar una diferencia clara que la operación POW es la que más tarda en comparación con la suma, siguiéndole la operación exponencial y finalmente la operación trigonométrica sin.



# Conclusion

En conclusión los resultados obtenidos fueron muy favorables y nos permiten observar como se comporta nuestro procesador al ser sometido a diferentes procesos, ya sea a la memoria RAM, cache o la lecto-Escritura del disco duro. Y gracias a esto se pudo comprender de mejor manera como es que trabajan estos datos.
