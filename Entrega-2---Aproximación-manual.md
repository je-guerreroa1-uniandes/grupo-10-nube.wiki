## Objetivos

* Conocer cómo se realiza el despliegue de aplicaciones Web sobre servidores virtuales que son ejecutados en un proveedor IaaS público. 
* Configurar máquinas virtuales (instancias) utilizando Compute Engine de GCP, con el fin de ejecutar una aplicación web tradicional en los servicios de la nube pública de Google.  
* Configurar y utilizar un servicio de base de datos auto-administrado por un proveedor IaaS público como es el caso del servicio Cloud SQL disponible en GCP. 
* Diseñar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. 
* Ejecutar las pruebas de estrés que permitan dimensionar la capacidad de una aplicación y su infraestructura de soporte con base al plan de pruebas. 

## Cambios en arquitectura

![DiagramaDespliegueEntrega2](https://user-images.githubusercontent.com/98400664/233864916-d4a0e7cf-5068-41d4-b403-10098c951aef.jpg)

## Direcciones IP para las instancias

<img width="1656" alt="Screenshot 2023-04-23 at 1 22 58 PM" src="https://user-images.githubusercontent.com/98400664/233857924-7de2677d-e550-43e6-8393-efad0e0e152c.png">

> **Nota: Tener en cuenta la reserva de direcciones para evitar que se modifiquen dinámicamente al reiniciar las VMs**

## Instancias configuradas al final de esta guía

<img width="508" alt="Screenshot 2023-04-23 at 1 33 33 PM" src="https://user-images.githubusercontent.com/98400664/233858378-4182a3a9-6105-4318-8be4-8b806367fe0c.png">

## Configuración NFS servidor

1. Crear una instancia para las bases de datos, posteriormente se migrará a Cloud SQL:

> <img width="1077" alt="Screenshot 2023-04-23 at 1 17 27 PM" src="https://user-images.githubusercontent.com/98400664/233857646-3e383963-3d14-4154-8600-b3c4c472c491.png">

2. Ingresar a la terminal ssh de la VM

> <img width="849" alt="Screenshot 2023-04-23 at 1 28 16 PM" src="https://user-images.githubusercontent.com/98400664/233858160-5f0bd680-5d34-42c2-911d-6df3c9f79029.png">

3. Instalar el paquete para habilitar el servidor NFS en la VM

> `sudo apt-get update`

> `sudo apt install nfs-kernel-server`

4. Crear la carpeta que se va a compartir por parte de la NFS

> `sudo mkdir /var/nfs/general -p`

5. Configuration de acceso a la carpeta para los cliente del NFS, se otorga acceso root al ser tareas realizadas dentro de la misma granja de servidores

> `sudo chown nobody:nogroup /var/nfs/general`

6. Exponer carpetas creadas

Se debe ejecutar el comando `sudo nano /etc/exports` para ingresar las direcciones que tendrán acceso a la NFS

<img width="738" alt="Screenshot 2023-04-23 at 3 12 04 PM" src="https://user-images.githubusercontent.com/98400664/233863384-efc5f96f-73a9-496a-a7a2-58a4b0efd15e.png">


7. Reiniciar servicio de NFS como servidor

> `sudo systemctl restart nfs-kernel-server`

8. Comando para validar el acceso a las carpetas compartidas

> `sudo exportfs`

<img width="338" alt="Screenshot 2023-04-23 at 3 13 51 PM" src="https://user-images.githubusercontent.com/98400664/233863426-93a104d9-1714-40f0-8ae3-f8675c18a294.png">


## Configuración NFS cliente

> **Nota: Tener en cuenta la dirección IP reservada para la NFS, para evitar problemas de conexión **

1. Ingresar a la terminal ssh de la VM

> <img width="849" alt="Screenshot 2023-04-23 at 1 28 16 PM" src="https://user-images.githubusercontent.com/98400664/233858160-5f0bd680-5d34-42c2-911d-6df3c9f79029.png">

2. Instalar el paquete para habilitar la NFS como cliente en la VM

> `sudo apt-get update`

> `sudo apt install nfs-common`

3. Crear la carpeta que apuntara a la carpeta en la NFS

> `sudo mkdir -p /nfs/general`

4. Montar en la carpeta creada la referencia a la carpeta compartida en la NFS

> `sudo mount 10.128.0.3:/var/nfs/general /nfs/general`

5. Haciendo uso del comando `du -sh /nfs/general` se puede validar el estado de la carpeta vinculada a la NFS

<img width="380" alt="Screenshot 2023-04-23 at 3 18 22 PM" src="https://user-images.githubusercontent.com/98400664/233863686-00267a62-3c96-477b-a91e-3bdf9d912c99.png">

6. Agregar la sentencia para montar la carpeta NFS editando el archivo

> `sudo nano /etc/fstab`

<img width="831" alt="Screenshot 2023-04-23 at 3 31 42 PM" src="https://user-images.githubusercontent.com/98400664/233864639-c69a5e66-c2bf-413b-9941-d94344ed34fb.png">

> ** Nota: En caso de tener problemas de conectividad con el servidor NFS se puede modificar el parámetro actimeo para aumentar la cache de los archivos en la NFS **

## Pasos para la creación de las imágenes manualmente

### Consideraciones para garantizar la conexión entre instancias

1. Actualizar la configuración para conectar con bases de datos del lado del API

> **Nota: Teniendo en cuenta las direcciones IP para la instancia de base de datos y el puerto de acceso **

![Screenshot 2023-04-23 at 3 23 47 PM](https://user-images.githubusercontent.com/98400664/233864087-230edd0d-e4d1-4077-99ad-09fbf224cb9a.png)

2. Actualizar la configuración para conectar con base de datos del lado del worker

> **Nota: Teniendo en cuenta las direcciones IP para la instancia de base de datos y el puerto de acceso **

![Screenshot 2023-04-23 at 3 25 44 PM](https://user-images.githubusercontent.com/98400664/233864206-eaf162d5-a770-4556-bce0-48e713e31261.png)

### Bases de datos

1. Crear una instancia para las bases de datos, posteriormente se migrará a Cloud SQL:

> <img width="1077" alt="Screenshot 2023-04-23 at 1 17 27 PM" src="https://user-images.githubusercontent.com/98400664/233857646-3e383963-3d14-4154-8600-b3c4c472c491.png">

2. Ingresar a la terminal ssh de la VM

> <img width="849" alt="Screenshot 2023-04-23 at 1 28 16 PM" src="https://user-images.githubusercontent.com/98400664/233858160-5f0bd680-5d34-42c2-911d-6df3c9f79029.png">

3. Clonar el código del proyecto

> `sudo apt-get update`

> `git clone https://github.com/je-guerreroa1-uniandes/grupo-10-nube.git`

3. Ejecutar el script para realizar la configuración inicial de la VM:

> `cd grupo-10-nube/`

> `sudo sh ./server/scripts/entrega1/setup-machine.sh `

4. entrar en la carpeta ./docker

> `cd ./docker`

5. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-db.sh`

### Para detener aplicaciones en docker

1. entrar en la carpeta ./docker

> `cd ./docker`

2. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-db.sh`

## API

1. Crear una instancia para las bases de datos, posteriormente se migrará a Cloud SQL:

> <img width="1077" alt="Screenshot 2023-04-23 at 1 17 27 PM" src="https://user-images.githubusercontent.com/98400664/233857646-3e383963-3d14-4154-8600-b3c4c472c491.png">

2. Ingresar a la terminal ssh de la VM
3. Clonar el código del proyecto

> `sudo apt-get update`

> `git clone https://github.com/je-guerreroa1-uniandes/grupo-10-nube.git`

3. Ejecutar el script para realizar la configuración inicial de la VM:

> `cd grupo-10-nube/`

> `sudo sh ./server/scripts/entrega1/setup-machine.sh `

4. Realizar la configuración de la NFS, si no se ha realizado previamente

5. entrar en la carpeta ./docker

> `cd ./docker`

6. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-api.sh`

### Para detener aplicaciones en docker

1. entrar en la carpeta ./docker

> `cd ./docker`

2. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-api.sh`

## Worker asíncrono

1. Crear una instancia para las bases de datos, posteriormente se migrará a Cloud SQL:

> <img width="1077" alt="Screenshot 2023-04-23 at 1 17 27 PM" src="https://user-images.githubusercontent.com/98400664/233857646-3e383963-3d14-4154-8600-b3c4c472c491.png">

2. Ingresar a la terminal ssh de la VM
3. Clonar el código del proyecto

> `sudo apt-get update`

> `git clone https://github.com/je-guerreroa1-uniandes/grupo-10-nube.git`

3. Ejecutar el script para realizar la configuración inicial de la VM:

> `cd grupo-10-nube/`

> `sudo sh ./server/scripts/entrega1/setup-machine.sh `

4. Realizar la configuración de la NFS, si no se ha realizado previamente

5. entrar en la carpeta ./docker

> `cd ./docker`

6. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-jobs.sh`

### Para detener aplicaciones en docker

1. entrar en la carpeta ./docker

> `cd ./docker`

2. Ejecutar el script para iniciar el docker compose para las base de datos

> `sudo sh ./start-jobs.sh`

**Video de Exposición**

En el siguiente [link](https://user-images.githubusercontent.com/111321588/233901879-e156d12a-37c8-4786-89fd-81e6ed13cfc2.mp4) adjuntamos el video de la exposición del proyecto