## Cambios en arquitectura
## Pasos para la creación de las imágenes manualmente

### Database

1. Crear una instancia para las bases de datos, posteriormente se migrará a Cloud SQL:

> <img width="1077" alt="Screenshot 2023-04-23 at 1 17 27 PM" src="https://user-images.githubusercontent.com/98400664/233857646-3e383963-3d14-4154-8600-b3c4c472c491.png">

2. Ingresar a la terminal ssh de la VM
3. Clonar el código del proyecto

> `sudo apt-get update`

> `git clone https://github.com/je-guerreroa1-uniandes/grupo-10-nube.git`

3. Ejecutar el script dentro de la carpeta ./
4. entrar en la carpeta ./docker
5. Ejecutar el script para iniciar el docker compose para las base de datos