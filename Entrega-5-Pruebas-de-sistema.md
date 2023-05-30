## Objetivo(s)
* Conocer las consideraciones técnicas que deben ser tenidas en cuenta para desplegar una aplicación web sobre la infraestructura de un proveedor PaaS público.
* Identificar las estrategias utilizadas por proveedores PaaS como Google App Engine para desplegar código e iniciar los servidores (web y workers) o Google Cloud Run.
* Utilizar un sistema escalable de paso de mensajes entre el servidor web y el worker como es el caso Cloud Pub/Sub.
* Utilizar un sistema de bases de datos SQL que esté diseñado para soportar muchos accesos de lectura de manera concurrente.
* Ejecutar pruebas de estrés de la aplicación tanto para los servidores web como para los procesos que ejecutan trabajos en batch (workers).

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


## Iteraciones 


## Configuración del sistema

### La descripción de la arquitectura del sistema (a nivel de aplicación y a nivel de infraestructura).

**Sistema bajo pruebas**


**Maquina virtual con JMeter**


 
## Herramientas para la prueba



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

