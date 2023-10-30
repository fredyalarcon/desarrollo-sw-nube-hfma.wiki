# Escenario y Pruebas de Estrés API REST y Batch

## Plan de pruebas 

**Objetivo:** Evaluar la capacidad y la estabilidad de la aplicación de conversión de videos en situaciones de alta carga.  

**Objetivos específicos**  

* Determinar la cantidad máxima de usuarios, solicitudes o tareas de conversión que la aplicación puede manejar antes de que se produzcan problemas de rendimiento o errores.  

* Determinar la capacidad del sistema de colas para gestionar tareas en lotes. 

* Determinar la cantidad máxima de solicitudes de tareas de conversión concurrentes por segundos para el API. 

**Descripción general:**

Se va a probar el end point más importante del API que es la creación de tareas y carga de archivos a convertir, además se realizaran pruebas al proceso de conversión que sucede en el worker a través del consumo de la cola. Para ello se realizarán evaluaciones de rendimiento mediante métricas de solicitudes por segundo, tiempo por solicitud, tiempo promedio en atender una solicitud en grupo y tiempo promedio en atender una sola petición, por otro lado, validaremos el porcentaje de utilización de los recursos de cómputo. 

**Tipos de pruebas:**

**Pruebas de capacidad:** determinar el número de usuarios y transacciones que soporta el API en el proceso de creación de creación de tareas, además determinar el número de usuario y transacciones que soporta el worker para el proceso de conversión de archivos. 

Criterios de aceptación 

Datos de prueba.  

Vídeo mp4 de 1,30 MB. 

{ 
    "username": "fredy", 
    "password": "Fredy123!" 
} 

{ 
    "username": "camilo", 
    "password": "Camilo123!" 
} 
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/7c371f73-bdc1-4eb6-87b7-afa922d060a9)
 
**Iteraciones:**  

_Inicial:_ 50 peticiones para 5 usuarios concurrentes. Que se irá incrementando de 10 en 10 peticiones manteniendo 5 usuarios. Luego de encontrar los valores máximos de capacidad se ejecutarán 3 pruebas repitiendo el proceso con el fin de evitar casos anómalos.  

**Configuración del sistema:** Información técnica asociada con: 
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/1b09f037-fac1-4e02-bde7-0335fd4f6da1)

Podrán encontrar información completa de la arquitectura en el siguiente enlace. https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/wiki/Proyecto1_entrega1 

CPU: Intel I7 v pro 2.80 GHz 8 núcleos 

Memoria: 16 GB 

Almacenamiento: 980 GB 

Sistema Operativo: Windows 10  

**Herramientas para la prueba.** 

**Apache JMeter Version 5.6.2:**: es una herramienta de código abierto desarrollada por la Apache Software Foundation y se utiliza principalmente para probar el rendimiento de aplicaciones web y servicios. 

**Aplication performance management (APM) TOP Versión 4.0.4 y HTOP Versión 3.2.2.:**Herramienta para identificar el nivel de utilización de la infraestructura que soporta la aplicación como porcentajes de CPU, memoria, I/O, etc. 

Con el siguiente comando permite escribir los porcentajes de utilización de los recursos para un proceso especifico (Flash APP), cada segundo dentro de un archivo txt, este comando será ejecutado al mismo tiempo que la prueba realizada por JMeter en la instancia de capa Web (API) en GCP: 

**top -p 64329 -n 10 -b > top-output.txt**

Para reportes se utilizará como herramienta Excel y las graficas obtenidas por JMeter. 

**Métricas de evaluación**

Las métricas que se evaluarán durante las pruebas incluyen: 

* Tasa de errores. 

* Solicitudes por segundo. 

* Tiempo por solicitud 

* Tiempo promedio en atender una solicitud en grupo

* Tiempo promedio en atender una sola petición 

* Porcentaje de utilización de los recursos de cómputo. 

**Riesgos.** 

No se va a medir lo siguiente: 

* Rendimiento de la base de datos. 

* Rendimiento de la cola RabbitMQ 

La conversión de archivos únicamente se realizará con archivos MP4 a AVI. 

## Resultados y conclusiones

### Escenario Capa Web
Para la capa web se realizo la prueba de capacidad para determinar cual es la cantidad de solicitudes recurrentes que soporta la capa web de la aplicacion, en este caso para el endpoint que permite la creacion de la tarea, teniendo en cuenta las especificaciones de la prueba: El archvio a procesar es un video mp4 de 1.3 MB y se pretende convertir a avi. Para las pruebas en la capa Web se tenia desconectado el worker y las solicitudes se iban encolando, esto debido a que el worker realizara una tarea a la vez. Inicialmente se contemplaron  500 solicitudes, lanzandose 50 a la vez, de este modo se continuo escalando la prueba hasta determinar la cantidad maxima de solicitudes que soporta el servicio de creacion de tareas.

**Resultados de la prueba**
Para la primera prueba: 50 peticiones de 10 segundos (5 usuarios concurrentes por segundo) se observo un uso maximo de CPU de 9.7% uso máximo  y un  uso de memoria máximo de 4.1%.



Para la segunda prueba se ejecutaron 200 peticiones en 10 segundos (20 usuarios concurrentes por segundo) y se observo un uso maximp de CPU del 45% uso máximo Y un uso de memoria máximo 4.4%.




Para 300 peticiones de 10 segundos (30 usuarios concurrentes por segundo) 123% uso máximo, uso de memoria máximo 7.9%. Fallo el NFS por la cantidad de peticiones de pruebas realizadas. 


Se realizo una tercera prueba con 400 peticiones en 10 segundos (40 usuarios concurrentes por segundo) 110% uso máximo de CPU, uso de memoria máximo 6.7%. En esta prueba nos percatamos que la concurrencia de los usuarios estaba ya provocando problemas de latencia y de un uso maximo de la CPU. Esta prueba ya permitia tener indicios de la cantidad de solicitudes por segundo que podria procesar el servicio de creacion de tareas sin que se viera afectado.

 
Se realizo otra con 500 peticiones de 10 segundos (50 usuarios concurrentes por segundo) 117% uso máximo, uso de memoria máximo 7.9% 



Para 600 peticiones en 10 segundos (60 usuarios concurrentes por segundo) 123% uso máximo de CPU, uso de memoria máximo 7.9%, ya se empezaron a notar problemas con la conexion a la base de datos, puesto que existian multiples conexiones abiertas. Por lo que empezo a ver mas porcentaje de solicitudes fallidas.

 

 


Para 800 peticiones de 10 segundos (80 usuarios concurrentes por segundo) 125% uso máximo, uso de memoria máximo 7% 


## Escenario Capa Batch (Worker)

### Prueba realizada: 

Se procesaron 10 archivos de 1.4 MB con una duración de 44 segundos en formato mp4 para ser convertidos a formato avi, las 12 tareas estaban en la cola de mensajes y fueron procesadas luego de iniciar el servicio del worker.  


### Captura de los datos: 

Con el uso de la herramienta top se capturó el uso de memoria RAM y % de uso de la CPU mientras los 10 archivos estaban siendo procesados, estos datos fueron luego exportados a un archivo de excel en tode se generaron las gráficas que podrá ver en la parte de abajo. 

 

### Resultados observados:  

- Tiempo promedio de conversión: 13 segundos 

- Tiempo máximo: 29 segundos 

- Tiempo mínimo: 8 segundos 

- %CPU máximo: 86% 

- RAM máxima: 531 MB 

 

### Conclusión:  

Debido a la naturaleza del servicio que se encuentra suscrito a una cola de mensajes donde cada uno es procesado de manera serial hemos notados que:  

el servicio no será afectado por la alta concurrencia en el API. 

La app usa para hacer la conversión de archivos hace uso eficiente de los recursos disponibles en la máquina. 

La mejor manera de reducir el tiempo de conversión por archivos es con el incremento de CPU. 

También se puede concluir que ese servicio podría ser replicado en múltiples instancias con el fin de procesar múltiples archivos en paralelo.  

### Resultado de las pruebas: 

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/123336163/84d1dc66-ce97-4d5c-9409-54d9c33fa88e)

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/123336163/da0ac409-fb92-42e5-8504-8db6600246d2)


Tiempo | #Archivo procesado | % CPU | RAM Mb
-- | -- | -- | --
1:57:57 |   | 0 | 343,9
1:58:00 |   | 0 | 343,8
1:58:03 |   | 0,2 | 344,5
1:58:06 |   | 22,7 | 497,1
1:58:09 |   | 84,3 | 524,7
1:58:12 |   | 86,6 | 525,8
1:58:15 |   | 49,7 | 528,2
1:58:18 |   | 86 | 529,5
1:58:21 | 1 | 85,2 | 530,2
1:58:24 |   | 49,7 | 526,9
1:58:27 |   | 86,5 | 527,7
1:58:30 | 2 | 67,2 | 428,3
1:58:33 |   | 68,5 | 528,8
1:58:36 |   | 85,7 | 528,8
1:58:39 | 3 | 50,8 | 477,9
1:58:42 |   | 84,3 | 528,2
1:58:45 |   | 85,3 | 528,9
1:58:48 | 4 | 49,7 | 525,9
1:58:51 |   | 86,4 | 526,9
1:58:54 |   | 85,5 | 527,4
1:58:57 | 5 | 49,3 | 526,1
1:59:00 |   | 85,1 | 526,6
1:59:03 | 6 | 67,5 | 444,3
1:59:06 |   | 68,5 | 527
1:59:09 |   | 85,7 | 527,2
1:59:12 | 7 | 50,8 | 482,5
1:59:15 |   | 84,6 | 524,2
1:59:18 |   | 86,9 | 524,9
1:59:21 |   | 79,1 | 528,9
1:59:24 | 8 | 28,8 | 525,9
1:59:27 |   | 60,6 | 526,3
1:59:30 |   | 69,1 | 526,6
1:59:33 |   | 59 | 530,6
1:59:36 |   | 63,7 | 530,8
1:59:39 |   | 61,8 | 531
1:59:42 |   | 63,4 | 531,3
1:59:45 |   | 71,9 | 531,5
1:59:48 |   | 49,8 | 531,5
1:59:51 | 9 | 27,9 | 442,4
1:59:54 |   | 72,1 | 527,1
1:59:57 |   | 75,9 | 527,4
2:00:00 |   | 49,8 | 527,6
2:00:03 |   | 76,3 | 527,9
2:00:06 |   | 53,4 | 527,9
2:00:09 |   | 76,5 | 528,1
2:00:13 |   | 70 | 528,1
2:00:16 |   | 59,6 | 528,6
2:00:19 | 10 | 78,3 | 528,5

 



 

 



