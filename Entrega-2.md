## Cambios en arquitectura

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

> `sudo nano /etc/exports`

7. Reiniciar servicio de NFS como servidor

> `sudo systemctl restart nfs-kernel-server`

## Configuración NFS cliente

1. Ingresar a la terminal ssh de la VM

> <img width="849" alt="Screenshot 2023-04-23 at 1 28 16 PM" src="https://user-images.githubusercontent.com/98400664/233858160-5f0bd680-5d34-42c2-911d-6df3c9f79029.png">

2. Instalar el paquete para habilitar la NFS como cliente en la VM

> `sudo apt-get update`

> `sudo apt install nfs-common`

## Pasos para la creación de las imágenes manualmente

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
