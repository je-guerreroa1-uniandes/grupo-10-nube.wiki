## Escenario 1: API Login

![Screenshot 2023-04-19 at 8 46 34 PM](https://user-images.githubusercontent.com/98400664/233236637-8aed9c4c-977a-49aa-8e3e-4975dceeac4e.png)

### Herramienta: Apache benchmark
#### Condiciones

##### Endpoint: http://127.0.0.1:3000/api/auth/login
##### Concurrencia: 100
##### Peticiones: 1000
##### Datos de la prueba: [report.csv](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/files/11279059/report.csv)

### Conclusiones

* Al incrementar el número de llamadas y la concurrencia el servidor comienza a tomar más tiempo en poder responder
* El primer pico de procesamiento se experimenta al 5% de las peticiones luego trata de mantenerse estable, pero al llegar al 80% se comienza demorar más en responder a las peticiones.
* A diferencia del escenario 2, la función que realiza la recuperación del usuario a partir de los datos suministrador, debe realizar diferentes tareas antes de retornar la respuesta. Tales como generar el token y recuperar la información correspondiente. Siendo más difícil de computar que el escenario 2.

## Escenario 2: API Tareas por usuario

![Screenshot 2023-04-19 at 8 48 57 PM](https://user-images.githubusercontent.com/98400664/233236957-1a2bcb08-3218-401a-a199-4c622ad668c3.png)

### Herramienta: Apache benchmark
#### Condiciones

##### Endpoint: http://127.0.0.1:3000/api/tasks\?max\=3\&order\=1
##### Concurrencia: 100
##### Peticiones: 1000
##### Datos de la prueba: [report.csv](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/files/11279065/report.csv)

### Conclusiones

* Al incrementar el número de llamadas y la concurrencia el servidor incrementan el tiempo en que toma en procesar las peticiones.
* El primer pico de procesamiento se experimenta al 5% de las peticiones luego trata de mantenerse estable, pero al llegar al 90% se comienza demorar más en responder a las peticiones.
* A lo largo de la prueba el servidor trata de mantener un aumento lineal sobre las peticiones, entre el 5% y el 87%. Después de este punto de comienza a degradar el tiempo de respuesta. 
* A diferencia del escenario 1, la cantidad de cálculos realizados sobre la información solicitada es menor. En este caso solo filtrar la información de las tareas de un usuario. Siendo menos complejo de computar que el escenario 1.