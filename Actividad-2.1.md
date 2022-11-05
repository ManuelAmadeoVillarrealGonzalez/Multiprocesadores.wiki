# Introduccion
Para esta actividada se recurrira a la libreria OpenMP para poder hacer el procesamiento de imagenes en formato bmp

# Desarrollo
Desarrollar un programa en c que a través de threads permita cambiar una imagen a color en escala de grises además de a)invertir con respecto a la horizontal y b) vertical de la imagen.

El codigo seria el siguiente:

```ruby
#include <stdio.h>
#include <stdlib.h>
#include<omp.h>
#define NUM_THREADS 2
FILE *image, *imageGray, *lecturas,*imageFlipHorizontal,*imageFlipVertical;

unsigned char r, g, b;               //Pixel
unsigned char* ptr,* ptr1;
int cuenta = 0;

void RGBtoGray(FILE *image,long ancho,long alto);
void FlipHorizontal(FILE *image,long ancho,long alto);
void FlipVertical(FILE *image,long ancho,long alto);

int main()
{
    const double startTime = omp_get_wtime();
    omp_set_num_threads(NUM_THREADS);
    printf("Numero de THREADS: %d. \n", NUM_THREADS); 

    image = fopen("Haachama.bmp","rb");          //Imagen original a transformar
    imageGray = fopen("ImageGray.bmp","wb");    //Imagen transformada en escala de grises
    imageFlipHorizontal=fopen("ImageHorizontal.bmp","wb");
    imageFlipVertical=fopen("ImageVertical.bmp","wb");

    long ancho;
    long alto;
    int avgB = 0, avgG = 0, avgR = 0;
    int ile = 0;


    unsigned char xx[54];

    for(int i=0; i<54; i++) {
        xx[i] = fgetc(image);
        fputc(xx[i], imageGray);   
        fputc(xx[i], imageFlipHorizontal);
        fputc(xx[i], imageFlipVertical);//Copia cabecera a nuevas imagenes
    }


    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);

    (void)RGBtoGray(image,alto,ancho);
    (void)FlipVertical(image,alto,ancho);
    (void)FlipHorizontal(image,alto,ancho);

    free(ptr);
    fclose(image);
    fclose(imageGray);
    fclose(imageFlipVertical);   

    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n", (endTime - startTime));
    
}

void RGBtoGray(FILE *image,long ancho,long alto){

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
    
    for(int xx = 0; xx < ancho; xx++){
        for(int yy = 0; yy < alto; yy++){
            fputc(ptr[(xx) * ancho + (yy) ], imageGray);
            fputc(ptr[(xx) * ancho + (yy) + 1], imageGray);
            fputc(ptr[(xx) * ancho + (yy) + 2], imageGray);
        }
    }
}

void FlipVertical(FILE *image,long ancho,long alto){


//"x" van a ser mis columnas, "y" las filas
    for(int xx = alto; xx > 0; xx--){
        for(int yy = ancho; yy > 0; yy--){
            fputc(ptr[(xx) * ancho + (yy) ], imageFlipVertical);
            fputc(ptr[(xx) * ancho + (yy) + 1], imageFlipVertical);
            fputc(ptr[(xx) * ancho + (yy) + 2], imageFlipVertical);
        }
    }

}

void FlipHorizontal(FILE *image,long ancho,long alto){

//"x" van a ser mis columnas, "y" las filas
    for(int xx = 0; xx < ancho; xx++){
        for(int yy = 0; yy < alto; yy++){
            fputc(ptr[(yy) * ancho + (xx) ], imageFlipHorizontal);
            fputc(ptr[(yy) * ancho + (xx) + 1], imageFlipHorizontal);
            fputc(ptr[(yy) * ancho + (xx) + 2], imageFlipHorizontal);
        }
    }

}
```

Gracias a este codigo que se realizo para la actividad 2.1 de multiprocesadores , con las funciones definidas por el usuario podemos hacer la rotacion de las imagenes con cada una de las funciones que podemos observar en nuestro codigo, es importante notar que cada una de las funciones nos entrega una imagen diferente siendo imageGray la imagen a escala de grises, imageFlipHorizontal la imagen rotada de manera horizontal y imageFlipVertical la imagen rotada de manera vertical.

# Resultados

Lo primero que obtendremos sera el tamaño de la imagen , en esta ocasion utilizaremos 2 imagenes una de 400x400 pixeles y una imagen de 2000x2000. Las imagenes son las siguientes:

Imagen 400x400
![sodapdf-converted](https://user-images.githubusercontent.com/108592635/200095065-f862c135-7dcd-4c41-8270-fa2538d8f948.jpg)

Imagen 2000x2000
![one-piece-burning-blood-button-01ajpg-b6a236](https://user-images.githubusercontent.com/108592635/200095037-ccd6055b-b812-47ca-9d09-078ce60009d0.jpg)

Una vez con estas imagenes procederemos a mostrar los resultados obtenidos para cada una de las imagenes.
Imagen 400x400 a escala de grises
![sodapdf-converted (1)](https://user-images.githubusercontent.com/108592635/200095168-1f3d0e62-62ed-4a6b-9f64-d617b4980f74.jpg)

Imagen 400x400 rotacion horizontal
![sodapdf-converted (2)](https://user-images.githubusercontent.com/108592635/200095171-ddd2bf0c-06ea-47bb-a38b-9771a6d30794.jpg)

Imagen 400x400 rotacion vertical
![sodapdf-converted (3)](https://user-images.githubusercontent.com/108592635/200095174-75f23178-9e5e-4bd8-840c-3fa0cc609800.jpg)


Imagen 2000x2000 a escala de grises
![image](https://user-images.githubusercontent.com/108592635/200095569-63f7d102-04f4-4af2-a1d0-e2a1502c4fed.jpg)

Imagen 2000x2000 rotacion vertical
![OnepieceVertical](https://user-images.githubusercontent.com/108592635/200095552-971ecd85-5109-4020-97e7-ba56d7e4f671.JPG)

Como se puede observar los resultados fueron buenos y los esperados que nos regresara dicho programa, esto nos ayuda bastante debido a que el procesamiento de imagenes es uno de los temas mas utilizados en la industria y que estan en crecimiento en el arte,cine y television.

# Conclusion

Como conclusion hacer uso de la libreria OpenMP nos ayuda muchisimo para realizar las tareas solicitadas , y las imagenes pueden ser procesadas de manera mas rapida y eficiente.
