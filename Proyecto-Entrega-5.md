# Arquitectura, conclusiones y consideraciones

### Tecnologías utilizadas
| Funcionalidad | Nombre              |
|---------------------|-------------------------|
|Lenguajes  de programación | Python | 
|Bases de datos | Mysql|
|Servicio de mensajería asincrono | Cloud Pub/Sub |
|Frameworks de desarrollo | Flask |
|Servicio de almacenamiento archivos | Cloud Storage |
|Instancia Base de datos| Google Cloud SQL |
|Plataforma de ejecución |Google Cloud Run|

### Componentes
| Listado de componentes  | Propósito y comportamiento esperado | Tecnología Asociada | Servicios GCP 
|---------------------|-------------------------|-------------------------|-------------------------
|API | Gestiona la creación de los usuarios, generación del token y las tareas de conversión de archivos. | Python Flask, Mysql, Google cloud run | Cloud run api-converter
|Worker | Procesa la conversión del archivo. | Python Flask, Mysql, Google cloud run | Cloud run worker-converter 
|Mensajería asíncrona | Gestionar los mensajes de las tareas para que puedan ser procesadas |Cloud Pub/Sub | Cloud Pub/Sub 
|Almacenamiento archivos| Recurso compartido para almacenamiento de archivos | Cloud Storage | Cloud Storage bucket-web-converter 

# Vista de contexto
## Modelo de contexto
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/7dce3c8e-b6c4-4129-a9ed-df525c8dea6c)

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/964c7bae-0c41-4a40-93fd-44a8bdc29c35)

# Vista información
## Modelo de clases
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/a5c171e0-06f5-443d-bbe3-6c0ec06a5bdd)

## Modelo de información
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/26b4b53a-8ea7-4021-823a-e08368e2a3d3)

# Vista de despliegue
## Modelo de despliegue
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/39e39db2-b6c4-4cca-adec-ac766bba6c43)

# Conclusiones y Consideraciones
- A continuación, se muestran las reglas definidas de auto escalamiento.

Para el API y el worker se implemento Cloud run, realizando las modificaciones correspondientes en el código para crear la imagen y configurar las conexiones necesarias en Cloud run fue posible configurar ambos servicios de una más fácil que en las entregas anteriores. Respecto al auto escalamiento consideramos a pesar del poco control que tenemos en los servicios tipo PaaS para configurarlo, este brinda suficientes beneficios para lograr el objetivo planteado en nuestras pruebas.