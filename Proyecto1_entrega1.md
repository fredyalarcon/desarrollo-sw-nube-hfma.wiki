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

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/84ef92b7-abc1-413b-9ae9-6a328cc0bdc1)

# Vista información
## Modelo de clases

## Modelo de información
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/eb430b40-5340-4cea-9e0f-3a0a3836775b)

# Vista de despliegue
## Modelo de despliegue
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/0b59a646-5933-4096-901d-82fc4294e199)
