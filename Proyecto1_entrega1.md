# Arquitectura, conclusiones y consideraciones

### Tecnologías utilizadas
| Funcionalidad | Nombre              |
|---------------------|-------------------------|
|Lenguajes  de programación | Python |
|Plataforma de despliegue | Docker |
|Bases de datos | Mysql|
|Colas | RabbitMQ |
|Frameworks de desarrollo | Flask |

### Componentes
| Listado de componentes  | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------------|-------------------------|-------------------------|
|API | Gestiona la creación de los usuarios, generación del token y las tareas de conversión de archivos. | Python Flask, Mysql, Docker |
|Worker | Procesa la conversión del archivo. | Python Flask, Mysql, Docker |
|Colas de mensajes | Gestionar los mensajes de las tareas para que puedan ser procesadas |RabbitMQ, Docker |

# Vista de contexto
## Modelo de contexto
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/8c640050-75e6-42e6-9c56-29d0739e2c5a)

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/84ef92b7-abc1-413b-9ae9-6a328cc0bdc1)

# Vista información
## Modelo de clases
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/a5c171e0-06f5-443d-bbe3-6c0ec06a5bdd)

## Modelo de información
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/26b4b53a-8ea7-4021-823a-e08368e2a3d3)

# Vista de despliegue
## Modelo de despliegue
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/d8e430f3-1e27-44f8-b114-f17e89368ed9)
