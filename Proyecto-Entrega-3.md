# Arquitectura, conclusiones y consideraciones

### Tecnologías utilizadas
| Funcionalidad | Nombre              |
|---------------------|-------------------------|
|Lenguajes  de programación | Python | 
|Bases de datos | Mysql|
|Colas | RabbitMQ |
|Frameworks de desarrollo | Flask |
|Servicio de almacenamiento archivos | Cloud Storage |
|Instancias | Maquinas virtuales en GCP |
|Instancia Base de datos| Google Cloud SQL |
|Balanceador de carga| External Application Load Balancer GCP |

### Componentes
| Listado de componentes  | Propósito y comportamiento esperado | Tecnología Asociada | Instancia GCP 
|---------------------|-------------------------|-------------------------|-------------------------
|API | Gestiona la creación de los usuarios, generación del token y las tareas de conversión de archivos. | Python Flask, Mysql, VMs GCP, load balancer | web-api 
|Worker | Procesa la conversión del archivo. | Python Flask, Mysql, VMs GCP | worker 
|Colas de mensajes | Gestionar los mensajes de las tareas para que puedan ser procesadas |RabbitMQ | rabbit 
|Almacenamiento archivos| Recurso compartido para almacenamiento de archivos | Cloud Storage | Cloud Storage 

# Vista de contexto
## Modelo de contexto
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/8c640050-75e6-42e6-9c56-29d0739e2c5a)

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/ca349042-7881-4675-accc-be0f9b014668)

# Vista información
## Modelo de clases
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/a5c171e0-06f5-443d-bbe3-6c0ec06a5bdd)

## Modelo de información
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/26b4b53a-8ea7-4021-823a-e08368e2a3d3)

# Vista de despliegue
## Modelo de despliegue
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/1b7df1fc-3ba8-42ae-8da1-75b251454574)
