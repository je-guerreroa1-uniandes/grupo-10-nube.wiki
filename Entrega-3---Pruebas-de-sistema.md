## Objetivo(s)
* Analizar la capacidad de carga de archivos de nuestro sistema al ser desplegado en la nube

## Objetivos específicos
* Analizar la respuesta del sistema al someterlo a carga de archivos (5Mib cada uno) por un instante de tiempo
* Analizar el sistema tratando de encontrar la carga máxima que soporta nuestro sistema

## Descripción general 

El sistema bajo pruebas se encuentra distribuido entre 4 máquinas virtuales, principalmente una expuesta a través de un API Gateway. Un worker asíncrono, comunicadas entre sí por un base de datos y una instancia de redis como cola de mensajes.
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


**Gráfico de la respuesta**


### Escenario 2 - Escenario de capacidad
**Datos usados para la prueba**




**Gráfico de la respuesta**


## Conclusiones

