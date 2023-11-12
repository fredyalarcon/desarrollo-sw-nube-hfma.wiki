# Escenario y Pruebas de Estrés API REST y Batch

## Plan de pruebas 

### Objetivo
Evaluar la capacidad y la estabilidad de la aplicación de conversión de videos en situaciones de alta carga con las modificaciones que se realizan utilizando funcionalidad propias de la nube.  

### Objetivos específicos

* Determinar la cantidad máxima de usuarios, solicitudes o tareas de conversión que la aplicación puede manejar antes de que se produzcan problemas de rendimiento o errores.  

* Determinar la capacidad del Cloud Storage para la persistencia de los vídeos a convertir. 

* Determinar la cantidad máxima de solicitudes de tareas de conversión concurrentes por segundos para el API. 

### Descripción general

Se va a probar el end point más importante del API que es la creación de tareas y carga de archivos a convertir, además se realizaran pruebas al proceso de conversión que sucede en el worker a través del consumo de la cola. Para ello se realizarán evaluaciones de rendimiento mediante métricas de solicitudes por segundo, tiempo por solicitud, tiempo promedio en atender una solicitud en grupo y tiempo promedio en atender una sola petición, por otro lado, validaremos el porcentaje de utilización de los recursos de cómputo. 

### Tipos de pruebas

**Pruebas de estrés:** Para esto se generará carga constante con un número fijo de usuarios concurrentes que irán aumentando en el tiempo con el fin de determinar el número de usuario y transacciones que soporta la capa web. 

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

La prueba total durará 60 minutos y se empezará con un usuario concurrente por segundo haciendo uso de la herramienta jmeter, la cantidad de usuarios concurrentes irá aumentando de la siguiente manera:

| Tiempo | N° Usuarios por segundo |
|--------------------------|--------|
|00:00|1|
|05:00|2|
|10:00|3|
|15:00|4|
|20:00|5|
|25:00|6|
|30:00|7|
|35:00|8|
|40:00|9|
|45:00|10|
|50:00|11|
|55:00|12|
|60:00|13|

### Configuración del sistema

Información técnica asociada con: 

![imagen](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/62857766-78e7-4c91-ab65-ae2100163e86)

Podrán encontrar información completa de la arquitectura en el siguiente enlace. [aqui](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/wiki/Proyecto-Entrega-3)

- Cada maquina virtual es del tipo [e2-small](https://gcloud-compute.com/e2-small.html) (2 vCPU, 2 GB de RAM y 10 GM de almacenamiento) 

![imagen](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/bfbb667d-21ce-46b3-a66b-aac29d79f602)

 
- Base de datos en Cloud SQL (MySQL 8.0) 1 vCPU y 10 GB de almacenamiento

![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/123336163/734125c0-7292-42fc-8bb5-d2ba15cf90c9)

- Almacenamiento de archivos Cloud Storage 

![imagen](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/d143119c-6126-419e-9054-d6c3b1fedc30)

### Herramientas para la prueba

* **Apache JMeter Version 5.6.2:**: es una herramienta de código abierto desarrollada por la Apache Software Foundation y se utiliza principalmente para probar el rendimiento de aplicaciones web y servicios. 

* **Monitoring Instance Group:**: Esta herramienta de GCP nos permite realizar un monitoreo sobre los recursos en uso en el grupo de instancias. La herramienta nos muestra métricas como % de utilización de CPU, número de instancias, uso de red, entre otras. 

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

* Las pruebas se van a realizar con archivos de tamaño de 1,3 MB debido a que la herramienta seleccionada(Jmeter) para realizar las solicitudes afecta las pruebas cuando se envían archivos de gran tamaño(10MB).

La conversión de archivos únicamente se realizará con archivos MP4 a AVI. 

## Resultados y conclusiones

### Escenario Capa Web

#### Prueba realizada
Para la capa web se realizo la prueba de estrés para determinar cual es la cantidad de solicitudes recurrentes que soporta la capa web de la aplicación con autoescalamiento, en este caso para el endpoint que permite la creación de la tarea, teniendo en cuenta las especificaciones de la prueba: El archivo a procesar es un video mp4 de 1.3 MB y se pretende convertir a formato avi. Para las pruebas en la capa Web se tenia desconectado el worker y las solicitudes se iban encolando, esto debido a que el worker realizará una tarea a la vez.

#### Resultados observados y captura de datos

![image (1)](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/52992d32-d824-4680-baef-665699e5b78e)

| Tiempo | N° Usuarios por segundo | Resultados Observados |
|--------------------------|--------|----------|
|00:00|1|En estos primeros 5 minutos un usuario concurrente por segundo la aplicación supero la métrica del uso del 60% de CPU y el grupo autoescaló a 2 instancias.|
|05:00|2|Luego de aumentar a 2 usuarios por segundo las dos instancias soportaron la carga sin ningún problema.|
|10:00|3|Luego de aumentar a 3 usuarios por segundo las dos instancias soportaron la carga sin ningún problema.|
|15:00|4|Luego de aumentar a 4 usuarios por segundo la aplicación supero la métrica del uso del 120% de CPU y el grupo autoescaló a 3 instancias. La aplicación sigue funcionando sin problemas.|
|20:00|5|Luego de aumentar a 5 usuarios por segundo la aplicación en algunos casos supero la métrica del uso del 180% de CPU y la aplicación generaba errores en un porcentaje bajo de peticiones.|
|25:00|6|Luego de aumentar a 6 usuarios por segundo la aplicación en algunos casos supero la métrica del uso del 180% de CPU y la aplicación generaba errores en un porcentaje mayor de peticiones.|
|30:00|7|Luego de aumentar a 7 usuarios por segundo la aplicación en algunos casos supero la métrica del uso del 180% de CPU y la aplicación generaba errores en un porcentaje mayor de peticiones.|
|35:00|8|Luego de aumentar a 8 usuarios por segundo la aplicación superó la métrica del uso del 300%(CPU máxima de grupo) de CPU y la aplicación dejó de funcionar.|

**Resultado pruebas con 5, 6 y 7 usuarios concurrentes por segundo**

![usuario 5 al 7](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/a40f1460-0f2a-4039-8400-ca916fb68d06)

**Resultados con 8 usuarios concurrentes por segundo** 

![usuarios 8](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/9c5a8450-c358-46ed-b605-cf453cb3a52c)

**Tiempos de respuesta**

![tiempos de respuestas](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/23523ae6-a672-4b91-9901-adea79d5c9b0)

![tabla tiempos de respuesta](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/bbd385fe-4324-4ca9-a7fe-89a4f7441d91)

**Capacidad del sistema Vs Uso de la CPU**

![capacidad del sistema vs uso cpu](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124268392/aea45a27-f051-448d-aa46-fb985dc47694)


#### Conclusiones

A medida que se incrementó la cantidad de usuarios concurrentes por segundo, se observó un aumento en el uso máximo de la CPU y la memoria del instance group.
Las pruebas revelaron que la aplicación pudo manejar 4 usuarios concurrentes por segundo de manera estable antes de experimentar problemas de rendimiento y recursos. Este máximo ronda las 7 peticiones a la vez. Cuando se supera este límite la aplicación deja de responder debido a que se supera la capacidad de 300% de CPU para las 3 instancias.

Los resultados indican que la aplicación requiere una planificación cuidadosa en términos de capacidad y administración de recursos para manejar un número específico de usuarios concurrentes. Estos resultados son valiosos para determinar el límite superior de concurrencia que la aplicación puede manejar sin degradación del rendimiento.

Podemos concluir que la aplicación requiere una configuración de instancias con un tipo de máquina de mayor capacidad debido a que la primera instancia no pudo soportar la carga de trabajo con un usuario concurrente. Teniendo en cuenta los tiempos de respuesta promedios de 10 segundos podríamos determinar que para soportar mas de 100 usuarios se necesitaría una máquina base de al menos 8 veces la capacidad actual y un número máximo de instancias superior a 10.

### Escenario Capa Batch (Worker)

#### Prueba realizada: 

Se procesaron 10 archivos de 1.3 MB con una duración de 44 segundos en formato mp4 para ser convertidos a formato avi, las 12 tareas estaban en la cola de mensajes y fueron procesadas luego de iniciar el servicio del **worker**.  


#### Captura de los datos: 

Con el uso de la herramienta **top** se capturó el uso de memoria RAM y % de uso de la CPU mientras los 10 archivos estaban siendo procesados, estos datos fueron luego exportados a un archivo de excel en donde se generaron las gráficas que podrá ver en la parte de abajo. 

#### Resultados observados:  