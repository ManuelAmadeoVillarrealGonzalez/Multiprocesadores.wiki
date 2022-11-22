# Introduccion
La finalidad de este github es para dar a conocer los pasos nesecarios para la configuracion e implementacion de los codigos utilizados durante el semestre en la materia de multiprocesadores en un servicio en la nube como google cloud platform.

Por lo cual lo primero que nesecatimos realizar sera la configuracion nesecaria para poder correr dichos programas en la nube, para esto entraremos en la siguiente liga [Google Cloud Platform](https://console.cloud.google.com/welcome?cloudshell=true&organizationId=590000492227) y crearemos una nueva instancia en la nube de google cloud.

# Desarrollo
Al ingresar a la liga mostrada con anterioridad tendremos la siguiente pantalla principal.
![CloudPlatform](https://user-images.githubusercontent.com/108592635/203182751-6d479f68-4c8d-4ba2-99b9-19b5cb85183a.JPG)

Una vez en esta pagina principal lo siguiente sera crear una virtual machine con sistema operativo de linux para poder correr los programas previamente mencionados que se encuentran en este mismo repositorio de github.

Damos click en crear una nueva VM
![Proyecto](https://user-images.githubusercontent.com/108592635/203182924-54ebc09f-2c1d-4f06-8d73-2577e75f1354.JPG)

En este caso yo ya cuento con un proyecto realizado previamente, pero debido que ese proyecto fue realizado de forma diferente crearemos un nuevo proyecto para esta practica de multiprocesadores.

Al dar click en crear una proyecto nos aparecera una ventana como la siguiente:
![NuevoProyecto](https://user-images.githubusercontent.com/108592635/203183098-479847cc-c797-4f1b-ae0e-a208c3528011.JPG)

En esta pantalla elegiremos el nombre de nuestro proyecto y la organizacion a la que esta ligada, en este caso debido a que estamos trabajando con la cuenta institucional haremos uso de la misma para inicializar nuestro nuevo proyecto.

Creamos el nuevo proyecto y lo seleccionamos para crear nuestra nueva maquina virtual

![Vm](https://user-images.githubusercontent.com/108592635/203183623-1fe490c1-cf68-42c2-8785-20b402f4d2f8.JPG)

Una vez dentro seleccionaremos compute engine e instancias de VM. Si es la primera vez haciendo uso de esta funcion dentro del nuevo proyecto se nos pedira habilitar el compute engine API, damos click en habilitar.

![VM2](https://user-images.githubusercontent.com/108592635/203183920-82e4a0dd-97e3-4ac2-86e7-64bca6f2c5ea.JPG)

Ya que estemos adentro de la pagina principal de VM, crearemos una nueva instancia en la parte superior dando click en crear nueva instancia.

![NUevaVM3](https://user-images.githubusercontent.com/108592635/203184069-76ec98bc-aa23-4b68-9b2e-df2da2e9bd3c.JPG)

En esta seccion elegiremos el nombre, la region, y las capacidades que queremos para nuestra maquina virtual que utilizaremos durante este proyecto. NOTA algunas capacidades de maquina virtual tienen un costo adicional asi que es recomendado adaptarse a las que se encuentran de manera gratuita

En este caso seleccionaremos la e2-medium la cual sus especificaciones son las siguientes:
2 CPU virtuales
4 GB de memoria RAM
10 GB de disco duro
Sistema Operativo Debian GNU/Linux 11
|Especificaciones| Maquina Virtual| Maquina Personal|
|----------------| ------------- | ------------- |
| Sistema Operativo|Debian GNU/Linux 11|Windows 10|
| Nucleos|2|8|
| Memoria RAM |4GB|16GB|
| Almacenamiento|10GB|1Tb de HDD & 256GB de SSD|

![Instancia](https://user-images.githubusercontent.com/108592635/203185280-30777313-7048-4239-958c-3ff618dc0eea.JPG)

Ya que hayamos dado a crear la instancia , regresaremos a la ventana que previamente visualizamos pero esta vez podremos observar la instancia creada con sus respectivas credenciales para ingresar, tanto el boton de ssh mediante el cual nos podremos conectar directamente con nuestra nueva instancia creada.

![SSh](https://user-images.githubusercontent.com/108592635/203185682-5c7b79f1-470e-43a9-9dd9-4b80e7b6f8fe.JPG)

Una vez demos click en el boton de ssh, nos aparecera una ventana como la que se muestra , apartir de este momento podremos realizar las diferentes pruebas para este proyecto. Lo primero es transferir los archivos de este repositorio a nuestra maquina virtual para lo cual sera nesecario hacer un pull de nuestro repositorio a nuestra nueva instancia creada. Otra opcion que se tiene con esa instancia de google es poder cargar los programas de manera directa haciendo uso de la opcion Subir archivo ubicada en la parte superior de nuestra ventana.

Para poder hacer uso de git en nuestra nueva instancia tendremos que primero instalar git en nuestra nueva instancia, para eso haremos uso de las siguientes lineas de comando en nuestro ssh.

`sudo apt-get update`

Con esta primera instruccion haremos un update de nuestra instancia para poder instalar git.

`sudo apt install git`

Despues con esta instruccion instalaremos git en nuestra VM, Nos aparecera un mensaje pidiendo permiso para instalar git tendremos que poner Y para iniciar la instalacion.

Una vez se haya instalado git en nuestra VM podremos proceder a hacer una copia de nuestro repositorio. Para esto crearemos una nueva carpeta en nuestra VM con la siguiente linea de comandos en donde se guardara todo nuestro repositorio.

`mkdir ProyectoFinal` y `cd ProyectoFinal`

Para de esta forma poder entrar a la carpeta en donde se guardaran los archivos de nuestro repositorio

![Git](https://user-images.githubusercontent.com/108592635/203187802-40b0fcec-0b1b-4c77-99fb-5df5d2496076.JPG)

Ya que nos encontremos listos, podremos proceder a obtener el link del repositorio que clonaremos, para esto iremos al repositorio que queremos clonar y dentro de code en nuestra pagina principal obtendremos el link de nuestro repositorio. En nuestro caso es: [Github Multiprocesadores](https://github.com/ManuelAmadeoVillarrealGonzalez/Multiprocesadores.git)

para poder hacer el clone de nuestro repositorio en nuestra instancia correremos la siguiente linea de codigo.

`git clone https://github.com/ManuelAmadeoVillarrealGonzalez/Multiprocesadores.git`

![sshgitclone](https://user-images.githubusercontent.com/108592635/203188564-8aed9332-04de-4111-8487-febf1027ddf6.JPG)

Como podemos observar se clono de manera correcta en nuestra carpeta previamente creada y si ingresamos a la carpeta multiprocesadores podremos observar cada una de las carpetas de nuestro repositorio asi como sus respectivos archivos para cada una de ellas.

Una vez se haya clonado de manera correcta nuestro repositorio procederemos a correr los programas en cada una de las carpetas para poder revisar el tiempo de ejecuccion de cada uno de los programas para de esta forma poder hacer una comparacion de tiempos con respecto a nuestro equipo personal.

# Resultados

## Actividad 1.3
Para esta actividad la finalidad es correr el programa con distintas cantidades de threads al menos 15 veces para poder hacer una comparacion de los resultados obtenidos en nuestra computadora personal.

En nuestra ssh de nuestra VM correremos la siguiente linea de comandos.

`gcc -fopenmp Actividad1_3.c`

**Nota: En caso de tener este error _-bash: gcc: command not found_  favor de ejecutar el siguiente codigo para que el error sea resulto `sudo apt-get install gcc`**

Una vez hayamos corrido el programa 15 veces para 3,6,9,12,15 y 18 threads se realizo una tabla comparativa en excel de los procesadores utilizados por la maquina personal y la maquina virtual en cloud y estos fueron los resultados.

![Act1 3](https://user-images.githubusercontent.com/108592635/203197154-7a9e2c8d-f76e-447b-9c70-6b0cb9d3ede2.JPG)

Como podemos observar en el servicio de google , la cantidad de de threads utilizados iba incrementando pero al mismo tiempo el primer thread a utilizar siempre fue de los primeros y asi se mantuvo durante la ejecuccion de las 15 veces del codigo en cada uno de los threads seleccionados lo cual nos hace pensar que estos procesadores estan optimizados de cierta forma que permite que siempre los threads a utilizar sean de los primeros para acabar las tareas de manera mas rapida. 

![1 3Cloud](https://user-images.githubusercontent.com/108592635/203197394-7baac35a-f0c8-43e7-a1b4-97bcab9c9c2c.JPG)
![1 3Personal](https://user-images.githubusercontent.com/108592635/203197397-7af67822-4aee-45bc-8942-272b39720aae.JPG)

Y como podemos observar por las graficas obtenidas podemos verificar que esto es cierto, casi en todos las ejecucciones del codigo era de esperarse que los primeros threads fueran los que fueran a ser ejecutados por nuestro servicio en la nube. 

## Actividad1.4
los threads son muy utiles cuando hablamos de programacion en paralelo ya que nos permite realizar varias tareas a la vez con la cantidad de threads disponibles , para que las tareas se realicen de manera rapida y eficiente.

Usando el programa del área bajo la curva ubicado en la seccion Actividad1.4 de este repositorio, determinaremos el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura de mi procesador.

En nuestra ssh de nuestra VM correremos la siguiente linea de comandos.

`gcc -fopenmp Actividad1_4.c`

Al igual que en nuestra primera prueba de nuestra computadora, empezaremos con los threads en un punto bajo e iremos tomando los tiempos cada vez que incrementamos el numero de threads a utilizar para nuestro programa.

![CloudAct1 4](https://user-images.githubusercontent.com/108592635/203200018-e7adbe31-b46f-432c-902b-f2cdaadb79d9.JPG)

Como podemos observar por la siguiente comparativa, los tiempos de cloud fueron mayores, pero se establizaron antes que nuestra computadora, en este ejemplo se corrio el programa modificando los numeros de threads utililizados para cada una de las pruebas hasta llegar a 1000 threads pero como observamos en la tabla a partir del thread 30 ya teniamos un tiempo estable en comparacion a nuestro equipo que tardo mas en estabilizarse como se muestra en la siguiente grafica.

![grafica1 4Cloud](https://user-images.githubusercontent.com/108592635/203200214-4a6b31bc-12dc-4885-b078-179f2f0ce216.JPG)

Para comparar tiempos de ejecuccion de utilizaron tambien los datos obtenidos por mi compañero [Anthony](https://github.com/anthonyibrail/Multiprocesadores/wiki) para checar sus tiempos de respuesta y poder compararlos con mi PC y mi maquina virtual.

Sus resultados son los siguientes:
<html>
<body>
<!--StartFragment-->

Threads | Tiempo (segundos) Máquina Virtual | Tiempo (segundos) Mi PC
-- | -- | --
1 | 32.29 | 8.32
2 | 25.72 | 21.24
3 | 24.32 | 21.04
4 | 26.22 | 22.29
5 | 26.46 | 19.84
10 | 18.26 | 16.77
20 | 19.07 | 10.96
50 | 16.77 | 6.34
75 | 16.39 | 5.47
100 | 16.57 | 5.1
125 | 16.44 | 4.64
150 | 16.52 | 4.81
175 | 16.63 | 4.09
200 | 16.45 | 4.54
225 | 16.6 | 4.23
250 | 16.64 | 4.25
275 | 16.46 | 3.93
300 | 16.58 | 4.1

<!--EndFragment-->
</body>
</html>

![TiempoAnthony1 4](https://user-images.githubusercontent.com/108592635/203220575-85bbe7c6-b4f0-4829-9304-7c5471fc031c.png)


En conclusión los resultados obtenidos fueron muy favorables y nos permiten observar como se comporta nuestro procesador y el utilizado por el servicio de la nube al ser utilizado por una cantidad mayor de hilos, entre mayor sea la cantidad de hilos utilizados el menor tiempo de respuesta que obtendremos de nuestro procesador de la computadora personal, mientras que en el servicio de la nube a partir de baja cantidad de threads obtenemos valores estables para el tiempo de respuesta del procesador utilizado.

Tambien es importante mencionar los tiempos obtenidos por nuestro compañero Anthony en sus tiempos de ejecuccion. Como podemos observar sus tiempos de ejecuccion son muy altos en relacion con la maquina virtual y la maquina personal que yo estoy ocupando. Lo que esto demuestra que cada procesador tiene una cantidad de threads optimos y cada procesador a pesar de ser tener las mismas caracteristicas se pueden obtener tiempos muy diferentes.

## Actividad 1.5
Para esta actividad se va a recurrir a los hilos con diferente destino de uso de recursos, en un código se usará la RAM, en otro el Disco Duro y éstos dos ultimos se compararán con la caché para medir tiempos y ver cuál sería el más tardado. Y de esta forma poder saber que proceso tarda mas, como hipotesis se formulo que el tiempo mas tardado seria el de Disco duro debido a la escritura de los datos a este.

Lo primero que realizaremos sera una comparacion del tiempo de ejecuccion de la cache utilizando el programa incluido en este repositorio con el nombre de **parale.c** y estos son los resultados obtenidos para diferente numero de pasos.

En nuestra ssh de nuestra VM correremos la siguiente linea de comandos para ejecutar el programa de cache.

`gcc -fopenmp parale.c`

A continuacion se muestra una tabla comparativa entre el servicio de cloud y la computadora personal para el programa de cache el cual sera la base para nuestros siguientes programas.

![Act1 5cache](https://user-images.githubusercontent.com/108592635/203202407-239e2632-7ec7-4e1b-95ba-837622b14a04.JPG)

Ahora pasaremos a hacer la comparativa con el tiempo de RAM de cada uno de nuestros sistemas para eso correremos la siguiente linea de codigo.

En nuestra ssh de nuestra VM correremos la siguiente linea de comandos para ejecutar el programa de RAM.

`gcc -fopenmp RAM.c`

A continuacion se muestra una tabla comparativa entre el servicio de cloud y la computadora personal para el programa de RAM, como se puede observar solo se pudo realizar el calculo de los pasos para 100,000 pasos ya que a mayor numero de pasos recibiamos una respuesta de Segmentatio Fault por parte del servicio en la nube.

![Act1 5Ram](https://user-images.githubusercontent.com/108592635/203205131-8a41794e-2b9b-4db6-bb2f-06151132658e.JPG)

Y por ultimo haremos uso del codigo de euler.c para calcular el tiempo de respuesta por parte del servidor y de nuestra computadora personal , al hacer lectura y escritura de disco con el codigo de **euler.c** que se puede encontrar en Actividad1.5 de este repositorio.


En nuestra ssh de nuestra VM correremos la siguiente linea de comandos para ejecutar el programa de Disco Duro.

`gcc -fopenmp euler.c`

A continuacion se muestra una tabla comparativa entre el servicio de cloud y la computadora personal para el programa de Disco Duro, como podemos observar los tiempos de ejecuccion son relativamente similares, por lo tanto podemos asumir que en nuestra computadora persona tenemos un procesador similar a el servicio utilizado por la nube.

![Act1 5Disco](https://user-images.githubusercontent.com/108592635/203207130-425db9be-6a53-4d7a-829e-c5f27c48fce0.JPG)

Como podemos observar en esta prueba si tuvimos resultados totalmente diferentes a los de cache y RAM en donde a medida que incrementábamos el número de pasos podíamos apreciar un incremento masivo en el tiempo de respuesta de nuestra computadora y el servicio de la nube, y claro es obvio en primera esto debido que el programa esta mandando a escribir no solo 1 sino 6 archivos diferentes a nuestro disco duro con una cantidad de datos de manera masiva. Si bien es cierto que el numero de threads utilizado fue pequeño y esto se podría modificar para hacerlo más rápido nos da una idea clara de lo que está pasando aquí.

En conclusión los resultados obtenidos fueron muy favorables y nos permiten observar como se comporta nuestro procesador y el de cloud computing al ser sometido a diferentes procesos, ya sea a la memoria RAM, cache o la lecto-Escritura del disco duro. Y gracias a esto se pudo comprender de mejor manera como es que trabajan estos datos y como es posible que las maquinas virtuales creadas a partir de un servidor puedan ser tan eficientes al manejar una cantidad extrema de datos.

Ahora pasaremos a comprobar los resultados obtenidos por mi compañero [Anthony](https://github.com/anthonyibrail/Multiprocesadores/wiki) de igual manera en su tiempo de ejecuccion que serian los siguientes:
Para cache:
<html>
<body>
<!--StartFragment-->

Concepto | Máquina Virtual | Mi PC
-- | -- | --
Tiempo (segundos) Caché | 0.001126 | 0.002

<!--EndFragment-->
</body>
</html>
Memoria RAM:
<html>
<body>
<!--StartFragment-->

Concepto | Máquina Virtual | Mi PC
-- | -- | --
Tiempo (segundos) RAM | 0.007472 | 0.012

<!--EndFragment-->
</body>
</html>
Disco Duro:
<html>
<body>
<!--StartFragment-->

Concepto | Máquina Virtual | Mi PC
-- | -- | --
Tiempo (segundos) Disco duro | 0.318341 | 0.33

<!--EndFragment-->
</body>
</html>
y Para las operaciones matematicas
<html>
<body>
<!--StartFragment-->

Función matemática | Máquina Virtual | Mi PC
-- | -- | --
Potencia^2 | 0.318341s | 0.330s
Exponencial | 0.309918s | 0.331s
Seno | 0.312136s | 0.315s
Coseno | 0.312169s | 0.327s
Tangente | 0.317564s | 0.325s
Arcoseno | 0.312642s | 0.321s
Arcocoseno | 0.232288s | 0.331s
Arcotangente | 0.314400s | 0.316s
Raíz Cuadrada | 0.220334s | 0.325s

<!--EndFragment-->
</body>
</html>

Con estos tiempos podemos observar que el tiempo de respuesta de ejecuccion para la computadora de mi compañero son muy favorables, ya que en algunos tiempos su computadora corrio en un menor tiempo de ejecuccion los programas solicitados, pero en otros como el disco duro y cache mi computadora tuvo tiempos menores, lo que esto nos demuestra como comente con anterioridad es que cada procesador es diferente y tiene tiempos de ejecuccion diferentes a los mostrados para mi computadora y mi maquina virtual. Por lo cual observamos que estos codigos se pueden correr en diferentes instancias y cada uno nos dara un tiempo de ejecuccion diferente.

## Actividad 2.1
Para esta actividada se recurrira a la libreria OpenMP para poder hacer el procesamiento de imagenes en formato bmp.

El principal proposito de esta activad es desarrollar un programa en c que a través de threads permita cambiar una imagen a color en escala de grises además de a)invertir con respecto a la horizontal y b) vertical de la imagen.

Para esto se utilizara el programa ubicado en Actividad 2.1 de este mismo repositorio bajo el nombre de **Actividad2.1.c**

Cabe mencionar que las imagenes que se utilizaron para este proyecto se encuentran en el mismo repositorio teniendo 2 imagenes principales _Haachama.bmp_ y _one-piece-burning-blood-button-01ajpg-b6a236_. Las cuales son de 400x400 pixeles y 2000x2000 pixeles respectivamente. A continuacion se muestran las imagenes de prueba:

![sodapdf-converted](https://user-images.githubusercontent.com/108592635/203208555-ce08832b-6fbd-4809-be04-2b38d01e16d9.jpg)

![one-piece-burning-blood-button-01ajpg-b6a236](https://user-images.githubusercontent.com/108592635/203208461-55f51e33-8bc3-493a-9672-e9de4088b16b.jpg)

Con estas imagenes se procedera a ejecutar el codigo en nuestra computadora personal y en el servicio de cloud computing para calcular el tiempo de ejecuccion por cada una de ellas.

Como primer test, lo que haremos sera convertir una imagen a escala de grises haciendo uso del programa mencionado previamente , para esto modificaremos el codigo comentando las funciones FlipVertical y FlipHorizontal de nuestro codigo para solo obtener la escala de grises de nuestras imagenes. Y estos son los resultados.

Para la imagen one-piece-burning-blood-button-01ajpg-b6a236

![image](https://user-images.githubusercontent.com/108592635/203210400-7b31c90f-96c7-423c-96b1-4d3b96127f33.jpg)

Tenemos los siguientes tiempo de respuesta mostrados en la siguiente tabla

![RGBtoGrayOnepiece](https://user-images.githubusercontent.com/108592635/203209927-ae266923-4f58-4f6a-8ccc-275866720599.JPG)

Y para la imagen Haachama

![sodapdf-converted (1)](https://user-images.githubusercontent.com/108592635/203209968-0c94afa7-b775-4e27-93c4-6ad1e9044339.jpg)

Tenemos los siguientes tiempo de respuesta mostrados en la siguiente tabla

![RGBtoGrayHaachama](https://user-images.githubusercontent.com/108592635/203210320-cb7a410f-fa7b-441a-8107-d21ce6338a0b.JPG)

Como podemos observar el tiempo de respuesta por parte del cloud service utilizado en esta actividad fue menor que el tiempo de respuesta para nuestra computadora personal. Lo que esto nos quiere decir es que el procesador utilizado por nuestra maquina virtual existe la hipotesis que este optimizado para procesos como lo que acabamos de hacer en donde procesamos una imagen de tamaño grande y tamaño pequeño y obtenemos valores mas eficientes en comparacion a la computadora personal.

Resultados de las imagenes haciendo rotacion en vertical y horizontal.

![sodapdf-converted (3)](https://user-images.githubusercontent.com/108592635/203210957-1d524cb9-1120-4ad5-9126-2be7265cde11.jpg)
![sodapdf-converted (2)](https://user-images.githubusercontent.com/108592635/203210960-8c72f355-f235-46da-9273-8d24c5a107a4.jpg)
![OnepieceVertical](https://user-images.githubusercontent.com/108592635/203210999-0db8f491-c4ce-43b9-a7c3-bee3b0c583a7.JPG)

Como se puede observar los resultados fueron buenos y los esperados que nos regresara dicho programa, esto nos ayuda bastante debido a que el procesamiento de imagenes es uno de los temas mas utilizados en la industria y que estan en crecimiento en el arte,cine y television.

Como conclusion hacer uso de la libreria OpenMP nos ayuda muchisimo para realizar las tareas solicitadas , y las imagenes pueden ser procesadas de manera mas rapida y eficiente. Y si anudado a esto hacemos uso de un servicio como el de la maquina virtual de google podemos obtener resultados aun mas eficientes que los de nuestra computadora personal.

## Actividad2.2
Para esta actividada se recurrira a la libreria OpenMP para poder hacer el procesamiento de imagenes en formato bmp y hacer el efecto de blur en una imagen con un kernel definido por el usuario.


Para esto se utilizara el programa ubicado en Actividad 2.2 de este mismo repositorio bajo el nombre de **bmp_blur.c**

Gracias a este codigo que se realizo para la actividad 2.2 de multiprocesadores , con este codigo se puede realizar el efecto blurring a cada una de las imagenes obtenidas para posteriormente realizar un gif utilizando cada una de estas imagenes, y hacer la rotacion de la imagen.

Cabe mencionar que las imagenes que se utilizaron para este proyecto se encuentran en el mismo repositorio teniendo 2 imagenes principales _Haachama.bmp_ y _one-piece-burning-blood-button-01ajpg-b6a236_. Las cuales son de 400x400 pixeles y 2000x2000 pixeles respectivamente. A continuacion se muestran las imagenes de prueba:

![sodapdf-converted](https://user-images.githubusercontent.com/108592635/203208555-ce08832b-6fbd-4809-be04-2b38d01e16d9.jpg)

![one-piece-burning-blood-button-01ajpg-b6a236](https://user-images.githubusercontent.com/108592635/203208461-55f51e33-8bc3-493a-9672-e9de4088b16b.jpg)

Una vez con estas imagenes procederemos a mostrar los resultados obtenidos para cada una de las imagenes.

Lo primero que se mostrara sera el tiempo de ejecuccion para la imagen de 400x400 pixeles, tanto en la computadora personal como en el servicio de cloud computing utilizado de google. Esta seria la tabla comparativa de tiempo

![Act2 2](https://user-images.githubusercontent.com/108592635/203214525-c141595c-43b0-4202-886e-c2990074a312.JPG)

Como podemos observar el tiempo de respuesta por parte de nuestra maquina virtual fue menor al tiempo de respuesta de nuestra computadora, lo que esto nos quiere decir como bien logramos visualizar en la actividad2.1 es que el tiempo de respuesta es menor lo cual nos quiere decir que el procesamiento de imagenes realizada en la maquina virtual es mas eficiente que en nuestra maquina personal.

Resultados de los GIFS

A continuacion se muestran los GIFS obtenidos con las diferentes imagenes 

![Haachama](https://user-images.githubusercontent.com/108592635/203215374-0aec35c6-6d7a-42a5-b025-72dbda033303.gif)

Gif de 400x400 pixeles

Como se puede observar los resultados obtenidos fueron muy satisfactorios, y como podemos observar otra vez los tiempos de respuesta fueron favorables para la maquina virtual, Estos tiempos son mas eficientes que nuestra computadora personal por lo tanto podemos decir que esta practica fue muy placentera ademas de que pudimos observar mucho beneficio en utilizar una maquina virtual.


# Conclusion

Como conclusion para este proyecto final, este proyecto final me ayudo mucho a comprender todos los elementos utilizados durante el curso de multiprocesadores, con este proyecto final utilizamos el servicio de maquina virtual en la nube con google lo cual nos permitio correr los programas en la nube sin utilizar nuestro sistema operativo convencional, si bien es cierto que a pesar de tener windows instalado en mi maquina personal , debido a que se utilizo un WSL de linux para correr los programas los resultados no fueron significativamente diferentes, pero lo que si es cierto es que si hubo un cambio en relacion al tiempo de ejecuccion. Los procesadores en la maquina virtual no cuentan con otros programas que corran en segundo plano si no que estos son utilizados especificamente para la accion nesecaria que estemos ejectuando en ese momento. 

Por lo tanto este proyecto final me ayudo mucho y disfrute realizando este proyecto final con el fin de saber utilizar asi como tambien de configurar una maquina virtual para un trabajo en especifico aunque en ocasiones lo he ocupado para realizar otros proyectos, esto me abrio mucho los ojos sobres como una maquina virtual en la nube puede serme de utilidad en el mundo laboral.




