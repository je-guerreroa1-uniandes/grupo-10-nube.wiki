## Objetivo(s)
* Analizar la capacidad de carga de archivos de nuestro sistema al ser desplegado en la nube, haciendo uso de un instance Group y políticas de auto escalado

## Objetivos específicos
* Analizar la respuesta del sistema al someterlo a carga de archivos (5Mib cada uno) por un instante de tiempo
* Analizar el sistema tratando de encontrar la carga máxima que soporta nuestro sistema

## Descripción general 

El sistema bajo pruebas se encuentra distribuido entre 3 máquinas virtuales y un grupo de instancias expuesto a través de un balanceado de carga, administrador con políticas de auto escalado. Un worker asíncrono, comunicadas entre sí por un base de datos y una instancia de redis como cola de mensajes.
Adicional a la entrega anterior se configura una maquina virtual para realizar el manejo de archivos, implementando un servidor NFS. Vinculado a la instancia de la API y el worker para realizar el tratamiento de los archivos.
Teniendo en cuenta esta configuración deseamos verificar como se comporta el sistema al someterlo a carga haciendo uso de la herramienta Jmeter desde una instancia en el mismo segmento de red de las demás VMs.

## Tipos de pruebas a realizar

Las pruebas a realizar estarán orientadas a satisfacer dos escenarios:

* Pruebas de carga, en el primero identificar como se comporta con un número constante de peticiones, evaluando como responde a niveles crecientes de carga.
* Pruebas de capacidad, un segundo escenario en el cual planeamos encontrar cual es el numero máximo de procesos que puede soportar el sistema antes de verse degradado por la acumulación de peticiones.

## Criterios de aceptación

* Para el escenario de carga, se plantea que el sistema esté en condiciones de manejar la carga de varias peticiones con un archivo de 5MB, tratando de garantizar tiempo de respuesta menor a 1500ms con menos del 1% de error en las peticiones

* Para el escenario de capacidad, se plantea encontrar la cantidad de peticiones máxima que soporta el sistema en un minuto. Sometiendo el sistema a un incremento de peticiones de usuario gradual, hasta llegar al punto en el que sistema demore alrededor de 10 minutos (600 segundos), para procesar un archivo.

## Datos de prueba

* Se debe contar con un usuario ya registrado, para acceder al Access token y poder realizar la carga de archivos a la cuenta de dicho usuario.
* Archivos de referencia para las pruebas, con un tamaño de 5MB.
![Snake_River_5mb](https://user-images.githubusercontent.com/98400664/234043402-fa303d01-6efd-4cca-9093-f966e7d6ec21.jpg)

## Iteraciones 

* Para el escenario de carga se va a realizar 3 veces, con el propósito de identificar los datos más significativos a lo largo de las diferentes iteraciones.
* Para el escenario de capacidad se va a realizar un incremento progresivamente de peticiones a una tasa de 200 usuarios por iteración hasta llegar al punto de degradación de la respuesta.

## Configuración del sistema
Información técnica asociada con:
### La descripción de la arquitectura del sistema (a nivel de aplicación y a nivel de infraestructura).

**Sistema bajo pruebas**

Cada una de las máquinas virtuales cuenta con las siguientes especificaciones de infraestructura:

<img width="555" alt="Screenshot 2023-04-24 at 10 32 04 AM" src="https://user-images.githubusercontent.com/98400664/234044786-202e74c0-ec27-42c3-a1e3-cd6f5e98eaf9.png">

Cada una corre con la imagen de un sistema operativo Linux, distribución Ubuntu 18.04 LTS

**Maquina virtual con JMeter**

Se va a realizar el montaje de JMeter en una máquina virtual con las siguientes características de infraestructura:
<img width="544" alt="Screenshot 2023-04-24 at 10 46 23 AM" src="https://user-images.githubusercontent.com/98400664/234049046-e5d764e1-c411-4143-9a4c-1bf53bfaf02e.png">
Con un sistema operativo Ubuntu 18.04 LTS
 
## Herramientas para la prueba

Para nuestro análisis haremos uso de la herramienta JMeter, en una instancia que comparte el mismo segmento de red de las máquinas virtuales que componen nuestro sistema.

## Métricas 

* Tiempo de Respuesta (Response Time): Para el escenario de carga, tomaremos de referencia el tiempo que se demora en responder a las diferentes peticiones realizadas.

* Capacidad de Procesamiento (Throughput): Para el escenario de capacidad, tomaremos de referencia la cantidad de trabajo que puede realizar el sistema en un periodo de tiempo, en este caso por minuto. Buscando el punto en el que se degrada el tiempo de respuesta.

## Resultados


### Escenario 1 - Escenario de carga
**Datos usados para la prueba**

![Screenshot 2023-05-07 at 11 54 39 PM](https://user-images.githubusercontent.com/98400664/236740013-e344fdc6-bfa7-4c89-a7b9-2b4f5b886ad9.png)

Tomando en cuenta 30 peticiones repartidas en 30 segundos, realizando un total de 1 petición por segundo. Permite al sistema mantener la condición de que la latencia en la respuesta sea igual o menos a 1500ms.

**Gráfico de la respuesta**
![Screenshot 2023-05-07 at 11 54 05 PM](https://user-images.githubusercontent.com/98400664/236739992-9c778cfc-0aa4-490d-962b-3f4b9285aa31.png)

**Nota: Se hace notable la mejora de la latencia al utilizar el grupo de auto escalado y el balanceado de carga de 1700ms a 1090ms.**

### Escenario 2 - Escenario de capacidad
**Datos usados para la prueba**

![Screenshot 2023-05-08 at 12 17 10 AM](https://user-images.githubusercontent.com/98400664/236739937-d3e2a5aa-c58e-44e5-bc14-7ae977807ccd.png)

Tomando en cuenta el objetivo en cuanto a la latencia en la respuesta, incrementando la cantidad de peticiones hasta llegar los 10 minutos por archivo. Lo más cercano antes de que el sistema desde de fallar en responder, es realizar 5000 peticiones simultaneas distribuidas en una ventana de 60 segundos. Teniendo una taza de peticiones de 83 peticiones por segundo.

**Gráfico de la respuesta**

![Screenshot 2023-05-08 at 12 08 55 AM](https://user-images.githubusercontent.com/98400664/236739827-0fef8a29-df6f-49d2-8151-18d5530960b8.png)

**Nota: Con la utilización del balanceador de carga y las políticas de auto escalado, a pesar de experimentar un volumen alto de peticiones el modulo de API disminuyo el tiempo de respuesta de 1 minuto a 1,5 segundos**

## Conclusiones

* Al validar el escenario de carga en nuestro sistema con una instancia inicialmente y pasando a una arquitectura con un grupo de auto escalado, balanceando las peticiones entre diferentes nodos de procesamiento. Se disminuye el tiempo de procesamiento de las peticiones. 

* Al incrementar la cantidad de nodos de procesamiento y distribuir la carga a la que se encuentra sometido el sistema. Mejora la capacidad de respuesta del sistema, pasando de un throughput de 290.000 peticiones/minuto a 848.000 peticiones/minuto. Así mismo disminuyendo el tiempo de respuesta notablemente. 
