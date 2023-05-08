## Objetivos

* Conocer las consideraciones técnicas que deben ser tenidas en cuenta para escalar la capa web de una aplicación sobre la infraestructura de un proveedor IaaS público.
* Implementar políticas de autoscaling que permitan que los servidores web (API REST) de la aplicación puedan escalar automáticamente (autoscaling + servicio de monitoreo).
* Utilizar un balanceador de carga que distribuya la carga entre los diferentes servidores web de la aplicación.
* Configurar, implementar y utilizar el sistema de almacenamiento de objetos para cumplir con los requerimientos de almacenamiento de una aplicación Web escalable.
* Ejecutar pruebas de estrés de la aplicación en los servidores web.

## Cambios en arquitectura

![DespliegueAutoEscaladoAPI](https://user-images.githubusercontent.com/98400664/236744096-cd9a958a-1463-496e-abcb-6be33a206bab.jpg)

## Adición de script para comenzar la VM desde la creación de la instancia.

```
#!/bin/bash

# clone repository
cd /home/ubuntu
git clone https://github.com/je-guerreroa1-uniandes/grupo-10-nube.git

# run setup machine script
chmod +x ./grupo-10-nube/servers/scripts/entrega1/setup-machine.sh
./grupo-10-nube/servers/scripts/entrega1/setup-machine.sh

# run setup nfs
chmod +x ./grupo-10-nube/servers/scripts/entrega2/setup-nfs-client.sh
./grupo-10-nube/servers/scripts/entrega2/setup-nfs-client.sh

# start API
chmod +x ./grupo-10-nube/docker/start-api.sh
cd ./grupo-10-nube/docker
./start-api.sh

# create and start docker-compose-api service
sudo tee /etc/systemd/system/docker-compose-api.service > /dev/null <<EOF
[Unit]
Description=Docker Compose for API
Requires=docker.service
After=docker.service

[Service]
Restart=always
User=ubuntu
WorkingDirectory=/home/ubuntu/grupo-10-nube/docker
ExecStart=/usr/bin/sudo /usr/bin/docker compose --file /home/ubuntu/grupo-10-nube/docker/docker-compose.api.dev.yml up -d --build --remove-orphans
ExecStop=/usr/bin/sudo /usr/bin/docker compose --file /home/ubuntu/grupo-10-nube/docker/docker-compose.api.dev.yml down

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable docker-compose-api.service
sudo systemctl start docker-compose-api.service
sudo systemctl status docker-compose-api.service
```

Al completar la ejecución de este script, se configura la instancia VM del API para iniciar con el servicio del contenedor de Docker funcional al encender o replicar esta instancia.

## Creación de instancia como plantilla

Luego de tener nuestra instancia API funcionando y actualizada con el servicio para iniciar Docker al encender la instancia.
![Screenshot 2023-05-07 at 6 52 13 PM](https://user-images.githubusercontent.com/98400664/236745263-8506c83e-26d9-4667-9aec-c7fc27e8

![Screenshot 2023-05-07 at 9 44 17 PM](https://user-images.githubusercontent.com/98400664/236746125-fa9fb5e3-6ae8-4c4a-94c5-c2b55b1e28af.png)

## Creación de instance template

![Screenshot 2023-05-07 at 9 50 35 PM](https://user-images.githubusercontent.com/98400664/236746260-0a749e69-c392-4727-a28c-541c05e273e4.png)

Se crea la imagen que servirá de plantilla para el instance Group.

![Screenshot 2023-05-07 at 9 56 53 PM](https://user-images.githubusercontent.com/98400664/236746552-e4ccf95e-870b-4e37-965d-0e9fc5659811.png)

## Creación de instance Group

![Screenshot 2023-05-07 at 10 39 45 PM](https://user-images.githubusercontent.com/98400664/236746698-4eea4ec3-5bb2-4341-84fb-c2a89efb4909.png)

### Configuración de política de auto escalado

En nuestro caso definimos un porcentaje de utilización del procesador del 60%

![Screenshot 2023-05-07 at 10 40 08 PM](https://user-images.githubusercontent.com/98400664/236747148-751e5941-d84f-4b8a-9673-574e104a70b8.png)

El tiempo de espera para lanzar una nueva instancia en el grupo de auto escalado de 60 segundos

![Screenshot 2023-05-07 at 10 40 54 PM](https://user-images.githubusercontent.com/98400664/236747583-93c8be8b-7fae-40f5-bee5-9009d9226670.png)

Definimos un health check para validar el estado de las instancias para validar el estado de las instancias en el grupo de instancias

![Screenshot 2023-05-07 at 10 41 00 PM](https://user-images.githubusercontent.com/98400664/236747895-bff3cafe-35cb-4bd9-b87f-b67e04c17f3c.png)

![Screenshot 2023-05-07 at 10 42 46 PM](https://user-images.githubusercontent.com/98400664/236748518-b52f04c3-0695-4474-903e-6d04e466d689.png)

Definimos el tiempo que toma una instancia en levantarse

![Screenshot 2023-05-07 at 10 41 11 PM](https://user-images.githubusercontent.com/98400664/236748090-4acc9d0a-1b16-4ce6-ab25-5f4b7d186b3b.png)

Completando el proceso tenemos grupo de instancias configurados con el template que creamos previamente tomando de base la vm de la API

![Screenshot 2023-05-07 at 10 42 31 PM](https://user-images.githubusercontent.com/98400664/236748153-8188e2ef-0826-4e1b-8874-07b7d0b7e3b9.png)

Debemos esperar a que se complete el proceso de inicialización de la primera instancia del grupo de auto escalado.

![Screenshot 2023-05-07 at 10 42 57 PM](https://user-images.githubusercontent.com/98400664/236748558-81ca23e2-8ec5-451b-9764-e1f48b5dcc3b.png)

## Creación de balanceador de carga

![Screenshot 2023-05-07 at 10 49 52 PM](https://user-images.githubusercontent.com/98400664/236748796-ece85175-c141-4b25-bf15-7f871735e52d.png)

![Screenshot 2023-05-07 at 10 50 08 PM](https://user-images.githubusercontent.com/98400664/236748919-87733f76-840d-46f3-8a3c-edc5ad6b38c5.png)

![Screenshot 2023-05-07 at 10 50 56 PM](https://user-images.githubusercontent.com/98400664/236749005-f6ab5070-c730-4a06-b055-6dac8031dc19.png)

![Screenshot 2023-05-07 at 10 51 52 PM](https://user-images.githubusercontent.com/98400664/236749090-fa46d0ff-3383-4087-ad8c-3ceb73de3e44.png)

![Screenshot 2023-05-07 at 10 55 34 PM](https://user-images.githubusercontent.com/98400664/236749142-aa44c14a-a1f3-403a-9068-9f746b9db214.png)

Luego de realizar la configuración referenciando al grupo de instancias creado en el paso anterior, el balanceador de carga comenzará a enlutar a las instancias en el grupo de auto escalado.

