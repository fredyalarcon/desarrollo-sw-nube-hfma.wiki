# Escenario y Pruebas de Estrés API REST y Batch

## Plan de pruebas 

### Objetivo
Evaluar la capacidad y la estabilidad de la aplicación de conversión de videos en situaciones de alta carga con las modificaciones que se realizan utilizando funcionalidad propias de la nube.  

### Objetivos específicos

* Determinar la cantidad máxima de usuarios, solicitudes o tareas de conversión que la aplicación puede manejar antes de que se produzcan problemas de rendimiento o errores.  

* Determinar la capacidad del sistema de colas para gestionar tareas en lotes. 

* Determinar la cantidad máxima de solicitudes de tareas de conversión concurrentes por segundos para el API. 

### Descripción general

Se va a probar el end point más importante del API que es la creación de tareas y carga de archivos a convertir, además se realizaran pruebas al proceso de conversión que sucede en el worker a través del consumo de la cola. Para ello se realizarán evaluaciones de rendimiento mediante métricas de solicitudes por segundo, tiempo por solicitud, tiempo promedio en atender una solicitud en grupo y tiempo promedio en atender una sola petición, por otro lado, validaremos el porcentaje de utilización de los recursos de cómputo. 

### Tipos de pruebas

**Pruebas de capacidad:** Determinar el número de usuarios y transacciones que soporta el API en el proceso de creación de creación de tareas, además determinar el número de usuario y transacciones que soporta el worker para el proceso de conversión de archivos. 

### Datos de prueba.  

Vídeo mp4 de 1,30 MB. 

`{ `
    `"username": "fredy", `
    `"password": "Fredy123!" `
`} `

`{ `
    `"username": "camilo", `
    `"password": "Camilo123!" `
`} `
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/7c371f73-bdc1-4eb6-87b7-afa922d060a9)
 
### Iteraciones

_Inicial:_ 50 peticiones para 5 usuarios concurrentes. Que se irá incrementando de 10 en 10 peticiones manteniendo 5 usuarios. Luego de encontrar los valores máximos de capacidad se ejecutarán 3 pruebas repitiendo el proceso con el fin de evitar casos anómalos.  

### Configuración del sistema

Información técnica asociada con: 
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/216e14e0-9fef-4fe3-86ea-bad4dc58091e)

Podrán encontrar información completa de la arquitectura en el siguiente enlace. [aqui](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/wiki/Proyecto-Entrega-3)

- Cada maquina virtual es del tipo [e2-small](https://gcloud-compute.com/e2-small.html) (2 vCPU, 2 GB de RAM y 10 GM de almacenamiento) 

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/123336163/180a4a89-bbc7-4ec6-b59b-2ee09124ae6f)
 
- Base de datos en Cloud SQL (MySQL 8.0) 1 vCPU y 10 GB de almacenamiento

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/123336163/734125c0-7292-42fc-8bb5-d2ba15cf90c9)

### Herramientas para la prueba

* **Apache JMeter Version 5.6.2:**: es una herramienta de código abierto desarrollada por la Apache Software Foundation y se utiliza principalmente para probar el rendimiento de aplicaciones web y servicios. 

* **Aplication performance management (APM) TOP Versión 4.0.4 y HTOP Versión 3.2.2.:**Herramienta para identificar el nivel de utilización de la infraestructura que soporta la aplicación como porcentajes de CPU, memoria, I/O, etc. Con el siguiente comando permite escribir los porcentajes de utilización de los recursos para un proceso especifico (Flash APP), cada segundo dentro de un archivo txt, este comando será ejecutado al mismo tiempo que la prueba realizada por JMeter en la instancia de capa Web (API) en GCP: 

`top -p 64329 -n 100 -b > top-output.txt`

* Para reportes se utilizará como herramienta Excel y las graficas obtenidas por JMeter. 

### Métricas de evaluación

Las métricas que se evaluarán durante las pruebas incluyen: 

* Tasa de errores. 

* Solicitudes por segundo. 

* Tiempo por solicitud 

* Tiempo promedio en atender una solicitud en grupo

* Tiempo promedio en atender una sola petición 

* Porcentaje de utilización de los recursos de cómputo. 

### Riesgos

No se va a medir lo siguiente: 

* Rendimiento de la base de datos. 

* Rendimiento de la cola RabbitMQ 

La conversión de archivos únicamente se realizará con archivos MP4 a AVI. 

## Resultados y conclusiones

### Escenario Capa Web

#### Prueba realizada
Para la capa web se realizo la prueba de capacidad para determinar cual es la cantidad de solicitudes recurrentes que soporta la capa web de la aplicacion, en este caso para el endpoint que permite la creacion de la tarea, teniendo en cuenta las especificaciones de la prueba: El archvio a procesar es un video mp4 de 1.3 MB y se pretende convertir a avi. Para las pruebas en la capa Web se tenia desconectado el worker y las solicitudes se iban encolando, esto debido a que el worker realizara una tarea a la vez. Inicialmente se contemplaron  500 solicitudes, lanzandose 50 a la vez, de este modo se continuo escalando la prueba hasta determinar la cantidad maxima de solicitudes que soporta el servicio de creacion de tareas.

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/c412b2d2-e862-4aa5-a34f-facf4aeefceb)
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/fe24810f-a2da-4d46-8712-003062e70e7f)


![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/421933c4-1a79-4e31-9596-42dafd867ae3)

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/91e313eb-1589-4600-8d20-b835c3336123)

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/d30c8155-b304-4d63-ba92-b69792391ecd)



#### Resultados observados y captura de datos
Se llevó a cabo una prueba de capacidad en la capa web para determinar cuántas solicitudes recurrentes puede soportar la aplicación. Esta prueba se centró en el endpoint que permite la creación de tareas, y se llevaron a cabo consideraciones específicas.
El archivo a procesar era un video MP4 de 1.3 MB que se pretendía convertir a formato AVI. Durante las pruebas en la capa web, el worker (trabajador) estuvo desconectado, y las solicitudes se acumularon en cola. Esto se debió a que el worker manejaría una tarea a la vez. 
Resultados de la prueba:
En la primera prueba, con 50 peticiones en 10 segundos (5 usuarios concurrentes por segundo), se observó un uso máximo de la CPU del 9.7% y un uso máximo de memoria del 4.1%.
<img width="1076" alt="Screenshot 2023-10-29 at 10 30 06 PM" src="https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/147674424/2823a6e1-c7d0-476e-a596-2ab6a71287a1">

En la segunda prueba, se ejecutaron 200 peticiones en 10 segundos (20 usuarios concurrentes por segundo) y se registró un uso máximo de CPU del 45% y un uso máximo de memoria del 4.4%.
<img width="1096" alt="Screenshot 2023-10-29 at 10 30 31 PM" src="https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/147674424/79cd29f0-3fd8-4314-a495-6ea9874d1ad8">



Con 400 peticiones en 10 segundos (40 usuarios concurrentes por segundo), se alcanzó un uso máximo de CPU del 110% y un uso máximo de memoria del 6.7%. Se observaron problemas de latencia y un uso máximo de la CPU, lo que indicó los límites de solicitudes por segundo que el servicio de creación de tareas podía manejar sin degradación.
<img width="1083" alt="Screenshot 2023-10-29 at 10 30 43 PM" src="https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/147674424/06d1288f-ca26-44f1-a256-bf143a76b75a">

Otra prueba con 500 peticiones en 10 segundos (50 usuarios concurrentes por segundo) arrojó un uso máximo de CPU del 117% y un uso máximo de memoria del 7.9%. Adicionalmente se realizo una segunda prueba con 300 peticiones en 10 segundos (50 usuarios concurrentes por segundo), se alcanzó un uso máximo de CPU del 123% y un uso máximo de memoria del 7.9%. El sistema falló en esta prueba debido a la cantidad de solicitudes realizadas.
<img width="1069" alt="Screenshot 2023-10-29 at 10 31 54 PM" src="https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/147674424/fe033180-1006-47e1-9725-10d1eae808dc">


Finalmente, con 800 peticiones de 10 segundos (80 usuarios concurrentes por segundo), se registró un uso máximo de CPU del 125% y un uso máximo de memoria del 7%. En este punto, comenzaron a surgir problemas de conexión a la base de datos debido a la alta cantidad de conexiones abiertas, lo que resultó en un aumento de solicitudes fallidas.
<img width="1091" alt="Screenshot 2023-10-29 at 10 31 34 PM" src="https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/147674424/729daee2-d993-4610-a260-e83b4f0cb27d">



#### Conclusiones

A medida que se incrementó la cantidad de usuarios concurrentes por segundo, se observó un aumento en el uso máximo de la CPU y la memoria de la aplicación.
Las pruebas revelaron que la aplicación pudo manejar una cierta cantidad de solicitudes concurrentes antes de experimentar problemas de rendimiento y recursos. Este maximo ronda las 30 peticiones a la vez. A medida que se superan estos límites, se produjeron problemas de latencia y un mayor uso de los recursos del sistema.
A medida que se incrementó la concurrencia, se empezaron a notar problemas con la conexión a la base de datos debido a un elevado número de conexiones abiertas. Esto provocó un aumento en el porcentaje de solicitudes fallidas.
Los resultados indican que la aplicación requiere una planificación cuidadosa en términos de capacidad y administración de recursos para manejar un número específico de usuarios concurrentes. Estos resultados son valiosos para determinar el límite superior de concurrencia que la aplicación puede manejar sin degradación del rendimiento.
Los problemas de recursos y de conexión a la base de datos sugieren que podría ser necesario optimizar la infraestructura y la lógica de la aplicación para manejar mejor la concurrencia y reducir el uso excesivo de recursos.



### Escenario Capa Batch (Worker)

#### Prueba realizada: 

Se procesaron 10 archivos de 1.4 MB con una duración de 44 segundos en formato mp4 para ser convertidos a formato avi, las 12 tareas estaban en la cola de mensajes y fueron procesadas luego de iniciar el servicio del **worker**.  


#### Captura de los datos: 

Con el uso de la herramienta **top** se capturó el uso de memoria RAM y % de uso de la CPU mientras los 10 archivos estaban siendo procesados, estos datos fueron luego exportados a un archivo de excel en donde se generaron las gráficas que podrá ver en la parte de abajo. 

#### Resultados observados:  