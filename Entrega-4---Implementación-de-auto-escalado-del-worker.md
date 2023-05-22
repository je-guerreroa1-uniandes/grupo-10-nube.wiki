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

## Creación de instance group

## Configuración de política de autoescalado
