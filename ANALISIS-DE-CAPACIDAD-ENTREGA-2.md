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


### Escenario Capa Backend
 



 

 



