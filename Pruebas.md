## Entrega 1

### Escenario 1: API Login

![Screenshot 2023-04-19 at 8 46 34 PM](https://user-images.githubusercontent.com/98400664/233236637-8aed9c4c-977a-49aa-8e3e-4975dceeac4e.png)

[report.csv](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/files/11279059/report.csv)

ab 
-n 1000 
-c 100 
-p ./test_data.json 
-e report.csv 
-T application/json 
-rk http://127.0.0.1:3000/api/auth/login

### Escenario 2: API Tareas por usuario

![Screenshot 2023-04-19 at 8 48 57 PM](https://user-images.githubusercontent.com/98400664/233236957-1a2bcb08-3218-401a-a199-4c622ad668c3.png)

[report.csv](https://github.com/je-guerreroa1-uniandes/grupo-10-nube/files/11279065/report.csv)

ab 
-n 1000 
-c 100 
-H 'Authorization: Token eyCs' 
-e report.csv 
-T application/json 
-rk http://127.0.0.1:3000/api/tasks\?max\=3\&order\=1
