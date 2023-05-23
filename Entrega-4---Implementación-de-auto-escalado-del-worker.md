## Objetivos

* Conocer las consideraciones técnicas que deben ser tenidas en cuenta para escalar una aplicación Web sobre la infraestructura de un proveedor IaaS público.
* Definir una estrategia de despliegue de código y de inicio de los servidores (web y workers) para que los servidores de la aplicación puedan ser desplegados y escalados bajo demanda (sin que el administrador despliegue manualmente).
* Implementar políticas de autoscaling que permitan que los servidores web de la aplicación puedan escalar automáticamente (autoscaling + monitorización).
* Implementar políticas de autoscaling que permitan que los procesos en batch (workers) puedan escalar automáticamente (autoscaling + monitorización).
* Utilizar un balanceador de carga que distribuya la carga entre los diferentes servidores Web de la aplicación.
* Utilizar un sistema escalable de paso de mensajes entre los servidores Web y los workers como es el caso de las colas.
* Ejecutar pruebas de estrés de la aplicación tanto para los servidores web como para los procesos que ejecutan trabajos en batch (workers).

## Cambios en arquitectura

### Migración de VMs a servicios de google

![DiagramasDespliegueServiciosGoogle](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/bcfcf9f7-8739-40ee-994d-d634e59a1642)

> Se realiza el reemplazo de los servicios de pila de mensajes, base de datos y manejo de archivos a servicios de google propiamente. 

### Diagrama de despliegue para escalado de worker

![DiagramasAutoscalingWorker](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/057c87dc-2d46-43e7-acd8-3f2fb0648060)

## Configuración de autoescalado para capa web

[Auto escalado para capa web](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/wiki/Entrega-3-Implementación-de-auto-escalado-de-capa-API)

## Configuración de autoescalado para cap worker

## Template instance para el worker

<img width="567" alt="Screenshot 2023-05-21 at 8 19 05 PM" src="https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/e745d68a-67a1-449f-a5b8-5220113d9ae6">

<img width="722" alt="Screenshot 2023-05-21 at 8 24 31 PM" src="https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/cd08dddd-a318-4a38-bbda-9b29ecf7517b">


## Creación de instance group

![Screenshot 2023-05-22 at 9 01 41 AM](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/f17d5816-5ff3-497a-9a13-f8122bb167fa)

![Screenshot 2023-05-22 at 9 11 45 AM](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/b87b6de1-6007-468d-8ce1-e2f7326ed0e2)

![Screenshot 2023-05-22 at 9 13 04 AM](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/c90d0dfc-ee14-409e-9418-cca06740fd1b)


![Screenshot 2023-05-22 at 9 14 52 AM](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/47215308-7061-4718-a927-cd4e1c26d2ec)


## Configuración de política de autoescalado

![Screenshot 2023-05-22 at 9 01 41 AM](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/assets/98400664/43a7f294-e697-4626-a4b4-4223cf7ceee6)



