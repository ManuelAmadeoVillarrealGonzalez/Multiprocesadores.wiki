# Introduccion
Para esta actividada se recurrira a la libreria OpenMP para poder hacer el procesamiento de imagenes en formato bmp y hacer el efecto de blur en una imagen con un kernel definido por el usuario.

# Desarrollo
Usando dos diferentes imágenes (<700 pixeles por lado y >2000 pixeles por lado) realizar el efecto de desenfoque y rotación de la imagen.

El codigo seria el siguiente:

```ruby
#include <stdio.h>
#include <stdlib.h>
#include<omp.h>
#define NUM_THREADS 1

int main()
{
    FILE *image, *outputImage, *lecturas;
    const double startTime = omp_get_wtime();
    omp_set_num_threads(NUM_THREADS);
    printf("Numero de THREADS: %d. \n", NUM_THREADS); 

    image = fopen("Haachama.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("tst.bmp","wb");    //Imagen transformada
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char* ptr;
    int avgB = 0, avgG = 0, avgR = 0;
    int ile = 0;

    unsigned char xx[54];
    int cuenta = 0;
    for(int i=0; i<54; i++) {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);

    ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));

    while(!feof(image)){
        b = fgetc(image);
        g = fgetc(image);
        r = fgetc(image);
        
        unsigned char pixel = 0.21*r+0.72*g+0.07*b;

        ptr[cuenta]= pixel; //b
        ptr[cuenta+1] = pixel; //g
        ptr[cuenta+2] = pixel; //r
        cuenta++;
    }
    //-------------------------blur
    #pragma omp parallel
    {
        #pragma omp for nowait

            for(int xx = ancho; xx >= 0; xx--){
                for(int yy = 0; yy < alto; yy++){
                    avgB = avgG = avgR = 0;
                    ile = 0;

                    for(int x = xx ;x >= 0 &&  x > xx-7 ; x--){
                        for(int y = yy; y < alto && y < yy + 7; y++){
                            avgB += ptr[(x) * alto + (y) ];
                            avgG += ptr[(x) * alto + (y) + 1];
                            avgR += ptr[(x) * alto + (y) + 2];
                            ile++;
                        }
                    }
                    avgB = avgB / ile;
                    avgG = avgG / ile;
                    avgR = avgR / ile;

                    fputc(ptr[(xx) * alto + (yy) ] = avgB, outputImage);
                    fputc(ptr[(xx) * alto + (yy) + 1] = avgG, outputImage);
                    fputc(ptr[(xx) * alto + (yy) + 2] = avgR, outputImage);

                }
            }
        free(ptr);
        fclose(image);
        fclose(outputImage);
    }

    /*for (int i = 0; i < alto; i++) {
        for (int j = 0; j < ancho; j++) {
            fputc(ptr[(i) * ancho + (j) ], outputImage);
            fputc(ptr[(i) * ancho + (j)  + 1], outputImage);
            fputc(ptr[(i) * ancho + (j)  + 2], outputImage);
        }
    }*/

    /*for (int i = 0; i < (alto * ancho); ++i)
    {
        fputc(ptr[i], outputImage);
        fputc(ptr[i + 1], outputImage);
        fputc(ptr[i + 2], outputImage);
    }*/

    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n", (endTime - startTime));
    
}

```

Gracias a este codigo que se realizo para la actividad 2.2 de multiprocesadores , con este codigo se puede realizar el efecto blurring a cada una de las imagenes obtenidas para posteriormente realizar un gif utilizando cada una de estas imagenes, y hacer la rotacion de la imagen.

# Resultados

Lo primero que obtendremos sera el tamaño de la imagen , en esta ocasion utilizaremos 2 imagenes una de 400x400 pixeles y una imagen de 2000x2000. Las imagenes son las siguientes:

Imagen 400x400
![sodapdf-converted](https://user-images.githubusercontent.com/108592635/200095065-f862c135-7dcd-4c41-8270-fa2538d8f948.jpg)

Imagen 2000x2000
![one-piece-burning-blood-button-01ajpg-b6a236](https://user-images.githubusercontent.com/108592635/200095037-ccd6055b-b812-47ca-9d09-078ce60009d0.jpg)

Una vez con estas imagenes procederemos a mostrar los resultados obtenidos para cada una de las imagenes.



Como se puede observar los resultados fueron buenos y los esperados que nos regresara dicho programa, esto nos ayuda bastante debido a que el procesamiento de imagenes es uno de los temas mas utilizados en la industria y que estan en crecimiento en el arte,cine y television.

# Conclusion

Como conclusion hacer uso de la libreria OpenMP nos ayuda muchisimo para realizar las tareas solicitadas , y las imagenes pueden ser procesadas de manera mas rapida y eficiente.
